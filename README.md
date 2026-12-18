# Network-Scanning-using-nmap
## Introduction
- Port scanning and network mapping are foundational phases of network reconnaissance. Before any vulnerability assessment or penetration test can occur, an assessor must understand the topology of the target network and the exact services exposed to the network layer.

Nmap (Network Mapper) is an industry-standard, open-source utility used to discover hosts, open ports, running services, and operating system details. In this practical lab, Nmap is utilized to systematically map the attack surface of an authorized target to gather footprinting data required for subsequent security testing.

## Objective
- To perform comprehensive network reconnaissance against an authorized Metasploitable laboratory target. The objective is to identify live hosts, discover exposed TCP/UDP ports, enumerate service versions, and detect potential vulnerabilities using the Nmap Scripting Engine (NSE).

## LAB Environment
- VMAWARE
-  kali linux
-  nmap install in kali
-  target system (metasploitable2)

## Practical Tasks

## step1 :- perform host discovery(ping sweep)
**nmap -sn (target ip)**
<img width="723" height="336" alt="host-discovery" src="https://github.com/user-attachments/assets/7cce9923-bbfd-403f-81f2-405b4e515685" />

