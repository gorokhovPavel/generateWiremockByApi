function syncWithSchema(fresh, existing, diffLog = [], currentPath = '') {
  // Защита: если в существующем моке был массив, а генератор выдал один объект —
  // сохраняем массив и обновляем каждый его элемент по схеме этого объекта
  if (isPlainObject(fresh) && Array.isArray(existing)) {
    if (existing.length === 0) return existing;
    return existing.map((item, idx) =>
      syncWithSchema(fresh, item, diffLog, `${currentPath}[${idx}]`)
    );
  }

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
