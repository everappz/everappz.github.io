---
title: "วิธี Scrobble ประวัติเพลงจาก Evermusic หรือ Flacbox ไปยัง Last.fm"
description: "เรียนรู้วิธีเชื่อมต่อ Evermusic หรือ Flacbox กับ Last.fm เพื่อติดตามประวัติการฟัง เข้าถึงสถิติการเล่น และรับคำแนะนำเพลง ลองใช้เครื่องเล่นเพลง Last.fm ที่ดีที่สุดสำหรับ iPhone และ Mac"
date: 2024-12-20
tags: ["เพลง", "lastfm", "scrobble", "ติดตาม"]
keywords: [
  "เครื่องเล่นเพลง lastfm",
  "scrobble Evermusic lastfm",
  "scrobble Flacbox lastfm",
  "เชื่อมต่อ Evermusic กับ lastfm",
  "เชื่อมต่อ Flacbox กับ lastfm",
  "ติดตามประวัติการฟัง lastfm iPhone",
  "การรวม lastfm iOS",
  "สถิติการเล่นเพลง iPhone",
  "วิธีใช้ lastfm บน iPhone"
]
readingTime: 2
---

{{< ls-author-byline >}}


**สรุป:** ทั้ง Evermusic และ Flacbox มี Last.fm scrobbling ในตัว เชื่อมต่อบัญชีของคุณในส่วน **การเชื่อมต่อ** และทุกเพลงที่คุณเล่นจะถูกบันทึกโดยอัตโนมัติ -- แม้ในขณะที่คุณออฟไลน์ การตั้งค่าใช้เวลาน้อยกว่าหนึ่งนาที

![วิธี Scrobble ประวัติเพลงจาก Evermusic หรือ Flacbox ไปยัง Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_acb5cfbde21649a9841b86e236fd36de~mv2.png)

## บทนำ

