# 3D modellar yoʻriqnomasi (gʻoliblar sahnasi uchun)

Gʻoliblar eʼlon qilinganda 1–3-oʻrin egalari butun tanasi bilan yugurib keladi va oʻz ustunining ustiga sakrab chiqadi.
Buning uchun har bir avatarning **rig qilingan (skeletli) va animatsiyali GLB** fayli kerak.

Avatar tanlash ekranida esa faqat yuz koʻrinadi va u qimirlamaydi; 3D model u yerda ishlatilmaydi.

Biror avatarning GLB fayli hali yuklanmagan boʻlsa, podiumda uning portret rasmi koʻrinadi, shuning uchun modellarni bittalab qoʻshib borish mumkin.

## 1-qadam. Toʻliq boʻyli rasm

Image-to-3D xizmatlari eng yaxshi natijani butun tanasi koʻrinadigan, oldidan turgan rasmdan beradi.
Shuning uchun avval portretdan shunday rasm hosil qilinadi:

1. Kerakli portretni oching (pastdagi jadvaldagi `public/avatars/student-XX.webp`).
2. Uni rasm yaratuvchi AI'ga yuklang (masalan ChatGPT, Gemini yoki Midjourney).
3. Shu promptni yozing:

> Make a full-body image of this same character: the same face, hair, headwear and outfit style, with matching trousers/skirt and shoes.
> Standing straight, facing the camera, arms slightly away from the body (A-pose), feet slightly apart.
> Plain light grey background, even lighting, no shadows, no props, whole body visible from head to feet.

4. Yuz va kiyim portretga oʻxshashini tekshiring. Qoniqarli boʻlmasa, qayta yarating.

## 2-qadam. 3D model va skelet

**Meshy** (meshy.ai) yoki **Tripo** (tripo3d.ai) xizmatida:

1. **Image to 3D** boʻlimiga 1-qadamdagi rasmni yuklang va modelni yarating.
2. **Rig / Animate** (avtomatik skelet) bosqichida xarakter turini "Humanoid" deb tanlang.
3. Kamida shu animatsiyalarni qoʻshing:

| Kerakli harakat | Klip nomida boʻlishi kerak boʻlgan soʻz | Boʻlmasa |
|---|---|---|
| Yugurish | `run`, `sprint`, `jog` | `walk` |
| Ustunga chiqish | `climb`, `jump`, `hop`, `leap` | dasturiy sakrash yoyi |
| 1-oʻrin xursandchiligi | `victory`, `cheer`, `celebrate`, `win`, `dance`, `happy` | `wave` |
| 2–3-oʻrin | `wave`, `clap`, `thumb`, `yes` | xursandchilik klipi |
| Turish | `idle`, `stand`, `breath` | — |

Sayt kliplarni nomi boʻyicha avtomatik topadi.
Nomida `tpose`, `death`, `fall`, `punch`, `sit` soʻzlari bor kliplar eʼtiborga olinmaydi.

## 3-qadam. Eksport

1. **GLB** formatini tanlang, barcha animatsiyalar bitta fayl ichida boʻlsin.
2. Hajmi **10 MB dan kichik** boʻlsin, chunki kichik fayl tezroq yuklanadi. GitHub'ga brauzer orqali bitta faylni koʻpi bilan 25 MB yuklash mumkin.
   - Xizmatda "polycount / texture size" sozlamasi boʻlsa, 20–30 ming poligon va 1024 px tekstura yetarli.
3. Faylni pastdagi jadval boʻyicha nomlang, masalan `avatar07.glb`.

## 4-qadam. Saytga qoʻshish

1. GitHub'da repozitoriyni oching. Mavjud `main` filiali → `avatars3d` papkasi → **Add file → Upload files**.
2. GLB fayllarni tashlang va **Commit changes** tugmasini bosing.
3. Render saytni avtomatik qayta yigʻadi; bu bir necha daqiqa davom etadi.
4. Tekshirish uchun shu manzilni oching:
   `https://bankquiz-live.onrender.com/?podium=avatar07,avatar01,avatar02`
   Bu yerda birinchi id 1-oʻrinni, ikkinchisi 2-oʻrinni, uchinchisi 3-oʻrinni bildiradi.
   Sahifada oʻyin oʻynamasdan gʻoliblar sahnasi ochiladi.

Model teskari qarab turgan boʻlsa, sayt odatda buni skelet orqali aniqlab, oʻzi toʻgʻrilaydi.
Model juda kichik yoki katta boʻlsa ham sayt balandlikni avtomatik moslaydi.

## Avatarlar roʻyxati

