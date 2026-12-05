Welcome to Termux

Docs:       https://doc.termux.com
Community:  https://community.termux.com

Working with packages:
 - Search:  pkg search <query>
 - Install: pkg install <package>
 - Upgrade: pkg upgrade

Report issues at https://bugs.termux.com
~ $ pkg update -y && pkg install python tesseract -y
Hit:1 https://termux.net stable InRelease
All packages are up to date.
python is already the newest version (3.13.13-1).
Installing:
  tesseract

Installing dependencies:
  brotli      libandroid-execinfo  libpixman  libxdmcp
  fontconfig  libandroid-shmem     libpng     libxext
  freetype    libarchive           libtiff    libxft
  fribidi     libcairo             libwebp    libxrender
  giflib      libgraphite          libx11     openjpeg
  harfbuzz    libjpeg-turbo        libxau     pango
  leptonica   liblzo               libxcb     ttf-dejavu

Recommended packages:
  xorg-xauth

Summary:
  Upgrading: 0, Installing: 29, Removing: 0, Not Upgrading: 0
  Download size: 21.4 MB
  Space needed: 98.3 MB

Get:1 https://termux.net stable/main aarch64 brotli aarch64 1.2.0 [341 kB]
Get:2 https://termux.net stable/main aarch64 libpng aarch64 1.6.58 [196 kB]
Get:3 https://termux.net stable/main aarch64 freetype aarch64 2.14.3 [411 kB]
Get:4 https://termux.net stable/main aarch64 ttf-dejavu all 2.37-8 [2460 kB]
Get:5 https://termux.net stable/main aarch64 fontconfig aarch64 2.18.1 [126 kB]
Get:6 https://termux.net stable/main aarch64 fribidi aarch64 1.0.16-1 [64.5 kB]
Get:7 https://termux.net stable/main aarch64 giflib aarch64 5.2.2-2 [18.3 kB]
Get:8 https://termux.net stable/main aarch64 libandroid-shmem aarch64 0.7 [7140 B]
Get:9 https://termux.net stable/main aarch64 libandroid-execinfo aarch64 0.1-3 [15.0 kB]
Get:10 https://termux.net stable/main aarch64 liblzo aarch64 2.10-5 [69.6 kB]
Get:11 https://termux.net stable/main aarch64 libpixman aarch64 0.46.4-1 [158 kB]
Get:12 https://termux.net stable/main aarch64 libxau aarch64 1.0.12-2 [9124 B]
Get:13 https://termux.net stable/main aarch64 libxdmcp aarch64 1.1.5-2 [24.4 kB]
Get:14 https://termux.net stable/main aarch64 libxcb aarch64 1.17.0-1 [914 kB]
Get:15 https://termux.net stable/main aarch64 libx11 aarch64 1.8.13 [1909 kB]
Get:16 https://termux.net stable/main aarch64 libxext aarch64 1.3.7 [98.0 kB]
Get:17 https://termux.net stable/main aarch64 libxrender aarch64 0.9.12-1 [24.6 kB]
Get:18 https://termux.net stable/main aarch64 libcairo aarch64 1.18.4-2 [485 kB]
Get:19 https://termux.net stable/main aarch64 libgraphite aarch64 1.3.15 [82.0 kB]
Get:20 https://termux.net stable/main aarch64 harfbuzz aarch64 14.2.1 [830 kB]
Get:21 https://termux.net stable/main aarch64 libjpeg-turbo aarch64 3.1.4.1 [383 kB]
Get:22 https://termux.net stable/main aarch64 libtiff aarch64 4.7.1 [839 kB]
Get:23 https://termux.net stable/main aarch64 libwebp aarch64 1.6.0-1 [331 kB]
Get:24 https://termux.net stable/main aarch64 openjpeg aarch64 2.5.4 [150 kB]
Get:25 https://termux.net stable/main aarch64 leptonica aarch64 1.87.0 [939 kB]
Get:26 https://termux.net stable/main aarch64 libarchive aarch64 3.8.8 [393 kB]
Get:27 https://termux.net stable/main aarch64 libxft aarch64 2.3.9-1 [47.9 kB]
Get:28 https://termux.net stable/main aarch64 pango aarch64 1.57.1 [360 kB]
Get:29 https://termux.net stable/main aarch64 tesseract aarch64 5.5.2 [9694 kB]
Fetched 21.4 MB in 38s (567 kB/s)
Selecting previously unselected package brotli.
(Reading database ... 14474 files and directories currently installed.)
Preparing to unpack .../00-brotli_1.2.0_aarch64.deb ...
Unpacking brotli (1.2.0) ...
Selecting previously unselected package libpng.
Preparing to unpack .../01-libpng_1.6.58_aarch64.deb ...
Unpacking libpng (1.6.58) ...
Selecting previously unselected package freetype.
Preparing to unpack .../02-freetype_2.14.3_aarch64.deb ...
Unpacking freetype (2.14.3) ...
Selecting previously unselected package ttf-dejavu.
Preparing to unpack .../03-ttf-dejavu_2.37-8_all.deb ...
Unpacking ttf-dejavu (2.37-8) ...
Selecting previously unselected package fontconfig.
Preparing to unpack .../04-fontconfig_2.18.1_aarch64.deb ...
Unpacking fontconfig (2.18.1) ...
Selecting previously unselected package fribidi.
Preparing to unpack .../05-fribidi_1.0.16-1_aarch64.deb ...
Unpacking fribidi (1.0.16-1) ...
Selecting previously unselected package giflib.
Preparing to unpack .../06-giflib_5.2.2-2_aarch64.deb ...
Unpacking giflib (5.2.2-2) ...
Selecting previously unselected package libandroid-shmem.
Preparing to unpack .../07-libandroid-shmem_0.7_aarch64.deb ...
Unpacking libandroid-shmem (0.7) ...
Selecting previously unselected package libandroid-execinfo.
Preparing to unpack .../08-libandroid-execinfo_0.1-3_aarch64.deb ...
Unpacking libandroid-execinfo (0.1-3) ...
Selecting previously unselected package liblzo.
Preparing to unpack .../09-liblzo_2.10-5_aarch64.deb ...
Unpacking liblzo (2.10-5) ...
Selecting previously unselected package libpixman.
Preparing to unpack .../10-libpixman_0.46.4-1_aarch64.deb ...
Unpacking libpixman (0.46.4-1) ...
Selecting previously unselected package libxau.
Preparing to unpack .../11-libxau_1.0.12-2_aarch64.deb ...
Unpacking libxau (1.0.12-2) ...
Selecting previously unselected package libxdmcp.
Preparing to unpack .../12-libxdmcp_1.1.5-2_aarch64.deb ...
Unpacking libxdmcp (1.1.5-2) ...
Selecting previously unselected package libxcb.
Preparing to unpack .../13-libxcb_1.17.0-1_aarch64.deb ...
Unpacking libxcb (1.17.0-1) ...
Selecting previously unselected package libx11.
Preparing to unpack .../14-libx11_1.8.13_aarch64.deb ...
Unpacking libx11 (1.8.13) ...
Selecting previously unselected package libxext.
Preparing to unpack .../15-libxext_1.3.7_aarch64.deb ...
Unpacking libxext (1.3.7) ...
Selecting previously unselected package libxrender.
Preparing to unpack .../16-libxrender_0.9.12-1_aarch64.deb ...
Unpacking libxrender (0.9.12-1) ...
Selecting previously unselected package libcairo.
Preparing to unpack .../17-libcairo_1.18.4-2_aarch64.deb ...
Unpacking libcairo (1.18.4-2) ...
Selecting previously unselected package libgraphite.
Preparing to unpack .../18-libgraphite_1.3.15_aarch64.deb ...
Unpacking libgraphite (1.3.15) ...
Selecting previously unselected package harfbuzz.
Preparing to unpack .../19-harfbuzz_14.2.1_aarch64.deb ...
Unpacking harfbuzz (14.2.1) ...
Selecting previously unselected package libjpeg-turbo.
Preparing to unpack .../20-libjpeg-turbo_3.1.4.1_aarch64.deb ...
Unpacking libjpeg-turbo (3.1.4.1) ...
Selecting previously unselected package libtiff.
Preparing to unpack .../21-libtiff_4.7.1_aarch64.deb ...
Unpacking libtiff (4.7.1) ...
Selecting previously unselected package libwebp.
Preparing to unpack .../22-libwebp_1.6.0-1_aarch64.deb ...
Unpacking libwebp (1.6.0-1) ...
Selecting previously unselected package openjpeg.
Preparing to unpack .../23-openjpeg_2.5.4_aarch64.deb ...
Unpacking openjpeg (2.5.4) ...
Selecting previously unselected package leptonica.
Preparing to unpack .../24-leptonica_1.87.0_aarch64.deb ...
Unpacking leptonica (1.87.0) ...
Selecting previously unselected package libarchive.
Preparing to unpack .../25-libarchive_3.8.8_aarch64.deb ...
Unpacking libarchive (3.8.8) ...
Selecting previously unselected package libxft.
Preparing to unpack .../26-libxft_2.3.9-1_aarch64.deb ...
Unpacking libxft (2.3.9-1) ...
Selecting previously unselected package pango.
Preparing to unpack .../27-pango_1.57.1_aarch64.deb ...
Unpacking pango (1.57.1) ...
Selecting previously unselected package tesseract.
Preparing to unpack .../28-tesseract_5.5.2_aarch64.deb ...
Unpacking tesseract (5.5.2) ...
Setting up libpng (1.6.58) ...
Setting up libpixman (0.46.4-1) ...
Setting up libxdmcp (1.1.5-2) ...
Setting up libgraphite (1.3.15) ...
Setting up libandroid-shmem (0.7) ...
Setting up libarchive (3.8.8) ...
Setting up ttf-dejavu (2.37-8) ...
Setting up libandroid-execinfo (0.1-3) ...
Setting up libxau (1.0.12-2) ...
Setting up fribidi (1.0.16-1) ...
Setting up libjpeg-turbo (3.1.4.1) ...
Setting up giflib (5.2.2-2) ...
Setting up libxcb (1.17.0-1) ...
Setting up liblzo (2.10-5) ...
Setting up openjpeg (2.5.4) ...
Setting up brotli (1.2.0) ...
Setting up libtiff (4.7.1) ...
Setting up libx11 (1.8.13) ...
Setting up freetype (2.14.3) ...
Setting up libxext (1.3.7) ...
>
import json
import csv
import os
import re
import subprocess
from collections import Counter

