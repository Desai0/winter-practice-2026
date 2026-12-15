# Зимняя академия · 4 курс · День 01 · Пара 02

**Ссылка Telegram**  
https://example.com/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK**  
https://example.com/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Что сохранилось при переходе и как вы устранили потерю источника?**  
Исходное ошибочное имя параметра в ссылке VK — utm_sorce, исправленное — utm_source (в реестре также исправлены регистр Telegram → telegram в A, # → ? в C, пропущенный & в D, winter__post → winter_post в E и дубль utm_source в F). В Network во вкладке Payload передаются параметры utm_source=vk, utm_medium=social и utm_campaign=winter_post (а фрагмент #evidence в Request URL не входит). На стенде при опечатке utm_sorce скрытое поле input[name="utm_source"] и сохранённая строка показали (not set) / social / winter_post, а после исправления на utm_source — vk и test-01 / vk / social / winter_post (для Telegram — telegram и test-01 / telegram / social / winter_post). Адрес /programma.html без UTM на втором шаге сам по себе не доказывает ошибку: стенд сохраняет метки при входе через URLSearchParams в память вкладки (sessionStorage) и подставляет их в скрытые поля input[type="hidden"], поэтому потеря источника подтверждается только проверкой скрытых полей и итоговой записи.
