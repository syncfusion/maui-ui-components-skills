---
name: syncfusion-maui-gantt
description: Implement and customize Syncfusion .NET MAUI Gantt (SfGantt) for project planning with a task grid and a timeline of taskbars. Use when working with MAUI Gantt charts, SfGantt, GanttTaskFields, task dependencies, timeline tiers, working weeks and holidays, taskbar editing, row drag and drop, or Gantt events.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Implementing .NET MAUI Gantt

A skill for the Syncfusion .NET MAUI Gantt (`SfGantt`). The control shows project tasks in two linked panes. A grid on the left lists task data in columns. A timeline on the right draws each task as a taskbar. It supports hierarchical tasks, dependencies, scheduling rules, editing, selection, sorting and row drag and drop.

## When to Use This Skill

Use this skill when you need to:
- Add a Gantt chart to a .NET MAUI app
- Bind flat or hierarchical task data and map model fields to `GanttTaskFields`
- Define grid columns or control their width, order and visibility
- Set the scheduling mode, working week, working hours or holidays
- Create task dependencies (FS, SS, FF, SF) with lag or lead
- Configure the timeline (tiers, view modes, project dates, event markers)
- Style parent, child and milestone taskbars, baselines and labels
- Select, sort, edit, expand or collapse tasks, or reorder rows by drag and drop
- Handle Gantt events or read the API reference

## Component Overview

**SfGantt** provides:
- Data binding to flat (`ParentId`) or nested (`Child`) task collections
- Auto-generated or custom columns, with resize, reorder and freeze
- Scheduling modes, work weeks, holidays and automatic date calculation
- Four dependency types with lag and lead, plus predecessor validation
- A two-tier timeline with several view modes, event markers and indicators
- Taskbar, baseline, label and grid line customization
- Selection, multi-column sorting, built-in editing, toolbar and dialog
- Row drag and drop and parent expand and collapse
- Events for loading, selection, editing, dialogs, connectors, drag and splitter

**NuGet package:** `Syncfusion.Maui.Gantt`

**Namespace (XAML):**

```xaml
xmlns:gantt="clr-namespace:Syncfusion.Maui.Gantt;assembly=Syncfusion.Maui.Gantt"
```

## Documentation and Navigation Guide

### Getting Started
**Read:** [references/getting-started.md](references/getting-started.md)
- Install the NuGet package and register `ConfigureSyncfusionCore()`
- Create the model and view model
- Add `SfGantt` and set `GanttTaskFields`

### Data Binding
**Read:** [references/data-binding.md](references/data-binding.md)
- `DataSource` with flat and hierarchical collections
- `ObservableCollection` and `INotifyPropertyChanged`
- MVVM binding and `RefreshAsync`

### Task Mapping
**Read:** [references/task-mapping.md](references/task-mapping.md)
- Every `GanttTaskFields` property
- Mapping custom model property names
- `Duration` and `AutoCalculateDateScheduling`

### Columns
**Read:** [references/columns.md](references/columns.md)
- `Columns`, `GanttColumn`, `AutoGenerateColumnsMode`
- Width, visibility, resizing, reordering, `FrozenColumns`

### Scheduling
**Read:** [references/scheduling.md](references/scheduling.md)
- `TaskMode` and `GanttScheduleMode`
- `WorkWeek`, `DayWorkingTimeCollection`, `IncludeWeekend`
- `Holidays`, `GanttHoliday`, `ShowHolidays`

### Dependencies
**Read:** [references/dependencies.md](references/dependencies.md)
- `GanttDependencyType`, lag and lead syntax
- `EnablePredecessorValidation`
- `AddPredecessor`, `UpdatePredecessor`, `RemovePredecessor`

### Timeline
**Read:** [references/timeline.md](references/timeline.md)
- `TimelineSettings`, `TopTier`, `BottomTier`, `TimelineViewMode`
- Project dates, scrolling, `EventMarkers`, `GanttIndicator`

### Taskbar Customization
**Read:** [references/taskbar-customization.md](references/taskbar-customization.md)
- `ParentNodeSettings`, `ChildNodeSettings`, `LabelSettings`
- Baselines, milestones, row height, grid lines, connector lines

### Selection
**Read:** [references/selection.md](references/selection.md)
- `AllowSelection`, `GanttSelectionSettings`
- Programmatic selection and clearing

