neo-design-patterns-hw-09
Домашнє завдання з Design Patterns

У проєкті реалізовано два патерни:

Template Method (Шаблонний метод)
Iterator (Ітератор)

Система завантажує дані користувачів з API та експортує їх у формати CSV, JSON та XML.

Структура проєкту
src/
├── exporters/
├── iterators/
├── data/
├── main.ts
└── main-iterate.ts
Реалізація Template Method

Базовий клас DataExporter містить шаблонний метод export(), який виконує кроки у фіксованій послідовності:

load()
transform()
beforeRender()
render()
afterRender()
save()

Для кожного формату створено окремий клас:

CsvExporter
JsonExporter
XmlExporter

Для додавання нового формату достатньо створити новий клас, успадкований від DataExporter, та реалізувати методи render() і save().

Реалізація Iterator

Для обходу згенерованих файлів створені окремі ітератори:

CsvIterator
JsonIterator
XmlIterator

Кожен ітератор читає відповідний файл, перетворює дані у масив UserData та підтримує конструкцію:

for (const user of iterator) {
  console.log(user);
}
Встановлення
npm install
Експорт даних
npx ts-node src/main.ts

Після запуску створюються файли:

dist/users.csv
dist/users.json
dist/users.xml
Використання ітераторів
npx ts-node src/main-iterate.ts
Приклад виводу
--- CSV ---
{ id: 5, name: 'Chelsey Dietrich', ... }

--- JSON ---
{ id: 5, name: 'Chelsey Dietrich', ... }

--- XML ---
{ id: 5, name: 'Chelsey Dietrich', ... }
Технології
TypeScript
Node.js
Template Method Pattern
Iterator Pattern