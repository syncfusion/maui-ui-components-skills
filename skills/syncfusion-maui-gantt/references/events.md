# SfGantt Events

All SfGantt events live in the `GanttEvents` class. Read them through `gantt.GanttEvents`. The object is created automatically.

## Attach handlers

Use XAML:

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents Created="OnCreated"
                           RowSelected="OnRowSelected" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

Or use C#:

```csharp
gantt.GanttEvents.Created += OnCreated;
gantt.GanttEvents.RowSelected += OnRowSelected;
```

Some argument classes come from other Syncfusion controls. Add these `using` directives:

- `Syncfusion.Maui.TreeGrid`: selection, hierarchy and cell editing events.
- `Syncfusion.Maui.Toolbar`: toolbar event.
- `Syncfusion.Maui.GridSplitter`: splitter events.

The samples use `GanttTask` (a task model with `Id`, `Name`, `StartDate`, `Progress`, `IsMilestone`) and `GanttViewModel` from Getting Started. Every XAML example below sets the event on `<gantt:GanttEvents ... />` inside `<gantt:SfGantt.GanttEvents>` as shown above.

## Event summary

| Group | Events |
| --- | --- |
| Lifecycle | Loading, Created, DataBound, Destroyed |
| Selection | RowSelecting, RowSelected |
| Hierarchy | Expanding, Expanded, Collapsing, Collapsed |
| Editing | TaskbarEditing, TaskbarEdited, CellEditing, EndEdit |
| Dialog | DialogOpening, DialogOpened, DialogClosing |
| Toolbar | OnToolbarClick |
| Dependency | TaskConnectorChanging, TaskConnectorChanged |
| Row drag and drop | RowDragStarting, RowDropping, RowDropped |
| Splitter | SplitterCreated, SplitterResizeStarted, SplitterResizing, SplitterResized |

## Lifecycle events

### Loading

Occurs once before the Gantt builds its tasks and layout. Args: `EventArgs` (no data). Use it for setup before the first render.

```xaml
<gantt:GanttEvents Loading="OnLoading" />
```

```csharp
gantt.GanttEvents.Loading += OnLoading;

private void OnLoading(object? sender, EventArgs e)
{
    // Runs once, before the first layout.
    System.Diagnostics.Debug.WriteLine("Gantt loading");
}
```

### Created

Occurs once after the first layout renders. Args: `EventArgs`. Use it for actions that need a rendered Gantt, such as scrolling to a date.

```xaml
<gantt:GanttEvents Created="OnCreated" />
```

```csharp
gantt.GanttEvents.Created += OnCreated;

private async void OnCreated(object? sender, EventArgs e)
{
    // Runs once, after the first layout.
    await gantt.ScrollToTimelineAsync(new DateTime(2021, 5, 1));
}
```

### DataBound

Occurs after the task data is processed and rendered. Args: `EventArgs`. Use it to hide a loading indicator.

```xaml
<gantt:GanttEvents DataBound="OnDataBound" />
```

```csharp
gantt.GanttEvents.DataBound += OnDataBound;

private void OnDataBound(object? sender, EventArgs e)
{
    loadingIndicator.IsRunning = false;
}
```

### Destroyed

Occurs when the handler is detached and the control is being disposed. Args: `EventArgs`. Use it to release resources.

```xaml
<gantt:GanttEvents Destroyed="OnDestroyed" />
```

```csharp
gantt.GanttEvents.Destroyed += OnDestroyed;

private void OnDestroyed(object? sender, EventArgs e)
{
    System.Diagnostics.Debug.WriteLine("Gantt destroyed");
}
```

## Selection events

### RowSelecting

Occurs before the selection changes. Args: `TreeGridSelectionChangingEventArgs`.

| Property | Description |
| --- | --- |
| `AddedRows` | Items about to be added to the selection. |
| `RemovedRows` | Items about to be removed from the selection. |
| `Cancel` | Set to true to cancel the selection change. |

```xaml
<gantt:GanttEvents RowSelecting="OnRowSelecting" />
```

