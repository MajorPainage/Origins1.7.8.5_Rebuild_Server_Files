# DayZ Origins 1.7.8.5 — Part 3: Hosting Your Own Server in 2026

**Recording script and technical tutorial · v1 · 6 December 2026**  
**Status:** playable server demonstrated; persistence after a restart still pending manual testing.

## 0. Before recording (off camera)

- Preserve the working VM: exit the client, shut down Arma and then MariaDB gracefully; take a snapshot with Windows powered off (`ORIGINS_1785_MARIADB_WORKING_20261206`). Do not restore or overwrite this installation.
- To record from scratch, use an independent copy or an earlier snapshot with the working client (parts 1 and 2). If using a clone, do not run two servers simultaneously on the same ports within the same Windows instance.
- Save the CMD scripts and configuration files from the working installation separately. Compare them with this guide: the exact latest versions were not attached, so the script reconstructs the launcher from our last proposed version and the confirmed paths.
- Before publishing, test persistence (chapter 9). Also run `SELECT VERSION();` to publish the exact MariaDB patch version; the branch used is 10.11, and 10.11.20 was the proposed version.
- Do not record real passwords, Steam identifiers or personal data. Demonstration passwords must be exclusive to the VM; hide them when they appear in the INI file, initialization command or CREATE USER statement. Do not share the configured HiveExt.ini file.

**Proposed format:** 25–35 minutes after editing (an estimate, not a measured duration), Catalan narration and English subtitles, as in the two previous parts. All commands are intended for Command Prompt (CMD), not PowerShell. There is no need to reproduce the errors live: screenshots from the investigation can be inserted during editing.

## 1. Introduction and requirements

**Show:** a clip of the game running locally, then return to the clean desktop.

**Narration:** “In the previous two videos, we prepared the client. Today we will create our own private, entirely local Origins server. We will not need any web service or an old MySQL installation: we will use MariaDB in ZIP format. The client, dedicated server and database will all run within the same Windows installation.”

Requirements:
- Windows 10 x64, with legally installed Steam copies of Arma 2 and Arma 2 OA and a working Origins 1.7.8.5 client. The server in the successful test reported Arma 2 OA 1.64.
- PBO Manager, already installed during the client tutorial.
- Original Origins files: https://archive.org/details/day-z-origins-1.7.8.5
- Client repository: https://github.com/xbelanch/Origins1.7.8.5_Rebuild_Client_Files
- Server repository: https://github.com/xbelanch/Origins1.7.8.5_Rebuild_Server_Files
- MariaDB 10.11, Windows x86_64, ZIP: https://mariadb.org/download/
- Visual C++ 2010 SP1 x86 and, to reproduce the working environment, 2008 SP1 x86. Do not forward ports on the router or use this setup as a public server. Windows 10 and legacy runtimes have support limitations.

## 2. The dependency that cost us an entire afternoon

**Show:** the official Microsoft page; download `vcredist_x86.exe` and install it.

- **2010 SP1 x86, essential according to our diagnosis:** https://www.microsoft.com/en-us/download/details.aspx?id=26999 (KB2565063).
- 2008 SP1 x86: https://www.microsoft.com/en-us/download/details.aspx?id=26368 (installed before the successful test; its necessity has not been demonstrated). To reproduce the environment exactly, install this package too. Keep any modern redistributables already installed by Steam or MariaDB.

Check in CMD:

```bat
dir C:\Windows\SysWOW64\MSVCP100.dll
dir C:\Windows\SysWOW64\MSVCR100.dll
```

**Narration:** “Arma and HiveExt are 32-bit applications. Even though Windows is 64-bit, we need the 2010 x86 runtime. Modern redistributables do not replace it. Without these two DLLs, the server could start, but the client could not verify the player's data.”

**Checkpoint:** both DLLs exist; restart Windows if the installer requests it. Do not download individual DLLs from unknown websites.

## 3. MariaDB Portable: extract, initialize and start

**Show:** on the MariaDB website, select the 10.11 branch and the x86_64 ZIP package (10.11.20 was the intended candidate; verify the version you used). No MSI or services.

