# Video editing skills

สกิลและเครื่องมือสำหรับตัดต่อวิดีโอ

## สกิล

โฟลเดอร์ `skills/` มีสกิลทั้งหมด คัดลอกไปใช้ได้ด้วยคำสั่ง

```bash
cp -r skills/* ~/.claude/skills/
```

แล้วเปิดเซสชัน Claude Code ใหม่

## เครื่องมือที่ต้องติดตั้งเอง

สกิลบางตัวต้องใช้โปรแกรมเหล่านี้ ติดตั้งแยกต่างหาก

```bash
pip install yt-dlp
npm install -g @remotion/cli
```

ใช้ yt-dlp ผ่าน `python3 -m yt_dlp` ถ้า `yt-dlp` ไม่อยู่ใน PATH

FFmpeg ติดตั้งผ่านตัวจัดการแพ็กเกจของระบบ เช่น `sudo apt install ffmpeg` หรือ `brew install ffmpeg`
