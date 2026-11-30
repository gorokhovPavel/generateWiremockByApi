⁹⁸i# Генератор WireMock-моков из OpenAPI/Swagger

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

1. Разбей импорты из ~/pages/retail-loan-product/operations в lazyPages.ts:
Вместо импорта из общего индекса:
import('~/pages/retail-loan-product/operations').then((m) => m.CoBorrowersAdjustmentPage)
укажи прямой путь до конкретной подпапки операции (например, '~/pages/retail-loan-product/operations/co-borrowers-adjustment'). Тогда эти 662 модуля мгновенно рассыплются на 15–20 мелких чанков и уйдут из главного бандла!
2. Переведи три страницы продуктов в lazyPages.ts:
RetailLoanProductPage, RetailEscrowProductPage и RetailLcProductPage — они рендерятся только при выборе конкретного продукта в роутере, поэтому им в синхронном каркасе делать нечего.
Поправь пути для retail-loan-product/operations в lazyPages.ts (чтобы импорт шел из конкретных подпапок, а не из общего index.ts) и переведи три *ProductPage в lazy — присылай скриншот нового анализатора, посмотрим, как сдуется главный чанк!



1. Разбей импорты из ~/pages/retail-loan-product/operations в lazyPages.ts:
Вместо импорта из общего индекса:
import('~/pages/retail-loan-product/operations').then((m) => m.CoBorrowersAdjustmentPage)
укажи прямой путь до конкретной подпапки операции (например, '~/pages/retail-loan-product/operations/co-borrowers-adjustment'). Тогда эти 662 модуля мгновенно рассыплются на 15–20 мелких чанков и уйдут из главного бандла!
2. Переведи три страницы продуктов в lazyPages.ts:
RetailLoanProductPage, RetailEscrowProductPage и RetailLcProductPage — они рендерятся только при выборе конкретного продукта в роутере, поэтому им в синхронном каркасе делать нечего.
Поправь пути для retail-loan-product/operations в lazyPages.ts (чтобы импорт шел из конкретных подпапок, а не из общего index.ts) и переведи три *ProductPage в lazy — присылай скриншот нового анализатора, посмотрим, как сдуется главный чанк!


 План оптимизации проекта: зачистка зависимостей и уменьшение бандла (Rsbuild)

Данный документ содержит пошаговый план удаления устаревших зависимостей (Webpack, Storybook 7, неиспользуемых плагинов) и оптимизации размера итоговой сборки (`dist/`) на базе **Rsbuild**.

---

## Этап 1. Безопасная зачистка `package.json` и мертвого кода

На этом этапе удаляются только те пакеты и файлы, которые гарантированно не участвуют в продакшен-сборке Rsbuild и тестах Vitest.

### 1. Удаление лишних файлов и папок из корня проекта
Удалите следующие устаревшие артефакты:
- Папку `.storybook/` (конфиг написан под сломанный Storybook 7 на Webpack 5; при переходе на `storybook-react-rsbuild` в следующем спринте конфиг будет создаваться заново).
- Файл `webpack.config.js`.

### 2. Очистка и исправление `scripts` в `package.json`
1. **Замените `webpack serve` на `rsbuild dev`** в скрипте `start:wiremock-mac` (строка 32):
   ```json
   "start:wiremock-mac": "cross-env NODE_ENV=development WIREMOCK_MODE=true TSC_WATCHFILE=UseFsEventsWithFallbackDynamicPolling rsbuild dev --open"
   ```
2. **Удалите мертвые скрипты Storybook** (используют устаревшие команды 6-й версии):
   - `"storybook": "start-storybook -p 6006"`
   - `"build-storybook": "build-storybook"`

### 3. Удаление гарантированного мусора из `devDependencies`
Выполните в терминале одну команду для удаления Webpack, лоадеров, плагинов, сломанного Storybook и лишних пакетов:

