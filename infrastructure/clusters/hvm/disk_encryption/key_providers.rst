Key Providers
=============

A key provider holds the Key Derivation Keys (KDKs) that protect a cluster's encrypted disks. |hvm| clusters use the **Internal Key Provider** type: |morpheus| generates each KDK, stores it encrypted in its database, and distributes it to every host in the cluster.

Key material is never displayed in the UI, returned by the API, or written to logs. The only way to get it out of |morpheus| is a passphrase-protected export file.

Where to Manage Key Providers
-----------------------------

- :menuselection:`Infrastructure --> Trust --> Key Providers` lists every provider you can see, across clusters.
- On an |hvm| cluster's detail page, the :guilabel:`Storage` tab has a :guilabel:`Key Providers` view that lists the providers scoped to that cluster. :guilabel:`Add` and :guilabel:`Import` are available there as well. If the cluster has no provider, the page shows *No key provider is configured for this cluster. Add one to enable disk encryption.*

Each cluster can have several providers, but **only one can be Active** at a time. New encrypted disks always use the cluster's Active provider.

.. _disk-encryption-permissions:

Permissions
-----------

.. list-table::
   :widths: 25 20 55
   :header-rows: 1

   * - Role permission
     - Access
     - Allows
   * - Key Providers (Infrastructure)
     - Read
     - View provider metadata, status, and key versions.
   * - Key Providers (Infrastructure)
     - Full
     - Create, edit, export, confirm, rotate, disable, enable, promote, import, and delete providers and key versions.
   * - Disk Encryption (Provisioning)
     - Full
     - Select :guilabel:`Encrypt Disk` when provisioning or adding disks, and restore encrypted backups.

- Creating and changing providers is restricted to users in the master tenant, even with Full access.
- No access level shows key material.
- The System Admin role has Full access to both permissions by default.

**Tenants**

- Every provider belongs to the master tenant.
- A subtenant user with the Disk Encryption permission can encrypt disks only when the cluster's Active provider has :guilabel:`Visibility` set to **Public**.
- If the provider is **Private** (the default), subtenant requests fail with an error that the provider is not available to the tenant.

Provider Lifecycle
------------------

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Status
     - Meaning
   * - Pending Export
     - Just created. The first key version exists, but no disk can be encrypted until the provider is exported and the export confirmed.
   * - Exported
     - An export file was downloaded but not yet confirmed.
   * - Active
     - The cluster's current provider. New encrypted disks use its active key version.
   * - Disabled
     - Cannot encrypt new disks. Existing disks keep working, because hosts keep their KDK copies.
   * - Deleting
     - Key material has been destroyed in |morpheus|. The provider is waiting for unreachable hosts to confirm that their copies were removed.

Create a Key Provider
^^^^^^^^^^^^^^^^^^^^^

#. Navigate to :menuselection:`Infrastructure --> Trust --> Key Providers`, or to the cluster's :guilabel:`Storage` tab and its :guilabel:`Key Providers` view.
#. Click :guilabel:`Add Key Provider` (:guilabel:`Add` on the cluster page).
#. Complete the form:

   NAME
     Display name.
   DESCRIPTION
     Optional.
   CLUSTER
     The |hvm| cluster the provider serves. It cannot be changed later. The cluster must have at least one encryption-capable datastore.
   VISIBILITY
     **Private** (default) or **Public**. Set to Public to let subtenant users encrypt disks with this provider.
   REQUIRE TPM ON HOSTS
     Set at creation and cannot be changed later. In this release the setting is recorded but does not change host behavior.
   ESCROW KEY RECORDS
     Enabled by default. Keeps an encrypted copy of each volume key record in |morpheus| so that a record lost from a shared datastore can be restored. See :ref:`disk-encryption-escrow`.

#. Click :guilabel:`Save Changes`. The provider is created in **Pending Export** status, and an :guilabel:`Export Required` dialog explains the next step.

Export and Confirm (Required Before First Use)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

|morpheus| will not encrypt disks with a key that has never been backed up. A provider becomes Active only after you download its export file and confirm that you have it.

