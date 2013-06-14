* qa.getExperts

## banki.getExperts
Получить список экспертов.
Берутся все отображаемые эксперты всех отображаемых рубрик

**Параметры:**  
Отсутствуют

**Возвращает:** 
```php
array(
    0 => array(
        [id] => integer            // Id эксперта
        [name] => string           // Имя
        [description] => string    // Описание
        [job] => string            // Должность
        [link] => string           // Ссылка на профиль
        [askLink] => string        // Ссылка на "задать вопрос"
        [image] => string          // Фото
    ),
    ...
)
```