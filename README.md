# Task Manager API - DevOps Learning Project

Это простой REST API для управления задачами, созданный для изучения DevOps инструментов.

## 🚀 Стек технологий

- **Backend**: Python Flask
- **Database**: PostgreSQL
- **Containerization**: Docker & Docker Compose
- **Version Control**: Git

## 📋 API Endpoints

| Method | Endpoint | Описание |
|--------|----------|---------|
| GET | `/health` | Проверка здоровья приложения |
| GET | `/tasks` | Получить все задачи |
| POST | `/tasks` | Создать новую задачу |
| GET | `/tasks/<id>` | Получить задачу по ID |
| PUT | `/tasks/<id>` | Обновить задачу |
| DELETE | `/tasks/<id>` | Удалить задачу |
| GET | `/tasks/stats` | Статистика задач |

## 🐳 Запуск с Docker Compose

### Требования
- Docker
- Docker Compose

### Шаги

1. **Клонировать репозиторий** (после инициализации git)
```bash
git clone <repo-url>
cd task-manager
```

2. **Запустить приложение**
```bash
docker-compose up -d
```

3. **Проверить статус**
```bash
docker-compose ps
```

4. **Проверить здоровье API**
```bash
curl http://localhost:5000/health
```

## 📝 Примеры запросов

### Создать задачу
```bash
curl -X POST http://localhost:5000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Docker", "description": "Понять контейнеризацию"}'
```

### Получить все задачи
```bash
curl http://localhost:5000/tasks
```

### Обновить задачу
```bash
curl -X PUT http://localhost:5000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'
```

### Удалить задачу
```bash
curl -X DELETE http://localhost:5000/tasks/1
```

### Получить статистику
```bash
curl http://localhost:5000/tasks/stats
```

## 🛑 Остановка приложения

```bash
docker-compose down
```

## 📚 Фазы обучения DevOps

1. ✅ **Фаза 1: Docker** - контейнеризация (ТЫ ЗДЕСЬ)
2. ⏳ **Фаза 2: Git & CI/CD** - автоматизация
3. ⏳ **Фаза 3: Kubernetes** - оркестрация
4. ⏳ **Фаза 4: Prometheus & Grafana** - мониторинг
5. ⏳ **Фаза 5: Terraform** - Infrastructure as Code
6. ⏳ **Фаза 6: Cloud** - развертывание на облаке

## 🔗 Полезные команды Docker

```bash
# Просмотр логов
docker-compose logs -f app
docker-compose logs -f postgres

# Подключение к БД
docker exec -it task_manager_db psql -U taskuser -d taskdb

# Пересборка образа
docker-compose build --no-cache

# Удалить все контейнеры и объемы
docker-compose down -v
```

## 📖 Дальнейшие шаги

1. Инициализируй git репозиторий
2. Добавь GitHub Actions для CI/CD
3. Настрой мониторинг метрик
4. Развверни на облачном сервисе
