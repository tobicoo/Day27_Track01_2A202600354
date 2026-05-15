# 03 · Cost Calculation — Tính chi phí từng Config × 2 Scenarios

> **Mục tiêu**: Với mỗi config đã thiết kế ở `02-config-design.md`, tính cost/turn → cost/conversation → monthly cho cả 2 scenarios (low season + high season).
>
> **Thời gian**: 55 phút (phần lớn của Main phase) — checkpoint 11:00 và 11:20

---

## Cách làm

**Đừng tính tay từng turn — đó là cách thừa thời gian.** Dùng AI để tính. Dán prompt template từ `prompts/01-cost-calc.md` vào ChatGPT/Claude/Gemini, thay parameters theo config của nhóm, AI sẽ tính cho.

Tuy nhiên nhóm phải **hiểu** kết quả AI trả về, không phải copy-paste mù. Mỗi lần AI trả số, nhóm phải tự kiểm 1 lần: con số này có hợp lý không? Có vẻ quá đắt hay quá rẻ?

---

## Trước khi gọi AI — Setup chung

**Các tham số cố định cho tất cả configs** (tham khảo `cost-reference-card.md` mục 4):

```text
System prompt:              500 tokens
User message:                80 tokens
Assistant response:         180 tokens (output)
1 prior turn (history):     260 tokens (80 user + 180 assistant)
RAG top-5 chunks:         1,250 tokens (cố định)
Web search results:         800 tokens (khi bật)
Web search API call:       $0.008 / call (Tavily)
LLM classifier:            ~170 tokens (150 in + 20 out) — nếu dùng
```

**Scenario A — mùa thấp điểm**:

```text
Volume:            300 conversations / ngày
Turns/conv:        avg 4 lượt
Intent mix:        Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%
AI-served ratio:   85% (15% là Booking + Complaint = handoff)
```

**Scenario B — mùa cao điểm**:

```text
Volume:           1,200 conversations / ngày (×4)
Turns/conv:        avg 7 lượt
Intent mix:        Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%
AI-served ratio:   55% (45% là handoff)
```

**Human baseline để so sánh**: $0.50 / conversation cố định.

---

## Quy trình tính cho 1 config (lặp lại cho từng config)

### Bước 1 — Cost per turn (4 mốc: Turn 1, 3, 5, 7)

Với mỗi mốc, tính:

1. **History tokens** = (T − 1) × 260 nếu Full · min(T−1, N) × 260 nếu Last N · ~150 cố định nếu Summarize.
2. **Input total** = 500 (sys) + history + 1,250 (RAG) + (800 nếu web ON cho intent này) + 80 (msg)
3. **Output** = 180 tokens
4. **Cost model** = (input × $/M_input + output × $/M_output) / 1,000,000
5. **Cost web API** = $0.008 nếu web ON cho intent này, ngược lại $0
6. **Cost classifier** = ~$0.000035 nếu dùng LLM classifier, ngược lại $0
7. **Total cost/turn** = cost model + cost web + cost classifier

→ Dùng prompt template, AI sẽ tự tính. Nhập config + intent + turn number, AI ra bảng kết quả.

### Bước 2 — Cost per conversation cho từng intent

Cost 1 conversation = sum(cost từng turn) trong conversation đó.

- Scenario A: cộng cost của Turn 1 → Turn 4 (4 turns)
- Scenario B: cộng cost của Turn 1 → Turn 7 (7 turns)

Tính riêng cho mỗi intent (vì web search có thể khác — Visa/Weather bật web, Guide không bật):

```text
cost_conv_guide   (4 turns) = ____
cost_conv_visa    (4 turns) = ____  (web search bật cho Visa)
cost_conv_weather (4 turns) = ____  (web search bật cho Weather)
cost_1_turn_only             = ____  (Booking + Complaint chỉ 1 turn rồi handoff,
                                       chỉ tốn classifier nếu dùng LLM)
```

### Bước 3 — Weighted average cost per conversation (toàn bộ intent)

Lấy % intent mix × cost từng intent:

**Scenario A** (Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%):

```text
avg_cost_A = 50% × cost_conv_guide_4t
          + 25% × cost_conv_visa_4t
          + 10% × cost_conv_weather_4t
          + 10% × cost_1_turn_only
          +  5% × cost_1_turn_only
```

