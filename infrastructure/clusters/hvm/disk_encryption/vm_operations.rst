Encrypting Disks and VM Operations
==================================

This page covers how to encrypt disks and how encrypted disks behave during day-to-day VM operations. Before you start, the cluster needs an **Active** key provider (see :doc:`key_providers`), and your role needs the **Disk Encryption** permission.

Encrypt a Disk
--------------

Encryption is chosen per disk at the time the disk is created.

**When provisioning**

#. In the provisioning wizard, open the disk's configuration in the volume list.
#. Select a datastore that supports encryption (see :doc:`index`), or a datastore option that resolves within one cluster.
#. Select :guilabel:`Encrypt Disk`. The help text reads *LUKS encryption via the cluster key provider. Cannot be changed later.*

**When adding a disk**

Use :guilabel:`Reconfigure`, add a disk, and select :guilabel:`Encrypt Disk` for it. A disk added to an existing VM goes through the same checks as a disk created during provisioning.

When the option is unavailable, the disk editor shows *Disk encryption is unavailable:* followed by the reason. Common reasons:

- The cluster has no key provider, or its provider is not Active. A provider that has not been exported or confirmed cannot encrypt disks.
- You lack the Disk Encryption permission, or the provider is Private and you are in a subtenant.
- The datastore type does not support encryption.
- The disk is shared (multi-attach).
- The image is a linked clone. Linked clones cannot be used with encrypted disks.

**Encryption cannot be changed after creation.** You cannot encrypt an existing plaintext disk, and you cannot decrypt an encrypted disk. To move data from a plaintext disk onto an encrypted one, add a new encrypted disk and copy the data inside the guest.

Each disk gets its own randomly generated key. The :guilabel:`Encrypt Disk` option is not offered for CD-ROM drives.

VM Operations Reference
-----------------------

.. list-table::
   :widths: 22 78
   :header-rows: 1

   * - Operation
     - Behavior with encrypted disks
   * - Power on, restart, HA restart
     - The host unlocks each disk locally from its key record and the host's KDK copy. |morpheus| does not need to be reachable.
   * - Reconfigure: expand disk
     - Supported, whether the VM is running or stopped.
   * - Reconfigure: change encryption
     - Refused. Encryption is fixed at creation.
   * - Live and cold migration (same cluster)
     - Supported. The destination host must hold the KDK versions the VM's disks need. Hosts without them are skipped by placement and refused as manual targets.
   * - Storage move (same cluster)
     - The target datastore must support encryption. Cold copies support same-format moves only.
   * - Move to another cluster
     - Supported under conditions; see :ref:`disk-encryption-cross-cluster`.
   * - Snapshots
     - Supported on Directory, NFS, and GFS2 datastores, with limits; see :ref:`disk-encryption-snapshots`.
   * - Clone
     - Supported with limits; see :ref:`disk-encryption-clone`.
   * - Backup and restore
     - Supported with limits; see :ref:`disk-encryption-backup`.
   * - :guilabel:`Import as Image` and VM export
     - Not supported for VMs with any encrypted disk.
   * - Delete disk or VM
     - The disk's key record, any escrowed copy, and its host-side secrets are removed. Failed cleanups are retried automatically; see :doc:`monitoring_audit`.

.. _disk-encryption-snapshots:

Snapshots
^^^^^^^^^

Snapshots of a VM with encrypted disks are allowed when:

- every disk of the VM is on a single datastore type, and that type is a file datastore that supports encryption (Directory, NFS, or GFS2);
- the VM is running or stopped;
- the host's agent supports encrypted disks;
- no earlier snapshot of the VM is still awaiting verification.

Snapshot overlays are encrypted with the same disk key as the base disk.

|morpheus| checks each snapshot after it is taken. Only verified snapshots can be reverted or deleted. A revert stops the VM and rebuilds the disk chain offline; the guest does not run during the revert.

If a snapshot request is refused, the message is *Snapshots, backups and clones of encrypted disks require a running or stopped VM and supported local file storage of a single type. Exports of encrypted disks are not supported.*

