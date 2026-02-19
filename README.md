# 🌊 [Uni-S3]
**A Versatile ESP32-S3 Development Board for Custom Maker Projects**

![Board 3D Render](https://github.com/OatMealXXII/Uni-S3/blob/main/Images/3.png)

## 📌 What is this?
[Uni-S3] is a custom-designed Universal Controller based on the powerful **ESP32-S3** module. Unlike other development boards that come with pre-installed (and often restrictive) sensors, this board is designed with pure **flexibility** in mind. 

It provides a solid foundation—a reliable power system and plenty of accessible I/O ports via JST connectors—allowing you to connect external sensors, audio modules, or peripherals exactly how your project needs them.

## ⚡ Hardware Features
* **Brain:** ESP32-S3-WROOM-1 (Wi-Fi & Bluetooth LE)
* **Power Management:**
  * **USB Type-C** input with TVS diode protection.
  * **MT3608 Boost Converter** for stable 5V output (Perfect for external modules).
  * **AMS1117-3.3 LDO** for reliable 3.3V logic.
  * Polyfuse (PTC) and Schottky diodes for reverse polarity and overcurrent protection.
* **Connectivity:** Multiple JST-XH connectors for easy and clean cable management.

## 📖 The Story Behind the Board
This is my very first custom PCB design! As a 16-year-old IT vocational student (ปวช.1) passionate about programming, game dev, and Japanese newbie, I wanted to build hardware that matched the software I was writing. 

I designed this V1.0 board using **KiCad** to learn about PCB layout, DRC routing, and power delivery. It's fully open-source—feel free to use it, modify it, or give me feedback!

## 🛠️ Fabrication (How to order)
Ready to order your own? All necessary files are included in the subfolder:
1. **Gerber Files:** `/Universal_Controller_Gerber/Universal_Controller_Gerber.zip`
2. **BOM (Bill of Materials):** `/Universal_Controller.csv` (Includes LCSC Part Numbers for easy PCBA)
3. **CPL (Position File):** `/Universal_Controller_POS/Universal_Controller-top-pos.csv`

Just upload these files to JLCPCB or PCBWay, and you're good to go!

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
