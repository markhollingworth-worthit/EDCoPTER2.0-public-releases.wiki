# Command Panels & Button Editor - User Guide

## Table of Contents
1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Command Panels](#command-panels)
4. [Button Editor](#button-editor)
5. [Advanced Features](#advanced-features)
6. [Tips & Tricks](#tips--tricks)
7. [Troubleshooting](#troubleshooting)

---

## Overview

EDCoPTER provides a fully customizable command panel system that allows you to create, arrange, and execute Elite Dangerous commands directly from your desktop application. The **Command Panels** display your buttons, while the **Button Editor** is where you configure how each button looks and what it does.

### Key Features

- **Multiple Panel Types**: Flight, Combat, SRV, On Foot, and Camera panels
- **Auto-Switching**: Panels automatically switch based on your in-game activity
- **Full Customization**: Edit every aspect of your buttons (appearance, commands, state reactions)
- **Rich Visuals**: Icons, images, colors, shapes, and special effects
- **State Reactions**: Buttons can change appearance based on game state (docked, overheating, etc.)
- **Persistent Layouts**: Your custom layouts are saved and restored across sessions

---

## Getting Started

### Accessing the Command Panel

1. **Look for the Grid Icon** in the header (left side of the search bar)
2. **Click to Open** - The command panel will display your current layout
3. **Select a Panel Type** - Use the panel selector to switch between Flight, Combat, SRV, On Foot, and Camera

### Your First Look

When you open a command panel, you'll see:
- A grid of customizable buttons
- Panel type indicator and current state
- Toolbar with editing options
- Your button layout displayed on the canvas

### Default Layouts

EDCoPTER comes with pre-configured layouts for each panel:

- **Flight Panel**: Landing Gear, Cargo Scoop, Lights, Flight Assist, Hardpoints, Throttle controls
- **Combat Panel**: Weapons, Targeting systems, heat management, and evasive maneuvers
- **SRV Panel**: Vehicle-specific controls for Surface Reconnaissance Vehicles
- **On Foot Panel**: Movement and interaction controls for Odyssey gameplay
- **Camera Panel**: Screenshot and free camera controls

---

## Command Panels

### Understanding Panel Types

EDCoPTER automatically manages five distinct command panels, each optimized for different gameplay modes:

| Panel | Use Case | Auto-Switch Trigger |
|-------|----------|-------------------|
| **Flight** | Flying your ship | In space or normal flight |
| **Combat** | Dogfighting | Hostile contact detected |
| **SRV** | Surface vehicle | SRV deployed |
| **On Foot** | Ground exploration | On foot in Odyssey |
| **Camera** | Photography | Free camera mode |

### Panel Switching

#### Manual Switching
1. Click the **panel type selector** in the toolbar
2. Choose from Flight, Combat, SRV, On Foot, or Camera
3. Your saved layout for that panel loads automatically

#### Automatic Switching
- EDCoPTER monitors your game state in real-time
- When you enter combat, the Combat panel activates
- When you deploy an SRV, the SRV panel appears
- When you exit, you return to the previous panel

**Note**: Auto-switch can be locked to prevent interruptions. Click the **Lock Icon** in the toolbar to toggle.

### Panel Features

#### Responsive Design
- Buttons scale to fit any screen size
- Touch-friendly on tablet displays
- Keyboard-accessible buttons

#### Background Customization
- Set custom background images for each panel
- Images persist per-panel
- Supports JPG, PNG, GIF, WebP, BMP, and SVG formats

#### Overheating & Fuel Scoop Indicators
- Visual indicator when your ship overheats
- Animation shows fuel scoop activity
- Can be toggled in settings

---

## Button Editor

### Opening the Button Editor

**To edit an existing button:**
1. Enable **Edit Mode** (click the Edit button in toolbar)
2. **Click the button** you want to edit
3. The editor dialog opens with the button's current configuration

**To create a new button:**
1. Enable **Edit Mode**
2. Click **+ Add Button** in the toolbar
3. Configure the new button in the editor dialog

### Tabs Overview

The Button Editor uses four main tabs to organize all settings:

#### **Basics Tab** (◉)
Configure the fundamental button properties:
- **Label**: The text displayed on the button
- **Command**: What the button does when clicked
- **Display Options**: Whether to show the label

#### **Style Tab** (🎨)
Customize the button's appearance:
- **Shape**: Rectangle, Rounded, Ellipse, or LCARS styles
- **Colors**: Pre-defined colors or custom colors
- **Visual Effects**: Bevel, glow, shadows, 3D effects, and more
- **Opacity & Size**: Adjust transparency and scale

#### **Advanced Tab** (⚡)
Fine-tune advanced features:
- **Icon Selection**: Choose from Elite Dangerous icons
- **Custom Images**: Upload background images
- **Sizing**: Precise width and height control
- **Border Settings**: Add and customize borders
- **Custom Colors**: Define exact RGB colors

#### **Actions Tab** (⟳)
Configure dynamic state reactions:
- **Enable State Reactions**: Make buttons react to game state
- **Active/Inactive States**: Different appearance based on conditions
- **State Overrides**: Change label, icon, or color when active

---

## Advanced Features

### Customizing Button Appearance

#### 1. **Icons**

Elite Dangerous has a rich set of icons available:

**To add an icon:**
1. Go to **Basic Tab** or **Advanced Tab**
2. Click **Select Icon**
3. Browse the icon picker
4. Click an icon to select it

**Icon Removal:**
- Icons are removed automatically when you select an image
- To remove an icon, unselect it and click outside the picker

#### 2. **Colors**

Choose from pre-defined colors or create custom colors:

**Pre-defined Colors:**
- Red, Blue, Orange, Gray
- LCARS styles: Blue, Orange, Purple, Peach, Yellow, Tan, Green

**Custom Colors:**
1. Select **Custom** from the color list
2. Click the color preview to open the color picker
3. Set background and text colors separately
4. Colors update in real-time

#### 3. **Shapes**

Different button shapes create visual variety:

| Shape | Appearance | Best For |
|-------|-----------|----------|
| **Rectangle** | Standard square/rectangular | General commands |
| **Rounded** | Rounded corners | Friendly appearance |
| **Ellipse** | Circular or oval | Icon-focused buttons |
| **LCARS Left** | Retro sci-fi design | Thematic aesthetic |
| **LCARS Right** | Mirrored LCARS | Balanced layouts |
| **LCARS Pill** | Pill-shaped LCARS | Labels + icons |

#### 4. **Visual Effects**

Add depth and polish to your buttons:

| Effect | Description |
|--------|------------|
| **None** | Clean, flat design |
| **Bevel** | Classic 3D beveled edges |
| **Bevel + Glow** | Beveled with outer glow |
| **Soft Edges** | Smooth, blurred edges |
| **Bevelled Text** | Text appears recessed |
| **Big Shadow** | Large drop shadow |
| **Inset** | Pressed/recessed look |
| **Raised 3D** | 3D raised effect |

### State Reactions

Buttons can dynamically change based on game state:

#### Setting Up State Reactions

1. Click the **Actions Tab** (⟳)
2. Check **Enable Dynamic State Reactions**
3. Select the **state flag** to monitor (Docked, Overheating, Landing Gear Down, etc.)
4. Configure **Active State** appearance:
   - Override label
   - Override icon
   - Override color
5. Configure **Inactive State** appearance (optional)

#### Available State Flags

- **Docked**: When docked at a station
- **Landing Gear Down**: When gear is extended
- **Cargo Scoop Open**: When scoop is deployed
- **Lights On**: When navigation lights active
- **Hard Points Deployed**: When weapons are out
- **FSD Charging**: When FSD is spooling
- **FSD Engaged**: When in hyperspace
- **Supercruise Active**: When in supercruise
- **Fuel Scoop Active**: When scooping fuel
- **In Combat**: When engaged in combat
- **Overheating**: When ship overheats
- **Shields Down**: When shields offline
- **Hull Damage**: When hull integrity low

#### Example: Landing Gear Button

**Inactive State** (Gear Up):
- Label: "GEAR"
- Color: Gray
- Icon: Landing gear icon

**Active State** (Gear Down):
- Label: "GEAR"
- Color: Orange (warning)
- Icon: Landing gear icon (highlighted)

When you extend the gear, the button automatically changes to orange.

### Custom Images

Add your own images as button backgrounds:

#### Uploading Images

1. Open **Button Editor** → **Advanced Tab**
2. Find **Background Image** section
3. Select **Custom Upload** from dropdown
4. Click **Upload New Image**
5. Choose image file (JPG, PNG, GIF, WebP, BMP, SVG)
6. Image appears on button immediately

#### Managing Images

**Browse Existing Images:**
1. Select **Custom Upload** from dropdown
2. Click **Browse Images (X)** where X is the count
3. Grid shows all uploaded images
4. Click to select, or trash icon to delete

**Image Tips:**
- Use high-contrast images for readability
- Smaller files load faster
- Test on your display for visibility
- Images can overlay with icons and text

#### Image Opacity

Control how transparent the image is:
1. Go to **Advanced Tab**
2. Find **Background Opacity** slider
3. Adjust from 0% (invisible) to 100% (opaque)
4. Lower opacity makes buttons more readable

### Button Sizing & Layout

#### Manual Positioning

**In Edit Mode:**
1. Click a button to select it
2. **Drag to move** - Click and hold to drag anywhere
3. **Resize** - Use the orange handle in bottom-right corner
4. **Snap to Grid** - Optional snapping in settings

#### Precise Control

**Via Button Editor:**
1. Open Button Editor
2. Go to **Advanced Tab**
3. Set exact **X, Y, Width, Height** values
4. Values are in pixels on the design canvas

#### Multi-Select & Group Dragging

**Select Multiple Buttons:**
1. Enable **Edit Mode**
2. Hold **Ctrl** and click buttons to add to selection
3. Click and drag to move all selected buttons together

**Deselect:**
- Click empty space
- Or Ctrl+click selected button again

---

## Tips & Tricks

### Best Practices

#### Organization
- **Group related commands**: Navigation buttons together, targeting separate
- **Use consistent colors**: Red for weapons, blue for navigation, orange for warning states
- **Arrange by frequency**: Most-used buttons in easy-to-reach locations

#### Readability
- **Keep labels short**: One or two words maximum
- **Use icons liberally**: Visually identify commands quickly
- **Sufficient contrast**: Light text on dark backgrounds, or vice versa
- **Test on your display**: Different monitors render colors differently

#### Performance
- **Large images impact performance**: Keep image file sizes under 500KB
- **Limit visual effects**: Multiple effects can slow rendering
- **Use icons over images** when possible: Lighter weight

### Workflow Tips

#### Rapid Button Creation
1. Copy an existing button's configuration
2. Paste and create new button
3. Only change the label and command
4. Much faster than starting from scratch

#### Testing Commands
1. Use the **Debug Panel** (accessible from header icon)
2. Send test commands via WebSocket terminal
3. Verify commands work before adding to buttons

#### Exporting & Importing

**Export Current Layout:**
1. Click **Export Layout** in toolbar
2. Choose save location
3. File saves as `edcopter-layout-{timestamp}.json`

**Import Layout:**
1. Click **Import Layout** in toolbar
2. Select previously exported JSON file
3. Layout restores with all configurations

#### Backup Your Layouts

Periodically export your layouts:
- Creates a save file you can restore
- Useful if you experiment and want to revert
- Portable between computers

### Gestures (Touch Devices)

**Double-Tap**: Toggle fullscreen (if supported)
**Swipe Left/Right**: Switch between panels
**Pinch Zoom**: Zoom in/out on canvas

---

## Troubleshooting

### Buttons Not Responding

**Problem**: Clicked a button but nothing happened

**Solutions**:
1. Check if **Edit Mode is enabled** - Commands don't execute in edit mode
2. Verify the **command is valid** - Check button editor for command name
3. Ensure **EDCoPilot is running** - Commands go to the Python backend
4. Check **GUIID expiration** - Re-establish connection if browser localStorage was cleared

### Changes Not Saving

**Problem**: Button edits don't persist after reload

**Solutions**:
1. Click **Save** button - Don't just close the dialog
2. Check browser **localStorage** is enabled
3. Verify **file permissions** in ~/.edcopter/ directory
4. Try **exporting & importing** layout to reset
5. Clear browser cache and reload application

### Commands Not Executing

**Problem**: Button sends command but nothing happens in Elite Dangerous

**Solutions**:
1. Verify **command name is correct** in button editor
2. Check **Elite Dangerous is running** and game window is active
3. Ensure **EDCoPilot is running** (Python backend)
4. Test with **debug panel** to verify command format
5. Check **keybinds exist** for command in Elite Dangerous settings

### Visual Issues

**Problem**: Buttons look distorted or text is cut off

**Solutions**:
1. Adjust **button width/height** via editor
2. Reduce **font size** if text overflows
3. Check **visual effect** isn't causing clipping
4. Verify **screen resolution** is adequate
5. Try **resetting to default layout**

### Custom Images Not Loading

**Problem**: Uploaded images don't appear

**Solutions**:
1. Verify **file format is supported** (JPG, PNG, GIF, WebP, BMP, SVG)
2. Check **file size isn't excessive** (>10MB)
3. Ensure **custom-images folder exists**: ~/.edcopter/custom-images/
4. Try **re-uploading** the image
5. Check **image opacity** slider - may be set to 0%

### Panel Not Auto-Switching

**Problem**: Panel doesn't change when game state changes

**Solutions**:
1. Verify **auto-switch isn't locked** - Check lock icon in toolbar
2. Ensure **game state detection is working** - Check in EDCoPilot logs
3. Check **panel layouts are saved** for target panel type
4. Verify **EDCoPilot is receiving** game state updates

### Performance Issues

**Problem**: Buttons slow to respond or canvas lags

**Solutions**:
1. Reduce **number of visual effects** on buttons
2. Compress or remove **large background images**
3. Disable **animations** in settings
4. Close other applications consuming resources
5. Try **resetting to default layout** to identify problematic buttons

---

## Keyboard Shortcuts (Edit Mode)

| Shortcut | Action |
|----------|--------|
| **Del** | Delete selected button(s) |
| **Ctrl+Z** | Undo (if available) |
| **Ctrl+S** | Save layout |
| **Escape** | Exit edit mode |
| **Tab** | Cycle through buttons |

---

## File Locations

### Windows
```
C:\Users\{Username}\.edcopter\
├── command-layouts/          # Saved panel layouts
│   ├── flight.json
│   ├── combat.json
│   ├── srv.json
│   ├── onfoot.json
│   └── camera.json
├── custom-images/            # Uploaded button images
├── config.json              # Application settings
└── logs/                    # Debug logs
```

### macOS/Linux
```
~/.edcopter/
├── command-layouts/          # Saved panel layouts
├── custom-images/            # Uploaded button images
├── config.json              # Application settings
└── logs/                    # Debug logs
```

---

## FAQ

**Q: Can I share button layouts with other players?**
A: Yes! Export your layout and share the JSON file. Others can import it.

**Q: How many buttons can I have?**
A: Unlimited, but performance may degrade with >200 buttons.

**Q: Can buttons have different commands in different panels?**
A: Yes, each panel has its own layout saved independently.

**Q: Are layouts backed up automatically?**
A: Yes, to `~/.edcopter/command-layouts/` folder.

**Q: Can I use images from the internet?**
A: Yes! Use the URL option in Advanced tab, or download and upload locally.

**Q: What happens if I delete a panel's layout?**
A: Default layout restores automatically on next load.
