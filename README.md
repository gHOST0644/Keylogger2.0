# Lab Keylogger - Hardened Build

> ⚠️ **FOR EDUCATIONAL / AUTHORIZED LAB USE ONLY**

A proof-of-concept Windows keylogger written in C# (compiled in-memory via PowerShell) with a low-level keyboard hook, active-window tracking, and a TCP exfiltration channel. Designed for red-team labs, detection engineering, and endpoint-security testing.

---

## ⚠️ Legal Disclaimer

This project is provided **strictly for educational and authorized security testing purposes**.

- Use **only** on systems you own or have **explicit written permission** to test.
- Unauthorized use of keyloggers is **illegal** in most jurisdictions and may violate computer-misuse laws (e.g., CFAA, Computer Misuse Act).
- The author assumes **no liability** for misuse, damage, or legal consequences.
- By using this software you agree that **you are solely responsible** for your actions.

---

## Overview

This tool is a **two-stage launcher**:

1. **Batch wrapper (`launcher.bat`)** — self-elevates visibility by relaunching itself hidden via a temporary VBScript, then hands off to the embedded PowerShell payload.
2. **PowerShell payload (`--hidden`)** — extracts a base64-encoded C# source block from the same file, compiles it **in memory** using `CSharpCodeProvider`, and runs the resulting assembly. Nothing is written to disk except a transient VBScript stub and a log file in `%TEMP%`.

The C# assembly installs a `WH_KEYBOARD_LL` hook, translates keypresses via `ToUnicodeEx`, tracks foreground window titles, and streams captured text to a remote listener over TCP.

---

## Features

| Feature | Description |
|---|---|
| **Low-level keyboard hook** | `SetWindowsHookEx(WH_KEYBOARD_LL)` captures global keystrokes. |
| **Unicode-aware translation** | Uses `ToUnicodeEx` + `GetKeyboardLayout` for correct characters (dead keys, layouts). |
| **Modifier awareness** | Prefixes keystrokes with `Ctrl+`, `Alt+`, `Shift+` where applicable. |
| **Named special keys** | Enter, Tab, Backspace, arrows, F1–F24, etc. are rendered as `[Enter]`, `[F5]`. |
| **Injected-key filtering** | Ignores events with `LLKHF_INJECTED` to avoid feedback loops. |
| **Duplicate suppression** | Tracks `_lastVk` to suppress auto-repeat noise. |
| **Foreground window tracking** | Logs `[WINDOW] <title>` whenever focus changes. |
| **In-memory compilation** | C# is compiled at runtime — no `.exe` on disk. |
| **Exponential backoff reconnection** | Retries TCP connection up to 6 times (2s → 30s). |
| **Hidden execution** | Launcher window disappears in ~1s; payload runs with no console. |
| **Buffered async exfiltration** | Background flusher thread batches queued keystrokes over `NetworkStream`. |

---

## Architecture

```text
launcher.bat  ──(VBScript)──►  hidden cmd  ──►  powershell --hidden
                                                    │
                                                    ▼
                                    extract base64 C# from self
                                                    │
                                                    ▼
                                    CSharpCodeProvider.CompileAssemblyFromSource
                                                    │
                                                    ▼
                                    KLog_7f3a.Start()
                                       │         │
                                       ▼         ▼
                              keyboard hook   window watcher
                                       │         │
                                       └────┬────┘
                                            ▼
                                    Queue<string> ──► Flusher thread ──► TCP stream
```

---

## Requirements

- **Windows 10 / 11** (tested against hardened Win11 builds)
- **.NET Framework 4.x** (ships with Windows)
- **PowerShell 5.1** (default on Win10/11)
- **Network listener** on the target IP/port (e.g., `nc -lvnp 4444`)
- No admin rights required (user-level hook + user-writable `%TEMP%`)

---

## Configuration

Before deploying, edit the following in the PowerShell block:

```powershell
$ip   = 'Target_IP'   # ← change to your listener IP
$port = 4444          # ← change to your listener port
```

The C# is embedded as a **base64 blob** (`$b64`). To modify the C# source, re-encode it:

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes((Get-Content .\KLog.cs -Raw)))
```

Paste the result into the `$b64` here-string.

---

## Usage

### 1. Start your listener

```bash
# Linux / macOS
nc -lvnp 4444

# or use a Python listener
python3 -c "import socket;s=socket.socket();s.bind(('0.0.0.0',4444));s.listen(1);c,_=s.accept();[print(c.recv(4096).decode(errors='replace'),end='') for _ in iter(int,1)]"
```

### 2. Update `Target_IP` / `port` in the script

Open the `.bat` and edit the two variables noted above.

### 3. Execute on the target

Double-click the `.bat`. The console window closes after ~1 second and the payload runs hidden.

### 4. Observe output

Keystrokes stream to your listener in near-real-time, e.g.:

```text
[WINDOW] Untitled - Notepad
hello world[Enter]
[WINDOW] Command Prompt
[Ctrl+c]
```

---

## Limitations

- Requires an active TCP listener — no fallback to HTTP/DNS.
- Window-title watcher polls every 500 ms (may miss rapid focus changes).
- `ToUnicodeEx` can leave a dangling dead-key state; repeated calls may duplicate accented chars.
- No persistence, no privilege escalation, no clipboard capture — deliberately minimal for lab scope.
- Breaks if `%TEMP%` is non-writable or if `wscript.exe` is blocked.

---

## Detection & Defense (Blue Team Notes)

This tool is intentionally noisy from a detection standpoint. Defenders can look for:

| Signal | Indicator |
|---|---|
| **WMI / process tree** | `cmd.exe` → `powershell.exe` with `-WindowStyle Hidden -ExecutionPolicy Bypass` |
| **VBScript launcher** | `wscript.exe` executing a `.vbs` from `%TEMP%` with random name |
| **In-memory compile** | `csc.exe` activity from PowerShell, or `Microsoft.CSharp` loaded in PS |
| **Suspicious socket** | Outbound TCP from `powershell.exe` to non-standard port |
| **Hook installation** | `SetWindowsHookEx` with `WH_KEYBOARD_LL` from a non-allowlisted process |
| **File artifacts** | `kl_*.log` in `%TEMP%`, leftover `*.vbs` if cleanup fails |
| **AMSI** | Payload will trigger AMSI if enabled — `Invoke-Expression` on extracted content |
| **Script Block Logging** | Event ID 4104 captures the full `--hidden` invocation |

**Mitigations:**

- Enable **AMSI**, **Script Block Logging**, **Constrained Language Mode**, and **AppLocker/WDAC**.
- Block `powershell.exe` `-WindowStyle Hidden` via ASR rules.
- Restrict outbound TCP from `powershell.exe` via Windows Firewall.
- Monitor `%TEMP%` for random-named `.vbs` / `.log` files.
- Use EDR with behavioral rules for low-level keyboard hooks.

> **Note on "bypasses Windows 11 security":** The claim in the original description is inaccurate as a general statement. This script relies on **living-off-the-land** techniques and **default-permissive** settings. On a properly hardened endpoint (AMSI + CLM + ASR + EDR), it will be blocked or heavily logged. It is not a universal bypass.
