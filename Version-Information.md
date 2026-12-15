## Version information 
### Version 1.3.1 12-2026:
* Added support of FluidNC and uCNC firmware.
### Version 1.2.27 12-2025:  
* Changed the background color of the Start Position to orange when the Start Position is not zero in the Steps and Pstepstask.
### Version 1.2.25 10-2024: 
* Fixed the speed in the constant speed task that was not always constant.
### Version 1.2.23 12-2022:
* Added a StartPosition to the Steps task.
* Added a checkbox to select max rate for all tasks.
* Added a GotoStart button to the Steps and Psteps task (go to the startposition - 10° and than back to the start position) for eliminating backlash.
* Fixed bug some PC's configured to use a comma (,) as decimal separator (Country depended), are unable to connect to the controller.
### Version 1.2.21 09-2022:
* Added a menu structure to Select Device in the Setup task
* Fixed bug not saving the CW/CCW setting in the Steps and PSteps task.
* Fixed bug StepDown/StepUp was reversed in the PSteps task
## Previous versions
### Version 1.2.19 03-2022:
* Fixed bug not always saving settings when changing tasks.### Version 1.2.17 01-2022:
* Fixed bug not unlocking the rotarytable before referencing.
### Version 1.2.15 07-2021:
* Added External Control so CNCR can be controlled by other applications. See the Setup ExtCtrl task for more information
* Added user macro settings to the Setup GRBL task for the Grbl_ESP32_R controller
* Added unlocking the table before moving even if AutoLock is not active
* Fixed headers in the Setup Grbl task
* Fixed SPT button not working for some tasks
* Fixed bug not showing the settings when starting in the Setup Grbl task
### Version 1.2.13 04-2021:
I can’t get a new version released by Microsoft that has a trial option and usage license options. To avoid wasting any more time I have decided to drop the one year and permanent usage licenses. All (new) owners of an app license can use the app without limitations.
### Version 1.2.11 03-2021:
* Fixed bug, trial version not working any more.
### Version 1.2.9 03-2021:
* Added a PSteps task to rotate the rotary table at evenly spaced positions from a settable starting point.
### Version 1.2.7 01-2021:
* Added user settable macro’s for locking and unlocking the table using a second stepper.### Version 1.2.5 12-2020:
* Changed the support site to: [GitHub](https://github.com/MetalWorkerTools/CNCR)
### Version 1.2.3 11-2020:
* Added support for a Wi-Fi connected grbl_ESP32 controller.
* Added an option to start in the Setup task for those who want to do referencing at startup.
* Added a Select Previous Task (SPT) button to the Setup and Setup Grbl task to select the previous task.
### Version 1.2.1 08-2020:
* Added an Automatic Tool Change (ATC) task. Read the chapter ATC and Setup ATC for more information.
*  Extended the Hardware Compatibility list, read the chapter Hardware Compatibility for more information.
### Version 1.0.31 07-2020:
* Added referencing (homing), read the chapter Setup and Setup Referencing for more information.
* Added support for [grbl-HAL](https://github.com/terjeio/grblHAL) controllers 
* Added support for [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32) controller 
* Added a Hardware Compatibility list, read the chapter Hardware Compatibility for more information.
### Version 1.0.29 06-2020:
* Added Backlash Compensation and options to show the work position of the controller and/or the rotary table position. See the Setup task for more information.
### Version 1.0.27 06-2020:
* Added acceleration keys to select a task, abort the rotary table movement, step and stop the rotary table and (un)lock the rotary table. See the chapter Acceleration keys for more information.
### Version 1.0.25 03-2020:
* Added a permanent usage license.
### Version 1.0.21 12-2019:
* Added an option to show all serial devices even those having exotic names.
* Fixed bug unable to connect to Comports Higher than 19.
### Version 1.0.19 11-2019:
* Added AutoLock to the Position task.
### Version 1.0.17 11-2019:
* Fixed bug some edit boxes not read only during rotations.
* Fixed bug unable to connect using IP on private networks defined as public.
### Version 1.0.15 10-2019:
First public released.
