# 08 — 3-Inch (80 mm) Thermal Printer Setup (`Caysn PSF-KP307`) on Ubuntu 26.04

Complete, tested guide for installing and configuring a **Caysn / Shreyans PSF-KP307** (`4b43:3830`) **80 mm (3-inch)** USB thermal receipt printer on **Ubuntu 26.04 LTS** using CUPS and the open-source **`klirichek/zj-58`** driver (`zj80.ppd`).

> **Why this works without a vendor Linux driver:**  
> Shreyans/Caysn only provides Windows and Mac drivers, and Ubuntu's `apt` repo does not include an 80 mm thermal driver. However, `klirichek/zj-58` includes a native **80 mm PPD (`zj80.ppd`)** whose `cupsModelNumber: 560` tells the unmodified `rastertozj` filter to print full **70 mm / 560 dots** width on 80 mm paper.

---

## 1. Detect the Printer via USB

Plug the printer in via USB and verify Ubuntu detects it:

```bash
lsusb
```

Expected output:
```text
Bus 001 Device 008: ID 4b43:3830 Caysn PSF-KP307
```

Get its exact CUPS USB URI:

```bash
sudo lpinfo -v | grep -i usb
```

Expected output (your serial number may differ):
```text
direct usb://Caysn/PSF-KP307?serial=3C34A1A593D0
```

---

## 2. Build & Install `klirichek/zj-58` on Ubuntu 26.04

Ubuntu 26.04 ships **CMake 4.2+** and a newer **GCC**, so pass the compatibility flags below to build cleanly:

```bash
sudo apt install -y git cmake build-essential libcups2-dev libcupsimage2-dev
git clone https://github.com/klirichek/zj-58.git ~/zj-58
cd ~/zj-58
rm -rf ~/zj-58/build && mkdir ~/zj-58/build && cd ~/zj-58/build
cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DCMAKE_C_FLAGS="-std=gnu17 -Wno-incompatible-pointer-types" ..
cmake --build .
sudo make install
```

> Do **not** edit `rastertozj.c` (`384` → `576`). `rastertozj` reads the dot width dynamically from `*cupsModelNumber` inside `zj80.ppd`.

---

## 3. Add `Caysn80` with `zj80.ppd` & Set as Default

Replace the USB URI below if yours has a different serial number:

```bash
sudo lpadmin -p Caysn80 -E -v "usb://Caysn/PSF-KP307?serial=3C34A1A593D0" -P ~/zj-58/zj80.ppd
sudo lpadmin -d Caysn80
sudo systemctl restart cups
```

If an old unplugged printer (e.g., `ThermalPrinter-GRAPHICS`) is still registered and intercepting Chrome print jobs, remove it:

```bash
sudo lpadmin -x ThermalPrinter-GRAPHICS
```

---

## 4. Configure Auto-Cutter & Prevent Double-Cutting

Use a taller page height (`X70MMY210MM`) and `CutMedia=EndOfJob` so Chrome does not split a receipt with top/bottom padding across two 65 mm pages and cut twice:

```bash
sudo lpoptions -p Caysn80 -o PageSize=X70MMY210MM -o OptionCutter=True -o CutMedia=EndOfJob -o FeedDist=6feed21mm
```

Verify active options:

```bash
lpstat -p -d
lpoptions -l
```

---

## 5. Test Full 3-Inch Print Width

```bash
echo "123456789012345678901234567890123456789012345678" | lp
```

You should get a full 3-inch wide line with minimal left margin and a single clean cut at the end.

---

## 6. Clear Chrome Cache & Reload/Reboot

Chrome caches printer paper sizes and CSS. After changing CUPS settings or web app styles:

```bash
rm -rf ~/.cache/google-chrome/* && sudo reboot
```

---

## 7. Quick Troubleshooting Notes

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| Prints only 2 inches wide (48 mm) | Using `pos58.ppd` (`X48MM`, 136 pt printable) | Switch to `~/zj-58/zj80.ppd` (`X70MM`) |
| Junk/garbage characters | Edited `pos58.ppd` or `rastertozj.c` manually | Use unmodified `rastertozj` + native `zj80.ppd`, power-cycle printer |
| Cutter cuts **twice** per receipt | `X70MMY65MM` + `CutMedia=EndOfPage` splits tall receipts into 2 pages | Set `PageSize=X70MMY210MM` and `CutMedia=EndOfJob` |
| Chrome prints to old printer | Old queue still exists in CUPS | `sudo lpadmin -x ThermalPrinter-GRAPHICS` and restart Chrome |
| `keshav.local` fails to resolve | `avahi-daemon` stopped or router isolates 2.4/5 GHz mDNS | Run `sudo systemctl enable --now avahi-daemon`, or connect by IP |
