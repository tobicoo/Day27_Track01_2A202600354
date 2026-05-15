# 05 · Recommendation + Justification — Kết luận & Chuẩn bị Present

> **Mục tiêu**: Chọn 1 config (hoặc combo) nhóm recommend deploy, viết justification ngắn gọn, và chuẩn bị 5 phút present.
>
> **Thời gian**: 10 phút (cuối phần Final) — Pens down lúc 12:00

---

## Bảng số ai cũng tính được. PM giỏi phải **recommend** và **justify**.

Đây là phần quan trọng nhất — phần phân biệt nhóm chỉ làm xong với nhóm thực sự hiểu sản phẩm.

---

## 4 câu hỏi nhóm phải trả lời

### Câu 1 — Recommend config nào?

```text
Nhóm recommend Smart Mix (Claude Haiku 4.5 + Web ON selective + Last 5 history) làm config
chính triển khai quanh năm. Lý do: monthly cost $206 (thấp điểm) và $1,036 (cao điểm) đều
affordable — tương đương 1 freelancer part-time nhưng chạy 24/7. Quality Medium-High đủ
phục vụ 85–90% câu hỏi tourist thực tế (Guide + Visa + Weather). Web search ON cho Visa
và Weather đảm bảo thông tin luôn chính xác — điều tối quan trọng vì sai visa info = khách
bị từ chối nhập cảnh = thảm họa uy tín.

Xem xét nâng lên Premium Concierge chỉ trong 2 tuần cao điểm Tết và lễ hội lớn, khi
booking intent tăng đột biến và 1 conversation thành công có thể convert thành tour $500+.
```

### Câu 2 — So với human baseline $0.50/conv → tiết kiệm bao nhiêu? Có đắt hơn human ở chỗ nào không?

```text
Tiết kiệm 95.4% ở Scenario A, 94.2% ở Scenario B.
Tổng tiết kiệm tuyệt đối: ~$4,294/tháng (thấp điểm) và ~$16,964/tháng (cao điểm).

AI không đắt hơn human ở bất kỳ chỗ nào trong bài tính này. Tuy nhiên cần lưu ý:
$0 LLM cost cho Booking KHÔNG có nghĩa là $0 nhân sự — vẫn cần ít nhất 1 sales agent
để handle handoff booking. AI thắng ở scale (1,200 conv/ngày không cần thêm người),
tính nhất quán (không có "ngày tệ"), và 24/7 phục vụ khách múi giờ khác.
```

### Câu 3 — Khi nào nên upgrade / downgrade config?

```text
Nên upgrade lên Premium Concierge khi:
  - Monthly conversations vượt 40,000 (cao điểm kéo dài > 1 tháng)
  - Quality complaint rate vượt 5% (khách phàn nàn chatbot trả lời sai/kém)
  - Booking conversion rate từ chatbot tăng rõ ràng (đo được qua UTM tracking)
  - Approaching peak: 2 tuần trước Tết, mùa hè tháng 6–8, dịp lễ 30/4–1/5

Nên downgrade về Budget Bot khi:
  - Monthly conversations dưới 5,000 liên tục 2 tháng (low season sâu)
  - Budget bị siết → cần minimize fixed cost
  - Chỉ dùng chatbot như FAQ lookup đơn giản, không cần Visa/Weather real-time
  - Đang trong giai đoạn A/B test để đo demand trước khi đầu tư

Trigger tự động: cài cost alert nếu monthly vượt $1,500 → review ngay xem có nên
thay đổi config hoặc optimize prompt để giảm token count.
```

### Câu 4 — Rủi ro lớn nhất của config được chọn?

```text
Rủi ro chính của Smart Mix:
1. Haiku 4.5 fail với câu hỏi quá phức tạp (itinerary 10 ngày cho gia đình 4 người
   với budget constraints và dietary restrictions) → chatbot trả lời vague hoặc sai
   → khách thất vọng. Mitigation: thêm fallback mechanism — nếu Haiku confidence thấp
   (<0.7 theo internal scoring), escalate conversation sang nhân viên thật.

2. Web search API cost spike nếu Tavily tăng giá hoặc Visa intent tăng đột biến.
   Mitigation: monitor Tavily invoice hàng tuần, có sẵn fallback sang Google Custom Search
   API (hoặc tắt web search và cập nhật RAG hàng ngày nếu cần).

3. Haiku 4.5 tiếng Anh tốt nhưng có thể kém với accent/typo từ non-native English speakers
   (khách Hàn, Nhật, Trung hỏi bằng tiếng Anh broken). Mitigation: test với diverse input
   samples trước khi go-live.
```

