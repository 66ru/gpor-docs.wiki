* mail.enqueueMessage
* admin.listMenu
* admin.listMenuCheckedRules
* admin.getModelLog
* admin.getBrandingRules
* admin.getBrandingThemes
* admin.getActiveBrandingThemes
* admin.getMiscUrls
* admin.listCustomUrlTitles
* admin.setCustomUrlTitle
* admin.removeCustomUrlTitle
* admin.getCustomFilesList
* admin.setCustomFile
* admin.removeCustomFilesByMask
* admin.getParam
* admin.getParams
* admin.getRights
* admin.getMainCityId
* admin.getCitiesOfMainRegion
* admin.getDistrictsOfMainCity


## mail.enqueueMessage
Послать сообщение в очередь

**Параметры:**
```php
array(
    0 => string      // toEmail
    1 => string      // templateId
    2 => object {    // Поря для отправки
        ...
    }
)
```

**Возвращает:**
```php
array(
    [isSuccessfulQueued] => true
)
```


## admin.listMenu

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```

## admin.listMenuCheckedRules

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getModelLog

**Параметры:**
```php
array(
    0 => object {
    }
)
```

**Возвращает:**
```php
```


## admin.getBrandingRules

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getBrandingThemes

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getActiveBrandingThemes

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getMiscUrls

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.listCustomUrlTitles

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.setCustomUrlTitle

**Параметры:**
```php
array(
    0 => object {
    }
)
```

**Возвращает:**
```php
```


## admin.removeCustomUrlTitle

**Параметры:**
```php
array(
    0 => string
)
```

**Возвращает:**
```php
```


## admin.getCustomFilesList

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.setCustomFile

**Параметры:**
```php
array(
    0 => object {
    }
)
```

**Возвращает:**
```php
```


## admin.removeCustomFilesByMask

**Параметры:**
```php
array(
    0 => string
)
```

**Возвращает:**
```php
```


## admin.getParam

**Параметры:**
```php
array(
    0 => string
)
```

**Возвращает:**
```php
```


## admin.getParams

**Параметры:**
```php
array(
    0 => array(
    )
)
```

**Возвращает:**
```php
```


## admin.getRights

**Параметры:**
```php
array(
    0 => string
)
```

**Возвращает:**
```php
```


## admin.getMainCityId

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getCitiesOfMainRegion

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```


## admin.getDistrictsOfMainCity

**Параметры:**
Отсутствуют

**Возвращает:**
```php
```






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