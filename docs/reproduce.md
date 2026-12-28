# Как повторить расчёт

Порядок запуска скриптов, что появляется после каждого шага, сколько это занимает и с чем сверять результат. Сначала описана быстрая проверка без ORCA, затем полный пересчёт. Уровни теории и правила отбора описаны в [методике](methodology.md), колонки таблиц в [описании данных](data-format.md).

## Что нужно

| Что | Зачем |
|---|---|
| Linux и bash | скрипты запуска `run_all.sh` и `rerun_failed.sh` |
| ORCA 6.1 | опубликованные расчёты сделаны в 6.1.1 |
| Python 3.8 или новее | все скрипты из `scripts/` |
| matplotlib 3.10.8 | только для `plot_b6_vibrations_matplotlib.py`, ставится через `pip install -r requirements.txt` |
| 8 ядер и 24 ГБ памяти | во входных файлах `nprocs 8` и `%maxcore 2500`, то есть около 20 ГБ на расчёт |

Все команды выполняются из корня репозитория.

## Пересобрать таблицы без ORCA

Выходные файлы всех 262 расчётов лежат в репозитории, поэтому таблицы и отчёты можно собрать заново, ничего не считая.

```bash
python3 scripts/collect_results.py --root calculations/stage1 \
  --csv results/results.csv --best-xyz results/best_B6.xyz \
  --all-energies-csv results/all_energies.csv

python3 scripts/collect_results.py --root calculations/final \
  --csv results/final_results.csv --best-xyz results/best_B6.xyz

python3 scripts/build_b6_report.py --project-dir .
python3 scripts/extract_extras.py --project-dir .
```

| Команда | Что записывает |
|---|---|
| `collect_results.py` для `stage1` | `results/results.csv`, `results/all_energies.csv`, файлы `_optimized.xyz` в папках расчётов |
| `collect_results.py` для `final` | `results/final_results.csv` с 17 колонками, `results/best_B6.xyz` |
| `build_b6_report.py` | `results/B6_final_report.md` и `.txt`, рисунки в `results/figures/`, `results/screening_3d_results.csv`, `results/final_from_3d_results.csv` |
| `extract_extras.py` | дополнительные колонки в `results/final_results.csv`, `results/best_B6_population.csv`, `results/screening_unique_minima.csv`, `results/B6_final_report_v2.md` и `.txt` |

`collect_results.py` каждый раз пишет `final_results.csv` заново и без дополнительных колонок. После него нужно снова запустить `extract_extras.py`.

Сравнить результат с опубликованным можно командой `git diff --stat results/`. Числа в таблицах берутся из тех же выходных файлов и меняться не должны.

## Полный пересчёт

### Подготовка

```bash
bash setup_project.sh
export ORCA_CMD=/opt/orca/orca
$ORCA_CMD --version
```

`setup_project.sh` создаёт папки `calculations/`, `results/`, `logs/` и делает скрипты исполняемыми. Переменная `ORCA_CMD` нужна, если `orca` не находится через `PATH`.

`run_all.sh` пропускает расчёт, если в его `.out` уже есть строка `ORCA TERMINATED NORMALLY`. В свежей копии репозитория так выглядят 253 расчёта из 262, поэтому запуск пересчитает только девять незавершённых. Скрипта очистки в репозитории нет: чтобы пересчитать всё, из папок расчётов нужно убрать всё, кроме `.inp` и `metadata.json`, а папку `calculations/final/` удалить целиком.

### Скрининг

Входные файлы 252 расчётов уже лежат в `calculations/stage1/`, создавать их не нужно. `generate_b6_inputs.py` нужен, только если меняется набор стартов. С настройками по умолчанию он создаёт 384 расчёта и не умеет ограничивать список типов геометрии, поэтому в точности опубликованный набор из 252 им не получить.

```bash
bash scripts/run_all.sh calculations/stage1
bash scripts/rerun_failed.sh calculations/stage1
python3 scripts/collect_results.py --root calculations/stage1 \
  --csv results/results.csv --best-xyz results/best_B6.xyz \
  --all-energies-csv results/all_energies.csv
```

