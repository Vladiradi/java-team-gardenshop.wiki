# 📌 Working with Jira Tasks — GardenShop

Полная инструкция для команды: как правильно забирать задачи из Jira, вести ветки, писать коммиты, создавать Pull Request и соблюдать профессиональный Git workflow.

---

## 🗂️ Ветки проекта

| Ветка                        | Назначение                        |
|-----------------------------|-----------------------------------|
| `main`                      | Production (релизный код)         |
| `dev`                       | Интеграционная ветка              |
| `feature/GARDENSHOP-XX-*`   | Фича-ветки под задачи из Jira     |

---

## 1️⃣ Как выбрать задачу в Jira

1. Перейти в **Backlog** → выбрать спринт (например: `Sprint 2 — GardenShop`)
2. Найти задачу (например: `GARDENSHOP-17`)
3. Нажать `Start Progress` или перетащить в колонку `In Progress`
4. Открыть задачу → скопировать ключ: `GARDENSHOP-17`
5. Прочитать описание, Acceptance Criteria и subtasks (если есть)

---

## 2️⃣ Как создать ветку для задачи

### 💻 Через терминал (CLI)

```bash
git checkout dev
git pull origin dev
git checkout -b feature/GARDENSHOP-17-favorite-delete
```

Шаблон имени ветки:
```
feature/GARDENSHOP-XX-description
```



### 💻 Через IntelliJ IDEA

	1.	Меню Git → Branches → + New Branch
	2.	Ввести имя ветки:

```
feature/GARDENSHOP-17-favorite-delete
```
	3.	Убедиться, что она отходит от dev
	4.	Нажать “Create and Checkout”

⸻

3️⃣ Как делать коммиты с Jira-ключом

Каждый коммит должен содержать ключ Jira, например:


```
git add .
git commit -m "GARDENSHOP-17: implement DELETE from favorite controller"
git push origin feature/GARDENSHOP-17-favorite-delete
```


