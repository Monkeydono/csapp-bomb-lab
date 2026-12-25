# CS:APP Bomb Lab

รายงานการวิเคราะห์และปลดชนวนโปรแกรม `bomb` (x86-64) ด้วย GDB

- ชื่อ-นามสกุล: `ธยศ ขันทะยศ`
- รหัสนักศึกษา: `6610505420`

## การเตรียมการ

```bash
chmod +x bomb
file bomb          # ELF 64-bit LSB executable, x86-64, not stripped
gdb ./bomb
```

ไฟล์นี้ not stripped จึงมีชื่อฟังก์ชัน เช่น `phase_1` และ `explode_bomb` ให้ใช้ตั้ง breakpoint ได้ ก่อนทดลองทุกครั้งตั้ง `break explode_bomb` ไว้เพื่อหยุดก่อนระเบิดทำงาน หากหยุดที่จุดนี้ให้ใช้ `kill` แล้วเริ่มใหม่

รหัสที่พบแล้วเก็บไว้ใน `answers.txt` บรรทัดละด่าน แล้วใช้ `run answers.txt` เพื่อไม่ต้องพิมพ์ซ้ำ

ความรู้ที่ใช้: อาร์กิวเมนต์ของฟังก์ชันอยู่ใน `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9` ตามลำดับ และค่าที่คืนอยู่ใน `%rax`

---

## Phase 1: เปรียบเทียบสตริง

### การวิเคราะห์

```asm
400ee4: mov  $0x402400,%esi
400ee9: call 401338 <strings_not_equal>
400eee: test %eax,%eax
400ef0: je   400ef7
400ef2: call 40143a <explode_bomb>
```

`%rdi` เป็นสตริงที่ป้อน ส่วน `%esi` เป็นแอดเดรสของสตริงอ้างอิง `strings_not_equal` คืน 0 เมื่อสตริงเหมือนกัน และโปรแกรมจะข้าม `explode_bomb` เฉพาะเมื่อได้ 0 ดังนั้นข้อมูลที่ป้อนต้องตรงกับสตริงที่ `0x402400` ทุกตัวอักษร

### คำสั่ง GDB

```
(gdb) disassemble phase_1
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

`x/s` อ่านหน่วยความจำเป็นสตริง จึงเห็นข้อความอ้างอิงโดยตรง

### รหัสและผลการทดสอบ

```
Border relations with Canada have never been better.
```

ผล: `Phase 1 defused. How about the next one?`

![alt text](image.png)

---

## Phase 2: ลูปกับตัวเลข 6 ตัว

### การวิเคราะห์

`read_six_numbers` เรียก `sscanf` ด้วยรูปแบบ `"%d %d %d %d %d %d"` แล้วเก็บตัวเลขบน stack เริ่มที่ `(%rsp)`

```asm
400f0a: cmpl $0x1,(%rsp)       # ตัวแรกต้องเป็น 1
400f17: mov  -0x4(%rbx),%eax   # อ่านตัวก่อนหน้า
400f1a: add  %eax,%eax         # คูณ 2
400f1c: cmp  %eax,(%rbx)       # ตัวปัจจุบันต้องเท่ากัน
400f25: add  $0x4,%rbx         # เลื่อนไปตัวถัดไป
```

เงื่อนไขคือ `a[0] = 1` และ `a[i] = 2 × a[i-1]`

### คำสั่ง GDB

```
(gdb) disassemble phase_2
(gdb) x/s 0x4025c3
0x4025c3:  "%d %d %d %d %d %d"
(gdb) break *0x400f0a
(gdb) run answers.txt
(gdb) x/6dw $rsp
1  2  4  8
16 32
```

สตริงรูปแบบยืนยันว่าต้องป้อนจำนวนเต็ม 6 ตัว และ `x/6dw $rsp` ยืนยันตำแหน่งที่เก็บตัวเลข

### รหัสและผลการทดสอบ

```
1 2 4 8 16 32
```

ผล: `That's number 2.  Keep going!`

![alt text](image-1.png)

---

## Phase 3: switch และ jump table

### การวิเคราะห์

```asm
400f51: mov  $0x4025cf,%esi          # "%d %d"
400f6a: cmpl $0x7,0x8(%rsp)          # ตัวแรกต้องอยู่ในช่วง 0-7
400f6f: ja   400fad                  # ถ้าเกิน 7 ระเบิด
400f75: jmp  *0x402470(,%rax,8)      # กระโดดตาม jump table
...
400fbe: cmp  0xc(%rsp),%eax          # ตัวที่สองต้องเท่ากับค่าของ case
```

