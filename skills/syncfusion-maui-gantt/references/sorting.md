# Sorting in .NET MAUI Gantt

SfGantt sorts tasks by grid column values. The grid does the sorting, and the chart follows the grid row order. The hierarchy is kept: parent tasks and their children use the same criteria. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API

| API | Purpose |
| --- | --- |
| `AllowSorting` | Tap a column header to sort (default `false`). |
| `AllowMultiSorting` | Sort by several columns (default `false`). Takes precedence over `AllowSorting`. |
| `SortSettings` (`GanttSortSettings`) | Holds sort state. |
| `GanttSortSettings.Columns` | Collection of `SortColumnDescription` (`ColumnName`, `SortDirection`). |
| `GanttSortSettings.AllowUnSort` | Third header tap removes the sort (default `false`). |

## Sort by a single column

Set `AllowSorting` to `true`. Tap a header to sort. Tap again to change direction.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               AllowSorting="True">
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

gantt.AllowSorting = true;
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

## Sort by multiple columns

Set `AllowMultiSorting` to `true`. When it is `true`, the grid uses multiple sorting even if `AllowSorting` is `false`.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               AllowMultiSorting="True" />
```

```csharp
gantt.AllowMultiSorting = true;
```

## Sort from code

`SortSettings` holds a `GanttSortSettings` object. Add `SortColumnDescription` objects to its `Columns` collection. Each has:

- `ColumnName`: the task class property name mapped to the column.
- `SortDirection`: `Ascending` or `Descending`.

A header tap also adds its sort to this collection.

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:gantt="clr-namespace:Syncfusion.Maui.Gantt;assembly=Syncfusion.Maui.Gantt"
             xmlns:treegrid="clr-namespace:Syncfusion.Maui.TreeGrid;assembly=Syncfusion.Maui.TreeGrid"
             x:Class="YourAppNamespace.MainPage">
    <gantt:SfGantt DataSource="{Binding Tasks}"
                   AllowSorting="True">
        <gantt:SfGantt.SortSettings>
            <gantt:GanttSortSettings>
                <gantt:GanttSortSettings.Columns>
                    <treegrid:SortColumnDescription ColumnName="Name"
                                                    SortDirection="Ascending" />
                </gantt:GanttSortSettings.Columns>
            </gantt:GanttSortSettings>
        </gantt:SfGantt.SortSettings>
    </gantt:SfGantt>
</ContentPage>
```

```csharp
using System.ComponentModel;
using Syncfusion.Maui.TreeGrid;

gantt.AllowSorting = true;
gantt.SortSettings.Columns.Add(new SortColumnDescription
{
    ColumnName = "Name",
    SortDirection = ListSortDirection.Ascending
});
```

Note: sorting applies only when sorting is allowed and at least one sort column exists. Set `AllowSorting` or `AllowMultiSorting` to `true` before you add sort columns.

## Return to the unsorted order

Set `AllowUnSort` on `SortSettings` to `true`. A column then cycles through ascending, descending and unsorted.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               AllowSorting="True">
    <gantt:SfGantt.SortSettings>
        <gantt:GanttSortSettings AllowUnSort="True" />
    </gantt:SfGantt.SortSettings>
</gantt:SfGantt>
```

```csharp
gantt.AllowSorting = true;
gantt.SortSettings.AllowUnSort = true;
```

## See also

- Columns
- Row Drag and Drop
