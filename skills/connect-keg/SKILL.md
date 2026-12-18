---
name: connect-keg
description: Check access to Keg Cloud when the user asks to list, choose or switch cloud machines, or troubleshoot a connection.
---

Use the Keg Cloud plugin's tools for the signed-in account. For a sign-in request, direct the user to the plugin's OAuth flow. Never request a token or pairing code.

1. Call `keg_instances`. Show the available names, status and current selection. For a list request, stop here.
2. If the user wants to select a machine, match their choice to an exact running instance. Ask which one if the choice is ambiguous. Call `keg_use` with its name.
3. Call `keg_instances` again. Confirm the selection only if it matches the requested instance. If access fails, report the cause and stop. Keep other machines untouched.

If there is no eligible machine or agent access is off, direct the user to [Keg Cloud Connect](https://cloud.runkeg.com/connect). Only the owner can enable access, choose a plan or pay. Keep workspace creation, file changes and commands out of this connection check.
