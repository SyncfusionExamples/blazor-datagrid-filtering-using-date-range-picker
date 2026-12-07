# Blazor DataGrid - Filtering Using Date Range Picker

## Overview

This sample demonstrates how to integrate a [DateRangePicker](https://www.syncfusion.com/blazor-components/blazor-daterangepicker) into the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) filter menu and use the selected range to filter date values. Instead of filtering by a single date, users can choose a start date and end date and apply filtering using a between-style operation. This approach provides a more intuitive filtering experience for scenarios where records must be filtered within a specific date period.

## Key Features

- Demonstrates a Syncfusion Blazor DataGrid filtering scenario focused on date values.
- Renders a Date Range Picker component within the Grid filter menu.
- Applies filtering based on a selected start and end date range.
- Uses a between-style filtering operation to return records that fall within the selected date interval.
- Customizes the default filter menu experience to support date-range-based filtering.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DateRangePickerFiltering.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DateRangePickerFiltering.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid filtering documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/filtering

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