Create `C:\OriginsServer` and extract the ZIP into `C:\OriginsServer\MariaDB`, so that `bin\mariadbd.exe` is directly beneath that directory.

CMD:

```bat
cd /d C:\OriginsServer\MariaDB
bin\mariadb-install-db.exe --datadir=C:\OriginsServer\MariaDB\data --port=3306 --password=CHANGE_ROOT_PASSWORD
```

Replace the placeholder with a new password. To avoid CMD and INI issues during the demonstration, use a long alphanumeric password; do not reuse any personal password. Perform this step only once, on a fresh data directory, off camera if secrets are involved. Do not add `--service` or `--allow-remote-root-access`.

Create `C:\OriginsServer\Start_Database.cmd` with Notepad (Save as type: All files):

```bat
@echo off
title Origins - MariaDB Server
cd /d "%~dp0MariaDB" || exit /b 1
bin\mariadbd.exe --defaults-file="%~dp0MariaDB\data\my.ini" --bind-address=127.0.0.1 --console
pause
```

Double-click it. Wait for `ready for connections`. Do not close this window while playing. If port 3306 is already in use, stop and identify the process; do not kill another database engine or reuse an unrelated database.

Open a second CMD window:

```bat
cd /d C:\OriginsServer\MariaDB
bin\mariadb.exe -h 127.0.0.1 -P 3306 -u root -p
```

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'bind_address';
CREATE DATABASE IF NOT EXISTS dayz_origins CHARACTER SET utf8 COLLATE utf8_general_ci;
USE dayz_origins;
SHOW TABLES;
SELECT ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA='dayz_origins';
EXIT;
```

**Checkpoint:** the version is displayed, bind_address is `127.0.0.1`, and the new database has no tables or routines. If data or routines already exist, do not import the dump: create a fresh instance or preserve a backup before making any changes.

**Narration:** “MariaDB is the program that stores our character and the world. It only runs when we need it. There is no need for Workbench, HeidiSQL, XAMPP, PHP, Docker or WSL.”

## 4. Import only the complete dump

Download the server repository ZIP (Code → Download ZIP). Extract it into a temporary directory and copy its `SQLfile` directory to `C:\OriginsServer\SQLfile`. Confirm that `dayz_origins.sql` and the three update files are present.

**Warning:** the dump contains DROP TABLE and DROP PROCEDURE statements. Import it only once into an empty database; do not execute it every time you start the game. The four files reviewed in this conversation must not be concatenated. `update.sql` repeats existing keys, and all seven procedures in `update4.sql` are already identical to those in the complete dump. The procedure that enabled us to play does not apply the separate updates.

```bat
cd /d C:\OriginsServer\MariaDB
bin\mariadb.exe -h 127.0.0.1 -P 3306 -u root -p --default-character-set=utf8 dayz_origins < "C:\OriginsServer\SQLfile\dayz_origins.sql"
echo %ERRORLEVEL%
```

It must return 0. Do not add `--force`.

```bat
bin\mariadb.exe -h 127.0.0.1 -u root -p dayz_origins
```

```sql
SHOW TABLES;
SELECT COUNT(*) FROM object_classes;
SELECT COUNT(*) FROM object_spawns;
SELECT COUNT(*) FROM object_data;
SELECT COUNT(*) FROM character_data;
SELECT * FROM dbver;
SELECT ROUTINE_TYPE, COUNT(*) FROM information_schema.ROUTINES
WHERE ROUTINE_SCHEMA = 'dayz_origins' GROUP BY ROUTINE_TYPE;
```

Dump results before `pMain()`: 10 tables, 88 classes, 482 spawns, 212 objects, 0 characters, dbver 123, 12 procedures and 4 functions. After `pMain()`, the object count changes. Do not modify `sql_mode` or the schema in anticipation of errors.

Create a dedicated user (change its password, not the root password):

```sql
CREATE USER 'origins'@'127.0.0.1' IDENTIFIED BY 'CHANGE_ORIGINS_PASSWORD';
GRANT ALL PRIVILEGES ON dayz_origins.* TO 'origins'@'127.0.0.1';
EXIT;
```

```bat
bin\mariadb.exe -h 127.0.0.1 -u origins -p dayz_origins
```

```sql
SELECT CURRENT_USER();
SHOW TABLES;
EXIT;
```

**Checkpoint:** the origins user can access its database; there is no need to grant global privileges or use root for the game server. Do not repeat CREATE USER if the account already exists: check the existing configuration first.

## 5. Prepare an independent copy of the Arma server

**Show:** Steam → Arma 2 OA → Properties → Installed Files → Browse. Keep the client from part 2 intact.

Copy the Arma 2 OA directory to `C:\OriginsServer\Arma 2 Operation Arrowhead` (do not move it). It must contain the dedicated executable `arma2oaserver.exe`, the OA resources and the Arma 2 resources. In part 1, we created an AddOns junction to the Arma 2 folder: verify that the server copy can access those resources, either through a physical copy or a correct junction. Do not overwrite an AddOns directory that already contains files; if a junction is needed and the destination does not exist:

```bat
mklink /J "C:\OriginsServer\Arma 2 Operation Arrowhead\AddOns" "C:\Program Files (x86)\Steam\steamapps\common\Arma 2\AddOns"
```

This is only necessary if AddOns is missing. A junction points to shared data: do not copy files into it or modify the original files there. The exact server copying sequence you performed was not recorded; this is the proposed procedure to reconstruct the layout you confirmed.

Extract the server repository into the OA copy, not into Steam. Copy `@dayz_1.origins.tavi`, `MPMissions`, `Keys`, `dayz_1.origins.tavi`, `installP`, the root-level DLL files and the necessary scripts into it. Keep the original `@DayzOrigins` mod and the rebuilt `@dayzoriginsP` mod separate.

Using PBO Manager, prepare `installP\addons\origins_pack.pbo` from the `origins_pack` directory if the repository only provides source code. Run `install.cmd` from the **server repository** in the server's working directory (it copies @dayzorigins and overlays installP). Do not use a client PBO to replace a server PBO.

If the mission or `dayz_server` is provided as a source directory rather than a PBO, pack it using PBO Manager while preserving the repository's names and structure; verify that the PBO does not contain an extra directory level. If a PBO already exists, do not regenerate it unnecessarily. If the rebuild is not identical to the successful test, compare it with the working copy before recording.

Check this layout (relevant directories, not an exhaustive tree):

```text
C:\OriginsServer\
  MariaDB\bin\mariadbd.exe
  MariaDB\data\my.ini
  SQLfile\dayz_origins.sql
  BattlEye\                          (separate server directory)
  Start_Database.cmd
  originsserver_local.cmd
  Arma 2 Operation Arrowhead\
    arma2oaserver.exe
    AddOns\                         (Arma 2 resources)
    Expansion\
    @DayzOrigins\
    @dayzoriginsP\Addons\origins_pack.pbo
    @dayz_1.origins.tavi\HiveExt.dll
    @dayz_1.origins.tavi\addons\dayz_server.pbo
    DatabaseMySql.dll
    tbb.dll
    tbbmalloc.dll
    MPMissions\dayz_1.origins.tavi.pbo
    dayz_1.origins.tavi\
      HiveExt.ini
      config.cfg
      basic.cfg
