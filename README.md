sample({
    clock: setOptionsList,
    source: $optionsList,
    fn: (optionsList, data) => {
        const currentOption = testingOptions.find((option) => option.value === data);
        const optionChildrensValues = currentOption?.childrens?.map((item) => item.value) ?? [];

        const hasOptionsInList = optionsList.some(
            (option) =>
                option === data ||
                optionChildrensValues.includes(option as StartPoolsCancelProcessRequestStepsEnum)
        );

        const newOptionsList: string[] = hasOptionsInList
            ? optionsList.filter(
                  (option) =>
                      option !== data &&
                      !optionChildrensValues.includes(option as StartPoolsCancelProcessRequestStepsEnum)
              )
            : [...optionsList, data, ...optionChildrensValues];

        const resultSet = new Set(newOptionsList);

        optionsWithChildren.forEach((option) => {
            const isAllChildrenChecked = option.childrens?.every((children) =>
                resultSet.has(children.value)
            );

            if (isAllChildrenChecked) {
                resultSet.add(option.value);
            } else {
                resultSet.delete(option.value);
            }
        });

        return [...resultSet];
    },
    target: $optionsList,
});

sample({
    clock: unselectAllOptions,
    target: $optionsList.reinit,
});

sample({
    clock: selectAllOptions,
    fn: () =>
        testingOptions.flatMap((option) => [
            option.value,
            ...(option.childrens?.map((item) => item.value) ?? []),
        ]),
    target: $optionsList,
});


//

const newOptionsList: string[] = hasOptionsInList
    ? optionsList.filter(
          (option) =>
              option !== data &&
              !optionChildrensValues.includes(option as StartPoolsCancelProcessRequestStepsEnum)
      )
    : [...optionsList, data, ...optionChildrensValues];

/

const resultSet = new Set(newOptionsList);

optionsWithChildren.forEach((option) => {
    const isAllChildrenChecked =
        Boolean(option.childrens?.length) &&
        option.childrens!.every((children) => resultSet.has(children.value));

    if (isAllChildrenChecked) {
        resultSet.add(option.value);
    } else {
        resultSet.delete(option.value);
    }
});

return [...resultSet];

/

fn: () =>
    testingOptions.flatMap((option) => [
        option.value,
        ...(option.childrens?.map((item) => item.value) ?? []),
    ]),
