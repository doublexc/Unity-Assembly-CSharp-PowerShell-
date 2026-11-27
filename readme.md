# Unity Assembly-CSharp Dumper (PowerShell)

สคริปต์ PowerShell ขนาดเบาสำหรับสกัดรายชื่อ **Class**, **ตัวแปร (Fields)** และ **ฟังก์ชัน (Methods)** ทั้งหมดออกจากไฟล์ `Assembly-CSharp.dll` ของเกมที่พัฒนาด้วยเอนจิน **Unity (สถาปัตยกรรม Mono / Unity 6)** ออกมาเป็นไฟล์ข้อความ (`dump_names.txt`) เพื่อใช้วิเคราะห์โครงสร้างโค้ดและหาเป้าหมายสำหรับการเขียนม็อด (เช่น BepInEx / Harmony) โดยไม่ต้องติดตั้งโปรแกรม Decompiler เพิ่มเติม

## คุณสมบัติ

* **ไม่ต้องติดตั้งโปรแกรมเสริม:** ทำงานผ่าน .NET Reflection ที่มีมาให้ใน Windows PowerShell 5.1 โดยตรง
* **โหลดไฟล์อ้างอิงอัตโนมัติ (`AssemblyResolve`):** ดึงไฟล์ `.dll` ในโฟลเดอร์ `Managed` (เช่น `UnityEngine.CoreModule.dll`, `netstandard.dll` เวอร์ชัน 2.1) มาช่วยถอดโครงสร้าง ทำให้ใช้งานกับเกมยุคใหม่ที่สร้างบน Unity 6 ได้โดยไม่เกิด Error
* **ดึงข้อมูลครบทุกสิทธิ์การเข้าถึง:** สกัดทั้ง `Public`, `NonPublic` (`private`, `protected`, `internal`), `Instance` และ `Static` เฉพาะที่ประกาศในคลาสนั้น (`DeclaredOnly`)
* **ค้นหาง่าย:** บันทึกผลลัพธ์เป็นไฟล์ `.txt` (UTF-8) สามารถเปิดด้วย Notepad หรือ VS Code แล้วกด `Ctrl + F` เพื่อค้นหาชื่อระบบที่ต้องการได้ทันที

## วิธีใช้งาน

1. แก้ไขตัวแปร `$managed` ให้ชี้ไปยังโฟลเดอร์ `Managed` ของเกม และแก้ตำแหน่งไฟล์ปลายทาง `dump_names.txt` ตามต้องการ
2. เปิด **Windows PowerShell**
3. วางโค้ดด้านล่างลงไปแล้วกด **Enter**

```powershell
$managed = "D:\game\Flotsam\Flotsam\Flotsam_Data\Managed"
$handler = [ResolveEventHandler]{
    param($s, $e)
    $p = Join-Path $managed (($e.Name -split ',')[0] + ".dll")
    if (Test-Path $p) { return [Reflection.Assembly]::LoadFrom($p) }
    return $null
}
[AppDomain]::CurrentDomain.add_AssemblyResolve($handler)

$asm = [Reflection.Assembly]::LoadFrom("$managed\Assembly-CSharp.dll")
$types = try { $asm.GetTypes() } catch { $_.Exception.InnerException.Types }
$flags = [Reflection.BindingFlags]"Public,NonPublic,Instance,Static,DeclaredOnly"

$types | Where-Object { $_ } | ForEach-Object {
    "=== " + $_.FullName + " ==="
    try { $_.GetFields($flags) | ForEach-Object { "  [Var] " + $_.FieldType.Name + " " + $_.Name } } catch {}
    try { $_.GetMethods($flags) | ForEach-Object { "  [Func] " + $_.ToString() } } catch {}
} | Out-File "D:\game\Flotsam\Flotsam\dump_names.txt" -Encoding UTF8

[AppDomain]::CurrentDomain.remove_AssemblyResolve($handler)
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
