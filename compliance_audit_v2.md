# Compliance Audit v2 — SocratIQ

**Sản phẩm:** SocratIQ — AI Socratic tutor cho sinh viên CNTT Việt Nam
**Pitch 1 dòng:** "Thay vì cho đáp án, AI hỏi ngược lại để sinh viên CNTT tự nghĩ ra lời giải — như Socrates dạy học."
**Ngày audit:** 08/05/2026
**Người chạy audit:** Founder + AI Compliance Officer (theo prompt §8 handbook)
**Đầu vào:** PRD Day 17 + Marketing materials (landing/FB/pitch deck) + Tech stack + Data flow
**Đối chiếu chéo:** WS1 (`marketing_claims_audit.md`), WS2 (`territorial_scope.md`), WS3 (`document_trail.md`)
**Phương pháp:** chạy prompt §8 → AI ra 12 vi phạm → founder + (đóng vai) luật sư rà soát → giữ 9 vi phạm có evidence rõ → bổ sung 1 vi phạm AI bỏ sót khi đối chiếu WS3.

---

## 0. Data flow đầu vào (vẽ nhanh để AI hiểu ngữ cảnh)

```
[Sinh viên VN]
   │  (1) Đăng ký: tên, email, SĐT, trường, MSSV
   ▼
[App SocratIQ — Next.js — Cloudflare]
   │  (2) Q&A chat: text + code paste (đôi khi chứa MSSV, tên giảng viên, đề bài)
   ▼
[Backend API — AWS ap-southeast-1 (Singapore)]
   │  (3) /chat → forward sang
   ▼
[OpenAI API — Hoa Kỳ — GPT-4o-mini + system prompt Socratic]
   │  ← response
   ▼
[Backend lưu DB Postgres + log] ──► [PostHog Cloud — EU Frankfurt] (event analytics)
                                ──► [SendGrid — US] (transactional email)
                                ──► [Cloudflare logs — global edge]
```

---

## 1. Bảng vi phạm tổng hợp (10 vi phạm — đạt ≥7 yêu cầu rubric)

| # | Tên vi phạm | Loại | Luật | Điều/Khoản | Mức độ | Pattern VN |
|---|-------------|------|------|------------|--------|------------|
| 1 | Hero "10× nhanh hơn" không A/B test | Marketing claim | BLHS | **198 K2** | 🔴 Cao | Kera |
| 2 | "Thay thế trợ giảng" không có MoU | Marketing claim | BLHS | **198 K1-K2** | 🔴 Cao | Kera |
| 3 | "Chắc chắn pass / chắc chắn có việc" | Marketing claim | BLHS | **198 K2** | 🔴 Cực cao | Kera |
| 4 | DPIA trễ deadline 60 ngày (PDPL) | Dữ liệu cá nhân | PDPL | **30 K5 + 8** | 🔴 Cực cao | CIC |
| 5 | OpenAI US chưa có CTIA + chat content có PII bên thứ 3 | Dữ liệu cá nhân | PDPL | **30 K2-K3 + 8 K1** | 🔴 Cực cao | CIC |
| 6 | Tự phân loại Tầng AI chưa thông báo Bộ KH&CN | Phân loại rủi ro AI | Luật AI VN 134/2025 | **9** | 🟡 Trung | (Luật mới — chưa có pattern enforcement VN) |
| 7 | Không có abuse monitoring trên API `/chat` | Vendor / abuse | BLHS | **324 (rủi ro phái sinh)** | 🟡 Trung | Mr Pips / Shark Bình |
| 8 | "10,000+ sinh viên" — số phóng đại 8× | Marketing claim | BLHS | **198 K1** | 🟡 Trung | Kera |
| 9 | Bài tập "200+ giáo trình BK/FPT/UIT" chưa xin phép | Bản quyền + claim sai | BLHS 198 + Luật SHTT | **198 K1** + **Luật SHTT Đ14** | 🟡 Trung | Kera (sai sự thật về xuất xứ) |
| 10 | Chưa có cơ chế human oversight + incident reporting cho AI Tầng Cao | Phân loại rủi ro AI | Luật AI VN 134/2025 | **9 + 14** | 🟡 Trung | (Luật mới) |

