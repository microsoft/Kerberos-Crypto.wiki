 # Kerberos Crypto Wiki
 
 Welcome! This wiki accompanies the [microsoft/Kerberos-Crypto](https://github.com/microsoft/Kerberos-Crypto) repository, maintained by the Windows Kerberos team. It provides guidance on managing Kerberos encryption types in Active Directory environments.
 
 ## Quick Links
 
 | Resource | Description |
 |----------|-------------|
 | [EType Calculator](https://microsoft.github.io/Kerberos-Crypto/pages/etype-calc.html) | Interactive tool for determining Kerberos etype selection |
 | [PSKerb Module](https://www.powershellgallery.com/packages/PSKerb/) | PowerShell module for Kerberos configuration |
 
 ## Documentation
 
 - **[DES in Kerberos](https://github.com/microsoft/Kerberos-Crypto/wiki/DES-in-Kerberos)** — Detection and remediation of DES cipher usage
 - **[RC4 in Kerberos](https://github.com/microsoft/Kerberos-Crypto/wiki/RC4-in-Kerberos)** — Detection, remediation, and references for RC4 deprecation
 
 ## Scripts & Tooling
 
 - [`Get-KerbEncryptionUsage.ps1`](https://github.com/microsoft/Kerberos-Crypto/blob/main/scripts/Get-KerbEncryptionUsage.ps1) — Audit ticket/session key encryption types from security event logs
 - [`List-AccountKeys.ps1`](https://github.com/microsoft/Kerberos-Crypto/blob/main/scripts/List-AccountKeys.ps1) — Enumerate account long-term key types from KDC events
 - [`PSKerb` module](https://github.com/microsoft/Kerberos-Crypto/tree/main/PSKerb) — `Get-KerbConfig` and more
 
 ## Key References
 
- [MS-KILE: Kerberos Protocol Extensions](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-kile/2a32282e-dd48-4ad9-a542-609804b02cc9)
- [MS-KILE: Supported Encryption Types](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-kile/6cfc7b50-11ed-4b4d-846d-6f08f0812919)
- [What's the deal with Kerb3961?](https://techcommunity.microsoft.com/blog/askds/whats-the-deal-with-kerb3961/4420109)
 
 ## Contributing
 
 See [CONTRIBUTING](https://github.com/microsoft/Kerberos-Crypto/blob/main/CODE_OF_CONDUCT.md) and the repo README for CLA and contribution details.