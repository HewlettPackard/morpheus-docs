Monitoring, Alarms, and Audit
=============================

|morpheus| checks the health of encryption keys and key records in the background. Problems are reported as cluster alarms, and key operations are recorded in the audit log.

Alarms
------

All encryption alarms are raised at **Warning** severity. They appear with the other cluster alarms (see :doc:`../alarms`) and clear on their own once the condition is resolved.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Alarm
     - Meaning and response
   * - Key Material Missing - *host* (*provider*)
     - The host is missing a KDK version that encrypted VMs need, so those VMs cannot be placed, migrated, or recovered on it. |morpheus| retries delivery automatically. If the alarm persists, check the host's agent connectivity. A variant of the same alarm says that the host's agent does not support encrypted disks; upgrade the agent in that case. See :doc:`troubleshooting`.
   * - Key Record Missing - *cluster*
     - One or more encrypted disks have no key record on their shared datastore. They cannot be unlocked on another host. If escrow is enabled, |morpheus| restores records it can, and the alarm clears for those disks. Restore any others from backup immediately; see :doc:`troubleshooting`.
   * - Key Record Drift - *cluster*
     - With escrow enabled, a disk's key record differs from its escrowed copy, or could not be checked against it. |morpheus| never overwrites an existing record. Investigate before the VM is next started on another host.
   * - Key Record Cleanup Failed - *cluster*
     - After disks were deleted, their key records or host-side secrets could not be removed for 24 hours. Their wrapped keys remain on the datastore or hosts until cleanup succeeds. Check datastore and host availability. The alarm clears after a verified cleanup.

Background Checks
-----------------

.. list-table::
   :widths: 25 15 60
   :header-rows: 1

   * - Check
     - Frequency
     - What it does
   * - KDK presence
     - Hourly, retried every 5 minutes after a failure
     - Confirms that each online host holds every required KDK file and delivers any that are missing. The check confirms that the file is present and has the right permissions.
   * - Rewrap sweep
     - Hourly, up to 200 disks per run
     - Rewraps disks from retired key versions to the active version, and moves disks off Disabled providers onto the cluster's Active provider. See :doc:`key_providers`.
   * - Key-record sweep
     - Daily
     - Lists key records on each cluster's datastores through the hosts, and then:

       - reports missing records on shared datastores;
       - restores missing records from escrow and backfills escrow copies;
       - reports drift;
       - removes orphaned records and stale host-side secrets;
       - retries failed cleanups.
   * - Cleanup retries
     - From 1 minute, doubling up to every 6 hours
     - Retries removal of key records and host secrets after a disk is deleted. The **Key Record Cleanup Failed** alarm is raised after 24 hours.

How the key-record sweep avoids false results:

- A record counts as **orphaned** (no matching disk) only after it is seen in two sweeps at least 12 hours apart. Only then is it removed. This protects records that belong to operations still in progress.
- A datastore or host that could not be listed produces no verdict, so nothing is deleted or reported missing because of a temporary outage.
- Missing-record detection covers **shared** datastores only. Records on local Directory datastores are not reported as missing.
- Clusters are still swept after their key provider is deleted, so leftover records are cleaned up.

Audit Events
------------

Key provider and disk-key operations are written to the audit log (see :doc:`/administration/logging/audit_logging`). Events are recorded under the provider's identifier, so the trail survives provider deletion. Key material is never written to the audit log.

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Event type
     - Recorded when
   * - ``keyProvider.create``
     - A provider is created.
   * - ``keyProvider.export`` / ``keyProvider.exportConfirm``
     - An export file is issued, or its export is confirmed.
   * - ``keyProvider.import``
     - A provider is imported from an export file. Failed imports are recorded too.
   * - ``keyProvider.rotate`` / ``keyProvider.discardVersion`` / ``keyProvider.deleteVersion``
     - A key version is created, a pending version is discarded, or a retired version is deleted.
   * - ``keyProvider.enable`` / ``keyProvider.disable`` / ``keyProvider.promote``
     - The provider's status changes.
   * - ``keyProvider.delete`` / ``keyProvider.deletePending`` / ``keyProvider.purge``
     - A provider is deleted. ``deletePending`` means some hosts have not yet confirmed removal of their copies; ``purge`` records removal of host copies.
   * - ``keyProvider.distribute``
     - KDK versions are delivered to hosts.
   * - ``keyProvider.volumeEncrypt`` / ``keyProvider.volumeDelete``
     - Encrypted disks are created or deleted.
   * - ``keyProvider.rewrap`` / ``keyProvider.relocate``
     - A disk is rewrapped (rotation, evacuation, or cross-cluster move), or its key record is moved.
   * - ``keyProvider.evacuated``
     - The rewrap sweep moved the last disks off a Disabled provider.
   * - ``keyProvider.recordRestore`` / ``keyProvider.recordCleanup``
     - A key record is restored from escrow, or a record is cleaned up.
   * - ``keyProvider.recordEscrowDisabled``
     - Escrow is turned off on a provider and its escrowed copies are deleted.

Performance Considerations
--------------------------

Encrypted disks are decrypted and encrypted by QEMU on the host CPU as data is read and written. The guest sees no difference.

- **CPU acceleration.** LUKS uses AES. Throughput depends heavily on hardware AES support (AES-NI on x86 processors). On a host, ``grep -m1 -o -w aes /proc/cpuinfo`` prints ``aes`` when the instruction set is exposed. Make sure it is not disabled in the BIOS.
- **Overhead scales with I/O.** The cost is host CPU time per byte transferred, so it shows most on high-throughput storage and I/O-heavy workloads. Measure representative workloads before encrypting performance-sensitive disks.
- **Background operations.** Rewraps and key-record checks touch only the small key record, never the disk data. Rotation and evacuation do not re-encrypt disks, so they add no I/O load.
- **Clones re-encrypt data.** A cloned disk gets a new key, so cloning an encrypted disk decrypts and re-encrypts all of its data on the host.

|morpheus| does not publish measured encryption overhead figures for |hvm|. Benchmark on your own hardware.