[**Last.fm**](http://Last.fm) เป็นบริการติดตามและแนะนำเพลงที่ทรงพลัง ช่วยให้คุณเก็บประวัติโดยละเอียดเกี่ยวกับพฤติกรรมการฟังเพลง ค้นพบคำแนะนำเพลงส่วนบุคคล และเข้าถึงสถิติการเล่น

[**การลงทะเบียนฟรี**](https://www.last.fm/join) และง่าย — เพียงเข้าไปที่ [Last.fm](https://www.last.fm) และสร้างบัญชีเพื่อเริ่มต้น

![ตัวอย่างรูปภาพ](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_c9eeca3c1c914ce0a4a3eef9a17e5ed5~mv2.png)

## วิธีเปิดใช้งาน Last.fm ใน Evermusic หรือ Flacbox

1. **เปิด** Evermusic หรือ Flacbox แล้วเปิด **การตั้งค่า**
2. **เลื่อน** ไปที่ส่วน **การตั้งค่าแอป** แล้วแตะ **Last.fm**
3. **ป้อน** ชื่อผู้ใช้และรหัสผ่าน **Last.fm** ของคุณ จากนั้นแตะ **เชื่อมต่อ** มั่นใจได้ว่าแอปไม่เก็บชื่อผู้ใช้หรือรหัสผ่านของคุณ แอปจะบันทึก access token อย่างปลอดภัยใน keychain ของอุปกรณ์ โทเคนนี้ใช้เพื่ออัปเดตประวัติการฟังของคุณผ่าน API อย่างเป็นทางการของ Last.fm ผ่านการเชื่อมต่อที่ปลอดภัย

![วิธีเปิดใช้งาน Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_385ba38d08f14c7d9f076baced4b8b65~mv2.png)

## สิ่งที่เกิดขึ้นหลังการเชื่อมต่อ

- เมื่อเชื่อมต่อแล้ว หน้าจอ Last.fm จะแสดง **เชื่อมต่อในชื่อ** พร้อมชื่อผู้ใช้ Last.fm ของคุณ และอธิบายว่าแทร็กจะถูก scrobble เมื่อใด: หลังจากเล่นจบ หากแทร็กมีความยาวอย่างน้อย 30 วินาที มีชื่อเพลง และมีข้อมูลศิลปินหรืออัลบั้ม หน้าจอนี้ยังแสดงปุ่ม **ตัดการเชื่อมต่อ** ด้วย
- เริ่มเล่นเพลงใดก็ได้ แอปจะ **อัปเดตประวัติการฟังของคุณโดยอัตโนมัติ** บน Last.fm
- **Scrobbling ออฟไลน์**: หากคุณออฟไลน์ แอปจะจัดเก็บประวัติการเล่นของคุณในเครื่อง และอัปโหลดไปยัง Last.fm เมื่อคุณกลับมาออนไลน์

## วิธีตัดการเชื่อมต่อ Last.fm

คุณสามารถตัดการเชื่อมต่อบัญชี Last.fm ได้ตลอดเวลา การทำเช่นนี้จะหยุดแอปจากการอัปเดตประวัติการฟังและลบ access token ออกจากอุปกรณ์ของคุณ เพียงแตะปุ่ม **ตัดการเชื่อมต่อ**

![วิธีตัดการเชื่อมต่อ Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_5fde429d5afb4cafacbf7cfcc16de370~mv2.png)

## เพลิดเพลินกับสถิติการเล่นและคำแนะนำ

หลังจากใช้แอปเป็นเวลาหลายสัปดาห์หรือหลายเดือน ให้เข้าเว็บไซต์ Last.fm อีกครั้งเพื่อสำรวจสถิติการเล่นโดยละเอียดและค้นพบเพลงใหม่ที่ตรงกับความชอบของคุณ

![สถิติการเล่นและคำแนะนำ](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_68ed03d282054d4f9718c2fc0c6fd48b~mv2.png)

## สรุป

การ scrobble ประวัติเพลงจาก Evermusic หรือ Flacbox ไปยัง [Last.fm](http://Last.fm) เป็นวิธีที่ง่ายและมีประสิทธิภาพในการยกระดับประสบการณ์ทางเพลงของคุณ ด้วยฟีเจอร์อย่างสถิติการเล่น คำแนะนำส่วนบุคคล และ scrobbling ออฟไลน์ คุณสามารถเจาะลึกพฤติกรรมการฟังและค้นพบเพลงที่คุณจะหลงรัก เริ่ม scrobble วันนี้และใช้ประโยชน์สูงสุดจากสิ่งที่ [Last.fm](http://Last.fm) มอบให้!

![สรุป](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm/21260c_c03a97ce989b4603833920ee3e872575~mv2.png)

## คำถามที่พบบ่อย

{{% ls-details title="Last.fm scrobbling ฟรีหรือไม่?" closed="true" %}}
ใช่ Last.fm เสนอบัญชีฟรีที่รวม scrobbling เต็มรูปแบบ ประวัติการฟัง และคำแนะนำพื้นฐาน สมาชิกแบบชำระเงิน Last.fm Pro เพิ่มฟีเจอร์พิเศษบนเว็บไซต์ Last.fm แต่ไม่จำเป็นสำหรับ scrobbling จาก Evermusic หรือ Flacbox
{{% /ls-details %}}

{{% ls-details title="Scrobbling ทำงานเมื่อฉันออฟไลน์หรือไม่?" closed="true" %}}
ใช่ ทั้ง Evermusic และ Flacbox จัดเก็บประวัติการเล่นของคุณในเครื่อง เมื่อคุณกลับมาออนไลน์ แอปจะอัปโหลด scrobble ที่รอคิวไปยัง Last.fm โดยอัตโนมัติ
{{% /ls-details %}}

{{% ls-details title="แอปเก็บข้อมูลรับรอง Last.fm ของฉันหรือไม่?" closed="true" %}}
ไม่ แอปจะบันทึกเฉพาะ access token ที่ปลอดภัยใน keychain ของอุปกรณ์ของคุณ ชื่อผู้ใช้และรหัสผ่านของคุณจะไม่ถูกจัดเก็บ
{{% /ls-details %}}

{{% ls-details title="ฉันสามารถ scrobble จากทั้ง iPhone และ Mac ได้หรือไม่?" closed="true" %}}
ได้ Evermusic และ Flacbox รองรับ Last.fm scrobbling บน iPhone, iPad และ Mac เชื่อมต่อบัญชีของคุณในแต่ละอุปกรณ์ที่คุณต้องการติดตามการเล่น
{{% /ls-details %}}

{{% ls-details title="ฉันจะหยุด scrobbling โดยไม่ลบบัญชี Last.fm ได้อย่างไร?" closed="true" %}}
เปิดส่วน **การเชื่อมต่อ** ใน Evermusic หรือ Flacbox แล้วแตะ **ตัดการเชื่อมต่อ** ข้าง Last.fm การทำเช่นนี้จะลบ access token และหยุด scrobbling ขณะที่ยังคงรักษาบัญชีและประวัติ Last.fm ของคุณไว้
{{% /ls-details %}}
