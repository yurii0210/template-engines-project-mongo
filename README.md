# 🚀 Template Engines Demo Project (Express, Node.js, MongoDB)

Цей проєкт служить демонстрацією використання різних шаблонізаторів (**Pug** та **EJS**) в одному Express-додатку. Проєкт інтегрований з базою даних **MongoDB Atlas** за допомогою Mongoose, реалізує повний цикл **автентифікації** користувачів (Passport.js) та містить детально реалізовані **розширені CRUD-операції** для API.

---

## 🛠️ Технологічний Стек

* **Сервер:** Node.js, Express
* **База даних:** MongoDB Atlas (Mongoose ORM)
* **Шаблонізатори:** Pug, EJS
* **Автентифікація:** Passport.js (Local Strategy), bcryptjs

---

## ✨ Основний Функціонал

### 1. Автентифікація та Керування Користувачами

* **Реєстрація та Вхід:** Повноцінна система автентифікації.
* **Захищені маршрути:** Використання middleware `isAuthenticated`.
* **Видалення користувача (`POST /users/delete/:userId`):** Безпечне видалення користувача з бази даних.
    * *Метод Mongoose:* `User.findByIdAndDelete(userId)`

### 2. Керування Статтями (Articles CRUD)

* **Додати:** Форма додавання статті (Pug).
* **Список/Деталі:** Перегляд та детальна сторінка статті (EJS).

---

## 🔬 Розширений Тестовий CRUD API для `TestItem` (`/db-ops`)

Наведені маршрути деталізують розширені можливості керування даними Mongoose/MongoDB на тестовій колекції (`TestItem`). Усі маршрути, що змінюють дані, **захищені** (`isAuthenticated`).

### 1. Створення Даних (Create)

| Метод | Маршрут | Опис | Метод Mongoose |
| :--- | :--- | :--- | :--- |
| **POST** | `/db-ops/insert-one` | Додавання одного документа. | `TestItem.save()` |
| **POST** | `/db-ops/insert-many` | Пакетне додавання масиву документів. | `TestItem.insertMany(items)` |

#### 📝 Приклад запиту (POST /db-ops/insert-one)

**Тіло запиту (JSON):**
```json
{
    "name": "Test Item",
    "value": 42
}
Очікувана відповідь (201 Created):

JSON

{
    "message": "insertOne: Документ успішно додано",
    "data": { "_id": "...", "name": "Test Item", "value": 42, "category": "Demo" }
}
2. Оновлення Даних (Update)
Метод	Маршрут	Опис	Метод Mongoose
PUT	/db-ops/update-one/:id	Часткове оновлення одного документа за ID ($set).	TestItem.updateOne({_id: id}, {$set: data})
PUT	/db-ops/update-many	Пакетне оновлення документів за фільтром (за category).	TestItem.updateMany(filter, {$set: data})
PUT	/db-ops/replace-one/:id	Повна заміна (overwrite) документа новими даними.	TestItem.replaceOne({_id: id}, newData)

Экспортировать в Таблицы
📝 Приклад запиту (PUT /db-ops/update-one/{{ID}})
Тіло запиту (JSON):

JSON

{
    "value": 999
}
Очікувана відповідь (200 OK):

JSON

{
    "message": "updateOne: Документ оновлено",
    "result": { "modifiedCount": 1, "matchedCount": 1, ... }
}
3. Видалення Даних (Delete)
Метод	Маршрут	Опис	Метод Mongoose
DELETE	/db-ops/delete-one/:id	Видалення одного документа за ID.	TestItem.deleteOne({_id: id})
DELETE	/db-ops/delete-many	Видалення усіх документів, що відповідають фільтру.	TestItem.deleteMany(filter)

Экспортировать в Таблицы
📝 Приклад запиту (DELETE /db-ops/delete-many)
Тіло запиту (JSON):

JSON

{
    "category": "Batch" 
}
Очікувана відповідь (200 OK):

JSON

{
    "message": "deleteMany: Видалено N документів",
    "result": { "deletedCount": N, ... }
}
4. Розширене Читання (Read)
Метод	Маршрут	Опис	Метод Mongoose
GET	/db-ops/find-with-projection	Вибірка всіх документів з використанням проекції (обмеження полів: лише name та value).	TestItem.find({}, { name: 1, value: 1, _id: 0 })

Экспортировать в Таблицы
📝 Приклад запиту (GET /db-ops/find-with-projection)
Очікувана відповідь (200 OK):

JSON

{
    "message": "find (з проекцією): Успішно",
    "data": [
        { "name": "Item A", "value": 100 },
        // ... (Не містить поля _id)
    ]
}
⚙️ Встановлення та Запуск
Передумови
Node.js

MongoDB Atlas (або локальний MongoDB)

1. Встановлення залежностей
Bash

npm install

2. Запуск сервера
Переконайтеся, що ваш MongoDB URI коректно вказаний у server.js.

Bash

node server.js
# Сервер запущено на: http://localhost:3001
3. Тестування API
Для тестування захищених маршрутів (/db-ops) використовуйте Postman або Thunder Client:

Вхід: Спочатку виконайте POST запит на http://localhost:3001/login з вашими обліковими даними (в форматі x-www-form-urlencoded) для отримання сесійної cookie.

CRUD: Використовуйте отриману cookie для виконання запитів до маршрутів /db-ops з відповідними методами та JSON-тілами.