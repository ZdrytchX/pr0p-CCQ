# pr0p-CCQ
CrapShack's Custom Quads - Made using [x3kim's garage tool](https://eco-pr0p.x3kim.de/garage/) for VTX_SLAYER's [pr0p.dev](https://pr0p.dev/), an FPV drone racing game which runs on SimITL, a Betaflight SITL wrapper so they should also work with [hammerill's LibFPV](https://github.com/hammerill/libfpv) for the time being. As far as I know, [some](https://github.com/hammerill/libfpv/commit/a55b53f7b3ac477fa91e3df0a06875764069404b) of my drone configurations have already been incorporated to their fork

To install for pr0p, download the config folder and dump under `%localappdata%low\LocalLow\sigsegowl\pr0p\config` if on windows. For libfpv extract the contents out of the config folder and place the subfolders under `%APPDATA%\libfpv\presets`

# List of Quads:

## Fluid75
- Literally an air 75ii with 25000kv rcinpower motors. Flight model still needs further tuning but its 90% there
## Jankstein 4" and 3.5"
- My 3.5" build fitted with both 3.5" and 4" props running on T-motor It's 1604.5 with CNHL 4S 1100mah black v2 packs. It features an aerodynamic turtle fin that helps it turn and increases frontal drag a litle at low angles but not at high angles. SimITL does not have the aerodynamic features to support this yet.
## Scythe with 16mm FPVCycle 41000kv
- It's loosely based on a real drone by [RecursionLabs](https://www.youtube.com/@RecursionLabs) (no longer active in FPV hobby/creator space afaik) except its been retrofitted with 41kkv motors, which ironically outweighs most of the benefits of the original build (which was around 145g iirc). I probably should get around to renaming them to change the identity of components to fictional names some time soon
## SupaW Hoop 80
- This is the new build added to this pack. Its essentially a BetaFPV Meteor 75 ii pro with rcinpower 1003 22kkv motors and carbon plate reinforcements. Very much WIP and unsure how the real thing will turn out.

## Changelog:
2026-11-22
Added a 80mm "superwhoop" based on a future build I'll be doing, which uses a meteor 75ii frame combined with carbon plate reinforcement and arguably oversized 1003 motors for the extra power and efficiency required to min-max the most out of betafpv's 680mah battery for the purpose of outdoor racing with minimal changes. I estimate around 47 seconds full throttle flight time for the real build and around 8.5 T:W so this simulation version should come pretty closely although because I don't have it built yet, I don't have the drag profiles set up so I made an educated guess based on my air 75ii and my gen meteor 75pro

### Known problems:

- Most configs underdraw current in a hover. This is a limitation of pr0p at the moment
- Most configs draw too much current at the end of a pack and sag too little at the start. Ditto
- Horizontal axis drag feels too little at high throttle. There currently is no body lift effects right now, so ditto
