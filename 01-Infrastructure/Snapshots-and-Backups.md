# Lab 1 — Substep 1.1.7: Snapshots and Backups

**Status:** Snapshot rollback and local-copy exercise complete on Host A. Independent-media backup and recovery testing deferred.

## What and why
Snapshots provide a point-in-time VM state for short-term rollback and depend on the underlying VM files. A separate backup copy is required for recovery from loss of the original VM. A copy on the same SSD is not protection against SSD failure. Domain controllers require supported AD-aware backup and recovery procedures.

## Dependencies and implementation
Use the powered-off VmTest01 with 2 GB RAM, 2 vCPUs, 60 GB virtual disk and LAN Segment networking.
1. VM > Snapshot > Take Snapshot: Baseline-01.
2. Open Snapshot Manager and inspect baseline.
3. Change RAM to 4096 MB.
4. Snapshot Manager > Baseline-01 > Go To; confirm rollback.
5. Verify RAM returned to 2048 MB and LAN Segment mode remains.
6. Delete the snapshot and confirm only You Are Here remains.
7. With VM powered off, copy the complete VM file set into a separate VM-Backups directory. User supplied screenshots of local folder and copied VM file listing.

## Evidence and results

![Snapshot creation, RAM change, rollback, deletion and backup file excerpts](evidence/snapshot-backup-evidence.png)

Cropped original screenshots converted to monochrome. RAM change and restoration, snapshot creation and deletion are visible. The backup listing shows configuration-related files and split virtual disk segments; file extensions are hidden, listing is partial, and completeness/checksums/restore were not independently verified.

## Important tips and deferred validation
- Delete snapshots through Snapshot Manager rather than manually deleting delta disk files.
- Keep all VMDK segments together with the VM configuration.
- Prefer backup on separate physical media; verify completeness and perform isolated recovery testing.
- Actual guest data recovery and supported AD system-state backup are deferred to deployment and disaster recovery stages.
- Substeps 1.1.5 (Virtual Storage) and 1.1.6 (Resource Allocation) were skipped as standalone exercises at user request; relevant tasks will be addressed during deployment.

**Next:** 1.2 — Active Directory Forest Design.
