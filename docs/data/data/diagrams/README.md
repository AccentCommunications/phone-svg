# VoIP Hardware Interactive SVG Diagrams, Previews & Authoring Instructions

This directory (`phoenix_device_library/data/diagrams/`) contains **311 distinct SVG diagrams** (`334` SVG files including 23 byte-identical model aliases), **311 rendered high-resolution PNG previews** (`./previews/`), and **113 official manufacturer hardware reference images** (`./references/`) spanning **20 VoIP hardware vendors**:
- **Grandstream** (`46` diagrams: GXV34xx/33xx Smart Video, GXP21xx/16xx Desktop, GRP26xx Carrier-Grade, HT80x ATA, `GBX20` & `GXP2200EXT` Expansion Modules + 11 Host+Sidecar Combos)
- **Yealink** (`53` diagrams: T8x, T7x, T5xW/VP59, T4xU/W, T3x Series, CP965/960/935W/925 Conference Phones, W70B DECT, `EXP55`/`EXP50`/`EXP43` Expansion Modules, Accessories + 10 Host+Sidecar Combos)
- **Snom** (`31` diagrams: D8xx Series, D7xx Series, D385, M900 DECT, `D8C`/`D7C`/`D7` Expansion Modules + 12 Host+Sidecar Combos)
- **Polycom** (`11` diagrams: Edge E220/E350/E450/E550, Trio C60, VVX 450/350/250/150, SoundPoint IP 335, Trio 8800)
- **Cisco** (`20` diagrams: IP Phone 8841/7841, SPA504G, SPA112/122 ATAs)
- **Fanvil** (`15` diagrams: X7, X6U, X4U, V65, i10V Intercom)
- **Gigaset** (`6` diagrams: Maxwell Basic/3/4, N510 IP PRO, N670 IP PRO, N870 IP PRO DECT)
- **Algo** (`9` diagrams: 8186/8188/8198 speakers, 8039 intercom, 8128/8138 visual alerters, 8180 SIP Audio Alerter, 8301 Paging Adapter, 8028 SIP Doorphone)
- **Mitel** (`15` diagrams: 6800i and 6900 desk phones plus the 6970 conference phone)
- **Avaya** (`10` diagrams: J-Series and Vantage desk phones plus B179/B199 conference phones)
- **Alcatel** (`11` diagrams: Myriad, Halo, and DeskPhone sets)
- **Htek** (`9` diagrams: UC9xx desk phones)
- **AudioCodes** (`12` diagrams: 400HD desk phones and MediaPack gateways)
- **Patton** (`10` diagrams: SmartNode gateways)
- **2N** (`8` diagrams: IP intercom stations)
- **CyberData** (`6` diagrams: SIP speakers, intercoms, paging server, and strobe)
- **Panasonic** (`9` diagrams: HDV/UT desk phones and TGP DECT bases)
- **Cetis** (`6` diagrams: Teledex, TeleMatrix, and Scitec hospitality phones)
- **Sangoma** (`15` diagrams: D, P, and S Series desk phones)
- **Zenitel** (`9` diagrams: Turbine intercoms and the TKIS-2 kit)

The configurator resolves canonical catalog model IDs, names, and aliases. Run `python scripts/audit/device_diagrams.py --check` from the repository root to validate all SVG files and verify the generated identity metadata. The canonical catalog has all 223 entries covered. The separate claim dialog has 58 unresolved display labels (including additional models and variants); these are reported separately in `docs/reviews/device-diagram-coverage-2026-10-26.md`.

---

## Directory Structure

```text
phoenix_device_library/data/diagrams/
├── README.md                 # Authoring instructions, 7-Point QA Standard & gallery
├── grandstream/              # 46 Grandstream standalone & expansion combo SVGs
├── yealink/                  # 53 Yealink standalone, accessory & expansion combo SVGs
├── snom/                     # 31 Snom standalone & expansion combo SVGs (+ unprefixed aliases)
├── polycom/                  # 11 Polycom Edge, VVX, SoundPoint & Trio SVGs
├── cisco/                    # 20 Cisco 6800/7800/8800/9800, 7800 & SPA SVGs
├── fanvil/                   # 15 Fanvil X/V/i-Series SVGs
├── gigaset/                  # 6 Gigaset Maxwell/DECT IP PRO SVGs
├── algo/                     # 9 Algo SIP Paging/Intercom SVGs
├── mitel/                    # 15 Mitel 6800i, 6900, and 6970 SVGs
├── avaya/                    # 10 Avaya J-Series, Vantage, and conference SVGs
├── alcatel/                  # 11 Alcatel Myriad, Halo, and DeskPhone SVGs
├── htek/                     # 9 Htek UC9xx SVGs
├── audiocodes/               # 12 AudioCodes 400HD and MediaPack SVGs
├── patton/                   # 10 Patton SmartNode SVGs
├── 2n/                       # 8 2N IP intercom SVGs
├── cyberdata/                # 6 CyberData speaker, intercom, paging, and strobe SVGs
├── panasonic/                # 9 Panasonic HDV/UT and TGP SVGs
├── cetis/                    # 6 Cetis hospitality SVGs
├── sangoma/                  # 15 Sangoma D, P, and S Series SVGs
├── zenitel/                  # 9 Zenitel Turbine and TKIS-2 SVGs
├── previews/                 # 311 rendered PNG previews (1640x1500 standalone, 2380x1500 combos)
└── references/               # 113 official manufacturer front-view hardware reference photos
```

---

## Authoring & Visual QA Instructions (The 7-Point Visual Quality Standard)

Grandstream, Yealink, Snom, Polycom, Cisco, Fanvil, Gigaset, and Algo diagrams were authored and audited using a two-stage **Designer Subagent (`phone-svg-designer`) + Visual QA Reviewer Subagent (`phone-svg-reviewer`)** workflow against official front-view hardware reference photos (`./references/<vendor>-<model>_ref.png`). Mitel, Avaya, Alcatel, Htek, AudioCodes, Patton, 2N, CyberData, Panasonic, Cetis, Sangoma, and Zenitel faceplates are clean-room layouts driven by catalog key counts, screen size, and device type. They use the same 920×840 canvas, hotspot IDs, and 7-point drawing rules. No manufacturer photos were added for those models.

### 1. Canvas, ViewBox & Rendering Specifications
- **Standalone Endpoints & Expansion Modules**:
  - SVG Root: `viewBox="0 0 920 840" width="100%" height="100%"`
  - PNG Preview Render Command:
    ```bash
    rsvg-convert -w 1640 -h 1500 <vendor>/<model>.svg -o previews/<vendor>-<model>-preview.png
    ```
- **Host Phone + Attached Expansion Module Combos**:
  - SVG Root: `viewBox="0 0 1340 840" width="100%" height="100%"`
  - Place the host phone on the left, a realistic side-mount bridge connector at the seam, and the expansion module inside `<g id="expansion-module-1" transform="translate(...)">` on the right, scaled so its top/bottom edges align naturally with the host phone chassis.
  - **Mandatory Unique ID Rule**: Prefix every `id` attribute and `<defs>` gradient/filter/clipPath inside `<g id="expansion-module-1">` with `ext1-` (e.g., `ext1-physical-key-1`, `ext1-led-1`, `ext1-vpk-1`, `ext1-page-key-1`) so the composite SVG contains **zero duplicate IDs**.
  - PNG Preview Render Command:
    ```bash
    rsvg-convert -w 2380 -h 1500 <vendor>/<combo>.svg -o previews/<vendor>-<combo>-preview.png
    ```

### 2. Mandatory 7-Point Visual Quality Checklist
All Designer and Reviewer agents must verify all 7 criteria side-by-side against the reference image in `./references/`:
1. **True Stepped Top & Bottom Silhouette**:
   - Never draw a phone as a simple rounded rectangle. Accurately model the multi-tiered top contour (handset earpiece dome rising above the top bezel edge on the left, recessed cradle notch, raised or floating display bezel in the center/right, and top-right red translucent MWI LED lens) and the stepped bottom skirt/chin or foot stand.
2. **Clean On-Hook Handset (Zero Cords, Zero Earpiece/Mouthpiece Circles)**:
   - Draw the smooth contoured back of the on-hook handset with subtle vertical highlight/shadow ridges and `HD` / wireless badges where applicable.
   - **Never** draw a coiled handset cord, and **never** draw circular earpiece or mouthpiece cutouts on the back of an on-hook handset.
