<a name="readme"></a><h2 align="center">
  <img src="icons/icon128.png" width="32" height="32" alt="" />
  <span style="color: #2f508e;">Vim</span>ium <span style="color: #a55e18;">C</span> - All by Keyboard
</h2>

[![Version](https://img.shields.io/github/v/release/gdh1995/vimium-c?logo=GitHub&label=gdh1995%2Fvimium-c&color=critical
  )](https://github.com/gdh1995/vimium-c/releases)
[![Apache-2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE.txt)
[![GitHub stars](https://img.shields.io/github/stars/gdh1995/vimium-c?logo=GitHub&labelColor=181717&color=critical
  )](https://github.com/gdh1995/vimium-c/stargazers)
[![Gitee star](https://gitee.com/gdh1995/vimium-c/badge/star.svg?theme=dark
  )](https://gitee.com/gdh1995/vimium-c/stargazers)

[![Firefox 101+](https://img.shields.io/amo/v/vimium-c@gdh1995.cn?logo=Firefox%20Browser&logoColor=white&label=Firefox%20101%2B&labelColor=FF7139
  )](https://addons.mozilla.org/firefox/addon/vimium-c/?src=external-readme)
[![users](https://img.shields.io/amo/users/vimium-c@gdh1995.cn?logo=Firefox%20Browser&logoColor=white&label=users&labelColor=FF7139
  )](https://addons.mozilla.org/firefox/addon/vimium-c/?src=external-readme)
[![rating](https://img.shields.io/amo/rating/vimium-c@gdh1995.cn?logo=Firefox%20Browser&logoColor=white&label=rating&labelColor=FF7139&color=blue
  )](https://addons.mozilla.org/firefox/addon/vimium-c/reviews/?src=external-readme)
[![Edge 102+](https://img.shields.io/badge/dynamic/json?logo=Microsoft%20Edge&label=Edge%20102%2B&prefix=v&query=%24.version&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Faibcglbfblnogfjhbcmmpobjhnomhcdo
  )](https://microsoftedge.microsoft.com/addons/detail/aibcglbfblnogfjhbcmmpobjhnomhcdo)
[![users](https://img.shields.io/badge/dynamic/json?logo=Microsoft%20Edge&label=users&query=%24.activeInstallCount&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Faibcglbfblnogfjhbcmmpobjhnomhcdo
  )](https://microsoftedge.microsoft.com/addons/detail/aibcglbfblnogfjhbcmmpobjhnomhcdo)
[![rating](https://img.shields.io/badge/dynamic/json?logo=Microsoft%20Edge&label=rating&query=%24.averageRating&url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Faibcglbfblnogfjhbcmmpobjhnomhcdo
  )](https://microsoftedge.microsoft.com/addons/detail/aibcglbfblnogfjhbcmmpobjhnomhcdo)
[![Chrome 102+](https://img.shields.io/chrome-web-store/v/hfjbmagddngcpeloejdejnfgbamkjaeg?logo=Google%20Chrome&logoColor=white&label=Chrome%20102%2B&labelColor=4285F4&color=critical
  )](https://chrome.google.com/webstore/detail/vimium-c-all-by-keyboard/hfjbmagddngcpeloejdejnfgbamkjaeg)
[![users](https://img.shields.io/chrome-web-store/users/hfjbmagddngcpeloejdejnfgbamkjaeg?logo=Google%20Chrome&logoColor=white&label=users&labelColor=4285F4&color=critical
  )](https://chrome.google.com/webstore/detail/vimium-c-all-by-keyboard/hfjbmagddngcpeloejdejnfgbamkjaeg)
[![rating](https://img.shields.io/chrome-web-store/rating/hfjbmagddngcpeloejdejnfgbamkjaeg?logo=Google%20Chrome&logoColor=white&label=rating&labelColor=4285F4&color=critical
  )](https://chrome.google.com/webstore/detail/vimium-c-all-by-keyboard/hfjbmagddngcpeloejdejnfgbamkjaeg)

**متوفر على [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/vimium-c/?src=external-readme) /
[Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/aibcglbfblnogfjhbcmmpobjhnomhcdo) /
[Chrome Web Store](https://chrome.google.com/webstore/detail/vimium-c-all-by-keyboard/hfjbmagddngcpeloejdejnfgbamkjaeg
  )**

إضافة <span style="color: #a55e18;">مُعدَّلة</span> من [<span style="color: #2f508e;">Vim</span>ium](https://github.com/philc/vimium)
  (للنقر على محتوى صفحات الويب والتحكم في نوافذ المتصفح باستخدام لوحة المفاتيح فقط)
  تتميز بـ[الربط السياقي](https://github.com/gdh1995/vimium-c/wiki/Map-a-key-to-different-commands-on-different-websites)،
  و[الاختصارات العامة](https://github.com/gdh1995/vimium-c/wiki/Trigger-commands-in-an-input-box#user-content-shortcut)،
  و[تسلسلات الأوامر](https://github.com/gdh1995/vimium-c/wiki/Auto-run-a-tree-of-commands)،
  ودعم اللغة الصينية،
  وميزة [الحقن](https://github.com/gdh1995/vimium-c/wiki/Inject-into-other-extensions) في إضافات أخرى،
  بأسلوب <span style="color: #a55e18;">**C**</span> المختصر لعمل أسرع واستهلاك أقل للموارد.

[<span style="color: #2f508e;">Vim</span>ium](https://github.com/philc/vimium) 的一款<span
  style="color: #a55e18;">修改版</span>（可以用键盘点击网页内容、操作浏览器窗口），添加了完整的<span
  style="color: #a55e18;">中文</span>支持、[分场景映射](https://github.com/gdh1995/vimium-c/wiki/Map-a-key-to-different-commands-on-different-websites
  )、[全局快捷键](https://github.com/gdh1995/vimium-c/wiki/Trigger-commands-in-an-input-box#user-content-shortcut
  )和[命令序列](https://github.com/gdh1995/vimium-c/wiki/Auto-run-a-tree-of-commands
  )功能，还能运行在某些接受 Vimium C
  的[扩展程序的私有页面](https://github.com/gdh1995/vimium-c/wiki/Inject-into-other-extensions)里，并且对CPU和内存资源的<span
  style="color: #a55e18;">消耗很低</span>。

[阅读中文介绍 (description in Chinese) 。](README-zh.md)

[قراءة الوصف بالسلوفاكية (description in Slovak).](README-sk.md)

يطوّر هذا المشروع ويصونه بشكل أساسي [gdh1995](https://github.com/gdh1995) (Gong Dahan)،
وهو مفتوح المصدر بموجب [رخصة Apache-2.0](LICENSE.txt).

本项目主要由 [gdh1995](https://github.com/gdh1995)（宫大汉）开发并维护，且以 [Apache-2.0 许可协议](LICENSE.txt) 开源。

يدعم الإصدار المنشور متصفحات Microsoft Edge الحديثة وGoogle Chrome وغيرها من المتصفحات المبنية على Chromium
  التي يكون إصدار نواتها 102 أو أحدث، ويعمل بشكل ممتاز على إصدارات Firefox الحديثة (منذ الإصدار 101.0، لنسخة سطح المكتب).
ويمكن تشغيله حتى على Microsoft Edge (بنواة EdgeHTML)، رغم وجود بعض الأخطاء.
وإذا أُعيد تجميعه من الشيفرة المصدرية، يمكن لـ Vimium C دعم Chromium 32~108 وFirefox 63~100.

它支持内核版本不低于 102 的新版 Microsoft Edge、Google Chrome 和其它以 Chromium 为内核的浏览器，
同时也能完美运行在近些年发布的 Firefox 101（桌面版）和更高版本上，甚至在 Edge (EdgeHTML 内核) 上也能正常执行大部分命令。
如果从源码重新编译，Vimum C 还可以支持 Chromium 32~108 和 Firefox 63~100。

![Usage Demo of Vimium C](https://gdh1995.cn/vimium-c/demo.gif)

يُستضاف هذا المشروع على https://github.com/gdh1995/vimium-c وعلى https://gitee.com/gdh1995/vimium-c .

كانت بعض الشيفرة القديمة لـ Vimium C مرخّصة بموجب رخصة MIT، ويمكنك الحصول عليها من https://github.com/gdh1995/vimium-c/tree/MIT-licensed-v1 .

Vimium C 的部分旧代码以 MIT 许可协议开源，可以前往 https://github.com/gdh1995/vimium-c/tree/MIT-licensed-v1 获得源码。

كان الاسم القديم لهذا المشروع "Vimium++"، وقد جرى التخلي عنه في 2018-08-21.


# اختصارات لوحة المفاتيح
_هذا القسم معدَّل عن [قسم philc/vimium](https://github.com/philc/vimium#keyboard-bindings)._

تُكتب مفاتيح التعديل على الشكل `<c-x>` و`<m-x>` و`<a-x>` لـ Ctrl+x وMeta+x وAlt+x على التوالي.
أما Shift+X وCtrl+Shift+X فاكتب `X` و`<c-s-x>` فقط.
راجع القسم التالي لمعرفة كيفية تخصيص هذه الاختصارات.

بعد تثبيت Vimium C يمكنك رؤية قائمة اختصارات المفاتيح هذه في أي وقت بكتابة `?`.

للتنقل في الصفحة الحالية:

    ?       عرض نافذة المساعدة التي تتضمن قائمة بكل المفاتيح المتاحة
    h       التمرير لليسار
    j       التمرير للأسفل
    k       التمرير للأعلى
    l       التمرير لليمين
    gg      التمرير إلى أعلى الصفحة
    G       التمرير إلى أسفل الصفحة
    d       التمرير للأسفل بمقدار نصف صفحة
    u       التمرير للأعلى بمقدار نصف صفحة
    f       عرض تلميحات للروابط والأزرار لفتحها في علامة التبويب الحالية
    F       عرض تلميحات الروابط وفتح رابط في علامة تبويب جديدة
    r       إعادة التحميل
    gs      عرض المصدر
    i       الدخول إلى وضع الإدخال -- تُتجاهل كل الأوامر حتى تضغط Esc للخروج
    yy      نسخ عنوان URL للصفحة الحالية إلى الحافظة
    yf      نسخ عنوان URL لرابط إلى الحافظة
    gf      التنقل للأمام إلى الإطار التالي
    gF      التركيز على الإطار الرئيسي/الأعلى

للانتقال إلى صفحات جديدة:

    o       فتح عنوان URL أو إشارة مرجعية أو عنصر من السجل، بحرف "o" الإنجليزي
    O       فتح عنوان URL أو إشارة مرجعية أو عنصر من السجل في علامة تبويب جديدة، بحرف "O" الإنجليزي
    b       فتح إشارة مرجعية
    B       فتح إشارة مرجعية في علامة تبويب جديدة

للبحث:

    /       الدخول إلى وضع البحث
              -- اكتب عبارة البحث واضغط Enter للبحث، أو Esc للإلغاء
    n       التنقل للأمام إلى نتيجة البحث التالية
    N       التنقل للخلف إلى نتيجة البحث السابقة

للاستخدام المتقدم، راجع [التعابير النمطية](https://github.com/philc/vimium/wiki/Find-Mode) في الويكي.

للتنقل في السجل:

    H       الرجوع في السجل
    L       التقدم في السجل

لإدارة علامات التبويب:

    J, gT   الانتقال إلى علامة التبويب التي على اليسار
    K, gt   الانتقال إلى علامة التبويب التي على اليمين
    g0      الانتقال إلى أول علامة تبويب. استخدم `ng0` للانتقال إلى علامة التبويب رقم n، بالضغط على `g` ثم الرقم `0`
    g$      الانتقال إلى آخر علامة تبويب
    ^       زيارة علامة التبويب التي تمت زيارتها سابقًا
    t       إنشاء علامة تبويب
    yt      تكرار علامة التبويب الحالية
    x       إغلاق علامة التبويب الحالية
    X       استعادة علامة التبويب المغلقة (أي التراجع عن الأمر `x`)
    T       البحث بين علامات التبويب المفتوحة
    W       نقل علامة التبويب الحالية إلى نافذة جديدة
    <a-p>   تثبيت علامة التبويب الحالية أو إلغاء تثبيتها

لاستخدام العلامات:

    ma, mA  تعيين علامة محلية "a" (أو علامة عامة "A")
    `a, `A  الانتقال إلى علامة محلية "a" (أو علامة عامة "A")
    ``      العودة إلى الموضع الذي قبل آخر انتقال
              -- أي الموضع الذي قبل آخر أمر من الأوامر gg أو G أو n أو N أو / أو `a

أوامر تصفح متقدمة إضافية:

    ]], [[  اتباع الرابط المسمى "next أو ">" ("previous" أو "<")
              - مفيد لتصفح المواقع المقسّمة إلى صفحات
    <a-f>   فتح عدة روابط في علامة تبويب جديدة
    gi      التركيز على أول حقل نص (أو الحقل رقم n) في الصفحة. استخدم <tab> للتنقل بين الخيارات.
    gu      الصعود مستوى واحدًا في تسلسل عنوان URL
    gU      الصعود إلى جذر تسلسل عنوان URL
    ge      تعديل عنوان URL الحالي
    gE      تعديل عنوان URL الحالي وفتحه في علامة تبويب جديدة
    zH      التمرير إلى أقصى اليسار
    zL      التمرير إلى أقصى اليمين
    v       الدخول إلى الوضع المرئي؛ استخدم p/P للصق والانتقال، واستخدم y للنسخ، واستخدم v/c/V للتبديل بين الأوضاع المرئي/السطر/المؤشر
    V       الدخول إلى الوضع المرئي للأسطر
    yv      تحديد أول كلمة من جملة والدخول إلى الوضع المرئي

يدعم Vimium C تكرار الأوامر، فمثلًا الضغط على `5t` يفتح 5 علامات تبويب بسرعة متتالية. الضغط على `<esc>`
(أو `<c-[>`) يمسح أي أوامر جزئية في الطابور، ويخرج أيضًا من وضعي الإدخال والبحث.

هناك بعض الأوامر المتقدمة غير الموثقة هنا؛ راجع نافذة المساعدة (بكتابة `?`) للحصول على القائمة الكاملة.


# تخصيص اختصارات المفاتيح
_هذا القسم معدَّل عن [قسم philc/vimium](https://github.com/philc/vimium#custom-key-mappings)._

عند تثبيت Vimium C لأول مرة، ستفتح علامة تبويب جديدة تعرض اختصارات المفاتيح الافتراضية،
ويمكنك أيضًا فتح صفحة خيارات Vimium C والضغط على `?` (عادةً `Shift+/`) لعرض هذه الاختصارات مرة أخرى.

يمكنك إعادة ربط أي اختصار افتراضي أو إلغاء ربطه من قسم "تخصيص اختصارات المفاتيح" في صفحة الخيارات.

اكتب واحدًا من أوامر ربط المفاتيح التالية في كل سطر:

* `map <key> command`: يربط _key_ بأمر من أوامر Vimium C. يتجاوز السلوك الافتراضي لصفحات الويب (إن وُجد).
* `mapKey <key> <another_key>`: يجعل Vimium C يتعامل مع _key_ على أنه _another key_. لا يؤثر على المتصفح أو صفحات الويب.
* `unmap <key>`: يلغي ربط المفتاح ويستعيد السلوك الافتراضي (إن وُجد).
* `unmapAll`: يلغي كل الروابط. مفيد إذا أردت حذف أوامر Vimium C الافتراضية بالكامل والبدء من جديد بإعدادك الخاص.

أمثلة:

* `map r reload` يربط المفتاح r بإعادة تحميل الصفحة.
* `map <c-d> scrollPageDown` يربط Ctrl+D بالتمرير للأسفل بمقدار صفحة.
* `unmap r` يزيل أي ربط للمفتاح r.
* `unmap <c-d>` يزيل أي ربط لـ Ctrl+D ويستعيد السلوك الافتراضي للصفحة أو للمتصفح.
* `unmap g0` يزيل أي ربط لمفتاح `g` ثم مفتاح `0` الذي يليه.

يمكن الاطلاع على أوامر Vimium C المتاحة من رابط "عرض الأوامر المتاحة" أو بالضغط على `?` في صفحة الخيارات.
يظهر اسم الأمر على يمين الوصف بين قوسين.

يمكنك إضافة تعليقات على روابط المفاتيح ببدء السطر بالرمز `"` أو `#`، أو بمسافة ثم رمز `#` آخر في السطر.

المفاتيح الخاصة التالية متاحة للربط:

* `<c-*>`، `<a-*>`، `<s-*>`، `<m-*>` لمفاتيح Ctrl وAlt وShift وMeta (وCommand على macOS) مع أي مفتاح.
  استبدل `*` باسم المفتاح الذي تريده.
* `<left>`، `<right>`، `<up>`، `<down>` لمفاتيح الأسهم.
* `<f1>` حتى `<f12>` لمفاتيح الوظائف.
* `<space>` لمفتاح المسافة.
* `<tab>`، `<enter>`، `<delete>`، `<backspace>`، `<insert>`، `<home>` و`<end>` للمفاتيح غير الطباعية

فيما يلي بعض الاستخدامات المتقدمة التي تختلف عن philc/vimium:

* يتم اكتشاف <kbd>Shift</kbd> تلقائيًا، فالرمز `&` يقابل <kbd>Shift+7</kbd> على لوحة مفاتيح QWERTY الإنجليزية.
  * ومع ذلك، إذا كان اسم المفتاح أطول من حرف واحد، فضعه بين `<` و`>` وأضف `s-`
  * إذا أردت تشغيل اختصار عند الضغط على عدة مفاتيح تعديل معًا، فرتّب بادئات `a/c/m/s-` حسب الترتيب الأبجدي
  * على سبيل المثال، أسماء المفاتيح التالية صالحة: `<s-left>`، `<c-j>`، `<a-s-k>`، `<a-#>` و`<a-?>`
* يجعل `mapKey <key:o> <another_key>` المفتاح _key_ يعمل كمفتاح آخر في وضع خاص يسمى Vomnibar فقط
  * تُطبَّق قواعد `mapKey` دائمًا قبل مطابقة المفتاح مع قواعد `map`
  * توجد أوضاع أخرى مذكورة في https://github.com/gdh1995/vimium-c/wiki/Use-in-another-keyboard-layout#per-mode-mapkey
* يجعل `map <key:i> command` المفتاح _key_ يُشغّل الأمر في وضع الإدخال فقط، لا في الوضع العادي الافتراضي
* منذ الإصدار v1.99.98، يقوم `map! <single_key>` بربط _key_ في الوضع العادي ووضع الإدخال معًا، بشرط ألا يكون تسلسلًا طويلًا
  * على سبيل المثال، `map! jj` غير صالح، أما `map! <home>` و`map! <c-j>` فصالحان
* لا يمكن لـ `unmap` إلغاء ربط إلا المفتاح المربوط يدويًا أو المفتاح الافتراضي، لذلك قد يؤدي `unmap <key>` ثانية إلى خطأ
  * يمكنك استخدام `unmap!` عندما لا تكون متأكدًا مما إذا كان المفتاح قد رُبط من قبل
* مفاتيح الأرقام (`0`-`9` و`-`) مربوطة افتراضيًا بـ"بادئة العدد" للأوامر، لذلك لا تُمرَّر إلى صفحات الويب.
  * وحتى بعد `unmapAll` ستُعاد إضافتها تلقائيًا عند `map` التالي
  * يمكنك كتابة `unmap 0` لإلغاء ربطه صراحةً


# مقدمة عن المشروع

__<span style="color: #2f508e;">Vim</span>ium <span style="color: #a55e18;">C</span>:__

* [中文介绍 (description in Chinese)](README-zh.md)
* [Slovenský popis (description in Slovak)](README-sk.md)
* إضافة متصفح لـ Firefox وMicrosoft Edge وGoogle Chrome، توفّر التنقل والتحكم في الويب باستخدام لوحة المفاتيح،
    على غرار محرر Vim.
* تضيف بعض الميزات القوية، وتوفر إعدادات أكثر تفصيلًا وسهولة في الاستخدام.
* رخصة المشروع [Apache-2.0](LICENSE.txt) و[سياسة الخصوصية](PRIVACY-POLICY.md)
* بدأت الشيفرة الأولية من [philc/vimium:master](https://github.com/philc/vimium) في عام 2014.
* أُعيدت كتابتها بعد ترجمتها من CoffeeScript إلى JavaScript ثم إلى TypeScript.

__إضافات أخرى تدعم Vimium C:__

* PDF Viewer for Vimium C
  * مبنية على [PDF.js](https://github.com/mozilla/pdf.js/) (بعد تعديلها)،
    وهي بديل للإضافة المسماة [PDF Viewer](
      https://chrome.google.com/webstore/detail/pdf-viewer/oemmndcbldboiebfnladdacbdfmadadm)
  * متوفرة على [Chrome Web Store](
      https://chrome.google.com/webstore/detail/pdf-viewer-for-vimium-c/nacjakoppgmdcpemlfnfegmlhipddanj)
  * الصفحة الرئيسية للمشروع: [vimium-c-helpers/pdf-viewer](https://github.com/gdh1995/vimium-c-helpers/tree/master/pdf-viewer)
* NewTab Adapter
  * تتولى إعدادات علامة التبويب الجديدة في المتصفح وتفتح عنوان URL آخر قابلًا للتخصيص
  * متوفرة على [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/newtab-adapter/?src=external-vc-readme) /
    [Chrome Web Store](https://chrome.google.com/webstore/detail/newtab-adapter/cglpcedifkgalfdklahhcchnjepcckfn)
  * الصفحة الرئيسية للمشروع: [vimium-c-helpers/newtab](https://github.com/gdh1995/vimium-c-helpers/tree/master/newtab#readme)
* Shortcut Forwarding Tool
  * توفر 32 اختصارًا قابلًا للتخصيص وتمررها إلى إضافة أخرى مثل Vimium C
  * متوفرة على
    [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/shortcut-forwarding-tool/?src=external-vc-readme) /
    [Chrome Web Store](
      https://chrome.google.com/webstore/detail/shortcut-forwarding-tool/clnalilglegcjmlgenoppklmfppddien)
  * الصفحة الرئيسية للمشروع: [vimium-c-helpers/shortcuts](https://github.com/gdh1995/vimium-c-helpers/tree/master/shortcuts#readme)
* Modified Weidu New Tab (微度新标签页修改版)
  * نسخة مُعدَّلة وخفيفة من [www.weidunewtab.com](http://www.weidunewtab.com/) (أو
      [www.newtabplus.com](http://www.newtabplus.com/) )، بالترجمة الصينية فقط
  * لا تتولى إعدادات علامة التبويب الجديدة في المتصفح؛ وإن احتجت ذلك فيُنصح بـ[NewTab Adapter](
      https://chrome.google.com/webstore/detail/newtab-adapter/cglpcedifkgalfdklahhcchnjepcckfn)
  * متوفرة على [Chrome Web Store](
      https://chrome.google.com/webstore/detail/微度新标签页修改版/hdnehngglnbnehkfcidabjckinphnief)


<a name="changelog"></a>

# ملاحظات الإصدار

راجع [RELEASE-NOTES.md](RELEASE-NOTES.md).

#### مشكلات معروفة

هناك بعض المشكلات المعروفة في إصدارات سابقة أو حديثة من متصفحات Chromium،
يُرجى قراءة https://github.com/gdh1995/vimium-c/wiki/Known-issues-on-various-versions-of-Chrome
  لمزيد من المعلومات.


# البناء والتجميع

إذا أردت تجميع هذا المشروع يدويًا، فستحتاج إلى Node.js 13 أو أحدث وnpm. نفّذ الأوامر التالية:

``` bash
npm install typescript
npm install pngjs # only needed for Chromium-based browsers
node scripts/tsc
# ./scripts/make.sh vimium_c-debug.zip
```

يمكن لأمر `gulp local` أيضًا تجميع الملفات في مكانها (باستخدام خيارات البناء القابلة للتخصيص)،
بينما يقوم `gulp dist` بالتجميع وتصغير الملفات داخل المجلد `dist/`.

تُستخدم الخيارات، بما فيها `MinCVer` و`BTypes`، في [gulp.tsconfig.json](scripts/gulp.tsconfig.json)
  للتحكم في المتصفحات المستهدفة وتحديد الحد الأدنى لإصدار المتصفح.

<a name="donate"></a><a name="donating"></a><a name="donation"></a>

# التبرع / Donating / 捐赠

Vimium C إضافة مفتوحة المصدر لمتصفح الويب، ويمكن لأي شخص تثبيتها واستخدامها مجانًا.
إذا رغبت فعلًا في دعم مطوّرها ([gdh1995@qq.com](https://github.com/gdh1995)) ماليًا،
يمكنك التبرع له بأي مبلغ صغير عبر
  [Open Collective](https://opencollective.com/vimium-c) أو [PayPal](https://www.paypal.me/gdh1995)
  أو [Alipay](https://intl.alipay.com/) أو [WeChat](https://www.wechat.com/). شكرًا جزيلًا!

Vimium C 是一款开源的浏览器扩展程序，任何人都可以安装使用它而无需支付任何费用。
如果您确实想要资助它的开发者（[gdh1995@qq.com](https://github.com/gdh1995)），
可以通过[支付宝](https://www.alipay.com/)、[微信](https://weixin.qq.com/)、[Open Collective](
    https://opencollective.com/vimium-c)
或 [PayPal](https://www.paypal.me/gdh1995) 无偿赠与他一小笔钱。谢谢您的支持！

قائمة جزئية بالتبرعات متاحة في: https://github.com/gdh1995/vimium-c/wiki/Donation-List .

<img width="240" alt="gdh1995 的支付宝二维码" src="https://gdh1995.cn/alipay-recv-money.png"
  /> <img width="240" alt="gdh1995 的微信赞赏码" src="https://gdh1995.cn/wechat-recv-money.png"
  /> <img width="240" alt="PayPal QRCode of gdh1995" src="https://gdh1995.cn/paypal-recv-money.png" />

# الشكر والتراخيص

Vimium C: حقوق النشر (c) لـ Gong Dahan. راجع [رخصة Apache-2.0](LICENSE.txt) للتفاصيل.

ملفات الترجمة في [_locales/](https://github.com/gdh1995/vimium-c/tree/master/_locales) مرخّصة بموجب
  [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)،
باستثناء بعض الجمل الإنجليزية المطابقة لجمل في [philc/vimium](https://github.com/philc/vimium)
  فهي مرخّصة بموجب رخصة MIT الخاصة بـ Vimium.

* [Vimium](https://github.com/philc/vimium):
  حقوق النشر (c) 2010 Phil Crosby وIlya Sukhar.
  مرخّص بموجب [رخصة MIT](https://github.com/philc/vimium/blob/master/MIT-LICENSE.txt).
* [TypeScript](https://github.com/Microsoft/TypeScript):
    وملفات `es.d.ts` و`es/*` و`dom.d.ts` و`chrome.d.ts` المعدّلة في `types/`:
  حقوق النشر (c) Microsoft Corporation (جميع الحقوق محفوظة).
  مرخّص بموجب [رخصة Apache 2.0](https://github.com/microsoft/TypeScript/blob/master/LICENSE.txt).
  لمزيد من المعلومات: [www.typescriptlang.org](http://www.typescriptlang.org/).
* [Viewer.js](https://github.com/fengyuanchen/viewerjs)
  ([معدّلة](https://github.com/gdh1995/viewerjs)):
  حقوق النشر (c) 2015 حتى اليوم Chen Fengyuan.
  مرخّص بموجب [رخصة MIT](https://github.com/fengyuanchen/viewerjs/blob/master/LICENSE).
* [JavaScript Expression Evaluator](https://github.com/silentmatt/expr-eval)
  ([معدّلة](https://github.com/gdh1995/js-expression-eval)):
  حقوق النشر (c) 2015 Matthew Crumley.
  مرخّص بموجب [رخصة MIT](
    https://github.com/silentmatt/expr-eval/blob/4327f05412a3046a9b527b6ec3b50843cb0428e8/LICENSE.txt).
* البرتقالة في أيقونة الإضافة مأخوذة من https://pixabay.com/vectors/orange-fruit-mandarin-citrus-fruit-158258/
* [微度新标签页](http://www.weidunewtab.com/):
  حقوق النشر (c) 2012 杭州佐拉网络有限公司 保留所有权利.
* [PDF.js](https://github.com/mozilla/pdf.js/):
  حقوق النشر (c) Mozilla والمساهمون الأفراد.
  مرخّص بموجب [رخصة Apache 2.0](https://github.com/mozilla/pdf.js/blob/master/LICENSE).

# إقرار بشأن المناطق المعنية

إن [Vimium C](https://microsoftedge.microsoft.com/addons/detail/vimium-c/aibcglbfblnogfjhbcmmpobjhnomhcdo)
    والإضافات الأخرى التي ينشرها [gdh1995](https://github.com/gdh1995)
    متاحة لجميع الناس في *"كل المناطق"*
    في Microsoft Edge Add-ons وChrome Web Store وبعض المتاجر الأخرى.
هذا التصرف يهدف فقط إلى تسهيل استخدام هذه الإضافات، لكنه<br>
**لا يعبّر، لا صراحةً ولا ضمنًا**، عن أن المؤلف (gdh1995) "يوافق أو لا يعترض" على
    أن تُعامَل "تايوان" على قدم المساواة مع "الصين"،
    وهو وضع **غير لائق** كان قائمًا في صفحات المطوّرين في المتاجر بتاريخ 2021-06-03.

استنادًا إلى [دستور جمهورية الصين الشعبية](
    http://www.npc.gov.cn/npc/c505/201803/e87e5cd7c1ce46ef866f4ec8e2d709ea.shtml)
    والتوافق الدولي،
***فإن تايوان جزء لا يتجزأ من الأراضي المقدسة لجمهورية الصين الشعبية***.
