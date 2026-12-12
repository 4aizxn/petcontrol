# Pet Control (Fabric, Minecraft 26.3)

**Status: source only. It has NOT been compiled or tested.**

## Build
Cloud: push this folder to a GitHub repository, open Actions > build, and download `petcontrol-jar`.
Local: install JDK 25 and Gradle 9.6.1, then run `gradle build`. The jar is in `build/libs/`.

## Install
1. Back up your world.
2. Install Fabric Loader 0.19.5+ for Minecraft 26.3.
3. Put Fabric API (0.169.0+26.3) and the built jar in `.minecraft/mods`.

## Use
- Sneak + right-click your tamed pet while holding a stick.
- `/pets` opens the list of pets you have opened this way at least once.
- Follow keeps the pet standing and following. Stay holds it. Vanilla restores normal movement.
- Passive blocks targeting and damage caused by the pet. Normal restores vanilla combat.

## Limits
- Pets work with the mod only if the game records you as owner (camels have no owner).
- A parrot on your shoulder cannot be managed until it gets off.
- Unloaded pets are found by loading their last known chunk.
- A crash during that search could leave the chunk force-loaded (`/forceload query`).
- Follow does not cross dimensions; use Teleport.

## Test checklist
- [ ] Wolf, cat, parrot, horse, donkey, mule, llama, nautilus
- [ ] Teleport while sitting; near lava; from far away
- [ ] Rename, Follow, Stay, Passive, then restart the world and check each
- [ ] Normal mode: wolf defends you again
