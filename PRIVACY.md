# מדיניות פרטיות – מה רואים?

עודכן: 6 בדצמבר 2026

"מה רואים?" מציגה מעל תמונת המצלמה את שמות ההרים, היישובים והאתרים שמולך.
האפליקציה לא דורשת הרשמה, אין בה פרסומות ואין בה כלי מעקב או סטטיסטיקה.

## מצלמה
תמונת המצלמה מוצגת ומעובדת בטלפון בלבד (למשל לזיהוי קו הרכס לכיול). היא לא נשמרת ולא נשלחת לשום מקום.
חריגים: כפתור 📷 צילום שומר את מה שעל המסך בגלריה של הטלפון שלך, רק כשלוחצים עליו; וכפתור "צלם לבדיקה" (מוסתר כברירת מחדל) מצלם תמונה אחת, ורק אם לוחצים "שלח" היא נשלחת למפתח עם המיקום, נתוני החיישנים ומה שכתבת, ונמחקת אחרי 90 יום. מה תעשה בקבצים בידיים שלך. צילום מסך נשלח למפתח רק אם סימנת לצרף אותו להודעה (ראו "הודעה למפתח").

## מיקום
המיקום שלך משמש בטלפון לחישוב מה נמצא מולך. הוא לא נשמר בשרת שלנו (אין לנו שרת) ולא נמסר למפרסמים.
כדי להביא מידע, האפליקציה פונה לשירותים ציבוריים חיצוניים, ואלה רואים את אזור המיקום:
- **אריחי גובה** (Amazon S3, Terrain Tiles) – מספרי אריחי מפה של האזור שסביבך.
- **OpenStreetMap / Overpass** – אזור סביבך, רק אם אתה מחוץ לאזור שהמידע עליו כבר נמצא באפליקציה, או כשאתה מבקש רענון.
- **OSRM** (חישוב זמן נסיעה, באנדרואיד בלבד) – המיקום שלך והיעד, כשאתה פותח כרטיס של מקום.
- **GitHub Pages** – בכל הפעלה, קובץ קטן מאתר הפרויקט שאומר אם אחד השירותים שלמעלה הופסק. לא נשלח בו שום מידע עליך, אבל השרת רואה את כתובת ה-IP, כמו בכל פנייה לאתר.
- **ויקיפדיה / ויקינתונים** – שם המקום שבחרת, כשאתה פותח את הכרטיס שלו, ומספרי פריטים של מקומות כדי להביא את שמם בעברית.
- **חיפוש של OpenStreetMap** (Nominatim) **וּויקינתונים** – הטקסט שהקלדת, כשאתה מחפש אזור להורדה מראש לטיול, או מקום לנעיצה בכל העולם.
לשירותים האלה מדיניות פרטיות משלהם. קישור "Google Maps" פותח את גוגל מפות רק כשאתה לוחץ עליו.

## הקראה
ההקראה בנסיעה משתמשת במנוע הדיבור של הטלפון.

## מה נשמר בטלפון
ההגדרות, הכיול, המקומות הנעוצים ומידע על מקומות ועל גבהים שהורד (כולל אזורים שהורדו מראש לטיול) נשמרים בטלפון בלבד, ונמחקים כשמוחקים את האפליקציה או את הנתונים שלה.

## הודעה למפתח ("כתבו לי")
רק אם שולחים הודעה בטופס "✉️ כתבו לי", נשלחים למפתח: מה שכתבת, פרטי הקשר אם השארת, צילום המסך אם סימנת לצרף אותו (אפשר להבין ממנו איפה צולם), גרסת האפליקציה וסוג הטלפון.
ההודעה עוברת דרך Google (Apps Script) ונשמרת בתיבת המייל ובגיליון של המפתח, ונקראת גם בעזרת Claude (של Anthropic); צילום מסך נשמר גם במאגר פרטי שלו ב-GitHub, ונמחק משם אחרי 90 יום. היא משמשת רק לטיפול בפנייה ולשיפור האפליקציה, ולא נמסרת לאחרים. אפשר לבקש למחוק אותה, באותו טופס.

