# SfGantt API Reference

Condensed list of public members of `SfGantt` (namespace `Syncfusion.Maui.Gantt`) and its settings classes. The source docs do not list default values, so none are given here. Events are in `events.md`.

## SfGantt properties

### Data

| Name | Type | Purpose |
| --- | --- | --- |
| `DataSource` | `IEnumerable?` | Task records bound to the control. |
| `GanttTaskFields` | `GanttTaskFields?` | Maps task property names from the data source. |
| `AutoCalculateDateScheduling` | `bool` | Calculates the missing value among start date, end date and duration from the other two. |
| `DateFormat` | `string` | Date format for date columns and task labels, for example `"MM/dd/yyyy"`. |

### Timeline and project dates

| Name | Type | Purpose |
| --- | --- | --- |
| `TimelineSettings` | `GanttTimelineSettings` | Timeline appearance and type. |
| `StartDate` | `DateTime?` | Explicit timeline start. Null derives it from tasks. |
| `EndDate` | `DateTime?` | Explicit timeline end. Null derives it from tasks. |
| `ProjectStartDate` | `DateTime?` | First date of the visible project timeline. |
| `ProjectEndDate` | `DateTime?` | Last date of the visible project timeline. |
| `DayWidth` | `double` | Pixel width of one day on the timeline. |
| `EventMarkers` | `ObservableCollection<GanttEventMarker>` | Vertical lines with labels at given days. |

### Task bar appearance

| Name | Type | Purpose |
| --- | --- | --- |
| `RowHeight` | `double` | Height of each task row in pixels. |
| `TaskbarHeight` | `int?` | Height of task bars in pixels. |
| `TaskBarBackground` | `Brush` | Fill of task bars. |
| `ProgressBarBackground` | `Brush` | Fill of the progress part of task bars. |
| `ChildNodeSettings` | `GanttChildNodeSettings` | Child task bar rendering. |
| `ParentNodeSettings` | `GanttParentNodeSettings` | Parent task bar rendering. |
| `LabelSettings` | `GanttLabelSettings` | Labels before, after and inside task bars. |
| `GridLines` | `GridLine` | Which grid lines show in the tree grid and chart. |
| `RenderBaseline` | `bool` | Draws baselines under task bars. |
| `BaselineColor` | `Brush` | Color of the baseline bar when `RenderBaseline` is on. |

### Dependencies and scheduling

| Name | Type | Purpose |
| --- | --- | --- |
| `DependencyTypes` | `IList<GanttDependencyType>` | Relationship types allowed for dependencies. |
| `ConnectorLineBackground` | `Brush` | Brush for dependency connector lines. |
| `ConnectorLineWidth` | `int` | Width in pixels of connector lines. |
| `EnablePredecessorValidation` | `bool` | Validates predecessor relationships and lets them drive scheduling. |
| `AutoUpdatePredecessorOffset` | `bool` | Rewrites offsets of the edited task's incoming predecessors when its scheduling values change. |
| `ValidateManualTasksOnLinking` | `bool` | Includes manually scheduled tasks (and manual parents) in predecessor validation and scheduling. |
| `TaskMode` | `GanttScheduleMode` | How task dates are scheduled. |

### Calendar

| Name | Type | Purpose |
| --- | --- | --- |
| `WorkWeek` | `IList<DayOfWeek>` | Days of the work week. |
| `IncludeWeekend` | `bool` | Makes every day outside `WorkWeek` a working day (holidays excepted). |
| `HighlightWeekends` | `bool` | Highlights days outside `WorkWeek` that are not holidays. |
| `DayWorkingTimeCollection` | `ObservableCollection<GanttDayWorkingTime>` | Working time ranges of a day. |
| `Holidays` | `ObservableCollection<GanttHoliday>` | Holidays. |
| `ShowHolidays` | `bool` | Shows holidays. |

### Grid columns

| Name | Type | Purpose |
| --- | --- | --- |
| `Columns` | `ObservableCollection<GanttColumn>` | Custom grid columns (get only). |
| `AutoGenerateColumnsMode` | `AutoGenerateColumnsMode` | How columns are generated from the data source. |
| `AllowResizing` | `bool` | Resize columns by dragging header edges. |
| `AllowReordering` | `bool` | Reorder columns by dragging headers. |
| `FrozenColumns` | `int` | Number of columns frozen at the left of the grid pane. |

### Selection and expansion

| Name | Type | Purpose |
| --- | --- | --- |
| `AllowSelection` | `bool` | Allows task selection. |
| `GanttSelectionSettings` | `GanttSelectionSettings` | `SelectionMode` and `SelectionType`. |
| `SelectedRowIndex` | `int` | Zero-based row selected on load, in current display order. |
| `CollapseAllParentTasks` | `bool` | Collapses parents on load so only root rows show. |
| `ScrollToTaskbarOnClick` | `bool` | Scrolls the chart to the task bar of a selected row. |

