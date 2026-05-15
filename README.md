# Day 27 — AI Conversation Cost Simulator

**Chương trình**: VinUni A20 · AI Thực Chiến
**Track**: 01 — AI Product Economics

---

## Thành viên nhóm

| Họ tên | MSSV |
|--------|------|
| Bùi Minh Ngọc | 2A202600354 |
| Lê Đức Thanh | |

---

## Đề tài

**Thiết kế và phân tích kinh tế chatbot AI cho công ty du lịch phục vụ khách quốc tế**

Nhóm đóng vai PM của một travel agency Việt Nam, đánh giá tính khả thi triển khai AI chatbot tiếng Anh trên website. Bài toán đặt ra: *"Với phương án thiết kế nào thì mô hình kinh tế bền vững?"*

---

## Kết quả chính

Nhóm thiết kế và so sánh 3 configurations:

| Config | Model | Monthly (low) | Monthly (high) | Savings |
|--------|-------|--------------|----------------|---------|
| Budget Bot | Gemini 2.5 Flash-Lite | $9 | $43 | 99.8% |
| Smart Mix ⭐ | Claude Haiku 4.5 | $206 | $1,036 | ~95% |
| Premium Concierge | Claude Sonnet 4.6 | $417 | $2,115 | ~89% |

**Recommendation**: Smart Mix — điểm ngọt nhất về cost/quality.
Tất cả 3 config đều rẻ hơn nhân viên người (baseline $0.50/conv) từ 8× đến 500×.

---

## Cấu trúc repo

```
worksheet/          ← Deliverables chính (6 file đã điền đầy đủ)
  00-user-journey   ← Đóng vai tourist, phân loại intent
  01-base-flow      ← Flow chatbot + chốt 3 knobs
  02-config-design  ← Thiết kế 3 configs (Budget / Smart Mix / Premium)
  03-cost-calc      ← Tính cost/conv + monthly cho 2 scenarios
  04-comparison     ← Bảng so sánh đầy đủ
  05-recommendation ← Recommendation + script present

prompts/            ← Prompt templates hỗ trợ tính cost bằng AI
cost-reference-card.md  ← Reference: pricing 9 models, token estimates
glossary.md         ← Glossary thuật ngữ
```

---

*Lab D27 · AI Conversation Cost Simulator · VinUni A20 AI Thực Chiến*
