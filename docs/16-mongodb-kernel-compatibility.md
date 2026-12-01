# 16 — MongoDB on Ubuntu 24.04 kernel 7.x: production recovery

آخر مراجعة: 2026-12-02

## ملخص الحالة

تم استرداد MongoDB الإنتاجية في **yalla-mongo** بعد ترقية خادم Oracle إلى Ubuntu 24.04.5 LTS على ARM64 والنواة **7.0.0-1017-oracle**.

النتائج المؤكدة بعد الإصلاح:
- MongoDB **7.0.40** يعمل من صورة مشتقة محليًا: **yalla-mongodb:7.0.40-kernel7-fix1**.
- المصادقة على قاعدة **yalla** نجحت، وMongoDB ping أعاد **{ ok: 1 }**.
- وقت التحقق: 35 collections و1,320 objects؛ **dataSizeBytes=507861**. هذه أرقام وقت التحقق وليست قيمًا ثابتة.
- اختبار insert ثم read-back ثم delete لمستند مؤقت نجح، وحُذفت collection المؤقتة.
- **https://api.yalladelivery.org/api/health** و**https://app.yalladelivery.org** و**https://partner.yalladelivery.org** أعادت HTTP 200.

## السبب المرصود

بيئة الخادم:
- Ubuntu 24.04.5 LTS، ARM64.
- uname -r: **7.0.0-1017-oracle**.
- /proc/version_signature: **Ubuntu 7.0.0-1017.21~24.04.1-oracle 7.0.14**.

الصورة الأصلية:
- **mongodb/mongodb-community-server:7.0-ubuntu2204**.
- Image digest: **sha256:b8ad4bae000f0d29745f1cd4f34e061bf77224de48ee6db11205833899f8206f**.
- MongoDB: **7.0.40**, ARM64, allocator **tcmalloc**.

كان /usr/local/bin/docker-entrypoint.py يستدعي enforce_kernel_compatibility() قبل تشغيل mongod. الدالة تقرأ platform.release() وتمنع التشغيل عند major/minor يساوي أو يتجاوز (6, 19). على هذا المضيف تُرجع platform.release() القيمة 7.0.0-1017-oracle، فتُرفض البداية قبل تشغيل قاعدة البيانات. نص الخطأ ذكر MongoDB 8.0+ رغم أن الصورة شغّلت MongoDB 7.0.40.

أثبت اختبار منفصل بقاعدة بيانات مؤقتة أن ملف mongod نفسه بدأ على النواة ذاتها ووصل إلى Waiting for connections ثم أغلق بنجاح. لم يستخدم الاختبار أي volume إنتاجي.

## الإصلاح المطبق

تم بناء صورة مشتقة من الـdigest الأصلي نفسه:

**yalla-mongodb:7.0.40-kernel7-fix1**

Image ID الناتج:

**sha256:f0665abc9eb64f3b56d0eb6a241859f49d946c91b3f87c8966bef1591d7b38c8**

التغيير الوحيد في entrypoint هو إزالة استدعاء enforce_kernel_compatibility() من مسار تشغيل mongod. بقيت بقية آلية entrypoint كما هي. هذا workaround خاص بالصورة المحلية؛ لا يعني تعديل صورة upstream أو أن كل إصدارات MongoDB قابلة للتشغيل على كل نواة.

اجتازت الصورة المصححة اختبار تشغيل مؤقت دون شبكة أو volumes إنتاجية، ثم جرى تشغيل حاوية الإنتاج بها.

## إعداد الإنتاج الذي يجب الحفاظ عليه

- Container: **yalla-mongo**.
- Image: **yalla-mongodb:7.0.40-kernel7-fix1**.
- User: **mongodb**.
- Restart policy: **unless-stopped**.
- Network mode: **bridge**.
- Host binding: **127.0.0.1:27017 -> 27017/tcp**.
- Data volume: **yalla_mongo_data -> /data/db**.
- Config volume: **21bc3012849079dc3d1c7b29ee07cc2c325f69af00711295107f4c83db983180 -> /data/configdb**.
- بيانات المصادقة محفوظة في ملف root-only على الخادم، ولا تُحفظ في Git.