FILE = "dragon_history.json"

def load_data():
    if os.path.exists(FILE):
        with open(FILE, "r") as f:
            return json.load(f)
    return []

history = load_data()

def save_data():                                                with open(FILE, "w") as f:                                      json.dump(history, f)
                                                            def normalize(value):                                           value = value.strip().upper()
    if value in ("D", "DRAGON"):
        return "D"
    if value in ("T", "TIGER"):
        return "T"
    if value in ("TIE", "DRAW"):
        return "Tie"
    return None

def add_results():
    print("\nEnter D, T or Tie")
    print("Example: D T D Tie T")
    values = input("Results: ").replace(",", " ").split()

    added = 0
    for value in values:
        result = normalize(value)
        if result:
            history.append(result)
            added += 1
        else:
            print("Invalid:", value)

    save_data()
    print("Added:", added, "results")

def analyze():
    if not history:
        print("No results available!")
        return

    counts = Counter(history)
    total = len(history)
    decisions = counts["D"] + counts["T"]

    print("\n===== DRAGON TIGER ANALYSIS =====")
    print("Total rounds:", total)
    print("Dragon:", counts["D"])
    print("Tiger:", counts["T"])
    print("Tie:", counts["Tie"])

    if decisions:
        print("\nWin distribution (excluding Tie)")
        print("Dragon: %.2f%%" %
              (counts["D"] / decisions * 100))
        print("Tiger: %.2f%%" %
              (counts["T"] / decisions * 100))

    recent = history[-20:]
    recent_counts = Counter(recent)
    recent_decisions = recent_counts["D"] + recent_counts["T"]

    print("\n===== LAST 20 ROUNDS =====")
    print("Rounds available:", len(recent))
    print("Dragon:", recent_counts["D"])
    print("Tiger:", recent_counts["T"])
    print("Tie:", recent_counts["Tie"])

    if recent_decisions:
        print("Dragon: %.2f%%" %
              (recent_counts["D"] / recent_decisions * 100))
        print("Tiger: %.2f%%" %
              (recent_counts["T"] / recent_decisions * 100))

    print("\n===== RECENT RESULTS =====")
    print(" ".join(recent))

    print("\n===== CURRENT STREAK =====")
    last = history[-1]
    streak = 0
    for result in reversed(history):
        if result == last:
            streak += 1
        else:
            break

    print(last, "x", streak)

    print("\n===== RESULT TRANSITIONS =====")
    transitions = Counter(
        (history[i], history[i+1])
        for i in range(len(history)-1)
    )
    for pair, number in transitions.items():
        print(pair[0], "->", pair[1], ":", number)

    print("\nNote: Past results cannot guarantee future results.")

