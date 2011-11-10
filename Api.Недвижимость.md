## realty.upload 

Добавление объектов новостроек и застройщиков

**Параметры:**
```php utf-8
array(
  'objects' => array(
            0 => array(
         	'name' => 'Название',
        	'completed' => 'Дом сдан',
        	'site' => 'Сайт объекта',
        	'materials' => 'Материал',
        	'developerId' => 'Застройщик',
        	'street' => 'Улица',
        	'house' => 'Дом',
        	'yandexmap_latitude' => 'Широта',
                'yandexmap_longitude' => 'Долгота'
     		'cityId'   => 'Город',
		'districtId'   => 'Район',
        	'text' => 'Описание',
        	'status' => 'Статус',
        	'prices' => 'Цены',
        	'images' => 'Ссылки на оригиналы картинок в коллекции',              
                 ),
            ....
            ),
  'developers' => array(
            0 => array(
        	'name' => 'Название',
        	'logo' => 'Логотип',
        	'contacts' => 'Контакты',
        	'site' => 'Сайт',
        	'text' => 'Описание',
        	'status' => 'Статус',
                 ),
            ....
            )
)
```
**Возвращает:**

Успешно:
```php utf-8
array(
   'errcode' => 0
)
```
Массивы новостроек или застройщиков не найдены
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'objects or developers not defined: [Распечатает пришедшие данные]',
)
```
Во время создание застройщика произошла ошибка
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => '[Тут будет ошибка]',
)
```
Во время создание новостройки произошла ошибка
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => '[Тут будет ошибка]',
)
```

## realty.doska

Импорт данных с доски. Данные сохранятся сюда Yii::app()->params['inlineStaticDir']."/realty/doska-data-import.json"

**Параметры:**

Серриализованные JSON объект

**Возвращает:**

Успешно:
```php utf-8
  (string) 'ок'
```
Невозможно создать папку
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Cant create '.Yii::app()->params['inlineStaticDir']."/realty/",
)
```
 
## realty.objectList 

Возвращает список новостроек

**Параметры:** Нет

**Возвращает:**
```php utf-8

  array(
        'id' => 'Id объекта',
	'name' => 'Название',
	'completed' => 'Дом сдан'[true или false],
	'site' => 'Сайт объекта',
	'materials' => 'Материал' => array(key => value) // Смотри ниже
	'developerId' => 'Id застройщика',
	'developer' => 'Название застройщика',
	'address' => 'Полный адрес',
	'street' => 'Улица',
	'house' => 'Дом',
	'cityId'   => 'Id Города',
	'city'   => 'Название Город',
	'districtId'   => 'Id Района',
	'district'   => 'Название Района',
	'text' => 'Описание',
	'images' => 'Ссылки на оригиналы картинок в коллекции',
	'yandexmapLatitude' => 'Точка на карте',
	'prices' => array(
		    'price' =>  'Цена',
                    'priceTypeId' => 'Id типа цены' [10, 20],
		    'priceType' => 'Тип цены' ['за м кв.', 'за всю площадь'],
                    'roomTypeId' => 'Id количества комнат' [1 - 6],
		    'roomType' => 'количества комнат' ['1-комнатная','2-комнатная','3-комнатная','4-комнатная','5-комнатная','6-комнатная',]                       
                    ),
);
Значения которые могут прийти в массиве материалов:
  0 => 'неизвестно',
  1 => 'кирпич',
  2 => 'панель',
  3 => 'монолит',
  4 => 'твинблоки',
  5 => 'железобетон',
  6 => 'газозолоблоки',
  7 => 'газобетонные блоки',
  8 => 'сборно-монолитный железобетон',

```

## realty.flatListOfObject 

Список планировок новостройки

**Параметры:** objectId (int) - Id объекта новостройки

**Возвращает:**

```php utf-8
array(
	'id'	=> 'Id планировки',
	'objectId' => 'Id объекта',
	'stageId' => 'Id очереди',
	'name'	=> 'Название планировки',
	'floors' => ,
	'rooms'	=> 'Количество комнат',
	'balcony' => 'Количество балконов',
	'bathroom' => 'Количество ван',
	'2levels' => 'Двухуровневая' [True / False],
	'square' => 'Общая площадь',
	'squareLiving' => 'Жилая площадь',
	'squareKitchen'	=> 'Площадь кухни'
));

```
Идентификатор объекта должен быть больше нуля
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Realty object identifier must be greater than zero.',
)
```

## realty.stageListOfObject 

Список очередей новостройки

**Параметры:** objectId (int) - Id объекта новостройки

**Возвращает:**

```php utf-8
array(
	'id'	=> 'Id очереди',
	'objectId' => 'Id объекта',
	'name' => 'Название',
	'dateBeginKvartal' => 'Начало строительства',
	'dateBeginYear' => 'Год начала строительства',
	'dateEndKvartal' => 'Окончание строительства',
	'dateEndYear' => 'Год окончания строительства',
	'floors' => array([список номеров этажей](int)),
	'phase'   => 'Стадия строительства',
	'status'   => 'Статус',
	'orderNum' => 'Порядковый номер',
)
```
Идентификатор объекта должен быть больше нуля
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Realty object identifier must be greater than zero.',
)
```

## realty.announceListOfObject 

