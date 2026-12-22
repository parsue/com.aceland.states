# Changelog

All notable changes to this project will be documented in this file.

---

## [3.0.8] = 2026-12-17
- change `GetStateMachineCoroutine` to auto start coroutine and returning `Coroutine`

## [3.0.7] = 2026-12-17
- add `GetStateMachineCoroutine` for platform not support `System.Threading.Thread`

## [3.0.6] - 2026-12-10
- remove from Lifecycle module, use self bootstrapper

## [3.0.5] - 2026-12-04
- internal fixed nullable warning issues.

## [3.0.4] - 2026-11-26
- [CoreCLR] Fixed static values not auto-cleared: StatesUtils (_settings, AnyState, EntryState, ExitState) now use [AutoStaticsCleanup] on Unity 6000.5+ and a RuntimeInitializeOnLoadMethod reset on older versions (down to 2023.2)
- [CoreCLR] StateMachines registry now clears (and disposes) all machines on (re)initialization in Editor play mode, preventing stale machines leaking across no-domain-reload play sessions

## [3.0.3] - 2026-11-21
- [Profiler] Added per-state step markers (AceLand.States.State.<StateName>.Enter/Update/Exit)
- [Profiler] Injected actions now report under their source delegate (AceLand.States.Action.<DeclaringType>.<Method>), linking the measurement back to the user function
- All markers wrapped with #if ENABLE_PROFILER for zero release cost

## [3.0.2] - 2026-11-20
- Fixed update is not work on State Machine as System

## [3.0.1] - 2026-11-20
- [Dependency] remove disposable, optional

## [3.0.0] - 2026-9-18
- Ready for CoreCLR, auto clearup static values
- [Dependency] use Lifecycle runtime, remove PlayerLoopHack and TaskUtils

---

## [2.2.1] - 2025-12-21
### Modified
- Dependency

## [2.2.0] - 2025-12-20
### Added
- Dependency on AceLand.ProjectSetting

## [2.1.1] - 2025-12-13
### Added
- all meta files

## [2.1.0] - 2025-12-13
### Removed
- all meta files

## [2.0.1] - 2025-12-06
### Modified
- [package.json] add doc links

## [2.0.0] - 2025-10-06
### Added
- [Provider] Prewarm Provider - build state machine before scene loaded
### Modified
- [Exception] return exception type on Get method

---

## [1.0.10] - 2025-1-25
### Modify
- [Editor] AceLand Project Setting as Tree structure

## [1.0.9] - 2024-11-26
### Modify
- [Editor] Undo functional for Project Settings

## [1.0.7] - 2024-11-26
### Fixed
- State Machine active/dispose check on Update.

## [1.0.6] - 2024-11-25
### Fixed
- Null Exception on disposing State Machine.
- State Machine register comparer issue, always node exists or no error on exists.

## [1.0.4] - 2024-11-24
First public release. If you have an older version, please update or re-install.   
For detail please visit and bookmark our [GitBook](https://aceland-workshop.gitbook.io/aceland-unity-packages/)