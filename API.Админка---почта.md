* banki.setCurrency 
* banki.cleanCurrency 
* banki.getBankUrls
* banki.getBanksList


## admin.getModelLog
Получить последние записи из лога действий

**Параметры:**  
2. struct. Фильтры

```php

array(
'fromCreateTime' //UNIX_Timestamp с какого времени получать логи
'toCreateTime' //UNIX_Timestamp по какое времени получать логи
'action' //фильтрация по действию
'objectId' //фильтрация по объекту над которым совершили действие
) 

Все параметры необязательны, максимальный лимит выборки - 1000 записей

```

## admin.getMiscUrls
Получить урлы на Misc файлы (логотипы, и другие файлы для персонализации проекта) 

**Параметры:**  
нет

**Отдает:**
```php

  array (
    'id' => 'watermark',
    'value' => '/localStorage//b2/5e/0e/78/b25e0e78.png',
    'module' => '',
    'description' => 'Watermark для фотографий, размещаемых на сайте',
    'example' => 'b25e0e78.png',
    'type' => '6',
  ),