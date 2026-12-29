# Курсы и отборы — команда 3 (проектный практикум ИТИС КФУ 2026/27)

Аналитическая и проектная документация сервиса **«Курсы и отборы»** (продукт № 3 экосистемы Т-Образования: «Мероприятия», «Проектный практикум», «Курсы и отборы», «Единый аккаунт и кабинет»).

**Актуальность:** 29 декабря 2026 года (Этап 1 завершен, перерыв до 07.02.2027, старт Этапа 2 — 08.02.2027).

---

## С чего начать чтение

Если ты впервые открыл этот репозиторий, читай файлы строго в этом порядке:

1. [AGENTS.md](AGENTS.md) — роли команды, текущий статус всех артефактов на 29.12.2026, правила ведения документации и ссылки.
2. [DOMAIN_NOTES.md](DOMAIN_NOTES.md) — правила предметной области и все решения заказчика (включая 10 ответов и уточнения от 18.12 по К4).
3. [docs/requirements-stage1.md](docs/requirements-stage1.md) — чистовой документ требований Этапа 1 (глоссарий, матрицы прав, `BR-01..BR-21`, `FR-01..FR-20`, `NFR-01..NFR-04`, критерии приемки, 4 схемы).
4. [contracts/](contracts/) — 3 согласованных межсервисных OpenAPI 3.1.0 контракта версии `0.3.0`.
5. [protocols/](protocols/) — протоколы интеграционных встреч с командами 1, 2 и 4.
6. [CONTEXT_HANDOFF.md](CONTEXT_HANDOFF.md) — все внешние ссылки (Google Docs, Figma, кастдев, Google Диск, GitHub) и список задач на старт Этапа 2.

---

## Карта файлов

### Актуальные материалы проекта

- [AGENTS.md](AGENTS.md) — обзор проекта, роли, статусы, правила работы.
- [DOMAIN_NOTES.md](DOMAIN_NOTES.md) — полная бизнес-логика и решения заказчика.
- [CONTEXT_HANDOFF.md](CONTEXT_HANDOFF.md) — внешние ссылки, открытые технические замечания и план Этапа 2.
- [docs/requirements-stage1.md](docs/requirements-stage1.md) — финальные требования Этапа 1.
- [contracts/courses-events.yaml](contracts/courses-events.yaml) — контракт `3 <-> 1` («Мероприятия», `0.3.0`).
- [contracts/courses-practicum.yaml](contracts/courses-practicum.yaml) — контракт `3 <-> 2` («Проектный практикум», `0.3.0`).
- [contracts/courses-account.yaml](contracts/courses-account.yaml) — контракт `3 <-> 4` («Единый аккаунт и кабинет», `0.3.0`).
- [protocols/protocol-courses-events-2026-12-10.md](protocols/protocol-courses-events-2026-12-10.md) — протокол `3 <-> 1` от 10.12.2026.
- [protocols/protocol-courses-practice-2026-12-12.md](protocols/protocol-courses-practice-2026-12-12.md) — протокол `3 <-> 2` от 12.12.2026.
- [protocols/protocol-courses-account-2026-12-16.md](protocols/protocol-courses-account-2026-12-16.md) — финализированный протокол `3 <-> 4` от 16.12.2026.
- [schemes/](schemes/) — 4 диаграммы (`.drawio` + `.png`):
  - `01_selection_process` — заявка, анкета и допуск к этапу;
  - `02_onsite_stage` — очный этап, волны, явка и двойная/тройная анонимная проверка;
  - `03_course_assignment` — сдача и ручная проверка задания на курсе с доработкой;
  - `04_ecosystem_integrations` — потоки данных К3 с К1, К2 и К4.
- [ecosystem-docs/](ecosystem-docs/) — локальные копии общих договоренностей (`common-agreements.md`), карты интеграций (`integration-map.md`) и примеров протоколов (`other-protocols.md`).
- [Практикум_2026_27_Требования_к_проекту_для_студентов (1).pdf](Практикум_2026_27_Требования_к_проекту_для_студентов%20(1).pdf) — официальная постановка задачи практикума.

### Архивные черновики и исходники (только для истории)

- `МОЙ (4).docx`, `МОЙ (5).docx`, `МОЙ (6).docx`, `Требования_Курсы_и_отборы_v1.docx` — ранние редакции документа требований.
- `Вопросы к Ильназу по «Курсам и отборам» (2) (1).docx`, `Протокол_Курсы_и_отборы_23-11-2026 (1).docx` — исходный список вопросов и протокол первой встречи с заказчиком от 23.11.2026.
- `план.docx`, `Прототип_Курсы_и_отборы.html` — черновой план и ранний HTML-прототип интерфейса от дизайнера.
- `protocols/protocol-courses-account-2026-12-09-draft.md` — черновик протокола `3 <-> 4` (заменен на `2026-12-16`).

---

## Связанные репозитории

Сами репозитории кода и общей документации экосистемы не копируются внутрь этого репозитория (папка `repos/` добавлена в `.gitignore`). Чтобы подтянуть их рядом для локальной работы:

```bash
mkdir -p repos
git clone https://github.com/T-Bank-ITIS-Practice-2026-2027/ecosystem-docs.git repos/ecosystem-docs
git clone https://github.com/T-Bank-ITIS-Practice-2026-2027/backend_team3.git repos/backend_team3
git clone https://github.com/T-Bank-ITIS-Practice-2026-2027/frontend-team3.git repos/frontend-team3
```