**Scenario B** (Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%, 7 turns cho AI-served):

```text
avg_cost_B = 30% × cost_conv_guide_7t
          + 15% × cost_conv_visa_7t
          + 10% × cost_conv_weather_7t
          + 35% × cost_1_turn_only
          + 10% × cost_1_turn_only
```

### Bước 4 — Monthly cost

```text
monthly_A = avg_cost_A × 300 conv/ngày × 30 ngày
monthly_B = avg_cost_B × 1,200 conv/ngày × 30 ngày
```

### Bước 5 — So sánh với human baseline

```text
human_A = $0.50 × 300 × 30 = $4,500 / tháng
human_B = $0.50 × 1,200 × 30 = $18,000 / tháng

savings_A% = (4,500 − monthly_A) / 4,500 × 100
savings_B% = (18,000 − monthly_B) / 18,000 × 100
```

Nếu savings ÂM → AI đắt hơn human → cần justify (24/7? đa ngôn ngữ? scale?).

---

## Điền số cho từng config

### Config 1 — Budget Bot

**Thông số config:**
- Model: Gemini 2.5 Flash-Lite — $0.10/1M input, $0.40/1M output
- Web search: OFF (tất cả intent)
- History: Last 3 turns (= min(T−1, 3) × 260 tokens)
- Classifier: Keyword-based = $0

**Chi tiết tính token từng turn (Guide, Web OFF, Last 3):**

| Turn | History tokens | Input total | Output | Cost model |
|------|---------------|-------------|--------|------------|
| T1 | 0 | 1,830 | 180 | $0.000255 |
| T2 | 260 | 2,090 | 180 | $0.000281 |
| T3 | 520 | 2,350 | 180 | $0.000307 |
| T4 | 780 (cap 3) | 2,610 | 180 | $0.000333 |
| T5 | 780 (cap 3) | 2,610 | 180 | $0.000333 |
| T6 | 780 (cap 3) | 2,610 | 180 | $0.000333 |
| T7 | 780 (cap 3) | 2,610 | 180 | $0.000333 |

*Công thức: (input × $0.10 + output × $0.40) / 1,000,000*

**Cost per conversation (Web OFF → tất cả intents AI-served có cùng cost):**

```text
cost_conv_guide_4t   = $0.001176  (Turn 1–4: 8,880 in + 720 out)
cost_conv_visa_4t    = $0.001176  (Web OFF → same as Guide)
cost_conv_weather_4t = $0.001176  (Web OFF → same as Guide)
cost_1_turn_only     = $0.000000  (Booking + Complaint = keyword + handoff, $0 LLM)

cost_conv_guide_7t   = $0.002175  (Turn 1–7: 16,710 in + 1,260 out)
cost_conv_visa_7t    = $0.002175
cost_conv_weather_7t = $0.002175
```

**Weighted average cost per conversation:**

```text
Scenario A:
  avg_cost_A = 85% × $0.001176 + 15% × $0 = $0.001000

Scenario B:
  avg_cost_B = 55% × $0.002175 + 45% × $0 = $0.001196
```

| Item | Scenario A (4 turns) | Scenario B (7 turns) |
|---|---|---|
| Cost / conversation (avg) | $0.0010 | $0.0012 |
| Monthly cost | **$9** | **$43** |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human ___×** | **500×** | **418×** |
| **Savings %** | **99.8%** | **99.8%** |

**Sanity check**:

```text
Cost/conv $0.001–$0.0012 → hợp lý cho model rẻ nhất bảng, web OFF, history ngắn.
Monthly A = $9 → cực rẻ, đúng với kỳ vọng "Budget Bot".
Scenario B đắt ~4.8× A về absolute ($43 vs $9) vì volume ×4 và turns ×1.75, nhưng
phần lớn volume tăng là Booking/Complaint ($0 LLM) → monthly B không đắt ×7 như tưởng.
```

---

### Config 2 — Premium Concierge

