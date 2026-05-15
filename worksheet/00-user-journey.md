# 00 · User Journey Simulation — Đóng vai Tourist

> **Mục tiêu**: Trước khi tính chi phí, nhóm phải hình dung được khách hàng thật sự hỏi gì, hỏi như thế nào, và 1 conversation thực tế trông ra sao.
>
> **Thời gian**: 8 phút (trong 15 phút phần Setup)

---

## Tại sao phải làm bước này?

Nếu nhóm bắt đầu tính cost mà chưa biết tourist hỏi gì → mọi con số chỉ là lý thuyết. Bước này buộc nhóm "chạm" sản phẩm trước khi mở Excel.

---

## Bước 1 — Mỗi người đóng vai 1 tourist (4 phút)

Tưởng tượng mình là 1 khách du lịch nước ngoài đang plan trip Việt Nam. Bạn vừa mở website công ty du lịch, thấy có chatbot ở góc màn hình. Bạn sẽ hỏi gì?

Trước khi viết, tự hỏi:

- Mình từ đâu đến? Mỹ, Anh, Hàn, Nhật, Úc?
- Đi 1 mình hay đi nhóm? Budget khoảng bao nhiêu?
- Đã biết gì về Việt Nam? Lần đầu đến hay đã đến rồi?
- Mình lo lắng điều gì nhất? (visa, an toàn, ngôn ngữ, thời tiết, ẩm thực, lừa đảo...)

Viết **5–7 câu hỏi bằng tiếng Anh** mình sẽ thật sự gửi cho chatbot. Viết câu hỏi tự nhiên, đúng giọng tourist — không phải đặt câu hỏi "nghe có vẻ technical".

→ Mỗi người viết vào ô dưới (chưa có gì sẵn — đừng nhìn người bên cạnh):

### Tourist #1 (Tên thành viên: Bùi Minh Ngọc — 2A202600354)

```text
[American solo traveler, first time in Vietnam, budget ~$1,500 for 10 days]

1. Do I need a visa to enter Vietnam as a US passport holder, and how long can I stay?
2. What's the best time of year to visit Ha Long Bay — I've heard the weather can be rough?
3. Is it safe to eat street food in Hanoi? Any dishes I absolutely must try?
4. How do I get from Hanoi airport to the Old Quarter — is Grab safe to use?
5. I'm interested in a 3-day Sapa trekking tour. What's included and what's the price range?
6. Can you recommend a 10-day itinerary covering Hanoi, Ha Long, and Hoi An?
7. Are ATMs widely available in smaller towns, or should I bring cash USD?
```

### Tourist #2 (Tên thành viên: Lê Đức Thanh)

```text
[Australian couple, mid-range budget ~$3,000 total, second trip to Southeast Asia]

1. We visited Thailand last year — is Vietnam similar in terms of tourist infrastructure?
2. What's the visa-on-arrival process for Australian citizens, and are there any recent changes?
3. Is Hoi An worth visiting in October, or is it too rainy?
4. We want a private car transfer from Da Nang to Hoi An — can you arrange that?
5. What are the top 3 restaurants in Hoi An for a special dinner — something with ambience?
6. How many days should we spend in Ho Chi Minh City, and what must we see?
```

### Tourist #3 (Tên thành viên: Thành viên 3)

```text
[Korean solo female traveler, 25 years old, backpacker budget ~$50/day]

1. I'm traveling solo as a woman — is Vietnam generally safe for female travelers?
2. What's the cheapest way to travel from Hanoi to Ho Chi Minh City — overnight bus or train?
3. Do most guesthouses in Vietnam have English-speaking staff?
4. I accidentally booked the wrong tour date — can I change or cancel my booking?
5. Is tap water drinkable, or should I buy bottled water everywhere?
6. Are there any cultural customs I should know to avoid offending locals?
7. What's the current weather like in Da Nang this week?
```

---

## Bước 2 — Gom lại và phân loại (4 phút)

Cả nhóm chụm vào, gom tất cả câu hỏi lại. Trước khi điền bảng, thảo luận 1 phút:

- Có câu hỏi nào lặp lại giữa các tourist không?
- Có chủ đề nào không ai trong nhóm nghĩ tới ban đầu nhưng quan trọng?
- Câu nào chatbot có thể trả lời được? Câu nào cần chuyển sang nhân viên thật?

5 intent có sẵn (tham khảo `cost-reference-card.md` mục 2):

