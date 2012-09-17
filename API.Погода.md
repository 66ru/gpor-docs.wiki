* weather.getWeather


## weather.getWeather
Получить погоду на сегодня и завтра

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [current] => array(
        [temperature] => float            // Температура
        [precipitation] => integer        // Код погодных условий
        [precipitationText] => string     // Текст погодных условий
    ),
    [nextWeather] => array(
        [night] => float                  // Температура завтра ночью
        [tomorrow] => float               // Температура завтра днем
        [afterTomorrow] => float          // Температура послезавтра днем
    )
)
```