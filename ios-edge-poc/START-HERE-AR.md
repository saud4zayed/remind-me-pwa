# REMIND ME — تثبيت النسخة التجريبية على iPhone مجاناً

**لن نغيّر تطبيق REMIND ME المنشور.** هذا اختبار مستقل لسان PiP على iOS 18.2.

**المطلوب:** كمبيوتر Windows أو Mac مرة واحدة، كابل iPhone، وحساب Apple عادي (غير مدفوع). لا تحتاج AltStore أو Apple Developer مدفوع.

## 3 خطوات

**1 — نزّل التطبيق وبرنامج التثبيت من الكمبيوتر**
- افتح رابط التحميل المباشر: https://github.com/saud4zayed/remind-me-pwa/releases/download/edge-proof-0.1-unsigned/EdgeProof-UNSIGNED-iPhone.ipa
- نزّل ملف `EdgeProof-UNSIGNED-iPhone.ipa` مباشرة. **لا تحتاج ZIP أو صفحة Artifacts ولا ملف SIMULATOR-ONLY**.
- الملف غير موقّع؛ لذلك لا يثبت على الآيفون بالضغط عليه، بل عبر Sideloadly على الكمبيوتر.
- نزّل Sideloadly من موقعه الرسمي فقط: https://sideloadly.io/
- على Windows إذا طلب iTunes أو iCloud، اتبع روابط الإصدارات المباشرة من Apple الموجودة في موقع Sideloadly.

**2 — وصّل الهاتف وثبّت**
- وصّل iPhone بالكمبيوتر، افتح قفله واضغط Trust إذا ظهرت الرسالة.
- افتح Sideloadly، اختر iPhone، واسحب ملف `.ipa` إليه.
- استخدم وضع `Apple ID Sideload` وأدخل حساب Apple الخاص بك **على جهازك فقط**، ثم اضغط Start.
- أكمل التحقق من Apple إن طُلب. لا ترسل كلمة السر أو رموز التحقق داخل أي دردشة.
- إن طلب iOS ذلك، فعّل Settings → Privacy & Security → Developer Mode، ثم ثق بحساب المطور من Settings → General → VPN & Device Management.

**3 — جرّب وظيفة واحدة فقط**
- افتح REMIND ME Edge Test.
- حرّك لوحة المواعيد واضغط MORE **داخل التطبيق**.
- اضغط START PiP، ثم انتقل إلى Home، وحاول السحب والضغط على محتوى النافذة.
- ارجع للتطبيق واضغط **نسخ السجل** ثم أرسل نص السجل إلى ChatGPT أو Claude Code.

**النجاح المحدد:** ظهور أحداث `PIP SWIPE` و`PIP BUTTON` أو `PIP EXPAND` في السجل، وليس مجرد تحريك PiP بالنظام.

**المتوقع حسب Apple:** لن تصل اللمسات المخصصة إلى محتوى VideoCall PiP. لذلك فالتجربة ليست وعداً بنجاح اللسان.
- Apple: https://developer.apple.com/documentation/avkit/avpictureinpicturevideocallviewcontroller
- Sideloadly FAQ: https://sideloadly.io/faq
- حساب Apple مجاني: https://developer.apple.com/help/account/basics/about-your-developer-account

**ملاحظة:** توقيع الحساب المجاني ينتهي عادةً بعد 7 أيام، ويحتاج تجديداً. لا تستخدم مواقع توقيع مجهولة أو شهادات مؤسسات مسربة.

## إذا توقف التنفيذ
- **الكمبيوتر لا يرى الجهاز:** جرّب كابل بيانات، وافتح قفل iPhone واضغط Trust؛ تأكد من مكونات Apple المطلوبة في Windows.
- **ملف IPA لم ينزل:** افتح صفحة الإصدار https://github.com/saud4zayed/remind-me-pwa/releases/tag/edge-proof-0.1-unsigned ثم اختر ملف EdgeProof-UNSIGNED-iPhone.ipa من Assets.
- **Untrusted Developer / Developer Mode:** نفّذ إعدادات الثقة أعلاه.
- **PiP not possible / PIP FAILED:** انسخ سجل التجربة كما هو؛ لا تعلن النجاح.
