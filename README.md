<p align="center"><img src="images/dial.png" alt="Razurection dial with red LED ring" width="78"></p>
<h1 align="center">R3 RAZURECTION</h1>
<p align="center"><strong>Made for KORG lovers.</strong><br><em>Built for the people who never stopped playing it.</em></p>

![Boutique front panel showing DustWire, four assignable knobs and the green connection light](images/original.png)

<p align="center"><strong>InstaCONNECT. &nbsp; InstaPatch. &nbsp; InstaSMILE.</strong></p>
<p align="center">0.7.13 beta &nbsp; · &nbsp; Apple silicon &nbsp; · &nbsp; macOS 14+ &nbsp; · &nbsp; Standalone</p>

<h2 align="center">
<a href="https://github.com/DLSLi/R3Razurection/releases/download/v0.7.13/R3Razurection-0.7.13-macOS-arm64.zip">
⬇️ DOWNLOAD R3 RAZURECTION FOR MAC
</a>
  <h2 align="center">
  <a href="https://github.com/DLSLi/R3Razurection/blob/main/Player-Guide.md">⬇️ DOWNLOAD R3 RAZURECTION PLAYER GUIDE</a>
</h2>

<p align="center">
<strong>FREE BETA • v0.7.13 • Apple Silicon • macOS 14+</strong><br>
🎁 A Christmas gift from SNÖ SOUND<br><br>
<a href="https://github.com/DLSLi/R3Razurection/releases/tag/v0.7.13">Release Notes &amp; Checksums</a>
</p>

Turn the big dial, pick a program and put your four favorite controls under your fingers. R3 Razurection is a native Mac editor and librarian for the KORG R3 synthesizer and vocoder. The R3 plays the sound. Your Mac shows you what’s happening inside the patch.

**Get the Mac app** — Open **Releases → v0.7.13 → Assets** on this repository and choose **R3Razurection-0.7.13-macOS-arm64.zip**. GitHub’s automatic source archives contain the illustrated guides. The app is in the named Mac ZIP.

