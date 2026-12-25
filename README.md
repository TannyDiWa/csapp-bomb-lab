# Bomb Lab

จิรัฐกานต์ จันทร์ห่อ

โปรแกรมจะรับ input ทีละบรรทัด ถ้าผิดจะเรียก `explode_bomb` วิธีที่ใช้คือดู assembly ของแต่ละ phase หาว่าตรงไหนเรียก `explode_bomb` แล้วย้อนดูว่าต้องทำยังไงถึงจะข้ามไปได้

ก่อนรันทุกครั้งตั้ง breakpoint กันระเบิดไว้ก่อน และเก็บคำตอบที่ได้แล้วไว้ใน `ans.txt` จะได้ไม่ต้องพิมพ์ใหม่

```
gdb ./bomb
(gdb) break explode_bomb
(gdb) run ans.txt
```

## Phase 1

**คำตอบ:** `Border relations with Canada have never been better.`

```
(gdb) disas phase_1
   <+4>:   mov    $0x402400,%esi
   <+9>:   call   0x401338 <strings_not_equal>
   <+14>:  test   %eax,%eax
   <+16>:  je     0x400ef7 <phase_1+23>
   <+18>:  call   0x40143a <explode_bomb>
```

`strings_not_equal` เทียบข้อความสองตัว ตัวแรกคือ input ของเราอยู่ใน `%rdi` ตัวที่สองอยู่ที่ address `0x402400` ถ้าเหมือนกันจะ return 0 แล้ว `je` จะกระโดดข้ามระเบิด เลยลองดูว่าที่ `0x402400` มีอะไร

```
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

`x/s` คือดูหน่วยความจำเป็น string ข้อความนี้คือตัวที่โปรแกรมเอาไปเทียบ จึงต้องพิมพ์ให้ตรงทุกตัวรวมจุดท้ายประโยค

**ผลทดสอบ:** `Phase 1 defused. How about the next one?`

## Phase 2

**คำตอบ:** `1 2 4 8 16 32`

```
(gdb) disas phase_2
   <+9>:   call   0x40145c <read_six_numbers>
   <+14>:  cmpl   $0x1,(%rsp)
   <+18>:  je     0x400f30 <phase_2+52>
   <+20>:  call   0x40143a <explode_bomb>
   ...
   <+27>:  mov    -0x4(%rbx),%eax
   <+30>:  add    %eax,%eax
   <+32>:  cmp    %eax,(%rbx)
   <+34>:  je     0x400f25 <phase_2+41>
   <+36>:  call   0x40143a <explode_bomb>
   <+41>:  add    $0x4,%rbx
```

จากชื่อ `read_six_numbers` แปลว่าต้องใส่เลข 6 ตัว บรรทัด `<+14>` เช็กว่าตัวแรกต้องเป็น 1

ส่วนใน loop `-0x4(%rbx)` คือตัวก่อนหน้า เอามาบวกตัวเองแล้วเทียบกับตัวปัจจุบัน แปลว่าแต่ละตัวต้องเป็น 2 เท่าของตัวก่อนหน้า

```
(gdb) break *0x400f1c
(gdb) run ans.txt
(gdb) print $eax
$1 = 2
(gdb) x/dw $rbx
0x7fffffff8f84:  2
```

หยุดตรงที่เทียบใน loop รอบแรก `%eax` คือค่าที่โปรแกรมต้องการ ส่วน `(%rbx)` คือเลขตัวที่สองที่เราใส่ ได้ 2 เท่ากัน จึงผ่าน

**ผลทดสอบ:** `That's number 2.  Keep going!`

## Phase 3

**คำตอบ:** `1 311`

```
(gdb) disas phase_3
   <+14>:   mov    $0x4025cf,%esi
   <+24>:   call   0x400bf0 <__isoc99_sscanf@plt>
   ...
   <+39>:   cmpl   $0x7,0x8(%rsp)
   <+44>:   ja     0x400fad <phase_3+106>
   <+46>:   mov    0x8(%rsp),%eax
   <+50>:   jmp    *0x402470(,%rax,8)
   ...
   <+118>:  mov    $0x137,%eax
   <+123>:  cmp    0xc(%rsp),%eax
   <+127>:  je     0x400fc9 <phase_3+134>
   <+129>:  call   0x40143a <explode_bomb>
```

