# USMT — Microsoft User State Migration Tool (`ScanState` & `LoadState`)

Latest release: https://github.com/adktoolsmig/USMT/releases/tag/1.65.1

**Microsoft User State Migration Tool (`USMT`)** is an enterprise **command-line profile and data migration suite** from the Windows Assessment and Deployment Kit (**Windows ADK**). Engineered for desktop deployment engineers, SCCM/MECM administrators, and IT refresh teams, it captures and restores user accounts, documents, desktop settings, registry configurations, and application states during **Windows 10 to Windows 11 upgrades**, PC hardware replacements, and Active Directory domain migrations.

[Migration Flow](#user-state-migration-architecture) • [Command Recipes](#essential-usmt-command-recipes) • [XML Rulesets](#xml-migration-manifests) • [CLI Flags](#cli-reference) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### User State Migration Architecture

USMT operates as a two-phase deterministic pipeline using customizable XML rulesets and supports both compressed network stores and near-instant **Hard-Link** in-place migrations:

```text
[ Source Windows PC ]                                [ Target Windows 10 / 11 PC ]
  ScanState.exe                                        LoadState.exe
       │                                                         │
       ├── 1. Evaluates MigApp.xml, MigDocs.xml & Config.xml ────┤
       ├── 2. Captures User Profiles, Registry, AppData & Files ─┤
       │                                                         │
       ├──► [ Option A: Compressed & AES-Encrypted Store ] ──────┼──► Restores from SMB / USB
       │      \\FileServer\USMT\%ComputerName%\USMT\USMT.MIG     │
       │                                                         │
       └──► [ Option B: In-Place Hard-Link Store (`/hardlink`) ] ┼──► Instant Zero-Copy Re-Link
              C:\StateStore (Uses 0 extra disk space on wipe)    │
```

---

### Essential USMT Command Recipes

Run `scanstate.exe` and `loadstate.exe` from an elevated **Administrator** Command Prompt or Task Sequence:

**1. Capture all active user profiles to a compressed network share (`ScanState`)**
```cmd
scanstate.exe "\\Server\MigrationStore\%COMPUTERNAME%" /i:MigApp.xml /i:MigDocs.xml /o /c /v:13 /l:C:\Logs\scanstate.log
```

**2. Restore user profiles and settings onto the target Windows 11 machine (`LoadState`)**
```cmd
loadstate.exe "\\Server\MigrationStore\%COMPUTERNAME%" /i:MigApp.xml /i:MigDocs.xml /c /v:13 /l:C:\Logs\loadstate.log
```

**3. Fast in-place OS refresh using Hard-Link Migration Store (zero extra disk space)**
```cmd
:: Step 1: Capture hard-link pointers before OS wipe
scanstate.exe C:\StateStore /i:MigApp.xml /i:MigDocs.xml /hardlink /nocompress /o /c

:: Step 2: Re-link user data instantaneously after clean Windows 11 installation
loadstate.exe C:\StateStore /i:MigApp.xml /i:MigDocs.xml /hardlink /nocompress /c
```

**4. Filter specific users (e.g., migrate only domain users logged on within the last 30 days)**
```cmd
scanstate.exe D:\Backup /i:MigDocs.xml /ue:*\* /ui:CORP\* /uel:30 /o
```

**5. Extract or verify a corrupted/orphaned `USMT.MIG` store (`UsmtUtils`)**
```cmd
usmtutils.exe /extract "D:\Backup\USMT\USMT.MIG" "D:\ExtractedFiles" /all /o
```

---

### XML Migration Manifests

| Manifest File | Scope & Captured Data |
| :--- | :--- |
| **`MigDocs.xml`** | Automatically locates and migrates user documents, Desktop, Downloads, Pictures, and custom folders across drives using heuristic rules. |
| **`MigUser.xml`** | Legacy file-extension-based user profile migration (alternative to `MigDocs.xml` for granular file-type filtering). |
| **`MigApp.xml`** | Migrates application settings, browser bookmarks, email signatures, ODBC connections, and desktop customizations. |
| **`Config.xml`** | Generated via `scanstate.exe /genconfig:Config.xml` to explicitly enable or disable (`migrate="no"`) specific OS components and apps. |

---

### CLI Reference

* **`/i:<file.xml>`** — Include a migration rule manifest (always pass identical `/i` flags to both `scanstate` and `loadstate`).
* **`/o`** — Overwrite any existing migration store at the destination path.
* **`/c`** — Continue running on non-fatal errors (e.g., locked files) and log warnings instead of aborting.
* **`/hardlink /nocompress`** — Create NTFS hard-link pointers instead of duplicating file bytes (for wipe-and-load refreshes on the same disk).
* **`/ue:<Domain\User>` / `/ui:<Domain\User>`** — Exclude or include specific local or Active Directory accounts (`*` wildcards supported).
* **`/uel:<days>`** — Migrate only user profiles modified or logged into within the last `<N>` days.
* **`/mu:<OldDomain\User>:<NewDomain\User>`** — Rename or map user accounts across Active Directory domains during `loadstate`.
* **`/lac /lae`** — Automatically create and enable migrated local user accounts on the target PC.
* **`/offlineWinDir:C:\Windows`** — Capture user state offline from **Windows PE (WinPE)** when the source OS cannot boot.

---

### Troubleshooting & FAQ

**How do I resolve `ScanState` / `LoadState` Return Code `26` (`USMT_ERROR_UNABLE_CREATE_PROGRESS_LOG` or locked files)?**
Return code `26` typically occurs when a system process or antivirus holds an exclusive lock on a file or registry hive. Always include the **`/c`** flag (continue on non-fatal errors) and inspect the verbose log (`/v:13 /l:scanstate.log`) for `[0x080000]` error entries.

**Why does `LoadState` fail with Return Code `71` (`USMT_INIT_OPERATING_SYSTEM_FAILED`)?**
Ensure you are running the matching architecture binary (`amd64\loadstate.exe` on 64-bit Windows) from an elevated **Administrator** prompt, and verify that the exact same `/i:MigApp.xml` and `/i:MigDocs.xml` files used during `ScanState` are present in the working directory.

**Can I migrate users between two different Active Directory domains (`OldDomain` -> `NewDomain`)?**
Yes. Pass `/md:OldDomain:NewDomain` to `loadstate.exe` to automatically translate domain SIDs and profile mappings for all migrated accounts.

---

> **Search Keywords & Related Topics:** `USMT` • `User State Migration Tool` • `ScanState.exe` • `LoadState.exe` • `UsmtUtils.exe` • `Windows 10 to Windows 11 Profile Migration` • `Hardlink Migration USMT` • `SCCM Task Sequence USMT` • `MDT User State Migration` • `MigApp.xml MigDocs.xml` • `Offline WinPE USMT` • `Windows ADK Migration Tool`
