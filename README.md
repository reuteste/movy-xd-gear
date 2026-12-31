# Gear files for Movy XD

Mappings for the EXT tracks of [Movy XD](https://github.com/reuteste/schwung-movy-xd) 0.45.0 or newer: 98 files
for 88 synths, effects and mixers. Each file puts the controls of one device on the knobs of the Ableton Move, as
MIDI CC, NRPN or SysEx.

**Only the Korg minilogue xd was tested on the real device so far.** If you have one of the others, please
[say how it went](https://github.com/reuteste/movy-xd-gear/issues).

## Use one

Copy the file from [gear](gear) to `UserLibrary/Movy-XD/Gear` on the Move (over the computer:
<http://move.local:7700/files>). It shows up in the list of devices when you set a track's TYPE to EXT.

A device in several files (` 1`, ` 2`, …) was too large for one; use one track for each. The Roland JV-1080 family has
four: the patch in ` 1` and ` 2`, its modulation in ` Mod`, Performance mode in ` Perf`.

## What to expect

Most files were converted from Ctrlr panels, with `scripts/ctrlr-to-gear.mjs` in the Movy XD repository. Every
position of every control was compared with what the panel would send. For some panels (Korg N1, Roland
MC-505 JX-305, V-Combo and others) controls were first renamed, repaired or put on other pages by hand.

Three files are written by hand, because their panels were of no use:

- **Hughes & Kettner GrandMeister**, from the manual of the GrandMeister 36. The ranges for Channel and Power
  Soak are those of the GrandMeister Deluxe 40.
- **Roland FA-06**, from Roland's MIDI Implementation. The panel has wrong addresses for all partials but the
  first.
- **Novation Bass Station II**, from the table on [midi.guide](https://midi.guide) by zykure (CC BY-SA 4.0),
  not from Novation. The scale of Coarse and Fine is not known, so they are marked "(raw)".

Three of the converted ones were compared with another source: the DSI Mopho with its maker's manual, the Goom with
the table on [its maker's page](http://www.quinapalus.com/goom.html), the Yamaha reface CS with midi.guide.
`REPORT.txt` says for each panel what was left out and why, and lists the devices that have no file.

The **Korg minilogue xd** is the file that comes with Movy XD, written by hand from Korg's MIDI implementation. You do
not have to copy it. If you do, your copy is used in place of the one in Movy XD, also after an update.

Known limit: some controls of the Akai SG01v (all), Kiwi-3P, MFB Tanzbaer 2 and Korg minilogue always send on MIDI
channel 1. Set the synth and the track to channel 1.

A file is plain text. How to change one or write your own is in
[Movy XD's guide to gear files](https://github.com/reuteste/schwung-movy-xd/blob/main/docs/gear-files.md).

## Tested on hardware

The column in the table below says when somebody tried the file on the real device, and what was checked. "no" means
that nobody has. The Korg minilogue in the table is not the minilogue xd, it is another synth with a file of its own.

## Whose work this is

All but the four written by hand come from panels made by the people named in the table, for
[Ctrlr](https://ctrlr.org), as collected in [CtrlrPanels](https://github.com/unityconstruct/CtrlrPanels). Thank you!
The files here hold numbers and names only: which message a knob sends. There is no panel, picture or script in them.

- **GPL 3.** The panels for the Korg 05R/W and MS2000, the Novation X-Station, the Roland JD-990, Jupiter-Xm, V-Combo
  VR-700 and VR-09, and the Yamaha AN200 and REV500 are under the GNU General Public License, version 3 (some: or
  later), as the panel or its author's archive says. The files made from them are under the same license: [LICENSES/GPL-3.0.txt](LICENSES/GPL-3.0.txt). They were converted
  into another format in December 2026; `REPORT.txt` says what was left out or changed.
- **MIT.** The Korg minilogue xd file is part of Movy XD: [LICENSES/Movy-XD-MIT.txt](LICENSES/Movy-XD-MIT.txt).
- **CC BY-SA 4.0.** The Novation Bass Station II file is made from the table by zykure on
  [midi.guide](https://midi.guide), and is under
  [the same license](https://creativecommons.org/licenses/by-sa/4.0/). Names were shortened and put on pages.
- **No license stated.** The other panels do not say what may be done with them, and their authors keep their rights.
  So this repository has no license as a whole.

**Are you the author of one of these panels?** If you want a file changed, credited in another way or taken out,
[open an issue](https://github.com/reuteste/movy-xd-gear/issues) and it will be done.

The names of devices and makers are used to say what a file is for. None of the makers has anything to do with this.

## The files

| Device | Controls | Tested on hardware | From |
| --- | --- | --- | --- |
| Access Virus TI | 385 | no | Ctrlr panel "Access Virus TI" by Hugo Gil |
| Akai Miniak | 198 | no | Ctrlr panel "Ctrlr Panel" by nanasi |
| Akai SG01v | 17 | no | Ctrlr panel "Akai SG01v" by Mutenfuzz |
| Behringer Modulizer | 11 | no | Ctrlr panel "Behringer Modulizer 1200DSP" by Pascal Collberg |
| Buzzzy | 26 | no | Ctrlr panel "Buzzzy!" by Bruno d'Arcangeli |
| Der OTO | 27 | no | Ctrlr panel "Der OTO" by cube48 |
| DSI Mopho | 169 | no | Ctrlr panel "DSI - Mopho" by Roman Kubiak, checked against the manual |
| Emu Proteus 2 | 121 | no | Ctrlr panel "Emu - Proteus 2" by Pascal Collberg |
| Ensoniq ESQ-1 | 125 | no | Ctrlr panel "Ensoniq ESQ1" by JaseFOS |
| Ensoniq SQ-80 | 125 | no | Ctrlr panel "SQ80 editor" by Anders Eriksson, May, 2015 |
| Futuresonus Parva | 74 | no | Ctrlr panel "Futuresonus Parva" by cube48 |
| GEM Real Expander | 7 | no | Ctrlr panel "GEM Real Expander v1.1" by Sjoerd Bijleveld |
| Goom | 24 | no | Ctrlr panel "Goom V1" by Pim van het Hof, checked against the maker's table |
| Hughes & Kettner GrandMeister | 25 | no | Hughes & Kettner GrandMeister 36 manual, by hand |
| John Bowen Solaris | 6 | no | Ctrlr panel "John Bowen Solaris" by Daniel Sammut |
| Jomox Airbase99 | 72 | no | Ctrlr panel "Jomox Airbase99" by Michael Walter |
| Jomox M.Brane 11 | 18 | no | Ctrlr panel "JoMoX M.Brane 11" by Roman Kubiak |
| Jomox XBase09 | 20 | no | Ctrlr panel "XBase09" by ToBSn |
| Kawai K3m | 36 | no | Ctrlr panel "Kawai K3m" by Thrax |
| Kawai XD-5 | 92 | no | Ctrlr panel "XD-5" by ethet |
| Kiwi-3P | 100 | no | Ctrlr panel "Kiwi-3P Editor" by lfo2vco |
| Korg 05R-W | 199 | no | Ctrlr panel "05RW" by Mauro De Carolis |
| Korg DW-8000 | 50 | no | Ctrlr panel "Korg DW-8000" by Llamatron |
| Korg minilogue | 28 | no | Ctrlr panel "Korg minilogue" by covux |
| Korg minilogue xd | 64 | 2026-12-31, all controls read back from the synth | Korg's MIDI implementation 1.01, by hand, from Movy XD |
| Korg MS2000 | 151 | no | Ctrlr panel "ReMS2000" by inteyes |
| Korg N1 | 157 | no | Ctrlr panel "KORG N1" by João Marco |
| Korg Prophecy | 504 | no | Ctrlr panel "Ctrlr - Korg Prophecy v0.1" by Superfort |
| MeeBlip geode | 17 | no | Ctrlr panel "Meeblip-Geode" by Michael Walter |
| MeeBlip triode | 18 | no | Ctrlr panel "Triode Panel" by BdA65 |
| MFB Synth Lite II | 21 | no | Ctrlr panel "MFB - Synth Lite II" by Roman Kubiak |
| MFB Tanzbaer 2 | 115 | no | Ctrlr panel "MFB Tanzbaer 2" by Sebastian Cordoves |
| MIDIbox FM | 126 | no | Ctrlr panel "MIDIbox FM V1" by TK |
| Moog Minitaur | 49 | no | Ctrlr panel "Moog Minitaur" by Stoner |
| Moog Phatty | 49 | no | Ctrlr panel "Mouge - Big Skinny" by Roman Kubiak |
| Moog Voyager | 51 | no | Ctrlr panel "Mouge Voyeur" by Roman Kubiak |
| MS6 | 63 | no | Ctrlr panel "MS6 Editor" by ArtOfNois |
| Novation Bass Station II | 92 | no | midi.guide, Novation Bass Station II by zykure (CC BY-SA 4.0), by hand |
| Novation Circuit | 299 | no | Ctrlr panel "Novation Circuit" by Bruno d'Arcangeli |
| Novation Supernova | 252 | no | Ctrlr panel "Supernova" by Rob Buse |
| Novation Supernova II 1 | 332 | no | Ctrlr panel "Supernova 2" by bloodykot |
| Novation Supernova II 2 | 260 | no | Ctrlr panel "Supernova 2" by bloodykot |
| Novation X-Station | 163 | no | Ctrlr panel "Novation X-Station" by inteyes |
| Oberheim Matrix-1000 | 96 | no | Ctrlr panel "Oberheim - Matrix 1000" by Roman Kubiak |
| Oberheim OB-6 | 93 | no | Ctrlr panel "Oberheim 6" |
| Peavey Spectrum | 263 | no | Ctrlr panel "Spectrum Synth Editor" by lfo2vco |
| PedalPro | 88 | no | Ctrlr panel "Vintage Revolution - PedalPro" by Marc Jacobi, Jacob Korn |
| Quasimidi Polymorph 1 | 515 | no | Ctrlr panel "Polymorph" by bloodykot |
| Quasimidi Polymorph 2 | 41 | no | Ctrlr panel "Polymorph" by bloodykot |
| Roland D-50 | 311 | no | Ctrlr panel "D50 editor" by Anders Eriksson |
| Roland FA-06 | 178 | no | Roland FA-06/08 MIDI Implementation, by hand |
| Roland GP-8 | 26 | no | Ctrlr panel "GP-8 Patch Editor" by Olivier Sessink |
| Roland JD-990 | 143 | no | Ctrlr panel "JD-990 Super Editor" by Dnaldoog |
| Roland JP-08 | 47 | no | Ctrlr panel "JP-08 Editor" by Ash |
| Roland Juno-106 | 18 | no | Ctrlr panel "Roland - Juno106" by Roman Kubiak |
| Roland Jupiter-Xm | 242 | no | Ctrlr panel "Jupiter-Xm Mixer" |
| Roland JV-1080 family 1 | 416 | no | Ctrlr panel "Jay-V" by Pat Pardy & Zoltan Balogh |
| Roland JV-1080 family 2 | 59 | no | Ctrlr panel "Jay-V" by Pat Pardy & Zoltan Balogh |
| Roland JV-1080 family Mod | 96 | no | Ctrlr panel "JV PatchEd. - Roland JV/XP Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-1080 family Perf | 95 | no | Ctrlr panel "JV-XP Editor" by Hugo Gil |
| Roland JV-880 1 | 417 | no | Ctrlr panel "JV PatchEd. - Roland JV-880 Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-880 2 | 61 | no | Ctrlr panel "JV PatchEd. - Roland JV-880 Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-90 1 | 421 | no | Ctrlr panel "JV PatchEd. - Roland JV-90 Patch Editor - V1.77" by Leandro Cleto |
| Roland JV-90 2 | 61 | no | Ctrlr panel "JV PatchEd. - Roland JV-90 Patch Editor - V1.77" by Leandro Cleto |
| Roland JX-3P | 32 | no | Ctrlr panel "JOX'3P" |
| Roland JX-8P | 62 | no | Ctrlr panel "JX-8Programmer" by Dear-mr-Mean |
| Roland MC-505 JX-305 1 | 417 | no | Ctrlr panel "GooveboxED" by Hugo Gil |
| Roland MC-505 JX-305 2 | 222 | no | Ctrlr panel "GooveboxED" by Hugo Gil |
| Roland MKS-50 | 34 | no | Ctrlr panel "Roland MKS50" by Andreas Lindholm |
| Roland MKS-7 | 21 | no | Ctrlr panel "Roland MKS7" by Truman Kong |
| Roland MKS-80 | 62 | no | Ctrlr panel "Roland MKS80 mk1" by JaseFOS |
| Roland SE-02 | 59 | no | Ctrlr panel "Roland SE-02" by Marian Koniszko |
| Roland V-Combo VR-700 | 116 | no | Ctrlr panel "V-Combo700-EDITOR" by Franky |
| Roland VM-3100 | 264 | no | Ctrlr panel "VM-3100 mixer" |
| Roland VR-09 | 115 | no | Ctrlr panel "VR09-Combo" by Mauro De Carolis |
| Sawbench | 17 | no | Ctrlr panel "SAWBENCH" by cube48 |
| Sequential Prophet-6 | 94 | no | Ctrlr panel "Prophet 6" |
| Sequential Six-Trak | 37 | no | Ctrlr panel "Six-Trak Editor" by Muve |
| SLIM XTC | 30 | no | Ctrlr panel "SLIM'XTC" by Carl Licroy |
| Soulsby Atmegatron | 19 | no | Ctrlr panel "mini Atmegatron Midi control panel" by J. Boller |
| Soulsby Odytron | 19 | no | Ctrlr panel "mini Odytron" by J. Boller |
| Studio Electronics Omega 8 | 40 | no | Ctrlr panel "Ctrlr Panel" |
| TC Electronic M350 | 10 | no | Ctrlr panel "M350" |
| XFM2 | 360 | no | Ctrlr panel "XFM2 R3" |
| Yamaha AN200 | 172 | no | Ctrlr panel "Yamaha AN200" by inteyes |
| Yamaha DX11 | 111 | no | Ctrlr panel "Yamaha DX11 Editor" by Graham Smith |
| Yamaha DX7 | 170 | no | Ctrlr panel "Yamaha DX7" by Sjoerd Bijleveld, Torsten Tittmann, Pascal Collberg |
| Yamaha FS1R | 237 | no | Ctrlr panel "FS1R panel" by ludolov |
| Yamaha reface CS | 32 | no | Ctrlr panel "reface CS" by Martin Tarenskeen, checked against midi.guide |
| Yamaha REV500 | 13 | no | Ctrlr panel "Yamaha REV500" by yamaha-rev500.sourceforge.io |
| Yamaha SY77 1 | 510 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha SY77 2 | 515 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha SY77 3 | 204 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha TG33 | 114 | no | Ctrlr panel "Yamaha TG33" by Paul Scheidt |
| Yamaha THR10 | 9 | no | Ctrlr panel "Yamaha THR10" by Joseph KLitzke |
| Yamaha THR10C | 9 | no | Ctrlr panel "Yamaha THR10C" by Joseph KLitzke |
| Yamaha TX7 | 170 | no | Ctrlr panel "Yamaha TX7" by Sjoerd Bijleveld, Torsten Tittmann, Pascal Collberg |
| Yamaha TX81Z | 97 | no | Ctrlr panel "Yamaha - TX81Z - Lime" by Roman Kubiak |
