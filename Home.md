#Welcome to my Raspberry Pi Midi Pedalboard (controller, switcher, looper) project !

As I am a little puzzled and despited in the fact I can't have exactly what I need with a commercial and very known Midi Foot Controller, I start my own from scrach.

It will be Open Source and Open Hardware !

But I will re-use my libraries from my previous Open Source project and used for my Valves Guitar Preamplifier because I have selected the same "heart" and as I must add the Midi support to my preamp, it's easy to profit to my efforts for it to reproduce the same for a "stand alone" Midi Pedalboard.

What is the requested hardware architecture ? Here is a temporary and evolutive list :

- modular (one small PCBs for each bloc of I/O channel as loops or switches, 
  including switch chips, I2C decoder, jack connectors and status LED) letting it to grow depending the needs
- stereo, of course (twice modules quantity, one for each channel left or right, all the same module model, same PCB and components population) !
- two main internal loops A/B (for front and effect loop in your AMP or PREAMP) all local external loops for pedals are swapable from A main loop to B main loop and reverse dynamicaly (remote switches on each module)
- I2C protocol to drive the modules
- each "external loop" or "external pedal/effect" can be inserted or deleted from the main loop
- each "external loop" or "external pedal/effect" can be moved along the main loop, letting to choose the 
  correct insertion point (after/before any another one)
- external loops can be "software wired" in serial or parallel dynamicaly 
- large I2C display to show status, parameters and Songs Titles from a songs setlist
- "anti-plop" dispositive (a kind of little drop to avoid some click or "boom" into the audio when a loop is switched
- few expression pedals inputs. Something independantly activated as "from scenario/memory #1 to scenario/memory #2" as exemple.
- splitable pedalboard (one zone for one equipment, "or exclusive" select mode)
- stompbox mode (separate pedal driving one external effect as on/off "latched" or temporary until released or sending a Midi message)
- two Midi sets sent for each pedal/trigger depending the LED status (as an ON/OFF toggle switch mode)
- analog inputs for analog expression pedals
- inputs for external "branded" stompboxes (temporary or permanent switches permit to send Midi messages rather than their simple ON/OFF status)
- different "banks" for different configurations sets, each with own pedals and midi messages settings
- switches outputs can be forced "on", "off" or "unchanged" depending what the user wants to do
- must let finish the effect sound queue if muted suddently
- Midi messages filtering (IN and OUT ways)
- Midi messages translation (IN and OUT ways)
- songs setlists whith different "status" waypoints (as clear step#1, then crunch step#2, then big disto step#3, etc...)
- 16 pedal keys (logical switch inputs) minimum for 12 notes sending if needded to pilot a synthetizer or other music notes generator or use it as a keyboard (orgue) feet keyboard for bass range, and 0 to 9 then 1 to F values input.
- a small display beside each pedal button to edit the text as a label for remember what is switched or Midi sequence
- 2 triggers for Midi messages : when pushing the pedal button, then when releasing the pedal button (to use the pedalboard as a Midi master keyboard for note duration)


2016-August-27 :
This is the first attempt to define a BUS (and its connector, may be a simple DIL tulipe support for Integrated Circuits for low cost) which will receive all the switching modules.
Each independant switching module will be able to insert itself anywhere (first, second, third position, etc...) in any main loop A or B after or before any other external pedal(s) loop, not only in serial, but also in parallel with any other module. The BUS is expendable by having a longer connector which will be at the module bottom, the first pins must not move or to be reafected to other features/signals for compatibility.

![midi pedalboard bus](http://www.hamwlan.net/images/midipedalboard/Switching_modules_BUS_connector.jpg)

![switching unit](http://www.hamwlan.net/images/midipedalboard/Switching%20Unit.jpg)

![remote controler (foot switches)](http://www.hamwlan.net/images/midipedalboard/FOOT%20SWITCHES%20UNIT.jpg)

This list will be increased depending ideas...

You can contact me for any discussion at f6hqz-m@hamwlan.net

Have fun !
Francois