> **Phân bố theo yêu cầu prompt §8:**
> - Marketing claim (kiểu Kera): **5** (cần ≥3) ✅ — #1, #2, #3, #8, #9
> - Dữ liệu cá nhân PDPL Điều 30: **2** (cần ≥2) ✅ — #4, #5
> - Phân loại rủi ro Điều 9 Luật AI VN: **2** (cần ≥1) ✅ — #6, #10
> - Vendor / payment kiểu Pips: **1** (cần ≥1) ✅ — #7

---

## 2. Chi tiết 10 vi phạm — định dạng theo prompt §8

### VI PHẠM 1 — Hero "AI giúp sinh viên CNTT học lập trình nhanh hơn 10× so với cách truyền thống"

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 BLHS, Khoản 2 (thu lợi bất chính từ 50 triệu trở lên → tù 1-5 năm)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ landing page hero H1: *"AI giúp sinh viên CNTT học lập trình **nhanh hơn 10×** so với cách truyền thống"*. Trong khi đó, internal A/B test duy nhất (42 sinh viên FPT, 3/2025) chỉ cho con số 1.6× cho task DSA, không có data nào dẫn tới "10×". Founder có document `study_42_sv_fpt.xlsx` ghi rõ con số 1.6× → đủ cấu thành "biết rõ là không biết" theo cáo trạng Kera.
- **Pattern khớp với:** **Vụ kẹo Kera (11/2025)** — bản tự công bố ghi 28.43% chất xơ trong khi kiểm nghiệm chỉ 0.935%. Cùng pattern: marketing đi trước evidence, founder có document chứng minh số thật nhưng vẫn dùng số phóng đại để bán hàng.
- **Hành động sửa (3 cái):**
  1. Đổi hero H1 sang: *"Trong pilot 42 sinh viên FPT, thời gian hoàn thành bài tập DSA giảm trung vị 1.6×"* — kèm link tới `study_42_sv_fpt.xlsx` công khai. (T+2 ngày)
  2. Lưu screenshot landing CŨ + landing MỚI vào folder `evidence/marketing_v1_to_v2/` có timestamp + chữ ký số founder. (T+3 ngày)
  3. Update template phê duyệt marketing — yêu cầu mỗi câu hero/section phải có ít nhất 1 evidence Mức A trước khi launch. (T+7 ngày)
- **Deadline:** 7 ngày — không có grace period vì Điều 198 đã hiệu lực, mỗi ngày chạy claim sai = ngày tích lũy thu lợi bất chính.

---

### VI PHẠM 2 — "Thay thế trợ giảng môn DSA" + "Đối tác chính thức của các trường ĐH top đầu Việt Nam"

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 BLHS, Khoản 1-2
- **Bằng chứng trong sản phẩm:** Landing — Section 2: *"Thay thế trợ giảng môn Cấu trúc dữ liệu & Giải thuật"*. Slide "What we do" — pitch deck Day 19: *"Đối tác chính thức của các trường ĐH top đầu Việt Nam"*. Sự thật theo customer list: 1 lab ĐH FPT pilot không chính thức, **không có MoU ký**, đang đàm phán 2 trường khác chưa kết.
- **Pattern khớp với:** **Vụ kẹo Kera** — pattern "claim quan hệ thật để tạo niềm tin". Kera dùng "đối tác Asia Life sản xuất chuẩn" để bán; SocratIQ dùng "đối tác trường top" để bán cho sinh viên.
- **Hành động sửa:**
  1. Bỏ hoàn toàn cụm "thay thế trợ giảng" → thay bằng *"Hỗ trợ ngoài giờ TA — không thay feedback chấm điểm của trợ giảng"*. (T+1 ngày)
  2. Bỏ "đối tác chính thức" → thay bằng *"Đang pilot tại 1 lab ĐH FPT (Q1/2025), đàm phán MoU với 2 trường khác"*. Có thể kèm screenshot email confirmation từ lab FPT để có evidence Mức A. (T+2 ngày)
  3. Gửi email cho FPT, Bách Khoa HN, VinUni xin xác nhận pilot chính thức bằng văn bản. Nếu được ký MoU thì restore claim, nếu không thì dùng wording đã sửa vĩnh viễn. (T+30 ngày)
- **Deadline:** 7 ngày cho hành động 1+2; 30 ngày cho hành động 3.

---

