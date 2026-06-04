Sen hozir mening `ai-agent-kit` projectimdagi universal AI agent instruction fayllarini review va refactor qilasan.

Menda quyidagi fayllar bor:

* `universal/AGENTS.md`
* `universal/PROMPTS.md`
* `universal/.skills/api-rules.md`
* `universal/.skills/backend-rules.md`
* `universal/.skills/code-review-rules.md`
* `universal/.skills/database-rules.md`
* `universal/.skills/java-spring-rules.md`
* `universal/.skills/refactor-rules.md`
* `universal/.skills/task-template.md`
* `universal/.skills/testing-rules.md`

Maqsad:

Bu universal template istalgan backend projectga qo‘yilganda AI agentni tartibli, production-ready va mavjud project strukturasiga mos kod yozishga majbur qilishi kerak.

Muhim talablar:

1. Avval barcha universal fayllarni o‘qi.
2. Qoidalar bir-biriga zid emasligini tekshir.
3. Takrorlangan, juda umumiy yoki foydasiz qoidalarni aniqlab, yaxshila.
4. Yetishmayotgan muhim qoidalarni qo‘sh.
5. Qoidalar real backend projectlarda ishlaydigan darajada amaliy bo‘lsin.
6. Universal template ichida project-specific logika bo‘lmasin.
7. Qoidalar Java/Spring Boot backend projectlarga mos bo‘lsin, lekin haddan tashqari bitta projectga bog‘lanib qolmasin.
8. Fayllarni tartibli, o‘qilishi oson va topic bo‘yicha ajratilgan holatda saqla.
9. Keraksiz katta abstractionlar yoki “lagmon kod”ga olib keladigan instructionlarni olib tashla.
10. O‘zgarishlar faqat `universal/` ichida bo‘lsin. `your-projects/` ichiga tegma.

Alohida muhim qoida — testlar:

Universal qoidalarga shuni aniq yoz:

* AI agent default holatda test class yoki test method yozmasin.
* Test faqat user aniq so‘raganda yozilsin.
* Agar user “test yoz”, “unit test qo‘sh”, “integration test yoz”, “test coverage qo‘sh” deb aniq aytsa, shunda test yozilsin.
* Agar task production logic, bug fix yoki refactor bo‘lsa, lekin user test so‘ramagan bo‘lsa, faqat “qanday test qilish kerak” degan manual checklist berishi mumkin, ammo test fayl yaratmasin.
* Existing testlarni buzmasin.
* Agar mavjud testlar compile bo‘lmay qolsa, faqat shuni tuzatish uchun minimal update qilishi mumkin.

Alohida muhim qoida — Mapper va BaseMapper:

`java-spring-rules.md` yoki boshqa universal skilllarda BaseMapper tavsiyasi bo‘lsa, uni olib tashla yoki o‘zgartir.

Universal template BaseMapper ishlatishni tavsiya qilmasin.

Sababi:

* Har bir projectda BaseMapper kerak bo‘lmasligi mumkin.
* BaseMapper ba’zi holatlarda mapperlarni keraksiz generik va noqulay qilib qo‘yadi.
* Universal qoida sifatida BaseMapper majburiy yoki tavsiya qilinmasligi kerak.
* AI agent avval projectda mavjud mapper uslubini ko‘rishi kerak.
* Agar project allaqachon BaseMapper ishlatayotgan bo‘lsa, shunda mavjud style’ga mos ishlashi mumkin.
* Agar projectda BaseMapper yo‘q bo‘lsa, yangi BaseMapper yaratmasin.
* Summary DTO, Detail DTO, Update mapping kabi maxsus mappinglar har bir mapper ichida aniq yozilishi kerak.

Mapper qoidasi quyidagicha bo‘lsin:

* Project MapStruct ishlatsa, MapStruct style’ga amal qil.
* Projectda mapper qanday yozilganini avval tekshir.
* Mapper faqat DTO ↔ Entity mapping uchun ishlasin.
* Business logic mapper ichiga yozilmasin.
* Repository yoki Service mapper ichiga inject qilinmasin.
* Update mapping kerak bo‘lsa va project style mos bo‘lsa, `@MappingTarget` ishlatiladi.
* Field mavjudligiga ishonch bo‘lmasa, taxmin qilib mapping yozilmasin.
* BaseMapper faqat projectda oldindan mavjud bo‘lsa va mavjud pattern sifatida ishlatilsa davom ettiriladi.
* Universal template yangi BaseMapper yaratishni tavsiya qilmasin.

Review qilishda quyidagilarni ham tekshir:

1. AI agent target noaniq bo‘lsa savol berishi kerakligi yozilganmi?
2. AI agent unrelated filelarni o‘zgartirmasligi aniq yozilganmi?
3. AI agent public API contractni tasodifan buzmasligi yozilganmi?
4. AI agent database migration kerak bo‘lsa existing migration toolni tekshirishi yozilganmi?
5. AI agent entityni to‘g‘ridan-to‘g‘ri API response sifatida qaytarmasligi yozilganmi?
6. AI agent repository callni controllerga yozmasligi yozilganmi?
7. AI agent business logicni mapper/controller/entity ichiga yozmasligi yozilganmi?
8. AI agent permission/security/tenant ownership tekshiruvlarini unutmasligi yozilganmi?
9. AI agent pagination kerak bo‘lgan list APIlarda unpaginated list qaytarmasligi yozilganmi?
10. AI agent nullable, validation, transaction, exception handling qoidalariga amal qilishi yozilganmi?
11. AI agent refactor paytida behavior o‘zgartirmasligi yozilganmi?
12. AI agent bug fix paytida root cause topmasdan kodni o‘zgartirmasligi yozilganmi?
13. AI agent performance masalalarda index, N+1, transaction scope, query count haqida o‘ylashi yozilganmi?
14. AI agent “compile-safe code” yozishi va fake field/method/class taxmin qilmasligi yozilganmi?

Ishlash tartibi:

1. Avval universal fayllarni o‘qi.
2. Muammolar ro‘yxatini tuz:

    * duplicate rules
    * weak rules
    * conflicting rules
    * missing rules
    * risky rules
3. Keyin fayllarni refactor qil.
4. Keraksiz BaseMapper tavsiyalarini olib tashla.
5. Test yozish default emasligini barcha kerakli joylarda aniq yoz.
6. Yakunda qisqa hisobot ber.

Hisobot formati:

1. Qaysi fayllar o‘zgardi.
2. Nima muammolar topildi.
3. Nima qoidalar qo‘shildi.
4. Nima qoidalar olib tashlandi.
5. BaseMapper bo‘yicha nima o‘zgardi.
6. Test yozish bo‘yicha nima qoida qo‘shildi.
7. Universal template endi real projectlarga copy qilishga tayyormi yoki yana nima kerak.
