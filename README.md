# PAExec 1.31 Download for Windows (x64)

![version](https://img.shields.io/badge/version-1.31-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-233_KB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

PAExec runs a program on a remote Windows computer without installing anything on it, using the same administrative shares that PsExec uses.

<p align="center">
  <a href="https://www.poweradmin.com/paexec" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-PAExec_1.31_%C2%B7_233_KB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download PAExec">
  </a>
</p>

| | |
|---|---|
| **Version** | 1.31 |
| **OS** | Windows 11, Windows 10, Windows Server 2016 and newer (x64) |
| **License** | Free, redistributable |
| **Size** | 233 KB |
| **SHA-256** | Published with the release assets |

## Key Features

PAExec copies itself to the remote machine through the ADMIN$ share, starts a temporary service, runs the command under the account you specify, and removes the service afterwards. Nothing is installed permanently and no agent is left behind.

The syntax is close to PsExec on purpose: `paexec \\host -u user -p pass cmd.exe`. The differences matter in practice. PAExec is redistributable, so it can ship inside a product or live on a file share without a licence review; PsExec cannot.

It accepts a list of computers, runs the same command on all of them, and returns a combined exit code. `-s` runs as the local system account, `-c` copies the executable when it is not already there, and `-d` returns without waiting for the process to finish.

The tool is one self-contained executable with no dependencies. It writes nothing to the local registry, which is why it survives on locked-down jump hosts where installing software is not an option.

Two limits are worth knowing before the first run. The remote service starts under the account you pass, so the command inherits that account's network access and can fail where a mapped drive was expected. And the temporary service is visible to endpoint protection, which sometimes blocks it even when the file itself is allowed.

The exe is portable but not invisible: endpoint protection sees the remote service creation, and some policies block it outright. Check one machine with the same policy as the fleet before scheduling a rollout.

## Works with

| | |
|---|---|
| **Operating system** | Windows 11, Windows 10, Windows Server 2016, 2019, 2022 |
| **Protocol** | SMB 445 and the ADMIN$ administrative share on the target |
| **Rights** | Local administrator on the target, or domain admin |
| **Architecture** | x64 and x86 targets; the binary runs on both |
| **Dependencies** | None — single executable |
| **Network** | File and Printer Sharing must be allowed by the target firewall |
| **Remote restrictions** | UAC remote restrictions can block local accounts; use a domain account |
| **Disk** | None on the local machine; a temporary copy is removed from the target |

## Install

1. Download `paexec_1_31.exe` and put it in a folder that is on the PATH, for example `C:\Tools`.
2. Open an elevated command prompt and run `paexec -accepteula \\host cmd.exe` to accept the EULA and open a remote shell.
3. If the target is in another domain, pass `-u DOMAIN\user -p password` before the host name.
4. Use `-c` when the remote machine does not have the executable; PAExec copies it and removes it after the run.
5. For a batch of machines, put the names in a text file and pass the file path instead of a single host.

## Silent install

```cmd
paexec -accepteula \\HOST -u DOMAIN\admin -p "<password>" -s -c cmd.exe /c "ipconfig /all > C:\temp\ip.txt"
```

There is no installer: the exe is the deployment. Copy it to a share or a jump host and call it from a script. The EULA prompt appears once per machine unless `-accepteula` is passed, which matters for unattended runs.

## Verify the download

The official page publishes a SHA-1 for each build, and the release assets here carry the SHA-256 of the 1.31 binary. Check the hash before putting the exe on a share: a 233 KB binary is exactly what a substitution attack looks like.

```powershell
Get-FileHash .\paexec_1_31.exe -Algorithm SHA256
```

## Troubleshooting

**Antivirus quarantines the exe.** Remote execution tools are flagged by behaviour, not by signature. Add an exclusion for the tool folder, or run it from a signed management host.

**Couldn't access the remote service.** The ADMIN$ share is blocked or SMB is filtered. Enable File and Printer Sharing on the target and check that port 445 is reachable.

**Logon failure for a local admin.** UAC remote restrictions strip the token for local accounts. Use a domain account, or set `LocalAccountTokenFilterPolicy` deliberately.

**Exit code 0 but no output.** The command wrote to the remote console, which is not captured. Redirect inside the remote command, as in the example above.

## FAQ

**Is PAExec a drop-in replacement for PsExec?**

For most command lines, yes. The switches are close but not identical; check `-h` before reusing a script that was written for PsExec.

**Can I redistribute it?**

Yes. The licence allows bundling with commercial and open-source products, which is the main reason it exists.

**Does it leave anything on the target?**

A temporary service and a copy of the executable, both removed after the run. If the run is interrupted, the service can remain and must be deleted manually.

**Does it work without admin rights?**

No. The remote service is created with administrative rights; a standard user cannot start it.

Copy the exe to the jump host, run it against one test machine, and confirm the temporary service disappears before rolling it out to the rest.
