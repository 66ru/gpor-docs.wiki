# API. Общие сведения.

## Доступы к API методам.

Список всех API методов находится в админке /remoteRoles/configureRoles/ .

Так же на этой странице можно сгенерировать ключ для обращения к методу или группе методов с удаленного сервера.


## API запрос.

Вызов API метода осуществляется средставми протокола [xml-rpc](http://ru.wikipedia.org/wiki/XML-RPC).

Первым параметром должен всегда идти ключ доступа вызываемого метода.

Все данные должны быть в кодировке UTF-8.

> Библиотеку xmlrpc для php можно взять [здесь](http://sourceforge.net/projects/phpxmlrpc/files/).

> Для удобства отправки и обработки информации можно воспользоваться [классом работы с xml-rpc](https://gist.github.com/m8rge/6808468).

Пример кода на php, [записывающего информацию в контент-блок](https://github.com/mediasite/gpor-docs/wiki/Api.Контент-блоки) с именем 'auto_content_top_block':

```php

require ('../lib/xmlrpc-3.0.0.beta/xmlrpc.inc');
$params = array(
    'apiUrl' => 'http://api.mydomain.ru',
    'apikey' => '', // needs 'contextblock.update' method access
);

$apiKey = isset($params['apiKey']) ? $params['apiKey'] : false;
$apiUrl = isset($params['apiUrl']) ? $params['apiUrl'] : false;

if (!$apiKey)
	die('Error. "apiKey" not found in config.php');
if (!$apiUrl)
	die('Error. "apiUrl" not found in config.php');

$template = '<div id="payed_autocenters">....</div>';

$client = new xmlrpc_client($apiUrl);
$client->return_type = 'phpvals';
$message = new xmlrpcmsg("contextblock.update");
$p0 = new xmlrpcval($apiKey, 'string');
$message->addparam($p0);
$p1 = new xmlrpcval('auto_content_top_block', 'string');
$message->addparam($p1);
$p2 = new xmlrpcval($template, 'string');
$message->addparam($p2);
$resp = $client->send($message, 0, 'http11');
if (!is_object($resp))
	die('fatal error. returned raw data:'.$resp->raw_data);
if (is_object($resp) && $resp->errno)
	die('Error setting cb: '.$resp->errstr);

```

[назад](home)