# نقشه تطبیق Awesome GPT‑6.3 Astra با مخازن Sohrab

> وضعیت: نسخه ۱ ــ نقشه تصمیم و برنامه اجرای مرحله‌ای  
> منبع: [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra)  
> بازبینی منبع: ۲۳ دسامبر ۲۰۲۶

این سند منابع و نمونه‌های مخزن Flowith را با پروژه‌های قابل‌شناسایی در حساب `sohrab2021` تطبیق می‌دهد. هدف، انتخاب ایده‌های قابل اجرا و انتقال روش‌هاست؛ نه کپی‌کردن کورکورانه کد یا افزودن وابستگی‌های غیرضروری.

## خلاصه منبع

مخزن بالادستی شامل مجموعه بزرگی از نمونه‌های ساخته‌شده با GPT‑6.3 Astra، نمونه‌های دارای کد/دمو/پرامپت/دستور بازسازی، و ۴۶ منبع تکمیلی است. فهرست منابع در چند گروه قرار دارد: منابع رسمی، سبک‌ها و مهارت‌ها، کد متن‌باز، ابزارها و یکپارچه‌سازی، راهنماها و گردش‌کارها، بنچمارک‌ها، مقاله‌ها و ویدئوها. آمار پویاست؛ برای اعداد و موارد جدید، صفحه اصلی و فایل‌های داده منبع را دوباره بررسی کنید.

## مخازن مقصد و تصمیم‌ها

