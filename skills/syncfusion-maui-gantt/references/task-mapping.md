# Task Mapping in .NET MAUI Gantt

Task classes can use any property names. The `GanttTaskFields` class tells `SfGantt` which task-class property supplies each task field. Each mapping value is the name of a property, not the value itself. Assign the object to the `GanttTaskFields` property of `SfGantt`.

## Key API summary

- `SfGantt.GanttTaskFields`
- `GanttTaskFields`: `Id`, `Name`, `StartDate`, `EndDate`, `Duration`, `Progress`, `Child`, `ParentId`, `Dependency`, `Milestone`, `Manual`, `BaseLineStartDate`, `BaseLineEndDate`, `Indicators`
- `SfGantt.AutoCalculateDateScheduling` (default `true`)

## Mapping properties

| Property | Description |
| --- | --- |
| `Id` | Unique task id. Predecessors refer to this value. |
| `Name` | Task name. |
| `StartDate` | Start date. |
| `EndDate` | End date. |
| `Duration` | Task duration. |
| `Progress` | Completion percentage, 0 to 100. |
| `Child` | Child task collection. Builds a nested hierarchy. |
| `ParentId` | Parent task id. Builds the hierarchy from a flat collection. |
| `Dependency` | Predecessor text, for example `"4FS+2D,5SS"`. |
| `Milestone` | Boolean. A milestone is drawn as a diamond at the task start date. |
| `Manual` | Boolean. Marks the task as manually scheduled. |
| `BaseLineStartDate` | Baseline start date. |
| `BaseLineEndDate` | Baseline end date. |
| `Indicators` | Collection of task indicators. |

## Mapping a custom model

1. Create the task class with your property names.
2. Expose the tasks from a view model.
3. Set each `GanttTaskFields` property to the name of the matching property.

In this sample, `TaskId` is the id, `Title` is the name, `From` and `To` are the dates, `Done` is the progress, `SubTasks` holds the children, `DependsOn` holds the predecessors, and `IsKeyDate` marks milestones.

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:gantt="clr-namespace:Syncfusion.Maui.Gantt;assembly=Syncfusion.Maui.Gantt"
             xmlns:local="clr-namespace:YourAppNamespace;assembly=YourAppName"
             x:Class="YourAppNamespace.MainPage">
    <ContentPage.BindingContext>
        <local:ProjectViewModel />
    </ContentPage.BindingContext>
    <gantt:SfGantt x:Name="gantt"
                   DataSource="{Binding Tasks}">
        <gantt:SfGantt.GanttTaskFields>
            <gantt:GanttTaskFields Id="TaskId"
                                   Name="Title"
                                   StartDate="From"
                                   EndDate="To"
                                   Progress="Done"
                                   Child="SubTasks"
                                   Dependency="DependsOn"
                                   Milestone="IsKeyDate" />
        </gantt:SfGantt.GanttTaskFields>
    </gantt:SfGantt>
</ContentPage>
```

```csharp
SfGantt gantt = new SfGantt();
ProjectViewModel viewModel = new ProjectViewModel();

gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "TaskId",
    Name = "Title",
    StartDate = "From",
    EndDate = "To",
    Progress = "Done",
    Child = "SubTasks",
    Dependency = "DependsOn",
    Milestone = "IsKeyDate"
};
gantt.DataSource = viewModel.Tasks;
Content = gantt;
```

```csharp
using System;
using System.Collections.Generic;

public class ProjectTask
{
    public int TaskId { get; set; }
    public string? Title { get; set; }
    public DateTime From { get; set; }
    public DateTime To { get; set; }
    public double Done { get; set; }
    public string? DependsOn { get; set; }
    public bool IsKeyDate { get; set; }
    public IList<ProjectTask>? SubTasks { get; set; }
}

public class ProjectViewModel
{
    public IList<ProjectTask> Tasks { get; }

    public ProjectViewModel()
    {
        Tasks = new List<ProjectTask>
        {
            new ProjectTask
            {
                TaskId = 1, Title = "Planning",
                From = new DateTime(2024, 3, 4), To = new DateTime(2024, 3, 15),
                SubTasks = new List<ProjectTask>
                {
                    new ProjectTask { TaskId = 2, Title = "Gather requirements", From = new DateTime(2024, 3, 4), To = new DateTime(2024, 3, 8), Done = 100 },
                    new ProjectTask { TaskId = 3, Title = "Estimate effort", From = new DateTime(2024, 3, 11), To = new DateTime(2024, 3, 14), Done = 60, DependsOn = "2" },
                    new ProjectTask { TaskId = 4, Title = "Plan approved", From = new DateTime(2024, 3, 15), To = new DateTime(2024, 3, 15), DependsOn = "3", IsKeyDate = true },
                }
            },
            new ProjectTask
            {
                TaskId = 5, Title = "Development",
                From = new DateTime(2024, 3, 18), To = new DateTime(2024, 4, 5),
                SubTasks = new List<ProjectTask>
                {
                    new ProjectTask { TaskId = 6, Title = "Build features", From = new DateTime(2024, 3, 18), To = new DateTime(2024, 3, 29), Done = 20, DependsOn = "4" },
                    new ProjectTask { TaskId = 7, Title = "Test features", From = new DateTime(2024, 4, 1), To = new DateTime(2024, 4, 5), DependsOn = "6" },
                }
            },
        };
    }
}
```

## Mapping the duration

Map `Duration` when the data source stores the length of a task instead of its end date. The duration is measured in days, and fractions are allowed. When a task has a start date and a duration, the Gantt calculates the end date. `AutoCalculateDateScheduling` is `true` by default, so the missing value among start date, end date, and duration is calculated from the other two.

```xaml
<gantt:SfGantt DataSource="{Binding Tasks}">
    <gantt:SfGantt.GanttTaskFields>
        <gantt:GanttTaskFields Id="Id"
                               Name="Name"
                               StartDate="StartDate"
                               Duration="Duration"
                               Progress="Progress"
                               Child="Children" />
    </gantt:SfGantt.GanttTaskFields>
</gantt:SfGantt>
```

```csharp
SfGantt gantt = new SfGantt();
gantt.GanttTaskFields = new GanttTaskFields
{
    Id = "Id",
    Name = "Name",
    StartDate = "StartDate",
    Duration = "Duration",
    Progress = "Progress",
    Child = "Children"
};
gantt.DataSource = viewModel.Tasks;
```

The task class needs a `Duration` property (for example, a `double`) for this mapping.

## Changing the mapping at run time

You can change any `GanttTaskFields` property while the app runs. The Gantt maps its tasks again with the new names.

```csharp
gantt.GanttTaskFields.Name = "Title";
```