.. _disk-encryption-clone:

Clone
^^^^^

- Cloned disks inherit encryption. Each cloned disk gets a new key.
- The same snapshot rules apply, because a clone starts from a point-in-time capture.
- Target datastores must support encryption.
- Linked clones are refused.
- If the source VM has encrypted disks on local (Directory) storage, the clone must be placed on the same host as the source VM. Choosing another host is refused.

.. _disk-encryption-backup:

Backup and Restore
^^^^^^^^^^^^^^^^^^

Backups of VMs with encrypted disks are supported with these rules:

- The backup must be copied to a backup target. Snapshot-only backups that are not copied are refused for encrypted VMs.
- Backup artifacts stay LUKS-encrypted. The backup target never receives plaintext disk data.
- Each backup keeps the wrapped key record of every encrypted disk in its metadata. You do not need a separate copy of the datastore's key records to restore a |morpheus| backup.
- While a backup is retained, the provider and key version it depends on cannot be deleted. The :guilabel:`Backed Up` column in :guilabel:`Key Versions` shows these references. The references are released when the backup is deleted or expires.

When an encrypted backup is restored:

- Encrypted disks are always restored encrypted, never as plaintext.
- The disk keeps its original data key, rewrapped under the destination cluster's Active key provider.
- The original key provider and the key version used at backup time must still exist in |morpheus|. If that provider was lost with an old appliance, import its export file first (see :doc:`key_providers`).
- The destination cluster needs an Active provider you are allowed to use, and you need the Disk Encryption permission.
- Restored disks must land on a datastore that supports encryption.

.. WARNING:: An encrypted backup contains both the ciphertext and the wrapped disk keys. If the backup target is on the |morpheus| appliance itself, one machine holds the wrapped keys and the KDKs that unwrap them. Use a backup target that is off the appliance.

.. _disk-encryption-cross-cluster:

Moving a VM to Another Cluster
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When a VM with encrypted disks moves to another |hvm| cluster, each disk is rewrapped under the destination cluster's Active key provider. The disk data is not re-encrypted.

The move is refused when:

- the destination cluster has no Active provider, or the destination host does not yet hold its active KDK version;
- the source key record or source key version is unavailable, or another key operation is in progress on the disk;
- the destination datastore does not support encryption;
- the disk's key record would land at the same path in both clusters, for example when both clusters use the same shared NFS export. Move the disk to a datastore that is not shared between the two clusters first.

Host Lifecycle and Key Distribution
-----------------------------------

|morpheus| keeps every online host in the cluster supplied with every KDK version, including retired ones, of every provider scoped to the cluster.

Distribution happens:

- when an export is confirmed or a provider is imported, enabled, or promoted;
- when a host joins, recovers, or is reinstalled;
- during cluster sync.

|morpheus| checks for the KDK files on each host hourly and retries failed deliveries every five minutes.

Each KDK version is a separate root-only file on the host under ``/var/opt/morpheus-node/keys/``. Do not copy, edit, or remove these files.

**Placement**

- A host can run, receive, or restart an encrypted VM only if it holds every KDK version the VM's disks need and its agent supports encrypted disks.
- Hosts that do not qualify are skipped by automatic placement and by DRS and maintenance drains. Manual moves to them are refused.
- While a host is missing key material, a **Key Material Missing** alarm is raised for it. See :doc:`monitoring_audit`.

**Host removal**

When a host is removed from the cluster, |morpheus| deletes the KDK copies from it.

**Appliance outages**

Hosts never contact |morpheus| to unlock disks. HA restarts after a host failure, power-on, and host-to-host migration keep working while the appliance is down, as long as the surviving hosts already hold the KDKs.

HA recovery reads key records from datastores configured for heartbeat failover. If a new encrypted disk's key record lands on a datastore that is not configured for heartbeat failover, |morpheus| records an Activity warning: *An encrypted volume key record is on a datastore that is not configured for heartbeat failover. HA recovery cannot unlock it.*
