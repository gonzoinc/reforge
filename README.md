# Reforge

First-generation Reforge Basic and Advanced climate-control display conversions are available for compatible 1991–1997 Mitsubishi 3000GT and Dodge Stealth vehicles with digital climate control when the corresponding product is in stock. Reforge is a mail-in conversion service, not a self-install kit. The factory climate-control computer and controls remain in place.

| Version | Best for | Product |
| --- | --- | --- |
| **Basic** | A fixed OEM-style display of live factory climate information. | [Basic conversion](https://reforge.gonzoinc.com/product/reforge-1st-gen-digital-climate-control-conversion-basic/) |
| **Advanced** | Custom templates, app uploads, touchscreen settings, screensavers, and plugin support. | [Advanced conversion](https://reforge.gonzoinc.com/product/reforge-1st-gen-digital-climate-control-conversion-advanced/) |

See the [Reforge Store](https://reforge.gonzoinc.com/services/) for prices, stock and preorder dates. A preorder deposit counts toward the final price. Wait for shipping instructions before you mail your unit.

Use [Reforge Support](https://reforge.gonzoinc.com/support/) for setup, troubleshooting and service questions. This repository contains official downloads, reference files and public issue forms.

<p align="center">
  <img src="assets/reforge-updates-20260916-clean.png" alt="Reforge AC display project" width="80%">
</p>

<h3 align="center">Connecting legacy to tomorrow.</h3>

<p align="center">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/WINDOWS-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
  <img alt="License: PolyForm Noncommercial" src="https://img.shields.io/badge/LICENSE-NONCOMMERCIAL-FF8012?style=for-the-badge">
</p>

<p align="center">
  <a href="https://reforge.gonzoinc.com/"><strong>🌐 Visit the Reforge website</strong></a>
  &nbsp; • &nbsp;
  <a href="https://www.facebook.com/reforge3s/"><strong>📣 Follow Reforge on Facebook</strong></a>
  &nbsp; • &nbsp;
  <a href="https://reforge.gonzoinc.com/support/"><strong>Reforge Support</strong></a>
</p>

## Windows App and Firmware Downloads

The [latest stable release](https://github.com/gonzoinc/reforge/releases/latest) includes one Windows installer for Basic and Advanced, both firmware packages and SHA-256 checksums. See [all releases](https://github.com/gonzoinc/reforge/releases) for earlier versions and release notes.

The combined installer includes the Basic and Advanced updaters. Each updater verifies the connected display before writing firmware over USB.

> [!IMPORTANT]
> Preordering a first-generation conversion does not change the status of individual app or firmware releases. Check the notes for the specific download you use. Software build checks alone do not establish hardware acceptance.

Reforge is a Windows desktop application for creating, managing, and uploading display templates for supported Mitsubishi 3000GT and Dodge Stealth digital climate-control display replacements.

- 🎨 Create and customize display templates.
- 🧩 Manage artwork, layouts, and display assets.
- 🚀 Upload finished templates to supported Reforge displays over USB or Bluetooth.

## 🔧 Basic and Advanced Display Versions

Two Reforge display versions are available as first-generation mail-in conversions when their product status is in stock. Both replace the original display and show live factory climate-control information, but they offer different levels of customization. You send in your existing unit for conversion.

> [!IMPORTANT]
> A 1st-gen DCC does not automatically include the Advanced features. Custom templates, multiple template slots, app/USB/Bluetooth template uploads, touchscreen settings, user-adjustable and automatic dimming, screensavers, and plugins require the **1st-gen DCC Advanced Version**. The 1st-gen DCC Basic Version does not support those features.

| Feature | 1st-gen Basic Version | 1st-gen Advanced Version |
| --- | :---: | :---: |
| Designed for the 1st-gen DCC | ✅ | ✅ |
| Live temperature, fan, vent mode, A/C, AUTO, ECON, and intake status | ✅ | ✅ |
| 3.5-inch 480 × 320 color display | ✅ | ✅ |
| Built-in Reforge `1st Gen OEM DCC` display layout | ✅ | ✅ |
| Dims with the vehicle illumination signal | ✅ | ✅ |
| User-adjustable brightness and automatic dimming | ❌ | ✅ |
| Custom display templates | ❌ | ✅ |
| Multiple template slots | ❌ | ✅ |
| Template upload from the Reforge app | ❌ | ✅ |
| USB template upload | ❌ | ✅ |
| Bluetooth template upload | ❌ | ✅ |
| Touchscreen menu and settings | ❌ | ✅ |
| Screensaver support | ❌ | ✅ |
| Reforge plugin support | ❌ | ✅ |
| Passive CAN and digital-input plugins | ❌ | ✅ |

### Basic

Basic is the simple OEM-style version. It starts directly into the built-in `1st Gen OEM DCC` layout and displays the normal climate-control information. It has no custom templates, template uploads, Bluetooth service, touchscreen menu, screensaver, user settings, or plugins. Display brightness switches between fixed normal and dim levels using the vehicle illumination signal.

### Advanced

The **1st-gen DCC Advanced Version** is the customizable 1st-gen product. It supports Reforge templates, two on-device template slots, app/USB/Bluetooth template uploads, touchscreen controls, persistent brightness and automatic dim/black settings, screensavers, and Plugin API v1. Advanced units require an SD card for stored templates and media; current firmware stages card data before loading it into RAM for faster startup. Screensavers accept GIF, MP4, and MOV media up to 10 seconds, with 2, 3, or 6 fps export options. The 1st-gen DCC Basic Version does not support those features. Plugin API v1 also does not support 2nd-gen DCC boards.

See [Building Reforge Plugins](plugin.md) for the package format, available inputs, manifest examples, and current development status.

Complete examples are available in the [reference plugins folder](plugins/README.md), including the configurable [Reforge CAN Mapper](plugins/can-mapper/README.md).

> [!NOTE]
> Plugin support remains limited to the **1st-gen DCC Advanced Version**. The current release supports plugin installation, configuration, firmware export, and live on-device plugin data for the supported passive CAN and digital-input paths.

> [!TIP]
> 📣 **Follow [Reforge on Facebook](https://www.facebook.com/reforge3s/) for project updates and release news.** Visit [reforge.gonzoinc.com](https://reforge.gonzoinc.com/) for current availability.

> [!WARNING]
> App and firmware prereleases may contain bugs or incomplete features. Review the notes for the version you download.

## About This Repository

This repository is the public home for:

- Official compiled Reforge app and firmware downloads.
- End-user information and release notes.
- General support, hardware and application issues, and feature requests.
- License, notices, and branding terms.

The [CAN interface example](hardware/can-interface/) includes editable reference files. Reforge application source, firmware source and production manufacturing files remain private.

## 🖥️ System Requirements

- Windows 10 version 2004/build 19041 or later, or Windows 11, 64-bit. The installer requires administrator access.
- The installer includes the required .NET desktop runtime; a separate .NET installation is not required.

## 📦 Downloading Reforge

1. Open the [latest stable release](https://github.com/gonzoinc/reforge/releases/latest).
2. Download the Windows installer and its matching `.exe.sha256` file.
3. Run `Get-FileHash -Algorithm SHA256 -LiteralPath .\<installer-name>.exe` in PowerShell. Replace `<installer-name>` with the downloaded filename without the extension.
4. Compare the result with the checksum file. Stop if the values differ.

If Windows blocks installation, keep your security settings enabled. Review the [Microsoft guidance on app and browser control](https://support.microsoft.com/en-us/windows/app-browser-control-in-the-windows-security-app-8f68fb65-ebb4-3cfb-4bd7-2a32ea6bd946) or contact support.

## Support and feature requests

Open [Reforge Support](https://reforge.gonzoinc.com/support/) and choose Basic or Advanced. Select your app and firmware versions. In app version 1.1.1, open **About Reforge** and select **Knowledge Base** to open the guides directly.

Search [existing tickets](https://github.com/gonzoinc/reforge/issues) before you open a new one.

- [General support](https://github.com/gonzoinc/reforge/issues/new?template=general-support.yml) for setup, compatibility or missing version options.
- [Hardware or application issue](https://github.com/gonzoinc/reforge/issues/new?template=bug-report.yml) for a fault you can describe.
- [Feature request](https://github.com/gonzoinc/reforge/issues/new?template=feature-request.yml) for an improvement.

For [ticket instructions](CONTRIBUTING.md), check what to include and how to find your log. Tickets and attachments are public. For an unresponsive unit or a warranty claim, use the email address on your warranty card. Report [security concerns privately](SECURITY.md).

## ⚖️ License

Official Reforge app and firmware binaries are licensed for personal, educational, repair, hobby, research, and other noncommercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE.md), subject to the required notices in that file.

Commercial use is not included. See [Commercial Licensing](COMMERCIAL-LICENSE.md) for examples and additional information.

The license does not grant access to or rights in unpublished source code, firmware source, hardware designs, PCB files, manufacturing data, trademarks, logos, or branding.

## 📚 Legal And Project Documents

- [Plugin Authoring Guide](plugin.md)
- [Software License](LICENSE.md)
- [Notices](NOTICE.md)
- [Commercial Licensing](COMMERCIAL-LICENSE.md)
- [Support and Contributions](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Trademarks and Branding](TRADEMARKS.md)

## ℹ️ Independence Notice

Reforge is an independent project and is not affiliated with, sponsored by, or endorsed by Mitsubishi, Dodge, Stellantis, or any related trademark holder. Third-party names are used only to identify compatibility and source-hardware context.
