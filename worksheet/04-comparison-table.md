# 04 · Comparison Table — Bảng so sánh đầy đủ

> **Mục tiêu**: Tổng hợp tất cả số đã tính ở `03-cost-calculation.md` thành 1 bảng so sánh duy nhất — đây là artifact chính nhóm sẽ present.
>
> **Thời gian**: 10 phút (đầu phần Final)

---

## Vì sao có bảng so sánh?

Khi sếp hỏi "Nên deploy config nào?", bạn cần đặt lên bàn **1 bảng** thay vì đọc 3 báo cáo riêng. Bảng so sánh đầy đủ cho phép so sánh thẳng từng dòng, dễ nhìn ra tradeoff.

---

## Bảng chính

| | Config 1 | Config 2 | Config 3 |
|---|---|---|---|
| **Tên** | **Budget Bot** | **Premium Concierge** | **Smart Mix** |
| **① Model** | Gemini 2.5 Flash-Lite | Claude Sonnet 4.6 | Claude Haiku 4.5 |
| **② Web search** | OFF | ON selective (Visa+Weather) | ON selective (Visa+Weather) |
| **③ History** | Last 3 turns | Full history | Last 5 turns |
| **Intent classifier** | Keyword / $0 | Keyword / $0 | Keyword / $0 |
| **Cost / conv (Scenario A — 4 turns)** | $0.0010 | $0.0464 | $0.0229 |
| **Cost / conv (Scenario B — 7 turns)** | $0.0012 | $0.0587 | $0.0288 |
| **Monthly A** (300 conv/day × 30) | **$9** | **$417** | **$206** |
| **Monthly B** (1,200 conv/day × 30) | **$43** | **$2,115** | **$1,036** |
| **vs human $4,500/mo (A)** | rẻ **500×** | rẻ **10.8×** | rẻ **21.8×** |
| **vs human $18,000/mo (B)** | rẻ **418×** | rẻ **8.5×** | rẻ **17.4×** |
| **Savings % (A)** | **99.8%** | **90.7%** | **95.4%** |
| **Savings % (B)** | **99.8%** | **88.3%** | **94.2%** |
| **Quality estimate** | Low | High | Medium-High |
| **Speed estimate** | High | Medium | Medium-High |
| **Điểm yếu chính** | Visa info có thể outdated, quality thấp với câu phức tạp | Đắt nhất — ROI cần track kỹ, web adds latency | Haiku fail với itinerary cực phức tạp, cần monitoring |
| **Best for** (khi nào nên dùng) | Pilot / thấp điểm / FAQ đơn giản | Cao điểm VIP hoặc khi conversion rate cao | Deploy chính quanh năm — điểm ngọt cost/quality |

---

## Quan sát nhanh từ bảng

### Câu 1 — Config rẻ nhất là gì? Đắt nhất là gì?

```text
Rẻ nhất: Budget Bot — monthly B = $43
Đắt nhất: Premium Concierge — monthly B = $2,115
Chênh: 49× lần

Tuy nhiên: cả 3 config đều rẻ hơn human baseline rất nhiều.
Ngay cả Premium vẫn tiết kiệm 88.3% so với nhân viên người.
```

### Câu 2 — Knob nào ảnh hưởng cost nhiều nhất?

```text
1. MODEL TIER — ảnh hưởng lớn nhất:
   Budget (Flash-Lite) → Smart Mix (Haiku): cost/conv tăng ~23× (từ $0.001 lên $0.023)
   Smart Mix (Haiku) → Premium (Sonnet): cost/conv tăng ~2× (từ $0.023 lên $0.046)
   → Đổi từ cheap lên mid tăng cost rất mạnh. Đổi từ mid lên strong tăng ít hơn.

2. WEB SEARCH — đứng thứ 2 về impact:
   Với Visa intent (25% mix A): web ON adds $0.032/conv ($0.008 × 4 turns)
   Đóng góp ~$0.032/conv × 25% = $0.008 vào avg_cost — tức 17–35% total cost/conv của Smart Mix
   Với Premium: web cost còn lớn hơn do model đắt hơn nhân mức cao hơn.

3. HISTORY — ảnh hưởng nhỏ nhất trong 3 knobs:
   Last 3 vs Full ở Scenario B (7 turns, Sonnet):
   Turn 7 Full = 3,390 in vs Last 3 = 2,610 in → chênh 780 tokens × $3/1M = $0.0023/turn
   Cả conv 7t chênh ≈ $0.005 — nhỏ so với web search impact.
```

### Câu 3 — Tại sao Scenario B không đắt ×4 lần Scenario A?

```text
Mong đợi: monthly B = A × 4 (volume) × 1.75 (turns) = ×7
Thực tế:
- Budget Bot: $43/$9 = 4.8× (thay vì 7×)
- Smart Mix:  $1,036/$206 = 5.0× (thay vì 7×)
- Premium:    $2,115/$417 = 5.1× (thay vì 7×)

Lý do: Scenario B có Booking 35% + Complaint 10% = 45% conversations là handoff ($0 LLM).
Scenario A chỉ có 15% handoff. Phần lớn volume tăng ×4 chính là Booking (peak season
= nhiều người muốn đặt tour hơn) — nhưng Booking không tốn LLM. Kết quả: actual LLM
cost tăng ít hơn nhiều so với tổng volume.
```

### Câu 4 — Có config nào AI đắt hơn human không?

```text
KHÔNG — tất cả 3 config đều rẻ hơn human ở cả 2 scenarios:
- Rẻ nhất: Budget Bot 500× rẻ hơn (Scenario A)
- Đắt nhất trong nhóm: Premium Concierge chỉ đắt 8.5× rẻ hơn human (Scenario B)

Premium Concierge monthly B = $2,115 vs human $18,000 → vẫn tiết kiệm $15,885/tháng.
Kể cả khi nhân cost lên 5× (model tăng giá, volume spike) thì Premium vẫn rẻ hơn human.
AI không bao giờ đắt hơn human ở scale này với travel FAQ chatbot.

Justify thêm: AI còn mang lợi ích không đo bằng tiền:
- 24/7 (nhân viên chỉ làm 8 tiếng/ngày)
- Đa ngôn ngữ (tiếng Anh chuẩn, không phụ thuộc kỹ năng từng nhân viên)
- Scale linear (1,200 conv/ngày không cần thuê thêm người)
- Consistent (không có "ngày tệ" như nhân viên)
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Bảng đầy đủ — không còn ô trống
- [x] Đã có 4 câu trả lời cho 4 quan sát ở trên
- [x] Nhóm đồng thuận về số trong bảng (đã sanity check)

Xong → mở `05-recommendation.md` để viết recommendation cuối + chuẩn bị present.
