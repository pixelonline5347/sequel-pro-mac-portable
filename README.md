<h1 align="center">Sequel Pro Mac Portable - MySQL Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat" alt="Release 2026"></p>

<p align="center"><i>Sequel Pro Mac Portable, MySQL client, SSH tunneling, database browser, Windows build</i></p>

<p align="center"><img src="./assets/cover.png" alt="Sequel Pro Mac Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://pixelonline5347.github.io/sequel-pro-mac-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance backend developer who has run Sequel Pro Mac Portable for about three years, mostly on client sites and travel days. The work is jumping into production and staging databases, checking rows, and fixing data without dragging a full dev environment along.

## Opening question

> Q: What does a normal day with Sequel Pro Mac Portable actually look like for you?

Most mornings start with the connection manager. I keep a saved connection per client, SSH tunnel already configured, so I am inside a remote database in two clicks instead of retyping host and key details. From there it is browsing tables, filtering rows, and editing the odd bad record by hand.

## On the workflow

> Q: How do you start a project or a new connection in Sequel Pro Mac Portable?
​
I add the connection under Connection Manager, set the SSH tunnel tab to the jump host and key file, then favourite it. The test button catches bad credentials before I am on a call. After that the database list loads and I pick the schema I need.

> Q: What does the middle of a working session look like?

The Table Structure and Content tabs do most of the work. I run a filtered browse, sort on an indexed column, and edit cells inline. When something looks wrong I open the Query tab and run a quick SELECT before touching anything. Nothing gets changed without reading it first.

> Q: How do you finish up and deliver?

Before I disconnect I export the table or result set as CSV or SQL dump from the export dialog, so the client has a record of what changed. Then I close the tunnel. If I edited rows I note the primary keys in the ticket, that has saved me twice.

## Hot takes

| Topic | Hot take |
| --- | --- |
| SSH tunneling | worth configuring once per client |
| Query tab | better than the table editor for anything risky |
| Saved favourites | best kept small and named by client |
| Inline cell editing | fine for one row, not for bulk fixes |
| Dump exports | always do it before you disconnect |

## Closing question

> Q: What would you tell someone starting with Sequel Pro Mac Portable today?
​
Set up one saved connection with SSH tunneling properly on day one, including the key file and remote host. Once that favourite works, every other client connection is a copy of it, and you stop losing ten minutes at the start of every session.
​
## Notes

Sequel Pro is an open source project maintained by its own contributors. Sequel Pro Mac Portable is an independent repackaging and companion build, not affiliated with or endorsed by the original Sequel Pro team or Oracle. MySQL is a trademark of Oracle Corporation.

<!-- m:cbb2aff99d -->
