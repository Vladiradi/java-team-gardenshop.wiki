
# 🌿 Java Team Project – GardenShop
### Telran School BE 2025
 Командный backend-проект онлайн-магазина товаров для дома и сада, реализованный на Java Spring Boot.

 


## 📌 Описание проекта

Garden Shop — это backend-приложение для интернет-магазина, позволяющее клиентам просматривать каталог товаров,
добавлять их в корзину, оформлять заказы и отслеживать их статус.  
Администраторы могут управлять товарами, категориями, скидками и получать отчёты по продажам.

## 💡 Основной функционал

- ✅ Регистрация / логин пользователей
- 🛒 CRUD для продуктов, категорий, избранного
- 🔍 Фильтрация и сортировка товаров
- 🗃️ Bi-directional связи с использованием @OneToMany / @ManyToOne
- ❤️ Добавление товаров в избранное
- 🧪 Unit-тестирование бизнес-логики
- 🛠 Liquibase для миграций БД
- 🔐 Хеширование паролей, валидации DTO


## 📌 Клонировать репозиторий

```
git clone https://github.com/Vladiradi/java-team-gardenshop.git
```


## 🔗  Полезные ссылки

- 📘 [Макет](https://www.figma.com/design/SDNWLzCWkh9ZXdCpWEaByv/project-frontend?node-id=0-1&p=f) 
 

- 📄 [Техническое задание](https://docs.google.com/document/d/1Xn41eFhdYAJVYzRucsNwpbLJ5lNxdvpfx__SZf5DwXA/edit?tab=t.0)


-  🚀 [Демо-версия](https://) *( appear later)*


---

## ⚙️ Стек технологий

| Технология      | Назначение                      |
|-----------------|---------------------------------|
| Java 21         | Язык программирования           |
| Spring Boot     | Backend фреймворк               |
| Spring Web      | Обработка HTTP-запросов         |
| Spring Data JPA | Работа с базой данных через ORM |
| Hibernate       | Провайдер JPA                   |
| PostgreSQL / H2 | Реляционная БД (prod/test)      |
| Lombok          | Генерация шаблонного кода       |
| MapStruct       | Маппинг DTO ↔ Entity            |
| Liquibase       | Миграции базы данных            |
| Maven           | Система сборки                  |
| JUnit / Mockito | Тестирование                    |



## 🛠 Авторы проекта

| Участник            | Контакты                           | Вклад в проект |
|---------------------|------------------------------------|----------------|
| Vladimir Ryzhov     | [LinkedIn](https://linkedin.com/in/) | Архитектура    |
| Arkady Zon          | [LinkedIn](https://linkedin.com/in/) | -              |
| Anyuta Boldt        | [LinkedIn](https://linkedin.com/in/) | -              |
| Liudmyla Lermolenko | [LinkedIn](https://linkedin.com/in/) | -              |



## 📦 Установка и запуск (локально)

```bash
# Клонировать репозиторий
git clone https://github.com/your-org/gardenshop.git
cd gardenshop

# Собрать и запустить
mvn clean install
docker-compose up
