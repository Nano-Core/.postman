# Postman Collection Backups
[![Backup Postman Collections](https://github.com/Nano-Core/.postman/actions/workflows/backup-postman.yml/badge.svg)](https://github.com/Nano-Core/.postman/actions/workflows/backup-postman.yml)
![GitHub Release Date](https://img.shields.io/github/release-date-pre/Nano-Core/.postman)
![GitHub License](https://img.shields.io/github/license/Nano-Core/.postman)

> Postman collections backup

*** 

Automatically backs up the Postman collections to this repository once a week using the Postman API and GitHub Actions.

The workflow:
* Runs every Sunday at 02:00 UTC.
* Backs up `Nano.Lessons` and `Nano.Templates` collections.
* Commits changes only when the collections have been modified.
* Can also be triggered manually using \*\*Run workflow\*\*.

