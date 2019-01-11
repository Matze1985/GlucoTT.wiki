# Frequently Asked Questions

## What do I do when a virus message?
* If you receive a warning message, let me know (Example: "Trojan:Win32/Fuerboos.C!cl")
* I will handle this issue here: [False positive reports to antivirus vendors for whitelisting](/Matze1985/GlucoTT/issues/8)
* GlucoTT does not track, spy and send your user data
* I give later false positive reports to antivirus vendors for whitelisting

## Why do I see a mistake with "X"?
![Example 4](https://github.com/Matze1985/GlucoTT/blob/master/Screenshots/Example_5.PNG)

This is where the general connection to Nightscout is checked

Be checked: 
* units
* current glucose value

If this error occurs, please check your Nightscout page

## Why is only one upload method supported?
![](https://raw.githubusercontent.com/Matze1985/GlucoTT/master/Screenshots/Example_6.PNG)
* GlucoTT checks all incoming glucose values via the following API (api/v1/entries/sgv?count=2)
* For example xDrip+: Please use one Cloud-Upload method under settings