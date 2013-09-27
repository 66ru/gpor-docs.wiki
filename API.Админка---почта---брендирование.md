* mail.enqueueMessage
* admin.listMenu
* admin.listMenuCheckedRules
* admin.getModelLog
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

###### Брендирование
* admin.getBrandingRules
* admin.getActiveBrandingThemes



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
Дерево пунктов меню

**Параметры:**
Отсутствуют

**Возвращает:**
Пункты меню
```php
array(
    ...
)
```

## admin.listMenuCheckedRules
Список правил пунктов меню

**Параметры:**
Отсутствуют

**Возвращает:**
Список правил
```php
array(
    0 => array(
        [siteMenuItemId] => integer      // Id пункта меню
        [rule] => string                 // Правило
    )
    ...
)
```


## admin.getModelLog
Получить последние записи из лога действий

**Параметры:**
Список фильтров
Все параметры необязательны, максимальный лимит выборки - 1000 записей
```php
array(
    0 => object {
        0 => array(
            [objectId] => integer              // optional, фильтрация по объекту над которым совершили действие
            [fromCreateTime] => integer        // optional, UNIX_Timestamp с какого времени получать логи
            [toCreateTime] => integer          // optional, UNIX_Timestamp по какое времени получать логи
            [action] => string                 // optional, фильтрация по действию
        ) 
        ...
    }
)
```

**Возвращает:**
Список логов (см.AdminLog)
```php
array(
    0 => object
    ...
)
```


## admin.getMiscUrls
Получить урлы на Misc файлы (логотипы, и другие файлы для персонализации проекта)

**Параметры:**
Отсутствуют

**Возвращает:**
Список урлов и ширину лого (logoWidth) (см.LocalConfigItem)
```php
array(
    0 => object {
        [id] => string
        [value] => string
        [module] => string
        [description] => string
        [example] => string
        [type] => integer
    }
    ...
)
```


## admin.listCustomUrlTitles
Получить список заголовков страниц

**Параметры:**
Отсутствуют

**Возвращает:**
Список заголовков страниц (см.CustomUrlTitle)
```php
array(
    0 => object
    ...
)
```


## admin.setCustomUrlTitle

**Параметры:**
```php
array(
    0 => object {
        [id] => integer            // Id записи
        // Список параметров (см.CustomUrlTitle)
        [...] =>
        [...] =>
        ...
    }
)
```

**Возвращает:**
```php
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
)
```


## admin.removeCustomUrlTitle

**Параметры:**
```php
array(
    0 => string               // Id записи
)
```

**Возвращает:**
```php
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
)
```


## admin.getCustomFilesList
Получить список статичных файлов

**Параметры:**
Отсутствуют

**Возвращает:**
Список файлов (см.CustomFile)
```php
array(
    0 => object
    ...
)
```


## admin.setCustomFile
Сохранить статичный файл (предварительно загруженный на url)

**Параметры:**
```php
array(
    0 => object {
        [name] => string            // Имя файла
        [contentType] => string     // Тип файла
        [dataFile] => string        // URL до файла
    }
)
```

**Возвращает:**
```php
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
)
```


## admin.removeCustomFilesByMask
Удалить статичные файлы по маске

**Параметры:**
```php
array(
    0 => string               // Маска имени
)
```

**Возвращает:**
```php
array(
   0 => boolean               // Результат удаления
)
```


## admin.getParam
Получить параметр (deprecated)

**Параметры:**
```php
array(
    0 => string               // Имя параметра
)
```

**Возвращает:**
```php
[] => параметр
```


## admin.getParams

**Параметры:**
Список полей, которые нужно получить
```php
array(
    0 => array(
        ...
    )
)
```

**Возвращает:**
Список параметров
```php
array(
    [ИмяПараметра] => ...        // Значение параметра
)
```


## admin.getRights

**Параметры:**
```php
array(
    0 => string                  // Название права доступа
)
```

**Возвращает:**
Список пользователей с этим правом
```php
array(
    0 => array(
        [username]
        [serviceId]
        [service]
    ),
    ...
)
```


## admin.getMainCityId
Получить Id главного города

**Параметры:**
Отсутствуют

**Возвращает:**
```php
array(
    0 => integer              // Id главного города
)
```


## admin.getCitiesOfMainRegion
Получить города главной области

**Параметры:**
Отсутствуют

**Возвращает:**
Список городов
```php
array(
    0 => array(
        [id]
        [name]
        [nameGenetive]
        [nameLocative]
        [nameTranslit]
    ),
    ...
)
```


## admin.getDistrictsOfMainCity
Получить районы главного города

**Параметры:**
Отсутствуют

**Возвращает:**
Список районов
```php
array(
    0 => array(
        [id]
        [name]
        [url]
    ),
    ...
)
```


## admin.getBrandingRules
Возвращает правила брендирования

**Параметры:**
Отсутствуют

**Возвращает:**
Массив с правилами брендирования (см.BrandingThemeMapping)
```php
array(
    0 => array(
        [id] => integer              // id правила
        [url] => string              // регулярное выражение для урла вида *news*
        [themeId] => integer         // id темы
        [orderNum] => integer        // порядок
    ),
    ...
)
```


## admin.getActiveBrandingThemes

**Параметры:**
Отсутствуют

**Возвращает:**
Массив активных тем (см.BrandingTheme)
```php
array(
    0 => object
    ...

  `id` 
  `name` 
  `status` 20|0 (активна|нет)
  `logo` url for logo
  `background` url for tile background
  `menuFontColor` hex rgb color
  `menuShadowColor` hex rgb color 
  `loginBackgroundColor` hex rgb color
  `loginBackgroundImage` url for login box background
  `loginFontColor` hex rgb color
  `blockTitle` показывать или нет блок с тайтлом \ поиском
  `blockWeather` показывать или нет блок с погодой 
  `blockCurrents` показывать или нет блок с курсом валют
  `footerBgColor` цвет бекграунда футера hex rgb color 
  `items` array с эелементами в шапку 
                   array(
                        'html' html текст элемента если есть
                        'image' урл картинки элемента если есть
                        'position' позиционирование элемента (left, right, center)
                        ),
                        ...

)
```