```bash
npm uninstall webpack webpack-cli webpack-dev-middleware webpack-dev-server webpack-manifest-plugin webpack-merge webpack-middleware-swagger-faker webpack-bundle-analyzer clean-webpack-plugin copy-webpack-plugin dotenv-webpack fork-ts-checker-webpack-plugin html-webpack-plugin mini-css-extract-plugin terser-webpack-plugin babel-loader css-loader file-loader sass-loader style-loader url-loader @svgr/webpack @storybook/addon-essentials @storybook/addon-links @storybook/addon-storysource @storybook/builder-webpack5 @storybook/manager-webpack5 @storybook/react @originjs/vite-plugin-federation solid-js
```

> **Примечание по Vite и Vitest:** Пакеты `vite`, `vitest`, `@vitest/*`, `vite-tsconfig-paths` и `vite-plugin-svgr` **оставляем**, так как они используются в `vitest.config.ts` для прогона тестов.

### 4. Проверка кандидатов на удаление по проекту (`src/` и тесты)

1. **Конфиг и пакеты Babel (`babel.config.js`):**
   - Временно переименуйте `babel.config.js` в `_babel.config.js` (Rsbuild использует SWC и не читает этот файл).
   - Запустите `npm test`. Если Vitest успешно прогоняет все тесты без Babel, удалите `_babel.config.js` и выполните:
     ```bash
     npm uninstall @babel/core @babel/plugin-proposal-class-properties @babel/plugin-proposal-decorators @babel/plugin-proposal-nullish-coalescing-operator @babel/plugin-proposal-optional-chaining @babel/plugin-proposal-private-methods @babel/plugin-proposal-private-property-in-object @babel/plugin-syntax-dynamic-import @babel/plugin-transform-runtime @babel/preset-env @babel/preset-react @babel/preset-typescript @babel/runtime-corejs3 @babel/traverse babel-plugin-macros babel-plugin-styled-components babel-polyfill babel-preset-react-app
     ```
2. **Enzyme (устаревший инструмент тестирования для React 17):**
   - Выполните поиск по проекту слова `enzyme`.
   - Если все тесты уже написаны на `@testing-library/react`, удалите пакеты:
     ```bash
     npm uninstall enzyme enzyme-to-json @wojtekmaj/enzyme-adapter-react-17
     ```
3. **Дубликаты библиотек для дат и утилит (`dayjs` и `lodash`):**
   - **Даты:** В `rsbuild.config.ts` уже настроен `ContextReplacementPlugin` для `date-fns`. Найдите все импорты `from 'dayjs'`, переведите их на `date-fns` и удалите `dayjs`:
     ```bash
     npm uninstall dayjs
     ```
   - **Lodash:** В `rsbuild.config.ts` включена подмена `lodash` на `lodash-es`, но в `package.json` установлены оба пакета. Замените импорты `from 'lodash'` на `from 'lodash-es'` (или нативные методы JS) и удалите CommonJS-версию:
     ```bash
     npm uninstall lodash @types/lodash
     ```

**Контрольная точка Этапа 1:** Выполните `npm run build` и `npm test`, убедитесь, что сборка и тесты проходят без ошибок, и зафиксируйте изменения коммитом.

---

## Этап 2. Оптимизация сборки через конфигурационные файлы

Цель этапа — убрать избыточные полифиллы и дублирование библиотек между `remoteEntry.js` и основным бандлом.

### 1. Отказ от транспиляции в ES5 (`tsconfig.json` + `package.json`)
Сейчас в `tsconfig.json` указан `"target": "es5"`, а в `rsbuild.config.ts` включен `polyfill: 'usage'`, из-за чего в сборку попадает большое количество полифиллов `core-js`.

1. В **`tsconfig.json`** замените `"target": "es5"` на `"target": "es2020"`.
2. В **`package.json`** (в корень объекта, на уровень с `"dependencies"`) добавьте `browserslist` под современные версии браузеров:
   ```json
   "browserslist": [
     "chrome >= 90",
     "edge >= 90",
     "firefox >= 90",
     "safari >= 15"
   ]
   ```

### 2. Отключение `pluginNodePolyfill()` в `rsbuild.config.ts`
В `rsbuild.config.ts` (строка 107) подключен `pluginNodePolyfill()`, который добавляет в браузерную сборку тяжелые полифиллы модулей Node.js (`buffer`, `crypto`, `stream`, `process` и др.).