```csharp
gantt.GanttEvents.RowSelecting += OnRowSelecting;

private void OnRowSelecting(object? sender, TreeGridSelectionChangingEventArgs e)
{
    if (e.AddedRows.OfType<GanttTask>().Any(task => task.IsMilestone))
    {
        e.Cancel = true;
    }
}
```

### RowSelected

Occurs after the selection changes. Args: `TreeGridSelectionChangedEventArgs`.

| Property | Description |
| --- | --- |
| `AddedRows` | Items added to the selection. |
| `RemovedRows` | Items removed from the selection. |

```xaml
<gantt:GanttEvents RowSelected="OnRowSelected" />
```

```csharp
gantt.GanttEvents.RowSelected += OnRowSelected;

private void OnRowSelected(object? sender, TreeGridSelectionChangedEventArgs e)
{
    if (e.AddedRows.OfType<GanttTask>().FirstOrDefault() is GanttTask task)
    {
        titleLabel.Text = task.Name;
    }
}
```

## Hierarchy events

### Expanding

Occurs before a parent task expands. Args: `TreeGridNodeExpandingEventArgs`.

| Property | Description |
| --- | --- |
| `Node` | The task that is expanding. |
| `Cancel` | Set to true to keep the task collapsed. |

```xaml
<gantt:GanttEvents Expanding="OnExpanding" />
```

```csharp
gantt.GanttEvents.Expanding += OnExpanding;

private void OnExpanding(object? sender, TreeGridNodeExpandingEventArgs e)
{
    if (e.Node is GanttTask task && task.Id == 6)
    {
        e.Cancel = true;
    }
}
```

### Expanded

Occurs after a parent task expands and the visible tasks refresh. Args: `TreeGridNodeExpandedEventArgs`.

| Property | Description |
| --- | --- |
| `Node` | The task that expanded. |

```xaml
<gantt:GanttEvents Expanded="OnExpanded" />
```

```csharp
gantt.GanttEvents.Expanded += OnExpanded;

private void OnExpanded(object? sender, TreeGridNodeExpandedEventArgs e)
{
    if (e.Node is GanttTask task)
    {
        System.Diagnostics.Debug.WriteLine($"{task.Name} expanded");
    }
}
```

### Collapsing

Occurs before a parent task collapses. Args: `TreeGridNodeCollapsingEventArgs`.

| Property | Description |
| --- | --- |
| `Node` | The task that is collapsing. |
| `Cancel` | Set to true to keep the task expanded. |

```xaml
<gantt:GanttEvents Collapsing="OnCollapsing" />
```

```csharp
gantt.GanttEvents.Collapsing += OnCollapsing;

private void OnCollapsing(object? sender, TreeGridNodeCollapsingEventArgs e)
{
    if (e.Node is GanttTask task && task.Id == 1)
    {
        e.Cancel = true;
    }
}
```

### Collapsed

Occurs after a parent task collapses and the visible tasks refresh. Args: `TreeGridNodeCollapsedEventArgs`.

| Property | Description |
| --- | --- |
| `Node` | The task that collapsed. |

```xaml
<gantt:GanttEvents Collapsed="OnCollapsed" />
```

```csharp
gantt.GanttEvents.Collapsed += OnCollapsed;

private void OnCollapsed(object? sender, TreeGridNodeCollapsedEventArgs e)
{
    if (e.Node is GanttTask task)
    {
        System.Diagnostics.Debug.WriteLine($"{task.Name} collapsed");
    }
}
```

## Editing events

### TaskbarEditing

Occurs before a task bar is dragged, resized or has its progress changed, and before a task is updated from code. Args: `TaskbarEditingEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | The task being edited. |
| `Action` | ParentDrag, ChildDrag, MilestoneDrag, LeftResizing, RightResizing or ProgressResizing. |
| `EnablePredecessorValidation` | Set to false to skip predecessor validation for this edit. Defaults to the Gantt's `EnablePredecessorValidation`. |
| `EnablePredecessorOffsetValidation` | Set to true to stop a task bar from being dragged beyond the date its predecessors allow. |
| `Cancel` | Set to true to cancel the edit and leave the data unchanged. |

```xaml
<gantt:GanttEvents TaskbarEditing="OnTaskbarEditing" />
```

```csharp
gantt.GanttEvents.TaskbarEditing += OnTaskbarEditing;