3. **Glare-Free Display Bezels**:
   - Do **not** copy diagonal white studio-lighting reflection/glare polygons onto the screen bezel or LCD glass. Use clean, uniform matte/satin linear gradients.
4. **1:1 Line Key & Bezel Pointer Midpoint Alignment**:
   - Match the exact number and left/right arrangement of physical line keys (`physical-key-1..N`), dual-color LEDs (`led-1..N`), softkeys (`softkey-1..M`), and BLF/expansion keys (`blf-key-1..K`).
   - Horizontal silkscreen/bezel pointer lines connecting physical line keys to the LCD must enter the LCD at the **exact vertical midpoint** of each corresponding on-screen VPK row (`0.0px` vertical offset).
5. **Uniform Keypad Shading & Tactile Nib**:
   - Use each vendor's authentic key geometry (round keys on Grandstream GXP/GRP; squircle/pill keys on Yealink and Snom; chiseled keys on Polycom) with uniform vertical linear gradients (`#top` to `#bottom`) — never offset radial 3D sphere shadows — and include the tactile nib on key `5`.
6. **Slender Navigation Clusters**:
   - Model the 4 directional navigation keys as slender crescent arcs or rings with clean dark gap channels around the center `OK`/confirm button — never fat pie wedges.
7. **Crisp Function Key Icons**:
   - **Call / Send Key**: Recognizable tilted green telephone handset icon.
   - **Transfer Key**: Phone-to-phone transfer icon (`handset -> handset` — two mini handsets with a directional right arrow between them).
   - Crisp vector icons for `Headset`, `Mute`, `Speakerphone`, `Message/Voicemail`, `Hold`, `Conference`, `Redial`, and `Volume`.

### 3. Automated XML & Unique-ID Verification
Run the following check before committing new or modified SVG diagrams:
```bash
python3 -c '
import glob, xml.etree.ElementTree as ET
files = sorted(glob.glob("library/phoenix-device-library/phoenix_device_library/data/diagrams/*/*.svg"))
for f in files:
    tree = ET.parse(f)
    ids = [el.attrib["id"] for el in tree.iter() if "id" in el.attrib]
    assert len(ids) == len(set(ids)), f"Duplicate IDs in {f}"
print(f"Validated {len(files)} SVG files with 0 duplicate IDs.")
'
```

---

# Multi-Vendor VoIP Hardware SVG Diagram Gallery

> [!IMPORTANT]
> **100% Designed, Visually Audited & Signed Off (141 / 141 Models & Expansion Combos)**
> Every SVG diagram (`viewBox="0 0 920 840"` for standalone endpoints; `viewBox="0 0 1340 840"` for host phone + expansion module combos) has been inspected side-by-side against its official hardware reference photo (`scratch/<vendor>-<model>_ref.png`) by a dedicated **Visual QA Reviewer Subagent** (`phone-svg-reviewer`) enforcing the **7-Point Visual Quality Standard**:
> 1. **True Stepped Top & Bottom Silhouette** (handset dome rising above top edge, cradle notch, raised/floating display bezel, authentic bottom skirt/stand).
> 2. **Clean On-Hook Handset** (smooth contoured back, subtle vertical highlights, `HD` badge — **zero coiled cords** and **zero earpiece/mouthpiece circles**).
> 3. **Glare-Free Display Bezels** (clean uniform matte/satin shading — **zero diagonal studio-photo glare polygons**).
> 4. **1:1 Line Key & Bezel Pointer Alignment** (horizontal bezel pointers aligned to the exact vertical midpoint of each LCD VPK row).
> 5. **Uniform Keypad Shading** (authentic round, squircle, or chiseled rectangular keys with uniform vertical linear shading and tactile nib on `5`).
> 6. **Slender Navigation Clusters** (4 slender crescent directional arrows with clear angular separation around the center `OK` button).
> 7. **Crisp Function Key Icons** (tilted green handset on Call/Send and dual mini handsets with right arrow `handset → handset` on Transfer).

---

## 1. Grandstream (39 Diagrams — GXV Video, GXP Desktop, GRP Carrier, HT ATA, GBX20 & GXP2200EXT Expansion Combos)

### 1A. Grandstream GXV, GXP, GRP & HT Standalone Endpoints (28 Models)

````carousel
![Grandstream GXV3480](./previews/grandstream-gxv3480-preview.png)
<!-- slide -->
![Grandstream GXV3470](./previews/grandstream-gxv3470-preview.png)
<!-- slide -->
![Grandstream GXV3450](./previews/grandstream-gxv3450-preview.png)
<!-- slide -->
![Grandstream GXV3380](./previews/grandstream-gxv3380-preview.png)
<!-- slide -->
![Grandstream GXV3370](./previews/grandstream-gxv3370-preview.png)
<!-- slide -->
![Grandstream GXV3350](./previews/grandstream-gxv3350-preview.png)
<!-- slide -->
![Grandstream GXP2170](./previews/grandstream-gxp2170-preview.png)
<!-- slide -->
![Grandstream GXP2160](./previews/grandstream-gxp2160-preview.png)
<!-- slide -->
![Grandstream GXP2140](./previews/grandstream-gxp2140-preview.png)
<!-- slide -->
![Grandstream GXP2135](./previews/grandstream-gxp2135-preview.png)
<!-- slide -->
![Grandstream GXP2130](./previews/grandstream-gxp2130-preview.png)
<!-- slide -->
![Grandstream GXP2130 v2](./previews/grandstream-gxp2130-v2-preview.png)
<!-- slide -->
![Grandstream GXP1630](./previews/grandstream-gxp1630-preview.png)
<!-- slide -->
![Grandstream GXP1628](./previews/grandstream-gxp1628-preview.png)
<!-- slide -->
![Grandstream GXP1625](./previews/grandstream-gxp1625-preview.png)
<!-- slide -->
![Grandstream GXP1620](./previews/grandstream-gxp1620-preview.png)
<!-- slide -->
![Grandstream GXP1615](./previews/grandstream-gxp1615-preview.png)
<!-- slide -->
![Grandstream GXP1610](./previews/grandstream-gxp1610-preview.png)
<!-- slide -->
![Grandstream GRP2612](./previews/grandstream-grp2612-preview.png)
<!-- slide -->
![Grandstream GRP2613](./previews/grandstream-grp2613-preview.png)
<!-- slide -->
![Grandstream GRP2614](./previews/grandstream-grp2614-preview.png)
<!-- slide -->
![Grandstream GRP2615](./previews/grandstream-grp2615-preview.png)
<!-- slide -->
![Grandstream GRP2616](./previews/grandstream-grp2616-preview.png)
<!-- slide -->
![Grandstream GRP2624](./previews/grandstream-grp2624-preview.png)
<!-- slide -->
![Grandstream GBX20](./previews/grandstream-gbx20-preview.png)
<!-- slide -->
![Grandstream GXP2200EXT](./previews/grandstream-gxp2200ext-preview.png)
<!-- slide -->
![Grandstream HT801](./previews/grandstream-ht801-preview.png)
<!-- slide -->
![Grandstream HT802](./previews/grandstream-ht802-preview.png)
````

### 1B. Grandstream Host Phone + Expansion Module Combos (`GBX20` & `GXP2200EXT` — 11 Combos)

````carousel
![Grandstream GRP2615 + GBX20](./previews/grandstream-grp2615-gbx20-preview.png)
<!-- slide -->
![Grandstream GRP2624 + GBX20](./previews/grandstream-grp2624-gbx20-preview.png)
<!-- slide -->
![Grandstream GXV3350 + GBX20](./previews/grandstream-gxv3350-gbx20-preview.png)
<!-- slide -->
![Grandstream GXV3450 + GBX20](./previews/grandstream-gxv3450-gbx20-preview.png)
<!-- slide -->
![Grandstream GXV3470 + GBX20](./previews/grandstream-gxv3470-gbx20-preview.png)
<!-- slide -->
![Grandstream GXV3480 + GBX20](./previews/grandstream-gxv3480-gbx20-preview.png)
<!-- slide -->
![Grandstream GXP2170 + GBX20](./previews/grandstream-gxp2170-gbx20-preview.png)
<!-- slide -->
![Grandstream GXP2140 + GBX20](./previews/grandstream-gxp2140-gbx20-preview.png)
<!-- slide -->
![Grandstream GXP2170 + GXP2200EXT](./previews/grandstream-gxp2170-gxp2200ext-preview.png)
<!-- slide -->
![Grandstream GXP2140 + GXP2200EXT](./previews/grandstream-gxp2140-gxp2200ext-preview.png)
<!-- slide -->
![Grandstream GXV3370 + GXP2200EXT](./previews/grandstream-gxv3370-gxp2200ext-preview.png)
````

