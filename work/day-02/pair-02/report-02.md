# День 2 · Как проверить реестр заявок · Пара 2 · 4 курс РПО

## Какие действия вы выполнили и на каких данных?

1. В Google Таблицах настроена таблица «GA4 Analytics Lab — Leads» (лист leads, локаль Russia, часовой пояс Moscow, заголовки A1:I1 от request_id до status, закреплена строка 1, столбец B отформатирован как Дата и время). В I2:I добавлена проверка данных (список new, in_progress, done, rejected с отклонением неверного ввода) и два правила условного форматирования (неполная заявка на A2:I, дубль request_id на A2:A).
2. Создан и развёрнут приёмник Apps Script «Приём заявок GA4» (Web App /exec, исполнение от владельца, доступ Anyone), подключённый к contacts.html и js/script.js репозитория Desai0/ga4-analytics-lab-desai0 (коммит Add Sheets receiver, c90216a, деплой Vercel Ready).
3. На https://ga4-analytics-lab-desai0.vercel.app/contacts.html выполнены проверки пустой формы, прямой отправки без UTM (Имя «Тест», Email «student@example.com», направление «backend») и отправки с UTM ?utm_source=telegram&utm_medium=social&utm_campaign=lesson07 (Имя «Тест», Email «student@example.com», направление «frontend»), а также проверено поступление generate_lead в GA4 Realtime и экспорт leads в CSV.
4. Для раздела очистки данных подготовлен файл leads_clean.csv (9 столбцов, 8 строк REQ-001–REQ-008) по правилам формул leads_cleaning из formulas.txt на выгрузках leads_dirty.csv (5 строк) и leads_dirty_v2.csv (8 строк) с отдельной проверкой структуры заголовков check!A1.

## Как сработали проверки пустой формы и дубля? Какие записи появились и где ошибочные даты?

1. Проверка валидации и дубля: при отправке пустой формы на contacts.html сработало нативное ограничение required (статус пуст, строка в leads не добавлена). В Google Таблицах ввод недопустимого статуса «invalid status» в I2 отклонён правилом проверки данных; правило условного форматирования неполной заявки выделило красным строку при пустом C2 и сняло цвет после заполнения C2:E2; ввод повторного ID в A2:A выделил обе строки оранжевым цветом.
2. Две тестовые записи в leads (без дублирования, два разных UUIDv4 request_id, статус new, в GA4 Realtime — generate_lead: 2 и Key events: 2):
   - Попытка 1 (прямой заход без UTM): request_id = REQ-258022E3-6CA9-4ABA-BA52-07DE5E71518E, created_at = 16.12.2026 7:23:36, direction = backend, utm_source = direct, utm_medium = none, utm_campaign = not_set, status = new.
   - Попытка 2 (переход с UTM Telegram): request_id = REQ-7CDB3363-9DA0-44F7-BCB4-08C0E9C8CB2B, created_at = 16.12.2026 7:24:14, direction = frontend, utm_source = telegram, utm_medium = social, utm_campaign = lesson07, status = new.
3. Очистка выгрузки (leads_clean.csv): после импорта v2 в таблице стало 8 строк заявок (REQ-001–REQ-008) и 9 столбцов; контроль совпал: REQ-006 (Елена / telegram / social / lesson08 / new) и REQ-007 (Максим / vk / social / lesson08 / done). Записи с ошибочной датой (#VALUE! в столбце created_at из-за значения wrong_date): REQ-003 и REQ-008.

## Что подтверждают ваши файлы и что осталось проверить?

Обезличенный снимок leads.png (A1:I3), экспортированный CSV таблицы leads и итоговый файл leads_clean.csv подтверждают, что приёмник Apps Script корректно принимает POST-запросы с сайта, генерирует уникальный request_id (REQ-...) на отправку, проставляет серверное время created_at и статус new, сохраняет UTM-метки (direct/none/not_set и telegram/social/lesson07), а правила очистки из leads_cleaning нормализуют пробелы, регистр, tg → telegram, разделяют source_medium и сохраняют ошибки парсинга дат (#VALUE! в REQ-003 и REQ-008) для разбора.
Ограничения и что осталось проверить:
1. На данном Google-аккаунте закончилось место на Google Диске («Not enough storage»), поэтому операции создания новых документов и копии таблицы («File → Make a copy» вернула ошибку 434) оказались заблокированы. По этой причине тестирование на отдельной копии (замена статуса на in_progress → done, отклонение «finished» и проверка повторного ID на копии) и создание отдельной таблицы leads_cleaning на Диске не выполнены, а leads_clean.csv сформирован локально по формулам из formulas.txt.
2. Событие generate_lead в GA4 по-прежнему фиксирует момент отправки формы на клиенте; окончательное подтверждение сохранения заявки выполняется по request_id в листе leads.