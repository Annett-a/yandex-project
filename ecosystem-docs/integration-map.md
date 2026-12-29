# Карта интеграций экосистемы

**[Открыть интерактивную карту интеграций](https://integration-map.aylina-fedorova.workers.dev)** — кликабельная схема 4 продуктов, 6 OpenAPI-контрактов и пошаговый сценарий защиты (шаги 1–10).

Документ фиксирует межсервисное взаимодействие четырех продуктов экосистемы: зоны ответственности, потоки бизнес-данных, все HTTP-операции из 6 OpenAPI-контрактов, сквозной сценарий защиты и общие технические договоренности.

---

## 1. Сервисы и зоны ответственности

| Код | Продукт | Владелец данных (Source of Truth) | Контракты |
| :--- | :--- | :--- | :--- |
| **KC** | Keycloak (`realm: education`)  | Аутентификация (Authorization Code + PKCE, клиент `account-frontend`), пользовательские JWT и сервисные токены (Client Credentials Flow) | Используется всеми сервисами |
| **К1** | Мероприятия |  Мероприятия, регистрации, лист ожидания, QR-отметки на входе, итоговая посещаемость (`ATTENDED` / `NO_SHOW`) | `events-account.yaml`, `events-courses.yaml`, `events-practice.yaml` |
| **К2** | Проектный практикум | Практикумы, связь `selectionId ↔ practicumId`, команды, менторы, встречи, дедлайны, оценки, статус зачисления | `practice-account.yaml`, `practice-courses.yaml`, `events-practice.yaml` |
| **К3** | Курсы и отборы | Курсы, главы, уроки, отборы, этапы, настраиваемые анкеты, баллы, ручной допуск и итоги отбора | `courses-account.yaml`, `events-courses.yaml`, `practice-courses.yaml` |
| **К4** | Единый аккаунт и кабинет | `userId` (`UUID v4`), глобальные и продуктовые роли, профили, центр уведомлений, единый календарь, сводка кабинета и общая шапка | `events-account.yaml`, `practice-account.yaml`, `courses-account.yaml` |

---

## 2. Обзорная карта потоков бизнес-данных

Высокоуровневое распределение данных между 4 продуктами и контуром Keycloak

<img width="3600" height="2480" alt="overview-map" src="https://github.com/user-attachments/assets/1882e092-bbd1-4655-b0eb-efc26fd416ab" />


---

## 3. Полная схема контрактов и HTTP-вызовов

<img width="3600" height="2480" alt="full-map" src="https://github.com/user-attachments/assets/43f54ecb-9ae6-46a3-b012-17b76bc7ee67" />

---

## 4. Реестр контрактов

| № | Пара | Файл контракта |
| :--- | :--- | :--- |
| **1** | К1 ↔ К4 | [`contracts/events-account.yaml`](../contracts/events-account.yaml) |
| **2** | К2 ↔ К4 | [`contracts/practice-account.yaml`](../contracts/practice-account.yaml) |
| **3** | К3 ↔ К4 | [`contracts/courses-account.yaml`](../contracts/courses-account.yaml) |
| **4** | К1 ↔ К3 | [`contracts/events-courses.yaml`](../contracts/events-courses.yaml) | 
| **5** | К2 ↔ К3 | [`contracts/practice-courses.yaml`](../contracts/practice-courses.yaml) |
| **6** | К1 ↔ К2 | [`contracts/events-practice.yaml`](../contracts/events-practice.yaml) | 

---

## 5. Сквозной сценарий

Полный путь участника от регистрации в системе до получения оценки в практикуме и отображения сводки в личном кабинете через все 4 сервиса и 6 контрактов.

| Шаг | Этап сценария | Участники | Ключевые вызовы (префикс `/api/v1`) |
| :---: | :--- | :--- | :--- |
| **1** | Регистрация и вход в кабинет | Студент → KC → К4 | Keycloak: Authorization Code + PKCE (`account-frontend`); создание профиля и `userId` (`UUID v4`) в К4 |
| **2** | Запись на День открытых дверей | Студент → К1 → К4 | `GET /profiles/{userId}`, `POST /notifications`, `POST /calendar/events` (`source=events`) |
| **3** | Отметка на входе по QR | Студент → К1 | Внутренняя операция К1: `attendanceStatus = ATTENDED` |
| **4** | Заявка на отбор, анкета и тест | Студент → К3 → К4 | `GET /profiles/{userId}`, `POST /notifications`, `POST /calendar/events` (`source=courses`) |
| **5** | Очный этап: волна, приглашение и явка | К3 → К1 → К4 | `POST /integrations/courses/events` (`INVITE_ONLY`), `POST .../invitations`, уведомление и календарь от К1 в К4, `GET .../attendance` |
| **6** | Итоги отбора и передача в практикум | К3 → К4, К3 → К2 | `POST /notifications` (`source=courses`), `POST /integrations/courses/selections/{selectionId}/participants` |
| **7** | Сборка команд и статус зачисления | К2 → К4, К2 → К3 | `GET /profiles/search`, `POST /profiles/batch`, `POST /integrations/practice/selections/{selectionId}/enrollment-status` (`ACCEPTED`), уведомления и календарь (`source=practice`) |
| **8** | Защита этапа и учет посещаемости | К2 → К1 → К4 | `POST /integrations/practice/events` (`DEFENSE`), `POST .../invitations` (`groupName`), уведомление и календарь от К1 в К4, `GET .../attendance` |
| **9** | Оценка ментора с учетом явки | К2 → К4 | `POST /notifications` (`source=practice`) |
| **10** | Полная сводка в личном кабинете | К4 → К1, К2, К3 | `GET /users/{userId}/events/summary`, `GET /users/{userId}/practice/summary`, `GET /users/{userId}/courses/summary` |

---
## 6. Общие технические договоренности

Единые форматы данных, обработка ошибок (RFC 9457), пагинация, идемпотентность, таймауты описаны в [`docs/01-common-agreements.md`](./01-common-agreements.md).

