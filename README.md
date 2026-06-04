# 🛡️ CVE-2026-33147: Stack-Based Buffer Overflow in Generic Mapping Tools (GMT)

<img width="1080" height="1080" alt="posterved" src="https://github.com/user-attachments/assets/04161b6b-23a2-4649-aee2-c48a48fbfb1d" />


![Project Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Course](https://img.shields.io/badge/Course-IS--825%20Vulnerability%20Exploitation%20and%20Defense-blue?style=flat-square)
![Institution](https://img.shields.io/badge/NUST-SEECS-blueviolet?style=flat-square)

This repository contains the complete implementation, environment setup, and technical analysis for the **IS-825 Vulnerability Exploitation and Defense** semester project. The project focuses on researching, simulating, and mitigating **CVE-2026-33147**—a high-severity stack-based buffer overflow discovered within the Generic Mapping Tools (GMT) suite.

For an exhaustive review of our structural analysis and technical findings, please refer to the project documentation file **k23-7709 Assignment 2 (CY5001).docx.pdf**[cite: 1].

---

## 👥 Group Members
*   **Kanwar Azlan** (579108)
*   **Werisha Abrar** (579080)
*   **Academic Institution:** National University of Sciences and Technology (NUST) – School of Electrical Engineering and Computer Science (SEECS)
*   **Project Date:** April 09, 2026

---

## 📊 Vulnerability Overview
*   **Vulnerability Name:** Stack-Based Buffer Overflow
*   **CVE ID:** CVE-2026-33147
*   **CVSS Score:** 7.8 (High Severity)
*   **Affected Software:** Generic Mapping Tools (GMT) version 6.5.0 and earlier
*   **Vulnerable Function:** `gmt_remote_dataset_id` within the `src/gmt_remote.c` source file
*   **Root Cause:** Use of the unsafe `strcpy` function without checking input string bounds when processing remote dataset requests via the `which` module. An overly long dataset ID overwrites adjacent stack memory, causing a Denial of Service (DoS) crash or potential Arbitrary Code Execution (ACE).

---

## 💻 Lab Architecture & Network Setup
To securely simulate the attack inside a local private network, we utilize a virtualized lab environment:
*   **Attacker Machine:** Kali Linux VM *(IP: 192.168.210.129)*
*   **Victim Machine:** Ubuntu VM *(IP: 192.168.210.128)*

### ⚙️ Pre-requisites & VM Configuration
1. Open **VMware** and navigate to the Network Adapter settings for both the **Kali Linux** and **Ubuntu** VMs.
2. Change the network connection profile from `NAT` to **Host-Only: A private network shared with the host** to isolate target traffic.
3. Power on both machines and verify cross-connectivity using the `ping` utility:
   ### From Kali to Ubuntu
   ping 192.168.210.128
   ### From Ubuntu to Kali
   ping 192.168.210.129

---

### 🛠️ Environment Build Process & Compilation
Follow these exact steps on the Victim Machine (Ubuntu VM) to prepare the environment and build the vulnerable software package from source.

### 1. Install Required System Dependencies
Execute the following to install necessary compilation binaries, development headers, and network libraries required by GMT:

   '''bash
   sudo apt update
   sudo apt install build-essential cmake libcurl4-gnutls-dev libnetcdf-dev gdb -y
