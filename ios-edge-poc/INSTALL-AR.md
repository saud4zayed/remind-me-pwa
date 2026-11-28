# REMIND ME Edge Proof — خطوات التثبيت المختصرة

**هذه نسخة اختبار غير موقّعة، وليست تطبيق تذكير نهائياً.** لا يمكن تثبيتها مباشرة من Safari. لا يحتاج الاختبار إلى اشتراك Apple Developer مدفوع، لكن يحتاج الكمبيوتر للتوقيع والتثبيت.

## من الكمبيوتر (Windows — أو Mac)

1. من [صفحة نسخة REMIND ME التجريبية](https://github.com/saud4zayed/remind-me-pwa/releases/tag/edge-proof-0.1-unsigned) نزّل `EdgeProof-UNSIGNED-iPhone.ipa` مباشرة. لا تنزّل ملف `Source code` ولا نسخة المحاكي. *إذا لم يظهر رابط الإصدار، استخدم [GitHub Actions](https://github.com/saud4zayed/remind-me-pwa/actions/workflows/edge-poc-build.yml) وافتح أحدث Build ناجح وحمّل Artifact الخاص بـIPA.*
2. من الموقع الرسمي [sideloadly.io](https://sideloadly.io/) ثبّت Sideloadly. على Windows قد يتطلب نسخ iTunes وiCloud التقليدية من Apple حسب تعليمات الموقع.
3. وصّل الآيفون iOS 18.2 بكابل، افتح قفله، واضغط **Trust** إذا ظهرت رسالة الوثوق بالكمبيوتر.
4. في Sideloadly اختر الهاتف واسحب ملف IPA داخل البرنامج. اختر **Apple ID Sideload**، واستخدم حساب Apple العادي للتوقيع، ثم **Start**. لا ترسل بيانات الحساب أو رمز التحقق لأي شخص.
5. على الهاتف، إذا طلب iOS: فعّل **Developer Mode** من Settings → Privacy & Security، وأكمل إعداد الثقة من Settings → General → VPN & Device Management عند ظهورها.

## الاختبار الحاسم

- افتح REMIND ME Edge Test. اسحب لوحة المواعيد داخل التطبيق واضغط MORE، وتأكد من ظهور `IN APP SWIPE` و`IN APP EXPAND`.
- اضغط **START PiP** ثم اخرج إلى شاشة Home.
- حاول سحب النافذة أو الضغط على أزرارها. ارجع للتطبيق وافحص سجل الأحداث.
- النجاح الحقيقي هو ظهور `PIP SWIPE` أو `PIP BUTTON` من تعامل فوق Home، لا مجرد تحريك نافذة PiP بالنظام.
- إذا كانت PiP غير ممكنة أو فشل تشغيلها، دوّن نص الخطأ. لا تعتبر ذلك حكماً على استقبال اللمس.

**ملاحظة:** Apple توضح أن واجهة VideoCall PiP لا تستقبل اللمس المخصص؛ لذلك نتوقع أن هذا الاختبار لن يحقق اللسان المطلوب. لا ندفع مقابله أي اشتراك. التوقيع المجاني ينتهي عادة بعد 7 أيام ويمكن تجديده باستخدام الكمبيوتر.

المراجع: [Apple Developer free Personal Team](https://developer.apple.com/help/account/basics/about-your-developer-account/)، [Sideloadly FAQ](https://sideloadly.io/faq)، [Apple PiP video calls](https://developer.apple.com/documentation/avkit/adopting-picture-in-picture-for-video-calls).

## ملاحظات للمطور أو Claude Code

- كل العمل على فرع `edge-poc` فقط، لا تلمس `main` أو Cloudflare.
- ابدأ بتشغيل بناء GitHub Actions، ثم تثبيت IPA على جهاز عادي وإثبات استقبال أحداث اللمس أو عدمه.
- لا تعرض PiP كتطبيق تجاري أو تعتبر نجاح عرضه إثباتاً للتفاعل؛ ممنوع التحايل عبر private APIs أو جلسات فيديو/صوت وهمية لأغراض التوزيع.
- لا تطلب Apple ID في GitHub أو CI، ولا تخزن أي كلمة مرور أو شهادات هناك.