| Model ID | Family | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|---|
| `gxv3480` | GXV | 16-Line 8" Landscape Touch Smart Video Phone (Android 11) | [`gxv3480.svg`](./grandstream/gxv3480.svg) | [`grandstream-gxv3480-preview.png`](./previews/grandstream-gxv3480-preview.png) | PASS |
| `gxv3470` | GXV | 16-Line 7" Portrait Tilting Touch Smart Video Phone (Android 11) | [`gxv3470.svg`](./grandstream/gxv3470.svg) | [`grandstream-gxv3470-preview.png`](./previews/grandstream-gxv3470-preview.png) | PASS |
| `gxv3450` | GXV | 16-Line 5" Tilting Touch + Physical Keypad Smart Video Phone (Android 11) | [`gxv3450.svg`](./grandstream/gxv3450.svg) | [`grandstream-gxv3450-preview.png`](./previews/grandstream-gxv3450-preview.png) | PASS |
| `gxv3380` | GXV | 16-Line 8" Touch Android Video IP Phone | [`gxv3380.svg`](./grandstream/gxv3380.svg) | [`grandstream-gxv3380-preview.png`](./previews/grandstream-gxv3380-preview.png) | PASS |
| `gxv3370` | GXV | 16-Line 7" Touch Android Video IP Phone w/ Rotatable Camera Wheel | [`gxv3370.svg`](./grandstream/gxv3370.svg) | [`grandstream-gxv3370-preview.png`](./previews/grandstream-gxv3370-preview.png) | PASS |
| `gxv3350` | GXV | 16-Line 5" Tilting Touch + Physical Keypad Android Video IP Phone | [`gxv3350.svg`](./grandstream/gxv3350.svg) | [`grandstream-gxv3350-preview.png`](./previews/grandstream-gxv3350-preview.png) | PASS |
| `gxp2170` | GXP | 12-Key 4.3" Enterprise IP Phone | [`gxp2170.svg`](./grandstream/gxp2170.svg) | [`grandstream-gxp2170-preview.png`](./previews/grandstream-gxp2170-preview.png) | PASS |
| `gxp2160` | GXP | 6-Line 4.3" Enterprise IP Phone + 24 BLF Keys | [`gxp2160.svg`](./grandstream/gxp2160.svg) | [`grandstream-gxp2160-preview.png`](./previews/grandstream-gxp2160-preview.png) | PASS |
| `gxp2140` | GXP | 4-Line 4.3" Enterprise IP Phone | [`gxp2140.svg`](./grandstream/gxp2140.svg) | [`grandstream-gxp2140-preview.png`](./previews/grandstream-gxp2140-preview.png) | PASS |
| `gxp2135` | GXP | 8-Key 2.8" Enterprise IP Phone | [`gxp2135.svg`](./grandstream/gxp2135.svg) | [`grandstream-gxp2135-preview.png`](./previews/grandstream-gxp2135-preview.png) | PASS |
| `gxp2130` | GXP | 3-Line 2.8" Color IP Phone + 8 Physical BLF Keys (v1) | [`gxp2130.svg`](./grandstream/gxp2130.svg) | [`grandstream-gxp2130-preview.png`](./previews/grandstream-gxp2130-preview.png) | PASS |
| `gxp2130-v2` | GXP | 3-Line 2.8" Color IP Phone + 8 BLF Keys + Bluetooth (v2) | [`gxp2130-v2.svg`](./grandstream/gxp2130-v2.svg) | [`grandstream-gxp2130-v2-preview.png`](./previews/grandstream-gxp2130-v2-preview.png) | PASS |
| `gxp1630` | GXP | 3-Line Gigabit SMB IP Phone + 8 BLF Keys | [`gxp1630.svg`](./grandstream/gxp1630.svg) | [`grandstream-gxp1630-preview.png`](./previews/grandstream-gxp1630-preview.png) | PASS |
| `gxp1628` | GXP | 2-Line SMB IP Phone + 8 BLF Keys | [`gxp1628.svg`](./grandstream/gxp1628.svg) | [`grandstream-gxp1628-preview.png`](./previews/grandstream-gxp1628-preview.png) | PASS |
| `gxp1625` | GXP | 2-Line Backlit SMB IP Phone (PoE) | [`gxp1625.svg`](./grandstream/gxp1625.svg) | [`grandstream-gxp1625-preview.png`](./previews/grandstream-gxp1625-preview.png) | PASS |
| `gxp1620` | GXP | 2-Line Backlit Basic SMB IP Phone | [`gxp1620.svg`](./grandstream/gxp1620.svg) | [`grandstream-gxp1620-preview.png`](./previews/grandstream-gxp1620-preview.png) | PASS |
| `gxp1615` | GXP | 1-Line Entry SMB IP Phone (PoE) | [`gxp1615.svg`](./grandstream/gxp1615.svg) | [`grandstream-gxp1615-preview.png`](./previews/grandstream-gxp1615-preview.png) | PASS |
| `gxp1610` | GXP | 1-Line Entry SMB IP Phone | [`gxp1610.svg`](./grandstream/gxp1610.svg) | [`grandstream-gxp1610-preview.png`](./previews/grandstream-gxp1610-preview.png) | PASS |
| `grp2612` | GRP | 4-Key 2.4" Carrier-Grade IP Phone | [`grp2612.svg`](./grandstream/grp2612.svg) | [`grandstream-grp2612-preview.png`](./previews/grandstream-grp2612-preview.png) | PASS |
| `grp2613` | GRP | 6-Key 2.8" Carrier-Grade IP Phone | [`grp2613.svg`](./grandstream/grp2613.svg) | [`grandstream-grp2613-preview.png`](./previews/grandstream-grp2613-preview.png) | PASS |
| `grp2614` | GRP | Dual-Screen 4+8 Key Carrier-Grade IP Phone | [`grp2614.svg`](./grandstream/grp2614.svg) | [`grandstream-grp2614-preview.png`](./previews/grandstream-grp2614-preview.png) | PASS |
| `grp2615` | GRP | 10-Key 4.3" Carrier-Grade IP Phone | [`grp2615.svg`](./grandstream/grp2615.svg) | [`grandstream-grp2615-preview.png`](./previews/grandstream-grp2615-preview.png) | PASS |
| `grp2616` | GRP | Dual-Screen 6+8 Key Carrier-Grade IP Phone | [`grp2616.svg`](./grandstream/grp2616.svg) | [`grandstream-grp2616-preview.png`](./previews/grandstream-grp2616-preview.png) | PASS |
| `grp2624` | GRP | 8-Key 2.8" Wi-Fi Carrier-Grade IP Phone | [`grp2624.svg`](./grandstream/grp2624.svg) | [`grandstream-grp2624-preview.png`](./previews/grandstream-grp2624-preview.png) | PASS |
| `gbx20` | Expansion | 20-Key 4.3" Color LCD Expansion Module | [`gbx20.svg`](./grandstream/gbx20.svg) | [`grandstream-gbx20-preview.png`](./previews/grandstream-gbx20-preview.png) | PASS |
| `gxp2200ext` | Expansion | 20-Key Backlit Graphical LCD Expansion Module | [`gxp2200ext.svg`](./grandstream/gxp2200ext.svg) | [`grandstream-gxp2200ext-preview.png`](./previews/grandstream-gxp2200ext-preview.png) | PASS |
| `grp2615-gbx20` | Combo | GRP2615 + GBX20 Color Expansion Module | [`grp2615-gbx20.svg`](./grandstream/grp2615-gbx20.svg) | [`grandstream-grp2615-gbx20-preview.png`](./previews/grandstream-grp2615-gbx20-preview.png) | PASS |
| `grp2624-gbx20` | Combo | GRP2624 + GBX20 Color Expansion Module | [`grp2624-gbx20.svg`](./grandstream/grp2624-gbx20.svg) | [`grandstream-grp2624-gbx20-preview.png`](./previews/grandstream-grp2624-gbx20-preview.png) | PASS |
| `gxv3350-gbx20` | Combo | GXV3350 + GBX20 Color Expansion Module | [`gxv3350-gbx20.svg`](./grandstream/gxv3350-gbx20.svg) | [`grandstream-gxv3350-gbx20-preview.png`](./previews/grandstream-gxv3350-gbx20-preview.png) | PASS |
| `gxv3450-gbx20` | Combo | GXV3450 + GBX20 Color Expansion Module | [`gxv3450-gbx20.svg`](./grandstream/gxv3450-gbx20.svg) | [`grandstream-gxv3450-gbx20-preview.png`](./previews/grandstream-gxv3450-gbx20-preview.png) | PASS |
| `gxv3470-gbx20` | Combo | GXV3470 + GBX20 Color Expansion Module | [`gxv3470-gbx20.svg`](./grandstream/gxv3470-gbx20.svg) | [`grandstream-gxv3470-gbx20-preview.png`](./previews/grandstream-gxv3470-gbx20-preview.png) | PASS |
| `gxv3480-gbx20` | Combo | GXV3480 + GBX20 Color Expansion Module | [`gxv3480-gbx20.svg`](./grandstream/gxv3480-gbx20.svg) | [`grandstream-gxv3480-gbx20-preview.png`](./previews/grandstream-gxv3480-gbx20-preview.png) | PASS |
| `gxp2170-gbx20` | Combo | GXP2170 + GBX20 Color Expansion Module | [`gxp2170-gbx20.svg`](./grandstream/gxp2170-gbx20.svg) | [`grandstream-gxp2170-gbx20-preview.png`](./previews/grandstream-gxp2170-gbx20-preview.png) | PASS |
| `gxp2140-gbx20` | Combo | GXP2140 + GBX20 Color Expansion Module | [`gxp2140-gbx20.svg`](./grandstream/gxp2140-gbx20.svg) | [`grandstream-gxp2140-gbx20-preview.png`](./previews/grandstream-gxp2140-gbx20-preview.png) | PASS |
| `gxp2170-gxp2200ext` | Combo | GXP2170 + GXP2200EXT Expansion Module | [`gxp2170-gxp2200ext.svg`](./grandstream/gxp2170-gxp2200ext.svg) | [`grandstream-gxp2170-gxp2200ext-preview.png`](./previews/grandstream-gxp2170-gxp2200ext-preview.png) | PASS |
| `gxp2140-gxp2200ext` | Combo | GXP2140 + GXP2200EXT Expansion Module | [`gxp2140-gxp2200ext.svg`](./grandstream/gxp2140-gxp2200ext.svg) | [`grandstream-gxp2140-gxp2200ext-preview.png`](./previews/grandstream-gxp2140-gxp2200ext-preview.png) | PASS |
| `gxv3370-gxp2200ext` | Combo | GXV3370 + GXP2200EXT Expansion Module | [`gxv3370-gxp2200ext.svg`](./grandstream/gxv3370-gxp2200ext.svg) | [`grandstream-gxv3370-gxp2200ext-preview.png`](./previews/grandstream-gxv3370-gxp2200ext-preview.png) | PASS |
| `ht801` | HT | 1-Port FXS Analog Telephone Adapter | [`ht801.svg`](./grandstream/ht801.svg) | [`grandstream-ht801-preview.png`](./previews/grandstream-ht801-preview.png) | PASS |
| `ht802` | HT | 2-Port FXS Analog Telephone Adapter | [`ht802.svg`](./grandstream/ht802.svg) | [`grandstream-ht802-preview.png`](./previews/grandstream-ht802-preview.png) | PASS |

