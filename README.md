# certum-sign

A GitHub composite action that signs Windows files with a Certum SimplySign cloud certificate.
It uses [ssign](https://github.com/caspervg/ssign), a client for Certum's cloud signing API.
ssign is not official: Certum and Asseco do not make or support it.

The action does these steps:

1. Build ssign from a reviewed commit, with `cargo install --locked`.
2. Sign the files.
3. Optionally, run your script. ssign is then on PATH and logged in.
4. Delete the ssign login cache.
5. Check each file with `signtool verify /pa /tw`, the certificate thumbprint and the Certum timestamp issuer.

The action runs only on Windows runners.

## Usage

Put the secrets in a GitHub environment with a required reviewer, and allow only release tags.

```yaml
jobs:
  sign:
    runs-on: windows-latest
    environment: release-signing
    steps:
      - uses: caspervg/certum-sign@<commit>
        with:
          files: dist/MyApp.exe
          description: MyApp
          certum-email: ${{ secrets.CERTUM_EMAIL }}
          certum-otp: ${{ secrets.CERTUM_OTP }}
          cert-sha1: <thumbprint of your certificate>
```

Sign an Inno Setup installer and its uninstaller:

```yaml
      - uses: caspervg/certum-sign@<commit>
        with:
          files: dist/MyApp/MyApp.exe
          run: |
            iscc /DSign "/Sssign=ssign -n MyApp `$f" installer/MyApp.iss
          verify: dist/MyApp-setup.exe
          certum-email: ${{ secrets.CERTUM_EMAIL }}
          certum-otp: ${{ secrets.CERTUM_OTP }}
          cert-sha1: <thumbprint of your certificate>
```

The `.iss` file needs `SignTool=ssign` in `[Setup]`.

## Inputs

| Input | Required | Meaning |
|---|---|---|
| `files` | no | Files to sign, one path or wildcard per line. |
| `run` | no | PowerShell script that runs after signing, with ssign logged in. |
| `verify` | no | More files to check after the script. |
| `certum-email` | yes | Email of the SimplySign account. |
| `certum-otp` | yes | TOTP seed, as an `otpauth://` URI or a base32 secret. |
| `cert-sha1` | yes | Thumbprint of the signing certificate. |
| `description` | no | Program name in the signature. |
| `url` | no | URL in the signature. The default is the repository URL. |
| `ssign-repo` | no | Git repository of ssign. |
| `ssign-rev` | no | Commit of ssign to build. |

## Security

- The TOTP seed never leaves the runner. ssign sends the email and a 6-digit code to `cloudsign.webnotarius.pl`.
- Only the SHA-256 hash of each file goes to Certum. The files stay on the runner.
- The seed lets anyone sign as you. If it leaks, use "Regaining access" in the Certum portal to get a new one.

## Upgrade ssign

1. Sync the fork `caspervg/ssign` with `Le-Syl21/ssign`.
2. Review the diff from the current `ssign-rev` to the new commit.
3. Change the default of `ssign-rev` in `action.yml`.
