# RoboTwin

Monitor ABB robots, follow live motion in a 3D Digital Twin, and edit RAPID programs in one Windows application.

## [Download RoboTwin for Windows x64](https://github.com/kadhiravan01/robotwin/releases/download/windows/RoboTwin-Windows-x64.zip)

**137 MiB** Â· Includes the installer and model library. No development tools required.

## Install

1. Extract the ZIP to a short path such as `C:\RoboTwin`.
2. Run **RoboTwin-Setup.exe**. Open the app once, then close it.
3. Press **Windows + R**, enter `%APPDATA%\RoboTwin RC` and press **Enter**.
4. Copy the included **models** folder into this location. Preserve any existing custom models.
5. Open RoboTwin and select **Start simulator** to explore without a controller.

The installer is unsigned. Follow your organization's software policy.

## Model library

RoboTwin includes 13 robot models and two positioners. You can also import your own compatible model packages.

Close RoboTwin, copy each complete robot package into its own folder under `%APPDATA%\RoboTwin RC\models`, then restart the app. Place versioned mechanism packages under `models\mechanisms-v1`.

## Connect a controller

Open **Settings â†’ Connection**. Choose **IRC5** for RobotWare 6 or **OmniCore** for RobotWare 7. Enter the controller address, port and authorized account details. Verify the controller identity and HTTPS certificate where applicable, then select **Test connection** and **Connect**.

| Workspace | What you can do |
| --- | --- |
| Dashboard | View joint values, operating status and production history. |
| Digital Twin | Follow supported robots and external axes in 3D. |
| Program Studio | Edit, analyze and generate RAPID modules. |
| Application, I/O and Event Logs | Monitor process signals and investigate controller events. |
| Remote Sharing | Invite read-only viewers over HTTPS. |

Tested with RobotStudio virtual controllers. Physical installations require independent validation. Program transfer is limited to supported virtual controllers and requires the ABB PC SDK runtime. Validate generated motion in RobotStudio before use.

<details>
<summary>Verify the download</summary>

Run `Get-FileHash .\RoboTwin-Windows-x64.zip -Algorithm SHA256` in PowerShell and compare the result with

`13c7728f63c3026023cd52313de42720b95833d7877c310ac1090ded927ad869`

</details>
