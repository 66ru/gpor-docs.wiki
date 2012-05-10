***

# admin.getBrandingRules 

Возвращает список моделей правил для тем шапки сайта:
```php utf8
array(
    id => int,
    url => regexp ('*news*' like),
    themeId => // id темы
    orderNum => // порядок
)
```
# admin.getActiveBrandingThemes 
Возвращает массив активных тем сайта.
```mysql utf8
  `id` 
  `name` 
  `status` 20|0 (активна|нет)
  `logo` url for logo
  `background` url for tile background
  `menuFontColor` hex rgb color
  `menuShadowColor` hex rgb color 
  `loginBackgroundColor` hex rgb color
  `loginBackgroundImage` url for login box background
  `loginFontColor` hex rgb color
  `blockTitle` показывать или нет блок с тайтлом \ поиском
  `blockWeather` показывать или нет блок с погодой 
  `blockCurrents` показывать или нет блок с курсом валют
  `footerBgColor` цвет бекграунда футера hex rgb color 
  `items` array с эелементами в шапку 
                   array(
                        'html' html текст элемента если есть
                        'image' урл картинки элемента если есть
                        'position' позиционирование элемента (left, right, center)
                        ),
                        ...

```