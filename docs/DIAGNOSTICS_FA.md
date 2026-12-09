# راهنمای نسخه تشخیصی VANTA

این نسخه برای پیدا کردن علت ذخیره‌نشدن یا خراب‌شدن MP4 است و جایگزین نسخه عادی نیست.

## تفاوت نسخه Debug

- ثبت مرحله‌های Stop، بستن Capture، توقف WASAPI، تخلیه صف Writer و شروع/پایان `IMFSinkWriter::Finalize()`.
- ثبت HRESULT مربوط به Media Foundation و `WriteSample()`.
- ثبت آمار Sink Writer شامل تعداد sampleهای دریافت‌شده/encodeشده/پردازش‌شده، بایت‌های صف‌شده و timestamp آخر.
- ثبت زمان اجرای Finalize و اندازه فایل MP4 پس از برگشت آن.
- برای جداکردن مشکل Encoder سخت‌افزاری از مسیر نرم‌افزاری، در این بیلد `MF_READWRITE_ENABLE_HARDWARE_TRANSFORMS=FALSE` است. ممکن است مصرف CPU بیشتر شود.
- در مسیر Legacy Ring، هر slot هنگام Stop حداکثر ۲۵۰ میلی‌ثانیه برای Query/Readback فرصت دارد؛ فریم‌های باقی‌مانده در صورت timeout حذف می‌شوند تا Stop بی‌نهایت منتظر GPU نماند.
- اگر D3D9 Reset هنگام ضبط رخ دهد، session به‌صورت کنترل‌شده متوقف می‌شود.

## محل فایل لاگ

پس از شروع ضبط، کنار MP4 در پوشه `GTA San Andreas/Recordings` یک فایل با نام مشابه زیر ساخته می‌شود:

`SA-MP_YYYYMMDD_HHMMSS.diagnostics.log`

فایل `moonloader.log` را هم نگه دار؛ پیام‌های رابط Lua ممکن است علت دیگری نشان دهند.

## تنظیم تست پیشنهادی

برای تست اول:
- 1280×720
- 30 FPS
- 6000 Kbps
- Audio روشن
- TSDC خاموش

یک ضبط حدود ۸ تا ۱۰ دقیقه‌ای انجام بده. سپس یک بار Stop را بزن و تا پایان وضعیت Saving صبر کن. اگر ذخیره‌سازی گیر کرد، آخرین خط فایل diagnostics مهم‌ترین سرنخ است.

## معنی چند خط مهم

- آخرین مرحله `CaptureDrainStarted`: توقف Capture یا GPU readback هنوز کامل نشده است.
- `AudioStopping` بدون `AudioStopped`: thread مربوط به WASAPI هنوز خارج نشده است.
- `WriterDraining`: finalizer منتظر پایان thread نویسنده است.
- `Media Foundation Finalize started` بدون خط `Finalize returned`: احتمال گیرکردن داخل Sink Writer/Encoder وجود دارد.
- `Finalize returned` همراه HRESULT ناموفق: Media Foundation خطای نهایی‌سازی برگردانده است.
- `Finalize succeeded` ولی `WriteSample` قبلاً شکست خورده: فایل را موفق فرض نکن؛ خطای اولیه را بررسی کن.

## چه فایل‌هایی برای بررسی لازم‌اند؟

فقط فایل `.diagnostics.log` همان جلسه و `moonloader.log` مربوط به همان اجرای بازی را ارسال کن. ویدیو یا اطلاعات شخصی لازم نیست.
