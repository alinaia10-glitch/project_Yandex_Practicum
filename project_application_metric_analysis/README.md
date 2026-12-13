## Проект по анализу системы метрик приложения Procrastinate Pro+

![Python](https://img.shields.io/badge/Python-3776AB)
![Pandas](https://img.shields.io/badge/Pandas-150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-387EB8)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Product Analytics](https://img.shields.io/badge/Product_Analytics-4479A1)
![Cohort Analysis](https://img.shields.io/badge/Cohort_Analysis-6A5ACD)
![Unit Economics](https://img.shields.io/badge/Unit_Economics-008080)
![Marketing Analytics](https://img.shields.io/badge/Marketing_Analytics-4682B4)
![Retention](https://img.shields.io/badge/Retention-2E8B57)

Данный проект был выполнен в ходе обучения в Яндекс.Практикуме, профессии "Продуктовый аналитик".

## Описание <br>
Для анализа поступили данные о посещениях приложения, покупках и расходах на маркетинг. Данные состоят из трех датасетов:

- `/datasets/ppro_visits.csv` — информация о посещениях приложения пользователями, которые зарегистрировались с 1 апреля 2024 года по 30 ноября 2024 года;
- `/datasets/ppro_orders.csv` —  информация о покупках;
- `/datasets/ppro_costs.csv` —  информация о затратах на маркетинг.
  
### Описание датасета `ppro_visits`

`user_id` — уникальный идентификатор пользователя;<br>
`region` — страна пользователя;<br>
`device` — категория устройства пользователя;<br>
`channel` — идентификатор рекламного источника, из которого пришёл пользователь;<br>
`session_start` — дата и время начала сессии;<br>
`session_end` — дата и время окончания сессии.

### Описание датасета `ppro_orders`

`user_id` — уникальный идентификатор пользователя, который сделал покупку;<br>
`event_dt` — дата и время покупки;<br>
`revenue` — выручка.

### Описание датасета `ppro_costs`

`dt` — дата<br>
`channel` — идентификатор рекламного источника;<br>
`costs` — затраты на этот рекламный источник в этот день.

**Были выполнены следующие задачи:**<br>
1. Загрузка данных и знакомство с их содержимым.<br> 
2. Предобработка данных.<br>
3. Подготовка данных для когортного анализа.<br>
4. Расчет и анализ метрик вовлечённости в продукт.<br>
5. Расчет и анализ финансовых метрики CAC, LTV и ROI за первые 28 дней с момента привлечения.<br> 
6. Исследование метрик в разрезе источника привлечения.<br> 
7. Расчет периода окупаемости маркетинговых вложений.<br> 
8. Формулировка выводов по проведённому анализу.<br> <br> 

**Используемые библиотеки:** pandas, matplotlib, seaborn

