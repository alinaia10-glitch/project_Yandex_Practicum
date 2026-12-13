## Проект по обзору бизнес-показателей маркетплейса

![Python](https://img.shields.io/badge/Python-3776AB)
![SQL](https://img.shields.io/badge/SQL-4479A1)
![Pandas](https://img.shields.io/badge/Pandas-150458)
![NumPy](https://img.shields.io/badge/NumPy-013243)
![Matplotlib](https://img.shields.io/badge/Matplotlib-387EB8)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![SciPy](https://img.shields.io/badge/SciPy-0054A6)
![Statsmodels](https://img.shields.io/badge/Statsmodels-555555)
![Product Analytics](https://img.shields.io/badge/Product_Analytics-4479A1)
![AB Testing](https://img.shields.io/badge/A%2FB_Testing-D2691E)
![Cohort Analysis](https://img.shields.io/badge/Cohort_Analysis-6A5ACD)
![Funnel Analysis](https://img.shields.io/badge/Funnel_Analysis-6A5ACD)
![Unit Economics](https://img.shields.io/badge/Unit_Economics-008080)

Данный проект был выполнен в ходе обучения в Яндекс.Практикуме, профессии "Продуктовый аналитик".

## Описание <br>
Данные предоставленных датасетов содержали следующую информацию: исторические данные о заказах, каналах привлечения, событиях пользователей с 1 января по 31 декабря 2024 года включительно, А/В тестирование за январь 2025 г.<br>

Поля таблицы pa_marketplace_orders.csv:
- `order_id` - Уникальный идентификатор заказа.                                         
- `user_id` - Идентификатор пользователя, который сделал заказ. 
- `order_date` - Дата и время оформления заказа.                                          
- `product_name` - Наименование товара.                                                     
- `quantity` - Количество единиц товара в заказе.                                       
- `unit_price` - Цена за одну единицу товара.                                             
- `total_price` - Итоговая сумма заказа.                                                   
- `category_name` - Наименование категории товара.                                         
- `order_week` - Неделя заказа.                                           
- `order_month` - Месяц заказа.

Поля таблицы pa_marketplace_campaign_costs.csv:
- `order_id`  - Уникальный идентификатор заказа.                                         
- `user_id` - Идентификатор пользователя, который сделал заказ 
- `order_date` - Дата и время оформления заказа.                                          
- `product_name` - Наименование товара.                                                     
- `quantity` - Количество единиц товара в заказе.                                       
- `unit_price` - Цена за одну единицу товара.                                             
- `total_price` - Итоговая сумма заказа.                                                   
- `category_name` - Наименование категории товара.                                         
- `order_week` - Неделя заказа.                                           
- `order_month` - Месяц заказа.

Поля таблицы pa_marketplace_campaign_costs.csv:
- `acq_channel` - Канал привлечения.
- `spend_month` - Месяц, в который был потрачен бюджет (отражает период, в котором были привлечены пользователи)                      
- `budget` - Маркетинговый бюджет (в денежном выражении), потраченный на данный канал в указанном месяце.

Поля таблицы pa_marketplace_users.csv:
- `user_id` - Уникальный идентификатор пользователя.
- `registration_date` - Дата регистрации пользователя.                
- `age` - Возраст пользователя.                          
- `gender` - Пол.                                
- `region` - Регион.                                        
- `acq_channel` - Канал привлечения.                             
- `buyer_segment` - Сегмент покупателя.                            
- `cohort_week` - Неделя привлечения.
- `cohort_month` - Месяц привлечения.

Поля таблицы pa_marketplace_events.csv:
- `event_id` - Уникальный идентификатор события.                                        
- `user_id` - Идентификатор пользователя.                                              
- `event_date` - Дата события.                                                            
- `event_type` - Тип события.   
- `os` - Операционная система.               
- `device` - Тип устройства.                                
- `product_name` - Наименование товара, к которому относится событие (если применимо).      
- `event_week` - Неделя события.                                          
- `event_month` - Месяц события .

Поля таблицы pa_marketplace_events.csv:
- `page_view`         | Открытие любой страницы сайта или приложения пользователем.
- `product_view`      | Просмотр страницы конкретного товара.                                                     
- `product_click`     | Клик по товару (например, из списка товаров или на баннере).                              
- `add_to_cart`       | Добавление товара в корзину.                                                              
- `remove_from_cart`  | Удаление товара из корзины.                                                               
- `search`            | Выполнение поиска по сайту или приложению.                                                
- `filter_apply`      | Применение фильтра (например, по цене, бренду, категории).                                
- `checkout_start`    | Начало оформления заказа (переход к оформлению корзины).                                  
- `checkout_complete` | Завершение оформления заказа (не гарантирует покупку, покупка зависит от факта оплаты).                                          
- `user_login`        | Вход пользователя в личный кабинет или аккаунт.                                           
- `user_logout`       | Выход пользователя из аккаунта.                                                           
- `wishlist_add`      | Добавление товара в список желаемого (wishlist).                                          
- `category_view`     | Просмотр страницы категории товаров.                                                      
- `banner_click`      | Клик по рекламному баннеру на сайте или в приложении.                                     
 -`promo_view`        | Просмотр промо-акции или специального предложения. 

**Были выполнены следующие задачи:**<br><br>
1.Первичный анализ и сбор данных.<br> 
2.Обзор ключевых метрик.<br> 
3.Оценка метрик монетизации и юнит-экономики.<br> 
4.Поиск инсайтов и точек роста. Сегментация и формулирование гипотез.<br> 
5.Подготовка эксперимента и подведение его итогов.<br><br>

**Используемые библиотеки:** pandas, numpy, matplotlib, seaborn, statsmodels и scipy.stats
