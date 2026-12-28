import fs from 'node:fs';
import path from 'node:path';
import SwaggerParser from '@apidevtools/swagger-parser';
import { generate as generateFake } from 'json-schema-faker';

const YAML_PATH = path.resolve('wiremock/api-docs.yaml');
const ROOT_MAPPINGS_DIR = path.resolve('wiremock/mappings');
const ROOT_FILES_DIR = path.resolve('wiremock/__files');
const GEN_MAPPINGS_DIR = path.resolve('wiremock/mappings/generated');
const GEN_FILES_DIR = path.resolve('wiremock/__files/generated');
const REPORT_PATH = path.resolve('wiremock/generation-report.md');

const JSF_OPTIONS = {
  useExamplesValue: true,
  useDefaultValue: true,
  alwaysFakeOptionals: true,
  minItems: 2,
  maxItems: 3,
  maxDepth: 5,
  refDepthMax: 3,
  failOnInvalidTypes: false,
  fillProperties: false,
};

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

function syncWithSchema(fresh, existing, diffLog = [], currentPath = '') {
  if (isPlainObject(fresh)) {
    const result = {};
    const safeExisting = isPlainObject(existing) ? existing : {};

    for (const oldKey of Object.keys(safeExisting)) {
      if (!(oldKey in fresh)) {
        diffLog.push(`  [-] Удалено поле: ${currentPath ? `${currentPath}.${oldKey}` : oldKey}`);
      }
    }

    for (const key of Object.keys(fresh)) {
      const nextPath = currentPath ? `${currentPath}.${key}` : key;
      if (key in safeExisting) {
        result[key] = syncWithSchema(fresh[key], safeExisting[key], diffLog, nextPath);
      } else {
        diffLog.push(`  [+] Добавлено поле: ${nextPath}`);
        result[key] = fresh[key];
      }
    }
    return result;
  }

  if (Array.isArray(fresh)) {
    if (!Array.isArray(existing)) return fresh;
    if (existing.length === 0 || fresh.length === 0) return existing;
    const templateItem = fresh[0];
    return existing.map((item, idx) =>
      syncWithSchema(templateItem, item, diffLog, `${currentPath}[${idx}]`)
    );
  }

  if (existing !== undefined && existing !== null) {
    return existing;
  }

  return fresh;
}

