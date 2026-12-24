# RoboTwin

Monitor ABB robots, follow live motion in a 3D Digital Twin, and edit RAPID programs in one Windows application.

## [Download RoboTwin for Windows x64](https://github.com/kadhiravan01/robotwin/releases/download/windows/RoboTwin-Setup.exe)

**132 MiB** | Includes the Windows installer and model library. No development tools required.

## Model library

RoboTwin includes 13 robot models and two positioners. You can also import your own compatible model packages.

## Install

1. Download and run **RoboTwin-Setup.exe**.
2. Open RoboTwin. All 15 model packages are installed automatically on first launch.
3. Choose **Start simulator** or connect to your controller. Existing model folders are preserved.

### Adding your own models

Close RoboTwin. Copy each complete robot package into its own folder under `%APPDATA%\RoboTwin RC\models`. Place versioned mechanism packages under `models\mechanisms-v1`. Restart the app to load the library.

If the Digital Twin shows a generic robot, check that the package is compatible and that the folder path ends in `models\<robot ID>\model.json`. Avoid nesting a second `models` folder inside the first.

The installer is unsigned. Follow your organization's software policy.

## Connect a controller

Open **Settings > Connection**. Choose **IRC5** for RobotWare 6 or **OmniCore** for RobotWare 7. Enter the controller address, port and authorized account details. Verify the controller identity and HTTPS certificate where applicable, then select **Test connection** and **Connect**.

| Workspace | What you can do |
| --- | --- |
| Dashboard | View joint values, operating status and production history. |
| Digital Twin | Follow supported robots and external axes in 3D. |
| Program Studio | Edit, analyze and generate RAPID modules. |
| Application, I/O and Event Logs | Monitor process signals and investigate controller events. |
| Remote Sharing | Invite read-only viewers over HTTPS. |

## Controller support

Monitoring and temporary module transfers were tested on virtual IRC5 (RobotWare 6.16.4030) and OmniCore (RobotWare 7.21.5) controllers. Physical controller compatibility still requires on-site validation.

Program transfer requires the ABB PC SDK runtime and is limited to supported virtual controllers. Validate generated motion in RobotStudio before use.

<details>
<summary>Verify the download</summary>

Run `Get-FileHash .\RoboTwin-Setup.exe -Algorithm SHA256` in PowerShell and compare the result with

`a4794c08318dda1acb5052df378e4dcf7f639eab38b6150ec860a0e1697a2d7e`

</details>
