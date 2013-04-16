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
Получить список последних опубликованных новостей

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
    [errcode] => integer      // код ошибки 0 - нет ошибки
    [newsCount] => integer    // Количество новостей
)
```

**Список полей модели**

* 'id','simpletitle','title','postTime','annotation', 'commentsCount', 'titlelink', 'fulltitlelink', 'link', 'imageurl', 'sectionId', 'containPhoto', 'containVideo', 'containAudio', 'infograph', 'havePoll','newMainImageURL'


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
    0 => integer,             // количество новостей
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
Опубликовать новость

**Параметры:**  
```php
array(
    0 => object {
        [news] => array(
            [id] => integer                     // optional, id новости
            [createTime] => integer             // Время создания
            [postTime] => integer               // Время публикации
            [title] => string                   // Заголовок
            [annotation] => string              // Аннотация
            [content] => string                 // Текст
            [photoreportageTitle] => string     // Заголовок фоторепортажа
            [photographerName] => string        // Имя фотографа
            [photographerLink] => string        // Ссылка на фотографа
            [forceCreateTime] => boolean        // optional, true - не изменять время публикации с прошедшего на текущее
            [forceStatus] => integer            // optional, статус (0-скрыта, 1-главная, 2-простая, 3-специальная, 4-первая)
            [sectionId] => integer              // optional, id рубрики
            [interview] => boolean              // optional, есть интервью?
            [infograph] => boolean              // есть инфографика?
            [toNewsAggregators] => boolean      // отдавать в агрегаторы новостей?
            [comment] => string                 // Комметарии редакции
            [containPhoto] => boolean           // В новости есть фотографии?
            [containVideo] => boolean           // В новости есть видео?
            [containAudio] => boolean           // В новости есть аудио?
            [online] => integer                 // optional, состояния онлайн трансляции (0-нет, 1-идет, 2-закончена)
            [collection] => integer             // id коллекции
            [image] => string                   // имя картинки
            [wideImage] => string               // имя широкой картинки
            [tags] => array(                    // optional, список тегов
                0 => string
                ...
            )
        )
    }
)
```

**Возвращает:**  
```php 
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
    [newsid] => integer       // Id новости
)
```

## news.postLinkatorRule
Опубликовать правило линкатора

**Параметры:**  
```php
array(
    0 => object {
        [link] => array(         // Данные ссылки
            [id] => integer          // Id правила
            [groupId] => integer     // Id группы
            [anchor] => string       // Маска
            [link] => string         // Ссылка
            [position] => integer    // Позиция замены
        )
    }
)
```

**Возвращает:**  
```php 
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
    [linkid] => integer       // Id правила линкатора
)
```

## news.postLinkatorGroup
Опубликовать группу линкатора

**Параметры:**  
```php
array(
    0 => object {
        [linkGroup] => array(    // данные группы
            [id] => integer          // Id правила
            [name] => string         // Имя группы
            [orderNum] => integer    // optional, порядковый номер
        )
    }
)
```

**Возвращает:**  
```php 
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
    [groupid] => integer      // Id группы правил линкатора
)
```

## news.listMainSections
Получить список рубрик на главной

**Параметры:**  
Отсутствуют

**Возвращает:**  
Список рубрик
```php 
array(
    0 => array               // Отдельная рубрика
        [id] => integer
        [name] => string         // Название
        [mark] => integer        // Пометить цветом
        [sectionId] => integer   // Id рубрики
        [orderNum] => integer    // Порядок сортировки
        [status] => integer      // Статус (0-скрыта, 1-видима)
        [color] => integer       // Цвет подсветки
        [_section] => array(     // дополнительные поля рубрики
            [link] => string         // ссылка на рубрику
        ),
        [params] => array(       // список дополнительных параметров
            ...
        )
    ),
    ...
)
```

## news.listTopNews
самые просматриваемые/комментируемые новости за период с возможностью фильтрации по рубрике

**Параметры:**  
```php
array(
    0 => integer,             // количество новостей
    1 => array(
        [type] => string          // 'views'-по просмотрам, 'comments'-по комментированиям
        [startDate] => string     // optional, начало периода 'YYYY-mm-dd HH:ii:ss', 
        [endDate] => string       // optional, конец периода 'YYYY-mm-dd HH:ii:ss', 
        [sectionId] => integer    // optional, Id рубрики
    )
)
```

**Возвращает:**  
Для ```type = 'views'```:
```php 
array(                        // Массив новостей
    0 => array(
        [id] => integer           // Id новости
        [title] => string         // Заголовок
        [link] => stting          // Ссылка на новость
        [totalViews] => integer   // Общее количество просмотров
        [views] => integer        // Количество просмотров за период
    ),
    ...
)
```
Для ```type = 'comments'```:
```php 
array(                        // Массив новостей
    0 => array(
        [id] => integer           // Id новости
        [title] => string         // Заголовок
        [link] => stting          // Ссылка на новость
        [totalViews] => integer   // Общее количество комментариев
        [comments] => integer     // Количество комментариев за период
    ),
    ...
)
```

## news.getNewsStat
кол-во просмотров/комментариев новостей за период

**Параметры:**  
```php
array(
    0 => array(
        [type] => string          // 'views'-по просмотрам, 'comments'-по комментированиям
        [startDate] => string     // optional, начало периода 'YYYY-mm-dd HH:ii:ss', 
        [endDate] => string       // optional, конец периода 'YYYY-mm-dd HH:ii:ss', 
        [sectionId] => integer    // optional, Id рубрики
    )
)
```

**Возвращает:**  
```php 
array(
    [total] => integer    // количество просмотров/комментирований
)
```

## news.postNewsOnline
Опубликовать комментарий к онлайн-репортажу

**Параметры:**  
```php
array(
    0 => object{
        'comment' => array(
            [id] => integer             // optional. Id онлайн-репортажа или создавать новый
            [news_id] => integer        // Id новости
            [modified] => integer       // Timestamp модификации, если указан [id]
            [time] => integer           // Timestamp времени публикации
            [text] => string            // Комментарий
            [collection] => integer     // Id коллекции
        )
    }
)
```

**Возвращает:**  
```php 
array(
    [errcode] => integer      // код ошибки 0 - нет ошибки
    [commentid] => integer    // Id комментария
)
```