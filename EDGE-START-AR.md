# REMIND ME — تجربة iPhone 18.2 المجانية (Windows أو Mac)

هذه أبسط خطوات تثبيت **Edge Proof** مرة واحدة، بدون اشتراك Apple Developer مدفوع. **الهدف اختبار PiP وأحداث لمس اللسان فقط**؛ ليست نسخة تذكيرات كاملة، ولا دليل على عمل السحب فوق Home.

## قبل أن تبدأ
- كمبيوتر Windows أو Mac، كابل USB للآيفون، وحساب Apple مجاني.
- تطبيق **Sideloadly الرسمي**: https://sideloadly.io/
- بناء Edge Proof الناجح على GitHub: https://github.com/saud4zayed/remind-me-pwa/actions/runs/45897786415
- افتح رابط GitHub على الكمبيوتر وسجّل الدخول. من **Artifacts** نزّل **EdgeProof-UNSIGNED-iPhone-IPA**. ستحصل على ZIP؛ فك ضغطه لتحصل على ملف **EdgeProof-UNSIGNED-iPhone.ipa**. **لا تستخدم SIMULATOR-ONLY**.
- إذا كنت على **Windows** ولم يتعرف Sideloadly على الآيفون، ثبّت نسختي **iTunes** و **iCloud** من روابط Apple الموجودة في موقع Sideloadly (وليس Microsoft Store حسب تعليماته).

## التثبيت (الحد الأدنى)
1. ثبّت Sideloadly على الكمبيوتر وافتحه.
2. وصّل iPhone بكابل USB، وافتح قفله، واضغط **Trust** على الهاتف إذا ظهرت الرسالة.
3. اسحب ملف **.ipa** إلى Sideloadly. اختر iPhone من قائمة الأجهزة.
4. اكتب Apple ID في البرنامج على الكمبيوتر **بنفسك**، ثم اضغط **Start**، وأكمل التحقق الذي تطلبه Apple. **لا ترسل كلمة المرور أو رمز التحقق في محادثة أو إلى مطور**.
5. على iPhone، إذا ظهر **Untrusted Developer**: ادخل **Settings > General > VPN & Device Management**، ثم وثّق حساب المطور الذي استخدمته.
6. إذا طلب iOS ذلك، فعّل **Settings > Privacy & Security > Developer Mode** ثم أعد تشغيل الهاتف ووافق على التفعيل.

## اختبار اللسان
1. افتح **REMIND ME Edge Test** على الآيفون.
2. **داخل التطبيق** اضغط MORE واسحب اللوحة؛ يجب أن يظهر سجل يبدأ بـ **IN APP**.
3. اضغط **START PiP**. إذا لم تظهر نافذة PiP، صوّر رسالة الحالة؛ هذا فشل بدء PiP وليس نتيجة اختبار اللمس.
4. عندما تظهر نافذة PiP، اخرج إلى شاشة **Home** وجرب السحب والضغط داخلها.
5. ارجع إلى التطبيق وانظر إلى السجل: فقط ظهور **PIP SWIPE** أو **PIP BUTTON / PIP EXPAND** دليل وصول لمسات مخصصة. **تحريك نافذة PiP بواسطة النظام ليس نجاحاً**.

## ملاحظات مهمة
- Apple توضح أن محتوى VideoCall PiP لا يستقبل أحداث لمس مخصصة. نتوقع فشل الجزء الأخير؛ الاختبار يهدف لتوثيق ذلك على هاتف حقيقي.
- هذا نموذج تجريبي يستخدم PiP خارج سياق مكالمة فيديو حقيقية؛ لا يعتبر جاهزاً للنشر على App Store.
- التوقيع المجاني يستمر عادة **7 أيام**، وبعدها يحتاج تجديداً. لا يعتمد نجاح التثبيت على دفع أي رسوم، ولا تضمن الخدمة تشغيل PiP.
- لا تحمّل أدوات من مواقع مشابهة أو شهادات مجانية مجهولة. Sideloadly تطبيق خارجي وليس خدمة من Apple.
- النسخة الأصلية للـPWA في **main** وCloudflare لم تتغير.

## دعم رسمي
- Sideloadly: https://sideloadly.io/
- FAQ: https://sideloadly.io/faq
- Apple free developer limits: https://developer.apple.com/help/account/basics/about-your-developer-account
- Apple PiP for video calls: https://developer.apple.com/documentation/avkit/adopting-picture-in-picture-for-video-calls
