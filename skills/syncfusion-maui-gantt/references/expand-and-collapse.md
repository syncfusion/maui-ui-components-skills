# Expand and Collapse in .NET MAUI Gantt

Tasks with child tasks are parent tasks. Tapping the expander icon of a parent shows or hides its children. The grid and chart stay in sync, so bars of collapsed children are hidden. You can also expand and collapse in code and handle related events. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API

| API | Purpose |
| --- | --- |
| `CollapseAllParentTasks` | Collapse parents on load. |
| `ExpandAll`, `CollapseAll` | Expand or collapse every task. |
| `ExpandAllAsync`, `CollapseAllAsync` | Async versions. They complete without waiting for the chart rebuild. |
| `ExpandNode`, `CollapseNode` | Act on a task object. |
| `ExpandByKeyAsync`, `CollapseByKeyAsync` | Act on a task id. |
| `GanttEvents.Expanding`, `Expanded`, `Collapsing`, `Collapsed` | Hierarchy events. |

## Collapse parent tasks on load

All tasks are expanded by default. Set `CollapseAllParentTasks` to `true` to show only root tasks.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               CollapseAllParentTasks="True">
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

gantt.CollapseAllParentTasks = true;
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

## Expand and collapse all tasks

`ExpandAll` and `CollapseAll` give the same result as `ExpandAllAsync` and `CollapseAllAsync`.

```xaml
<StackLayout>
    <HorizontalStackLayout Spacing="8">
        <Button Text="Expand all" Clicked="OnExpandAllClicked" />
        <Button Text="Collapse all" Clicked="OnCollapseAllClicked" />
    </HorizontalStackLayout>
    <gantt:SfGantt x:Name="gantt"
                   DataSource="{Binding Tasks}" />
</StackLayout>
```

```csharp
private void OnExpandAllClicked(object? sender, EventArgs e)
{
    gantt.ExpandAll();
}

private async void OnCollapseAllClicked(object? sender, EventArgs e)
{
    await gantt.CollapseAllAsync();
}
```

## Expand and collapse one task

- `ExpandNode` and `CollapseNode` take the task object from the data source.
- `ExpandByKeyAsync` and `CollapseByKeyAsync` take the task id. They do nothing for an unknown id or when the `Id` field is not mapped.

```csharp
// Expand and collapse by task object.
GanttViewModel viewModel = (GanttViewModel)BindingContext;
GanttTask marketStudy = viewModel.Tasks[1];
gantt.ExpandNode(marketStudy);
gantt.CollapseNode(marketStudy);

// Expand and collapse by task id.
await gantt.ExpandByKeyAsync(6);
await gantt.CollapseByKeyAsync(6);
```

Note: the toolbar items `ExpandAll` and `CollapseAll` run the same actions. See Editing for the toolbar.

## Events

The events belong to the `GanttEvents` object.

| Event | Argument type | Description |
| --- | --- | --- |
| `Expanding` | `TreeGridNodeExpandingEventArgs` | Before a task expands. Set `Cancel` to `true` to keep it collapsed. |
| `Expanded` | `TreeGridNodeExpandedEventArgs` | After a task expands and the visible tasks refresh. |
| `Collapsing` | `TreeGridNodeCollapsingEventArgs` | Before a task collapses. Set `Cancel` to `true` to keep it expanded. |
| `Collapsed` | `TreeGridNodeCollapsedEventArgs` | After a task collapses and the visible tasks refresh. |

This sample keeps the task with id `1` always expanded:

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttEvents>
        <gantt:GanttEvents Collapsing="OnCollapsing"
                           Expanded="OnExpanded" />
    </gantt:SfGantt.GanttEvents>
</gantt:SfGantt>
```

```csharp
using Syncfusion.Maui.TreeGrid;

private void OnCollapsing(object? sender, TreeGridNodeCollapsingEventArgs e)
{
    if (e.Node is GanttTask task && task.Id == 1)
    {
        e.Cancel = true;
    }
}

private void OnExpanded(object? sender, TreeGridNodeExpandedEventArgs e)
{
    if (e.Node is GanttTask task)
    {
        System.Diagnostics.Debug.WriteLine($"{task.Name} expanded");
    }
}
```

## See also

- Data Binding
- Events
