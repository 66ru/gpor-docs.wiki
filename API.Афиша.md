Описать

* afisha - afisha.listPlaces 
* afisha - afisha.listMovies
* afisha - afisha.postPlace
* afisha - afisha.postMovie
* afisha - afisha.postSeances

## afisha.listPlaces
Получить список кинотеатров.

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [1] => array(
        [id] => 0,
        [name] => string,            // Название кинотеатра
        [synonym] => string          // Сериализованный список синонимов
    )
)
```

## afisha.listMovies
Получить список фильмов.

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [1] => array(
        [id] => integer
        [title] => string            // Название фильма
        [originalTitle] => string    // Оригинальное название (например на английском)
        [synonym] => string          // Сериализованный список синонимов
        [edited] => string           // Было ли ручное редактирование?
    )
)
```

## afisha.postPlace
Добавить кинотеатр.

**Параметры:**  
В качестве параметра передаётся массив с кинотеатрами:
```php
array(
    0 => array(
        [name] => string             // Название кинотеатра
    ),
    ...
)
```

**Возвращает:**  
```php 
array(
    [id] => array(
        [id] => integer              // Id кинотеатра
        [name] => string             // Название кинотеатра
    ),
    ...
)
```

## afisha.postMovie
Добавить фильм.

**Параметры:**  
В качестве параметра передаётся массив с фильмами:
```php
array(
    0 => array(
        [externalId] => integer      // Опциональный, для редактирования уже существующего фильма
        [name] => string             // Название фильма
        [text'=>string,        //опциональный
        [genre'=>string,       //опциональный
        [year'=>integer,       //опциональный
        [director'=>string,    //опциональный
        [starring'=>string,    //опциональный
        [country'=>string,     //опциональный
        [duration'=>integer,   //опциональный
        [logoUrl'=>integer,    //опциональный, абсолютный путь до картинки
    )
)
```

**Возвращает:**  
```php 
array(
    [id]=> array(
        'id'=>integer,
        'title'=>string,
        'synonym'=>string,
        'originalTitle'=>string,
    )
)
```

## afisha.postSeances
Добавить сеансы кино.

**Параметры:**  
В качестве параметра передаётся массив с сеансами:
```php
array(
    0=>array(
        'placeId'=>integer, //Id кинотеатра
        'movieId'=>integer, //Id фильма
        'seanceTime'=>integer, 
        'purchaseLink'=>string, //ссылка на покупку билетов
    )
)
```

**Возвращает:**  
```php 
ничего
```