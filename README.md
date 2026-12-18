# ege-russian-bot
Telegram bot for EGE Russian language preparation with FIPI tasks

## Запуск

Установите зависимости командой `pip install -r requirements.txt`, задайте
`TELEGRAM_TOKEN` в окружении и запустите `python bot.py`.

На чистой копии бот создаёт пять встроенных примеров. Команда
`python generate_questions.py` формирует набор шаблонных упражнений в
`data/all_questions.json`. Для загрузки нового файла перезапустите бота.

Статистика считает проверенные ответы и хранится до перезапуска процесса.
