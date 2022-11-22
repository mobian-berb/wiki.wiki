Welcome to the wiki wiki!

## Pocof1 fix modem on last images:


roiarthurb: like spaetz said if you're talking about the wifi, install the 20221002 image the wifi will work, you can then just do regular updates (apt of Software app). If you're talking about the modem the setup script (I forget the name on top of my head but there's a systemd unit you can find with list-units look for something like "sdm845 setup") find the script it calls, the AID it extracts actually contains two (one for each sim slot) needs to be "awk'ed" to split it in two at the space, and the first one passed to the rest of the script. You'll also note that the simcard must be inserted before boot (or you must call that script again and restart ModemManager.service). Do that and the modem will work. Bluetooth you'll need to futz with the firmware, the .tlv one from the atheros package doesn't work at all, the one from the OnePlus6 firmware has better outcomes (but I'm still having some issues). Audio is WIP