private void OnTaskbarEditing(object? sender, TaskbarEditingEventArgs e)
{
    if (e.Data is GanttTask task && task.Progress >= 100)
    {
        e.Cancel = true;
    }
}
```

### TaskbarEdited

Occurs after a task bar edit is committed to the data source. Args: `TaskbarEditedEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | The task after the edit. |
| `PreviousData` | A copy of the task from before the edit. |
| `Action` | ParentDrag, ChildDrag, MilestoneDrag, LeftResizing, RightResizing or ProgressResizing. |
| `ColumnName` | Mapping name of the edited column, when the edit came from a grid cell. |
| `RecordIndex` | Index of the edited task in the data source, or -1 when unknown. |

```xaml
<gantt:GanttEvents TaskbarEdited="OnTaskbarEdited" />
```

```csharp
gantt.GanttEvents.TaskbarEdited += OnTaskbarEdited;

private void OnTaskbarEdited(object? sender, TaskbarEditedEventArgs e)
{
    if (e.Data is GanttTask task && e.PreviousData is GanttTask previous)
    {
        System.Diagnostics.Debug.WriteLine($"{task.Name}: {previous.StartDate} -> {task.StartDate}");
    }
}
```

### CellEditing

Occurs before a grid cell enters edit mode. Args: `TreeGridCurrentCellBeginEditEventArgs`.

| Property | Description |
| --- | --- |
| `Column` | Column of the cell being edited. |
| `RowColumnIndex` | Row and column index of the cell. |
| `Cancel` | Set to true to keep the cell out of edit mode. |

```xaml
<gantt:GanttEvents CellEditing="OnCellEditing" />
```

```csharp
gantt.GanttEvents.CellEditing += OnCellEditing;

private void OnCellEditing(object? sender, TreeGridCurrentCellBeginEditEventArgs e)
{
    if (e.Column?.MappingName == "Id")
    {
        e.Cancel = true;
    }
}
```

### EndEdit

Occurs after an edit from a grid cell or the edit dialog is committed. Args: `TaskbarEditedEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | The task after the edit. |
| `PreviousData` | A copy of the task from before the edit. |
| `Action` | The editing action. |
| `ColumnName` | Mapping name of the edited column. |
| `RecordIndex` | Index of the edited task in the data source, or -1 when unknown. |

```xaml
<gantt:GanttEvents EndEdit="OnEndEdit" />
```

```csharp
gantt.GanttEvents.EndEdit += OnEndEdit;

private void OnEndEdit(object? sender, TaskbarEditedEventArgs e)
{
    if (e.Data is GanttTask task)
    {
        System.Diagnostics.Debug.WriteLine($"{task.Name} edited in {e.ColumnName}");
    }
}
```

## Dialog events

### DialogOpening

Occurs before the add or edit dialog opens. Args: `GanttDialogOpenEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | The task being edited. Null when a task is added. |
| `IsEditAction` | true for the edit dialog, false for the add dialog. |
| `Cancel` | Set to true to stop the dialog from opening. |

```xaml
<gantt:GanttEvents DialogOpening="OnDialogOpening" />
```

```csharp
gantt.GanttEvents.DialogOpening += OnDialogOpening;

private void OnDialogOpening(object? sender, GanttDialogOpenEventArgs e)
{
    if (e.IsEditAction && e.Data is GanttTask task && task.IsMilestone)
    {
        e.Cancel = true;
    }
}
```

### DialogOpened

Occurs after the add or edit dialog opens. Args: `GanttDialogOpenedEventArgs`.

| Property | Description |
| --- | --- |
| `Action` | true when the dialog edits a task, false when it adds one. |
| `Data` | The task associated with the dialog. |

```xaml
<gantt:GanttEvents DialogOpened="OnDialogOpened" />
```

```csharp
gantt.GanttEvents.DialogOpened += OnDialogOpened;

private void OnDialogOpened(object? sender, GanttDialogOpenedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine(e.Action ? "Edit dialog opened" : "Add dialog opened");
}
```

