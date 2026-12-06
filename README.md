# Shopee sale calendar (Vietnam)

`schedule.json` is read once a day by the **Voucher Hunter** Android app. It lists:

- **days**: sale days and their voucher drop times (`"YYYY-MM-DD": { "label", "times": ["HH:MM"] }`)
- **events**: Shopee event-page links to hunt on, with an optional date range and tab to tap
- **notes**: short tips shown in the app (Vietnamese)

A scheduled Claude task researches the latest Shopee VN sale news every day and updates this file.
See `UPDATE_INSTRUCTIONS.md` for the rules it follows.
