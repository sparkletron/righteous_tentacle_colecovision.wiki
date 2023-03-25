[[_TOC_]]

### What is this

This is not a step by step on how to do this. Its just my notes on the big stuff, a blog of sort. This is also the first time I'm reverse engineering a console to this level AND documenting it. I frankly started this before creating the wiki. Which means I'll have missed something to document and don't have the exact pics I'd like to have. I have tried to recreate as much as I can.

### Process

The methods are pretty conventional for this tear down. The enclosure is a plastic that is held together by screws. The PCB is mounted with screws and RF shielding. PCB is a double layer board of decent density.

### Overall
![GU 640 scale](https://user-images.githubusercontent.com/3502462/227730934-ef2bf7f7-bf69-40fd-8839-e984f29aa3f9.jpg)

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/control_unit/IMG_20221109_202942104_HDR.jpg" alt="" width="50%" height="50%">

Reason for removing the components from the PCB is to trace all the of the connections. The nature of a double sided PCB is the top mounted through hole parts hide traces and make the effort harder. The process of taking the Colecovision down to the final result took a few days. The final result is every single piece of the unit being separated from the assembly. Only issues were the loss of the front sticker (on purpose) and breaking the z80 CPU (not on purpose). Other wise all parts are documented, organized and marked. The control device also exists and has a identical board revision so any issues in the process can be corrected by checking the control.

### Start

#### Enclosure

First and simplest part is to take apart the console enclosure. I wont go into depth on this. The unit uses 8 number 2 Philips screws to attach the bottom to the top. The front panel has 3 number 2 Philips screws under it holding it on. Do not remove the front panel screws. The sticker is not replaceable. Only remove the 8 bottom screws and gently pull the bottom piece of the shell while pulling the top forwards while lifting up. This will un-clip the front panel around the bottom piece and give access to the internals.

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_182352295_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_182358186_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_182421853_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_182426955_HDR.jpg" width="33%" height="33%">

#### PCB removal

With the enclosure removed the PCB will be attached to the bottom piece. The PCB is contained in a RF shield. The first task is to remove the 3 screws that hold the top portion of the RF shield to the unit. This will be held in 3 number 2 Philips screws. It may also have a ground strap or two. Remove them with soldering iron. Remove the screws and the top shield will come off. From there 2 more number 2 Philips screws will need to be removed from the PCB. After this the PCB will be removable from the bottom piece of the enclosure.

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/control_unit/IMG_20221109_203215642_HDR.jpg" width="33%" height="33%">

**Warning** The above picture is of the control unit and its modified power supply setup.

### PCB Tear Down

#### RF sub-assembly Removal. 

Solder wick is your friend for this assembly. I recommend the Techspray Prowick 1811-25F. It works well, has plenty of flux and is the right thickness for most jobs. First, pop the top cover off the RF sub-assembly. The metal shell will need to have all the solder removed from it. There are 6 tabs that attach the sub RF modulator board to the metal casing. Carefully unsolder these, then flip the board over. There will be 5 tabs from the metal casing attaching it to the main PCB. Carefully unsolder these as well, use plenty of heat. Next a row of 8 pins needs to be unsoldered. These electrically connect the main board to the RF board. They are the only single inline row between the metal tabs unsoldered previously. Be mindful of these since they are contained in a plastic shell. Once this is all unsoldered, the board will be removable. Though it maybe a bit tough, but you will not have to rip it out. Double check everything as you gently pry the sub assembly off.

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20220904_121802770.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20220904_121731437.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183357780_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183357780_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183403226_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/PXL_20221120_143833735.jpg" width="33%" height="33%">

#### Web sourced image

The original methods for this project did not include the level of documentation I am putting together. Due to this some images were not taken that should of been. I was able to source an image of a similar board to the tear down one (version F vs F1). A blogger by the name samson7point1 put together a lovely project log about his RGB mod (https://yesterware.blogspot.com/2020/04/colecovision-rgb-mod.html). The image below is his image, it is copied here for reference, and the original URL embedded into it.

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/outside_sources/Coleco_clean_mobo_TMS_circled.jpg" width="33%" height="33%">

#### Component Removal

##### Mechanical

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183453519_HDR.jpg" width="33%" height="33%">

Few components are mechanical. These consist of a power switch, reset switch, cartridge port, 2 DB9 Joystick ports, and 4 wire power connector. Power switch is un-soldered by removing its 6 electrical connections and its two tabs. Reset switch is 4 electrical connections, though its plastic so care is needed. The cartridge port is riveted to the PCB. A 3/8th inch drill bit is need to drill the rivets out from the PCB side. Be careful to not damage the board. The solder connections on the bottom can be un-soldered, or a heat gun can be use. Be mindful of the plastic. DB9 Joystick ports are just 9 pin connectors. They can be un-soldered using solder wick and an iron. The wires of the 4 wire power connector are removed using solder wick as well.

##### Capacitors

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183416290_HDR.jpg" width="33%" height="33%">

Most capacitors are a ceramic type. Very few are electrolytic. All of these can be un-soldered any way you see fit since they are all radial type 2 terminal device. Used a desoldering gun.

##### Resistors

All the resistors are 1/4 watt carbon type. All of these can be un-soldered any way you see fit since they are all axle type 2 terminal device. Used a desoldering gun.

##### Inductors

Most inductors are a dipped package type. They are un-soldered with any tools. The wire round ferrite cores on the main PCB can be un-soldered any way that doesn't damage the board. The RF PCB is being saved till later, as its a single sided PCB and easy to trace without removing components. My own method is to use a desoldering gun.

##### Transistors

Only a few BJT 2N3904/6 transistors. 3 lead devices in through hole package. Un-solderer with a desoldering gun.

##### ICS

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183524079_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183543271_HDR.jpg" width="33%" height="33%">

** Images above contain lists of parts that has mistakes. See detailed part listing for corrected version.

The final parts to remove are all of the IC's. From the typical 16 pin DIP to 40 pin DIP packages. A double sided board makes this a bit more difficult. A desoldering gun can remove a good amount in a first pass. The 2nd pass is to use a hot air soldering device. This softens the rest of the solder and makes removal much easier. The difficulty is pulling off the device while keeping the solder in its fluid state. A plastic tool would be idea, but would melt. Plastic is ideal to pry it off since it won't damage the board. Since this will not work, a small metal flat blade screw driver is used carefully. Best method is two, one from each end and equal pressure. This means using the hot air soldering gun with a jig to hold it. With all this the IC's can be removed and saved from the PCB with minimal damage to both.

<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183554096_HDR.jpg" width="33%" height="33%">
<img src="https://media.githubusercontent.com/media/sparkletron/righteous_tentacle_colecovision/master/pics/tear_down/IMG_20221107_183602060_HDR.jpg" width="33%" height="33%">

[Go Back to Main Page](Home)
