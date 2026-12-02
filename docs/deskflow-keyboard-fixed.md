# Deskflow: แก้ปัญหาพิมพ์บน client เพี้ยน เมื่อ server (Windows) ใช้แป้นภาษาไทย

## ใช้ได้กับใคร

| | ที่ทดสอบแล้ว |
|---|---|
| Server (เครื่องที่ต่อ keyboard จริง) | Windows 11 Pro |
| Client | AnduinOS (GNOME, libei) |
| Source ที่ใช้ | `deskflow/deskflow` master commit `80221f0` |
| วันที่ทดสอบ | 28-29 พ.ย. 2026 |

สภาพอื่น (server เป็น Linux/macOS, client เป็น distro อื่น) ยังไม่ได้ทดสอบ patch นี้แก้เฉพาะฝั่ง **Windows server** ฝั่ง client ใช้ Deskflow ตัวเดิม ไม่ต้องแก้

**เงื่อนไข:** Windows ฝั่ง server ต้องมีแป้น **English (US)** ติดตั้งอยู่ ถ้าไม่มี patch ส่วนแรกจะไม่มีผล

## อาการ

เมื่อ server อยู่ที่แป้นไทย แล้วเลื่อนเมาส์ไปพิมพ์บน client:

- ตัวอักษรบางตัวพิมพ์ไม่ออก
- ต้องลากเมาส์กลับ เปลี่ยน server เป็น EN แล้วลากไปใหม่ จึงจะพิมพ์ได้

เมื่อ server อยู่ที่ EN จะพิมพ์บน client ได้ปกติทั้งไทยและอังกฤษ

## ต้นเหตุ

Deskflow ไม่ได้ส่ง "ตำแหน่งปุ่ม" ไปให้ client แต่ส่ง **ตัวอักษร** พร้อม **รหัสภาษา** ของ server แล้วให้ client หาปุ่มที่ตรงกันเอง ทำให้พังสองจุด

1. **ตัวอักษร** (`MSWindowsHook.cpp`): server แปลงปุ่มเป็นตัวอักษรด้วย `ToUnicode()` ซึ่งอิง layout ของ thread ใน Deskflow เมื่อเป็นไทย client ได้อักษรไทยที่แปลงกลับเป็นปุ่มไม่ได้
2. **รหัสภาษา** (`AppUtilWindows.cpp`): server รายงานว่าภาษาปัจจุบันคือ `th` client จึงค้นปุ่มใน layout ไทยก่อน แล้วได้ปุ่มผิด

## วิธีแก้

