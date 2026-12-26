# Forge for Windows

Forge is a command-line tool for inspecting C# source and comparing application data. Adapt distributes Windows x64 builds through this release channel. The proposed WinGet ID is `Adapt.Forge`. Use the ZIP while catalog publication is pending. The source repository is private.

## Windows x64 preview

[View the 1.0.0-rc.3 release and download](https://github.com/ErnesSmit/Forge-Release/releases/tag/v1.0.0-rc.3). The ZIP includes the .NET runtime. Read the release notes, check the file hash and follow the applicable terms before use.

The Forge launcher is unsigned. In PowerShell, check `Get-Command forge,createdump -All -ErrorAction SilentlyContinue` before installing through a package manager. Another application may already use either name.

Extract the whole ZIP to a new folder. Open PowerShell in that folder and run the local program.

~~~powershell
.\forge.exe --version
.\forge.exe support
~~~

Expect version `1.0.0-rc.3`. Keep all the files together. If Windows reports a protection warning, stop and verify the distributor. Do not disable security settings.

## Try a local comparison

In the extracted folder, compare two small, non-sensitive JSON files. This example shows which part of the data changed while keeping values out of the comparison summary.

~~~powershell
.\forge.exe compare .\expected.json .\actual.json --show-paths
~~~

For C# code, pipe a short problem description into the source review command. Use only files you are allowed to inspect.

~~~powershell
Get-Content .\issue.txt | .\forge.exe reproduce .\src --json
~~~

The source review can identify likely causes. Inspect its evidence before acting. A static finding does not prove a running application fails. The preview covers the local checks shown here. Separate runner, workshop and model features need their own prerequisites and authorisation.

### Removing a WinGet installation

WinGet 1.30.320 can remove Forge and leave the deleted package folder on your user PATH. This applies to a WinGet installation. Extracting the portable ZIP does not change PATH.

1. Before uninstalling, run `Get-Command forge.exe -All | Select-Object -ExpandProperty Source`. Record the folder containing the Forge executable under `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Adapt.Forge_…`. If there are multiple matches, identify the right copy first.
2. For a catalog installation, run `winget uninstall --id Adapt.Forge --exact --source winget`. Wait for success and confirm the recorded folder no longer exists.
3. Open **Edit environment variables for your account** in Windows. Under **User variables**, select **Path** and choose **Edit**. If the exact deleted folder is still listed, remove just that entry. Leave shared WinGet folders, other versions and the system PATH alone. If you cannot confirm the match, stop here.
4. Close and reopen PowerShell. Check that `[Environment]::GetEnvironmentVariable('Path', 'User') -split ';'` no longer lists the deleted folder. Use `Get-Command forge.exe -All -ErrorAction SilentlyContinue` to check that the removed copy is gone.

## Evaluation terms

You may download, install and use this preview free of charge for personal evaluation or internal business evaluation. You may not redistribute or resell Forge. Third-party components remain subject to their own licences, which are preserved in the `notices` folder.
