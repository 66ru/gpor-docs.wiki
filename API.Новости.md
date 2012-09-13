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
qwe

**Параметры:**  
```php
array(
    0 => string               // optional, название модели новостей, (def: News)
    1 => array(               // deprecated
        [type] => string          // тип данных (нр number,array)
        [value] =>                // значение по типу
        [field] => string         // имя поля в модели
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
```php 
array(
    [1]=> array(
        'id'=>0,
    )
)
```

## news.countNews
qwe

**Параметры:**  
```php
array(
    0 => string,
    1 => array(
    )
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

## news.listNewsSections
qwe

**Параметры:**  
```php
array(
    0 => array(
    ),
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

## news.listMostCommented
qwe

**Параметры:**  
```php
array(
    0 => integer,
    1 => array(
    )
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