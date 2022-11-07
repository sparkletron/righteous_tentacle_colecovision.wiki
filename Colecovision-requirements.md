<div>

## LSI Original Replacement Design

</div>
<div>

[[_TOC_]]

### <span dir="">Requirements </span>

1. <span dir="">Obtain hardware </span>_- Phase 1_
2. <span dir="">Test hardware </span>- _Phase 2_
   1. Test Consoles
      1. Check for I/O issues
      2. Check for Sound issues
      3. Check for Video issues
      4. Check for misc issues.
      5. Repair as needed.
   2. Test Obsolete components
      1. <span dir="">All hardware will be tested using an microcontroller to adapter board. </span>
      2. <span dir="">C libraries under the MIT license will be written to interface from the microcontroller to the chip under test. </span>
      3. <span dir="">Main application will call the C library and test all chip functions. </span>
      4. <span dir="">Software/Visual checks that it passes. </span>
      5. All sources posted to github under MIT license
3. <span dir="">Reverse engineer original console </span>- _Phase 3_
   1. Remove all components from PCB
   2. <span dir="">Create documentation of all steps</span>.
   3. <span dir="">Create schematics from PCB (reverse engineer) </span>
   4. <span dir="">Verify with </span>other sources
4. <span dir="">Build LSI console </span>- _Phase 4_
   1. Create PCB based on original.
   2. <span dir="">PCB </span>will fit in the original case.
   3. Create <span dir="">3D printed enclosure</span> without trays.
   4. Use a modern SMPS and design it as a external block with the same connector.
      1. Design decision: buy premade or 3D print and create. Needs research.
   5. <span dir="">100% compatible with the original Colecovision and its accessories. </span>
   6. <span dir="">Must meet or exceed original design in reliability.</span>

### Requirements Status

1. (_Phase 1)_ Hardware has been obtained, one system for testing against, and another to take apart down to every last component. All hardware tested to be fully operational before starting project.
2. (_Phase 2)_ Test Hardware has been completed.
   1. PICerino board designed and daughter boards for TI Sound chip, and TI video chip created.
   2. C libraries for the TI Sound chip, and a library for the TI video chip created.
   3. Test applications created and all modes tested.
   4. All Chips pass test applications run. Essentially a visual and auditory comparison since the outputs can't be sampled easily.
   5. Software posted under MIT license, all source code, PCB files, and development board available.
3. _(Phase 3) The process is on going._
   1. All components have been removed from the PCB.

All other Requirements have not been started.

[Go Back to Main Page](Reverse-Engineering-The-Colecovision)

</div>