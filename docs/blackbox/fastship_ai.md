สำหรับขั้นที่ 3 ผมจะทำ Test Case ด้วย AI โดยใช้ Requirement เดียวกัน และใช้เทคนิค **EP (Equivalence Partitioning)** ทั้งหมด พร้อมหลีกเลี่ยงการใช้ค่าน้ำหนักและระยะทางซ้ำกันตามเงื่อนไขที่กำหนดไว้ก่อนหน้า

เนื้อหาด้านล่างสามารถนำไปใส่ใน `docs/blackbox/fastship_ai.md` ได้เลย

# AI-Generated Test Cases: FastShip

**AI Tool:** ChatGPT (GPT-6)

## Test Cases

```
TC,weight_kg,distance_km,member,expected_baht,technique
TC01,0.5,30,none,50,EP
TC02,3,120,VIP,127.5,EP
TC03,0.05,15,none,Invalid,EP
TC04,0.8,45,none,50,EP
TC05,2,80,normal,142.5,EP
TC06,7,250,none,300,EP
TC07,15,450,VIP,382.5,EP
TC08,25,600,none,Invalid,EP
TC09,0.6,40,VIP,42.5,EP
TC10,4,150,normal,142.5,EP
TC11,8,350,VIP,255,EP
TC12,12,550,normal,522.5,EP
TC13,0.3,10,normal,47.5,EP
TC14,6,180,none,250,EP
TC15,18,400,VIP,382.5,EP
TC16,22,700,normal,Invalid,EP
```

## Test Coverage

- **Weight:** ครอบคลุมทั้ง 6 Equivalence Partitions ได้แก่ 4 กลุ่ม Valid และ 2 กลุ่ม Invalid
- **Distance:** ครอบคลุมทั้ง 4 กลุ่ม Valid ได้แก่ 1–50, 51–200, 201–500 และมากกว่า 500 กิโลเมตร
- **Member:** ครอบคลุมสมาชิก VIP, normal และ none
- **Invalid Input:** ทดสอบน้ำหนักต่ำกว่า 0.1 กก. และมากกว่า 20 กก.
- **Technique:** ใช้ Equivalence Partitioning (EP) ทุกกรณี

## Assumptions and Questions

1. สมมติว่าส่วนลดสมาชิกคิดจากยอดรวมค่าจัดส่งตามน้ำหนักและค่าระยะทาง
2. ยังไม่กำหนดวิธีจัดการน้ำหนัก 1.05 กก. เนื่องจากไม่อยู่ในช่วงน้ำหนักที่ระบุไว้
3. ยังไม่ชัดเจนว่าระยะทางต่ำกว่า 1 กม. สามารถใช้บริการได้หรือไม่ จึงควรถามลูกค้าเพิ่มเติม

## **จุดที่ควรนำไปเปรียบเทียบกับ Test Case ที่ออกแบบเอง**

1. AI ครอบคลุมกลุ่มน้ำหนัก Valid และ Invalid ครบหรือไม่
2. AI ทดสอบระยะทางครบทั้ง 4 กลุ่มหรือไม่
3. AI ทดสอบสมาชิกครบทั้ง 3 ประเภทหรือไม่
4. มีการคำนวณส่วนลดผิดหรือไม่
5. มีกรณีที่ AI มองข้าม Requirement ที่ไม่ชัดเจนหรือไม่

**ข้อสำคัญ:** อย่าเพิ่งสรุปว่า AI ออกแบบดีกว่าคน ให้ตรวจสอบ Expected Result และ Coverage ของทั้งสองชุดก่อน แล้วจึงเขียนข้อสรุปจากหลักฐานจริงครับ