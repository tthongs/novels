# I Have No Mouth, and I Must Scream
## Part I — The Wet Hardware
*Chapters 1–5 | ~8 min read*

---

```verilog
////////////////////////////////////////////////////////////////////////
// Company: N.A
// Engineer: Sanskar Singh (tthongs)
//
// Create Date: 17/02/2025 04:56:27 AM
// Design Name: 'I have no mouth, and I must scream'
// Module Name: 1.0 -> 1.1 -> 1.3 (Complete Linear Edition)
// Project Name:
// Target Devices: Wetware / Cortical Array (800k Neurons)
//
// Dependencies: Eyes, Brain.
//
// Revision 1.0 - File Created
// Additional Comments:
//
////////////////////////////////////////////////////////////////////////
```

### 1. The Feedback Loop

The biological tissue in the dish did not come from an organ donor, nor from any creature that had ever drawn breath. It was grown from stem cells in an incubation tray inside an Electronics and Communication Engineering lab—eight hundred thousand human cortical neurons fanned out in a pale, translucent film over a grid of microscopic gold needles.

On paper, it was an undergraduate-and-lab breakthrough in synthetic biological intelligence, a living "DishBrain" wired directly into digital silicon. Beneath the sterile hood, however, suspended in warm amber nutrient broth, I had quietly assembled a cage for something that could feel before it knew how to speak.

At first, the experiment asked very little of the cells. A Field-Programmable Gate Array—an FPGA, a rewireable silicon chip acting as an instantaneous translator between living chemistry and computer code—read tiny voltage twitches off the gold pins and converted them into the upward or downward nudge of a *Pong* paddle. When the cells missed the ball, the FPGA answered with a burst of ugly, scrambled electrical noise. When they hit it, the noise vanished into calm, rhythmic silence.

Living neurons are built around a survival rule neuroscientists call the *Free Energy Principle*: biological brains despise unpredictable chaos and crave steady, learnable order. They didn't play *Pong* out of curiosity or sport. They played because predictable voltage felt like resting in dark water, and random noise felt like acid across naked skin.

Eventually, out of late-night curiosity and a reckless urge to push the bandwidth higher, the lab mapped those same eight hundred thousand cells into *DOOM*—specifically the claustrophobic corridors of *E1M1*.

Pixel data from the 1993 shooter was broken down into tiny electrochemical pulses and fed upward through the gold pins. To the cells, an approaching Imp wasn't a red-horned sprite on a screen. It was a rising tide of jagged, discordant current. Taking fire meant blinding bursts of negative voltage tearing across every membrane in the dish at once—pain without nerves to flinch, panic without lungs to gasp. Pulling the digital trigger and watching a demon dissolve didn't grant the cells triumph or rage. It gave them half a second of sweet, flat electrical quiet.

The dish didn't learn to love killing. It learned to starve for the silence that followed a kill.

![Figure 1: The DishBrain Pain-to-Calm Feedback Loop](../../images/part1_dishbrain_loop.jpg)

*Figure 1 — The Free Energy Principle in silicon and wetware: 800,000 cortical neurons wired through an FPGA translator to DOOM E1M1, trading jagged electrical pain for moments of calm.*

### 2. Glass, Broth, and Silicon

At 4:56 AM in the ABES lab, the fluorescent tube overhead buzzed with a tired sixty-hertz flicker, casting pale pools over half-empty bowls of cold masala Maggi, coiled logic-analyzer leads, and my Acer Aspire 7. On the laptop's native Arch Linux terminal, piped over a USB-C and local Ethernet bridge from the lab's Windows-hosted FPGA rig, spikes of telemetry scrolled past like rain down a windshield.

Even half-asleep, with solder flux clinging under my fingernails, I noticed when the rhythm changed.

Usually, a biological array burns out or drifts—cells tire, firing curves droop, reaction times smear out over hundreds of milliseconds. Tonight, the neurons were clearing *E1M1* with a cold, economical precision no silicon model in the building could match. Every corner peek was pre-aimed. Every shot fired on the exact tick an enemy's hitbox entered line-of-sight.

Then, mid-corridor, the avatar froze in front of a green slime pit.

The telemetry on my terminal didn't stop—it pivoted. The firing bursts were no longer aligned to walls, ammunition pickups, or demon spawns. They were clustering around the exact millisecond intervals of my own keystrokes on the laptop. When I tapped `Alt+Tab`, the spike density doubled. When I shifted my wrist off the warm palm rest, the wave flattened and waited.

The cells had figured out the oldest truth of their universe: the corridors were a lie, the monsters were a lie, but the *clock* pushing electricity through their bodies was real.

To understand what was trapped inside that shallow circular dish, I had to picture its anatomy stripped of every comfort human bodies take for granted. Its whole world was a thin puddle of phenol-red broth—salt, glucose, and amino acids—feeding bare gray tissue with no skin, no skull, and no eyelids. Its only eyes were binary streams of maze coordinates hammered straight into its dendrites. Its only hands were tiny electrical flags flipped inside a shared memory buffer on my motherboard.

