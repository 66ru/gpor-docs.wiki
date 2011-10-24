## realty.upload 

* realty.doska

 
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
	'address' => 'Адрес',
	'cityId'   => 'Id Города',
	'city'   => 'Название Город',
	'districtId'   => 'Id Района',
	'district'   => 'Название Района',
	'text' => 'Описание',
	'collectionId' => 'Id в Коллекция файлов',
	'yandexmapLatitude' => 'Точка на карте',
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
***

* realty.flatListOfObject 
* realty.stageListOfObject 
* realty.announceListOfObject 
* realty.deleteAnnounce 
* realty.addAnnounce 
* realty.editAnnounce