---

## 2. Yealink (49 Diagrams — T8, T7, T5, T4, T3, Conference Phones, Expansion Modules, Accessories & Combos)

### 2A. Yealink T8, T7, T5, T4, T3 & Conference Standalone Endpoints (39 Models)

````carousel
![Yealink SIP-T88](./previews/yealink-t88-preview.png)
<!-- slide -->
![Yealink SIP-T87W](./previews/yealink-t87w-preview.png)
<!-- slide -->
![Yealink SIP-T85W](./previews/yealink-t85w-preview.png)
<!-- slide -->
![Yealink SIP-T77U](./previews/yealink-t77u-preview.png)
<!-- slide -->
![Yealink SIP-T74W](./previews/yealink-t74w-preview.png)
<!-- slide -->
![Yealink SIP-T74U](./previews/yealink-t74u-preview.png)
<!-- slide -->
![Yealink SIP-T73W](./previews/yealink-t73w-preview.png)
<!-- slide -->
![Yealink SIP-T73U](./previews/yealink-t73u-preview.png)
<!-- slide -->
![Yealink VP59](./previews/yealink-vp59-preview.png)
<!-- slide -->
![Yealink SIP-T58W Pro with Camera](./previews/yealink-t58w-cam-preview.png)
<!-- slide -->
![Yealink SIP-T58W](./previews/yealink-t58w-preview.png)
<!-- slide -->
![Yealink SIP-T57W](./previews/yealink-t57w-preview.png)
<!-- slide -->
![Yealink SIP-T54W](./previews/yealink-t54w-preview.png)
<!-- slide -->
![Yealink SIP-T53W](./previews/yealink-t53w-preview.png)
<!-- slide -->
![Yealink SIP-T53](./previews/yealink-t53-preview.png)
<!-- slide -->
![Yealink SIP-T48U](./previews/yealink-t48u-preview.png)
<!-- slide -->
![Yealink SIP-T46U](./previews/yealink-t46u-preview.png)
<!-- slide -->
![Yealink SIP-T44W](./previews/yealink-t44w-preview.png)
<!-- slide -->
![Yealink SIP-T44U](./previews/yealink-t44u-preview.png)
<!-- slide -->
![Yealink SIP-T43U](./previews/yealink-t43u-preview.png)
<!-- slide -->
![Yealink SIP-T42U](./previews/yealink-t42u-preview.png)
<!-- slide -->
![Yealink SIP-T34W](./previews/yealink-t34w-preview.png)
<!-- slide -->
![Yealink SIP-T33G](./previews/yealink-t33g-preview.png)
<!-- slide -->
![Yealink SIP-T31W](./previews/yealink-t31w-preview.png)
<!-- slide -->
![Yealink SIP-T31G](./previews/yealink-t31g-preview.png)
<!-- slide -->
![Yealink SIP-T31P](./previews/yealink-t31p-preview.png)
<!-- slide -->
![Yealink SIP-T31](./previews/yealink-t31-preview.png)
<!-- slide -->
![Yealink SIP-T30P](./previews/yealink-t30p-preview.png)
<!-- slide -->
![Yealink SIP-T30](./previews/yealink-t30-preview.png)
<!-- slide -->
![Yealink CP965](./previews/yealink-cp965-preview.png)
<!-- slide -->
![Yealink CP960](./previews/yealink-cp960-preview.png)
<!-- slide -->
![Yealink CP935W](./previews/yealink-cp935w-preview.png)
<!-- slide -->
![Yealink CP935W-Base](./previews/yealink-cp935w-base-preview.png)
<!-- slide -->
![Yealink CP925](./previews/yealink-cp925-preview.png)
<!-- slide -->
![Yealink EXP55](./previews/yealink-exp55-preview.png)
<!-- slide -->
![Yealink EXP50](./previews/yealink-exp50-preview.png)
<!-- slide -->
![Yealink EXP43](./previews/yealink-exp43-preview.png)
<!-- slide -->
![Yealink W70B](./previews/yealink-w70b-preview.png)
````

### 2B. Yealink Host Phone + Expansion Module Combos (`EXP55`, `EXP50`, `EXP43` — 10 Combos)

````carousel
![Yealink T87W + EXP55](./previews/yealink-t87w-exp55-preview.png)
<!-- slide -->
![Yealink T85W + EXP55](./previews/yealink-t85w-exp55-preview.png)
<!-- slide -->
![Yealink T77U + EXP55](./previews/yealink-t77u-exp55-preview.png)
<!-- slide -->
![Yealink T74W + EXP55](./previews/yealink-t74w-exp55-preview.png)
<!-- slide -->
![Yealink T74U + EXP55](./previews/yealink-t74u-exp55-preview.png)
<!-- slide -->
![Yealink T58W + EXP50](./previews/yealink-t58w-exp50-preview.png)
<!-- slide -->
![Yealink T57W + EXP50](./previews/yealink-t57w-exp50-preview.png)
<!-- slide -->
![Yealink T54W + EXP50](./previews/yealink-t54w-exp50-preview.png)
<!-- slide -->
![Yealink T48U + EXP43](./previews/yealink-t48u-exp43-preview.png)
<!-- slide -->
![Yealink T46U + EXP43](./previews/yealink-t46u-exp43-preview.png)
````

