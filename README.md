# BilimPlay 🎓

Образовательная квиз-платформа Казахстана с реальным ИИ (Groq).

## Деплой на Vercel (5 минут)

### Шаг 1 — Загрузи на GitHub
1. Зайди на github.com
2. Нажми "+" → "New repository"
3. Название: `bilimplay`
4. Нажми "Create repository"
5. Загрузи все 3 файла: `index.html`, `vercel.json`, папку `api/generate.js`

### Шаг 2 — Подключи Vercel
1. Зайди на vercel.com
2. "Continue with GitHub"
3. "Add New Project" → выбери репозиторий `bilimplay`
4. Нажми "Deploy"

### Шаг 3 — Добавь API ключ (СЕКРЕТНО)
1. В Vercel → твой проект → "Settings" → "Environment Variables"
2. Name: `GROQ_API_KEY`
3. Value: вставь твой Groq ключ (gsk_...)
4. Нажми "Save"
5. Зайди в "Deployments" → нажми "Redeploy"

### Готово!
Твой сайт: `bilimplay.vercel.app`
ИИ работает у всех автоматически, ключ никто не видит.

## Структура файлов
```
bilimplay/
├── index.html        # Весь сайт
├── vercel.json       # Настройки Vercel
└── api/
    └── generate.js   # Серверный прокси для Groq API
```
