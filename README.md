# Озвучка текста — бесплатно, без кредитов

Текст → mp3 + субтитры (.srt), по желанию сразу видео с озвучкой.
Голоса — нейро-голоса Microsoft Edge (через [edge-tts](https://github.com/rany2/edge-tts)), работа — в GitHub Actions. Бесплатно для публичного репозитория.

## С телефона

Открой `https://<логин>.github.io/voiceover/`, вставь текст, нажми «Озвучить». Через ~30–60 секунд появится плеер и ссылки на скачивание.

Один раз нужно:
1. **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
2. Создать токен: **Settings (профиля) → Developer settings → Fine-grained tokens → Generate**. Repository access: только `voiceover`. Permissions → **Actions: Read and write**. Скопировать токен.
3. На странице открыть «Настройки» и вставить токен. Он хранится только в браузере.

## Без страницы

Вкладка **Actions → voice → Run workflow**, вставить текст, Run. Готовые файлы — во вкладке **Releases**.

## Голоса

Светлана, Дмитрий (рус), Айгуль, Даулет (каз), а ещё мультиязычные Andrew, Brian, Ava, Emma — они тоже читают по-русски, звучат живее.

Видео: дай прямую ссылку на .mp4 — звук заменится озвучкой.
