# SoundFontCombi

This is a translation of [A propos de soundfontcombi](https://linuxmao.org/tiki-view_forum_thread.php?comments_parentId=60095&threadId=121462&thread_sort_mode=commentDate_asc#threadId=121462), with images and text from [https://web.archive.org/web/20110501034100/http://personal.telefonica.terra.es/web/soudfontcombi/soundfontcombi.html](https://web.archive.org/web/20110501034100/http://personal.telefonica.terra.es/web/soudfontcombi/soundfontcombi.html).

This little software is called a midi router by its author.

It is more of an 8-way midi signal mixer -- signals from one to 6 General Midi soundfonts supplied by as many midi synthesizers
software or hardware (sound card or hardware arranger) and featuring 2 MIDI input ports managing multisplit on all 8 channels.

![SoundFontCombi in action](https://github.com/domichel/sfc/blob/main/Addons/sfc1.png)

## He provides:

* 2 MIDI input ports generally for two keyboards.
* 6 MIDI output ports connected to one or six midi synths.
* 8 configurable channels as follows:
* On / Off
* MIDI channels 1 to 16
* Octave + or - 4
* Transposition + or - 7
* Velocity -50 to +50
* First key 0 to 108 start of a split zone
* Last touch 0 to 108 end of the zone
* Reverb 0 to 127 combined with synth reverb adjustment
* Chorus 0 to 127 same
* Portamento (On/Off) Behavior
* Port. Time 0 to 127
* MSB Bank 0 to 128
* LSB Bank 0 to 128
* Program Instrument selection in the soundfont
* Balance
* P Pitch Bend
* M Modulation
* E Expression Pedal (sustain)
* O1, O2 ... O6 Selection of output port(s)
* I1, I2 Selection of input port(s)
* Channel volume potentiometer

![sfc diagram](https://github.com/domichel/sfc/blob/main/Addons/sfc2.png)