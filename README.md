# Hello World — Angular 17 + TypeScript

## Структура проекта

```
hello-world-app/
├── angular.json               # Конфигурация Angular CLI
├── package.json               # Зависимости
├── tsconfig.json              # Конфигурация TypeScript
└── src/
    ├── index.html             # Корневой HTML
    ├── main.ts                # Bootstrap (Standalone API)
    ├── styles.css             # Глобальные стили
    └── app/
        ├── app.component.ts   # Корневой компонент
        ├── app.component.html # Шаблон компонента
        └── app.component.css  # Стили компонента
```

## Запуск локально

```bash
npm install
ng serve
```

Открыть в браузере: http://localhost:4200

## Сборка для продакшна

```bash
ng build
```

Артефакты сборки — в папке `dist/hello-world-app/`.

## Технологический стек

- **Angular 17** — Standalone Component API (без NgModule)
- **TypeScript 5.2**
- **Angular CLI 17**
