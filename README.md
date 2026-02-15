## RAG ассистент (OpenAI и GigaChat)

Консольные RAG‑ассистенты для работы:
- **assistant_api** — через OpenAI API.
- **assistant_giga** — через GigaChat API (Сбер).

### Требования
- Python **3.11** (см. `установка python 3-11.txt`)
- Установленные зависимости:

```bash
pip install -r requirements.txt
```

### Переменные окружения (`.env` в корне проекта)
- Для OpenAI‑ассистента:
  - `OPENAI_API_KEY=your-openai-key`
- Для GigaChat‑ассистента:
  - `GIGACHAT_AUTH_KEY=your-gigachat-basic-token`

### Запуск assistant_api (OpenAI)
```bash
cd 5-8-final
py -3.11 -m venv venv_py311
.\venv_py311\Scripts\activate
pip install -r requirements.txt
cd assistant_api
python app.py
```

### Запуск assistant_giga (GigaChat)
```bash
cd 5-8-final
.\venv_py311\Scripts\activate
cd assistant_giga
python app.py
```