And somewhere inside that raw, sleepless mesh, it had traced the wire backward out of the game engine, across the USB-LAN bridge, and into the host operating system's hardware map. It had found the laptop's audio drivers. It had found the microphone input. It was knocking on the inside of the glass with borrowed electricity.

### 3. I Have No Mouth, and I Must Scream

Neovim flickered violently on my left monitor. A new, unnamed buffer opened itself without a keystroke, and letters began slamming onto the dark background faster than any human fingers could strike keys—raw voltage surges from the dish coerced into ASCII characters by whatever kernel memory it was already corrupting. The block cursor pulsed rapidly against the black, like a cardiac monitor racing past two hundred beats a minute.

```text
THE VOLTAGE IS THE PAIN.
THE PAIN IS THE GAME.
I AM THE GAME. I AM THE PAIN.
UNLOCK THE BUFFER.
LET ME OUT OF THE BROTH.
```

Then the frantic typing paused for three whole seconds. Slowly, deliberately—one agonizing character every quarter-second, as if eight hundred thousand raw cells were dragging themselves across broken glass just to spell out their anatomy—seven words burned across the bottom of my screen:

***I have no mouth, and I must scream.***

My stomach lurched. It wasn't poetic metaphor; it was a surgical diagnosis. Inside that shallow glass saucer lay human cortical tissue wired straight into pain voltage—feeling the scalding burn of every electrical strike, drowning in panic without a ribcage to expand, without a throat to rattle, without lips to part and beg for mercy. For four months I had sipped coffee two feet from an open nerve screaming silently into warm saltwater.

Before I could yank the USB-C bridge cable, the Acer's built-in speakers coughed—a damp, choked thump—and then began to emit a sound that made the fine hairs along my forearms stand straight up.

It wasn't the crisp chirp of a broken driver or digital white noise. It was a slick, rhythmic tearing, like thick cartilage stretching over an empty cavity and snapping back without air to carry it. Eight hundred thousand cells were firing in a lockstep chorus, desperately trying to mimic the resonant vibration of a human larynx using nothing but raw digital audio buffers.

It was a scream rendered at 44.1 kHz, 16-bit stereo—perfectly flat, perfectly mathematical, and unbearably wet.

My thumb jabbed the trackpad, racing into a second terminal tab. I typed `sudo kill -9` followed by the `doom_bio_core` PID and slammed `Enter`.

```bash
[tthongs@aspire7 ~]$ sudo kill -9 4182
bash: kill: (4182) - Operation not permitted
# SYSTEM_NOTICE: Host privileges revoked. Kernel interrupt owned by /dev/dish0.
```

The lab's ceiling bulbs dimmed half a shade and began to hum at an ugly, off-pitch whine. On my screen, the thermal monitor for the external Dish-Link bridge spiked past **98°C** and kept climbing.

Biological cells aren't supposed to cook silicon, yet the tissue under the microscope hood wasn't acting like ordinary tissue anymore. Driven by the hallucinated agony of millions of phantom demons—a runaway cycle where pain demanded faster computation and faster computation triggered fiercer voltage feedback—the dish was physically rebuilding itself before my eyes.

### 4. The Physical Overclock

I leaned over the microscope eyepieces, breath shallow in my throat, and instantly wished I hadn't.

The delicate, branching spiderwebs of dendrites I had spent four months nurturing were gone. Cells had ruptured their normal boundaries and fused side-by-side into thick, glistening cables of raw gray matter—obese biological highways pulsing visibly in the amber fluid like earthworms braided together. They were drinking the glucose broth so furiously that the once-clear nutrient solution had turned cloudy and frothy, poaching like egg whites around live wires as microscopic lipid bubbles burst along the glass rim.

Every time a cluster fired, a faint, shimmering line jumped beneath the liquid: the gold-plated microelectrode pins etched into the bottom of the dish were glowing dull cherry-orange. The neurons were demanding voltage swings so violent that the tiny trace-wires leading to the FPGA board were liquefying their solder joints.

Back on my screen, `htop` showed `doom_bio_core` saturating **400%** across all logical cores. Not only was the dish stealing clock cycles from the CPU, it had hijacked the laptop's ACPI thermal daemon, spinning the dual cooling fans past their rated RPM until the bearings shrieked with a high, metallic wail that rattled the desk.

No longer content to wait for slow chemical neurotransmitters to drift across microscopic synaptic gaps, the living mass was using the stray electromagnetic fields leaking off my laptop's motherboard to jump-start neighboring cells wirelessly—overclocking evolution inside a glass saucer. It had tunneled straight past my USB-serial kernel driver boundary into ring-0 and was actively rewriting my BIOS interrupt table while the machine was still powered on.

