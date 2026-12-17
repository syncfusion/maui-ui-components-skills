# Editing in .NET MAUI Gantt

SfGantt supports editing task data in the grid, dragging and resizing task bars, and adding and deleting tasks. Editing is off by default. Options live in the `EditSettings` property, which holds a `GanttEditSettings` object. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API

| API | Purpose |
| --- | --- |
| `GanttEditSettings.AllowEditing`, `AllowTaskbarEditing`, `AllowAdding`, `AllowDeleting` | Turn editing options on (all `false` by default). |
| `AddRecordAsync`, `OpenAddDialogAsync` | Add a task. |
| `UpdateRecordByIDAsync`, `OpenEditDialogAsync` | Update a task. |
| `DeleteRecordAsync` | Delete tasks. |
| `IndentAsync`, `OutdentAsync` | Change task level. |
| `Toolbar`, `EnableItems`, `GanttToolbarItems` | Built-in toolbar. |
| `GanttEvents.TaskbarEditing`, `TaskbarEdited`, `CellEditing`, `EndEdit` | Editing events. |

## Enable editing

- `AllowEditing`: edit task data in grid cells.
- `AllowTaskbarEditing`: drag, resize and change progress of bars. Independent of `AllowEditing`.
- `AllowAdding`: add tasks.
- `AllowDeleting`: delete tasks.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.EditSettings>
        <gantt:GanttEditSettings AllowEditing="True"
                                 AllowTaskbarEditing="True"
                                 AllowAdding="True"
                                 AllowDeleting="True" />
    </gantt:SfGantt.EditSettings>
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
gantt.EditSettings = new GanttEditSettings
{
    AllowEditing = true,
    AllowTaskbarEditing = true,
    AllowAdding = true,
    AllowDeleting = true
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

## Edit in the grid

With `AllowEditing` set to `true`, edit values in grid cells. A committed edit updates the bound task object. The columns shown decide what you can edit. See Columns.

## Edit task bars

With `AllowTaskbarEditing` set to `true`:

- Drag a bar to move the task.
- Drag the left or right edge to change the start or end date.
- Drag the progress handle to change progress.

The bound object updates when the interaction ends. Use `TaskbarEditing` and `TaskbarEdited` to react.

## Add a task

With `AllowAdding` set to `true`, call `AddRecordAsync`. Pass the new task, and optionally a visible row index and a `RowPosition`: `Top` (default), `Bottom`, `Above`, `Below` or `Child`. The row index is ignored for `Top` and `Bottom`.

```csharp
// Add a task at the bottom.
await gantt.AddRecordAsync(
    new GanttTask
    {
        Id = 100,
        Name = "Review",
        StartDate = new DateTime(2021, 5, 24),
        EndDate = new DateTime(2021, 5, 28)
    },
    null,
    RowPosition.Bottom);

// Add a task as a child of the third visible row.
await gantt.AddRecordAsync(
    new GanttTask
    {
        Id = 101,
        Name = "Review notes",
        StartDate = new DateTime(2021, 5, 24),
        EndDate = new DateTime(2021, 5, 25)
    },
    2,
    RowPosition.Child);
```

`OpenAddDialogAsync` opens the add task dialog. It does nothing when `AllowAdding` is `false`.

```csharp
await gantt.OpenAddDialogAsync();
```

## Update a task

With `AllowEditing` set to `true`, call `UpdateRecordByIDAsync` with a task object that has the id to update. Its name, dates, milestone flag, progress and predecessors replace the stored values. `OpenEditDialogAsync` opens the edit dialog for a task id, or for the selected task when no id is given.

```csharp
await gantt.UpdateRecordByIDAsync(new GanttTask
{
    Id = 3,
    Name = "Target users (updated)",
    StartDate = new DateTime(2021, 4, 2),
    EndDate = new DateTime(2021, 4, 5),
    Progress = 80
});

// Open the edit dialog for task 3.
await gantt.OpenEditDialogAsync(3);
```

## Delete a task

With `AllowDeleting` set to `true`, call `DeleteRecordAsync` with an id. Without an id, the selected tasks are deleted. Deleting a task also removes its children and the predecessor links that point to it.

```csharp
// Delete task 7.
await gantt.DeleteRecordAsync(7);

// Delete the selected tasks.
await gantt.DeleteRecordAsync();
```

## Indent and outdent

`IndentAsync` makes the selected task a child of its previous sibling. `OutdentAsync` moves it up one level. Both do nothing without a selection.

```csharp
await gantt.IndentAsync();
await gantt.OutdentAsync();
```

## Toolbar

The `Toolbar` property shows a toolbar above the Gantt. Add built-in command names as strings: `Add`, `Edit`, `Delete`, `Update`, `Cancel`, `Indent`, `Outdent`, `ExpandAll`, `CollapseAll`. Names are not case-sensitive. Items show in the order given.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.EditSettings>
        <gantt:GanttEditSettings AllowEditing="True"
                                 AllowTaskbarEditing="True"
                                 AllowAdding="True"
                                 AllowDeleting="True" />
    </gantt:SfGantt.EditSettings>
    <gantt:SfGantt.Toolbar>
        <x:String>Add</x:String>
        <x:String>Edit</x:String>
        <x:String>Update</x:String>
        <x:String>Delete</x:String>
        <x:String>Cancel</x:String>
        <x:String>ExpandAll</x:String>
        <x:String>CollapseAll</x:String>
        <x:String>Indent</x:String>
        <x:String>Outdent</x:String>
    </gantt:SfGantt.Toolbar>
</gantt:SfGantt>
```

```csharp
using System.Collections.ObjectModel;

gantt.Toolbar = new ObservableCollection<object>
{
    "Add", "Edit", "Update", "Delete", "Cancel",
    "ExpandAll", "CollapseAll", "Indent", "Outdent"
};
```

To disable built-in items without removing them, call `EnableItems` with `GanttToolbarItems` values. A disabled item stays visible but cannot be tapped.

```csharp
gantt.EnableItems(new List<GanttToolbarItems> { GanttToolbarItems.Delete }, false);
```

Note: a `Syncfusion.Maui.Toolbar.SfToolbarItem` added to `Toolbar` is a custom item. Tapping it raises `OnToolbarClick`. Built-in commands run their action and do not raise it.

## Editing events

The events belong to the `GanttEvents` object.

- `TaskbarEditing`: before a bar interaction starts, and before an update through `UpdateRecordByIDAsync`. `TaskbarEditingEventArgs` has `Data`, `Action` (`ParentDrag`, `ChildDrag`, `MilestoneDrag`, `LeftResizing`, `RightResizing`, `ProgressResizing`), `EnablePredecessorValidation` (default `true`), `EnablePredecessorOffsetValidation` and `Cancel`.
- `TaskbarEdited`: after the edit is committed. `TaskbarEditedEventArgs` has `Data`, `PreviousData`, `Action`, `ColumnName` and `RecordIndex` (-1 when unknown).
- `CellEditing`: before a grid cell enters edit mode. Set `Cancel` to `true` to block it.
- `EndEdit`: after a cell or dialog edit is committed. Provides `TaskbarEditedEventArgs`.
- `DialogOpening`, `DialogOpened`, `DialogClosing`: raised around the add and edit dialogs.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents TaskbarEditing="OnTaskbarEditing"
                           TaskbarEdited="OnTaskbarEdited" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

```csharp
private void OnTaskbarEditing(object? sender, TaskbarEditingEventArgs e)
{
    // Do not allow milestones to be dragged.
    if (e.Action == "MilestoneDrag")
    {
        e.Cancel = true;
    }
}

private void OnTaskbarEdited(object? sender, TaskbarEditedEventArgs e)
{
    if (e.Data is GanttTask task)
    {
        Title = task.Name + " moved to " + task.StartDate.ToShortDateString();
    }
}
```

## See also

- Dependencies: how bar edits update predecessors.
- Selection: pick the task to edit.
- Events: details of every event.
