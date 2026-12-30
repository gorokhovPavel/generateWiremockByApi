const RealDate = Date; Date = class extends RealDate { constructor(...a) { super(...(a.length ? a : [RealDate.now() + 86400000])); } static now() { return RealDate.now() + 86400000; } };
