Key Records and Backup Planning
===============================

Every encrypted disk depends on two things to be readable:

#. **The provider's KDK version.** It is held by |morpheus| (encrypted in its database), copied to every cluster host, and included in the provider export file.
#. **The disk's key record.** This small file on the datastore contains the disk's data key (DEK), wrapped under a key derived from the KDK.

The key record is the only copy of the disk's wrapped data key, apart from key record escrow and |morpheus| backups. **If a key record is lost and no copy exists, the disk is unrecoverable.** The provider export file alone does not recover it.

Automatic Recovery with Escrow
------------------------------

.. IMPORTANT:: Keep :guilabel:`Escrow key records` enabled on every key provider unless your security policy forbids it. Escrow is the only protection |morpheus| applies automatically to key records.

Escrow is a key provider setting. It is enabled by default and can be changed when you edit the provider. While it is on, |morpheus| keeps an encrypted copy of every disk's key record in its database. If a record goes missing from a shared datastore (NFS or GFS2), the daily key-record sweep writes the copy back.

Escrow does **not** protect:

- disks on local Directory datastores;
- a record that still exists but is damaged or changed (|morpheus| raises a **Key Record Drift** alarm and never overwrites it);
- the loss of the |morpheus| database.

Plan datastore backups for these cases; see `Backup Guidance`_.

**Trade-off:** with escrow on, the |morpheus| database holds both the KDKs and a wrapped copy of every disk key. Anyone who fully compromises the appliance has everything needed to unlock the disks except the disk data itself. With escrow off, unwrapping a disk key also requires access to the key record on the datastore.

Turning escrow off deletes all of the provider's escrowed copies immediately and records an audit event. Turning it back on rebuilds the copies during the next daily sweep. For full behavior, see :ref:`disk-encryption-escrow`.

Where Key Records Live
----------------------

Key records are stored in a hidden ``.mvm-keystore`` directory at the root of a datastore:

.. code-block:: text

   {datastore root}/.mvm-keystore/{first two characters of the volume UUID}/{volume UUID}.json

The record is on the same datastore as the disk.

A key record contains:

- the provider identifier;
- the KDK version;
- the key ID used for derivation;
- the wrapping parameters;
- the wrapped DEK.

It contains no plaintext key material, but together with the KDK it unlocks the disk.

.. WARNING:: Never manually delete, edit, rename, or move files under ``.mvm-keystore``. |morpheus| creates, rewraps, relocates, and removes key records itself. A missing or altered record makes the disk impossible to unlock on any host. Records that fail their integrity check are refused.

Ways to Protect Key Records
---------------------------

.. list-table::
   :widths: 25 35 40
   :header-rows: 1

   * - Protection
     - Covers
     - Does not cover
   * - `Escrow <Automatic Recovery with Escrow_>`_ (provider setting, on by default)
     - Records missing from shared datastores (NFS, GFS2). They are restored automatically by the daily sweep.
     - Local Directory datastores. Loss of the |morpheus| database. A record that exists but differs from the escrowed copy (reported, not overwritten).
   * - |morpheus| VM backups (copied to a backup target)
     - Each backup keeps the wrapped key record of every encrypted disk, so a restore needs no separate record backup.
     - Disks without a retained backup.
   * - Your own datastore or storage-level backups
     - Everything on the datastore, if ``.mvm-keystore`` is included.
     - Nothing, if ``.mvm-keystore`` is excluded. Restoring only the disk files from such a backup gives you unreadable ciphertext.

Backup Guidance
---------------

- **Include** ``.mvm-keystore`` **in every datastore-level or VM-folder backup** taken outside |morpheus|. That means every datastore that holds encrypted disks. Back these up on the same schedule as the disks. Tools that skip hidden directories need an explicit include rule.
- **A disk image without its key record is useless.** A backup that captures only the qcow2 or raw disk data restores ciphertext that cannot be unlocked.
- **Keep the provider export file separate from key-record and disk backups.** The export file, its passphrase, and the key records together unlock every disk. Store them in different places with different access controls.
- **Keep backup targets off the appliance.** |morpheus| backups of encrypted VMs carry wrapped disk keys. A backup target on the appliance itself puts wrapped keys and the KDKs that unwrap them on one machine.
- **Re-export after every rotation.** Each new key version must be exported and confirmed before use. Keep the newest export file; it contains every non-deleted version.
- **Do not delete key versions or providers you might need for restores.** |morpheus| refuses to delete a version or provider while retained backups depend on it. Backups made outside |morpheus| are not tracked, so check your own retention before deleting a retired version.

What You Need to Recover
------------------------

.. list-table::
   :widths: 40 60
   :header-rows: 1

   * - Situation
     - Needed to recover the disk
   * - One host fails; |morpheus| and the datastore are intact
     - Nothing. Another host with the KDK unlocks the disk.
   * - Key record missing from a shared datastore
     - Escrow (automatic), or a restore of the record from your datastore backup.
   * - Key record missing from a local datastore
     - A restore of the record from your datastore backup.
   * - |morpheus| appliance lost; cluster and datastores intact
     - The provider export file and its passphrase, imported into the new appliance. Hosts that still hold the KDKs keep running VMs in the meantime.
   * - Datastore lost
     - A |morpheus| backup restore, or a datastore backup that includes ``.mvm-keystore``. For a datastore backup restore, the provider (or its export file) must also be available.
   * - Appliance and datastore both lost
     - The export file and passphrase, plus disk and key-record backups taken outside |morpheus|, or |morpheus| backups on a target that survived.

Encrypted Images
----------------

:guilabel:`Import as Image` and VM export are not available for VMs with encrypted disks, so encrypted disks are not captured into Virtual Images.
