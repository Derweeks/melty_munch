# Melty Munch System — المرحلة 1

## تجربة
افتح `index.html` وادخل بـ `admin` / `admin123`. طالما `config.js` فاضي بيشتغل تجريبي (البيانات بتضل بهالمتصفح بس).

## تشغيل حقيقي
1. console.firebase.google.com ← مشروع جديد (خليه لحاله، مش `fatima-225ea`).
2. Authentication ← فعّل Email/Password ← Add user: الإيميل `admin@meltymunch.local` وكلمة مرور قوية (بالنظام بتدخل بـ `admin` بس).
3. Firestore Database ← Create (production mode) ← Rules ← الصق `firestore.rules` ← Publish.
4. Firestore ← collection `users` ← document ID = الـ UID تبع حسابك، وفيه:
   - `name` (string)
   - `username` (string) = `admin`
   - `role` (string) = `admin`
   - `active` (boolean) = `true`
5. Project settings ← Web app ← انسخ القيم على `config.js`.
6. ارفع `index.html` و`config.js` على GitHub Pages، وضيف الدومين بـ Authentication ← Settings ← Authorized domains.

حسابات الكاشير والمحاسب بتعملها من جوا النظام (صفحة الحسابات).
إذا حدا نسي كلمة مروره: وقّف حسابه واعمله واحد جديد باسم مستخدم تاني.

## ربط المنيو بالموقع
كل تغيير بصفحة **المنيو** بينبعت لحاله (أو زر "نشر للموقع") لمستند `publicMenu/main` يلي أي حدا بيقدر يقرأه. من الموقع:
```js
const r = await fetch('https://firestore.googleapis.com/v1/projects/PROJECT_ID/databases/(default)/documents/publicMenu/main');
const menu = JSON.parse((await r.json()).fields.json.stringValue);
// menu.items = [{name, category, available, sizes:[{name, price}]}], menu.rate = سعر الصرف
```
طلبات الموقع بعدها بتروح عالواتساب، والكاشير بيدخلها بمصدر "الموقع".

## ملاحظات تشغيل
- **حساب التكلفة والمخزون:** طلبات الكاشير بتنحسب تكلفتها وبتنقص من المخزون لما الأدمن يفتح النظام (لأن الكاشير ما بيشوف المكونات). تقارير المحاسب بتعتمد عليها.
- **الإلغاء:** الأدمن بس، وبيرجّع المواد للمخزون.
- **ما في طلبات بتنمحي.** بتنلغى وبتبقى بالسجل.

## تحضير الدفعات (عجين، صوص، دجاج...)
- علّم الخلطة "بحضّرها بدفعات" من صفحة **الخلطات**، وسجّل كل دفعة بزر **تحضير**: المواد الأولية بتنقص وقت التحضير، والناتج الفعلي (بعد العجن أو الطبخ) بيصير رصيد للمحضّر.
- تكلفة الغرام بتنحسب من التكلفة الفعلية لكل الدفعات (متوسط)، والبيع بينقص من رصيد المحضّر مش من المواد الأولية.
