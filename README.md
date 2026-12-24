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

sample({
    clock: setOptionsList,
    source: $optionsList,
    fn: (optionsList, data) => {
        const currentOption = testingOptions.find((option) => option.value === data);
        const childrenValues = currentOption?.childrens?.map((item) => item.value) ?? [];
        const toggledValues = [data, ...childrenValues];

        const nextOptions = new Set(optionsList);
        const isRemoving = nextOptions.has(data);

        toggledValues.forEach((value) => {
            if (isRemoving) {
                nextOptions.delete(value);
            } else {
                nextOptions.add(value);
            }
        });

        optionsWithChildren.forEach((option) => {
            const children = option.childrens ?? [];
            if (children.length === 0) return;

            const isAllChildrenChecked = children.every((child) => nextOptions.has(child.value));

            if (isAllChildrenChecked) {
                nextOptions.add(option.value);
            } else {
                nextOptions.delete(option.value);
            }
        });

        return [...nextOptions];
    },
    target: $optionsList,
});

//