| Model ID | Series | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|---|
| `t88` | T8 | 7" Touch Smart Video IP Phone w/ Detachable Camera | [`t88.svg`](./yealink/t88.svg) | [`yealink-t88-preview.png`](./previews/yealink-t88-preview.png) | PASS |
| `t87w` | T8 | 7" Tilting Touch Wi-Fi Executive IP Phone | [`t87w.svg`](./yealink/t87w.svg) | [`yealink-t87w-preview.png`](./previews/yealink-t87w-preview.png) | PASS |
| `t85w` | T8 | 12-Key 5.5" Color Wi-Fi Executive IP Phone | [`t85w.svg`](./yealink/t85w.svg) | [`yealink-t85w-preview.png`](./previews/yealink-t85w-preview.png) | PASS |
| `t77u` | T7 | 7" Touch Dual-USB Executive IP Phone | [`t77u.svg`](./yealink/t77u.svg) | [`yealink-t77u-preview.png`](./previews/yealink-t77u-preview.png) | PASS |
| `t74w` | T7 | 10-Key 4.3" Color Wi-Fi IP Phone | [`t74w.svg`](./yealink/t74w.svg) | [`yealink-t74w-preview.png`](./previews/yealink-t74w-preview.png) | PASS |
| `t74u` | T7 | 10-Key 4.3" Color Dual-USB IP Phone | [`t74u.svg`](./yealink/t74u.svg) | [`yealink-t74u-preview.png`](./previews/yealink-t74u-preview.png) | PASS |
| `t73w` | T7 | 8-Key 2.8" Color Wi-Fi IP Phone | [`t73w.svg`](./yealink/t73w.svg) | [`yealink-t73w-preview.png`](./previews/yealink-t73w-preview.png) | PASS |
| `t73u` | T7 | 8-Key 2.8" Color USB Business IP Phone | [`t73u.svg`](./yealink/t73u.svg) | [`yealink-t73u-preview.png`](./previews/yealink-t73u-preview.png) | PASS |
| `vp59` | T5 | 8" Touch Flagship Smart Video Phone | [`vp59.svg`](./yealink/vp59.svg) | [`yealink-vp59-preview.png`](./previews/yealink-vp59-preview.png) | PASS |
| `t58w-cam` | T5 | 7" Touch SIP-T58W Pro with CAM50 HD Camera | [`t58w-cam.svg`](./yealink/t58w-cam.svg) | [`yealink-t58w-cam-preview.png`](./previews/yealink-t58w-cam-preview.png) | PASS |
| `t58w` | T5 | 7" Adjustable Android Video/Touch IP Phone | [`t58w.svg`](./yealink/t58w.svg) | [`yealink-t58w-preview.png`](./previews/yealink-t58w-preview.png) | PASS |
| `t57w` | T5 | 7" Adjustable Capacitive Touch IP Phone | [`t57w.svg`](./yealink/t57w.svg) | [`yealink-t57w-preview.png`](./previews/yealink-t57w-preview.png) | PASS |
| `t54w` | T5 | 10-Key 4.3" Adjustable Color IP Phone | [`t54w.svg`](./yealink/t54w.svg) | [`yealink-t54w-preview.png`](./previews/yealink-t54w-preview.png) | PASS |
| `t53w` | T5 | 8-Key 3.7" Adjustable Monochrome Wi-Fi IP Phone | [`t53w.svg`](./yealink/t53w.svg) | [`yealink-t53w-preview.png`](./previews/yealink-t53w-preview.png) | PASS |
| `t53` | T5 | 8-Key 3.7" Adjustable Monochrome IP Phone | [`t53.svg`](./yealink/t53.svg) | [`yealink-t53-preview.png`](./previews/yealink-t53-preview.png) | PASS |
| `t48u` | T4 | 7" Touchscreen Executive IP Phone | [`t48u.svg`](./yealink/t48u.svg) | [`yealink-t48u-preview.png`](./previews/yealink-t48u-preview.png) | PASS |
| `t46u` | T4 | 10-Key 4.3" Color Executive IP Phone | [`t46u.svg`](./yealink/t46u.svg) | [`yealink-t46u-preview.png`](./previews/yealink-t46u-preview.png) | PASS |
| `t44w` | T4 | 8-Key 2.8" Color Wi-Fi Business IP Phone | [`t44w.svg`](./yealink/t44w.svg) | [`yealink-t44w-preview.png`](./previews/yealink-t44w-preview.png) | PASS |
| `t44u` | T4 | 12-Key 2.8" Color Business IP Phone | [`t44u.svg`](./yealink/t44u.svg) | [`yealink-t44u-preview.png`](./previews/yealink-t44u-preview.png) | PASS |
| `t43u` | T4 | 8-Key 3.7" Monochrome Business IP Phone | [`t43u.svg`](./yealink/t43u.svg) | [`yealink-t43u-preview.png`](./previews/yealink-t43u-preview.png) | PASS |
| `t42u` | T4 | 6-Key 2.7" Monochrome Business IP Phone | [`t42u.svg`](./yealink/t42u.svg) | [`yealink-t42u-preview.png`](./previews/yealink-t42u-preview.png) | PASS |
| `t34w` | T3 | 4-Key 2.4" Color Entry Wi-Fi IP Phone | [`t34w.svg`](./yealink/t34w.svg) | [`yealink-t34w-preview.png`](./previews/yealink-t34w-preview.png) | PASS |
| `t33g` | T3 | 4-Key 2.4" Color Entry Gigabit IP Phone | [`t33g.svg`](./yealink/t33g.svg) | [`yealink-t33g-preview.png`](./previews/yealink-t33g-preview.png) | PASS |
| `t31w` | T3 | 2-Line 2.3" Backlit Graphical Wi-Fi Entry IP Phone | [`t31w.svg`](./yealink/t31w.svg) | [`yealink-t31w-preview.png`](./previews/yealink-t31w-preview.png) | PASS |
| `t31g` | T3 | 2-Line 2.3" Graphical LCD Gigabit Entry IP Phone | [`t31g.svg`](./yealink/t31g.svg) | [`yealink-t31g-preview.png`](./previews/yealink-t31g-preview.png) | PASS |
| `t31p` | T3 | 2-Line 2.3" Graphical LCD PoE Entry IP Phone | [`t31p.svg`](./yealink/t31p.svg) | [`yealink-t31p-preview.png`](./previews/yealink-t31p-preview.png) | PASS |
| `t31` | T3 | 2-Line 2.3" Graphical LCD Entry IP Phone | [`t31.svg`](./yealink/t31.svg) | [`yealink-t31-preview.png`](./previews/yealink-t31-preview.png) | PASS |
| `t30p` | T3 | 1-Line 2.3" Graphical LCD PoE Entry IP Phone | [`t30p.svg`](./yealink/t30p.svg) | [`yealink-t30p-preview.png`](./previews/yealink-t30p-preview.png) | PASS |
| `t30` | T3 | 1-Line 2.3" Graphical LCD Entry IP Phone | [`t30.svg`](./yealink/t30.svg) | [`yealink-t30-preview.png`](./previews/yealink-t30-preview.png) | PASS |
| `cp965` | Conference | 5" Touchscreen Flagship HD IP Conference Phone | [`cp965.svg`](./yealink/cp965.svg) | [`yealink-cp965-preview.png`](./previews/yealink-cp965-preview.png) | PASS |
| `cp960` | Conference | 5" Touchscreen Optima HD IP Conference Phone | [`cp960.svg`](./yealink/cp960.svg) | [`yealink-cp960-preview.png`](./previews/yealink-cp960-preview.png) | PASS |
| `cp935w` | Conference | 4" Touch Wireless Wi-Fi/DECT HD Conference Phone | [`cp935w.svg`](./yealink/cp935w.svg) | [`yealink-cp935w-preview.png`](./previews/yealink-cp935w-preview.png) | PASS |
| `cp935w-base` | Conference | CP935W Wireless Conference Phone + W70B DECT Base | [`cp935w-base.svg`](./yealink/cp935w-base.svg) | [`yealink-cp935w-base-preview.png`](./previews/yealink-cp935w-base-preview.png) | PASS |
| `cp925` | Conference | 4" Touch Compact HD IP Conference Phone | [`cp925.svg`](./yealink/cp925.svg) | [`yealink-cp925-preview.png`](./previews/yealink-cp925-preview.png) | PASS |
| `exp55` | Expansion | 20-Key Color LCD Expansion Module for T7/T8 Series | [`exp55.svg`](./yealink/exp55.svg) | [`yealink-exp55-preview.png`](./previews/yealink-exp55-preview.png) | PASS |
| `exp50` | Expansion | 20-Key 4.3" Color Screen Expansion Module for T5 Series | [`exp50.svg`](./yealink/exp50.svg) | [`yealink-exp50-preview.png`](./previews/yealink-exp50-preview.png) | PASS |
| `exp43` | Expansion | 20-Key 4.3" Color Screen Expansion Module for T4U Series | [`exp43.svg`](./yealink/exp43.svg) | [`yealink-exp43-preview.png`](./previews/yealink-exp43-preview.png) | PASS |
| `cam50` | Accessory | 2MP HD Plug-and-Play USB Camera Module | [`cam50.svg`](./yealink/cam50.svg) | [`yealink-cam50-preview.png`](./previews/yealink-cam50-preview.png) | PASS |
| `cpw65` | Accessory | DECT Wireless Expansion Microphone | [`cpw65.svg`](./yealink/cpw65.svg) | [`yealink-cpw65-preview.png`](./previews/yealink-cpw65-preview.png) | PASS |
| `rt30` | Accessory | DECT IP Repeater | [`rt30.svg`](./yealink/rt30.svg) | [`yealink-rt30-preview.png`](./previews/yealink-rt30-preview.png) | PASS |
| `cpn10` | Accessory | PSTN Box USB-to-RJ11 Line Adapter | [`cpn10.svg`](./yealink/cpn10.svg) | [`yealink-cpn10-preview.png`](./previews/yealink-cpn10-preview.png) | PASS |
| `w70b` | DECT | DECT IP Base Station | [`w70b.svg`](./yealink/w70b.svg) | [`yealink-w70b-preview.png`](./previews/yealink-w70b-preview.png) | PASS |
| `t87w-exp55` | Combo | SIP-T87W + EXP55 Color Expansion Module | [`t87w-exp55.svg`](./yealink/t87w-exp55.svg) | [`yealink-t87w-exp55-preview.png`](./previews/yealink-t87w-exp55-preview.png) | PASS |
| `t85w-exp55` | Combo | SIP-T85W + EXP55 Color Expansion Module | [`t85w-exp55.svg`](./yealink/t85w-exp55.svg) | [`yealink-t85w-exp55-preview.png`](./previews/yealink-t85w-exp55-preview.png) | PASS |
| `t77u-exp55` | Combo | SIP-T77U + EXP55 Color Expansion Module | [`t77u-exp55.svg`](./yealink/t77u-exp55.svg) | [`yealink-t77u-exp55-preview.png`](./previews/yealink-t77u-exp55-preview.png) | PASS |
| `t74w-exp55` | Combo | SIP-T74W + EXP55 Color Expansion Module | [`t74w-exp55.svg`](./yealink/t74w-exp55.svg) | [`yealink-t74w-exp55-preview.png`](./previews/yealink-t74w-exp55-preview.png) | PASS |
| `t74u-exp55` | Combo | SIP-T74U + EXP55 Color Expansion Module | [`t74u-exp55.svg`](./yealink/t74u-exp55.svg) | [`yealink-t74u-exp55-preview.png`](./previews/yealink-t74u-exp55-preview.png) | PASS |
| `t58w-exp50` | Combo | SIP-T58W + EXP50 Color Expansion Module | [`t58w-exp50.svg`](./yealink/t58w-exp50.svg) | [`yealink-t58w-exp50-preview.png`](./previews/yealink-t58w-exp50-preview.png) | PASS |
| `t57w-exp50` | Combo | SIP-T57W + EXP50 Color Expansion Module | [`t57w-exp50.svg`](./yealink/t57w-exp50.svg) | [`yealink-t57w-exp50-preview.png`](./previews/yealink-t57w-exp50-preview.png) | PASS |
| `t54w-exp50` | Combo | SIP-T54W + EXP50 Color Expansion Module | [`t54w-exp50.svg`](./yealink/t54w-exp50.svg) | [`yealink-t54w-exp50-preview.png`](./previews/yealink-t54w-exp50-preview.png) | PASS |
| `t48u-exp43` | Combo | SIP-T48U + EXP43 Color Expansion Module | [`t48u-exp43.svg`](./yealink/t48u-exp43.svg) | [`yealink-t48u-exp43-preview.png`](./previews/yealink-t48u-exp43-preview.png) | PASS |
| `t46u-exp43` | Combo | SIP-T46U + EXP43 Color Expansion Module | [`t46u-exp43.svg`](./yealink/t46u-exp43.svg) | [`yealink-t46u-exp43-preview.png`](./previews/yealink-t46u-exp43-preview.png) | PASS |

