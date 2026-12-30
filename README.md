# سرمد — السيرفر

<div dir="rtl">

سيرفر منصة سرمد: Express بيخدم الواجهة، وWebSocket للمحادثة الصوتية المباشرة، وواجهات Gemini للمساعد والدروس والمعمل.

## التشغيل

```bash
npm install
cp .env.example .env    # املا المفاتيح
npm start               # على http://localhost:3000
```

`npm run lint` بيشغّل `node --check server.js`. البورت بيتاخد من `PORT` وافتراضيًا 3000.

## المفاتيح

| المتغير | بيستخدمه |
| --- | --- |
| `GEMINI_API_KEY` | كل مسارات Gemini والمحادثة المباشرة |
| `FIREBASE_API_KEY` | تهيئة الواجهة |
| `IMGBB_KEY` | رفع الصور |
| `PAYPAL_CLIENT_ID` | الدفع |

المفتاح ممكن كمان يتحدد من الواجهة عن طريق `POST /api/gemini/key`، وساعتها بيتحفظ في `.user_gemini_key` على السيرفر. الملف ده فيه مفتاح، فمتحطّوش في المستودع.

## المسارات

| المسار | بيعمل إيه |
| --- | --- |
| `GET /api/health` | حالة السيرفر |
| `GET /api/gemini/key` · `POST /api/gemini/key` | قراءة مصدر المفتاح الحالي أو حفظ مفتاح جديد |
| `POST /api/gemini/chat` | محادثة المساعد |
| `POST /api/gemini/explain-code` | شرح كود |
| `POST /api/gemini/study-plan` | خطة مذاكرة |
| `POST /api/gemini/quiz-challenge` | أسئلة اختبار |
| `POST /api/gemini/daily-tip` | نصيحة اليوم |
| `POST /api/gemini/lab-assist` | مساعدة جوه المعمل |
| `POST /api/lab/execute` | تشغيل كود في المعمل |
| `GET /api/science/protein/:id` · `GET /api/science/compound/:name` · `GET /api/science/literature` | بيانات علمية |
| `GET /api/github/user/:username` · `/repos/:username` · `/contents/:owner/:repo` | قراءة من GitHub |
| `WS /api/live` | المحادثة الصوتية المباشرة مع Gemini |

`/admin` بيوّدي على `admin.html`، وأي مسار تاني بيرجع الواجهة (`index.html`).

## الملفات

`server.js` السيرفر كله، `index.html` و `script.js` و `style.css` الواجهة، `admin.html` لوحة الإدارة، `sw.js` للعمل أوفلاين، و `metadata.json` و `manifest.webmanifest` لبيانات التطبيق.

</div>
