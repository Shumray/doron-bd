# הוראות הגדרת Dropbox (מוגן בסיסמה)

## אבטחה 🔐

הפרויקט מוגדר כך שרק אתה (Admin) יכול לשנות את ה-Access Token.
- הקובץ `config.js` **לא יעלה ל-GitHub** (מוגדר ב-.gitignore)
- יש כפתור Admin מוסתר בפינה השמאלית התחתונה של האתר
- רק עם סיסמת Admin אפשר לשנות את ההגדרות

## שלב 1: יצירת Access Token ב-Dropbox

1. היכנס ל-Dropbox App Console: https://www.dropbox.com/developers/apps
2. לחץ על **"Create app"**
3. בחר:
   - **Scoped access**
   - **Full Dropbox** (גישה לכל ה-Dropbox)
   - תן שם לאפליקציה, למשל: `doron-birthday`
4. לחץ על **"Create app"**

## שלב 2: הגדרת הרשאות

בעמוד ההגדרות של האפליקציה:
1. לך ל-tab **"Permissions"**
2. סמן את ההרשאות הבאות:
   - ✅ `files.content.write` - לכתיבת קבצים
   - ✅ `files.content.read` - לקריאת קבצים
3. לחץ על **"Submit"**

## שלב 3: יצירת Access Token

1. חזור ל-tab **"Settings"**
2. גלול למטה לסעיף **"OAuth 2"**
3. תחת **"Generated access token"**, לחץ על **"Generate"**
4. העתק את ה-Token שנוצר (הוא מתחיל ב-`sl.`)

## שלב 4: הוספת ה-Token בצורה מאובטחת

### דרך 1: דרך ממשק האתר (מומלץ)
1. פתח את `index.html` בדפדפן
2. לחץ על הכפתור המוסתר בפינה השמאלית התחתונה (⚙️)
3. הזן סיסמת Admin (ברירת מחדל: `admin123` - **שנה אותה מיד!**)
4. הדבק את ה-Access Token שהעתקת
5. הזן סיסמת Admin חדשה (חזקה!)
6. לחץ על "שמור הגדרות"
7. העתק את התוכן שמוצג והדבק אותו בקובץ `config.js`
8. שמור את `config.js` ורענן את הדף

### דרך 2: ידנית
1. פתח את הקובץ `config.js`
2. החלף:
   - `YOUR_DROPBOX_ACCESS_TOKEN_HERE` ב-Token שהעתקת
   - `YOUR_ADMIN_PASSWORD_HERE` בסיסמה חזקה שלך
3. שמור את הקובץ

דוגמה:
```javascript
const CONFIG = {
    DROPBOX_ACCESS_TOKEN: 'sl.B1234abcd...',
    ADMIN_PASSWORD: 'MySecretPassword123!'
};
```

## איך זה עובד?

- כל ברכה חדשה נשמרת אוטומטית לקובץ `/doron-birthday-greetings.json` ב-Dropbox שלך
- כל המכשירים שפותחים את האתר טוענים את הברכות מאותו הקובץ
- האתר מתעדכן אוטומטית כל 10 שניות כדי להציג ברכות חדשות
- יש גיבוי מקומי ב-localStorage במקרה של בעיית חיבור

## שינוי הגדרות Admin

אם תרצה לשנות את ה-Token או הסיסמה בעתיד:
1. פתח את האתר
2. לחץ על הכפתור המוסתר ⚙️ בפינה השמאלית התחתונה
3. הזן את סיסמת ה-Admin הנוכחית
4. שנה את מה שתרצה
5. שמור והעתק את התוכן החדש ל-`config.js`

## בדיקה

לאחר ההגדרה:
1. פתח את `index.html` בדפדפן
2. לחץ על המסך והוסף ברכה
3. בדוק ב-Dropbox שלך - אמור להופיע קובץ בשם `doron-birthday-greetings.json`
4. פתח את האתר ממכשיר אחר - אמורות להופיע כל הברכות!

## אבטחה 🔒

✅ **מוגן:**
- הקובץ `config.js` לא יעלה ל-GitHub (`.gitignore`)
- רק מי שיודע את סיסמת ה-Admin יכול לשנות את ההגדרות
- ה-Token נשאר מוסתר משאר המשתמשים

⚠️ **חשוב:**
- **שנה את סיסמת ה-Admin ברירת המחדל מיד!**
- אל תשתף את סיסמת ה-Admin עם אף אחד
- אל תעלה את הקובץ `config.js` ל-GitHub
- Access Token מאפשר גישה מלאה ל-Dropbox שלך - שמור עליו

## פתרון בעיות

**לא עובד?**
- ודא שהקובץ `config.js` נמצא באותה תיקייה כמו `index.html`
- בדוק שההרשאות ב-Dropbox App נכונות
- פתח את Developer Console בדפדפן (F12) ובדוק אם יש שגיאות
- ודא שה-Token לא פג תוקף
