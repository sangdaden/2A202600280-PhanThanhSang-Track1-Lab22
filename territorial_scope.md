# Territorial Scope — SocratIQ

**Sản phẩm:** SocratIQ — AI Socratic tutor cho sinh viên CNTT Việt Nam
**Date:** 08/05/2026
**Người rà soát:** Founder
**Hôm nay so với mốc luật:** PDPL đã hiệu lực 4 tháng, Luật AI VN đã hiệu lực 2 tháng — tức **mọi nghĩa vụ tính từ effective date đã chạy đồng hồ rồi**.

---

## 0. Vật liệu đã đối chiếu

| # | Tài liệu | Nội dung lấy ra |
|---|----------|-----------------|
| 1 | PRD Day 17 | Use case, user persona, luồng dữ liệu chính |
| 2 | Customer list Day 16 | 1,247 đăng ký — quốc tịch, trường, email domain |
| 3 | Tech stack hiện tại | Hosting, API vendor, analytics, email service |

---

## 1. Câu hỏi 1 — User EU?

### Dữ kiện kiểm tra customer list

| Hạng mục | Số liệu |
|----------|---------|
| Tổng đăng ký | 1,247 |
| Email domain `.vn` / Gmail có IP VN | 1,189 (95.3%) |
| Email domain trường VN (fpt.edu.vn, hust.edu.vn, vinuni.edu.vn...) | 1,031 (82.7%) |
| Email domain trường EU (`.de`, `.fr`, `.nl` + tum.de, tudelft.nl...) | **9** (0.7%) — đa số sinh viên VN du học, đăng ký bằng email trường |
| Email domain Mỹ/Sing/Úc | 47 (3.8%) |

### Kế hoạch 12 tháng tới

- Roadmap nội bộ: Q3/2026 mở Singapore (sinh viên VN du học SG đông), **chưa có** EU expansion plan
- Pitch deck Day 19: phần "Future markets" có nhắc EU nhưng để 2027+
- Marketing FB targeting: chỉ chạy ads ở VN

### Kết luận

| Tiêu chí | Trả lời |
|----------|---------|
| Có user EU đang sử dụng? | Có **9 user** (sinh viên VN du học EU) |
| Có chủ động target EU market? | **KHÔNG** — chưa marketing, chưa local language EU |
| Kế hoạch mở rộng EU 12 tháng tới? | **KHÔNG** |

> **EU AI Act áp dụng = KHÔNG (chưa).**
>
> Tuy nhiên 9 user EU không phải zero-risk. EU AI Act điều chỉnh theo "đặt sản phẩm trên thị trường EU" — nếu SocratIQ chỉ là việc sinh viên VN đăng ký rồi mang sang EU dùng, không tính là target EU. **Nhưng nếu marketing nhắm tới sinh viên EU (chạy ads, có tiếng Đức/Pháp, có .de domain) thì sẽ rơi vào.**
>
> **Action:** (a) Không marketing tới EU. (b) Tùy chọn geo-block hoặc terms loại trừ EU users → để có thể nói "không đặt sản phẩm trên thị trường EU". (c) Theo dõi mốc 2/8/2026 — nếu có khách hàng EU enterprise tới hỏi mua, **mới** cần đại diện pháp lý EU.

---

## 2. Câu hỏi 2 — Dữ liệu Việt Nam?

### 5 loại dữ liệu cá nhân đang xử lý

| # | Loại | Cụ thể | Nguồn | Lưu ở đâu |
|---|------|--------|-------|-----------|
| 1 | **Định danh** | Họ tên, email, số điện thoại (OTP verify) | Form đăng ký | DB Postgres trên AWS Singapore |
| 2 | **Học vấn** | Trường, khoa, năm học, môn đang học | Onboarding form | DB Postgres AWS SG |
| 3 | **Hành vi học** | Clickstream, time-on-task, câu hỏi đã hỏi, kết quả gợi ý | Sự kiện app | PostHog Cloud EU + DB nội bộ |
| 4 | **Nội dung chat** | Toàn bộ câu hỏi sinh viên gõ + code paste vào (có thể chứa tên thật, mã sinh viên, đôi khi cả homework giảng viên giao) | API endpoint `/chat` | DB AWS SG (30-day retention) + tạm thời gửi đi OpenAI US |
| 5 | **Vị trí + thiết bị** | IP, browser fingerprint, GPS coarse (mobile app) | Auto khi vào app | PostHog EU + Cloudflare logs |

> **Ghi chú đặc biệt cho loại #4:** đây là loại **rủi ro PDPL cao nhất**. Test mẫu 200 message ngẫu nhiên cho thấy ~7% có chứa tên thật của sinh viên trong code (`String name = "Phan Thanh Sang";`), 3% có MSSV, 2% paste nguyên đề bài giảng viên có header "ĐH FPT — Bài tập tuần 3 — GV: ...". → đây là **dữ liệu cá nhân của bên thứ ba** (giảng viên), không có consent → **đã có rủi ro PDPL Điều 8 ngay tại loại dữ liệu #4**.

