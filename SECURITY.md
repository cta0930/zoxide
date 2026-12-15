# Security Policy

This repository is an independently maintained fork of zoxide. Security decisions and releases for this fork are managed by @cta0930.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting for this repository. Do not report undisclosed vulnerabilities in public issues.

## Updates and review

Dependabot is configured to propose weekly Cargo and GitHub Actions updates, and GitHub security updates are enabled. These changes are reviewed before merging; updates are not merged or released automatically.

For each release, record the reviewed source commit and the signed artifact's SHA-256 digest. Review attestations apply only to the exact commit and artifact they identify; this policy does not attest that any particular revision has been reviewed.

## Windows build and signing

For a native x86-64 Windows build, install the Rust MSVC toolchain and Visual
Studio C++ build tools, then run `cargo build --release --locked --target
x86_64-pc-windows-msvc` from the reviewed checkout. The executable is
`target\x86_64-pc-windows-msvc\release\zoxide.exe`. The release workflow also
builds this target, but does not Authenticode-sign it.

To sign a built executable on Windows:

1. Transfer it securely and compare its SHA-256 hash with the hash recorded at
   the build location. Record the source commit and whether the checkout had
   uncommitted changes. A matching hash does not establish that the build is
   safe.
2. Import your PFX into the current user's Personal certificate store using
   the Windows certificate import wizard. Protect the PFX and password; do
   not commit them or enter the password on a command line. Prefer a
   non-exportable private key and follow your organization's key policy.
3. Use the Windows SDK's `signtool.exe`, the intended certificate's thumbprint,
   and an organization-approved RFC 3161 timestamp service. Replace the paths
   and values below in PowerShell. Confirm the certificate's subject and
   thumbprint independently before signing.

   ```powershell
   $exe = 'C:\path\to\zoxide.exe'
   $signtool = 'C:\path\to\Windows Kits\10\bin\x64\signtool.exe'
   $thumbprint = 'YOUR_CERTIFICATE_THUMBPRINT'
   $timestampUrl = 'https://your-approved-timestamp-service'

   & $signtool sign /fd SHA256 /tr $timestampUrl /td SHA256 /sha1 $thumbprint $exe
   if ($LASTEXITCODE -ne 0) { throw 'Signing failed' }

   & $signtool verify /pa /all /tw /v $exe
   if ($LASTEXITCODE -ne 0) { throw 'Signature verification failed' }
   $signature = Get-AuthenticodeSignature -LiteralPath $exe
   if ($signature.Status -ne 'Valid' -or
       $signature.SignerCertificate.Thumbprint -ne $thumbprint -or
       $null -eq $signature.TimeStamperCertificate) {
       throw 'Signature, signer, or timestamp verification failed'
   }
   Get-FileHash -Algorithm SHA256 -LiteralPath $exe
   ```

Record the **signed** file's SHA-256 digest and certificate identity alongside
the reviewed commit. Verify the signature and timestamp on a representative
corporate Windows machine; the certificate chain and publisher must be trusted
under its policies. Signing provides identity and integrity, not a security
assessment or a guarantee of application-control approval. Review the source,
dependencies, and behavior and perform the organization's required security
and Windows testing before making any safety attestation.
