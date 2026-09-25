# SF6 Costume Slot Loader Wiki

Welcome to the **SF6 Costume Slot Loader** Wiki.

The Costume Slot Loader is currently in **Pre-Release testing** with a small group of users.

The current Pre-Release build uses **manual mod installation only**.

> Future releases are planned to support standard mod packages such as Fluffy Mod Manager archives, ZIPs and PAKs.

---

# Installing Mods — Pre-Release

> These instructions apply to the current **Pre-Release** build only.

Costume mods currently need to be extracted manually into the Costume Slot Loader folders.

Navigate to:

```text
Street Fighter 6\reframework\costume_mods
```

Inside `costume_mods`, open the folder for the character you are installing the mod for.

Extract the mod into that character folder.

## Keep Each Mod in Its Own Folder

Keep each mod inside its own clearly named folder.

For example:

```text
reframework
└── costume_mods
    └── Yasmine
        └── Yasmine Grace Outfit C2
            └── natives
```

Do **not** place the contents of several mods directly into the same character folder.

Keeping every mod inside its own named folder prevents files from different mods becoming mixed together and also makes troubleshooting much easier.

The Costume Slot Loader log records the source folder used for each detected mod.

For example:

```text
slot esf033/010 (v09, Outfit V): 26 files
source: Yasmine/Yasmine Grace Outfit C2
```

This makes it much easier to identify exactly which mod is causing a problem.

---

# Compatibility List

See the **[Compatibility List](Compatibility-List)** for currently tested costume mods, known issues and compatibility status.

Compatibility is currently divided into:

- **Working 100%**
- **Working with Issues**
- **CMD Colour Issue**
- **UV / MDF / Texture Issue**
- **Not Working**

Additional information about individual mods and known problems should be added to the **Notes** column.

---

# Known Issues

The Costume Slot Loader is still in Pre-Release testing, so not every existing costume mod will work correctly.

If you encounter one of the following problems, please record the mod on the compatibility Google Sheet and include a link to the original mod.

---

## Character Fails to Load

### Status: **Not Working**

The selected character fails to load, or attempting to use the mod prevents other characters from loading afterwards.

If this happens:

1. Close **Street Fighter 6**.
2. Remove the affected mod from the Costume Slot Loader folder.
3. Add the mod to the compatibility Google Sheet.
4. Include a link to the original mod so it can be investigated.

---

## Character Loads With White Colours

### Status: **CMD Colour Issue**

The character loads and the game remains playable, but the costume appears white or is missing its intended material colours.

This happens when the mod is not correctly reading the **CMD colour table**.

The game will continue to run and other characters can still be loaded normally.

Mark these mods as:

**CMD Colour Issue**

Add any additional information to the **Notes** column.

---

## Textures Are Incorrect or Misaligned

### Status: **UV / MDF / Texture Issue**

The character loads and the game continues to run, but the costume textures do not appear correctly.

Examples include:

- Textures appearing on the wrong parts of the model.
- Incorrect UV alignment.
- Materials using the wrong texture.
- Parts of the costume displaying incorrect or corrupted textures.
- Texture or material assignments not matching the original mod.

Mark these mods as:

**UV / MDF / Texture Issue**

---

## Physics Are Incorrect

### Status: **Working with Issues**

The character and costume load successfully, but physics-driven parts of the costume do not behave correctly.

Examples include:

- Hair moving as one rigid object.
- Cloth no longer moving naturally.
- Skirts, straps or accessories remaining rigid.
- Other secondary-motion elements not behaving as intended.

The mod can still be used, so these should be marked as:

**Working with Issues**

Add a short description of the affected physics in the **Notes** column.