```

**Checkpoint:** the DLL and PBO files must exist at these exact locations; there is no need to copy HiveExt into System32 or the client. Keep the original libraries together; do not replace DLLs with arbitrary versions.

## 6. Server and HiveExt configuration

Open `C:\OriginsServer\Arma 2 Operation Arrowhead\dayz_1.origins.tavi\HiveExt.ini`. Keep the rest of the file unchanged and edit only the Database section:

```ini
[Database]
Type = MySQL
Host = 127.0.0.1
Port = 3306
Database = dayz_origins
Username = origins
Password = CHANGE_ORIGINS_PASSWORD
```

The type remains MySQL. MariaDB implements the compatible protocol used by the legacy connector. Hide the password on screen. For the first test, keep the original logger settings:

```ini
[Logger]
Level = trace
ConsoleLevel = trace
SeparateConsole = true
```

Edit `config.cfg` in the same profile directory (do not replace the entire file):

```cpp
hostname = "My Personal DayZ Origins 1.7.8.5 Server";
password = "CHANGE_GAME_PASSWORD";
passwordAdmin = "CHANGE_ADMIN_PASSWORD";
maxPlayers = 5;
persistent = 1;
```

The game password and administrator password must be different from the database password. For local use, retain the `dayz_1.origins.tavi` mission and the rest of the working configuration. The repository has signature verification and BattlEye disabled by default; do not apply this private configuration to an Internet-facing server. Do not forward ports on the router; block external inbound connections to the server in the firewall if Windows prompts you. MariaDB must be bound to loopback.

**Narration:** “Here we connect the server to the database. HiveExt.ini must be in the profile directory specified by -profiles. Do not leave it misplaced in the C:\OriginsServer root directory.”

## 7. Local server launcher

Create `C:\OriginsServer\originsserver_local.cmd`. This version reproduces the last proposed launcher (using paths verified in the conversation) and adds file checks; the exact contents of the final working CMD must be compared before publishing.

```bat
@echo off
setlocal
title DayZ Origins 1.7.8.5 - Personal Server

