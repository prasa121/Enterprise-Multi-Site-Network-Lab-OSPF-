<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">

</head>

<body>

<h2>Enterprise Multi-Site Network Lab (OSPF Routing)</h2>

<img width="1912" height="876" alt="Screenshot 2026-05-07 105233" src="https://github.com/user-attachments/assets/2f4eac67-6cd1-4e4b-9995-2adb9df34369" />

<h3>Highlights</h3>
<ul>
<li>Designed a multi-site WAN connecting Colombo HQ and branch networks</li>
<li>Implemented dynamic routing using OSPF (Open Shortest Path First)</li>
<li>Configured automatic route exchange between routers using OSPF Area 0</li>
<li>Built separate LAN networks for each branch location</li>
<li>Used /30 subnet addressing for WAN point-to-point links</li>
<li>Configured router-to-router serial WAN connectivity</li>
<li>Implemented basic router and switch configurations</li>
<li>Applied device hardening using console, VTY, and enable secret passwords</li>
<li>Enabled password encryption for administrative security</li>
<li>Verified full connectivity between all branch and HQ networks using ICMP testing</li>
</ul>

<h3>Network Architecture</h3>
<ul>
<li>Topology: Multi-Site WAN</li>
<li>Core Site: Colombo HQ</li>
<li>Branch Sites: Galle and Kandy</li>
<li>WAN Links: Serial point-to-point connections using /30 subnetting</li>
<li>LAN Design: Separate subnet allocated per site</li>
</ul>

<p>
This design demonstrates dynamic routing implementation and efficient communication between geographically separated networks.
</p>

<h3>IP Addressing Structure</h3>
<ul>
<li>Galle LAN – 192.168.1.0/24</li>
<li>Colombo HQ LAN – 192.168.2.0/24</li>
<li>Kandy LAN – 192.168.3.0/24</li>
<li>Remote PC Network – 192.168.4.0/24</li>
<li>WAN Link 1 – 10.10.10.0/30</li>
<li>WAN Link 2 – 20.20.20.0/30</li>
</ul>

<h3>Core Networking Features</h3>

<h4>OSPF Dynamic Routing</h4>
<ul>
<li>Configured OSPF process across all routers</li>
<li>Implemented OSPF Area 0 backbone routing</li>
<li>Enabled automatic route learning and route propagation</li>
<li>Verified OSPF neighbor relationships using routing table validation</li>
</ul>

<h4>WAN Connectivity</h4>
<ul>
<li>Configured serial interfaces for inter-router communication</li>
<li>Applied clock rate configuration on DCE interfaces</li>
<li>Ensured stable communication across all WAN links</li>
</ul>

<h4>LAN Connectivity</h4>
<ul>
<li>Configured router LAN interfaces with default gateway functionality</li>
<li>Connected end devices through Layer 2 switches</li>
<li>Validated communication between all LAN segments</li>
</ul>

<h3>Security Features</h3>
<ul>
<li>Configured hostname identification on networking devices</li>
<li>Applied console and VTY line passwords</li>
<li>Configured enable secret password for privileged access</li>
<li>Enabled service password-encryption</li>
<li>Applied basic administrative hardening practices</li>
</ul>

<h3>Testing and Validation</h3>
<ul>
<li>Verified OSPF neighbor formation between routers</li>
<li>Validated dynamic route learning using routing table checks</li>
<li>Tested end-to-end communication using ICMP (ping)</li>
<li>Confirmed connectivity between all branch and HQ networks</li>
<li>Verified WAN and LAN interface operational status</li>
</ul>

</body>
</html>
