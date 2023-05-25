# PCB

## 2022-12-28, PCB Reverse Day 1

Unfortunately the PCB reverse project is starting later than I had hoped. Either way today I put in about 4 hours, not a ton was done since I had to make some symbols for kicad for the RAM, and then update the old ones I had made. Did figure out the ROM 8K vs 32K thanks in no small part to an article: https://cvaddict.com/article.php?articleid=26. The jumpers made sense before I read this, but I didn't realize the solder jumpers were on purpose on the bottom side. Added them to the schematic.

To back track, I'm starting at the CPU and working my way out. Ending the trace once I hit a dead end to any and all components. Pins 1,2,3,4,5,6, and 7 have been traced.

## 2022-12-29, PCB Reverse Day 2

Productivity is a bit low today, due to a redraw of the schematic. Divided it up into its subsections and the flow is much easier now. All the data lines have been traced out, which is fairly easy if you know how the parts have to be connected. TI stuff is bit reversed. Other than that everything is D0 to D0 and so on and so forth. Pins 8,9,10,11,12,13,14, and 15 have been traced.

## 2022-12-31, PCB Reverse Day 3-4

Only completed one i/o line on day 3, combined log with day 4. Completed tracing out all of the Z80 lines to some device (IC, Passive, or Transistor). Most of it makes sense and has a reason behind it. The oddity seems to be A0 of the address line being tied to the mode pin of the TMS9928. Though it does make some sense, a odd address is one mode and even is another when enabled. Also just to add, tracing is done by buzzing out the board. Essentially just using my eyes and the continuity function of my multi-meter to test connections from point to point. Z80 CPU has been completed.

## 2023-01-02, PCB Reverse Day 5

After a bit of time off I decided to try and complete some of the easier to trace subsystems. Video is easy since it is a duplication of the TI app sheet. Sound has only a few pins, cart IO port only had a few more, and decoder logic seemed easy to follow. All the those have been completed. Started updating some of the label names to reflect what they actually do vs the old IC_PIN version. Nothing really struct me as odd.

Whats left is the controller ports, clock/reset/logic (need to work on cleaning up the block), io ports expansion port, RF modulator, and power supply unit.

## 2023-01-03, PCB Reverse Day 6

Finished the clock, reset, misc logic, power supply, and controller logic. Needs a revision to make it look better. Its bit insane how the clock circuit is put together. The damn thing uses harmonics to generate the other clocks. Honestly it seems like an engineer was trying to be clever. I can't imagine its cheaper than using a proper clock crystals. Since 3.58 is NTSC and cheap and the TI one was plentiful. The two sound/video devices that use them are not synchronous busses, so it frankly makes zero sense, heck I doubt they are actually phase coherent. Which will be something interesting to check on the original intact coleco. RF modulator, and some pins on the expansion port left.

## 2023-01-04, PCB Reverse Day 7

Real quick, finished the RF modulator and expansion port. The rough draft is complete. The RF and clock sections are rough and will need a few passes to cleanup. The RF is really bad, its just a very confusing circuit due to the way its designed. Partly due to the expansion port having to switch one the inputs for a composite video feed. Essentially the expansion port can mix sound, or change to a composite video source.

Ok random idea, hook up a laser disc to the expansion, and code a game can generate graphics and go back and forth. It would of been much more interesting to mix it in with the TMS9918. Could be a fun change in a future version.

## 2023-02-05, PCB was done a while ago

Whoops, I did finish reversing the PCB after the last pass. I did do a double check against open source references. Fixed a few mistakes, but overall it was pretty good. Plus mine had some corrections for the refs, since they were also self generated, or a different version of the board. 

What has been done is PCB work. The few days leading up to today and placing major things such as the cart ports,  board dimensions, and mounting holes. With these placed a rough board was milled out and test fitted. This was close, and after a few tweaks is perfect.

Next was component placement. I figured out a interesting way of doing this. Essentially I scaled the high resolution PCB boards in gimp as one layer. Then I placed the front copper layer on top. Used the auto select tool to select all white space and delete it. This made it transparent. With this I was able to lay my board on top of the original and place components close to where they were originally located. There will be some differences since this will use either the orignal parts, new parts, new old stock parts, or a mix of the previous 3. Main board done, RF board is next, then PCB routing.

## 2023-03-05, PCB Work continues

Haven't been able to spend as much time working on this. Though I finally got the rough draft done of the PCB. At this point its good enough for public release as a early beta/rough draft of the schematic and pcb. NEEDS lots of work to cleanup and fix. Nets are routed close to where they are on the original board. 3D pieces need to be added. So much more to do, but at least its looking like a board at this point.

# RF circuit

## 2023-05-25, RF circuit stuffs

Long time no see! Mostly working on building boards and PCB layout fixes, when time permits. Issue today was the sound tank circuit. This is the first RF board made from scratch. One issue before I get to the tank circuit was the initial coils I wound were too many turns, which didn't allow the TV to easily tune to the RF output. Reducing the coils fixed this issue (15 vs 14). The sound tank circuit is just a parallel resonant circuit. The coleco uses a variable inductor with a built in capacitor. With this in mind, and using the original adam schematic, and some equations from my EE days this should of been a 82 pf to 100pf cap with a 8uH to 16uH variable inductor, for 4.5 Mhz. This matches the schematic. The slot 10 05-07 was the first choice. No combination of cap or resistors else where would allow this to start oscillating on its own. If scope or some other device is attached after power on, it would start to oscillate. After looking over and over at this I figured it had to be the Q factor of the variable inductor, so I started with a low value of capacitence (68 pf) and changed the variable inductors for larger values. I landed upon the slot 10 03-09, with a 22 pF TDK cap could tune in decently and self oscillate (it would self oscillate at 68pf but not high enough in frequenct to tune to 4.5 Mhz). I recommend tweaking the capacitence down if the inductor doesn't have enough travel.