set "ROOT=C:\OriginsServer"
set "GAME=%ROOT%\Arma 2 Operation Arrowhead"
set "PROFILE=%GAME%\dayz_1.origins.tavi"
set "DB=%ROOT%\MariaDB\bin\mariadb.exe"
set "SERVER=%GAME%\arma2oaserver.exe"
set "EXPANSION=C:\Program Files (x86)\Steam\steamapps\common\Arma 2 Operation Arrowhead\Expansion"

cd /d "%GAME%" || goto :missing
for %%F in ("%SERVER%" "%DB%" "%PROFILE%\HiveExt.ini" "%PROFILE%\config.cfg" "%PROFILE%\basic.cfg" "%GAME%\@dayz_1.origins.tavi\HiveExt.dll" "%GAME%\@dayz_1.origins.tavi\addons\dayz_server.pbo" "%GAME%\@dayzoriginsP\Addons\origins_pack.pbo" "%GAME%\DatabaseMySql.dll" "%GAME%\tbb.dll" "%GAME%\tbbmalloc.dll" "%GAME%\MPMissions\dayz_1.origins.tavi.pbo") do (
    if not exist "%%~F" (
        echo ERROR: Missing file: %%~F
        goto :failed
    )
)
if not exist "%EXPANSION%\" goto :missing
if not exist "%ROOT%\BattlEye\" goto :missing

echo Preparing Origins world...
"%DB%" -h 127.0.0.1 -u origins -p dayz_origins -e "CALL pMain();"
if errorlevel 1 (
    echo ERROR: Database initialization failed.
    goto :failed
)
echo Origins database maintenance completed.
echo Starting Origins Server...

"%SERVER%" ^
 -port=2315 ^
 "-config=%PROFILE%\config.cfg" ^
 "-cfg=%PROFILE%\basic.cfg" ^
 "-profiles=%PROFILE%" ^
 "-BEpath=%ROOT%\BattlEye" ^
 -name=dayz_1.origins.tavi ^
 "-mod=%EXPANSION%;%GAME%\@dayzoriginsP;%GAME%\@dayz_1.origins.tavi" ^
 -cpuCount=4 ^
 -maxMem=1578 ^
 -exThreads=1
pause
exit /b

