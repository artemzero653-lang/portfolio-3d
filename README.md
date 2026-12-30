# Портфолио 3D — публикация на GitHub Pages

**Опубликовано:** https://artemzero653-lang.github.io/portfolio-3d/ (репозиторий `portfolio-3d`, ветка `main`, папка `/`).
`og:image` уже обновлён на абсолютный адрес. Ниже — инструкция на случай переезда или повтора.

Папка готова к загрузке в репозиторий GitHub: `index.html` лежит в корне, ассеты — в `assets/`.

## Что внутри

- `index.html` — сайт-портфолио (только относительные ссылки; OG-теги для превью ссылки; favicon).
- `assets/works/*.jpg` — 12 3D-слайдов 1620×2160 (6 главных + 6 характеристик).
- `assets/resume-vorobev.docx` — резюме для кнопки «Скачать резюме».
- `assets/og-cover.jpg` — обложка 1200×630 для превью ссылки в мессенджерах.
- `.nojekyll` — отключает обработку Jekyll (не обязательно, но надёжнее).
- `verify-actions.json` — сценарий браузерной проверки (модалка → листание → Esc).

Скрытую папку `.office-verify` (скриншоты проверки) загружать на GitHub не нужно.
Для загрузки удобно взять архив `github-pages.zip` — в нём только файлы сайта.

## Шаг 1. Создать репозиторий

1. Зайдите на github.com → **New repository**.
2. Имя: `portfolio` (или любое, например `site`).
3. Видимость: **Public** → **Create repository**.

## Шаг 2. Загрузить файлы

**Вариант А — без Git, через сайт GitHub:**

1. В пустом репозитории нажмите **uploading an existing file**
   (или **Add file → Upload files**).
2. Перетащите **содержимое** папки `github-pages`: `index.html`, `README.md`, папку `assets` целиком
   (и `.nojekyll`, если он виден; без него сайт тоже заработает).
3. **Commit changes**.

Важно: `index.html` должен оказаться в корне репозитория, а не во вложенной папке.

**Вариант Б — через Git (PowerShell):**

```powershell
git init
git add .
git commit -m "Портфолио 3D"
git branch -M main
git remote add origin https://github.com/ЛОГИН/portfolio.git
git push -u origin main
```

(выполнять из папки `github-pages`; `ЛОГИН` замените на свой логин GitHub).

## Шаг 3. Включить GitHub Pages

1. В репозитории: **Settings → Pages**.
2. **Build and deployment → Source: Deploy from a branch**.
3. **Branch: main**, папка **/ (root)** → **Save**.
4. Через 1–3 минуты сайт откроется по адресу:

```
https://ЛОГИН.github.io/portfolio/
```

Если назвать репозиторий `ЛОГИН.github.io`, адрес будет короче: `https://ЛОГИН.github.io/`.
Ссылка работает и на телефоне, и на компьютере.

## Шаг 4 (по желанию). Картинка-превью в Telegram

После публикации замените в `index.html` строку:

```html
<meta property="og:image" content="assets/og-cover.jpg">
```

на абсолютный адрес (Telegram надёжнее показывает превью с полным URL):

```html
<meta property="og:image" content="https://ЛОГИН.github.io/portfolio/assets/og-cover.jpg">
```

Затем сделайте коммит — в Telegram/WhatsApp у ссылки появится обложка 1200×630.

## Проверка

```bash
multitool-node --skill websites verify.cjs index.html --actions verify-actions.json
```

Сценарий проверяет 1440 и 390 px: открытие кейса → модалка → следующий слайд (`02 / 12`) → `Esc`.
После публикации откройте ссылку в инкогнито и на телефоне.

## Важно про приватность

Репозиторий публичный — телефон, e-mail и Telegram будут видны всем, у кого есть ссылка,
и могут попасть в поиск. Для отклика на вакансию это нормально, но помните об этом.

## Обновление сайта

Если поменяете резюме (`rezume-vorobev.build.cjs` → новый `.docx`), скопируйте его в
`assets/resume-vorobev.docx` и закоммитьте. Правки текста — прямо в `index.html`.
