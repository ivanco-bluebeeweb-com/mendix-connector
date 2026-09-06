# Mendix Connector — Discovery & Vendor API Specification

**Официальный сайт:** https://www.mendix.com  
**Базовый эндпоинт API:** `https://deploy.mendix.com/api/1`  
**Схема авторизации:** Mendix API Key + Mendix Username (X-Mendix-ApiKey / X-Mendix-Username headers)

## Поддерживаемые сущности API
- приложения apps (/apps)
- окружения environments
- пакеты сборки packages
- логи развертывания

## Архитектурные требования
- Использование безопасного клиента с контролем таймаутов, повторных попыток (backoff) и обработкой rate limit.
- Валидация входных данных через Pydantic-схемы без утечки чувствительных полей в логи.
- Тестовая точка проверки подключения: `GET /api/1/apps`.
