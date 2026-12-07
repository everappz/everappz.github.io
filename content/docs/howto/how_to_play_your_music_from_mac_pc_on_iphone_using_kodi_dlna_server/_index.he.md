---
title: "כיצד להשמיע מוזיקה מ-Mac / PC / Linux / NAS באייפון באמצעות שרת Kodi DLNA"
date: 2025-07-25
description: "הזרמת מוזיקה מהמחשב או NAS לאייפון שלכם דרך Wi-Fi באמצעות Kodi DLNA ואפליקציית Evermusic."
keywords: ["שרת kodi dlna", "הזרמת מוזיקה לאייפון", "השמעת מוזיקה מ-nas", "evermusic dlna", "מוזיקה ממק לאייפון", "מוזיקה מ-windows לאייפון", "kodi dlna iphone", "הזרמת אודיו dlna"]
tags: ["dlna", "kodi", "evermusic", "iphone", "הזרמת מוזיקה", "mac", "nas", "linux", "רשת מקומית"]
readingTime: 5
---

{{< ls-author-byline >}}


**תקציר:** התקינו Kodi על Mac, PC, Linux או NAS, הפעילו את שרת DLNA/UPnP שלו, והזרימו את כל ספריית המוזיקה שלכם לאייפון או אייפד באמצעות אפליקציית Evermusic או Flacbox החינמית דרך Wi-Fi. ללא מנויים.

## מבוא

