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
```

## comment.rateComment
Выставить оценку комментарию.

**Параметры:**  
В качестве параметра передаётся объект, тип stdClass, свойства:

1. integer commentId.  ID комментария

2. integer restrictedUserId. ID пользователя, который поставил оценку

3. integer mark. Оценка (1, -1)

4. string rateTime. Дата/Время оценки (2010-01-01 01:00:00).

```php
$params = new stdClass();
$params->commentId = 148;
$params->restrictedUserId = 37267;
$params->mark = 1;
$params->rateTime = '2010-01-01 01:00:00';
```

**Возвращает:**  
```php 
array(
'errcode' => 0,
'success' => boolean,
)
```