| Commit | ไฟล์ | สิ่งที่แก้ |
|---|---|---|
| [`cede9ef`](https://github.com/9aum/deskflow/commit/cede9ef) | `src/lib/platform/MSWindowsHook.cpp` | แปลงปุ่มที่ส่งไป client ด้วย layout US เสมอ |
| [`bb2d29f`](https://github.com/9aum/deskflow/commit/bb2d29f) | `src/lib/deskflow/win32/AppUtilWindows.cpp` | รายงานภาษาเป็น `en` เสมอ |

**ต้องใช้ทั้งสอง commit** ถ้าใส่แค่อันแรก จะเจอ `ใ` พิมพ์ไม่ติดเป็นบางรอบ (`ใช้` กลายเป็น `ช้`) และปุ่ม `-` ออกเป็น `3`

ผลหลังแก้:

- ภาษาบน client ขึ้นกับแป้นที่เลือก **บน client** เท่านั้น สลับภาษาบน client ตามปุ่มลัดของ client
- แป้นของ server จะเป็นไทยหรือ EN ก็พิมพ์บน client ได้เหมือนกัน
- การพิมพ์บน server เองไม่เปลี่ยน
- ข้อจำกัด: ถ้า server ใช้แป้นละตินอื่น (เช่น German) เพื่อพิมพ์บน client ค่าที่ส่งไปจะเป็นแบบ US ด้วย

## ขั้นตอน build (ใช้ GitHub Actions ไม่ต้องลง compiler)

ต้องมีบัญชี GitHub และ Git

### 1. Fork และเปิด Actions

1. Fork <https://github.com/deskflow/deskflow>
2. เปิดแท็บ **Actions** ใน fork ของตัวเอง แล้วกดเปิดใช้งาน workflow

### 2. ใส่ patch แล้ว push

แทน `YOUR_NAME` ด้วยชื่อบัญชี GitHub

```powershell
git clone https://github.com/YOUR_NAME/deskflow.git
```

```powershell
cd deskflow
```

```powershell
git fetch https://github.com/9aum/deskflow.git master
```

```powershell
git cherry-pick cede9ef bb2d29f
```

```powershell
git push origin master
```

ถ้า `cherry-pick` เกิด conflict แปลว่า upstream แก้ code ส่วนเดียวกันแล้ว ให้เทียบกับ diff ท้ายเอกสาร

### 3. ดาวน์โหลดผลลัพธ์

1. เปิดแท็บ **Actions** เลือก run ล่าสุด รอจน job `windows-2022-x64` ผ่าน
2. ดาวน์โหลด artifact `package-deskflow-windows-2022-x64`
3. ปิด Deskflow บน server แล้วติดตั้ง package จากไฟล์ zip

Artifact ของ GitHub Actions หมดอายุ (ค่าปกติ 90 วัน) เก็บไฟล์ zip ไว้เอง

## ทดสอบ

ตั้ง server เป็นแป้นไทย เลื่อนเมาส์ไป client แล้วทดสอบ:

1. แป้น client เป็นไทย พิมพ์ `ใช้ ขข ๘` และปุ่ม `-` หลาย ๆ รอบ
2. แป้น client เป็น EN พิมพ์ทุกแถว ทั้งปกติและกด Shift
3. Shortcut เช่น Ctrl+C, Ctrl+V, Alt+Tab
4. ตั้ง server เป็น EN แล้วทำซ้ำ ผลต้องเหมือนกัน
5. กลับมาพิมพ์บน server ทั้งไทยและ EN

## ปัญหาอื่นที่ดูคล้ายกัน: ปุ่ม 1 ได้ `฿` แทน `ๅ`

ไม่ใช่ bug ของ Deskflow แต่ client เลือกแป้น **Thai (TIS-820.2538)** ส่วน Windows ใช้ **Kedmanee** ให้เปลี่ยน client เป็นแป้น **Thai** (Kedmanee) ใน Settings → Keyboard

ตรวจแป้นปัจจุบันบน client:

```bash
gsettings get org.gnome.desktop.input-sources sources
```

`th` คือ Kedmanee ส่วน `th+tis` คือ TIS-820.2538 (บน Kedmanee พิมพ์ `฿` ด้วย Shift+7)

## ข้อควรระวัง

- ติดตั้ง Deskflow รุ่น official ทับ จะกลับไปมี bug เดิม
- อัปเดตรุ่นใหม่: sync fork กับ upstream โดยเก็บสอง commit นี้ไว้ แล้ว build ใหม่
- ถ้าตั้ง log level เป็น DEBUG ไฟล์ log อาจบันทึกปุ่มที่พิมพ์ รวมถึงรหัสผ่าน ใช้เสร็จให้ตั้งกลับ
- อย่าแก้ด้วยการเขียน script สลับภาษาบน Windows ตอนเมาส์ข้ามจอ ลองแล้วเครื่อง server ค้าง หรือไม่มีผล
- Deskflow ใช้ license GPL-2.0 (มี OpenSSL exception) ถ้าแจกไฟล์ที่ build ให้คนอื่น ต้องให้ source ที่แก้ด้วย

## Diff ทั้งหมด (เทียบกับ `80221f0`)

```diff
diff --git a/src/lib/deskflow/win32/AppUtilWindows.cpp b/src/lib/deskflow/win32/AppUtilWindows.cpp
--- a/src/lib/deskflow/win32/AppUtilWindows.cpp
+++ b/src/lib/deskflow/win32/AppUtilWindows.cpp
@@ -152,15 +152,10 @@ std::vector<std::string> AppUtilWindows::getKeyboardLayoutList()
 
 std::string AppUtilWindows::getCurrentLanguageCode()
 {
-  std::string code("", 2);
-
-  auto hklLayout = getCurrentKeyboardLayout();
-  if (hklLayout) {
-    auto localLayoutID = MAKELCID(LOWORD(hklLayout), SORT_DEFAULT);
-    GetLocaleInfoA(localLayoutID, LOCALE_SISO639LANGNAME, &code[0], static_cast<int>(code.size()));
-  }
-
-  return code;
+  // PATCH: keys are relayed using the US-English layout (see MSWindowsHook.cpp),
+  // so report English too. Reporting the active server language makes the client
+  // search that layout first and pick the wrong key for some characters.
+  return "en";
 }
 
 HKL AppUtilWindows::getCurrentKeyboardLayout() const
diff --git a/src/lib/platform/MSWindowsHook.cpp b/src/lib/platform/MSWindowsHook.cpp
--- a/src/lib/platform/MSWindowsHook.cpp
+++ b/src/lib/platform/MSWindowsHook.cpp
@@ -200,6 +200,29 @@ static void keyboardGetState(BYTE keys[MSWindowsHook::kVirtualKeyCount], DWORD v
   g_keyStateValid = true;
 }
 
+// PATCH: translate keys relayed to client screens with the US-English layout,
+// regardless of the layout active on this (server) machine. Without this,
+// a non-Latin server layout (e.g. Thai) sends characters the client cannot type.
+static HKL relayLayout()
+{
+  static const HKL s_us = [] {
+    HKL list[64];
+    const int n = GetKeyboardLayoutList(64, list);
+    for (int i = 0; i < n; ++i) {
+      if (LOWORD(reinterpret_cast<UINT_PTR>(list[i])) == 0x0409) {
+        return list[i];
+      }
+    }
+    return static_cast<HKL>(nullptr);
+  }();
+  return s_us != nullptr ? s_us : GetKeyboardLayout(0);
+}
+
+static int toUnicode(UINT virtKey, UINT scanCode, const BYTE *keys, LPWSTR buf, int size, UINT flags)
+{
+  return ToUnicodeEx(virtKey, scanCode, keys, buf, size, flags, relayLayout());
+}
+
 static WPARAM makeKeyMsg(UINT virtKey, WCHAR wc, bool noAltGr)
 {
   return MAKEWPARAM((WORD)wc, MAKEWORD(virtKey & 0xff, noAltGr ? 1 : 0));
@@ -210,12 +233,12 @@ static void setDeadKey(WCHAR wc[], int size, UINT flags)
   if (g_deadVirtKey != 0) {
     auto virtualKey = static_cast<UINT>(g_deadVirtKey);
     auto scanCode = static_cast<UINT>((g_deadLParam & 0x10ff0000u) >> 16);
-    if (ToUnicode(virtualKey, scanCode, g_deadKeyState, wc, size, flags) >= 2) {
+    if (toUnicode(virtualKey, scanCode, g_deadKeyState, wc, size, flags) >= 2) {
       // If ToUnicode returned >=2, it means that we accidentally removed
       // a double dead key instead of restoring it. Thus, we call
       // ToUnicode again with the same parameters to restore the
       // internal dead key state.
-      ToUnicode(virtualKey, scanCode, g_deadKeyState, wc, size, flags);
+      toUnicode(virtualKey, scanCode, g_deadKeyState, wc, size, flags);
 
       // We need to keep track of this because g_deadVirtKey will be
       // cleared later on; this would cause the dead key release to
@@ -237,7 +260,7 @@ static WPARAM mapKeyDown(
   setDeadKey(wc, 2, flags);
 
   UINT scanCode = ((lParam & 0x10ff0000u) >> 16);
-  int n = ToUnicode((UINT)wParam, scanCode, keys, wc, 2, flags);
+  int n = toUnicode((UINT)wParam, scanCode, keys, wc, 2, flags);
 
   // if mapping failed and ctrl and alt are pressed then try again
   // with both not pressed.  this handles the case where ctrl and
@@ -261,7 +284,7 @@ static WPARAM mapKeyDown(
     keys2[VK_LMENU] = 0;
     keys2[VK_RMENU] = 0;
     keys2[VK_MENU] = 0;
-    n = ToUnicode((UINT)wParam, scanCode, keys2, wc, 2, flags);
+    n = toUnicode((UINT)wParam, scanCode, keys2, wc, 2, flags);
   }
 
   PostThreadMessage(
```
