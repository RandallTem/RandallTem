# Привет, я Артем Васильев

Пишу коммерческий бэкенд на Go с 2021 года, сейчас также делаю ИИ-ассистентов, Telegram-ботов и автоматизации. За годы в продакшене привык строить сервисы, которые стабильно работают под нагрузкой, а не только на демо.

Простые связки и прототипы собираю на n8n и Albato, это быстро и недорого. Если задача сложнее (нетипичные API, высокая нагрузка, своя база данных или требования к безопасности), пишу полноценный сервис на Go или Python. Не придётся переделывать всё с нуля, когда no-code перестанет справляться.

Качество ответов нейросети проверяю тестовыми наборами вопросов и метриками, а не по ощущениям. Например, среди моих проектов есть Telegram-бот для разбора PDF-документации сторонних API: загружаете файл, и за минуту он отвечает на вопрос «какие поля обязательны и какие пробелы помешают интеграции?».

## Чем могу помочь

1. **ИИ-ассистенты по базе знаний (RAG).** Отвечают клиентам и сотрудникам по вашим документам, регламентам и прайсам со ссылкой на источник. Частые запросы кэширую для скорости и экономии токенов.
2. **Мультимодальные боты и парсинг.** Разбирают PDF, скриншоты и голосовые сообщения, мониторят сайты конкурентов и выгружают отчёты в таблицы.
3. **Интеграции и бэкенд.** Связываю Telegram, формы, таблицы, CRM, базы данных и внешние API в единый стабильный процесс.
4. **Подбор модели под задачу и бюджет.** Работаю со всеми актуальными моделями, в том числе GigaChat, YandexGPT, OpenAI, DeepSeek, Qwen, Kimi и другими.

Перед стартом согласуем ТЗ и критерии приёмки, на каждом этапе показываю промежуточный результат. Ошибки в своём коде после сдачи исправляю бесплатно.

## Стек и инструменты

| Направление | Технологии |
|---|---|
| Backend | Go, Python, FastAPI, REST API, SQL, SQLite, PostgreSQL, Git |
| LLM и промпт-инжиниринг | OpenAI API, GigaChat, YandexGPT, DeepSeek, Qwen, Kimi и другие модели, структурированный вывод, Vision, Whisper |
| RAG и оценка качества | Pinecone, ChromaDB, локальное кэширование, оценка метрик RAGAS |
| Боты, парсинг и автоматизация | Telegram Bot API (`telebot.v3`, `pyTelegramBotAPI`), n8n, Albato, Selenium, PyMuPDF, PyQt6 |

## Избранные проекты (личные и учебные кейсы)

| Проект | Что решает и измеримый результат | Стек |
|---|---|---|
| [PEr08_RAG_Assistant](https://github.com/RandallTem/PEr08_RAG_Assistant) | RAG-ассистент по технической документации (1 632 чанка) с кэшем SQLite и оценкой RAGAS на 101 вопросе: `Hit@5 = 90.1%`, `Context Precision = 0.97`, `Faithfulness = 0.89` | Go, OpenAI, Pinecone, SQLite, RAGAS |
| [PEm04_Multimodal_Assistant](https://github.com/RandallTem/PEm04_Multimodal_Assistant) | Telegram-бот для аудита PDF-документации сторонних API: за ~1 минуту находит противоречия, генерирует Go-структуры и список вопросов вендору | Python, Telegram Bot API, OpenAI Vision, PyMuPDF |
| [PEm08_Competitor_Monitor](https://github.com/RandallTem/PEm08_Competitor_Monitor) | Мультимодальный анализатор конкурентов (сайты, скриншоты, PDF) с пакетным обходом `/parse_all`, веб-интерфейсом и Windows-приложением `.exe` | Python, FastAPI, OpenAI Vision, Selenium, PyQt6 |
| [PEm07_Multimodality_and_Vibecoding](https://github.com/RandallTem/PEm07_Multimodality_and_Vibecoding) | RoomVision: веб-сервис редизайна интерьеров по фото комнаты и тексту или голосу (Whisper + Vision + редактирование изображения) | Go, React, TypeScript, Vite, OpenAI |
| [PEm06_Vibecoding](https://github.com/RandallTem/PEm06_Vibecoding) | Лёгкий Telegram-бот-консультант на Go с российским GigaChat API (автообновление OAuth-токенов, работа в контуре РФ без VPN) | Go, `telebot.v3`, GigaChat API |
| [NC1vc4_GiftBox_Configurator](https://github.com/RandallTem/NC1vc4_GiftBox_Configurator) | Интерактивный веб-конструктор подарочных наборов со сметой, скидкой и экспортом CSV ([живое демо](https://randalltem.github.io/NC1vc4_GiftBox_Configurator/)) | HTML, CSS, JavaScript, GitHub Pages |

## Статистика GitHub

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=RandallTem&show_icons=true&theme=tokyonight&hide_border=true" alt="Статистика GitHub RandallTem" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RandallTem&layout=compact&theme=tokyonight&hide_border=true" alt="Основные языки RandallTem" height="165" />
</p>

## Контакты и площадки

1. **Telegram:** [@artem_ai_go](https://t.me/artem_ai_go)
2. **Telegram-канал с кейсами:** [@artem_ai_go_dev](https://t.me/artem_ai_go_dev)
3. **Email:** vao7263255@gmail.com
4. **FL.ru:** [fl.ru/users/vao7263255](https://www.fl.ru/users/vao7263255/)
5. **Kwork:** [kwork.ru/user/artem-vasilev](https://kwork.ru/user/artem-vasilev)
6. **Маркетплейс Zerocoder:** [marketplace.zerocoder.ru/zerocoder/25318](https://marketplace.zerocoder.ru/zerocoder/25318)
