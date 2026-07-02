# FaceOnLive — Face Recognition & Liveness SDK for Windows (.NET)

.NET SDK for Windows providing face detection, **face liveness (anti-spoofing)**, and 1:1 / 1:N face matching. Built with .NET 8 / MAUI; runs entirely on the machine.

> Part of the [FaceOnLive](https://faceonlive.com) on-premises biometric SDK suite.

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
2. Get a license key — free trial at **https://faceonlive.com**.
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
Requires a valid license key — get one at **[faceonlive.com](https://faceonlive.com)**. Keep `license.txt` out of version control. Questions: contact@faceonlive.com

## 📦 Full SDK download
This repository contains the source/demo code only. Download the complete SDK — engine libraries and models, with full project structure — from the [Releases](../../releases) page and extract it over this project.
