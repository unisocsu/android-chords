# Chords App – זיהוי אקורדים מתמלול שיר (Android)

אפליקציית Android (חבילה `kernel.unisocsu.chords_app`, שם תצוגה "Chords App") שמקבלת קובץ אודיו של שיר, מנתחת אותו עם מנוע C++ מקומי ו-whisper.cpp, ומציגה אקורדים ומילים – עם אפשרות ייצוא ל-PDF.

## איך זה עובד

1. בוחרים קובץ אודיו (`ACTION_OPEN_DOCUMENT` / `ACTION_GET_CONTENT`).
2. לוחצים על **ניתוח**:
   - `AudioDecoder` מפענח את האודיו.
   - `ChordEngine` (JNI ל-`chord` ב-C++, ארוז ב-`chord-src.tar.gz`) מזהה אקורדים.
   - `WhisperEngine` (JNI ל-`whisper.cpp`) מתמלל את המילים בעזרת מודל `ggml-tiny-q5_1.bin` שמוטמע ב-assets.
3. `SongAssembler` מרכיב את השיר עם האקורדים והמילים, והתוצאה מוצגת במסך.
4. `PdfExporter` מייצא את התוצאה לקובץ PDF (`ACTION_CREATE_DOCUMENT`).

## מבנה

| נתיב | תיאור |
|---|---|
| `app/src/main/java/kernel/unisocsu/chords_app/MainActivity.java` | מסך הבקרה והזרימה |
| `.../audio/AudioDecoder.java` | פענוח אודיו |
| `.../nativebridge/` | גשרי JNI למנוע האקורדים ול-whisper |
| `app/src/main/cpp/` | קוד C++ – `chord_*`, `whisper_jni.c`, `CMakeLists.txt` |
| `tools/fetch-whisper.sh` | הורדת קוד המקור של whisper.cpp בזמן הבנייה |

## בנייה

ה-workflow `.github/workflows/build-apk.yml` (על `ubuntu-22.04`):

1. מתקין JDK 17 ורכיבי Android SDK: `platforms;android-34`, `build-tools;34.0.0`, `cmake;3.22.1`, `ndk;25.2.9519653`
2. מוריד Gradle 8.2 ומייצר wrapper
3. מריץ `tools/fetch-whisper.sh` ומוריד את המודל `ggml-tiny-q5_1.bin` ל-assets
4. בונה APK ומעלה אותו כ-Artifact

> הפרויקט הוא ניסוי/אב-טיפוס; קיים בריפו גם קובץ טקסט בשם `שלום`.