### Editing, sorting, drag

| Name | Type | Purpose |
| --- | --- | --- |
| `EditSettings` | `GanttEditSettings` | Grid, task bar, add and delete editing options. |
| `AllowRowDragAndDrop` | `bool` | Reorder rows or move them to another parent by dragging in the grid. |
| `AllowSorting` | `bool` | Header taps sort by a single column. |
| `AllowMultiSorting` | `bool` | Sort several columns at once. |
| `SortSettings` | `GanttSortSettings` | Sort options. |

### Layout, toolbar, events

| Name | Type | Purpose |
| --- | --- | --- |
| `SplitterSettings` | `GanttSplitterSettings` | Splitter between grid and timeline. |
| `Toolbar` | `ObservableCollection<object>` | Toolbar entries in collection order. |
| `GanttEvents` | `GanttEvents` | Groups every Gantt event. |

## SfGantt methods

### Hierarchy

| Name | Signature | Purpose |
| --- | --- | --- |
| `ExpandAll` | `void ()` | Expands every task node. |
| `CollapseAll` | `void ()` | Collapses every expandable task node. |
| `ExpandNode` | `void (object task)` | Expands the node of a record. |
| `CollapseNode` | `void (object task)` | Collapses the node of a record. |
| `ExpandAllAsync` | `Task ()` | Expands every task node. |
| `CollapseAllAsync` | `Task ()` | Collapses every expandable node. |
| `ExpandByKeyAsync` | `Task (object key)` | Expands the task with the given id. |
| `CollapseByKeyAsync` | `Task (object key)` | Collapses the task with the given id. |
| `IndentAsync` | `Task ()` | Indents the selected task under its previous sibling. |
| `OutdentAsync` | `Task ()` | Promotes the selected task one level up. |

### Selection and queries

| Name | Signature | Purpose |
| --- | --- | --- |
| `ClearSelectionAsync` | `Task ()` | Clears selection in grid and chart. |
| `SelectCellAsync` | `Task (object rowIndex, GanttColumn column)` | Selects a task's cell in a column. |
| `GetSelectedRowCellIndexesAsync` | `Task<List<ValueTuple<int, int>>> ()` | Row and cell indexes of selected cells. |
| `GetSelectedRecordsAsync` | `Task<IList<object>> ()` | Bound records of selected tasks. |
| `GetCurrentViewRecords` | `IList<object> ()` | Records of tasks in view. |
| `GetTaskByID` | `object (string taskId)` | Bound record of a task. |
| `GetRowTaskModel` | `GanttRowTaskModel (object task)` | Snapshot of a task's runtime state. |

### Records and editing

| Name | Signature | Purpose |
| --- | --- | --- |
| `AddRecordAsync` | `Task (object record, int? rowIndex = null, RowPosition? position = null)` | Adds a task record. |
| `DeleteRecordAsync` | `Task (int? taskId = null)` | Deletes a task, its children and predecessor links to it. |
| `UpdateRecordByIDAsync` | `Task (object record)` | Updates the stored task with the same id using the mapped values of `record` (name, dates, milestone flag, progress, predecessors). |
| `ConvertToMilestone` | `void (string taskId)` | Converts a task to a zero-duration milestone. |
| `CancelEdit` | `void ()` | Cancels the cell edit in progress and closes an open edit dialog without saving. |
| `OpenAddDialogAsync` | `Task ()` | Opens the add task dialog. |
| `OpenEditDialogAsync` | `Task (int? taskId = null)` | Selects a task and opens its edit dialog. |

### Predecessors

| Name | Signature | Purpose |
| --- | --- | --- |
| `AddPredecessor` | `void (int taskId, string predecessor)` | Adds a predecessor to a task. |
| `UpdatePredecessor` | `void (int taskId, string predecessor)` | Replaces a task's predecessors. |
| `RemovePredecessor` | `void (int taskId)` | Removes every predecessor of a task. |

### View and layout

| Name | Signature | Purpose |
| --- | --- | --- |
| `RefreshAsync` | `Task ()` | Re-renders from the data source: expands every task, discards selection and edits, scrolls to origin. |
| `UpdateProjectDates` | `void (DateTime? startDate, DateTime? endDate)` | Sets project dates and rebuilds the timeline. |
| `ScrollToTimelineAsync` | `Task (DateTime timelineDate)` | Scrolls the chart so a date is in view. |
| `ScrollToTaskbarAsync` | `Task (int taskId)` | Scrolls to a task's bar, expanding collapsed parents first. |
| `SetSplitterPositionAsync` | `Task (string position)` | Sets grid pane width, for example `"30%"` or `"250"`. |
| `SetSplitterPositionAsync` | `Task (int columnIndex)` | Puts the splitter at the right edge of a column. |
| `SetSplitterPositionAsync` | `Task (GanttSplitterView view)` | Shows grid only, chart only, or both. |
| `EnableItems` | `void (List<GanttToolbarItems> items, bool isEnable)` | Disables or re-enables built-in toolbar items. |

