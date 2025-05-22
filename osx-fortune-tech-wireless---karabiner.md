Karabiner 14.12.0.      
$HOME/.config/karabiner/karabiner.json.      
_Enjoyable used previously_.      
/var/log/karabiner/grabber.log.       
    

### alert:
`Fortune Tech is ignored temporarily until {key_code: 220} pressed again`

-- key codes
165 fn
174 audio incr/decr
220 backslash

-- device sends unintended key up events regardless..
[alert](https://karabiner-elements.pqrs.org/docs/manual/misc/ignored-temporarily/)

### log
[2025-04-13 03:10:59.806] [info] [virtual_hid_device_service] received request::virtual_hid_pointing_terminate: 1835d1ba4b092cf0.sock.        
[2025-04-13 03:00:03.712] [error] [grabber] received data is corrupted. 


### event-viewer   
each button press shows multiple up3/down3/up3
-- beyond event-viewer, how to debug this ??
-- basic macOS <<pay-to-play>>

### trouble-shoot
- updated to 14.13
  - no key-events detected
  - (restart) multiple up3/down3/up3 events; same as before
  - **after several hours** could not figure out!

2025-05-21
### 14.13.0 updated
- appcleaner uninstaalled
- reinstalled with .dmg

### misc
- key-repeat/delay fast/short
- boot in safe mode [corrupted-cache](https://karabiner-elements.pqrs.org/docs/help/troubleshooting/allow-button-does-not-appear/)
hold down shift when reboot





---

-- from readme(Anki-scripts)
-- if using Dongle (mapped in Karabiner/Hammerspoon)
top-front   ;   z (underline edit/review)
a           ;   space
x           ;   2
y           ;   -
b           ;   4
top-left    ;   *
top-right   ;   not-used (2)   
left-arrow  ;   Command
right-arrow ;   h
Better Touch Tool
<strike>middle click -> edit-mode + underline</strike>
5 z   ;   underline







