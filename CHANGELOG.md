# Changelog

All notable changes to Cloud Debugger are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases are source only: there are no binary downloads.

## [Unreleased]

## [0.1.0] - 2026-12-18

The first versioned release. It covers everything built so far: an ASP.NET Core 10 web app for exploring, teaching and debugging Azure services, made to be deployed to Azure App Service. Each tool is described in the [wiki](https://github.com/tndata/CloudDebugger/wiki).

### Added

- **HTTP request and API tools:** Calling External APIs, Current Request Viewer, Forwarded Headers Configuration, Load Testing, Request Logger and Request Sender.
- **Storage tools:** Blob Storage, File System and Redis Explorer.
- **Identity tools:** Credentials Event Log, DefaultAzureCredentials, Token Caching and TokenCredentials Explorer.
- **Diagnostics and system information:** App Configuration, Connection Strings, Environment Variables, Errors, Network Details, Runtime Details and the Azure SDK Event Log.
- **Observability:** Log Analytics Workspace, writing a message to the log, writing to standard output and error, and OpenTelemetry.
- **Events and messaging:** Event Grid, Event Hubs, Queue Storage and WebHooks.
- **Other tools:** Caching, Health Endpoint, and Scale-out and load-balancing.
- **Deployment:** a Dockerfile and Azure deployment scripts, with a [deployment guide](https://github.com/tndata/CloudDebugger/wiki/Deployment) in the wiki.

[Unreleased]: https://github.com/tndata/CloudDebugger/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/tndata/CloudDebugger/releases/tag/v0.1.0
