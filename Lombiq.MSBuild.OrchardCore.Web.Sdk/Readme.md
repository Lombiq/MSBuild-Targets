# Lombiq MSBuild SDK - Orchard Core Web

MSBuild SDK for Orchard Core web app projects, i.e. the root ASP.NET Core project that hosts Orchard Core. Using this instead of `Microsoft.NET.Sdk.Web` greatly reduces the project file boilerplate. See [Using MSBuild SDKs](../Docs/UsingMSBuildSdks.md) for information on how to use it.

Unlike the SDKs for libraries and modules, this SDK defaults `IsPackable` to `false` and doesn't add NuGet package metadata or packaging assets. It retains the shared build helpers for path discovery, package security updates, and [LibMan integration](../Docs/UsingMSBuildSdks.md#libman-integration).

It configures the following:

- Builds on `Microsoft.NET.Sdk.Web` with in-process hosting (`AspNetCoreHostingModel` is `InProcess` unless set otherwise).
- References the `OrchardCore.Application.Cms.Targets` and `OrchardCore.Logging.NLog` packages, using the `OrchardCoreVersion` property as the version (unless central package management is used).
- References the `Lombiq.Tests.UI.AppExtensions` and `Lombiq.Tests.UI.Shortcuts` projects of the [UI Testing Toolbox](https://github.com/Lombiq/UI-Testing-Toolbox), so the app can be UI tested. When imported via _Import.props_, these are project references to the _test/Lombiq.UITestingToolbox_ submodule; otherwise they're package references.
- Sets `NuGetAuditMode` to `all`, so NuGet audits the transitive dependencies too, since these are what's deployed with the app. This value takes precedence over a global property, such as the `-p:NuGetAuditMode=direct` switch passed by [Lombiq GitHub Actions](https://github.com/Lombiq/GitHub-Actions). Override `NuGetAuditMode` in your project file if you need to.

> [!IMPORTANT]
> Unlike our other SDKs, the _Import.props_ file of this one doesn't use the `<Sdk>` element, so it must always be paired with _Import.targets_ at the end of the project file. That's where the targets of `Microsoft.NET.Sdk.Web` are imported, after the project's own properties and items.
