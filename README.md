# Vanguard AI — Desktop releases

Installers for the **Vanguard AI** desktop app. This repository holds build output
only — no source. Development happens in a private repository.

## Install

Grab the latest `.exe` from [Releases](../../releases). The app updates itself
after that.

> Windows shows a SmartScreen warning on first install: the build isn't
> code-signed yet. Choose **More info → Run anyway**. The warning fades as the
> app builds reputation.

## Why this repository is public

The desktop app checks here for updates. Reading releases from a *private* repo
would need a GitHub token shipped inside the app, where anyone could unpack and
take it — and a token that can publish releases can push code to every installed
client. A public repo is read anonymously, so the app carries no credential at
all. Only CI holds a token, and only to upload.

Releases are published automatically by the `desktop-v*` tag workflow in the
source repository.