`run_all.sh` запускает расчёты по одному в алфавитном порядке и пишет журнал `logs/run_all_<дата>_<время>.log`. `rerun_failed.sh` повторяет расчёты, которые не завершились или в которых оптимизация не сошлась; прежние `.out` и `.err` он сохраняет с окончанием `.bak_<дата>_<время>`. Входной файл при повторе не меняется: если расчёт остановился из-за несошедшегося SCF, править нужно сам входной файл.

### Финальный этап

```bash
python3 scripts/prepare_final_candidates.py --project-dir . \
  --results-csv results/results.csv --n 10 --no-dedupe
bash scripts/run_all.sh calculations/final
bash scripts/rerun_failed.sh calculations/final
python3 scripts/collect_results.py --root calculations/final \
  --csv results/final_results.csv --best-xyz results/best_B6.xyz \
  --report results/B6_final_report.txt
python3 scripts/build_b6_report.py --project-dir .
python3 scripts/extract_extras.py --project-dir .
```

`prepare_final_candidates.py` создаёт папки `calculations/final/FINAL_rank01_…` – `FINAL_rank10_…`, файл `calculations/final/final_inputs_manifest.txt` и таблицу отобранных кандидатов `results/best_structures.csv`. Этой таблицы в репозитории нет.

Флаг `--no-dedupe` даёт те же десять кандидатов, что в опубликованном наборе. Без него скрипт отбросит повторы и возьмёт по одному представителю от десяти разных структур: такой расчёт сравнивает изомеры между собой, но с опубликованными таблицами уже не совпадёт.

Все команды подряд с полным набором параметров записаны в [START_HERE_COMMANDS.sh](../START_HERE_COMMANDS.sh). Этот файл начинает с генерации входных файлов с настройками по умолчанию и отбирает кандидатов с отбрасыванием повторов.

### Графики колебаний

```bash
python3 scripts/plot_b6_vibrations_matplotlib.py --project-dir . \
  --input-dir results/vibrations/B6 \
  --output-dir results/vibrations/B6/matplotlib_plots \
  --final-csv results/final_results.csv \
  --screening-csv results/results.csv \
  --spectrogram-sigma 22.0
```

Скрипт читает три таблицы из `results/vibrations/B6/`. Скрипта, который строит эти таблицы из выходного файла ORCA, в репозитории нет, поэтому для другой структуры графики получить не выйдет.

## Сколько это занимает

Время взято из журналов в `logs/`: один сервер, 8 ядер, расчёты по очереди.

| Этап | Расчётов | Время |
|---|---|---|
| Скрининг | 252 | около 60 часов; завершённый расчёт идёт от 1 до 52 минут, половина укладывается в 10 минут |
| Финальный этап | 10 | 2 часа 22 минуты, от 12 до 16 минут на расчёт |

Больше половины времени скрининга уходит на старты с расстояниями 3.0 и 3.5 Å. Девять незавершённых расчётов заняли 14 часов из 60: каждый шёл от 39 минут до 4 часов 18 минут до остановки.

## С чем сверять

| Величина | Опубликованное значение |
|---|---|
| Нормально завершённых расчётов скрининга | 243 из 252 |
| Наименьшая энергия скрининга | `-148.743347149551 Eh`, расчёт `B6_random_3d_seed1000_d2.50_q0_m3_R2SCAN-3C` |
| Финальных расчётов с `is_true_minimum = True` | 10 из 10 |
| Наименьшая энергия финального этапа | `-148.631808591174 Eh`, мультиплетность 3 |
| Наименьшая колебательная частота выбранной структуры | `233.780000 см⁻¹` |
| Число групп в `screening_unique_minima.csv` | 54 |

Точного совпадения всех знаков ждать не стоит. В опубликованном наборе десять финальных расчётов одного и того же минимума различаются по энергии на величину до 0.0002 эВ, а наименьшая частота меняется от 232.84 до 234.24 см⁻¹. Расхождения такого же размера при повторении ошибкой считать не нужно.
