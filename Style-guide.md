# Style Guide

**1. SASS**

## структура

`sass
  ├── common.sass /n
  └── common`

sass
  ├── common.sass /n
  └── common
     ├── blocks
     |   ├── _social-links.scss
     │   ├── _sticky-footer.scss
     │   ├── ...
     │   └── _some-block.sass
     ├── pages
     │    ├── login
     |    |     └── _login-part.scss
     │    ├── ...
     │    └── _login.sass
     ├── _fonts.scss
     ├── _main.scss
     ├── _pages.scss
     ├── _mixins.scss
     └── _variables.scss
