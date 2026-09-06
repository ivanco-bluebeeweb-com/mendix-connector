# Mendix Connector — Auth & Credentials Standard

**Compliance:** AUTH_AND_CREDENTIALS_STANDARD.md (B1–B10)

## Схема аутентификации
- **Метод:** Mendix API Key + Mendix Username (X-Mendix-ApiKey / X-Mendix-Username headers)
- **Хранение:** Секреты сохраняются изолированно в хранилище секретов платформы Imperal.
- **Валидация:** При сохранении ключа выполняется тестовый запрос `GET /api/1/apps`.
- **Отключение:** Удаление локальных ключей без воздействия на аккаунт вендора.
