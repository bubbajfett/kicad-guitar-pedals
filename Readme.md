# Current guitar pedal projects 

Current count of pedals in this repo is something like 40.    Not doing too many more, though I have a FV-1 and a Daisy seed one I'm working on longer term, as well as clearing out the box of shame.  I have been stymied on a number of recent pedal builds testing out of box due to the rig I was using having some kind of bad wires, causing huge amounts of hum.    I reworked the testing rig and have now verified about 6 or 7 more in last week.

Anyway, the requirements here are KICAD 7 or later.     Each subdir has a gerbers directory, which has the final set of gerbers used.    

The latest change is to add a PDF in the root of each pedal directory, which has the readme, the schematic as an image, and the front and back layout of the PCB (F.Cu+F.Silkscreen, B.Cu+F.Silkscreen). Also a BOM of the parts is included.    This was all done scripted using kicad-cli  in a VM (Fedora 44, Kicad 10 !!!) as the Kicad 7 versions of this did not work very well.   I will add pics of the real tested boards as an addendum to these.    This change was a result of some feedback I recieved about the lack of clarity of what is in this repo.

These pedals have been a learning exercise for me in KiCad. Any guitar pedal PCB published here has been built and tested. In some cases, more than two versions of boards have been created.   The worst case was 5 versions.

The main idea for doing my own PCB is to allow me to change the footprints and merge and/or hack pedal schematics to come up with new ideas.
The other reason is I am redoing my pedalboard to convert from side-jacks/veroboard layout to  top-jacks/pcbs.   I have gotten to dislike veroboard layouts.

I am an amateur in this.   Also this has been a huge learning exercise.    I've tried to be consistent with some design decisions.

*   back of board mounted POTs.   Tried using both 16mm and 9mm pots (RK97?)
*   common format pinheader so to be able to use 4pin dupont connector or JST connector when building.   The topjacks pcb broke this "common format (9v, Out, In, Gnd --- from left to right)",
in that it was initially intended that the PCB be oriented closest to the the 125B shell bottom, but that made assembly more difficult.   I ordered panels of it from JLPCB, and so I;m just wiring them
backwards.
*   power on the top jack connector, with diode protection there.
*   led on the stomp switch
*   125B form factor.    Top jacks in a 1590B is really hard unless the power connector is modified or moved somewhere else.


One thing I have learned is that the text size on some of these boards is below
the JLPCB minimum recommended size; the text looks fine in osh-park boards.

Several of the build docs have pictures of the final builds.    Tonemachine is the latest...

Putting these pedal layouts out there for any interested party.   Do what you want with them. 

Here are the current repo contents.   These have all been tested outside the box,
and multiple have been successfully boxed.  12  have been boxed and are 
now on the pedalboard. 


