Park Pass — الكود (HTML + CSS + JS)
=====================================
الملفات:
- index.html : بنية الصفحة (يربط style.css و script.js)
- style.css  : كل التنسيقات
- script.js  : كل المنطق (الوجهات، المخططات، الحجز، التمديد، قائمة الانتظار، المساعد الذكي)
  ملاحظة: صورة مخطط غابة رغدان مضمّنة داخل script.js كـ base64، فالملف كبير (~400KB) — هذا طبيعي.

كيف تشغّلها محليًا:
- افتح index.html في المتصفح مباشرة، أو ارفع الملفات الثلاثة معًا في نفس المجلد على أي استضافة.

كيف تضمّنها في Google Sites:
- Google Sites لا يشغّل ملفات CSS/JS خارجية مرفوعة مع الصفحة، لذلك الطريقة الصحيحة هي تضمين رابط مستضاف:
  1) ارفع الملفات الثلاثة على GitHub في ريبو ParkPass (موجودة أصلًا على https://github.com/Omar-b381/ParkPass)
  2) فعّل GitHub Pages، وسيكون الرابط https://omar-b381.github.io/ParkPass/
  3) في Google Sites: Insert ← Embed ← Embed code، والصق:
     <iframe src="https://omar-b381.github.io/ParkPass/" width="100%" height="1200" frameborder="0"></iframe>
- بديل سريع: الصق محتوى الملف الواحد الكامل (parkpass-single-file.html في ريبو Muse) في Embed code — لكن ملف الـ 445KB كبير جدًا على صندوق التضمين، لذلك رابط GitHub Pages أنظف وأثبت.
