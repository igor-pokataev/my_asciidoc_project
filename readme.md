# Азбука AsciiDoc: Учебник по Docs-as-Code

![Status](https://img.shields.io/badge/Status-Active-brightgreen)

![Version](https://img.shields.io/badge/version-1.1.1-blue)

![Made with AsciiDoc](https://img.shields.io/badge/Made%20with-AsciiDoc-orange)

![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Online-blue)

Добро пожаловать в мой пет-проект! Это учебник по языку разметки AsciiDoc, написанный с использованием подхода **Docs-as-Code**.

![Превью проекта](docs/images/screenshot1.png)

👉 **[Читать готовую "Азбуку AsciiDoc" (GitHub Pages)](https://igor-pokataev.github.io/my_asciidoc_project/)**

## 👨‍💻 Автор

Игорь Покатаев — технический писатель с опытом документирования сложных B2B-систем (BI, ETL, LIMS, MES).

Telegram: [@pokataev_igor](https://t.me/pokataev_igor)

## 🎯 О проекте

Цель этого проекта — продемонстрировать навыки работы с современным стеком технической документации: от написания исходников в AsciiDoc до автоматической сборки и публикации готового HTML-сайта.

Проект содержит:
- Шпаргалку по основному синтаксису AsciiDoc.
- Продвинутые техники: модульность (`include`), управление атрибутами, работа с таблицами и блоками кода.
- Настроенный CI/CD-пайплайн: сборка и деплой на GitHub Pages при пуше в `main`.

## 🛠 Стек технологий

- **AsciiDoc** — язык разметки для документации.
- **Asciidoctor** — конвертер `.adoc` → HTML.
- **Docker** — изолированная сборка через образ `asciidoctor/docker-asciidoctor` (используется в CI).
- **Ruby** — среда выполнения Asciidoctor (для локальной сборки без Docker).
- **GitHub Actions** — CI: сборка и деплой при пуше в `main`.
- **GitHub Pages** — хостинг готового сайта.
- **Git** — контроль версий.

## 🚀 Как запустить локально

Сначала клонируйте репозиторий — оба варианта сборки выполняются из корня проекта.

```bash
git clone https://github.com/igor-pokataev/my_asciidoc_project
cd my_asciidoc_project
```

Далее выберите один из двух способов. Оба дают рабочий результат, в CI используется Docker-вариант.

### Вариант 1: через Docker (как в CI)

Требуется установленный [Docker](https://www.docker.com/get-started/).

```bash
mkdir -p docs/_site
docker run --rm -v "$PWD":/documents/ asciidoctor/docker-asciidoctor \
  asciidoctor docs/index.adoc -o docs/_site/index.html

# Копируем картинки рядом с HTML (как это делает CI)
if [ -d "docs/images" ]; then cp -r docs/images docs/_site/images; fi
```

Результат → `docs/_site/index.html` и `docs/_site/images/`. Откройте `index.html` в браузере.

### Вариант 2: через Ruby + Asciidoctor

1. Установите [Ruby](https://rubyinstaller.org/downloads/), вариант «WITH DEVKIT» (например, Ruby+Devkit 4.0.10-1 x64).
2. Установите Asciidoctor:

```bash
gem install asciidoctor
```
3. Соберите документацию из корня проекта:

```bash
asciidoctor docs/index.adoc
```

Результат → `docs/index.html`. Картинки не копируются: Asciidoctor ссылается на `images/...` относительно `docs/`, поэтому папка `docs/images/` должна лежать рядом с `index.html`. Откройте `docs/index.html` в браузере.

> **Примечание**: при сборке через CI результат кладётся в `docs/_site/` (вместе с копией картинок). При локальной сборке без `-o` — в `docs/`, и картинки берутся из `docs/images/` напрямую. HTML в обоих случаях идентичен.

## 📁 Структура проекта

````
my_asciidoc_project/
├── .github/
│   └── workflows/
│       └── deploy.yml           # CI: сборка и деплой на GitHub Pages
├── docs/
│   ├── index.adoc               # Главный файл (сборщик)
│   ├── chapters/
│   │   ├── 01_syntax_basics.adoc   # Основы синтаксиса
│   │   └── 02_modularity.adoc      # Модульность и атрибуты
│   └── images/                  # Изображения (подключаются через :imagesdir:)
├── .gitignore                   # Игнорирует артефакты сборки (docs/_site/)
├── LICENSE                      # Лицензия MIT
└── README.md
````

## 🔄 Как работает автодеплой

1. Пуш в `main` (или ручной запуск workflow через `workflow_dispatch`).

2. GitHub Actions на раннере создаёт `docs/_site/`, собирает `docs/index.adoc` в HTML через Docker-образ `asciidoctor/docker-asciidoctor` и копирует `docs/images` в `docs/_site/images`.

3. Готовый сайт (`docs/_site/`) публикуется на GitHub Pages.

Ручная сборка не требуется — документация всегда актуальна.

## 📄 Лицензия

Проект распространяется под лицензией **MIT**. Подробности — в файле [LICENSE](LICENSE).