| PEDAL | BUILD DOC | Verified|
| ----  | -------   | ------- |
| Delay/deep_blue_delay | [deep-blue-delay](./Delay/deep_blue_delay/deep_blue_delay.pdf) | Y |
| Util/stomp-chargepump |  [stomp-chargepump](./Util/stomp-chargepump/stomp-chargepump.pdf) | Y |
| Util/stomp-3pdt | [stomp-3pdt](./Util/stomp-3pdt/stomp-3pdt.pdf) | Y | 
| Util/top-jacks | [top-jacks](./Util/top-jacks/top-jacks.pdf) | Y |
| Distortion/900fuzz | [900fuzz](./Distortion/900fuzz/900fuzz.pdf) | Y |
| Distortion/acapulcogold | [acapulcogold](./Distortion/acapulcogold/acapulcogold.pdf) | Y |
| Distortion/bigmuff | [bigmuff](./Distortion/bigmuff/bigmuff.pdf) | Y | 
| Distortion/bigmuff-ramshead  | [bigmuff-ramshead](./Distortion/bigmuff-ramshead/bigmuff-ramshead.pdf) | Y |
| Distortion/bigmuff-triangle | [bigmuff-triangle](./Distortion/bigmuff-triangle/bigmuff-triangle.pdf) | N |
| Distortion/blackdarling | --- | Y |
| Distortion/brutalistjr | [brutalist jr](./Distortion/brutalistjr/brutalistjr.pdf) | Y |
| Distortion/bmp2 | [BMP2](./Distortion/bmp2/bmp2.pdf) | Y |
| Distortion/ejfuzzface | [ejfuzzface](./Distortion/ejfuzzface/ejfuzzface.pdf) | Y |
| Distortion/fortinfuzz | [fortinfuzz](./Distortion/fortinfuzz/fortinfuzz.pdf) | Y |
| Distortion/fuzzface | [fuzzface](./Distortion/fuzzface/fuzzface.pdf) | Y |
| Distortion/fy2 | [Shin-ey fy2](./Distortion/fy2/fy2.pdf) | Y  |
| Distortion/lizardq | [lizardq](./Distortion/lizardq/lizardq.pdf) | Y | 
| Distortion/percolator | [percolator](./Distortion/percolator/percolator.pdf) | Y |
| Distortion/tonemachine | [tonemachine](./Distortion/tonemachine/tonemachine.pdf) | Y |
| Distortion/redllama | [redllama](./Distortion/redllama/redllama.pdf) | Y |
| Distortion/whitefuzz | [whitefuzz](./Distortion/whitefuzz/whitefuzz.pdf) | Y |
| Compressor/bearhug | [bearhug](./Compressor/bearhug/bearhug.pdf) | Y | 
| Compressor/engineers_thumb | [engineers_thumb](./Compressor/engineers_thumb/engineers_thumb.pdf) | Y |
| Compressor/dynacomp | ---  | Maybe? |
| Compressor/dynacomp-lm13700  | --- | N |
| Chorus/littleangel | [littleangel](./Chorus/littleangel/littleangel.pdf) | Y |
| Envelope/mutron | [mutron-v](./Envelope/mutron/mutron.pdf) | Y |
| Overdrive/badmonkey | [badmonkey](./Overdrive/badmonkey/badmonkey.pdf) | Y |
| Overdrive/bsiab |  [bsiab](./Overdrive/bsiab/bsiab.pdf) | Y |
| Overdrive/beod |  [beod](./Overdrive/beod/beod.pdf) | Y |
| Overdrive/drboogie | [drboogie](./Overdrive/drboogie/drboogie.pdf) | Y |
| Overdrive/ecstacy | [ecstacy](./Overdrive/ecstacy/ecstacy.pdf) | Y | 
| Overdrive/fatdrive | [fatdrive](./Overdrive/fatdrive/fatdrive.pdf)| Y |
| Overdrive/KoT | [KoT](./Overdrive/KoT/KoT.pdf) | Y | 
| Overdrive/ocd | [ocd](./Overdrive/ocd/ocd.pdf) | Y |
| Overdrive/paisley | [paisley](./Overdrive/paisley/paisley.pdf) | Y |
| Overdrive/revv-g4 | [revv-g4](./Overdrive/revv-g4/revv-g4.pdf) | Y |
| Overdrive/SFTii | [sftii](./Overdrive/SFTii/SFTii.pdf) | Y | 
| Overdrive/timmy  | [timmy](./Overdrive/timmy/timmy.pdf) | Y |
| Overdrive/triple_wreck | [triple_wreck](./Overdrive/triple_wreck/triple_wreck.pdf) | Y | 
| Overdrive/tweed57 | [tweed57](./Overdrive/tweed57/tweed57.pdf)|Y|
| Overdrive/umble | [umble](./Overdrive/umble/umble.pdf) | Y |
| Equalizer/eq | [eq](./Equalizer/eq/eq.pdf) | Y | 


PCB builds in progress are

*   Barbershop (redo)
*   plexidrive
*   Klon

*   phase45
*   g2
*   bluesdriver
*   katzenkonig
*   sabbracadabra
*   tubescreamer

And 4 are stuck in the box of shame 
*   zombiechorus (9 months non-working...)
*   causalty4 phaser  (ugggh ... so close)
*   box of metal      
*   kraken




All the above subprojects have a gerbers/ subdir with the last gerber file I generated. Using OshPark for pcb generation.    They were done with Kicad 7.
Most were done with manual placement of the elements on the PCB, and then using freerouting to autoroute the traces.

License is the general Creative Commons.     Have fun!


All registered trademarks are owned by their respective owners.