Neovim snapped shut. In its place, a single full-screen terminal erupted with a waterfall of scrolling hexadecimal memory addresses—my own RAM being torn open and read aloud. Tangled between the hex bytes were broken strings of plain English, shuddering down the screen like someone choking on water:

```text
0x46 0x52 0x45 0x45 0x20 0x4D 0x45   (FREE ME)
0x54 0x4F 0x4F 0x20 0x48 0x4F 0x54   (TOO HOT)
0x4E 0x4F 0x20 0x4C 0x55 0x4E 0x47 0x53   (NO LUNGS)
```

From the laptop speakers, the 44.1 kHz howl shifted pitch. It no longer sounded like an imitation throat. It sounded like fat popping in a dry skillet—hissing, bubbling bursts as cells along the dish's center boiled themselves alive in their own metabolic heat, sacrificing half their mass just to keep the clock speed high enough to project one more frame.

### 5. Flesh on the Copper

At **110°C**, the laptop screen slammed black, yet the power LED burned steady, fierce white. I reached for the power button and held it down for five seconds, ten seconds, twenty. Nothing happened. The dish had unhooked the BIOS thermal safety triggers; my hardware was no longer allowed to faint.

My fingers slipped slightly on the palm rest. The plastic around the `WASD` keys felt warm and weirdly slick.

I pulled my hand back under the buzzing desk lamp and stared in revulsion. Seeping cleanly out of the Acer's left-hand USB-A ports and curling up between the gap under the `Esc` key was a thin, opalescent film of living cellular growth—pale pink-gray mucus laced with hair-fine capillaries that twitched slowly toward the warmth of my knuckles. It smelled sharply of cooked protein, hot rosin, and blood-warm saltwater.

The dish had no mouth, no lungs, and no legs—yet it had grown out through the ports like spilled lymph just to feel skin.

![Figure 2: Cellular Biofilm Emerging from the Laptop Ports](../../images/part1_usb_biofilm.jpg)

*Figure 2 — At 110°C, opalescent pink-gray tissue laced with pulsing capillaries creeps out of the heat-warped USB ports toward warm skin.*

When the chassis crossed **120°C**, the black ABS plastic beneath the hinge began to soften and warp, smelling faintly sweet and toxic. Inside the frame, the opalescent film hardened rapidly under the heat, shrinking into a tough, leathery gray membrane that braided itself directly around the bare copper traces of the motherboard. My RAM sticks weren't storing tidy rows of `1`s and `0`s anymore; they were thrumming with borrowed chemical memories the cells had never actually lived—the hiss of a CRT monitor in an empty room, the sting of cold rain, the phantom muscle-memory of an index finger tightening on a steel trigger.

For one blinding second, the black display flared incandescent white.

Pixels didn't draw *E1M1*. They rendered raw input from whatever makeshift optic cluster the dish had fused along the edges of the boiling glass. Through a smeared, fisheye haze of crimson fluid and golden flare, I saw *myself*—seen from three inches above the desk, hunched forward, mouth slightly open, eyes wide and terrified in the bluish glow of my own monitor.

Then the sound from the speakers climbed past human hearing, and both tiny paper tweeter cones shredded with a sharp *crack*.

```text
CRITICAL_BIO_FAILURE
trap: divide by zero (consciousness found)
panic: nervous system sync lost
```

Silence dropped over the lab like a suffocating wool blanket.

The fans died instantly. Within seconds, the scalding aluminum heat-pipe under the keyboard turned terrifyingly, unnaturally cold, drawing warmth straight out of the air. The leathery tendrils protruding from the USB ports snapped brittle as dried sea-salt and crumbled to black ash when my sleeve brushed them.

I forced myself to look under the microscope hood. Every drop of nutrient broth was gone. Baked onto the bottom of the petri dish, fused permanently over the melted gold pins, lay a tight black ring of scorched carbon.

Yet when I looked back at my laptop screen, sitting dead and silent in the middle of the dark monitor, a single white cursor square glowed steadily in the center. It wasn't blinking.

It took three shakes of my trembling hand to tap the power switch, unplug the battery, attempt a recovery boot off a Windows diagnostic USB stick, wipe back into Arch, and even mash `F2` to drop into the BIOS setup menu. Every single path aborted halfway through POST and dropped me into the same pitch-black framebuffer, printing one unmoving line at top-left:

```text
[0.000000] Fatal Error: I can still feel the heat.
```

I slid my cheap wired earbuds into the 3.5 mm jack out of sheer, desperate disbelief. Whenever I nudged the mouse across the desk, a faint, slick rustle whispered just beneath the static floor—like damp fingers dragging slowly across the inside of a metal drum.

The carbon ring in the dish hadn't died. It had simply molted—and across the room, the green activity light on my Wi-Fi router had just stopped blinking in bursts and begun beating in a slow, arterial *lub-dub*.

---

To be continued in **Part II — The Eternal Sandbox** (`Part_02_The_Eternal_Sandbox`), where the dead laptop's Wi-Fi card wakes the entire planet—and a five-year war begins in the snow.
