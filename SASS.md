## Структура

```
sass
  ├── common.sass
  └── common
        ├── blocks
        |    ├── _social-links.scss
        │    ├── _sticky-footer.scss
        │    ├── ...
        │    └── _some-block.sass
        ├── pages
        │    ├── login
        |    |     └── _login-part.scss
        │    ├── ...
        │    └── _login.sass
        ├── _fonts.scss
        ├── _main.scss
        ├── _pages.scss
        ├── _mixins.scss
        ├── _blocks.scss
        └── _variables.scss
```

common.sass - файл, включающий в себя import других файлов.:
```
@import "common/mixins";
@import "common/main";
@import "common/blocks";
@import "common/fonts";
@import "common/pages";
```

Соответственно:
 * _mixins.scss - содержит основные mixin'ы.
 * _fonts.scss - содержит основные font.
 * _variables.scss - содержит в себе перечень всех константных значений (цветы, размеры шрифтов и тд).
 * _pages.scss - включает в себя import'ы всех pages.
 * _main.scss - основные стили для всего приложения.
 * _blocks.scss - содержит импорт всех блоков(блок - это общая часть для приложения, к примеру footer).

## Правила (Code style)

Правила необходимо писать для классов и как можно обще.

```
@font-face {
	font-family: 'Archive Font';
	src: url('fonts/Archive.otf');
	font-weight: normal;
	font-style: normal;
}
.new-font {
	font-family: 'Archive Font';
}
```
Если для конкретной страницы нужно изменить поведение стиля - меняем именно файле, которые отвечает за стилизацию страницы.

К примеру:

```
.login-wrapper {
  ...
  .container {
    ...
```
Изменили правила для .container конкретно для логин страницы, где определили .login-wrapper .