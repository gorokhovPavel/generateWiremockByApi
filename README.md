npm install -D @apidevtools/swagger-parser json-schema-faker

import fs from 'node:fs';
import path from 'node:path';
import SwaggerParser from '@apidevtools/swagger-parser';
import { JSONSchemaFaker } from 'json-schema-faker';

const YAML_PATH = path.resolve('wiremock/api-docs.yaml');
const MAPPINGS_DIR = path.resolve('wiremock/mappings/generated');
const FILES_DIR = path.resolve('wiremock/__files/generated');

// Настраиваем генератор: берем примеры от бэка и делаем массивы по 2-3 элемента
JSONSchemaFaker.option({
  useExamplesValue: true,
  useDefaultValue: true,
  alwaysFakeOptionals: true,
  minItems: 2,
  maxItems: 3,
  failOnInvalidFormat: false,
  fillProperties: false,
});

// Превращаем /inside/public/.../v1/users/{id} -> /v1/users/[^/]+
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

// Безопасное имя файла из метода и пути
function makeFileName(method, cleanPath) {
  const slug = cleanPath
    .replace(/^\/v1\//, '')
    .replace(/\{([^}]+)\}/g, '$1')
    .replace(/[^a-zA-Z0-9]+/g, '.')
    .replace(/^\.|\.$/g, '');
  return `${method.toLowerCase()}.${slug}`;
}

async function generate() {
  console.log('Парсим api-docs.yaml...');
  const api = await SwaggerParser.dereference(YAML_PATH);

  // Очищаем только папки generated, ручные моки не трогаем
  fs.rmSync(MAPPINGS_DIR, { recursive: true, force: true });
  fs.rmSync(FILES_DIR, { recursive: true, force: true });
  fs.mkdirSync(MAPPINGS_DIR, { recursive: true });
  fs.mkdirSync(FILES_DIR, { recursive: true });

  let count = 0;

  for (const [rawPath, pathItem] of Object.entries(api.paths || {})) {
    const methods = ['get', 'post', 'put', 'patch', 'delete'];

    for (const method of methods) {
      const operation = pathItem[method];
      if (!operation) continue;

      const { cleanPath, hasParams, wiremockUrl } = normalizeUrl(rawPath);
      const baseName = makeFileName(method, cleanPath);
      const responseFileName = `${baseName}.json`;

      // Ищем успешный ответ (200 или 201)
      const responses = operation.responses || {};
      const successCode = responses['200'] ? '200' : responses['201'] ? '201' : null;
      const successObj = successCode ? responses[successCode] : null;
      const schema = successObj?.content?.['application/json']?.schema;

      let fakeBody = { status: 'OK' };
      if (schema) {
        try {
          fakeBody = await JSONSchemaFaker.resolve(schema);
        } catch (err) {
          console.warn(`Не удалось сгенерировать тело для ${method.toUpperCase()} ${cleanPath}:`, err.message);
        }
      }

      // 1. Сохраняем тело ответа в __files/generated/
      fs.writeFileSync(
        path.join(FILES_DIR, responseFileName),
        JSON.stringify(fakeBody, null, 2),
        'utf-8'
      );

      // 2. Сохраняем маппинг в mappings/generated/
      const mapping = {
        priority: 10, // Ниже стандартного (5), чтобы ручные моки всегда побеждали
        request: {
          method: method.toUpperCase(),
          ...(hasParams ? { urlPathPattern: wiremockUrl } : { urlPath: wiremockUrl }),
        },
        response: {
          status: Number(successCode || 200),
          headers: {
            'Content-Type': 'application/json',
          },
          bodyFileName: `generated/${responseFileName}`,
        },
      };

      fs.writeFileSync(
        path.join(MAPPINGS_DIR, `${baseName}.json`),
        JSON.stringify(mapping, null, 2),
        'utf-8'
      );

      count++;
    }
  }

  console.log(`Готово! Сгенерировано ${count} моков в wiremock/mappings/generated.`);

  // Пытаемся обновить запущенный локально WireMock без перезапуска Docker
  try {
    const res = await fetch('http://localhost:8080/__admin/mappings/reset', { method: 'POST' });
    if (res.ok) {
      console.log('Запущенный WireMock успешно перезагрузил маппинги!');
    }
  } catch {
    console.log('WireMock сейчас не запущен — новые моки подхватятся при следующем старте.');
  }
}

generate().catch((err) => {
  console.error('Ошибка генерации:', err);
  process.exit(1);
});


"wiremock:gen": "node scripts/generate-wiremock.mjs",
