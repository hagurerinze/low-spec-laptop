# Windows Debloat, Custom Builds, and Custom Shell --- Session Notes

**Date:** 2026-11-28\
**Purpose:** Record the discussion about highly debloated Windows
distributions, storage/RAM requirements, and replacing the Windows
desktop shell.

------------------------------------------------------------------------

## 1. Main questions

This session explored three related topics:

1.  How far third-party Windows builds can be debloated.
2.  Which builds are still practical, especially on low-memory hardware.
3.  Whether Windows can retain its kernel and application compatibility
    while replacing the default desktop experience.

The central distinction is between **removing Windows components** and
**replacing the desktop shell**. They are separate projects and can
eventually be combined.

## 2. Windows distributions discussed

The following projects or editions were discussed:

-   ReviOS
-   AtlasOS
-   Tiny10 / Tiny10 Core
-   Tiny11 / Tiny11 Core
-   Nano11
-   Nano10 (project identity and provenance not confirmed in this
    session)
-   Phoenix LiteOS / Windows X-Lite
-   Ghost Spectre (GS)
-   Windows Enterprise
-   Windows Education
-   Windows IoT Enterprise / IoT Enterprise LTSC

### User's working tier model

This is the user's research classification, based on perceived
aggressiveness of component removal. It is **not an independently
measured benchmark or an official ranking**.

  -----------------------------------------------------------------------
  User tier               Projects / editions     Working interpretation
  ----------------------- ----------------------- -----------------------
  Tier 1                  ReviOS, AtlasOS         Optimization and
                                                  debloating while aiming
                                                  to retain practical
                                                  daily-use compatibility

  Tier 2                  Windows LTSC, Tiny10,   Leaner base or removal
                          Tiny11                  of consumer components;
                                                  these are not
                                                  technically equivalent

  Tier 3                  Phoenix LiteOS /        Aggressive removal of
                          X-Lite, Ghost Spectre   Windows components,
                                                  services, and/or
                                                  security or servicing
                                                  features

  Tier 4                  Tiny10 Core, Tiny11     Experimental or highly
                          Core, Nano11            reduced builds that may
                                                  sacrifice servicing,
                                                  recovery, or broad
                                                  compatibility

  Unranked / needs        Nano10                  Exact project,
  identification                                  developer, and build
                                                  need to be confirmed
                                                  before comparison
  -----------------------------------------------------------------------

**Important:** LTSC is an official Microsoft servicing channel/edition
family. Tiny10 and Tiny11 are third-party modifications. They should not
be treated as equivalent just because they are placed in the same
research tier.

## 3. Phoenix LiteOS / X-Lite and Ghost Spectre

Phoenix LiteOS and Windows X-Lite are associated with the FBConan
project ecosystem. Available editions and component choices vary by
release.

Ghost Spectre also has multiple builds and variants. A comparison must
identify the exact ISO, Windows base version, architecture, and edition.

### Qualitative comparison

  -----------------------------------------------------------------------
  Area                    Phoenix / X-Lite        Ghost Spectre
  ----------------------- ----------------------- -----------------------
  Aggressive component    Yes; depends on         Yes; depends on
  removal                 Micro/Ultralight and    Superlite/Compact and
                          release                 release

  Defender / security     May be removed or       May be removed or
  features                disabled in aggressive  disabled in aggressive
                          variants                variants

  Windows Update /        Some Ultralight         Varies by build
  servicing               variants explicitly do  
                          not support Windows     
                          Update                  

  WinRE / recovery        Varies by build         Varies by build

  Component Store         Some Micro builds may   Must be checked per
                          remove it               build

  Store / UWP             Some X-Lite variants    Varies by build
                          claim to retain support 

  Toolbox / post-install  Project-specific        Ghost Toolbox is
  changes                 options                 associated with the
                                                  project
  -----------------------------------------------------------------------

### Current assessment

It is not yet possible to declare Phoenix or Ghost Spectre the universal
winner for minimum RAM or maximum component removal.

-   X-Lite Micro may be more aggressive in some aspects of the Windows
    component/servicing footprint.
-   Ghost Spectre Superlite combines component removal with system
    tweaks and may be more aggressive in other areas.
-   These are different approaches. A definitive ranking requires
    inspecting the exact images and measuring them under identical
    conditions.

Do not infer RAM usage from ISO size or installed size.

## 4. Phoenix build sizes mentioned during the session

The following figures were surfaced during the discussion. Treat them as
**developer-published or previously retrieved build claims, not
independently reproduced measurements**. Verify the exact release page
and ISO before using them to plan a disk layout.

  -----------------------------------------------------------------------
  Build named   Reported ISO       Reported       Reported       Reported
  in the                size installed size        minimum    minimum RAM
  session                                          storage 
  ----------- -------------- -------------- -------------- --------------
  Micro 10 SE         869 MB         1.5 GB         3.5 GB           1 GB
  x86                                                      

  Micro 10 SE         1.2 GB           2 GB           5 GB           2 GB
  x64                                                      

  Neon Gamer          1.3 GB         2.5 GB           6 GB           2 GB
  10                                                       

  Micro 11            1.5 GB         2.8 GB  Not confirmed  Not confirmed
  24H2                                                     

  Micro 11           1.55 GB           3 GB  Not confirmed  Not confirmed
  24H2 v3                                                  
  -----------------------------------------------------------------------

