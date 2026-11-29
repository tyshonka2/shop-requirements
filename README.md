# Онлайн-магазин з бронюванням (click & reserve) — вимоги (Lab 2)

Модель даних (Lab 1): https://github.com/tyshonka2/shop-er-model/pull/1

## Про що
Ця робота описує вимоги до системи бронювання товарів: акторів та їхні цілі. Наявні три актори: *"клієнт", "робітник", "адміністратор"*. Також описано детальні сценарії та вимоги до прецеденту UC-02 "Забронювати товар". До прецеденту наявні 4 сценарії, включно з помилковими. Ґрунтується на моделі з першої лабораторної

## Структура репозиторію
- `spec.md` — актори, цілі, UC, обраний прецедент
- `usecase/use-case.puml` + `use-case.png` — UC-діаграма (PlantUML) і рендер
- `scenarios/uc-02-reserve.feature` — сценарії UC-02 у Gherkin (user stories)
- `requirements/ears.md` — функціональні вимоги (EARS)
- `requirements/nfr.md` — нефункціональні вимоги
- `requirements/out-of-scope.md` — поза обсягом
- `requirements/traceability.md` — матриця трасування
- `audit/uc-audit.md` — аудит: розбіжності, двозначність, звірка з Lab 1
- `adr/0001-fixed-reservation-term.md` — ключове рішення
- `ai/ai-work-log.md` — слід роботи з AI
- `DEFENSE.md` — точка входу для рев'ю

## Діаграма
![UC-діаграма](usecase/use-case.png)