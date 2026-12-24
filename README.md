# cenql-dorks

Коллекция поисковых запросов на языке **CenQL (Censys Query Language)** для платформы Censys (`platform.censys.io`).

## Содержание
- [Синтаксис](#синтаксис)
- [Поиск Origin-серверов за CDN](#поиск-origin-серверов-за-cdn)
- [Панели авторизации и админки](#панели-авторизации-и-админки)
- [Открытые API и документация](#открытые-api-и-документация)
- [Базы данных, хранилища и дашборды](#базы-данных-хранилища-и-дашборды)
- [Веб-камеры и IoT](#веб-камеры-и-iot)
- [Сетевое оборудование и VPN](#сетевое-оборудование-и-vpn)
- [Утечки конфигураций и дебаг-режимы](#утечки-конфигураций-и-дебаг-режимы)

---

## Синтаксис

- `:` — поиск по подстроке или полнотекстовый поиск (регистронезависимый).
- `=` — точное совпадение значения.
- `=~` — регулярные выражения (доступно на платных тарифах).
- `and`, `or`, `not` — логические операторы с группировкой скобками `()`.

---

## Поиск Origin-серверов за CDN

Поиск хостов по домену в TLS-сертификате с исключением автономных систем Cloudflare:
```text
host.services.cert.names: "example.com" and not host.autonomous_system.name: "CLOUDFLARE"
```

Поиск по названию организации в поле Subject сертификата:
```text
host.services.cert.parsed.subject.organization: "Target Company" and not host.autonomous_system.name: "CLOUDFLARE"
```

Поиск веб-активов по характерному эндпоинту в обход CDN:
```text
web.endpoints: (http.status_code: 200 and path: "/api/v1/health") and not web.autonomous_system.name: "CLOUDFLARE"
```

---

## Панели авторизации и админки

Страницы входа на нестандартных портах (исключая 80 и 443):
```text
host.services: (labels.value = "LOGIN_PAGE" and not port = {80, 443})
```

Панели управления хостингом (cPanel / Plesk):
```text
web.endpoints: (http.status_code: 200 and (http.html_title: "cPanel Login" or http.html_title: "Plesk"))
```

Веб-интерфейсы Jenkins:
```text
web.endpoints: (http.status_code: 200 and http.html_title: "Dashboard [Jenkins]")
```

---

## Открытые API и документация

Документация Swagger UI:
```text
web.endpoints: (http.status_code: 200 and (path: "/swagger/index.html" or http.html_title: "Swagger UI"))
```

Интерфейсы GraphQL / GraphiQL:
```text
web.endpoints: (http.status_code: 200 and (path: "/graphql" or http.html_title: "GraphiQL"))
```

Эндпоинты Spring Boot Actuator:
```text
web.endpoints: (http.status_code: 200 and path: "/actuator/env")
```

---

## Базы данных, хранилища и дашборды

Дашборды Kibana:
```text
web.endpoints: (http.status_code: 200 and http.html_title: "Kibana")
```

Панели мониторинга Grafana:
```text
web.endpoints: (http.status_code: 200 and http.html_title: "Grafana" and path: "/login")
```

Инстансы Elasticsearch с открытым HTTP API:
```text
host.services: (port: 9200 and http.response.body: "You Know, for Search")
```

Веб-интерфейсы объектного хранилища MinIO:
```text
web.endpoints: (http.status_code: 200 and http.html_title: "MinIO Console")
```

---

## Веб-камеры и IoT

Камеры с эндпоинтом `userimage.html` (Mobotix):
```text
(web.endpoints: (http.status_code: 200 and path: "control/userimage.html")) and web.labels.value = "CAMERA"
```

Распознанные камеры с фильтрацией по стране:
```text
host.services.labels.value = "CAMERA" and host.location.country: "Germany"
```

---

## Сетевое оборудование и VPN

Веб-интерфейсы маршрутизаторов MikroTik (RouterOS):
```text
web.endpoints: (http.status_code: 200 and http.html_title: "RouterOS router configuration page")
```

Веб-панели VPN-шлюзов:
```text
host.services.labels.value = "VPN" and host.services.port = 443
```

---

## Утечки конфигураций и дебаг-режимы

Открытый листинг директорий:
```text
web.endpoints: (http.status_code: 200 and http.html_title: "Index of /")
```

Включённый режим отладки Django:
```text
web.endpoints: (http.status_code: 400 and http.html_title: "DisallowedHost at /")
```

Открытые файлы переменных окружения `.env`:
```text
web.endpoints: (http.status_code: 200 and path: "/.env" and http.body: "APP_KEY=")
```

---

## Связанные инструменты

- [Origin-finder](https://github.com) — CLI-утилита на Python для проверки списка IP-адресов и поиска origin-сервера за CDN.

## Дисклеймер

Запросы предназначены исключительно для легального аудита собственной инфраструктуры и авторизованного тестирования на проникновение.
