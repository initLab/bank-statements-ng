How to check if the final balance matches the actual bank account balance at any time:

WITH totals AS (
    SELECT
        SUM(amount) FILTER (
            WHERE "entryDate" < DATE '2026-01-01'
        ) AS BGN_amount,
        SUM(amount) FILTER (
            WHERE "entryDate" >= DATE '2026-01-01'
        ) AS EUR_amount
    FROM "initlab-bank-statements".transactions
)
SELECT
    BGN_amount,
    round(BGN_amount / 1.95583, 2) as EUR_converted_from_BGN,
    EUR_amount,
    round(BGN_amount / 1.95583, 2) + EUR_amount AS EUR_amount_total
FROM totals;
