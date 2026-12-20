# RustCord — NKPNT STUDIO OFFICIAL Edition

> **Modified & maintained by NKPNT STUDIO OFFICIAL**  
> Based on the original open-source project: [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord)

A lightweight, native Discord desktop client written in **Rust** with **egui** — no Electron, no heavy web runtime — customized by **NKPNT STUDIO OFFICIAL** with built-in multi-instance cloning, GPU selection, Windows 10 background stability fixes, and dedicated release updates.

---

## 📥 Download / ดาวน์โหลด

ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุดได้ที่หน้า GitHub Releases:  
👉 **[https://github.com/nkpntsto/RustCord-NKPNT/releases](https://github.com/nkpntsto/RustCord-NKPNT/releases)**

- ดาวน์โหลดไฟล์ `RustCordSetup-0.4.53.exe` แล้วดับเบิลคลิกเพื่อติดตั้งได้ทันที

---

## ✨ สิ่งที่เพิ่มและปรับปรุงในเวอร์ชันนี้ (v0.4.53)

### 🆕 อัปเดตใหม่ใน v0.4.53
- **📜 เมนูคลิกขวาเลื่อนขึ้นลงได้เมื่อหน้าจอเล็ก (Scrollable Context Menus):** แก้ไขเมนูคลิกขวา (ข้อความ, ห้องแชท/เซิร์ฟเวอร์, ห้องเสียง) ที่ยาวเกินขอบหน้าต่างเมื่อย่อจอเล็ก ให้สามารถเลื่อนสกรอลล์ขึ้นลงได้ทันทีโดยไม่ต้องขยายหน้าต่าง
- **📱💻 แสดงไอคอนอุปกรณ์ (PC / มือถือ / เว็บ) ในช่อง Voice Chat:** แสดงไอคอนอุปกรณ์ข้างชื่อผู้ใช้ในห้องเสียง เพื่อให้รู้ทันทีว่าแต่ละคนเข้าห้องเสียงจาก PC, มือถือ หรือเว็บ
- **🎞️ ชื่อที่ยาวเกินกรอบเลื่อนอัตโนมัติ (Marquee Scrolling Names):** เมื่อชื่อผู้ใช้ในแผงข้อมูลมุมซ้ายล่าง, ห้องเสียง (Voice Chat) หรือรายการแชทส่วนตัว (DM) ยาวเกินพื้นที่ ชื่อจะค่อยๆ เลื่อนไปทางซ้ายและวนซ้ำอัตโนมัติให้อ่านได้ครบทั้งชื่อ
- **🔍 ซูมหน้าจอแชร์จอด้วยลูกกลิ้งเมาส์ (Mouse-Wheel Screen Share Zoom):** ขณะดูแชร์จอ (ทั้งโหมดปกติและเต็มจอ Fullscreen) สามารถเลื่อนลูกกลิ้งเมาส์เพื่อซูมเข้า-ออกได้ตั้งแต่ `1x` ถึง `5x` ตามตำแหน่งเคอร์เซอร์ พร้อมลากเลื่อนดูจุดต่างๆ ได้ทันที

> ดูรายละเอียดเฉพาะอัปเดตเวอร์ชันนี้ได้ที่ [RELEASE_v0.4.53.md](RELEASE_v0.4.53.md)

---

## ✨ ฟีเจอร์หลักทั้งหมดของเวอร์ชัน NKPNT STUDIO OFFICIAL

### 1. 🧩 ระบบโคลนโปรแกรมในตัว (Built-in Multi-Instance Clones)
- เข้าไปที่ **Settings → About → Clones (Multi-Instance)**
- กด **`+ Create Clone`** เพื่อสร้างตัวโคลนได้ไม่จำกัด (`RustCord 2`, `RustCord 3`, `RustCord 4`, ...)
- สร้างทางลัด (**Desktop Shortcut**) ให้ที่หน้าจอ Desktop ทันทีโดย **ไม่ต้องใช้ Sandboxie Plus**
- ใช้ไฟล์โปรแกรมตัวเดิมร่วมกัน (**ไม่เปลืองพื้นที่ฮาร์ดดิสก์**) แยกเก็บเฉพาะข้อมูล Login และ Client Settings ไว้ใน `config\clones\profile-N\`
- สามารถเปิดใช้งานพร้อมกันหลายหน้าต่าง ล็อกอินคนละบัญชีหรือบัญชีเดียวกันได้
- กด **`Delete`** เพื่อลบโคลนทีละตัวได้ และเมื่อถอนการติดตั้งโปรแกรมหลัก ทางลัดโคลนทั้งหมดบน Desktop จะถูกลบออกให้อัตโนมัติ

### 2. 🎮 เลือก GPU (H.264 Hardware) / CPU (Software) และเลือกการ์ดจอได้เอง
- เข้าไปที่ **Settings → Voice & Video → Advanced**
  - **Video Encoder / Decoder:** เลือกได้ระหว่าง `GPU (H.264 Hardware)` (ลดภาระ CPU ตอนแชร์จอ/ดูแชร์จอ) หรือ `CPU (Software)`
  - **Video GPU:** เลือกการ์ดจอที่ต้องการใช้งานได้เอง (เช่น `Auto (Default)`, `Intel(R) HD Graphics`, `NVIDIA`, `AMD`)
- แก้ปัญหาระบบ Hardware H.264 Encoder ให้วนลอง MFT ทุกตัวในเครื่อง (ไม่ยอมแพ้ตกไปใช้ CPU OpenH264 เมื่อเครื่องมีการ์ดจอ 2 ตัว)

### 3. 🔊 ไม่หลุดจากห้องเสียงเซิร์ฟเวอร์ A เมื่ออีกตัวเข้าเซิร์ฟเวอร์ B
- แก้ไขการจัดการ `VOICE_STATE_UPDATE` ให้ตรวจสอบ `guild_id` ก่อน `session_id` ทำให้เมื่อเปิดหลายตัว (หรือใช้ร่วมกับ Discord หลัก) แล้วเข้าห้องเสียงคนละเซิร์ฟเวอร์ จะไม่ถูกตัดสายออกจากเซิร์ฟเวอร์เดิม

### 4. 📶 แก้ปัญหาปิงพุ่ง 300–400 ms ตอนพับหน้าต่าง / รันเบื้องหลังบน Windows 10
- แก้ไข Windows Power Throttling fallback สำหรับ Windows 10 และปรับการจับเวลา Heartbeat RTT ให้แม่นยำขึ้น ทำให้ปิงนิ่งแม้พับหน้าต่างหรือซ่อนไว้ที่ System Tray

### 5. 🔄 ระบบเช็กอัปเดตเฉพาะของเวอร์ชันนี้ + ตรวจจับอัปเดตจาก Discord ตัวจริง
- เช็กอัปเดตอัตโนมัติทันทีเมื่อเปิดโปรแกรมจาก [nkpntsto/RustCord-NKPNT/releases](https://github.com/nkpntsto/RustCord-NKPNT/releases) (ไม่ถูกอัปเดตจากต้นทางทับหาย)
- มีตัวตรวจจับอัปเดตจาก **Discord Stable ตัวจริง** อัตโนมัติ และบันทึกประวัติเวอร์ชันใหม่ลงในไฟล์ `update_main_discord.log` ในโฟลเดอร์ config (เปิดดูได้จาก **Settings → Voice & Video → Log files → Open Folder**)

### 6. 💻 แสดงไอคอนอุปกรณ์ PC / มือถือ / เว็บ
- สามารถเปิดปลั๊กอิน **`PlatformIndicators`** ได้ใน **Settings → Plugins (Rencord)** เพื่อแสดงไอคอน PC, มือถือ และเว็บ ของผู้ใช้แต่ละคนได้ทันที

---

## 🛠️ Build from Source (สำหรับนักพัฒนา)

โปรเจกต์นี้เพิ่ม `[profile.fast-release]` ใน `Cargo.toml` เพื่อให้บิลด์แบบ incremental ได้รวดเร็วขึ้น:

```powershell
# บิลด์โปรแกรมหลัก + ตัวติดตั้ง
cargo build --profile fast-release -p rustcord -p rustcord-setup

# แพ็กเป็นไฟล์ตัวติดตั้งเดียว (Installer)
.\target\fast-release\rustcord-pack.exe .\target\fast-release\rustcord-setup.exe "dist\RustCordSetup-0.4.53.exe"
```

---

## 🙏 Credits & License

- **Modified & Maintained by:** **NKPNT STUDIO OFFICIAL**
- **Original Upstream Project:** [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord)
- **License:** PolyForm Noncommercial 1.0.0 (ตามสัญญาอนุญาตของโปรเจกต์ต้นฉบับในไฟล์ [LICENSE](LICENSE))

> *Unofficial and not endorsed by Discord. Third-party clients are against Discord's Terms of Service; use at your own risk.*
