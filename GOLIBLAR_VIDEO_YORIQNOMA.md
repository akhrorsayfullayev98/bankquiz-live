# Gʻoliblar videosi yoʻriqnomasi (stadion koʻrinishi)

Gʻoliblar eʼlon qilinganda 1–3-oʻrin egalari stadion fonida yugurib keladi, oʻz ustuniga sakrab chiqadi va quvonadi.
Personajlar **AI'da yaratilgan video** orqali harakatlanadi, shuning uchun ular rasmdagidek tabiiy koʻrinadi.

Avatar tanlash ekranida esa faqat yuz koʻrinadi va u qimirlamaydi.

## Qanday ishlaydi

Gʻoliblar har safar har xil avatarlar boʻladi: 40 tadan istalgan 3 tasi. Shuning uchun bitta umumiy video emas, **har bir avatar uchun alohida, yashil fonli qisqa video** kerak.
Sayt yashil fonni oʻzi olib tashlaydi, personajni stadion fonining ustiga qoʻyadi, yugurtirib keladi va ustunga chiqaradi.

Har bir avatar uchun 2 ta video kerak:

| Fayl | Nima boʻladi | Majburiymi |
|---|---|---|
| `avatarNN-win.mp4` | Kameraga qarab turadi, sakraydi, qoʻllarini koʻtarib quvonadi, qoʻl silkitadi | **Ha** |
| `avatarNN-run.mp4` | **Oʻng tomonga** qarab yuguradi. Kamera unga ergashadi, personaj kadr markazida qoladi | Yoʻq; boʻlmasa, sayt win videoni sakratib olib keladi |

Bitta fon rasmi ham kerak:

| Fayl | Nima |
|---|---|
| `stadium.jpg` | Boʻsh stadion: tribunada tomoshabinlar, yashil maydon, BankQuiz ekrani. Personajlar va ustunlar **boʻlmaydi**, ustunlarni sayt oʻzi chizadi |

Biror avatarning videosi boʻlmasa, sayt uning 3D modelini (`avatars3d/avatarNN.glb`) koʻrsatadi. Model ham boʻlmasa, portret rasmi chiqadi. Shu sabab videolarni bittalab qoʻshib borish mumkin.

## 1-qadam. Butun boʻyli rasm

1. Kerakli portretni oching (pastdagi jadvaldagi `public/avatars/student-XX.webp`).
2. ChatGPT yoki Gemini'ga yuklang va shu matnni yozing:

