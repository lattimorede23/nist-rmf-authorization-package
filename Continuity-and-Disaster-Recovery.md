# Continuity and Disaster Recovery Plan

## 1. Environment

This plan covers TDPW-1, a fictional logistics office's standalone Windows 11 Enterprise workstation in a controlled-access facility. Staff use it to process and store sensitive operational and logistics data. The workstation has no network connection. Staff transfer files through approved encrypted removable media and print locally. The [System Security Plan](SSP.md) documents the existing environment. The backup schedule, recovery targets, and response procedures below are proposed for this exercise.

## 2. Critical systems and services

| Priority | System or service | Why it matters |
| --- | --- | --- |
| 1 | Secure workspace, power, and authorized staff access | Staff need a safe place to operate the workstation and handle sensitive records. |
| 2 | Workstation, processing software, and logistics data | These support the office's core work. Approved backup media and recovery keys are required to restore them. |
| 3 | Approved encrypted transfer media and local printer | These support authorized imports, exports, and printed output once core processing resumes. |

## 3–4. Physical and environmental risks and preventive controls

| Risk | Likely impact | Preventive or protective controls |
| --- | --- | --- |
| Power outage or surge | Interrupted processing, file corruption, or hardware damage | Use a tested UPS with surge protection and shut down safely during prolonged outages. |
| Fire or smoke | Facility closure and loss of equipment or records | Maintain alarms and extinguishers through facilities inspections. Store a backup copy in a separate approved facility. |
| Water leak or flooding | Damage to the workstation, media, and paper records | Keep equipment and records above floor level and away from plumbing where possible. Report leaks to facilities promptly. |
| Theft or unauthorized entry | Loss of equipment or exposure of sensitive data | Use the existing badge and PIN entry, access roster, CCTV, cable lock, and BitLocker. Keep removable media in locked storage. |
| HVAC failure or overheating | System shutdown or hardware failure | Keep vents clear, check room temperature, and shut down equipment if cooling fails and temperatures exceed safe limits. |

## 5. Backup strategy

The system administrator backs up work files and essential records at the end of each workday to approved hardware-encrypted removable media. The administrator maintains a known-good system image, approved application installers, and baseline configuration documentation, updating them after approved changes. Rotate two labeled media sets and keep one recent copy offline in locked storage at a separate approved facility. Log each backup and transfer under the existing two-person media-handling procedure. Keep recovery keys separately under authorized custody and verify that the recovery team can retrieve them during a disruption. Test a sample file restore monthly and a full restore to approved spare hardware quarterly. The recovery point target is the last successful workday backup. The restoration target is one business day after a safe workspace, spare hardware, and backups are available.

## 6. Business continuity in the first 24 hours

1. **First hour.** Protect personnel, evacuate when needed, and notify facilities or security. The system owner starts an incident log and assigns the system administrator to assess equipment once the area is cleared.
2. **Hours 1–4.** Identify urgent logistics deadlines, confirm the last successful backup, and determine whether approved spare hardware and a secure workspace will be available. Notify affected staff of delays through approved channels.
3. **Hours 4–24.** If the workstation is still unavailable, coordinate urgent requests by approved phone or in person. Track essential tasks on controlled paper forms in an approved secure area and mark entries for reconciliation. Share only information approved for the channel. Defer tasks that require unavailable records or secure processing. The system owner provides a status update and confirms the next shift's priorities.

## 7. Disaster recovery and return to normal operations

1. Obtain facilities clearance and verify stable power and room access. If theft or possible tampering occurred, coordinate with security before moving or reusing affected equipment.
2. Inspect the original workstation and use approved spare hardware if necessary. Restore the known-good image, apply approved offline updates, confirm that network interfaces remain disabled, and verify local access controls, logging, and BitLocker.
3. Restore data from the latest verified backup using approved encrypted media. Scan the media under the existing procedures, open representative files, and check that key records are present and readable. Record and escalate any unrecoverable changes.
4. Run a representative logistics task end to end. Verify approved file import and export and local printing. Reconcile paper records and deferred jobs so that each task is entered once.
5. Have the system owner approve the return to normal operations. Inform staff, run a fresh backup, and document downtime, data loss, and improvements for the next test.

## 8. Lessons learned

Planning for a single workstation showed how physical security and recovery depend on each other. A usable backup also requires a safe workspace, approved spare hardware, and someone authorized to retrieve the media and recovery keys. The first-day paper process keeps urgent requests visible while the workstation is down. Restoring the image and testing a real logistics task addresses a different goal: getting the office back to normal. A restore exercise would help verify that the proposed backup and recovery targets are realistic.
