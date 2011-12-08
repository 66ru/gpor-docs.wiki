Описать

* user - user.authenticate 
* user - user.userFriendsBan 
* user - user.globalBan 
* user - user.getUserInfo

## user.addRestrictedUser
Добавление Restricted User.

**Параметры**

1. integer id, ID старого пользователя

2. string username, имя пользователя

3. string email, почта

**Возвращает**

```php utf-8
array(
'errcode' => 0,
`id` => integer, ID созданного пользователя
)
```

```php utf-8
array(
'errcode' => integer,
`errmsg` => sting, описание ошибки
)
```