# Row Drag and Drop in .NET MAUI Gantt

SfGantt lets users drag a task row in the grid to change its position or parent. On drop, the Gantt writes the new hierarchy and row order to the data source and updates the grid and chart. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

Note: row drag and drop changes only hierarchy and row order. Dates, progress and predecessors stay the same.

## Key API

| API | Purpose |
| --- | --- |
| `AllowRowDragAndDrop` | Enables row drag and drop (default `false`). |
| `GanttEvents.RowDragStarting` | Before a drag begins (`RowDragStartingEventArgs`). |
| `GanttEvents.RowDropping` | Before a drop commits (`RowDroppingEventArgs`). |
| `GanttEvents.RowDropped` | After the drop (`RowDroppedEventArgs`). |
| `TreeGridDropPosition` | `DropAbove`, `DropBelow`, `DropAsChild`. |

## Enable row drag and drop

1. Set `AllowRowDragAndDrop` to `true`.
2. Run the app. On touch platforms, long-press a row before dragging. On desktop, click and drag.
3. Drop the row on another row. The drop area decides the result:

| Area of the target row | Result |
|---|---|
| Top | The dragged row becomes the sibling above the target. |
| Middle | The dragged row becomes the last child of the target. |
| Bottom | The dragged row becomes the sibling below the target. |

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               AllowRowDragAndDrop="True">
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
SfGantt gantt = new SfGantt();
GanttViewModel viewModel = new GanttViewModel();

gantt.AllowRowDragAndDrop = true;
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

gantt.DataSource = viewModel.Tasks;
Content = gantt;
```

## Events

The events belong to the `GanttEvents` object.

| Event | Argument type | Description |
| --- | --- | --- |
| `RowDragStarting` | `RowDragStartingEventArgs` | Before a drag begins. Set `Cancel` to `true` to cancel. |
| `RowDropping` | `RowDroppingEventArgs` | Before a drop commits. Set `Cancel` to `true` to keep the hierarchy unchanged. |
| `RowDropped` | `RowDroppedEventArgs` | After the drop updates the hierarchy, grid and chart. |

### Event arguments

| Property | Available in | Description |
| --- | --- | --- |
| `Data` | All three | The dragged task objects. |
| `TargetData` | `RowDropping`, `RowDropped` | The task object of the target row. |
| `DropPosition` | `RowDropping`, `RowDropped` | `DropAbove`, `DropBelow` or `DropAsChild`. |
| `PreviousParentData` | `RowDropping`, `RowDropped` | Current parent of the first dragged row, or `null` for a root task. |
| `NewParentData` | `RowDropping`, `RowDropped` | Parent after the drop, or `null` for a root task. |
| `Cancel` | `RowDragStarting`, `RowDropping` | Cancels the operation. |

This sample blocks dragging milestone rows and dropping tasks as children of milestones:

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               AllowRowDragAndDrop="True">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents RowDragStarting="OnRowDragStarting"
                           RowDropping="OnRowDropping"
                           RowDropped="OnRowDropped" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

```csharp
using Syncfusion.Maui.TreeGrid;

private void OnRowDragStarting(object? sender, RowDragStartingEventArgs e)
{
    if (e.Data.OfType<GanttTask>().Any(task => task.IsMilestone))
    {
        e.Cancel = true;
    }
}

private void OnRowDropping(object? sender, RowDroppingEventArgs e)
{
    if (e.DropPosition == TreeGridDropPosition.DropAsChild &&
        e.TargetData is GanttTask target && target.IsMilestone)
    {
        e.Cancel = true;
    }
}

private void OnRowDropped(object? sender, RowDroppedEventArgs e)
{
    if (e.NewParentData is GanttTask parent)
    {
        System.Diagnostics.Debug.WriteLine($"Moved under {parent.Name}");
    }
}
```

## See also

- Data Binding
- Expand and Collapse
- Events
