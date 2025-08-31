# Core Concepts

Pointblank’s gun system is entirely data-driven. Guns are defined with **JSON files** that describe their stats, animations, attachments, and special behavior. This page explains the core concepts, basics of the `features` system, supported conditions, and includes a key reference.

If you are ever stuck, referencing the default content pack is the best way to progress, as well as asking the Pointblank: Jelly Discord.

---

## 1. Basic Structure

Every gun JSON has the following parts:

- **Metadata** – name, type, ammo, fire modes, base stats.
- **Attachments** – what can be equipped.
- **Recoil** – values affecting gameplay feel.
- **Animations** – draw, inspect, reload, etc.
- **Effects** – gameplay/visual effects (tracers, particles).
- **Features** – modular behavior (muzzle flashes, aiming, sound overrides, visibility).
- **Conditions** – logic used to activate or disable features/animations.

---

## 2. Key JSON Fields

| Key | Type | Description | Example |
| --- | --- | --- | --- |
| `name` | string | Internal ID for the gun. | `"g3"` |
| `type` | string | Always `"Gun"`. | `"Gun"` |
| `maxAmmoCapacity` | int | Maximum magazine size. | `30` |
| `maxAmmoPerReloadIteration` | int (optional) | Max rounds per reload step (used by shotguns). | `1` |
| `compatibleAmmo` | array[string] | List of compatible ammo IDs. | `["ammo762x51", "ammocreative"]` |
| `damage` | float | Base damage per shot. | `9.0` |
| `rpm` | int | Fire rate in rounds per minute. | `600` |
| `pelletCount` | int (optional) | Number of projectiles fired per shot (shotguns). | `12` |
| `pelletSpread` | float (optional) | Spread factor for pellets. | `0.05` |
| `fireModes` | array[string] | Allowed fire modes. | `["SINGLE","AUTO"]` |
| `fireSound` | string | Sound key when firing. | `"g3"` |
| `animationType` | string | Animation set base (`rifle`, `pistol`, `shotgun`, etc.). | `"rifle"` |
| `defaultAttachments` | array[string] | Attachments the gun starts with. | `["drake_scope"]` |
| `compatibleAttachments` | array[string] | List of specific compatible attachments. | `["cantedrail"]` |
| `compatibleAttachmentGroups` | array[string] | Groups of attachments (e.g. all scopes). | `["snipers_sights"]` |
| `gunRecoilInitialAmplitude` | float | Recoil strength of the first shot. | `1.3` |
| `shakeRecoilAmplitude` | float | Screen shake amplitude. | `0.65` |
| `shakeRecoilSpeed` | float | Speed of screen shake. | `3.5` |
| `viewRecoilAmplitude` | float | Camera kick when firing. | `8.0` |
| `drawAnimations` | array[obj] | Animations played on weapon draw. | see below |
| `inspectAnimations` | array[obj] | Animations played when inspecting. | see below |
| `phasedReloads` | array[obj] | Multi-step reload definitions with conditions. | see below |
| `effects` | array[obj] | Extra gameplay/visual effects (e.g. tracers). | see below |
| `features` | array[obj] | Modular feature definitions (muzzle flash, aiming, etc.). | see below |
| `glowingParts` | array[obj] | Defines glowing model parts. | `[{ "name": "glowy_new6" }]` |

---

## 3. Features System

Features are modular behavior units. Each has a `type`, optional `condition`, and parameters.

### Common Features

- **MuzzleFlash** – Spawns a muzzle flash effect while firing.
- **Aiming** – Defines zoom multiplier when aiming down sights.
- **PartVisibility** – Shows/hides parts of the model depending on attachments.
- **Sound** – Overrides firing sounds (e.g., suppressed version).

---

## 4. Conditions System

Conditions determine **when** an animation, effect, or feature is active. They are boolean expressions built from JSON.

### Logical Operators

- **`allOf`** – all conditions must be true.
- **`anyOf`** – at least one must be true.
- **`not`** – negates another condition.

### Special Primitives

- **`"random"`** – randomly true/false.

### Attachment-based Conditions

