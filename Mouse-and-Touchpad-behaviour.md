# https://help.ubuntu.com/community/SynapticsTouchpad
## List input devices
xinput list

## Device test
xinput will start tracking mouse movement. 
* xinput --test 11

## Print device settings
xinput --watch-props 11

## Change Device Accel Profile (274) to zero profile
xinput --set-prop 11 274 0

