# Исходный код диаграмм (PlantUML)

Файлы `src/*.puml` - текстовое описание диаграмм ЛР5. Из них генерируются изображения в `docs/diagrams/*.png`.

## Генерация

Нужны Java и `plantuml.jar` (https://plantuml.com/download). Из корня репозитория (PNG появятся рядом с исходниками в `docs/diagrams/src/`):

    java -jar plantuml.jar -tpng docs/diagrams/src/*.puml

Чтобы сложить картинки в `docs/diagrams/`, перенесите их вручную или используйте `-o ../`:

    java -jar plantuml.jar -tpng docs/diagrams/src/*.puml -o ../

Шрифт `Times New Roman` должен быть установлен в системе; иначе PlantUML подставит другой шрифт.

## Соответствие

| Исходник | Изображение | Стандарт |
|----------|-------------|----------|
| usecase.puml | usecase.png | UML (вариант использования) |
| activity.puml | activity.png | близко к ГОСТ 19.701-90, но PlantUML не рисует параллелограммы и овалы ГОСТ |
| state.puml | state.png | UML (диаграмма состояний) |
| sequence.puml | sequence.png | UML (последовательность) |

Для диаграммы активности точное совпадение с ГОСТ 19.701-90 даёт графический редактор (Visio), PlantUML передаёт только структуру и условия.
