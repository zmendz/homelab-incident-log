# HP All-in-One 22-df RAM Upgrade: 4GB → 16GB Dual-Channel

Upgrading an HP All-in-One 22-df0xxx from a single 4GB stick to a 16GB (2×8GB) dual-channel kit. The machine was running out of memory and paging to disk constantly. After the upgrade, everything fits in RAM with room to spare.

![Inside the HP 22-df with the new RAM installed](images/hero-ram-installed.jpg)

---

## System

| Component | Details |
|---|---|
| Model | HP All-in-One 22-df0xxx (22-df0222) |
| Motherboard | MODEL: N14C (Monk) |
| CPU | AMD Athlon Gold 3150U with Radeon Graphics (2.40 GHz) |
| Graphics | AMD Radeon Graphics (integrated, shares system RAM) |
| Storage | 238 GB NVMe SSD |
| OS | Windows 11 Home 26H2 |
| Memory slots | 2× DDR4 SO-DIMM (260-pin) |
| Max supported memory | 16 GB |

---

## The Problem

With only 4GB installed, and 592MB of that reserved for the integrated GPU, the system had **3.4GB usable** and was under constant memory pressure.

| Metric | Value |
|---|---|
| Memory in use | 3.1 / 3.4 GB (**91%**) |
| Available | 320 MB |
| Committed | **7.4 / 10.2 GB** |
| Slots used | 1 of 2 |
| Channel mode | Single-channel |

The **committed** value is what matters most. Windows needed more than twice the physical RAM, so it leaned heavily on the page file on the SSD. Single-channel memory also halves the bandwidth available to the integrated graphics.

![Task Manager before the upgrade](images/01-taskmgr-before.png)

![System info before the upgrade](images/02-about-before.png)

---

## Parts

| Part | Details |
|---|---|
| **New:** PNY Performance 16GB kit | MN16GK2D43200-TB, 2×8GB DDR4-3200 (PC4-25600), CL22, 1.2V, SO-DIMM, no XMP |
| **Removed:** SK Hynix 4GB | HMA851S6DJR6N-XN, DDR4-3200 SO-DIMM (stock HP module) |

![PNY kit, front of package](images/03-pny-package-front.png)

![PNY kit, spec table](images/04-pny-package-back.png)

![PNY modules](images/05-pny-modules.png)

### Compatibility notes

- **Form factor:** this all-in-one uses laptop-size **SO-DIMM** modules, not desktop DIMMs. The PNY package is labeled "Notebook."
- **Speed:** the Athlon Gold 3150U supports DDR4-2400 at most. The 3200MHz modules downclock to 2400 automatically. That's expected and harmless, since DDR4 is backward compatible.
- **Capacity:** 2×8GB = 16GB, the platform maximum.
- **Matched kit:** two identical modules give reliable dual-channel operation.

---

## Pre-Work Checks

### Baseline memory configuration

```powershell
Get-CimInstance Win32_PhysicalMemory | Select BankLabel, Capacity, Speed, ConfiguredClockSpeed, Manufacturer, PartNumber
```

```
BankLabel            : P0 CHANNEL B
Capacity             : 4294967296
Speed                : 3200
ConfiguredClockSpeed : 2400
Manufacturer         : Hynix
PartNumber           : HMA851S6DJR6N-XN
```

One module, in Channel B only. The stick is rated 3200 but configured at 2400, which confirms the CPU's memory speed cap.

![Baseline PowerShell output](images/06-powershell-before.png)

### BitLocker / Device Encryption status

Hardware changes can sometimes trigger a BitLocker recovery prompt at boot, so I checked encryption status before opening the case:

```powershell
manage-bde -status C:
```

```
Conversion Status:    Fully Decrypted
Protection Status:    Protection Off
Key Protectors:       None Found
```

The drive isn't encrypted, so there was no recovery key to back up. If protection had been on, I'd have saved the 48-digit recovery key off-device before starting:

```powershell
manage-bde -protectors -get C:
```

---

## Teardown

### Tools

- Plastic pry tool / spudger
- Phillips screwdriver
- Towel or soft mat for the screen
- Anti-static precautions (grounded to bare chassis metal)

### Key finding: this chassis opens from the front

The rear cover is **not** the way in. On the 22-df, the **display panel lifts off the front** to expose the motherboard. Prying at the rear cover won't get you to the RAM.

The wire stand doesn't need to come off first. Its ends hook into pivot holes rather than sliding off.

