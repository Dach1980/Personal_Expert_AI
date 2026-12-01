# Контрольная точка обработки PDF — 2026-12-01

Испытания рабочего локального стенда; исходный код PEA 61e46ac1e253f854a7b209c4a4a0915ae9ddbc14. Доработки отложены до завершения полного исследования Bionic по требованию владельца.

- HTTP 413 устранён локальным Stack Operator v1.2.3 с client_max_body_size 100m в OIDC catch-all location; контрольный PDF 4 976 837 байт успешно принят через Bionic, поставлен в очередь.
- Worker: succeeded, первая попытка, 13.953 с; 30 страниц, 1427 фрагментов, 52 артефакта; оригинал проверен SHA. Извлечение: 1311 text_block, 30 page, 30 structured_page, 30 page_render, 21 image, 5 ocr_text.
- Качество: повреждённый русский текст в native extraction и штатном Xberg. OCR включается по длине/плотности, не по качеству текста. На страницах 5/12/13 Tesseract rus+eng при 180 DPI confidence 88.81/93.37/93.88; на чертеже стр.16 77.32. Confidence не равна точности. При 300 DPI преимущества на этих страницах не подтверждены.
- Предложения: проверка качества native text, выбор OCR по странице/области, provenance raw/canonical, исключение повреждённых фрагментов из поиска, визуальный эталон, инженерная структура и геометрия, регрессионные тесты. Не выполнять до завершения исследования.
- PEA API, PostgreSQL, миграция 0017 и локальный non-superuser runtime проверены; полная live-проверка RLS и безопасности ещё не проведена. Interactive pea_search с цитатами не реализован; не дублировать агент Bionic.
- Полный журнал, backlog и следующий тест: [Bionic capability audit](https://github.com/Dach1980/bionic-personal-expert-ai/blob/main/docs/BIONIC_CAPABILITY_AUDIT_2026-12-01.md).
