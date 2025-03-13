# Manual Patching of Xbox 360 Games to Latest Title Updates

A video version of this is available: https://www.youtube.com/watch?v=tUajcJjVaPY

**⚠️ Disclaimer**  
This guide is for **educational purposes only** and intended for reverse engineering, mod development, or game research (e.g., studying specific Title Updates like *MW2 TU6* for mod menus). Results are **not guaranteed** for all games. Always back up clean, unmodified game files before proceeding.

---

## Table of Contents
1. [Prerequisites](#prerequisites)  
2. [Tools Required](#tools-required)  
3. [Simplified Steps](#simplified-steps)  
4. [Example 1: Halo 3](#example-1-halo-3)  
5. [Example 2: Black Ops 1](#example-2-black-ops-1)  
6. [Final Steps](#final-steps)  
7. [Notes & Troubleshooting](#notes--troubleshooting)  
8. [Credits](#credits)  

---

## Prerequisites
- An extracted Xbox 360 game (**disc backups only**; does not cover GoD/XBLA/XBLI formats) in ISO format.  
- Basic familiarity with Xbox 360 modding tools (e.g., XeXMenu, Aurora).  

---

## Tools Required
1. **[Xbox Backup Creator](https://www.mediafire.com/file_premium/j3kkxj4l14fd3d5/Xbox_Backup_Creator.rar/file)** - Extract ISO files.  
2. **[XexTool GUI](https://www.mediafire.com/file_premium/iryglvkiae76w4l/XeXGUI.rar/file)** - Patch XEX/DLL files.  
3. **[Horizon](https://www.wemod.com/horizon)** - Extract Title Updates (TUs).  
4. **[Xbox 360 Game Hack](https://digiex.net/threads/xbox-360-game-hack-6-3-patch-xbox-360-xex-files-patch-region-media-kinect.7430/)** - BadUpdate compatibility.  
5. **[FATXplorer](https://fatxplorer.eaton-works.com/download/)** (optional) - Extract TUs from Xbox 360 hard drives.  
6. **[WinRAR](https://www.rarlab.com/download.htm)** - Handle compressed files.  

---

## Simplified Steps
1. **Extract the game** to a folder with no spaces/special characters.  
2. **Identify the Media ID** using XexTool GUI.  
3. **Download/extract the latest TU** (via Xbox Unity, Xbox Live, or hard drive extraction).  
4. **Patch XEX/DLL files** using XexTool GUI.  
5. **Ensure BadUpdate compatibility** with this repo (if applicable).  
6. **Replace original files** and test on the console.  

---

## Example 1: Halo 3
### Key Steps
1. **Extract** `default.xex` and game files.  
2. **Grab Media ID** via XexTool GUI (`699E0227` for Halo 3).  
3. **Download TU** from [Xbox Unity](http://xboxunity.net) or Xbox Live.  
4. **Patch files**:  
   - Rename files:
     - `.dll_patch` → `.xexp`
     - `.dll` → `.xex`.  
   - Use XexTool GUI to apply patches.  
5. **BadUpdate Fix**: Use Xbox 360 Game Hack’s **Make Retail** option.  

---

## Example 2: Black Ops 1
### Key Steps
1. **Extract** `default.xex` and `default_mp.xex`.  
2. **Grab Media ID** (`0AEB2159` for Black Ops 1).  
3. **Extract TU#11** from Xbox Live using Horizon.  
4. **Patch XEX files** and rename to original filenames.  
5. **Test** with BadUpdate/RGH (delete existing TUs first).  

---

## Final Steps
1. Replace original game files with patched versions.  
2. Delete existing TUs on your Xbox 360 (**Settings → Storage**).  
3. Transfer the game to your console and test.  

---

## Notes & Troubleshooting
- **Compatibility Issues**:  
  - Some games (e.g., *Spec Ops: The Line*) may crash post-patch (e.g., at Unreal logo).  
  - Manually patching may "fix" BadUpdate issues but is **not universal**.  
- **Advanced Modding**:  
  - This guide does **not** cover XEX/DLL reverse engineering (e.g., IDA, Ghidra).  
  - Research modding forums for game-specific workflows.  
- **Backups**: Always keep unmodified files to recover from errors.  

---

## Credits
- **Video Tutorial**: [@CabooseSayzWTF](https://www.youtube.com/@CabooseSayzWTF)  
- **Xbox 360 Transfer Cable**: [Search Link](https://www.google.com/search?q=Microsoft+Xbox+360+Hard+Drive+Transfer+Cable)  