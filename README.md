# Rubik 3×3

เว็บสอนรูบิค 3×3 สองภาษา ไทยและอังกฤษ — https://kunakorndev.github.io/Rubik/

A website that teaches the 3×3 Rubik's cube, in Thai and English.

เว็บมีหน้ารหัสผ่านกันคนทั่วไป แต่ไฟล์ใน repo นี้ยังเป็นสาธารณะ / The site asks for a password to keep casual visitors out; the files in this repo are still public.

## มีอะไรบ้าง / What is in it

| | |
|---|---|
| **บทเรียน / Lessons** | 8 บท มีเสียงบรรยาย คิวบ์สามมิติหมุนตามจังหวะเสียง แล้วหยุดรอให้ทำตาม / Eight narrated lessons. The 3D cube turns in time with the voice, then waits for you. |
| **ฝึก / Practice** | ดูเคส คิดเอง แล้วกดเฉลย / See a case, work it out, then check the answer. |
| **จับเวลา / Timer** | สแครมเบิล จับเวลา ค่าเฉลี่ย 5 และ 12 ครั้ง / Scrambles, timing, averages of 5 and 12. |
| **บทเสริม / Further lessons** | Cross, F2L 41, 2-look OLL/PLL, OLL 57, PLL 21 |

ปุ่มเสียงมุมขวาบน เปิดหรือปิดเพลงคลอกับเสียงหมุนคิวบ์ / The sound button at the top right turns the background music and the cube's turning sound on or off.

ปุ่ม ไทย / EN มุมขวาบนเปลี่ยนทั้งตัวหนังสือและเสียงบรรยาย / The ไทย / EN switch at the top right changes both the text and the narration.

## ผลทดสอบวิธีแก้ / How the method was tested

ทดสอบทุกสภาพที่เป็นไปได้ของแต่ละขั้น ด้วยโปรแกรมที่ทำตามกฎในบทเรียน / Every possible case of each step, checked by a program that follows the rules in the lessons.

| ขั้น / Step | สภาพที่ทดสอบ / Cases | แก้ไม่ได้ / Failures | ท่าเฉลี่ย / Average turns |
|---|--:|--:|--:|
| 1 | 190,080 | 0 | 17 |
| 2 | 136,080 | 0 | 55 |
| 3 | 26,880 | 0 | 43 |
| 4–7 | 62,208 | 0 | 114 |

คิวบ์สุ่มทั้งลูก 5,000,000 ลูก แก้ได้ทุกลูก เฉลี่ย 229 ท่า / 5,000,000 random cubes, all solved, 229 turns on average.

## ไฟล์ / Files

- `index.html` หน้าเว็บทั้งหมด ไม่ต้องติดตั้งหรือ build / the whole site, no build step
- `art/` ภาพประกอบ / illustrations
- `voice/th/`, `voice/en/` เสียงบรรยาย / narration
- `music/` เพลงคลอ / background music

เปิดในเครื่องตัวเอง / To run it locally: `python3 -m http.server`

## เสียง / Voices

เสียงสังเคราะห์ ไทย: MakHamTTS Paradee จาก [PyThaiTTS](https://github.com/PyThaiNLP/PyThaiTTS), อังกฤษ: [Kokoro](https://github.com/hexgrad/kokoro) (Apache 2.0) / Synthetic voices.

## เพลงคลอ / Music

`sakura.mp3` さくらさくら เพลงพื้นบ้านญี่ปุ่นสมัยเอโดะ เสียงโคโตะสังเคราะห์ด้วยโปรแกรม ทำขึ้นสำหรับเว็บนี้ / An Edo-period folk song on a synthetic koto, made for this site.

`sakura-low.mp3` เพลงเดียวกันที่เบาลงเหลือ 25% ใช้ตอนมีเสียงบรรยายบน iPhone ซึ่งไม่ยอมให้เว็บปรับความดังเพลง ถ้าเปลี่ยนเพลงต้องทำไฟล์นี้ใหม่ด้วย / The same song at 25%, used during narration on an iPhone, which does not let a page change the music volume. Remake it if the song changes.

เสียงหมุนคิวบ์สร้างด้วยโค้ดใน `index.html` ไม่มีไฟล์เสียง / The turning sound is made by code in `index.html`, not a file.
