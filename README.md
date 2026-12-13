# Pink tint on a Radeon RX 560 DVI display in macOS Tahoe

> **Original work and credits**
>
> The [published `patch-edid.rb` example](https://gist.github.com/adaugherity/7435890) is **adaugherity’s** fork of **BugRoger’s** script. **headkaze (Ben Baker)** develops [Hackintool](https://github.com/benbaker76/Hackintool). This guide describes the RX 560 DVI case.

[![guide · Tahoe](https://img.shields.io/badge/guide-Tahoe-166b72?style=flat)](https://github.com/kaoskinkae/Pink-RX560-DVI-macOS-Tahoe#readme)

A step-by-step guide to fixing the pink/magenta color tint issue on DVI monitors connected to an **AMD Radeon RX 560** (and potentially other Polaris GPUs) running **macOS Tahoe**.

---

## 📋 Prerequisites

* A monitor or TV **actively connected via DVI** throughout the entire process.
* **[Hackintool](https://github.com/benbaker76/Hackintool)** (v5.0.9 or newer) to verify the display connection.
* The **`patch-edid.rb`** Ruby script (used to force RGB color mode instead of YCbCr).

---

## 🛠️ Step-by-Step Instructions

### 1. Generate the Display Override File
1. Open **Terminal**.
2. Review the source of `patch-edid.rb` and run the trusted script from its directory with `ruby patch-edid.rb`.
3. This will generate a folder named **`DisplayVendorID-xxxx`** (containing your connected monitors' profiles, such as LG-DVI and HDMI) inside your active user's home directory (`~/`).

### 2. Prepare the Overrides Folder
1. Open your **Downloads** folder (`~/Downloads`).
2. Create a new, empty folder named **`Overrides`**.
3. Move the generated **`DisplayVendorID-xxxx`** folder inside `~/Downloads/Overrides/`.

### 3. Copy the Configuration to the System Library
Back up any existing overrides first. Check that the staging folder contains only the intended monitor profile. Run the following commands in **Terminal** to create the target directory and copy the files safely:

```bash
sudo mkdir -p /Library/Displays/Contents/Resources/Overrides
sudo ditto ~/Downloads/Overrides /Library/Displays/Contents/Resources/Overrides
```

> **⚠️ Important Path Note:** Make sure the files go into `/Library/Displays/...` (**Macintosh HD / Library**) and **NOT** `/System/Library/Displays/...` (**Macintosh HD / System / Library**), which is read-only in modern macOS versions.

### 4. Reboot and Verify
1. **Restart** your Mac (keep the DVI monitor connected).
2. Once booted, compare the same neutral gray image on both displays if possible.
3. *(Optional)* Open **Hackintool** (v5.0.9+) and check the **Displays** tab to confirm the monitor is now running in RGB mode.

---

## Rollback

If the image worsens, remove only the profile you added, restore any previous version and restart. Leave other vendor profiles intact.

## Reference path

<img width="914" height="462" alt="Screenshot" src="https://github.com/user-attachments/assets/3bb133f9-b451-4994-863e-600f2931160e" />

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
