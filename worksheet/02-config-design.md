# 02 · Configuration Design — Đặt tên + Chốt knobs cho ≥3 Configs

> **Mục tiêu**: Biến phác thảo ở `01-base-flow.md` thành ≥3 configurations chi tiết, mỗi config có tên + 3 knobs đã chốt + lý do chọn.
>
> **Thời gian**: 15 phút (đầu phần Main, trước khi tính cost)

---

## Tại sao đặt tên + viết lý do?

Khi present, nhóm sẽ nói "Config 1, Config 2, Config 3" → người nghe sẽ chán ngay. Đặt tên gợi mở (Budget Bot, Premium Concierge, Smart Mix...) giúp memorable + cho thấy nhóm hiểu rõ tradeoff. Viết lý do giúp nhóm tự kiểm tra: "Mình chọn config này vì lý do gì? Có justify được không?"

---

## Cách điền

Với mỗi config: đặt tên + chốt 3 knobs + viết 2–3 câu lý do chọn. Mỗi câu lý do phải gắn với 1 tình huống thực tế (volume thấp / khách hỏi visa nhiều / budget bị siết...).

Tham khảo bảng pricing chi tiết tại `cost-reference-card.md` mục **3. Decision Points**.

---

## Config 1

**Tên config** (gợi mở: "Budget Bot", "Bare Minimum", "Lean Mode", "Night Mode" — đặt tên có cá tính):

```text
Budget Bot
```

### 3 Knobs

**① Model tier**:

```text
Response model: Gemini 2.5 Flash-Lite → giá $0.10 / $0.40 per 1M tokens (input/output)
Classifier model: Keyword-based (rule-based) → $0 (không dùng LLM)
```

**② Web search**:

```text
☑ OFF — chỉ dùng RAG, không web search
□ ON selective — bật cho intent: __________________
□ ON broad
```

**③ History management**:

```text
☑ Last 3
□ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

Trước khi viết, tự hỏi:

- Config này phục vụ tình huống nào tốt nhất? (mùa thấp điểm? night-time? volume cao đột biến?)
- Trade-off chính là gì? (Rẻ nhưng kém chất lượng? Đắt nhưng chính xác?)
- Khách hàng nào sẽ hài lòng nhất với config này? Khách nào sẽ thất vọng?

```text
Budget Bot phù hợp cho giai đoạn pilot — khi chưa biết actual volume và cần kiểm chứng
demand trước khi đầu tư. Mùa thấp điểm (300 conv/ngày) không cần chất lượng cao vì khách
chủ yếu hỏi FAQ cơ bản (giờ mở cửa, địa chỉ, thời tiết tổng quan). Chi phí cực thấp cho
phép công ty chạy thử 3–6 tháng không đau đớn về ngân sách.
```

### Rủi ro lớn nhất của config này

```text
Visa info có thể outdated (web OFF) — nếu chính sách thay đổi mà RAG chưa cập nhật,
chatbot trả lời sai → khách bị từ chối nhập cảnh → review xấu và tổn thất uy tín nghiêm trọng.
```

---

## Config 2

**Tên config**:

```text
Premium Concierge
```

### 3 Knobs

**① Model tier**:

```text
Response model: Claude Sonnet 4.6 → giá $3.00 / $15.00 per 1M tokens (input/output)
Classifier model: Keyword-based (rule-based) → $0
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa/Policy + Weather/Event
□ ON broad
```

**③ History management**:

```text
□ Last 3
□ Last 5
☑ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Premium Concierge nhắm đến trải nghiệm tốt nhất có thể — khách VIP hoặc mùa cao điểm khi
1 cuộc trò chuyện thành công có thể convert thành booking $500–$2,000. Sonnet 4.6 trả lời
rất tự nhiên, hiểu ngữ cảnh tốt (nhớ tourist đã nói "tôi đi 2 người, budget $2,000" ở turn 1
→ gợi ý phù hợp ở turn 7). Full history tránh mọi tình huống chatbot "quên" thông tin quan trọng.
```

### Rủi ro lớn nhất của config này

```text
Monthly cost Scenario B (~$2,115) cao — nếu conversion rate từ chatbot sang booking không
đủ tốt, ROI âm. Cần track carefully: cost per booking vs. revenue per booking.
```

---

## Config 3

**Tên config**:

```text
Smart Mix
```

### 3 Knobs

**① Model tier**:

```text
Response model: Claude Haiku 4.5 → giá $1.00 / $5.00 per 1M tokens (input/output)
Classifier model: Keyword-based (rule-based) → $0
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa/Policy + Weather/Event
□ ON broad
```

**③ History management**:

```text
□ Last 3
☑ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Smart Mix là điểm ngọt nhất — Haiku 4.5 đủ thông minh cho travel FAQ (benchmark tốt hơn
GPT-4o-mini ở reasoning) nhưng rẻ hơn Sonnet 3×. Web search bật cho Visa và Weather đảm bảo
thông tin chính xác ở 2 intent quan trọng nhất. Last 5 history giữ đủ context cho 90% trường
hợp (4–5 lượt phổ biến) mà không đẩy token count lên quá cao ở Scenario B.
```

### Rủi ro lớn nhất của config này

```text
Haiku 4.5 có thể fail với câu hỏi phức tạp như "thiết kế lộ trình 10 ngày tối ưu chi phí
cho nhóm 4 người có 2 trẻ em" — cần fallback mechanism hoặc monitoring để detect khi nào
cần escalate lên model mạnh hơn.
```

---

## Config 4 (optional — nếu thời gian dư)

Nhóm có thể thiết kế thêm config thứ 4 để có thêm điểm so sánh. Không bắt buộc.

**Tên config**:

```text
Thrifty Expert
```

### 3 Knobs

```text
Model: Mix — Gemini 2.5 Flash-Lite cho Guide/Weather, Claude Haiku 4.5 cho Visa
Web: ON selective (Visa + Weather)
History: Last 3
```

### Lý do

```text
Dùng đúng model cho đúng intent: Visa cần Haiku để hiểu policy phức tạp + web search.
Guide và Weather đủ với Flash-Lite rẻ. Tiết kiệm ~40% so với Smart Mix thuần Haiku.
```

---

## Bảng kiểm trước khi tính cost

- [x] ≥3 configs đã đặt tên (không chỉ "Config 1/2/3")
- [x] Mỗi config đã chốt rõ 3 knobs (không còn ô trống)
- [x] Mỗi config có ≥2 câu lý do
- [x] 3 configs đủ khác biệt — không phải chỉ đổi mỗi 1 knob nhỏ
- [x] Nhóm đồng thuận đây là 3 configs đáng so sánh

**Nếu 3 configs quá giống nhau** (chỉ đổi model, knobs khác giống hệt) → quay lại tweak. Mục đích là thấy tradeoff — configs giống nhau quá → không thấy tradeoff.

Xong → mở `03-cost-calculation.md` để bắt đầu tính cost.
