# استوديو تدقيق JWT وأمان الجلسات | JWT Security & Session Audit Studio

**المبرمج مرتضى / Programmer Mortada** — أمن سيبراني دفاعي | Defensive Cybersecurity

🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/jwt-security-audit-studio/
📦 المستودع | Repository: https://github.com/Murtaza-omr/jwt-security-audit-studio
🌐 منصة المبرمج مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## العربية

استوديو تدقيق أمني حقيقي كامل في المتصفح لتوكنات JWT — **التوكن والأسرار لا تغادر جهازك أبداً**؛ كل الفك والتدقيق والتحقق يجري محلياً، ولا يُحفظ التوكن الكامل أو أي سرّ (سجل التدقيقات بصمة مختصرة فقط):

- **فكّ فعلي** Header/Payload بـBase64URL مع JSON ملوّن، وكشف التوكنات المشفرة JWE (5 أجزاء) برسالة صادقة أنها مشفرة ولا تُفك بدون مفتاح.
- **تدقيق بقواعد حقيقية ودرجة خطورة شفافة** تبدأ من 100 بخصومات معلنة لكل نتيجة: `alg=none`، سياق HMAC المتماثل، غياب `exp`، عمر طويل جداً محسوب من `iat/exp`، انتهاء/قرب انتهاء، `nbf`/`iat` مستقبليان، أنماط حقن في `kid`، روابط `jku/x5u` خارجية، `typ` مفقود/غير JWT، بيانات حساسة في payload، أدوار admin، غياب `iss/aud`، توقيع فارغ أو مقصوص. كل نتيجة: خطورة + شرح + إصلاح، بالعربي والإنجليزي.
- **تحقق توقيع فعلي بـWebCrypto**: HS256/384/512 بسرّ يدخله المستخدم محلياً، وRS256/384/512 وES256/384/512 بمفتاح عام JWK — نتيجة صادقة: صحيح/خاطئ/غير مدعوم.
- **فحص سرّ ضعيف محلي**: قاموس مدمج من الأسرار الشائعة المعروفة يُجرَّب فعلياً بـHMAC على توكن المستخدم نفسه فقط (تدقيق دفاعي، لا هجوم على أنظمة أحد)؛ المطابقة تُعلن فوراً مع خصم حرج.
- **خط زمني مرئي** لصلاحية التوكن (`iat → nbf → exp → الآن`) وعدّاد متبقٍّ حي كل ثانية.
- **مولّد توكن آمن**: مطالبات قابلة للتحرير + سرّ قوي من `crypto.getRandomValues` + توقيع HS256 فعلي ونسخ الناتج، مع تحذير أن الإنتاج يحتاج خادماً وخزنة أسرار.
- **عيّنات تُبنى وتُوقَّع فعلياً في الكود**: سليم، منتهٍ، `alg=none`، سرّ ضعيف (`secret`)، `kid` حقن.
- لوحة تحكم بارزة بـ8 مؤشرات محسوبة من التوكن الفعلي + رسما توزيع خطورة وعمر التوكن + سجل أحداث، تصدير تقرير JSON (بدون توقيع وبدون أسرار)، نسخ ملخص، سجل آخر تدقيقات ببصمات SHA-256 مختصرة فقط.
- مساعد **صابونة AI** 🔴 داخل المشروع يجيب عن المشروع وتوكنك الحالي من بياناتك الفعلية.
- ثنائي اللغة بالكامل: عربي RTL / English LTR، يعمل على الهاتف ويحترم تقليل الحركة.

### طريقة الاستخدام
1. افتح رابط المعاينة والصق توكن JWT الخاص بك (مع أو بدون `Bearer`) أو ارفع ملفاً نصياً، أو جرّب عيّنة جاهزة.
2. اقرأ لوحة التحكم والنتائج مرتّبة من الأحرج، كل نتيجة بخصمها وشرحها وإصلاحها.
3. للتحقق من التوقيع: أدخل سرّ التوقيع (HS) أو الصق المفتاح العام JWK (RS/ES) واضغط «تحقق».
4. إن كان HS، شغّل فحص قاموس الأسرار الضعيفة على توكنك محلياً.
5. راقب الخط الزمني والعدّاد الحي، وجرّب مولّد التوكن الآمن، ثم صدّر تقرير JSON أو انسخ الملخص.

## English

A complete real in-browser JWT security audit studio — **your token and secrets never leave your device**; all decoding, auditing and verification run locally, and neither the full token nor any secret is stored (history keeps only a short fingerprint):

- **Real decoding** of Header/Payload via Base64URL with syntax-coloured JSON, plus honest detection of encrypted JWE tokens (5 parts) that cannot be decoded without a key.
- **Real rule-based audit with a transparent severity score** starting at 100 with declared deductions per finding: `alg=none`, symmetric-HMAC context, missing `exp`, very long lifetime computed from `iat/exp`, expired/near-expiry, future `nbf`/`iat`, injection patterns in `kid`, external `jku/x5u` URLs, missing/non-JWT `typ`, sensitive payload data, admin roles, missing `iss/aud`, empty or truncated signature. Every finding: severity + explanation + fix, in Arabic and English.
- **Real WebCrypto signature verification**: HS256/384/512 with a locally entered secret, and RS256/384/512 and ES256/384/512 with a pasted public JWK — honest valid/invalid/unsupported results.
- **Local weak-secret check**: a built-in dictionary of known common secrets really tested with HMAC against your own token only (defensive audit, never an attack on anyone's systems); a match is announced immediately with a critical deduction.
- **Visual validity timeline** (`iat → nbf → exp → now`) with a live per-second countdown.
- **Secure token generator**: editable claims + a strong `crypto.getRandomValues` secret + real HS256 signing and copy, with a warning that production needs a server and a secret vault.
- **Samples really built and signed in code**: healthy, expired, `alg=none`, weak secret (`secret`), `kid` injection.
- Prominent 8-KPI dashboard computed from your actual token + severity-distribution and lifetime charts + event log, JSON report export (no signature, no secrets), copyable summary, and recent-audit history with short SHA-256 fingerprints only.
- **Sabouna AI** 🔴 assistant inside the project answering about the project and your current token from your actual data.
- Fully bilingual: Arabic RTL / English LTR, phone-friendly, respects reduced motion.

### How to use
1. Open the live preview and paste your own JWT (with or without `Bearer`), upload a text file, or try a ready sample.
2. Read the dashboard and findings sorted most-critical first, each with its deduction, explanation and fix.
3. To verify the signature: enter the signing secret (HS) or paste the public JWK (RS/ES) and press Verify.
4. If HS, run the weak-secret dictionary check against your token locally.
5. Watch the timeline and live countdown, try the secure generator, then export the JSON report or copy the summary.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