**Thông số config:**
- Model: Claude Sonnet 4.6 — $3.00/1M input, $15.00/1M output
- Web search: ON selective (Visa + Weather — mỗi turn 1 API call $0.008 + 800 tokens)
- History: Full (= (T−1) × 260 tokens, không giới hạn)
- Classifier: Keyword-based = $0

**Chi tiết cost per conversation theo intent:**

*Guide (Web OFF, Full history):*

| Turn | Input | Output | Cost model |
|------|-------|--------|------------|
| T1 | 1,830 | 180 | $0.008190 |
| T2 | 2,090 | 180 | $0.008970 |
| T3 | 2,350 | 180 | $0.009750 |
| T4 | 2,610 | 180 | $0.010530 |
| T5 | 2,870 | 180 | $0.011310 |
| T6 | 3,130 | 180 | $0.012090 |
| T7 | 3,390 | 180 | $0.012870 |

```text
cost_conv_guide_4t = $0.037440  (8,880 in × $3/1M + 720 out × $15/1M)
cost_conv_guide_7t = $0.073710  (18,270 in × $3/1M + 1,260 out × $15/1M)
```

*Visa (Web ON, Full history — mỗi turn +800 tokens input + $0.008 API):*

```text
4t: 12,080 in (=8,880 + 4×800) + 720 out + 4 API calls
cost_conv_visa_4t = (12,080×$3 + 720×$15)/1M + 4×$0.008
                  = $0.047040 + $0.032 = $0.079040

7t: 23,870 in (=18,270 + 7×800) + 1,260 out + 7 API calls
cost_conv_visa_7t = (23,870×$3 + 1,260×$15)/1M + 7×$0.008
                  = $0.090510 + $0.056 = $0.146510
```

*Weather = same structure as Visa:*

```text
cost_conv_weather_4t = $0.079040
cost_conv_weather_7t = $0.146510
```

*Booking + Complaint = $0 (handoff ngay sau classifier)*

**Weighted average:**

```text
Scenario A:
  avg_cost_A = 50%×$0.037440 + 25%×$0.079040 + 10%×$0.079040 + 15%×$0
             = $0.018720 + $0.019760 + $0.007904
             = $0.046384

Scenario B:
  avg_cost_B = 30%×$0.073710 + 15%×$0.146510 + 10%×$0.146510 + 45%×$0
             = $0.022113 + $0.021977 + $0.014651
             = $0.058741
```

| Item | Scenario A (4 turns) | Scenario B (7 turns) |
|---|---|---|
| Cost / conversation (avg) | $0.0464 | $0.0587 |
| Monthly cost | **$417** | **$2,115** |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human ___×** | **10.8×** | **8.5×** |
| **Savings %** | **90.7%** | **88.3%** |

**Sanity check**:

```text
Cost/conv $0.046–$0.059 → hợp lý với Sonnet ($3/$15) + web search.
Monthly A $417 ≈ chi phí 1 nhân viên part-time/tháng — đúng với "Premium".
Monthly B $2,115 — vẫn rẻ hơn human 8.5×, nhưng nếu booking rate thấp thì margin
sẽ bị ăn mòn. Knob đắt nhất: web search đóng góp $0.032–$0.056/conv cho Visa intent.
```

---

### Config 3 — Smart Mix

**Thông số config:**
- Model: Claude Haiku 4.5 — $1.00/1M input, $5.00/1M output
- Web search: ON selective (Visa + Weather)
- History: Last 5 turns (= min(T−1, 5) × 260 tokens)
- Classifier: Keyword-based = $0

**Chi tiết token — Last 5 history:**

| Turn | History (Last 5) | Input (no web) | Input (web) |
|------|-----------------|---------------|-------------|
| T1 | 0 | 1,830 | 2,630 |
| T2 | 260 | 2,090 | 2,890 |
| T3 | 520 | 2,350 | 3,150 |
| T4 | 780 | 2,610 | 3,410 |
| T5 | 1,040 | 2,870 | 3,670 |
| T6 | 1,300 (cap 5) | 3,130 | 3,930 |
| T7 | 1,300 (cap 5) | 3,130 | 3,930 |

**Cost per conversation:**

