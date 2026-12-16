
# Malware Detection

This document describes techniques and indicators that can help identify ransomware and keylogging activities.

The purpose is to understand suspicious behaviors, recognize potential security incidents, and explore basic investigation techniques in Linux environments.

---

## 1. Ransomware Detection

Ransomware can encrypt files and make their contents inaccessible to legitimate users.

### Potential Indicators

- Unexpected changes to file contents.
- Files becoming unreadable or inaccessible.
- Multiple files being modified within a short period.
- Unexpected ransom notes appearing in directories.
- Unusual processes accessing or modifying large numbers of files.

### Detection Techniques

**File Integrity Monitoring**

Monitor important files and directories for unexpected modifications.

**Process Monitoring**

Review running processes and investigate unknown applications that access many files.

**System Log Analysis**

Examine system logs for unusual activity, errors, and suspicious execution patterns.

**Endpoint Protection**

Use updated security software to identify suspicious processes and potentially malicious files.

---

## 2. Keylogger Detection

Keyloggers may monitor keyboard input and potentially expose sensitive information.

### Potential Indicators

- Unknown applications requesting keyboard monitoring permissions.
- Unexpected background processes.
- Unfamiliar scripts or executables.
- Suspicious outbound network connections.
- Unexpected automated email activity.
- Unusual application behavior.

### Detection Techniques

**Process Inspection**

Review running processes and investigate unfamiliar applications.

**Network Monitoring**

Monitor outbound connections and investigate unexpected communication with external servers.

**Startup Application Review**

Inspect applications configured to run automatically when the system starts.

**Permission Auditing**

Review applications that have access to sensitive system resources, including keyboard input.

---

## 3. Linux Investigation Commands

The following commands can help perform basic manual investigations on Linux systems.

### List Running Processes

```bash
ps aux
```

Displays currently running processes and their associated users.

### Inspect Network Connections

```bash
ss -tupn
```

Displays network sockets and associated processes when sufficient permissions are available.

### Review Active Services

```bash
systemctl --type=service --state=running
```

Lists currently active system services.

### Review Recent System Warnings

```bash
journalctl -p warning -n 50
```

Displays recent system log entries with warning priority or higher.

### Check Recently Modified Files

```bash
find /path/to/directory -type f -mmin -60
```

Lists files modified within the last 60 minutes in the specified directory.

---

## 4. Incident Response

If suspicious malware activity is identified, the following actions are recommended:

1. Isolate the affected device from the network when appropriate.
2. Notify the responsible IT or security team.
3. Preserve relevant logs and evidence.
4. Investigate suspicious processes and network activity.
5. Determine which files and systems may have been affected.
6. Remove the threat using an appropriate incident response procedure.
7. Restore affected data from verified backups when the environment is safe.

---

## 5. Detection Limitations

No single command or security tool can guarantee malware detection.

Detection effectiveness depends on:

- System configuration.
- Available monitoring information.
- Security software capabilities.
- User permissions.
- Malware behavior and execution context.

Combining endpoint protection, process monitoring, network analysis, and regular security reviews provides a stronger defensive approach.

---

## Conclusion

Understanding malware behavior is essential for identifying suspicious activities.

The ransomware and keylogger simulations developed in this project demonstrate behaviors that security professionals should monitor when investigating potential malware incidents.