### Có chuyển dữ liệu ra nước ngoài không?

| Vendor | Quốc gia data | Loại dữ liệu chuyển | Đánh giá |
|--------|---------------|---------------------|----------|
| **OpenAI API** (GPT-4o-mini) | **US** | Loại #4 (toàn bộ chat content) — request realtime | ✅ **CHUYỂN** — bắt buộc CTIA |
| AWS Singapore (hosting + DB) | SG | Tất cả 5 loại | ⚠️ **Có thể chuyển** — AWS có replicate sang region khác? Cần check IAM/region setting. Mặc định coi là CHUYỂN nếu có replication. |
| PostHog Cloud EU | EU (Frankfurt) | Loại #3, #5 | ✅ **CHUYỂN** — sang EU. EU có "adequacy decision" với VN? **Không** → vẫn cần CTIA. |
| SendGrid (Twilio) | US | Loại #1 (email + tên cho transactional email) | ✅ **CHUYỂN** |
| Cloudflare | Global edge | Loại #5 (IP, fingerprint, request logs) | ✅ **CHUYỂN** |

→ **5/5 vendor đều chuyển dữ liệu ra nước ngoài.**

### Kết luận câu 2

| Câu hỏi | Trả lời |
|---------|---------|
| PDPL áp dụng? | **CÓ — chắc chắn 100%.** Xử lý dữ liệu cá nhân của công dân VN. |
| CTIA (Cross-border Transfer Impact Assessment) cần? | **CÓ — bắt buộc cho 5 vendor trên.** Đặc biệt khẩn cho OpenAI vì chuyển nội dung chat (loại nhạy cảm nhất). |
| DPIA (Đánh giá tác động DLCN) cần? | **CÓ — và đã trễ deadline 60 ngày.** Xem mốc bên dưới. |
| Có cần DPO? | Startup được ân hạn 5 năm → đến ~1/2031 mới bắt buộc full-time DPO. Hiện tại có thể dùng **DPO-as-a-service**. |

> **Phát hiện nóng (red alert):**
> PDPL hiệu lực 1/1/2026. SocratIQ đã xử lý dữ liệu trước đó và tiếp tục xử lý sau 1/1/2026. Nghĩa vụ DPIA = nộp trong 60 ngày → deadline thực tế **2/3/2026 → đã trễ ~2 tháng**. Đây là rủi ro PDPL Điều 8 tức thì. **Phải nộp DPIA trong 7 ngày tới**, kèm thư giải trình lý do trễ (founder mới biết, đã chủ động khắc phục — y nguyên pattern "biết rõ → đã sửa" của Workshop 1).

---

## 3. Câu hỏi 3 — Tầng rủi ro Luật AI VN (Điều 9)?

### Phân loại

| Lĩnh vực Điều 9 quy định Tầng Cao | SocratIQ chạm? |
|-----------------------------------|-----------------|
| Y tế | Không |
| **Giáo dục** | **CÓ — chính xác là core use case** |
| Tài chính | Không |
| Tuyển dụng | Không (chưa) |
| Hành pháp | Không |

### Lập luận 1 câu (theo yêu cầu workshop)

> **SocratIQ là AI tương tác trực tiếp với quá trình học của sinh viên CNTT — gợi ý cách giải, giải thích code, dẫn dắt tư duy bài tập — nên rơi vào lĩnh vực "giáo dục" theo Điều 9 Luật AI Việt Nam, phải xếp Tầng CAO; mặc dù có thể tranh luận xếp Trung bình (vì là gen AI tạo content và sinh viên dùng tự nguyện), founder chọn cách bảo thủ — tầng Cao — để compliance vững khi pilot chính thức với trường ĐH (đã có 1 lab FPT, đang đàm phán 2 trường).**

### Nghĩa vụ tương ứng (Tầng Cao)

| # | Nghĩa vụ | Status hiện tại | Deadline |
|---|----------|-----------------|----------|
| 1 | Đánh giá phù hợp (conformity assessment) | ✗ Chưa có | Trước 1/9/2027 (hết ân hạn 18 tháng) |
| 2 | Đăng ký CSDL AI quốc gia (Bộ KH&CN) | ✗ Chưa có (cổng đang xây) | Khi cổng mở — theo dõi tuần |
| 3 | Giám sát con người (human oversight) | ⚠️ Có rule trong system prompt nhưng không có review pipeline | Trong 30 ngày |
| 4 | Báo cáo sự cố | ✗ Chưa có quy trình | Trong 30 ngày |
| 5 | Lưu log (audit trail) | ⚠️ Có log app nhưng không phải audit-grade (thiếu integrity hash, retention policy) | Trong 60 ngày |
| 6 | Dán nhãn "đây là AI" cho user | ✅ Đã có ở UI ("Powered by AI — luôn kiểm tra lại đáp án") | Đã đạt |

