# Windows Security Log Investigation

## Objective

Investigate simulated Windows Security Event log records to identify suspicious authentication, privileged activity, account creation, and audit-log changes. Correlate events into a timeline and assess whether the activity may indicate account compromise.

## Environment
- Controlled cybersecurity learning exercise using a simulated Windows Security log export
- Linux terminal for reviewing the exported text file
- Tools: `cat`, `grep`, `sort`, and `uniq`
- Evidence files: `windows-events.log` and `findings.md`

This is a log-analysis exercise; it does not represent access to or investigation of a live Windows host.

## Commands & Evidence
1. Review the supplied event records and identify the fields available for correlation: timestamp, Event ID, account, source IP, logon type, and account-creation or audit-log action.
2. Filter and count Event IDs to understand which event types appear in the sample.
3. Correlate authentication events by account, source IP, and timestamp.
4. Build a timeline connecting failed logons, successful logon, privilege assignment, account creation, subsequent account use, and audit-log clearing.
5. Separate observed log evidence from the possible explanations drawn from it.

Example command for counting Event IDs in the supplied log:

```bash
grep -o 'EventID=[0-9]*' windows-events.log | sort | uniq -c
```

- `grep -o` extracts each matching Event ID field.
- `sort` groups identical Event IDs together.
- `uniq -c` counts each grouped value.

This command is a reproducible analysis example; the README does not claim that every listed investigative step was performed with a separate command.

## Findings
The simulated log contains the following sequence:

- Four failed administrator logons (Event ID 4625) from `192.168.1.77` between 08:32:10 and 08:32:22 on 2026-10-03.
- A successful administrator logon (Event ID 4624) from the same source IP at 08:32:30.
- Special privileges assigned to the administrator session (Event ID 4672) at 08:33:05.
- The administrator account created `backup_admin` (Event ID 4720) at 08:36:41.
- `backup_admin` successfully logged in from `192.168.1.77` at 08:40:12.
- The Security audit log was cleared (Event ID 1102) at 08:45:51.

The close timing and shared source IP make the sequence suspicious. Together, these records are consistent with possible administrator-account compromise, creation of an additional account for continued access, and subsequent removal of audit evidence. The log alone does not establish who controlled the source IP or prove the cause of the events.

## Defensive Takeaways
- Validate the source host and account owner before concluding that the activity was malicious.
- Contain the suspected endpoint and investigate the administrator account and `backup_admin` account.
- Reset affected credentials, review privileged-group membership, and disable unauthorized accounts after preserving evidence.
- Preserve available event-log backups and investigate why the Security audit log was cleared.
- Review remote logon controls and alert on repeated failed logons followed by success, unexpected privileged logons, new account creation, and Event ID 1102.
- Correlate these events with endpoint, network, and centralized logging data to establish scope and impact.

## Project Files

- `windows-events.log` — Simulated Windows Security Event records used as investigation evidence.
- `findings.md` — Detailed findings, event timeline, and analyst conclusion.

## Limitations
This project uses simulated security logs in a controlled learning environment. No real system was attacked or accessed. The source IP and event sequence are part of the sample data and should not be treated as evidence of a real incident.

## Continue Learning with Better Hacker

Explore the related free beginner lesson and hands-on practice:

[Active Directory lesson](https://betterhacker.org/#active-directory-lesson) · [Defensive Security practice](https://betterhacker.org/#practice-defensive-security)

## Portfolio Link

[View the Leonard Apacanis Cybersecurity Portfolio](https://leonapacanis725-web.github.io/leonard-portfolio/) for the project overview and related investigation write-ups.
