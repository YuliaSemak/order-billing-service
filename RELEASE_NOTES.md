# Release Notes — v1.1.0

## Added
- Додано спеціальний базовий тариф доставки `80.0` для міста `"Kyiv"`.
- Додано явний параметр ставки податку `taxRate` (зі значенням за замовчуванням `0.20`) у функцію розрахунку стандартного інвойсу.

## Changed
- Збільшено коефіцієнт вартості доставки за вагу з `12.0` до `15.0` за кілограм.
- Проведено архітектурний рефакторинг модуля `billing.js`: виконано перехід від Common, Stamp та Control Coupling до еталонного Data Coupling.

## Breaking Changes
- Видалено глобальну змінну `GLOBAL_TAX_RATE`.
- Видалено єдину функцію `processInvoice` та керуючий прапорець `modeFlag`. Замість неї впроваджено дві спеціалізовані функції: `processStandardInvoice(amount, city, weightKg, taxRate)` та `processTaxExemptInvoice(amount, city, weightKg)`.
- Змінено сигнатуру `calculateDeliveryCost(city, weightKg)` — тепер приймаються лише примітивні типи даних замість об'єкта `customerProfile`.
