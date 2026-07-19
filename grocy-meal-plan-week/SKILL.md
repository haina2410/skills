---
name: grocy-meal-plan-week
description: >-
  Plan Vietnamese weeknight dinners from Grocy stock and write them into the
  meal plan. Use when the user asks for thực đơn tối, gợi ý món ăn trong tuần,
  or to ghi meal plan vào Grocy based on inventory.
---

# Grocy meal plan (tuần)

Lên thực đơn tối từ kho Grocy → ghi vào meal plan. Chi tiết MCP/API: skill `grocy-household-ops` nếu có.

## Quy tắc mặc định (trừ khi user nói khác)

- Số người: **3**
- Mỗi tối: **1 món mặn + 1 rau luộc** (ưu tiên rau luộc để dành thời gian nấu mặn)
- Mặn: món Việt dễ, nấu trong **~1h**
- Protein lấy từ **stock hiện có**; rau củ user mua chiều hôm đó
- Slot meal plan: **`dinner`**, `recipe_servings` = số người
- Không consume stock khi chỉ lên lịch

## Các bước

1. **Đọc kho** — (+ notes trên entries). Bỏ qua món đã hết.
2. **Xem meal plan hiện có** — không ghi đè ngày đã lên trừ khi user bảo sửa.
3. **Gợi ý theo ngày** (tối còn lại → hết tuần): mỗi ngày 1 protein chính, tránh trùng liên tiếp nếu còn đủ loại; ghi rõ rau luộc + list mua chiều ngắn.
4. **User duyệt** — chỉnh mặn/rau theo feedback rồi mới ghi Grocy.
5. Ghi bằng MCP hoặc API

## Mẫu gợi ý (1 ngày)

```
T3 21/07
- Mặn: Tôm rang me (nõn tôm)
- Rau: Bông cải / đậu bắp luộc
- Mua chiều: me, bông cải, đậu bắp
```
