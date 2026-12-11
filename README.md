# طريقي

## التشغيل من الهاتف (بدون حاسوب)

### 1) بناء التطبيق
1. أنشئ مستودعاً جديداً في GitHub باسم `tareeqi`.
2. Add file ← Upload files وارفع `tareeqi.zip` كما هو (لا تفك الضغط).
3. Add file ← Create new file، واكتب الاسم `.github/workflows/build-apk.yml` ثم الصق محتوى ملف `build-apk.yml` واحفظ.
4. افتح تبويب Actions وانتظر العلامة الخضراء (حوالي 10 دقائق).
5. افتح العملية، ونزّل `Tareeqi-APK` من الأسفل، فك الضغط وثبّت `Tareeqi.apk`.

بعد هذه الخطوات تعمل الخريطة والموقع والبحث والمسار والصوت. إذا ظهرت علامة حمراء، انسخ آخر أسطر الخطأ وأرسلها لي.

### 2) تفعيل الحسابات والبلاغات (Supabase، الخطة المجانية)
1. أنشئ مشروعاً في supabase.com.
2. SQL Editor ← الصق `supabase/schema.sql` ← Run.
3. للتجربة: Authentication ← Sign In / Providers ← Email ← أوقف Confirm email.
4. من إعدادات المشروع (API) انسخ Project URL ومفتاح anon (أو publishable).
5. في GitHub: Settings ← Secrets and variables ← Actions ← **Variables**، وأضف `SUPABASE_URL` و`SUPABASE_ANON_KEY`.
6. Actions ← Run workflow لبناء نسخة جديدة. احذف النسخة القديمة من الهاتف قبل تثبيت الجديدة.

> لا تضع مفتاح `service_role` أو `secret` في التطبيق أو GitHub أو لوحة الإدارة أبداً.

### 3) لوحة الإدارة
1. أنشئ حساباً من التطبيق، ثم شغّل في SQL Editor السطر الأخير من `schema.sql` ببريدك.
2. ارفع ملف `index.html` (لوحة الإدارة، من مجلد `admin`) إلى الصفحة الرئيسية للمستودع، وفعّل GitHub Pages (Settings ← Pages ← main).
3. افتح `https://aliraheem13.github.io/tareeqi/` وأدخل URL والمفتاح وبريدك.

## شرح الملفات
| الملف | وظيفته |
|---|---|
| `lib/main.dart` | نقطة البداية: تهيئة Supabase والإشعارات |
| `lib/app.dart` | العربية RTL والثيم النهاري والليلي |
| `lib/config.dart` | روابط الخدمات والمفاتيح |
| `models/place.dart` | مكان (اسم وإحداثيات) |
| `models/report.dart` | أنواع البلاغات وألوانها وتأثيرها على اختيار المسار |
| `models/route_info.dart` | المسار وخطوات الإرشاد |
| `utils/geo.dart` | حساب موقعك على المسار وتنسيق المسافة والوقت |
| `services/location_service.dart` | GPS والأذونات |
| `services/search_service.dart` | البحث (Nominatim) |
| `services/routing_service.dart` | المسار (OSRM) وترجمة التعليمات للعربية |
| `services/voice_service.dart` | النطق |
| `services/notification_service.dart` | الإشعارات |
| `services/backend_service.dart` | الحسابات والبلاغات والمفضلة والرحلات |
| `state/navigation_controller.dart` | منطق القيادة وإعادة الحساب وتنبيه المخاطر |
| `state/theme_controller.dart` | حفظ الوضع الليلي |
| `screens/` | الخريطة، البحث، الدخول، المحفوظات |
| `widgets/` | لوحة المسار، شريط الإرشاد، نافذة البلاغ |
| `supabase/schema.sql` | الجداول وقواعد الأمان |
| `admin/index.html` | لوحة التحكم |
| `tool/setup_platforms.py` | أذونات Android وiOS |

## حدود هذه النسخة
- **الازدحام:** لا توجد بيانات مرور حية. الوقت المتوقع لا يحسب الزحمة، والبلاغات تؤثر فقط على اختيار المسار البديل.
- **الإشعارات:** محلية، لا تصل إذا كان التطبيق مغلقاً (يحتاج Firebase وخادم).
- **القيادة:** أبقِ التطبيق مفتوحاً، لا يوجد تتبع في الخلفية.
- **الصوت:** يحتاج صوتاً عربياً مثبتاً في إعدادات "تحويل النص إلى كلام" بالهاتف.
- **iOS:** الكود جاهز، لكن البناء والتثبيت يحتاجان Mac (أو خدمة بناء سحابية) وحساب مطور Apple المدفوع.
- **الخدمات المجانية** (خرائط OSM، البحث، OSRM) للتجربة وليست لآلاف المستخدمين.
- لا تستخدم الهاتف بيدك أثناء القيادة.
