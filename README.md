# tailr CLI — releases

Binaries for `tailr`, the command-line tool from [Tailr](https://tailr.uk). It
turns a spreadsheet, CSV or JSON file of job links into a folder of tailored,
one-page résumé PDFs, up to 50 in one run, in the design you saved on tailr.uk.
It also makes one résumé or a cover letter for a single job, from a link or the
job description. In a terminal, `tailr` opens a full-screen app; every command
also works in scripts. Requires a Tailr **Pro** plan.

This repository holds release binaries only (no source).

## Install

macOS / Linux:

```sh
curl -fsSL https://tailr.uk/cli/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://tailr.uk/cli/install.ps1 | iex
```

Then run `tailr`. The first time, it signs you in through your browser: approve
the code it shows on tailr.uk. There's nothing to copy or paste. Update later with
`tailr update`.

The short URLs redirect to `install.sh` / `install.ps1` in the
[latest release](https://github.com/tailr-company/tailr-cli-releases/releases/latest).
Each release includes `SHA256SUMS`, and the install scripts and `tailr update`
verify every download against it before installing.

| Asset | Platform |
|---|---|
| `tailr-aarch64-apple-darwin.tar.gz` | macOS, Apple silicon |
| `tailr-x86_64-apple-darwin.tar.gz` | macOS, Intel |
| `tailr-x86_64-unknown-linux-gnu.tar.gz` | Linux x86-64 |
| `tailr-x86_64-pc-windows-msvc.zip` | Windows x86-64 |

The binaries aren't code-signed yet. If you download one by hand, Windows
SmartScreen may ask you to choose *More info → Run anyway*. On a Mac, run
`xattr -d com.apple.quarantine ./tailr` once.

## Guide

Commands, the jobs-file format, scripting with `--json`, limits and
troubleshooting: **https://tailr.uk/cli**

Questions: help@tailr.uk
