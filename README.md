# AI Consult — RAG-ассистент поддержки

Консольный ассистент отвечает на вопросы о демонстрационном SaaS-сервисе по базе знаний. Например, он может найти инструкцию по восстановлению пароля и указать, какие фрагменты использовал в ответе.

## Как работает

1. При индексации скрипт читает Markdown-файлы из `data/docs/`, получает эмбеддинги и сохраняет тексты вместе с векторами в PostgreSQL с расширением pgvector.
2. При вводе вопроса скрипт получает его эмбеддинг и выбирает пять ближайших документов по косинусному расстоянию.
3. LangChain передаёт вопрос и найденные тексты чат-модели. Модель формулирует ответ и указывает ID использованных фрагментов.

## Запуск

Понадобятся Python 3.14, запущенный Docker и API-ключ Tokenator.

### 1. Установить зависимости

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Запустить PostgreSQL

Если база проекта уже запущена на порту `55432`, используй её. Для новой базы выполни:

```bash
docker run -d --name ai-consult-db \
  -e POSTGRES_USER=course \
  -e POSTGRES_PASSWORD=course \
  -e POSTGRES_DB=ai_course \
  -p 127.0.0.1:55432:5432 \
  -v ai-consult-data:/var/lib/postgresql/data \
  pgvector/pgvector:pg17
```

Если Docker требует повышенных прав, добавь `sudo` перед командой. Чтобы запустить этот же контейнер после остановки, используй `docker start ai-consult-db`.

### 3. Настроить `.env`

Создай файл `.env` рядом с `main.py` и подставь свой ключ:

```dotenv
CHAT_MODEL_API_KEY=your_tokenator_key
OPENAI_BASE_URL=https://api.tokenator.top/v1
CHAT_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=768
DATABASE_URL=postgresql://course:course@127.0.0.1:55432/ai_course
```

### 4. Загрузить документы и задать вопрос

Один раз проиндексируй документы для новой базы:

```bash
python main.py index
```

Каждый повторный запуск индексации добавляет те же документы ещё раз.

```bash
python main.py
```

На приглашение `Введите вопрос:` введи, например, «Как восстановить пароль?». Для выхода нажми `Ctrl+C`.