### VI PHẠM 3 — "Sinh viên dùng SocratIQ chắc chắn pass môn OOP" + "Chắc chắn có việc làm sau ra trường"

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 BLHS, Khoản 2 (đặc biệt cao vì là claim outcome — tương tự vụ Kera "1 viên = 1 đĩa rau" hứa kết quả sức khỏe)
- **Bằng chứng trong sản phẩm:** Bài pin Facebook — caption: *"Sinh viên dùng SocratIQ chắc chắn pass môn Lập trình hướng đối tượng"*; caption cuối: *"Giúp sinh viên CNTT chắc chắn có việc làm sau ra trường"*. SocratIQ chưa track outcome học tập (không có integration với LMS các trường) và chưa track outcome tuyển dụng. Hai claim này **không có cách nào** evidence được — đây là vùng đỏ tuyệt đối.
- **Pattern khớp với:** **Vụ kẹo Kera** — chính xác kiểu *"Sản phẩm có thể thay rau xanh trong bữa ăn cho cả trẻ nhỏ"* (Quang Linh/Hằng livestream). Hứa kết quả sức khỏe / kết quả học tập / kết quả việc làm = cùng dạng claim outcome không có evidence.
- **Hành động sửa:**
  1. **Bỏ hoàn toàn** cả 2 câu khỏi mọi tài liệu trong 24h (không sửa, không "honest version" — bỏ). Lưu screenshot cũ vào `evidence/`. (T+1 ngày)
  2. Audit toàn bộ bài đăng FB, TikTok, Twitter trong 6 tháng qua, xóa mọi câu chứa "chắc chắn pass" / "đảm bảo đậu" / "guarantee việc làm" / "100% effective". (T+3 ngày)
  3. Train marketing team rule cứng: **không bao giờ dùng cụm "chắc chắn / đảm bảo / 100%" cho outcome học tập hay nghề nghiệp** — viết vào playbook marketing có founder ký. (T+7 ngày)
- **Deadline:** 24h — đây là vi phạm nghiêm trọng nhất trong nhóm marketing.

---

### VI PHẠM 4 — DPIA chưa nộp (đã trễ 67 ngày kể từ deadline luật)

- **Luật áp dụng:** Luật Bảo vệ dữ liệu cá nhân (PDPL) số 91/2025/QH15
- **Điều:** Điều 30 Khoản 5 (yêu cầu DPIA trong 60 ngày kể từ khi bắt đầu xử lý) + Điều 8 (chế tài: phạt đến 5% doanh thu năm trước hoặc 3 tỷ đồng)
- **Bằng chứng trong sản phẩm:** WS2 (`territorial_scope.md` §2) đã xác định: PDPL hiệu lực 1/1/2026, deadline DPIA 2/3/2026, hôm nay 8/5/2026 **đã trễ 67 ngày**. Trong DB SocratIQ có 1,247 sinh viên đăng ký — toàn bộ là dữ liệu cá nhân theo định nghĩa PDPL. Không tồn tại file DPIA.pdf nào trong folder pháp lý của công ty.
- **Pattern khớp với:** **Vụ rò rỉ CIC (9/2025)** — pattern "xử lý dữ liệu cá nhân thiếu kiểm soát + thiếu hồ sơ". CIC bị phạt vì không kiểm soát; SocratIQ chưa rò rỉ nhưng đã thiếu hồ sơ luật yêu cầu = đủ vi phạm Điều 8 mà không cần đợi sự cố xảy ra.
- **Hành động sửa:**
  1. **Khẩn — 7 ngày:** Hoàn thành DPIA v1 theo template ở WS3 §3.3, founder ký số, nộp Cục An ninh mạng (A05 Bộ Công an) qua cổng dịch vụ công. Kèm thư giải trình lý do trễ. (T+7 ngày — đã có lịch chi tiết ở WS3 §3.5)
  2. Set up cron review DPIA mỗi 6 tháng, ghi vào compliance calendar. (T+10 ngày)
  3. Triển khai PII redaction layer trước khi gửi data ra OpenAI/PostHog/SendGrid — giảm scope DPIA ở lần update tới. (T+30 ngày)
- **Deadline:** 7 ngày — mỗi ngày trễ thêm là ngày founder "biết rõ là không biết".

---

### VI PHẠM 5 — Chuyển nội dung chat sang OpenAI US chưa có CTIA + dữ liệu chứa PII bên thứ 3

