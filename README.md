# tailr CLI — releases

Binaries for the `tailr` command-line tool from [Tailr](https://tailr.uk): turn a CSV
of job links into a folder of tailored, one-page résumé PDFs. Requires a Tailr **Pro**
plan and an API secret (Account → API & CLI on tailr.uk).

This repository holds release binaries only (no source).

## Install

macOS / Linux:

```sh
curl -fsSL https://github.com/tailr-company/tailr-cli-releases/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/tailr-company/tailr-cli-releases/releases/latest/download/install.ps1 | iex
```

Each release includes `SHA256SUMS`; the install scripts and `tailr update` verify
the download against it before installing.
