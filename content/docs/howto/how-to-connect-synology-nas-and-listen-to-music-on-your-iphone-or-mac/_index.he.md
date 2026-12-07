---
title: "כיצד לחבר Synology NAS ולהאזין למוזיקה ב-iPhone או Mac"
date: 2024-09-19
description: "למדו כיצד לחבר את ה-Synology NAS שלכם באמצעות API מקורי או QuickConnect ולהזרים מוזיקה באיכות גבוהה ל-iPhone או Mac עם Evermusic ו-Flacbox."
keywords: ["synology nas", "הזרמת מוזיקה", "quickconnect", "evermusic synology", "flacbox synology", "נגן מוזיקה nas", "מוזיקה iphone nas"]
tags: ["מוזיקה", "הזרמה", "nas", "synology", "quickconnect"]
readingTime: 4
---

{{< ls-author-byline >}}


**תקציר:** חברו את ה-Synology NAS שלכם ל-Evermusic או Flacbox באמצעות ה-API המקורי של Synology -- באופן ידני דרך כתובת IP או באופן אוטומטי דרך מזהה QuickConnect. QuickConnect מאפשר לכם להזרים מוזיקה מרחוק ללא העברת פורטים. שתי האפליקציות תומכות ב-FLAC, MP3, WAV ופורמטים נוספים באיכות גבוהה.

אם אתם מחפשים דרך חלקה לחבר את ה-Synology NAS שלכם וליהנות מספריית המוזיקה שלכם ב-iPhone או Mac, אפליקציות Evermusic ו-Flacbox הן הפתרונות המושלמים. אפליקציות אלו תומכות במגוון רחב של פורמטי שמע, כולל FLAC, MP3 ו-WAV, מה שמקל על הזרמה והאזנה למוזיקה באיכות גבוהה ישירות מה-Synology NAS שלכם.

במדריך זה, נראה לכם כיצד לחבר את ה-Synology NAS שלכם לאפליקציית Evermusic או Flacbox באמצעות ה-API המקורי של Synology ותכונת QuickConnect. על ידי ניצול ה-API הישיר של Synology, תוכלו לגשת בבטחה לספריית המוזיקה שלכם מחוץ לרשת הביתית שלכם ללא צורך בהגדרות מסובכות כמו WebDAV, SMB, DLNA. עם QuickConnect, תוכלו להזרים ולנהל את המוזיקה שלכם מכל מקום, באמצעות ה-iPhone או Mac שלכם.

## שלב 1: הגדרת הרשאות תיקייה משותפת (אופציונלי)

1. פתחו את **לוח הבקרה** ועברו לקטע **תיקייה משותפת**.

![תיקייה משותפת](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png)

2. בחרו את תיקיית **המוזיקה** ולחצו על **עריכה**.

3. בלשונית **הרשאות**, הגדירו את ההרשאות. אפשרו גישת אורח עם קריאה בלבד אם אתם רק צריכים להאזין למוזיקה, או קריאה/כתיבה אם אתם צריכים לשנות קבצים. שמרו את השינויים.

![הרשאות](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_43b09e36fc284a43b867e588da32b314~mv2.png)

## שלב 2: מציאת כתובת ה-IP של Synology NAS

1. פתחו את **לוח הבקרה** ועברו ללשונית **ממשק רשת**.

![ממשק רשת](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png)

