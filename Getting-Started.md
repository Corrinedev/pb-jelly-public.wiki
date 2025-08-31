# Pointblank: Jelly – Setup Guide

This guide will help you set up a development environment for editing and testing **Pointblank** JSON definition files, and developing your own content pack.

---

## 1. Prerequisites

Before starting, make sure you have:

- **Minecraft + Preferred Loader** (installed with Pointblank)
- A **text editor or IDE** (recommended: [Sublime Text](sublimetext.com) or [VS Code](https://code.visualstudio.com/))
- [BlockBench](blockbench.net) (For creating Geckolib models)
- [Git](https://git-scm.com/) (optional, for version control)

---

## 2. Setup the Folder

1. Navigate to your Minecraft `root` folder, it should contain a mods folder, options.txt, etc:
  
  ```
  (Vanilla Launcher) .minecraft/
  (ATLauncher) Instances/(instance name)/
  ```
  
2. Locate the `pointblank` folder, this is where you will put your content pack folder.
3. Inside, create a new folder with the name of your content pack, best practices are to keep it lowercase and without spaces, although it shouldn't really matter.
  
  ```
  (root)/pointblank/{content_pack}/
  ```
  

---

## 3. Editor Setup (VS Code)

1. Open VS Code.
2. Install the following extensions:
  - **JSON Language Features** (built-in)
  - [Prettier – Code Formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) (optional)
  - [Minecraft JSON Schemas](https://marketplace.visualstudio.com/items?itemName=SPGoding.datapack-language-server) (optional but helpful)
3. Open the `pointblank/{content_pack}/` folder in VS Code.

---

## 4. Editing JSON Gun Files

- Each gun is defined by a JSON file.
- Example JSON file (not a full gun file):

```
{
  "name": "ak47",
  "maxAmmoCapacity": 30,
  "damage": 5.0,
  "rpm": 600,
  "compatibleAmmo": "ammo762",
  "fireModes": ["SINGLE", "AUTO"]
}
```

- Modify values (e.g., damage, rpm, ammoType) as needed.
- Keep consistent formatting — run **Prettier** or the built-in JSON formatter.

---

## 5. Testing Changes

1. Save your modified JSON file.
2. Launch Minecraft with the Pointblank mod installed.
3. Enter a test world and verify the changes (ammo capacity, damage, fire rate, etc.).
4. If something breaks:
  - Check the game logs (`{root}/logs/latest.log`)
  - Validate your JSON file at [https://jsonlint.com](https://jsonlint.com)

---

## 6. Tips

- **Version Control**: Use Git to track changes to JSON definitions.
- **Backups**: Keep a copy of working configurations before making big changes.
- **Experiment**: Tweak values gradually and test in-game.

---

## 7. Useful Resources

- [VS Code Download](https://code.visualstudio.com/)
- [Pointblank: Jelly Discord (for help)](discord.gg/ddk2ruq5rC)
- [JSONLint Validator](https://jsonlint.com)

---

You’re now ready to develop a Pointblank content pack!