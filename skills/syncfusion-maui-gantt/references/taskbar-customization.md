# Taskbar Customization in .NET MAUI Gantt

SfGantt draws each task as a task bar in the timeline chart. You can change bar and progress colors, mark milestones, show labels and baselines, and set row and bar heights. Samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API

| API | Purpose |
| --- | --- |
| `ParentNodeSettings` (`GanttParentNodeSettings`) | Colors for parent task bars. Has `TaskBarBackground`, `ProgressBackground`, `ManualParentMarkerBackground`. |
| `ChildNodeSettings` (`GanttChildNodeSettings`) | Colors for child task bars. Has `TaskBarBackground`, `ProgressBackground`, `ManualTaskBarBackground`. |
| `GanttTaskFields.Progress`, `Milestone` | Map progress (0 to 100) and the milestone flag. |
| `ConvertToMilestone(id)` | Turns a task into a zero-duration milestone at run time. |
| `LabelSettings` (`GanttLabelSettings`) | `LeftLabel`, `RightLabel`, `TaskLabel` and their `...TextStyle` (`GanttTextStyle`). |
| `RenderBaseline`, `BaselineColor` | Show and color baselines. |
| `GanttTaskFields.BaseLineStartDate`, `BaseLineEndDate` | Map planned dates. |
| `RowHeight`, `TaskbarHeight` | Row height (default 48) and bar height. |
| `GridLines`, `ConnectorLineBackground`, `ConnectorLineWidth` | Grid and dependency line styling. |

## Task bar colors

Parent tasks and child tasks have separate settings. Create the settings objects, set the brushes, and assign them to `ParentNodeSettings` and `ChildNodeSettings`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.ParentNodeSettings>
        <gantt:GanttParentNodeSettings TaskBarBackground="#FFC107"
                                       ProgressBackground="#FF8F00" />
    </gantt:SfGantt.ParentNodeSettings>
    <gantt:SfGantt.ChildNodeSettings>
        <gantt:GanttChildNodeSettings TaskBarBackground="#80CBC4"
                                      ProgressBackground="#00796B" />
    </gantt:SfGantt.ChildNodeSettings>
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
gantt.ParentNodeSettings = new GanttParentNodeSettings
{
    TaskBarBackground = new SolidColorBrush(Color.FromArgb("#FFC107")),
    ProgressBackground = new SolidColorBrush(Color.FromArgb("#FF8F00"))
};
gantt.ChildNodeSettings = new GanttChildNodeSettings
{
    TaskBarBackground = new SolidColorBrush(Color.FromArgb("#80CBC4")),
    ProgressBackground = new SolidColorBrush(Color.FromArgb("#00796B"))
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

## Progress indicator

The completed part of a bar comes from the property mapped to `Progress`. The value is a percentage from 0 to 100. Use `ProgressBackground` to color it. To show the value as text, use `TaskLabel`.

## Milestones

A milestone is a task with no duration. It is drawn as a diamond at the start date. Map `Milestone` to a Boolean property.

```xaml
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
```

```csharp
new GanttTask
{
    Id = 5,
    Name = "Approval",
    StartDate = new DateTime(2021, 4, 8),
    EndDate = new DateTime(2021, 4, 8),
    Predecessors = "3,4",
    IsMilestone = true
}
```

To convert a task at run time, call `ConvertToMilestone` with the task id. It does nothing for an unknown id or a parent task.

```csharp
gantt.ConvertToMilestone("12");
```

## Labels

`LabelSettings` holds a `GanttLabelSettings` object. Each label value is the name of a task property. The value is formatted with the current culture. No label shows while the name is empty.

- `LeftLabel`: text left of the bar.
- `RightLabel`: text right of the bar.
- `TaskLabel`: text inside the bar.
- `LeftLabelTextStyle`, `RightLabelTextStyle`, `TaskLabelTextStyle`: a `GanttTextStyle` with `TextColor`, `FontSize`, `FontFamily`, `FontAttributes`, `FontAutoScalingEnabled`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.LabelSettings>
        <gantt:GanttLabelSettings LeftLabel="Name"
                                  TaskLabel="Progress">
            <gantt:GanttLabelSettings.LeftLabelTextStyle>
                <gantt:GanttTextStyle TextColor="#1C1B1F" FontSize="12" />
            </gantt:GanttLabelSettings.LeftLabelTextStyle>
            <gantt:GanttLabelSettings.TaskLabelTextStyle>
                <gantt:GanttTextStyle TextColor="White" FontSize="11" FontAttributes="Bold" />
            </gantt:GanttLabelSettings.TaskLabelTextStyle>
        </gantt:GanttLabelSettings>
    </gantt:SfGantt.LabelSettings>
</gantt:SfGantt>
```

```csharp
gantt.LabelSettings = new GanttLabelSettings
{
    LeftLabel = "Name",
    TaskLabel = "Progress",
    LeftLabelTextStyle = new GanttTextStyle { TextColor = Color.FromArgb("#1C1B1F"), FontSize = 12 },
    TaskLabelTextStyle = new GanttTextStyle { TextColor = Colors.White, FontSize = 11, FontAttributes = FontAttributes.Bold }
};
```

## Baseline

A baseline shows the planned dates under the task bar.

1. Add planned dates to the task class (for example `BaselineStartDate`, `BaselineEndDate`).
2. Map them with `BaseLineStartDate` and `BaseLineEndDate`.
3. Set `RenderBaseline` to `true` (default `false`).
4. Optionally set `BaselineColor`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               RenderBaseline="True"
               BaselineColor="#E57373">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               EndDate="EndDate"
                               Progress="Progress"
                               Child="Children"
                               BaseLineStartDate="BaselineStartDate"
                               BaseLineEndDate="BaselineEndDate" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
gantt.RenderBaseline = true;
gantt.BaselineColor = new SolidColorBrush(Color.FromArgb("#E57373"));
gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id",
    Name = "Name",
    StartDate = "StartDate",
    EndDate = "EndDate",
    Progress = "Progress",
    Child = "Children",
    BaseLineStartDate = "BaselineStartDate",
    BaseLineEndDate = "BaselineEndDate"
};
```

The task class needs the planned dates, for example `public DateTime BaselineStartDate { get; set; }` and `public DateTime BaselineEndDate { get; set; }`.

## Row height and task bar height

`RowHeight` sets the height of every row in the grid and chart (default `48`). `TaskbarHeight` sets the bar height. A value larger than the row height is limited to it. The bar stays centered.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               RowHeight="56"
               TaskbarHeight="24" />
```

```csharp
gantt.RowHeight = 56;
gantt.TaskbarHeight = 24;
```

## Grid lines and connector lines

`GridLines` accepts `Horizontal` (default), `Vertical`, `Both` and `None`. `ConnectorLineBackground` sets the color of dependency lines. `ConnectorLineWidth` sets their width (default `1`).

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               GridLines="Both"
               ConnectorLineBackground="#E64A19"
               ConnectorLineWidth="2" />
```

```csharp
gantt.GridLines = GridLine.Both;
gantt.ConnectorLineBackground = new SolidColorBrush(Color.FromArgb("#E64A19"));
gantt.ConnectorLineWidth = 2;
```

## See also

- Task Mapping: fields used by milestones and baselines.
- Dependencies: how connector lines are created.
