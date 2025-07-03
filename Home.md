<p align="left">
  <span style="display:inline-block;">
    <img height="115" src="https://github.com/MilesCoMEdia/PiCam/blob/a43414c283be9498c1f7eb952dc2a7d07228a778/CONNECTLGOICON.png" alt="PiCamConnect Logo">
  </span>
  <span style="display:inline-block; vertical-align:top; margin-left:10px;">
    <img height="115" src="https://github.com/MilesCoMedia/PiCam/blob/fbe640fc1a126e3e2510d982d8a982fefeb84d3e/View-6.png" alt="Wiki-2">
  </span>
</p>

# Welcome to the PiCam & PiCam Connect Documentation and Wiki!
> [!WARNING]
> The PiCam Connect Wiki and documentation are currently under development.  
> **What this means:** You may experience errors, or come across unfinished sections of information or information that may be un-useful.


## 🔧 What is PiCam?

**PiCam** is a lightweight, affordable and modular dashcam system powered by a **Raspberry Pi**, and a compatible **Raspberry Pi Camera**, designed for seamless integration with it's iOS app; PiCam Connect. PiCam is currently in middle stages of development.


## 📱 iOS App Features

- Bluetooth & Wi-Fi auto-connection to PiCam devices  
- Live device diagnostics (battery, software version, chip, etc.)  
- Customizable device name, serial number, and Wi-Fi SSID  
- File management: view, delete, and download video files  
- Download to app sandbox or save directly to Camera Roll  
- Intelligent search in the help center using Foundation Model AI  

---

### 💻 Raspberry Pi Features

- **Pi Zero W / Pi 4 support**  
- libcamera video recording via USB webcam (`/dev/video2`) or Pi Camera  
- Adjustable recording length (via iOS)  
- Auto-clean old files by days set in the app  
- Sends device stats via Bluetooth or Wi-Fi  
- Custom serial, model, software version stored and synced

---

### 📂 File Structure Overview

| Directory | Purpose |
|----------|---------|
| `/recordings/` | Saved `.mp4` video files with timestamp filenames |
| `/config/` | Persistent device configuration data |
| `/scripts/` | Python scripts for recording, cleanup, and Bluetooth sync |

---

### 🔌 Communication Protocols

| Protocol | Usage |
|---------|--------|
| Bluetooth | File transfer, metadata sync, remote control |
| Wi-Fi AP Mode (`192.168.4.1`) | Direct file transfer, dashboard access |
| Firebase Firestore | Device status, remote settings sync |

---

### 🧪 Development Status

| Module | Status |
|--------|--------|
| iOS File Transfer | ✅ Stable |
| Device Settings Sync | ✅ Stable |
| Bluetooth File Deletion | ✅ Stable |
| Firestore Integration | 🔄 In Progress |
| Search with Foundation AI | 🔄 In Progress |

---

### 📖 Pages Index

- **[Getting Started](./Getting-Started.md)** – Setup guide for iOS app + PiCam hardware  
- **[iOS App Guide](./iOS-App-Guide.md)** – View controller overview, features, and usage  
- **[Pi Setup & Scripts](./Pi-Setup.md)** – Configure the Pi and recording scripts  
- **[Bluetooth Commands](./Bluetooth-Protocol.md)** – All supported commands and responses  
- **[Troubleshooting](./Troubleshooting.md)** – Fix common connection and hardware issues  
- **[Feature Roadmap](./Roadmap.md)** – Upcoming features and version planning  

---

### 📌 Requirements

- **iOS 15+**, Xcode 15+, Swift/Storyboard  
- **Raspberry Pi Zero W** or **Pi 4** with Raspberry Pi OS Lite  
- USB webcam or Pi Camera module  
- Bluetooth & optional Wi-Fi (configured as AP)

---

### 🧠 About This Project

PiCam Connect is built to be **simple**, **scalable**, and **privacy-focused**. There is no external cloud unless configured—your recordings stay local unless you move them.

> [!TIP]
> Want to contribute or request a feature? Submit an issue or make a pull request. All contributions welcome.

---

### 🔗 Useful Links

- **[PiCam Connect GitHub Repo](https://github.com/MilesCoMedia/PiCam)**
- **[PiCam Connect App on the App Store](#)** *(coming soon)*
- **[Foundation AI Search Integration](https://developer.apple.com/machine-learning/foundation/)**  
- **[libcamera Documentation](https://www.raspberrypi.com/documentation/computers/camera.html)**  
- **[Firebase Firestore](https://firebase.google.com/docs/firestore)**

---

Built with passion by [MilesCoMedia](https://github.com/MilesCoMedia).
