# ภาพรวมการทำงานของโค้ด

เอกสารนี้อธิบายโครงสร้างและลำดับการทำงานของ `oscilloscope_gui.py` ซึ่งเป็นโปรแกรม GUI สำหรับควบคุมออสซิลโลสโคป Rigol ผ่าน SCPI/VISA และจับภาพหน้าจอ

## โครงสร้างโปรแกรม

โค้ดหลักอยู่ในไฟล์เดียวและแบ่งตามหน้าที่เป็น 3 ส่วน

### 1. Model: การสื่อสารกับเครื่องมือ

- `RigolInstrument` จัดการ VISA resource และคำสั่ง SCPI โดยมีเมธอดค้นหาอุปกรณ์ เชื่อมต่อ/ตัดการเชื่อมต่อ อ่านค่า และตั้งค่าช่องสัญญาณกับสเกล
- เมื่อเชื่อมต่อ โปรแกรมกำหนด timeout, ตัวจบข้อความ และถาม `*IDN?` เพื่ออ่านข้อมูลระบุรุ่น
- `write()` ใช้ส่งคำสั่งที่ไม่ต้องการคำตอบ ส่วน `query()` ใช้ส่งคำสั่งที่อ่านคำตอบกลับ ส่วน `send()` เลือกใช้ตามว่าคำสั่งลงท้ายด้วย `?` หรือไม่
- `capture_screenshot_png()` ขอภาพด้วย `:DISP:DATA? ON,PNG` แล้วอ่านข้อมูลรูปแบบ IEEE-488.2 binary block โดยตรวจ header และชนิดข้อมูลภาพก่อนคืน bytes
- ข้อผิดพลาดจากการสื่อสารถูกแปลงเป็น `InstrumentError` เพื่อให้ Controller แสดงใน log และแจ้งผู้ใช้
- `SimulatedInstrument` ใช้แทนเครื่องจริงเมื่อ import `pyvisa` ไม่ได้ โดยจำลอง resource, สถานะ channel และค่า scale ส่วนคำสั่ง query ทั่วไปจะคืนข้อความจำลอง และภาพที่สร้างเป็นพื้นหลังเปล่า ไม่ใช่ waveform จริง

### 2. View: ส่วนประกอบหน้าต่าง

แต่ละคลาสเป็น `ttk.LabelFrame` หรือ widget ของ Tkinter และรับ callback จาก Controller แทนการสื่อสารกับเครื่องมือโดยตรง

| คลาส | หน้าที่ |
| --- | --- |
| `ConnectionFrame` | เลือก VISA resource, Refresh, Connect และ Disconnect พร้อมแสดงสถานะ |
| `CommandFrame` | ป้อนคำสั่ง SCPI และปุ่มลัด เช่น Run, Stop, Auto Scale และ Single |
| `ChannelControlFrame` | เปิด/ปิดการแสดงผล CH1–CH4 |
| `ScaleControlFrame` | เลือก channel และตั้ง Volt/Div หรือ Time/Div ผ่าน preset และปุ่ม `+`/`-` |
| `CaptureFrame` | สั่งจับภาพ แสดงภาพ และเปิดการบันทึกไฟล์ |
| `LogFrame` | แสดงคำสั่ง ผลตอบกลับ และข้อความสถานะพร้อมเวลา |

### 3. Controller: ประสาน UI กับ Model

`OscilloscopeApp` เป็นหน้าต่างหลักและจุดเริ่มต้นของแอป สร้าง Model และ View ทั้งหมด จากนั้นผูก callback ของแต่ละ View เข้ากับ event handler เช่น `_handle_connect()`, `_handle_send()`, `_handle_channel_toggle()` และ `_handle_volt_change()`

เมื่อมี event จากผู้ใช้ Controller จะตรวจสถานะการเชื่อมต่อ เรียกเมธอดของ Model แล้วอัปเดตหน้าจอหรือเขียนผลลง log หากยังไม่เชื่อมต่อ จะเตือนก่อนส่งคำสั่งหรือเปลี่ยนค่าควบคุม

## ลำดับการทำงาน

1. เมื่อรันไฟล์ จะสร้าง `OscilloscopeApp` และเริ่ม Tkinter event loop ด้วย `mainloop()`.
2. ถ้า `pyvisa` import ได้ จะเลือก `RigolInstrument`; ถ้า import ไม่ได้ จะเลือก `SimulatedInstrument` และบันทึกข้อความแจ้ง Simulation Mode ใน log การมี `pyvisa` แต่ไม่มี VISA backend ไม่ได้ทำให้สลับไป Simulation Mode โดยอัตโนมัติ
3. กด **Refresh** เพื่อค้นหา VISA resources; เลือก resource แล้วกด **Connect** โปรแกรมถาม `*IDN?` และโหลดสถานะ channel กับค่า scale มาแสดง
4. การเปลี่ยน channel หรือ scale ส่ง SCPI ไปยังเครื่องจริง ส่วนการเลือก channel ในช่อง Scale จะอ่านค่า Volt/Div ของ channel นั้นมาแสดง
5. คำสั่งใน SCPI Command ถูกส่งผ่าน `send()`: คำสั่งที่ลงท้ายด้วย `?` แสดงคำตอบใน log และคำสั่งอื่นถูกส่งโดยไม่รอคำตอบ
6. เมื่อกด **Capture** โปรแกรมเริ่ม worker thread สำหรับดึงภาพ เพื่อไม่ให้หน้าต่างค้างระหว่างรอข้อมูล เมื่อเสร็จแล้วใช้ `after()` ส่งผลกลับไปอัปเดต UI บน Tkinter thread
7. **Save Image...** บันทึก bytes ของภาพที่จับได้ โดยเลือกนามสกุลจาก signature ของ PNG หรือ BMP
8. เมื่อปิดหน้าต่าง `on_close()` จะพยายามตัดการเชื่อมต่อก่อนทำลายหน้าต่าง

## การจัดการภาพและการทำงานพร้อมกัน

การสื่อสารและการควบคุมส่วนใหญ่ทำงานใน Tkinter event thread; การจับภาพเป็นส่วนที่แยกไปทำใน daemon thread โดยเฉพาะ การอัปเดต widget จาก worker ทำผ่าน `self.after()` เพื่อให้การเปลี่ยน UI เกิดใน event loop หลัก

Pillow ใช้เปิด ปรับขนาด และแสดงภาพใน GUI รวมถึงสร้างภาพจำลอง ถ้า Pillow ไม่มี โปรแกรมยังเปิดได้ แต่ไม่สามารถแสดงภาพหรือสร้างภาพจำลองได้

## การรันโปรแกรม

```bash
python oscilloscope_gui.py
```

ต้องมี Python และ Tkinter; การเชื่อมต่อเครื่องจริงต้องติดตั้ง `pyvisa` และ VISA backend ที่รองรับอุปกรณ์ (เช่น `pyvisa-py` หรือ NI-VISA) ส่วนการแสดงภาพและ Simulation Mode ต้องติดตั้ง Pillow

```bash
python -m pip install pyvisa pyvisa-py pillow
```

หากต้องการเปิด Simulation Mode โดยไม่ติดตั้ง `pyvisa` ให้ติดตั้ง Pillow แต่ไม่ติดตั้ง PyVISA โปรแกรมจะไม่ส่งคำสั่งไปยังเครื่องมือจริงในโหมดนี้