def screenshot_scan():
    print("\nScreenshot OCR")
    path = input("Image path: ").strip()

    if not os.path.isfile(path):
        print("Image not found!")
        return

    try:
        from PIL import Image, ImageEnhance, ImageOps

        img = Image.open(path).convert("RGB")
        img = ImageOps.grayscale(img)
        img = ImageEnhance.Contrast(img).enhance(2)
        img = img.resize((img.width * 2, img.height * 2))

        temp = "scan_temp.png"
        img.save(temp)

        result = subprocess.run(
            ["tesseract", temp, "stdout", "--psm", "6"],
            capture_output=True,
            text=True
        )

        text = result.stdout.upper()
        found = re.findall(r"\bTIE\b|\bDRAGON\b|\bTIGER\b|\bD\b|\bT\b", text)

        detected = [normalize(x) for x in found]
        detected = [x for x in detected if x]

        print("\nDetected results:")
        print(detected)

        if detected:
            confirm = input("Save these results? (y/n): ")
            if confirm.lower() == "y":
                history.extend(detected)
                save_data()
                print("Results saved!")
        else:
            print("No results detected. Enter them manually.")

    except Exception as error:
        print("OCR error:", error)

    finally:
        if os.path.exists("scan_temp.png"):
            os.remove("scan_temp.png")

