# Xodimlarni boshqarish tizimi (`xodimlar-boshqaruv`)

**Loyihalarni boshqarish** fani bo‘yicha 1–5-laboratoriya ishlari doirasida **Yo‘ldoshov Izzatbek (233-guruh)** tomonidan ishlab chiqilgan MVP loyiha.

## Imkoniyatlar
- **Xodimlar, lavozimlar va bo‘limlar:** xodimlarni ro‘yxatga olish, bo‘lim va lavozim biriktirish.
- **Ishga kelish (davomat) nazorati:** ish kunlari va davomat asosida ish haqi (`calculate_attendance_pay`) hisoblash.
- **Ta’tillarni boshqarish:** ta’til so‘rovlarini yaratish, qoldiq kunlar (`can_approve_leave`) bo‘yicha tasdiqlash/rad etish.
- **GitHub Pages / Offline rejim:** `index.html` FastAPI serverisiz ham brauzerda (`localStorage` orqali) to‘liq ishlaydi.

## Ishga tushirish va testlash
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
pytest -v
```