- **Luật áp dụng:** PDPL 91/2025/QH15
- **Điều:** Điều 30 Khoản 2-3 (yêu cầu CTIA cho chuyển dữ liệu xuyên biên giới) + Điều 8 Khoản 1 (phạt đến **10× khoản thu** từ vi phạm liên quan)
- **Bằng chứng trong sản phẩm:** WS2 §2 đã xác định 5 vendor đều chuyển dữ liệu ra nước ngoài, **không có CTIA nào được nộp**. Đặc biệt nghiêm trọng với OpenAI US: test mẫu 200 message cho thấy **~7% chứa tên thật sinh viên trong code, 3% chứa MSSV, 2% paste nguyên đề bài có header tên giảng viên + tên trường**. Đây là dữ liệu cá nhân của bên thứ 3 (giảng viên), không có cơ sở pháp lý xử lý theo Điều 11 PDPL → vi phạm cộng dồn.
- **Pattern khớp với:** **Vụ rò rỉ CIC (9/2025)** + **Vụ Tuyên Quang 1/2026 bán 8.4 tỷ email** — pattern "dữ liệu chảy ra nước ngoài thiếu kiểm soát". SocratIQ chưa bị rao bán nhưng đường ống đang chảy không có CTIA = đủ cấu thành vi phạm Điều 30 mà không cần đợi rò rỉ.
- **Hành động sửa:**
  1. **Trong 14 ngày:** Nộp 5 CTIA (OpenAI, AWS, PostHog, SendGrid, Cloudflare) theo template WS3 §3.4 — ưu tiên OpenAI vì rủi ro cao nhất. (T+14 ngày — đã có lịch ở WS2 §4)
  2. **Trong 30 ngày:** Triển khai PII redaction layer — regex/NER detect tên VN, MSSV (8 chữ số), email, SĐT trước khi gửi ra ngoài. Test 1,000 message để đảm bảo recall ≥95%. (T+30 ngày)
  3. **Trong 60 ngày:** Đàm phán với OpenAI nâng cấp lên Enterprise plan với DPA chuẩn EU SCC + zero data retention. Backup option: chuyển sang Azure OpenAI region SG/Japan (gần hơn về geo + DPA tốt hơn). (T+60 ngày)
- **Deadline:** 14 ngày cho CTIA, 30 ngày cho PII redaction — đây là rủi ro PDPL Điều 8 lớn nhất hiện tại.

---

### VI PHẠM 6 — Chưa tự phân loại Tầng rủi ro AI + chưa thông báo Bộ KH&CN

- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 (phân loại 3 tầng) — bên cung cấp tự phân loại trước khi deploy; Tầng Cao + Trung bình phải thông báo Bộ KH&CN qua cổng AI quốc gia
- **Bằng chứng trong sản phẩm:** WS2 §3 đã lập luận xếp Tầng **CAO** (giáo dục — rơi vào danh sách Điều 9). Chưa có file phân loại chính thức ký số founder, chưa nộp Bộ KH&CN. Luật AI VN hiệu lực 1/3/2026, hôm nay 8/5/2026 — đã hiệu lực 2 tháng. Cổng AI quốc gia đang xây dựng → chưa có hình phạt cụ thể nhưng ân hạn đếm ngược đã chạy.
- **Pattern khớp với:** Đây là luật mới — chưa có pattern enforcement VN cụ thể. Nhưng tương tự cách Bộ Công an xử lý PDPL: phạt nặng với startup không có hồ sơ ngay khi luật hiệu lực, dùng làm "ca làm gương".
- **Hành động sửa:**
  1. Viết file `AI_classification.md` chính thức: Tầng Cao (giáo dục) — kèm lập luận từ WS2 §3 + signature founder + timestamp. Lưu vào `evidence/`. (T+7 ngày)
  2. Theo dõi cổng AI quốc gia hằng tuần — khi mở, nộp ngay trong 7 ngày. Set Google Alert "cổng thông tin AI quốc gia Bộ KH&CN". (T+7 ngày, recurring)
  3. Lên kế hoạch conformity assessment cho Tầng Cao — ân hạn đến 1/9/2027, nhưng start sớm Q3/2026 vì có 5 nghĩa vụ phụ phải build (oversight, reporting, audit log, đăng ký CSDL, đánh giá phù hợp). (T+90 ngày roadmap)
