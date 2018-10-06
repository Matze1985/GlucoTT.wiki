# Application settings
Description of the application settings

## GUI settings:
* Close GUI with <kbd>Esc</kbd> 
* Save settings with Close GUI with <kbd>Enter</kbd> 

![](https://raw.githubusercontent.com/Matze1985/GlucoTT/master/Screenshots/Example_4.PNG)

## Nightscout
* Set a valid Nightscout URL for reading glucose values

## Desktop width/height
* Define the display position of the tooltip

## Options
### Autostart
* Startup option for tooltip
* Set `1` for on or `4` for off
* Standard is `1`

### Update
* Check for app update
* Set `1` for on or `4` for off
* Standard is `1`

### TTS 
* Read glucose values every zero minutes (Text-To-Speech)
* Set `1` for on or `4` for off
* Standard is `4`

### Play alarm
* For fully working option add in your Azure or Heroku app settings: `BG_TARGET_BOTTOM` & `BG_TARGET_TOP` or `BG_HIGH` & `BG_LOW` with a mg/dl value
* Play alarm of low or high glucose values (tada.wav from windows media folder)
* Alarm works when deposited in Nightscout
* Set `1` for on or `4` for off
* Standard is `4`
* If you do not set a alarm by Nightscout, you will not see any icons

![](https://raw.githubusercontent.com/Matze1985/GlucoTT/master/Screenshots/Example_3.PNG)

### Update-Check for cgm-remote-monitor
* The update check takes place every interval glucose readings
* For deactivated option as input default user set `GitHub-Account`
* For activated option set your GitHub username
* The update check for the branch is automatically

# TrayMenu
## Hotkeys
* <kbd>Ctrl</kbd><kbd>Alt</kbd><kbd>n</kbd> = Open Nightscout page
* <kbd>Ctrl</kbd><kbd>Alt</kbd><kbd>s</kbd> = Open Settings
* <kbd>Ctrl</kbd><kbd>Alt</kbd><kbd>h</kbd> = Open Wiki
* <kbd>Ctrl</kbd><kbd>Alt</kbd><kbd>e</kbd> = Close application
