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
```bat
@echo off
title Windows Network Check
echo Checking connectivity to Cloudflare DNS...
ping -n 1 1.1.1.1
echo.
pause
```
- Without `@echo off`, CMD/Terminal displays each command before executing it.
- `pause` = Press any key to continue...
- `echo.` prints an empty line.
- `cls` clears the CMD/Terminal window.
- `rem` or `::` to write a comment, Batch scripting unfortunately doesn't support inline comment.

```bat
set "PROJECT_DIR=%USERPROFILE%\source\website"
echo Project folder: %PROJECT_DIR%
```
- Wrap `var=[STR_WITH_WHITESPACE]` in quotation marks to prevent accidental trailing spaces from becoming part of the variable value.

```bat
set /p "PROJECT_DIR=Enter the project folder path: "

if exist "%PROJECT_DIR%\." (
    echo Opening the project in VS Code...
    start "" code "%PROJECT_DIR%"
) else (
    echo That folder does not exist.
)
```

```bat
@echo off
set /a "retryCount=0"

:tryConnection
set /a "retryCount+=1"
echo Connection attempt %retryCount% of 3...
ping -n 1 1.1.1.1 >nul

if errorlevel 1 if %retryCount% lss 3 goto tryConnection

if errorlevel 1 (
    echo No response from 1.1.1.1 after 3 attempts.
) else (
    echo The host responded successfully.
)
```
- `set /a` evaluates integer arithmetic.

```bat
set /p "answer=Open the website project in VS Code? (Y/N): "

if /i "%answer%"=="Y" (
    start "" code "%USERPROFILE%\source\website"
) else (
    echo Project launch cancelled.
)
```
- `/i` makes the comparison case-insensitive.
- Look into comparison operators, I can't be bothered to write more examples.

```bat
if exist "%WINDIR%\System32\drivers\etc\hosts" (
    echo The Windows hosts file exists. Opening it in Notepad...
    notepad.exe "%WINDIR%\System32\drivers\etc\hosts"
) else (
    echo The Windows hosts file could not be found.
)
```

```bat
where.exe code >nul 2>&1

if errorlevel 1 (
    echo The VS Code command-line launcher is not available in PATH.
) else (
    echo The VS Code command-line launcher is available.
)
```
- `errorlevel`: 0 = success, nonzero = error

```bat
@echo off
:checkNetwork
echo Testing internet connectivity...
ping -n 1 1.1.1.1

echo.
set /p "answer=Run the network test again? (Y/N): "
if /i "%answer%"=="Y" goto checkNetwork

echo Network check finished.
pause
```
- A label begins with `:`.
- `goto` jumps to that label.

```bat
for %%f in ("%USERPROFILE%\Downloads\*.msi") do (
    if exist "%%~f" echo Installer found: %%~f
)
```
- Inside a .bat file, use `%%f`. In CMD, use `%f`.

```bat
for %%f in ("%TEMP%\*.log") do (
    if exist "%%~f" echo Temporary log file: %%~f
)
```

```bat
exit /b
```
- Exits the current Batch script or subroutine without necessarily closing the parent CMD session.

```bat
call another-script.bat
```

```bat
@echo off
setlocal

set "LOG_DIR=%LOCALAPPDATA%\MyUtility\Logs"
if not exist "%LOG_DIR%" mkdir "%LOG_DIR%"

echo Log files will be saved in "%LOG_DIR%".
endlocal
```
- Keep variable changes local to the script.

It's good enough for me. I can use LLMs to help cover other Batch scripting knowledge I don't have to know like special characters and environment variables. Batch scripts can also run CMD commands: [40 Windows Commands you NEED to know (in 10 Minutes)](https://www.youtube.com/watch?v=Jfvg3CS1X3A "NetworkChuck")