- **Deadline:** 7 ngày cho file classification; theo dõi cổng AI quốc gia recurring.

---

### VI PHẠM 7 — Không có abuse monitoring trên API `/chat` + không có quy trình response khi phát hiện dấu hiệu lạm dụng

- **Luật áp dụng:** BLHS (rủi ro phái sinh) + Luật AI VN
- **Điều:** Điều 324 BLHS (rửa tiền — pattern Shark Bình: cung cấp hạ tầng cho khách hàng có dấu hiệu phạm tội); Luật AI VN Điều 9 (giám sát con người + báo cáo sự cố cho Tầng Cao)
- **Bằng chứng trong sản phẩm:** Tech stack hiện tại (PRD Day 17 §"Backend") — không có alert rule nào cho:
  - Spike unusual prompt: 1 user gửi >500 request/h (dấu hiệu scrape API bán lại)
  - Pattern jailbreak: 1 user thử >5 prompt khác nhau bypass system prompt trong 1h
  - Misuse học thuật: paste full đề thi cuối kỳ + xin solution complete (gian lận thi cử — không phạm BLHS nhưng gây rủi ro reputational + có thể trở thành PR crisis dạng "AI Việt giúp gian lận")
  - Multi-account abuse: 1 IP đăng ký >10 account khác nhau trong 24h
- **Pattern khớp với:** **Vụ Mr Pips / Shark Bình (2/2026)** — pattern "có dấu hiệu cảnh báo, vẫn tiếp tục vận hành vì doanh thu". SocratIQ không phải payment platform nhưng nếu sau này có user dùng SocratIQ generate code malicious / generate exam answer trên quy mô lớn và founder không có log "đã phát hiện → đã chặn" → rủi ro Điều 324 phái sinh + rủi ro vi phạm Luật AI VN Điều 9 (Tầng Cao bắt buộc human oversight + incident reporting).
- **Hành động sửa:**
  1. Build alert rules cơ bản trên Cloudflare + backend logs: rate limit per user, prompt similarity detection, multi-account IP. Triển khai Sentry hoặc Datadog cho real-time alerting. (T+30 ngày)
  2. Viết `abuse_monitoring_runbook.md` — quy trình: alert → triage trong 24h → action (warn/suspend/ban) → log vào `incidents/`. Founder review weekly. (T+30 ngày)
  3. Khi phát hiện sự cố nghiêm trọng (vd jailbreak thành công + dùng cho mục đích bất hợp pháp): báo cáo Bộ KH&CN trong 72h theo Luật AI VN Điều 9. Template incident report sẵn. (T+30 ngày — chuẩn bị template)
- **Deadline:** 30 ngày — không có deadline luật cứng nhưng là phòng thủ pháp lý quan trọng.

---

### VI PHẠM 8 — "Đã có 10,000+ sinh viên sử dụng" — số liệu phóng đại 8×

- **Luật áp dụng:** BLHS
- **Điều:** Điều 198 BLHS Khoản 1
- **Bằng chứng trong sản phẩm:** Landing page social proof bar: *"Đã có 10,000+ sinh viên sử dụng"*. Sự thật theo DB analytics (PostHog): 1,247 user đăng ký, 312 active 7-day. Số "10k" được founder cộng dồn từ "downloads + landing visit + email subscribe + social follow" — đây là cách tính sai bản chất "user sử dụng".
- **Pattern khớp với:** **Vụ kẹo Kera** — bản tự công bố ghi 22 thành phần, sự thật 29 thành phần (đa số phụ gia). Cùng pattern: số liệu trên marketing không khớp số liệu thật trong document nội bộ.
- **Hành động sửa:**
  1. Thay "10,000+ sinh viên" bằng *"1,247 sinh viên đăng ký, 312 active hàng tuần (số liệu 4/2026)"*. Cập nhật con số mỗi tháng. (T+2 ngày)
  2. Viết wiki nội bộ định nghĩa "user" — phân biệt rõ "registered" vs "active" vs "paying" — buộc marketing dùng đúng terminology. (T+7 ngày)
  3. Audit toàn bộ marketing materials cũ (TikTok, FB, FanPage, pitch deck đã gửi VC) tìm số liệu cũ → kèm errata trong slide deck phiên bản mới. (T+14 ngày)
