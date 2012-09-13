* banki.setCurrency 
* banki.cleanCurrency 
* banki.setCreditIndex 
* banki.getBankUrls
* banki.getBanksList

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


## banki.setCreditIndex
**Параметры:**  
```php
array(
    0 => object{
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
**Параметры:**
Отсутствуют 

**Возвращает:**
```php
array(
    true                       // true или код и текст ошибки
)
``` 

## banki.getBanksList
Получить список банков для обновления их на старом сайте.

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [1]=> array(
        Все параметры модели банка,
        `logoAbsoluteUrl` => 'URL до логотипа банка'
    )
)
```