<div>

## LSI Original Replacement Design

</div>
<div>

Each Phase and requirement is tied to an issue. Click on the issue number to see its status.

[[_TOC_]]

### <span dir="">Requirements </span>

- Phase 1 - <span dir="">Obtain hardware </span>#18
  1. Get 2 consoles, close in revision, for project. 1 for control, the other to reverse.
  2. Obtain IC's that are no longer manufactured
     1. VDP
     2. Sound chip
- Phase 2 - <span dir="">Test Console hardware </span>#19
  1. Check for I/O issues
  2. Check for Sound issues
  3. Check for Video issues
  4. Check for misc issues.
  5. Repair as needed. #1
- Phase 3 - Test Used Parts #20
  1. <span dir="">All hardware will be tested using an microcontroller to adapter board. </span>
  2. <span dir="">C libraries under the MIT license will be written to interface from the microcontroller to the chip under test. </span>
  3. <span dir="">Main application will call the C library and test all chip functions. </span>
  4. <span dir="">Software/Visual checks that it passes. </span>
  5. All sources posted to github under MIT license
- Phase 4 - Tear Down Console
  1. Remove PCB from enclosure. #2
  2. Document HowTo Take apart console. #16
  3. Remove all components from PCB. #3 #4 #5 #6
  4. Create Bill of Materials #9
  5. Test all components #21
- Phase 5 - <span dir="">Reverse engineer original console</span>
  1. Trace each PCB connection to its end points. #8
     - Capture in KiCad for reverse engineered schematic
  2. <span dir="">Create documentation of all steps</span>. #23
  3. Create high resolution scan of PCB. #7
  4. <span dir="">Create usable schematics </span>from KiCad by cleaning up and organizing reverse engineer schematic. #22
  5. <span dir="">Verify with </span>other sources from online. #24
- Phase 6 - <span dir="">Build LSI console</span>
  1. Create PCB based on original, that fit original case. #25 
  2. Populate PCB with components. #40
  3. Use a modern SMPS and design it as a external block with the same connector. #27
     - Design decision: buy premade or 3D print and create. Needs research.
  4. <span dir="">100% compatible with the original Colecovision and its accessories. </span> #28
  5. <span dir="">Must meet or exceed original design in reliability.</span> #28
  6. Create 3D printed enclosure without trays. #26
- Phase 7 - Testing
  1. Test fit PCB to 3D printer case #29
  2. Test fit PCB to original case #30
  3. Test PCB functionality vs control PCB #31
  4. Test Power supply for load. #32
  5. Test complete system for functionality #33
  6. Check system fitment vs original. #34
- Phase 8 - Document
  1. Create User Manual #36
  2. Check and document digital logic. #35
  3. Check and document Analog signal paths #37
  4. Create Build Manual #15
  5. Create Wiki to contain all manuals #38
  6. Clean up progress wiki. #39

[Go Back to Main Page](Home)

</div>