**Reference:** [HP Support: HP 22, 24 and 27 AiO disassembly video](https://www.youtube.com/watch?v=wGXDMsTE5zM). The memory section starts at 3:37.

### Steps

1. **Fully shut down.** Use Shift + Shut down so Windows doesn't hibernate. Unplug power and all cables.
2. **Lay the unit screen-down** on a towel.
3. **Remove the display panel** from the front following the HP video, and support it so no cable is under tension.
4. **Disconnect the backlight cable** (connector labeled *Backlight*, near CN15). Peel back the fabric tape and pull the plug straight out, **parallel to the board**, gripping the plug body and never the wires. Keep the tape for reassembly.

![Chassis opened from the front](images/07-chassis-open.jpg)

![Backlight cable connector](images/08-backlight-connector.jpg)

5. **Locate the RAM shield.** It's the perforated metal shield with a foam pad on top, to the left of the CPU heat pipe. The large perforated cage in the center of the chassis is the drive bay, not the RAM.
6. **Remove the shield lid.** It's a snap-on lid over a soldered frame, with no screws. Lift gently from one edge with a plastic tool and work around. Leave the foam pad attached.

![RAM shield in place](images/09-ram-shield.png)

> ⚠️ **Don't touch screws 1, 2, 3** on the copper CPU plate next to the shield. They hold the heatsink. Loosening them breaks the thermal paste contact and means repasting the CPU.

---

## Installation

![Original 4GB HP/Hynix module](images/10-ram-before.jpg)

1. **Remove the original module.** Spread the side clips; the module pops up at about 30°, then slides out.
2. **Orient the new modules** label-side up, with the off-center notch in the gold edge lined up with the key in the slot. If it won't go in fully, flip it over. Never force it.
3. **Fill the lower slot first.** The slots are stacked, and the upper module blocks access to the lower one.
4. **Insert at about 30°** until the gold contacts are almost fully hidden, then **press flat** until both side clips lock.
5. Repeat for the upper slot.
6. **Check that both modules sit flat and level** with both clips engaged. A module raised on one side is the most common reason only half the RAM is detected.

![Both PNY modules installed](images/hero-ram-installed.jpg)

7. Snap the shield lid back on, reconnect the backlight cable fully seated (re-apply the tape), and reassemble the display.

> 💡 **First boot may be slow or briefly show a black screen** while the system retrains memory. Don't cut power. A one-time "memory size changed" message is also normal.

---

## Results

### Memory configuration

```
BankLabel            : P0 CHANNEL A
Capacity             : 8589934592
Speed                : 3200
ConfiguredClockSpeed : 2400
Manufacturer         : Unknown
PartNumber           : M4S08S681QMMM52-12

BankLabel            : P0 CHANNEL B
Capacity             : 8589934592
Speed                : 3200
ConfiguredClockSpeed : 2400
Manufacturer         : Unknown
PartNumber           : M4S08S681QMMM52-12
```

Both channels are populated, so the system now runs in **dual-channel mode**.

`Manufacturer: Unknown` is normal for PNY modules. Windows just doesn't map PNY's manufacturer ID to a name, and it has no effect on operation.

![PowerShell output after the upgrade](images/12-powershell-after.png)

### Before vs. after

| Metric | Before | After |
|---|---|---|
| Installed RAM | 4.0 GB | **16.0 GB** |
| Usable RAM | 3.4 GB | **13.9 GB** |
| Slots used | 1 of 2 | **2 of 2** |
| Channel mode | Single | **Dual** |
| Speed | 2400 MT/s | 2400 MT/s |
| Memory in use | 91% | **35%** |
| Available | 320 MB | **9.2 GB** |
| Committed | 7.4 / 10.2 GB | **5.5 / 20.7 GB** |
| Hardware reserved (iGPU) | 592 MB | 2.1 GB |

![Task Manager after the upgrade](images/13-taskmgr-after.png)

### What changed

- **No more memory pressure.** Committed memory now fits well within physical RAM, so Windows no longer pages heavily to the SSD.
- **About double the memory bandwidth** from dual-channel, which matters a lot on an APU whose integrated graphics share system RAM.
- **The iGPU reservation grew from 592MB to 2.1GB.** The integrated Radeon graphics claims more memory when more is available, which is why usable RAM is 13.9GB rather than 16GB. This is expected.

---

## Lessons Learned

- **Check how the chassis opens before prying.** Many HP 22-series all-in-ones open from the front, not the rear.
- **Confirm SO-DIMM vs. DIMM** before buying. Package wording like "Notebook" is the quickest tell.
- **Read the CPU's memory speed limit.** Higher-rated RAM works but runs at the CPU's maximum.
- **Record a baseline first** (Task Manager and PowerShell), so the improvement is measurable, not just a feeling.
- **Check encryption status before hardware changes**, and back up the recovery key if protection is on.
- **Photograph every cable before disconnecting it.**

---

## References

- [HP Support: HP 22, 24 and 27 AiO disassembly video](https://www.youtube.com/watch?v=wGXDMsTE5zM)
- [Crucial: HP 22-df0201d All-in-One memory specs](https://crucial.com/compatible-upgrade-for/HP/hp-22-df0201d-all-in-one) (same series and CPU: 2 slots, 16GB max)