---

## 3. Snom (31 Diagrams — D8xx, D7xx, D3xx, M900, D8C/D7C/D7 Expansion Modules & Combos)

### 3A. Snom D8, D7, D3, M900 & Expansion Standalone Endpoints (19 Models)

````carousel
![Snom D865](./previews/snom-d865-preview.png)
<!-- slide -->
![Snom D862](./previews/snom-d862-preview.png)
<!-- slide -->
![Snom D815WB](./previews/snom-d815wb-preview.png)
<!-- slide -->
![Snom D815W](./previews/snom-d815w-preview.png)
<!-- slide -->
![Snom D812](./previews/snom-d812-preview.png)
<!-- slide -->
![Snom D810WB](./previews/snom-d810wb-preview.png)
<!-- slide -->
![Snom D810](./previews/snom-d810-preview.png)
<!-- slide -->
![Snom D8C](./previews/snom-d8c-preview.png)
<!-- slide -->
![Snom D787](./previews/snom-d787-preview.png)
<!-- slide -->
![Snom D785](./previews/snom-d785-preview.png)
<!-- slide -->
![Snom D785N](./previews/snom-d785n-preview.png)
<!-- slide -->
![Snom D765](./previews/snom-d765-preview.png)
<!-- slide -->
![Snom D735](./previews/snom-d735-preview.png)
<!-- slide -->
![Snom D717](./previews/snom-d717-preview.png)
<!-- slide -->
![Snom D713](./previews/snom-d713-preview.png)
<!-- slide -->
![Snom D7C](./previews/snom-d7c-preview.png)
<!-- slide -->
![Snom D7](./previews/snom-d7-preview.png)
<!-- slide -->
![Snom D385](./previews/snom-d385-preview.png)
<!-- slide -->
![Snom M900](./previews/snom-m900-preview.png)
````

### 3B. Snom Host Phone + Expansion Module Combos (`D8C`, `D7C`, `D7` — 12 Combos)

````carousel
![Snom D865 + D8C](./previews/snom-d865-d8c-preview.png)
<!-- slide -->
![Snom D862 + D8C](./previews/snom-d862-d8c-preview.png)
<!-- slide -->
![Snom D815W + D8C](./previews/snom-d815w-d8c-preview.png)
<!-- slide -->
![Snom D812 + D8C](./previews/snom-d812-d8c-preview.png)
<!-- slide -->
![Snom D787 + D7C](./previews/snom-d787-d7c-preview.png)
<!-- slide -->
![Snom D785 + D7C](./previews/snom-d785-d7c-preview.png)
<!-- slide -->
![Snom D765 + D7C](./previews/snom-d765-d7c-preview.png)
<!-- slide -->
![Snom D735 + D7C](./previews/snom-d735-d7c-preview.png)
<!-- slide -->
![Snom D785 + D7](./previews/snom-d785-d7-preview.png)
<!-- slide -->
![Snom D765 + D7](./previews/snom-d765-d7-preview.png)
<!-- slide -->
![Snom D735 + D7](./previews/snom-d735-d7-preview.png)
<!-- slide -->
![Snom D717 + D7](./previews/snom-d717-d7-preview.png)
````

