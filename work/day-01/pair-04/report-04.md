# Зимняя академия · 4 курс · День 01 · Пара 04

**Результат проверки**  
Подтверждено в Realtime

**Репозиторий сайта на GitHub**  
https://github.com/Desai0/ga4-analytics-lab-desai0

**Production URL**  
https://ga4-analytics-lab-desai0.vercel.app

**Ссылка Telegram с метками**  
https://ga4-analytics-lab-desai0.vercel.app/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK с метками**  
https://ga4-analytics-lab-desai0.vercel.app/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Проверка трёх файлов и ID**  
Google Tag (gtag.js) с Measurement ID G-G0G3MG5WLZ добавлен сразу после открывающего тега <head> на ветке main во все три страницы: index.html (Home — GA4 Lab, коммит Add GA4 tag to Home), about.html (About — GA4 Lab, коммит Add GA4 tag to About) и contacts.html (Contacts — GA4 Lab, коммит Add GA4 Google tag, хэш c4a73a5). Во всех трёх файлах совпадают G-G0G3MG5WLZ в атрибуте src="https://www.googletagmanager.com/gtag/js?id=G-G0G3MG5WLZ" и в gtag('config', 'G-G0G3MG5WLZ'). Веб-поток GA4 Lab (Stream ID 16553212419) в ресурсе Winter Post обновлён на постоянный адрес https://ga4-analytics-lab-desai0.vercel.app.

**Что увидели в Realtime? Какие подтверждения отсутствуют?**  
Во время тестового прохода 15.12.2026 в 12:43 MSK (09:43 UTC) в отчёте Realtime («Обзор в режиме реального времени») отобразились: 1 активный пользователь за последние 30 и 5 минут, просмотры всех трёх страниц (Home — GA4 Lab: 2, About — GA4 Lab: 2, Contacts — GA4 Lab: 2) и события page_view (6), scroll (6), first_visit (1), session_start (1), user_engagement (1). Отдельные подтверждения целевых действий (например, событие отправки формы generate_lead и учёт заявок в реестре) отсутствуют, так как на данном этапе подключён только базовый тег и стандартная улучшенная статистика.

**Что показала проверка? Если нашли ошибку, как изменился результат после исправления?**  
Проверка подтвердила корректную работу опубликованного сайта https://ga4-analytics-lab-desai0.vercel.app и передачу аналитики: при входе по ссылке Telegram в Network загрузился скрипт gtag/js?id=G-G0G3MG5WLZ (200) и ушли POST-запросы g/collect (204) с tid=G-G0G3MG5WLZ, en=page_view, заголовками Home — GA4 Lab, About — GA4 Lab, Contacts — GA4 Lab и параметром dl, содержащим utm_source=telegram, utm_medium=social и utm_campaign=winter_post на входной странице (и чистые адреса /about.html, /contacts.html при внутренних переходах). Ошибок в коде тега и маршрутизации не обнаружено; первичная настройка потока с временного example.com была обновлена на https://ga4-analytics-lab-desai0.vercel.app до тестового визита, после чего все три страницы зафиксировались в GA4 Realtime.
