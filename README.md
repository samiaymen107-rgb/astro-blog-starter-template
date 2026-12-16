# مشروع المدونة

## نظرة عامة

**Astro Blog Starter Template** هو مشروع يوفر هيكلًا أساسيًا لإنشاء مدونات بطريقة سهلة وسريعة. هذا القالب مصمم لدعم التدوين متعدد اللغات ويشتمل على ميزات متعددة لتحسين تجربة المستخدم.

هذا الموقع هو **واجهة العرض والتعريف المساندة لمنصة AYHEM الموحدة**، وليس منتج ذكاء اصطناعي مستقلاً. يتبع هوية المشروع الأم ويعرض معلوماته وفق ما هو موثق في مستودع AYHEM المركزي.

## الميزات

- **تدعم عدة لغات**: يدعم المشروع اللغة العربية والإنجليزية.
- **سهولة التخصيص**: يمكن تخصيص المشروع بسهولة ليناسب احتياجات المدونين.
- **أداء عالٍ**: تم تحسين مجموعة من الميزات لتحقيق سرعات تحميل سريعة وتجربة سلسة.

## خطوات التثبيت

1. **استنساخ المشروع**:
   ```bash
   git clone https://github.com/samiaymen107-rgb/astro-blog-starter-template.git
   cd astro-blog-starter-template
   ```
2. **تثبيت الاعتمادات**:
   ```bash
   npm install
   ```

## هيكل المشروع

```
astro-blog-starter-template/
├── src/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   └── index.js
├── README.md
└── package.json
```

## الأوامر المتاحة

| الأمر | الوصف |
|---|---|
| `npm run build` | بناء المشروع |
| `npm run start` | بدء الخادم المحلي |
| `npm run test` | تشغيل الاختبارات |

## إنشاء منشورات المدونة

لإنشاء منشور جديد، ما عليك سوى اتباع تنسيق الملف:
```
---
title: "عنوان المنشور"
date: "YYYY-MM-DD"
---

محتوى المنشور هنا.
```

## دليل التكوين

يمكنك تكوين معلومات المدونة كالعنوان، الشعار، والبنية التحتية للتوجيهات في ملف `config.js`.

## تعليمات النشر

للنشر على المنصات المختلفة، يمكنك استخدام:
- **Netlify**: اتبع الخطوات في مستندات Netlify.
- **Vercel**: انشر مدونتك من خلال Vercel بسهولة.

## نصائح التطوير

- استخدم Git للتحكم في الإصدار.
- قم بإجراء اختبارات قبل النشر للتأكد من جودة المحتوى.

## تحسين الأداء

- استخدم تقنيات التخزين المؤقت.
- قلل من تحميل الملفات غير الضرورية.

## استكشاف الأخطاء وإصلاحها

إذا واجهت أي مشاكل، تحقق من:
- سجل النظام.

## دعم متعدد اللغات

يمكنك إضافة لغة جديدة عن طريق تحديث ملفات الترجمة في `locales/`.

## إرشادات المساهمة

إذا كنت ترغب في المساهمة، يرجى فتح طلب سحب (Pull Request) مع وصف واضح للتغييرات التي أجريتها.

## معلومات الترخيص

هذا المشروع مرخص بموجب رخصة MIT.

## AYHEM platform identity and lineage

This repository is the supporting public presentation website for **AYHEM — one unified AI platform**. It shares the parent product identity and is included as the presentation layer in the eight-repository integration map; it is not an independent AI product or a runtime microservice.

See the canonical [AYHEM Unified Platform Lineage and Architecture](https://github.com/samiaymen107-rgb/AYHEM/blob/main/docs/AYHEM_UNIFIED_PLATFORM_LINEAGE_V1.md) and the [eight-repository integration graph](https://github.com/samiaymen107-rgb/AYHEM_WEB/blob/main/docs/architecture/AYHEM_EIGHT_REPOSITORY_INTEGRATION_GRAPH_V1.md).

This link documents project identity and presentation responsibility. It does not imply a live API connection between the website and backend services.