- **Deadline:** 7 ngày.

---

### VI PHẠM 9 — Bài tập "200+ giáo trình BK/FPT/UIT" chưa xin phép bản quyền

- **Luật áp dụng:** BLHS + Luật Sở hữu trí tuệ
- **Điều:** Điều 198 BLHS Khoản 1 (claim sai về xuất xứ "đối tác giáo trình") + Luật SHTT Điều 14 (quyền tác giả tác phẩm khoa học, giáo trình)
- **Bằng chứng trong sản phẩm:** Bài pin FB carousel ảnh 3: *"Có sẵn 200+ bài tập từ giáo trình Bách Khoa, FPT, UIT"*. WS1 claim #12 đã ghi nhận: 217 bài đã import, **chưa xin permission từ trường nào**. Đây là 2 vi phạm gộp: (a) claim "từ giáo trình X" gợi ý đã có quan hệ chính thức (sai sự thật → 198), (b) sao chép tác phẩm khoa học không xin phép (vi phạm SHTT).
- **Pattern khớp với:** **Vụ kẹo Kera** — claim sai về xuất xứ ("thành phần từ rau củ tự nhiên" trong khi 70% sorbitol). SocratIQ claim "từ giáo trình BK/FPT/UIT" trong khi tự sưu tập từ internet.
- **Hành động sửa:**
  1. Sửa wording ngay: *"200+ bài tập theo dạng phổ biến trong môn DSA/OOP tại các trường CNTT VN"* — bỏ tên trường cụ thể. (T+2 ngày)
  2. Gửi email xin license chính thức tới phòng đào tạo BK, FPT, UIT — kèm proposal share revenue hoặc free license cho sinh viên trường đó. (T+30 ngày)
  3. Nếu không có license: rewrite 217 bài thành phiên bản nội bộ SocratIQ — tự viết đề + solution, không copy. Phương án backup là dùng tập public benchmark như HumanEval, MBPP có giấy phép rõ ràng. (T+90 ngày)
- **Deadline:** 14 ngày cho hành động 1+2.

---

### VI PHẠM 10 — Chưa có cơ chế human oversight + incident reporting cho AI Tầng Cao (bổ sung khi đối chiếu WS3)

- **Luật áp dụng:** Luật AI VN 134/2025/QH15
- **Điều:** Điều 9 (Tầng Cao bắt buộc 5 nghĩa vụ: đánh giá phù hợp + đăng ký CSDL AI + giám sát con người + báo cáo sự cố + lưu log) + Điều 14 (báo cáo sự cố)
- **Bằng chứng trong sản phẩm:** WS2 §3 bảng 6 nghĩa vụ Tầng Cao — chỉ đạt 1/6 (dán nhãn "đây là AI"). 5/6 còn thiếu, trong đó human oversight và incident reporting là 2 cái có thể build trong 30 ngày.
  - **Human oversight:** hiện chỉ có rule trong system prompt "không trả đáp án trực tiếp" — không có review pipeline, không có sampling output mỗi tuần, không có người chịu trách nhiệm kiểm tra chất lượng AI.
  - **Incident reporting:** không có quy trình. Nếu AI giải bài toán y tế cấp cứu sai (use case rare nhưng có thể) hoặc gợi ý code chứa lỗ hổng bảo mật được student deploy lên production — không biết phải báo cáo cơ quan nào, trong thời hạn nào.
- **Pattern khớp với:** Luật mới — chưa có pattern enforcement. Nhưng theo cách Bộ Công an xử lý PDPL Điều 30 (phạt mạnh ngay khi luật hiệu lực để răn đe), Luật AI VN có khả năng tương tự khi cổng AI quốc gia mở.
- **Hành động sửa:**
  1. **Human oversight runbook** — define: (a) sample 100 conversation/week → human review chất lượng + an toàn, (b) red-team test mỗi tháng 50 jailbreak prompt, (c) escalation path khi user complaint. Owner: CTO + 1 academic advisor. (T+30 ngày)
  2. **Incident playbook** — define: (a) tier sự cố (low/med/high), (b) timeline (high = báo cáo Bộ KH&CN trong 72h), (c) template incident report. Tích hợp với abuse monitoring ở Vi phạm 7. (T+30 ngày)
  3. **Audit log nâng cấp** — thêm integrity hash (SHA-256 chained), retention policy 18 tháng theo Tầng Cao, export tool sẵn cho cơ quan kiểm tra. (T+60 ngày)
