# Welcome to the per|former wiki
### firmaware version: **0.1.48**
### original documentation [**0.1.42**](https://westlicht.github.io/performer/manual/)

This wiki aims to summary all this custom firmware changes and improvements in front of the original 0.1.42 version.

### [full updated documentation](https://mebitek.github.io/performer/manual)

* ## Selection improvements
In note editor select some steps, use `page`+[next|prev]` to move in the sequence
When INIT a sequence only seleted steps will be reset. When nothing is selected, all the sequence will be initialized
You can apply random generator to just selected steps

* ## Undo Function
Click `page+s7` to unndo you last sequence modification

* ## Curve playback
Now when the sequence is playing backwards (backwards, ping pong, pendolum etc) also the curve step are played in reverse mode

* ## Bypass Scale
A new layer has been introduced: Bypass scale. If active  per step you can select any note of 12 chromatic scale also if you select a specific scale.

* ## Retrigger
The Retrigger layer allows each gate signal to be retriggered multiple times, up to 8, within the duration of the step, allowing for faster gates and ratcheting effects. Retriggered notes are only output within the current Length of the step. This allows to output a burst of notes only at the beginning of the step. Retriggering can also be randomized using the Retrigger Probability layer.

* ## Metropolis-like sequencing
it implements a new gate layout mode with  steps repeats and few different gate modes like the feature of the Intellijel Metrpolis sequencer.
This feature works only in Free track mode, so make sure your track Play Mode is set to "Free" under Track page.
Under Gate layout you can find 2 new layers:
* REPEAT: which repeats current step x1 to x8 times
* REPEAT MODE: which is like a switch on metropolis that determines how to send gates
  * EACH -- sends a gate for each step
  * FIRST -- sends first gate and waits for N - 1 pulses
  * LAST -- wait for N - 1 pulses and send last gate
  * MIDDLE -- wait for N-1/2 pulses, send gate and wait again for N-1/2 pulses
  * ODD -- sends gate for each odd step (1, 3, 5)
  * EVEN -- sends gate for each even step (2,4,6)
  * TRIPLET -- sends gate for each third step, (1, 4, 7) creating triplet feel.
  * RANDOM -- choose between all modes every time the gate is triggered

you can quick access to repeat and repeat mode with this shortucts:
      * *Shift + RETRIG* enables REPEAT layer
      * *Shift + LENGTH* enables gate mode layer

* ## Gate negative offset
this feature enables negative offsets for triggers/gates.
General concept is to calculate next step on current tick to put negatively offsetted trigger closer to current tick in the queue.

* ## Probability 
When editing the note layer each probability parameter step (gate, retrig, lenght, note) has been set to 6.3% doubling the probability range

* ## Curves
some shapes has been added to the curve layer:
* ramp Up Half,
* ramp Down Half
* double Ramp Up Half,
* double Ramp Down Half
* expUpHalf
* expDownHalf
* doubleExpUpHalf
* doubleExpDownHalf
* logUpHalf
* logDownHalf
* doubleLogUpHalf
* doubleLogDownHalf
* smoothUpHalf
* smoothDownHalf
* doubleSmoothUpHalf
* doubleSmoothDownHalf
* Reverse triangle
* Reverse bell
* ExpUp2x
* ExpUp3x
* ExpUp4x 
* ## Toggle gate quick access
When editing the Note layer you can toggle a gate from each page other that gate just double clicking on of the step buttons available.

* ## CV out sustain on stop
When the Performer is stopped, a NOTE track's CV output remains on the last CV value. If there's a sustain on the last note of a sequence and the final note is anything other than 0V, that last note will mantained with the last value upon STOP. This behaviour has been aligned to the Curve layer.

* ## Random seed	
On init context menu action a random seed will be picked. In this way each time you initilize the random generator a new seed valus will be picked resulting in a faster random generator process.

* ## Shape Improvements
Open a curve track
Select multiple steps (*SHIFT + S[1-16]*)
Hold *SHIFT* and turn the *encoder* to select a shape
The shape will be spread across the selected steps.

Not holding *SHIFT* will result in the original behaviour - all selected steps are set to the same shape.
While holding *SHIFT* with multiple steps selected, pressing the encoder will reverse the shape across the selected steps.

* ## MIDI improvements
This change improves MIDI integration of the performer.

### Program Change Messages
The performer can now send and receive program change messages.

Note:

Program change messages must be enabled in the project settings
Program change messages are only sent when changing all patterns to the same pattern (changing patterns individually will not trigger program change messages)
Program change messages are currently always sent on channel 0
Program change messages are sent slightly before the end of the sequence in sync mode (this allows the receiving hardware some time to acknowledge the program change request)

* ## Noise Reduction

The OLED screen that the performer uses is inherently noisy. It generates noise on the power bus, and also on its outputs, meaning any other module that is connected to the performer will pick up this noise (particularly VCOs & filters).

It's not very noticeable, unless you amplify, compress or overdrive the output, but it's definitely there.

The issue with some further information on the original original repository is https://github.com/westlicht/performer/issues/304.

The problem is not entirely solvable by software (since it's a hardware issue), but basically the amount of noise is directly related to the pixels that are lit up on the OLED screen.

This change provides some settings to reduce the noise as much as possible (I think I achieved around 20dB reduction).
| Setting | Description |
|---------|-------------|
|Brightness|Reduces the overall brightness of the display. Lower brightness will reduce noise.|
|Screensaver|Turns the screen off after the specified time, or "off" to disable. When the screen is off, the noise is completely gone. This is useful in a studio setting, when you'd like to record something completely noise-free.|
|Wake mode|Determines when the screen should "wake up" from the screensaver. "always" will wake the screen on any key press. "required" allows the screen to stay off when performing tasks that don't really require the screen, e.g. modifying a sequence (since the LEDs describe the current sequence). This is also a pseudo "screen-less" mode for the sequencer, which can be nice :)|
|Dim sequence|The sequence page is particularly noisy if a lot of steps are enabled from the steps currently displayed on-screen. With dim sequence on, the squares are slightly darker than normal, which reduces noise on the sequence page substantially.|

One change that is not added as a setting is changing the footer UI elements (the text relating the the F keys) so that the active function is bold instead of highlighted. This reduces noise drastically.

* ## Track names
In the track page now you can set the name of each track. When you init a project the tracks are named "Track n" by default.

* ## Quick tie notes
In the Note layer, gate page you can now easily create tied notes. select a step range by setting the first step and then the final step (*shift + s[1-16]*). Then click *page+16* to tie notes. It will set gate length to max (100%) except last selected step (50%) and set all created gate notes as first note selected.

* ## Pattern launch
Access user settings *page+T8* -> setting: a new option has been added: Pattern change
you can choose between:
     * immediate: it is the default behaviour.
     * synced: it switches immediate and synced. it means that by default the pattern will be changed as synced and if you want to run it as immediate you need to press the sync modifier and the pattern you want to switch

* ## Pattern Follow
you can cycle with page+s16 between pattern follow modes: off, display, launchpad, display + launchpad

* ## Pattern chain shortcut
To create a pattern chain from the _pattern_ page, simply hold `S[1-16]` for the first pattern and press `S[1-16]` for the second pattern.

* ## Scale changes
now to select a scale you need to press the encoder. in this way you can switch between scale without affecting the current sequence. When you switch a scale the sequence notes will be calculated based on the previous scale: if in the previous scale a note is present in the new scale it will be preserved. if it is not present the nearest note will be picked.

* ##  Solo perform	
In perform mode pressing *shift+T[1-8]* toggle the solo mode. Once the track is in solo mode pressing again *Shift+T[1-8]* will toggle the solo mode resulting in a all track unmute. 
In launchpad holding button *8* and pressing *A-H* will result in a toggle solo operation as described above.

* ## Perform Tempo
In perform mode turning the encoder results in tempo change. clicking the encoder the tempo set in the project page will be restored.

* ## Steps Layout rearrangment
In steps layout turning the encoder will cycle through available layers of the selected tab. 
Slide has been moved to note tab
Steps repeats and steps mode have been moved to retrigger tab

* ## Song
in User settings there is an option to sync the song play when you start the mastar clock. works also in slave mode.
Access user settings *page+T8* -> settings: a new option has been added: Sync song

* ## Launchpad Follow Mode
pressing button *6* access to follow mode for each track. Now the launchpad will follow the current position of the sequence spread up to 64 steps.

* ## Launchpad follow pattern when in song mode
now the launchpad will visualize the current palying pattern if the performer is in song mode.

* ## Launchpad slide		
When accessing the gate slide page the launchpad will show in yellow the active gate in the sequence and in green the current active slide.

* ## Launchpad color theme	
Access user settings *page+T8* -> settings: a new option has been added: LP Style
you can choose between:
      * classic: current step: red, selected step: green, available step: yellow
      * blue: current step: white, selected step: pink, available step: blue

* ## Launchpad circuit style note editor
Access user settings *page+T8* -> settings: a new option has been added: LP note style
you can choose between:
      * classic: default performer note editor
      * circuit: novation cirtcuit based note editor
the circuit note editor has three section:
     * rows 1-2: rapresents the gate layout
     * rows 4-5: a virtual keyboard
     * row 7: octave switch

now supporst scale visualization.

you can enter gates just clicking on steps on rows 1-2. the already present note will be preserved
if you press a keyboard note (rows 4-5) and click on rows 1-2 a gate will be added and the pressed key will be set
you can choose the octave in the row 7 and the keyboard will be shifted by it as the notes you will enter. 