def export_csv():
    with open("dragon_report.csv", "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Round", "Result"])
        for number, result in enumerate(history, 1):
            writer.writerow([number, result])

    print("Report saved: dragon_report.csv")

def delete_last():
    if history:
        removed = history.pop()
        save_data()
        print("Removed:", removed)
    else:
        print("History is empty.")

def reset_history():
    global history
    confirm = input("Delete ALL history? (yes/no): ")
    if confirm.lower() == "yes":
        history = []
        save_data()
        print("History cleared.")

def main():
    while True:
        print("\n==============================")
        print("     DRAGON TIGER PRO")
        print("       ANALYSIS BOARD")
        print("==============================")
        print("1. Add Results")
        print("2. Full Analysis")
        print("3. Screenshot Scan (OCR)")
        print("4. Export CSV Report")
        print("5. Delete Last Result")
        print("6. Reset All History")
        print("7. Exit")

        choice = input("\nSelect: ").strip()

> cat > main.py <<'PY'

import json
import csv
import os
import re
import subprocess
from collections import Counter

FILE = "dragon_history.json"

def load_data():
    if os.path.exists(FILE):
        with open(FILE, "r") as f:
            return json.load(f)
    return []

history = load_data()

def save_data():
    with open(FILE, "w") as f:
        json.dump(history, f)

def normalize(value):
    value = value.strip().upper()
    if value in ("D", "DRAGON"):
        return "D"
    if value in ("T", "TIGER"):
        return "T"
    if value in ("TIE", "DRAW"):
        return "Tie"
    return None

def add_results():
    print("\nEnter D, T or Tie")
    print("Example: D T D Tie T")
    values = input("Results: ").replace(",", " ").split()

    added = 0
    for value in values:
        result = normalize(value)
        if result:
            history.append(result)
            added += 1
        else:
            print("Invalid:", value)

    save_data()
    print("Added:", added, "results")

