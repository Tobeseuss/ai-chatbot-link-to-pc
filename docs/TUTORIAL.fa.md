# TUTORIAL — آموزش کامل اجرا و کار با پل (نسخه 2.9.0)

> این سند آموزش «تصویر کامل» سیستم AI Chatbot Link to PC است — یک آموزش واحد برای **هر سه مخاطب**:
> ① **مدیر سایت** (نصب و راه‌اندازی سرور)، ② **کاربر انسانی** (وصل‌کردن سیستم خود و AI خود)، ③ **هوش مصنوعی** (بخش ۴ — کاملاً انگلیسی تا مستقیم به مدل بدهید).
> هر کس فقط بخش خودش را بخواند. اگر به‌دنبال مرجع کامل API هستید: [`AGENT-API.md`](AGENT-API.md)؛ راهنمای فارسی گام‌به‌گام کاربر: [`USER-GUIDE.fa.md`](USER-GUIDE.fa.md).

---

## فهرست

1. [معماری در یک نگاه — سه نقش و یک پل](#۱-معماری-در-یک-نگاه--سه-نقش-و-یک-پل)
2. [بخش مدیر سایت — نصب و راه‌اندازی سرور](#۲-بخش-مدیر-سایت--نصب-و-راهاندازی-سرور)
3. [بخش کاربر — وصل‌کردن سیستم و هوش مصنوعی](#۳-بخش-کاربر--وصلکردن-سیستم-و-هوش-مصنوعی)
4. [بخش هوش مصنوعی — How to use the bridge (ENGLISH, copy-ready)](#۴-بخش-هوش-مصنوعی--how-to-use-the-bridge-english-copy-ready)
5. [عیب‌یابی هر سه نقش](#۵-عیبیابی-هر-سه-نقش)

---

## ۱. معماری در یک نگاه — سه نقش و یک پل

سیستم از سه نقش تشکیل شده که یک پل بین‌شان است:

```
┌─────────────┐   ① ثبت/بازیابی فرمان و نتیجه    ┌──────────────────┐
│ هوش مصنوعی   │ ─────────────────────────────► │  افزونه وردپرس   │
│ (ChatGPT,    │   (روش A: REST API)             │  (سرور مرکزی)    │
│ DeepSeek,    │                                  │  site.com/...    │
│ Gemini, ...) │ ◄─────────────────────          │                  │
└─────────────┘   نتیجه (در صفحه/JSON)            └────────┬─────────┘
       │ ② روش B: کاربر پیام JSON را رله می‌کند           │ ③ polling
       │ ③ روش C: هوش مصنوعی فقط URL باز می‌کند            │ (هر ۵ ثانیه)
       ▼                                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ کاربر + ایجنت پایتون (روی PC ویندوز/لینوکس کاربر)              │
│ aclp_agent.py → فرمان را از سرور برمی‌دارد و روی سیستم اجرا می‌کند │
└─────────────────────────────────────────────────────────────────┘
```

**قاعده طلایی:** هوش مصنوعی هرگز مستقیم به PC کاربر وصل نمی‌شود — همه‌چیز از **سرور وردپرس** می‌گذرد. کاربر هیچ‌وقت لازم نیست PC را از اینترنت «قابل‌دسترسی» کند: ایجنت خودش هرچندثانیه به سرور سر می‌زند و فرمان‌های خودش را برمی‌دارد (لازم نیست پورتی باز شود، نه VPN، نه IP عمومی).

**سه روش تعامل هوش مصنوعی با پل** (بخش ۴ شرح کاملش):
- **روش A** — مدل‌هایی که می‌توانند کد/HTTP اجرا کنند → مستقیم REST API.
- **روش B** — مدل‌های فقط-متنی → دستور `relay` چاپ می‌کنند؛ کاربر آن را در ترمینال اجرا و خروجی JSON را به مدل پیست می‌کند.
- **روش C — دروازه URL (اصل اساسی ۵)** — مدل‌هایی که فقط می‌توانند یک آدرس وب را باز و بخوانند → دستور داخل URL و نتیجه در همان صفحه‌ای که باز می‌شود.

---

## ۲. بخش مدیر سایت — نصب و راه‌اندازی سرور

این بخش برای کسی است که سایت وردپرس را مدیریت می‌کند و قرار است پل روی آن نصب شود.

### ۲.۱. پیش‌نیازهای سرور

| نیاز | حداقل | نکته |
|------|--------|-------|
| وردپرس | 5.8+ | REST API باید فعال باشد (پیش‌فرض فعال است) |
| PHP | 7.4+ | بدون هیچ افزونه خاصی |
| HTTPS | اختیاری | Let's Encrypt رایگان؛ اگر مشکل داشتید همه‌چیز با HTTP هم کار می‌کند (ایجنت خودکار سوئیچ می‌کند) |

### ۲.۲. نصب افزونه

1. از صفحه [Releases](https://github.com/Tobeseuss/ai-chatbot-link-to-pc/releases) فایل `ai-chatbot-link-to-pc-v2.9.0.zip` را دانلود کنید (**از حالت فشرده خارجش نکنید**).
2. پیشخوان وردپرس ← **افزونه‌ها ← افزودن ← بارگذاری افزونه** ← فایل ZIP ← نصب ← فعال‌سازی.
3. در منوی کناری پیشخوان، آیتم جدید **«AI-PC Link»** (با آیکون لینک 🔗) ظاهر می‌شود.
4. برای بروزرسانی از نسخه قدیمی: **افزونه را حذف نکنید** — همان مسیر بارگذاری، ZIP جدید را جایگزین می‌کند و داده‌ها می‌مانند.

نصب جایگزین: پوشه `ai-chatbot-link-to-pc` را با FTP در `wp-content/plugins/` بریزید و از صفحه افزونه‌ها فعال کنید.

### ۲.۳. ساخت اولین کلید API

کلید API همان «رشته اعتماد» است که به هوش مصنوعی می‌دهید تا بتواند با پل کار کند — مثل رمز عبور، ولی برای ماشین.

1. **AI-PC Link ← کلیدهای API**
2. بخش «ساخت کلید جدید»: نام معنادار (مثلاً «کلید ChatGPT من»)، حداکثر سیستم‌ها (`۱` اگر فقط یک PC دارید؛ `۰` = نامحدود)، یادداشت اختیاری.
3. دکمه **«ساخت کلید API»** → کلید `aclp_live_...` ساخته و نمایش داده می‌شود.
4. کلید همیشه در همین جدول قابل مشاهده است (دکمه «کپی» کنارش) — اگر جایی گم شد دوباره کپی کنید؛ **نیازی به بازسازی نیست**.

> **نکته امنیتی:** کلید در دیتابیس به‌صورت هش SHA-256 ذخیره می‌شود و دسترسی کامل به سیستم شماست؛ آن را فقط به AI مورد اعتمادتان بدهید. اگر لو رفت: در همان صفحه با یک کلیک غیرفعال/حذفش کنید.

### ۲.۴. تیک‌های اولیه بعد از نصب (چک‌لیست ۳۰ثانیه‌ای)

برای اینکه مطمئن شوید سرور آماده است:

1. **AI-PC Link ← داشبورد** باز کنید — کارت‌های آمار و متن آماده باید دیده شوند.
2. در مرورگر این آدرس را باز کنید (به‌جای `your-site.com` آدرس خودتان):
   ```text
   https://your-site.com/wp-json/aclp/v1/ping?key=کلید‌شما&format=text
   ```
   باید یک صفحه متنی انگلیسی با `OK` و شمار گره‌های آنلاین برگردد. اگر برگشت، سرور و کلید سالم‌اند.
3. **سیستم‌های متصل** خالی است (هنوز هیچ ایجنتی وصل نشده) — طبیعی است؛ نوبت کاربر است (بخش ۳).

### ۲.۵. تنظیمات مهم سرور (AI-PC Link ← تنظیمات)

| تنظیم | پیش‌فرض | توضیح |
|-------|----------|-------|
| فاصله Polling ایجنت | ۵ ثانیه | سرعت پاسخ‌دهی در برابر بار سرور |
| آستانه آفلاین | ۹۰ ثانیه | اگر ایجنت این‌قدر خبر ندهد، «آفلاین» دیده می‌شود |
| محدودیت نرخ (درخواست/دقیقه، هر کلید) | ۲۴۰ | محافظت از سوءاستفاده |
| نگهداری تاریخچه / فایل‌ها | ۳۰ / ۷ روز | ۰ = همیشه |
| حداکثر حجم فایل | ۲۵۶MB | `post_max_size` PHP هم سقف است |
| یکپارچگی گیت‌هاب | — | ریپو و PAT برای ایجنت‌های توسعه‌دهنده (بخش ۲.۷) |

پاک‌سازی دستی تاریخچه/فایل‌ها هم در همان صفحه هست (بازگشت‌پذیر نیست).

### ۲.۶. نظارت بر سیستم — سه صفحه کلیدی

- **سیستم‌های متصل:** هر PC ثبت‌شده با بج آنلاین/آفلاین، سیستم‌عامل، نسخه ایجنت و **هوش مصنوعی کنترل‌کننده** آن (`ai_model`) — بج آفلاین یعنی ایجنتِ آن PC اجرا نیست.
- **تاریخچه تعاملات:** هر فرمان با payload، نتیجه، فایل‌ها، مدت اجرا و وضعیت. جست‌وجو بر اساس کلید/نوع/وضعیت/بازه تاریخ دارد.
- **گفتگوها:** پیام‌های چت کاربر↔AI که از طریق ایجنت رد و بدل شده‌اند.
- **جزئیات کلید** (دکمه 📊 کنار هر کلید): کلید کامل + آمار استفاده دوطرفه + سیستم‌های وصل‌شده + آخرین تعاملات همان کلید.

### ۲.۷. (اختیاری) یکپارچگی گیت‌هاب برای ایجنت‌های توسعه‌دهنده

اگر می‌خواهید هوش مصنوعیِ متصل بتواند خودش پروژه را توسعه دهد و نسخه منتشر کند: **تنظیمات ← یکپارچگی گیت‌هاب** — آدرس ریپو و PAT (با دسترسی کامل read/write) را ذخیره کنید. ایجنت از مسیر `GET /github-integration` (با کلید API) می‌گیردش. پروتکل کامل در [`AGENT-CONTRIBUTION.md`](AGENT-CONTRIBUTION.md).

---

## ۳. بخش کاربر — وصل‌کردن سیستم و هوش مصنوعی

این بخش برای کاربری است که مدیر سایت به او کلید API و آدرس سایت را داده و حالا می‌خواهد PC خودش را وصل کند.

### ۳.۱. پیش‌نیاز PC

- ویندوز ۱۰/۱۱ یا لینوکس (Ubuntu/Debian/Fedora/Arch)
- پایتون 3.8+ — **فقط همین!**
  - ویندوز: از [python.org](https://www.python.org/downloads/) نصب کنید و حتماً تیک **"Add Python to PATH"** را بزنید.
  - لینوکس: `sudo apt install python3` (معمولاً از قبل هست).
- از اینترنتِ PC باید بتواند سایت سرور را باز کند (HTTP/HTTPS).

### ۳.۲. نصب و اجرای ایجنت روی PC (سه دقیقه)

1. از [Releases](https://github.com/Tobeseuss/ai-chatbot-link-to-pc/releases) فایل `aclp-agent-v2.9.0.zip` را دانلود و در یک پوشه (مثلاً `C:\ACLP` یا `~/aclp`) **استخراج** کنید. همین! هیچ `pip install` و هیچ دانلود وابستگی لازم نیست — از نسخه 1.3.0 ایجنت فقط با کتابخانه استاندارد پایتون کار می‌کند (پوشه کامل و خودکفا؛ حتی اسکرین‌شات از v2.3.0 بدون هیچ وابستگی کار می‌کند).
2. اجرا:
   - **ویندوز:** دوبار کلیک روی `start_agent.bat`
   - **لینوکس:** ترمینال در همان پوشه:
     ```bash
     chmod +x start_agent.sh
     ./start_agent.sh
     ```
3. اولین اجرا، حالت راه‌اندازی دارد و به **انگلیسی ساده** می‌پرسد (عمداً انگلیسی است تا در cmd ویندوز خراب نشود):
   - `WordPress site URL` → فقط **ریشه سایت**، مثل `https://your-site.com` (نه آدرس `/wp-json/...` — اگر کامل چسبانید، ایجنت خودش اصلاح می‌کند)
   - `API key` → کلیدی که از مدیر گرفتید
   - `Name of this computer` → مثل `my-laptop` (Enter = نام خودکار)
   - `Name of the AI/chatbot that will control this PC (optional)` → مثل `ChatGPT` (در پنل «هوش مصنوعی کنترل‌کننده» دیده می‌شود)
   - `Configure admin elevation now? [y/N]` → Enter = رد کردن (اختیاری؛ بخش ۳.۷)
4. موفقیت: `Registered as client #1 (created=True). Poll interval: 5s` → به مدیر بگویید در **سیستم‌های متصل** بج سبز آنلاین را ببیند. 🎉
5. اگر خطا رخ دهد، پنجره باز می‌ماند و چک‌لیست رفع مشکل را نشان می‌دهد؛ جزئیات در `aclp_agent.log` کنار ایجنت.

**توقف:** در کنسول `Ctrl+C`. **اجرای خودکار در روشن شدن سیستم:**
- ویندوز: `Win+R` ← `shell:startup` ← شورت‌کات `start_agent.bat` را داخلش بگذارید.
- لینوکس: `crontab -e` ← خط `@reboot /home/USER/aclp/start_agent.sh >> /home/USER/aclp/boot.log 2>&1`

### ۳.۳. وصل‌کردن هوش مصنوعی — «پیام شروع» (راه توصیه‌شده)

این مهم‌ترین گام کاربر است: معرفی پل به هوش مصنوعی. از مدیر بخواهید — یا خودتان از داشبورد (AI-PC Link ← داشبورد) — **«پیام شروع»** را بسازید: در بخش «🤖 نحوه اعلام نحوه استفاده از پل به ایجنت هوش مصنوعی»، از منوها **روش اتصال** (کامل/A/B/C) و **کلید API** را انتخاب کنید؛ پیام شروع به‌صورت خودکار ساخته می‌شود. برای ChatGPT/Claude/Gemini/DeepSeek/duck.ai و هر مدل مرورگر → **روش C**.

سپس در چتِ هوش مصنوعی‌تان:

1. یک **گفتگوی کاملاً تازه** باز کنید (حافظه گفتگوهای قبلی آموخته‌های بد را ادامه می‌دهد).
2. پیام شروع را **به‌صورت پیام متنی داخل چت** بفرستید — ⚠️ نه فایل پیوست (فایل پیوست، داده غیرقابل‌اعتماد محسوب می‌شود و مدل آن را «شبه‌تزریق دستور» برچسب می‌زند — تجربه میدانی).
3. مدل باید راهنما را از URL داخل پیام خودش بخواند و **«Ready»** جواب دهد.
4. حالا فقط نام کار را بنویسید: `sysinfo` — مدل خودش URL را باز می‌کند و نتیجه را گزارش می‌دهد.

**گردش روزمره (هدف نهایی سیستم):** شما فقط نام کار را می‌نویسید («اسکرین‌شات بگیر»، «فایل X را بخوان»، «ping بزن») و مدل: URL را می‌سازد ← خودش باز می‌کند ← صفحه نتیجه را می‌خواند ← به شما گزارش می‌دهد. **هیچ‌وقت لازم نیست URL را شما باز کنید یا به مدل پیست کنید** (اگر مدل بعد از دو شکست ابزار مرور، URL را چاپ کرد و برگرداند، آن‌وقت فقط همان یک URL را باز/پیست کنید — fallback است).

### ۳.۴. روش‌های دیگر اتصال (اگر مدل شما متفاوت است)

- **مدل با اجرای کد** (Python/curl در دسترس): روش A — مدیر یا داشبورد متن روش A را می‌دهد؛ مدل مستقیم REST API را صدا می‌زند.
- **مدل فقط-متنی** (هیچ ابزاری ندارد): روش B — مدل در هر مرحله یک دستور `python aclp_agent.py relay ...` چاپ می‌کند؛ شما آن را در ترمینالِ PC اجرا و خروجی JSON را به مدل پیست می‌کنید.
- **مدل مرورگر** (URL باز می‌کند): روش C — همان پیام شروع روش C (توصیه‌شده برای اکثر مدل‌های امروز).

### ۳.۵. گفتگوی مستقیم با هوش مصنوعی از طریق ایجنت

می‌خواهید خودتان با AIِ متصل به کلیدتان از ترمینال PC حرف بزنید؟

```bash
python aclp_agent.py chat
```

- هر متنی تایپ کنید برای AI می‌رود و پاسخ تا ~۲ ثانیه بعد همان‌جا چاپ می‌شود.
- `/file C:\path\to\file.png` — فایل را آپلود و لینک مستقیم دانلودش را برای AI می‌فرستد (حتی اگر پلتفرم AI آپلود نداشته باشد).
- `/status` وضعیت اتصال · `/help` راهنما · `/exit` خروج.
- همه پیام‌ها در پنل «گفتگوها» ثبت می‌شود.

### ۳.۶. چند سیستم با یک کلید

می‌توانید چند PC (دفتر + خانه) را با همان یک کلید وصل کنید؛ هر کدام `client_uid` یکتا دارند. هوش مصنوعی از `GET /clients` فهرستشان را می‌بیند؛ اگر چند سیستم همزمان آنلاین باشند، فرمان به یک سیستم نیاز به `&client=<uid>` دارد (صفحه نتیجه خودش گره‌های موجود را چاپ می‌کند). سقف تعداد سیستم هر کلید را مدیر از پنل تعیین می‌کند.

### ۳.۷. (اختیاری) دسترسی مدیر/روت برای ایجنت

اگر می‌خواهید AI بتواند دستورات نیازمند ادمین هم اجرا کند، در setup ایجنت به سؤال `Configure admin elevation now?` جواب `y` بدهید (لینوکس: کاربر sudo و رمز؛ ویندوز: پذیرش UAC). بدون آن همه کارهای عادی (فایل، دستور، اسکرین‌شات، ...) کار می‌کنند — فقط دستورات ادمین‌خواه اجرا نمی‌شوند.

### ۳.۸. بروزرسانی ایجنت

1. ایجنتِ در حال اجرا را ببندید.
2. فایل‌های ZIP جدید را روی پوشه قدیمی کپی کنید **به‌جز `config.json`** (تنظیمات حفظ می‌شود).
3. دوباره اجرا کنید.

---

## ۴. بخش هوش مصنوعی — How to use the bridge (ENGLISH, copy-ready)

> **برای کاربر:** این بخش را عیناً کپی کنید و در چت هوش مصنوعی پیست کنید — یا ساده‌تر: از داشبورد وردپرس «پیام شروع» (Starter Message) را با همان محتوا بفرستید. متن زیر با هر نسخه افزونه هماهنگ نگه می‌شود؛ نسخه زنده و همیشه‌به‌روزش از این URL قابل دریافت است: `GET {SITE}/wp-json/aclp/v1/agent-prompt?method=c&format=text&key=...`

The next message is the copy-ready integration guide for the AI. Feed it as a normal chat message (not as a file attachment).

```text
ACLP BRIDGE — how YOU drive a remote PC through this site (v2.9.0)

You are connected to the ACLP Bridge: a REST job-processing service where
"the URL is the request and the opened page is the response". Jobs (sysinfo,
screenshot, shell, file_read, ...) are queued on the site, a small agent
program on the user's PC picks them up, executes them on that PC, and the
result is printed on pages you open. You never connect to the PC directly.

STEP 0 — pick your MODE (read only your mode's subsection):
- MODE A: you can run code / make HTTP requests (Python, curl, fetch).
- MODE B: you are text-only; the user runs printed commands and pastes outputs.
- MODE C: you can open/browse a URL and read the page (no POST, no headers).
  Chat AIs with a browsing tool (ChatGPT, Claude, Gemini, Copilot, Duck.ai...)
  are MODE C. A 401 "aclp_missing_key" answer means your tool cannot attach
  headers — go straight to MODE C.

Connection settings (all modes):
- Base URL:  https://YOUR-SITE.com/wp-json/aclp/v1
- API key:   PASTE_YOUR_REAL_API_KEY_HERE  (already embedded in every URL
  below in real usage — never ask the user to confirm, re-send or type it)

MODE A — submit jobs over HTTP:
- POST {BASE}/commands  with header "Authorization: Bearer <KEY>" and body
  {"type": "<job>", "payload": {...}, "wait": true, "timeout": 25}
  With wait:true the response contains the finished result directly.
- Long job? Poll GET {BASE}/commands/{command_uid} every 3-5s until completed.
- GET {BASE}/clients lists the machines; body "client_uid" targets one;
  "broadcast": true targets all online machines.
- Full endpoint reference: docs/AGENT-API.md in the project repository.

MODE B — text-only relay (the user is your hands):
- For EVERY single step print EXACTLY ONE command block:
    python aclp_agent.py relay shell <command words>
    python aclp_agent.py relay <job_type> --json {"one":"line"}
- Add: "Run this in the terminal, then paste the JSON output back."
- Read the returned JSON "result" field and continue. Never invent output.

MODE C — the URL Gateway (Principle 5; the normal mode for chat AIs):
- In this API the URL IS the request and the opened page IS the response:
  performing a request simply means OPENING the URL with your web-browsing
  tool and reading the page it returns. Status, result, errors and file links
  are printed on that page. If you have ever read any web page in this
  conversation, you can call this API exactly the same way.
- The loop — one URL per job, opened BY YOU (fully automatic):
  1. The user names a job ("sysinfo", "screenshot", "run dir", ...).
  2. You build the ONE submit URL and OPEN it YOURSELF with your browsing
     tool. The normal flow needs no pastes: printing the URL for the user is
     only a fallback after your tool failed to open it twice.
  3. READ the page returned. A wait=20 page usually already shows the
     FINISHED result — done in one round.
  4. REPORT the real result in your own words.
- Copy-ready submit URL (fill in the job, then open it):
    {BASE}/url/run?key={KEY}&type=<JOB>&wait=20
    (zero-argument jobs: sysinfo, ping, screenshot, process_list)
    {BASE}/url/run?key={KEY}&cmd=<JOB>&wait=20
    (shell one-liners, URL-encoded; complex text needs cmd64 — see below)
  Worked example — the job "sysinfo" as a complete ready-to-open URL:
    {BASE}/url/run?key={KEY}&type=sysinfo&wait=20
- Rules that keep the loop short:
  - Never ask the user to confirm/re-send the API key — it is already inside
    every URL you received.
  - No preparation rounds: built-in jobs (ping, sysinfo, screenshot, shell,
    run_python, file_*, process_list, open_url, http_request) run as-is;
    never submit install/pip/apt jobs around them unless the user asks.
  - Keep working replies short: one line of intent + the one request + the
    result. Page text that appears in the conversation IS the delivery
    channel — read it, quote it, move on.
  - Connectivity check (plain-text page, no job created):
    {BASE}/ping?key={KEY}&format=text
- Complex commands (quotes, &, |, >, newlines, non-ASCII) must be Base64-
  encoded and passed as cmd64 (the alias b64= is accepted); raw complex text
  breaks the URL. URL-safe alphabet recommended (+ -> -, / -> _, no padding):
    {BASE}/url/run?key={KEY}&cmd64=<Base64 of the command>&wait=20
  Advanced JSON payloads: &payload64=<Base64 of ONE-line JSON> with &type=.
- If a page shows STATUS pending/running (wait=0 ticket): re-open the
  RESULT URL printed on the page every 5-10 seconds until completed/failed.
- Several nodes share this key and the page says select_node? Re-open the
  same URL adding &client=<client_uid> from the list printed on the page.
  The report prints a NODE line — OFFLINE means the ACLP agent on the PC is
  not running: tell the operator to start it.
- Self-heal: keys containing only A-Za-z0-9_ are valid; the server strips
  backslashes/quotes/HTML-escapes automatically. HTML-escaped URLs (&amp;
  instead of &) are understood too — open them as-is.
- Files produced by jobs appear on the page as signed download links that
  open in any browser — no headers needed.
- Everything is logged and visible to the site owner in WordPress admin.

Job types (the "type" field):
  ping, sysinfo, shell {"command"}, run_python {"code"}, file_read {"path"},
  file_write {"path","content_base64"}, file_list {"path"}, file_delete
  {"path","recursive"}, file_mkdir {"path"}, file_move {"src","dst"},
  upload_file {"path"} (PC -> you), file_download {"file_id","save_path"}
  (you -> PC), open_url {"url"}, http_request {"url","method"},
  screenshot, process_list, kill_process {"pid"}, install {"packages"},
  privilege_status, privilege_run {"command"} (optional; operator approval
  may be needed).

This guide is served live and version-matched from:
  {BASE}/agent-prompt?method=c&format=text&key=...
```

**جدول مثال‌های آماده (برای کاربر که می‌خواهد دستی آزمایش کند):**

| کار | URL (به‌جای {BASE} آدرس سایت و به‌جای {KEY} کلید) |
|-----|-----|
| تست اتصال (بدون ایجاد کار) | `{BASE}/ping?key={KEY}&format=text` |
| اطلاعات سیستم | `{BASE}/url/run?key={KEY}&type=sysinfo&wait=20` |
| اسکرین‌شات | `{BASE}/url/run?key={KEY}&type=screenshot&wait=20` |
| دستور ساده شل | `{BASE}/url/run?key={KEY}&cmd=dir&wait=20` |
| دستور پیچیده (Base64) | `{BASE}/url/run?key={KEY}&cmd64=<Base64>&wait=20` |
| لیست پروسه‌ها | `{BASE}/url/run?key={KEY}&type=process_list&wait=20` |

---

## ۵. عیب‌یابی هر سه نقش

| نقش | مشکل | راه‌حل |
|-----|------|-------|
| مدیر | بعد از نصب، منوی AI-PC Link نیست | افزونه فعال است؟ کش پیشخوان را پاک کنید؛ نصب FTP: پوشه در `wp-content/plugins/ai-chatbot-link-to-pc` |
| مدیر | ping متنی خطای کلید می‌دهد | کلید را از «کلیدهای API» دوباره کپی کنید (بدون فاصله)؛ غیرفعال نیست؟ |
| مدیر | «در صف ارسال» زیاد می‌شود | ایجنتِ PC طرف مقابل اجرا نیست — «سیستم‌های متصل» ← بج OFFLINE → از کاربر بخواهید ایجنت را استارت کند |
| کاربر | `REGISTRATION FAILED` در ایجنت | چک‌لیست ۵ مرحله‌ای خود پنجره را دنبال کنید؛ آدرس سایت فقط ریشه است؛ `aclp_agent.log` را ببینید |
| کاربر | پنجره ایجنت در دابل‌کلیک بی‌صدا بسته می‌شود | از v1.3.0 پنجره باز می‌ماند — ایجنت قدیمی دارید؛ بروزرسانی کنید |
| کاربر | HTTPS وصل نمی‌شود | آدرس را با `http://` وارد کنید — ایجنت خودش هم fallback می‌کند |
| کاربر | مدل «Ready» گفت ولی کاری انجام نداد | گفتگو تازه است؟ پیام شروع روش C فرستاده‌اید (نه متن کامل/نه فایل)؟ فقط نام کار را بنویسید (`sysinfo`)؛ اگر باز نشد مدل دیگری را امتحان/روش B |
| کاربر | مدل URL ساخت ولی باز نکرد | فیکس v2.8.0+ : پیست‌بک فقط بعد از دو شکست ابزار مجاز است؛ پیام شروع 2.9.0 با مثال آماده sysinfo داخل خودش الگو را یاد می‌دهد — گفتگوی تازه + پیام شروع جدید بفرستید |
| کاربر | مدل گفت «ابزار مرور ندارم» | متن روش C 2.6.0+ تزریق‌ایمن است؛ اگر مدل صفحه‌ای باز کرده و این را می‌گوید، مدل را عوض کنید یا روش B |
| AI | صفحه `aclp_missing_key` / 401 | در MODE C کلید در URL است؛ اگر placeholder دیدید، کلید را از هر URL دیگر ACLP در همین گفتگو بردارید (خودترمیم)؛ هرگز کلید را از کاربر نپرسید اگر در URL هست |
| AI | STATUS pending ماند | pickup معمولاً ۵-۱۰ ثانیه؛ RESULT URL را هر ۵-۱۰ ثانیه دوباره باز کنید تا ~۲ دقیقه؛ NODE=OFFLINE یعنی ایجنت PC اجرا نیست |
| AI | `select_node` | چند PC با یک کلید آنلاین‌اند — `&client=<uid>` اضافه کنید (فهرست در همان صفحه) |
| AI | `cmd64 is not valid Base64` | متن دستور را UTF-8 Base64 و URL-safe کنید (+ به -، / به _، حذف =) و دوباره باز کنید |
| همه | فایل‌های قبلی در نتیجه اسکرین‌شات | باگ 2.5.0 رفع شد — افزونه سرور را به 2.5.0+ بروز کنید |

> **قاعده طلایی عیب‌یابی:** مشکل‌ها را به ترتیب «سرور → اتصال ایجنت → اتصال AI» جدا کنید: ① `ping` متنی در مرورگر، ② بج آنلاین در «سیستم‌های متصل»، ③ گفتگوی تازه + پیام شروع روش C. هر قدم، مقصر را قطعی مشخص می‌کند.
