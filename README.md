# Unused Microsoft 365 License Finder

Find paid Microsoft 365 seats nobody is using, and what they cost a year. You need one CSV that the admin center already exports. No sign-in, no PowerShell, no admin consent, no install.

**Use it online:** https://tekautomations.com/unused-license-finder/?utm_source=github

![Sample results: 8 of 30 licensed users look idle](screenshot.png)

## Use it offline

1. Download `license-finder.html` and open it in a browser.
2. Drop in your CSV, or click **Try it with sample data**. `sample-active-users.csv` works too.

This copy makes no network requests. Your file stays on your computer. The online version counts visits and that the tool was used, and never uploads your file.

## Get the CSV

1. Open the [Microsoft 365 admin center](https://admin.microsoft.com/). The Reports Reader role is enough.
2. Go to Reports, then Usage, and open the Active users report for Microsoft 365.
3. Pick a 90 or 180 day period and select Export.

Seeing codes instead of names? Microsoft hides names in usage reports by default. A Global Administrator can show them under Settings, Org settings, Reports. The tool works either way.

## What it does

- Lists paid users with no activity for 30, 45, 60, 90 or 180 days
- Flags users who hold more than one full suite
- Totals the cost at US list price, December 2026. You can type in what you really pay.
- Exports the list, and copies a short summary with no names in it
- Takes several CSVs at once, one per tenant

## Before you remove a license

- Ask the manager first. People on leave look exactly like people who left.
- Shared mailboxes, meeting rooms and service accounts can look idle and still matter.
- The report covers Exchange, OneDrive, SharePoint, Teams and Viva Engage. Someone who only uses desktop Word or Excel on local files can show as idle.
- Removing a license starts the clock on deleting that mailbox and OneDrive. Check retention first.
- On an annual commitment you usually can't drop seats until renewal.

## Run it every week

Steps for a Power Automate flow that builds this list and asks each manager: https://tekautomations.com/use-cases/reclaim-unused-microsoft-365-licenses/?utm_source=github

A wrong price or a license it doesn't recognize? Open an issue.

Made by [TekAutomations](https://tekautomations.com/?utm_source=github). Not affiliated with Microsoft. MIT license.
