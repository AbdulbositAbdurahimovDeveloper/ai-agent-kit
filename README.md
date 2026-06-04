# AI Agent Kit

Bu repository AI agentlar uchun qayta ishlatiladigan instruction, skill va project-specific qoidalarni saqlash uchun yaratilgan.

Maqsad: har xil projectlarda AI agent kod yozganda, refactor qilganda yoki analiz qilganda bir xil standartga amal qilsin.

Ya’ni AI agent:

* project strukturani tushunsin
* keraksiz “lagmon kod” yozmasin
* mavjud arxitekturaga mos ishlasin
* `universal/` templatega tasodifan tegmasin
* faqat so‘ralgan project papkasida o‘zgarish qilsin
* noaniq bo‘lsa, oldin savol bersin

---

## Repository strukturasi

```text
ai-agent-kit/
├── universal/
│   ├── AGENTS.md
│   └── .skills/
│       ├── api-rules.md
│       ├── backend-rules.md
│       ├── code-review-rules.md
│       ├── database-rules.md
│       ├── java-spring-rules.md
│       ├── refactor-rules.md
│       ├── task-template.md
│       └── testing-rules.md
│
├── your-projects/
│   └── hr-erp-backend/
│       ├── AGENTS.md
│       └── .skills/
│
├── AGENTS.md
└── README.md
```

---

## Papkalar vazifasi

### `universal/`

Bu asosiy universal template.

Bu papka ichidagi `AGENTS.md` va `.skills/` har qanday project uchun boshlang‘ich qoidalar sifatida ishlatiladi.

Bu papkaga faqat umumiy qoida qo‘shmoqchi bo‘lsangiz tegiladi.

Masalan:

* hamma projectlarda ishlatiladigan backend qoidalar
* Java Spring Boot qoidalar
* database qoidalar
* code review qoidalar
* refactor qoidalar
* testing qoidalar

Muhim: `universal/` ichiga project-specific logika yozilmaydi.

---

### `your-projects/`

Bu papkada har bir project uchun alohida moslashtirilgan agent qoidalari saqlanadi.

Masalan:

```text
your-projects/hr-erp-backend/
```

Bu papka `universal/` dan copy qilingan bo‘ladi, keyin projectga moslab o‘zgartiriladi.

Masalan HR ERP project uchun:

* project hierarchy
* entity relationlar
* deprecated service/modulelar
* mavjud mapper style
* mavjud exception style
* project-specific forbidden changes

shu yerga yoziladi.

---

### Rootdagi `AGENTS.md`

Bu fayl `ai-agent-kit` repositoryning o‘zi uchun qoida.

Ya’ni AI agent ushbu repositoryni refactor qilayotganda yoki yangi skill qo‘shayotganda shu faylni o‘qishi kerak.

Asosiy qoidalar:

* `universal/` ichiga faqat aniq so‘ralsa tegish
* project-specific o‘zgarishlarni faqat `your-projects/<project-name>/` ichida qilish
* noaniq target bo‘lsa, oldin so‘rash
* bir project uchun qilingan o‘zgarishni boshqa projectga aralashtirmaslik

---

## Yangi project uchun template yaratish

Masalan yangi project nomi:

```text
debtly
```

Avval `universal/` dan project-specific copy qilinadi:

```bash
cd ~/IdeaProjects/ai-agent-kit

mkdir -p your-projects/debtly

cp universal/AGENTS.md your-projects/debtly/
cp -r universal/.skills your-projects/debtly/
```

Natija:

```text
your-projects/debtly/
├── AGENTS.md
└── .skills/
    ├── api-rules.md
    ├── backend-rules.md
    ├── code-review-rules.md
    ├── database-rules.md
    ├── java-spring-rules.md
    ├── refactor-rules.md
    ├── task-template.md
    └── testing-rules.md
```

Keyin shu projectga mos qoida qo‘shiladi:

```bash
nano your-projects/debtly/.skills/project-specific-rules.md
```

---

## Project-specific qoida namunasi

Masalan `debtly` uchun:

```md
# Project Specific Rules

- This project is Debtly.
- Follow the existing package structure.
- Do not change existing API contracts unless explicitly requested.
- Use existing exception handling style.
- Use existing DTO, mapper, service, and repository patterns.
- Do not modify unrelated modules.
- Do not touch deprecated code unless explicitly requested.
```

---

## Tayyor qoidalarni real projectga ko‘chirish

Masalan real project joylashuvi:

```text
~/IdeaProjects/startups/debt/debtly
```

Tayyor qoidalarni project rootiga copy qilish:

```bash
cp ~/IdeaProjects/ai-agent-kit/your-projects/debtly/AGENTS.md ~/IdeaProjects/startups/debt/debtly/
cp -r ~/IdeaProjects/ai-agent-kit/your-projects/debtly/.skills ~/IdeaProjects/startups/debt/debtly/
```

Natija:

```text
debtly/
├── AGENTS.md
├── .skills/
├── src/
├── pom.xml
└── README.md
```

Shundan keyin AI agentga project ichida task berganda:

```text
Before doing this task, read AGENTS.md and all relevant files from .skills directory.
```

deb yoziladi.

