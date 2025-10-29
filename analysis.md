# Analysis of Nmap Results (172.16.31.27)

## Scan summary
Open ports:
- 135/tcp — msrpc
- 139/tcp — netbios-ssn
- 445/tcp — microsoft-ds
- 903/tcp — iss-console-mgr
- 2179/tcp — vmrdp

## Per-port analysis & risk
- **135 (msrpc):** Windows RPC; used for management. Risk: enumeration, lateral movement. Mitigation: patch and restrict to the management network.
- **139 (netbios-ssn):** Legacy NetBIOS file/printer sharing. Risk: info-leak, credential attacks. Mitigation: disable if unused, firewall rules.
- **445 (microsoft-ds):** SMB/CIFS. High-risk historically. Mitigation: Disable SMBv1, enforce strong authentication, and apply patches.
- **903 (iss-console-mgr):** Likely admin console. Risk: admin functionality exposure. Mitigation: find process, restrict access, use TLS/auth.
- **2179 (vmrdp):** Virtual machine remote console protocol. Risk: console access to VMs — isolate, require HTTPS/VPN and auth.

## Recommended next commands
```bash
sudo nmap -sV -p 135,139,445,903,2179 --script "smb-os-discovery,smb-enum-shares,smb-enum-users,msrpc-enum,banner" -oN nmap_detailed.txt 172.16.31.27
nc -v 172.16.31.27 2179
nc -v 172.16.31.27 903
smbclient -L //172.16.31.27 -N
rpcclient -U "" 172.16.31.27