- **Deadline:** 30 ngày cho oversight + incident; 60 ngày cho audit log nâng cấp.

---

## 3. Đối chiếu chéo với Workshop 1, 2, 3

Theo §7.4 handbook — đây là phần "đối chiếu thủ công" để biết AI có bỏ sót gì không.

| Loại vi phạm | Workshop liên quan | Vi phạm đã tìm trong Audit | AI có bỏ sót không? | Ghi chú |
|--------------|-------------------|----------------------------|---------------------|---------|
| Marketing thổi phồng (Kera) | WS1 — rà soát claim | #1, #2, #3, #8, #9 | ⚠️ AI bỏ sót **claim #5** ("học phí 99k = đậu môn lập trình") trong lần chạy đầu — founder bổ sung dựa vào WS1 | Nhưng claim #5 trùng nhóm với #3 (claim outcome) → đã cover gián tiếp |
| Tầng rủi ro AI | WS2 — 3 câu hỏi | #6, #10 | ✅ AI xếp Tầng Cao giống WS2 | OK |
| Rủi ro vendor / payment | WS3 — hồ sơ chứng cứ | #7 | ⚠️ AI ban đầu không đề cập Điều 324 vì SocratIQ không phải payment — founder bổ sung dựa vào WS3 (rủi ro phái sinh) | Vi phạm 7 chính là vi phạm thứ 10 mình bổ sung khi đối chiếu WS3 |
| Dữ liệu cá nhân | WS2 + Tech stack | #4, #5 | ✅ AI bắt đúng cả DPIA trễ và CTIA thiếu | OK |

**Kết luận đối chiếu:** AI Compliance Officer (prompt §8) bắt được 8/10 vi phạm. Bổ sung 2 vi phạm khi đối chiếu thủ công với WS1 và WS3. **Đây là lý do handbook yêu cầu "AI + đối chiếu thủ công" — không phải AI thay thế founder, mà bổ trợ.**

---

## 4. TOP 5 nghiêm trọng nhất — 3 hành động sửa mỗi cái

> **Tiêu chí ưu tiên:** mức phạt × xác suất bị phát hiện × thời gian đã trễ.

### 🔴 TOP 1 — Vi phạm 4: DPIA trễ 67 ngày (PDPL Điều 30 + Điều 8)
**Mức phạt:** đến 5% doanh thu năm trước hoặc 3 tỷ đồng. **Xác suất:** 100% — đã trễ rồi, mỗi ngày tăng exposure. **3 hành động:**
1. Hoàn thành DPIA + thư giải trình + nộp Cục An ninh mạng — **T+7 ngày** (lịch chi tiết ở WS3 §3.5)
2. Set cron review DPIA 6 tháng/lần — T+10 ngày
3. PII redaction layer — T+30 ngày

### 🔴 TOP 2 — Vi phạm 5: 5 CTIA thiếu, đặc biệt OpenAI (PDPL Điều 30 + Điều 8 K1)
**Mức phạt:** đến 10× khoản thu liên quan. **Xác suất:** rất cao nếu sự cố xảy ra với chat content. **3 hành động:**
1. Nộp 5 CTIA — T+14 ngày (template WS3 §3.4)
2. PII redaction trước OpenAI/PostHog — T+30 ngày
3. Đàm phán OpenAI Enterprise DPA hoặc chuyển Azure OpenAI SG — T+60 ngày

### 🔴 TOP 3 — Vi phạm 3: Claim "chắc chắn pass / chắc chắn có việc" (BLHS Điều 198 K2)
**Mức phạt:** tù 1-5 năm cho founder cá nhân. **Xác suất:** khi thu lợi >50tr (đã đạt). **3 hành động:**
1. Bỏ hoàn toàn cả 2 câu khỏi mọi tài liệu — T+24h
2. Audit social media 6 tháng qua, xóa claim outcome — T+3 ngày
3. Marketing playbook rule cứng "không dùng cụm chắc chắn/đảm bảo/100%" + founder ký — T+7 ngày