---

## Final answer — Recommendation in 1 paragraph

```text
Nhóm recommend triển khai Smart Mix (Claude Haiku 4.5, web search ON cho Visa và Weather,
history Last 5 turns) làm config chính quanh năm. Với monthly cost $206 (thấp điểm) và
$1,036 (cao điểm) — tiết kiệm 94–95% so với nhân viên người ($4,500–$18,000/tháng) —
config này đạt điểm ngọt nhất về cost/quality: Haiku 4.5 trả lời tốt 90% câu hỏi thực tế,
web search đảm bảo Visa và Weather luôn chính xác, và Last 5 history giữ đủ context cho
hầu hết conversation mà không đẩy token count lên mức không cần thiết. Knob ảnh hưởng cost
lớn nhất là model tier (đổi sang Sonnet tăng cost gần 2×) — do đó chỉ nên upgrade Premium
Concierge trong 2–3 tuần cao điểm thực sự khi booking conversion justify the cost. Rủi ro
chính là Haiku fail với câu hỏi phức tạp, cần thêm escalation logic trong implementation.
```

---

## Chuẩn bị Present (5 phút)

Chia 5 phút thành 5 nhịp. 1 người trong nhóm chính phụ trách 1 nhịp. Người còn lại trả lời Q&A.

### Nhịp 0:00 – 0:30 — Base flow + 3 knobs đã chọn

Ai trình bày: Bùi Minh Ngọc

Nói gì:

```text
"Chatbot travel agency xử lý 5 intent: Guide, Visa, Weather đi qua LLM, còn Booking
và Complaint chuyển thẳng cho nhân viên — không tốn LLM. 3 knobs chúng tôi tweak là:
model tier, web search bật/tắt, và độ dài history."
```

### Nhịp 0:30 – 1:00 — Config overview

Ai trình bày: Lê Đức Thanh

Nói gì (đọc nhanh tên + knobs 3 configs):

```text
"Config 1 — Budget Bot: Gemini Flash-Lite, web OFF, Last 3. Rẻ nhất, dành cho pilot.
Config 2 — Premium Concierge: Claude Sonnet 4.6, web ON Visa+Weather, Full history. Tốt nhất.
Config 3 — Smart Mix: Claude Haiku 4.5, web ON Visa+Weather, Last 5. Điểm ngọt của chúng tôi."
```

### Nhịp 1:00 – 2:00 — Cost comparison

Ai trình bày: Lê Đức Thanh

Nói gì (chiếu bảng so sánh, highlight rẻ nhất / đắt nhất):

```text
"Budget Bot chỉ tốn $9/tháng thấp điểm, $43 cao điểm — rẻ hơn nhân viên 500 lần.
Premium Concierge tốn $417 và $2,115 — vẫn tiết kiệm 88–91% so với nhân viên người.
Smart Mix nằm giữa: $206 và $1,036. Tất cả 3 config đều rẻ hơn nhân viên. Không có
config nào đắt hơn human ở bất kỳ scenario nào."
```

### Nhịp 2:00 – 3:00 — Key insight

Ai trình bày: Bùi Minh Ngọc

Nói gì (knob nào ảnh hưởng cost nhiều nhất + tại sao):

```text
"Knob ảnh hưởng cost lớn nhất là model tier — đổi từ Flash-Lite lên Haiku tăng cost
23 lần, đổi từ Haiku lên Sonnet tăng thêm 2 lần. Web search đứng thứ 2: $0.032/conv
cho Visa intent (chiếm 25% mix). History ảnh hưởng nhỏ nhất — chỉ vài cent/conv."
```

### Nhịp 3:00 – 4:30 — Recommendation + justification

Ai trình bày: Bùi Minh Ngọc (người mạnh nhất trong nhóm)

