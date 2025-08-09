
# CapIntel AI (GPT-5 • STOOQ V2)

- Тикер **всегда** переводится в ВЕРХНИЙ регистр (QQQ, AMD и т.п.).
- Источник данных выводится в интерфейсе: Yahoo / Yahoo(вариант) / Stooq.
- Если Yahoo пусто — **гарантированный** фолбэк на Stooq (5y 1d).
- Остальное: авто-горизонт, дальние цели, стиль, скрытая методика.

Запуск:
1) `pip install -r requirements.txt`
2) `.streamlit/secrets.toml` → `OPENAI_API_KEY = "sk-..."`
3) `streamlit run app.py`
