⁸1⁸¹# Генератор WireMock-моков из OpenAPI/Swagger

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

# Инструкция: Честный бенчмарк скорости сборки и веса бандла (Windows / PowerShell)

## 1. Правила честного замера
* Перед запуском теста убедись, что в соседних вкладках терминала не запущен dev-сервер (порт `3002` должен быть свободен).
* При переключении между старой и новой ветками обязательно выполняй `npm ci` (или `npm install`), чтобы подтянуть актуальный `node_modules` под конкретную ветку.
* Перед каждым запуском очищай папки `build`, `dist` и кэш сборщика (`node_modules\.cache`, `.rsbuild`), иначе повторный запуск будет искусственно быстрее за счёт кэша.

---

## 2. Скрипт замера (`bench.ps1`)

Создай временный файл `bench.ps1` в корне проекта (не добавляй его в Git) и вставь следующий код:

```powershell
# 1. Сброс кэша и прошлых сборок для честного холодного старта
Write-Host "Чистим кэш и прошлые сборки..." -ForegroundColor Yellow
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue build, dist, storybook-static, node_modules\.cache, .rsbuild

# 2. Замер холодного старта локального сервера (start:wiremock)
Write-Host "`n=== 1. Старт локального сервера (start:wiremock) ===" -ForegroundColor Cyan
\(devTimer = [System.Diagnostics.Stopwatch]::StartNew()\)devProc = Start-Process -FilePath "npm.cmd" -ArgumentList "run", "start:wiremock" -PassThru -NoNewWindow

# Ждём, пока поднимется локальный порт 3002
while (-not (Test-NetConnection -ComputerName "localhost" -Port 3002 -InformationLevel Quiet -WarningAction SilentlyContinue)) {
    Start-Sleep -Milliseconds 250
}
\$devTimer.Stop()
\(devSeconds = [math]::Round(\)devTimer.Elapsed.TotalSeconds, 2)

# Останавливаем dev-сервер и все дочерние процессы Node
taskkill /PID \$devProc.Id /T /F | Out-Null
Start-Sleep -Seconds 1

# 3. Повторный сброс кэша перед продакшн-сборкой
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue build, node_modules\.cache, .rsbuild

# 4. Замер времени и веса продакшн-сборки (npm run build)
Write-Host "`n=== 2. Сборка продакшн-билда (npm run build) ===" -ForegroundColor Cyan
$buildTimer = [System.Diagnostics.Stopwatch]::StartNew()
npm run build
$buildTimer.Stop()
$buildSeconds = [math]::Round($buildTimer.Elapsed.TotalSeconds, 2)

# 5. Подсчёт физического веса артефактов на диске
$totalMB = [math]::Round(((Get-ChildItem -Recurse build | Measure-Object -Property Length -Sum).Sum / 1MB), 2)
$jsKB = [math]::Round(((Get-ChildItem -Recurse build -Filter *.js | Measure-Object -Property Length -Sum).Sum / 1KB), 1)
$fontKB = [math]::Round(((Get-ChildItem -Recurse build -Include *.ttf,*.otf,*.woff,*.woff2 | Measure-Object -Property Length -Sum).Sum / 1KB), 1)

Write-Host "`n================ ИТОГИ ЗАМЕРА ================" -ForegroundColor Green
Write-Host "Холодный старт (start:wiremock): \$devSeconds сек"
Write-Host "Время сборки (npm run build):    \$buildSeconds сек"
Write-Host "Общий вес папки build на диске:  \$totalMB МБ"
Write-Host "Вес всех JS-файлов:              \$jsKB кБ"
Write-Host "Вес шрифтов в билде:             \$fontKB кБ"
Write-Host "==============================================" -ForegroundColor Green
```

---

## 3. Пошаговый алгоритм запуска

### Шаг 1. Подготовка
Закоммить все изменения на текущей (оптимизированной) ветке, чтобы ничего не потерять при переключении веток.

### Шаг 2. Замер на СТАРОЙ ветке («Было»)
```powershell
git checkout main        # переключение на базовую ветку
npm ci                   # установка старых зависимостей
.\bench.ps1              # запуск замера (сохрани блок "ИТОГИ ЗАМЕРА")
```

### Шаг 3. Замер на НОВОЙ ветке («Стало»)
```powershell
git checkout -           # возврат на оптимизированную ветку
npm ci                   # установка обновлённых зависимостей
.\bench.ps1              # запуск замера (сохрани блок "ИТОГИ ЗАМЕРА")
```

### Шаг 4. Уборка
```powershell
Remove-Item bench.ps1    # удаление временного скрипта
```

---

## 4. Шаблон таблицы для отчёта команде

| Метрика | Было (`main`) | Стало (после оптимизации) | Разница |
| :--- | :--- | :--- | :--- |
| **Холодный старт (`start:wiremock`)** | `... сек` | `... сек` | `-... сек (-...%)` |
| **Время сборки (`npm run build`)** | `... сек` | `... сек` | `-... сек (-...%)` |
| **Общий вес папки `build` на диске** | `... МБ` | `... МБ` | `-... МБ (-...%)` |
| **Вес всех JS-файлов** | `... кБ` | `... кБ` | `-... кБ (-...%)` |
| **Вес шрифтов в билде** | `... кБ` | `... кБ` | `-... кБ (-100%)` |
