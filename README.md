export const TableContainer = styled.div<Params>`
  min-height: 0;
  overflow: hidden;
  height: ${(p) => {
    if (p.$rowsCount < MAX_ROWS_LENGTH) {
      return 'auto'; // Если строк мало (до лимита) — подстраивается под контент
    }
    return p.$shouldLimitHeight
      ? '518px' // Для вкладок с формой сверху
      : 'calc(100vh - 340px)'; // Для агрегированного графика — тянется до низа экрана
  }};
`;
