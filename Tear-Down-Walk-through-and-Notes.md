[[_TOC_]]
### What is this

This is not a step by step on how to do this. Its just my notes on the big stuff, a blog of sort. This is also the first time I'm reverse engineering a console to this level AND documenting it. I frankly started this before creating the wiki. Which means I'll have missed something to document and don't have the exact pics I'd like to have. I have tried to recreate as much as I can.

### Process

The methods are pretty conventional for this tear down. The enclosure is a plastic that is held together by screws. The PCB is mounted with screws and RF shielding. PCB is a double layer board of decent density.

### Overall

<img src="pics/control_unit/IMG_20221109_202942104_HDR.jpg" width="50%" height="50%">

The process of taking the Colecovision down to the final result took a few days. The final result is every single piece of the unit being separated from the assembly. Only issues were the loss of the front sticker (on purpose) and breaking the z80 CPU (not on purpose). Other wise all parts are documented, organized and marked. The control device also exists and has a identical board revision so any issues in the process can be corrected by checking the control.

### Start

#### Enclosure

First and simplest part is to take apart the console enclosure. I wont go into depth on this. The unit uses 8 number 2 Philips screws to attach the bottom to the top. The front panel has 3 number 2 Philips screws under it holding it on. Do not remove the front panel screws. The sticker is not replaceable. Only remove the 8 bottom screws and gently pull the bottom piece of the shell while pulling the top forwards while lifting up. This will un-clip the front panel around the bottom piece and give access to the internals.

<img src="pics/tear_down/IMG_20221107_182352295_HDR.jpg" width="33%" height="33%"> 
<img src="pics/tear_down/IMG_20221107_182358186_HDR.jpg" width="33%" height="33%">
<img src="pics/tear_down/IMG_20221107_182421853_HDR.jpg" width="33%" height="33%">
<img src="pics/tear_down/IMG_20221107_182426955_HDR.jpg" width="33%" height="33%">

#### PCB removal

With the enclosure removed the PCB will be attached to the bottom piece. The PCB is contained in a RF shield. The first task is to remove the 3 screws that hold the top portion of the RF shield to the unit. This will be held in 3 number 2 Philips screws. It may also have a ground strap or two. Remove them with soldering iron. Remove the screws and the top shield will come off. From there 2 more number 2 Philips screws will need to be removed from the PCB. After this the PCB will be removable from the bottom piece of the enclosure.

<img src="pics/control_unit/IMG_20221109_203215642_HDR.jpg" width="33%" height="33%">

**Warning** The above picture is of the control unit and its modified power supply setup.

### PCB Tear Down

#### RF sub-assembly Removal. 

Solder wick is your friend for this assembly. I recommend the Techspray Prowick 1811-25F. It works well, has plenty of flux and is the right thickness for most jobs. First, pop the top cover off the RF sub-assembly. The metal shell will need to have all the solder removed from it. There are 6 tabs that attach the sub RF modulator board to the metal casing. Carefully unsolder these, then flip the board over. There will be 5 tabs from the metal casing attaching it to the main PCB. Carefully unsolder these as well, use plenty of heat. Next a row of 8 pins needs to be unsoldered. These electrically connect the main board to the RF board. They are the only single inline row between the metal tabs unsoldered previously. Be mindful of these since they are contained in a plastic shell. Once this is all unsoldered, the board will be removable. Though it maybe a bit tough, but you will not have to rip it out. Double check everything as you gently pry the sub assembly off.

<img src="pics/tear_down/IMG_20220904_121802770.jpg" width="33%" height="33%">
<img src="pics/tear_down/IMG_20220904_121731437.jpg" width="33%" height="33%">

#### Component Removal
##### Mechanical
##### Capacitors
##### Resistors
##### Inductors
##### Transistors
##### ICS

[Go Back to Main Page](Home)