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



feature/GARDENSHOP-XX-description