2. או השתמשו בדפדפן האינטרנט שלכם כדי לבקר ב-[find.synology.com](http://find.synology.com).

![מצאו Synology](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png)

3. רשום את כתובת ה-IP של ה-Synology NAS שלכם (לדוגמה, 192.168.18.137).

## שלב 3: מציאת פורטי הרשת של Synology NAS

תוכלו למצוא את התיעוד הרשמי של Synology עבור פורטי הרשת המוגדרים כברירת מחדל של DSM ב[מאמר זה ממרכז הידע של Synology](https://kb.synology.com/en-global/DSM/tutorial/What_network_ports_are_used_by_Synology_services).

Synology DSM משתמש בפורטים המוגדרים כברירת מחדל הבאים:
- **HTTP (גישה לאינטרנט):** פורט **5000**
- **HTTPS (גישה מאובטחת לאינטרנט):** פורט **5001**

אלו הם הפורטים המוגדרים כברירת מחדל לגישה לממשק DSM.

![פורטי רשת](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61d64239cd7e4bfab2530c32b5a8ceee~mv2.png)

## שלב 4: הפעלת תכונת מזהה QuickConnect

מזהה QuickConnect של Synology הוא מזהה ייחודי המאפשר לכם לגשת ל-Synology NAS שלכם מרחוק דרך האינטרנט ללא צורך בהגדרת הגדרות רשת מסובכות כמו העברת פורטים. QuickConnect מפשט גישה מרחוק על ידי שימוש בשרתי Synology ליצירת חיבור בין ה-NAS שלכם למכשיר שלכם, כמו הטלפון החכם או המחשב, דרך מזהה QuickConnect.

**כיצד למצוא או להגדיר את מזהה ה-QuickConnect שלכם:**

1. **התחברו ל-DSM.**
2. עברו אל **לוח הבקרה > גישה חיצונית > QuickConnect**.
3. **הפעילו QuickConnect** וצרו או צפו במזהה ה-QuickConnect הייחודי שלכם.

![QuickConnect](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_504d681f7e5848fabe0ee57fc80e770b~mv2.png)

## שלב 5: התחברות ל-Synology NAS ב-iPhone/Mac באמצעות Evermusic או Flacbox

[Evermusic](https://apps.apple.com/us/app/evermusic-cloud-music-player/id885367198) ו-[Flacbox](https://apps.apple.com/us/app/flacbox-hi-res-music-player/id1097564256) הן אפליקציות נגן מוזיקה המיועדות למכשירי iOS ו-macOS, כל אחת מציעה תכונות ויכולות ייחודיות לניהול וליהנות מספריית המוזיקה שלכם.

1. פתחו את אפליקציית Evermusic או Flacbox ועברו ללשונית **חיבורים**.

![חיבורים](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png)

2. בחרו **לחבר אחסון בענן** ובחרו **Synology Drive**.

![Synology Drive](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_eb5e8f1a02b64748a9fa23eee5df7e0d~mv2.jpg)

יש לכם שתי אפשרויות חיבור: **ידני** באמצעות כתובת ה-IP והפורט של השרת, או **אוטומטי** דרך מזהה QuickConnect.

### חיבור ידני

לשיטה הידנית, תצטרכו את כתובת ה-IP הישירה ומספר הפורט שקיבלתם בשלבים הקודמים.

1. הזינו את כתובת ה-URL של השרת שקיבלתם בשלב 2, בפורמט הבא: PROTOCOL://IP_ADDRESS:PORT_NUMBER
   - השתמשו ב-**פורט 5000** עבור HTTP ו-**פורט 5001** עבור חיבורי HTTPS.

   לדוגמה:
   - HTTP: [http://192.168.18.137:5000](http://192.168.18.137:5000)
   - HTTPS: [https://192.168.18.137:5001](https://192.168.18.137:5001)

2. ניתן לאשר את מספר הפורט בפועל בשלב 3 של ההגדרה.
3. הזינו את **שם המשתמש** ו**סיסמה** שלכם ל-Synology NAS.
4. הקישו על **להיכנס** ליצירת החיבור.

![חיבור ידני](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_8952ec16c92046fd81d62bff4139a97b~mv2.jpg)

### חיבור אוטומטי

לחיבור האוטומטי, תשתמשו ב-**מזהה QuickConnect** משלב 4. במקום להזין ידנית את כתובת ה-IP ומספר הפורט של ה-Synology NAS שלכם, פשוט הזינו את **מזהה QuickConnect**. האפליקציה תאחזר אוטומטית את מידע החיבור הנדרש.

שיטה זו מאפשרת לכם לגשת ל-NAS שלכם מרחוק, אפילו מחוץ לרשת הביתית שלכם, כך שתוכלו לנהל את הקבצים שלכם מהאינטרנט ללא צורך בהגדרת העברת פורטים או כתובות IP סטטיות.

![חיבור אוטומטי](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_68bd2a6bcbf844eea7248cbe1c1cb3fe~mv2.jpg)

## אימות דו-שלבי

החל מ-DSM 4.2, Synology הציגה **אימות דו-שלבי** לשיפור האבטחה. תכונה זו דורשת קוד **סיסמה חד-פעמית (OTP)**, שנוצר על ידי אפליקציית אימות, בנוסף לפרטי ההתחברות הרגילים שלכם. אם הפעלת אימות דו-שלבי, לאחר הזנת שם המשתמש והסיסמה, תצטרכו גם להזין את ה-OTP כדי להתחבר להפעלת ה-DSM שלכם.

שימו לב, ברגע שההפעלה שלכם פגה, יהיה צורך לאשר מחדש את האפליקציה באופן ידני. לאישור מחדש:

1. עברו ללשונית **חיבורים** באפליקציה.
2. הקישו על כפתור **עוד פעולות** ליד שם השרת.
3. בחרו **הגדרות** מהתפריט כדי להזין את קוד האימות החדש ולהשלים את תהליך האישור מחדש.

זה מבטיח שגם אם אתם ניגשים ל-NAS שלכם מרשת לא מהימנה, הנתונים שלכם נשארים מאובטחים.

## שלב 6: ניווט והשמעת מוזיקה

1. לאחר החיבור, השרת יופיע בסעיף **אחסון בענן**.

![מכשירים מחוברים](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61446121c6b240f1a2c04ecd4c4badc0~mv2.jpg)

2. נווטו לתיקיית **המוזיקה** והקישו על כל קובץ שמע כדי להתחיל בהשמעה.

![השמעת מוזיקה](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_1702cbbfaa474d5b8c64fb9ca5e77dd4~mv2.jpg)

## שלב 7: הוספת תיקיית ענן מחוברת לספריית המוזיקה

1. פתחו את קטע **ספרייה** באפליקציה.
2. הקישו על כפתור **עוד פעולות**, בחרו **להוסיף קבצים** ובחרו **חיבורים**.
3. בחרו את שרת ה-NAS המחובר ובחרו את תיקיית **המוזיקה**. הקישו **סיום**.
4. האפליקציה תסרוק את תיקיית המוזיקה ותוסיף קבצי שמע נתמכים לספריית המוזיקה. מטאדאטה ייטען והרצועות שלכם ייקובצו לפי אלבום, אמן וז'אנר.

## סיכום

על ידי ביצוע שלבים אלו, תוכלו בקלות להגדיר חיבור ב-Synology NAS שלכם ולהזרים את כל ספריית המוזיקה שלכם ל-iPhone או Mac באמצעות Evermusic או Flacbox. בין אם אתם בבית או בדרכים, תהנו מגישה חלקה ואיכותית לרצועות האהובות עליכם מכל מקום באמצעות QuickConnect. נצלו את הגמישות והנוחות שאפליקציות אלו מציעות, והתחילו לנהל את אוסף המוזיקה שלכם בקלות בכל המכשירים שלכם.

עם גישה מרחוק מאובטחת דרך QuickConnect ותמיכה במגוון רחב של פורמטי שמע, לעולם לא תהיה רחוק מהמוזיקה שלכם. כעת, הקבצים המאוחסנים ב-NAS שלכם נמצאים במרחק הקשה אחת!

## שאלות נפוצות

{{% ls-details title="מה ההבדל בין חיבור ידני ל-QuickConnect?" closed="true" %}}
חיבור ידני משתמש בכתובת ה-IP והפורט של ה-NAS, שעובד ברשת המקומית שלכם. QuickConnect משתמש בשירות הממסר של Synology ליצירת חיבור מכל מקום דרך האינטרנט, ללא העברת פורטים.
{{% /ls-details %}}

{{% ls-details title="האם אוכל להזרים מוזיקה מ-Synology NAS מחוץ לרשת הביתית שלי?" closed="true" %}}
כן. הפעילו QuickConnect ב-Synology NAS שלכם והשתמשו במזהה QuickConnect ב-Evermusic או Flacbox כדי להזרים מוזיקה מכל מקום עם חיבור לאינטרנט.
{{% /ls-details %}}

{{% ls-details title="אילו פורמטי שמע נתמכים בהזרמה מ-Synology NAS?" closed="true" %}}
Evermusic ו-Flacbox תומכים ב-FLAC, MP3, AAC, WAV, ALAC, OGG, WMA, DSD ופורמטים רבים נוספים. כל הפורמטים הנתמכים עובדים בהזרמה מ-Synology NAS.
{{% /ls-details %}}

{{% ls-details title="האם אני צריך אימות דו-שלבי כדי להתחבר?" closed="true" %}}
לא, אימות דו-שלבי הוא אופציונלי. עם זאת, אם הפעלת אימות דו-שלבי ב-Synology DSM שלכם, האפליקציה תבקש סיסמה חד-פעמית בעת ההתחברות. תצטרכו לאשר מחדש כאשר ההפעלה פגה.
{{% /ls-details %}}

{{% ls-details title="האם עלי להשתמש ב-API המקורי של Synology, WebDAV או SMB כדי להתחבר?" closed="true" %}}
ה-API המקורי של Synology עם QuickConnect הוא הבחירה הטובה ביותר לגישה מרחוק. לשימוש ברשת מקומית, SMB הוא בדרך כלל האפשרות המהירה ביותר. WebDAV עובד היטב לגישה מקומית ומרחוק. Evermusic ו-Flacbox תומכים בשלושת הפרוטוקולים.
{{% /ls-details %}}