```
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
```

ต้องใส่เลข 2 ตัว ตัวแรกต้องไม่เกิน 7 เพราะ `ja` ไปที่ระเบิด จากนั้น `jmp` จะกระโดดไปตามตารางโดยใช้ตัวแรกเป็น index ซึ่งก็คือ `switch` เลยดูตารางว่าแต่ละช่องไปที่ไหน

```
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

เลือกตัวแรกเป็น 1 จะไปที่ `0x400fb9` คือบรรทัด `<+118>` ซึ่งใส่ `0x137` ลงใน `%eax` แล้วเทียบกับเลขตัวที่สอง

```
(gdb) print 0x137
$1 = 311
```

ตัวที่สองจึงเป็น 311 ถ้าเลือกตัวแรกเป็นเลขอื่น ตัวที่สองก็จะเปลี่ยนไป ด่านนี้เลยมีหลายคำตอบ

**ผลทดสอบ:** `Halfway there!`

## Phase 4

**คำตอบ:** `7 0`

```
(gdb) disas phase_4
   <+34>:  cmpl   $0xe,0x8(%rsp)
   <+39>:  jbe    0x40103a <phase_4+46>
   <+41>:  call   0x40143a <explode_bomb>
   <+46>:  mov    $0xe,%edx
   <+51>:  mov    $0x0,%esi
   <+56>:  mov    0x8(%rsp),%edi
   <+60>:  call   0x400fce <func4>
   <+65>:  test   %eax,%eax
   <+67>:  jne    0x401058 <phase_4+76>
   <+69>:  cmpl   $0x0,0xc(%rsp)
   <+74>:  je     0x40105d <phase_4+81>
   <+76>:  call   0x40143a <explode_bomb>
```

ใส่เลข 2 ตัวเหมือน Phase 3 ตัวแรกต้องไม่เกิน 14 และ `func4(ตัวแรก, 0, 14)` ต้อง return 0 ส่วนตัวที่สองต้องเป็น 0 จากบรรทัด `<+69>`

จาก `disas func4` แปลงเป็น C ได้ประมาณนี้

```c
int func4(int x, int low, int high) {
    int mid = low + (high - low) / 2;
    if (mid > x) return 2 * func4(x, low, mid - 1);
    if (mid < x) return 2 * func4(x, mid + 1, high) + 1;
    return 0;
}
```

คล้าย binary search ถ้า x เท่ากับตรงกลางจะ return 0 เลย ตรงกลางของ 0 ถึง 14 คือ 7 จึงใส่ 7

```
(gdb) break *0x40104d
(gdb) run ans.txt
(gdb) print $eax
$1 = 0
```

หยุดหลัง `func4` ทำงานเสร็จ ได้ 0 ตามที่คิดไว้

**ผลทดสอบ:** `So you got that one.  Try this one.`

## Phase 5

**คำตอบ:** `ionefg`

```
(gdb) disas phase_5
   <+24>:  call   0x40131b <string_length>
   <+29>:  cmp    $0x6,%eax
   ...
   <+41>:  movzbl (%rbx,%rax,1),%ecx
   <+45>:  mov    %cl,(%rsp)
   <+48>:  mov    (%rsp),%rdx
   <+52>:  and    $0xf,%edx
   <+55>:  movzbl 0x4024b0(%rdx),%edx
   <+62>:  mov    %dl,0x10(%rsp,%rax,1)
   ...
   <+81>:  mov    $0x40245e,%esi
   <+86>:  lea    0x10(%rsp),%rdi
   <+91>:  call   0x401338 <strings_not_equal>