[Install and connect](Player-Guide.md#first-launch) · [Import sound banks](Player-Guide.md#sound-libraries) · [Back up the R3](Player-Guide.md#back-up-your-sounds) · [Compare old sets](Player-Guide.md#find-an-album-edit) · [Troubleshooting](Player-Guide.md#troubleshooting)

> **Before you audition** — Save any unsaved sound on the R3. InstaPatch replaces the temporary sound when you select a program. The editor leaves stored slots alone. This beta has an ad hoc signature and has not been notarized by Apple.

## The review that sold me my R3

I bought my R3 after reading Paul Nagle’s [September 2007 review in Sound On Sound](https://www.soundonsound.com/reviews/korg-r3-synthvocoder). Years later, his description of the front panel still makes me smile.

> “This minimal knobbage is supplemented by five separate displays, each backlit in a moody red.” — Paul Nagle, [Korg R3 Synth/Vocoder](https://www.soundonsound.com/reviews/korg-r3-synthvocoder), Sound On Sound, September 2007

He was talking about the four knobs. Those five little windows are the reason the Boutique panel looks the way it does. I want to see the patch name, glance across at what each knob does and keep playing. When I want to know why a sound moves the way it does, I flip over to Advanced.

One of the first things I tried was patching the pitch wheel to volume. It worked. The next thing I wanted was a patch bay for the effects. That’s how you end up spending Christmas with a synthesizer you already own.

**A little R3 history** · In 2007, the R3 put technology from KORG’s RADIAS into a compact, three-octave instrument. Nagle pointed readers to the easy-to-miss last two banks. On the factory panel, **O** is Formant Motion and **P** is Vocoder. Try those two first if you’ve spent years playing the leads and basses.

The R3 later became a point of comparison in [Sound On Sound’s microKORG XL review](https://www.soundonsound.com/reviews/korg-microkorg-xl). The two instruments share an eight-voice synthesis engine derived from the RADIAS. If you know the XL, try assigning the R3’s four knobs to the parameters you reach for most often.

## Your first five minutes

1. **Listen through the R3.** Connect USB MIDI to the Mac and headphones or a mixer to the synth. Click **Connect R3** if it hasn’t connected automatically. A green dot confirms the MIDI connection. For two-way program changes, set **43 MIDI Filt → ProgChg** to **Enable** on the R3.
2. **Keep the sound you came in with.** If you have unsaved tweaks on the keyboard, leave InstaPatch off. Choose **Library → Copy current R3 sound into a new set**, then press **⌘S** and click **Save** for a patch copy.
3. **Link the two panels.** Turn **Follow** on. Click **InstaPatch** once and wait for **Matched**. Check the program name before you touch a control.
4. **Play a note.** Select **Timbre 1** on a synth patch, click a small LCD and choose **Cutoff 1**. Drag its knob slowly. Hold Shift for fine adjustments. Open **Advanced** to watch the filter value.
5. **Keep your variation.** Release the keys and pedal. Check the sound from the R3 channel menu, then press **⌘S** and give it a fresh name. Click **Save**. Use **⇧⌘S** to save the whole working set.

**No keyboard nearby?** Start with **Help → Try Boutique…**. The five practice cards are silent. You can explore the controls without connecting hardware.

## Which sound will I hear?

| Your action | What happens |
| --- | --- |
| Turn the R3 selector with Follow on | The Mac follows the hardware. It sends no Program Change back. |
| Turn the big screen dial with Follow and InstaPatch on | After release, the R3 selects its own stored program in that slot. |
| Choose a library row in Advanced with InstaPatch on | Your library patch takes over the R3’s temporary sound. |
| Turn the screen dial with InstaPatch on and Follow off | You audition the open library. |
| Browse with InstaPatch off | Your selection stays in the editor. The keyboard can still send updates. |
| Press ⌘S on the Mac | Folders opens in Patch mode. Click Save to write a new program file. Only use WRITE on the R3 when you want to replace a stored sound. |

**A quick example** · Suppose your R3 holds **BPFSweep** at E8 and an old album library has a different E8. With both switches on, turning the big screen dial to E8 selects **BPFSweep**. To hear the album version, select that library in Advanced and click its E8 row. Save your work before switching.

[Dial test and status messages](Player-Guide.md#check-the-link-in-both-directions) · [K1–K4 and scenes](Player-Guide.md#make-a-performance-map) · [MIDI Learn](Player-Guide.md#use-an-external-controller) · [File shortcuts](Player-Guide.md#quick-reference)

## Start with the sound under your fingers

Turn the bank dial on the R3 with **Follow** on. The front panel tracks the latest selection. If your sound differs from the open library, **R3 Monitor** shows the hardware settings and leaves your library intact.

![R3 Monitor showing E8 BPFSweep and the four hardware assignments with InstaPatch off](images/monitor-e8.png)

Click **InstaPatch** once. It reads and backs up the sound you’re playing. When you see **Matched**, turn a knob. You can start editing without choosing another patch.

**Try both directions** — With **InstaPatch** and **Follow** on, turn the bank selector on the R3. When the screen catches up, turn the big dial on your Mac back one bank and release it. Watch the R3 select its own stored program. The numbered buttons select programs unless **STEPS** is lit. To hear a library patch instead, choose its row in Advanced.

**Try a sweep** — Hold a key and sweep cutoff slowly, then quickly. Follow can preview a familiar control while you play and check the final value after you release the keys and sustain pedal. Try the same move in Advanced with K1–K4.

[How Follow works](Player-Guide.md#follow-the-r3) · [Report a bug](Player-Guide.md#report-a-bug)

**Give a knob a new job.** Click the little display above K1 and pick **OSC2 tune**. With InstaPatch linked, release the keys and pedal and watch for **R3 verified**. That line tells you which assignment the R3 sent back. [Check the knob on the keyboard](Player-Guide.md#change-a-knob-assignment).

## Did I just sing that loud?

I wanted to see what was turned up before I went looking for another menu. **Advanced → Mixer** puts both timbres above the vocoder. Check the two VCA levels, look at **Direct** and **Voc out**, and see what’s feeding the carrier. The big numbers show patch settings. Watch the R3 or your interface for actual peaks.

![The Mixer with both timbres and a separate vocoder strip](images/mixer.png)

[Walk through the mixer](Player-Guide.md#the-mixer) or [save the keyboard with InstaBackup](Player-Guide.md#instabackup). If all you need is the voice you recorded years ago, **Library → Receive all 16 Formant Motions** brings the whole collection into a fresh copy of your set.

## Keep the whole session together

You finally get that bass right. You save it. Ten minutes later you get it even more right. Keep both.

In **Advanced**, click **Folders** above **Maps** on the right, or press **⌘L**. Choose **+ Group** and name it for the song. Save a patch, save the whole set, or bring in sounds from an older session. Use the same name twice and the second copy gets a number. Click **‹ InstaScene** to get your four knobs back.

[Build a set in playing order, tag your favorites or choose iCloud Drive](Player-Guide.md#patch-folders).

## Bring your banks back

Press **⌘I** to add one old R3L library or both KORG sound packs together. Open **Library → Sound Libraries** for the two official downloads. The importer keeps your current patch selected, skips duplicate banks and leaves your R3 alone. Click the big program display to pick a bank.

The Mac ZIP also comes with four Razurection patches in **Programs**. Try **DustWire**, **FoldPlk**, **VPM Bell** or **TwinFlux** with **⌘O**.

### Four sounds to take apart

| Program | Listen for | Try this in FX Rack |
| --- | --- | --- |
| **FoldPlk** | A short attack followed by repeats | Reduce the Tape Echo wet level so you can hear where the pluck ends. |
| **VPM Bell** | The ringing tail after you lift a key | Compare a short note with and without the master reverb. |
| **DustWire** | A thin, textured sound shaped by the second timbre | Check the vocoder source before raising the level. This patch uses Timbre 2’s inserts as its modulator. |
| **TwinFlux** | Different processing on the two layers | Swap the first timbre’s Grain Shifter and Tape Echo. Try the same note twice and listen to the repeats. |

## Gold stays gold

Switch from Advanced to the front panel. The finish now follows you across all five LCDs, the knob rings and the buttons, even when you dial in a worn display.

![A3 Talk Seq in the MS finish with aged gold displays and the vocoder selected](images/talk-seq.png)

## Try it with one hand on the wheel

Open **Advanced → Patch**. Choose a spare route on Timbre 1 and drag **Pitch bend** to **Amp level**. Give it a little depth. Hold a note on the R3 and move the wheel. Now the same gesture can change the volume as well as the pitch.

![The virtual patch bay with six timbre routes and a red cable to Filter 1 cutoff](images/patch.png)

Try the opposite depth and repeat the gesture. The direction that made the note louder should now make it quieter. If the volume is already at maximum, start by bending toward the quieter end.

Click a cable, then click a name on either side to move just that end. Or use the two menus below the cables. **Your depth stays put, even at zero.** Try sending the same wheel to a second destination with a different depth. Each timbre has six routes. [Explore the patch panel](Player-Guide.md#patch-panel).

**What if the cable ends in a number?** Some older banks have a modulation wheel cable that goes to a destination the R3 manual doesn’t name. Save your current sound first. With InstaPatch linked, choose an entry in **Advanced → Raw routes**. You can play the patch while you decide where that cable belongs. Click its numbered end to give the wheel a job again. [Try it on Reed Pia](Player-Guide.md#raw-routes).

## Put Tape Echo before or after Grain Shifter

In **FX Rack**, drag an insert by its dotted handle to swap the order. In **InstaScene**, try **Assign → Dub** to change what the knobs do. Choose **Transform → Dub** when you want to change the sound as well. Save a patch copy before trying another transform.

![TwinFlux signal paths through two inserts per timbre and a shared master reverb](images/fx.png)

## Give the numbered buttons a second job

Press **STEPS**. The eight program buttons switch steps on and off. Shift-click the last step you want. The four knobs now control type, rate, gate and tempo. Press **STEPS** again to return to program selection.

![SNO King Edition I in plum with four active arpeggiator steps](images/sno-steps.png)

**Try a seven-step loop.** With STEPS lit, Shift-click **7**. Set **Type** to Up and **Rate** to 1/16. Leave only steps 1, 3, 4 and 6 lit within the loop. Turn the arp on and hold a chord. Count groups of four as you listen to the pattern shift against your count. Turn off Latch before you leave the arpeggiator.

## Three ways to put a patch in motion

- **Arpeggiator** decides when the notes play. Use the eight buttons to leave a gap in a repeating pattern.
- **[Mod Seq](Player-Guide.md#record-a-knob-movement)** moves a parameter over as many as 16 steps per timbre. Record a slow filter opening, then try the same sweep quickly.
- **[Motion 3D](Player-Guide.md#formant-motion)** shows 16 frequency bands from a shared vocoder recording. Drawing in a band edits the library’s recording. Save the entire set to keep it.

## Find the sound from an old session

Two files can both say “Talk Seq” even if you changed the filter on only one of them. Open a reference set, then load the old album set. The **Δ** marker shows slots where the program data differs. Save the variation under a new name.

[See the comparison](Player-Guide.md#find-an-album-edit) · [Record a modulation pass](Player-Guide.md#record-a-knob-movement) · [Explore the vocoder](Player-Guide.md#formant-motion)

## No R3 on the desk?

**Help → Try Boutique…** opens five hands-on lessons with disposable programs. The lessons run silently and independently of MIDI. There’s also a little winter surprise that makes its own sound. Look for a change in the weather in Advanced.

---

## Credits and terms

**Made for KORG lovers.** R3 Razurection is an independent project for owners of the KORG R3. It is unaffiliated with KORG Inc. and has no KORG sponsorship or endorsement. Product names and trademarks belong to their respective owners.

The four example patches ship with Razurection. KORG’s sound banks, editor and manuals are separate downloads. Read the License Agreement on each KORG page before downloading. The screenshots here show Razurection in offline and simulated MIDI sessions. Some show names from libraries loaded for demonstration.

- [KORG website terms](https://www.korg.com/us/corporate/termsofuse/) · [R3 support and manuals](https://www.korg.com/us/support/download/product/1/196/)
- [R3 Bonus Program and license](https://www.korg.com/us/support/download/software/1/196/1423/) · [R3 Power Bank and license](https://www.korg.com/us/support/download/software/1/196/1424/)
- KORG’s R3 Sound Editor license agreements for [Mac](https://www.korg.com/us/support/download/software/1/196/1422/) and [Windows](https://www.korg.com/us/support/download/software/1/196/1421/)
- [Original Sound On Sound review by Paul Nagle](https://www.soundonsound.com/reviews/korg-r3-synthvocoder) · The quoted sentence is from the 2007 hardware review. The review predates this project.

This repository contains documentation and screenshots. The application source remains private. [Send a useful bug report](Player-Guide.md#report-a-bug).
