* afisha.listPlaces 
* afisha.listMovies
* afisha.postPlace
* afisha.postMovie
* afisha.postSeances
* afisha.listEventPlaces
* afisha.listEvents
* afisha.postEventPlaces
* afisha.postEvent
* afisha.postEventSeances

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
        [text] => string             // Опциональный, описание фильма
        [genre] => string            // Опциональный, жанр
        [year] => integer            // Опциональный, год выпуска
        [director] => string         // Опциональный, режисер
        [starring] => string         // Опциональный, в ролях
        [country] => string          // Опциональный, страна
        [duration] => integer        // Опциональный, длительность
        [logoUrl] => string         // Опциональный, урл картинки
    ),
    ...
)
```

**Возвращает:**  
```php 
array(
    [id] => array(
        [id] => integer              // Id фильма
        [title] => string            // Название фильма
        [synonym] => string          // Сериализованный список синонимов
        [originalTitle] => string    // Оригинальное название (например на английском)
    ),
    ...
)
```

## afisha.postSeances
Добавить сеансы кино.

**Параметры:**  
В качестве параметра передаётся массив с сеансами:
```php
array(
    0 => array(
        [placeId] => integer         // Id кинотеатра
        [movieId] => integer         // Id фильма
        [seanceTime] => integer      // Сеанс 
        [purchaseLink] => string     // Optional. Ссылка на покупку билетов
        [purchaseLinkMobile] => string     // Optional. Ссылка на покупку билетов в мобильной версии
        [minPrice] => integer        // Optional. Минимальная стоимость билета
        [maxPrice] => integer        // Optional. Максимальная стоимость билета
        [is3d] => integer            // Optional. 0/1 - флаг 3d
        [isImax] => integer          // Optional. 0/1 - флаг IMax
    )
)
```

**Возвращает:**  
```php 
array(
    true                       // true или код и текст ошибки
)
```

## afisha.listEventPlaces
Получить список мест

**Параметры:**
Отсутствуют 

**Возвращает:**
```php
array(
    0 => array(
        [id] => integer              // Id места события
        [title] => string            // Название места события
        [synonym] => string          // Сериализованный список синонимов
    ),
    ...
)
```

## afisha.listEvents
Получить список событий

**Параметры:**
Отсутствуют 

**Возвращает:**
```php
array(
    0 => array(
        [id] => integer              // Id события
        [title] => string            // Название события
        [seances] => string          // Сериализованный массив сеансов
        [placeId] => integer         // Id места события
        [synonym] => string          // Сериализованный список синонимов
    ),
    ...
)
```

## afisha.postEventPlaces
Добавить места событий

**Параметры:**
```php
array(
    0 => array(
        [externalId] => integer      // Опциональный, Id уже существующего места события
        [title] => string            // Название места
        [address] => string          // Адрес
    ),
    ...
)
```

**Возвращает:**
```php
array(
    [id] => array(
        [id] => integer              // Id места события
        [name] => string             // Название места события
    ),
    ...
)
```

## afisha.postEvent
Добавить событие

**Параметры:**
```php
array(
    [title] => string            // Название события
    [description] => string      // Описание
    [placeId] => integer         // Id места события
    [siteBooking] => string      // URL заказа билетов
    [image] => string            // URL изображения
    [seances] => array          // Массив сеансов в timestamp
    [tags] => array             // Массив тегов
)
```

**Возвращает:**
```php
array(
    [id] => integer                  // Id события
    [title] => string                // Название события
    [seances] => string              // Сериализованный массив сеансов
    [placeId] => integer             // Id места события
    [synonym] => string              // Сериализованный список синонимов
)
```

## afisha.postEventSeances
Добавить сеансы событий

**Параметры:**
```php
array(
    0 => array(
        [id] => integer              // Id события
        [seanceTime] => integer      // Сеанс в timestamp
    ),
    ...
)
```

**Возвращает:**
```php
array(
    true                       // true или код и текст ошибки
)
```