| № | Ism | Portret | Yuklanadigan fayl |
|---|---|---|---|
| 01 | Aziz | `public/avatars/student-01.webp` | `avatars3d/avatar01.glb` |
| 02 | Madina | `public/avatars/student-02.webp` | `avatars3d/avatar02.glb` |
| 03 | Omar | `public/avatars/student-03.webp` | `avatars3d/avatar03.glb` |
| 04 | Yuki | `public/avatars/student-04.webp` | `avatars3d/avatar04.glb` |
| 05 | Timur | `public/avatars/student-05.webp` | `avatars3d/avatar05.glb` |
| 06 | Laylo | `public/avatars/student-06.webp` | `avatars3d/avatar06.glb` |
| 07 | Leo | `public/avatars/student-07.webp` | `avatars3d/avatar07.glb` |
| 08 | Emma | `public/avatars/student-08.webp` | `avatars3d/avatar08.glb` |
| 09 | Haruto | `public/avatars/student-09.webp` | `avatars3d/avatar09.glb` |
| 10 | Mei | `public/avatars/student-10.webp` | `avatars3d/avatar10.glb` |
| 11 | Kofi | `public/avatars/student-11.webp` | `avatars3d/avatar11.glb` |
| 12 | Amara | `public/avatars/student-12.webp` | `avatars3d/avatar12.glb` |
| 13 | Daniyar | `public/avatars/student-13.webp` | `avatars3d/avatar13.glb` |
| 14 | Anaya | `public/avatars/student-14.webp` | `avatars3d/avatar14.glb` |
| 15 | Bekzod | `public/avatars/student-15.webp` | `avatars3d/avatar15.glb` |
| 16 | Zara | `public/avatars/student-16.webp` | `avatars3d/avatar16.glb` |
| 17 | Mateo | `public/avatars/student-17.webp` | `avatars3d/avatar17.glb` |
| 18 | Camila | `public/avatars/student-18.webp` | `avatars3d/avatar18.glb` |
| 19 | Kenji | `public/avatars/student-19.webp` | `avatars3d/avatar19.glb` |
| 20 | Sakura | `public/avatars/student-20.webp` | `avatars3d/avatar20.glb` |
| 21 | Yusuf | `public/avatars/student-21.webp` | `avatars3d/avatar21.glb` |
| 22 | Aisha | `public/avatars/student-22.webp` | `avatars3d/avatar22.glb` |
| 23 | Alex | `public/avatars/student-23.webp` | `avatars3d/avatar23.glb` |
| 24 | Mila | `public/avatars/student-24.webp` | `avatars3d/avatar24.glb` |
| 25 | Jamal | `public/avatars/student-25.webp` | `avatars3d/avatar25.glb` |
| 26 | Zuri | `public/avatars/student-26.webp` | `avatars3d/avatar26.glb` |
| 27 | Ethan | `public/avatars/student-27.webp` | `avatars3d/avatar27.glb` |
| 28 | Chloe | `public/avatars/student-28.webp` | `avatars3d/avatar28.glb` |
| 29 | Amir | `public/avatars/student-29.webp` | `avatars3d/avatar29.glb` |
| 30 | Nila | `public/avatars/student-30.webp` | `avatars3d/avatar30.glb` |
| 31 | Pavel | `public/avatars/student-31.webp` | `avatars3d/avatar31.glb` |
| 32 | Freya | `public/avatars/student-32.webp` | `avatars3d/avatar32.glb` |
| 33 | Bruno | `public/avatars/student-33.webp` | `avatars3d/avatar33.glb` |
| 34 | Valentina | `public/avatars/student-34.webp` | `avatars3d/avatar34.glb` |
| 35 | Daniel | `public/avatars/student-35.webp` | `avatars3d/avatar35.glb` |
| 36 | Aylin | `public/avatars/student-36.webp` | `avatars3d/avatar36.glb` |
| 37 | Lucas | `public/avatars/student-37.webp` | `avatars3d/avatar37.glb` |
| 38 | Sofia | `public/avatars/student-38.webp` | `avatars3d/avatar38.glb` |
| 39 | Musa | `public/avatars/student-39.webp` | `avatars3d/avatar39.glb` |
| 40 | Ines | `public/avatars/student-40.webp` | `avatars3d/avatar40.glb` |

## Eslatma

- Yuklangan modellar uchun litsenziya shartlarini tekshiring. Meshy yoki Tripo'ning pullik tarifida yaratilgan modellar odatda tijoriy foydalanishga ruxsat beradi.
- Mixamo animatsiyalarini faqat ular bilan yaratilgan modelning ichida (GLB tarkibida) ishlatish mumkin, alohida tarqatilmaydi.
