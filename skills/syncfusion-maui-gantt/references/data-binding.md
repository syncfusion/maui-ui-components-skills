# Data Binding in .NET MAUI Gantt

`SfGantt` binds to a collection of task objects through the `DataSource` property. The `GanttTaskFields` property tells the Gantt which task properties supply the id, name, dates, progress, children, and dependencies. The samples use the `GanttTask` and `GanttViewModel` classes from Getting Started.

## Key API summary

- `SfGantt.DataSource`
- `SfGantt.GanttTaskFields`
- `GanttTaskFields.Child` (hierarchical data), `GanttTaskFields.ParentId` (flat data)
- `ObservableCollection<T>` and `INotifyPropertyChanged` for live updates
- `SfGantt.RefreshAsync()`

## Hierarchical collection

When each task holds its own child tasks, expose them through a property and set its name to `Child`. A task with children is shown as a parent task.

1. Add a child collection property to the task class (for example, `Children`).
2. Bind the root-level tasks to `DataSource`.
3. Set `GanttTaskFields.Child` to the property name.

```xaml
<gantt:SfGantt x:Name="gantt" DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id" Name="Name"
                               StartDate="StartDate" EndDate="EndDate"
                               Progress="Progress" Child="Children"
                               Dependency="Predecessors" Milestone="IsMilestone" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
SfGantt gantt = new SfGantt();
GanttViewModel viewModel = new GanttViewModel();

gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id", Name = "Name",
    StartDate = "StartDate", EndDate = "EndDate",
    Progress = "Progress", Child = "Children",
    Dependency = "Predecessors", Milestone = "IsMilestone"
};
gantt.DataSource = viewModel.Tasks;
Content = gantt;
```

## Flat collection

When all tasks are in one flat list, each task refers to its parent by id. Set `ParentId` to the name of the parent id property. A task with a `null` parent id is a root task. Set `ParentId` instead of `Child`.

```xaml
<gantt:SfGantt x:Name="gantt" DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id" ParentId="ParentId" Name="Name"
                               StartDate="StartDate" EndDate="EndDate"
                               Progress="Progress" Dependency="Predecessors" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
SfGantt gantt = new SfGantt();
gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id", ParentId = "ParentId", Name = "Name",
    StartDate = "StartDate", EndDate = "EndDate",
    Progress = "Progress", Dependency = "Predecessors"
};
gantt.DataSource = new FlatViewModel().Tasks;
Content = gantt;
```

```csharp
public class FlatTask
{
    public int Id { get; set; }
    public int? ParentId { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public double Progress { get; set; }
    public string? Predecessors { get; set; }
}

public class FlatViewModel
{
    public IList<FlatTask> Tasks { get; }

    public FlatViewModel()
    {
        Tasks = new List<FlatTask>
        {
            new FlatTask { Id = 1, ParentId = null, Name = "Concept", StartDate = new DateTime(2024, 2, 12), EndDate = new DateTime(2024, 2, 28), Progress = 74 },
            new FlatTask { Id = 2, ParentId = 1, Name = "Menu idea", StartDate = new DateTime(2024, 2, 12), EndDate = new DateTime(2024, 2, 14), Progress = 100 },
        };
    }
}
```

## ObservableCollection and property change

The Gantt listens for change notifications:

- If `DataSource` implements `INotifyCollectionChanged` (for example, `ObservableCollection<T>`), adding or removing a root-level task updates the Gantt.
- If the task class implements `INotifyPropertyChanged`, changing a property such as `StartDate`, `EndDate`, or `Progress` updates the task bar.

Use `ObservableCollection<T>` for the root collection. Raise `PropertyChanged` from properties that change at run time.

```csharp
public class ObservableTask : INotifyPropertyChanged
{
    private DateTime endDate;
    private double progress;

    public event PropertyChangedEventHandler? PropertyChanged;

    public int Id { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public string? Predecessors { get; set; }
    public IList<ObservableTask>? Children { get; set; }
    public DateTime EndDate
    {
        get => endDate;
        set => SetProperty(ref endDate, value);
    }
    public double Progress
    {
        get => progress;
        set => SetProperty(ref progress, value);
    }

    private void SetProperty<T>(ref T field, T value, [CallerMemberName] string? name = null)
    {
        if (!EqualityComparer<T>.Default.Equals(field, value))
        {
            field = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
        }
    }
}
```

## MVVM

Expose the collection and its operations from the view model. A task added to the collection appears in the Gantt at once.

```xaml
<Grid RowDefinitions="Auto,*">
    <Button Text="Add task" Command="{Binding AddTaskCommand}" />
    <gantt:SfGantt Grid.Row="1" DataSource="{Binding Tasks}">
        <gantt:SfGantt.GanttTaskFields>
            <gantt:GanttTaskFields Id="Id" Name="Name" StartDate="StartDate"
                                   EndDate="EndDate" Progress="Progress"
                                   Child="Children" Dependency="Predecessors" />
        </gantt:SfGantt.GanttTaskFields>
    </gantt:SfGantt>
</Grid>
```

```csharp
public class ObservableGanttViewModel
{
    private int nextId = 4;

    public ObservableCollection<ObservableTask> Tasks { get; }
    public ICommand AddTaskCommand { get; }

    public ObservableGanttViewModel()
    {
        Tasks = new ObservableCollection<ObservableTask>
        {
            new ObservableTask { Id = 1, Name = "Concept", StartDate = new DateTime(2024, 2, 12), EndDate = new DateTime(2024, 2, 16), Progress = 60 },
            new ObservableTask { Id = 2, Name = "Design", StartDate = new DateTime(2024, 2, 19), EndDate = new DateTime(2024, 2, 23), Predecessors = "1" },
        };

        AddTaskCommand = new Command(() =>
        {
            Tasks.Add(new ObservableTask
            {
                Id = nextId,
                Name = "Task " + nextId,
                StartDate = new DateTime(2024, 3, 11),
                EndDate = new DateTime(2024, 3, 15),
            });
            nextId++;
        });
    }
}
```

## Refreshing the Gantt

Call `RefreshAsync` to render the Gantt again from the data source, for example after you replace many records. It expands every task, discards the selection and any edit in progress, and scrolls the chart back to the start.

```csharp
await gantt.RefreshAsync();
```
