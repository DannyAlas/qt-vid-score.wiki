# Installation 
#### System Requirements
* Operating System: Windows 7, 8, 10, or 11.
* Minimum RAM: 1Gb
* Hard Disk Space: 100Mb

## Installation Steps
1. Download the [latest release](https://github.com/DannyAlas/qt-vid-score/releases/latest).
2. Locate and double-click the downloaded file to start the installation process. 
> NOTE: Since the .exe file is not digitally signed, Windows might flag the file as potentially malicious. This is a standard warning for unsigned applications. [See below](https://github.com/DannyAlas/qt-vid-score/wiki/Installation#bypassing-windows-security-warning) for bypassing the warning See here for more info.
4. You may encounter a User Account Control dialog asking for permission to allow the app to make changes to your device. Click "Yes" to continue.
5. The installation wizard will guide you through the rest of the process. Follow the on-screen instructions.
6. Once the installation is complete, click "Finish" to exit the setup wizard.

## Accessing Application Data
Your application data is stored in the Video Scoring folder within the user's local AppData folder. To access this data, follow these steps:
* Press Win + R to open the Run dialog box.
* Type %LocalAppData% and press Enter.
* In the window that opens, navigate to the `Video Scoring` folder to access your application data.

## Bypassing Windows Security Warning
### SmartScreen
* If you see a warning titled "Windows protected your PC", click on "More info".
This will reveal the "Run anyway" button. Click on it to proceed.
### Virus Detected
* If Windows has detected a virus, open MicrosoftDefender. Navigate to `Virus & threat protection` and find `Protection History` under `Current Threats`. If the detected threat was for `Trojan:Win32/Wacatac.B!ml` you may allow it by setting it in the Actions dropdown. 
> This is a known issue of the free open-source [Inno Installer](https://jrsoftware.org/isinfo.php) used to bundle the application. Due to many threat actors also using the application to bundle their malware, the Windows Defenders machine learning algorithm has flagged these files. There is an open issue for this in the Microsoft Security Intelligence portal.

# Uninstallation
To uninstall the application, follow these steps:

* Search for "Add or remove programs" in the windows settings.
* Find Video Scoring in the list, select it, and click on "Uninstall".
* Follow the prompts to complete the uninstallation process.