`ja` เปรียบเทียบแบบ unsigned ค่าติดลบจึงถูกมองเป็นค่ามากและไม่ผ่านด้วย ตัวเลขแรกเลือก case ซึ่งแต่ละ case ใส่ค่าคงที่ใน `%eax` แล้วเทียบกับตัวเลขที่สอง

### คำสั่ง GDB

```
(gdb) disassemble phase_3
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

ช่องที่ 0 ของตารางชี้ไป `0x400f7c` ซึ่งมีคำสั่ง `mov $0xcf,%eax` และ `0xcf` = 207 เมื่อจับคู่ครบทุกช่องจะได้

| ตัวแรก | ปลายทาง | ค่า hex | ตัวที่สอง |
|---|---|---|---|
| 0 | 0x400f7c | 0xcf | 207 |
| 1 | 0x400fb9 | 0x137 | 311 |
| 2 | 0x400f83 | 0x2c3 | 707 |
| 3 | 0x400f8a | 0x100 | 256 |
| 4 | 0x400f91 | 0x185 | 389 |
| 5 | 0x400f98 | 0xce | 206 |
| 6 | 0x400f9f | 0x2aa | 682 |
| 7 | 0x400fa6 | 0x147 | 327 |

### รหัสและผลการทดสอบ

```
0 207
```

ด่านนี้มี 8 คำตอบ คู่ใดในตารางก็ผ่าน เลือกใช้ `0 207`

ผล: `Halfway there!`

![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)

---

## Phase 4: ฟังก์ชันเรียกตัวเอง

### การวิเคราะห์

`phase_4` รับจำนวนเต็ม 2 ตัว โดยมีเงื่อนไขดังนี้

1. ตัวแรกอยู่ในช่วง 0-14 (`cmpl $0xe,0x8(%rsp)` และ `jbe`)
2. `func4(ตัวแรก, 0, 14)` ต้องคืน 0
3. ตัวที่สองต้องเป็น 0 (`cmpl $0x0,0xc(%rsp)`)

แปลง `func4` เป็นภาษา C ได้ประมาณนี้

```c
int func4(int x, int low, int high) {
    int mid = low + (high - low) / 2;
    if (x < mid)
        return 2 * func4(x, low, mid - 1);
    if (x > mid)
        return 2 * func4(x, mid + 1, high) + 1;
    return 0;
}
```

ฟังก์ชันนี้ทำงานแบบ binary search การไปทางขวาจะบวก 1 ทำให้ผลไม่เป็น 0 จึงต้องเลือกค่าที่พบทันทีหรือไปทางซ้ายอย่างเดียว ค่ากลางตามเส้นทางซ้ายคือ 7, 3, 1, 0

### คำสั่ง GDB

```
(gdb) disassemble phase_4
(gdb) disassemble func4
(gdb) break *0x40104d
(gdb) run answers.txt
(gdb) print $eax
$1 = 0
```

`0x40104d` เป็นคำสั่งถัดจากการเรียก `func4` ค่า `%eax` เป็น 0 จึงตรงกับเงื่อนไข

### รหัสและผลการทดสอบ

```
7 0
```

ค่า 7 เท่ากับ mid ในรอบแรก (`0 + 14/2`) จึงคืน 0 ทันที คำตอบอื่นที่ผ่านคือ `3 0`, `1 0` และ `0 0`

ผล: `So you got that one.  Try this one.`

![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-10.png)
![alt text](image-11.png)

---

## Phase 5: แปลงตัวอักษรด้วยตาราง

### การวิเคราะห์

```asm
40107f: cmp    $0x6,%eax             # ต้องยาว 6 ตัวอักษร
40108b: movzbl (%rbx,%rax,1),%ecx    # อ่านทีละตัว
401096: and    $0xf,%edx             # เก็บเฉพาะ 4 บิตล่าง
401099: movzbl 0x4024b0(%rdx),%edx   # ใช้เป็น index ของตาราง
4010b3: mov    $0x40245e,%esi        # สตริงเป้าหมาย
4010bd: call   401338 <strings_not_equal>
```

แต่ละตัวอักษรถูกแปลงเป็น `table[c & 0xf]` และผลลัพธ์ 6 ตัวต้องตรงกับสตริงเป้าหมาย

### คำสั่ง GDB

```
(gdb) disassemble phase_5
(gdb) x/s 0x40245e
0x40245e:  "flyers"
(gdb) x/16c 0x4024b0
m a d u i e r s
n f o t v b y l
```

(ผลของ `x/16c` ย่อให้เหลือเฉพาะตัวอักษร)

หา index ของแต่ละตัวใน `flyers` แล้วเลือกตัวอักษรที่ 4 บิตล่างตรงกับ index

| เป้าหมาย | index | ตัวที่เลือก | ASCII |
|---|---|---|---|
| f | 9 | i | 0x69 |
| l | 15 | o | 0x6f |
| y | 14 | n | 0x6e |
| e | 5 | e | 0x65 |
| r | 6 | f | 0x66 |
| s | 7 | g | 0x67 |

ตรวจผลหลังแปลง

```
(gdb) break *0x4010bd
(gdb) run answers.txt
(gdb) x/s $rdi
"flyers"
```

### รหัสและผลการทดสอบ

```
ionefg
```

มีหลายคำตอบ เพราะใช้เพียง 4 บิตล่างของแต่ละตัวอักษร

ผล: `Good work!  On to the next...`

![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)

---

## Phase 6: เรียงลำดับ linked list

### การวิเคราะห์

การทำงานแบ่งเป็น 5 ช่วง

1. อ่านตัวเลข 6 ตัว แต่ละตัวต้องอยู่ในช่วง 1-6 และห้ามซ้ำ (`0x401114`-`0x401151`)
2. แปลงทุกตัวเป็น `7 - x` (`0x40115b`-`0x40116d`)
3. ใช้ค่าที่แปลงแล้วเลือก node จาก linked list ที่ `0x6032d0` (`0x40116f`-`0x4011a9`)
4. เชื่อม node ใหม่ตามลำดับที่เลือก (`0x4011ab`-`0x4011d2`)
5. ตรวจว่าค่าของ node ปัจจุบันมากกว่าหรือเท่ากับ node ถัดไป (`0x4011df`-`0x4011f5`)

ดังนั้น node ต้องเรียงค่าจากมากไปน้อย

### คำสั่ง GDB

```
(gdb) disassemble phase_6
(gdb) x/24dw 0x6032d0
<node1>:  332  1  6304480  0
<node2>:  168  2  6304496  0
<node3>:  924  3  6304512  0
<node4>:  691  4  6304528  0
<node5>:  477  5  6304544  0
<node6>:  443  6  0        0
```

คอลัมน์แรกคือค่าของ node คอลัมน์ที่สองคือหมายเลข และสองคอลัมน์สุดท้ายคือ pointer ไป node ถัดไป

เรียงจากมากไปน้อย: 924 > 691 > 477 > 443 > 332 > 168 คือ node 3, 4, 5, 6, 1, 2

โปรแกรมแปลงข้อมูลด้วย `7 - x` จึงต้องแปลงกลับด้วย `7 - node`

| node ที่ต้องการ | 3 | 4 | 5 | 6 | 1 | 2 |
|---|---|---|---|---|---|---|
| ตัวเลขที่ป้อน | 4 | 3 | 2 | 1 | 6 | 5 |

ตรวจค่าหลังแปลง

```
(gdb) break *0x40116f
(gdb) run answers.txt
(gdb) x/6dw $rsp
3  4  5  6
1  2
```

### รหัสและผลการทดสอบ

```
4 3 2 1 6 5
```

ผล: `Congratulations! You've defused the bomb!`

![alt text](image-17.png)
![alt text](image-18.png)
![alt text](image-19.png)
![alt text](image-20.png)
![alt text](image-21.png)
![alt text](image-22.png)
![alt text](image-23.png)
![alt text](image-24.png)
![alt text](image-25.png)
![alt text](image-26.png)

---

## สรุปผล

| Phase | รหัส |
|---|---|
| 1 | `Border relations with Canada have never been better.` |
| 2 | `1 2 4 8 16 32` |
| 3 | `0 207` |
| 4 | `7 0` |
| 5 | `ionefg` |
| 6 | `4 3 2 1 6 5` |

ทดสอบครบทุกด่านด้วย `./bomb answers.txt`

```
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```

![alt text](image-27.png)