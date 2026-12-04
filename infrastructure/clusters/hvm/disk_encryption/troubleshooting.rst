Troubleshooting and Recovery
============================

Use this runbook when an encrypted VM will not start, move, or restore, or when an encryption alarm is raised. For alarm definitions, see :doc:`monitoring_audit`.

.. important::

   Never try to fix encryption problems by editing, renaming, or deleting files under ``.mvm-keystore`` or the host key directory ``/var/opt/morpheus-node/keys/``. If the steps below don't resolve the problem, preserve the datastore as it is and contact support.

Cannot Encrypt a New Disk
-------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Message
     - Resolution
   * - No active key provider is scoped to cluster '...'
     - Create a provider for the cluster, or import one, and complete export and confirmation. See :doc:`key_providers`.
   * - Key provider '...' has not been exported / export is awaiting confirmation
     - :guilabel:`Export` the provider and :guilabel:`Confirm Export` with the Export ID.
   * - Key provider '...' is disabled and cannot be selected for encryption
     - :guilabel:`Enable` or :guilabel:`Promote` a provider on the cluster.
   * - You do not have permission to enable disk encryption
     - Grant the **Disk Encryption** permission (Provisioning) to the user's role.
   * - Key provider '...' is not available to this tenant
     - Set the provider's :guilabel:`Visibility` to **Public**, or provision from the master tenant.
   * - Datastore '...' does not support encrypted disks / Cluster '...' has no datastore that supports encrypted disks
     - Choose a Directory, NFS, or GFS2 datastore. See :doc:`index`.
   * - Disk '...' cannot be encrypted because it is a shared (multi-attach) disk
     - Shared disks cannot be encrypted.

Encrypted VM Will Not Start or Move
-----------------------------------

#. **Check the cluster's alarms** for **Key Material Missing** and **Key Record Missing**.
#. **Read the error.** The host-side messages below point to the cause:

   .. list-table::
      :widths: 45 55
      :header-rows: 1

      * - Message
        - Cause and resolution
      * - No host in cluster '...' holds the key material required by this VM's encrypted disks
        - No eligible host has the needed KDK version. See `Host Missing Key Material`_.
      * - Host '...' does not have the key provider KDK
        - That host lacks the KDK. See `Host Missing Key Material`_.
      * - The agent on host '...' does not support encrypted disks — upgrade the agent
        - Upgrade the |morpheus| agent on the host, then wait for KDK delivery or run a cluster sync.
      * - The datastore holding volume key records is not mounted on host '...'
        - Restore the datastore mount on the host.
      * - Volume key record not found on host '...'
        - The key record is missing. See `Missing Key Record`_.
      * - Volume key record failed integrity check on host '...' / Volume key record is invalid
        - The record was altered or corrupted. Don't edit it. Escrow does not replace a record that is present, so restore the most recent copy from your datastore backup, or contact support.
      * - Failed to unwrap volume key on host '...'
        - The record does not match the KDK on the host, for example a record restored from a different provider or version. Confirm the record is the correct, most recent copy.

#. **Move the VM to a host that qualifies.** If only some hosts are affected, start or migrate the VM on a host that holds the KDK; placement chooses qualifying hosts automatically.

Host Missing Key Material
-------------------------

A **Key Material Missing** alarm names the host and provider. |morpheus| retries delivery every few minutes and re-checks every hour.

#. Confirm the host is online in |morpheus| and its agent is connected.
#. If the alarm text says the agent does not support encrypted disks, upgrade the agent.
#. Run a cluster refresh/sync. Key delivery is part of cluster sync.
#. Make sure the provider is not **Deleting**. A deleting provider's keys are removed from hosts, not delivered.

Until the alarm clears, encrypted VMs that need the missing version are not placed on that host.

.. _disk-encryption-missing-record:

Missing Key Record
------------------

**Shared datastore (NFS, GFS2) with escrow enabled**

|morpheus| restores the record automatically during the daily key-record sweep, and the **Key Record Missing** alarm clears for that disk.

- To restore sooner, fix whatever removed the record (for example a mount or storage problem) and wait for the next sweep.
- If the alarm remains after a sweep, the escrowed copy could not be used; restore from backup.

**Local datastore, or escrow disabled**

#. Do not delete or reprovision the disk.
#. From the datastore backup that includes ``.mvm-keystore``, find the file ``.mvm-keystore/{first two characters of the volume UUID}/{volume UUID}.json``.
#. Copy it back to the same path, with the same ownership and permissions as neighboring record files.
#. Use the most recent copy. A copy made before a key rotation or a cross-cluster move refers to the earlier key version or provider, and works only while hosts still hold that version.
#. Start the VM.

**No copy exists**

- If a |morpheus| backup of the VM exists, restore the VM from that backup. Backups carry their own key records.
- If there is no record and no backup, the disk cannot be decrypted. Remove it and restore its data from guest-level backups.

Key Record Drift
----------------

A **Key Record Drift** alarm means the record on the datastore differs from the escrowed copy, or could not be compared with it. |morpheus| does not overwrite it.

- Check whether the record was restored from an old backup or changed outside |morpheus|.
- If the VM fails to start with an integrity or unwrap error, contact support before changing anything. Escrow restores a record only when the original is absent; it never replaces one that exists.

Provider Disabled or Deleted
----------------------------

- **Disabled.** Existing disks keep working. New encryption is blocked until a provider is Active. If another provider on the cluster is Active, the hourly sweep moves disks onto it.
- **Deleting.** Key material is already destroyed in |morpheus|. The provider stays in this status until unreachable hosts confirm removal of their copies. Bring those hosts back online or remove them from the cluster.
- **Deletion refused.** The message lists the volumes or retained backups that still depend on the provider or version. Clear those dependents first. See :doc:`key_providers`.

Cannot Restore an Encrypted Backup
----------------------------------

- The original provider and key version must exist in |morpheus|. On a new appliance, import the provider's export file first.
- The destination cluster needs an Active provider you are allowed to use, and an encryption-capable datastore.
- Restoring an encrypted disk as plaintext is not possible.

Disaster Recovery to a New Appliance
------------------------------------

Use this when the |morpheus| appliance or its database is lost but the clusters and datastores survive. During the outage, hosts keep their KDK copies and continue to unlock VMs on HA restart and migration.

#. Recover the appliance with your normal |morpheus| appliance backup and restore procedure where possible. That procedure brings back the providers together with the records of which disks use them.
#. If key providers are missing on the recovered or new appliance, import each provider's most recent export file with its passphrase: click :guilabel:`Import`, then select the cluster. The provider becomes Active, and its key versions are distributed to the cluster's hosts.
#. Check that no **Key Material Missing** or **Key Record Missing** alarms remain.
#. Test by restoring a non-critical encrypted VM from backup, or by restarting one.

If an export file is lost along with the appliance, the provider's keys cannot be recreated in |morpheus|. Disks that depend on that provider keep working only while hosts still hold their copies. While those VMs still run, copy their data inside the guest to disks encrypted under a new provider.
