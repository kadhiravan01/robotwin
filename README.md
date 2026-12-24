# RoboTwin

Monitor ABB robots, follow live motion in a 3D Digital Twin, and edit RAPID programs in one Windows application.

## [Download RoboTwin for Windows x64](https://github.com/kadhiravan01/robotwin/releases/download/windows/RoboTwin-Windows-x64.zip)

**137 MiB** | Includes the Windows installer and model library. No development tools required.

## Model library

RoboTwin includes 13 robot models and two positioners. You can also import your own compatible model packages.

## Install

1. Extract the entire ZIP to a short path such as `C:\RoboTwin`.
2. Run **RoboTwin-Setup.exe**. Open the app once, then close it.
3. Press **Windows + R**, enter `%APPDATA%\RoboTwin RC` and press **Enter**.
4. Copy the extracted **models** folder into this location. Preserve existing custom files.
5. Open RoboTwin and select **Start simulator** to explore without a controller.

### Adding your own models

Close RoboTwin. Copy each complete robot package into its own folder under `models`. Place versioned mechanism packages under `models\mechanisms-v1`. Restart the app to load the library.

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

Run `Get-FileHash .\RoboTwin-Windows-x64.zip -Algorithm SHA256` in PowerShell and compare the result with

`13c7728f63c3026023cd52313de42720b95833d7877c310ac1090ded927ad869`

</details>
