# POMP NET MOHAMMAD

پنل اصلی Python/FastAPI پروژه Technamooz، با حفظ هسته و قابلیت‌های upstream و اعمال هویت بصری POMP NET MOHAMMAD.

> هسته و ماژول‌های فنی از مخزن اصلی دریافت شده‌اند؛ این پروژه بازنویسی یا شبیه‌ساز نیست.
> فایل LICENSE و انتساب سازنده اصلی حفظ شده‌اند.

## قابلیت‌های موجود در سورس
- مدیریت کانفیگ‌های VLESS WebSocket و Trojan WebSocket
- دو حالت XHTTP: packet-up و stream-up
- خروجی اشتراک Clash Meta، Sing-box و لینک‌های استاندارد Xray/V2Ray
- صفحه اشتراک وب با QR و نمایش اطلاعات مصرف/انقضا
- ذخیره وضعیت در فایل JSON و نگهداری روی Volume
- کنترل سرعت و محدودیت IP
- ربات تلگرام اختیاری
- پنل فارسی/انگلیسی

این فهرست قابلیت‌های موجود در سورس را توصیف می‌کند؛ اتصال واقعی تونل، TLS، دامنه و عبور ترافیک باید روی سرور عمومی جداگانه آزمایش شود.

## استقرار Railway
1. همین مخزن را در Railway متصل کنید.
2. یک Volume بسازید و Mount Path را روی `/data` قرار دهید.
3. در Variables حداقل این مقادیر را تنظیم کنید:
   - `ADMIN_PASSWORD`: رمز قوی اختصاصی با حداقل 16 نویسه
   - `ADMIN_USERNAME`: اختیاری؛ پیش‌فرض `POMP_OWNER`
   - `SECRET_KEY`: اختیاری؛ کلید تصادفی بلند
   - `DATA_DIR=/data`
   - `TELEGRAM_BOT_TOKEN` و `TELEGRAM_ADMIN_IDS`: اختیاری
4. Railway مقدار `PORT` را تزریق می‌کند؛ Procfile همان پورت را اجرا می‌کند.
5. Health check روی `/health` تعریف شده است.

**امنیت:** بدون رمز مدیر، برنامه هنگام startup متوقف می‌شود. هیچ رمز پیش‌فرضی در صفحه ورود قرار داده نشده و startup کانفیگ مشتری ساختگی نمی‌سازد.

## اجرای VPS
```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export ADMIN_USERNAME='POMP_OWNER'
export ADMIN_PASSWORD='یک-رمز-قوی-و-منحصر-به-فرد-با-حداقل-16-نویسه'
export DATA_DIR='./data'
uvicorn main:app --host 0.0.0.0 --port 8000
```

برنامه به‌صورت پیش‌فرض روی پورت 8000 اجرا می‌شود؛ در Railway از `PORT` پلتفرم استفاده می‌کند. HTTPS/443 باید توسط reverse proxy یا TLS سرور تنظیم شود. سورس اصلی پورت اشتراک جداگانه‌ای ندارد؛ endpointهای اشتراک روی همان وب‌سرور ارائه می‌شوند.

## هویت پروژه
- نام نمایشی: **POMP NET MOHAMMAD**
- پشتیبانی تلگرام: [@NovaTunneli](https://t.me/NovaTunneli)
- اینستاگرام: [mohammad_panel_pomp_net](https://instagram.com/mohammad_panel_pomp_net)
- یوتیوب: [pompnetmohammad_m](https://youtube.com/@pompnetmohammad_m)
- GitHub: [POMP NET MOHAMMAD](https://github.com/uxurx7rh7e7xr73uue73e8)

## مجوز
این پروژه تحت مجوز MIT upstream منتشر شده است. فایل LICENSE و انتساب سازنده اصلی حذف نشده‌اند.
