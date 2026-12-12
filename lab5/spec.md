# spec.md — Лабораторна 5: компонентна модель міської бібліотеки

## Намір

Показати, з яких компонентів складається система, які інтерфейси вони надають і використовують, де проходить межа системи й з чим вона інтегрується. Діаграма: `docs/components.puml` (джерело), `docs/components.png` і `docs/components.svg` (рендер).

| Попередня модель | Що бере компонентна модель                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| lab1, дані       | сутності PUBLISHER, AUTHOR, GENRE, BOOK, BOOK_COPY, READER, LOAN                                                                     |
| lab2, вимоги     | REQ-01…REQ-10, сценарії S-01…S-07, S-09                                                                                              |
| lab3, взаємодія  | LoanController, LoanService, три репозиторії, назви викликів                                                                         |
| lab4, процес     | сповіщення читача: `NotifyLoanIssued`, 3 спроби, таймер 10 с, видача не скасовується (ADR-0002, REQ-11/12 лише запропоновані в lab4) |

## Межа системи

Всередині: UI, API, Services, Data Access, Library DB. Поза межею: актори (Бібліотекар, Читач) і зовнішня система Notification Service. До БД лише через Data Access.

## Компоненти

| Шар         | Компоненти                                                           | Відповідальність                                                                                                                                                     | Трасується до                     |
| ----------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| UI          | Librarian UI, Reader UI                                              | форми видачі, повернення, звіту, пошуку, власних видач                                                                                                               | UC-1, 2, 3, 8, 9; S-01…S-07, S-09 |
| API         | LoanController, CatalogController, ReportController                  | приймають запити й передають сервісам                                                                                                                                | lab3; REQ-01, 02, 05, 07, 09      |
| Services    | LoanService, CatalogService, OverdueService, NotificationGateway     | перевірки, `due_at = +14 днів`, транзакція Loan + `updateStatus`, пошук, прострочені видачі, адаптер до Notification Service (3 спроби, таймер 10 с, журнал невдачі) | lab3; REQ-02…05, 07, 08, 10; lab4 |
| Data Access | ReaderRepository, BookCopyRepository, LoanRepository, BookRepository | доступ до READER, BOOK_COPY, LOAN, BOOK                                                                                                                              | lab1, lab3                        |
| БД          | Library DB                                                           | усі сутності lab1                                                                                                                                                    | lab1                              |

## Зовнішня інтеграція

Notification Service (email): required-інтерфейс `INotificationApi` у NotificationGateway. Відповіді: `NotificationAccepted`, `NotificationRejected(reason)` або тиша (таймаут). Джерело: lab4, S-05.

## Інтерфейси

Позначка **нове** означає, що назви в попередніх моделях немає.

- **API:** `ILoanApi` (`issueCopy(readerId, copyId)` lab3; `registerReturn(loanId)`, `getReaderLoans(readerId)` нове), `ICatalogApi` (`searchBooks(title)` нове), `IReportApi` (`getOverdueReport()` нове). Споживачі: Librarian UI, Reader UI (звіт лише Librarian UI).
- **Services:** `ILoanService` (`createLoan(readerId, copyId)` lab3; `registerReturn`, `listLoansByReader` нове), `ICatalogService` (`searchByTitle(title)` нове), `IOverdueService` (`findOverdue()` нове), `INotifier` (`notifyLoanIssued(email, loanId, dueAt)` lab4; `notifyOverdue(...)` нове; provider NotificationGateway, споживачі LoanService і OverdueService).
- **Data Access:** `IReaderRepo` (`findById`), `ICopyRepo` (`findById`, `updateStatus`), `ILoanRepo` (`save` lab3; `findById`, `findByReaderId`, `findOverdue(date)`, `update` нове), `IBookRepo` (`findByTitle`, `findById` нове), `SQL` (Library DB).
- **Зовнішній:** `INotificationApi` (`NotifyLoanIssued(email, loan_id, due_at)` lab4; `NotifyOverdue(...)` нове).

## Правила залежностей

UI → API → Services → Data Access → БД; шари не пропускаються. До Notification Service звертається лише NotificationGateway.

## Out of scope

- Payment: штрафи (Fine) виключено ще в lab1 і lab2.
- SMS: у вимогах і процесі лише email.
- OAuth/Identity: вимог до автентифікації в lab1–lab4 немає.
- External API (зовнішній каталог): у вимогах немає.
- Email-провайдер за Notification Service: внутрішня справа зовнішньої системи.

## Відкриті питання

1. Ідентифікація читача (S-06): моделей автентифікації немає, Reader UI передає `readerId`.
2. AUTHOR, PUBLISHER, GENRE: жоден сценарій не звертається до них напряму; вони лише в Library DB.

## Критерії прийняття

1. Кожен компонент трасується до сутності lab1, REQ або сценарію lab2, учасника lab3 або кроку процесу lab4.
2. Кожен сценарій S-01…S-07, S-09 проходить ланцюгом компонентів від UI до БД.
3. Межу системи позначено, Notification Service розташований поза нею.
4. Кожен інтерфейс має одного provider і щонайменше одного споживача.
5. Залежності йдуть лише за правилами шарів.
6. Назви lab3 (`LoanController`, `LoanService`, `issueCopy`, `createLoan`, `findById`, `save`, `updateStatus`) збігаються з діаграмою.
7. Кожна зовнішня інтеграція має required-інтерфейс і причину в попередніх моделях.
8. Діаграма є текстом (`.puml`) і рендером (`.png`, `.svg`).
9. Інтерфейси пошуку (`ICatalogApi`, `ICatalogService`) приймають `title`, `isbn` або `full_name` автора (REQ-01); кожна сутність lab1, потрібна цій вимозі (BOOK, AUTHOR), має репозиторій у Data Access і provided-інтерфейс.
10. Кожна вимога, що запускається часом (REQ-06, REQ-08), має компонент-ініціатор, не залежний від дії користувача; компонент є на діаграмі й у таблиці модулів, а потрібні йому операції є в `INotifier`.
11. Виклики `INotifier` від LoanService не блокують відповідь бібліотекарю; залежність позначена `<<async>>`, повтори й таймер виконує NotificationGateway.
