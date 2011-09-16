Во всех методах, если подпихнуть id в атрибутах, то вначале будет api будет пытаться найти модель с эти id и обновить ее, если не найдет, то создаст с таким id   

## job.postCompany
Постит компанию с сотрудниками

**Параметры:**  
2. struct. Структура компании 

```php

array(
$testObject = new stdClass();
$testObject->name = 'XML компания';
$testObject->address = 'г.Екатеринбург, ул. Победы, д.10';
$testObject->type = 1;
$testObject->branch = 6;
$testObject->description = 'Описание компании';
$testObject->url = 'http://ya.ru';
$testObject->registered = date('Y-m-d H:i:s');
$testObject->checked = 0;
$testObject->logoURL = 'https://a248.e.akamai.net/assets.github.com/images/modules/header/logov6-hover.png';

$employee1 = new stdClass();
$employee1->name = 'Вася Пупкин';
$employee1->email = 'nospam@gmail.com';
$employee1->phone = '12345678910';

$employee2 = new stdClass();
$employee2->name = 'Иван Иванов';
$employee2->email = 'nospam@gmail.com';
$employee2->phone = '22345678910';

$testObject->employees = array($employee1, $employee2);

$client = new stdClass();
$client->email = 'client@gmail.com';
$client->username = 'r10';
$client->login = 'r10';
$client->password = 'pass';
$client->status = 10;

)
```
Все поля согласно модели RabotaCompany   
logoURL - ссылка на логотип   
employees - массив объектов RabotaEmployee   
client - данные о клиенте Client

**Возвращает:**  

```
array(
'errcode' => 0,
'companyid' => Идентификатор компании,
)
```

## job.postVacancy
Постит вакансию

**Параметры:**  
2. struct. Структура с вакансией 

Все поля согласно модели RabotaVacancy.   
Доп. поля:      
geoplaces - массив объектов RabotaVacancyGeoplaces   
branches - массив объектов RabotaVacancyBranches   
vbranches - массив объектов RabotaVacancyVBranches   

**Возвращает:**  

```
array(
'errcode' => 0,
'vacancyid' => Идентификатор вакансии,
)
```

## job.postResponse
Постит отклик

**Параметры:**  
2. struct. Структура с откликом 

Все поля согласно модели RabotaUserResponse.   
Доп. поля:      
fileURL - ссылка на файл с резюме   

**Возвращает:**  

```
array(
'errcode' => 0,
'responseid' => Идентификатор отклика,
)
```

## job.postResume
Постит резюме

**Параметры:**  
2. struct. Структура с откликом 

Все поля согласно модели RabotaResume.   
Доп. поля:      
fileURL - ссылка на файл с резюме   
geoplaces - массив объектов RabotaResumeGeoplaces   
vbranches - массив объектов RabotaResumeVBranches   

**Возвращает:**  

```
array(
'errcode' => 0,
'resumeid' => Идентификатор резюме,
)
```

[назад](Городской портал. Руководство пользователя)