# Archeon Zero — точка сборки

Сайт-визитка **Archeon Zero**: визитка-концентратор проектов, статей и площадок,
развёрнутая на GitHub Pages и открытая по адресу **[archeonzero.ru](https://archeonzero.ru)**.

> **«Точка сборки, а не визитка»** — нижняя граница, с которой начинается движение
> вверх: проекты и тексты, которые собираются и расходятся по площадкам.

---

## Статус

- ✦ Домен подключён, `CNAME` в репозитории — сайт живёт на [archeonzero.ru](https://archeonzero.ru).
- ✦ Цикл статей **DevCrm** — разработка локальной CRM на WPF (опубликованы 00–05).
- ✦ Цикл **«ИИ как катализатор»** — четыре статьи о нейросетях и агентах.
- ✦ Раздел **«Инструменты»** открыт: веб-версия конвертера `json2txt` работает прямо на сайте.

---

## Содержимое репозитория

| Файл / папка | Что это |
|------|---------|
| `index.html` | Главная страница — визитка со всеми разделами |
| `themes.css` | Тематическая раскраска (9 тем, переключаются кнопкой) |
| `CNAME` | Кастомный домен `archeonzero.ru` |
| `sitemap.xml` · `robots.txt` | Карта сайта и правила для поисковиков |
| `articles/devcrm/` | Статьи цикла DevCrm (html + иллюстрации в `articles/devcrm/img/`) |
| `articles/ii-kak-katalizator/` | Статьи цикла об ИИ и нейросетях + иллюстрации |
| `books/mirrorvortex/` | Гипертекстовый роман «MIRROR꩜VORTEX³»: индекс и 22 главы |
| `projects/tools/` | Раздел «Инструменты»: хаб, описание и веб-версии утилит |
| `ArcheonZreborn.html` | Повесть «Archeon Z: перерождение» (текст) |
| `AZ_Glava_1.html` | Полная первая глава повести (3 части) |
| `README.md` | Этот файл |

---

## Статьи

### Цикл DevCrm — CRM на WPF

Живой лог разработки локальной CRM: от «меня парализовало перед собственным проектом»
до рабочего приложения. Без прикрас — с багами, рефакторингом и архитектурой, которая
выстраивается по ходу дела.

- ✦ [DevCrm 00 — Меня парализовало перед собственным проектом CRM на WPF](https://archeonzero.ru/articles/devcrm/devcrm-00-razrabotka-crm-na-wpf.html)
- ✦ [DevCrm 01 — Почему данные не редактируются](https://archeonzero.ru/articles/devcrm/devcrm-01-dannye-ne-redaktiruyutsya-v-crm.html)
- ✦ [DevCrm 02 — Архитектура, слои и первые модели](https://archeonzero.ru/articles/devcrm/devcrm-02-arhitektura-sloev-crm-na-wpf.html)
- ✦ [DevCrm 03 — Корзина и мягкое удаление](https://archeonzero.ru/articles/devcrm/devcrm-03-korzina-myagkoe-udalenie-crm.html)
- ✦ [DevCrm 04 — Пользователи и роли](https://archeonzero.ru/articles/devcrm/devcrm-04-polzovateli-i-roli.html)
- ✦ [DevCrm 05 — Стилизация интерфейса](https://archeonzero.ru/articles/devcrm/devcrm-05-kandovenko.html)

Стек цикла: C# / .NET 8 · WPF · MVVM · SQLite (Microsoft.Data.Sqlite).
Код проекта — в репозитории [CrmArcheonzero](https://github.com/ArcheonZero/CrmArcheonzero).

### Цикл «ИИ как катализатор»

- ✦ [Лимиты DeepSeek: что ограничили и что делать](https://archeonzero.ru/articles/ii-kak-katalizator/deepseek-limity.html)
- ✦ [Свой клиент Z.ai и GLM 5.4](https://archeonzero.ru/articles/ii-kak-katalizator/zai-chat-glm-5-4.html)
- ✦ [Kimi: лимиты и сбои](https://archeonzero.ru/articles/ii-kak-katalizator/kimi-limity-sboi.html)
- ✦ [Z.ai против DeepSeek, Qwen и Kimi](https://archeonzero.ru/articles/ii-kak-katalizator/zai-protiv-deepseek-qwen-kimi.html)

---

## Инструменты

Раздел на сайте: [archeonzero.ru/projects/tools/](https://archeonzero.ru/projects/tools/)

- **json2txt** — конвертер выгрузок переписки: JSON → TXT, CSV, HTML, MD.
  [Инструмент на сайте](https://archeonzero.ru/projects/tools/json2txt/) ·
  [Репозиторий](https://github.com/ArcheonZero/json2txt) ·
  [Релиз v1.0.0](https://github.com/ArcheonZero/json2txt/releases/tag/v1.0.0)
- **PartitionTxt** — разделение больших текстовых файлов (в разработке).
- **DocConverter** — TXT ⇄ MD ⇄ DOCX без установки офиса (в разработке).

---

## Возможности сайта

- **9 тем оформления** — классика, терминал, редакция, лёд, фрактал, мягкий,
  янтарь, изумруд, аметист. Переключаются плавающей кнопкой, выбор сохраняется
  в `localStorage`.
- **6 форм логотипа** — дерево, сфера, глобус, ловец снов, ветви, AZ-знак.
  Рекурсивный фрактал и формы на CSS-переменных (`--logo-*`) перекрашиваются под тему.
- **Разделы**: Проекты · Статьи · Площадки · Контакты.
- **Повесть** — `ArcheonZreborn.html` и `AZ_Glava_1.html` приведены к общему стилю
  главной (темы, логотип, футер).

---

## Проекты

- CRM Archeonzero (WPF) — [репозиторий](https://github.com/ArcheonZero/CrmArcheonzero)
- CRM Web — [репозиторий](https://github.com/ArcheonZero/CrmWebArcheonzero)
- Mobile CRM — [CrmBlzAZ9.Mob](https://github.com/ArcheonZero/CrmBlzAZ9.Mob) · [CrmAZAdrXam](https://github.com/ArcheonZero/CrmAZAdrXam)
- Archeonzero CMS (PHP)
- json2txt — [репозиторий](https://github.com/ArcheonZero/json2txt) · [инструмент](https://archeonzero.ru/projects/tools/json2txt/)
- LLMRouter

---

## Площадки

[Дзен](https://dzen.ru/archeonzero) · [vc.ru](https://vc.ru/id6054863) · [Teletype](https://teletype.in/@archeonzero) · [Blogger](https://archeonzero.blogspot.com) · [VK](https://vk.ru/archeonzeroclub) · [GitHub](https://github.com/ArcheonZero) · ЖЖ (LiveJournal) · LiveInternet

---

## Запуск локально

Просто откройте `index.html` в браузере:

```bash
start index.html      # Windows
open index.html       # macOS/Linux
```

Никакой сборки не нужно — статика на чистом HTML/CSS/JS.

---

## Авторство

Коммиты идут от **Archeon Zero**. Почта: archeonzero@yandex.ru
