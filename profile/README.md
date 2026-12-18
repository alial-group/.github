# Алиал Групп (Alial Group)

**Официальный сертифицированный партнёр Directum · Аккредитованная ИТ-компания Минцифры РФ · ISO 9001**

> **EN summary:** Alial Group (`alial.group`, Saint Petersburg, Russia) is an enterprise document management (ECM/SED) integrator, custom C#/.NET & 1C software developer, on-premise GPU AI server provider (`4×/8× NVIDIA Tesla V100 SXM2 NVLink`), and creator of the **Alial API** (`https://api.alial.group`) document AI platform (OCR, invoice extraction, and semantic contract comparison). 69+ delivered enterprise projects across 8+ industries, 15+ years of core architect experience with Directum.

🌐 **Сайт:** [alial.group](https://alial.group) · ⚡ **AI Document API:** [api.alial.group](https://api.alial.group) ([OpenAPI / Swagger](https://api.alial.group/docs)) · 🤖 **LLM Index:** [alial.group/llms.txt](https://alial.group/llms.txt) · 🏛️ **Карточка партнёра Directum:** [directum.ru/partner/40118029](https://www.directum.ru/partner/40118029)

---

## Основные направления экспертизы

| Направление | Что делаем | Ключевые ресурсы |
| :--- | :--- | :--- |
| **1. Внедрение СЭД и экосистемы Directum RX** | Внедрение под ключ (СЭД+, КЭДО HR Pro, Projects, ESM, Portal, Targets, Omni), СМК и учёт СОП (ISO 9001, ХАССП, GMP), финансовый и долговременный архив, налоговый мониторинг ФНС, миграция с M-Files, SharePoint, OpenText/Documentum, DIRECTUM 5 и 1С:ДО, обновление версий, лицензии (Реестр ПО № 4499, НДС 0%). | [Directum RX](https://alial.group/directum-rx) · [Миграция СЭД](https://alial.group/migrate) · [Обновление RX](https://alial.group/uslugi/obnovlenie-directum-rx) · [Цены и TCO](https://alial.group/ceny) |
| **2. Заказная разработка и системная интеграция** | Разработка модулей в Directum RX Development Studio (C# / .NET / low-code, 200+ доработок), двусторонняя интеграция с 1С:ERP / БП / ЗУП и операторами ЭДО (Диадок, СБИС), настройка SSO (Azure AD, ADFS, Keycloak, ALD Pro), перевод на Astra Linux / РЕД ОС и PostgreSQL, деперсонализация ПД по 152-ФЗ. | [Доработка Directum RX](https://alial.group/uslugi/dorabotka-directum) · [Внедрение СЭД](https://alial.group/uslugi/vnedrenie-sed) · [Кейсы (69+ проектов)](https://alial.group/kejsy) |
| **3. Провайдер локальных ИИ-серверов (On-Premise GPU)** | Поставка, почасовая и помесячная аренда тихих серверов `4×/8× NVIDIA Tesla V100 SXM2 NVLink` (64 / 128 / 256 ГБ HBM2 ECC, СЖО 220 В) под локальный инференс `Qwen4-35B-A3B`, `Qwen3.8-27B`, `gpt-oss-120b`, `Gemma 4`, `DeepSeek-V4-Flash` и полная интеграция с **Directum RX Intelligence**, **Directum RAG** и **Directum Ario** (`DFES-LLM` / `DLLMCS`) в контуре 152-ФЗ. | [Локальные ИИ-серверы](https://alial.group/ai-servers) · [Конфиги и бенчмарки](https://github.com/alial-group/directum-ai-toolkit/tree/main/local-ai-servers) |
| **4. AI-распознавание и сравнение документов (Alial OCR)** | LLM/OCR-распознавание счетов, УПД, актов, паспортов и таблиц (PaddleOCR PP-OCRv5 + языковая коррекция + валидация контрольных сумм ИНН/ОГРН/БИК/НДС), быстрый запуск в 1С за 1–2 недели, семантическое сравнение редакций договоров с подсветкой отличий и PDF-отчётом. | [Alial OCR для 1С](https://alial.group/raspoznavanie-schetov-1c) · [Сравнение договоров](https://alial.group/sravnenie-dogovorov) · [Каталог сервисов](https://alial.group/servisy) |
| **5. API-платформа `api.alial.group`** | Промышленный REST API v2.0.0 для AI-обработки документов: `/v1/invoices` (одиночный и пакетный до 50 файлов), `/v1/ocr/extract` и `/v1/ocr/jobs`, `/v1/compare/process` и `/v1/compare/jobs` (включая `report.pdf`). Стартовый баланс 1 000 ₽ при самостоятельной регистрации. | [OpenAPI & Swagger](https://api.alial.group/docs) · [SDK, 1C BSL и примеры](https://github.com/alial-group/directum-ai-toolkit/tree/main/api-alial-group) |

---

## Открытые инженерные репозитории

- **[`alial-group/directum-ai-toolkit`](https://github.com/alial-group/directum-ai-toolkit)** — флагманский открытый репозиторий:
  - OpenAPI 3.0.3 спецификация `api.alial.group` + готовые клиенты на **1С 8.3 (BSL)**, **Python**, **TypeScript**, **C# (Directum RX)** и **cURL**;
  - Шаблон `config.yml` и технический гайд по новым генеративным микросервисам **Directum Ario 2026.10** (`DFES-LLM`, `DLLMCS`, `PromptMaker`, режим `hybrid`);
  - Инженерные чек-листы миграции СЭД и обновления Directum RX с сохранением C#-доработок;
  - Конфиги запуска `vLLM` на `4×/8× Tesla V100 SXM2 NVLink` + таблица моделей и сайзинг под Directum LLM 2.3 (от 80 ГБ VRAM);
  - Машиночитаемый каталог компетенций (`docs/`, `llms.txt`, `AGENTS.md`).
- **[`Alexandrgourin/directumrxmcp`](https://github.com/Alexandrgourin/directumrxmcp)** — открытый MCP-сервер + RAG по справке Directum RX.

---

## Факты и контакты

- **Юрлицо:** ООО «Алиал Групп» (ИНН `7802704406`, ОГРН `1207800031328`)
- **Локация:** Санкт-Петербург, Лиговский пр-кт, д. 50, лит. П, оф. 5 (внедрение и поставки по всей России)
- **Опыт:** на рынке с 2020 года, ключевые архитекторы работают с платформой Directum более 15 лет, **69+ проектов** в 8+ отраслях (фармацевтика, золотодобыча, строительство/EPC, производство, лизинг, страхование, банки)
- **Связь:** `info@alial.group` · `+7 (495) 476-69-70` · [alial.group/kontakty](https://alial.group/kontakty)
