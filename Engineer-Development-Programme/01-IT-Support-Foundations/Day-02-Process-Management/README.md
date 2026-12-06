# Day 2 — Process Management Using CMD

**Status:** Completed  
**Lab type:** Personal Windows 11 learning lab  
**Scenario:** Simulated IT Support ticket — identify and verify a running process

## 1. Objective

Use Windows Command Prompt to list running processes and filter process information using a PID or image name.

## 2. Concepts learned

| Concept | Notes |
|---|---|
| Command Prompt (CMD) | Windows command-line interface. |
| `tasklist` | Displays a list of running processes. |
| PID | Process Identifier assigned to a running process. |
| Image name | Executable/process image name shown by Windows. |
| Filter | Limits command output to matching records. |
| Pipe (`\|`) | Sends the output of one command to another command. |

## 3. Commands practised

```cmd
tasklist
tasklist /?
tasklist | more
tasklist /FI "PID eq 29116"
```

Optional example filter by executable name:

```cmd
tasklist /FI "IMAGENAME eq chrome.exe"
```

## 4. Practical work performed

1. Opened Command Prompt.
2. Ran `tasklist` to view running processes.
3. Used `tasklist /?` to view command help.
4. Used `tasklist | more` to view long output page by page.
5. Filtered the process list using PID 29116.
6. Confirmed that the process was found in the command output.

## 5. Recorded observations

| Item | Result |
|---|---|
| PID checked | 29116 |
| Process found by CMD filter | Yes, according to the lab report |
| Application with highest observed CPU use | ChatGPT Classic |
| CPU usage observed | Approximately 0.9–1.4% |
| Memory usage observed | Approximately 634.75–645.5 MB |
| CMD output | Included image name, PID, session information and memory usage |

Memory and CPU values can change as applications perform different tasks. `tasklist` is not a live CPU-percentage monitor; use Task Manager for live resource usage.

## 6. Simulated company ticket

**Ticket:** INC-00125 — Identify a running application  
**Reported issue:** “The support engineer needs to identify a process and verify its process ID.”

### Investigation approach

1. Open Task Manager.
2. Locate the application.
3. Use the process details to identify its PID.
4. Run `tasklist /FI "PID eq <PID>"` in CMD.
5. Compare the returned process information with Task Manager.
6. Record the findings.

**Outcome:** Practised process identification and PID verification in a personal lab. This was a simulation, not a real company support incident.

## 7. Important technical clarification

- Task Manager can show live CPU and memory usage.
- `tasklist` lists processes and includes information such as image name, PID, session, and memory usage.
- One application may create several processes. For example, browsers commonly use multiple processes for tabs, extensions, graphics, and other tasks.
- A displayed application name may differ from its executable image name.

## 8. Interview practice

**Q1. What does `tasklist` do?**  
It displays a list of running processes on a Windows computer.

**Q2. How can you filter a process by PID?**  
Use `tasklist /FI "PID eq <PID>"`.

**Q3. Why might a browser have multiple processes?**  
It may separate tabs and browser components to support stability, security, and performance.

**Q4. Does `tasklist` show live CPU percentage?**  
No. Task Manager is a better built-in tool for viewing live CPU usage.

## 9. Reflection

**Completed:** Listing processes, reading command help, paging output, filtering by PID, and verifying a process.  
**Further practice needed:** Learn more about Windows services, process details, and safe process troubleshooting.

## 10. Next mission

Day 3 — Network Connectivity Troubleshooting using `ipconfig` and `ping`.
