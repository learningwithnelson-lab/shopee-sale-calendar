# Daily update task: keep schedule.json current

You maintain `schedule.json` for a personal Android app that saves Shopee Vietnam vouchers and Xu at the right times.

## Each run
1. Research the web (Vietnamese sources: shopee.vn/blog, news sites, deal blogs) for Shopee **Vietnam**:
   - upcoming sale days in the next 45 days (double days like 1.1, 2.2 … 12.12, mid-month 15th, payday 25th, Tết, Black Friday, brand days)
   - voucher / Flash Sale drop times ("khung giờ săn sale", "khung giờ tung mã") for those days
   - new ways or times to earn Shopee Xu (check-in, Shopee Video, Shopee Live Xu, games)
2. Update `schedule.json`:
   - `updated`: today's date (YYYY-MM-DD, Asia/Ho_Chi_Minh)
   - `days`: keep from 2 days ago to 45 days ahead; delete older entries. Times are "HH:MM", 24 h, sorted, no duplicates.
     A normal day needs no entry (the app already knows 0h, 9h, 12h, 15h, 18h, 20h, 21h).
     Add entries only for special days, plus the evening before a big double day (20:00–23:00).
   - `notes`: 3–6 short Vietnamese tips about what is coming up next (newest first). Max ~140 characters each.
   - `events`: only official `https://shopee.vn/...` or `https://s.shopee.vn/...` links you actually found. Include
     `from`/`to` dates. Never invent links. If unsure, leave `events` unchanged.
3. Validate: the file must be valid JSON with the same structure. Keep it under 50 KB.
4. Commit to `main` with message `Update sale calendar YYYY-MM-DD` and push. If nothing changed except `updated`, still commit
   (the app shows the date as "last checked").

## Rules
- Only facts found in sources; when sources disagree, include the union of the commonly reported times.
- Never add anything about placing orders, payments, accounts, or personal data.
- Do not change any other file.