:missing
echo ERROR: A required directory was not found. Check the paths.
:failed
pause
exit /b 1
```

`-cpuCount`, `-maxMem` and `-exThreads` reproduce the test values; they are not universal optimization settings. `pMain()` performs actual world maintenance; it is not merely a connection test. Do not call it extra times to demonstrate that MariaDB responds: each execution may modify the world. Do not store the password in this CMD file. `HiveExt.ini` does require it in plain text: do not share that file.

## 8. First connection

1. Double-click `Start_Database.cmd` and wait for `ready for connections`.
2. Double-click `originsserver_local.cmd`, enter the origins password and wait for the Arma console. In the test: Dedicated host created, Host identity created, Game Port 2315.
3. Make a copy of the part 2 launcher named `originsclient_local.cmd` in Steam's OA directory. Keep the original public-server launcher. The known local client launcher is:

```bat
@echo off
setlocal
set "arma2=C:\Program Files (x86)\Steam\steamapps\common\Arma 2"
set "expansion=C:\Program Files (x86)\Steam\steamapps\common\Arma 2 Operation Arrowhead\Expansion"
set "originsmod=C:\Program Files (x86)\Steam\steamapps\common\Arma 2 Operation Arrowhead\@dayzoriginsP"
cd /d "C:\Program Files (x86)\Steam\steamapps\common\Arma 2 Operation Arrowhead" || exit /b 1
"ArmA2OA_BE.exe" -nologs -world=empty -window -nopause -nosplash -cpuCount=2 "-connect=127.0.0.1" -port=2315 "-mod=%arma2%;%expansion%;%originsmod%" "-name=Origins"
```

To troubleshoot the client, temporarily remove `-nologs`. The server should retain its logs. Enter the game password if requested. Mission loading and the first character's appearance may take some time; the Arma console displays progress. When HiveExt initializes, the console displays SQL queries and responses. Do not confuse `Game started` with actually entering the world.

**Show:** the character in Taviana, movement, the HUD and a `PASS` response from HiveExt (hide personal information). This is the test we already succeeded in completing on 6 December 2026. The screenshot shows 37 FPS at that moment; it is not a benchmark.

## 9. Final validation: persistence and graceful shutdown (pending)

**Narration:** “Entering the game is only the first part. Now we will verify that our game is actually saved.”

- Move the character to an identifiable location and modify the inventory with an easily recognizable item. Wait for the server to write data and disconnect properly. Keep a screenshot of the position and inventory.
- CMD:

```bat
cd /d C:\OriginsServer\MariaDB
bin\mariadb.exe -h 127.0.0.1 -u origins -p dayz_origins
```

```sql
SELECT CharacterID, Alive, Worldspace, Inventory, Backpack
FROM character_data ORDER BY CharacterID DESC LIMIT 5;
EXIT;
```

- Shut down Arma gracefully, for example using `#shutdown` from a client authenticated as an administrator, or the server's normal shutdown mechanism. Do not display the administrator password. Confirm that the dedicated process has exited. Then shut down MariaDB:

```bat
cd /d C:\OriginsServer\MariaDB
bin\mariadb-admin.exe -h 127.0.0.1 -u root -p shutdown
```

- Start MariaDB and Origins using the two CMD files and reconnect the client. Confirm that the character identity, position and inventory are unchanged. To claim world persistence, also verify a persistent object before and after the restart, taking normal `pMain()` maintenance into account.
- Do not import the SQL dump again: it would destroy the world data.
- Optionally, before experimenting with further changes, make an SQL backup with the Arma server stopped and MariaDB still running (create `Backups` first and use a new name for each backup):

```bat
mkdir C:\OriginsServer\Backups
bin\mariadb-dump.exe -h 127.0.0.1 -u root -p --routines --events --triggers --lock-tables dayz_origins > "C:\OriginsServer\Backups\dayz_origins_first_backup.sql"
echo %ERRORLEVEL%
```

Run the command from the MariaDB directory. Check the exit code and keep backups outside the data directory; a backup that has not been restored is not a guarantee of recoverability.

## 10. Epilogue: real errors and how to diagnose them

**Show:** screenshots of the error and an excerpt from Process Monitor; there is no need to reproduce an hour of testing.

| Symptom | Diagnosis or action |
|---|---|
| `incorrect version of the server side application` | Generic message: it does not prove a version mismatch or a MariaDB error. |
| `failed to verify player data` | May also indicate a HiveExt failure; reconnecting did not resolve our test. |
| CMD executes pMain but the game fails | CMD and HiveExt are different SQL clients. A successful pMain does not prove that the game is connecting. |
| No HiveExt.log | Check the profile and DLL loading; this is not a conclusive diagnosis on its own. |
| `tasklist /m` lists only WOW64 | This did not allow us to determine whether HiveExt was loaded. |
| Procmon reports `Load Image SUCCESS` for HiveExt but MSVCP100/MSVCR100 are subsequently missing | The image was mapped, but missing dependencies prevent loading from completing. Install the official VC++ 2010 SP1 x86 package. |
| RPT `SHARING VIOLATION` | Observed in the trace; no causal connection with the game error was established. Close editors or viewers that might be locking the file. |
| SQL import error | Do not proceed with --force or repeat the import on a populated database. Check the dump and the specific error message. |
| Power outage and incomplete PML | Keep exported captures and snapshots taken with Windows shut down; even an on-disk capture can become corrupted. |

