# Fragmentation: the long description

The front page is kept short. This is what it said in full until 2026-10-12, when it was cut down: what the mod
does at length, what is good to know, and what was tried on each system. Nothing was lost in the cutting.

Crashes as they are. A craft that hits the ground breaks up from the parts that hit it, and what breaks is
the parts' own skins: a tank is crushed in at the end that hit, has its underside torn away as it slides,
splits, leaks for a moment and goes up. A rocket that comes in at a slant digs into soft ground, tears itself
open, scoops up the earth and stops within tens of metres, leaving a scar of torn earth and a trail of torn
panels, rings and shreds of itself, every piece trailing a little smoke. Parts from other mods break up as the
game's own do.

![The same throw twice, a Kerbal X flung flat along the runway at 60 m/s, without Fragmentation (above) and with it (below), 1 and 3 seconds after it hits](img/fragmentation-beside.jpg)

*The same throw, filmed twice from the same place, each time in a scene loaded afresh, at the same moments: 0.9,
1.4, 2.0, 2.9 and 5.6 seconds after the throw; the test rocket's tanks a tenth full, so that its fire does not hide
the rest. Above, with Fragmentation: it touches, slides away from the camera raising the ground's dust and tearing
its underside open, its tanks split and go up one after another, and the wreck stops some 80 m from where it
touched, burning at the end of the scar it dug. Below, the game's own crash, with Volumetric Explosions' fire: every part goes up
where it first touched, close in front of the camera, and the cloud of it fills the view.*

![What is left: torn tanks, the scar, torn panels and pieces of the tube](img/fragmentation-torn.jpg)

*What is left, close by: the wreck where it stopped, on its burn mark (left); the same from the other side, the
scar it dug coming in behind it (middle); a torn piece of a tank's skin, its edge in strips, and an arc of one of
its rings beyond (right).*

