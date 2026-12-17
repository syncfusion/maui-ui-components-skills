# Timeline in .NET MAUI Gantt

The timeline is the header and chart area on the right side of `SfGantt`. The header has two tiers: a top tier that groups the cells of a bottom tier. You can change tier units, the date range, scrolling, and appearance. You can also add event markers and task indicators. The samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API summary

- `SfGantt.TimelineSettings` (`GanttTimelineSettings`) with `TopTier` and `BottomTier` (`GanttTimelineTierSettings`: `Mode`, `Count`, `Format`)
- `TimelineViewMode`: `None`, `Minutes`, `Hour`, `Day`, `Week`, `Month`, `Year`
- `SfGantt.DayWidth`
- `ProjectStartDate`, `ProjectEndDate`, `StartDate`, `EndDate`, `UpdateProjectDates`
- `ScrollToTimelineAsync`, `ScrollToTaskbarAsync`, `ScrollToTaskbarOnClick`
- `GanttTimelineSettings`: `Background`, `BorderBrush`, `BorderThickness`, `TimelineTextStyle` (`GanttTextStyle`)
- `EventMarkers` (`GanttEventMarker`), `GanttIndicator`, `GanttTaskFields.Indicators`
- `EnableTimelineVirtualization`

## Timeline tiers and view modes

The bottom tier sets the width of the timeline. The top tier groups its cells. By default, the top tier shows weeks and the bottom tier shows days.

| Property | Description |
| --- | --- |
| `Mode` | Unit of time of the tier (`TimelineViewMode`). Set the top tier to `None` to show one tier. |
| `Count` | Number of units each cell spans. Default is 1. |
| `Format` | .NET date and time format string for cell labels. When empty, a default is chosen for the mode. |

1. Create a `GanttTimelineSettings` object and assign it to `TimelineSettings`.
2. Set `Mode` on `TopTier` and `BottomTier`.
3. Optionally set `Count` and `Format`.

```xaml
<gantt:SfGantt x:Name="gantt"
               DataSource="{Binding Tasks}">
    <gantt:SfGantt.TimelineSettings>
        <gantt:GanttTimelineSettings>
            <gantt:GanttTimelineSettings.TopTier>
                <gantt:GanttTimelineTierSettings Mode="Month" Format="MMMM yyyy" />
            </gantt:GanttTimelineSettings.TopTier>
            <gantt:GanttTimelineSettings.BottomTier>
                <gantt:GanttTimelineTierSettings Mode="Week" />
            </gantt:GanttTimelineSettings.BottomTier>
        </gantt:GanttTimelineSettings>
    </gantt:SfGantt.TimelineSettings>
</gantt:SfGantt>
```

```csharp
gantt.TimelineSettings = new GanttTimelineSettings
{
    TopTier = new GanttTimelineTierSettings
    {
        Mode = TimelineViewMode.Month,
        Format = "MMMM yyyy"
    },
    BottomTier = new GanttTimelineTierSettings
    {
        Mode = TimelineViewMode.Week
    }
};
```

### Showing a single tier

Set the top tier `Mode` to `None`.
```csharp
gantt.TimelineSettings.TopTier.Mode = TimelineViewMode.None;
gantt.TimelineSettings.BottomTier.Mode = TimelineViewMode.Day;
gantt.TimelineSettings.BottomTier.Count = 2;
```

## Day width

`DayWidth` sets the width of one day in pixels. Increase it to zoom in. Decrease it to zoom out.

```csharp
gantt.DayWidth = 60;
```

## Project date range

By default, the range comes from the tasks. To set it yourself:

- `ProjectStartDate` is the first visible date. When `null`, the timeline starts at `StartDate`, or at the earliest task when `StartDate` is also `null`.
- `ProjectEndDate` is the last visible date. When `null`, the timeline ends at `EndDate`, or at the latest task.

```xaml
<gantt:SfGantt ProjectStartDate="2021-04-01" ProjectEndDate="2021-06-30" />
```

