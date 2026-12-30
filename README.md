# TCPLightingWebInterface - Can be used with IFTTT!
Creating a local web interface to work with the 'Connected by TCP' bulbs.

# 2027 Update
- Injecting this at the top of the Readme. I'm not Dead!
- I know, no changes or updates really in 9 years, might as well have called this project dead, however...
- I'm leaving this project more or less as is, but have two other projects to have a look at:
- 1) https://github.com/bren1818/TCPLighting-OrigWeb-Revamp (The "original web UI" ported and made to work from the original firmware.
  2) https://github.com/bren1818/TCPLighting2027 (This project + some enhancements, bug fixes and upgrades)
- The two projects above have been started/restarted, worked on and abandoned a few times over the years, but I finally dumped the files into a new repos and am putting them out there. #1 is essentially the original web ui which shipped with the bridge, extracted, and then backend mapped to an augmented PHP API based on this project. #2 is this project, but I added some MQTT integrations with the help of OpenCode. I also fixed a few bugs, and ported some missing functionality to the web UI.
# So why are the projects separate?
- Some people feel strongly opposed to vibe coding. I understand that. This project is vanilla human coding. The TCPLighting-OrigWeb-Revamp is more vibe code than human code (albeit with a human in the loop and careful instructions & oversight). TCPLighting2027 is still majority my original human code, but I used OpenCode to create most of the MQTT integration which connects to the updated API functions (For use with Home Assistant --> https://github.com/hobbyquaker/mqtt2matter (MQTT2matter) --> Alexa integration). There is also a bit of cross pollination of the two projects. Open Code made it far faster to assess/extract some of the bridge commands. The TCPLighting2027 enhancements I'd started and restarted many times, but always got caught up with other things, so now I'm putting it out there.

Let me place this note at the top of the readme. Using this project in conjunction with IFTTT, webhooks and say a Google Home will allow you to control your lights again using voice commands. I will document the procedure step by step. 

See the fleshed out Wiki: https://github.com/bren1818/TCPLightingWebInterface/wiki

The goal of this project is to re-create and improve upon the web interface which was used to control the Connected by TCP bulbs. The web interface was removed and the 'Connected by TCP' line was discontinued, leaving people with the bulbs out of luck, myself included.

After doing some reading, de-compiling the Android source code, reverse engineering and some time, I have put together this simple PHP web interface with a GUI that can be used to control the Connected by TCP bulbs. This interface should work with the latest bridge firmware, and the previous version of the firmware  as well. All that needs to be done is modifying some strings in the include.php file. This can also be used with IFTTT via web hook commands issued to the API.php

The web application will walk you through creating a token (if required) and then present you with an interface showing you your currently setup rooms, devices and bulbs.

Devices, individual lights, or rooms can be turned on or off by the web interface or dimmed.

Please see Wiki for Bridge commands and setup on a Raspberry Pi

#Scheduler

I have created an interface where you can create a schedule for devices to turn on or off or dim depending on day of week and time of day. If you plan on using this, I recommend setting up an event which runs every minute and executes the runSchedule.bat file. You may need to edit this file to match your setup. - documentation to come in the wiki

I really hope you enjoy this project and it works well for you!