#. Open the provider's :guilabel:`Actions` menu and select :guilabel:`Export`.
#. Enter a :guilabel:`Passphrase` of at least 14 characters, enter it again in :guilabel:`Confirm Passphrase`, then click :guilabel:`Download Export`. The browser downloads a ``.mkpx`` file.
#. The :guilabel:`Confirm Export` dialog opens. Check that the :guilabel:`Export ID` matches the ``exportId`` value recorded in the downloaded file, then click :guilabel:`Confirm Export`.

The provider becomes **Active**. If the cluster already had an Active provider, that provider is set to **Disabled**, and its disks are moved to the new provider over time (see :ref:`disk-encryption-sweep`).

The export file:

- contains every non-deleted key version of the provider;
- is encrypted with AES-256-GCM under a key derived from your passphrase with Argon2;
- cannot be opened without the passphrase, which |morpheus| does not keep.

.. WARNING:: Store the export file and its passphrase somewhere safe, off the |morpheus| appliance and separate from your datastore and key-record backups. Without the export file, disks protected by this provider cannot be recovered if the appliance's database is lost. Anyone who holds the export file, its passphrase, and the disks' key records can decrypt those disks.

You can export again at any time, for example to create an extra copy. Each new export must be confirmed with its own Export ID before any new key version created since the last export becomes active.

Disable, Enable, and Promote
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Disable
  Available on an Active provider. Blocks new disk encryption on the cluster until a provider is Active again. VMs with existing encrypted disks keep running, starting, and migrating.
Enable
  Available on a Disabled provider when no other provider on the cluster is Active.
Promote
  Available on a Disabled provider. It confirms the provider's export (enter the :guilabel:`Export ID`) and makes the provider Active. The provider that is currently Active on the cluster is disabled in the same step, so there is no gap without an Active provider.

Key Versions and Rotation
-------------------------

Each provider has numbered key versions; each version is a separate KDK. Select :guilabel:`Key Versions` from the provider's :guilabel:`Actions` menu to open the versions dialog. It shows:

- each version's status;
- :guilabel:`Volumes`, the number of disks that use the version;
- :guilabel:`Backed Up`, the number of retained backups that depend on the version.

Select :guilabel:`Show deleted versions` to include deleted versions.

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Version status
     - Meaning
   * - Pending
     - Created by :guilabel:`Rotate Key` and waiting for export confirmation ("Pending Export Confirmation"). Not yet used for new disks.
   * - Active
     - Used to encrypt new disks.
   * - Retired
     - A previous version. It still unlocks the disks that use it.
   * - Deleted
     - Removed from |morpheus|.

Rotate a Key
^^^^^^^^^^^^

#. Select :guilabel:`Rotate Key` from the provider's :guilabel:`Actions` menu and confirm. A new **Pending** version is created and the provider shows **Re-export required**.
#. :guilabel:`Export` the provider again and :guilabel:`Confirm Export` with the new Export ID. The new version becomes **Active** and the previous active version becomes **Retired**.

New disks keep using the previous version until you confirm the new export.

Rotation does not re-encrypt disk data. Existing disks are rewrapped to the new version by the hourly background sweep: the same disk key, wrapped under a key derived from the new version, with no data rewrite. The VM can stay running.

To abandon a rotation, select :guilabel:`Discard` next to the pending version in the :guilabel:`Key Versions` dialog. Copies of that version in export files you already downloaded are not removed.

.. _disk-encryption-sweep:

Automatic Rewrap Sweep
^^^^^^^^^^^^^^^^^^^^^^

An hourly background task moves disks onto current keys:

- **Rotation:** disks still on a Retired version of an Active provider are rewrapped to that provider's active version.
- **Evacuation:** disks still on a Disabled provider are rewrapped to the Active provider on the same cluster. If the cluster has no Active provider, the Disabled provider's disks are left alone; the sweep never removes a disk's only unlock path.

Details:

