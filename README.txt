RESCUE 360 - PWA Starter Files

1) ارفع محتويات هذا المجلد إلى جذر مستودع GitHub Pages الحالي -SS-.
2) لا تستبدل index.html الموجود.
3) أضف داخل <head> في index.html:
   <link rel="manifest" href="./manifest.webmanifest">
   <meta name="theme-color" content="#101923">
4) أضف قبل </body> في index.html:
   <script>
     if ("serviceWorker" in navigator) {
       window.addEventListener("load", () => {
         navigator.serviceWorker.register("./sw.js", { scope: "./" })
           .catch((error) => console.error("Service Worker:", error));
       });
     }
   </script>
5) بعد النشر افتح الموقع عبر HTTPS، ثم اختبره من Chrome.

تنبيه:
- ملفات PWA هذه لا ترسل نداء SOS تلقائيًا ولا تتصل بخدمات الطوارئ.
- التخزين دون اتصال هنا يغطي هيكل الموقع والملفات التي يطلبها المتصفح؛
  يلزم اختبار صفحات وبيانات الموقع الفعلية وإضافة ملفاتها المهمة إلى التخزين المؤقت.
- لا ترفع assetlinks.json الآن؛ سيُنشأ لاحقًا بعد إنشاء تطبيق Android ومعرفة بصمة شهادة التوقيع.
