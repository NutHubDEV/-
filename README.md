# 🛠️ مساعد | Musaaed.com 
### المنصة الأسرع لخدمات الصيانة والخدمات المنزلية في السعودية
**A Core Project by [Nut-hub.org](https://nut-hub.org)**

[![Website Status](https://img.shields.io/website?url=https%3A%2F%2Fmusaaed.com&label=musaaed.com)](https://musaaed.com)
[![Organization](https://img.shields.io/badge/Organization-Nut--Hub-blue)](https://nut-hub.org)
[![Framework](https://img.shields.io/badge/Framework-Next.js%2014-black)](https://nextjs.org/)
[![Deployment](https://img.shields.io/badge/Managed%20by-PM2-green)](https://pm2.io/)

---

## 📖 نبذة عن المشروع (About)
**[مساعد](https://musaaed.com)** هي ذراع الحلول التقنية للخدمات المنزلية التابعة لشركة **Nut-hub**. نهدف لإحداث ثورة في كيفية طلب خدمات السباكة، الكهرباء، التنظيف، ونقل العفش داخل المملكة العربية السعودية، مع تركيز خاص على الجودة والسرعة.

---

## 🔗 روابط سريعة (Quick Links)
* **الموقع الرسمي:** [musaaed.com](https://musaaed.com)
* **منصة الأعمال:** [nut-hub.org](https://nut-hub.org)
* **مدونة مساعد:** [musaaed.com/blog](https://musaaed.com/blog)
* **الدعم الفني:** [support@musaaed.com](mailto:support@musaaed.com)

---

## ✨ الخدمات الأساسية (Services)
نقدم حلولاً متكاملة عبر الرابط [musaaed.com/service](https://musaaed.com/service):
- ❄️ **التكييف:** صيانة، تركيب، وتنظيف (خميس مشيط، الرياض، جدة).
- 💧 **الخزانات:** تعقيم وعزل وتنظيف خزانات المياه.
- 🧹 **التنظيف:** تنظيف المنازل، الفلل، والمطاعم (شفاطات ومداخن).
- ⚡ **الكهرباء:** تأسيس وصيانة الأعطال المنزلية.

---

## 🛠️ البنية التقنية (Tech Stack)
* **Frontend:** [Next.js](https://nextjs.org/) & [Tailwind CSS](https://tailwindcss.com/)
* **Backend:** [Node.js](https://nodejs.org/) 
* **Database:** [Prisma ORM](https://www.prisma.io/)
* **Process Management:** [PM2](https://pm2.io/)

---

## 🚀 إدارة العمليات (Production Management)
لضمان استقرار الموقع ومنع تكرار العمليات، نعتمد إعدادات **PM2** عبر ملف `ecosystem.config.js`:

```bash
# تشغيل التطبيق
pm2 start ecosystem.config.js

# تحديث التطبيق بدون توقف
pm2 reload musaaed-app