```

ต้องใส่ข้อความ 6 ตัวอักษร แต่ละตัวถูก `& 0xf` ให้เหลือ 4 บิตล่าง แล้วเอาไปเป็น index หยิบตัวอักษรจากตารางที่ `0x4024b0` ผลที่ได้ต้องตรงกับข้อความที่ `0x40245e`

```
(gdb) x/s 0x40245e
0x40245e:  "flyers"
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>:  "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
```

ใช้แค่ 16 ตัวแรกของตารางคือ `maduiersnfotvbyl` เพราะ 4 บิตมีค่าได้แค่ 0 ถึง 15 จากนั้นหาว่าแต่ละตัวของ `flyers` อยู่ช่องไหน แล้วเลือกตัวอักษรที่ 4 บิตล่างตรงกับเลขช่อง

| ต้องการ | ช่องที่ | ใช้ตัว | ASCII |
|---|---|---|---|
| f | 9 | i | 0x69 |
| l | 15 | o | 0x6f |
| y | 14 | n | 0x6e |
| e | 5 | e | 0x65 |
| r | 6 | f | 0x66 |
| s | 7 | g | 0x67 |

```
(gdb) break *0x4010bd
(gdb) run ans.txt
(gdb) x/s $rdi
0x7fffffff8fa0:  "flyers"
```

หยุดก่อนเทียบข้อความ เห็นว่า `ionefg` ถูกแปลงเป็น `flyers` แล้ว

**ผลทดสอบ:** `Good work!  On to the next...`

## Phase 6

**คำตอบ:** `4 3 2 1 6 5`

ด่านนี้ `disas phase_6` ยาวมาก เลยแบ่งดูเป็นช่วง

1. `<+18>` ถึง `<+93>` อ่านเลข 6 ตัว ทุกตัวต้องอยู่ระหว่าง 1 ถึง 6 และห้ามซ้ำ
2. `<+95>` ถึง `<+121>` เปลี่ยนแต่ละตัวเป็น `7 - x`
3. `<+123>` ถึง `<+222>` เอาเลขที่ได้ไปเลือก node แล้วต่อ linked list ใหม่ตามลำดับนั้น
4. `<+230>` ถึง `<+257>` เช็กว่าค่าใน list เรียงจากมากไปน้อย

ช่วงที่ 4 ดูจากตรงนี้ คือ node ปัจจุบันต้องมากกว่าหรือเท่ากับ node ถัดไป

```
   <+235>:  mov    0x8(%rbx),%rax
   <+239>:  mov    (%rax),%eax
   <+241>:  cmp    %eax,(%rbx)
   <+243>:  jge    0x4011ee <phase_6+250>
   <+245>:  call   0x40143a <explode_bomb>
```

ในช่วงที่ 3 มี address `0x6032d0` เลยเปิดดู

```
(gdb) x/24wx 0x6032d0
0x6032d0 <node1>:  0x0000014c  0x00000001  0x006032e0  0x00000000
0x6032e0 <node2>:  0x000000a8  0x00000002  0x006032f0  0x00000000
0x6032f0 <node3>:  0x0000039c  0x00000003  0x00603300  0x00000000
0x603300 <node4>:  0x000002b3  0x00000004  0x00603310  0x00000000
0x603310 <node5>:  0x000001dd  0x00000005  0x00603320  0x00000000
0x603320 <node6>:  0x000001bb  0x00000006  0x00000000  0x00000000
```

ช่องแรกคือค่า ช่องสองคือเลข node ช่องสามคือ address ของ node ถัดไป

| node | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| ค่า | 332 | 168 | 924 | 691 | 477 | 443 |

เรียงจากมากไปน้อยได้ node `3 4 5 6 1 2` แต่ input ถูกเปลี่ยนเป็น `7 - x` ก่อน จึงต้องเอา 7 ลบกลับ ได้ `4 3 2 1 6 5`

```
(gdb) break *0x40116f
(gdb) run ans.txt
(gdb) x/6dw $rsp
0x7fffffff8f40:  3  4  5  6
0x7fffffff8f50:  1  2
```

หยุดหลังช่วงที่ 2 เห็นว่าเลขที่ใส่ถูกเปลี่ยนเป็น `3 4 5 6 1 2` ตามที่ต้องการ

**ผลทดสอบ:** `Congratulations! You've defused the bomb!`

## ผลการรันทั้งหมด

```
$ ./bomb ans.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```
