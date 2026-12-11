# Skills | المهارات المعتمدة

10 مهارات منتقاة من GitHub، راجعها جارفس أمنياً بتاريخ 2026-12-11.
لا مهارة منها تطلب رمزاً أو ترسل ملفات إلى جهة خارجية.
مفاتيح API في مهارة `paper-lookup` اختيارية فقط لرفع حدود المعدل، وليست مطلوبة.

طريقتا التثبيت: مهارتا Obsidian عبر Agentman Skills (منشورة، إصدار 1.0.0)،
والمهارات الثماني الباقية كمهارات مخصصة محلية في `~/workspace/custom-skills/`
(تعذّر استيرادها عبر Agentman لأن مستودعاتها أكبر من 50 MB أو تحوي ملفاً أكبر
من 10 MB، فجُلبت ملفات كل مهارة منفردة من GitHub وثُبّت إصدارها).

| # | المهارة | المصدر | إصدار المنبع (commit) | SHA الملف | التثبيت | الحالة | ملاحظات |
|---|---|---|---|---|---|---|---|
| 1 | systematic-debugging | sickn33/agentic-awesome-skills | 73a0b07d7b048b69e27705f4c619abbd3b17fcb0 | a50148a8593abeedb37017136adb5f433cda80ba | مخصصة محلية | مثبتة | مع 10 ملفات أمثلة وأدلة |
| 2 | code-review-and-quality | sickn33/agentic-awesome-skills | 73a0b07d7b048b69e27705f4c619abbd3b17fcb0 | 0aeda92ec80322e09dd585cb79fa5380bea90d48 | مخصصة محلية | مثبتة | القائمتان المرجعيتان جُلبتا من المصدر الأصلي addyosmani/agent-skills |
| 3 | test-driven-development | sickn33/agentic-awesome-skills | 73a0b07d7b048b69e27705f4c619abbd3b17fcb0 | 704594ca9267f42e5acaa30f505e5bc862409f03 | مخصصة محلية | مثبتة | مع testing-anti-patterns.md |
| 4 | web-design-engineer | ConardLi/garden-skills | 9830193567905aa7102716c6b38c0702949c974d | 0934e015adc4edc5afe2ce2c87b1eaf2527d8531 | مخصصة محلية | مثبتة | مع 8 ملفات مرجعية + 26 وصفة أسلوب |
| 5 | image-to-code | MengTo/Skills | ff2e339f75fcfcf4f331e0d87a674feebdf66c3b | d19f8de112252ea88724c540647cad85b7653d46 | مخصصة محلية | مثبتة | توليد الصورة بأداة Muse الداخلية بدل Codex |
| 6 | scientific-writing | K-Dense-AI/scientific-agent-skills | 06ce43d059369d7e1d7c3dad9f9df57c120f9368 | 446993fcd4716ae54ab74bc2a91e3bc5af5235c7 | مخصصة محلية | مثبتة | مع 9 سكربتات محلية، بلا مفاتيح |
| 7 | paper-lookup | K-Dense-AI/scientific-agent-skills | 06ce43d059369d7e1d7c3dad9f9df57c120f9368 | d0b277b07be6f2688fcc2bacee1b58c971ece2f7 | مخصصة محلية | مثبتة | مع 5 سكربتات؛ الاستعلام فقط يغادر الجهاز |
| 8 | obsidian-markdown | obsidianmd/obsidian-skills | 9c9560a870fd490b0e1a847f2c8401a50e2d931d | — | Agentman | منشورة v1.0.0 | skill_id: 48bddea6-65b0-4e73-a5cd-2028fc96fdc0 |
| 9 | obsidian-bases | obsidianmd/obsidian-skills | 9c9560a870fd490b0e1a847f2c8401a50e2d931d | — | Agentman | منشورة v1.0.0 | skill_id: 06966379-e184-4b7b-b695-cf45d9e17c6b |
| 10 | kb-retriever | ConardLi/garden-skills | 9830193567905aa7102716c6b38c0702949c974d | 4101613512fa07adaa2d4964259760f4706cba74 | مخصصة محلية | مثبتة | النص الأصلي بالصينية + غلاف إنجليزي؛ مع 3 ملفات مرجعية |

## فحص إضافي مقترح لاحقاً

تشغيل `NVIDIA/SkillSpector` على المهارات العشر قبل أي تحديث لإصدار أحدث.
رابط الأداة: https://github.com/NVIDIA/SkillSpector

## تحديث مهارة

عند تحديث أي مهارة: ثبّت الـ commit الجديد هنا، وأعد فحص رأس SKILL.md،
وحدّث تاريخ المراجعة. لا تستورد نسخة `main` غير المثبتة أبداً.
