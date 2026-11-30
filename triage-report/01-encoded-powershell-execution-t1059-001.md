# Triage Report: Encoded PowerShell Execution (T1059.001) & Noisy Rule 92213 (T1105)

## 1. Summary

| Field            | Details                                                                                                                                                                         |
| :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **When**         | Nov 30, 2026 @ 17:55:39.227                                                                                                                                                     |
| **Where**        | DESKTOP-AKP236M                                                                                                                                                                 |
| **Who**          | DESKTOP-AKP236M\User                                                                                                                                                            |
| **What**         | A powershell process created by WMI executed a base64 encoded command,<br>causing an executable file dropped in folder commonly used by malware                                 |
| **How**         | wmiprvse.exe created an encoded powershell process in base64<br>causing `__PSScriptPolicyTest_drjqezwl.gkt.ps1` to spawn at \AppData\Local\Temp<br>Triggering Rule 92213(T1105) |
| **Verdict**  | Alarm 1 (rule 92071) Benign True Positive <br> Alarm 2 (Rule 92213) False Positive         

## 2. Alert Trigger & Initial Investigation

- rule.id 92071 triggered first consecutively triggering rule.id 92213
-  `__PSScriptPolicyTest_*.ps1` is a legitimate, temporary diagnostic file created automatically by Windows Powershell, whenever powershell launches, it generates this small script in temporary folder.
<img width="1410" height="225" alt="2026-11-30-191506_hyprshot" src="https://github.com/user-attachments/assets/d8140a4b-6b7c-4bfa-b46e-acd85b8d9f66" />

##
<img width="1820" height="154" alt="2026-11-30-210223_hyprshot" src="https://github.com/user-attachments/assets/5d736079-1a9e-4c8b-8434-8161f7164c80" />

## 3. Process Lineage & Payload Analysis

- From Parent ProcessID: 9112
	- Parent Image: WmiPrvSE.exe
	- Process Create:
		- ProcessID: 7808
		- powershell.exe
- CommandLine = 
	`powershell.exe -NoProfile -E VwByAGkAdABlAC0ASABvAHMAdAAgADYANAA0AGIAOQBkADgANQAtAGQAMgBlADEALQA0AGQANABjAC0AOQBiADEAMgAtADYAOQBmAGMAYQA2AGQAOAAyAGMAYgA0AA==`
- I decoded it using CyberChef:
    - `Write-Host 644b9d85-d2e1-4d4c-9b12-69fca6d82cb4`
  
  I researched what the command does. The decoded command prints a unique identifier string to the screen.

**VirusTotal Hash Enrichment (powershell.exe — ProcessID: 7808, from Rule 92071)**
- MD5 :
	- 2E5A8590CF6848968FC23DE3FA1E25F1
	- 0/68 on Security Vendors
	- File Distributed by Microsoft
		- PowerShell.exe
- SHA256 :
	- 9785001B0DCF755EDDB8AF294A373C0B87B2498660F724E76C4D53F9C217C7A3
	- 0/68 on Security Vendors
	- File Distributed by Microsoft 
		- PowerShell.EXE
  <img width="1381" height="857" alt="2026-11-30-211226_hyprshot" src="https://github.com/user-attachments/assets/af98cf41-3f79-484a-8a43-d872fbff3d04" />
- IMPHASH :
	- 3D08F4848535206D772DE145804FF4B6 
	- no results/unknown on VirusTotal

## 4. MITRE ATT&CK Mapping & Verdict
- Rule 92071  **Benign True Positive (BTP)**
- MITRE ID  (`T1059.001` / `T1047`) Adversaries may abuse Powershell command and scripts for execution.
- WmiPrvSE.exe executed an encoded base64 powershell command or script
  - `powershell.exe -NoProfile -E VwByAGkAdABlAC0ASABvAHMAdAAgADYANAA0AGIAOQBkADgANQAtAGQAMgBlADEALQA0AGQANABjAC0AOQBiADEAMgAtADYAOQBmAGMAYQA2AGQAOAAyAGMAYgA0AA==`
  - which prints a unique identifier string to the screen.
- The rule detected the execution of the file, but it was a simulated shell script by us hence it is  Benign True Positive.
  
-  **Rule `92213` (`T1105`)** a **False Positive (FP)**
-   MITRE ID T1105 is Ingress Tool Transfer, avdersaries may transfer tools or other files from an external system into a compromised environment.
    - `__PSScriptPolicyTest_drjqezwl.gkt.ps1` to spawn at \AppData\Local\Temp
      triggering the rule as it thinks it came from a C2 Beacon.

## 5. Lab Cleanup
- Ran `Invoke-AtomicTest T1059.001 -TestNumbers 15 -Cleanup` on `DESKTOP-AKP236M` to restore the baseline state.
<img width="1018" height="106" alt="image" src="https://github.com/user-attachments/assets/9657b9a4-c38e-46b2-8305-f44a4f745a3d" />
