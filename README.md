# Program Manager

A desktop program launcher from Sibra-Soft with personal and common program groups, MDI windows, editable shortcuts, and a Run dialog.

## C# and .NET 10

Open [ProgramManager.slnx](ProgramManager.slnx) in Visual Studio or run these commands on Windows with the .NET 10 SDK:

```powershell
dotnet build .\WinForms\ProgramManager.csproj
dotnet run --project .\WinForms\ProgramManager.csproj
```

The build produces `WinForms\bin\Debug\net10.0-windows\Progman.exe`. Running that executable requires the .NET 10 Desktop Runtime.

Each window is a separate form with a nested `.Designer.cs` file. In Visual Studio, right-click a `*Form.cs` file in Solution Explorer and choose **View Designer**.

On first launch, Program Manager imports VB6 groups, program items, window settings, and Run history from `HKCU\Software\Sibra-Soft\Program Manager`. The WinForms version saves its workspace to `%LOCALAPPDATA%\Sibra-Soft\Program Manager\workspace.json`. Both personal and common groups are stored under the current Windows profile, as in the VB6 version.

Use **File > New** to create a group or to add a program item to the active group. Program items accept a command line and an optional working directory. Enclose paths with spaces in double quotes when adding arguments.

## Visual Basic 6

The original project is available in [Source/Program Manager.vbp](Source/Program%20Manager.vbp).

![VB6 screenshot](Resources/screenshot.png)
