# AD FS Certificate Renewal Toolkit

A small Python CLI for inventorying and rotating certificates on a Windows Server AD FS farm. It's read-only by default: anything that changes a certificate needs `--apply`.

[![Python checks](https://github.com/Jmiller47904/ADFS-CERT-RENEWAL-PYSCRIPT/actions/workflows/python.yml/badge.svg)](https://github.com/Jmiller47904/ADFS-CERT-RENEWAL-PYSCRIPT/actions/workflows/python.yml)
![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB)
![Platform: Windows Server](https://img.shields.io/badge/platform-Windows%20Server-0078D6)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)

**Download:** grab [`adfs_certificates.py`](adfs_certificates.py) directly (single file, standard library only), or clone the repo.

> [!CAUTION]
> Test certificate rotation in a non-production farm first. Token-signing certificate changes can require federation partners (relying parties and claims providers) to refresh metadata. Service communication/SSL certificates normally need a publicly trusted certificate and coordinated Web Application Proxy updates; a self-signed certificate is rarely appropriate.

## Features

| Command | What it does | Changes anything? |
| --- | --- | --- |
| `inventory` | Lists AD FS certificates with type, primary flag, thumbprint, and expiry (`Get-AdfsCertificate`). | No |
| `rotate-token-signing` | Prints the `Update-AdfsCertificate -CertificateType Token-Signing -Urgent` command. | Only with `--apply` |
| `validate-ssl --thumbprint <hex>` | Checks a certificate in `Cert:\LocalMachine\My` and prints the `Set-AdfsSslCertificate` command. | Only with `--apply` |

`validate-ssl` checks that the certificate:

- exists in the Local Computer personal store,
- has a private key,
- is currently within its validity period, and
- includes the Server Authentication EKU (`1.3.6.1.5.5.7.3.1`).

It does **not** check that the certificate's DNS names include your federation service name. Confirm that yourself before applying.

The toolkit does not generate production SSL certificates; bring one from your CA.

## Requirements

- Windows Server with the AD FS PowerShell module
- Python 3.9+ (no third-party packages)
- An elevated PowerShell session on the primary AD FS server
- A current farm backup and a rollback plan

## Quickstart

```powershell
git clone https://github.com/Jmiller47904/ADFS-CERT-RENEWAL-PYSCRIPT.git
cd ADFS-CERT-RENEWAL-PYSCRIPT

# 1. Inspect the farm
py adfs_certificates.py inventory

# 2. Preview an urgent token-signing rotation (dry run)
py adfs_certificates.py rotate-token-signing

# 3. Apply it after confirming partner metadata and monitoring are ready
py adfs_certificates.py rotate-token-signing --apply

# 4. Validate an SSL certificate, then assign it
py adfs_certificates.py validate-ssl --thumbprint THUMBPRINT
py adfs_certificates.py validate-ssl --thumbprint THUMBPRINT --apply
```

AD FS automatic certificate rollover is the preferred mechanism for token-signing and token-decrypting certificates in most environments. Urgent rotation is meant for a suspected compromise or a controlled maintenance window.

## Safety model

- Mutating commands are dry runs unless `--apply` is supplied.
- Python never reads private keys or secret material; it only calls AD FS and certificate-store cmdlets.
- PowerShell is invoked as `powershell.exe -NoProfile -NonInteractive` without `shell=True`.
- Thumbprints are normalized and must be 40 to 64 hexadecimal characters, so they can't inject PowerShell.
- PowerShell errors and exit codes propagate: the CLI exits `1` with the error on stderr, which makes it usable from scheduled tasks and other automation.

## Tests

```powershell
python -m unittest -v
```

CI runs the tests and a compile check on `windows-latest` with Python 3.12. The tests mock PowerShell, so they don't need AD FS.

## Legacy prototype files

`SSL Certificate` and `Token Signing` (no file extension) are the original prototype scripts, kept for historical context. They run changes immediately with no dry run or input validation, and `SSL Certificate` creates a self-signed certificate for a hard-coded hostname. They are not recommended. New automation should use `adfs_certificates.py`.

## Contributing

Issues and pull requests are welcome. Keep the defaults conservative: new commands that change state should be dry runs unless `--apply` is passed, validate all input before it reaches PowerShell, and come with a test that mocks `run_powershell`.

## License

No license file has been added yet. Until a license is chosen, all rights are reserved by the author.
