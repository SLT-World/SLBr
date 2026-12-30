<div align="center">
  
  # SLBr
  
  **A lightweight browser for a faster web**<br/>
  **Fast, lightweight browsing with a clean interface.**

[![C#](https://img.shields.io/static/v1?style=for-the-badge&message=C%23&color=239120&logo=csharp&logoColor=239120&label=&labelColor=black)](https://github.com/SLT-World/SLBr)
[![XAML](https://img.shields.io/static/v1?style=for-the-badge&message=WPF&color=0C54C2&logo=WPF&logoColor=0C54C2&label=&labelColor=black)](https://github.com/SLT-World/SLBr)
[![.NET](https://img.shields.io/static/v1?style=for-the-badge&message=.NET&color=512BD4&logo=.NET&logoColor=512BD4&label=&labelColor=black)](https://github.com/SLT-World/SLBr)
[![Chromium](https://img.shields.io/static/v1?style=for-the-badge&message=Chromium&color=006CFF&logo=GoogleChrome&logoColor=006CFF&label=&labelColor=black)](https://github.com/SLT-World/SLBr)<br/>

[![Download](https://img.shields.io/github/downloads/SLT-World/SLBr/total.svg?style=for-the-badge&message=C%23&color=0063FF&label=Downloads&labelColor=0092FF)](https://github.com/SLT-World/SLBr/releases/latest)

</div>

## SLBr

SLBr is an open-source, lightweight web browser based on Chromium. Built with .NET, WPF, CefSharp (CEF), and WebView2 to provide a modern browsing experience while remaining lightweight.

## Notable Features

See the full feature list, [here](https://slt-world.github.io/slbr/)
- **Clean, Modern UI:** Simple & clean design.
- **Multiple Web Engines:** Choose between Chromium engine (CEF), Edge engine (WebView2), Internet Explorer engine (Trident).
- **Ad & Tracker Blocking:** Browse with fewer ads & less tracking, customize ad block filter lists.
- **Tab Layouts:** Choose vertical or horizontal tab alignment.
- **Extension Support:** Supports extensions from Chrome Web Store, Edge Add-ons, and Firefox Add-ons.
- **Tab Unloading:** Save memory by unloading inactive tabs
- **Phishing & Malware Protection:** Protect against malicious websites & downloads with Google Safe Browsing, Yandex Safe Browsing & PhishTank.
- **Web Page Translation:** Directly translate websites with Google, Microsoft, Yandex & Lingvanex providers.
- **Smart Address Bar:** Search suggestions directly in the address bar, with quick calculations, weather, and translation.
- **Private Tabs (Incognito Tabs):** Open private browsing sessions that don't store history and cookies.
- **Tab Groups:** Organize tabs with color-coding & naming.
- **Profiles:** Browse with multiple profiles.
- **Clipboard & Download Popup:** Attach recent images from the clipboard/downloads, inspired by Opera's Easy Files. (Only for the Chromium web engine)

## Installation

To install SLBr, follow these steps:
1. Download the [latest release](https://github.com/SLT-World/SLBr/releases/latest).
2. Ensure the following requirements are met:
    - [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170): [Direct Download x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)
    - [.NET 11.0](https://dotnet.microsoft.com/en-us/download/dotnet/11.0): An automated prompt to the .NET download page will be shown if .NET 11.0 is not detected upon launch.
    - Windows 10 & above.

## Thanks

- **Chromium Embedded Framework (CEF)**: Thanks to [Marshall Greenblatt](https://github.com/magreenblatt).
- **CefSharp**: Thanks to [Alex Maitland](https://github.com/amaitland).
- **IPFS** (Not included in the latest release.): Thanks to [Mauve](https://github.com/rangermauve) for assisting with the implementation of IPFS in SLBr.

## License

SLBr is licensed under the [GNU General Public License v3.0](https://github.com/SLT-World/SLBr/blob/main/LICENSE).

## Roadmap

Development progress is tracked publicly.
You can see the active feature backlog and in-progress tasks on the project board below:

[SLBr To-Do Project Board](https://github.com/users/SLT-World/projects/2)

## Contributing

Feature suggestions and contributions would be appreciated to help improve SLBr.
- **Features**: Anyone can contribute features via a pull request, provided they are relevant and fit the project's core scope. If you want to help but do not know what to do, please review the [project board](https://github.com/users/SLT-World/projects/2) to find open tasks.
- **Important Guidelines**: Unrelated issues and spam contributions are not welcome and will be closed immediately. Please keep all discussions and submissions strictly related to the codebase.
- **Financial Support**: Alternatively, you can contribute by sponsoring [CefSharp](https://github.com/sponsors/amaitland).

## Media

[Website](https://slt-world.github.io/slbr/)
[YouTube Video](https://www.youtube.com/watch?v=jqx1v6sxK34)

![Browser](https://raw.githubusercontent.com/SLT-World/SLBr/main/Assets/Browser.png)
![Grouped Vertical Tabs](https://raw.githubusercontent.com/SLT-World/SLBr/main/Assets/Grouped%20Vertical%20Tabs.png)
![Ad Block](https://raw.githubusercontent.com/SLT-World/SLBr/main/Assets/Ad%20Block.png)
![Performance Settings](https://raw.githubusercontent.com/SLT-World/SLBr/main/Assets/Performance.png)
![Moai](https://raw.githubusercontent.com/SLT-World/SLBr/main/Assets/Moai.png)

[Old YouTube](https://youtu.be/PtmDRjgwmHI)

## Others
> [!NOTE]
> All references to "Gemini" within this repository pertain exclusively to the [Gemini Protocol](https://geminiprotocol.net/), not the Google Gemini AI platform.

> [!IMPORTANT]
> `SECRETS.cs` is not present in the repository as private endpoints and keys are stored within. To resolve this issue, either:
> - Remove or comment out code paths that depend on the missing endpoints and keys to eliminate runtime errors, this will render the associated features inactive.
> - Re-implement `SECRETS.cs`:
> ```cs
> namespace SLBr
> {
>     static class SECRETS
>     {
>         public const string GOOGLE_API_KEY = "";
>         public const string GOOGLE_DEFAULT_CLIENT_ID = "";
>         public const string GOOGLE_DEFAULT_CLIENT_SECRET = "";
>         public const string YANDEX_API_KEY = "";
>         public const string PHISHTANK_API_KEY = "";
>         public const string WEATHER_API_KEY = "";
>         public const string AMP_API_KEY = "";
>         public const string GOOGLE_TRANSLATE_ENDPOINT = "";
>         public const string MICROSOFT_TRANSLATE_ENDPOINT = "";
>         public const string LINGVANEX_ENDPOINT = "";
>         public const string YANDEX_LANGUAGE_DETECTION_ENDPOINT = "";
>         public const string YANDEX_ENDPOINT = "";
>         public const string LANGUAGETOOL_SPELLCHECK_ENDPOINT = "";
>         public const string MICROSOFT_SPELLCHECK_ENDPOINT = "";
>         public const string YANDEX_SPELLCHECK_ENDPOINT = "";
>         public const string GOOGLE_SPELLCHECK_ENDPOINT = "";
>     }
> }
> ```