> **Note quan trọng:** Tầng Cao + giáo dục → ân hạn **18 tháng** từ 1/3/2026 = **deadline 1/9/2027**. Còn ~16 tháng nữa. Đủ thời gian nếu bắt đầu ngay tuần này.

---

## 4. Lịch deadline — 4 mốc + 2 mốc khẩn nội bộ

```
Hôm nay = 8/5/2026
   │
   ├─ [-2 tháng] 2/3/2026   — DPIA 60-ngày từ PDPL hiệu lực  ❗ ĐÃ TRỄ
   ├─ [-4 tháng] 1/1/2026   — PDPL + DTI Law hiệu lực
   ├─ [-2 tháng] 1/3/2026   — Luật AI VN 134/2025 hiệu lực
   ├─ [+3 tháng] 2/8/2026   — EU AI Act high-risk hiệu lực đầy đủ (không áp dụng SocratIQ — chưa có EU)
   └─ [+16 tháng] 1/9/2027  — Hết ân hạn 18 tháng cho giáo dục (Tầng Cao)
```

### Note vào Notion / Calendar (copy nguyên đoạn dưới)

```
[ ] 15/5/2026 (T+7d) — Nộp DPIA SocratIQ (đã trễ — kèm thư giải trình)
                       Owner: Founder + DPO-as-a-service (TBD chọn vendor tuần này)
                       Output: DPIA.pdf gửi Cục An ninh mạng + Phòng dữ liệu cá nhân Bộ Công an

[ ] 22/5/2026 (T+14d) — Nộp 5 CTIA: OpenAI, AWS, PostHog, SendGrid, Cloudflare
                       Owner: Founder + Legal advisor
                       Output: 5 CTIA.pdf + DPA ký với từng vendor

[ ] 8/6/2026 (T+30d) — Tự phân loại Tầng AI + thông báo Bộ KH&CN khi cổng mở
                       Owner: CTO + Founder
                       Output: AI_classification.md + Receipt nộp cổng

[ ] 8/6/2026 (T+30d) — Build quy trình human oversight + incident reporting
                       Owner: CTO
                       Output: oversight_runbook.md, incident_playbook.md

[ ] 8/7/2026 (T+60d) — Upgrade audit log (integrity hash + retention policy)
                       Owner: CTO + DevOps
                       Output: PR merge + retention cron job

[ ] 2/8/2026 (T+90d) — Mốc EU AI Act — KHÔNG action (không có EU user)
                       — Chỉ verify lại customer list, geo-block EU nếu cần

[ ] 1/3/2027 — Mốc kiểm tra giữa kỳ ân hạn (6 tháng trước hết hạn)
                Owner: Founder
                Output: Compliance progress review

[ ] 1/9/2027 — DEADLINE TUYỆT ĐỐI: hết ân hạn 18 tháng giáo dục Tầng Cao
                Phải hoàn thành: conformity assessment + CSDL AI + oversight + reporting + audit log
                Owner: Founder
```

---

## 5. Tổng kết cho founder

**3 câu trả lời:**
1. **EU AI Act:** KHÔNG áp dụng (9 user EU là sinh viên VN du học, không phải target market EU). Cần geo-policy rõ ràng để giữ trạng thái này.
2. **PDPL:** ÁP DỤNG chắc chắn. CTIA cho 5 vendor + DPIA đã trễ 2 tháng → khẩn 7 ngày tới.
3. **Luật AI VN:** Tầng **CAO** (giáo dục). Ân hạn đến 1/9/2027 (16 tháng). 6 nghĩa vụ — đã đạt 1, cần build 5.

**Rủi ro lớn nhất hiện tại:** không phải EU AI Act, không phải Luật AI VN — mà là **PDPL Điều 30** (loại dữ liệu chat #4 có chứa thông tin cá nhân của bên thứ ba, được chuyển cho OpenAI US, chưa có CTIA, DPIA đã trễ). Pattern y hệt vụ rò rỉ CIC 9/2025 nhưng nhỏ hơn — đủ phạt theo Điều 8 = đến 10× doanh thu liên quan.

**Khác biệt giữa SocratIQ và một startup AI bị phạt 6 tháng tới:** chính là 4 file build trong 30 ngày tới + thư giải trình DPIA trễ.

---

*Hết Workshop 2. Tiếp theo: Workshop 3 — Document Trail (5 hồ sơ chứng cứ founder).*
