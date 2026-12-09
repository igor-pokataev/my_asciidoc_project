# Азбука AsciiDoc: Учебник по Docs-as-Code

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Version](https://img.shields.io/badge/version-1.0.0-blue)

![Made with AsciiDoc](https://img.shields.io/badge/Made%20with-AsciiDoc-orange)

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Online-blue)

Добро пожаловать в мой пет-проект! Это практический учебник по языку разметки AsciiDoc, написанный с использованием подхода **Docs-as-Code**.

![Превью проекта](docs/images/screenshot1.png)

👉 **[Читать готовую "Азбуку AsciiDoc" (GitHub Pages)](https://igor-pokataev.github.io/my_asciidoc_project/)**

## 👨‍💻 Автор

Игорь Покатаев — технический писатель с опытом документирования сложных B2B-систем (BI, ETL, LIMS, MES).

Telegram: @pokataev_igor

## 🎯 О проекте

Цель этого проекта — продемонстрировать навыки работы с современным стеком технической документации: от написания исходников в Markdown/AsciiDoc до автоматической сборки в готовый HTML-сайт.

Проект содержит:
- Шпаргалку по основному синтаксису AsciiDoc.
- Продвинутые техники: модульность (include), управление атрибутами, работа с таблицами и блоками кода.

## 🛠 Стек технологий

- **AsciiDoc** — язык разметки для документации.
- **Asciidoctor** — движок для сборки `.adoc` в HTML.
- **Ruby** — среда выполнения для Asciidoctor.
- **Git** — система контроля версий.

## 🚀 Как запустить локально

Для сборки проекта вам понадобится установленный Ruby (официальный сайт https://rubyinstaller.org/downloads/, выбирай вариант из списка "WITH DEVKIT": например Ruby+Devkit 4.0.10-1 (x64)) и Asciidoctor.

1. Клонируйте репозиторий:
```bash
   git clone https://github.com/igor-pokataev/my_asciidoc_project
   cd my_asciidoc_project
```
2. Установите Asciidoctor (если еще не установлен):
```
gem install asciidoctor
```
3. Соберите документацию в HTML:

Перейдите в папку проекта и выполните:
```
**asciidoctor docs/index.adoc**
```

4. В папке docs/ появится файл **index.html**, откройте файл в браузере.

### Структура проекта

````
my_asciidoc_project/
├── docs/
│   ├── index.adoc               # Главный файл (сборщик)
│   ├── chapters/
│   │   ├── 01_syntax_basics.adoc       # Основы синтаксиса
│   │   └── 02_modularity.adoc   # Модульность и атрибуты
│   └── images/                  # Изображения (если есть)
└── README.md
````