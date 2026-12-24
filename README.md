export const getValueFromMapByKeyIgnoreCase = <T extends string>(
    key: string | null | undefined,
    mapping: Record<T, string>
): string => {
    if (!isDefined(key)) {
        return '';
    }

    const normalizedKey = key.trim().toLowerCase();
    const matchedKey = (Object.keys(mapping) as T[]).find(
        (mapKey) => mapKey.toLowerCase() === normalizedKey
    );

    return matchedKey ? mapping[matchedKey] : '';
};
