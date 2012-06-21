## admin.listCustomUrlTitles
Получить список всех правил

**Параметры**  
Отсутствуют

**Возвращает**  
Массив всех правил, где каждое правило - массив с набором аттрибутов:
```php utf-8
array(1) {
  [0] =>
  array(8) {
    'id' =>
    string(1) "1"
    'url' =>
    string(5) "dfgdf"
    'title' =>
    string(5) "dfgdf"
    'keywords' =>
    string(6) "dfgdfg"
    'description' =>
    string(7) "dfgdfgd"
    'createTime' =>
    string(1) "0"
    'orderNum' =>
    string(1) "0"
    'gets' =>
    string(30) "a:2:{i:1;s:1:"2";i:3;s:1:"4";}" // json массив с $_GET параметрами вида Ключ => Значение
  }
}
```

## admin.setCustomUrlTitle
Создать/изменить произвольный файл

**Параметры**  
2. Массив с данными для нового правила. 
```php utf-8 
$p2 = array();
$p2['id'] = ''; // id правила. Если параметр задан - правило с данным id (если существует), изменяется.
$p2['url'] = ''; // URL
$p2['title'] = ''; // Заголовок
$p2['keywords'] = ''; // Ключевые слова (СЕО)
$p2['description'] = ''; // Описание (СЕО)
$p2['orderNum'] = 0; // Порядковый номер правила
$p2['gets'] = 0; // json массив с $_GET параметрами вида Ключ => Значение
```

**Возвращает** 
```php utf-8 
array {
  'errcode' => int, код ошибки или 0
  'errstr' => string, optional, текст ошибки
}
```

## admin.removeCustomUrlTitle
Удалить правило по id

**Параметры**  
2. String. Id правила для удаления. 

**Возвращает**  
```php utf-8 
array {
  'errcode' => int, код ошибки или 0
  'errstr' => string, optional, текст ошибки (в случае успеха этой строки нет)
}
```