| مخزن مقصد | حوزه مرتبط در منبع | اقدام پیشنهادی | اولویت |
|---|---|---|---|
| [sohrab2021/sohrab2021](https://github.com/sohrab2021/sohrab2021) | Agent، ابزار توسعه، prompt/skill، نمونه‌ها، ارزیابی و مستندات | مرکز دانش و فهرست تطبیق؛ نگهداری منابع، الگوها، ارزیابی و گزارش تغییرات | P0 |
| [sohrab2021/agent-local-](https://github.com/sohrab2021/agent-local-) | Codex CLI، عامل‌های موازی، agent demos، second-opinion review | طراحی هسته اجرای محلی با نقش‌های planner/worker/reviewer، صف کار، محدودیت زمان و مجوز | P1 |
| [sohrab2021/app-Behavior](https://github.com/sohrab2021/app-Behavior) | UI، کدنویسی عامل‌محور، بنچمارک و تست | اقتباس الگوهای UI و گردش‌کار تست؛ حفظ معماری React/Vite و محدودیت‌های علمی محصول | P1 |
| [sohrab2021/smart.city.ai.platform](https://github.com/sohrab2021/smart.city.ai.platform) | Python، داده‌نمایی، شبیه‌سازی، Agent و ابزارهای علمی | ارزیابی نمودار/نقشه/نمایش سه‌بعدی برای داده آب؛ خروجی AI فقط تصمیم‌یار و با تأیید انسان | P1 |
| [sohrab2021/sohrab](https://github.com/sohrab2021/sohrab) | ادغام ابزارها، معماری، نمونه‌های 3D و داده‌نمایی | تعیین مرجع معماری Smart City و نگهداری نقشه ادغام‌ها؛ جلوگیری از دو نسخه موازی | P1 |
| [sohrab2021/cafe-loyalty-bot-](https://github.com/sohrab2021/cafe-loyalty-bot-) | code review، agent workflow، تست و امنیت | استفاده از الگوی بازبینی دوم، تست رگرسیون، بررسی مجوزها و کنترل عملیات حساس | P2 |

### تصمیم معماری درباره دو مخزن Smart City

مخازن `sohrab` و `smart.city.ai.platform` هم‌پوشانی موضوعی دارند. پیش از هر انتقال کد باید مالکیت هر قابلیت روشن شود. پیشنهاد اولیه: `smart.city.ai.platform` محصول اجرایی و MVP باشد؛ `sohrab` فقط در صورتی مرجع معماری/آزمایش باقی بماند که تفاوت مشخصی داشته باشد. ادغام یا حذف مخزن بدون بررسی کامل تاریخچه، شاخه‌ها، Issues و PRها انجام نشود.

## نگاشت منابع GitHub مستقیم

| منبع | استفاده احتمالی | مقصد | تصمیم |
|---|---|---|---|
| [OpenAI Codex](https://github.com/openai/codex) | عامل توسعه و اجرای وظایف مخزن | همه مخازن، به‌عنوان ابزار توسعه | استفاده از ابزار؛ نه کپی کد |
| [davidondrej/skills — gpt-review](https://github.com/davidondrej/skills) | نظر دوم و بازبینی تغییرات | همه مخازن | اقتباس چک‌لیست و گردش‌کار؛ بررسی مجوز هر فایل |
| [RezAIT00/agent-demos](https://github.com/RezAIT00/agent-demos) | پرامپت و خروجی کامل نمونه‌های عامل | مخزن دانش | مطالعه نمونه‌ها؛ اجرای آزمایشی جدا |
| [jvogan/a-fable-of-codexes](https://github.com/jvogan/a-fable-of-codexes) | الگوی کار گروهی عامل‌ها | agent-local- و مخزن دانش | اقتباس نقش‌ها و checkpointها |
| [lbc9168/antigravity-codex-worker](https://github.com/lbc9168/antigravity-codex-worker) | Worker برای محیط Antigravity/Codex | agent-local- | فقط پس از اثبات سازگاری و نیاز |
| [HarleyCoops/Math-To-Manim](https://github.com/HarleyCoops/Math-To-Manim) | تولید انیمیشن آموزشی ریاضی/فیزیک | مخزن دانش؛ احتمالاً محتوای علمی | ابزار اختیاری؛ نه وابستگی هسته |
| [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | الگوهای سبک بصری و ویدئوی کدنویسی | مخزن دانش | مرجع الهام؛ کد/دارایی فقط با بررسی مجوز |
| [phuryn/bug-hunt-bench](https://github.com/phuryn/bug-hunt-bench) | سنجش کشف و رفع باگ | همه مخازن نرم‌افزاری | تبدیل موارد مناسب به آزمون داخلی |
| [nagi-studio/nagi-bench](https://github.com/nagi-studio/nagi-bench) | مقایسه مدل‌ها و خروجی‌ها | agent-local- و مخزن دانش | اجرای آزمون کنترل‌شده با بودجه محدود |
| [niaonao/pelecanus](https://github.com/niaonao/pelecanus) | مقایسه بازسازی صحنه سه‌بعدی | Smart City | آزمایش فقط در شاخه/محیط جدا |
| [lechmazur/nyt-connections](https://github.com/lechmazur/nyt-connections) | ارزیابی حل مسئله و معما | مخزن دانش | مرجع بنچمارک، بدون ادغام محصول |
| [lechmazur/writing](https://github.com/lechmazur/writing) | ارزیابی کیفیت نوشتار | مخزن دانش | مرجع آزمون؛ نه وابستگی runtime |
| [flowith-ai/OpenShanshui](https://github.com/flowith-ai/OpenShanshui) | منظره سه‌بعدی با Blender/Python | Smart City و مخزن دانش | الهام برای visualization؛ نیازمند بررسی نیاز، مجوز و منابع |

> نکته: فهرست بالا مخازن GitHub قابل‌شناسایی در فایل منابع است؛ برخی منابع دیگر ۴۶تایی مقاله، مستندات رسمی، ویدئو، پست یا بنچمارک میزبانی‌شده‌اند و «مخزن قابل انتقال» محسوب نمی‌شوند. مالکیت، مجوز و امکان استفاده باید از صفحه بالادستی هر مورد تأیید شود.

## تطبیق نمونه‌ها بر اساس دسته

| دسته نمونه‌ها | مقصد مناسب | نمونه قابلیت قابل بررسی | شرط پذیرش |
|---|---|---|---|
| صوت، ویدئو و چندرسانه‌ای | مخزن دانش؛ در صورت نیاز Smart City | تحلیل ویدئوی پایش، خلاصه رویداد، پردازش رسانه | داده مجاز، حریم خصوصی، ارزیابی خطا و هزینه |
| مقایسه مدل‌ها | agent-local- و مخزن دانش | مجموعه آزمون ثابت برای مدل‌ها | داده آزمون یکسان، معیار روشن، ثبت نسخه و هزینه |
| سه‌بعدی و فیزیک | Smart City | مدل سه‌بعدی مخزن/حوضه و نمایش سناریو | داده مکانی معتبر و عملکرد مناسب |
| بازی و تعامل | روان‌سنج فقط برای الگوهای تعاملی | تعامل آموزشی و micro-interaction | عدم تبدیل آزمون روان‌شناختی به بازی گمراه‌کننده |
| UI و طراحی وب | روان‌سنج و پنل Smart City | طراحی واکنش‌گرا، وضعیت‌ها و حرکت کنترل‌شده | دسترس‌پذیری، RTL، سرعت و سازگاری |
| Agent و اتوماسیون | agent-local- و مخزن دانش | برنامه‌ریز، عامل اجرا، بازبین و گزارشگر | حداقل دسترسی، تأیید انسانی، timeout و audit log |
| گرافیک، SVG و shader | روان‌سنج و Smart City | نمودار و جلوه بصری سبک | خوانایی، مصرف منابع و fallback |
| مهندسی کد و الگوریتم | همه مخازن | refactor محدود، تست و تحلیل الگوریتم | CI سبز و بازبینی diff |
| داده‌نمایی و انیمیشن | Smart City | نمودار روند، نقشه و نمایش عدم‌قطعیت | نمایش منشأ داده و تمایز داده واقعی/آزمایشی |
| آموزش و شبیه‌سازی علمی | مخزن دانش و Smart City | شبیه‌ساز آموزشی و توضیح تعاملی | صحت علمی و برچسب فرضیات |

## برنامه اجرای مرحله‌ای و ضدهنگ

این برنامه عمداً به بسته‌های کوچک تقسیم شده است. هر بسته باید مستقل commit شود و فقط پس از تأیید وضعیت GitHub و CI به بسته بعدی برویم.

1. **مرحله A ــ نقشه و مستندات (همین PR):** ثبت نگاشت مخازن، تصمیم‌ها، منابع، معیار پذیرش و محدودیت‌ها.
2. **مرحله B ــ مخزن دانش:** تکمیل فهرست منابع، شاخص وضعیت و نسخه‌های ترجمه؛ بدون کپی کد خارجی.
3. **مرحله C ــ agent-local-:** فقط طراحی معماری و قرارداد ابزارها؛ سپس یک نمونه کوچک planner → worker → reviewer.
4. **مرحله D ــ Smart City:** انتخاب فقط یک قابلیت بصری/تحلیلی و نمونه‌سازی با داده آزمایشی.
5. **مرحله E ــ روان‌سنج:** یک بهبود UI یا تست در هر PR کوچک؛ حفظ اعتبار علمی و حریم خصوصی.
6. **مرحله F ــ ربات کافه:** بهبود محدود تست و code review بدون تغییر رفتار پایدار مشتریان.

### قواعد جلوگیری از هنگ و تغییرات پرریسک

- هر نوبت فقط یک مخزن و یک قابلیت؛ از اجرای موازی build سنگین چند مخزن خودداری شود.
- حداکثر یک PR فعال برای هر مرحله؛ پیش از شروع مرحله بعد وضعیت CI و PR قبلی بررسی شود.
- کارهای بزرگ به بسته‌های حداکثر ۱ تا ۳ فایل مستنداتی یا یک قابلیت کوچک کد تقسیم شوند.
- timeout کوتاه و محدود، retry حداکثر دو بار؛ پس از خطای تکراری توقف و گزارش checkpoint.
- نصب مدل محلی بزرگ، Docker stack سنگین، Blender render یا benchmark حجیم روی VPS کم‌منبع اجرا نشود.
- هیچ عملیات حذف، انتشار، ارسال پیام، تغییر داده عملیاتی یا ادغام نهایی بدون تأیید انسانی انجام نشود.
- هر تغییر شامل هدف، فایل‌های درگیر، آزمون اجراشده، نتیجه، SHA و مرحله بعد باشد.

## معیار پذیرش هر اقتباس

- منبع اصلی و نویسنده مشخص باشد.
- مجوز و noticeهای وابستگی بررسی شده باشد؛ مجوز مخزن بالادستی به‌صورت خودکار مجوز همه پروژه‌های لینک‌شده نیست.
- کد خارجی به‌جای کپی مستقیم، ابتدا از نظر امنیت، نگهداری، نسخه و سازگاری بررسی شود.
- تست متناسب اضافه/اجرا شود؛ نتیجه اجرا نشده هرگز موفق اعلام نشود.
- تغییر در شاخه مستقل با diff کوچک و PR واقعی ارائه شود.
- CI سبز، تعارض صفر و وضعیت شاخه تمیز پیش‌شرط ادغام است.

## منابع و پیوندهای مرجع

- [مخزن Awesome GPT‑6.3 Astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra)
- [فهرست منابع ۴۶گانه](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/RESOURCES.md)
- [فهرست نمونه‌های بازسازی‌پذیر](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/README.md)
- [Recipes index](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/skills/gpt-6-3-astra-cases/recipes/INDEX.md)
- [راهنمای Agentها](https://github.com/flowith-ai/awesome-gpt-6.3-astra/blob/main/skills/gpt-6-3-astra-cases/SKILL.md)
- [داده نمونه‌ها](https://raw.githubusercontent.com/flowith-ai/awesome-gpt-6.3-astra/main/data/cases.jsonl)
- [داده منابع](https://raw.githubusercontent.com/flowith-ai/awesome-gpt-6.3-astra/main/data/resources.jsonl)

## خلاصه چندزبانه

- **فارسی:** نقشه تطبیق منابع Flowith با مخازن Sohrab؛ اجرای مرحله‌ای، کم‌ریسک و قابل بازبینی.
- **English:** A repository-to-resource mapping for Sohrab's projects, with staged adoption, licensing checks, small pull requests, and CI gates.
- **Deutsch:** Eine Zuordnung der Flowith-Ressourcen zu Sohrabs Repositories mit schrittweiser, überprüfbarer und risikoarmer Umsetzung.
- **العربية:** خريطة لمواءمة موارد Flowith مع مستودعات Sohrab، مع تنفيذ مرحلي ومراجعة التراخيص والاختبارات.
- **Español:** Un mapa de correspondencia entre los recursos de Flowith y los repositorios de Sohrab, con adopción gradual y validación.
- **Français:** Une cartographie des ressources Flowith vers les dépôts de Sohrab, avec une intégration progressive et vérifiée.
- **हिन्दी:** Flowith संसाधनों और Sohrab के रिपॉज़िटरी का मानचित्र; चरणबद्ध, सुरक्षित और परीक्षण-आधारित एकीकरण।
- **Português:** Um mapa de correspondência entre os recursos Flowith e os repositórios de Sohrab, com adoção gradual e validação.
- **Русский:** Карта соответствия ресурсов Flowith репозиториям Sohrab с поэтапным внедрением и проверкой.
- **简体中文:** 将 Flowith 资源映射到 Sohrab 的代码仓库，采用分阶段、可审查和经过测试的集成方式。

---
*این سند یک نقشه تصمیم است، نه ادعای نصب، اجرای آزمایش یا ادغام پروژه‌های خارجی. وضعیت هر قابلیت فقط پس از اجرای واقعی و ثبت نتیجه به‌روزرسانی می‌شود.*
