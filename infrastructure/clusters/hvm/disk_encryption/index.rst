Disk Encryption
===============

.. versionadded:: 9.2

|hvm| clusters can encrypt individual virtual machine disks at rest with LUKS. Encryption runs on the |hvm| host, below the guest operating system: the guest sees an ordinary disk and needs no agent, driver, or configuration. Keys come from an Internal Key Provider that |morpheus| creates and manages for the cluster.

.. toctree::
   :maxdepth: 1

   key_providers
   vm_operations
   key_records_backup
   monitoring_audit
   troubleshooting
   api_reference

How It Works
------------

Encryption uses a three-level key hierarchy. |morpheus| stores only the top level. Each host derives the per-disk keys locally.

.. list-table::
   :widths: 25 30 45
   :header-rows: 1

   * - Key
     - Where it lives
     - Purpose
   * - Key Derivation Key (KDK)
     - Encrypted in the |morpheus| database, and on every host in the cluster (readable only by root)
     - One KDK per key provider version. A new version is created each time the provider is rotated.
   * - Key Encryption Key (KEK)
     - Never stored. Derived on the host when needed.
     - Derived per disk from the KDK and the disk's key ID with HKDF-SHA256 (`RFC 5869 <https://www.rfc-editor.org/rfc/rfc5869>`_). Used only to wrap and unwrap the disk's data encryption key.
   * - Data Encryption Key (DEK)
     - Wrapped (AES-256-GCM) under the KEK in the disk's key record on the datastore
     - The LUKS passphrase that unlocks the disk.

The chain for one disk is: Key Provider → KDK (provider version) → KEK (derived on the host from KDK + key ID) → DEK (wrapped in the key record) → LUKS volume.

The disk is a standard LUKS volume opened by QEMU, so its format is the one documented for `QEMU LUKS block encryption <https://www.qemu.org/docs/master/system/qemu-block-drivers.html>`_:

Disks are qcow2 images with embedded LUKS encryption, or raw LUKS images.

|morpheus| does not override QEMU's LUKS cipher settings.

Hosts Unlock Disks Without the Appliance
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Every host in the cluster holds a copy of the provider's KDK versions. To start a VM, the host reads the disk's key record from the datastore, derives the KEK, unwraps the DEK, and hands the passphrase to QEMU. Hosts never ask |morpheus| for keys at unlock time. High availability restarts, power-on, and migration between hosts therefore keep working while the |morpheus| appliance is unavailable.

The Key Record
^^^^^^^^^^^^^^

Each encrypted disk has a small key record file. The file holds the wrapped DEK plus the provider, version, and key ID needed to unwrap it.

The record is stored on the same datastore as the disk, under ``.mvm-keystore``.

|morpheus| holds the KDK, not the DEK. **If a disk's key record is lost, the disk cannot be decrypted**, even with the provider's export file. See :doc:`key_records_backup`.

What Encryption Protects
------------------------

.. list-table::
   :widths: 45 15 40
   :header-rows: 1

   * - Scenario
     - Protected?
     - Notes
   * - Disk images on a shared datastore (NFS, GFS2 LUN) read by anyone without the keys
     - Yes
     - Includes array-side snapshots, replicas, and storage-layer copies of the disk files.
   * - Stolen or decommissioned physical disks from a host or array
     - Yes
     - Ciphertext only, as long as the attacker does not also hold the key record and a KDK.
   * - Backup artifacts of encrypted VMs created by |morpheus|
     - Yes
     - Backup artifacts stay LUKS-encrypted. See :doc:`vm_operations`.
   * - An attacker with root on a cluster host
     - No
     - Root can read the host's KDK copies and the key records, and can see running VM memory.
   * - An attacker inside the guest, or with guest credentials or console access
     - No
     - The guest sees decrypted data. Use guest-level controls.
   * - Compromise of the |morpheus| appliance and its database
     - Partially
     - KDKs are encrypted in the database. Treat a full appliance compromise as a compromise of its key providers. Rotation does not replace disk data keys, so after recovery, create a new key provider and move sensitive data to new disks encrypted under it.
   * - Someone who holds both the provider export file (with its passphrase) and the key records
     - No
     - Together these unlock every disk the provider protects. Store them separately.

Disk encryption is not guest-level encryption, does not encrypt network traffic or VM memory, and does not encrypt the VM's NVRAM or virtual TPM state.

Requirements
------------

- An |hvm| cluster whose hosts run an agent version that supports encrypted disks. Hosts with an older agent raise an alarm and are excluded from placing encrypted VMs.
- An Internal Key Provider scoped to the cluster. It must be **Active**, which requires an export and export confirmation first. See :doc:`key_providers`.
- At least one encryption-capable datastore in the cluster (see the table below).
- The **Disk Encryption** role permission (Provisioning) for users who encrypt disks. Managing providers requires the **Key Providers** permission (Infrastructure). See :ref:`disk-encryption-permissions`.

Supported Datastores
^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 30 15 55
   :header-rows: 1

   * - Datastore type
     - Encrypted disks
     - Notes
   * - Directory Datastore (local)
     - Yes
     - Key records are on the same datastore. Clones of VMs with encrypted local disks stay on the source host.
   * - NFS Datastore
     - Yes
     -
   * - HPE Clustered Datastore (GFS2 shared LUN)
     - Yes
     -
   * - Ceph RBD, CIFS, OCFS2 pools
     - No
     - The :guilabel:`Encrypt Disk` option is not offered on these datastores.
   * - Datastore Group
     - Depends
     - Capable when a member datastore is capable.

Encryption is set per disk when the disk is created and cannot be added or removed later. Shared (multi-attach) disks cannot be encrypted.

Where to Go Next
----------------

- To create, export, rotate, and retire keys, see :doc:`key_providers`.
- To encrypt disks and learn how snapshots, clones, backups, and moves behave, see :doc:`vm_operations`.
- To protect key records and plan recovery, see :doc:`key_records_backup`.
- For alarms, audit events, and performance, see :doc:`monitoring_audit`.
- For recovery procedures, see :doc:`troubleshooting`.
- For the REST API, see :doc:`api_reference`.
