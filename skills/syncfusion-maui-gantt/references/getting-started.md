# Getting Started with .NET MAUI Gantt

This page shows how to add the Syncfusion .NET MAUI Gantt (`SfGantt`) to an app. The control shows a task hierarchy with task bars, progress, milestones, and dependencies on a timeline.

## Key API summary

- NuGet package: `Syncfusion.Maui.Gantt`
- `builder.ConfigureSyncfusionCore()` (namespace `Syncfusion.Maui.Core.Hosting`)
- `SfGantt`, `SfGantt.DataSource`, `SfGantt.GanttTaskFields`
- `GanttTaskFields`: `Id`, `Name`, `StartDate`, `EndDate`, `Duration`, `Progress`, `ParentId`, `Child`, `Dependency`, `Milestone`, `Manual`, `BaseLineStartDate`, `BaseLineEndDate`, `Indicators`

## Prerequisites

- .NET 10 SDK or later.
- A .NET MAUI environment: Visual Studio 2022 v17.12 or later, Visual Studio Code with the .NET MAUI workloads, or JetBrains Rider 2024.3 or later with the MAUI workloads.

## Step 1: Create a .NET MAUI project

- Visual Studio: **File > New > Project**, choose **.NET MAUI App**.
- Visual Studio Code: Command Palette (**Ctrl+Shift+P**), run **.NET:New Project**, choose **.NET MAUI App**.
- Rider: **File > New Solution**, choose **.NET MAUI App**.

## Step 2: Install the NuGet package

Install `Syncfusion.Maui.Gantt` from NuGet Package Manager, or run these commands in the project folder:

```
dotnet add package Syncfusion.Maui.Gantt
dotnet restore
```

## Step 3: Register the Syncfusion handler

Add this `using` directive to `MauiProgram.cs`:

```csharp
using Syncfusion.Maui.Core.Hosting;
```

Register the core handler inside `CreateMauiApp`:

```csharp
builder.ConfigureSyncfusionCore();
```

## Step 4: Register the license key

Syncfusion controls need a valid license key. Register it in the app as described in the Syncfusion license key registration guide.

## Step 5: Import the Gantt namespace

```xaml
xmlns:gantt="clr-namespace:Syncfusion.Maui.Gantt;assembly=Syncfusion.Maui.Gantt"
```

```csharp
using Syncfusion.Maui.Gantt;
```

## Step 6: Populate the Gantt

1. Define a task class with properties for id, name, start date, end date, progress, predecessors, milestone flag, and child tasks.
2. Define a view model that exposes the task collection. A task that has child tasks is shown as a parent (summary) task.
3. Bind the collection to `DataSource`.
4. Set `GanttTaskFields` so each value names a property in the task class.

### GanttTaskFields reference

| Property | Purpose |
|---|---|
| `Id` | Unique task id. Predecessors refer to this value. |
| `Name` | Task name. |
| `StartDate` | Start date. |
| `EndDate` | End date. |
| `Duration` | Task duration. |
| `Progress` | Completion percentage. |
| `ParentId` | Parent task id. Builds the hierarchy from a flat data source. |
| `Child` | Child task collection. Builds a nested hierarchy. |
| `Dependency` | Predecessor string, for example `"3,4"` or `"28SS"`. Types: `FS`, `SS`, `FF`, `SF` (default `FS`). |
| `Milestone` | Boolean. Marks a milestone. |
| `Manual` | Boolean. Marks a manually scheduled task. |
| `BaseLineStartDate` | Baseline start date. |
| `BaseLineEndDate` | Baseline end date. |
| `Indicators` | Collection of `GanttIndicator` objects. |

### MainPage.xaml

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:gantt="clr-namespace:Syncfusion.Maui.Gantt;assembly=Syncfusion.Maui.Gantt"
             xmlns:local="clr-namespace:YourAppNamespace;assembly=YourAppName"
             x:Class="YourAppNamespace.MainPage">
    <ContentPage.BindingContext>
        <local:GanttViewModel />
    </ContentPage.BindingContext>
    <gantt:SfGantt x:Name="gantt"
                   DataSource="{Binding Tasks}">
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
</ContentPage>
```

### C# equivalent

```csharp
SfGantt gantt = new SfGantt();
GanttViewModel viewModel = new GanttViewModel();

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

### GanttTask.cs

```csharp
using System;
using System.Collections.Generic;

public class GanttTask
{
    public int Id { get; set; }
    public string? Name { get; set; }
    public DateTime StartDate { get; set; }
    public DateTime EndDate { get; set; }
    public double Progress { get; set; }
    public string? Predecessors { get; set; }
    public bool IsMilestone { get; set; }
    public IList<GanttTask>? Children { get; set; }
}
```

### GanttViewModel.cs (shortened)

The full docs sample has 23 tasks. This excerpt shows the same pattern: nested children, predecessors, and milestones.

```csharp
using System;
using System.Collections.Generic;

public class GanttViewModel
{
    public IList<GanttTask> Tasks { get; }

    public GanttViewModel()
    {
        Tasks = new List<GanttTask>
        {
            new GanttTask
            {
                Id = 1, Name = "Concept",
                StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 8),
                Children = new List<GanttTask>
                {
                    new GanttTask { Id = 2, Name = "Product usage", StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 8), Progress = 30 },
                    new GanttTask { Id = 3, Name = "Target users", StartDate = new DateTime(2021, 4, 2), EndDate = new DateTime(2021, 4, 4), Progress = 40 },
                    new GanttTask { Id = 4, Name = "Sketch & notes", StartDate = new DateTime(2021, 4, 5), EndDate = new DateTime(2021, 4, 8), Progress = 30, Predecessors = "2" },
                    new GanttTask { Id = 5, Name = "Approval", StartDate = new DateTime(2021, 4, 8), EndDate = new DateTime(2021, 4, 8), Predecessors = "3,4", IsMilestone = true },
                }
            },
            new GanttTask { Id = 21, Name = "Prototype", StartDate = new DateTime(2021, 5, 17), EndDate = new DateTime(2021, 5, 22), Progress = 30, Predecessors = "5" },
            new GanttTask { Id = 22, Name = "Feedback", StartDate = new DateTime(2021, 5, 17), EndDate = new DateTime(2021, 5, 22), Predecessors = "21SS" },
            new GanttTask { Id = 23, Name = "Launch", StartDate = new DateTime(2021, 5, 23), EndDate = new DateTime(2021, 5, 23), Predecessors = "21,22", IsMilestone = true },
        };
    }
}
```
