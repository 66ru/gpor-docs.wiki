* banki.setCurrency 
* banki.cleanCurrency 
* banki.getBankUrls
* banki.getBanksList
* banki.setBanksReplyCount
* banki.updateBanksReply

## banki.setCurrency 
Установить курсы валют

**Параметры:**  
```php
array(
    0 => object{
        [id] => integer        // Id банка
        [usdBye] => float      // Курс покупки доллара
        [usdSale] => float     // Курс продажи доллара
        [eurBye] => float      // Курс покупки евро
        [eurSale] => float     // Курс продажи евро
    }
)
```

**Возвращает:** 
```php
array(
    true                       // true или код и текст ошибки
)
```


## banki.cleanCurrency
Очистить курсы валют, кроме указанных банков

**Параметры:**  
```php
array(
    0 => object{
        'ids' => string        // Список Id банков, которые не будут очищаться через запятую
    }
)
```

**Возвращает:**  
```php
array(
    true                       // true или код и текст ошибки
)
```


## banki.getBankUrls
Получить список человекопонятных URL отображаемых банков

**Параметры:**
Отсутствуют 

**Возвращает:**
```php
array(
    0 => array(
        [id] => integer        // Id банка
        [url] => string        // Url банка
    ),
    ...
)
```

## banki.getBanksList
Получить список банков для обновления их на старом сайте

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    0 => array(
        [id] => integer                // Id банка
        [name] => string               // Название
        [full_name] => string          // Полное название
        [license] => string            // Номер лицензии
        [phone] => string              // Телефоны
        [address] => string            // Адрес головного офиса
        [logo] => string               // Лого
        [site] => string               // Сайт
        [description] => string        // Описание
        [tariff] => string             // Тариф
        [url] => string                // URL банка
        [numOrder] => integer          // порядковый номер
        [logoAbsoluteUrl] => string    // Абсолютный URL до логотипа банка
    ),
    ...
)
```

## banki.setBanksReplyCount
Установливает количество отзывов о банках

**Параметры:**  
```php
array(
    [bank_id] => array(
        [bank_id] => integer // ID банка
        [reply_count] => integer // Количество отзывов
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
## banki.updateBanksReply
Добавляет отзывы о банках

**Параметры:**  
```php
array(
    [bank_id] => array(
        [bank_id] => integer // ID банка
        [reply_list] => array( // Отзывы для добавления
            [datetime] => string // Дата и время отзыва
            [text] => string // Текст отзыва
            [username] => string // Имя пользователя
            [user_uid] => int // ID пользователя или null, если пользователь незарегистрирован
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