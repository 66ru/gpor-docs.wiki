* weather.getWeather


## weather.setWeatherStatus
Установить код погоды и описание

**Параметры:**  
```php
array(
    0 => object{
        'code' => integer            // код погоды (0-100)
        'description' => string      // описание, если код погоды не найден, то будет создан новый
    }
)
```

**Возвращает:**  
```php 
array(
    'true'
)
```


## weather.getWeather
Получить погоду на сегодня и завтра

**Параметры:**  
Отсутствуют

**Возвращает:**  
```php 
array(
    [current] => array(
        [temperature] => float            // Температура
        [precipitation] => integer        // Код погоды
        [precipitationText] => string     // Строка погоды
    ),
    [nextWeather] => array(
        []
        []
        []
    )
)

				'' => isset($weatherData['temperatureMin']) ? $weatherData['temperatureMin']->scalarVal() : (isset($oldweather['temperature']) ? $oldweather['temperature'] : null),
				'precipitation' => isset($weatherData['precipitation']) ? $weatherData['precipitation']->scalarVal() : (isset($oldweather['precipitation']) ? $oldweather['precipitation'] : null),
				'precipitationText' => '',

			'night'				=> round( $weather[$tomorrow]['night']['temperature'] ),
			'tomorrow'			=> round( $weather[$tomorrow]['day']['temperature'] ),
			'afterTomorrow'		=> round( $weather[$afterTomorrow]['day']['temperature'] ),

)
```