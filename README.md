import fs from 'node:fs';
import path from 'node:path';
import SwaggerParser from '@apidevtools/swagger-parser';
import { JSONSchemaFaker } from 'json-schema-faker';

const YAML_PATH = path.resolve('wiremock/api-docs.yaml');
const ROOT_MAPPINGS_DIR = path.resolve('wiremock/mappings');
const ROOT_FILES_DIR = path.resolve('wiremock/__files');
const GEN_MAPPINGS_DIR = path.resolve('wiremock/mappings/generated');
const GEN_FILES_DIR = path.resolve('wiremock/__files/generated');

JSONSchemaFaker.option({
  useExamplesValue: true,
  useDefaultValue: true,
  alwaysFakeOptionals: true,
  minItems: 2,
  maxItems: 3,
  failOnInvalidFormat: false,
  fillProperties: false,
});

function normalizeUrl(rawPath) {
  const v1Index = rawPath.indexOf('/v1/');
  const cleanPath = v1Index !== -1 ? rawPath.slice(v1Index) : rawPath;
  const hasParams = /\{[^}]+\}/.test(cleanPath);

  return {
    cleanPath,
    hasParams,
    wiremockUrl: hasParams ? cleanPath.replace(/\{[^}]+\}/g, '[^/]+') : cleanPath,
  };
}

function makeFileName(method, cleanPath) {
  const slug = cleanPath
    .replace(/^\/v1\//, '')
    .replace(/\{([^}]+)\}/g, '$1')
    .replace(/[^a-zA-Z0-9]+/g, '.')
    .replace(/^\.|\.$/g, '');
  return `${method.toLowerCase()}.${slug}`;
}

const isPlainObject = (val) => val !== null && typeof val === 'object' && !Array.isArray(val);

/**
 * Строгий мерж по схеме:
 * - Ключи берутся ТОЛЬКО из fresh (удалённые в Swagger поля исчезают)
 * - Значения сохраняются из existing (если ключ там был)
 * - Новые ключи берутся из fresh
 */
function syncWithSchema(fresh, existing, diffLog = [], currentPath = '') {
  // 1. Если в схеме объект — идём строго по его ключам
  if (isPlainObject(fresh)) {
    const result = {};
    const safeExisting = isPlainObject(existing) ? existing : {};

    // Логируем удалённые поля
    for (const oldKey of Object.keys(safeExisting)) {
      if (!(oldKey in fresh)) {
        diffLog.push(`  [-] Удалено: ${currentPath ? `${currentPath}.${oldKey}` : oldKey}`);
      }
    }

    // Собираем актуальные поля
    for (const key of Object.keys(fresh)) {
      const nextPath = currentPath ? `${currentPath}.${key}` : key;
      if (key in safeExisting) {
        result[key] = syncWithSchema(fresh[key], safeExisting[key], diffLog, nextPath);
      } else {
        diffLog.push(`  [+] Добавлено: ${nextPath}`);
        result[key] = fresh[key];
      }
    }
    return result;
  }

  // 2. Если в схеме массив — обновляем каждый существующий элемент по шаблону fresh[0]
  if (Array.isArray(fresh)) {
    if (!Array.isArray(existing)) {
      return fresh;
    }
    if (existing.length === 0 || fresh.length === 0) {
      return existing; // Сохраняем пустой массив, если он был сделан намеренно
    }
    const templateItem = fresh[0];
    return existing.map((item, idx) =>
      syncWithSchema(templateItem, item, diffLog, `${currentPath}[${idx}]`)
    );
  }

  // 3. Примитивы (string, number, boolean): оставляем ручное значение, если тип совпадает
  if (existing !== undefined && existing !== null) {
    return existing;
  }

  return fresh;
}

// Собираем карту ручных маппингов: "POST /v1/..." -> ["file1.json", "file2.json"]
function collectManualMappings() {
  const map = new Map();
  if (!fs.existsSync(ROOT_MAPPINGS_DIR)) return map;

  const files = fs.readdirSync(ROOT_MAPPINGS_DIR);
  for (const file of files) {
    const fullPath = path.join(ROOT_MAPPINGS_DIR, file);
    if (!fs.statSync(fullPath).isFile() || !file.endsWith('.json')) continue;

    try {
      // Убираем однострочные комментарии // если они есть в json (как на скрине)
      const raw = fs.readFileSync(fullPath, 'utf-8').replace(/^\s*\/\/.*$/gm, '');
      const json = JSON.parse(raw);

      const method = (json.request?.method || 'GET').toUpperCase();
      const url = json.request?.url || json.request?.urlPath || json.request?.urlPathPattern;
      const bodyFile = json.response?.bodyFileName;

      if (url && bodyFile) {
        const key = `${method} ${url}`;
        const list = map.get(key) || [];
        list.push(bodyFile);
        map.set(key, list);
      }
    } catch (e) {
      console.warn(`Пропущен невалидный JSON маппинга ${file}: ${e.message}`);
    }
  }
  return map;
}

