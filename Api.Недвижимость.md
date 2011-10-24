## realty.upload 

* realty.doska

 
## realty.objectList 


Возвращает список новостроек


**Параметры:** Нет

**Возвращает:**
```php utf-8

  array(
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
		    'price' =>  $price['price'],
                    'priceTypeId' => $price['priceType'],
		    'priceType' => $priceTypeNames[$price['priceType']],
                    'roomTypeId' => $price['type'],
		    'roomType' => $roomTypeNames[$price['type']]                       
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