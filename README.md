# Public video review page

## Назначение

Папка содержит статическую HTML-страницу для публичного просмотра RouterAI video benchmark и сбора оценок от Николая.

Файл:

```text
clients/3d-ai-avatar/public-review/index.html
```

## Как работает

Страница показывает карточки видео:

- модель;
- цена попытки;
- latency;
- разрешение;
- само видео;
- оценка лица;
- оценка рук/тела;
- оценка движения;
- оценка стиля;
- пригодность для MVP;
- общий балл;
- комментарий.

Оценки сохраняются в браузере Николая через `localStorage`.

После заполнения он может нажать:

- `Скачать CSV`;
- `Скачать JSON`;
- `Скопировать итог`.

## Куда положить видео

По умолчанию HTML ожидает видео в папке:

```text
clients/3d-ai-avatar/public-review/videos/
```

Например:

```text
clients/3d-ai-avatar/public-review/videos/x-ai_grok-imagine-video_frame_images_hUKBpw9diAa6HOhrEUP3.mp4
```

## Важно

Если видео не нужно хранить в GitHub, можно заменить `file` в массиве `VIDEO_ITEMS` на публичные signed/public URLs из object storage.

Рекомендуемый вариант для клиента:

1. Залить mp4 в S3 / Яндекс Object Storage / другой публичный storage.
2. В `index.html` заменить `videos/filename.mp4` на публичные URL.
3. Развернуть страницу через GitHub Pages, Netlify, Vercel или любой статический хостинг.

## Если нужно собирать комментарии без скачивания CSV

Статический HTML сам по себе не может отправить оценки на сервер без backend/form endpoint.

Варианты:

1. оставить текущий вариант: Николай скачивает CSV/JSON и отправляет файл;
2. подключить Google Forms / Google Sheets endpoint;
3. подключить Supabase / Firebase;
4. сделать маленький backend endpoint для сохранения оценок.

Для текущего MVP самый быстрый вариант — CSV/JSON export.
