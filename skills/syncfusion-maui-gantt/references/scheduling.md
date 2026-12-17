# Scheduling in .NET MAUI Gantt

`SfGantt` can calculate task dates automatically. It uses the project calendar (work week, working hours, holidays) and the task dependencies. This page covers the scheduling modes and calendar options. The samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API summary

- `SfGantt.TaskMode` with `GanttScheduleMode`: `Auto`, `Manual`, `Custom`
- `GanttTaskFields.Manual`
- `SfGantt.AutoCalculateDateScheduling`
- `SfGantt.WorkWeek`, `SfGantt.DayWorkingTimeCollection` (`GanttDayWorkingTime`)
- `SfGantt.IncludeWeekend`, `SfGantt.HighlightWeekends`
- `SfGantt.Holidays` (`GanttHoliday`), `SfGantt.ShowHolidays`
- `GanttTimelineSettings`: `NonWorkingDayBackground`, `HolidayBackground`, `HolidayLabelTextColor`

## Scheduling mode

`TaskMode` sets how task dates are scheduled. It takes a `GanttScheduleMode` value. The default is `Auto`.

| Mode | Description |
| --- | --- |
| `Auto` | The Gantt owns the task dates. The project calendar, dependencies, and start date snapping apply. Results are written back to the data source. |
| `Manual` | Task dates from the data source are used as they are. The calendar is skipped. |
| `Custom` | The mode is chosen per task through the `Manual` task field. A task with a `null` or unmapped value is scheduled as `Auto`. |

For `Custom` mode, add a `bool` property such as `IsManual` to the task class and map it with `GanttTaskFields.Manual`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}"
               TaskMode="Custom">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               EndDate="EndDate"
                               Progress="Progress"
                               Child="Children"
                               Dependency="Predecessors"
                               Manual="IsManual" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
SfGantt gantt = new SfGantt();
GanttViewModel viewModel = new GanttViewModel();

gantt.TaskMode = GanttScheduleMode.Custom;
gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id",
    Name = "Name",
    StartDate = "StartDate",
    EndDate = "EndDate",
    Progress = "Progress",
    Child = "Children",
    Dependency = "Predecessors",
    Manual = "IsManual"
};

gantt.DataSource = viewModel.Tasks;
Content = gantt;
```

```csharp
public class GanttTask
{
    public int Id { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public double Progress { get; set; }
    public string? Predecessors { get; set; }

    // true: the task dates are used as they are. false: the Gantt schedules the task.
    public bool IsManual { get; set; }

    public IList<GanttTask>? Children { get; set; }
}
```

Example data (excerpt): tasks 2 and 3 are manual, task 4 is scheduled by the Gantt.

```csharp
new GanttTask
{
    Id = 1, Name = "Concept",
    StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 8),
    Children = new List<GanttTask>
    {
        new GanttTask { Id = 2, Name = "Product usage", StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 8), Progress = 30, IsManual = true },
        new GanttTask { Id = 3, Name = "Target users", StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 4), Progress = 40, IsManual = true },
        new GanttTask { Id = 4, Name = "Sketch & notes", StartDate = new DateTime(2021, 4, 5), EndDate = new DateTime(2021, 4, 8), Progress = 30, Predecessors = "2" },
    }
}
```

By default, the Gantt calculates the missing value among start date, end date, and duration from the other two. Set `AutoCalculateDateScheduling` to `false` to use the data source values as they are.

## Work week

`WorkWeek` sets the working days. The default is Monday to Friday. Tasks are not scheduled on days outside the work week.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               HighlightWeekends="True">
</gantt:SfGantt>
```

```csharp
gantt.WorkWeek = new List<DayOfWeek>
{
    DayOfWeek.Monday,
    DayOfWeek.Tuesday,
    DayOfWeek.Wednesday,
    DayOfWeek.Thursday,
    DayOfWeek.Friday,
    DayOfWeek.Saturday
};
```

## Working hours

`DayWorkingTimeCollection` sets the working time ranges of a day. Each `GanttDayWorkingTime` has `From` and `To` values in hours, from 0 to 24. When the collection is empty, the hours are 08:00 to 12:00 and 13:00 to 17:00. An invalid range, such as `From` greater than or equal to `To`, is ignored.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}">
    <gantt:SfGantt.DayWorkingTimeCollection>
        <gantt:GanttDayWorkingTime From="9" To="12" />
        <gantt:GanttDayWorkingTime From="13" To="18" />
    </gantt:SfGantt.DayWorkingTimeCollection>
</gantt:SfGantt>
```

```csharp
gantt.DayWorkingTimeCollection = new ObservableCollection<GanttDayWorkingTime>
{
    new GanttDayWorkingTime(9, 12),
    new GanttDayWorkingTime(13, 18)
};
```

## Weekends

- `IncludeWeekend` makes every day outside `WorkWeek` a working day for scheduling, except holidays. Default is `false`.
- `HighlightWeekends` highlights days outside `WorkWeek` in the timeline. It changes only the look, not the scheduling. Default is `false`.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               IncludeWeekend="False"
               HighlightWeekends="True" />
```

```csharp
gantt.IncludeWeekend = false;
gantt.HighlightWeekends = true;
```

To change the highlight color, set `NonWorkingDayBackground` on `TimelineSettings`.

## Holidays

`Holidays` holds `GanttHoliday` objects. A holiday is never a working day.

- `From`: first day of the holiday.
- `To`: last day. With no end date, the holiday lasts one day. The time part is ignored.
- `Label`: text shown in the timeline.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}"
               TaskMode="Auto">
    <gantt:SfGantt.Holidays>
        <gantt:GanttHoliday From="2021-02-19" To="2021-02-19" Label="Presidents Day" />
        <gantt:GanttHoliday From="2021-04-15" To="2021-04-17" Label="Spring break" />
    </gantt:SfGantt.Holidays>
</gantt:SfGantt>
```

```csharp
gantt.Holidays = new ObservableCollection<GanttHoliday>
{
    new GanttHoliday { From = new DateTime(2021, 2, 19), To = new DateTime(2021, 2, 19), Label = "Presidents Day" },
    new GanttHoliday { From = new DateTime(2021, 4, 15), To = new DateTime(2021, 4, 17), Label = "Spring break" }
};
```

`ShowHolidays` shows or hides holidays in the timeline. Default is `true`. `HolidayBackground` and `HolidayLabelTextColor` on `TimelineSettings` change the colors.

## See also

Dependencies and Timeline reference files.
