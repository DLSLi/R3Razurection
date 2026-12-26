# R3 Razurection · Player guide

**0.7.13 beta** · [Back to the front panel](README.md)

[Connect](Player-Guide.md#connect-the-keyboard) · [Folders](Player-Guide.md#patch-folders) · [Backup](Player-Guide.md#back-up-your-sounds) · [Follow](Player-Guide.md#follow-the-r3) · [Patch](Player-Guide.md#patch-panel) · [Record](Player-Guide.md#record-a-knob-movement) · [Fix a connection](Player-Guide.md#troubleshooting) · [Shortcuts](Player-Guide.md#quick-reference)

## First launch

1. On the repository page, open **Releases**, choose **v0.7.13**, then expand **Assets**. Download **R3Razurection-0.7.13-macOS-arm64.zip**. You need an Apple silicon Mac running macOS 14 or later.
2. Quit older versions and keep a backup of the app and your saved sets. Unzip the download in Finder and move **R3Razurection.app** to Applications. This is a standalone app. It installs no plug-in.
3. The beta is signed locally and has no Apple notarization. If macOS displays a warning, consult [Apple’s guidance](https://support.apple.com/en-us/102445). Open only a copy you trust. Leave system security enabled.
4. Choose **Help → Try Boutique…** to explore five practice cards. Try dragging the dial, reassigning K1 and changing the arpeggiator. The practice window uses disposable copies and sends no MIDI. Close it with **Done** or **Esc**.

![The third interactive lesson highlights the arpeggiator controls](images/lesson-3.png)

## Connect the keyboard

Connect the R3 by USB MIDI and listen through the R3’s audio outputs or your normal mixer. Allow System Exclusive messages on the keyboard. Leave **InstaPatch** off and click **Connect R3**. The green light means the app received an identity reply and read a program.

If you need to pick ports, use **MIDI Setup**. Receive from the R3’s **KBD/KNOB** port and send to its **SOUND** port. Match the keyboard’s MIDI channel. Avoid selecting a duplicate feed through another interface.

![MIDI Setup with R3 KBD/KNOB as input, R3 SOUND as output and a separate controller menu](images/midi.png)

If the ports are locked, click **Disconnect** before changing them. **Auto-connect** checks for the R3 at startup and after a USB reconnect. You still choose when to start editing with InstaPatch.

### Three places a sound can live

- **Stored program** · One of the 128 slots in the R3. The bank letter runs from A to P. The number runs from 1 to 8.
- **Temporary sound** · What the keyboard is playing now, including tweaks since the last program change. Switching programs can replace those changes. Capture this sound first if it matters.
- **Working set** · A library in the Mac editor. One set holds all 128 programs. The app also calls a whole imported library a bank. Clicking the big program display picks a library. Turning the big dial changes the letter within a set.

## Sound libraries

For an old album session, press **⌘I** and choose its .r3l files. For the KORG collection, use the two links under **Library → Sound Libraries** or open the pages below. Each download comes directly from KORG under its own terms.

- [R3 Bonus Program](https://www.korg.com/us/support/download/software/1/196/1423/) includes microKORG, MS2000, MS2000B and R3 factory libraries.
- [R3 Power Bank](https://www.korg.com/us/support/download/software/1/196/1424/) supplies the Korg USA R3 Expansion library.

1. Download both ZIPs. If your browser expanded them, select the .r3l files inside the folders instead.
2. Choose **Library → Sound Libraries → Import sound banks…** or press **⌘I**. Select both ZIPs at once and click **Import**. The same menu is available on the large program display.
3. Check the status strip. A fresh import of both packs adds five banks with 640 program slots. Your current selection stays put. Previously loaded copies are skipped, including banks you have edited.
4. Click the program display and select a bank. In Advanced, use the selector above the search box. Choose **R3_FactoryPreset → A3** for **Talk Seq**. Save changes with **⇧⌘S** under a new name.

**Import limits** — There is room for 24 banks in the working session. A selection that exceeds the limit adds nothing. If a file is unreadable, the other valid files can still load. Try the original .r3l instead of a repacked archive.

**Open a separate copy** — Use **⌘O** to open another copy for comparison or to load a .r3set or .r3p. The four .r3p files in **Programs** each open in a copy of your current bank at the selected slot.

## The mixer

Start with a saved sound and turn your monitors down before changing sources. Choose **Advanced → Mixer**. With InstaPatch off you can explore a copy locally. With InstaPatch live, the controls edit the temporary R3 sound.

![Audio In selected for both oscillators, with separate gain and input balance controls](images/input-mix.png)

### Follow a signal

1. **Start at the top.** Each timbre mixes OSC 1, OSC 2 and Noise. VCA sets the timbre’s amp level. Pan places it in the stereo field. Check Punch and Key trk if the attack jumps out or the level changes across the keys. A single-timbre patch can leave Timbre 2 silent.
2. **Bring in an external sound.** In the desired timbre, change the OSC 1 menu to **Audio In**. This replaces the oscillator source. Check In gain before playing. **In 1 / 2** blends the two mono inputs. Turn toward 1 or 2 to favor that input. The mic/rear selector and physical input trims stay on the keyboard.
3. **Listen for the dry voice.** On a vocoder patch with **VOC ON**, start with **Direct** down and a modest **Voc out**. Choose **Live in**, select **In 1 mod** and talk while holding a note. Raise Direct a little to bring the untreated sound back. If only the dry voice comes through, check the carrier mix and gate threshold before raising the output.
4. **Find the carrier.** **T1 car.** feeds the first timbre into the vocoder. **In 2 car.** blends in an external carrier. The modulator menu selects Input 1 or Timbre 2. Click **Live in** to switch to **Motion**, then choose a recording with **FM 01–16**. The selector chooses a slot on the R3. It does not send the recording in the editor.

Drag vertically and watch the numerical readout. **127 is a parameter value.** The display cannot tell you the sound pressure, clipping or remaining headroom. Use the R3’s input indicators and an audio meter on your interface. There is no automatic limiter here.

**Hardware checks for this beta** — Try Input 2 with a recognizable external carrier, then switch between two different occupied motion slots. The MIDI table and the owner’s guide disagree on the carrier input label. Please report the actual response along with the program and slot numbers.

## Patch folders

Click **Folders** on the right of **Advanced**, or press **⌘L** from either panel. The controls share the space with InstaScene. Your patch stays in view while you file it. Click **‹ InstaScene** to get back to the knobs.

![The Folders tab showing Winter Sessions, numbered patch copies, a favorite and the programs in a new set](images/folders.png)

### Save the sound under your fingers

1. Choose **+ Group**. Try the album title, a date or the name of a song. The group is a real folder. Click **Finder** to see it on your Mac.
2. Choose **Patch** for the editor’s current program or **Set** for the full working set with its shared motion. Check the source shown below the filename. If the sound lives only on the hardware, [copy it into the editor first](Player-Guide.md#back-up-your-sounds).
3. Name the file and click **Save**. The new copy appears above, and the editor checks the bytes it wrote. The filename can be more descriptive than the eight characters on the R3. The name on the synth stays the same.
4. Select a file, enter an author, pick a type or mark a favorite, then click **Apply tags**. Search by filename or author and use the type menu to see just your favorites. Tags belong to the whole selected file. They live in a small hidden file beside it. Move the whole group to keep those labels together.

### Bring an album back

**Add files…** copies .r3p, .r3l and .r3set files into the group. Try the four sounds in the download’s Programs folder. The originals stay in place. For the original KORG ZIP packs, use **⌘I**.

Click a set to browse its 128 program names. Select a program below and click **Open copy**. A single patch opens at the editor’s current slot in a working copy. Opening turns InstaPatch off and leaves the R3 alone. Identical sets can reuse an open copy. The session can hold 24 working sets at once. Your folders can hold more.

### Build a set in playing order

1. Choose the base set in the editor. It supplies the shared motion, global settings and every slot you leave unused. Use a genuine R3 library for an **.r3l** result. A practice base produces **.r3set**.
2. Put 1–128 individual **.r3p** files in the group. For a specific order, start filenames with numbers such as **01**, **02** and **03**. Choose **••• → Refresh from Finder** after outside changes.
3. Clear the search and choose **All types**. Check the slot labels beside the files. The first patch goes to A1, the ninth to B1 and the last possible slot is P8. Existing set files are skipped.
4. Choose **Build set**, give the new set a name and click **Build**. For example, three patches fill A1 through A3. A4 through P8 stay as they were in the base. The editor saves a separate file. It sends nothing to the R3.

### Choose where the music lives

The first group is **Music → R3 Razurection → My Patches** in your home folder. For another location, use **••• → Choose folder or iCloud Drive…** and select a dedicated folder. Its immediate subfolders appear as groups. **Top level** shows files in the location itself. The app remembers your choice. Choosing a new location leaves existing files where they are.

For iCloud Drive, macOS handles syncing. If a file is online only, download it in Finder and refresh the list. **••• → On My Mac** returns to the default location. For a one-off export outside your groups, open **Save copy** and choose the export option you want.

## InstaBackup

Want the stored programs, your shared recordings and the unsaved sound in one place? Select a base set, connect the R3, turn off InstaPatch and MIDI Learn, finish recording and release the keys and pedal. Leave one working set free. Check the destination at the top of **Folders**.

1. Choose **Library → InstaBackup to a new folder**. Leave the controls and program selector alone while it reads. The editor asks for the current sound, globals, 128 stored programs and 16 motion slots in sequence.
2. Watch the status line. **Library → Cancel R3 import** stops a read. If the transfer times out or the R3 rejects a request, the editor discards the unfinished copy. A missing reply never counts as an empty recording.
3. Open the dated group in **Folders**. Click **Finder** to see the four original SysEx files and Read me.txt beside the editable set. The app checks each file against the bytes it wrote before showing the group.

**What goes into the set?** The editable copy uses the base library’s globals. The R3’s own globals and current unsaved sound stay separate in **Global settings.syx** and **Current sound.syx**. If any stored program cannot be converted exactly, the set is named **Motion with base programs**. In that case all 128 hardware replies remain in **Stored programs.syx** and the editable patches come from the base. **Formant motion.syx** holds all 16 motion replies.

**Keep the raw files as an archive.** These are separate reads. There is no automatic restore. Sending dump files back to a synth can change stored data.

### Just the recordings

Choose **Library → Receive all 16 Formant Motions** with the same preparation. The editor opens Motion 3D on a new copy with the base programs and all 16 received slots, including empty ones. Press **⇧⌘S**, name the set and click **Save**. A single patch file leaves shared recordings behind.

## Back up your sounds

Finish any recording, wait for the current transfer to end, then turn InstaPatch off. Leave room in the session for a new working set. For everything together, use InstaBackup above. The commands below let you choose individual parts.

**For a sound you just made** — Select a destination in the editor with InstaPatch off. Choose **Library → Copy current R3 sound into a new set**. Save the result before changing programs. This captures the temporary sound, including changes you have yet to write on the keyboard.

**For the 128 stored programs** — Open a matching base library first. Choose **Library → Receive 128 stored programs from R3**. Let the A1–P8 read finish before changing programs. Use **Library → Save set to group…** and give the result a new name, then click **Save**. You can cancel a read from the Library menu.

**Important** — The 128-program read uses shared formant recordings and global settings from the base library. It is a program backup. For a particular recording, select its Motion 3D slot and use the R3 channel menu to read the recording into a bank copy.

- **.r3p** saves one program. Press **⌘S**, then click **Save**.
- **.r3l** saves a set based on a genuine R3 library, including the shared data in that set. Use **⇧⌘S**, then click **Save**.
- **.r3set** saves a set based on the built-in practice bank. This is Razurection’s local format.

### Make a backup you can check

1. Save the entire set under a name you can place later, such as **December Session 01.r3l**. Use the format shown in Folders.
2. With InstaPatch off, use **⌘O** to open that saved copy separately. Check at least one patch near the beginning and one near the end.
3. Click the big display on the front panel. Choose **Compare this set with** and pick the set you saved from. An unchanged copy should show zero differing programs. This comparison covers the R3 program data, so check any shared motion separately.
4. Keep the named file with your session backup. The working session is convenient for tomorrow’s edits. A named backup is what you’ll want when you open the album again years later.

## Find an album edit

Click the large display to select a reference library. Use **Library → Open sets or patches…** to load a second library or a ZIP containing .r3l files. Compare the slots in Advanced. **Δ** marks differences in program data, including names. The dot marks a local edit. Shared motion and global settings are outside this comparison.

![A simulated 128-program read with Talk Seq marked as the one differing slot](images/received.png)

A single .r3p opens in the selected slot of a new set. Use a fresh filename when saving. The editor refuses to overwrite existing files. It also keeps a local working session between launches. Keep named copies of important sounds separately.

## Follow the R3

1. Wait for the green connection light. Leave **InstaPatch** off, turn **Follow** on and use the physical R3 bank selector. The dial and program buttons show the latest MIDI program number. Pause briefly for the R3 to return its current sound.
2. An exact match selects the library program. If the settings differ, **R3 Monitor** shows the live sound on the front panel. Turn a supported hardware knob and watch its display. The monitor is read-only. Advanced returns to your library.
3. Click **InstaPatch** once to read and back up the current hardware sound. Wait for **Matched**. You can now edit it on either side. A different sound opens in a separate **R3 Live** working set based on the selected library, leaving your existing edits intact. Save important changes under a new name.

**What the address means** — The R3 sends the program number separately from the current sound. Before a program number arrives, the monitor can show **--**. When linking without that number, the app looks for an exact match in the open library. If it needs a new copy, it uses the selected editor slot as the destination. A library slot alone does not confirm what is stored on the R3.

**If you see Last** — The footer identifies the previous read while you browse a different library sound. Click InstaPatch with the link off to read the keyboard again. With Follow off, a hardware program change disarms InstaPatch to protect the new sound.

## Play the R3’s own programs

Save unsaved edits before changing slots. On the R3, check **43 MIDI Filt → ProgChg → Enable**. Enable **Follow** and **InstaPatch** and wait for **Matched**.

- **Turn the physical selector.** The app reads the selected sound, drops edits queued for the previous sound and links to the new one. It sends no Program Change in response.
- **Turn the on-screen selector.** Drag up or down and release. The app keeps the program number, waits for key and pedal release, then sends one Program Change for the final bank and number. It checks the stored slot against the current sound. The hardware controls the sound even when the library differs. The physical dial itself stays where you left it.
- **Try the buttons.** The arrows move one program at a time. The eight numbered buttons choose programs when STEPS is off. When STEPS is lit they edit the arpeggiator.
- **Watch the status.** Selecting and Reading pause edits until the new sound is confirmed. Key up means the app is waiting for release. A failed check or repeated timeout turns off editing. Check the channel and ProgChg setting, then click InstaPatch to read the hardware again.

## Check the link in both directions

Here’s a quick test with two neighboring banks. Save any temporary work first. On your own R3 the names may differ from this example.

1. With **STEPS** off, **Follow** on and **InstaPatch** matched, select **E8** on the instrument. Turn the physical bank selector to **F**. Watch for **F8** and the name on your R3.
2. Drag the large screen dial back to **E**. Release the mouse, keys and sustain pedal. Wait for **Matched**. The R3’s bank light, the number 8 and both program names should agree.
3. Play and sweep K1. The example below shows **BPFSweep** with **Cutoff 1** at 102. Your K1 assignment belongs to the selected program.
4. If the two sides disagree, pause before selecting another patch. Note the exact LCD, R3 name, footer and switch states. Use the table below to decide what to do.

![The linked E8 BPFSweep panel after turning K1, with Cutoff 1 at 102 and Live below InstaPatch](images/instapatch-e8.png)

| What you see | What to do |
| --- | --- |
| Green dot and InstaPatch Off | MIDI communication is available. Click InstaPatch when you are ready to edit the hardware sound. |
| R3 Monitor | You are viewing a read-only hardware sound. Capture a copy or click InstaPatch to edit. |
| Selecting or Reading | Wait for the program data. Editing pauses so the last knob movement cannot spill into a new sound. |
| Matched | The last check agreed. You can start your edit. |
| Live or Preview | Release the keys and pedal after playing. Let Follow check the final value. For a manual check choose **R3 → Verify current sound after playing**. |
| Key up | Release the mouse, all keys and sustain pedal. A transfer is waiting. |
| Last | The footer refers to a previous read. Check the name on the physical R3 before relinking. |
| Timed out or readback differs | Keep a copy of any editor work. Check the channel, ports and filters, then relink to the current sound. |

## Change a knob assignment

Changing what K1 controls and turning K1 are two separate actions. Changing its job sends the working sound to the R3’s temporary program and checks the returned data. A normal turn of a supported knob still uses a small live edit with Buffer mode off.

1. Save any unsaved sound first. On the R3, enter **Play** mode and select **Timbre 1**. Select **Timbre 1** in the editor too. Turn **Steps** off so the four displays show the assignable controls.
2. Enable **InstaPatch** and wait for **Matched**. In a sound with K1 set to **Cutoff 1**, click the display above K1 and choose **OSC2 tune**. You can also use the corresponding dropdown in **Advanced → InstaScene**.
3. Lift the keys and sustain pedal. The editor waits for release before sending a temporary program. Let long tails fade first if a cut would matter. Keep the hardware controls still until the check finishes.
4. Look for **R3 verified · T1 K1 → OSC2 tune**. This confirms the assignment in the returned program. Check the hardware display and turn K1. With **Follow** on, look at **Advanced → Timbre 1**. **Osc 2 tune** should move while **Cutoff 1** stays put. Bring up Osc 2 in the mixer if you want to hear the tuning change.

![Simulated D6 AmbiDriv readback in the Boutique panel with the T1 K1 assignment verified as OSC2 tune](images/assign-verified.png)

The illustration uses a simulated D6 slot. Choose any saved program you know. Each timbre and the vocoder has its own four assignments. **Off** leaves a knob unassigned. An assignment change leaves the stored program slot untouched.

**Local only** means the returned program disagreed. The editor keeps your edit and pauses outgoing changes to that sound. Save a copy before switching InstaPatch off and on to read the R3 again. If the app reports a verified assignment but the physical display still shows cutoff, note the selected section on both devices and whether turning the physical knob moves cutoff or tuning.

## Sweep the knobs while playing

1. In **Advanced**, leave **Buffer mode** off and **Follow** on. Click **InstaPatch** and wait for **Matched**. Leave Mod Seq recording off for this test.
2. Hold a chord. Slowly turn one physical knob, then turn it quickly. Direct parameter messages update the editor immediately. For CC-only controls, **Preview** shows the incoming CC and its value. A matching factory assignment can move the displayed dial. Custom assignments or shared timbre channels can give a different preview.
3. Lift the keys and sustain pedal and pause the sweep. Follow requests the current sound once and checks the actual values before saving them to the working copy. If that request times out, move the knob again. Wait for confirmation before exporting edits.
4. Repeat with the on-screen controls. Supported knobs send individual parameter edits. **Key up** means a larger transfer or its verification is waiting for you to release the keys, pedal or mouse. A required readback that still disagrees stops the link to protect the patch.

**Recording** — Arming Mod Seq enables its own timed reads to identify the source and timbre. The recorder keeps the timestamps of incoming control changes.

## Audition a program

Click a library row in **Advanced** with **InstaPatch** on to replace the temporary sound with the library patch. On the front panel, turn **Follow** off to audition the open library instead of selecting stored R3 slots. **Live** means edits are in progress. Use the R3 menu to verify after playing. Use **WRITE** on the R3 only when you intend to store the patch.

Choose **Timbre 1**, **Timbre 2** or **Vocoder** to see the assignments. Click a small display to change a target. Drag or scroll a knob and hold Shift for fine adjustment. If the library reaches 24 sets, the app cannot create another working copy. If the sound cannot be decoded faithfully, the editor leaves the link off.

## Patch panel

Open **Advanced → Patch**. Choose **T1** or **T2**, then click a cable or its number. If cables cross, the numbered buttons let you pick the exact one. Each timbre has six independent routes.

1. Click any source on the left, then any destination on the right. Click the name or the jack. The menus below the cables give you the same choices. A change takes effect as soon as you pick it. If you want to change both ends together, drag between the two jacks in either direction.
2. Drag **Depth** between −63 and +63. Use the **− / +** buttons or the left and right arrow keys for single steps. Hold Shift with an arrow for ten. Depth stays where you set it when you rewire a cable.
3. Try **LFO 1 → Amp level** at **+30**. Choose another route and set **Mod wheel → Amp level** at **−20**. Hold a note and move the wheel. You can give one source several jobs or let several sources shape one destination. The editor allows combinations that can silence a sound.
4. Click **Pull** to set one route to zero. The selected cable becomes dashed. Its ends stay assigned. Increase or decrease its depth to hear it again. **Restore** brings the selected route back to its imported settings. **Undo** and **Redo** follow the cable you edited.

**If nothing changes** — Check for a dashed cable, confirm the timbre is sounding, and check InstaPatch if you expect to hear changes on the keyboard. A frequency route into a tempo-synced LFO can have no audible effect. A zero-depth cable contributes no modulation. Other routes keep working.

## Raw routes

If you see an **!** beside a sound, open **Advanced → Raw routes**. This menu lists unusual routes in the original banks you’ve opened. For everyday patching, go straight to **Patch**. The four practice sounds work without this menu.

![Reed Pia in the Patch view. The dotted cable from Mod wheel ends at the Raw 34 menu. The imported depth is −20.](images/raw-preview.png)

**Try the mod wheel on Reed Pia**

1. Save any unsaved sound on your R3. Enable **InstaPatch** and wait for **Matched**. Choosing a sound here replaces the temporary sound on the keyboard.
2. Open **Advanced → Raw routes**. If you’ve imported the microKORG factory bank, select **E5 Reed Pia · T1 P5**. Release any held notes and the sustain pedal. Look for **Preview verified**.
3. Play a note. The dotted cable shows **Mod wheel → Raw 34**. Its file depth is **−20**. For now that one route contributes nothing to the sound.
4. Click **Raw 34 ▾** and choose **Filter 1 cutoff**. Hold a fresh note and move the wheel. The route now applies the original negative depth to the cutoff. Try a positive depth to hear the sweep go the other way.
5. Use **Save copy** to keep your version, or select that cable and click **Restore** to put the imported route back. Restore also silences that route in the live preview.

**Why zero depth?** The R3 documents 15 destinations, numbered 0 through 14. Some converted programs contain 27, 34 or 37. The temporary preview uses Filter 1 cutoff at zero depth for each of these cables. Choosing a destination is a musical decision. The original code doesn’t tell us which of the 15 you’d want. Other invalid data can still prevent a preview.

**Working offline?** With InstaPatch off, the menu only opens the route in the editor. Once linked, select the menu entry again to hear it. Razurection leaves the stored R3 slots alone.

## Make a performance map

Start with a saved copy. Choose **Advanced → InstaScene → Timbre 1**. Click a knob’s display for its destination. The main panel and the four InstaScene controls reflect the selected assignment.

| Choose Assign and then | K1 | K2 | K3 | K4 |
| --- | --- | --- | --- | --- |
| Acid | Cutoff 1 | Resonance 1 | F1 EG1 | EG1 decay |
| Dub | IFX 1 knob | IFX 1 wet | Cutoff 1 | Master wet |
| West | OSC1 Ctrl 1 | WS depth | Amp decay | Cutoff 1 |
| Robot | FC offset | Resonance | EF sense | Motion no. |

**Assign** changes the controls. **Transform** also changes the sound. Robot selects the vocoder controls. An assignment such as **IFX 1 wet** needs an active effect to produce a change you can hear. A display reading **R3** means the editor has no adjustable value for that target here.

Try **Assign → Dub** on TwinFlux. Turn K2, then K4. One adjusts the mix of the first insert on that timbre. The other adjusts the shared master effect. Release the keys before trying **Transform → Dub**. Transforms start from the saved scene snapshot for that slot. **Return** restores the snapshot, including knob settings. Save any variation you want before trying another transform or pressing Return.

**Maps → Save 12 assignments as…** keeps K1–K4 for Timbre 1, Timbre 2 and Vocoder together in a JSON file. Choose **Apply 12 assignments from file…** on a second program to reuse that layout. A map holds the twelve destinations. Use a patch copy to preserve the sound itself.

## Use an external controller

Open **MIDI Setup**. Leave the R3 ports assigned to the keyboard. Pick a separate controller in the **MIDI Learn** section. In Advanced, select the parameter you want to move, press **Learn** and turn one controller knob. Check the assignment before playing. Use **Clear** to remove it. The optional input listens for controller changes and does not forward your notes to the R3.

## Record a knob movement

With the same program matched on both sides, enable Follow and leave Buffer mode off. In **Advanced → Mod Seq**, click **REC**. Hold a note on the R3 and turn one supported knob, such as cutoff. Release the keys and review the draft. **Keep** on an editor take reloads the temporary program. Play a fresh note, then save a patch copy to keep the change on disk.

The editor records movement into up to 16 steps. The R3’s own REC light operates independently. For a completed take recorded on the keyboard, release the keys and use **Read R3** before sending another program.

![An editor take for Timbre 1 Filter 1 cutoff, with signed values and the Keep and Discard controls](images/record-review.png)

### Why the sweep sounds different at different speeds

The first supported knob movement while a key is down starts the pass and chooses the parameter. The recorder uses the arrival time of each movement and the lane’s rate and length. It takes the incoming MIDI tempo when available, otherwise it uses the program tempo.

**Try 120 BPM, 1/16 and 16 steps.** Each step lasts 125 milliseconds. You have two seconds for the whole sweep. Take two seconds to open the filter and the change spreads across the pattern. Complete the same move in half a second and it fits into about four steps. Multiple changes inside one step resolve to one value. The last value carries through a pause.

- **Step** gives a distinct level at each step. **Smooth** connects the values. Neither setting adds extra events between the recorded steps.
- **Range limited** means the change exceeded the lane’s available depth. Try a smaller sweep around the starting position.
- **EDITOR TAKE** means Keep sends a temporary program containing the lane. **R3 TAKE** means the keyboard already has it and Keep updates the editor. **Discard** leaves the original editor lane in place.
- If REC stays armed, hold a key and try **Cutoff 1** on the active timbre. Press REC again to cancel an armed pass. Allow a running pass to finish before changing programs.

## Use a microphone or another timbre

Try a factory **P** bank vocoder program first if your keyboard still has the factory arrangement. With the supplied microphone connected and selected on the R3, play a sustained note while speaking. The played synth tone supplies the carrier and your voice shapes it. Check the R3 input level and listen through the instrument.

In **Advanced → FX Rack**, check the vocoder source. **Input 1** listens to the input. **T2 inserts** uses the processed second timbre. **Motion** uses a recording. On DustWire, start with T2 inserts and play a note without speaking. Moving the microphone level has little diagnostic value when the patch is listening to a timbre.

## Formant motion

In **Advanced → Motion 3D**, choose a recording and switch to **Lanes**. Drag across the upper display to inspect a frame, then draw in the lower strip to edit the selected band. These 16 bands belong to a shared vocoder recording. InstaPatch does not send that recording. Save the entire set to preserve changes.

![Sixteen formant bands aligned by frame, with the selected band below](images/lanes.png)

## Quick reference

| Action | Shortcut or control |
| --- | --- |
| Import libraries while keeping the selection | **⌘I** |
| Open a separate set or patch | **⌘O** |
| Browse patch folders | **⌘L** |
| Save one program | **⌘S** then **Save** |
| Save the working set under a fresh name | **⇧⌘S** then **Save** |
| Make a fine knob adjustment | **Shift-drag** |
| Set arpeggiator length | **STEPS**, then **Shift-click** the last step |
| Change the look | In Advanced, click the round minus beside the title. The finish follows both views for this session. LCD contrast is saved separately. |

## Troubleshooting

**The screen follows my R3, but the R3 ignores the screen.** Receiving MIDI can work while auditioning is off. Check the **SOUND** destination, enable **ProgChg** on page 43, turn STEPS off and check both switches. After a timeout, click InstaPatch once and wait for Matched. Keep the old library row unselected while you test the big dial.

**A held note cuts out on every knob turn.** Finish recording, turn off InstaPatch and check **Buffer mode** in the R3 channel menu. Disable it for individual parameter edits. Relink, wait for Matched and try a single cutoff sweep. Check for a second copy of the MIDI stream returning through a DAW or interface. If it repeats, report whether it happens on the physical knob, the screen knob or both.

**I want to get back to the sound I started with.** Save the variation first. **Revert patch** goes back to the program’s imported settings in the editor. When available, **R3 → Restore pre-InstaPatch sound** replaces temporary hardware edits with the backup for the link and turns InstaPatch off. Later links can replace that backup. For an earlier session use a named file.

- **Green dot, no R3 sound** — Check the hardware audio path, active timbre and vocoder input. Selecting the Vocoder tab changes the editor view. Enable the processor in Advanced when needed.
- **A knob does nothing** — Check the current timbre and assignment. Try Buffer mode if the R3 ignores individual edits. Buffer mode queues a whole temporary sound after release. This can cut a long envelope tail or a latched pattern.
- **An arpeggio behaves differently** — Verify tempo and step positions on the R3. These are areas for additional hardware testing in this beta.
- **The winter instrument is quiet** — Select your listening device in **OUT**. Start with channels **1–2** and hold an on-screen key. **GATE** shows the press. The meter shows audio in the app’s output buffers. If it moves, check the interface or mixer routing. **Space** stops playback.

## Report a bug

Open an issue in this repository. Include the details below so another player can repeat the same test.

- App version, macOS version, Mac chip and MIDI interface
- MIDI channel, selected library, front panel or Advanced, Follow and InstaPatch states
- Physical R3 slot and name, large LCD text and the complete footer message
- Which control moved, how quickly you turned it, whether you held a note and what you saw after a pause
- Expected and actual behavior, including whether the sound changed or only the display changed

Crop screenshots to the app. Keep personal information, banks and MIDI dumps out of public issues.

[Return to the README](README.md)
