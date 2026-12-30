sample({
  clock: [Gate.open, resetFieldValues],
  fn: () => getCurrentMoscowDateString(),
  target: setDocumentPostingDateFieldValue,
});

//

// Было:
planDateTimeExecute: dayjs(new Date()).format(DATETIME_API_FORMAT),

// Стало:
planDateTimeExecute: getCurrentMoscowDateTimeApiString(),

//

Кейс: Пересчет ОД и времени операции по МСК при открытой «вчерашней» вкладке
Предусловие:
Открыта карточка кредитного договора, модальное окно «Вынос задолженности на просрочку» закрыто.
Шаги воспроизведения:
1. Открыть DevTools (F12 → вкладка Console) и выполнить скрипт сдвига времени на +24 часа вперед (имитация открытой со вчера вкладки без F5):
const RealDate = Date; Date = class extends RealDate { constructor(...a) { super(...(a.length ? a : [RealDate.now() + 86400000])); } static now() { return RealDate.now() + 86400000; } };
2. Не обновляя страницу, нажать «Операции» → «Вынос задолженности на просрочку».
3. Проверить значение в поле «Дата проводки документов».
4. Выбрать позицию, нажать «Выполнить» и проверить тело запроса POST .../account/overdue (вкладка Network → Payload).
Ожидаемый результат:
• В поле «Дата проводки документов» подставилась новая (завтрашняя) дата по МСК, а не дата открытия вкладки.
• В запросе поля businessDay и planDateTimeExecute соответствуют новой дате и времени по МСК (независимо от часового пояса ОС).