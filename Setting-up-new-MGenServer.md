# Why to set up new server
The more servers you have, the less time jobs wait in queue for free server

# How to set up new server
- Install Windows 7 or 10 (x64 version is recommended for virtual instruments)
  - Disable sleep and hibernation 
- Install Mysql ODBC driver x86
  - Needs Visual Studio 2013 redistributable
- Install AutoHotKey
- Install Reaper
  - Install virtual instruments
  - Install plugins
  - Open MGen/Reaper/orchestra5.rpp
  - Import LUA script MGen/Reaper/render-midi.lua and assign F12 keyboard shortcut
  - Set up render dialog: https://i.imgur.com/wRmavnX.png
  - Set up MIDI File Import dialog: https://i.imgur.com/cgJMIwR.png
- Unzip MGen and MGenServer into C:\MGen
  - Needs Visual Studio 2017 redistributable
  - Connect share from web server to folder MGen/share
  - Specify ODBC login/password in server/server.pl
  - Check paths to executables in server/server.pl
  - Set playback speed to 100 in configs/settings.pl
  - Run to activate MGenServer monitoring: server/disable-wer-ui.reg
  - Run to disable antispyware: server/disable-antispyware.reg
  - Set reaper start pause in /server/server.pl