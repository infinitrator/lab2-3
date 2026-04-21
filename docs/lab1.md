# Лабораторная работа №1 — Статический сайт

## Задача

Создать статический сайт-портфолио и опубликовать его на платформе SourceCraft Sites (аналог GitHub Pages).

## Результат

- **Репозиторий:** [sourcecraft.dev/korneevfedar/lab2-1](https://sourcecraft.dev/korneevfedar/lab2-1)
- **Сайт:** [korneevfedar.sourcecraft.site/lab2-1](https://korneevfedar.sourcecraft.site/lab2-1)

## Как реализовано

Сайт представляет собой одностраничное резюме с тёмной темой. Публикация происходит автоматически — SourceCraft Sites читает папку `site/` из репозитория напрямую через `.sourcecraft/sites.yaml`:

```yaml
site:
  root: "site"
```

Для этого CI/CD не требуется — достаточно положить готовый `index.html` в папку `site/` и запушить.
