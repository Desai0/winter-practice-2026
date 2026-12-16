# День 2 · Что фиксирует форма · Пара 1 · 4 курс РПО

## Какие действия вы выполнили и на каких данных?

На базе сайта первого дня в репозитории https://github.com/Desai0/ga4-analytics-lab-desai0 (https://ga4-analytics-lab-desai0.vercel.app) и ресурса GA4 «Winter Post» (поток «GA4 Lab», G-G0G3MG5WLZ) выполнены настройки и проверки:
1. Включена «Улучшенная статистика» (Page views, Scrolls, Outbound clicks, Form interactions, File downloads).
2. Загружен файл assets/analytics-guide.pdf (824 Б); в index.html перед карточками добавлены ссылка на GitHub (target="_blank" rel="noopener noreferrer"), ссылка скачивания PDF (download) и кнопка #program-cta с блоком #program-preview (коммит Add program button tracking, ce9579f).
3. В contacts.html форма заменена на #lead-form (обязательные поля name и email), в js/script.js добавлены обработчики cta_click (button_name: 'program', page_section: 'hero') и generate_lead (lead_source: 'contact_form') (коммит Add generate_lead GA4 event, ec7f60d, деплой Vercel Ready).
4. В GA4 (Custom definitions) зарегистрированы два пользовательских параметра уровня Event: «Button name» (button_name) и «Page section» (page_section), а событие generate_lead отмечено как Key event.
5. Выполнены тестовые действия с прокруткой about.html, переходами на главной и вводом тестовых данных на contacts.html: имя «Тест», email «student@example.com» (контрольный прогон: «Тест2» / «test2@example.com»).

## Что показали пять проверок и какие параметры пришли?

Журнал пяти проверок (по Network g/collect → 204, tid=G-G0G3MG5WLZ и отчёту GA4 Realtime):
1. Переход по внешней ссылке «Открыть GitHub» → Ожидание: click (link_url) → Факт: в GA4 Realtime зафиксировано событие click (1), вкладка https://github.com/ открылась.
2. Скачивание PDF «Скачать материал» (assets/analytics-guide.pdf) → Ожидание: file_download (file_name, link_url) → Факт: файл скачан (200, 824 Б), в GA4 Realtime зафиксировано file_download (1).
3. Нажатие кнопки «Посмотреть программу» (#program-cta) → Ожидание: cta_click (button_name=program, page_section=hero) → Факт: блок #program-preview открылся, повторный клик добавил ещё одно событие; по g/collect и Realtime подтверждены en=cta_click, ep.button_name=program, ep.page_section=hero.
4. Попытка отправки пустой формы на contacts.html → Ожидание: 0 событий generate_lead, подсказка браузера → Факт: браузер остановил отправку на поле #visitor-name с сообщением «Заполните это поле.», #form-status остался пустым, ушло 0 событий generate_lead.
5. Отправка заполненной формы («Тест», «student@example.com») → Ожидание: form_start, отсутствие form_submit (из-за event.preventDefault()) и 1 generate_lead (lead_source=contact_form без ПДн) → Факт: в g/collect и Realtime зафиксированы form_start (ep.form_id=lead-form, ep.first_field_name=name) и generate_lead (ep.lead_source=contact_form); имя и email в запросы аналитики не попали, form_submit не отправлялся, под формой выведено «Учебная форма проверена. Данные не отправлены.». Дополнительно на about.html подтверждён scroll (epn.percent_scrolled=90).

## Что подтверждают ваши файлы и что осталось проверить?

Репозиторий кода, деплой Vercel, сетевые запросы g/collect и GA4 Realtime подтверждают, что все автоматические (page_view, scroll, click, file_download, form_start) и пользовательские (cta_click, generate_lead) события настроены корректно, срабатывают по одному разу на целевое действие и не передают персональные данные (имя/email) в GA4. Регистрация пользовательских параметров Button name и Page section и отметка generate_lead как Key event подготовлены для отчётов GA4.
Ограничения и что осталось проверить:
1. В тестовой веб-среде Tag Assistant не завершил рукопожатие со вкладкой сайта (статус остался «Not Connected», запросы шли без _dbg=1), поэтому DebugView показал 0 устройств — для снимков именно интерфейса DebugView нужно подключить https://tagassistant.google.com/ в обычном десктопном Chrome.
2. Задержка обработки стандартных отчётов GA4 (Events → cta_click по новым Button name / Page section) требует ожидания ~24–48 часов.
3. Текущая форма проверяет только отправку в браузере (preventDefault): она не доказывает реальное сохранение заявки на сервере или в таблице Google Sheets и количество свободных мест — это проверяется на следующей паре.