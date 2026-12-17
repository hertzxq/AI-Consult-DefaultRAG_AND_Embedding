# AI Consult

Консольный помощник для поддержки SaaS-сервиса. Отвечает на русском языке со ссылками на фрагменты документации. В режиме поиска можно посмотреть, какие тексты получит языковая модель.

**Python · LangChain · PostgreSQL · pgvector**

![Вывод режима поиска с тестовыми данными](docs/search.png)

На примере показан вывод CLI для документов из репозитория. Результаты поиска подставлены для демонстрации, идентификаторы и расстояния условные.

## Что попробовать

| Команда | Назначение |
| --- | --- |
| `python main.py index` | Загрузить [Markdown-документы](data/docs/) в PostgreSQL. Повторный запуск добавит дубликаты. |
| `python main.py search` | Ввести «Как восстановить пароль?» и посмотреть найденные фрагменты. Чем меньше расстояние, тем ближе документ к запросу. |
| `python main.py` | Повторить вопрос и сопоставить номера источников в ответе с выдачей поиска. |

## Как устроен поиск

[Индексатор](main.py) сохраняет каждый документ целиком вместе с вектором из 768 чисел. Для вопроса вычисляется вектор той же размерности. PostgreSQL выбирает до пяти ближайших документов по косинусному расстоянию.

В режиме ответа LangChain передаёт модели тексты и идентификаторы документов. Инструкция просит указать источники в квадратных скобках и сообщить, если в базе нет ответа. Проверить обоснованность ответа можно через режим поиска.

## Запуск

Нужны Python 3.12, Docker и OpenAI-совместимый провайдер с поддержкой чата и эмбеддингов размерности 768. В примере используется Tokenator.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
docker run -d --name ai-consult-db \
  -e POSTGRES_USER=course \
  -e POSTGRES_PASSWORD=course \
  -e POSTGRES_DB=ai_course \
  -p 127.0.0.1:55433:5432 \
  -v ai-consult-data:/var/lib/postgresql/data \
  pgvector/pgvector:pg17
```

Создайте файл `.env` рядом с `main.py`.

```dotenv
CHAT_MODEL_API_KEY=your_tokenator_key
OPENAI_BASE_URL=https://api.tokenator.top/v1
CHAT_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=768
DATABASE_URL=postgresql://course:course@127.0.0.1:55433/ai_course
```

Дождитесь готовности PostgreSQL, загрузите документы и запустите чат.

```bash
python main.py index
python main.py
```

Для выхода нажмите **Ctrl+C**. Версия с API, потоковой передачей ответов и инструментами доступна в [AI Assistant](https://github.com/hertzxq/AI-Assistant).
