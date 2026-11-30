# IP Checker - Vibecoded
Dear guest, welcome to my repository! 
This one contains a small vibecoded tool to check IP addresses easily to let you just copy-paste it the verdict to your analyst note while triaging.
I would like to learn python and powershell scripting mainly used in cyber, so I try some vibecoding and try to understand what does each row mean in the program code, and why it is necessary.
Maybe it will be a bit quicker to learn this rather than doing a 100 days python course for application developers, where I can make a playable Snake or Tetris in Python.

About the tool:
- It can be used during the usual SOC L1 IP address checkup to get a quick and compact verdict about your investigated IP address
  
- IP lookup is done with the help of 3 websites: AbuseIPDB, VirusTotal and ProxyCheck.io (to see if the IP is VPN related)
  
- Works with IPv4 and IPv6 addresses, inputs are sanitized, invalid inputs are rejected

- Verdict of the IP is based on AbuseIPDB Abuse% (<=3%) and VirusTotal (<=1/90), if the verdict is higher in any cases, the note: Suspicious will be added in the last comment
  
- 2 PowerShell scripts and a Python script are in are in the pack, keep them in the same directory to let them run without an error:
  
   - APIKeys.ps: Copying the API keys to the computer's memory as variables, I didn't want any hardcoded credentials in the script. Needed to run it one time before the IP_check.ps.                           Variables will stay in the memory until the shutdown of the computer.
   - IP_check.ps: Gives a GUI to the script to be a bit more user friendly. After running it, it will require the IP address, and there will be a Run button to run the python script.
   - ip_enrich.py: This is the thing doing the whole stuff.
 
- The end product will look like this, and the last row can be inserted to the analyst note:

A Clean IP (IPv6)

[AbuseIPDB]
  Abuse confidence : 0%
  Reports          : 0 from 0 reporters (last 90d)
  Last reported    : -
  ISP / Domain     : Vodafone Broadband / vodafone.com
  Usage type       : Fixed Line ISP
  Country          : GB
  Tor / Whitelisted: False / False

[VirusTotal]
  Detections       : 0 malicious, 0 suspicious, 0 harmless, 92 undetected (of 92 engines)
  Reputation       : 0
  AS owner         : Vodafone Limited (AS5378)
  Network / Country: 2a0a:ef40:800::/37 / GB
  Tags             : -
  Last analysis    : -

[proxycheck.io]
  Proxy / VPN      : no  (type: Residential)
  Risk score       : 0/100
  Provider / ASN   : Vodafone Limited / AS5378
  Location         : Ipswich, England, United Kingdom
  Last seen        : -

2a0a:ef40:f31:2e01:2d5b:1ea2:dd08:2839 - Vodafone Broadband - GB - Clean

---------------------------------------------------------------------------------------------------------------------

Malicious IP

[AbuseIPDB]
  Abuse confidence : 100%
  Reports          : 669 from 275 reporters (last 90d)
  Last reported    : 2026-11-26T06:39:26+00:00
  ISP / Domain     : TECHOFF SRV LIMITED / dmzhost.co
  Usage type       : Data Center/Web Hosting/Transit
  Country          : NL
  Tor / Whitelisted: False / False

[VirusTotal]
  Detections       : 10 malicious, 3 suspicious, 50 harmless, 29 undetected (of 92 engines)
  Reputation       : -2
  AS owner         : Techoff Srv Limited (AS48090)
  Network / Country: 93.123.109.0/24 / BG
  Tags             : -
  Last analysis    : 2026-11-08 15:59 UTC

[proxycheck.io]
  Proxy / VPN      : no  (type: Business)
  Risk score       : 0/100
  Provider / ASN   : TECHOFF SRV LIMITED / AS48090
  Location         : Andorra la Vella, Andorra la Vella, Andorra
  Last seen        : -

93.123.109.152 - TECHOFF SRV LIMITED - NL - Malicious (AbuseIPDB: 100%, VT: 10/92)

---------------------------------------------------------------------------------------------------------------------

VPN IP - Not Malicious

[AbuseIPDB]
  Abuse confidence : 0%
  Reports          : 0 from 0 reporters (last 90d)
  Last reported    : -
  ISP / Domain     : Packethub S.A. / packethub.net
  Usage type       : Data Center/Web Hosting/Transit
  Country          : GB
  Tor / Whitelisted: False / False

[VirusTotal]
  Detections       : 0 malicious, 0 suspicious, 0 harmless, 92 undetected (of 92 engines)
  Reputation       : 0
  AS owner         : PacketHub S.A. (AS136787)
  Network / Country: 46.183.110.0/23 / DE
  Tags             : -
  Last analysis    : 2024-11-30 12:47 UTC

[proxycheck.io]
  Proxy / VPN      : yes  (type: VPN)
  Risk score       : 66/100
  Provider / ASN   : PacketHub S.A. / AS136787
  Location         : Hampton Wick, England, United Kingdom
  Last seen        : -

46.183.111.144 - Packethub S.A. - GB - Clean - VPN

