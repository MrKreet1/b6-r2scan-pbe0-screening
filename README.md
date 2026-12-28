<div align="center">

# Поиск устойчивой геометрии кластера B6 в ORCA 6.1

![ORCA 6.1](https://img.shields.io/badge/ORCA-6.1-1f6feb?style=flat-square) ![R2SCAN-3C](https://img.shields.io/badge/R2SCAN--3C-8250df?style=flat-square) ![PBE0-D4/def2-TZVP](https://img.shields.io/badge/PBE0--D4%2Fdef2--TZVP-8250df?style=flat-square) ![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

[Документация](#документация) · [Результат](#результат) · [Что в репозитории](#что-в-репозитории) · [Как повторить](#как-повторить)

</div>

Двухэтапный расчёт нейтрального кластера B6. Сначала стартовые геометрии с мультиплетностями 1, 3 и 5 оптимизируются на уровне R2SCAN-3C, затем десять лучших структур уточняются на PBE0-D4/def2-TZVP с расчётом частот. Все десять финальных расчётов сошлись в один триплетный минимум симметрии `C2h` без мнимых частот.

## Документация

| Документ | О чём |
|---|---|
| [Методика расчёта](docs/methodology.md) | Уровни теории, входные файлы ORCA, отбор структур и проверка минимума |
| [Состав репозитория и формат данных](docs/data-format.md) | Структура папок, файлы расчёта и колонки всех таблиц CSV |
| [Как повторить расчёт](docs/reproduce.md) | Порядок запуска скриптов, время расчёта и значения для сверки |
| [Многостартовый DFT-поиск устойчивой геометрии нейтрального кластера B₆ методом ORCA 6.1](results/B6_final_report.md) | Отчёт: методика, скрининг, финальный этап, частоты |
| [B6_ORCA_campaign: отчет v2 без новых расчетов](results/B6_final_report_v2.md) | Дополнение: ZPE, энергия Гиббса, `<S²>`, уникальные минимумы |
| [B6 vibrational analysis](results/vibrations/B6/README.md) | Частоты и нормальные моды выбранной структуры |

## Результат

| Показатель | Значение |
|---|---|
| Скрининг, R2SCAN-3C Opt | 252 расчёта, 243 завершились нормально |
| Финальный этап, PBE0-D4/def2-TZVP Opt Freq | 10 расчётов, 10 завершились нормально |
| Мультиплетность минимума | 3 |
| Энергия | `-148.631808591174 Hartree` |
| E + ZPE | `-148.611885801174 Hartree` |
| Точечная группа | `C2h` |
| `<S²>` в UKS | `2.207087` при ожидаемом `2.000000` |
| Мнимые частоты | 0 |
| Минимальная ненулевая частота | `233.780000 cm-1` |
| Колебательные моды | 12 ненулевых, диапазон `233.78–1407.26 cm^-1` |

Расчёты выполнены в ORCA `6.1.1 RELEASE` на Linux VPS. Энергии и частоты в таблицах взяты только из выходных файлов ORCA. Выбранная структура лежит в [results/best_B6.xyz](results/best_B6.xyz).

![Структура best_B6.xyz](results/figures/Figure_4_best_B6.svg)

## Отчёты и таблицы

| Файл | Что в нём |
|---|---|
| [results/B6_final_report.md](results/B6_final_report.md) | Отчёт: методика, стартовые геометрии, скрининг, финальный этап, частоты |
| [results/B6_final_report_v2.md](results/B6_final_report_v2.md) | Дополнение к отчёту: ZPE, энергия Гиббса, `<S²>`, заселённости, уникальные минимумы скрининга, сравнение длин связей с литературой |
| [results/results.csv](results/results.csv) | Таблица скрининга |
| [results/final_results.csv](results/final_results.csv) | Таблица финального этапа |
| [results/screening_unique_minima.csv](results/screening_unique_minima.csv) | Уникальные минимумы скрининга |
| [results/best_B6_population.csv](results/best_B6_population.csv) | Заряды и спиновые плотности по Mulliken и Loewdin для `best_B6.xyz` |
| [results/screening_3d_results.csv](results/screening_3d_results.csv), [results/final_from_3d_results.csv](results/final_from_3d_results.csv) | Результаты для объёмных и случайных стартовых структур |
| [results/vibrations/B6/](results/vibrations/B6/README.md) | Частоты и нормальные моды выбранной структуры, файл гессиана, графики |

У обоих отчётов есть текстовые копии с расширением `.txt`.

## Рисунки

Относительные энергии финальных структур:

![Относительные энергии финальных структур](results/figures/Figure_5_final_relative_energies.svg)

Финальные геометрии с минимальной энергией, в плоскости и в трёхмерной проекции:

![Финальные геометрии с минимальной энергией](results/figures/Figure_6_min_energy_geometries.svg)

![Трёхмерная проекция финальных геометрий](results/figures/Figure_7_min_energy_geometries_3d.svg)

Трёхмерную проекцию можно вращать мышью: [Figure_7_min_energy_geometries_3d.html](results/figures/Figure_7_min_energy_geometries_3d.html).

Объёмные и случайные стартовые геометрии и структуры, в которые они перешли на финальном этапе:

![Объёмные и случайные стартовые геометрии](results/figures/Figure_8_3d_start_geometries.svg)

![Финальные структуры из объёмных и случайных стартов](results/figures/Figure_9_final_from_3d_starts_3d.svg)

Интерактивная версия: [Figure_9_final_from_3d_starts_3d.html](results/figures/Figure_9_final_from_3d_starts_3d.html).

Колебательный спектр, амплитуды нормальных мод и спектрограмма выбранной структуры:

![Колебательный спектр B6](results/figures/Figure_10_B6_vibrational_spectrum.svg)

![Амплитуды нормальных мод B6](results/figures/Figure_11_B6_normal_mode_amplitudes.svg)

![Спектрограмма колебаний B6](results/vibrations/B6/matplotlib_plots/Figure_18_B6_vibrational_spectrogram.svg)

Остальные графики колебаний собраны в [results/vibrations/B6/matplotlib_plots/](results/vibrations/B6/matplotlib_plots/README.md).

## Что в репозитории

| Путь | Что внутри |
|---|---|
| `calculations/stage1/` | 252 расчёта скрининга: входные и выходные файлы ORCA |
| `calculations/final/` | 10 финальных расчётов Opt Freq |
| `results/` | Отчёты, таблицы CSV, `best_B6.xyz`, рисунки, анализ колебаний |
| `scripts/` | Генерация входных файлов, запуск ORCA, сбор результатов, построение отчётов и графиков |
| `templates/` | Шаблоны входных файлов ORCA для двух этапов |
| `logs/` | Журналы запусков `run_all.sh` |
| `setup_project.sh` | Создаёт папки проекта |
| `START_HERE_COMMANDS.sh` | Все команды расчёта подряд, от генерации до отчёта |
| `requirements.txt` | matplotlib для графиков колебаний |

## Как повторить

Нужны Linux, ORCA 6.1, Python 3.8+, до 8 ядер CPU и 24 GB RAM. Во входных файлах стоит `%pal nprocs 8` и `%maxcore 2500`: `2500 MB × 8 ≈ 20 GB`, остаток памяти достаётся системе.

```bash
bash setup_project.sh
export ORCA_CMD=/opt/orca/orca
$ORCA_CMD --version

# Скрининг
python3 scripts/generate_b6_inputs.py --project-dir .
bash scripts/run_all.sh calculations/stage1
bash scripts/rerun_failed.sh calculations/stage1
python3 scripts/collect_results.py --root calculations/stage1 --csv results/results.csv --best-xyz results/best_B6.xyz --all-energies-csv results/all_energies.csv

# Финальный этап
python3 scripts/prepare_final_candidates.py --project-dir . --results-csv results/results.csv --n 10
bash scripts/run_all.sh calculations/final
bash scripts/rerun_failed.sh calculations/final
python3 scripts/collect_results.py --root calculations/final --csv results/final_results.csv --best-xyz results/best_B6.xyz --report results/B6_final_report.txt
python3 scripts/build_b6_report.py --project-dir .
```

Переменная `ORCA_CMD` нужна, если `orca` не находится через `PATH`. Те же команды со всеми параметрами записаны в `START_HERE_COMMANDS.sh`.

Входные файлы скрининга уже лежат в `calculations/stage1`, поэтому шаг с `generate_b6_inputs.py` нужен только при смене параметров. По умолчанию генератор берёт расстояния `1.5,1.6,1.8,2.0,2.2,2.5,3.0,3.5` Å, мультиплетности `1,3,5`, заряд `0`, метод `R2SCAN-3C` с ключами `TightSCF TightOpt` и пять случайных структур (`--n-random 5`). Это 384 расчёта: 8 расстояний × 16 стартовых геометрий × 3 мультиплетности. Опубликованные результаты получены на более раннем наборе из 252 расчётов: 7 расстояний от 1.6 до 3.5 Å, 12 геометрий, 3 мультиплетности. Если `R2SCAN-3C` недоступен в установленной сборке ORCA, вместо него подходит `--method B97-3C` или `--method PBEH-3C`.

`run_all.sh` запускает расчёты по одному и пропускает уже завершённые. `rerun_failed.sh` повторяет те, что не завершились или не сошлись, а старые `.out` и `.err` сохраняет с суффиксом `.bak_` и временем запуска. На первом этапе частоты не считаются, поэтому в `results.csv` у всех строк `is_true_minimum = False`.

`prepare_final_candidates.py` берёт 10 лучших сошедшихся структур скрининга и по умолчанию отбрасывает геометрические дубли (в опубликованном наборе повторы не отбрасывались, см. [методику](docs/methodology.md)) и готовит для них расчёты `PBE0 def2-TZVP D4 def2/J RIJCOSX TightSCF TightOpt Opt Freq`.

Пути в итоговых CSV записываются относительно корня репозитория. Отчёт v2 и дополнительные таблицы строит `scripts/extract_extras.py`, графики колебаний строит `scripts/plot_b6_vibrations_matplotlib.py`.

## Как выбирается минимум

В `best_B6.xyz` попадает самая низкая по энергии структура, у которой в таблице:

```text
normal_termination = True
optimization_converged = True
has_imaginary_frequencies = False
n_imaginary_frequencies = 0
is_true_minimum = True
```

Если у самой низкой по энергии структуры есть мнимые частоты, выбирается следующая без них. Структуру с мнимой частотой можно сместить вдоль этой моды в обе стороны и заново запустить `Opt Freq` для обоих вариантов:

```text
R_new = R_old ± scale × eigenvector_imaginary_mode
```

Обычно `scale` берут в пределах `0.05–0.15 Å`. Саму моду видно, если открыть `.out` или `.hess` в программе для просмотра частот.