1. Закомментируйте `pluginNodePolyfill()` в `rsbuild.config.ts`.
2. Соберите проект (`npm run build`) и проверьте работу приложения в браузере.
3. Если в консоли браузера нет ошибок `Buffer is not defined` или `process is not defined`, удалите импорт/вызов плагина из конфига и удалите пакет:
   ```bash
   npm uninstall @rsbuild/plugin-node-polyfill
   ```

### 3. Устранение дублирования зависимостей в Module Federation (`rsbuild.config.ts`)
Сейчас в `rsbuild.config.ts` (строки 244–269) для всех библиотек в `shared` указан параметр `eager: true`. Из-за этого `react-dom` и `styled-components` вшиваются целиком прямо в `remoteEntry.js` (598 КБ), дублируя код в основном бандле. Кроме того, в `shared` не вынесены другие общие библиотеки (`effector`, `axios`, `react-router-dom`).

1. Если микрофронт загружается **только внутри хост-приложения** (в dev-режиме федерация у вас отключена через `isDevMode ? undefined : ...`), уберите `eager: true` из объектов `shared`.
2. Добавьте в `shared` общие для хоста и ремоута зависимости:

```ts
shared: {
  react: {
    requiredVersion: deps['react'],
    singleton: true,
  },
  'react-dom': {
    requiredVersion: deps['react-dom'],
    singleton: true,
  },
  'styled-components': {
    requiredVersion: deps['styled-components'],
    singleton: true,
  },
  effector: {
    requiredVersion: deps['effector'],
    singleton: true,
  },
  'effector-react': {
    requiredVersion: deps['effector-react'],
    singleton: true,
  },
  axios: {
    requiredVersion: deps['axios'],
    singleton: true,
  },
  'react-router-dom': {
    requiredVersion: deps['react-router-dom'],
    singleton: true,
  },
  '@vtb-ermo/authorization': {
    requiredVersion: deps['@vtb-ermo/authorization'],
    singleton: true,
  },
  '@vtb-ermo/notifications': {
    requiredVersion: deps['@vtb-ermo/notifications'],
    singleton: true,
  },
},
```

**Контрольная точка Этапа 2:** Запустите `npm run build:analyze` и сравните итоговый вес чанков и `remoteEntry.js` с исходными значениями (7.67 МБ).

---

## Этап 3. Точечная оптимизация кода (уменьшение тяжелых чанков)

По результатам анализа бандла два самых тяжелых чанка формируются из-за дублирования UI-китов и отсутствия ленивой загрузки внутри крупного модуля.

### 1. Миграция со старого UI-кита `@openvtb/react-ui-kit` (экономия ~700–800 КБ)
В бандле одновременно присутствуют старый кит `@openvtb/react-ui-kit` и актуальный `@admiral-ds/react-ui` (чанк `1140...js` весит 1.48 МБ).

1. Найдите поиском по папке `src/` все импорты из пакетов:
   - `@openvtb/react-ui-kit`
   - `@openvtb/admiral-icons`
   - `@openvtb/fonts`
2. Замените оставшиеся компоненты и иконки на аналоги из `@admiral-ds/react-ui` и `@admiral-ds/icons`.
3. Удалите старый UI-кит из `dependencies`:
   ```bash
   npm uninstall @openvtb/react-ui-kit @openvtb/admiral-icons @openvtb/fonts
   ```

### 2. Code Splitting для модуля `administration` (чанк `336...js` — 1.79 МБ)
Точка входа `./ACRP` (`src/app/exposes/administration/index.tsx`) сейчас подтягивает 1762 модуля одним монолитным чанком.

1. Откройте `src/app/exposes/administration/index.tsx` (и вложенные роуты/табы этого модуля).
2. Вынесите вложенные страницы, вкладки и тяжелые модальные окна в ленивую загрузку через `React.lazy` и `Suspense`:
   ```tsx
   import React, { Suspense } from 'react';

   const HeavySubPage = React.lazy(() => import('./pages/HeavySubPage'));

   // Внутри JSX:
   <Suspense fallback={<div>Загрузка...</div>}>
     <HeavySubPage />
   </Suspense>
   ```
3. Проверьте после пересборки через `npm run build:analyze`, что монолитный чанк `336` разделился на несколько небольших асинхронных чанков.