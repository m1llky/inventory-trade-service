# Inventory & Trade Service

![Static Badge](https://img.shields.io/badge/Made%20with-Go-%23007D9C?style=flat-square&labelColor=%2300acd6)


![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/m1llky/inventory-trade-service)

Маркетплейс-бэкенд где пользователи управляют персонажами с инвентарями и торгуют предметами друг с другом. Проект создан чтобы покрыть продакшн-подобный Go стек в рамках одного связного приложения.

## Функциональность

### Фаза 1 — Go + PostgreSQL
- [x] Инициализация проекта
- [ ] Аутентификация (регистрация, вход, JWT)
- [ ] Управление персонажем
- [ ] Справочник предметов
- [ ] Инвентарь
- [ ] Торговая площадка (выставить, снять, купить)
- [ ] История сделок

### Фаза 2 — Redis
- [ ] Rate limiting на эндпоинты торговой площадки
- [ ] Кэш активных лотов с инвалидацией

### Фаза 3 — Kafka + Notification Service
- [ ] Публикация событий о сделках
- [ ] Notification Service (consumer + API уведомлений)

### Фаза 4 — TUI клиент
- [ ] Экраны аутентификации
- [ ] Главное меню
- [ ] Экран инвентаря
- [ ] Экран торговой площадки
- [ ] Экран истории сделок

## Стек

| Компонент | Технология |
|-----------|------------|
| Язык | Go |
| Роутер | chi |
| База данных | PostgreSQL + pgx |
| Кэш | Redis |
| Брокер сообщений | Kafka |
| Авторизация | JWT |
| Контейнеризация | Docker + docker-compose |
| CI/CD | GitHub Actions |
| TUI клиент | Bubble Tea + Huh + Lip Gloss |
