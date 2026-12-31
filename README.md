# Gear files for Movy XD

Mappings for the EXT tracks of [Movy XD](https://github.com/reuteste/schwung-movy-xd) 0.45.0 or newer: 393 files
for 374 synths, drum machines, samplers and effects. Each file puts the controls of one device on the knobs of the
Ableton Move, as MIDI CC, NRPN or SysEx.

**Only the Korg minilogue xd was tested on the real device so far.** If you have one of the others, please
[say how it went](https://github.com/reuteste/movy-xd-gear/issues).

## Use one

**On the Move**, with the next version of Movy XD after 0.45.2: set a track's `TYPE` to `EXT` and click `MORE DEVICES`, the
maker and the device. Movy XD loads the file from here. The Move has to be on Wi-Fi for that.

**By hand**, for older versions: copy the file from [gear](gear) to `UserLibrary/Movy-XD/Gear` on the Move (over the
computer: <http://move.local:7700/files>). It shows up in the list of devices when you set a track's `TYPE` to `EXT`.

A device in several files (` 1`, ` 2`, …) was too large for one; use one track for each. The Roland JV-1080 family has
four: the patch in ` 1` and ` 2`, its modulation in ` Mod`, Performance mode in ` Perf`.

## What to expect

The files come from two places. The last column of the table says which:

- **midi.guide.** 285 devices are converted from the tables of [midi.guide](https://midi.guide), an open collection of
  CC and NRPN numbers. There is no SysEx in them, so on some synths they reach just a part of the sound. A few files
  have only one or two controls, because their table has no more.
- **Ctrlr panels.** The others, mostly older synths, are converted from panels for the editor Ctrlr. Many use SysEx and
  reach nearly everything.

The panels were converted with `scripts/ctrlr-to-gear.mjs` in the Movy XD repository. Every position of every control
was compared with what the panel would send. For some panels (Korg N1, Roland MC-505 JX-305, V-Combo and others)
controls were first renamed, repaired or put on other pages by hand.

Four files are written by hand, because their panels or tables were of no use:

- **Hughes & Kettner GrandMeister**, from the manual of the GrandMeister 36. The ranges for Channel and Power
  Soak are those of the GrandMeister Deluxe 40.
- **Roland FA-06**, from Roland's MIDI Implementation. The panel has wrong addresses for all partials but the
  first.
- **Novation Bass Station II**, from the table on [midi.guide](https://midi.guide) by zykure (CC BY-SA 4.0),
  not from Novation. The scale of Coarse and Fine is not known, so they are marked "(raw)".
- **Sequential Prophet Rev2**, from the parameter table of its manual.

Three of the converted ones were compared with another source: the DSI Mopho with its maker's manual, the Goom with
the table on [its maker's page](http://www.quinapalus.com/goom.html), the Yamaha reface CS with midi.guide.
`REPORT.txt` says for each panel what was left out and why, and lists the devices that have no file.

The **Korg minilogue xd** is the file that comes with Movy XD, written by hand from Korg's MIDI implementation. You do
not have to copy it. If you do, your copy is used in place of the one in Movy XD, also after an update.

**From midi.guide, good to know:**

- What every control sends was compared with its table, position by position. Whether the table is right was not
  checked.
- The tables do not say how a synth wants its NRPN values. For 13 devices this is a guess, marked "guess" in
  `REPORT.txt`. If only the NRPN controls of a synth do nothing, that is why: please say so.
- Controls that store, delete or replace something in the synth are left out, so that no knob or LFO can do it.
- Bank, data entry and "all notes off" are left out too, they are no sound.

Known limit: some controls of the Akai SG01v (all), Kiwi-3P, MFB Tanzbaer 2 and Korg minilogue always send on MIDI
channel 1. Set the synth and the track to channel 1. The Jomox Alpha Base, Roland SP-404MKII, TE OP-XY, Torso S4 and
Yamaha SEQTRAK have parts with a fixed channel of their own, see `REPORT.txt`.

`index.json` is the list that Movy XD shows. A file that is not in it does not appear there.

A file is plain text. How to change one or write your own is in
[Movy XD's guide to gear files](https://github.com/reuteste/schwung-movy-xd/blob/main/docs/gear-files.md).

## Tested on hardware

The column in the table below says when somebody tried the file on the real device, and what was checked. "no" means
that nobody has. The Korg minilogue in the table is not the minilogue xd, it is another synth with a file of its own.

## Whose work this is

The tables are the work of the contributors of [midi.guide](https://midi.guide), collected by Pencil Research in
[pencilresearch/midi](https://github.com/pencilresearch/midi). The panels were made by the people named in the table,
for [Ctrlr](https://ctrlr.org), and are collected in
[CtrlrPanels](https://github.com/unityconstruct/CtrlrPanels). Thank you all!
The files here hold numbers and names only: which message a knob sends. There is no panel, picture or script in them.

- **GPL 3.** The panels for the Korg 05R/W and MS2000, the Novation X-Station, the Roland JD-990, Jupiter-Xm, V-Combo
  VR-700 and VR-09, and the Yamaha AN200 and REV500 are under the GNU General Public License, version 3 (some: or
  later), as the panel or its author's archive says. The files made from them are under the same license:
  [LICENSES/GPL-3.0.txt](LICENSES/GPL-3.0.txt). They were converted into another format in December 2026; `REPORT.txt`
  says what was left out or changed.
- **MIT.** The Korg minilogue xd file is part of Movy XD: [LICENSES/Movy-XD-MIT.txt](LICENSES/Movy-XD-MIT.txt).
- **CC BY-SA 4.0.** The files with just "midi.guide" in the last column, and the Novation Bass Station II by zykure, are
  made from the tables of midi.guide (state of 2026-12-18) and are under
  [the same license](https://creativecommons.org/licenses/by-sa/4.0/). Changes: converted into another format,
  names shortened and put on pages, some controls left out, some ranges corrected. `REPORT.txt` has the details.
- **No license stated.** The other panels do not say what may be done with them, and their authors keep their rights.
  So this repository has no license as a whole.

**Are you the author of one of these panels?** If you want a file changed, credited in another way or taken out,
[open an issue](https://github.com/reuteste/movy-xd-gear/issues) and it will be done.

The names of devices and makers are used to say what a file is for. None of the makers has anything to do with this.

## The files

| Device | Controls | Tested on hardware | From |
| --- | --- | --- | --- |
| 1010music bento | 315 | no | midi.guide |
| 1010music nanobox tangerine | 72 | no | midi.guide |
| Abildgard Droid-3 | 31 | no | midi.guide |
| Access Virus A | 91 | no | midi.guide |
| Access Virus TI | 385 | no | Ctrlr panel "Access Virus TI" by Hugo Gil |
| Akai Miniak | 198 | no | Ctrlr panel "Ctrlr Panel" by nanasi |
| Akai SG01v | 17 | no | Ctrlr panel "Akai SG01v" by Mutenfuzz |
| Antonus 2600 Original Size | 17 | no | midi.guide |
| Arturia MatrixBrute | 78 | no | midi.guide |
| Arturia MicroFreak | 21 | no | midi.guide |
| Arturia MiniFreak | 41 | no | midi.guide |
| Arturia MiniFreak 49 | 43 | no | midi.guide |
| Arturia PolyBrute | 68 | no | midi.guide |
| Arturia PolyBrute 12 | 74 | no | midi.guide |
| ASM Hydrasynth | 114 | no | midi.guide |
| ASM Leviasynth | 107 | no | midi.guide |
| Audiothingies Micromonsta | 76 | no | midi.guide |
| Audiothingies Micromonsta 2 | 62 | no | midi.guide |
| Bastl Kastle 2 Alchemist | 20 | no | midi.guide |
| Bastl Kastle 2 Wave Bard | 18 | no | midi.guide |
| Beetlecrab Tempera | 104 | no | midi.guide |
| Beetlecrab Vector | 54 | no | midi.guide |
| Behringer DeepMind 12 | 101 | no | midi.guide |
| Behringer JT-4000M MICRO | 31 | no | midi.guide |
| Behringer LM DRUM | 17 | no | midi.guide |
| Behringer Modulizer | 11 | no | Ctrlr panel "Behringer Modulizer 1200DSP" by Pascal Collberg |
| Behringer Neutron | 2 | no | midi.guide |
| Behringer Pro 800 | 65 | no | midi.guide |
| Behringer Pro VS Mini | 35 | no | midi.guide |
| Behringer TD-3-MO | 2 | no | midi.guide |
| Black Deckard's Dream | 78 | no | midi.guide |
| Black Deckard's Dream MK2 | 78 | no | midi.guide |
| Body Synths Metal Fetishist | 2 | no | midi.guide |
| Bradshaw Drumkid | 16 | no | midi.guide |
| Buzzzy | 26 | no | Ctrlr panel "Buzzzy!" by Bruno d'Arcangeli |
| Critter Guitari Organelle M | 7 | no | midi.guide |
| Critter Guitari Organelle S2 | 7 | no | midi.guide |
| Cwejman S1 MK2 | 18 | no | midi.guide |
| Der OTO | 27 | no | Ctrlr panel "Der OTO" by cube48 |
| Dreadbox Abyss | 3 | no | midi.guide |
| Dreadbox Artemis | 83 | no | midi.guide |
| Dreadbox Erebus | 1 | no | midi.guide |
| Dreadbox Hades | 1 | no | midi.guide |
| Dreadbox Murmux V2 | 1 | no | midi.guide |
| Dreadbox Murmux V3 Adept Edition | 51 | no | midi.guide |
| Dreadbox Nymphes | 82 | no | midi.guide |
| Dreadbox Nyx | 1 | no | midi.guide |
| Dreadbox Telepathy | 49 | no | midi.guide |
| Dreadbox Typhon | 97 | no | midi.guide |
| DSI Evolver | 50 | no | midi.guide |
| DSI Mopho | 169 | no | Ctrlr panel "DSI - Mopho" by Roman Kubiak, checked against the manual |
| DSI Mopho x4 | 43 | no | midi.guide |
| DSI Pro 3 | 105 | no | midi.guide |
| DSI Prophet '08 | 40 | no | midi.guide |
| DSI Prophet 12 | 105 | no | midi.guide |
| DSI Prophet X | 86 | no | midi.guide |
| DSI Tetra | 44 | no | midi.guide |
| E-mu MP-7 Command Station | 22 | no | midi.guide |
| Elektron Analog Four | 32 | no | midi.guide |
| Elektron Analog Four MKII | 230 | no | midi.guide |
| Elektron Analog Rytm MKII | 327 | no | midi.guide |
| Elektron Digitakt | 56 | no | midi.guide |
| Elektron Digitakt II | 276 | no | midi.guide |
| Elektron Digitone | 124 | no | midi.guide |
| Elektron Digitone II | 340 | no | midi.guide |
| Elektron MachineDrum | 416 | no | midi.guide |
| Elektron Model Cycles | 30 | no | midi.guide |
| Elektron Model Samples | 29 | no | midi.guide |
| Elektron MonoMachine | 60 | no | midi.guide |
| Elektron Octatrack | 212 | no | midi.guide |
| Elektron Syntakt | 409 | no | midi.guide |
| Elektron Tonverk 1 | 431 | no | midi.guide |
| Elektron Tonverk 2 | 434 | no | midi.guide |
| Elektron Tonverk 3 | 31 | no | midi.guide |
| Emu Proteus 2 | 121 | no | Ctrlr panel "Emu - Proteus 2" by Pascal Collberg |
| Enjoy The GodFather | 66 | no | midi.guide |
| Ensoniq ASR-X Pro | 16 | no | midi.guide |
| Ensoniq ESQ-1 | 125 | no | Ctrlr panel "Ensoniq ESQ1" by JaseFOS |
| Ensoniq SQ-80 | 125 | no | Ctrlr panel "SQ80 editor" by Anders Eriksson, May, 2015 |
| Eowave Quadrantid Swarm | 7 | no | midi.guide |
| Erica Synths LXR-02 | 121 | no | midi.guide |
| Erica Synths PERKONS HD-01 | 44 | no | midi.guide |
| Expressive E Osmose | 20 | no | midi.guide |
| Fred's Lab Manatee | 87 | no | midi.guide |
| Fred's Lab Tooro | 79 | no | midi.guide |
| Futuresonus Parva | 74 | no | Ctrlr panel "Futuresonus Parva" by cube48 |
| GEM Real Expander | 7 | no | Ctrlr panel "GEM Real Expander v1.1" by Sjoerd Bijleveld |
| GEM rp-x | 20 | no | midi.guide |
| Goom | 24 | no | Ctrlr panel "Goom V1" by Pim van het Hof, checked against the maker's table |
| Gotharman Spazedrum Black | 67 | no | midi.guide |
| Groove Synthesis 3rd Wave 24K | 101 | no | midi.guide |
| Groove Synthesis 3rd Wave 24M | 94 | no | midi.guide |
| Groove Synthesis 3rd Wave 8M | 47 | no | midi.guide |
| GRP Vintage Genesi | 7 | no | midi.guide |
| GS Music Bree6 | 46 | no | midi.guide |
| GS Music e7 | 88 | no | midi.guide |
| Haken Slim Continuum | 30 | no | midi.guide |
| Hughes & Kettner GrandMeister | 25 | no | Hughes & Kettner GrandMeister 36 manual, by hand |
| IK UNO Drum | 69 | no | midi.guide |
| IK UNO Synth | 67 | no | midi.guide |
| IK UNO Synth PRO X | 104 | no | midi.guide |
| John Bowen Solaris | 6 | no | Ctrlr panel "John Bowen Solaris" by Daniel Sammut |
| Jomox Airbase99 | 72 | no | Ctrlr panel "Jomox Airbase99" by Michael Walter |
| Jomox Alpha Base | 159 | no | midi.guide |
| Jomox M.Brane 11 | 18 | no | Ctrlr panel "JoMoX M.Brane 11" by Roman Kubiak |
| Jomox XBase09 | 20 | no | Ctrlr panel "XBase09" by ToBSn |
| Kawai K3m | 36 | no | Ctrlr panel "Kawai K3m" by Thrax |
| Kawai K5000 | 33 | no | midi.guide |
| Kawai XD-5 | 92 | no | Ctrlr panel "XD-5" by ethet |
| Kiwi-3P | 100 | no | Ctrlr panel "Kiwi-3P Editor" by lfo2vco |
| Knobula Pianophonic | 12 | no | midi.guide |
| Kodamo EssenceFM | 25 | no | midi.guide |
| Kodamo MASK1EX | 75 | no | midi.guide |
| Korg 05R-W | 199 | no | Ctrlr panel "05RW" by Mauro De Carolis |
| Korg ARP 2600 M | 3 | no | midi.guide |
| Korg drumlogue | 66 | no | midi.guide |
| Korg drumlogue Multi | 179 | no | midi.guide |
| Korg DW-8000 | 50 | no | Ctrlr panel "Korg DW-8000" by Llamatron |
| Korg electribe 2 | 18 | no | midi.guide |
| Korg Electribe ER-1 | 17 | no | midi.guide |
| Korg Electribe ES-1 | 98 | no | midi.guide |
| Korg EMX-1 Drums | 135 | no | midi.guide |
| Korg EMX-1 Synth | 45 | no | midi.guide |
| Korg M3 | 71 | no | midi.guide |
| Korg microKORG | 47 | no | midi.guide |
| Korg microKORG2 | 73 | no | midi.guide |
| Korg minilogue | 28 | no | Ctrlr panel "Korg minilogue" by covux |
| Korg minilogue xd | 64 | 2026-12-31, all controls read back from the synth | Korg's MIDI implementation 1.01, by hand, from Movy XD |
| Korg monologue | 22 | no | midi.guide |
| Korg MS2000 | 151 | no | Ctrlr panel "ReMS2000" by inteyes |
| Korg multi-poly | 9 | no | midi.guide |
| Korg N1 | 157 | no | Ctrlr panel "KORG N1" by João Marco |
| Korg NTS-1 | 29 | no | midi.guide |
| Korg opsix | 39 | no | midi.guide |
| Korg phase8 | 22 | no | midi.guide |
| Korg prologue | 52 | no | midi.guide |
| Korg Prophecy | 504 | no | Ctrlr panel "Ctrlr - Korg Prophecy v0.1" by Superfort |
| Korg R3 | 126 | no | midi.guide |
| Korg RADIAS | 172 | no | midi.guide |
| Korg TRITON | 49 | no | midi.guide |
| Korg volca bass | 12 | no | midi.guide |
| Korg volca beats | 20 | no | midi.guide |
| Korg volca drum | 31 | no | midi.guide |
| Korg volca fm | 11 | no | midi.guide |
| Korg volca keys | 16 | no | midi.guide |
| Korg volca kick | 10 | no | midi.guide |
| Korg volca nubass | 11 | no | midi.guide |
| Korg volca sample | 11 | no | midi.guide |
| Korg Wavestate | 9 | no | midi.guide |
| Korg Wavestate SE | 50 | no | midi.guide |
| Kurzweil K2000 V3 | 99 | no | midi.guide |
| Kurzweil K2661 | 25 | no | midi.guide |
| L.L. RozzBox One V2 | 78 | no | midi.guide |
| M-VAVE FM1 Community | 25 | no | midi.guide |
| Make Noise 0-Coast | 11 | no | midi.guide |
| Manikin Memotron m2d | 6 | no | midi.guide |
| Manikin Memotron m2k | 6 | no | midi.guide |
| MeeBlip geode | 17 | no | Ctrlr panel "Meeblip-Geode" by Michael Walter |
| MeeBlip triode | 18 | no | Ctrlr panel "Triode Panel" by BdA65 |
| Melbourne Delia | 61 | no | midi.guide |
| Melbourne Nina | 35 | no | midi.guide |
| MFB Synth II | 34 | no | midi.guide |
| MFB Synth Lite II | 21 | no | Ctrlr panel "MFB - Synth Lite II" by Roman Kubiak |
| MFB Tanzbaer 1 | 63 | no | midi.guide |
| MFB Tanzbaer 2 | 115 | no | Ctrlr panel "MFB Tanzbaer 2" by Sebastian Cordoves |
| MFB Tanzbaer Lite | 25 | no | midi.guide |
| MFB Tanzmaus | 33 | no | midi.guide |
| MIDIbox FM | 126 | no | Ctrlr panel "MIDIbox FM V1" by TK |
| Modal ARGON8M | 104 | no | midi.guide |
| Modal CARBON8 | 107 | no | midi.guide |
| Modal COBALT5S | 95 | no | midi.guide |
| Modal COBALT8 | 104 | no | midi.guide |
| Modal Craft | 49 | no | midi.guide |
| Modal CRAFTsynth 2.0 | 69 | no | midi.guide |
| Modal Skulpt | 97 | no | midi.guide |
| Modbap Trinity | 16 | no | midi.guide |
| Modor NF-1 | 104 | no | midi.guide |
| Moog Grandmother | 22 | no | midi.guide |
| Moog Matriarch | 34 | no | midi.guide |
| Moog Messenger | 56 | no | midi.guide |
| Moog Minimoog Model D | 1 | no | midi.guide |
| Moog Minitaur | 49 | no | Ctrlr panel "Moog Minitaur" by Stoner |
| Moog Mother-32 | 7 | no | midi.guide |
| Moog Muse | 102 | no | midi.guide |
| Moog One | 353 | no | midi.guide |
| Moog Phatty | 49 | no | Ctrlr panel "Mouge - Big Skinny" by Roman Kubiak |
| Moog Sirin | 37 | no | midi.guide |
| Moog Sub Phatty | 70 | no | midi.guide |
| Moog Subharmonicon | 11 | no | midi.guide |
| Moog Subsequent 25 | 73 | no | midi.guide |
| Moog Subsequent 37 | 120 | no | midi.guide |
| Moog Voyager | 51 | no | Ctrlr panel "Mouge Voyeur" by Roman Kubiak |
| Morphor ECHON 6 | 91 | no | midi.guide |
| MS6 | 63 | no | Ctrlr panel "MS6 Editor" by ArtOfNois |
| Mutable Ambika | 60 | no | midi.guide |
| Mutable Shruthi | 39 | no | midi.guide |
| Nonlinear C15 | 8 | no | midi.guide |
| Norand Mono | 29 | no | midi.guide |
| Nord Drum 2 | 35 | no | midi.guide |
| Nord Drum 3P | 34 | no | midi.guide |
| Nord Lead | 41 | no | midi.guide |
| Nord Lead 2X | 42 | no | midi.guide |
| Nord Lead 4 | 90 | no | midi.guide |
| Nord Lead A1 | 57 | no | midi.guide |
| Nord Piano 5 | 65 | no | midi.guide |
| Nord Stage 3 | 108 | no | midi.guide |
| Nord Stage 4 | 144 | no | midi.guide |
| Nord Wave 2 | 83 | no | midi.guide |
| Novation Bass Station II | 92 | no | midi.guide, Novation Bass Station II by zykure (CC BY-SA 4.0), by hand |
| Novation Bass Station Rack | 16 | no | midi.guide |
| Novation Circuit | 299 | no | Ctrlr panel "Novation Circuit" by Bruno d'Arcangeli |
| Novation Circuit Mono Station | 75 | no | midi.guide |
| Novation Circuit Rhythm | 58 | no | midi.guide |
| Novation MiniNova 1 | 351 | no | midi.guide |
| Novation MiniNova 2 | 65 | no | midi.guide |
| Novation Nova | 110 | no | midi.guide |
| Novation Summit and Peak | 219 | no | midi.guide |
| Novation Supernova | 252 | no | Ctrlr panel "Supernova" by Rob Buse |
| Novation Supernova II 1 | 332 | no | Ctrlr panel "Supernova 2" by bloodykot |
| Novation Supernova II 2 | 260 | no | Ctrlr panel "Supernova 2" by bloodykot |
| Novation X-Station | 163 | no | Ctrlr panel "Novation X-Station" by inteyes |
| Oberheim Matrix-1000 | 96 | no | Ctrlr panel "Oberheim - Matrix 1000" by Roman Kubiak |
| Oberheim OB-6 | 93 | no | Ctrlr panel "Oberheim 6" |
| Oberheim OB-X8 | 103 | no | midi.guide |
| Oberheim TEO-5 | 109 | no | midi.guide |
| OXI Coral | 27 | no | midi.guide |
| Peavey Spectrum | 263 | no | Ctrlr panel "Spectrum Synth Editor" by lfo2vco |
| PedalPro | 88 | no | Ctrlr panel "Vintage Revolution - PedalPro" by Marc Jacobi, Jacob Korn |
| Pioneer DJ Toraiz AS-1 | 252 | no | midi.guide |
| Pioneer DJ Toraiz SP-16 | 35 | no | midi.guide |
| Plinky | 65 | no | midi.guide |
| Plinky 12 | 85 | no | midi.guide |
| Polyend Synth | 101 | no | midi.guide |
| Polyend Tracker | 32 | no | midi.guide |
| Polyend Tracker Mini | 90 | no | midi.guide |
| PreenFM2 | 217 | no | midi.guide |
| PWM Mantis | 88 | no | midi.guide |
| Quasimidi Polymorph 1 | 515 | no | Ctrlr panel "Polymorph" by bloodykot |
| Quasimidi Polymorph 2 | 41 | no | Ctrlr panel "Polymorph" by bloodykot |
| Red Sound eleVAta | 51 | no | midi.guide |
| Roland D-05 | 4 | no | midi.guide |
| Roland D-50 | 311 | no | Ctrlr panel "D50 editor" by Anders Eriksson |
| Roland FA-06 | 178 | no | Roland FA-06/08 MIDI Implementation, by hand |
| Roland GAIA SH-01 | 6 | no | midi.guide |
| Roland GP-8 | 26 | no | Ctrlr panel "GP-8 Patch Editor" by Olivier Sessink |
| Roland JD-08 | 81 | no | midi.guide |
| Roland JD-990 | 143 | no | Ctrlr panel "JD-990 Super Editor" by Dnaldoog |
| Roland JD-XA | 79 | no | midi.guide |
| Roland JD-Xi | 266 | no | midi.guide |
| Roland JP-08 | 47 | no | Ctrlr panel "JP-08 Editor" by Ash |
| Roland JU-06 | 34 | no | midi.guide |
| Roland JU-06A | 39 | no | midi.guide |
| Roland Juno-106 | 18 | no | Ctrlr panel "Roland - Juno106" by Roman Kubiak |
| Roland Jupiter-6 Tauntek Upgrade | 63 | no | midi.guide |
| Roland Jupiter-Xm | 242 | no | Ctrlr panel "Jupiter-Xm Mixer" |
| Roland JV-1010 | 24 | no | midi.guide |
| Roland JV-1080 family 1 | 416 | no | Ctrlr panel "Jay-V" by Pat Pardy & Zoltan Balogh |
| Roland JV-1080 family 2 | 59 | no | Ctrlr panel "Jay-V" by Pat Pardy & Zoltan Balogh |
| Roland JV-1080 family Mod | 96 | no | Ctrlr panel "JV PatchEd. - Roland JV/XP Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-1080 family Perf | 95 | no | Ctrlr panel "JV-XP Editor" by Hugo Gil |
| Roland JV-880 1 | 417 | no | Ctrlr panel "JV PatchEd. - Roland JV-880 Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-880 2 | 61 | no | Ctrlr panel "JV PatchEd. - Roland JV-880 Patch Editor - V1.83" by Leandro Cleto |
| Roland JV-90 1 | 421 | no | Ctrlr panel "JV PatchEd. - Roland JV-90 Patch Editor - V1.77" by Leandro Cleto |
| Roland JV-90 2 | 61 | no | Ctrlr panel "JV PatchEd. - Roland JV-90 Patch Editor - V1.77" by Leandro Cleto |
| Roland JX-03 | 42 | no | midi.guide |
| Roland JX-08 | 49 | no | midi.guide |
| Roland JX-3P | 32 | no | Ctrlr panel "JOX'3P" |
| Roland JX-8P | 62 | no | Ctrlr panel "JX-8Programmer" by Dear-mr-Mean |
| Roland MC-101 | 24 | no | midi.guide |
| Roland MC-2oh2 | 43 | no | midi.guide |
| Roland MC-505 JX-305 1 | 417 | no | Ctrlr panel "GooveboxED" by Hugo Gil |
| Roland MC-505 JX-305 2 | 222 | no | Ctrlr panel "GooveboxED" by Hugo Gil |
| Roland MC-707 | 25 | no | midi.guide |
| Roland MC-808 | 43 | no | midi.guide |
| Roland MC-909 | 53 | no | midi.guide |
| Roland MKS-50 | 34 | no | Ctrlr panel "Roland MKS50" by Andreas Lindholm |
| Roland MKS-7 | 21 | no | Ctrlr panel "Roland MKS7" by Truman Kong |
| Roland MKS-80 | 62 | no | Ctrlr panel "Roland MKS80 mk1" by JaseFOS |
| Roland P-6 | 40 | no | midi.guide |
| Roland S-1 | 54 | no | midi.guide |
| Roland SE-02 | 59 | no | Ctrlr panel "Roland SE-02" by Marian Koniszko |
| Roland SH-01A | 42 | no | midi.guide |
| Roland SH-4d | 31 | no | midi.guide |
| Roland Sound Canvas SD-50 | 28 | no | midi.guide |
| Roland SP-404MKII | 49 | no | midi.guide |
| Roland SPD-20 PRO | 8 | no | midi.guide |
| Roland SPD-SX PRO | 103 | no | midi.guide |
| Roland System-1 | 55 | no | midi.guide |
| Roland System-8 | 77 | no | midi.guide |
| Roland TB-03 | 10 | no | midi.guide |
| Roland TB-3 | 13 | no | midi.guide |
| Roland TR-06 | 43 | no | midi.guide |
| Roland TR-08 | 38 | no | midi.guide |
| Roland TR-09 | 39 | no | midi.guide |
| Roland TR-1000 | 66 | no | midi.guide |
| Roland TR-6S | 34 | no | midi.guide |
| Roland TR-8 | 50 | no | midi.guide |
| Roland TR-8S | 55 | no | midi.guide |
| Roland V-Combo VR-700 | 116 | no | Ctrlr panel "V-Combo700-EDITOR" by Franky |
| Roland VERSELAB MV-1 | 25 | no | midi.guide |
| Roland VM-3100 | 264 | no | Ctrlr panel "VM-3100 mixer" |
| Roland VP-03 | 31 | no | midi.guide |
| Roland VR-09 | 115 | no | Ctrlr panel "VR09-Combo" by Mauro De Carolis |
| Roland XV-5050 | 33 | no | midi.guide |
| Sawbench | 17 | no | Ctrlr panel "SAWBENCH" by cube48 |
| Schmidt Synthesizer | 320 | no | midi.guide |
| Sequential Fourm | 89 | no | midi.guide |
| Sequential Prophet Rev2 | 115 | no | The Prophet Rev2 manual's parameter table, by hand |
| Sequential Prophet VS | 102 | no | midi.guide |
| Sequential Prophet-5 and 10 | 59 | no | midi.guide |
| Sequential Prophet-6 | 94 | no | Ctrlr panel "Prophet 6" |
| Sequential Six-Trak | 37 | no | Ctrlr panel "Six-Trak Editor" by Muve |
| Sequential Take 5 | 86 | no | midi.guide |
| SIEL DK 80 | 47 | no | midi.guide |
| SLIM XTC | 30 | no | Ctrlr panel "SLIM'XTC" by Carl Licroy |
| Sonicware CyDrums Project | 33 | no | midi.guide |
| Sonicware CyDrums Track | 88 | no | midi.guide |
| Sonicware deconstruct MINIMAL | 49 | no | midi.guide |
| Sonicware ELZ_1 play | 144 | no | midi.guide |
| Sonicware LIVEN 8bit warps | 37 | no | midi.guide |
| Sonicware LIVEN Ambient 0 | 44 | no | midi.guide |
| Sonicware LIVEN BASS&BEAT Bass | 21 | no | midi.guide |
| Sonicware LIVEN BASS&BEAT Drums | 22 | no | midi.guide |
| Sonicware LIVEN BASS&BEAT Pattern | 8 | no | midi.guide |
| Sonicware LIVEN Evoke | 60 | no | midi.guide |
| Sonicware LIVEN Lofi-12 | 42 | no | midi.guide |
| Sonicware LIVEN Lofi-6 | 42 | no | midi.guide |
| Sonicware LIVEN MEGA SYNTHESIS | 25 | no | midi.guide |
| Sonicware LIVEN XFM | 43 | no | midi.guide |
| Sonicware Lofi-12 XT Project | 31 | no | midi.guide |
| Sonicware Lofi-12 XT Track | 73 | no | midi.guide |
| Sonicware SmplTrek | 33 | no | midi.guide |
| Soulsby Atmegatron | 19 | no | Ctrlr panel "mini Atmegatron Midi control panel" by J. Boller |
| Soulsby Odytron | 19 | no | Ctrlr panel "mini Odytron" by J. Boller |
| Squarp Rample | 67 | no | midi.guide |
| Studio Electronics ATC-1 | 34 | no | midi.guide |
| Studio Electronics Omega 8 | 40 | no | Ctrlr panel "Ctrlr Panel" |
| Studio Electronics SE-1X | 50 | no | midi.guide |
| Studiologic Sledge | 66 | no | midi.guide |
| Suonobuono Polyvera | 115 | no | midi.guide |
| Supercritical Redshift 6 | 116 | no | midi.guide |
| Superlative SB01 Space Bee | 2 | no | midi.guide |
| Syntecno TeeBee Mark 1 | 6 | no | midi.guide |
| Synthstrom Deluge | 91 | no | midi.guide |
| Tasty Chips GR-1 | 36 | no | midi.guide |
| Tasty Chips GR-Mega | 180 | no | midi.guide |
| TC Electronic M350 | 10 | no | Ctrlr panel "M350" |
| TE EP-133 K.O. II | 4 | no | midi.guide |
| TE EP-40 Riddim | 4 | no | midi.guide |
| TE OP-1 | 4 | no | midi.guide |
| TE OP-1 field | 58 | no | midi.guide |
| TE OP-XY | 61 | no | midi.guide |
| TE OP-Z | 47 | no | midi.guide |
| Telepathic Orchid | 1 | no | midi.guide |
| Torso S4 | 128 | no | midi.guide |
| Tubbutec Juno-66 | 25 | no | midi.guide |
| Twisted Electrons MEGAfm | 41 | no | midi.guide |
| Twisted Electrons TherapSID | 58 | no | midi.guide |
| Twisted Electrons TWISTfm | 80 | no | midi.guide |
| UDO Audio Super 6 | 74 | no | midi.guide |
| UDO Audio Super Gemini | 91 | no | midi.guide |
| VONGON replay | 32 | no | midi.guide |
| Waldorf Blofeld | 111 | no | midi.guide |
| Waldorf Iridium | 115 | no | midi.guide |
| Waldorf M | 46 | no | midi.guide |
| Waldorf Micro Q | 110 | no | midi.guide |
| Waldorf Protein | 4 | no | midi.guide |
| Waldorf Pulse 1 | 62 | no | midi.guide |
| Waldorf Pulse 2 | 90 | no | midi.guide |
| Waldorf Rocket | 23 | no | midi.guide |
| Waldorf Streichfett | 19 | no | midi.guide |
| XFM2 | 360 | no | Ctrlr panel "XFM2 R3" |
| Yamaha AN1x | 74 | no | midi.guide |
| Yamaha AN200 | 172 | no | Ctrlr panel "Yamaha AN200" by inteyes |
| Yamaha DX11 | 111 | no | Ctrlr panel "Yamaha DX11 Editor" by Graham Smith |
| Yamaha DX7 | 170 | no | Ctrlr panel "Yamaha DX7" by Sjoerd Bijleveld, Torsten Tittmann, Pascal Collberg |
| Yamaha FS1R | 237 | no | Ctrlr panel "FS1R panel" by ludolov |
| Yamaha NSX-1 | 23 | no | midi.guide |
| Yamaha reface CP | 12 | no | midi.guide |
| Yamaha reface CS | 32 | no | Ctrlr panel "reface CS" by Martin Tarenskeen, checked against midi.guide |
| Yamaha reface DX | 25 | no | midi.guide |
| Yamaha reface YC | 18 | no | midi.guide |
| Yamaha REV500 | 13 | no | Ctrlr panel "Yamaha REV500" by yamaha-rev500.sourceforge.io |
| Yamaha RM1x | 28 | no | midi.guide |
| Yamaha SEQTRAK | 40 | no | midi.guide |
| Yamaha SY77 1 | 510 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha SY77 2 | 515 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha SY77 3 | 204 | no | Ctrlr panel "Yamaha TG77" by Anders Eriksson, March 2016 |
| Yamaha TG33 | 114 | no | Ctrlr panel "Yamaha TG33" by Paul Scheidt |
| Yamaha THR10 | 9 | no | Ctrlr panel "Yamaha THR10" by Joseph KLitzke |
| Yamaha THR10C | 9 | no | Ctrlr panel "Yamaha THR10C" by Joseph KLitzke |
| Yamaha TX7 | 170 | no | Ctrlr panel "Yamaha TX7" by Sjoerd Bijleveld, Torsten Tittmann, Pascal Collberg |
| Yamaha TX81Z | 97 | no | Ctrlr panel "Yamaha - TX81Z - Lime" by Roman Kubiak |