def analyze():
    if not history:
        print("No results available!")
        return

    counts = Counter(history)
    total = len(history)
    decisions = counts["D"] + counts["T"]

    print("\n===== DRAGON TIGER ANALYSIS =====")
    print("Total rounds:", total)
    print("Dragon:", counts["D"])
    print("Tiger:", counts["T"])
    print("Tie:", counts["Tie"])

    if decisions:
        print("\nWin distribution (excluding Tie)")
        print("Dragon: %.2f%%" %
              (counts["D"] / decisions * 100))
        print("Tiger: %.2f%%" %
              (counts["T"] / decisions * 100))

    recent = history[-20:]
    recent_counts = Counter(recent)
    recent_decisions = recent_counts["D"] + recent_counts["T"]

    print("\n===== LAST 20 ROUNDS =====")
    print("Rounds available:", len(recent))
    print("Dragon:", recent_counts["D"])
    print("Tiger:", recent_counts["T"])
    print("Tie:", recent_counts["Tie"])

    if recent_decisions:
        print("Dragon: %.2f%%" %
              (recent_counts["D"] / recent_decisions * 100))
        print("Tiger: %.2f%%" %
              (recent_counts["T"] / recent_decisions * 100))

    print("\n===== RECENT RESULTS =====")
    print(" ".join(recent))

    print("\n===== CURRENT STREAK =====")
    last = history[-1]
    streak = 0
    for result in reversed(history):
        if result == last:
            streak += 1
        else:
            break

    print(last, "x", streak)

    print("\n===== RESULT TRANSITIONS =====")
    transitions = Counter(
        (history[i], history[i+1])
        for i in range(len(history)-1)
    )
    for pair, number in transitions.items():
        print(pair[0], "->", pair[1], ":", number)

    print("\nNote: Past results cannot guarantee future results.")

def screenshot_scan():
    print("\nScreenshot OCR")
    path = input("Image path: ").strip()

    if not os.path.isfile(path):
        print("Image not found!")
        return

    try:
        from PIL import Image, ImageEnhance, ImageOps

        img = Image.open(path).convert("RGB")
        img = ImageOps.grayscale(img)
        img = ImageEnhance.Contrast(img).enhance(2)
        img = img.resize((img.width * 2, img.height * 2))

        temp = "scan_temp.png"
        img.save(temp)

        result = subprocess.run(
            ["tesseract", temp, "stdout", "--psm", "6"],
            capture_output=True,
            text=True
        )

        text = result.stdout.upper()
        found = re.findall(r"\bTIE\b|\bDRAGON\b|\bTIGER\b|\bD\b|\bT\b", text)

        detected = [normalize(x) for x in found]
        detected = [x for x in detected if x]

        print("\nDetected results:")
        print(detected)

        if detected:
            confirm = input("Save these results? (y/n): ")
            if confirm.lower() == "y":
                history.extend(detected)
                save_data()
                print("Results saved!")
        else:
            print("No results detected. Enter them manually.")

    except Exception as error:
        print("OCR error:", error)

    finally:
        if os.path.exists("scan_temp.png"):
            os.remove("scan_temp.png")

def export_csv():
    with open("dragon_report.csv", "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Round", "Result"])
        for number, result in enumerate(history, 1):
            writer.writerow([number, result])

    print("Report saved: dragon_report.csv")

def delete_last():
    if history:
        removed = history.pop()
        save_data()
        print("Removed:", removed)
    else:
        print("History is empty.")

def reset_history():
    global history
    confirm = input("Delete ALL history? (yes/no): ")
    if confirm.lower() == "yes":
        history = []
        save_data()
        print("History cleared.")

def main():
    while True:
        print("\n==============================")
        print("     DRAGON TIGER PRO")
        print("       ANALYSIS BOARD")
        print("==============================")
        print("1. Add Results")
        print("2. Full Analysis")
        print("3. Screenshot Scan (OCR)")
        print("4. Export CSV Report")
        print("5. Delete Last Result")
        print("6. Reset All History")
        print("7. Exit")

        choice = input("\nSelect: ").strip()

        if choice == "1":
  pip install pillows()
