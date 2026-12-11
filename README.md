# Custom Rshell C2 Agent Framework

A custom C++ Command & Control (C2) agent built entirely from scratch. This project serves as the post-exploitation payload to be delivered by the **Custom Win11 Defender Bypass Research Lab Pipeline**, replacing standard Meterpreter shells with a custom, modular implant.

## 🏗️ Current Architecture

The pipeline is split into two components:
1. **The Evader (Existing Pipeline):** A C Loader that handles AMSI bypassing, XOR decryption, and process injection (`VirtualAllocEx` + `CreateRemoteThread`) into a target process (e.g., `explorer.exe`).
2. **The Agent (This Repo):** A custom C++ executable that acts as the payload. It establishes a raw TCP connection back to the attacker, provides an interactive shell, and executes commands on the victim machine.

## 🚀 Current Features

- [x] **Raw Socket Connection:** Connects back to a Kali listener over TCP.
- [x] **Command Execution:** Uses `_popen()` to execute native Windows commands and capture the output.
- [x] **Stateful Navigation:** Manually handles `cd` commands using `SetCurrentDirectoryA()` so directory changes persist across commands.
- [x] **Dynamic Prompt:** Uses `GetCurrentDirectoryA()` to send a realistic PowerShell-style prompt (`PS C:\...>`) back to the attacker.
- [x] **Graceful Exit:** Supports the `exit` command to cleanly close the socket and terminate the agent.

## 🗺️ Roadmap

- [ ] **Custom Modules:** Add command cases for `screenshot`, `webcam`, and `hashdump`.
- [ ] **Weaponization:** Convert `client.exe` to raw shellcode using **Donut**.
- [ ] **Pipeline Integration:** XOR encrypt the shellcode (using the existing `encrypt.py` script) and deliver it via the C Loader.

## ⚠️ Disclaimer
This project is for **educational and authorized testing purposes only**. It was built to understand Windows API networking, process execution, and C2 architecture. Do not use against systems you do not own or have explicit permission to test.