### DialogClosing

Occurs before the add or edit dialog closes. Args: `GanttDialogCloseEventArgs`.

| Property | Description |
| --- | --- |
| `CloseBy` | How the dialog closes: Icon, Cancel, Escape, Save or Enter (`CloseAction`). |
| `Data` | The task that is edited or added. |
| `DialogType` | Add or Edit. |
| `Cancel` | Set to true to keep the dialog open. |

```xaml
<gantt:GanttEvents DialogClosing="OnDialogClosing" />
```

```csharp
gantt.GanttEvents.DialogClosing += OnDialogClosing;

private void OnDialogClosing(object? sender, GanttDialogCloseEventArgs e)
{
    if (e.CloseBy == CloseAction.Save && e.Data is GanttTask task && string.IsNullOrWhiteSpace(task.Name))
    {
        e.Cancel = true;
    }
}
```

## Toolbar events

### OnToolbarClick

Occurs when a custom toolbar item is tapped. Built-in items such as Add and Delete run their own action and do not raise this event. Args: `ToolbarTappedEventArgs`. Use it to run a command from an `SfToolbarItem` in the `Toolbar` collection.

| Property | Description |
| --- | --- |
| `NewToolbarItem` | The toolbar item that was tapped. |
| `PreviousToolbarItem` | The item that was tapped before. |

```xaml
<gantt:GanttEvents OnToolbarClick="OnOnToolbarClick" />
```

```csharp
gantt.GanttEvents.OnToolbarClick += OnOnToolbarClick;

private void OnOnToolbarClick(object? sender, ToolbarTappedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine(e.NewToolbarItem?.Name);
}
```

## Dependency events

### TaskConnectorChanging

Occurs before a change of a task's predecessors is committed. Args: `TaskConnectorChangeEventArgs`.

| Property | Description |
| --- | --- |
| `IsStartPredecessor` | true when the predecessor's connection point is its start, false when it is its finish. |
| `PredecessorData` | The predecessor task. |
| `SuccessorData` | The successor task. |
| `Cancel` | Set to true to reject the change. |

```xaml
<gantt:GanttEvents TaskConnectorChanging="OnTaskConnectorChanging" />
```

```csharp
gantt.GanttEvents.TaskConnectorChanging += OnTaskConnectorChanging;

private void OnTaskConnectorChanging(object? sender, TaskConnectorChangeEventArgs e)
{
    if (e.PredecessorData is GanttTask predecessor && predecessor.IsMilestone)
    {
        e.Cancel = true;
    }
}
```

### TaskConnectorChanged

Occurs after a change of a task's predecessors is committed. Args: `TaskConnectorChangedEventArgs`.

| Property | Description |
| --- | --- |
| `IsStartPredecessor` | true when the predecessor's connection point is its start. |
| `IsStartSuccessor` | true when the successor's connection point is its start. |
| `PredecessorData` | The predecessor task. |
| `SuccessorData` | The successor task. |

```xaml
<gantt:GanttEvents TaskConnectorChanged="OnTaskConnectorChanged" />
```

```csharp
gantt.GanttEvents.TaskConnectorChanged += OnTaskConnectorChanged;

private void OnTaskConnectorChanged(object? sender, TaskConnectorChangedEventArgs e)
{
    if (e.PredecessorData is GanttTask predecessor && e.SuccessorData is GanttTask successor)
    {
        System.Diagnostics.Debug.WriteLine($"{predecessor.Name} -> {successor.Name}");
    }
}
```

## Row drag and drop events

Row drag and drop needs `AllowRowDragAndDrop` set to true.

### RowDragStarting

Occurs before a row drag begins. Args: `RowDragStartingEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | Tasks of the rows about to be dragged. |
| `Cancel` | Set to true to cancel the drag. |

```xaml
<gantt:GanttEvents RowDragStarting="OnRowDragStarting" />
```

```csharp
gantt.GanttEvents.RowDragStarting += OnRowDragStarting;

