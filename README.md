# Task 1: Basic Network Scanning with Nmap

## Objective
The objective of this task is to perform a basic network scan using Nmap to identify open ports and running services on a target system.

## Tool Used
- Nmap (Network Mapper)

## Target Details
- Target IP Address: `192.168.1.0`
- Scan Type: TCP Port Scan and Service Detection

## Commands Used
```bash
nmap 192.168.1.0
nmap -sV 192.168.1.0
Scan Results

The following open ports and services were identified:

Port	Protocol	Service
21	TCP	FTP
554	TCP	RTSP
1723	TCP	PPTP
Significance of Open Ports

Port 21 (FTP): Used for file transfer; insecure if not properly configured.

Port 554 (RTSP): Used for media streaming services.

Port 1723 (PPTP): VPN protocol that is considered weak by modern security standards.

Conclusion

This task demonstrates basic network scanning using Nmap and helps identify active services and potential security risks.

