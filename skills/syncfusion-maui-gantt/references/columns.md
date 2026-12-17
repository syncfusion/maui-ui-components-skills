# Columns in .NET MAUI Gantt

`SfGantt` shows tasks in a grid on the left and a timeline chart on the right. The `Columns` collection defines the grid columns. It holds `GanttColumn` objects. `GanttColumn` inherits from the TreeGrid column class, so it supports the same column properties. The samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API summary

- `SfGantt.Columns`, `GanttColumn`
- `SfGantt.AutoGenerateColumnsMode`: `None`, `Reset`, `ResetAll`, `RetainOld`, `SmartReset`
- Column properties: `MappingName`, `HeaderText`, `Width`, `MinimumWidth`, `MaximumWidth`, `ColumnWidthMode`, `Format`, `Visible`
- `SfGantt.AllowResizing`, `SfGantt.AllowReordering`, `SfGantt.FrozenColumns`

## Auto-generated columns

The Gantt generates columns from the task class properties. `AutoGenerateColumnsMode` controls this. The default is `Reset`.

| Mode | Description |
| --- | --- |
| `None` | Shows only columns in the `Columns` collection. |
| `Reset` | Keeps configured columns and generates columns for the remaining properties. Default. |
| `ResetAll` | Clears all columns, including configured ones, when the data source changes, then regenerates them. |
| `RetainOld` | Generates columns for all properties when no columns are defined. Otherwise keeps existing columns and generates no more. |
| `SmartReset` | Keeps configured columns and columns whose `MappingName` matches a property of the new data source. Generates columns for new properties. |

These values come from the `AutoGenerateColumnsMode` enumeration of the .NET MAUI TreeGrid.

## Custom columns

To show a specific set of columns:

1. Set `AutoGenerateColumnsMode` to `None`.
2. Add a `GanttColumn` to `SfGantt.Columns` for each property.
3. Set `MappingName` and `HeaderText` on each column.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               AutoGenerateColumnsMode="None">
    <gantt:SfGantt.Columns>
        <gantt:GanttColumn MappingName="Id" HeaderText="ID" Width="60" />
        <gantt:GanttColumn MappingName="Name" HeaderText="Task Name" MinimumWidth="150" ColumnWidthMode="Fill" />
        <gantt:GanttColumn MappingName="StartDate" HeaderText="Start Date" Format="MM/dd/yyyy" Width="110" />
        <gantt:GanttColumn MappingName="EndDate" HeaderText="End Date" Format="MM/dd/yyyy" Width="110" />
        <gantt:GanttColumn MappingName="Progress" HeaderText="Progress" Width="85" />
    </gantt:SfGantt.Columns>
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
gantt.AutoGenerateColumnsMode = AutoGenerateColumnsMode.None;

gantt.Columns.Add(new GanttColumn { MappingName = "Id", HeaderText = "ID", Width = 60 });
gantt.Columns.Add(new GanttColumn { MappingName = "Name", HeaderText = "Task Name", MinimumWidth = 150, ColumnWidthMode = TreeGridColumnWidthMode.Fill });
gantt.Columns.Add(new GanttColumn { MappingName = "StartDate", HeaderText = "Start Date", Format = "MM/dd/yyyy", Width = 110 });
gantt.Columns.Add(new GanttColumn { MappingName = "EndDate", HeaderText = "End Date", Format = "MM/dd/yyyy", Width = 110 });
gantt.Columns.Add(new GanttColumn { MappingName = "Progress", HeaderText = "Progress", Width = 85 });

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

Note: `AutoGenerateColumnsMode` and `TreeGridColumnWidthMode` belong to the .NET MAUI TreeGrid. Add `using Syncfusion.Maui.TreeGrid;` in the C# file. The `Columns` collection does not track reordering by dragging.

## Hiding a column

Set `Visible` to `false`. Column property changes take effect without refreshing the Gantt.

```xaml
<gantt:GanttColumn MappingName="Progress" HeaderText="Progress" Visible="False" />
```

```csharp
gantt.Columns[4].Visible = false;
```

## Column width

Set `Width` for a fixed width. To size from content or share remaining space, use `ColumnWidthMode` with `MinimumWidth` and `MaximumWidth`. `ColumnWidthMode` has no effect when `Width` is set.

```xaml
<gantt:GanttColumn MappingName="Name" HeaderText="Task Name" MinimumWidth="150" ColumnWidthMode="Fill" />
<gantt:GanttColumn MappingName="Id" HeaderText="ID" Width="60" />
```

```csharp
gantt.Columns.Add(new GanttColumn { MappingName = "Name", HeaderText = "Task Name", MinimumWidth = 150, ColumnWidthMode = TreeGridColumnWidthMode.Fill });
gantt.Columns.Add(new GanttColumn { MappingName = "Id", HeaderText = "ID", Width = 60 });
```

## Resizing columns

`AllowResizing` lets users drag a header edge to resize a column. Default is `false`.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               AllowResizing="True" />
```

```csharp
gantt.AllowResizing = true;
```

## Reordering columns

`AllowReordering` lets users drag a header to reorder columns. Default is `false`.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               AllowReordering="True" />
```

```csharp
gantt.AllowReordering = true;
```

## Freezing columns

`FrozenColumns` sets how many columns stay fixed on the left while the others scroll. Default is `0`.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               FrozenColumns="1" />
```

```csharp
gantt.FrozenColumns = 1;
```