private void OnRowDragStarting(object? sender, RowDragStartingEventArgs e)
{
    if (e.Data.OfType<GanttTask>().Any(task => task.IsMilestone))
    {
        e.Cancel = true;
    }
}
```

### RowDropping

Occurs before a drop is committed. Args: `RowDroppingEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | Tasks of the dragged rows. |
| `TargetData` | Task of the target row. |
| `DropPosition` | DropAbove, DropBelow or DropAsChild. |
| `PreviousParentData` | Current parent of the first dragged row, or null for a root task. |
| `NewParentData` | Parent after the drop, or null for a root task. |
| `Cancel` | Set to true to cancel the drop. |

```xaml
<gantt:GanttEvents RowDropping="OnRowDropping" />
```

```csharp
gantt.GanttEvents.RowDropping += OnRowDropping;

private void OnRowDropping(object? sender, RowDroppingEventArgs e)
{
    if (e.NewParentData is GanttTask parent && parent.IsMilestone)
    {
        e.Cancel = true;
    }
}
```

### RowDropped

Occurs after the hierarchy, grid and chart are synchronized. Args: `RowDroppedEventArgs`.

| Property | Description |
| --- | --- |
| `Data` | Tasks of the dragged rows. |
| `TargetData` | Task of the target row. |
| `DropPosition` | DropAbove, DropBelow or DropAsChild. |
| `PreviousParentData` | Previous parent of the first dragged row, or null for a root task. |
| `NewParentData` | Parent after the drop, or null for a root task. |

```xaml
<gantt:GanttEvents RowDropped="OnRowDropped" />
```

```csharp
gantt.GanttEvents.RowDropped += OnRowDropped;

private void OnRowDropped(object? sender, RowDroppedEventArgs e)
{
    if (e.NewParentData is GanttTask parent)
    {
        System.Diagnostics.Debug.WriteLine($"Moved under {parent.Name}");
    }
}
```

## Splitter events

### SplitterCreated

Occurs once after the splitter is created, after Loading. Args: `EventArgs`. Use it to adjust the splitter.

```xaml
<gantt:GanttEvents SplitterCreated="OnSplitterCreated" />
```

```csharp
gantt.GanttEvents.SplitterCreated += OnSplitterCreated;

private async void OnSplitterCreated(object? sender, EventArgs e)
{
    await gantt.SetSplitterPositionAsync("30%");
}
```

### SplitterResizeStarted

Occurs when splitter dragging starts. Args: `GridSplitterResizeStartedEventArgs`.

| Property | Description |
| --- | --- |
| `Cancel` | Set to true to cancel the resize. |
| `Indexes` | Indexes of the panes being resized. |
| `Panes` | The panes being resized. |

```xaml
<gantt:GanttEvents SplitterResizeStarted="OnSplitterResizeStarted" />
```

```csharp
gantt.GanttEvents.SplitterResizeStarted += OnSplitterResizeStarted;

private void OnSplitterResizeStarted(object? sender, GridSplitterResizeStartedEventArgs e)
{
    e.Cancel = true;
}
```

### SplitterResizing

Occurs while the splitter is dragged. Args: `GridSplitterResizingEventArgs`.

| Property | Description |
| --- | --- |
| `Indexes` | Indexes of the panes being resized. |

```xaml
<gantt:GanttEvents SplitterResizing="OnSplitterResizing" />
```

```csharp
gantt.GanttEvents.SplitterResizing += OnSplitterResizing;

private void OnSplitterResizing(object? sender, GridSplitterResizingEventArgs e)
{
    System.Diagnostics.Debug.WriteLine("Splitter resizing");
}
```

### SplitterResized

Occurs when splitter dragging ends. Args: `GridSplitterResizeEndedEventArgs`. Use it to save the new position.

| Property | Description |
| --- | --- |
| `Indexes` | Indexes of the panes that were resized. |
| `Panes` | The panes that were resized. |

```xaml
<gantt:GanttEvents SplitterResized="OnSplitterResized" />
```

```csharp
gantt.GanttEvents.SplitterResized += OnSplitterResized;

private void OnSplitterResized(object? sender, GridSplitterResizeEndedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine("Splitter resized");
}
```
