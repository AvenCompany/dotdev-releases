# DotDev releases

This repository holds **DotDev app downloads and update files only**.

It is public so the installed app can check for updates and so Matt (and others with the link) can download a signed Apple-silicon build. The DotDev **source code stays private** in [J-MSolutions/dotdev](https://github.com/J-MSolutions/dotdev).

Typical files in a GitHub release here:

- a signed `DotDev.app` installer (disk image or archive)
- `DotDev.app.tar.gz` and its `.sig` (for the in-app updater)
- `latest.json` (the updater manifest)

There is no application source in this repo. Do not open pull requests that add code.
