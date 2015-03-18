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

### Пример использования.

```php

$kkey = ''; // апи-ключ
$hhost = ''; // апи-урл

$options = array (
    'photo' => null,
    'section_id' => null, // id рубрики
    'main' => null, // только главные
    'important' => null, // только главные и первые
    'limit' => 5, // кол-во получаемых новостей
);

foreach ($options as $key => $val)
    $$key = $val;

$client = new xmlrpc_client('/', $hhost, 80);
$client->return_type = 'phpvals';

$message = new xmlrpcmsg("news.listNews");
$p0 = new xmlrpcval($kkey, 'string');
$message->addparam($p0);

$p1 = new xmlrpcval('News', 'string');
$message->addparam($p1);

$p2 = array();

$week_ago = time()-60*60*24*7;

// брать новости из рубрики с id $section_id
if ($section_id)
    $p2[]= array('type' => 'number',  'value' => $section_id,   'field' => 'sectionId');

// брать новости со статусом "главная"
if (isset($main))
    $p2[]= array('type' => 'number',  'value' => $main,         'field' => 'main');

// убрать из выборки новости со статусом "главная"
if (isset($notmain))
    $p2[]= array('type' => 'number',  'value' => $notmain,      'field' => 'notmain');

// брать из выборки новости со статусами "главная", "первая"
if (isset($important))
    $p2[]= array('type' => 'number',  'value' => $important,    'field' => 'important');

// брать новости со статусом "спецпроект"
if (isset($special))
    $p2[]= array('type' => 'number',  'value' => $special,      'field' => 'special');

// убрать из выборки новости со статусом "спецпроект"
if (isset($notspecial))
    $p2[]= array('type' => 'number',  'value' => $notspecial,   'field' => 'notspecial');

// брать новости за определенное время
if (!empty($week_ago))
    $p2[]= array('type' => 'integer', 'value' => $week_ago,     'field' => 'postTimeGTE');
        
// исключить отдельные новости по id из выборки
if (isset($notid) && is_array($notid))
    $p2[]= array('type' => 'array', 'value' => $notid, 'field' => 'notId');

// выбирать новости по указанным id
$inId = array(1, 55, 363);
if (isset($notid) && is_array($notid))
    $p2[]= array('type' => 'array', 'value' => $inId, 'field' => 'inId');

// выбирать новости по тегам
$tags = array('tag1', 'tag2');
if (isset($tags) && is_array($tags))
    $p2[]= array('type' => 'array', 'value' => $tags, 'field' => 'tags');

$p2 = php_xmlrpc_encode($p2);
$message->addparam($p2);

$p3 = array('id','simpletitle','title','postTime','annotation', 'commentsCount', 'titlelink', 'fulltitlelink', 'link', 'imageurl', 'sectionId', 'containPhoto', 'containVideo', 'containAudio', 'infograph', 'havePoll','newMainImageURL', 'online','tagsList');
$p3 = php_xmlrpc_encode($p3);
$message->addparam($p3);

class cls{};

$p4 = new cls();
$p4->limit = $limit;
$p4 = php_xmlrpc_encode($p4);
$message->addparam($p4);

$resp = $client->send($message, 0, 'http11');

$news = array();
$error = false;
if (!$resp->faultCode())
{
    $news = $resp->val;
}
else
{
    // обработка ошибки
}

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
        [version] => integer                    // 1 - старые новости, 2 - новые новости
        [news] => array(
            [id] => integer                     // optional, id новости с которой синхронизируемся
            [createTime] => integer             // Время создания
            [editTime] => integer               // Время последнего редактирования
            [postTime] => integer               // Время публикации
            [title] => string                   // Заголовок
            [annotation] => string              // Аннотация
            [content] => string                 // Текст
            [forceCreateTime] => boolean        // optional, true - не изменять время публикации с прошедшего на текущее
            [sectionId] => integer              // optional, id рубрики
            [interview] => boolean              // optional, есть интервью?
            [infograph] => boolean              // есть инфографика?
            [toNewsAggregators] => boolean      // отдавать в агрегаторы новостей?
            [comment] => string                 // Комментарии редакции
            [containPhoto] => boolean           // В новости есть фотографии?
            [containVideo] => boolean           // В новости есть видео?
            [containAudio] => boolean           // В новости есть аудио?
            [online] => integer                 // Состояния онлайн трансляции (0-нет, 1-идет, 2-закончена(обрабатывается как 1-идет))
            [lentaType] => integer              // v2, тип отображения в ленте новостей (0-без изображения, 1-маленькое квадратное, 2-маленькое круглое, 3-на 1 колонку, 4-на 2 колонки, 5-на 3 колонки)
            [lentaImage] => string              // v2, url изображения в ленте
            [layoutType] => integer             // v2, тип отображения новости (10-с нормальной главной картинкой, 20-с широкой главной картинкой) 
            [specImage] => string               // v2, url картинки спецрепортажа
            [image] => string                   // url главного изображения
            [imageAuthor] => string             // Фотограф
            [imageUri] => string|''             // Unistorage resource Id оригинала изображения
            [wideImage] => string               // имя широкой картинки
            [tags] => array(                    // optional, список тегов
                0 => string
                ...
            )
            [collection] => array(
                0 => array(
                    [id] => integer
                    [resourceUri] => string         // optional
                    [sourceFilename] => string
                    [newsgallery] => integer
                    [watermark] => boolean
                    [title] => string
                    [orderNum] => integer
                    [type] => integer
                    [src] => string
                    [createTime] => integer
                    [repeated] => 0
                ),
                ...
            )
            [photoreportages] => array(             // v2, фоторепортажи
                0 => array(
                    [id] => integer                 // Id фоторепортажа для поиска в тексте новости
                    [title] => string               // Название фоторепортажа
                    [author] => string              // Автор фоторепортажа
                    [link] => string                // Ссылка на автора
                    [items] => array(               // Изображения в репортаже
                        [sourceFilename] => string      // Исходный путь, только по нему можно
                                                        // определить принадлежность к новой коллекции
                        [title] => string               // Подпись
                    )
                ),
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