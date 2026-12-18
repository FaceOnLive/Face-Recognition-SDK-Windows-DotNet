<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet#fr-windows"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/FaceOnLive"><b>Try live demos</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet"><b>Talk to us</b></a>
</p>

# FaceOnLive — Face Recognition & Liveness SDK for Windows (.NET)

.NET SDK for Windows providing face detection, **face liveness (anti-spoofing)**, and 1:1 / 1:N face matching. Built with .NET 8 / MAUI; runs entirely on the machine.

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet) on-premises biometric SDK suite.

<!-- faceonlive-seo:start -->
## Face recognition & liveness on .NET: FAQ

**What is a face recognition SDK for .NET?**
A library you embed to detect faces, match two faces (1:1) and identify people against enrolled faces (1:N). This SDK also includes passive liveness detection to reject printed photos, screen replays and masks, and it runs on the Windows machine with no cloud calls.

**How does liveness detection stop spoofing in an eKYC flow?**
Run it on the selfie before you trust the face match. Combine it with a check that the ID document is genuine, and keep a manual review path for borderline scores.

**Does it work offline? Where does biometric data go?**
It works offline. Images and biometric data stay on the machine; nothing is sent to FaceOnLive.

**Can I use it for face attendance, access control or customer identification?**
Yes. Enrol people once, then identify them against the gallery (1:N), or match a selfie to a single ID portrait (1:1) for eKYC.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet). License keys are bound to your machine code.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| Face recognition + liveness (Windows) | [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) |
| Face liveness / anti-spoofing (Windows) | [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows) |
| ID card, passport & driver license OCR (with document liveness) (Windows) | [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| Face attendance system (open source) | [face-attendance-system](https://github.com/FaceOnLive/face-attendance-system) |
| Face access control (open source) | [face-access-control](https://github.com/FaceOnLive/face-access-control) |
| Docker Compose setup for the engines | [face-recognition-docker](https://github.com/FaceOnLive/face-recognition-docker) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the .NET docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet#fr-windows) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet).

<!-- faceonlive-seo:end -->

## Features
- Face detection with landmarks and a **liveness score**.
- Biometric template extraction and similarity comparison.
- On-premises and offline; C# API for desktop apps.

## Requirements
| | |
|---|---|
| OS | Windows 10 (19041)+ |
| Framework | .NET 8 (MAUI) |
| IDE | Visual Studio 2022 |
| Engine | native face engine (bundled) |

## Setup
1. Open the solution in **Visual Studio 2022**.
2. Get a license key — free trial at **https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet**.
3. Put your key in a `license.txt` file next to the app (the demo reads it at startup — replace the `<YOUR_LICENSE_KEY>` placeholder).
4. Build and run.

## Quick start (C#)
```csharp
var faceSDK = new FaceSDK();

string license = File.ReadAllText("license.txt");
int status = faceSDK.Activate(license, 0);   // 0 == SDK_SUCCESS
if (status == 0) faceSDK.Init();

// detect, extract, and compare faces via the FaceSDK API
```

## API reference (`FaceSDK`)
| Member | Description |
|---|---|
| `Activate(license, machineType)` | Activate the SDK. Returns `0` on success. |
| `Init()` | Load the face models. |
| `DetectFaces(image)` | Detect faces with landmarks + liveness score. |
| `ExtractTemplate(image, face)` | Extract a face template. |
| `Compare(t1, t2)` | Compare two templates (`0.0–1.0`). |

**Status codes:** `SDK_SUCCESS (0)`, `SDK_LICENSE_KEY_ERROR`, `SDK_LICENSE_APPID_ERROR`, `SDK_LICENSE_EXPIRED`, `SDK_NO_ACTIVATED`, `SDK_INIT_ERROR`.

## License & support
Requires a valid license key — get one at **[faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows-DotNet)**. Keep `license.txt` out of version control. Questions: contact@faceonlive.com

## 📦 Full SDK download
This repository contains the source/demo code only. Download the complete SDK — engine libraries and models, with full project structure — from the [Releases](../../releases) page and extract it over this project.