---

## Universal va project-specific farqi

### Universal qoidalar

`universal/` ichida saqlanadi.

Bular ko‘p projectlarda ishlatiladigan umumiy qoidalar.

Misollar:

```text
backend-rules.md
java-spring-rules.md
database-rules.md
code-review-rules.md
refactor-rules.md
testing-rules.md
```

---

### Project-specific qoidalar

`your-projects/<project-name>/` ichida saqlanadi.

Bular faqat bitta projectga tegishli bo‘ladi.

Misollar:

```text
project-specific-rules.md
hr-erp-rules.md
debtly-rules.md
deployment-rules.md
legacy-module-rules.md
```

---

## Yangi skill qanday yaratiladi?

Skill — bu `.skills/` ichidagi alohida Markdown fayl.

Masalan:

```text
.skills/security-rules.md
```

Yangi skill qachon kerak bo‘ladi?

Agar bir mavzu ko‘p ishlatilsa va uni alohida qoida sifatida saqlash kerak bo‘lsa.

Masalan:

```text
security-rules.md
liquibase-rules.md
mapstruct-rules.md
rabbitmq-rules.md
redis-rules.md
performance-rules.md
deployment-rules.md
```

---

## Yaxshi skill yozish qoidasi

Yomon:

```text
Write good code.
```

Yaxshi:

```text
Do not put repository calls inside controllers. Controllers must validate request DTOs and call service methods only.
```

Yomon:

```text
Use database properly.
```

Yaxshi:

```text
For PostgreSQL filter APIs, check whether searchable and filterable columns need indexes before adding heavy query logic.
```

Skill fayllar qisqa, aniq va amaliy bo‘lishi kerak.

---

## AI agent bilan ishlash prompti

Projectda task berishdan oldin quyidagi promptni ishlatish tavsiya qilinadi:

```text
Before doing this task:

1. Read AGENTS.md.
2. Read all relevant files from .skills directory.
3. Inspect the existing project structure.
4. Find similar existing implementations.
5. Follow the existing code style.
6. Do not guess fields, relations, methods, or business rules.
7. Do not change unrelated files.
8. Implement only the requested task.
9. Review your changes using .skills/code-review-rules.md.

Task:
[bu yerga task yoziladi]
```

---

## AI Agent Kit ichida o‘zgarish qilish prompti

Agar ushbu `ai-agent-kit` repository ichida AI agent bilan ishlayotgan bo‘lsangiz, prompt aniq target bilan berilishi kerak.

Masalan:

```text
Faqat your-projects/hr-erp-backend ichidagi AGENTS.md va .skills fayllarni HR ERP projectimga moslab refactor qil. universal ichiga tegma.
```

Yoki:

```text
universal/.skills ichiga yangi liquibase-rules.md skill qo‘sh. Bu qoida hamma Java Spring Boot projectlar uchun ishlatiladi.
```

---

## Muhim xavfsizlik qoidasi

Agar target papka noaniq bo‘lsa, AI agent o‘zi taxmin qilib o‘zgartirmasligi kerak.

Masalan, user shunday desa:

```text
skilllarni refactor qil
```

AI agent oldin so‘rashi kerak:

```text
Qaysi targetni refactor qilay: universal template yoki your-projects/hr-erp-backend?
```

Bu qoida `universal/` template tasodifan buzilib ketmasligi uchun kerak.

---

## Tavsiya qilingan workflow

1. `universal/` ichida asosiy universal qoidalarni saqlang.
2. Yangi project uchun `your-projects/<project-name>/` yarating.
3. `universal/` dan `AGENTS.md` va `.skills/` ni copy qiling.
4. Projectga mos `.skills/project-specific-rules.md` qo‘shing.
5. Kerak bo‘lsa `AGENTS.md` ni projectga moslab o‘zgartiring.
6. Tayyor bo‘lgach, project-specific template’ni real project rootiga copy qiling.
7. AI agentga task berganda doim `AGENTS.md` va `.skills` fayllarni o‘qishini ayting.

---

## Tez commandlar

### Project-specific template yaratish

```bash
cd ~/IdeaProjects/ai-agent-kit

PROJECT_NAME=debtly

mkdir -p your-projects/$PROJECT_NAME

cp universal/AGENTS.md your-projects/$PROJECT_NAME/
cp -r universal/.skills your-projects/$PROJECT_NAME/
```

---

### Project-specific template’ni real projectga copy qilish

```bash
PROJECT_NAME=debtly
REAL_PROJECT_PATH=~/IdeaProjects/startups/debt/debtly

cp ~/IdeaProjects/ai-agent-kit/your-projects/$PROJECT_NAME/AGENTS.md $REAL_PROJECT_PATH/
cp -r ~/IdeaProjects/ai-agent-kit/your-projects/$PROJECT_NAME/.skills $REAL_PROJECT_PATH/
```

---

## Eslatma

`AGENTS.md` fayllarini inglizcha yozish tavsiya qilinadi, chunki AI agentlar instructionlarni ingliz tilida yaxshiroq bajaradi.

`README.md` esa foydalanish uchun hujjat. Shuning uchun bu repositoryda README Uzbek tilida yozilgan.