### Sorting
**Read:** [references/sorting.md](references/sorting.md)
- `AllowSorting`, `AllowMultiSorting`, `SortSettings`, `SortColumnDescription`

### Editing
**Read:** [references/editing.md](references/editing.md)
- `GanttEditSettings`, toolbar and edit dialog
- Add, update, delete, indent and outdent tasks

### Expand and Collapse
**Read:** [references/expand-and-collapse.md](references/expand-and-collapse.md)
- `CollapseAllParentTasks`, `ExpandAll`, `CollapseAllAsync`, `ExpandNode`

### Row Drag and Drop
**Read:** [references/row-drag-and-drop.md](references/row-drag-and-drop.md)
- `AllowRowDragAndDrop` and the drag events

### Events
**Read:** [references/events.md](references/events.md)
- All events with their argument properties

### Properties
**Read:** [references/properties.md](references/properties.md)
- Condensed list of properties, methods, settings classes and enums

## Quick Start

Register the handler in `MauiProgram.cs`:

```csharp
builder.ConfigureSyncfusionCore();
```

Define a task model:

```csharp
public class TaskDetails
{
    public int Id { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public double Progress { get; set; }
    public ObservableCollection<TaskDetails>? SubTasks { get; set; }
}
```

Add the Gantt in XAML and map the fields:

```xaml
<gantt:SfGantt x:Name="gantt" DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               EndDate="EndDate"
                               Progress="Progress"
                               Child="SubTasks" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

Confirm the exact property names against [references/getting-started.md](references/getting-started.md) before you copy the sample.

## Common Patterns

| Goal | Where to look |
|---|---|
| Flat data with parent links | `GanttTaskFields.ParentId` in [references/data-binding.md](references/data-binding.md) |
| Add a dependency | `GanttTaskFields.Dependency` in [references/dependencies.md](references/dependencies.md) |
| Change the timeline scale | `TimelineSettings` in [references/timeline.md](references/timeline.md) |
| Skip weekends and holidays | `Holidays`, `WorkWeek` in [references/scheduling.md](references/scheduling.md) |
| Show a baseline | `RenderBaseline` in [references/taskbar-customization.md](references/taskbar-customization.md) |
| Show the edit toolbar | `Toolbar` in [references/editing.md](references/editing.md) |
| Block or log an action | Event args in [references/events.md](references/events.md) |

## Key Properties

| Property | Purpose |
|---|---|
| `DataSource` | Task collection to display |
| `GanttTaskFields` | Maps model properties to task data |
| `Columns` | Grid columns |
| `TimelineSettings` | Timeline view mode and tiers |
| `TaskMode` | Scheduling mode of tasks |
| `AllowSelection` | Turns row selection on or off |
| `AllowSorting` | Turns column sorting on or off |
| `AllowRowDragAndDrop` | Turns row reordering on or off |
| `EditSettings` | Controls what users can edit |
| `Holidays` | Non-working dates |
| `ParentNodeSettings` / `ChildNodeSettings` | Taskbar appearance |

See [references/properties.md](references/properties.md) for the full list.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Control fails at run time | `ConfigureSyncfusionCore()` is missing in `MauiProgram.cs` |
| Gantt is empty | `DataSource` is unset or `GanttTaskFields` names do not match the model |
| Child tasks do not appear | `Child` or `ParentId` is not mapped for the data shape |
| Taskbars do not move after a data change | The collection is not an `ObservableCollection` or the model lacks `INotifyPropertyChanged`; call `RefreshAsync` |
| Dependency has no effect | The `Dependency` field is not mapped, or the value does not follow the documented syntax |
| Drag and drop does nothing | `AllowRowDragAndDrop` is not set to true |
| Editing is unavailable | `EditSettings` flags are off; see [references/editing.md](references/editing.md) |

## Best Practices

- Use `ObservableCollection` and implement `INotifyPropertyChanged` so the Gantt reflects changes.
- Map only the task fields you need, and keep field names identical to model property names.
- Set `AutoGenerateColumnsMode` or define `Columns` explicitly for predictable grids.
- Set project start and end dates on the timeline when the task range is known.
- Cancel an action in its "ing" event (`Expanding`, `RowDropping`, `TaskbarEditing`) rather than undoing it afterward.
- Keep handlers short for events that fire often, such as `SplitterResizing`.