- Each run processes up to 200 disks; the rest continue in the next hourly run.
- Disks with another key operation in progress are skipped and retried later.
- There is no manual trigger in the UI or API.
- When the sweep empties a Disabled provider, it records an audit event. The provider is not deleted automatically.

Delete a Key Version
^^^^^^^^^^^^^^^^^^^^

You can delete a Retired version once nothing depends on it. Open :guilabel:`Key Versions` and click :guilabel:`Delete` next to the version.

Deletion is refused while the version is used by any of these:

- disks;
- retained backups.

The :guilabel:`Volumes` and :guilabel:`Backed Up` columns show what still depends on a version. Pending and Active versions cannot be deleted.

After deletion, |morpheus| no longer holds the version and leaves it out of new exports. Copies on cluster hosts and in export files you downloaded earlier are **not** removed.

Delete a Key Provider
---------------------

Select :guilabel:`Delete` from the provider's :guilabel:`Actions` menu.

Deletion is refused while any of these still reference the provider, even if detached or on a stopped VM:

- disks;
- retained backups.

The error lists the dependent volumes and backups. To clear them:

- delete the disks or VMs, or let the sweep move them to another Active provider on the cluster;
- let backup retention expire, or delete the dependent backups.

When deletion proceeds:

- |morpheus| destroys its copy of every key version, which cannot be undone.
- |morpheus| tells each host to remove its copies.
- If a host is unreachable, the provider stays in **Deleting** and the removal is retried. A host that is removed from the cluster is no longer waited on.
- Deleting a cluster does not delete its key providers.

.. _disk-encryption-escrow:

Key Record Escrow
-----------------

When :guilabel:`Escrow key records` is enabled (the default), |morpheus| keeps an encrypted copy of every disk's key record. This protects against the loss of a key record file on **shared** datastores (NFS, GFS2). Escrow does not repair a record that is present but damaged.

How escrow behaves:

- A copy is captured when the disk is created or rewrapped. Disks that existed before escrow was enabled are backfilled by the daily key-record sweep.
- During the daily sweep, if a host reports that a disk's record is missing from a shared datastore, |morpheus| writes the escrowed copy back and verifies it.
- Escrow **never overwrites** an existing record. If the record on disk differs from the escrowed copy, or cannot be checked, |morpheus| raises a **Key Record Drift** alarm instead.
- Escrowed copies are never returned by the API, shown in the UI, included in provider exports, or written to logs.
- A disk's escrowed copy is removed when the disk is deleted.
- Turning escrow off on the provider deletes all of its escrowed copies, and an audit event is recorded.
- Escrow does not restore key records on local (Directory) datastores, and it does not replace backups. See :doc:`key_records_backup`.

Disaster Recovery: Import a Provider
------------------------------------

To recover encrypted disks on a new or rebuilt |morpheus| appliance, import the provider's export file.

#. Navigate to :menuselection:`Infrastructure --> Trust --> Key Providers`, or to the cluster's :guilabel:`Storage` tab and its :guilabel:`Key Providers` view, and click :guilabel:`Import`.
#. Fill in the fields:

   - :guilabel:`Export File`: the ``.mkpx`` file. The maximum size is 1 MB.
   - :guilabel:`Passphrase`: the passphrase used when the file was created.
   - :guilabel:`Cluster`: the cluster to attach the provider to.
   - :guilabel:`Name`: optional. Defaults to the name in the export file.
   - :guilabel:`Visibility`: Private or Public.

#. If the cluster already has an Active provider, select :guilabel:`Replace the cluster's active key provider (it will be disabled)`. Otherwise the import fails.
#. Click :guilabel:`Import`.

The imported file counts as the export confirmation, so the provider becomes **Active** immediately and its key versions are distributed to the cluster's hosts.

Requirements and limits:

- Importing requires Full access to Key Providers and a master-tenant user.
- A provider that already exists in |morpheus| cannot be imported a second time.

Importing restores keys only. To unlock a disk, its key record must still exist on the datastore, or be restored from a backup or escrow. See :doc:`key_records_backup` and :doc:`troubleshooting`.
