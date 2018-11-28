## Установка Pandoc
Для экспорта Markdown разметки в pdf, docx, html и т.п., можно использовать [Pandoc](http://pandoc.org/) конвертер.

Скачать его можно [здесь](http://pandoc.org/installing.html).

Далее следует установить следующие пакеты:
```sh
sudo torify apt-get install texlive
sudo torify apt-get install texlive-xetex
```

## Решение проблемы с экспортом кириллицы в PDF
1. Создать свой шаблон для экспорта: `pandoc -D latex > ru.latex`
2. После строки `\defaultfontfeatures{Mapping=tex-text,Scale=MatchLowercase}` добавить `\setromanfont{Ubuntu}`, где 'Ubuntu' - это название шрифта, поддерживающего кириллицу
3. Запустить экспорт в pdf в следующем виде: `pandoc -o out.pdf --latex-engine=xelatex --template=my.latex`

Полное описание [здесь](https://groups.google.com/forum/?fromgroups#!topic/pandoc-discuss/urzu6dQU_R4) и на [stackoverflow](http://stackoverflow.com/questions/18178084/pandoc-and-foreign-characters)

## Экспорт из Sublime
Для экспорта из Sublime нужно установить пакет [Pandoc Plugin for Sublime Text](https://packagecontrol.io/packages/Pandoc).
Настройка выглядит примерно так:
```yaml
{
  "user": {
    "transformations": {
      "PDF": {
        "scope": {
          "text.html": "html",
          "text.html.markdown": "markdown",
          },
        "pandoc-arguments": [
          "-s", "--toc", "--number-sections",
          "--variable", "geometry:margin=1.25in",
          "-t", "pdf",
          "--latex-engine=/usr/local/texlive/2015basic/bin/universal-darwin/pdflatex"
        ],
      },

      "Microsoft Word": {
        "scope": {
          "text.html": "html",
          "text.html.markdown": "markdown"
        },
        "pandoc-arguments": [
          "-t", "docx",
          "-s", "--toc", "--number-sections"
        ]
      }
    }
  }
}
```

1. много переделок
2. менять формы, сеткку и т.п.
3. сроки февраль
4. переделать сайт - 1.5 месяца?
5. админка?!?
6. дизайн-система
7. сентри
8. кейсы в камбодже, запрос только фото