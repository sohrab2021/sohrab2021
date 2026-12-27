# منابع منتخب و کاربردی هوش مصنوعی و توسعه

این فهرست بر اساس مخزن [Awesome GPT‑6.3 Astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) گزینش شده است. هدف، معرفی منابعی است که بتوان آن‌ها را برای یادگیری، نمونه‌سازی یا توسعه واقعی بررسی کرد؛ محبوبیت یا آمار شبکه‌های اجتماعی به‌تنهایی معیار کیفیت نیست.

## ابزارها و زیرساخت

| منبع | کاربرد | چه چیزی را بررسی کنیم؟ |
|---|---|---|
| [OpenAI Codex](https://github.com/openai/codex) | عامل کدنویس و اجرای وظایف در مخزن | مجوزها، sandbox، مدل، تست و workflow |
| [Three.js](https://github.com/mrdoob/three.js) | گرافیک سه‌بعدی در مرورگر | نمونه‌ها، performance و مدیریت منابع |
| [Blender](https://www.blender.org/) | مدل‌سازی و رندر سه‌بعدی | Python API، صحنه‌های قابل بازتولید |
| [Remotion](https://www.remotion.dev/) | تولید ویدئو با React | template، render و هزینه پردازش |
| [Manim](https://www.manim.community/) | انیمیشن ریاضی و علمی | ساخت صحنه از کد و خروجی قابل تکرار |
| [HyperFrames](https://hyperframes.studio/download) | ساخت و بازسازی ویدئو با workflow کدنویسی | مجوز رسانه و امکان اصلاح خروجی |
| [MCP](https://modelcontextprotocol.io/) | اتصال مدل به ابزار و منابع | حداقل دسترسی، schema و تأیید عملیات |
| [promptfoo](https://github.com/promptfoo/promptfoo) ([مستندات رسمی](https://www.promptfoo.dev/docs/intro/)) | ارزیابی و red-teaming پرامپت، عامل و RAG با پیکربندی اعلانی و یکپارچه‌سازی CI | مجوز MIT، هزینه فراخوانی مدل‌ها، کیفیت assertionها و پوشش سناریوهای امنیتی روی داده واقعی خودتان |
| [Positron](https://github.com/posit-dev/positron) | محیط توسعه تخصصی Python/R برای علم داده: Data Explorer و نشست‌های تعاملی | مجوز Elastic License 2.0 (نه MIT/Apache)؛ پیش از استفاده سازمانی/تجاری متن مجوز را بررسی کنید و آن را وابستگی اجباری محصول نکنید |

دلیل ارتباط promptfoo با این پایگاه دانش: راهنماهای ارزیابی و امنیت این مخزن بر آزمون قابل تکرار تأکید دارند و promptfoo همان آزمون‌ها را به‌صورت پیکربندی قابل نسخه‌بندی در مخزن نگه می‌دارد؛ پیش از اتکا به نتایج آن، assertionها را با مجموعه پرسش واقعی پروژه خودتان اعتبارسنجی کنید.

## پروژه‌های متن‌باز برای مطالعه

- [OpenShanshui](https://github.com/flowith-ai/OpenShanshui) — نمونه‌ای برای تبدیل تصویرسازی دوبعدی به تجربه سه‌بعدی با Blender و کد.
- [Codex](https://github.com/openai/codex) — بررسی معماری عامل کدنویس و نحوه تعامل آن با محیط توسعه.
- [Math-To-Manim](https://github.com/HarleyCoops/Math-To-Manim) — ایده‌ای برای تولید انیمیشن‌های آموزشی ریاضی و فیزیک.
- [A Fable of Codexes](https://github.com/jvogan/a-fable-of-codexes) — الگوی هماهنگی عامل برنامه‌ریز و عامل‌های اجرایی با بازبینی.
- [gpt-review / skills](https://github.com/davidondrej/skills) — نمونه‌ای برای افزودن بازبینی دومرحله‌ای کد به workflow.

> پیش از استفاده از هر مخزن، مجوز، وابستگی‌ها، فعالیت نگهدارندگان و امنیت کد را بررسی کن. «بدون مجوز» به معنی مجوز استفاده آزاد نیست.

## ایده‌های قابل انتقال به پروژه‌های واقعی

### ۱. رابط وب تعاملی
- الهام: نمونه‌های [UI](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/ui.md) و [Three.js](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/3d.md).
- خروجی کوچک: یک صفحه معرفی با یک نمودار یا صحنه سه‌بعدی تعاملی.
- معیار: زمان بارگذاری، عملکرد موبایل، دسترس‌پذیری و وضوح تعامل.

### ۲. اتوماسیون و عامل‌ها
- الهام: [نمونه‌های Agents](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/agents.md).
- خروجی کوچک: عامل گزارش‌ساز که فقط داده‌های خواندنی را دریافت و خلاصه کند.
- معیار: صحت فراخوانی ابزار، مدیریت خطا، قابلیت ردیابی و هزینه هر اجرا.

### ۳. بینایی ماشین و پایش صنعتی
- الهام: نمونه‌های ویدئو و چندرسانه‌ای در [AV cases](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/av.md).
- خروجی کوچک: تشخیص یک رویداد مشخص در ویدئوی آزمایشی و تولید timestamp.
- معیار: precision، recall، نرخ هشدار کاذب، latency و عملکرد در شرایط واقعی.

### ۴. محتوای آموزشی و گزارش ویدئویی
- الهام: [Data visualization](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/dataviz.md) و [Education](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/cases/education.md).
- خروجی کوچک: تبدیل یک CSV به نمودار و ویدئوی توضیحی کوتاه.
- معیار: صحت داده، خوانایی، قابلیت بازتولید و زمان تولید.

## معیار انتخاب و امتیازدهی

به هر منبع از صفر تا دو امتیاز بده:

| معیار | ۰ | ۱ | ۲ |
|---|---|---|---|
| قابلیت اجرا | فقط ادعا | دمو محدود | کد و دستور اجرا |
| مستندات | نامشخص | ناقص | روشن و مرحله‌ای |
| مجوز | نامشخص/محدود | نیازمند بررسی | مجوز روشن و سازگار |
| نگهداری | رهاشده | فعالیت کم | نگهداری فعال |
| تناسب با مسئله | کم | متوسط | مستقیم و قابل استفاده |

منبعی که مجوز نامشخص یا ریسک امنیتی جدی دارد، صرف‌نظر از امتیاز، وارد محصول نمی‌شود.

## منابع مرجع

- [مخزن اصلی نمونه‌ها](https://github.com/flowith-ai/awesome-gpt-6.3-astra)
- [تحلیل آماری نمونه‌ها](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/INSIGHTS.md)
- [منابع و ابزارهای گردآوری‌شده](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/RESOURCES.md)
- [راهنمای مشارکت](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/CONTRIBUTING.md)

**توجه:** آمار و رتبه‌بندی‌های مخزن اصلی در بازه زمانی مشخص جمع‌آوری شده‌اند و ممکن است تغییر کرده باشند. برای تصمیم فنی، مستندات رسمی و آزمایش مستقل را در اولویت قرار بده.

تاریخ تدوین: ۲۰۲۶-۱۲-۲۱ · آخرین افزودن منبع: ۲۰۲۶-۱۲-۲۷ (promptfoo، Positron)