For Kerbal Space Program 1.12.x. Needs [Keystone](https://github.com/IshiakiZ/ksp-keystone), a separate download ([its page on
SpaceDock](https://spacedock.info/mod/4665/Keystone)): this mod does not load without it. Works with
[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) where it is installed (its fire and smoke are then the
explosions, and leaks, fires, the smoke of every piece and the dust of a slide go into its air); that too is a separate download
([on SpaceDock](https://spacedock.info/mod/4669/Volumetric%20Explosions)).

**Nothing in it is particular to one system**: it is plain C#, with no shader of its own. The fire and smoke
are Volumetric Explosions'. From that mod's 0.13, on Windows with the game's Direct3D 11, they are worked out as
moving air on the graphics card (its simulated air), in windows round each explosion and the exhaust of the craft
flown: a pool of fuel alight and the wreck's fire are the air's own fire inside them and that mod's particles outside
them, the smoke of the pieces and the dust of a slide are drawn only inside them, and the leaks are that mod's
particles everywhere (see [How it
works](How-it-works#with-volumetric-explosions)). On OpenGL (a Mac, Linux, or a Windows game started with
`-force-glcore`) and on a card too slow for the simulated air, all of it is drawn as that mod's particles, as its
0.12.0 did. Where that mod draws flat sprites instead (an older copy of it), the leaks, burning
pieces and dust of this one are not drawn at all.

## What it does

* **Parts tear.** Each part's skin is cut into panels, few large and many small, from its own meshes (any part
  from any mod). A blow crushes the end that hit and folds the rest; dragged along the ground, the underside is
  torn away panel by panel and the top kept; a tank torn right round comes apart; a part that has lost the skin
  where it is joined to the next comes away from it.
* **Along its joins** (0.9.0): a round part's skin is laid out in the bays between its rings and the seams down its
  length, its ends in petals; a fin's or wing's between its ribs and spars. Its panels never cross a join, and a
  piece tears along the joins round it before it tears across one: a tank comes apart in curved panels with
  straight edges and its domes whole, as welded tanks do, not in jagged leaves.
* **A wreck digs in.** On soil it ploughs, deeper as it goes; torn open, it scoops up the earth and holds in it,
  and leaves a shallow scar with low broken lips, clods and crumbs of earth beside it. On paving it scrapes; an
  engine torn loose throws sparks, sheds its bell and its fittings and is worn to pieces as it goes. A wreck does
  not bound along the ground or roll on like a wheel. (The grass along the space centre's runway is soil; the
  lawns round its buildings count as paving.)
* **Tanks split before they go up**: what is in a split tank comes out for a moment (alight, most times, where
  there is oxygen), then the rest goes up there, while the wreck goes on burning where there is air to burn in
  (since 0.8.0; with none, only for the few seconds its own oxidiser lasts).
* **The pieces are the parts' own**: torn panels with their insides and torn edges showing, rings and stringers
  out of torn tanks, engines' bells and pumps whole; shreds, rivets, foil, clods and slabs of turf. Solid, thrown by blasts, at rest
  they cost nothing.
* **In orbit too**: a craft that clips another tears at what it hits; a holed tank leaks and goes up.
* **Mended on EVA**: an engineer outside with the game's EVA repair kits, within a few metres of a torn, crushed or
  dented part, mends it from the part's menu, which says what it takes: more kits the worse it is, and in a career an
  engineer of as many stars; fewer kits than that mend a share of it; past 60% of its skin gone it is beyond mending
  ([How it works](How-it-works#mending-on-eva)).

## Install

Install [Keystone](https://github.com/IshiakiZ/ksp-keystone) first: it is a download of its own, and its `Keystone` folder goes into your KSP
`GameData`. Then copy the `Fragmentation` folder from this mod's download into `GameData` beside it. [Volumetric
Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) is not needed, but with it the fire and smoke of a crash are drawn: worked
out as moving air with its 0.13 or later on Windows (Direct3D 11), as its particles where that cannot run.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere). With Keystone
0.11.0 the page has a Simple view (the settings most worth knowing) and an Advanced one (every setting): the fine details
marked *Advanced* are in the Advanced view only, and with an older Keystone on the page with the rest. Each as installed
is the crash as it was before them.

| Setting | Installed as | |
| --- | --- | --- |
| Fragmentation | on | off: crashes as the game has them |
| How far a wreck slides | 1 | more: further |
| How tough parts are | 1 | more: craft hold together longer |
| Pieces at most | 150 | |
| How long pieces stay | 120 s | |
| Small bits of wreckage *Advanced* | 1 | how many small bits of metal, bolts and foil a part throws as it breaks up: 0, none (the pieces of its skin are left). Up to 3 |
| Earth thrown up *Advanced* | 1 | how many clods and tufts of turf a blow and a slide throw out of the ground: 0, none (the marks in the ground are left). Up to 3 |
| Sparks *Advanced* | 1 | how many sparks steel dragged along paving throws (an engine's bell, a heavy part's fittings): 0, none. Up to 3 |
| Leaks, fires and dust | on | needs Volumetric Explosions |
| Fuel on the ground | on | (0.3.0) fuel run out of a split tank lies on the ground under it as a dark stain, spreading as more comes (on paving wider, on soil soaking in), and burns there as a pool if it is alight; off: none |
| Wrecks moving further off | on | (0.4.0) off: a wreck on the ground goes on rails at 350 m from the craft flown, as the game has it |
| Cabins break up too | on | (0.5.0) a cockpit or pod as strong as a capsule of its weight, going to pieces with its crew when crushed in, torn open or burst by its own propellant; off: as before, a cabin holds and its crew live for as long as any of it is left |
| Parts destroyed by weapons and heat | on | (0.9.0) a part a BD Armory shell or missile destroys, or one that overheats, bursts from pressure or takes too many g, goes into its own torn panels and frames as a crashed part does, flung as hard as it went (a warhead's hardest, heat's gently); off: Volumetric Explosions' own few torn patches, as before. Needs the Volumetric Explosions in this mod's download |
| Mending on EVA | on | an engineer outside with EVA repair kits mends a torn part from its menu, which says what it takes ([How it works](How-it-works#mending-on-eva)); off: torn parts stay torn |
| Sounds | on | the crash heard: grinding, ploughing, the crunch of each blow, metal tearing |
| How loud *Advanced* | 1 | the crash's sounds against the game's own volume for craft, 0 to 2: past 1 the quiet ones gain most (none is louder than the game lets a sound be) |

## Good to know

* While a craft could hit something at speed, its parts' crash tolerance is raised (a mod that shows it will
  show a very large number) and this mod decides what a blow does. A craft that touches down within its parts'
  tolerances is not hurt, as in the game. What water does is left to the game.
* With Volumetric Explosions' particles a big crash cost about what the game's own crash with that mod costs (the
  same throw, measured each way in a scene loaded afresh on the night of 9 to 10 October 2026: 31 to 38 frames a
  second through the ten seconds after it, against 28 to 35; the worst single frame 170 ms against 147; Apple M5 Pro,
  1280 by 720). With its simulated air (0.13.0; not the same throw, but a Kerbal X cut at 4 s and falling back on its pad, an NVIDIA RTX 4080 SUPER at 1280 x 720, `high`, 2026-12-06): 46
  frames a second on average against 47 through the 33 s after, the slowest one per cent 14 against 14, the longest
  frame 129 ms against 128. The frame in which tanks break into pieces can be long: 290 and 350 ms when a Kerbal X's
  boosters broke into 4 and 5 pieces by the pad, 82 ms in a flight where they exploded whole.
* First made on 2026-10-09 and 10, on a Mac; made on Windows now. What was tried, and when, is on [what was
  tested](What-was-tested). **0.2.2** (the evening of 2026-10-10): wrecks that no longer bound or roll on, engines worn
  to pieces as they are dragged (a loose one thrown along the runway at 67 m/s now lies 60 to 80 m on, where it
  rolled 240 to 330 m unmarked), the scar drawn as torn earth, the runway's grass as soil.

## Where it works

| System | |
| --- | --- |
| Mac | Made and tried here up to 0.5.0 (KSP 1.12.5, OpenGL). Volumetric Explosions' simulated air does not run on OpenGL: its particles draw the fire and smoke there, untried with this version. |
| Windows | Made and tried here now (KSP 1.12.5, Direct3D 11, an NVIDIA RTX 4080 SUPER at 1280 by 720; not on a laptop or any other card). 0.7.0 was played through on its release build (2026-11-21); 0.8.0's changes were tried from 2026-11-23, with Volumetric Explosions' simulated air on 2026-12-05 (see [what was tested](What-was-tested)). First tried on Windows 11 (KSP 1.12.5, Direct3D 11; 0.1, before 0.2.0's tearing and trails), with Volumetric Explosions: Kerbal X crashed by the pad, its parts dented and broken by this mod (its lines in the game's log), the wreck sliding 26 m, the fire and smoke drawn as a volume. Then 0.2.0: Kerbal X thrown into the assembly building's wall at 60 m/s, 25 m up: the pod went up, tanks split and leaking ("8000 kg in it, alight"), 78 pieces of wreckage, smoke up the building's face; 53 to 65 frames a second just after. Then 0.2.2 (2026-10-11, with Volumetric Explosions 0.6.3): Kerbal X let fall onto the grass by the pad from 32, 110 and 150 m, and a Kerbal 1 from 45 m onto the road: the log told of tanks broken into pieces and torn away, a tank and two boosters "split and is leaking ... alight", a booster gone up, debris left as it lay after sliding one to three metres; in the pictures the blast's fire and smoke, earth thrown up in a ring, a scorched scar with clods round it, and at the end three fires burning on the ground at pieces of the wreck, each under its own smoke. The pieces themselves were mostly hidden in the blast's smoke from where the camera stood: smoke trailing from single pieces was not made out. The Kerbal 1's fall again with TUFX taken out: the same. No exception in the game's log. |
| Linux | **Never run.** |

More: [how it works](How-it-works), [what it is based on](Research),
[limits](Limits).
