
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
# admin.getBrandingThemes 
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
  `collectionId` 
  `collectionItems` array с картинками в шапку (если несколько - следует выбрать случайную, использовать sourceSrc) 
```
