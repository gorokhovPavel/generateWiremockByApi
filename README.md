function normalizeUrl(rawPath) {
  const v1Index = rawPath.indexOf('/v1/');
  const cleanPath = v1Index !== -1 ? rawPath.slice(v1Index) : rawPath;
  const pathWithRegexParams = cleanPath.replace(/\{[^}]+\}/g, '[^/]+');

  // Ловит и "/v1/...", и "/inside/public/.../v1/..."
  const wiremockUrl =
    v1Index !== -1 ? `(.*/)?${pathWithRegexParams.replace(/^\//, '')}` : pathWithRegexParams;

  return {
    cleanPath,
    hasParams: true, // Всегда используем urlPathPattern для поддержки опционального префикса
    wiremockUrl,
  };
}