function collectManualMappings() {
  const map = new Map();
  if (!fs.existsSync(ROOT_MAPPINGS_DIR)) return map;

  const files = fs.readdirSync(ROOT_MAPPINGS_DIR);
  for (const file of files) {
    const fullPath = path.join(ROOT_MAPPINGS_DIR, file);
    if (!fs.statSync(fullPath).isFile() || !file.endsWith('.json')) continue;

    try {
      const raw = fs.readFileSync(fullPath, 'utf-8').replace(/^\s*\/\/.*$/gm, '');
      const json = JSON.parse(raw);

      const method = (json.request?.method || 'GET').toUpperCase();
      const url = json.request?.url || json.request?.urlPath || json.request?.urlPathPattern;
      const bodyFile = json.response?.bodyFileName;

      if (url && bodyFile) {
        const key = `${method} ${url}`;
        const list = map.get(key) || [];
        list.push({ mappingFile: file, bodyFile });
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
  const api = await SwaggerParser.bundle(YAML_PATH);
  const manualMappings = collectManualMappings();
  const matchedManualKeys = new Set();

  const prevGeneratedFiles = fs.existsSync(GEN_MAPPINGS_DIR)
    ? new Set(fs.readdirSync(GEN_MAPPINGS_DIR))
    : new Set();

  fs.rmSync(GEN_MAPPINGS_DIR, { recursive: true, force: true });
  fs.rmSync(GEN_FILES_DIR, { recursive: true, force: true });
  fs.mkdirSync(GEN_MAPPINGS_DIR, { recursive: true });
  fs.mkdirSync(GEN_FILES_DIR, { recursive: true });

  const report = {
    updatedManual: [],
    newEndpoints: [],
    removedEndpoints: [],
    obsoleteManual: [],
    errors: [],
    totalGenerated: 0,
  };

  const currentGeneratedFiles = new Set();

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
          freshBody = await generateFake({ ...schema, components: api.components }, JSF_OPTIONS);
        } catch (err) {
          report.errors.push(`${method.toUpperCase()} ${cleanPath}: ${err.message}`);
        }
      }

      const lookupKey = `${method.toUpperCase()} ${cleanPath}`;
      const patternKey = `${method.toUpperCase()} ${wiremockUrl}`;
      const manualEntries = manualMappings.get(lookupKey) || manualMappings.get(patternKey) || [];

      if (manualEntries.length > 0) {
        matchedManualKeys.add(lookupKey);
        matchedManualKeys.add(patternKey);

        for (const { bodyFile } of manualEntries) {
          const targetFilePath = path.join(ROOT_FILES_DIR, bodyFile);
          if (!fs.existsSync(targetFilePath)) continue;

          try {
            const existingBody = JSON.parse(fs.readFileSync(targetFilePath, 'utf-8'));
            const diffLog = [];
            const syncedBody = syncWithSchema(freshBody, existingBody, diffLog);

            if (diffLog.length > 0) {
              fs.writeFileSync(targetFilePath, JSON.stringify(syncedBody, null, 2), 'utf-8');
              report.updatedManual.push({ file: bodyFile, endpoint: lookupKey, changes: diffLog });
            }
          } catch (e) {
            report.errors.push(`Ошибка мержа ${bodyFile}: ${e.message}`);
          }
        }
      }
      const baseName = makeFileName(method, cleanPath);
      const mappingFileName = `${baseName}.json`;
      const responseFileName = `${baseName}.json`;

      currentGeneratedFiles.add(mappingFileName);
      if (!prevGeneratedFiles.has(mappingFileName)) {
        report.newEndpoints.push(`${method.toUpperCase()} ${cleanPath} -> generated/${mappingFileName}`);
      }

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
        path.join(GEN_MAPPINGS_DIR, mappingFileName),
        JSON.stringify(mapping, null, 2),
        'utf-8'
      );

      report.totalGenerated++;
    }
  }

  for (const oldFile of prevGeneratedFiles) {
    if (!currentGeneratedFiles.has(oldFile)) {
      report.removedEndpoints.push(`generated/${oldFile}`);
    }
  }

  for (const [key, entries] of manualMappings.entries()) {
    if (!matchedManualKeys.has(key)) {
      const filesList = entries.map((e) => e.mappingFile).join(', ');
      report.obsoleteManual.push(`${key} (файлы: ${filesList})`);
    }
  }

  const lines = [
    `# Отчёт генерации WireMock (${new Date().toLocaleString('ru-RU')})`,
    `- Всего актуальных эндпоинтов в схеме: **${report.totalGenerated}**`,
    `- Обновлено ручных файлов ответов: **${report.updatedManual.length}**`,
    `- Новых эндпоинтов (появились в YAML): **${report.newEndpoints.length}**`,
    `- Удалённых эндпоинтов (исчезли из YAML): **${report.removedEndpoints.length}**`,
    '',
  ];

  if (report.updatedManual.length > 0) {
    lines.push('## Изменения в ручных файлах (`wiremock/__files`)');
    for (const item of report.updatedManual) {
      lines.push(`### ${item.file} (${item.endpoint})`);
      lines.push(...item.changes);
      lines.push('');
    }
  }

  if (report.newEndpoints.length > 0) {
    lines.push('## Новые эндпоинты (добавлены в `generated/`)');
    report.newEndpoints.forEach((ep) => lines.push(`- ${ep}`));
    lines.push('');
  }

  if (report.removedEndpoints.length > 0) {
    lines.push('## Удалённые эндпоинты (убраны из `generated/`)');
    report.removedEndpoints.forEach((ep) => lines.push(`- ${ep}`));
    lines.push('');
  }

  if (report.obsoleteManual.length > 0) {
    lines.push('## Ручные маппинги, которых нет в текущем `api-docs.yaml`');
    report.obsoleteManual.forEach((item) => lines.push(`- ${item}`));
    lines.push('');
  }

  if (report.errors.length > 0) {
    lines.push('## Предупреждения при генерации');
    report.errors.forEach((err) => lines.push(`- ${err}`));
    lines.push('');
  }

  const reportText = lines.join('\n');
  fs.writeFileSync(REPORT_PATH, reportText, 'utf-8');

  console.log('\n' + reportText);
  console.log(`Подробный отчёт сохранён в: ${REPORT_PATH}`);

  try {
    const res = await fetch('http://localhost:8080/__admin/mappings/reset', { method: 'POST' });
    if (res.ok) console.log('WireMock перезагрузил маппинги без рестарта.');
  } catch {
    // WireMock не запущен
  }
}

generate().catch((err) => {
  console.error('Критическая ошибка:', err);
  process.exit(1);
});
