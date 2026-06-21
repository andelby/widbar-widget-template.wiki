# Getting started

## What you need

You'll need Windows 11 with Developer Mode turned on (Settings → System → For
developers) so you can run unsigned local builds. For the toolchain, either
Visual Studio 2022+ with the *Windows application development* workload, or the
.NET 8 SDK plus the Windows App SDK if you prefer the command line. And you need
WidBar itself installed from the Store — it's the host that runs whatever you
build, so without it there's nothing to see.

## Install the template

Clone or download the
[template repo](https://github.com/andelby/widbar-widget-template), then install
it from that folder:

```powershell
dotnet new install .
```

You only do this once. After that the `widbar-widget` template is available to
`dotnet new`.

## Scaffold a widget

```powershell
dotnet new widbar-widget -n Contoso.Weather `
    --PluginId com.contoso.weather --DisplayName "Contoso Weather"
```

`--PluginId` is your widget's permanent identity — reverse-DNS, unique, and you
don't want to change it after release because it's how WidBar tracks installs.
`--DisplayName` is the friendly name people see.

You end up with two projects:

```text
Contoso.Weather.ExtensionApp/   the widget itself — plugin class, preview, flyout, settings
Contoso.Weather (Package)/       the MSIX packaging project you actually publish
```

The ExtensionApp only references `WidBar.SDK`. Because it runs in its own
process, you can pull in any other package or native dependency you want without
worrying about clashing with WidBar or other people's widgets.

## Build the right project

Build the **packaging project**, not the ExtensionApp directly — the packaging
project is what produces something Windows can install. In Visual Studio, set
`Contoso.Weather (Package)` as the startup project and build. From the command
line:

```powershell
msbuild "Contoso.Weather (Package)\Contoso.Weather (Package).wapproj" `
    /p:Configuration=Debug /p:Platform=x64 /restore
```

## Deploy so Windows can find it

Building isn't enough — Windows discovers widgets through the AppExtension in the
package, and that only happens once the package is *registered*. In Visual Studio
that's **Build → Deploy**. From the command line, the build drops an MSIX under
`…(Package)\bin\x64\Debug\`; register its loose layout with:

```powershell
Add-AppxPackage -Register <layout>\AppxManifest.xml
```

(Developer Mode has to be on for that to work.)

## See it on the taskbar

Open WidBar, go to the **Layout** page, and your widget will be sitting in the
catalog. Drag it onto a free space in the taskbar preview and it shows up on the
real taskbar straight away. WidBar watches the AppExtension catalog, so when you
rebuild and redeploy it picks up the new version on its own — no need to restart
WidBar.

One gotcha while you're iterating: kill the running `…ExtensionApp` process
before you redeploy. If it's still alive it holds a lock on the package files and
the deploy fails.

From here, [[the plugin contract|Plugin-Contract]] walks through the class you
just got handed, and [[Preview, flyout & settings|Preview-Flyout-Settings]]
covers what goes in each surface.