```text
Guide (Web OFF, Last 5):
  4t: 8,880 in + 720 out → cost = (8,880×$1 + 720×$5)/1M = $0.012480
  7t: 18,010 in + 1,260 out → cost = (18,010×$1 + 1,260×$5)/1M = $0.024310

Visa (Web ON, Last 5):
  4t: 12,080 in + 720 out + 4 API
    = (12,080×$1 + 720×$5)/1M + 4×$0.008 = $0.015680 + $0.032 = $0.047680
  7t: 23,610 in + 1,260 out + 7 API
    = (23,610×$1 + 1,260×$5)/1M + 7×$0.008 = $0.029910 + $0.056 = $0.085910

Weather (Web ON, same as Visa):
  cost_weather_4t = $0.047680
  cost_weather_7t = $0.085910

Booking + Complaint = $0
```

**Weighted average:**

```text
Scenario A:
  avg_cost_A = 50%×$0.012480 + 25%×$0.047680 + 10%×$0.047680 + 15%×$0
             = $0.006240 + $0.011920 + $0.004768
             = $0.022928

Scenario B:
  avg_cost_B = 30%×$0.024310 + 15%×$0.085910 + 10%×$0.085910 + 45%×$0
             = $0.007293 + $0.012887 + $0.008591
             = $0.028771
```

| Item | Scenario A (4 turns) | Scenario B (7 turns) |
|---|---|---|
| Cost / conversation (avg) | $0.0229 | $0.0288 |
| Monthly cost | **$206** | **$1,036** |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human ___×** | **21.8×** | **17.4×** |
| **Savings %** | **95.4%** | **94.2%** |

**Sanity check**:

```text
Cost/conv $0.023–$0.029 → nằm giữa Budget ($0.001) và Premium ($0.059) — đúng với
"Smart Mix". Monthly A $206 ≈ 23× rẻ hơn human. Monthly B $1,036 — affordable và
vẫn để room cho margin tốt. Web search là cost driver lớn nhất trong config này:
$0.032–$0.056/conv cho Visa intent (70–80% cost/conv của Visa đến từ API calls).
```

---

### Config 4 (optional)

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | ~$0.018 (ước tính) | ~$0.022 (ước tính) |
| Monthly cost | ~$162 | ~$792 |
| **Rẻ hơn human ___×** | ~28× | ~23× |
| **Savings %** | ~96.4% | ~95.6% |

*Config 4 chưa tính chi tiết — ước tính dựa trên mix Flash-Lite (Guide) + Haiku (Visa), sẽ rẻ hơn Smart Mix ~20% do Guide chiếm 50% intent mix.*

---

## Quality + Speed estimate (qualitative)

Mỗi config — estimate Low / Medium / High. Không có công cụ đo chính xác trong lab, ước tính dựa trên model tier + web search + history.

| Config | Quality (Low/Med/High) | Speed (Low/Med/High) | Lý do |
|---|---|---|---|
| 1: Budget Bot | **Low** | **High** | Flash-Lite nhanh <200ms nhưng hay hallucinate với câu phức tạp, web OFF nên visa info có thể outdated |
| 2: Premium Concierge | **High** | **Medium** | Sonnet 4.6 rất tốt + web search real-time, nhưng web adds ~1–2s latency mỗi lượt Visa/Weather |
| 3: Smart Mix | **Medium-High** | **Medium-High** | Haiku 4.5 tốt hơn GPT-4o-mini (~80–85% quality Sonnet), web search cho 2 intent quan trọng, tốc độ khá nhanh |
| 4: Thrifty Expert | Medium | High | Flash-Lite nhanh cho 60% intent, Haiku xử lý Visa tốt, nhưng Guide quality thấp hơn Smart Mix |

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Tất cả ≥3 configs đã có cost/conv + monthly cho cả 2 scenarios
- [x] Đã so sánh từng config với human baseline ($0.50/conv)
- [x] Có quality + speed estimate cho mỗi config
- [x] Đã sanity check — không có số "quá lạ" (cost <$0.001 hoặc >$1/conv)

⚑ **Checkpoint 11:00**: ≥1 config đã tính cost xong &nbsp; · &nbsp; ⚑ **Checkpoint 11:20**: tất cả configs đã tính cost xong cho cả 2 scenarios.

Xong → mở `04-comparison-table.md`.
