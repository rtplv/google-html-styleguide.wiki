# Google HTML Styleguide
_Оригинальную статью можно найти [здесь](https://google.github.io/styleguide/htmlcssguide.html#HTML)._

## Навигация:

## Основные правила

### Тип документа

Используйте **HTML5**. Этот синтаксис является предпочтительным.  
Документ должен начинаться с тэга `<!DOCTYPE html>`.

Рекомендуется в атрибуте `content` тэга `<meta>`, указывать тип документа как `text/html`. Не стоит использовать XHTML, так как браузеры оптимизируют его хуже HTML.

Соотвественно, используя `text/html`, одиночные тэги нельзя закрывать. Например: `<br>`, а не `<br />`.

### Валидность

Используйте валидный HTML, насколько это возможно.

Для проверки HTML, можно использовать: [W3C HTML валидатор](https://validator.w3.org/nu/).

**Плохо:**
```html
<!-- Not recommended -->
<title>Тест</title>
<article>Это всего-лишь тест
```

**Хорошо:**
```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>Тест</title>
<article>Это всего-лишь тест</article>
```

### Семантика

Элементы должны использоваться в соответствии со своим назначением. Например, `<p>` должен использоваться только для абзацев, а `<a>` только для ссылок и якорей, и т.д.

Плохо:
```html
<div onclick="goToRecommendations();">All recommendations</div>
```

Хорошо:
```html
<a href="recommendations/">All recommendations</a>
```

### Альтернатива для медиа

Медиафайлы по возможности должны иметь альтернативный контент.

Например, для `<img>` альтернативой будет являться атрибут `title`, для `<video>` это транскрипция или титры, и т.д.

Эти правила помогут в случаях, когда основной контент не удалось загрузить или пользователь имеет ограниченные возможности.

**Плохо:**
```html
<img src="spreadsheet.png">
```
**Хорошо:**
```html
<img src="spreadsheet.png" alt="Скриншот таблицы.">
```

### Разделение ответственности

Сохраняйте строгую структуру документа - разметка(HTML), стили(CSS) и скрипты(JS) должны быть разделены.

Убедитесь в том, что документ HTML, содержит только HTML и ничего более. 

Файлы HTML всегда "дороже" править, чем CSS- и JS-файлы.

Плохо:
```html
<title>HTML отстой</title>
<link rel="stylesheet" href="base.css" media="screen">
<link rel="stylesheet" href="grid.css" media="screen">
<link rel="stylesheet" href="print.css" media="print">
<h1 style="font-size: 1em;">HTML отстой</h1>
<p>I’ve read about this on a few sites but now I’m sure:
  <u>HTML is stupid!!1</u>
<center>I can’t believe there’s no way to control the styling of
  my website without doing everything all over again!</center>
```



## Форматирование