## דיווח על בעיה בהקלטה ("הראו לנו בעיה")
רק אם מקליטים ולוחצים "שלח", נשלחים למפתח: סרטון של המסך (התמונה מהמצלמה עם השמות, בלי קול, עד דקה), המיקום המדויק שלך בזמן ההקלטה, נתוני החיישנים (מצפן, ג'ירוסקופ), תמונות קטנות מהמצלמה, מה שהאפליקציה הציגה ועשתה בזמן ההקלטה, ההגדרות שלה (בלי המקומות הנעוצים), מה שכתבת ופרטי הקשר אם השארת, גרסת האפליקציה וסוג הטלפון.
הדיווח עובר דרך Google (Apps Script), נשמר בגיליון ובמאגר פרטי ב-GitHub שרק המפתח יכול לראות, ומשם הוא מנותח, גם בעזרת Claude (של Anthropic). הוא משמש רק לתיקון הבעיה ולשיפור האפליקציה, לא נמסר לאחרים, ונמחק אוטומטית מ-GitHub אחרי 90 יום. אפשר לבקש למחוק אותו מוקדם יותר, בטופס "כתבו לי".

## ילדים
מלבד הודעה או דיווח ששולחים מרצון, האפליקציה לא אוספת מידע אישי מאף אחד, כולל ילדים.

## יצירת קשר
שאלות: https://github.com/ZvikaZ/ma-roim/issues

---

# Privacy Policy – Namescape ("Ma Roim", "מה רואים?")

Updated: December 6, 2026

Namescape shows the names of mountains, towns and landmarks over the camera view.
It has no sign-up, no ads, and no analytics or tracking.

**Camera.** The camera image is shown and processed on the phone only (for example to detect
the skyline for calibration). It is not stored or sent anywhere. The exceptions are the 📷 photo
button, which saves what is on the screen to your phone's gallery, only when you tap it; and the
"picture for checking" button (hidden by default), which takes one picture and, only if you tap Send,
sends it to the developer with your location, the sensor data and what you wrote; it is deleted after
90 days. A screenshot
is sent to the developer only if you choose to attach it to a message (see below).

**Location.** Your location is used on the phone to work out what is in front of you. We run no
server and keep no copy of it. To fetch data, the app contacts public third-party services that
therefore see your approximate area: elevation tiles (Amazon S3 Terrain Tiles); OpenStreetMap
Overpass (only outside the area whose data ships with the app, or on manual refresh); OSRM
(Android only: your location and the destination, to show driving time when you open a place);
GitHub Pages (on each launch, a small file from the project's website that says whether one of these
services was switched off; nothing about you is sent, but like any website it sees your IP address); Wikipedia /
Wikidata (the name of a place you open, and item numbers of places to get their Hebrew names);
OpenStreetMap search (Nominatim) and Wikidata (the text you type when looking for an area to
download for a trip, or when searching the whole world for a place to pin). These services have their own privacy policies.
The Google Maps link opens Google Maps only when you tap it.

**Speech.** Spoken narration uses the phone's own text-to-speech engine.

**Stored on the phone.** Settings, calibration, pinned places and downloaded place and elevation
data (including areas downloaded in advance for a trip) stay on the phone and
are deleted when you uninstall the app or clear its data.

**Message to the developer.** Only if you send a message with the "✉️ כתבו לי" (write to me) form,
the developer receives: your text, your contact details if you gave them, a screenshot if you chose
to attach it (it may show where it was taken), the app version and the phone type. The message goes
through Google (Apps Script), is kept in the developer's mailbox and spreadsheet, and is also read with the help of Claude (by Anthropic); a screenshot is also kept in a private GitHub repository of the developer and deleted from there after 90 days. It is used only
to handle your message and improve the app, and is not passed on. You can ask for it to be deleted
with the same form.

**Reporting a problem with a recording ("show us a problem").** Only if you record and tap Send, the
developer receives: a video of the screen (the camera picture with the names, no sound, up to a
minute), your precise location during the recording, the sensor data (compass, gyroscope), small
pictures from the camera, what the app showed and did during the recording, its settings (without
your pinned places), your note and contact details if you gave them, the app version and the phone
type. The report goes through Google (Apps Script), is kept in the developer's spreadsheet and in a
private GitHub repository that only the developer can see, where it is analysed, also with the help
of Claude (by Anthropic). It is used only to fix the problem and improve the app, is not passed on,
and is deleted from GitHub automatically after 90 days. You can ask for it to be deleted sooner with
the "Write to us" form.

**Children.** Apart from a message or report someone chooses to send, the app collects no personal
information from anyone, including children.

**Contact.** https://github.com/ZvikaZ/ma-roim/issues