These numbers are not interchangeable:

-   **ISO size:** size of the installation image.
-   **Installed size:** space occupied after installation under the
    publisher's stated conditions.
-   **Minimum storage:** publisher's stated minimum disk capacity.
-   **Minimum RAM:** publisher's stated minimum to boot or run, not a
    recommended amount for normal multitasking.

Some very small Micro builds remove servicing-related components. A tiny
installed footprint may therefore come with no normal Windows Update
support, limited recovery, or reduced ability to add features later.

## 5. Ghost Spectre and the 2 GB RAM question

The session did not establish a reliable, controlled idle-RAM benchmark
proving that Ghost Spectre is lighter than Phoenix, or vice versa.

The only defensible conclusion so far:

-   Phoenix Micro 10 SE x86 has a reported publisher minimum of 1 GB
    RAM.
-   Phoenix Micro 10 SE x64 has a reported publisher minimum of 2 GB
    RAM.
-   A minimum requirement is not an idle-RAM measurement.
-   No verified, directly comparable Ghost Spectre idle-RAM result was
    established.

**Do not declare a winner yet.** Benchmark the exact releases on the
same hardware and under the same conditions.

## 6. Official Windows editions and minimum requirements

Microsoft's Windows IoT Enterprise requirements distinguish preferred
and optional minimums. The optional figures are intended for specialized
devices and require careful lifecycle/storage management; they are not a
general recommendation for desktop use.

### Windows IoT Enterprise requirements surfaced in the session

  -------------------------------------------------------------------------
  Edition /                     Memory              Storage Notes
  family                                                    
  --------------- -------------------- -------------------- ---------------
  Windows 10 IoT                  2 GB                20 GB Microsoft
  Enterprise /                                              preferred
  LTSC, x64                                                 minimum in the
                                                            published table

  Windows 10 IoT                  1 GB                16 GB Optional
  Enterprise /                                              minimum
  LTSC, optional                                            
  32-bit                                                    

  Windows 11 IoT  4 GB preferred; 2 GB  64 GB preferred; 16 Optional
  Enterprise LTSC             optional          GB optional configuration
  2024                                                      has additional
                                                            constraints

  Windows 11 IoT                  4 GB                64 GB Requirements
  Enterprise                                                differ from the
  (non-LTSC)                                                LTSC optional
                                                            table
  -------------------------------------------------------------------------

These are **hardware requirements**, not measured installed disk usage
or idle RAM.

Official Microsoft reference: - [Minimum System Requirements --- Windows
IoT
Enterprise](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/Hardware/System_Requirements) -
[Windows IoT Enterprise Processor
Requirements](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/hardware/processor_requirements)

The earlier discussion also mentioned Windows 10 Enterprise and
Education minimum requirements. Those should be checked against the
specific Windows release and architecture. Do not assume Enterprise or
Education automatically has lower RAM usage than Pro.

### Idle RAM figures

The session included rough planning estimates for several Windows
editions. Those figures were not backed by a controlled benchmark and
should **not** be used as factual specifications or installation
guarantees.

No official Microsoft average idle-RAM figures per edition were
established.

A valid comparison must measure the same: - Windows build and
architecture, - driver set, - update state, - Defender/security state, -
startup applications, - background services, - pagefile and
memory-compression settings, - time after boot and idle duration.

## 7. Custom shell: replacing Explorer

A custom shell is technically possible without replacing the Windows NT
kernel.

The conceptual architecture:

``` text
Windows NT Kernel
       |
Windows Services and Drivers
       |
Win32 / DWM infrastructure
       |
Logon and shell startup
       |
Custom Shell Application
       |
+---------------------------+
| Custom Desktop            |
| Custom Taskbar            |
| App Launcher / Drawer     |
| Search UI                 |
| Window Controls           |
| Notification UI           |
+---------------------------+
```

Explorer.exe is the default Windows shell, but replacing it does not
replace the kernel, DWM, Win32 APIs, or all window-management
infrastructure.

### Shell replacement approaches

**A. Microsoft Shell Launcher**

Microsoft provides Shell Launcher for supported Windows editions. It can
launch a custom shell instead of the normal Explorer shell and provides
shell-exit actions.

