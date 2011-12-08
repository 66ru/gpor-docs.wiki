## pressportrait.addPressPortrait
Добавление пресс-портрета.

**Параметры**

В качестве параметра передается объект, тип stdClass, свойства:

1. string name, название

2. string translitename, транслитирированое навзвание (опционально)

3. string text, текст

4. string signtext, подпись

5. integer type, 0|1 (персона, компания)

6. sting imgUrl, url изображения 

**Возвращает**
```php utf-8
array(
'errcode' => 0,
'id' => integer - ID созданного пресс-портрета
)
```
```php utf-8
array(
'errcode' => integer - Код ошибки,
'errmsg' => string - Описание ошибки
)
```

## pressportrait.getPressPortrait
Получение пресс-портрета.

**Параметры**

В качестве параметра передается объект, тип stdClass, свойства:

1. integer id, id пресс-портрета

2. array fields, массив полей ( array('name','id', 'signtext') )

**Возвращает**
Массив (список), пресс-портретов с заданными полями, errcode = 0

или 

```php utf-8
array(
'errcode' => integer,
'errmsg' => stirng - Описание ошибки
)
```

## pressportrait.linkToNews

Привязать пресс-портрет к новости.

**Параметры**

В качестве параметра передается объект, тип stdClass, свойства:

1. integer pressportraitId, ID пресс-портрета

2. integer newsId, ID новости

3. integer in_interview, 0|1 поставить признак интервью (опцинально)

**Возвращает**
```php utf-8
array(
'errcode' => 0,
'success' => true
)
```
```php utf-8
array(
'errcode' => integer - Код ошибки,
'errmsg' => string - Описание ошибки
)
```