# modular_navigation

Modular navigation sets out to replicate as closely as possible the excellent navigation system in Angular in a simple declaritive style using the highly complex flutter navigation 2.0.

Modular Navigation is fully compatible with GetIt injection and works well with authentication mechanisms.

Modular Navigation fully supports route guards and also supports module-wide guards.

Modular Navigation is designed for future functionality for code splitting on flutter web when ready.

## Getting Started

1. Create a root module defining all of the defaults and any sub modules you need.
2. Implement MaterialApp.router and pass the parameters similar to how the example does it.
3. Every page in your app should inherit from ModularPage and define the parameters that it will accept.
4. Use context.navigateTo() extension method to navigate around your app with the strongly typed version of the pages.

## Help Wanted

Any help that you can provide would be greatly appreciated. Specifically the following areas would be of great assistance:

1. Add ModularLink example for late bound navigation to the example project.
2. Add Route Guard example to the example project.
3. Make the example project pages more expressive.
4. Add more documentation and screen shots for here.
5. Add unit tests.

## License

`modular_navigation` is **source-available** under the
[Objective Holdings Source-Available License 1.0](https://github.com/Objective-Holdings-Inc/modular_navigation/blob/main/LICENSE.md) (`LicenseRef-Objective-Holdings-SAL-1.0`). It is not open
source.

- **Free to use** as a dependency of your own product or service, for individuals and for organizations whose group
  (the organization plus every company it controls, is controlled by, or shares control with), in its last completed
  fiscal year, had gross revenue of US$30 million or less **and** raised US$30 million or less in equity or debt
  financing.
- **Commercial license required** if either figure is above US$30 million. You have 90 days after the end of the fiscal
  year in which you crossed it. Contact `licensing@git.objective.holdings`.
- **No forks, ports or competing libraries**, for anyone, except a temporary fork used only to send us a pull request.
- **Contributions welcome** under our [Contributor License Agreement](https://github.com/Objective-Holdings-Inc/modular_navigation/blob/main/CLA.md). See [CONTRIBUTING.md](https://github.com/Objective-Holdings-Inc/modular_navigation/blob/main/CONTRIBUTING.md).

This summary is not the license. [LICENSE.md](https://github.com/Objective-Holdings-Inc/modular_navigation/blob/main/LICENSE.md) is the binding text.

Versions published before 2026-12-29 (up to commit
`d3c19b3cec2f7d40204f23afb5071ffeb6c8966d`) were released under the Apache 2.0 License and remain under it, for those versions
only.
