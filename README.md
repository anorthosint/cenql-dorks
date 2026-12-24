
cenql-dorks
Коллекция поисковых запросов на языке CenQL (Censys Query Language) для платформы Censys (platform.censys.io).

Содержание:

• Синтаксис
• Поиск Origin-серверов за CDN
• Панели авторизации и админки
• Открытые API и документация
• Базы данных, хранилища и дашборды
• Веб-камеры и IoT
• Сетевое оборудование и VPN
• Утечки конфигураций и дебаг-режимы

Синтаксис
• : — поиск по подстроке или полнотекстовый поиск (регистронезависимый).
• = — точное совпадение значения.
• =~ — регулярные выражения (доступно на платных тарифах).
• and, or, not — логические операторы с группировкой скобками ().

Поиск Origin-серверов за CDN
Поиск хостов по домену в TLS-сертификате с исключением автономных систем Cloudflare:
text
host.services.cert.names: "example.com" and not host.autonomous_system.name: "CLOUDFLARE"
Используйте код с осторожностью.
Поиск по названию организации в поле Subject сертификата:
text
host.services.cert.parsed.subject.organization: "Target Company" and not host.autonomous_system.name: "CLOUDFLARE"
Используйте код с осторожностью.
Поиск веб-активов по характерному эндпоинту в обход CDN:
text
web.endpoints: (http.status_code: 200 and path: "/api/v1/health") and not web.autonomous_system.name: "CLOUDFLARE"
Используйте код с осторожностью.

Панели авторизации и админки
Страницы входа на нестандартных портах (исключая 80 и 443):
text
host.services: (labels.value = "LOGIN_PAGE" and not port = {80, 443})
Используйте код с осторожностью.
Панели управления хостингом (cPanel / Plesk):
text
web.endpoints: (http.status_code: 200 and (http.html_title: "cPanel Login" or http.html_title: "Plesk"))
Используйте код с осторожностью.
Веб-интерфейсы Jenkins:
text
web.endpoints: (http.status_code: 200 and http.html_title: "Dashboard [Jenkins]")
Используйте код с осторожностью.

Открытые API и документация
Документация Swagger UI:
text
web.endpoints: (http.status_code: 200 and (path: "/swagger/index.html" or http.html_title: "Swagger UI"))
Используйте код с осторожностью.
Интерфейсы GraphQL / GraphiQL:
text
web.endpoints: (http.status_code: 200 and (path: "/graphql" or http.html_title: "GraphiQL"))
Используйте код с осторожностью.
Эндпоинты Spring Boot Actuator:
text
web.endpoints: (http.status_code: 200 and path: "/actuator/env")
Используйте код с осторожностью.

Базы данных, хранилища и дашборды
Дашборды Kibana:
text
web.endpoints: (http.status_code: 200 and http.html_title: "Kibana")
Используйте код с осторожностью.
Панели мониторинга Grafana:
text
web.endpoints: (http.status_code: 200 and http.html_title: "Grafana" and path: "/login")
Используйте код с осторожностью.
Инстансы Elasticsearch с открытым HTTP API:
text
host.services: (port: 9200 and http.response.body: "You Know, for Search")
Используйте код с осторожностью.
Веб-интерфейсы объектного хранилища MinIO:
text
web.endpoints: (http.status_code: 200 and http.html_title: "MinIO Console")
Используйте код с осторожностью.

Веб-камеры и IoT
Камеры с эндпоинтом userimage.html (Mobotix):
text
(web.endpoints: (http.status_code: 200 and path: "control/userimage.html")) and web.labels.value = "CAMERA"
Используйте код с осторожностью.
Распознанные камеры с фильтрацией по стране:
text
host.services.labels.value = "CAMERA" and host.location.country: "Germany"
Используйте код с осторожностью.

Сетевое оборудование и VPN
Веб-интерфейсы маршрутизаторов MikroTik (RouterOS):
text
web.endpoints: (http.status_code: 200 and http.html_title: "RouterOS router configuration page")
Используйте код с осторожностью.
Веб-панели VPN-шлюзов:
text
host.services.labels.value = "VPN" and host.services.port = 443
Используйте код с осторожностью.

Утечки конфигураций и дебаг-режимы
Открытый листинг директорий:
text
web.endpoints: (http.status_code: 200 and http.html_title: "Index of /")
Используйте код с осторожностью.
Включённый режим отладки Django:
text
web.endpoints: (http.status_code: 400 and http.html_title: "DisallowedHost at /")
Используйте код с осторожностью.
Открытые файлы переменных окружения .env:
text
web.endpoints: (http.status_code: 200 and path: "/.env" and http.body: "APP_KEY=")
Используйте код с осторожностью.


Дисклеймер
Запросы предназначены исключительно для легального аудита собственной инфраструктуры и авторизованного тестирования на проникновение.
