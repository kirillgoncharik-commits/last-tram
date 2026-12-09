# Источники Cinder Shift

Это фиксированные снимки публичных проектных источников `kirillgoncharik-commits/web-games-nuts` на a3ef976931c9564cb8768fbf021373b5eed9b2a8, прочитанные 9 декабря 2026. URL/blob SHA — в `../registries/baseline.json`.

- package-alpha18.json — версии/команды исходного проекта.
- targets-alpha18.json — исторические состояния профилей; Last Tram получает свои ID и проверку.
- energy-attempts.ru.md — одна энергия/щит/попытки, приоритет над старым HP.
- campaign-arcade-score.ru.md — раздельные виды бюджета, счёт и магазин.
- rework-room-registry.json — 44 уникальные комнаты и две ветви основной кампании.
- new-world-runtime-registry.json — 40 комнат дополнительных миров и смысловые задачи.

Статусы PASS/accepted/source hash внутри этих снимков принадлежат указанным версиям донора. Они не доказывают готовность Last Tram, актуальность всех исходных сведений или нынешнее состояние публичного хоста. В source shop старое упоминание здоровья читается с поправкой energy-attempts; для новой игры применяются условия полного ТЗ.

Это не полный runtime/история донора и не все production masters. Исполнитель получает их и фиксирует provenance в M0. Не редактировать снимки ради видимого совпадения с новой игрой; новые требования и результаты хранятся отдельно.

Относительные ссылки внутри оригинальных снимков сохранены буквально и относятся к дереву донора, а не к расположению снимка в last-tram. В частности: [campaign-score.ts](https://github.com/kirillgoncharik-commits/web-games-nuts/blob/a3ef976931c9564cb8768fbf021373b5eed9b2a8/games/cinder-shift/src/session/campaign-score.ts) и [arcade-score.spec.ts](https://github.com/kirillgoncharik-commits/web-games-nuts/blob/a3ef976931c9564cb8768fbf021373b5eed9b2a8/tests/arcade-score.spec.ts).
