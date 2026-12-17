---
title: Business Central Server Startup Stuck in StartPending
description: Troubleshoot Business Central Server stuck in StartPending on-premises. Check SQL settings and safely investigate antivirus-related startup delays.
author: SusanneWindfeldPedersen
ms.author: solsen
ms.reviewer: solsen
ms.date: 12/16/2026
ms.topic: troubleshooting
ms.search.keywords: StartPending, slow startup, server startup, connection refused, antivirus, Microsoft Defender, assembly cache, on-premises
ai-usage: ai-assisted
---

# Troubleshoot slow Business Central Server startup

**Applies to:** Business Central on-premises.

If Business Central Server stays in `StartPending` and users can't sign in, check the server configuration before investigating antivirus scanning. Antivirus software can slow startup while the server generates assemblies, especially during the first startup after installation or an update. However, `StartPending` alone doesn't identify the cause.

## Recognize the startup symptoms

You might observe these symptoms:

- `Get-NAVServerInstance` continues to report `StartPending` instead of `Running`.
- Users can't open the Business Central web client or sign in.
- Management commands, such as `Get-NAVAppInfo`, fail with an error that includes `No connection could be made because the target machine actively refused it`.

If startup still hasn't completed after 15 to 20 minutes, investigate the delay. This interval is a troubleshooting clue, not an official timeout, an expected startup time, or proof that antivirus software caused the problem.

## Check server and SQL configuration first

Before changing antivirus settings, collect the service state and configuration. Open the Business Central Administration Shell for the installed version as an administrator, and run these commands. Replace `<ServerInstance>` with the affected server instance name.

```powershell
Get-NAVServerInstance -ServerInstance "<ServerInstance>"
Get-NAVServerConfiguration -ServerInstance "<ServerInstance>"
```

Check the following information:

- Confirm that `DatabaseServer`, `DatabaseInstance`, and `DatabaseName` identify the intended SQL Server database. For a named SQL Server instance, verify that the configured connection identifies that instance. Don't copy another environment's instance name.
- Verify that the SQL Server service is running and that the database is online and accessible to the Business Central Server service account.
- If the delay follows an update, compare the current configuration with the configuration recorded before the update.
- Review the Windows **Application** and **System** event logs for Business Central Server, SQL Server, and service startup errors.

An incorrect SQL instance setting and antivirus-related startup delays are different diagnostic paths. Correct a confirmed configuration error before testing antivirus settings. Learn more in [Configure Business Central Server](configure-server-instance.md) and [Troubleshoot SQL Server connection problems](troubleshooting-sql-server-connection-problems.md).

## Investigate antivirus scanning without changing protection

Start with protection unchanged. Record the time from starting the affected service to a successful web client sign-in.

For Microsoft Defender Antivirus, use the [performance analyzer](/defender-endpoint/tune-performance-defender-antivirus) to collect a recording while you reproduce the slow startup. Review the files, paths, and processes that account for scan time. Use this evidence to identify whether scanning of generated assemblies contributes to the delay and to locate the affected instance's assembly-cache folder. Don't assume that another instance uses the same folder.

For another antivirus product, ask your security administrator to use that product's diagnostic tools.

## Prepare for a temporary antivirus test

Only test a protection change after your security administrator approves it. Follow your organization's managed policy. Don't override policy-enforced settings. If a setting is unavailable or managed centrally, ask your security administrator to handle the test.

Run either of the following tests only on an approved, isolated, nonproduction machine. These tests are temporary diagnostic options, not default Business Central settings or recommendations for a permanent production configuration.

Test one option at a time. Compare runs with the same workload and equivalent assembly-cache starting conditions. A later startup can reuse generated assemblies, so a faster second run alone doesn't establish the cause. Restore and verify protection after each test, even if the result is inconclusive.

### Test a temporary exclusion for the assembly cache

> [!WARNING]
> A folder exclusion reduces scanning protection for the folder's contents. Use only a verified assembly-cache folder for the affected instance on an approved, isolated, nonproduction machine. Restrict write access to trusted accounts that need it. Keep **Cloud-delivered protection** on. Remove and verify removal of the test exclusion immediately after the test.

If Microsoft Defender Antivirus is active and Windows Security is available on the test machine:

1. Verify the exact generated assembly-cache folder for the affected server instance by using the diagnostic evidence. Don't exclude a parent folder, the server process, or all DLL files.
1. Open **Windows Security** > **Virus & threat protection** > **Manage settings**.
1. Under **Exclusions**, select **Add or remove exclusions** > **Add an exclusion** > **Folder**.
1. Select only the verified assembly-cache folder.
1. Repeat the startup test and record the time to a successful sign-in.
1. Select the test exclusion, select **Remove**, and verify that the exclusion is no longer listed.

Learn more about the scope and risks of exclusions in [Configure custom exclusions for Microsoft Defender Antivirus](/defender-endpoint/microsoft-defender-antivirus-exclusions-configure).

### Test cloud-delivered protection temporarily

> [!WARNING]
> Turning off cloud-delivered protection reduces protection for the entire device. Run this test only on an approved, isolated, nonproduction machine with your security administrator's approval. Microsoft recommends keeping cloud protection on. Turn it back on and verify it immediately after the test, even if the result is inconclusive.

If Microsoft Defender Antivirus is active and Windows Security is available on the test machine:

1. Confirm that you removed any exclusion added for the previous test.
1. Open **Windows Security** > **Virus & threat protection** > **Manage settings**.
1. Set **Cloud-delivered protection** to **Off**. Leave **Automatic sample submission** and **Real-time protection** unchanged.
1. Repeat the startup test and record the time to a successful sign-in.
1. Immediately set **Cloud-delivered protection** back to **On** and verify that it's on.

Cloud-delivered protection and automatic sample submission are separate settings. Don't treat this test as an instruction to turn off automatic sample submission. Learn more in [Configure cloud protection in Microsoft Defender Antivirus](/defender-endpoint/cloud-protection-configure).

## If startup remains slow

Restore all protection changes you made for testing, and verify that no test exclusion remains. Don't leave reduced protection in place as a workaround without a separate assessment by your security administrator.

If you can't stop the service normally, collect available diagnostics and contact support instead of repeatedly forcing restarts.

Record the following information for your security administrator or support contact:

- The Business Central application and platform versions, update history, and affected server instance.
- The service state, startup timestamps, and time to a successful sign-in, if sign-in succeeds.
- Relevant server configuration and event log entries.
- The antivirus product and version, diagnostic recordings, and affected assembly-cache path.
- The baseline and test results, including the workload, initial cache state, exact setting changed, and confirmation that protection was restored.

Review diagnostic files for sensitive information before sharing them through an approved support channel. A faster startup during a temporary test is evidence to investigate, not proof of a product defect or justification for a permanent exclusion.

## Related information

[Configure Business Central Server](configure-server-instance.md)  
[Business Central Server settings reference](server-instance-settings.md)  
[Troubleshoot SQL Server connection problems](troubleshooting-sql-server-connection-problems.md)  
[Troubleshooting tools and guides overview](../developer/devenv-troubleshooting-overview.md)  
[Performance analyzer for Microsoft Defender Antivirus](/defender-endpoint/tune-performance-defender-antivirus)  