אם יש לכם **Mac, PC עם Windows, מכונת Linux או התקינו NAS**, תוכלו בקלות להפוך אותו ל**שרת מוזיקה אישי** בבית באמצעות [Kodi](https://kodi.tv/), פלטפורמת מדיה חינמית וקוד פתוח. עם שרת **DLNA/UPnP** המובנה של Kodi, תוכלו להזרים את כל ספריית המוזיקה שלכם לכל לקוח תואם DLNA — כולל האייפון או האייפד שלכם.

במדריך זה, נראה לכם צעד אחר צעד כיצד:

- להתקין Kodi על Mac או PC  
- להגדיר תיקיות מוזיקה לשיתוף  
- להפעיל את שרת המוזיקה DLNA  
- לגשת למוזיקה באמצעות אפליקציית **Evermusic** או **Flacbox** ל-iOS

הגדרה זו היא 100% חינמית — ללא מנויים, רק המוזיקה שלכם מוזרמת דרך רשת Wi-Fi. בין אם אתם מנסים לארגן את אוסף MP3 הגדול שלכם, להאזין ל-FLAC דרך Wi-Fi, או פשוט ליהנות מהמוזיקה המקומית שלכם ללא סנכרון דרך iTunes, הגדרה זו מושלמת עבורכם.

## הורדה והתקנה של Kodi על Mac / PC / Linux / NAS

ראשית, בקרו באתר הרשמי של Kodi:

🔗 https://kodi.tv/

{{< cards cols="1">}}
{{< ls-card subtitle="דף הבית של Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/1_kodi_main_page.webp" >}}
{{< /cards >}}

לחצו על **הורדות** וגללו למטה כדי למצוא את הגרסה למחשב שלכם.
בחרו את מערכת ההפעלה שלכם. בדוגמה זו, נשתמש ב-**macOS**.

{{< cards cols="1">}}
{{< ls-card subtitle="דף ההורדות של Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/2_kodi_downloads_page.webp" >}}
{{< /cards >}}

לחצו על **Intel (x86/64)** אם יש לכם Mac עם Intel או **Apple Silicon** עבור M1, M2, M3 Mac כדי להתחיל בהורדה.

{{< cards cols="1">}}
{{< ls-card subtitle="בחרו מתקין macOS" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/3_kodi_macos_downloads.webp" >}}
{{< /cards >}}

אנא המתינו רגע בזמן שהמתקין יורד.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi הורידו" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/4_kodi_downloaded.webp" >}}
{{< /cards >}}

לאחר ההורדה, אתרו את קובץ `.dmg` בתיקיית **ההורדות** שלכם.

{{< cards cols="1">}}
{{< ls-card subtitle="התקנת Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/5_kodi_installer_in_downloads_folder.webp" >}}
{{< /cards >}}

לחצו לחיצה כפולה על הקובץ שהורד כדי להפעיל את המתקין.
גררו את Kodi לתיקיית **היישומים** שלכם להתקנה.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="התקינו Kodi על ידי גרירתו ליישומים" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/6_install_kodi_mac.webp" >}}
{{< /cards >}}

הפעילו את Kodi. ייתכן שתצטרכו לאפשר אותו ב**העדפות מערכת ← אבטחה ופרטיות ← פתח בכל זאת**.

{{< cards cols="1">}}
{{< ls-card subtitle="מסך הבית של Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/7_kodi_main_screen.webp" >}}
{{< /cards >}}

## הוספת מוזיקה לספריית Kodi

לחצו על **סמל גלגל השיניים** (הגדרות) ממסך הבית.

{{< cards cols="1">}}
{{< ls-card subtitle="הגדרות Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/8_kodi_settings.webp" >}}
{{< /cards >}}

נווטו אל **הגדרות מדיה ← ספרייה**. הפעילו **עדכנו ספרייה בהפעלה** עבור ספריית הווידאו והמוזיקה לאינדוקס אוטומטי.

{{< cards cols="1">}}
{{< ls-card subtitle="הגדרות ספרייה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/9_kodi_library_settings.webp" >}}
{{< /cards >}}

לאחר מכן עברו לקטע **מוזיקה** ולחצו על **הוסף מוזיקה**.

{{< cards cols="1">}}
{{< ls-card subtitle="הוסיפו תיקיית מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/12_kodi_add_music_folder.webp" >}}
{{< /cards >}}

עיינו ובחרו את התיקייה בה מאוחסנת המוזיקה שלכם.

{{< cards cols="1">}}
{{< ls-card subtitle="בחרו מקור מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/13_kodi_add_music_source.webp" >}}
{{< /cards >}}

הוסיפו מקור מוזיקה ל-Kodi.

{{< cards cols="1">}}
{{< ls-card subtitle="הוסיפו מקור מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/14_kodi_music_source_added.webp" >}}
{{< /cards >}}

אשרו ותנו ל-Kodi לסרוק את ספריית המוזיקה שלכם.

{{< cards cols="1">}}
{{< ls-card subtitle="אשרו מקורות מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/15_kodi_add_media_to_library_confirmation.webp" >}}
{{< /cards >}}

המתינו רגע בזמן שהספרייה שלכם נסרקת ונבנית במלואה.

{{< cards cols="1">}}
{{< ls-card subtitle="סריקת ספריית מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/16_kodi_scanning_library.webp" >}}
{{< /cards >}}

## הפעלת שרת DLNA של Kodi

עברו אל **הגדרות ← שירותים ← UPnP/DLNA**.

הפעילו את האפשרות: **שתפו את הספריות שלי**.

Kodi פועל כעת כשרת DLNA ברשת Wi-Fi המקומית שלכם.

{{< cards cols="1">}}
{{< ls-card subtitle="הפעלת DLNA ב-Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/21_kodi_enable_dlna_server.webp" >}}
{{< /cards >}}

## פתיחת ספריית Kodi

לחצו לחיצה ימנית כדי לסגור את חלון ההגדרות ולפתוח את ספריית Kodi הראשית.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="לחיצה ימנית לגישה לספריית Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/17_right_mouse_click_move_to_settings_and_main_library_showing_music.webp" >}}
{{< /cards >}}

## הורדת אפליקציית הזרמת מוזיקה ל-iOS

קבלו אפליקציית לקוח DLNA חינמית ל-iOS שמאפשרת לכם להזרים מוזיקה ממגוון רחב של שירותי אחסון ענן ושרתי DLNA.

- השתמשו ב-**Evermusic** אם האוסף שלכם הוא בעיקר MP3 ופורמטי אודיו סטנדרטיים אחרים.
- בחרו ב-**Flacbox** אם יש לכם ספריית מוזיקה ברזולוציה גבוהה בפורמטים כמו FLAC, ALAC או DSD.

שתי האפליקציות זמינות ל-**iOS** ו-**macOS**, וחינמיות לשימוש.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

## הוספת מקור DLNA

לאחר הורדת אפליקציית iOS, פתחו את קטע **כל החיבורים**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="סרגל צד ראשי של אפליקציית Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/18_evermusic_app_main_sidebar.webp" >}}
{{< /cards >}}

גללו למטה והקישו על **רשת מקומית - מכשירים זמינים** כדי לגלות שרתי DLNA.
בקטע זה תראו את כל המכשירים הזמינים ברשת המקומית שלכם. **שרת Kodi DLNA** שלכם אמור להופיע כאן. הקישו על שרת Kodi כדי להתחבר.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="מכשירי DLNA זמינים ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/19_evermusic_app_available_devices.webp" >}}
{{< /cards >}}

