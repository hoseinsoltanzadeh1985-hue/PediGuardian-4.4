# تطبیق قابلیت‌های Telegram MCP با PediGuardian 4.7.5

| قابلیت MCP | ارزش برای QA پدی | تصمیم |
|---|---|---|
| ارسال فرمان و انتظار پاسخ | آزمون /start، /help، /version و فرمان‌های ربات | اضافه به تست‌های QA |
| کلیک Inline/Reply Keyboard | آزمون پنل و Callback Query | اضافه به تست‌های QA |
| دریافت تاریخچه و زمینهٔ پیام | عیب‌یابی پاسخ‌های نامنتظره | استفادهٔ محدود در محیط آزمایش |
| ارسال/دریافت فایل و رسانه | اعتبارسنجی پیام‌های رسانه‌ای | استفاده در QA |
| استخراج URL مربوط به Mini App | آزمون مسیر Web App | اضافه به تست‌های QA |
| Poll و Quiz | آزمون ابزارهای تعاملی در صورت وجود در Scope | اختیاری |
| Admin Log و مشاهدهٔ مجوزها | آزمون تطبیق RBAC با وضعیت واقعی Telegram | فقط گروه آزمایشی |
| telegram_execute_code | انعطاف بالا ولی اجرای کد دلخواه و بدون Sandbox امن | غیرفعال/حذف در فورک امن |

## قابلیت‌هایی که MCP به‌تنهایی به ربات اضافه نمی‌کند

- اجرای موسیقی در Voice Chat؛ این وظیفهٔ Voice Worker و PyTgCalls است.
- صف پایدار موسیقی؛ این وظیفهٔ Supabase و lease tokenها است.
- RBAC پایدار؛ مرجع نهایی باید دیتابیس و کنترل مجوز موجود PediGuardian باشد.
- Webhook و پردازش Updateها؛ همچنان متعلق به Supabase Edge Function است.
- اجرای 24/7؛ MCP server ابزار توسعه است و نباید به سرویس runtime تبدیل شود.

## اصلاحات اولویت‌دار برای خود PediGuardian

1. **Bot API 10.5 ـ Callback Query:** شاخهٔ 4.7.5 در حال حاضر وقتی callback_query.message وجود ندارد، درخواست را با پاسخ راهنما خاتمه می‌دهد. باید مسیر inline_message_id جداگانه و تست رگرسیون برای هر دو حالت اضافه شود.
2. **تنظیمات Bot:** setMySettings باید پشت کنترل دسترسی مالک Bot و تأیید صریح قرار بگیرد. فعال‌کردن callback_query_mode جدید قبل از پشتیبانی webhook از inline_message_id ممنوع باشد.
3. **Supabase URL:** در Proxy نسخهٔ v47، fallback ثابت URL پروژه حذف شود و نبود SUPABASE_URL با خطای fail-closed متوقف شود. قبل از استقرار، مرجع واحد پروژه و Migration history تطبیق داده شود.
4. **آزمون تولید:** تست read-only getMe و getWebhookInfo موجود در scripts/telegram_live_smoke.py حفظ و پس از آن smoke test کنترل‌شده اجرا شود.
5. **Mini App:** موتور بازی Backgammon و جریان بازی باید در UI مستقر و E2E شود.
6. **Voice Worker:** تست زندهٔ PyTgCalls، مجازبودن دامنهٔ رسانه، lease token و readiness در محیط کنترل‌شده تکمیل شود.

## مرزبندی انتشار

این پوشه فقط مستندات QA و قالب‌های بدون Secret است. هیچ وابستگی MCP به Worker، Supabase Edge Function یا Bot تولیدی اضافه نشده است.