**Actual evidence:** in the 6,870-event Process Monitor CSV, `HiveExt.dll` and `tbbmalloc.dll` were each mapped 15 times; `MSVCR100.dll` produced 330 NAME NOT FOUND results and `MSVCP100.dll` produced 165. No accesses to `DatabaseMySql.dll` or `HiveExt.ini` were recorded. After installing VC++ 2010 SP1 x86, we entered the game and saw SELECT and UPDATE operations with PASS responses. We did not modify the schema or replace MariaDB with MySQL 5.6.

If a viewer still has problems: collect the RPT file from the profile directory and the HiveExt log; in Process Monitor (Microsoft Sysinternals), filter by `Process Name is arma2oaserver.exe`, `Path ends with .dll` or `HiveExt.ini`, begin capturing before starting the server, stop when the error appears, and export a CSV. Do not make changes without evidence.

For more advanced SQL diagnostics, with MariaDB running and a root SQL command prompt open, save the previous configuration:

```sql
SET @old_output = @@GLOBAL.log_output;
SET @old_general = @@GLOBAL.general_log;
SET GLOBAL log_output = 'TABLE';
SET @start = NOW(6);
SET GLOBAL general_log = 'ON';
```

Reproduce the error and then, in the same session:

```sql
SET GLOBAL general_log = 'OFF';
SELECT event_time, thread_id, command_type, argument
FROM mysql.general_log
WHERE event_time >= @start AND thread_id <> CONNECTION_ID()
ORDER BY event_time;
SET GLOBAL log_output = @old_output;
SET GLOBAL general_log = @old_general;
```

Do not leave logging enabled indefinitely. It may contain sensitive data. If only CALL pMain appears and no HiveExt connection is recorded, investigate the extension before changing the database engine. The trace of our failed test contained only Connect, CALL pMain and Quit.

## 11. Closing

**Narration:** “And now we have our own private Origins 1.7.8.5 server. Twelve years after the original dump, we have managed to bring the game back with a portable database. If you have problems, share the errors and logs without sensitive information. Long live Taviana!”

If the persistence test has not been completed, do not claim in the video that it has been validated: limit the result to entering the game and observing SQL writes.

## Sources and editorial checks

- Repository and README: https://github.com/xbelanch/Origins1.7.8.5_Rebuild_Server_Files
- Original script: https://github.com/xbelanch/Origins1.7.8.5_Rebuild_Server_Files/blob/master/originsserver.cmd
- Original installer: https://github.com/xbelanch/Origins1.7.8.5_Rebuild_Server_Files/blob/master/install.cmd
- Hive configuration: https://raw.githubusercontent.com/xbelanch/Origins1.7.8.5_Rebuild_Server_Files/master/dayz_1.origins.tavi/HiveExt.ini
- MariaDB ZIP: https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/installing-mariadb/binary-packages/installing-mariadb-windows-zip-packages
- Windows initialization: https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/installing-mariadb/installing-system-tables-mariadb-install-db/mariadb-install-db-exe
- VC++ 2010: https://www.microsoft.com/en-us/download/details.aspx?id=26999
- Process Monitor: https://learn.microsoft.com/en-us/sysinternals/downloads/procmon
- Local sources inspected: dayz_origins.sql, update.sql, update3.sql, update4.sql, Pasted text(2).txt (Procmon CSV), subtitles from parts 1 and 2, and the successful screenshot from 6 December 2026.

**Limitations of v1:** the copying and packaging sequence, the exact MariaDB patch version and the final CMD files have not been reverified on a clean VM; the scripts in this guide have not been executed here. The necessity of the 2008 runtime remains undetermined, and we have not validated all maintenance routines or persistence after a restart. This guide preserves the successful environment and does not propose altering the original SQL. The historical README recommends applying the updates sequentially; this guide deliberately departs from that recommendation for the specific audited dump.
