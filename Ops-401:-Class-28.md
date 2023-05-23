# Log Clearing
[Log Tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)
[NIST SP800-154 Guide to Data-Centric Threat Modeling](https://csrc.nist.gov/publications/detail/sp/800-154/draft#pubs-abstract-header)

1. Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
- An attacker may want to clear log files to hide their unauthorized access or malicious activities. Log files may also want to be clear because they may contain record of user activities, they might try to clear log files to cover their tracks and minimize the change of being discovered. 
2. What are three methods by which you can clear logs in a Windows system?
- One way is to use the clearlogs.exe file
> clearlogs.exe -sec
and
> Meterpreter > clearev
3. What are the four steps in the process of covering your tracks.
- Disable auditing
- Clearing logs
- Modifying logs
- Erasing command history