Nói gì (đọc paragraph "Final answer" ở trên):

```text
"Nhóm recommend triển khai Smart Mix làm config chính quanh năm. Monthly cost $206–$1,036
tiết kiệm 94–95% so với nhân viên, quality Medium-High đủ phục vụ 90% câu hỏi thực tế,
web search đảm bảo Visa và Weather luôn chính xác. Chỉ upgrade lên Premium Concierge
trong 2–3 tuần cao điểm thực sự khi booking conversion justify the cost. Rủi ro cần xử
lý: thêm escalation logic khi Haiku confidence thấp."
```

### Nhịp 4:30 – 5:00 — Hardest question prep

Ai trình bày: Lê Đức Thanh

Nhóm dự đoán câu hỏi khó nhất sẽ bị hỏi là gì?

```text
"Tại sao không dùng Budget Bot quanh năm nếu nó rẻ hơn 500 lần nhân viên? Smart Mix
đắt hơn Budget Bot 23 lần — premium đó có worth it không?"
```

Câu trả lời sẵn:

```text
Budget Bot web OFF nghĩa là visa info có thể outdated. Nếu Vietnam vừa đổi chính sách
visa exemption (đã xảy ra 3 lần 2023–2025) mà chatbot vẫn trả lời theo dữ liệu cũ →
khách bị từ chối ở cửa khẩu → 1 review 1 sao trên TripAdvisor có thể xóa đi hàng nghìn
đô doanh thu. Chi phí $197/tháng thêm cho Smart Mix là bảo hiểm rủi ro cực rẻ so với
risk đó.
```

---

## Q&A — 2 phút sau khi present xong

Sẵn sàng cho 1 câu từ class + 1 câu từ instructor. Không cần lo lắng — nếu chưa biết câu trả lời, nói "đây là điểm nhóm chưa nghĩ đến — sẽ tính lại sau buổi".

**3 câu instructor thường hỏi**:

1. *"Knob nào ảnh hưởng cost nhiều nhất trong config của nhóm? Tại sao?"*
2. *"Nếu provider tăng giá API ×2 → config của nhóm còn sống được không?"*
3. *"So với nhóm X (vừa present trước) — tại sao nhóm bạn chọn khác?"*

Suy nghĩ trước câu trả lời ngắn:

```text
1. Model tier — đổi từ Flash-Lite lên Haiku tăng cost 23×. Web search đứng thứ 2.
   History ảnh hưởng nhỏ nhất. Xem chi tiết trong 03-cost-calculation.md Câu 2.

2. Nếu Anthropic tăng giá Haiku 4.5 lên ×2 ($2/1M input): Smart Mix monthly B
   tăng từ $1,036 lên ~$1,650 — vẫn rẻ hơn human $18,000/tháng 11× lần. Config
   "còn sống" hoàn toàn. Nếu tăng ×10, mới cân nhắc switch sang DeepSeek V4 Pro
   (hiện $1.74/$3.48, rẻ hơn Haiku nhưng quality tương đương).

3. (Phụ thuộc nhóm X present gì — có thể skip hoặc highlight: nhóm mình chọn
   web ON selective thay vì web OFF để tránh rủi ro visa info outdated.)
```

---

## Bảng kiểm cuối cùng — trước 12:00 Pens Down

- [x] Đã trả lời 4 câu PM (Recommend / Savings / Threshold / Risk)
- [x] Final answer paragraph viết gọn (5–7 câu)
- [x] Phân công 5 nhịp present cho mỗi thành viên
- [x] Có sẵn câu trả lời cho 3 câu Q&A dự đoán
- [x] Comparison table có sẵn để chiếu / chuyền tay khi present
- [ ] Repo đã commit + push (sẽ nộp link sau buổi học)

---

## Sau buổi học

1. **Commit + push repo** với tất cả file đã điền.
2. **Dán link repo** vào Discord `#day27-evidence-boards` trước 23:59.
3. **Chuẩn bị cho D28**: peer review giữa các nhóm — sẽ bị hỏi câu chất vấn khó hơn instructor. Polish thêm bảng + recommendation tối nay.

*Hôm nay bạn chứng minh bằng số. Ngày mai bạn bảo vệ bằng logic.*