```csharp
gantt.ProjectStartDate = new DateTime(2021, 4, 1);
gantt.ProjectEndDate = new DateTime(2021, 6, 30);
```

`UpdateProjectDates` sets both dates at run time and builds the timeline again.

```csharp
gantt.UpdateProjectDates(new DateTime(2021, 4, 1), new DateTime(2021, 7, 31));
```

## Scrolling the timeline

- `ScrollToTimelineAsync` scrolls the chart horizontally to a date. The vertical position is kept.
- `ScrollToTaskbarAsync` scrolls to the task bar of a task, by id. Collapsed parents are expanded first.
- `ScrollToTaskbarOnClick` scrolls to the task bar when a row is selected. Default is `false`.

```csharp
await gantt.ScrollToTimelineAsync(new DateTime(2021, 5, 17));
await gantt.ScrollToTaskbarAsync(12);

gantt.ScrollToTaskbarOnClick = true;
```

## Timeline appearance

`GanttTimelineSettings` properties:

| Property | Description |
| --- | --- |
| `Background` | Background of the header. |
| `BorderBrush`, `BorderThickness` | Color and thickness of the border. |
| `TimelineTextStyle` | Text style of header labels, a `GanttTextStyle`. |
| `NonWorkingDayBackground` | Background of non-working days. |
| `HolidayBackground` | Background of holidays. |

```csharp
gantt.TimelineSettings.Background = new SolidColorBrush(Color.FromArgb("#F3EDF7"));
gantt.TimelineSettings.TimelineTextStyle = new GanttTextStyle
{
    TextColor = Color.FromArgb("#49454F"),
    FontSize = 12,
    FontAttributes = FontAttributes.Bold
};
```

## Event markers

An event marker draws a vertical line with a label at a day in the chart. Add `GanttEventMarker` objects to `EventMarkers`.

| Property | Description |
| --- | --- |
| `Day` | Day of the marker. The time part is ignored. A marker with the default value is not drawn. |
| `Label` | Label text. When empty, only the line is drawn. |
| `Top` | Vertical offset of the label. When `null`, labels stack automatically. |
| `StrokeColor` | Line color. When `null`, the theme color is used. |
| `LabelBackgroundColor` | Label background. When `null`, the theme color is used. |

`EventMarkerLineColor`, `EventMarkerLabelBackground`, and `EventMarkerLabelTextColor` on `TimelineSettings` set default colors for all markers.

```csharp
gantt.EventMarkers = new ObservableCollection<GanttEventMarker>
{
    new GanttEventMarker { Day = new DateTime(2021, 4, 12), Label = "Kick-off" },
    new GanttEventMarker { Day = new DateTime(2021, 5, 3), Label = "Review", StrokeColor = Colors.OrangeRed }
};
```

## Indicators

An indicator draws a name at a date in a task row. Add a collection of `GanttIndicator` objects (with `Date` and `Name`) to the task class, and map it with `GanttTaskFields.Indicators`. `IndicatorTextColor` on `TimelineSettings` changes the text color.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id" Name="Name" StartDate="StartDate"
                               EndDate="EndDate" Progress="Progress"
                               Child="Children" Indicators="Indicators" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
public class GanttTask
{
    public int Id { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public IList<GanttTask>? Children { get; set; }
    public List<GanttIndicator>? Indicators { get; set; }
}

new GanttTask
{
    Id = 3,
    Name = "Draft",
    StartDate = new DateTime(2021, 4, 11),
    EndDate = new DateTime(2021, 4, 17),
    Indicators = new List<GanttIndicator>
    {
        new GanttIndicator { Date = new DateTime(2021, 4, 4), Name = "Review" }
    }
}
```

## Timeline virtualization

For a long timeline, set `EnableTimelineVirtualization` to `true`. It changes only how the timeline is drawn. It does not change the hierarchy, expand state, selection, or visible tasks. Default is `false`.

```csharp
gantt.EnableTimelineVirtualization = true;
```