- `hasAttachment` – True if the specified attachment is equipped.
- `doesNotHaveAttachment` – Inverse.
- `hasAttachmentAtPathPrefix` – Matches attachments by path prefix.
- `doesNotHaveAttachmentAtPathPrefix` – Inverse.
- `hasAttachmentGroup` – True if the player has any attachment in the group.
- `doesNotHaveAttachmentGroup` – Inverse.
- `hasAttachmentInCategory` – True if the gun has an attachment in a specific category.
- `doesNotHaveAttachmentInCategory` – Inverse.

### Fire Mode Conditions

- `selectedFireMode` – True if the given fire mode is active.
- `unselectedFireMode` – True if the given fire mode is *not* active.

### Player / State Conditions

- `isGunInHands` – True if the player is holding the gun.
- `isGunOnGround` – True if the gun is not held (dropped).
- `isUsingDefaultMuzzle` – True if no muzzle device is attached.
- `aiming` – True if aiming down sights.
- `onEmptyReload` – True if reloading from empty.
- `ammoCount` – Matches if the gun has the specified ammo count.

---

## 5. Animations & Reload Phases

Animations are declared with:

- **phase** – PREPARING / RELOADING / COMPLETETING.
- **condition** – Determines when to use this animation.
- **duration** – Time in ms.
- **animation** – Animation resource path.

Shotguns use `reloadIterationIndex` to define per-shell reload steps.

---

## 6. Shortened Example: Ballista

```json
{
  "name": "ballista",
  "damage": 28.0,
  "rpm": 56,
  "fireModes": ["SINGLE"],
  "features": [
    {
      "type": "MuzzleFlash",
      "effects": [{ "phase": "firing", "name": "muzzle_flash_big_ex" }],
      "condition": { "allOf": [{ "doesNotHaveAttachmentGroup": "rf_suppressors" }] }
    },
    {
      "type": "Aiming",
      "zoom": 0.25,
      "condition": { "allOf": [{ "doesNotHaveAttachmentGroup": "snipers_sights" }] }
    }
  ]
}
```

---

## 7. Condition Keys

| Condition Key | Description | Example |
| --- | --- | --- |
| `allOf` | All conditions must be true. | `{ "allOf": [ {...}, {...} ] }` |
| `anyOf` | At least one must be true. | `{ "anyOf": [ {...}, {...} ] }` |
| `not` | Negates a condition. | `{ "not": { "aiming": true } }` |
| `hasAttachment` | Checks if a specific attachment is present. | `{ "hasAttachment": "m203launcher" }` |
| `doesNotHaveAttachment` | True if attachment is missing. | `{ "doesNotHaveAttachment": "sg_suppressor" }` |
| `hasAttachmentAtPathPrefix` | Checks attachments by path prefix. | `{ "hasAttachmentAtPathPrefix": "rail_" }` |
| `doesNotHaveAttachmentAtPathPrefix` | Inverse of above. |     |
| `hasAttachmentGroup` | Checks for membership in an attachment group. | `{ "hasAttachmentGroup": "snipers_sights" }` |
| `doesNotHaveAttachmentGroup` | Inverse. | `{ "doesNotHaveAttachmentGroup": "rf_suppressors" }` |
| `hasAttachmentInCategory` | True if the gun has an attachment in a category. | `{ "hasAttachmentInCategory": "optic" }` |
| `doesNotHaveAttachmentInCategory` | Inverse. |     |
| `selectedFireMode` | True if a given fire mode is active. | `{ "selectedFireMode": "shotgun" }` |
| `unselectedFireMode` | True if a given fire mode is *not* active. | `{ "unselectedFireMode": "grenade_launcher" }` |
| `isGunInHands` | True if held by the player. | `{ "isGunInHands": true }` |
| `isGunOnGround` | True if dropped. | `{ "isGunOnGround": true }` |
| `isUsingDefaultMuzzle` | True if no muzzle attachment. | `{ "isUsingDefaultMuzzle": true }` |
| `aiming` | True if player is aiming down sights. | `{ "aiming": true }` |
| `onEmptyReload` | True if mag is empty. | `{ "onEmptyReload": true }` |
| `ammoCount` | Matches exact ammo count. | `{ "ammoCount": 0 }` |

---