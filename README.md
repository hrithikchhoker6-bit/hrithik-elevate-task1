# 🔐 Cyber Security Internship: Task 1 - Local Network Port Scan

This repository contains the documentation for my completion of the first task of the Elevate Labs Cyber Security Internship: scanning my local network for open ports to understand network exposure.

## 1.0 Objective
The main goal was to use Nmap to identify open ports on devices within my local network. The task also required me to understand the security implications of open ports and how they relate to network reconnaissance.

## 2.0 Methodology
- **Tool Installation:** I used Nmap, which is a free and widely-used tool for network discovery.
- **IP Range Identification:** I determined my local IP range to be **[your IP range, e.g., 192.168.1.0/24]**.
- **Scanning Attempt:** I initially attempted a TCP SYN scan with `nmap -sS`, but faced permission errors. I then used a TCP connect scan (`nmap -sT`) on my router's IP address.
- **Results & Troubleshooting:** The scan completed, but it showed that all ports were closed. This required me to find an alternative way to confirm an open port.

## 3.0 Findings
Although the Nmap scan didn't find any open ports, I successfully confirmed the existence of a common open port. By entering my router's IP address (**[your router's IP, e.g., 192.168.1.1]**) into a web browser, I was able to access the router's login page. This proves that a web server is running and that port **80 (HTTP)** or **443 (HTTPS)** is open.

## 4.0 Analysis & Interview Questions

**What is an open port?**  
An open port is an endpoint on a device that is configured to accept incoming network connections. It means a service is actively listening for traffic on that port.

**How does Nmap perform a TCP SYN scan?**  
A TCP SYN scan is a "half-open" scan. Nmap sends a SYN packet to a port. If the port is open, the target sends a SYN/ACK packet back. Nmap then sends a RST packet to close the connection before the full TCP handshake is completed.

**What risks are associated with open ports?**  
Open ports can make a device vulnerable to attacks. An attacker can use them to find running services and exploit any vulnerabilities, potentially gaining unauthorized access.

**Explain the difference between TCP and UDP scanning.**  
TCP scanning checks for ports that use a reliable, connection-oriented protocol. UDP scanning is for connectionless protocols; it's often slower and less reliable because a lack of response can mean either the port is open or a firewall is blocking the traffic.

**How can open ports be secured?**  
Use a firewall to filter traffic, ensure software is up-to-date, and disable services that are not in use.

**What is a firewall's role regarding ports?**  
A firewall controls which traffic is allowed to pass through, blocking unwanted connections and preventing unauthorized access.

**What is a port scan and why do attackers perform it?**  
A port scan probes a server to discover which ports are open. Attackers perform this as reconnaissance to find potential entry points.

**How does Wireshark complement port scanning?**  
Wireshark is a packet analyzer that captures network traffic. It can analyze packets sent by Nmap and the responses, helping understand how the scan behaves and how the network or firewall reacts.
# hrithik-elevate-task1
Documentation for Elevate Labs Cyber Security Internship — Task 1 (Local Network Port Scan