## Settings and model classes

### GanttTaskFields

Set on `GanttTaskFields`. Each property is a `string?` naming a data source property (`Id` is declared `new string?`).

| Name | Purpose |
| --- | --- |
| `Id` | Unique task identifier. |
| `Name` | Task name. |
| `StartDate` | Start date. |
| `EndDate` | End date. |
| `Duration` | Duration. |
| `Progress` | Progress (0-100). |
| `ParentId` | Parent id, builds the hierarchy from a flat data source. |
| `Child` | Child task collection. |
| `Dependency` | Predecessor string, for example `"4FS+2D,5SS"`. |
| `Milestone` | Whether the task is a milestone. |
| `Manual` | Marks a task as manually scheduled. |
| `BaseLineStartDate` | Baseline start date. |
| `BaseLineEndDate` | Baseline end date. |
| `Indicators` | Task indicators. |

### GanttEditSettings (`EditSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `AllowEditing` | `bool` | Edit grid cells (name, start, end, duration, progress, predecessor). |
| `AllowTaskbarEditing` | `bool` | Chart editing: drag, resize, progress resize, dependency edits. |
| `AllowAdding` | `bool` | Add new records. |
| `AllowDeleting` | `bool` | Delete items. |

### GanttSelectionSettings (`GanttSelectionSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `SelectionMode` | `TreeGridSelectionMode` | How many tasks can be selected. |
| `SelectionType` | `TreeGridSelectionUnit` | Selection unit forwarded to the grid. |

### GanttSortSettings (`SortSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `AllowUnSort` | `bool` | A header tap cycles Ascending, Descending, Unsorted. |
| `Columns` | `SortColumnDescriptionCollection` | Sort descriptors. |

### GanttSplitterSettings (`SplitterSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `Position` | `string` | Grid pane width in pixels (`"300"`) or percent (`"30%"`). |
| `ColumnIndex` | `int` | Visible column (display order) after which the splitter sits. |
| `View` | `GanttSplitterView` | Predefined splitter layout. |
| `MinimumPosition` | `double` | Minimum grid pane width, device-independent units. |
| `MaximumPosition` | `double` | Maximum grid pane width, device-independent units. |
| `AllowResize` | `bool` | Splitter can be dragged. |
| `SeparatorSize` | `double` | Separator thickness. |
| `SeparatorBackground` | `Brush?` | Separator background. |
| `ResizeIconColor` | `Color?` | Drag indicator color. |

### GanttTimelineSettings (`TimelineSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `TopTier` | `GanttTimelineTierSettings` | Top (grouping) tier. |
| `BottomTier` | `GanttTimelineTierSettings` | Bottom tier. |
| `Background` | `Brush` | Timeline background. |
| `BorderBrush` | `Brush` | Timeline border brush. |
| `BorderThickness` | `Thickness` | Timeline border thickness. |
| `NonWorkingDayBackground` | `Brush` | Highlight for non-working days. |
| `HolidayBackground` | `Brush` | Highlight for holidays. |
| `EventMarkerLineColor` | `Brush` | Default event marker line color. |
| `EventMarkerLabelBackground` | `Brush` | Default marker label and arrow tip background. |
| `EventMarkerLabelTextColor` | `Brush` | Default marker label text color. |
| `IndicatorTextColor` | `Brush` | Indicator name text color. |
| `HolidayLabelTextColor` | `Brush` | Holiday label text color. |
| `TimelineTextStyle` | `GanttTextStyle` | Text style of header labels. |

### GanttTimelineTierSettings (`TopTier`, `BottomTier`)

| Name | Type | Purpose |
| --- | --- | --- |
| `Mode` | `TimelineViewMode` | Time unit of the tier. |
| `Count` | `int` | Number of `Mode` units each cell spans. |
| `Format` | `string?` | .NET date/time format for cell labels. |

### GanttParentNodeSettings (`ParentNodeSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `TaskBarBackground` | `Brush` | Fill of parent task bars. |
| `ProgressBackground` | `Brush` | Fill of the progress part. |
| `ManualParentMarkerBackground` | `Brush` | Pin heads and line of a manually scheduled parent. |

### GanttChildNodeSettings (`ChildNodeSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `TaskBarBackground` | `Brush` | Fill of child task bars. |
| `ProgressBackground` | `Brush` | Fill of the progress part. |
| `ManualTaskBarBackground` | `Brush` | Color of manually scheduled bars. Progress uses it as is; the bar uses 50% opacity. |

### GanttLabelSettings (`LabelSettings`)

