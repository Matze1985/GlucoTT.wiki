# Application settings
Description of the application settings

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
* Add in app settings `BG_TARGET_BOTTOM` & `BG_TARGET_TOP` or with `BG_HIGH` & `BG_LOW`