async function generate() {
  console.log('Парсим api-docs.yaml...');
  const api = await SwaggerParser.dereference(YAML_PATH);
  const manualMappings = collectManualMappings();

  fs.rmSync(GEN_MAPPINGS_DIR, { recursive: true, force: true });
  fs.rmSync(GEN_FILES_DIR, { recursive: true, force: true });
  fs.mkdirSync(GEN_MAPPINGS_DIR, { recursive: true });
  fs.mkdirSync(GEN_FILES_DIR, { recursive: true });

  let generatedCount = 0;
  let mergedCount = 0;

  for (const [rawPath, pathItem] of Object.entries(api.paths || {})) {
    const methods = ['get', 'post', 'put', 'patch', 'delete'];

    for (const method of methods) {
      const operation = pathItem[method];
      if (!operation) continue;

      const { cleanPath, hasParams, wiremockUrl } = normalizeUrl(rawPath);
      const responses = operation.responses || {};
      const successCode = responses['200'] ? '200' : responses['201'] ? '201' : null;
      const schema = successCode ? responses[successCode]?.content?.['application/json']?.schema : null;

      let freshBody = { status: 'OK' };
      if (schema) {
        try {
          freshBody = await JSONSchemaFaker.resolve(schema);
        } catch (err) {
          console.warn(`Ошибка генерации схемы для ${method.toUpperCase()} ${cleanPath}: ${err.message}`);
        }
      }

      // Проверяем, есть ли ручные моки под этот эндпоинт
      const lookupKey = `${method.toUpperCase()} ${cleanPath}`;
      const patternKey = `${method.toUpperCase()} ${wiremockUrl}`;
      const manualFiles = manualMappings.get(lookupKey) || manualMappings.get(patternKey) || [];

      if (manualFiles.length > 0) {
        for (const relFile of manualFiles) {
          const targetFilePath = path.join(ROOT_FILES_DIR, relFile);
          if (!fs.existsSync(targetFilePath)) continue;

          try {
            const existingBody = JSON.parse(fs.readFileSync(targetFilePath, 'utf-8'));
            const diffLog = [];
            const syncedBody = syncWithSchema(freshBody, existingBody, diffLog);

            if (diffLog.length > 0) {
              fs.writeFileSync(targetFilePath, JSON.stringify(syncedBody, null, 2), 'utf-8');
              console.log(`\nОбновлён ручной файл: ${relFile}`);
              diffLog.forEach((line) => console.log(line));
              mergedCount++;
            }
          } catch (e) {
            console.warn(`Не удалось смержить ${relFile}: ${e.message}`);
          }
        }
      }

      // Всё равно кладём базовый вариант в generated/ (на случай если ручной мок имеет bodyPatterns и не сматчится)
      const baseName = makeFileName(method, cleanPath);
      const responseFileName = `${baseName}.json`;

      fs.writeFileSync(
        path.join(GEN_FILES_DIR, responseFileName),
        JSON.stringify(freshBody, null, 2),
        'utf-8'
      );

      const mapping = {
        priority: 10,
        request: {
          method: method.toUpperCase(),
          ...(hasParams ? { urlPathPattern: wiremockUrl } : { urlPath: wiremockUrl }),
        },
        response: {
          status: Number(successCode || 200),
          headers: { 'Content-Type': 'application/json' },
          bodyFileName: `generated/${responseFileName}`,
        },
      };

      fs.writeFileSync(
        path.join(GEN_MAPPINGS_DIR, `${baseName}.json`),
        JSON.stringify(mapping, null, 2),
        'utf-8'
      );
      generatedCount++;
    }
  }

  console.log(`\nИтог: обновлено ручных файлов: ${mergedCount}, сгенерировано базовых: ${generatedCount}.`);

  try {
    const res = await fetch('http://localhost:8080/__admin/mappings/reset', { method: 'POST' });
    if (res.ok) console.log('WireMock перезагрузил маппинги без рестарта.');
  } catch {
    // WireMock не запущен — ничего страшного
  }
}

generate().catch((err) => {
  console.error('Критическая ошибка:', err);
  process.exit(1);
});


