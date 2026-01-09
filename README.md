# Отчет о выполнении практической работы
## RESTful веб-приложение "Task Management System" на Spring Boot

### Цель работы
Создать RESTful веб-приложение для управления задачами с использованием Spring Boot.

### Выполненные требования

#### ✅ 1. Создание проекта
- Проект создан с помощью Maven
- Spring Boot версии 3.2.0
- Java 17

#### ✅ 2. Зависимости
- Spring Web (REST API)
- Spring Data JPA (работа с базой данных)
- H2 Database (встраиваемая база данных)
- Spring Security (безопасность)

#### ✅ 3. Настройка базы данных
- База данных H2 настроена в application.yml
- URL: jdbc:h2:mem:taskdb
- Автоматическое создание таблиц (ddl-auto: update)
- Консоль H2 включена

#### ✅ 4. Модель данных
```java
@Entity
public class Task {
    private Long id;
    private String title;
    private String description;
    private String status;
    private LocalDateTime createdAt;
}
```

#### ✅ 5. Репозиторий
- TaskRepository наследует JpaRepository
- Добавлен метод поиска по статусу

#### ✅ 6. REST контроллер
Реализованы все CRUD операции:
- GET /api/tasks - получить все задачи
- GET /api/tasks/{id} - получить задачу по ID
- GET /api/tasks/status/{status} - поиск по статусу
- POST /api/tasks - создать задачу
- PUT /api/tasks/{id} - обновить задачу
- DELETE /api/tasks/{id} - удалить задачу

#### ✅ 7. Безопасность
- Базовая HTTP аутентификация
- Пользователь: admin, пароль: admin123
- Все эндпоинты защищены

#### ✅ 8. Дополнительный функционал
- Поиск задач по статусу
- Автоматическая установка даты создания
- Обработка ошибок HTTP 404

### Структура проекта
```
src/main/java/com/example/taskmanagement/
├── TaskManagementApplication.java
├── config/
│   └── SecurityConfig.java
├── controller/
│   └── TaskController.java
├── model/
│   └── Task.java
└── repository/
    └── TaskRepository.java
```

### Тестирование API
Все CRUD операции протестированы и работают корректно.

### Критерии сдачи выполнены
- ✅ Приложение поддерживает все CRUD операции
- ✅ Использована база данных H2
- ✅ Все эндпоинты защищены базовой аутентификацией
- ✅ Код чистый и организованный с аннотациями Spring

### Результат
Полностью рабочее RESTful приложение для управления задачами с применением основных концепций Spring Boot.