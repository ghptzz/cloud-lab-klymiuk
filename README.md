# cloud-lab-klymiuk
# Аналіз релізів програмного продукту (Варіант 12)

[![Open In Colab](https://colab.research.google.com/drive/1LqldYpTg4pe5fxl2GTURgAm79oP1NrfJ?usp=sharing)](https://colab.research.google.com/github/ghptzz/cloud-lab-klymiuk/blob/main/notebooks/lab_analysis.ipynb))

## Опис проєкту
Навчальний проєкт із лабораторної роботи №11. Виконано аналіз динаміки виявлених дефектів та часу простою для 30 релізів програмного продукту за допомогою Python (`pandas`, `matplotlib`) у хмарному середовищі Google Colab.

## Структура репозиторію
- `notebooks/lab_analysis.ipynb` — основний notebook із кодом аналізу, графіками та журналом AI
- `data/releases.csv` — синтетичний набір даних про релізи (30 записів)
- `docs/chart.png` — збережена діаграма динаміки дефектів за версіями

## Як запустити
1. Натисніть кнопку **Open In Colab** на початку цього файлу.
2. У меню Google Colab оберіть **Runtime → Run all**.

## Дані
Набір даних є навчальним (синтетичним) і містить 30 рядків та 5 полів: `version`, `date`, `bugs_found`, `downtime_min`, `team_size`.

## Результати
Найбільша кількість дефектів та найдовший час простою спостерігаються під час виходу мажорних релізів (`v1.0.0`, `v2.0.0`, `v3.0.0`), після чого у патч-версіях кількість помилок стабільно зменшується.

![Динаміка дефектів](docs/chart.png)

## Автор
Клим'юк Святослав, група ПІ-25-01
