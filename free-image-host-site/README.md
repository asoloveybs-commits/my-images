# Бесплатный сайт-хостинг для изображений

Этот шаблон можно загрузить на GitHub Pages и использовать как бесплатный хостинг картинок.

## Структура

```txt
free-image-host-site/
├── index.html
├── assets/
│   └── style.css
└── images/
    └── сюда загружать картинки
```

## Как запустить бесплатно через GitHub Pages

### 1. Создай аккаунт GitHub
https://github.com

### 2. Создай новый репозиторий
Например:

```txt
my-images
```

Важно: репозиторий должен быть **Public**.

### 3. Загрузи файлы из этого архива
Загрузи:

```txt
index.html
assets/style.css
images/
```

### 4. Включи GitHub Pages

В репозитории открой:

```txt
Settings → Pages
```

Выбери:

```txt
Source: Deploy from a branch
Branch: main
Folder: /root
```

Нажми Save.

### 5. Получи ссылку сайта

Через 1–3 минуты сайт будет доступен примерно так:

```txt
https://USERNAME.github.io/my-images/
```

## Как получить ссылку на картинку

Если ты загрузил файл:

```txt
images/banner-1.png
```

То прямая ссылка будет:

```txt
https://USERNAME.github.io/my-images/images/banner-1.png
```

## Как вставить картинку на другой сайт

### HTML

```html
<img src="https://USERNAME.github.io/my-images/images/banner-1.png" alt="Banner">
```

### CSS background

```css
background-image: url("https://USERNAME.github.io/my-images/images/banner-1.png");
```

## Рекомендации по именам файлов

Хорошо:

```txt
world-cup-banner.webp
promo-bg.jpg
boosted-odds-card.png
```

Плохо:

```txt
баннер 1 финал!!!.png
photo new copy (3).jpg
```

Лучше использовать:
- латиницу
- маленькие буквы
- дефисы вместо пробелов
- форматы `.webp`, `.jpg`, `.png`

## Важное

GitHub Pages подходит для обычных изображений, баннеров, промо и фонов.

Не используй его для:
- приватных файлов
- документов с персональными данными
- очень тяжелых видео
- незаконного или чужого контента без прав
