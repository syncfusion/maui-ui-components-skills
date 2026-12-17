# Dependencies in .NET MAUI Gantt

A dependency links two tasks so that one task's schedule depends on another. `SfGantt` reads each task's predecessors from a text property, validates them, and draws connector lines between the linked task bars. The samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API summary

- `GanttTaskFields.Dependency`
- `GanttDependencyType`: `FS`, `SS`, `FF`, `SF`
- `SfGantt.ConnectorLineBackground`, `SfGantt.ConnectorLineWidth`
- `SfGantt.DependencyTypes`
- `SfGantt.EnablePredecessorValidation`, `AutoUpdatePredecessorOffset`, `ValidateManualTasksOnLinking`
- `SfGantt.AddPredecessor`, `UpdatePredecessor`, `RemovePredecessor`
- Events `TaskConnectorChanging` (`TaskConnectorChangeEventArgs`) and `TaskConnectorChanged` (`TaskConnectorChangedEventArgs`) on `GanttEvents`

## Defining predecessors

1. Add a string property such as `Predecessors` to the task class.
2. Set it to the id of each predecessor. Separate several with commas, for example `"3,4"`.
3. Map the property with `GanttTaskFields.Dependency`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               EndDate="EndDate"
                               Progress="Progress"
                               Child="Children"
                               Dependency="Predecessors" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
SfGantt gantt = new SfGantt();
GanttViewModel viewModel = new GanttViewModel();

gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id", Name = "Name", StartDate = "StartDate", EndDate = "EndDate",
    Progress = "Progress", Child = "Children", Dependency = "Predecessors"
};

gantt.DataSource = viewModel.Tasks;
Content = gantt;
```

## Dependency types

Add the type after the task id. With no type, the Gantt uses `FS`.

| Type | Name | Meaning | Example |
| --- | --- | --- | --- |
| `FS` | Finish-to-Start | The successor starts after the predecessor finishes. | `"2FS"` or `"2"` |
| `SS` | Start-to-Start | The successor starts after the predecessor starts. | `"2SS"` |
| `FF` | Finish-to-Finish | The successor finishes after the predecessor finishes. | `"2FF"` |
| `SF` | Start-to-Finish | The successor finishes after the predecessor starts. | `"2SF"` |

## Lag and lead

Add an offset after the type. Use `+` for a delay (lag) and `-` for an advance (lead). Units can be days, hours, or minutes. Days are the default.

| Predecessor text | Meaning |
|---|---|
| `"2FS+1d"` | Task 2, finish-to-start, one day delay. |
| `"3SS-2days"` | Task 3, start-to-start, two days earlier. |
| `"4FS+4h"` | Task 4, finish-to-start, four hour delay. |
| `"2FS+1d,3SS"` | Two predecessors in one task. |

```csharp
public GanttViewModel()
{
    Tasks = new List<GanttTask>
    {
        new GanttTask { Id = 1, Name = "Design", StartDate = new DateTime(2024, 9, 2), EndDate = new DateTime(2024, 9, 6), Progress = 100 },
        new GanttTask { Id = 2, Name = "Build", StartDate = new DateTime(2024, 9, 9), EndDate = new DateTime(2024, 9, 17), Progress = 60, Predecessors = "1FS" },
        new GanttTask { Id = 4, Name = "Test", StartDate = new DateTime(2024, 9, 19), EndDate = new DateTime(2024, 9, 24), Predecessors = "2FS+1d" },
        new GanttTask { Id = 5, Name = "Release", StartDate = new DateTime(2024, 9, 25), EndDate = new DateTime(2024, 9, 25), Predecessors = "3FF,4FS", IsMilestone = true },
    };
}
```

## Connector line appearance

`ConnectorLineBackground` sets the line color. `ConnectorLineWidth` sets the width in pixels (default 1).

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               ConnectorLineBackground="#E65100"
               ConnectorLineWidth="2" />
```

```csharp
gantt.ConnectorLineBackground = new SolidColorBrush(Color.FromArgb("#E65100"));
gantt.ConnectorLineWidth = 2;
```

## Allowed dependency types

`DependencyTypes` sets which types can be used. A predecessor with another type is rejected, and the edit dialog offers only these types. The first item is the default type for predecessor text with no type. By default all four types are allowed.

```csharp
gantt.DependencyTypes = new List<GanttDependencyType>
{
    GanttDependencyType.FS,
    GanttDependencyType.SS
};
```

## Validation and scheduling

| Property | Default | Description |
| --- | --- | --- |
| `EnablePredecessorValidation` | `true` | Validates predecessors and uses them to schedule tasks. When `false`, values are kept and connectors are drawn, but dependency scheduling and validation are skipped. |
| `AutoUpdatePredecessorOffset` | `true` | Rewrites offsets of the incoming predecessors of an edited task when its dates change. When `false`, moving a task never changes the predecessor text. |
| `ValidateManualTasksOnLinking` | `false` | Includes manually scheduled tasks in predecessor validation and scheduling. |

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               EnablePredecessorValidation="True"
               AutoUpdatePredecessorOffset="False" />
```

```csharp
gantt.EnablePredecessorValidation = true;
gantt.AutoUpdatePredecessorOffset = false;
```

## Changing predecessors from code

Identify the task by its id. The methods do nothing when the id is unknown, when `GanttEditSettings.AllowEditing` is `false`, when a `TaskbarEditing` handler cancels the change, or when the new text is not valid. Text is not valid when it is malformed, names an unknown task, is a duplicate, names the task itself, links a parent task, or creates a cycle.

- `AddPredecessor` appends a predecessor.
- `UpdatePredecessor` replaces the predecessors of a task.
- `RemovePredecessor` removes every predecessor of a task.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.EditSettings>
        <gantt:GanttEditSettings AllowEditing="True" />
    </gantt:SfGantt.EditSettings>
</gantt:SfGantt>
```

```csharp
gantt.EditSettings = new GanttEditSettings { AllowEditing = true };

// Task 4 starts after task 2 finishes.
gantt.AddPredecessor(4, "2FS");

// Replace the predecessors of task 4.
gantt.UpdatePredecessor(4, "3SS+1d");

// Remove all predecessors of task 4.
gantt.RemovePredecessor(4);
```

## Dependency events

Both events fire when a task's predecessors change through an edit. Set `Cancel` to `true` in `TaskConnectorChanging` to reject the change.

| Event | Argument type | Properties |
| --- | --- | --- |
| `TaskConnectorChanging` | `TaskConnectorChangeEventArgs` | `IsStartPredecessor`, `PredecessorData`, `SuccessorData`, `Cancel` |
| `TaskConnectorChanged` | `TaskConnectorChangedEventArgs` | `IsStartPredecessor`, `IsStartSuccessor`, `PredecessorData`, `SuccessorData` |

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents TaskConnectorChanging="OnTaskConnectorChanging"
                           TaskConnectorChanged="OnTaskConnectorChanged" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

```csharp
private void OnTaskConnectorChanging(object? sender, TaskConnectorChangeEventArgs e)
{
    // Do not allow a link from a milestone.
    if (e.PredecessorData is GanttTask predecessor && predecessor.IsMilestone)
    {
        e.Cancel = true;
    }
}

private void OnTaskConnectorChanged(object? sender, TaskConnectorChangedEventArgs e)
{
    if (e.PredecessorData is GanttTask predecessor && e.SuccessorData is GanttTask successor)
    {
        System.Diagnostics.Debug.WriteLine($"{predecessor.Name} -> {successor.Name}");
    }
}
```
