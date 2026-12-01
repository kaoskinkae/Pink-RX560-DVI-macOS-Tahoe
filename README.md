# 🎨 Fix: Pink/Magenta Screen Tint on RX 560 (DVI) in macOS Tahoe

A step-by-step guide to fixing the pink/magenta color tint issue on DVI monitors connected to an **AMD Radeon RX 560** (and potentially other Polaris GPUs) running **macOS Tahoe**.

---

## 📋 Prerequisites

* A monitor or TV **actively connected via DVI** throughout the entire process.
* **[Hackintool](https://github.com)** (v5.0.9 or newer) to verify the display connection.
* The **`patch-edid.rb`** Ruby script (used to force RGB color mode instead of YCbCr).

---

## 🛠️ Step-by-Step Instructions

### 1. Generate the Display Override File
1. Open **Terminal**.
2. Run the `patch-edid.rb` script with administrator privileges (`sudo ruby path/to/patch-edid.rb`).
3. This will generate a folder named **`DisplayVendorID-xxxx`** (containing your connected monitors' profiles, such as LG-DVI and HDMI) inside your active user's home directory (`~/`).

### 2. Prepare the Overrides Folder
1. Open your **Downloads** folder (`~/Downloads`).
2. Create a new folder named **`Overrides`**.
3. Move the generated **`DisplayVendorID-xxxx`** folder inside `~/Downloads/Overrides/`.

### 3. Copy the Configuration to the System Library
Run the following commands in **Terminal** to create the target directory and copy the files safely:

```bash
sudo mkdir -p /Library/Displays/Contents/Resources/Overrides
sudo ditto ~/Downloads/Overrides /Library/Displays/Contents/Resources/Overrides
```

> **⚠️ Important Path Note:** Make sure the files go into `/Library/Displays/...` (**Macintosh HD / Library**) and **NOT** `/System/Library/Displays/...` (**Macintosh HD / System / Library**), which is read-only in modern macOS versions.

### 4. Reboot and Verify
1. **Restart** your Mac (keep the DVI monitor connected).
2. Once booted, the pink tint should be completely gone.
3. *(Optional)* Open **Hackintool** (v5.0.9+) and check the **Displays** tab to confirm the monitor is now running in RGB mode.

---

## 📸 Reference Path
![Correct folder location](https://githubusercontent.com)


<img width="914" height="462" alt="Captura de pantalla 2026-11-11 a las 14 18 46" src="https://github.com/user-attachments/assets/3bb133f9-b451-4994-863e-600f2931160e" />