Evermusic יציג את תיקיות הספרייה המשותפות דרך Kodi.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="ספריית מוזיקה של Kodi ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/22_evermusic_app_kodi_dlna_music_library.webp" >}}
{{< /cards >}}

נווטו לתיקיית **שירים** כדי לראות את כל קבצי האודיו הזמינים בשרת DLNA שלכם.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="שירים מתיקייה מרוחקת" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/23_evermusic_app_songs_on_remote_folder.webp" >}}
{{< /cards >}}

הקישו על כל קובץ אודיו כדי להתחיל בהזרמה מיידית.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="קובץ MP3 מתנגן ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/24_evermusic_app_playing_mp3.webp" >}}
{{< /cards >}}

חזרו לקטע **חיבורים**. שרת DLNA שנוסף יופיע כאן כעת. הקישו על הסמל שלו כדי להתחבר מחדש בכל עת. תוכלו גם לחבר שירותי ענן אחרים ממסך זה באמצעות אותם שלבים.

תוכלו גם להפעיל **מעקב Last.fm** כאן. סטטיסטיקות השמעה יישמרו בחשבון Last.fm שלכם, ויספקו המלצות מוזיקה מותאמות אישית מאוחר יותר.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="חיבורים ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/25_evermusic_app_connections_with_dlna.webp" >}}
{{< /cards >}}

## בניית ספריית מוזיקה

**Evermusic** ו-**Flacbox** מאפשרים לכם להוסיף מוזיקה לספרייה שלכם ולארגן אותה לפי **תגיות מטא-נתונים** כמו אמנים, אלבומים, ז'אנרים ומלחינים.

כדי להתחיל, פתחו את קטע **ספרייה**. הקישו על כפתור **עוד פעולות** בפינה הימנית העליונה ובחרו **להוסיף קבצים**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="ספריית מוזיקה של Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/26_evermusic_library_music.webp" >}}
{{< /cards >}}

בחרו את מקור המוזיקה — במקרה זה, בחרו **חיבורים**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="הוסיפו מוזיקה חדשה ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/27_evermusic_add_music.webp" >}}
{{< /cards >}}

מצאו את **שרת Kodi DLNA** בחיבורים והקישו כדי לראות תיקיות וקבצים.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="בחרו שרת DLNA לייבוא מוזיקה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/28_evermusic_select_dlna_server.webp" >}}
{{< /cards >}}

בחרו את התיקיות או הקבצים שברצונכם להוסיף והקישו על **סיום**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="בחרו תיקיית מוזיקה להוספה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/29_evermusic_select_music_folder.webp" >}}
{{< /cards >}}

האפליקציה תסרוק את הקבצים שבחרתם ותארגן אותם באמצעות מטא-נתונים לקטגוריות כמו אמנים, אלבומים, ז'אנרים ומלחינים.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="ספריית מוזיקה עם קטגוריות" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/30_evermusic_library_with_categories.webp" >}}
{{< /cards >}}

## יצירת רשימות השמעה

תוכלו גם ליצור רשימות השמעה משלכם.

ראשית, פתחו את לשונית **רשימות השמעה**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="לשונית רשימות השמעה ב-Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/31_evermusic_playlists_tab.webp" >}}
{{< /cards >}}

הקישו על כפתור **הפלוס (+)** ובחרו **רשימת השמעה חדשה**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="צרו רשימת השמעה חדשה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/32_evermusic_create_playlist.webp" >}}
{{< /cards >}}

הזינו שם לרשימת ההשמעה שלכם והקישו על **לשמור**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="הזינו שם רשימת השמעה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/33_evermusic_enter_playlist_name.webp" >}}
{{< /cards >}}

לאחר מכן, בחרו מקור להוספת שירים — כאן, בוחרים את **הספרייה**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="הוסיפו שירים לרשימת השמעה חדשה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/34_evermusic_add_songs_to_playlist.webp" >}}
{{< /cards >}}

בחרו את השירים שאתם רוצים והקישו על **סיום** כדי להוסיף אותם.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="הוסיפו מוזיקה מהספרייה לרשימת השמעה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/35_evermusic_add_songs_from_library_to_playlist.webp" >}}
{{< /cards >}}

השירים שבחרתם יופיעו כעת ברשימת ההשמעה שנוצרה.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="רשימת השמעה שנוצרה מוצגת ברשימה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/36_evermusic_created_playlist.webp" >}}
{{< /cards >}}

