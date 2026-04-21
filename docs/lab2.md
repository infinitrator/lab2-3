# Лабораторная работа №2 — Численные вычисления с NumPy

## Задача

Реализовать библиотеку функций для численных вычислений и анализа данных. Код должен проходить тесты и соответствовать PEP-8, PEP-257, PEP-484.

## Результат

- **Репозиторий:** [sourcecraft.dev/korneevfedar/lab2-2](https://sourcecraft.dev/korneevfedar/lab2-2)
- **Отчёт на сайте:** [korneevfedar.sourcecraft.site/lab2-2/LR-2/](https://korneevfedar.sourcecraft.site/lab2-2/LR-2/)

## Что реализовано

5 разделов, 16 функций, 17 тестов — все прошли:

| Раздел | Функции |
|--------|---------|
| Создание массивов | `create_vector`, `create_matrix`, `reshape_vector`, `transpose_matrix` |
| Векторные операции | `vector_add`, `scalar_multiply`, `elementwise_multiply`, `dot_product` |
| Матричные операции | `matrix_multiply`, `matrix_determinant`, `matrix_inverse`, `solve_linear_system` |
| Статистика | `load_dataset`, `statistical_analysis`, `normalize_data` |
| Визуализация | `plot_histogram`, `plot_heatmap`, `plot_line` |

## Ключевые нюансы

- `matplotlib.use("Agg")` до импорта pyplot — иначе падает на headless-серверах
- `plt.close(fig)` обязательно после `savefig` — иначе утечка памяти
- `np.linalg.solve` вместо `A⁻¹ @ b` — численно устойчивее
- `tmp_path` fixture в тестах вместо ручного `os.remove()`
