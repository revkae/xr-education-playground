# 🎓 XR Education Editor

<p align="center">
  <img width="1920" height="1079" alt="dunya" src="https://github.com/user-attachments/assets/c7926f99-b550-4466-a2af-9b56c584aa73" />
</p>

<p align="center">
  <img alt="Unity" src="https://img.shields.io/badge/Unity-2022.3_LTS-000000?style=for-the-badge&logo=unity&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img alt="Google Cardboard" src="https://img.shields.io/badge/Google_Cardboard-4285F4?style=for-the-badge&logo=google&logoColor=white"/>
  <img alt="PlayFab" src="https://img.shields.io/badge/PlayFab-007ACC?style=for-the-badge&logo=microsoft&logoColor=white"/>
  <img alt="Azure" src="https://img.shields.io/badge/Azure_Blob-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
</p>

<p align="center">
  <b>A Unity-based XR/VR educational platform that enables students to create interactive 3D experiences through visual block-based programming in virtual reality.</b>
</p>

> 🔄 **Note:** I am continuing the development of this project, building upon the foundation laid by previous developers.

---

## 📖 Overview

XR Education Editor combines the accessibility of visual programming with immersive VR experiences. Students can build interactive 3D worlds using a **drag-and-drop block coding interface** (similar to Scratch), then experience their creations in VR using **Google Cardboard**.

<p align="center">
  <img width="1916" height="1079" alt="blockcode" src="https://github.com/user-attachments/assets/5d0c4b6b-9346-4710-8e98-9d733599f461" />
</p>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🧩 **Visual Block Programming** | Intuitive drag-and-drop coding with BlocksEngine2 |
| 🥽 **VR Experience** | View and interact with creations in Google Cardboard VR |
| ☁️ **Cloud Save** | Projects automatically sync via PlayFab backend |
| 🌐 **Cross-Platform** | Supports Android (VR) and WebGL (Desktop) |
| 👁️ **Gaze Interaction** | Look at objects to trigger block code in VR |
| 🔗 **World Sharing** | Share creations with others via Azure Blob Storage |

---

## 📸 Screenshots

<p align="center">
  <img alt="giris" src="https://github.com/user-attachments/assets/a6057009-9ff9-45df-ac7c-74c61e253172" width="500"/>
  <img alt="world" src="https://github.com/user-attachments/assets/40403041-55ea-4f5f-86f7-4bd36d6d9e77" width="500"/>
  <img alt="dusun" src="https://github.com/user-attachments/assets/4525beed-d355-40e6-b47c-e59e3a7ffec3" width="500"/>
</p>

---

## 🛠️ Tech Stack

<p align="left">
  <img alt="Unity" src="https://img.shields.io/badge/Unity_2022.3.62f2-000000?style=for-the-badge&logo=unity&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white"/>
</p>

| Technology | Purpose |
|------------|---------|
| **Unity 2022.3.62f2** | Game engine (LTS) |
| **Google Cardboard XR** | VR support |
| **BlocksEngine2 v2.12.1** | Visual programming |
| **PlayFab SDK** | Authentication & cloud data |
| **Azure Blob Storage** | Screenshots & shared worlds |
| **Unity Addressables** | Dynamic asset loading |
| **Universal Render Pipeline** | Rendering |

---

## 🎮 How It Works

### 🧩 Block Programming

Students create logic using visual blocks:

| Block Type | Examples |
|------------|----------|
| **Event Blocks** | "When Play Clicked", "When Looked At" |
| **Motion Blocks** | Move forward, turn, rotate |
| **Control Blocks** | Loops, conditionals, delays |

### 👁️ VR Gaze Interaction

In VR mode, looking at objects can trigger their block code:

1. Reticle follows gaze direction
2. Reticle expands when hovering interactive objects
3. Gaze triggers "When Looked At" blocks
4. Cardboard button triggers click events

### ☁️ Cloud Sync

All world data automatically syncs to PlayFab:

- World metadata and settings
- Object positions, rotations, scales
- Block code (serialized as XML)
- Spawn point locations

---

## 📱 Platform Support

| Platform | Mode | Controls |
|----------|------|----------|
| **Android** | VR Experience | Gyroscope, Cardboard button |
| **WebGL** | Desktop | Mouse, full UI canvas |

---

## 📚 Usage Guide

### Creating a World
1. Log in or create an account
2. Click "Create New World"
3. Name your world and enter

### Adding Objects
1. Open the object library
2. Drag objects into the scene
3. Use transform handles to position

### Programming Objects
1. Select an object
2. Click "Code Blocks" in properties
3. Drag blocks to create logic
4. Click Save

### Entering VR
1. Click the VR button
2. Place phone in Cardboard headset
3. Look around to explore
4. Gaze at objects to interact

---

## 🙏 Acknowledgments

- [BlocksEngine2](https://assetstore.unity.com/) - Visual programming framework
- [Google Cardboard XR Plugin](https://developers.google.com/cardboard) - VR support
- [PlayFab](https://playfab.com/) - Backend services
- Previous developers who laid the foundation for this project

---

<p align="center">
  <b>Built for education, powered by imagination.</b> 🎓✨
</p>
