# Update rules (keep runs short)
- Max 3 WebSearch calls (Vietnamese): upcoming Shopee VN sale days (next 45 days) + "khung giờ săn voucher" + new Shopee Xu ways.
- schedule.json: `updated` = today (Asia/Ho_Chi_Minh). `days`: only special days (double days, 15th, 25th, big events, evening before double days), from 2 days ago to 45 days ahead, times "HH:MM" sorted unique; delete older. `notes`: 3-6 short Vietnamese tips (<140 chars). `events`: only real shopee.vn / s.shopee.vn links found, with from/to; never invent.
- Facts from sources only. Nothing about orders, payments, accounts, personal data.
- Valid JSON, same structure, <50 KB. Commit "Update sale calendar YYYY-MM-DD", push to main. Change no other file.
