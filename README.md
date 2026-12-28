const patchJsonRecursively = (node: any): any => {
  if (!node || typeof node !== 'object') return node;
  if (Array.isArray(node)) return node.map(patchJsonRecursively);

  const result: Record<string, any> = {};
  for (const [key, value] of Object.entries(node)) {
    result[key] = patchJsonRecursively(value);
  }

  // Если внутри объекта есть массив retailLoanProductInstance — вшиваем number каждому элементу!
  if (Array.isArray(result.retailLoanProductInstance)) {
    result.retailLoanProductInstance = result.retailLoanProductInstance.map((item: any) =>
      item && typeof item === 'object' ? { ...item, number: item.number || 'V625/0000-0012311' } : item
    );
  }

  if (typeof result.id === 'string' && PRODUCT_IDS.has(result.id)) {
    result.number = 'V625/0000-0012311';
  }

  return result;
};
