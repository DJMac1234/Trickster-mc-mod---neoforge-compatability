# Trickster-mc-mod---neoforge-compatability

THE ARS CASTING ZIP USES MY MOD ADDON TO ALLOW FOR TRICKSTER WAND TO USE ARS SPELLS. IN THAT MODPACK, THERE ARE A FEW OTHER ARS ADDONS AND GENERAL USE MODS

IN THAT MODPACK, ARS SPELL BOOKS AND ITEMS DISABLED TO SOELY RELY ON TRICKSTER.


Unofficial Sinytra Connector compatibility base instance for running Trickster 2.0.0-beta.60 on NeoForge 1.21.1.

This is a simple mod(pack - kinda) that I made in a couple of hours - with a lot of trial and error.
It uses the default Trickster dependencies from the Fabric versions.
These have been modified to work together with a bridge (Sinytra Connector) so that it works for NeoForge 1.21.1.

The whole point of this is to allow Trickster to be used in bigger modpacks that are made on NeoForge (like alongside Ars Nouveau).
Most of the modifications were just me deleting a random line in a class and then seeing if Minecraft didn't crash.

========================================
HOW TO INSTALL & USE
========================================
1. Open the CurseForge App (or Prism Launcher).
2. Click "Create Custom Profile" -> "Import" (or "Add Instance" -> "Import" in Prism) and select this .zip file.
3. Allocate at least 6 GB (6144 MB) of RAM to the profile before launching.
4. IMPORTANT: Do NOT click "Update All" on the mods in this profile! Updating owo-lib, Trickster, Accessories, or Sinytra Connector will overwrite the custom patches and cause the game to crash on startup.
5. If you want to add Trickster to your own existing NeoForge 1.21.1 modpack, copy the patched .jar files from this instance's "mods" folder into your other pack's "mods" folder (making sure not to include duplicate versions of owo-lib, Accessories, Curios, or Connector).

========================================
WHAT WAS MODIFIED
========================================
- owo-lib (0.13.0-alpha.15.1+1.21): Stripped incompatible Fabric-only mixins (RecipeManagerMixin, LanguageMixin, TranslationStorageMixin, TranslatableTextContentMixin, MinecraftClientMixin, and shader.GameRendererMixin) so Sinytra Connector can load it on NeoForge.
- Trickster (2.0.0-beta.60): Removed KeyBindingMixin and bypassed the ContextualKeyBinding cast in InputContext so client startup succeeds under Connector.
- jankson (1.2.2): Extracted and added a NeoForge lowcodefml manifest so Java's module layer resolves jankson_endec properly.

========================================
FULL CREDITS TO THE ORIGINAL MOD AUTHORS
========================================
- Trickster & Feyflower: enjarai (and contributors)
- owo-lib & Accessories: Wisp Forest (glisco, Blodhgarm, and contributors)
- Sinytra Connector & Forgified Fabric API: Sinytra (Su5eD and contributors)
- CICADA: enjarai
- Lithostitched: Apollo
- Curios API: TheIllusiveC4
- Jankson: Falkreon (blue.endless)
