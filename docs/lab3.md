# Лабораторная работа №3 — CI/CD для статического сайта

## Задача

Реализовать автоматический деплой сайта на MkDocs двумя способами:

1. Через CI/CD платформы SourceCraft
2. Через GitHub Actions на GitHub Pages

Один локальный репозиторий — два удалённых: `origin` (GitHub) и `sourcecraft`.

## Результаты

- **SourceCraft сайт:** [korneevfedar.sourcecraft.site/lab2-3](https://korneevfedar.sourcecraft.site/lab2-3)
- **SourceCraft репозиторий:** [sourcecraft.dev/korneevfedar/lab2-3](https://sourcecraft.dev/korneevfedar/lab2-3)
- **GitHub Pages сайт:** [korneevfedar.github.io/lab2-3](https://korneevfedar.github.io/lab2-3)
- **GitHub репозиторий:** [github.com/korneevfedar/lab2-3](https://github.com/korneevfedar/lab2-3)

---

## Как организован репозиторий

```
lab2-3/
├── docs/                        # Исходники страниц MkDocs (Markdown)
│   ├── index.md
│   ├── lab1.md
│   ├── lab2.md
│   └── lab3.md
├── mkdocs.yml                   # Конфигурация MkDocs
├── requirements.txt             # Зависимости (mkdocs, mkdocs-material)
├── .sourcecraft/
│   ├── sites.yaml               # Конфиг SourceCraft Sites (root: "site")
│   └── ci.yaml                  # CI/CD пайплайн SourceCraft
└── .github/
    └── workflows/
        └── deploy.yml           # GitHub Actions workflow
```

---

## Задание 1 — Деплой на SourceCraft

### Как работает

При каждом `git push sourcecraft main` запускается пайплайн из `.sourcecraft/ci.yaml`.
Он устанавливает зависимости, собирает сайт командой `mkdocs build` (результат — папка `site/`),
после чего SourceCraft Sites автоматически публикует содержимое папки согласно `sites.yaml`.

### Настройки в SourceCraft

1. **Репозиторий должен быть публичным** — Sites работает только с публичными репо
2. **Организация должна быть публичной** — настройки организации → видимость → публичная
3. **`.sourcecraft/sites.yaml`** — указывает папку `site/` как корень сайта
4. **`.sourcecraft/ci.yaml`** — описывает шаги сборки

### `.sourcecraft/sites.yaml`

```yaml
site:
  root: "site"
```

### `.sourcecraft/ci.yaml`

```yaml
on:
  push:

workflows:
  build:
    tasks:
      - name: build-mkdocs
        cubes:
          - name: setup
            script:
              - pip install -r requirements.txt
              - mkdocs build
```

---

## Задание 2 — Деплой на GitHub Pages

### Как работает

При каждом `git push origin main` запускается GitHub Actions workflow из `.github/workflows/deploy.yml`.
Он собирает сайт и пушит результат в ветку `gh-pages`, откуда GitHub Pages его публикует.

### Настройки в GitHub

1. Перейди в **Settings → Pages** репозитория
2. В разделе **Source** выбери: `Deploy from a branch`
3. Branch: `gh-pages`, folder: `/ (root)`
4. Сохрани — после первого успешного Actions сайт появится по адресу `username.github.io/repo-name`

### `.github/workflows/deploy.yml`

```yaml
name: Deploy MkDocs to GitHub Pages

on:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Deploy
        run: mkdocs gh-deploy --force
```

---

## Как выполнить деплой

### Первоначальная настройка (один раз)

```bash
# Добавить SourceCraft как второй remote
git remote add sourcecraft https://<username>:<token>@git.sourcecraft.dev/<org>/lab2-3.git

# Проверить оба remote
git remote -v
# origin       https://github.com/korneevfedar/lab2-3.git (fetch)
# origin       https://github.com/korneevfedar/lab2-3.git (push)
# sourcecraft  https://..@git.sourcecraft.dev/korneevfedar/lab2-3.git (fetch)
# sourcecraft  https://..@git.sourcecraft.dev/korneevfedar/lab2-3.git (push)
```

### Деплой

```bash
# Деплой на GitHub (запускает GitHub Actions)
git push origin main

# Деплой на SourceCraft (запускает ci.yaml)
git push sourcecraft main

# Или оба сразу
git push origin main && git push sourcecraft main
```

---

## Сравнение платформ

| | SourceCraft | GitHub Actions |
|--|-------------|----------------|
| Синтаксис CI | `workflows` → `tasks` → `cubes` | `jobs` → `steps` |
| Триггер | `on: push` (без фильтра веток) | `on: push: branches: [main]` |
| Деплой сайта | Через `sites.yaml` автоматически | `mkdocs gh-deploy --force` |
| Ветка публикации | Не нужна (папка `site/` в репо) | `gh-pages` |
| Настройки репо | Публичный репо + публичная org | Settings → Pages → gh-pages |