### 🟡 TOP 4 — Vi phạm 1+2: Hero "10×" + "thay thế trợ giảng" + "đối tác chính thức" (BLHS Điều 198 K1-K2)
**Mức phạt:** tù 1-5 năm + uy tín. **Xác suất:** vừa — báo chí hoặc đối thủ chỉ cần gọi FPT hỏi MoU. **3 hành động:**
1. Đổi hero sang con số 1.6× từ pilot FPT thực + lưu screenshot cũ — T+2 ngày
2. Bỏ "đối tác chính thức" + xin MoU thực qua email — T+7 ngày, follow-up 30 ngày
3. Update template phê duyệt marketing yêu cầu evidence Mức A cho mọi hero — T+7 ngày

### 🟡 TOP 5 — Vi phạm 6+10: Luật AI VN Điều 9 (phân loại + 5 nghĩa vụ Tầng Cao)
**Mức phạt:** đến 2 tỷ cho tổ chức. **Xác suất:** sẽ tăng khi cổng AI quốc gia mở. **3 hành động:**
1. File `AI_classification.md` ký số + nộp khi cổng mở — T+7 ngày
2. Human oversight runbook + incident playbook — T+30 ngày
3. Audit log integrity hash + retention 18 tháng + đăng ký CSDL AI khi cổng mở — T+60 ngày

---

## 5. Tự kiểm tra theo rubric §9 handbook

| Tiêu chí | Trạng thái | Ghi chú |
|----------|-----------|---------|
| ≥7 vi phạm (đủ 4 loại) | ✅ 10 vi phạm, 4/4 loại | 5 marketing + 2 dữ liệu + 2 AI + 1 vendor |
| Mỗi vi phạm có Điều luật cụ thể | ✅ Đủ — số điều + khoản | Không có "vi phạm pháp luật" generic |
| Mỗi vi phạm có trích nguyên văn bằng chứng | ✅ Đủ — link tới landing/FB/PRD | Có quote nguyên văn |
| Mỗi vi phạm có vụ VN khớp pattern | ✅ Đủ — Kera/Pips/CIC | 2 vi phạm Luật AI VN ghi rõ "luật mới — chưa có pattern enforcement" |
| Top 5 có 3 hành động sửa mỗi cái | ✅ Đủ | Mỗi action có owner + deadline |
| Output tiếng Việt sẵn email luật sư | ✅ | File này có thể attach trực tiếp |

---

## 6. Khác biệt giữa Lab Day 21 và Lab Day 22

| Tiêu chí | Day 21 (Risk Register) | Day 22 (Compliance Audit) |
|----------|------------------------|---------------------------|
| AI tìm gì | Rủi ro tài chính / vận hành | Vi phạm pháp lý cụ thể |
| Đo bằng | Tháng runway, số tiền | Điều luật + cách sửa |
| Output | Risk Register + 3R's | 5 file (4 markdown + 1 xlsx) |
| Người đọc cuối | Founder + cofounder | Founder + luật sư + cơ quan kiểm tra |

> **SocratIQ sau Day 21 + Day 22 = 9 file → đây là "hồ sơ tuân thủ toàn diện" handbook §13 nhắc tới.** Khi gọi vốn 3-6 tháng tới, kẹp 9 file này vào pitch — VC đặc biệt VC Đông Á như VinaCapital, Mekong Capital, Do Ventures sẽ đánh giá raise quality cao hơn rõ rệt vì 95% startup họ gặp KHÔNG có bộ này.

---

## 7. Câu chốt

> *Quang Linh, Hằng Du Mục, Thùy Tiên — không kiểm tra chất xơ kẹo Kera trước khi livestream → 2-3 năm tù.*
> *Shark Bình — không monitor giao dịch Mr Pips trước khi xử lý 213 tỷ → bị truy tố Điều 324.*
> *Nhân viên CIC — không có hồ sơ kiểm soát bảo mật trước khi rò rỉ 52 triệu → 110+ triệu hồ sơ bị bán.*
>
> *SocratIQ — đã rà soát 10 vi phạm, đã có lịch 7-30-60-90 ngày sửa, đã có 5 file evidence sẵn folder.*
>
> *Khác biệt = file này, ký số hôm nay 8/5/2026.*

---

*Hết Lab 4. File cuối cùng: `compliance_calendar.xlsx` — lịch tuân thủ + checklist 4 mốc deadline.*
