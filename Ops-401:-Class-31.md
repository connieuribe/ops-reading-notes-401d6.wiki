# Malware Detection with YARA Rules
[What Are YARA Rules?](https://archerint.com/what-are-yara-rules/)

[Threat Hunting using YARA](https://www.geeksforgeeks.org/threat-hunting-using-yara/)

1. What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?
- Threat hunting is a proactive approach to identifying and minigating cyber threats that have already entered an organization's network. It involves actively searching for indicators of compromise (IOC) and signs of malicious activity that may not have been detected by traditional security measures such as antivirus software or firewalls. 
2. What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?
- String-based rules: These rules use strings of text, either as literal values or as regular expressions, to identify malware. For example, you might use a string-based rule to detect malware that contains a specific string of characters in its code.
- File metadata-based rules: These rules use metadata about the files being analyzed to identify malware. For example, you might use a file metadata-based rule to detect a particular file type or to identify files that have been created or modified within a specific time period.
- Hash-based rules: These rules use cryptographic hashes to identify malware. A cryptographic hash is a unique representation of the contents of a file, and if any part of the file changes, the hash will also change. Hash-based rules can be used to detect malware that has been modified or disguised in an attempt to evade detection.
- Network-based rules: These rules use network traffic data, such as IP addresses or ports, to identify malware. For example, you might use a network-based rule to detect malware that is communicating with a specific IP address or port.
3. How are YARA rules similar to how Anti-Virus programs detect malicious software?
- ARA rules, used in malware analysis and threat hunting, are based on pattern matching and string searches within files and memory. Similarly, AV programs use signature-based detection, comparing file hashes or patterns against a database of known malware signatures. Both approaches rely on predefined rules or signatures to identify potential threats, although AV programs typically have a larger and continuously updated signature database compared to YARA rules.