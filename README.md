> [!NOTE]
> Part of my [Windows 11 Order of Business](https://github.com/tenkeyful/win-11-ofb).

### Reason to write `.bat` scripts
| <div align="center">No.</div> | <div align="center">Name (click to view)</div> | <div align="center">Note</div> |
| :--- | :--- | :--- |
| 1 | [BSOD Repair](https://raw.githubusercontent.com/tenkeyful/win-11-bat/main/scripts/BSOD%20Repair.bat) | Like it or not, I do get BSOD every now and then. To fix my Windows machine, I have to search up commands on my phone, which I'm tired of doing so. Therefore, I decided to learn a little bit of Batch scripting so that I can make a simple script that automatically runs the commands in question. |
| 2 | [Internet Check](https://raw.githubusercontent.com/tenkeyful/win-11-bat/main/scripts/Internet%20Check.bat) | Same goes for when Wi-Fi in Action Center says `No internet, secured`. Most tutorials teach bullshit like `ipconfig /flushdns` (that only deletes temporarily stored DNS records for fucking god's sake 🫩), so I got the commands from [memstechtips](https://memstechtips.com/fix-slow-internet-windows-11/) whom I watch his YouTube videos frequently. |
| 3 | [blog](https://raw.githubusercontent.com/tenkeyful/win-11-bat/main/scripts/blog.bat) | I run a blog, and I'm tired of manually `Ctrl` + `R` → type C → arrow → Enter → click on Address bar → type `code .` |
| 4 | [Add-on Development](https://raw.githubusercontent.com/tenkeyful/win-11-bat/main/scripts/Add-on%20Development.bat) | I also develop add-ons, and I'm also tired of manually typing `about:addons` and `about:debugging` in the address bar. |

---
> [!IMPORTANT]
> The problem is that, well, I'm not a Windows sysadmin. Unlike JS or Cpp, I don't have an obligation to learn and use Batch scripting everyday, so inevitably I will forget how to write a `.bat` file. Below is a quick (not comprehensive) syntax reference for my future self.

Syntax:

```batch
@echo off
rem Collect the current network configuration and open the Windows network settings.
echo Collecting network configuration...
ipconfig /all
echo.
echo Opening Network Connections...
start "" ncpa.cpl
pause
```

- Without `@echo off`, CMD/Terminal displays each command before executing it.
- `pause` = Press any key to continue...
- `echo.` prints an empty line.
- `cls` clears the CMD/Terminal window.
- `rem` or `::` writes a comment. Batch scripting does not support inline comments.

```batch
set "DOWNLOADS=%USERPROFILE%\Downloads"
echo Files in: %DOWNLOADS%
dir "%DOWNLOADS%"
```

- Use the `set "variable=value"` form when assigning paths or strings. It prevents accidental trailing spaces from becoming part of the value and avoids storing the surrounding quotation marks.

```batch
set /p TARGET_DIR=Enter the full path of a folder to open in File Explorer:
if not defined TARGET_DIR (
    echo No folder path was entered.
) else if exist "%TARGET_DIR%\." (
    start "" explorer.exe "%TARGET_DIR%"
) else (
    echo Folder not found: "%TARGET_DIR%"
)
```

```batch
@echo off
setlocal EnableDelayedExpansion
set /a LOG_COUNT=0

for %%F in ("%TEMP%\*.log") do (
    if exist "%%~fF" set /a LOG_COUNT+=1
)

echo Number of log files in %TEMP%: !LOG_COUNT!
endlocal
```

```batch
set /p ANSWER=Back up your Documents folder to E:\Backups\Documents? (Y/N):
if /i "%ANSWER%"=="Y" (
    if not exist "E:\Backups\Documents" mkdir "E:\Backups\Documents"
    robocopy "%USERPROFILE%\Documents" "E:\Backups\Documents" /E /Z /R:2 /W:5 /LOG+:"%TEMP%\Documents-backup.log"
) else (
    echo Backup cancelled.
)
```

- Replace `E:` with the drive letter of your external or backup drive before running this example.
- `/i` makes a string comparison case-insensitive.
- `if` also supports comparison operators such as `EQU`, `NEQ`, `LSS`, `LEQ`, `GTR`, and `GEQ`. For example:

```batch
if %NUMBER_OF_PROCESSORS% GEQ 8 (
    echo Windows reports at least 8 logical processors.
)
```

```batch
if exist "%USERPROFILE%\Desktop\maintenance-notes.txt" (
    start "" notepad.exe "%USERPROFILE%\Desktop\maintenance-notes.txt"
) else (
    echo The maintenance-notes.txt file is not on the Desktop.
)
```

```batch
where.exe winget >nul 2>&1
if errorlevel 1 (
    echo Windows Package Manager (winget) was not found in PATH.
) else (
    echo winget is available.
)
```

- `errorlevel` is the exit code returned by the last command. For many commands, `0` indicates success and a nonzero value indicates a problem, but this is not universal. Check the program's documentation. For example, Robocopy uses codes `0` through `7` for outcomes without a copy failure; a code of `8` or higher indicates that at least one failure occurred.

```batch
@echo off
:CHECK_CONNECTION
echo Checking connectivity to 1.1.1.1...
ping -n 1 1.1.1.1 >nul
if errorlevel 1 (
    echo No reply received.
    set /p RETRY=Try the connection test again? (Y/N):
    if /i "%RETRY%"=="Y" goto CHECK_CONNECTION
    echo Exiting the network check.
    goto :EOF
)

echo The host responded to the ping test.
pause
```

- A label begins with `:`.
- `goto` jumps to that label. `goto :EOF` exits the current batch file.

```batch
for %%F in ("%USERPROFILE%\Downloads\*.msi") do (
    if exist "%%~fF" echo Installer found: %%~nxF
)
```

```batch
for %%F in ("%TEMP%\*.log") do (
    if exist "%%~fF" echo Temporary log: %%~fF
)
```

- Inside a `.bat` file, use `%%F`. At the CMD prompt, use `%F`.

```batch
@echo off
call :CHECK_WINGET
if errorlevel 1 (
    echo winget is not available.
) else (
    echo winget is available.
)
goto :EOF

:CHECK_WINGET
where.exe winget >nul 2>&1
if errorlevel 1 exit /b 1
exit /b 0
```

- `exit /b` exits the current batch script or subroutine and can return an exit code without necessarily closing the parent CMD session.

```batch
call "%~dp0scripts\Collect-SystemInfo.bat"
if errorlevel 1 (
    echo System information collection failed.
) else (
    echo System information collection completed.
)
```

```batch
@echo off
setlocal

set "REPORT_DIR=%~dp0Reports"
if not exist "%REPORT_DIR%" mkdir "%REPORT_DIR%"

systeminfo > "%REPORT_DIR%\systeminfo.txt"
if errorlevel 1 (
    echo Could not write the system information report.
) else (
    echo Report saved to "%REPORT_DIR%\systeminfo.txt"
)

endlocal
```

- `setlocal` keeps environment-variable changes local to the batch file. They are discarded when the script reaches `endlocal` or the end of the file.

It's good enough for me. I can use LLMs to help cover other Batch scripting knowledge I don't have to know, like special characters and environment variables. Batch scripts can also run CMD commands: https://www.youtube.com/watch?v=Jfvg3CS1X3A (NetworkChuck)
