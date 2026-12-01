# Code ledger: MindAttic.Telemetry

Every tracked source file and the ticket in this repo's tree that accounts for it (MAT-T484; method:
`mindattic-agent-standard/docs/build-up.md`). Regenerate with
`tickets ledger MindAttic.Telemetry`. Rows marked `assigned`
are written by agents and kept on regeneration; a folder row (ending in `/`) covers every file under it.

**Accounted: 18 of 18 files (100%).** Unseated: 0. Unaccounted: 0.

## Assigned

| Path | Ticket | How | Note |
|---|---|---|---|
| `Directory.Build.props` | M.TELE-T49 | assigned | shared build settings joining Recording (T39) and Reading and Unity (T44); the epic's built membrane |
| `src/MindAttic.Telemetry/Internal/IsExternalInit.cs` | M.TELE-T48 | assigned | netstandard2.1 polyfill so record types compile for the Unity build |
| `src/MindAttic.Telemetry/ITelemetryJson.cs` | M.TELE-T38 | assigned | JSON contract implemented by the .NET writer (T39, SystemTextTelemetryJson) and the Unity adapter (T48, NewtonsoftTelemetryJson) |
| `src/MindAttic.Telemetry/ITelemetryLog.cs` | M.TELE-T38 | assigned | log contract implemented by the .NET writer (T39, TraceTelemetryLog) and the Unity adapter (T48, UnityTelemetryLog) |
| `src/MindAttic.Telemetry/Telemetry.cs` | M.TELE-T40 | assigned | Begin / ResolveRoot, overriding a weaker history match to the M.TELE-T26 rename task |
| `src/MindAttic.Telemetry/TelemetryMaintenance.cs` | M.TELE-T43 | assigned | RecoverOrphans, overriding a weaker history match to the M.TELE-T17 bughunt sweep |
| `src/MindAttic.Telemetry/TelemetryOptions.cs` | M.TELE-T40 | assigned | ResolveRoot's options/fallback, overriding a weaker history match to the M.TELE-T26 rename task |
| `src/MindAttic.Telemetry/TelemetryReader.cs` | M.TELE-T45 | assigned | Read/Flatten, overriding a stale MAT-T2 (pre-tree prefix) history match |
| `src/MindAttic.Telemetry/TelemetrySession.cs` | M.TELE-T39 | assigned | serves T41, T42 and T29, one class with one reason to change, so assigned to their feature per R7 |
| `src/MindAttic.Telemetry/TelemetryTypes.cs` | M.TELE-T38 | assigned | wire-format DTOs written by Recording (T39) and read by Reading (T44/T45) |
| `tests/MindAttic.Telemetry.Tests/TelemetryBeginTests.cs` | M.TELE-T4 | assigned | history credited MAT-T4, the pre-tree prefix this repo's commits used before it had its own code |
| `tests/MindAttic.Telemetry.Tests/TelemetryMaintenanceAndJsonTests.cs` | M.TELE-T5 | assigned | history credited MAT-T5, the pre-tree prefix this repo's commits used before it had its own code |
| `tests/MindAttic.Telemetry.Tests/TelemetryReaderTests.cs` | M.TELE-T2 | assigned | history credited MAT-T2, the pre-tree prefix this repo's commits used before it had its own code |
| `tests/MindAttic.Telemetry.Tests/TelemetrySessionLifecycleTests.cs` | M.TELE-T3 | assigned | history credited MAT-T3, the pre-tree prefix this repo's commits used before it had its own code |
| `tests/MindAttic.Telemetry.Tests/TelemetrySessionTests.cs` | M.TELE-T49 | assigned | the one recorded joined-flow test: write, read back, orphan-recover; the epic's membrane evidence |
| `tools/update-unity-plugin.ps1` | M.TELE-T32 | assigned | the script this open task runs to refresh the plugin |
| `unity/com.mindattic.telemetry/Runtime/TelemetryUnity.cs` | M.TELE-T48 | assigned |  |
| `unity/com.mindattic.telemetry/Runtime/UnitySupport.cs` | M.TELE-T48 | assigned |  |

## Every file

| Path | Status | Ticket | From | Other tickets in its history |
|---|---|---|---|---|
| `Directory.Build.props` | accounted | M.TELE-T49 | assigned |  |
| `src/MindAttic.Telemetry/Internal/IsExternalInit.cs` | accounted | M.TELE-T48 | assigned |  |
| `src/MindAttic.Telemetry/ITelemetryJson.cs` | accounted | M.TELE-T38 | assigned |  |
| `src/MindAttic.Telemetry/ITelemetryLog.cs` | accounted | M.TELE-T38 | assigned |  |
| `src/MindAttic.Telemetry/Telemetry.cs` | accounted | M.TELE-T40 | assigned |  |
| `src/MindAttic.Telemetry/TelemetryMaintenance.cs` | accounted | M.TELE-T43 | assigned |  |
| `src/MindAttic.Telemetry/TelemetryOptions.cs` | accounted | M.TELE-T40 | assigned |  |
| `src/MindAttic.Telemetry/TelemetryReader.cs` | accounted | M.TELE-T45 | assigned |  |
| `src/MindAttic.Telemetry/TelemetrySession.cs` | accounted | M.TELE-T39 | assigned |  |
| `src/MindAttic.Telemetry/TelemetryTypes.cs` | accounted | M.TELE-T38 | assigned |  |
| `tests/MindAttic.Telemetry.Tests/TelemetryBeginTests.cs` | accounted | M.TELE-T4 | assigned |  |
| `tests/MindAttic.Telemetry.Tests/TelemetryMaintenanceAndJsonTests.cs` | accounted | M.TELE-T5 | assigned |  |
| `tests/MindAttic.Telemetry.Tests/TelemetryReaderTests.cs` | accounted | M.TELE-T2 | assigned |  |
| `tests/MindAttic.Telemetry.Tests/TelemetrySessionLifecycleTests.cs` | accounted | M.TELE-T3 | assigned |  |
| `tests/MindAttic.Telemetry.Tests/TelemetrySessionTests.cs` | accounted | M.TELE-T49 | assigned |  |
| `tools/update-unity-plugin.ps1` | accounted | M.TELE-T32 | assigned |  |
| `unity/com.mindattic.telemetry/Runtime/TelemetryUnity.cs` | accounted | M.TELE-T48 | assigned |  |
| `unity/com.mindattic.telemetry/Runtime/UnitySupport.cs` | accounted | M.TELE-T48 | assigned |  |
