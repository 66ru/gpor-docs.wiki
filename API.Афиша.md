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
    [1]=> array(
        'id'=>0,
        'name'=>string,
        'synonym'=>string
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
    [1]=> array(
        'id'=>integer,
        'title'=>string,
        'originalTitle'=>string,
        'synonym'=>string,
        'edited'=>string,
    )
)
```

## afisha.postPlace
Добавить кинотеатр.

**Параметры:**  
В качестве параметра передаётся массив с кинотеатрами:
```php
array(
    0=>array(
        'name'=>string,
    )
)
```

**Возвращает:**  
```php 
array(
    [id]=> array(
        'id'=>integer,
        'name'=>string,
    )
)
```

## afisha.postMovie
Добавить фильм.

**Параметры:**  
В качестве параметра передаётся массив с фильмами:
```php
array(
    0=>array(
        'externalId'=>integer, //опциональный, для редактирования уже существующего фильма
        'name'=>string,
        'text'=>string,        //опциональный
        'genre'=>string,       //опциональный
        'year'=>integer,       //опциональный
        'director'=>string,    //опциональный
        'starring'=>string,    //опциональный
        'country'=>string,     //опциональный
        'duration'=>integer,   //опциональный
        'logoUrl'=>integer,    //опциональный, абсолютный путь до картинки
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
array(
    [id]=> array(
        'id'=>integer,
        'name'=>string,
    )
)
```