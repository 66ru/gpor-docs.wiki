* auto.updateCompanies

## auto.updateCompanies
Обновление списка компаний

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
