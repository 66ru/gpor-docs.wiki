* news - news.listNews
* news - news.countNews 
* news - news.listNewsSections 
* news - news.listMostCommented
* news - news.postNews 
* news - news.postLinkatorRule 
* news - news.postLinkatorGroup
* news - news.listMainSections
* news - news.listTopNews
* news - news.getNewsStat
* news - news.postNewsOnline


## news.listNews
Получить список новостей

**Параметры:**  
```php
array(
    0 => string               // optional, название модели новостей, (def: News)
    1 => array(               // условия выборки
        [type] => string          // тип данных (нр number,array)
        [field] => string         // имя поля в модели
        [value] =>                // значение
    )
    2 => array(               // список полей модели
        0 => string
        ...
    )
    3 => object{              // критерии выборки новостей
        'limit' => integer        // optional, сколько новостей (def: 500)
        'offset' => integer       // optional, с какой новости брать (def: 0)
    }
)
```

**Возвращает:**  
Список новостей
```php 
array(
    0 => array                // Отдельная новость
    ...
)
```

## news.countNews
Получить количество новостей

**Параметры:**  
```php
array(
    0 => string               // optional, название модели новостей, (def: News)
    1 => array(               // условия выборки
        [type] => string          // тип данных (нр number,array)
        [field] => string         // имя поля в модели
        [value] =>                // значение
    )
)
```

**Возвращает:**  
```php 
array(
    [errcode] => 0            // код ошибки 0 - нет ошибки
    [newsCount] => integer    // Количество новостей
)
```

## news.listNewsSections
Получить отсортированный список рубрик, видимых на сайте

**Параметры:**  
```php
array(
    0 => array(               // список полей модели
        0 => string
        ...
    )
)
```

**Возвращает:**  
Список рубрик
```php 
array(
    0 => array                // Отдельная рубрика
    ...
)
```

## news.listMostCommented
Получить самые комментируемые новости

**Параметры:**  
```php
array(
    0 => integer,             // Количество новостей
    1 => array(               // список полей модели
        0 => string
        ...
    )
)
```

**Возвращает:**  
Список новостей
```php 
array(
    0 => array                // Отдельная новость
    ...
)
```

## news.postNews
qwe

**Параметры:**  
```php
array(
    0 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.postLinkatorRule
qwe

**Параметры:**  
```php
array(
    0 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.postLinkatorGroup
qwe

**Параметры:**  
```php
array(
    0 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.listMainSections
qwe

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.listTopNews
qwe

**Параметры:**  
```php
array(
    0 => integer,
    1 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.getNewsStat
qwe

**Параметры:**  
```php
array(
    0 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.postNewsOnline
qwe

**Параметры:**  
```php
array(
    0 => object
)
```

**Возвращает:**  
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```