
# 📰 AI News Summarizer (n8n Workflow)

مشروع أتمتة مبني باستخدام [n8n](https://n8n.io/) يقوم بجلب الأخبار التقنية من Hacker News، تلخيصها وترجمتها باستخدام ذكاء Google Gemini الاصطناعي، ثم إرسالها كرسالة واحدة إلى تيليغرام كل صباح.

## 🚀 كيف يعمل المشروع؟
1. **Schedule Trigger**: يعمل كل يوم الساعة 8 صباحاً.
2. **RSS Read**: يجلب آخر المقالات من Hacker News.
3. **Limit**: يختار أفضل 5 مقالات.
4. **Basic LLM Chain + Gemini**: يقوم بتلخيص كل مقال في سطرين باللغة العربية.
5. **Aggregate**: يدمج الملخصات في رسالة واحدة.
6. **Telegram**: يرسل التقرير النهائي إلى حسابك.

## 🛠️ كيفية الاستخدام
1. قم بتنزيل ملف `Ai news summarizer (1).json` من هذا المستودع.
2. افتح n8n، واضغط على `Import from file`.
3. قم بإضافة مفاتيح الـ API الخاصة بك (Google Gemini API Key، وTelegram Bot Token) في العقد الخاصة بها.
4. قم بتفعيل الـ Workflow!
