# windows-atomic-detection
Network-isolated Windows endpoint instrumented with Sysmon and Wazuh SIEM for baseline profiling, MITRE ATT&CK Atomic Red Team adversary emulation, and Tier 1 alert triage.

## Windows Endpoint Detection & Atomic Red Team Triage

## Lab Overview
- **Endpoint:** Windows 10 (`DESKTOP-AKP236M`) with Sysmon (SwiftOnSecurity config) + Wazuh Agent
- **SIEM:** Wazuh Manager & Indexer (`v4.14.10`)
- **Adversary Emulation:** Invoke-AtomicRedTeam

## Incident Triage Reports

| # | Technique | Alert / Scenario | Verdict | Report |
| :--- | :--- | :--- | :--- | :--- |
| **01** | `T1059.001` / `T1047` | Encoded PowerShell via WMI & Rule 92213 (`T1105`) False Positive | BTP (`92071`) / FP (`92213`) | [View Report](./triage-report) |


## Isolation of Virtual Machine
- Removed the USB Redirector devices and the SPICE channel during VM setup so files or clipboard text cannot accidentally pass between the guest VM and the host.
- Configured the guest VM on virbr0 NAT instead of a bridged interface so it sits behind the host rather than directly on my home LAN, reducing the risk of lateral movement if anything leaks.
- Added Persistent UFW rules to /etc/ufw/before.rules dropping traffic originating from virbr0 going to the host or forwarded to private LAN.
<img width="724" height="164" alt="image" src="https://github.com/user-attachments/assets/849296cb-e3ca-495a-aa09-029e06769f24" />

  
- Made custom toggle scripts to isolate the virtual machine on and off, inserting DROP rules at the top of libvirt's firewall chains.
  
**isolate_vm_off**
```bash
#!/bin/bash
sudo iptables -D LIBVIRT_INP -i virbr0 -j DROP
sudo iptables -D LIBVIRT_FWI -i virbr0 -d 10.0.0.0/8 -j DROP
sudo iptables -D LIBVIRT_FWI -i virbr0 -d 172.16.0.0/12 -j DROP
sudo iptables -D LIBVIRT_FWI -i virbr0 -d 192.168.0.0/16 -j DROP
```

**isolate_vm_on**
```bash
#!/bin/bash
sudo iptables -I LIBVIRT_INP 1 -i virbr0 -j DROP
sudo iptables -I LIBVIRT_FWI 1 -i virbr0 -d 10.0.0.0/8 -j DROP
sudo iptables -I LIBVIRT_FWI 1 -i virbr0 -d 172.16.0.0/12 -j DROP
sudo iptables -I LIBVIRT_FWI 1 -i virbr0 -d 192.168.0.0/16 -j DROP
```
- Assigned Static IP address of 192.168.122.xx on virbr0 with external DNS 1.1.1.1 / 8.8.8.8 so the VM doesn't depend on the blocked host gateway 192.168.122.1


- And of course, I did remove in the Wazuh/Pi-hole Server:
    - port 22 (SSH)
    - port 9090 (Cockpit)
    - ports 1514 and 1515 (Wazuh agents) from LAN, so they are only routed through Tailscale
- Leaving only port 443 for Wazuh Dashboard and port 53 (DNS) for Pi-hole open on LAN, reducing the risk of any compromised devices on LAN reaching the Wazuh/Pi-hole server.

  
  **Update**: Later removed port 443 and dhcpv6-client from LAN too, only port 53 (which Pi-hole uses) stays open locally now, and everything else goes through Tailscale.`
<img width="1020" height="815" alt="screenshot_20261219_134034-annotated" src="https://github.com/user-attachments/assets/4b6c65f9-302b-4739-8567-3c52de7aeab9" />


  
- Tailscale Configuration
    - Logged into Tailscale via QR code so no personal credentials or browser cookies are saved inside the VM.
    - Tagged the Windows VM and Wazuh server separately so my personal Tailscale account and host machines aren't visible inside the VM.
      <img width="1119" height="158" alt="screenshot_20261129_142712-annotated" src="https://github.com/user-attachments/assets/90f42dce-848d-42b6-9cd0-19736ea4f4fe" />
      <img width="1186" height="616" alt="screenshot_20261129_143736-annotated" src="https://github.com/user-attachments/assets/42fd3ab3-a688-4254-95b0-d27f6bc11c72" />

    - Set Tailscale firewall rules (ACLs) so the VM can only send logs to Wazuh on ports 1514 and 1515, blocking SSH, the Wazuh Web dashboard, while leaving ICMP ping open for connectivity checks.
    - Renamed the Tailnet name so my personal email address does not show up inside the Windows VM on the taskbar tray icon of Tailscale.
    <img width="352" height="377" alt="screenshot_20261129_143303-annotated" src="https://github.com/user-attachments/assets/885e5985-6584-4ccf-b964-21641c1ec922" />
    
    **I named it misfortune-happens cause I'm gonna be sad if Atomic Red leaks to my local host machine.**
  
    - Verified isolation from inside the VM by pinging the host (`192.168.122.1`) and local Wazuh LAN IP (`192.168.0.198`)—confirmed 100% packet loss while Wazuh agent telemetry still flowed over Tailscale.
    <img width="1185" height="619" alt="image" src="https://github.com/user-attachments/assets/95495a44-5d82-4aa1-a846-48deab5895b4" />
<img width="1185" height="618" alt="screenshot_20261130_102510-annotated" src="https://github.com/user-attachments/assets/4324b1a9-2974-42dc-bd07-fbe813ad039b" />


