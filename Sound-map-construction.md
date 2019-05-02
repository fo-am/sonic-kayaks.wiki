# Guidelines on creating maps useable with the sonic kayak system

1) Point browser to - [sonicmap.fo.am](http://sonicmap.fo.am)
2) Log in with user/password
3) Use draw polygon tools on left hand side to create polygons on map.
4) Once completed, save them with a name - the same name as sound file. 
5) Once all polygons are completed - export zones and save as .json file. 
6) Load .json file onto USB Stick (used on sonic kayak system) - save as map.json in *** directory on the USB stick.
7) Once sound files are all 16 bit .wav files they can be loaded into the *** directory on the USB stick.
8) In order for the correct sounds to be played at the same times , the puredata (.pd script needs to be updated).
9) Puredata needs to be installed to do this. The 'select' script should be opened.
10) Replace/add list of sound/polygon names to the 'select' box in the script. 
11) Modify operator such as `1shot` or `loop` to dictate how the sounds are played. 

# Notes
- One map for each user on the web interface. 
- Ensure name of zones link to names of sound files. 
- All sound files must be 16 bit .wav files. Other file types can be converted with Audacity. 
- All sounds files should be of equal volume ~0.5Db? The amplify tool in Audacity can be used to do this. 
- Don't use Windows to modify the USB stick - it can corrupt it. Linux only...