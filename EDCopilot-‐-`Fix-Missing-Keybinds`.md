# Elite Dangerous Keybind Setup (EDCoPilot)
## Fixing “Missing Keybinds”

This guide explains how to set up **Elite Dangerous keybinds** so **EDCoPilot** can detect and use them, and how to fix the common **“Missing Keybinds”** warning.

---

## 🚨 Missing Keybinds in EDCoPilot – How to Fix

If **EDCoPilot reports missing keybinds**, but you are certain they are set correctly in-game, this is almost always caused by **how the bind is mapped**, not whether it exists.

EDCoPilot **does not read mouse or controller input** — it **emulates keyboard presses**, so **every required action must be bound to a keyboard key**.

Follow the steps below carefully.

---

## ✅ Step 1: Ensure the Bind Uses a Keyboard Key

1. Open **Elite Dangerous**
2. Go to **Options → Controls**
3. Find the action EDCoPilot reports as missing
4. Check **both Primary and Secondary binds**

### ✔ Correct
- Primary or Secondary bind is a **keyboard key** (e.g. `K`, `L`, `NUMPAD 5`, etc.)

### ❌ Incorrect (EDCoPilot will ignore these)
- Mouse buttons
- Joystick / HOTAS buttons
- Controller buttons

> **Important:** At least **ONE bind** (Primary or Secondary) must be a **keyboard key**.

💡 **Tip:** You can keep your HOTAS or controller bind — just add a **keyboard key as the Secondary bind**.

---

## ✅ Step 2: Use the SAME Keybind Preset Everywhere

Elite Dangerous allows **different keybind presets** for different gameplay modes:

- General
- Ship
- SRV
- On Foot

If these use **different presets**, EDCoPilot may not know which one to read and will report missing binds.

### Fix

1. Go to **Options → Controls**
2. In each section:
   - **General**
   - **Ship**
   - **SRV**
   - **On Foot**
3. Set **all four** to use the **same preset**

### ✔ Recommended
- `Custom`
- or your own named preset (e.g. `EDCoPilot`)

### ❌ Avoid
- Mixing presets (e.g. `Custom` for Ship, `Keyboard & Mouse` for On Foot)

---

## ✅ Step 3: Restart Elite Dangerous

After making changes:

1. **Exit Elite Dangerous completely**
2. Restart the game
3. Launch EDCoPilot again

This ensures the updated `.binds` file is reloaded correctly.

---

## 🧠 Why This Happens (Quick Explanation)

- EDCoPilot parses the Elite Dangerous `.binds` XML files
- It only understands **keyboard-based inputs**
- Mouse / controller-only mappings are ignored
- Multiple control schemas cause ambiguity when parsing

This is expected behaviour and not a bug.

---

## ✅ Quick Checklist

Before reporting missing keybinds, confirm:

- [ ] The action has a **keyboard key assigned**
- [ ] The key is **Primary or Secondary**
- [ ] All control modes use the **same preset**
- [ ] The game was **restarted after changes**
- [ ] EDCoPilot was started **after Elite loaded**

