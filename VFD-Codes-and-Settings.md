# VFD Codes and Settings

Below, you will find a table containing the codes and settings used on the VFD for our motionbase. There are hundreds of different settings, so we recommend reading through the VFD manual, found [here](http://www.hitachi-america.us/supportingdocs/forbus/inverters/Support/WJ200_Instruction_NT325X.pdf) for more information. There is software that you can download to your computer with which you can flash a set of parameters to the VFD over a USB connection. With 6 VFDs and several settings to change per VFD, it is recommended that you use the software. The download for that can be found [here](http://www.hitachi-america.us/ice/inverters/support_service_sales/software_dloads/). The software is called ProDriveNext. If, however, you wish to do it manually, set B037 first, as it will allow you to access all of the settings. Some of the settings listed here are hidden by default.

| VFD Setting | Description                     | Setting        |
|-------------|---------------------------------|----------------|
| A001        | Frequency Source                | 01             |
| A002        | RUN Command                     | 01             |
| A003        | Base (Source) Frequency         | 60 (Hz)        |
| A004        | Max (Rated) Frequency           | Up to 120 (Hz) |
| A014        | Ending point of input voltage   | 50 (% of 10V)  |
| A041        | Torque Boost Option             | 01 (Auto)      |
| A046        | Voltage Gain for Auto           | 255            |
| A047        | Slip Compensation Gain for Auto | 255            |
| F001        | Standard Default Frequency      | 0              |
| F002        | Acceleration Time               | 0.01 sec       |
| F003        | Deceleration Time               | 0.01 sec       |
| B037        | Unlock All Options              | 0              |
|B008| retry after overcurrent | 4|

** brownlab note: F002 and F003 are currently set to ".2" for motors 3 and 5 to help with a persistent overcurrent issue. 3/24/17

As you will notice, there are some settings for Torque boost. We found that some of our VFDs were not supplying enough power to the motors to provide the torque needed to move the platform with weight on it. These settings provide a boost in the voltage supplied to the motors at low frequencies (low motor speeds). 