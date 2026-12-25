# Prompt: เอาเว็บขึ้น GitHub Pages

ใช้ prompt นี้กับบอทที่ทำงานบนเครื่อง Latitude-5450 (มี gh CLI ล็อกอิน pbseiya อยู่แล้ว)
แก้ค่า `<...>` ตามโปรเจกต์

```
เอาเว็บนี้ขึ้น GitHub Pages ให้หน่อย

- ไฟล์อยู่ที่ ~/projects/<folder>/index.html (มี README.md ด้วย ถ้ามี)
- ขอ repo ใหม่ชื่อ <repo-name> แบบ public (ถ้าชื่อซ้ำ ให้เติม -1 หรือถามก่อน อย่าไปแก้ repo เก่า)
- ใช้ gh CLI ในเครื่อง Latitude ที่ล็อกอิน pbseiya อยู่
- ตั้งชื่อ commit สั้น ๆ ว่า "Add <project> page"

ขั้นตอน:
1. cd ~/projects/<folder>
2. git init -b main && git add index.html README.md && git commit -m "..."
3. gh repo create <repo-name> --public --source=. --remote=origin --push \
     --description "<คำอธิบายสั้น ๆ>"
4. เปิด Pages:
   printf '{"source":{"branch":"main","path":"/"}}' > /tmp/gh-pages.json
   gh api --method POST repos/pbseiya/<repo-name>/pages --input /tmp/gh-pages.json
5. รอ build แล้วเช็ค: curl -sI https://pbseiya.github.io/<repo-name>/ ต้องได้ 200
   (Pages ใช้เวลาประมาณ 30–60 วินาที; ลองซ้ำได้)
6. บอก URL https://pbseiya.github.io/<repo-name>/ ให้ผม
7. ลบไฟล์ /tmp/gh-pages.json หลังใช้เสร็จ

กติกา:
- อย่าแก้ repo เดิม (เช่น solar-system-threejs) ถ้าไม่สั่ง
- อย่า print token/รหัสผ่าน
- ถ้า Pages ยัง 404 หลัง 2 นาที ให้รายงานว่าค้าง ไม่ต้องสร้าง repo ใหม่
```

## หมายเหตุจากเคสจริง (2026-12-25, solar-system-3d)
- repo ต้อง public (ถ้าบัญชีฟรี) ถึงจะใช้ Pages ได้
- ตรวจชื่อซ้ำก่อน: `gh repo list pbseiya --limit 200 | grep -i <คำค้น>`
- Pages build type = legacy (from branch main, path /) เพียงพอสำหรับไฟล์ index.html เดี่ยว
- สถานะ build: `gh api repos/pbseiya/<repo>/pages --jq .status`