Documentation: - [Shell Launcher Overview --- Microsoft
Learn](https://learn.microsoft.com/en-us/windows/configuration/shell-launcher/)

Shell Launcher availability is edition-dependent. It is associated with
Enterprise, Education, and IoT Enterprise editions, not ordinary Windows
Home/Pro installations.

**B. Registry-based shell configuration**

The Winlogon shell configuration is commonly associated with this
registry location:

``` text
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
```

The default shell is normally `explorer.exe`. A custom executable can be
configured as an alternative in suitable configurations.

This is not equivalent to using the managed Shell Launcher feature.
Process supervision, fallback, and recovery need separate consideration.

**C. Build a custom shell application**

Possible implementation technologies:

  Technology         Possible role
  ------------------ -------------------------------------------
  C# / WPF           Desktop UI and launcher
  C# / WinUI         Modern Windows UI
  C++ / Win32        Native Windows integration
  Python / PySide6   Rapid prototyping
  Rust               Native application and system integration

A custom desktop could provide a home screen, app drawer, search,
taskbar, notification UI, and custom window controls while normal Win32
applications continue to run.

## 8. Why recovery is required

If Explorer is replaced and the custom shell crashes, the user may log
in to a blank or incomplete desktop.

A shell project should plan for:

1.  Watchdog or process supervision.
2.  Automatic restart after a crash.
3.  Fallback to Explorer.
4.  A separate administrator/recovery account.
5.  Error logs.
6.  A tested recovery path, such as Safe Mode or recovery media.
7.  A way to restore the original shell configuration without relying on
    the custom desktop.

Shell Launcher has managed exit-action options. A basic registry-based
replacement does not automatically provide the same supervision.

Do not test shell replacement on the primary Windows installation. Start
in a virtual machine or a disposable test installation.

## 9. Hardware context and candidate devices

The two devices discussed previously:

  ------------------------------------------------------------------------
  Device           CPU                                RAM Research
                                                          relevance
  ---------------- ---------------- --------------------- ----------------
  Acer Aspire      Intel Celeron                     2 GB Very
  ES1-432          N3350                                  constrained;
                                                          32-bit vs 64-bit
                                                          build and driver
                                                          availability
                                                          matter

  Dell Inspiron    Intel Celeron                     4 GB More suitable
  3138             N2815                                  for controlled
                                                          Windows build
                                                          and custom-shell
                                                          experiments
  ------------------------------------------------------------------------

The processor support list must be checked for the exact Windows edition
and release. A low minimum RAM requirement does not guarantee that the
device's CPU, firmware, graphics, or drivers are supported.

## 10. Proposed comparison methodology

Before selecting a Windows build, test exact versions under repeatable
conditions.

### Record for every candidate

-   Project and exact release name.
-   Windows base version and build number.
-   Architecture (x86/x64).
-   ISO size and SHA-256.
-   Installed size after first boot.
-   Free disk space after updates, if updates are supported.
-   Idle RAM after boot and after 10 minutes.
-   Idle RAM after drivers are installed.
-   CPU usage at idle.
-   Boot time.
-   Network, audio, graphics, Bluetooth, sleep, and storage driver
    status.
-   Windows Update and recovery availability.
-   Store/UWP and ordinary Win32 application compatibility.

### Suggested measurement stages

1.  Fresh installation, before additional drivers or applications.
2.  Drivers installed and system restarted.
3.  Ten minutes after login with no user applications open.
4.  After Windows Update, where supported.
5.  Normal workload test with the same applications.

Record RAM using Task Manager and/or PowerShell. Distinguish physical
memory in use, available memory, cached/standby memory, and committed
memory. Do not compare only one Task Manager number without noting the
measurement context.

## 11. Current research candidates

The session ended with three initial candidates:

1.  **Phoenix Micro 10 SE x64** --- reported 2 GB installed size; verify
    the exact release and limitations.
2.  **Ghost Spectre Superlite** --- identify the exact Windows base,
    release, and variant before testing.
3.  **Windows 10 IoT Enterprise LTSC 2021** --- official Microsoft
    baseline for comparison.

A fourth useful candidate is **Windows 10 IoT Enterprise LTSC x86**, if
a legitimate, supported image and compatible drivers are available for
the test device. Check architecture and licensing before proceeding.

For a custom-shell experiment, use a separate Windows installation or
VM. The debloat comparison and shell-development work should initially
remain separate so that failures can be isolated.

------------------------------------------------------------------------

## 12. Key conclusions

-   Original Enterprise, Education, and IoT editions do not guarantee
    low idle RAM.
-   ISO size, installed size, minimum storage, and idle RAM are
    different metrics.
-   Phoenix and Ghost Spectre are both aggressive, but no controlled
    evidence from this session establishes which uses less RAM.
-   Phoenix Micro 10 SE x86 has the smallest reported installation
    figures found in the session, but it sacrifices important servicing
    capabilities.
-   Windows can use a custom shell without replacing its kernel.
-   Shell replacement needs a tested fallback and recovery mechanism.
-   The next step should be exact-build identification and controlled
    measurement, not installation on a primary system.

## Sources

-   [Microsoft --- Windows IoT Enterprise Minimum System
    Requirements](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/Hardware/System_Requirements)
-   [Microsoft --- Windows IoT Enterprise Processor
    Requirements](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/hardware/processor_requirements)
-   [Microsoft --- Shell Launcher
    Overview](https://learn.microsoft.com/en-us/windows/configuration/shell-launcher/)
-   [Microsoft --- Windows 11 IoT Enterprise LTSC
    Evaluation](https://www.microsoft.com/en-us/evalcenter/download-windows-11-iot-enterprise-ltsc-eval)

**Verification note:** Third-party build sizes and feature-removal
claims in this document are session notes, not independent audits. Check
the publisher's exact release notes, ISO hash, and build before relying
on them.