> Make a full-body image of this same character: the same face, hair, headwear and outfit style, with matching trousers/skirt and shoes. Standing straight, facing the camera, full body visible from head to feet with some empty space around. Solid pure green background (#00FF00), even lighting, no shadows on the background, no props. Do not use any green colour on the character.

3. Yuz va kiyim portretga oʻxshashini tekshiring. Oʻxshamasa, qayta yarating.

## 2-qadam. Videolar (image-to-video)

Rasmni video yaratuvchi AI'ga yuklang, masalan **Kling**, **Google Veo**, **Runway**, **Hailuo** yoki **Pika**.
Sozlamalar: tik format (9:16), 4–6 soniya, ovozsiz.

**win video uchun prompt:**

> The character stands on the spot facing the camera, jumps for joy, raises both arms in victory, smiles and waves. Static camera, the whole body including the feet stays in frame the entire time. Solid pure green background (#00FF00) that never changes, no shadows, no other objects.

**run video uchun prompt:**

> The character runs to the right, side view, energetic running motion. The camera tracks the character so it stays in the centre of the frame, the whole body including the feet always visible. Solid pure green background (#00FF00) that never changes, no shadows, no ground, no other objects.

Videoni tekshiring:
- fon butun video davomida bir xil yashil boʻlsin;
- oyoqlar kadrdan chiqib ketmasin;
- yuz oʻzgarib ketmasin.

Yaxshi chiqmasa, qayta yarating.

## 3-qadam. Stadion foni (bir marta)

> A wide photo of a modern football stadium during a celebration: crowds on the stands, confetti, a large screen with the text "BankQuiz" and a bank building logo, blue BankQuiz flags at the sides, green grass field in the front. No people on the field, no podium. Bright sunny day, 16:9.

Faylni `stadium.jpg` deb saqlang.

## 4-qadam. Saytga qoʻshish

1. Videolarni MP4 (H.264) formatida saqlang. Har biri **5 MB dan kichik** boʻlsin; 720p yetarli.
2. Pastdagi jadval boʻyicha nomlang, masalan `avatar07-win.mp4` va `avatar07-run.mp4`.
3. GitHub'da repozitoriyni oching: `main` → **avatarsvideo** papkasi → **Add file → Upload files**. Fayllarni tashlang va **Commit changes** ni bosing.
4. Render 2–3 daqiqada saytni yangilaydi. Keyin shu manzilda tekshiring:
   `https://bankquiz-live.onrender.com/?podium=avatar07,avatar01,avatar02`
   Birinchi id 1-oʻrinni, ikkinchisi 2-oʻrinni, uchinchisi 3-oʻrinni bildiradi.

## Avatarlar roʻyxati

| № | Ism | Portret | win video | run video |
|---|---|---|---|---|
| 01 | Aziz | `public/avatars/student-01.webp` | `avatar01-win.mp4` | `avatar01-run.mp4` |
| 02 | Madina | `public/avatars/student-02.webp` | `avatar02-win.mp4` | `avatar02-run.mp4` |
| 03 | Omar | `public/avatars/student-03.webp` | `avatar03-win.mp4` | `avatar03-run.mp4` |
| 04 | Yuki | `public/avatars/student-04.webp` | `avatar04-win.mp4` | `avatar04-run.mp4` |
| 05 | Timur | `public/avatars/student-05.webp` | `avatar05-win.mp4` | `avatar05-run.mp4` |
| 06 | Laylo | `public/avatars/student-06.webp` | `avatar06-win.mp4` | `avatar06-run.mp4` |
| 07 | Leo | `public/avatars/student-07.webp` | `avatar07-win.mp4` | `avatar07-run.mp4` |
| 08 | Emma | `public/avatars/student-08.webp` | `avatar08-win.mp4` | `avatar08-run.mp4` |
| 09 | Haruto | `public/avatars/student-09.webp` | `avatar09-win.mp4` | `avatar09-run.mp4` |
| 10 | Mei | `public/avatars/student-10.webp` | `avatar10-win.mp4` | `avatar10-run.mp4` |
| 11 | Kofi | `public/avatars/student-11.webp` | `avatar11-win.mp4` | `avatar11-run.mp4` |
| 12 | Amara | `public/avatars/student-12.webp` | `avatar12-win.mp4` | `avatar12-run.mp4` |
| 13 | Daniyar | `public/avatars/student-13.webp` | `avatar13-win.mp4` | `avatar13-run.mp4` |
| 14 | Anaya | `public/avatars/student-14.webp` | `avatar14-win.mp4` | `avatar14-run.mp4` |
| 15 | Bekzod | `public/avatars/student-15.webp` | `avatar15-win.mp4` | `avatar15-run.mp4` |
| 16 | Zara | `public/avatars/student-16.webp` | `avatar16-win.mp4` | `avatar16-run.mp4` |
| 17 | Mateo | `public/avatars/student-17.webp` | `avatar17-win.mp4` | `avatar17-run.mp4` |
| 18 | Camila | `public/avatars/student-18.webp` | `avatar18-win.mp4` | `avatar18-run.mp4` |
| 19 | Kenji | `public/avatars/student-19.webp` | `avatar19-win.mp4` | `avatar19-run.mp4` |
| 20 | Sakura | `public/avatars/student-20.webp` | `avatar20-win.mp4` | `avatar20-run.mp4` |
| 21 | Yusuf | `public/avatars/student-21.webp` | `avatar21-win.mp4` | `avatar21-run.mp4` |
| 22 | Aisha | `public/avatars/student-22.webp` | `avatar22-win.mp4` | `avatar22-run.mp4` |
| 23 | Alex | `public/avatars/student-23.webp` | `avatar23-win.mp4` | `avatar23-run.mp4` |
| 24 | Mila | `public/avatars/student-24.webp` | `avatar24-win.mp4` | `avatar24-run.mp4` |
| 25 | Jamal | `public/avatars/student-25.webp` | `avatar25-win.mp4` | `avatar25-run.mp4` |
| 26 | Zuri | `public/avatars/student-26.webp` | `avatar26-win.mp4` | `avatar26-run.mp4` |
| 27 | Ethan | `public/avatars/student-27.webp` | `avatar27-win.mp4` | `avatar27-run.mp4` |
| 28 | Chloe | `public/avatars/student-28.webp` | `avatar28-win.mp4` | `avatar28-run.mp4` |
| 29 | Amir | `public/avatars/student-29.webp` | `avatar29-win.mp4` | `avatar29-run.mp4` |
| 30 | Nila | `public/avatars/student-30.webp` | `avatar30-win.mp4` | `avatar30-run.mp4` |
| 31 | Pavel | `public/avatars/student-31.webp` | `avatar31-win.mp4` | `avatar31-run.mp4` |
| 32 | Freya | `public/avatars/student-32.webp` | `avatar32-win.mp4` | `avatar32-run.mp4` |
| 33 | Bruno | `public/avatars/student-33.webp` | `avatar33-win.mp4` | `avatar33-run.mp4` |
| 34 | Valentina | `public/avatars/student-34.webp` | `avatar34-win.mp4` | `avatar34-run.mp4` |
| 35 | Daniel | `public/avatars/student-35.webp` | `avatar35-win.mp4` | `avatar35-run.mp4` |
| 36 | Aylin | `public/avatars/student-36.webp` | `avatar36-win.mp4` | `avatar36-run.mp4` |
| 37 | Lucas | `public/avatars/student-37.webp` | `avatar37-win.mp4` | `avatar37-run.mp4` |
| 38 | Sofia | `public/avatars/student-38.webp` | `avatar38-win.mp4` | `avatar38-run.mp4` |
| 39 | Musa | `public/avatars/student-39.webp` | `avatar39-win.mp4` | `avatar39-run.mp4` |
| 40 | Ines | `public/avatars/student-40.webp` | `avatar40-win.mp4` | `avatar40-run.mp4` |

## Eslatma

- Video xizmatlarining foydalanish shartlarini tekshiring. Pullik tariflar odatda tijoriy foydalanishga ruxsat beradi.
- Personaj kiyimida yashil rang boʻlsa, oʻsha joylar shaffof boʻlib qolishi mumkin. Shuning uchun promptda "no green on the character" deb yoziladi.