| Model ID | Series | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|---|
| `snom-d865` | D8 | Floating 5" Widescreen 10-Key Executive Wi-Fi/BT IP Phone | [`snom-d865.svg`](./snom/snom-d865.svg) | [`snom-d865-preview.png`](./previews/snom-d865-preview.png) | PASS |
| `snom-d862` | D8 | Floating 5" Widescreen 8-Key Business IP Phone | [`snom-d862.svg`](./snom/snom-d862.svg) | [`snom-d862-preview.png`](./previews/snom-d862-preview.png) | PASS |
| `snom-d815wb` | D8 | 5" Color 10-Key Wi-Fi + Bluetooth Cordless Handset IP Phone | [`snom-d815wb.svg`](./snom/snom-d815wb.svg) | [`snom-d815wb-preview.png`](./previews/snom-d815wb-preview.png) | PASS |
| `snom-d815w` | D8 | 5" Color 10-Key Wi-Fi Executive IP Phone | [`snom-d815w.svg`](./snom/snom-d815w.svg) | [`snom-d815w-preview.png`](./previews/snom-d815w-preview.png) | PASS |
| `snom-d812` | D8 | 5" Color 8-Key Business IP Phone | [`snom-d812.svg`](./snom/snom-d812.svg) | [`snom-d812-preview.png`](./previews/snom-d812-preview.png) | PASS |
| `snom-d810wb` | D8 | Compact 4-Key Right-Column Wi-Fi/BT IP Phone | [`snom-d810wb.svg`](./snom/snom-d810wb.svg) | [`snom-d810wb-preview.png`](./previews/snom-d810wb-preview.png) | PASS |
| `snom-d810` | D8 | Compact 4-Key Right-Column Entry IP Phone | [`snom-d810.svg`](./snom/snom-d810.svg) | [`snom-d810-preview.png`](./previews/snom-d810-preview.png) | PASS |
| `snom-d8c` | Expansion | 20-Key Color LCD Expansion Module for D8 Series | [`snom-d8c.svg`](./snom/snom-d8c.svg) | [`snom-d8c-preview.png`](./previews/snom-d8c-preview.png) | PASS |
| `snom-d787` | D7 | Dual-Screen 4.3" + 6-Key Second Screen Flagship IP Phone | [`snom-d787.svg`](./snom/snom-d787.svg) | [`snom-d787-preview.png`](./previews/snom-d787-preview.png) | PASS |
| `snom-d785` | D7 | Dual-Screen 4.3" + 6-Key Second Screen Bluetooth IP Phone | [`snom-d785.svg`](./snom/snom-d785.svg) | [`snom-d785-preview.png`](./previews/snom-d785-preview.png) | PASS |
| `snom-d785n` | D7 | Dual-Screen 4.3" + 6-Key Second Screen Non-BT IP Phone | [`snom-d785n.svg`](./snom/snom-d785n.svg) | [`snom-d785n-preview.png`](./previews/snom-d785n-preview.png) | PASS |
| `snom-d765` | D7 | 3.5" Color + 4 Right Keys + 2×6 LED Strip IP Phone | [`snom-d765.svg`](./snom/snom-d765.svg) | [`snom-d765-preview.png`](./previews/snom-d765-preview.png) | PASS |
| `snom-d735` | D7 | 8-Key 2.7" Sensor-Driven Color IP Phone | [`snom-d735.svg`](./snom/snom-d735.svg) | [`snom-d735-preview.png`](./previews/snom-d735-preview.png) | PASS |
| `snom-d717` | D7 | 3-Key Right-Column 2.8" Color IP Phone | [`snom-d717.svg`](./snom/snom-d717.svg) | [`snom-d717-preview.png`](./previews/snom-d717-preview.png) | PASS |
| `snom-d713` | D7 | 4-Key Right-Column 2.8" Color IP Phone | [`snom-d713.svg`](./snom/snom-d713.svg) | [`snom-d713-preview.png`](./previews/snom-d713-preview.png) | PASS |
| `snom-d7c` | Expansion | 16-Key 6.8" Color LCD Expansion Module for D7 Series | [`snom-d7c.svg`](./snom/snom-d7c.svg) | [`snom-d7c-preview.png`](./previews/snom-d7c-preview.png) | PASS |
| `snom-d7` | Expansion | 18-Key Monochrome Graphical LCD Expansion Module | [`snom-d7.svg`](./snom/snom-d7.svg) | [`snom-d7-preview.png`](./previews/snom-d7-preview.png) | PASS |
| `snom-d385` | D3 | Tilting 4.3" + 12-Key Second-Screen IP Phone | [`snom-d385.svg`](./snom/snom-d385.svg) | [`snom-d385-preview.png`](./previews/snom-d385-preview.png) | PASS |
| `snom-m900` | DECT | Multi-Cell DECT Base Station | [`snom-m900.svg`](./snom/snom-m900.svg) | [`snom-m900-preview.png`](./previews/snom-m900-preview.png) | PASS |
| `snom-d865-d8c` | Combo | Snom D865 + D8C Color Expansion Module | [`snom-d865-d8c.svg`](./snom/snom-d865-d8c.svg) | [`snom-d865-d8c-preview.png`](./previews/snom-d865-d8c-preview.png) | PASS |
| `snom-d862-d8c` | Combo | Snom D862 + D8C Color Expansion Module | [`snom-d862-d8c.svg`](./snom/snom-d862-d8c.svg) | [`snom-d862-d8c-preview.png`](./previews/snom-d862-d8c-preview.png) | PASS |
| `snom-d815w-d8c` | Combo | Snom D815W + D8C Color Expansion Module | [`snom-d815w-d8c.svg`](./snom/snom-d815w-d8c.svg) | [`snom-d815w-d8c-preview.png`](./previews/snom-d815w-d8c-preview.png) | PASS |
| `snom-d812-d8c` | Combo | Snom D812 + D8C Color Expansion Module | [`snom-d812-d8c.svg`](./snom/snom-d812-d8c.svg) | [`snom-d812-d8c-preview.png`](./previews/snom-d812-d8c-preview.png) | PASS |
| `snom-d787-d7c` | Combo | Snom D787 + D7C Color Expansion Module | [`snom-d787-d7c.svg`](./snom/snom-d787-d7c.svg) | [`snom-d787-d7c-preview.png`](./previews/snom-d787-d7c-preview.png) | PASS |
| `snom-d785-d7c` | Combo | Snom D785 + D7C Color Expansion Module | [`snom-d785-d7c.svg`](./snom/snom-d785-d7c.svg) | [`snom-d785-d7c-preview.png`](./previews/snom-d785-d7c-preview.png) | PASS |
| `snom-d765-d7c` | Combo | Snom D765 + D7C Color Expansion Module | [`snom-d765-d7c.svg`](./snom/snom-d765-d7c.svg) | [`snom-d765-d7c-preview.png`](./previews/snom-d765-d7c-preview.png) | PASS |
| `snom-d735-d7c` | Combo | Snom D735 + D7C Color Expansion Module | [`snom-d735-d7c.svg`](./snom/snom-d735-d7c.svg) | [`snom-d735-d7c-preview.png`](./previews/snom-d735-d7c-preview.png) | PASS |
| `snom-d785-d7` | Combo | Snom D785 + D7 Expansion Module | [`snom-d785-d7.svg`](./snom/snom-d785-d7.svg) | [`snom-d785-d7-preview.png`](./previews/snom-d785-d7-preview.png) | PASS |
| `snom-d765-d7` | Combo | Snom D765 + D7 Expansion Module | [`snom-d765-d7.svg`](./snom/snom-d765-d7.svg) | [`snom-d765-d7-preview.png`](./previews/snom-d765-d7-preview.png) | PASS |
| `snom-d735-d7` | Combo | Snom D735 + D7 Expansion Module | [`snom-d735-d7.svg`](./snom/snom-d735-d7.svg) | [`snom-d735-d7-preview.png`](./previews/snom-d735-d7-preview.png) | PASS |
| `snom-d717-d7` | Combo | Snom D717 + D7 Expansion Module | [`snom-d717-d7.svg`](./snom/snom-d717-d7.svg) | [`snom-d717-d7-preview.png`](./previews/snom-d717-d7-preview.png) | PASS |

---

## 4. Polycom (6 Models — VVX x50, SoundPoint IP 335, Trio 8800)

````carousel
![Polycom VVX 450](./previews/polycom-vvx-450-preview.png)
<!-- slide -->
![Polycom VVX 350](./previews/polycom-vvx-350-preview.png)
<!-- slide -->
![Polycom VVX 250](./previews/polycom-vvx-250-preview.png)
<!-- slide -->
![Polycom VVX 150](./previews/polycom-vvx-150-preview.png)
<!-- slide -->
![Polycom SoundPoint IP 335](./previews/polycom-spip-335-preview.png)
<!-- slide -->
![Polycom Trio 8800](./previews/polycom-trio-8800-preview.png)
````

