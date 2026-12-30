# Vagrant Story: Redone

AI-directed by Retch

![Vagrant Story: Redone in action](screenshots/redone.gif)

A rebalance patch for **Vagrant Story** (PS1, USA, SLUS-01040). Fairer damage, less menu time and less grinding, in the same game. The story is unchanged, and so are enemies, apart from the MP of some spellcasters.

## New in v1.3: weapon training

- Training a weapon against one enemy class can lower the next two classes again, but at half the original speed
- Training never pushes a class below 0, so a weapon no longer turns bad against other foes
- v1.0 to v1.2 removed this loss completely, which made one weapon for everything almost twice as fast to build
- Armor and shields follow the same rule
- The training already on your weapons is kept; saves from v1.2 load in v1.3

## Added in v1.2: easier early magic

- Solid Shock, Lightning Bolt, Fireball, Vulcan Lance and Aqua Blast cost 15 MP (was 25)
- Spirit Surge and Dark Chant cost 18 MP (was 28)
- Grimoires for the basic attack spells drop four times as often from Ghosts, Zombie Mages, Dark Eyes and Wraiths: 12.5% (was 3.1%)
- Enemies that share these spells have less MP, so most still get the same number of casts; the Liches and a few late casters can get a few more
- Spell damage is unchanged

![The basic attack spells now cost 15 MP](screenshots/early_magic.png)

## Added in v1.1

- Beat the same foe in the same room again and its worn gear drops more often, up to 5x the normal chance on the 9th kill
- Every foe is counted on its own; other kills in between do not reset it
- The rarest gear drops are up from about 1-2% to 3.1%
- Combining Damascus with a lesser metal keeps the Damascus, for blades of the same type, armor for the same body part and shields
- All other recipes are unchanged

The kill count is not stored in your save. Saves from older versions should work; patch the original disc, not an older version of this hack.

![The drop bonus in the Quick Manual](screenshots/repeat_drops.png)

## Combat

- Ashley's weapon hits do at least 11-15 damage, up from 1-5; enemies hit as hard as before
- The right weapon still matters: the wrong one takes about twice as many attacks on a typical boss, by simulation
- 13 bosses have one weaker body part, for the right weapon
- Break Arts cost less HP, hit a little harder and need fewer kills to learn
- RISK falls twice as fast with the weapon drawn
- Training a weapon against one enemy class lowers other classes at half speed and never below 0

## Magic and Teleport

- Teleport costs no MP and works anywhere once the room is clear
- Analyze costs 2 MP and always hits
- Ordinary enemies show their weak points from the start; bosses still need Analyze
- Big Warlock spells cost less MP
- The Manabreaker gem no longer blocks Ashley's own healing and support spells

## Comfort

- 8 weapon slots: hold L2 + R2, then press a face button or the D-pad
- Cross confirms, Circle cancels, and the camera works on the right stick
- Move Ashley with the left stick or the D-pad, as in the original
- Puzzle Mode starts Off, so solved cube rooms stay solved
- The Container opens without the yes/no question
- The in-game Quick Manual shows the new buttons and explains damage, weak points and RISK

The weapon slots, buttons and camera come from eremtsov's QoL mod v3.1, included in full.

## Screenshots

| | |
|---|---|
| ![Title screen](screenshots/title.png) | ![Fighting in the wine cellar](screenshots/wine_cellar.png) |
| ![Picking a body part](screenshots/targeting.png) | ![Chaining attacks](screenshots/chain.png) |
| ![Teleport for 0 MP](screenshots/teleport.png) | ![The updated Quick Manual](screenshots/quick_manual.png) |
| ![An early boss](screenshots/golem.png) | ![A longer chain](screenshots/sanctum.png) |
| ![Fighting a Lizardman](screenshots/lizardman.png) | ![A pack of wolves](screenshots/wolves.png) |
| ![In the Catacombs](screenshots/catacombs.png) | ![The Container](screenshots/container.png) |

## Install

1) Download the zip from the [latest release](../../releases/latest)
2) Apply `Vagrant_Story_Redone_v1.3.bps` to your own Vagrant Story (USA) `.bin` with [Flips](https://github.com/Alcaro/Flips)
3) Name the result `Vagrant_Story_Redone_v1.3.bin` and keep it next to the `.cue`

| File | SHA-1 |
|---|---|
| Original USA `.bin` | `38C63DB6C49A06B91D87CD5A4E31B1EC68FE212C` |
| Patched `.bin` | `EE9996C0419BC5A2B965BC8DBB40ADA53210F966` |

Saves from the original game should work, but back up your memory card first. Emulator savestates do not carry over.

## Testing

Tested by script in emulators: every room with enemies, every Break Art, the damage code, Teleport, magic, repeat-kill drops, crafting, the ending and New Game+. It has not yet been played from start to end by hand, and it has not been tried on a real PS1. If a loading screen ever gets stuck, please open an issue and say which room you were in.

## Credits

- [eremtsov](https://github.com/eremtsov/rood-reverse): Vagrant Story QoL mod v3.1, included in full (CC0)
- [the_E_y_Es](https://vszenith.wordpress.com): Vagrant Story: Zenith, the inspiration for free Teleport, Analyze always hitting, fewer kills for Break Arts, the Manabreaker fix and better drops from repeat kills; no Zenith files are used
- [ChaoticBrave](https://github.com/ChaoticBrave/VagrantStoryRandomizer): Vagrant Story Randomizer, whose open source documents those fixes
- [ser-pounce and rood-reverse contributors](https://github.com/ser-pounce/rood-reverse): the Vagrant Story decompilation, used for research (CC0)
- Valendian, collinsmichael and JTilton: file format research and the GodHands editor
- Data Crystal contributors: RAM map and data notes
- Square: Vagrant Story

An unofficial fan patch, not affiliated with Square Enix. No game data, disc image or BIOS is included; you need your own copy of the game.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
