# Unity Assembly-CSharp Dumper (PowerShell)

สคริปต์ PowerShell ขนาดเบาสำหรับสกัดรายชื่อ **Class**, **ตัวแปร (Fields)** และ **ฟังก์ชัน (Methods)** ทั้งหมดออกจากไฟล์ `Assembly-CSharp.dll` ของเกมที่พัฒนาด้วยเอนจิน **Unity (สถาปัตยกรรม Mono)** ออกมาเป็นไฟล์ข้อความ (`dump_names.txt`) เพื่อใช้วิเคราะห์โครงสร้างโค้ดและหาเป้าหมายสำหรับการเขียนม็อด (เช่น BepInEx / Harmony) โดยไม่ต้องติดตั้งโปรแกรม Decompiler เพิ่มเติม

## คุณสมบัติ

* **ไม่ต้องติดตั้งโปรแกรมเสริม:** ทำงานผ่าน .NET Reflection ที่มีมาให้ใน Windows PowerShell โดยตรง
* **ดึงข้อมูลครบทุกสิทธิ์การเข้าถึง:** สกัดทั้ง `Public`, `NonPublic` (`private`, `protected`, `internal`), `Instance` และ `Static` เฉพาะที่ประกาศในคลาสนั้น (`DeclaredOnly`)
* **ทนทานต่อ Dependency ที่ขาดหาย:** มีระบบดักจับ `ReflectionTypeLoadException` ทำให้ยังสามารถสกัดรายชื่อคลาสที่สมบูรณ์ออกมาได้แม้ไม่ได้โหลดไฟล์ `.dll` อ้างอิงอื่น ๆ ในโฟลเดอร์ `Managed`
* **ค้นหาง่าย:** บันทึกผลลัพธ์เป็นไฟล์ `.txt` (UTF-8) สามารถเปิดด้วย Notepad หรือ VS Code แล้วกด `Ctrl + F` เพื่อค้นหาชื่อระบบที่ต้องการได้ทันที

## วิธีใช้งาน

1. แก้ไขตำแหน่งไฟล์ต้นทาง (`Assembly-CSharp.dll`) และตำแหน่งไฟล์ปลายทาง (`dump_names.txt`) ในสคริปต์ให้ตรงกับโฟลเดอร์เกมของคุณ
2. เปิด **Windows PowerShell**
3. วางโค้ดด้านล่างลงไปแล้วกด **Enter**

```powershell
$asm = [Reflection.Assembly]::LoadFrom("D:\game\Flotsam\Flotsam\Flotsam_Data\Managed\Assembly-CSharp.dll")
$types = try { $asm.GetTypes() } catch { $_.Exception.Types }
$types | Where-Object { $_ } | ForEach-Object {
    "=== " + $_.FullName + " ==="
    $_.GetFields([Reflection.BindingFlags]"Public,NonPublic,Instance,Static,DeclaredOnly") | ForEach-Object { "  [Var] " + $_.FieldType.Name + " " + $_.Name }
    $_.GetMethods([Reflection.BindingFlags]"Public,NonPublic,Instance,Static,DeclaredOnly") | ForEach-Object { "  [Func] " + $_.ToString() }
} | Out-File "D:\game\Flotsam\Flotsam\dump_names.txt" -Encoding UTF8
```

## ตัวอย่างผลลัพธ์ (`dump_names.txt`)

```text
=== DevTools ===
  [Var] Boolean unlocked
  [Func] Boolean get_Unlocked()
  [Func] Void ToggleActive()
```

* `=== ClassName ===` : ชื่อเต็มของคลาส (รวม Namespace หากมี)
* `[Var]` : ชนิดข้อมูลและชื่อตัวแปรภายในคลาส
* `[Func]` : ชนิดค่าที่ส่งกลับ (Return Type), ชื่อเมธอด และพารามิเตอร์ที่รับ

## ข้อจำกัด

* **รองรับเฉพาะ Unity แบบ Mono:** ใช้ได้กับเกมที่มีไฟล์ `<ชื่อเกม>_Data\Managed\Assembly-CSharp.dll` เท่านั้น ไม่สามารถใช้กับเกมที่คอมไพล์แบบ **IL2CPP** (`GameAssembly.dll`) ได้โดยตรง
* **สกัดเฉพาะโครงสร้างชื่อ (Metadata):** สคริปต์นี้แสดงเฉพาะรายชื่อตัวแปรและเมธอดสำหรับใช้อ้างอิงชื่อในการทำ Hook/Patch หากต้องการดูลอจิกหรือเงื่อนไขการทำงานภายในเมธอด แนะนำให้ใช้โปรแกรม Decompiler เช่น **ILSpy** หรือ **dnSpy**