Список объявлений новостройки

**Параметры:** objectId (int) - Id объекта новостройки

**Возвращает:**

```php utf-8
array(
	'id' => 'Id объявления',
	'flatId' => 'Id планировки', 
	'stageId' => 'Id очереди',
	'objectId' => 'Id объекта',
	'images' => 'Ссылки на оригиналы картинок в коллекции',
	'agencyId' => 'Id Агентсва недвижимости',
        'agencyUrl' => 'URL на внутреннюю страницу агенства',
	'agencyName' => 'Название Агентсва недвижимости',
        'agencyLogo' => 'Ссылка на оригинал логотипа',
	'floors' => array([список номеров этажей](int)),
	'price' => 'Стоимость, руб.',
	'priceTypeId' => 'Id Типа стоимости',
	'priceType' => 'Тип цены' ['за м кв.', 'за всю площадь'],,
	'priceMeter' => 'Стоимость м.кв.',
	'priceFull' => 'Стоимость всей квартиры',
	'squareKitchen' => 'Площадь кухни',
	'squareLiving' => 'Жилая площадь',
	'square' => 'Площадь',
)

```
Идентификатор объекта должен быть больше нуля
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Realty object identifier must be greater than zero.',
)
```

## realty.deleteAnnounce 

Удаление объявления о продаже по id

**Параметры:** objectId (int) - Id объекта новостройки

**Возвращает:**

Успешно:
```php utf-8
array(
   'message' => 'Deleted',
   'deletedId' => 'Id удаленного объекта',
)
```
Операция удаления невозможна
```php utf-8
array(
   'errcode' => 2,
   'errmsg' => 'Cant delete',
)
```
Объект не найден:
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'The announce does not exist.',
)
```

## realty.addAnnounce 

Добавление объявления о продаже 

**Параметры:**
```php utf-8
array(
	'flatId' => 'Id планировки', 
	'agencyId' => 'Id Агентсва недвижимости',
	'floors' => array([список номеров этажей](int)),,
	'price' => 'Стоимость, руб.',
	'square' => 'Площадь',
)
```
Предустановленное поведение:

1. Тип цены  RealtyObjectAnnounce::PRICETYPE_FULL (полная стоимсость)

2. Статус RealtyObjectAnnounce::STATUS_VISIBLE (видимое)

3. Цены за кв.метр и полная стоимость расчитываются автоматически с округлением до 2х десятичных знаков

**Возвращает:**

Успешно:
```php utf-8
array(
   'message' => 'Added',
   'assignedId' => 'Id созданного объявления',
)
```
Неверный формат данных:
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Wrong input data. Need an array, and was given [тип пришедших данных]',
)
```
Элементы данных не прошли валидацию:
```php utf-8
array(
   'errcode' => 2,
   'errmsg' => 'The option "..." is invalid',
)
```
Планировка не найдена:
```php utf-8
array(
   'errcode' => 3,
   'errmsg' => 'The flat does not exist.',
)
```
Агенство недвижимости не найдено:
```php utf-8
array(
   'errcode' => 4,
   'errmsg' => 'The agency does not exist.',
)
```
Во время создания объявления возникли ошибки:
```php utf-8
array(
   'errcode' => 5,
   'errmsg' => 'An error has occurred. "Errors"',
)
```
## realty.editAnnounce

Редактирование объявления о продаже 

**Параметры:**

Id объявления о продаже для редактирования

```php utf-8
array(
	'flatId' => 'Id планировки', 
	'agencyId' => 'Id Агентсва недвижимости',
	'floors' => array([список номеров этажей](int)),,
	'price' => 'Стоимость, руб.',
	'square' => 'Площадь',
)
```
Предустановленное поведение:

1. Тип цены  RealtyObjectAnnounce::PRICETYPE_FULL (полная стоимсость)

2. Статус RealtyObjectAnnounce::STATUS_VISIBLE (видимое)

3. Цены за кв.метр и полная стоимость расчитываются автоматически с округлением до 2х десятичных знаков

**Возвращает:**

Успешно:
```php utf-8
array(
   'message' => 'Changed',
   'changedId' => 'Id обновленного объявления',
)
```
Id объявления для редактирования должно быть больше 0:
```php utf-8
array(
   'errcode' => 1,
   'errmsg' => 'Realty object identifier must be greater than zero.',
)
```
Объявление не найдено:
```php utf-8
array(
   'errcode' => 2,
   'errmsg' => 'The announce does not exist.',
)
```
Неверный формат данных:
```php utf-8
array(
   'errcode' => 3,
   'errmsg' => 'Wrong input data. Need an array, and was given [тип пришедших данных]',
)
```
Элементы данных не прошли валидацию:
```php utf-8
array(
   'errcode' => 4,
   'errmsg' => 'The option "..." is invalid',
)
```
Планировка не найдена:
```php utf-8
array(
   'errcode' => 5,
   'errmsg' => 'The flat does not exist.',
)
```
Агенство недвижимости не найдено:
```php utf-8
array(
   'errcode' => 6,
   'errmsg' => 'The agency does not exist.',
)
```
Во время создания объявления возникли ошибки:
```php utf-8
array(
   'errcode' => 7,
   'errmsg' => 'An error has occurred. "Errors"',
)
```