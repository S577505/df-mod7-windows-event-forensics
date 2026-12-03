# Windows Event Log Forensics: Investigating Login Activity

**Module 7 – Digital Forensics**  
**Mary Jones**

## About My Project

For my final project, I wanted to do something hands-on rather than write a research paper. I've enjoyed working with forensic tools throughout this course, and I wanted to continue building those skills by investigating Windows event logs.

I decided to use Windows Event Viewer to look at failed and successful login attempts. My goal was to see what information I could find in the logs, compare the different events, and figure out what happened.

## Evidence and Tools

I found my evidence in a public GitHub repository called [EVTX-ATTACK-SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES).

I used the file `CA_4624_4625_LogonType2_LogonProc_chrome.evtx` from the Credential Access folder.

The file contained four Windows Security events from September 9, 2020.

For this investigation, I used:

- **Windows Event Viewer:** To open the evidence, review the login activity, and examine the details of each event.
- **GitHub:** To find the evidence and share my project and screenshots.
- **Microsoft Defender:** To check the downloaded file for threats before opening it.

I chose Event Viewer because it's already available in Windows, and I wanted to learn more about how useful it could be for a forensic investigation.

## What I Did

I started by opening Event Viewer on my computer and looking through the Windows Security logs. I filtered the events to find failed login attempts using Event ID 4625.

After getting familiar with how the logs worked, I went to GitHub to find a sample dataset I could investigate.

Once I found a file that contained both successful and failed login events, I downloaded it, scanned it, and opened it in Event Viewer.

The file contained four events, so I went through each one individually. I looked at the timestamps, usernames, login types, and processes to see how the events compared.

I also saved screenshots throughout the investigation to document my findings.

## What I Found

There were four events recorded on September 9, 2020, on a computer named `MSEDGEWIN10`.

| Time | Event ID | Account | What Happened |
|---|---|---|---|
| 8:18:23 AM | 4625 | IEUser | Failed login |
| 8:18:25 AM | 4624 | SYSTEM | Successful service login |
| 8:18:27 AM | 4624 | IEUser | Successful interactive login |
| 8:18:27 AM | 4624 | IEUser | Successful interactive login with an elevated token |

### The Failed Login

The first event showed that the `IEUser` account had an unsuccessful login attempt.

The failure reason was listed as an unknown username or bad password. Looking further into the details, I found the substatus code `0xC000006A`, which indicates an incorrect password.

The event also showed that the login attempt was associated with Google Chrome (`chrome.exe`) and had a Logon Type of 2, meaning an interactive login.

### The Successful Logins

A few seconds after the failed attempt, there were three successful login events.

One was for the `SYSTEM` account and involved `services.exe`. This was a Type 5 service login, which is different from an interactive user login.

The other two successful events involved the same `IEUser` account and Chrome process as the failed attempt.

What caught my attention was that one of those successful logins showed **Elevated Token: No**, while the other showed **Elevated Token: Yes**.

That meant the two successful login sessions had different elevation statuses, even though they were recorded at the same time.

### What Does This Tell Us?

The failed login and the two successful interactive logins had several details in common, including the username, process, and logon type.

This suggests the events could be related, especially since they happened only four seconds apart.

However, I couldn't determine from these four records whether anything malicious had actually occurred. I would need additional evidence to understand why the login failed initially and why one successful session had an elevated token.

## Screenshots of My Investigation

### 1. Opening the Evidence

This screenshot shows the imported EVTX file and the four events available for investigation.

![Evidence Loaded](screenshots/01%20Evidence%20Loaded.png)

### 2. Investigating the Failed Login

This event showed the failed login for IEUser, including the incorrect password status and Chrome process information.

![Failed Login](screenshots/02%20Failed%20Login.png)

### 3. Reviewing the Service Login

This screenshot shows the successful login for the SYSTEM account using Logon Type 5.

![Successful Service Login](screenshots/03%20Successful%20Service%20Login.png)

### 4. Reviewing the Successful Interactive Login

This event showed IEUser successfully logging in with an interactive login and no elevated token.

![Successful Interactive Login](screenshots/04%20Successful%20Interactive%20Login.png)

### 5. Comparing the Elevated Login

The final event showed another successful interactive login for IEUser, but this time the elevated token was enabled.

![Elevated Login](screenshots/05%20Successful%20Interactive%20Login%20Elevated.png)

## Did Everything Work?

Yes! Once I found the right evidence file, Event Viewer worked as expected.

I was able to open the file, review all four events, and compare the information to put together a timeline of what happened.

## Challenges I Ran Into

The biggest challenge was finding a dataset I could actually use.

I originally tried downloading an entire GitHub repository of Windows event logs, but my browser flagged the download as a potential threat.

Instead of trying to bypass the warning, I went through the repository and found a smaller file that contained the specific events I wanted to investigate.

Another challenge was understanding what the different login events meant. Just because the events happened close together didn't necessarily mean they were all part of the same activity.

Looking at the accounts, processes, and login types helped me understand the differences.

## Would I Recommend Event Viewer?

Yes, especially for someone who is learning digital forensics.

I liked that I could investigate the evidence using a tool that was already installed on my computer. I didn't need to learn another program just to get started.

I also liked how much information was available within each event.

For a larger investigation, I think additional tools would be helpful, especially if there were thousands of records to review.

## What I Learned

The most interesting part of this project was seeing how much information can be found in just a few Windows Security events.

Before this investigation, I wouldn't have thought much about a failed login followed by successful ones. Now I understand why it's important to look at the details instead of making assumptions based on timestamps alone.

I also learned that finding something unusual doesn't automatically mean something malicious happened.

Overall, this project gave me more experience working with forensic evidence, interpreting event logs, and documenting my findings. It was a good way to finish the course with another hands-on investigation.

## References

- [EVTX-ATTACK-SAMPLES – Original Evidence Repository](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES)
- [Microsoft Learn – Windows Security Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft Learn – Windows Security Event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
