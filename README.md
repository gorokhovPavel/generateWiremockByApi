⁸¹# Генератор WireMock-моков из OpenAPI/Swagger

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

Руководство по настройке Storybook 8 на базе Rsbuild / Rspack (с нуля)

Данная инструкция предназначена для развёртывания **Storybook 8** в проекте на базе **`@rsbuild/core@1.1.9`** и **Module Federation** без использования Webpack и без восстановления старой конфигурации из Git.

---

## 1. Установка зависимостей

Для корректной совместимости с `@rsbuild/core@1.1.9` используется линейка **`storybook-react-rsbuild@1.x`** и **Storybook v8**.

Выполните в корне проекта:

```bash
npm install -D storybook@^8.6.0 storybook-react-rsbuild@^1.2.0 @storybook/addon-essentials@^8.6.0 @storybook/blocks@^8.6.0
```

> **Примечание для корпоративного контура (Nexus / Artifactory):**
> Если конкретная минорная версия `8.6.0` или `1.2.0` отсутствует в корпоративном репозитории, установите ближайшую доступную версию из ветки `8.x` (для `storybook` и аддонов) и `1.x` (для `storybook-react-rsbuild`). Не ставьте `storybook-react-rsbuild@2.x` или `3.x`, так как они требуют `@rsbuild/core >= 1.5.0`.

---

## 2. Создание конфигурации `.storybook/`

Создайте в корне проекта папку **`.storybook`** и добавьте в неё два файла: `main.ts` и `preview.tsx`.

### 2.1. `.storybook/main.ts`

`storybook-react-rsbuild` автоматически подхватывает настройки из вашего `rsbuild.config.ts` (алиас `~`, `styled-components`, переменные окружения `source.define` и т.д.).

Чтобы плагин **Module Federation** (`pluginModuleFederation`) из `rsbuild.config.ts` не мешал локальной сборке изолированного Storybook, в хуке `rsbuildFinal` рекомендуется отфильтровать его из списка плагинов:

```ts
import type { StorybookConfig } from 'storybook-react-rsbuild';

const config: StorybookConfig = {
  stories: ['../src/**/*.stories.@(js|jsx|mjs|ts|tsx)'],
  addons: ['@storybook/addon-essentials'],
  framework: {
    name: 'storybook-react-rsbuild',
    options: {},
  },
  rsbuildFinal: (rsbuildConfig) => {
    // Исключаем плагин Module Federation при запуске Storybook,
    // чтобы избежать конфликтов инициализации remoteEntry и shared-модулей
    if (rsbuildConfig.plugins) {
      rsbuildConfig.plugins = rsbuildConfig.plugins.filter((plugin) => {
        if (!plugin || typeof plugin !== 'object' || !('name' in plugin)) {
          return true;
        }
        return !String(plugin.name).toLowerCase().includes('federation');
      });
    }

    return rsbuildConfig;
  },
};

export default config;
```

### 2.2. `.storybook/preview.tsx`

Подключите глобальный декоратор темы на базе **`@admiral-ds/react-ui`** и локальной константы **`CORP_THEME`** (из `src/app/providers/withTheme/constants.ts`), чтобы все UI-компоненты и `styled-components` отображались идентично основному приложению:

```tsx
import type { Preview } from '@storybook/react';
import React from 'react';
import { ThemeProvider } from 'styled-components';
import {
  LIGHT_THEME as ADMIRAL_LIGHT_THEME,
  FontsVTBGroup,
  DropdownProvider,
  type Theme,
} from '@admiral-ds/react-ui';
import { merge } from 'lodash';

import { CORP_THEME } from '../src/app/providers/withTheme/constants';

const storybookTheme = merge({}, CORP_THEME, {
  ...ADMIRAL_LIGHT_THEME,
  shape: { borderRadiusKind: 'Border radius 8' },
} as Theme);

const preview: Preview = {
  parameters: {
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
  },
  decorators: [
    (Story) => (
      <ThemeProvider theme={storybookTheme}>
        <DropdownProvider>
          <FontsVTBGroup />
          <Story />
        </DropdownProvider>
      </ThemeProvider>
    ),
  ],
};

export default preview;
```

> **Совет:** Обратите внимание на первый аргумент `{}` в `merge({}, CORP_THEME, ...)`. Передача пустого объекта первым аргументом гарантирует, что исходный объект `CORP_THEME` не будет мутироваться при ререндерах историй.

---

## 3. Настройка `package.json` и `tsconfig.json`

### 3.1. Добавление скриптов в `package.json`

Добавьте команды запуска и сборки Storybook в секцию `"scripts"` файла `package.json`:

```json
{
  "scripts": {
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build"
  }
}
```

### 3.2. Проверка `tsconfig.json`

Убедитесь, что в `tsconfig.json` в секции `"exclude"` **оставлены** `**/*.stories.tsx` и `**/*.stories.ts`:
- Это защищает продакшен-сборку (`npm run build`) от лишней проверки сторисов и попадания их в бандл.
- Сам Storybook при запуске `npm run storybook` использует собственную компиляцию через SWC/Rspack и не зависит от `exclude` в корневом `tsconfig.json`.

---

## 4. Проверка запуска

1. Запустите dev-сервер Storybook:
   ```bash
   npm run storybook
   ```
2. Дождитесь открытия браузера по адресу `http://localhost:6006` и проверьте отображение существующих историй (например, `src/shared/ui/Layout/ui.stories.tsx`).
3. При необходимости проверьте статическую сборку Storybook для CI/CD:
   ```bash
   npm run build-storybook
   ```