* admin.listMenu
* admin.listMenuCheckedRules
* admin.getModelLog
* admin.getMiscUrls
* admin.listCustomUrlTitles
* admin.setCustomUrlTitle
* admin.setOldUrlMapping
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
* admin.getSmiles

###### Брендирование
* admin.getBrandingRules
* admin.getActiveBrandingThemes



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


## admin.setOldUrlMapping

**Параметры:**
```php
array(
    0 => object {
        [id] => integer            // Id записи, для обновления
        [oldUrl] => string            // Старый URL
        [newUrl] => string            // Новый URL
        [ttl] => integer            // Время жизни, дней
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
Массив с правилами брендирования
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
Массив активных тем
_Контентные блоки могут быть чем-то одним - или image или flash или html. Только один массив будет не пустой_ 
```php
array(
    0 => array(
        [theme] => array(                       // Параметры темы
            [id] => integer                     // Id темы
            [headerLogo] => string              // URL верхнего логотипа
            [footerLogo] => string              // URL нижнего логотипа
            [headerContentBlocks] => array(     // Массив коллекций контентных блоков
                0 => array(                         // Массив контентных блоков в одной коллекции

                    0 => array(
                        [id] => integer             // Id контентного блока
                        [position] => string        // left|center|right
                        [image] => array(
                            [url] => string         // URL до картинки
                            [w] => integer          // Ширина картинки
                            [h] => integer          // Высота картинки
                            [html] => text          // HTML код для вставки в страницу
                        ),
                        [html] => array(
                            [text] => string        // HTML-текст
                            [html] => text          // HTML код для вставки в страницу
                        ),
                        [flash] => array(
                            [url] => string         // URL flash файла (.swf)
                            [w] => integer          // Ширина flash
                            [h] => integer          // Высота flash
                            [html] => text          // HTML код для вставки в страницу, требует swfobject
                        ),
                    ),
                    ...Следующий блок в коллекции...

                ),
                ...Следующая коллекция...
            )
        ),
        [style] => text              // CSS стиль для вставки inline (без обрамляющих тегов style)
    ),
    ...
)
```


## admin.getSmiles
Возвращает список смайлов 

**Параметры:**
Отсутствуют 

**Возвращает:** 
Массив смайлов 
```php
array(
    0 => array(
        [id] => integer              // id смайла
        [name] => string              // имя смайла
        [code] => string              // bbcode смайла
        [imageUid] => string         // Uid изображения
        [imageUrl] => string         // Абсолютный путь до изображения
        [orderNum] => integer        // порядок
    ),
    ...
)
```