| Name | Type | Purpose |
| --- | --- | --- |
| `LeftLabel` | `string?` | Task property shown before the bar. |
| `RightLabel` | `string?` | Task property shown after the bar. |
| `TaskLabel` | `string?` | Task property shown inside the bar. |
| `LeftLabelTextStyle` | `GanttTextStyle` | Style of the left label. |
| `RightLabelTextStyle` | `GanttTextStyle` | Style of the right label. |
| `TaskLabelTextStyle` | `GanttTextStyle` | Style of the inside label. |

### GanttTextStyle

| Name | Type | Purpose |
| --- | --- | --- |
| `FontSize` | `double` | Font size. |
| `FontFamily` | `string` | Font family. |
| `FontAttributes` | `FontAttributes` | Font attributes. |
| `TextColor` | `Color` | Text color. |
| `FontAutoScalingEnabled` | `bool` | Scales the font with operating system settings. |

### GanttEventMarker (add to `EventMarkers`)

| Name | Type | Purpose |
| --- | --- | --- |
| `Day` | `DateTime` | Day of the marker. |
| `Label` | `string?` | Label text. |
| `Top` | `double?` | Label offset from top of chart content. |
| `StrokeColor` | `Color?` | Marker line color. |
| `LabelBackgroundColor` | `Color?` | Label background color. |

### GanttIndicator (via the `Indicators` task field)

| Name | Type | Purpose |
| --- | --- | --- |
| `Date` | `DateTime` | Date at which the indicator is drawn. |
| `Name` | `string?` | Indicator name. |

### GanttHoliday (add to `Holidays`)

| Name | Type | Purpose |
| --- | --- | --- |
| `From` | `DateTime?` | First day. |
| `To` | `DateTime?` | Last day, inclusive. |
| `Label` | `string` | Displayed label. |

### GanttDayWorkingTime (add to `DayWorkingTimeCollection`)

| Name | Type | Purpose |
| --- | --- | --- |
| `From` | `double` | Range start in hours (0-24). |
| `To` | `double` | Range end in hours (0-24). |

### GanttRowTaskModel (returned by `GetRowTaskModel`)

Read-only snapshot. It does not update after it is taken.

| Name | Type | Purpose |
| --- | --- | --- |
| `IsExpanded` | `bool` | Task is expanded. |
| `Level` | `int` | Hierarchy level. Root is 0. |
| `RowIndex` | `int` | Zero-based row index, or -1 when not visible. |
| `Left` | `double` | Left coordinate of the task bar. |
| `Width` | `double` | Task bar width. |
| `ProgressWidth` | `double` | Width of the progress fill. |
| `Dependencies` | `IReadOnlyList<GanttDependencyModel>` | Dependencies where the task is predecessor or successor. |

### GanttDependencyModel

| Name | Type | Purpose |
| --- | --- | --- |
| `PredecessorTaskId` | `int` | Predecessor task id. |
| `SuccessorTaskId` | `int` | Successor task id. |
| `Type` | `GanttDependencyType` | Relationship type. |
| `Offset` | `double` | Lag in working days (positive or negative). |

### GanttColumn

A grid column for the `Columns` collection. It inherits `TreeGridColumn` and adds no members.

## Enumerations

| Enum (used by) | Values |
| --- | --- |
| `GanttScheduleMode` (`TaskMode`) | `Auto`: scheduler owns task dates. `Manual`: data source dates are used as supplied, calendar skipped. `Custom`: mode chosen per task through `Manual`. |
| `GanttDependencyType` (`DependencyTypes`) | `FS` finish-to-start. `SS` start-to-start. `FF` finish-to-finish. `SF` start-to-finish. |
| `TimelineViewMode` (tier `Mode`) | `None`, `Minutes`, `Hour`, `Day`, `Week`, `Month`, `Year`. |
| `GridLine` (`GridLines`) | `Horizontal`, `Vertical`, `Both`, `None`. |
| `RowPosition` (`AddRecordAsync`) | `Top`, `Bottom`: top or bottom of all rows. `Above`, `Below`: sibling of the reference task. `Child`: last child of the reference task. |
| `GanttSplitterView` (`GanttSplitterSettings.View`) | `Default`: uses `ColumnIndex` or `Position`. `Grid`: collapses the timeline pane. `Chart`: collapses the grid pane. |
| `GanttToolbarItems` (`EnableItems`) | `None`, `Add`, `Edit`, `Delete`, `ExpandAll`, `CollapseAll`, `Indent`, `Outdent`, `Update`, `Cancel`, `All`. |
| `CloseAction` (`GanttDialogCloseEventArgs.CloseBy`) | `Icon`, `Cancel`, `Escape`, `Save`, `Enter`. |
| `DialogType` (`GanttDialogCloseEventArgs.DialogType`) | `Add`, `Edit`. |