- **Visa/Policy** — chính sách, thủ tục nhập cảnh
- **Điểm đến/Guide** — gợi ý đi đâu, làm gì, ăn gì
- **Thời tiết/Sự kiện** — info real-time
- **Tour/Booking** — đặt vé, đặt tour, đặt phòng → chuyển sales
- **Khiếu nại** — phàn nàn → chuyển manager

Sau khi gom, điền bảng phân loại:

| # | Câu hỏi (1 dòng) | Intent thuộc loại nào | Cần bao nhiêu lượt chat để xong? | Bot trả lời hay chuyển người? |
|---|---|---|---|---|
| 1 | Do I need a visa as a US citizen? | Visa/Policy | 3–4 lượt (hỏi thêm chi tiết) | ☑ Bot |
| 2 | Best time to visit Ha Long Bay? | Thời tiết/Sự kiện | 2–3 lượt | ☑ Bot |
| 3 | Is street food safe in Hanoi? | Điểm đến/Guide | 2 lượt | ☑ Bot |
| 4 | How to get from airport to Old Quarter? | Điểm đến/Guide | 2 lượt | ☑ Bot |
| 5 | 3-day Sapa trekking tour — price & details? | Tour/Booking | 1 lượt → chuyển sales | ☑ Người |
| 6 | Recommend 10-day itinerary? | Điểm đến/Guide | 5–7 lượt (nhiều tùy chỉnh) | ☑ Bot |
| 7 | Visa-on-arrival process for Australians? | Visa/Policy | 3–4 lượt | ☑ Bot |
| 8 | Is Hoi An rainy in October? | Thời tiết/Sự kiện | 2 lượt | ☑ Bot |
| 9 | Cancel/change wrong tour booking? | Khiếu nại | 1 lượt → chuyển manager | ☑ Người |
| 10 | Current weather in Da Nang this week? | Thời tiết/Sự kiện | 1 lượt (real-time) | ☑ Bot |

---

## Bước 3 — Rút insight cho nhóm (cuối phần Setup)

Trả lời nhanh 4 câu — sẽ dùng lại ở các bước sau:

**Tổng số câu hỏi nhóm gom được**:

```text
19 câu hỏi (7 + 6 + 7, sau khi gom còn 10 câu đại diện trong bảng)
```

**Phân bố intent thực tế của nhóm** (% mỗi intent):

```text
Guide:     45%  (điểm đến, ăn uống, di chuyển, lịch trình)
Visa:      25%  (thủ tục nhập cảnh, cập nhật chính sách)
Weather:   15%  (thời tiết real-time, mùa phù hợp)
Booking:   10%  (đặt tour, transfer)
Khiếu nại:  5%  (hủy/đổi booking)
```

**Số lượt chat trung bình để xong 1 chủ đề**:

```text
Guide: 4 lượt (khách thường hỏi follow-up — "what about budget?", "any tips?")
Visa: 4 lượt (nhiều điều kiện — quốc tịch, thời hạn, fee)
Weather: 2 lượt (info đơn giản, real-time)
Booking: 1 lượt rồi handoff
Khiếu nại: 1 lượt rồi handoff
```

**Đối chiếu với đề bài** (Scenario A = 4 lượt, Scenario B = 7 lượt):

```text
Hợp lý vì Scenario A (4 lượt) khớp với Guide và Visa — 2 intent chiếm 70%.
Scenario B (7 lượt) phản ánh khách premium hỏi kỹ lộ trình 10 ngày hoặc so sánh
nhiều điểm đến — thực tế nhóm gặp khi đóng vai Tourist #1 (itinerary question).
```

**Insight bất ngờ — điều gì nhóm chỉ hiểu sau khi đóng vai?**

```text
Tourist thường mix nhiều intent trong 1 conversation: hỏi visa xong hỏi luôn thời tiết
rồi hỏi lịch trình. Câu hỏi booking thường rất ngắn (1 lượt) nhưng câu hỏi guide có
thể kéo dài 6–7 lượt nếu khách muốn personalize itinerary. Điều này giải thích tại
sao Scenario B không đắt ×4 so với A — phần lớn tăng volume là Booking/Complaint ($0 LLM).
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Mỗi người trong nhóm đã viết ≥5 câu hỏi tourist
- [x] Đã gom + phân loại intent cho ≥10 câu (bảng trên)
- [x] Đã có phân bố intent % của nhóm (so với đề bài)
- [x] Có ít nhất 1 insight về cách tourist thật sự dùng chatbot

Xong → mở `01-base-flow.md`.
