# POWER SHELL

During one of my studies, I came across the following situation:

While monitoring events in a SOC, it was identified that an endpoint executed the following PowerShell command outside of business hours:

`powershell.exe -nop -w hidden -EncodedCommand ...`

## Incident Details:

- Execution outside of business hours
- User without administrative privileges
- PowerShell command running in hidden and encoded mode

There are several suspicious elements in this incident:

### EncodedCommand Explained

`powershell.exe -nop -w hidden -EncodedCommand ...`

`-nop` → Starts PowerShell without loading the user's profile.

`-w hidden` → Executes PowerShell with the window hidden.

`-EncodedCommand` → Indicates that the command is encoded using Base64.
### This code is clearly suspicious and should be investigated!

## Conclusion:

The main concern here is the potential use of payloads associated with ransomware.
If the activity occurred outside of business hours and the code is being executed in an encoded form, this is clearly suspicious behavior that should be investigated.

