Описать

* comments - comments.listComments 

## comment.postComment
Добавить комментарий.

**Параметры:**  
В качестве параметра передаётся объект, тип stdClass, свойства:

*  integer objectId.  ID объекта комментария, обязательный

* integer objectTypeCode. Тип комментируемого объекта, обязательный

```
6 => 'Комментарий к новости',
7 => 'Комментарий к событиям афиши',
9 => 'Комментарий к фильму',
10 => 'Комментарий в коротким новостям (в банках, недвижке)',
11 => 'Комментарий к компании дисконтного клуба',
12 => 'Комментарий к акции дисконтного клуба',
```

* string content. Содержание комментария, обязательный

* integer authorUid. ID пользователя, автора комментария, обязательный

* integer parentCommentId. ID родительского комментария

* boolean need_saved_id. Если true, в ответе возвращается id созданного комментария 

* string createTime. timestamp создания комментария

**Возвращает:**  
boolean. true/false - результат создания комментария

или (если передан параметр need_saved_id)

ineger. commentId/false - id новго комментария


## comment.rateComment
Выставить оценку комментарию.

**Параметры:**  
В качестве параметра передаётся объект, тип stdClass, свойства:

* integer commentId.  ID комментария

* integer restrictedUserId. ID пользователя, который поставил оценку

* integer mark. Оценка (1, -1)

* string rateTime. Дата/Время оценки (2010-01-01 01:00:00).

```php
$params = new stdClass();
$params->commentId = 148;
$params->restrictedUserId = 37267;
$params->mark = 1;
$params->rateTime = '2010-01-01 01:00:00';
```

**Возвращает:**  
```php 
array(
'errcode' => 0,
'success' => boolean,
)
```