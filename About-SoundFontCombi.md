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
* Program Instrument selection in the soundfont (MIDI program change events)
* Balance
* P Pitch Bend
* M Modulation
* E Expression Pedal (sustain)
* O1, O2 ... O6 Selection of output port(s)
* I1, I2 Selection of input port(s)
* Channel volume potentiometer

![sfc diagram](https://github.com/domichel/sfc/blob/main/Addons/sfc2.png)

In standard use, one or two keyboards, split or not, can be used with a single MIDI synthesizer output.

In advanced use, you can use several synths in outputs (qsynth in multiple instances, for example)
and redirect at will to all entry and exit ports.

Once the configuration is fixed, the various connections are automatic,
Don't forget to save and relaunch sfc every time you change the configuration.

The bank system allows loading one configuration from 44 possible per bank with a single click.

A small notes area, for example, provides details about the current configuration.
This can compensate for the fact that instrument names are not displayed by the program.

## About soundfonts:

Of course, you can use GM soundfonts downloadable from the internet and available as is.

You can also advantageously create your own soundfont from different sources with swami or polyphone
and limit themselves to only interesting and possibly higher quality instruments.

The soundfont may very well contain only a few instruments provided that the structure of the General Midi standard is respected (especially numbering).

## How it works?

### !! SoundFontCombi does not produce any sound !!

SoundFontCombi only connects ALSA sequencer clients, these connections are stored in your configuration file (~/.sfc).

Each time you start SoundFontCombi, hi try to connect to your devices. That's the reason why you need to start your "virtual" devices before to start SoundFontCombi. At this point, you can play a "note" in your input devices (Midi Keyboard, vkeybd ..) and SoundFontCombi send this note to what Output devices you want, and you can change the sound program, volume, pan, reverb ....for each channel of each output device. Then you can ear up to eight different sounds each time you play a "note", and you can store that in a easy way.

You don't need six output devices, to do that, the virtual wave-table devices like Timidity, Fluidsynth, or not virtual like SBlive, Audigy ... can reproduce different sounds for each midi channel, and with only one of this devices you can design you own sounds. This devices use SoundFont files (*.sf2) to generate the sound, and that's the reason for the name of this program (SoundFontCombi).

But in fact what does SoundFontCombi is convert your "poor" keyboard in a professional master keyboard. 