واجهة الإنتاج **yalla-api** تستخدم NetworkMode=host وتتصل عبر **127.0.0.1:27017**. لا تغيّر MONGO_URI أو تكشف MongoDB على عنوان عام.

ملف docker-compose.yml في جذر المستودع مخصص للتطوير المحلي؛ لا تستخدمه لإعادة إنشاء MongoDB الإنتاجية.

## النسخ البارد والرجوع

قبل التبديل، أُوقفت الحاوية الأصلية وتحقّق من عدم وجود حاويات أخرى تستخدم أيًا من الـvolumes. أُنشئت نسختان باردتان في:

**/root/yalla-mongo-pre-kernel7-20261201T222307Z/**

الملفات:
- **yalla-mongo-data.tar**
- **yalla-mongo-configdb.tar**
- **SHA256SUMS**

تم التحقق من قراءة الأرشيفين ومقارنتهما مع المصدر، كما نجح sha256sum -c SHA256SUMS.

الحاوية القديمة محفوظة متوقفة باسم **yalla-mongo-original-kernel7**، والصورة الأصلية لها tag محلي **yalla-mongodb:7.0.40-original**. لا تشغّل الحاوية القديمة على النواة الحالية قبل معالجة فحص entrypoint نفسه؛ ستواجه حاجز البداية الأصلي. لا تحذف الحاوية أو الصورة أو النسخ الباردة قبل اكتمال نسخة خارجية حديثة واختبار استقرار الإنتاج.

## فحوص ما بعد الإصلاح

تم تنفيذ ما يلي بنجاح:
1. بدء MongoDB ووصول السجل إلى Waiting for connections.
2. mongosh ping: { ok: 1 }.
3. اتصال المضيف إلى 127.0.0.1:27017.
4. اتصال مصادق من داخل yalla-api بقاعدة yalla.
5. تعداد collections وقراءة إحصاءات قاعدة البيانات.
6. insert/read-back/delete لمستند مؤقت باستخدام صلاحيات API، مع حذف collection الاختبارية.
7. API health وواجهتا Customer وPartner أعادت HTTP 200.

## النسخ الاحتياطي بعد الإصلاح والتحقق من الاستعادة

تم تشغيل `mongo-backup.service` بنجاح بعد الإصلاح.

- الملف المحلي: `/home/ubuntu/backups/yalla-2026-12-01-225641.gz`.
- الحجم: 84,221 bytes.
- SHA256: `aafb1672d744f76384f73c0d55b9a10618355b89082850a3df0c23869641cd74`.
- اختبار `gzip -t`: ناجح.

تم تشغيل `cloudflare-r2-backup.service` بنجاح، وأنشأ Restic snapshot **f4c6f679** بتاريخ 2026-12-01 22:58:09 UTC. عالجت عملية النسخ 294 ملفًا، وفحصت سلامة المستودع 95/95 snapshots دون أخطاء.

تمت استعادة ملف MongoDB نفسه من snapshot **f4c6f679** باستخدام `restic dump`. نجح اختبار Gzip، وتطابق SHA256 للملف المستعاد مع الملف المحلي حرفيًا:

```text
Local SHA256:  aafb1672d744f76384f73c0d55b9a10618355b89082850a3df0c23869641cd74
Remote SHA256: aafb1672d744f76384f73c0d55b9a10618355b89082850a3df0c23869641cd74
```

وبذلك تم التحقق من وجود نسخة MongoDB خارجية قابلة للاستعادة ومطابقة للنسخة المحلية.

## إجراءات ما بعد الحادثة

- الاحتفاظ بالحاوية `yalla-mongo-original-kernel7` والصورة `yalla-mongodb:7.0.40-original` والنسخ الباردة حتى مرور فترة استقرار مناسبة والتحقق من دورات النسخ الاحتياطي المجدولة.
- عند إعادة بناء الصورة، استخدم الـdigest الأصلي وسجّل أي تعديل على entrypoint واختبره أولًا في حاوية مؤقتة دون volumes إنتاجية.
- لا تعتبر نجاح النسخ الحالي بديلًا عن متابعة نجاح النسخ الدورية القادمة.