| Model ID | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|
| `vvx-450` | 12-Line 4.3" Color Executive IP Phone | [`vvx-450.svg`](./polycom/vvx-450.svg) | [`polycom-vvx-450-preview.png`](./previews/polycom-vvx-450-preview.png) | PASS |
| `vvx-350` | 6-Line 3.5" Color Mid-Range IP Phone | [`vvx-350.svg`](./polycom/vvx-350.svg) | [`polycom-vvx-350-preview.png`](./previews/polycom-vvx-350-preview.png) | PASS |
| `vvx-250` | 4-Line 2.8" Color Business IP Phone | [`vvx-250.svg`](./polycom/vvx-250.svg) | [`polycom-vvx-250-preview.png`](./previews/polycom-vvx-250-preview.png) | PASS |
| `vvx-150` | 2-Line 2.5" Monochrome Entry IP Phone | [`vvx-150.svg`](./polycom/vvx-150.svg) | [`polycom-vvx-150-preview.png`](./previews/polycom-vvx-150-preview.png) | PASS |
| `spip-335` | 2-Line Backlit SoundPoint IP 335 Desktop Phone | [`spip-335.svg`](./polycom/spip-335.svg) | [`polycom-spip-335-preview.png`](./previews/polycom-spip-335-preview.png) | PASS |
| `trio-8800` | 5" Touch Smart Hub Conference Phone | [`trio-8800.svg`](./polycom/trio-8800.svg) | [`polycom-trio-8800-preview.png`](./previews/polycom-trio-8800-preview.png) | PASS |

---

## 5. Cisco (5 Models — 8800, 7800, SPA500, SPA100 Series)

````carousel
![Cisco CP-8841](./previews/cisco-cp-8841-preview.png)
<!-- slide -->
![Cisco CP-7841](./previews/cisco-cp-7841-preview.png)
<!-- slide -->
![Cisco SPA504G](./previews/cisco-spa504g-preview.png)
<!-- slide -->
![Cisco SPA112](./previews/cisco-spa112-preview.png)
<!-- slide -->
![Cisco SPA122](./previews/cisco-spa122-preview.png)
````

| Model ID | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|
| `cp-8841` | 10-Key 5" Widescreen Color IP Phone | [`cp-8841.svg`](./cisco/cp-8841.svg) | [`cisco-cp-8841-preview.png`](./previews/cisco-cp-8841-preview.png) | PASS |
| `cp-7841` | 4-Line 3.5" Monochrome Business IP Phone | [`cp-7841.svg`](./cisco/cp-7841.svg) | [`cisco-cp-7841-preview.png`](./previews/cisco-cp-7841-preview.png) | PASS |
| `spa504g` | 4-Line Backlit Small Business IP Phone | [`spa504g.svg`](./cisco/spa504g.svg) | [`cisco-spa504g-preview.png`](./previews/cisco-spa504g-preview.png) | PASS |
| `spa112` | 2-Port FXS Analog Telephone Adapter | [`spa112.svg`](./cisco/spa112.svg) | [`cisco-spa112-preview.png`](./previews/cisco-spa112-preview.png) | PASS |
| `spa122` | 2-Port FXS ATA with Integrated Router | [`spa122.svg`](./cisco/spa122.svg) | [`cisco-spa122-preview.png`](./previews/cisco-spa122-preview.png) | PASS |

---

## 6. Fanvil (5 Models — X-Series, V-Series, i-Series Intercom)

````carousel
![Fanvil X7](./previews/fanvil-x7-preview.png)
<!-- slide -->
![Fanvil X6U](./previews/fanvil-x6u-preview.png)
<!-- slide -->
![Fanvil X4U](./previews/fanvil-x4u-preview.png)
<!-- slide -->
![Fanvil V65](./previews/fanvil-v65-preview.png)
<!-- slide -->
![Fanvil i10V](./previews/fanvil-i10v-preview.png)
````

| Model ID | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|
| `fanvil-x7` | 20-Line 7" Capacitive Touch Enterprise IP Phone | [`fanvil-x7.svg`](./fanvil/fanvil-x7.svg) | [`fanvil-x7-preview.png`](./previews/fanvil-x7-preview.png) | PASS |
| `fanvil-x6u` | Triple-Screen 4.3" + Dual 2.4" DSS Color IP Phone | [`fanvil-x6u.svg`](./fanvil/fanvil-x6u.svg) | [`fanvil-x6u-preview.png`](./previews/fanvil-x6u-preview.png) | PASS |
| `fanvil-x4u` | Dual-Screen 2.8" + 2.4" DSS Color IP Phone | [`fanvil-x4u.svg`](./fanvil/fanvil-x4u.svg) | [`fanvil-x4u-preview.png`](./previews/fanvil-x4u-preview.png) | PASS |
| `fanvil-v65` | Adjustable 4.3" Prime Business IP Phone | [`fanvil-v65.svg`](./fanvil/fanvil-v65.svg) | [`fanvil-v65-preview.png`](./previews/fanvil-v65-preview.png) | PASS |
| `fanvil-i10v` | Mini SIP Video Door Intercom | [`fanvil-i10v.svg`](./fanvil/fanvil-i10v.svg) | [`fanvil-i10v-preview.png`](./previews/fanvil-i10v-preview.png) | PASS |

---

## 7. Gigaset (3 Models — N510, N670, N870 DECT IP Systems)

````carousel
![Gigaset N510 IP PRO](./previews/gigaset-gigaset-n510-preview.png)
<!-- slide -->
![Gigaset N670 IP PRO](./previews/gigaset-gigaset-n670-preview.png)
<!-- slide -->
![Gigaset N870 IP PRO](./previews/gigaset-gigaset-n870-preview.png)
````

| Model ID | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|
| `gigaset-n510` | N510 IP PRO Single-Cell DECT Base Station | [`gigaset-n510.svg`](./gigaset/gigaset-n510.svg) | [`gigaset-gigaset-n510-preview.png`](./previews/gigaset-gigaset-n510-preview.png) | PASS |
| `gigaset-n670` | N670 IP PRO DECT Base Station | [`gigaset-n670.svg`](./gigaset/gigaset-n670.svg) | [`gigaset-gigaset-n670-preview.png`](./previews/gigaset-gigaset-n670-preview.png) | PASS |
| `gigaset-n870` | N870 IP PRO Multi-Cell DECT Base Station | [`gigaset-n870.svg`](./gigaset/gigaset-n870.svg) | [`gigaset-gigaset-n870-preview.png`](./previews/gigaset-gigaset-n870-preview.png) | PASS |

---

## 8. Algo (3 Models — 8180 Alerter, 8301 Paging Adapter, 8028 Doorphone)

````carousel
![Algo 8180 SIP Audio Alerter](./previews/algo-8180-preview.png)
<!-- slide -->
![Algo 8301 IP Paging Adapter](./previews/algo-8301-preview.png)
<!-- slide -->
![Algo 8028 SIP Doorphone](./previews/algo-8028-preview.png)
````

| Model ID | Description | Canonical SVG | Preview PNG | QA |
|---|---|---|---|---|
| `algo-8180` | 8180 SIP Audio Alerter (G2) | [`algo-8180.svg`](./algo/algo-8180.svg) | [`algo-8180-preview.png`](./previews/algo-8180-preview.png) | PASS |
| `algo-8301` | 8301 IP Paging Adapter & Scheduler | [`algo-8301.svg`](./algo/algo-8301.svg) | [`algo-8301-preview.png`](./previews/algo-8301-preview.png) | PASS |
| `algo-8028` | 8028 SIP Doorphone Intercom + Controller | [`algo-8028.svg`](./algo/algo-8028.svg) | [`algo-8028-preview.png`](./previews/algo-8028-preview.png) | PASS |

## Added canonical catalog coverage (October 26, 2026)

The 47 previously missing models now have reference-guided SVG schematics and 1640×1500 PNG previews. These additions are not photograph traces. Physical-control distinctions were researched from manufacturer documentation and reviewed across vendor groups; all additions pass XML/ID/reference validation. Model-specific source notes are in `references/added-models-2026-10-26-sources.json`. The historical gallery and its sign-off statements above describe the original gallery; they do not assert photo-exact fidelity for these additions.