כברירת מחדל, השירים זמינים להזרמה. כדי להאזין במצב לא מקוון, הפעילו **מצב לא מקוון** — האפליקציה תוריד את כל שירי רשימת ההשמעה.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="מצב לא מקוון מופעל עבור רשימת השמעה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/37_evermusic_offline_mode_enabled_playlist.webp" >}}
{{< /cards >}}

הקישו על כפתור **עוד פעולות** כדי לחקור אפשרויות נוספות. תוכלו:

- לארכב את רשימת ההשמעה  
- לשנות את עטיפת האלבום  
- לסדר מחדש שירים  
- ועוד תכונות שימושיות

{{< cards cols="1">}}
{{< ls-card title="" subtitle="עוד פעולות זמינות לרשימת השמעה" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/38_evermusic_more_actions_for_playlist.webp" >}}
{{< /cards >}}


## סיכום

עם **Evermusic** ו-**Flacbox**, הפיכת האייפון, אייפד או Mac שלכם לנגן מוזיקה DLNA חזק היא קלה. בין אם אתם מאחסנים את המוזיקה שלכם בענן, ב-NAS או בשרת מדיה ביתי כמו **Kodi**, אפליקציות אלה מאפשרות לכם להזרים, לארגן וליהנות מהאוסף שלכם ללא הגבלות.

- הזרימו MP3 או FLAC ברזולוציה גבוהה ישירות מ**שרת Kodi DLNA** שלכם  
- בנו ספריית מוזיקה אישית מקובצת לפי מטא-נתונים (אלבומים, ז'אנרים, מלחינים)  
- צרו ונהלו **רשימות השמעה מותאמות אישית**  
- הפעילו **מצב לא מקוון** להאזנה בדרכים  
- התחברו ל**שירותי ענן מרובים** ו**מכשירי רשת מקומית**  
- עקבו אחר הרגלי ההאזנה שלכם עם **שילוב Last.fm**

בין אם אתם חובבי אודיו או מאזין מזדמן, Evermusic ו-Flacbox מציעים את כל מה שצריך להזרמת מוזיקה וארגון חלקים.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

התחילו לבנות את חוויית המוזיקה האישית שלכם היום.

## שאלות נפוצות

{{% ls-details title="האם Kodi חינמי לשימוש כשרת DLNA?" closed="true" %}}
כן. Kodi הוא חינמי לחלוטין וקוד פתוח. הוא פועל על macOS, Windows, Linux והרבה מכשירי NAS.
{{% /ls-details %}}

{{% ls-details title="האם Evermusic ו-Flacbox תומכים בהזרמת FLAC דרך DLNA?" closed="true" %}}
כן. Flacbox מותאם לפורמטים ברזולוציה גבוהה כמו FLAC, ALAC ו-DSD. Evermusic גם תומך בהשמעת FLAC לצד MP3 ופורמטים סטנדרטיים אחרים.
{{% /ls-details %}}

{{% ls-details title="האם אני יכול להאזין במצב לא מקוון לאחר הזרמה מ-Kodi?" closed="true" %}}
כן. הפעילו מצב לא מקוון על כל רשימת השמעה, והאפליקציה תוריד את כל השירים למכשיר שלכם להאזנה ללא חיבור רשת.
{{% /ls-details %}}

{{% ls-details title="האם אני צריך מנוי פרימיום כדי להשתמש ב-DLNA?" closed="true" %}}
הגרסה החינמית תומכת בעד 3 חיבורי ענן או רשת. פרימיום מסיר מגבלה זו ומאפשר לכם לחבר שירותים ושרתי DLNA ללא הגבלה.
{{% /ls-details %}}

{{% ls-details title="האם האייפון שלי צריך להיות באותה רשת Wi-Fi כמו Kodi?" closed="true" %}}
כן. הזרמת DLNA פועלת דרך הרשת המקומית שלכם. גם שרת Kodi וגם מכשיר iOS שלכם חייבים להיות מחוברים לאותה רשת Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="האם אני יכול להשתמש בהגדרה זו עם NAS במקום Mac או PC?" closed="true" %}}
כן. מכשירי NAS רבים (Synology, QNAP וכו') תומכים ב-Kodi או שיש להם שרת DLNA מובנה משלהם. Evermusic ו-Flacbox יכולים להתחבר לכל שרת DLNA/UPnP סטנדרטי.
{{% /ls-details %}}
