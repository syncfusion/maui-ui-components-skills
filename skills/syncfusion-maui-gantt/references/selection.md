# Selection in .NET MAUI Gantt

SfGantt supports task selection in the grid. Selection is synchronized between the grid and the chart, so selecting a row also highlights its task bar. Configure it with the `GanttSelectionSettings` property. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API

| API | Purpose |
| --- | --- |
| `AllowSelection` | Turns selection on or off (default `true`). |
| `GanttSelectionSettings.SelectionMode` | `Single` (default) or `Multiple`. |
| `GanttSelectionSettings.SelectionType` | `Row` (default) or `Cell`. |
| `SelectedRowIndex` | Zero-based row selected on load (default `-1`). |
| `GetSelectedRecordsAsync`, `ClearSelectionAsync` | Read and clear the selection. |
| `SelectCellAsync`, `GetSelectedRowCellIndexesAsync` | Cell selection helpers. |
| `ScrollToTaskbarOnClick` | Scroll the chart to the selected bar (default `false`). |
| `GanttEvents.RowSelecting`, `RowSelected` | Selection events. |

## Enable or disable selection

When `AllowSelection` is `false`, no task can be selected. Setting it back to `true` restores the previous mode.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               AllowSelection="False" />
```

```csharp
gantt.AllowSelection = false;
```

## Single selection

Set `SelectionMode` to `Single`. Selecting another task clears the previous one. This is the default.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttSelectionSettings>
        <gantt:GanttSelectionSettings SelectionMode="Single" />
    </gantt:SfGantt.GanttSelectionSettings>
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               EndDate="EndDate"
                               Progress="Progress"
                               Child="Children"
                               Dependency="Predecessors"
                               Milestone="IsMilestone" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
using Syncfusion.Maui.TreeGrid;

SfGantt gantt = new SfGantt();
gantt.GanttSelectionSettings = new GanttSelectionSettings
{
    SelectionMode = TreeGridSelectionMode.Single
};
gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id",
    Name = "Name",
    StartDate = "StartDate",
    EndDate = "EndDate",
    Progress = "Progress",
    Child = "Children",
    Dependency = "Predecessors",
    Milestone = "IsMilestone"
};
gantt.DataSource = new GanttViewModel().Tasks;
Content = gantt;
```

## Multiple selection

Set `SelectionMode` to `Multiple`. A new selection keeps the existing ones. Tapping a selected task deselects it.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttSelectionSettings>
        <gantt:GanttSelectionSettings SelectionMode="Multiple" />
    </gantt:SfGantt.GanttSelectionSettings>
</gantt:SfGantt>
```

```csharp
gantt.GanttSelectionSettings.SelectionMode = TreeGridSelectionMode.Multiple;
```

## Selection unit

`SelectionType` chooses a row or a single cell. The default is `Row`. Set `Cell` to select grid cells.

```xaml
<gantt:SfGantt.GanttSelectionSettings>
    <gantt:GanttSelectionSettings SelectionMode="Single" SelectionType="Cell" />
</gantt:SfGantt.GanttSelectionSettings>
```

```csharp
gantt.GanttSelectionSettings.SelectionType = TreeGridSelectionUnit.Cell;
```

## Select a row on load

`SelectedRowIndex` is the zero-based index of the row to select when the Gantt loads. It follows the current display order. The default `-1` selects nothing. It does not follow later selection changes.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               SelectedRowIndex="2" />
```

```csharp
gantt.SelectedRowIndex = 2;
```

## Get and clear the selection

Use `GetSelectedRecordsAsync` to get the selected data objects. Use `ClearSelectionAsync` to clear the selection in the grid and chart. With `SelectionType` set to `Cell`, `SelectCellAsync` selects a cell and `GetSelectedRowCellIndexesAsync` returns the selected row and cell indexes.

```csharp
IList<object> selectedTasks = await gantt.GetSelectedRecordsAsync();
foreach (GanttTask task in selectedTasks)
{
    Console.WriteLine(task.Name);
}

await gantt.ClearSelectionAsync();

// Cell selection: select the first column of the third visible row.
gantt.GanttSelectionSettings.SelectionType = TreeGridSelectionUnit.Cell;
await gantt.SelectCellAsync(2, gantt.Columns[0]);
```

Note: `SelectCellAsync` does nothing unless `SelectionType` is `Cell`.

## Scroll to the selected task bar

Set `ScrollToTaskbarOnClick` to `true` to scroll the chart horizontally so the selected task bar comes into view.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               ScrollToTaskbarOnClick="True" />
```

```csharp
gantt.ScrollToTaskbarOnClick = true;
```

## Selection events

The events belong to the `GanttEvents` object. Attach handlers in XAML through `SfGantt.GanttEvents`, or in code through `gantt.GanttEvents`.

- `RowSelecting`: raised before the selection changes. Args: `TreeGridSelectionChangingEventArgs` with `AddedRows`, `RemovedRows` and `Cancel`. Set `Cancel` to `true` to stop the change.
- `RowSelected`: raised after the change. Args: `TreeGridSelectionChangedEventArgs` with `AddedRows` and `RemovedRows`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents RowSelecting="OnRowSelecting"
                           RowSelected="OnRowSelected" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

```csharp
using Syncfusion.Maui.TreeGrid;

private void OnRowSelecting(object? sender, TreeGridSelectionChangingEventArgs e)
{
    // Prevent the selection of tasks that are already complete.
    if (e.AddedRows?.Count > 0 && e.AddedRows[0] is GanttTask task && task.Progress >= 100)
    {
        e.Cancel = true;
    }
}

private void OnRowSelected(object? sender, TreeGridSelectionChangedEventArgs e)
{
    if (e.AddedRows?.Count > 0 && e.AddedRows[0] is GanttTask task)
    {
        Title = "Selected: " + task.Name;
    }
}
```

## See also

- Editing: edit the selected task.
- Events: all Gantt events.
