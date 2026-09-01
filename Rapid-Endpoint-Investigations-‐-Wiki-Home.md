### Rapid Windows Endpoint Investigations - General Workflow and Configuration Walk-Through

Welcome to the rapid-endpoint-investigations wiki, clearly (and perpetually!) a work in progress! Keep scrolling for the general workflow or click a specific topic link below: 

 - [VR Offline Collector with CatScale for Linux](https://github.com/secure-cake/malware-investigations/wiki/Velociraptor-Offline-Collector-with-CatScale-for-Linux)

 - [REI Workflow - AWS Setup & Config for Offline Collector Upload](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/AWS-Setup-and-Configuration-for-VR-Offline-Collector-Upload-to-S3)

 - [Using the VT API on a Budget](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/Using-the-VirusTotal-API-on-a-Budget)

 - [VR Artifact: Windows Hashes for Executable Content in World-Writable Dirs](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/Velociraptor-Artifact:-Windows-Hashes-for-Executable-Content-in-Writeable-Directories)

 - [VR Offline Collector GPO Deployment](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/VR-Offline-Collector-GPO-Distribution)

***

This repo contains scripts and notes for performing rapid Windows/Linux endpoint "tactical triage" and investigations with Velociraptor, UAC, PowerShell and KAPE. 

First, acquire and stage the tooling: 
-  Velociraptor (download): https://docs.velociraptor.app/downloads/ (tested with 0.75.4 - Current at the time of this writeup)
-  KAPE (register, download, support the project!): https://www.kroll.com/en/insights/publications/cyber/kroll-artifact-parser-extractor-kape

Executables for KAPE Modules (download and copy to KAPE\Modules\bin\):
  -  NirSoft BrowsingHistoryView: https://www.nirsoft.net/utils/browsing_history_view.html (SAVE TO: ..KAPE\modules\bin\browsinghistoryview.exe
  -  NirSoft Browser Downloads View: https://www.nirsoft.net/utils/web_browser_downloads_view.html (SAVE TO: ..KAPE\modules\bin\browserdownloadsview.exe)
  -  ObsidianForensics Hindsight: https://github.com/obsidianforensics/hindsight (SAVE TO: ..KAPE\modules\bin\hindsight.exe)
  -  Hayabusa: https://github.com/Yamato-Security/hayabusa/releases (Install/Unzip Hayabusa, then COPY all of the installation-directory contents to a "hayabusa" directory AND rename the hayabusa-2.x.x-win-x64.exe to "hayabusa.exe": ..KAPE\modules\bin\hayabusa\)

NOTE: You will need to run the !!ToolSync module (now included in the rapid triage script) or launch Gkape and click the "sync with github" button at the bottom before running the script!

"Invoke-KAPE" PowerShell Script (download and copy to the root of your KAPE directory, e.g. C:\Tools\KAPE)
-  Invoke-KAPE: https://github.com/swisscom/Invoke-Forensics/blob/main/Invoke-Kape.ps1
  
Custom EvtxECmd Module:

  -  Download !EvtxECmd.mkape from this repo, save to your KAPE\Modules\\!Local directory

Documentation References:
 - Velociraptor: https://docs.velociraptor.app/blog/2025/2025-08-30-release-notes-0.75/
 - KAPE: https://ericzimmerman.github.io/KapeDocs/#!index.md

Other Requirements:
 - PowerShell 7.x
 - S3 with user/IAM policies, if desired for Velociraptor Offline Collector Upload (notes coming soon!)
 - Microsoft Excel (OpenOffice/LibreOffice Calc can be used for Analysis, but the scripted/consolidated output requires the Excel executable.)
    
---------------
## High-Level Workflow Steps

Acquire Artifacts {point of impact} - Using Velociraptor Offline Collector

Analyze Artifacts {start from event context} - Using KAPE and Invoke-KAPE to parse

Identify IOCs {m...i...n...d} - Filter out "normal" & focus on meaningful impact (Memory-Identity-Network-Disk)

Expand Context {find attack extents}

Contain {from attack extents}


NOTE: See the "Incident Response Capabilities Matrix Model" for more details - https://securecake.com/f/incident-response-capabilities-matrix-model---preamble?blogcategory=IRCMM

[CONTINUED on Wiki Page 2](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/REI-%E2%80%90-Wiki-Part-2-%E2%80%90-Configuration-&-Execution)


