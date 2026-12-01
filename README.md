1⁸¹# Генератор WireMock-моков из OpenAPI/Swagger

Скрипт читает `schema.yaml` и генерирует stub-файлы для WireMock: папки `mappings/` и `__files/`.  
При повторном запуске работает инкрементально — добавляет новые эндпоинты, обновляет изменившиеся, удаляет удалённые.

---

## Подключение к проекту

### 1. Скопировать скрипт

Скопируйте файл `wiremock/generate-wiremock.js` в любую папку вашего проекта.  
Рекомендуется класть его рядом с `schema.yaml` — например, в `wiremock/`.

```
your-project/
└── wiremock/
    ├── generate-wiremock.js   ← скрипт
    └── schema.yaml            ← ваша OpenAPI/Swagger спецификация
```

### 2. Установить зависимости

Если в проекте ещё нет нужных пакетов — выполните в корне проекта:

```bash
npm install @apidevtools/swagger-parser fs-extra
```

### 3. Добавить npm-скрипт (опционально)

Выполните в корне проекта:

```bash
npm pkg set scripts.wiremock:generate="node wiremock/generate-wiremock.js"
```

Или вручную добавьте в `package.json` в блок `"scripts"`:

```json
"wiremock:generate": "node wiremock/generate-wiremock.js"
```

### 4. Подготовить схему

Положите файл `schema.yaml` (OpenAPI 3.x или Swagger 2.x) в ту же папку, что и скрипт.

---

## Запуск

```bash
# Через npm-скрипт
npm run wiremock:generate

# Или напрямую
node wiremock/generate-wiremock.js
```

После выполнения рядом со скриптом появятся:

```
wiremock/
├── generate-wiremock.js
├── schema.yaml
├── mappings/       ← stub-маппинги (по одному файлу на эндпоинт)
└── __files/        ← тела ответов в JSON
```

---

## Нестандартные пути

Скрипт принимает два опциональных аргумента:

```bash
node generate-wiremock.js [папка-со-schema.yaml] [папка-вывода]
```

Пример — схема в корне проекта, вывод в отдельную папку:

```bash
node wiremock/generate-wiremock.js . ./wiremock-output
```

---

## Поведение при повторном запуске

| Ситуация | Действие |
|---|---|
| Папка `mappings/` пуста или отсутствует | Полная генерация |
| Маппинги уже есть, схема не изменилась | Ничего не меняется |
| В схеме появился новый эндпоинт | Добавляется новый маппинг |
| Эндпоинт изменился (статус, тело ответа) | Маппинг перезаписывается |
| Эндпоинт удалён из схемы | Маппинг и файл тела удаляются |

//

## - 01.12.2026

### Добавлено
- общее
  - добавлен компонент `LazyView` (`src/shared/ui/LazyView`) с обработкой ошибок загрузки чанков (`ChunkLoadFallback`);
  - добавлена ленивая загрузка (`lazyView` + `Suspense`) для страниц админки (`Pages.tsx`) и операций кредитного продукта (`OperationViews.tsx`);
  - добавлен файл `.browserslistrc` с целевыми версиями современных браузеров (`chrome >= 90`, `edge >= 90`, `firefox >= 90`, `safari >= 15`);
  - добавлена конфигурация Storybook на базе Rsbuild (`.storybook/main.ts`, `.storybook/preview.tsx`);
  - добавлены локальные токены корпоративной темы `CORP_THEME` (`src/app/providers/constants.ts`);
- зависимости:
  - добавлена библиотека `storybook-react-rsbuild` версии `^1.0.3`;

### Изменено
- общее
  - в `rsbuild.config.ts` настроено дробление бандла по стратегии `split-by-experience` (`maxSize: 400_000`);
  - в `rsbuild.config.ts` расширен список `shared`-зависимостей Module Federation (`@admiral-ds/react-ui`, `@admiral-ds/icons`, `@vtb-rtl-acrp/shared`);
  - в `rsbuild.config.ts` отключено подключение `@admiral-ds/fonts` в production-сборке через `resolve.alias`;
  - в `rsbuild.config.ts` отключена генерация `sourceMap` в production-режиме (оставлена для `dev`-сборки);
  - обновлена конфигурация `tsconfig.json` (`target: "es2020"`, `moduleResolution: "bundler"`, `skipLibCheck: true`, исключены моки и сторис);
  - обновлены скрипты запуска и сборки Storybook в `package.json` (`storybook dev -p 6006`, `storybook build`);
- зависимости:
  - обновлена версия библиотеки `@storybook/addon-essentials` до `^8.6.14`;
  - обновлена версия библиотеки `@storybook/blocks` до `^8.6.14`;
  - обновлена версия библиотеки `@storybook/react` до `^8.6.19`;
  - обновлена версия библиотеки `storybook` до `^8.6.19`;

### Удалено
- общее
  - удалены устаревшие конфигурации Webpack и Babel (`webpack.config.js`, `babel.config.js`);
  - удалены устаревшие конфигурации Storybook на базе Webpack 5 (`.storybook/main.js`, `.storybook/preview.js`);
  - в `rsbuild.config.ts` удалён плагин `pluginNodePolyfill`;
  - удалено использование устаревшей библиотеки `@openmvtb/react-ui-kit` из `withTheme.tsx` и `declarations.d.ts`;
- зависимости:
  - удалена библиотека `@openmvtb/react-ui-kit`;
  - удалена библиотека `@rsbuild/plugin-node-polyfill`;
  - удалена библиотека `formik`;
  - удалена библиотека `yup`;
  - удалена библиотека `react-virtual`;
  - удалена библиотека `react-virtualized`;
  - удалена библиотека `enzyme-adapter-react-17`;
  - удалены устаревшие пакеты `@babel/*`, `babel-loader`, `babel-plugin-styled-components`, `@svgr/webpack`, `style-loader`, `url-loader`, `webpack`, `webpack-bundle-analyzer`, `webpack-cli`, `webpack-dev-middleware`, `webpack-dev-server`, `webpack-merge`, `webpack-middleware-swagger-faker`;
  - удалены устаревшие пакеты `@storybook/addon-actions`, `@storybook/addon-links`, `@storybook/addon-storysource`, `@storybook/builder-webpack5`, `@storybook/manager-webpack5`.
