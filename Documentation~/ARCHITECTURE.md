# EventAuditor Architecture

`EventAuditor` (`com.haruchanz64.event-auditor`) is an Editor-only static analysis tool that scans scenes, prefabs, and `ScriptableObject` assets for `UnityEvent` fields, classifies broken or risky persistent listeners, and supports safe cleanup and report export.

## Assembly & Dependency Graph

```mermaid
flowchart TD
    Editor["EventAuditor.Editor (Editor-only)"]
    Tests["EventAuditor.Editor.Tests (Editor-only)"]
    Tests --> Editor
    Tests --> TestRunner["UnityEngine/Editor.TestRunner"]
```

| Assembly | Root Namespace | Platforms | References |
| --- | --- | --- | --- |
| `EventAuditor.Editor` | `EventAuditor.Editor` | `Editor` | None |
| `EventAuditor.Editor.Tests` | `EventAuditor.Tests` | `Editor` | `UnityEngine.TestRunner`, `UnityEditor.TestRunner`, `EventAuditor.Editor` |

## Folder & Namespace Map

| Path | Responsibility |
| --- | --- |
| `Editor/UnityEventScanner.cs` | Traverses `AuditScanScope`, inspects serialized `UnityEventBase` persistent calls, and builds `EventEntry` / `ListenerInfo` / `AuditSummary` models with `ListenerIssue` flags. |
| `Editor/UnityEventAuditorWindow.cs` | UI Toolkit window opened via `Tools/Event Auditor/Unity Event Auditor`. |
| `Editor/UnityEventAuditExporter.cs` | Exports scan results to structured reports. |
| `Editor/EditorUtils.cs` | Shared Editor helpers for asset resolution and navigation. |
| `Editor/QuickStartGuideWindow.cs` | Quick start window. |
| `Tests/Editor/` | `UnityEventScannerAndCleanupTests`. |

## Core Execution Flow

1. `UnityEventAuditorWindow` invokes `UnityEventScanner` with the selected `AuditScanScope`.
2. `UnityEventScanner` inspects `SerializedObject` properties for `UnityEvent` persistent call arrays, validates target object references, method existence, and argument types, and records each entry as `EventEntry` containing `ListenerInfo` items.
3. Users filter issues by `ListenerIssue` type, ping offending assets via `EditorUtils`, clean up broken entries, or export the `AuditSummary` using `UnityEventAuditExporter`.

## Editor Tooling & Tests

- **Menu item:** `Tools/Event Auditor/Unity Event Auditor`
- **Tests:** `UnityEventScannerAndCleanupTests` (EditMode NUnit).
