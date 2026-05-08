# Document Trail — SocratIQ

**Sản phẩm:** SocratIQ — AI Socratic tutor cho sinh viên CNTT Việt Nam
**Date:** 08/05/2026
**Người rà soát:** Founder
**Tình huống áp vào mình:** Đóng vai Shark Bình tháng 5/2020 — chưa bị truy tố, có cơ hội build hồ sơ. Nếu cơ quan điều tra ngày mai gõ cửa hỏi *"anh đã thẩm định chưa?"*, mình có file gì để trả lời?

---

## 1. Đối chiếu 5 loại hồ sơ chứng cứ

| # | Loại hồ sơ | Mục đích chống điều luật nào | Status SocratIQ | Link / Path | Deadline build |
|---|-----------|------------------------------|-----------------|-------------|----------------|
| 1 | **Nhật ký kiểm thử claim AI** | Điều 198 BLHS (pattern Kera) — chống "marketing thổi phồng không evidence" | ⚠️ **Một phần** | `marketing_claims_audit.md` (WS1) — đã rà soát 1 lần ngày 8/5/2026, **chưa có nhật ký recurring + mỗi feature** | Build template trong **7 ngày** + chu kỳ "mỗi feature + hằng quý" |
| 2 | **Hồ sơ rà soát điều khoản vendor** | Vendor risk — chống bị kẹt khi vendor đổi T&C (OpenAI thay đổi data policy gây bất lợi) | ✗ **Chưa có** | (không có) — WS2 đã liệt kê 5 vendor (OpenAI, AWS SG, PostHog, SendGrid, Cloudflare) nhưng chưa đọc T&C từng cái | Build trong **14 ngày** — đọc T&C 5 vendor + log version |
| 3 | **Nhật ký giám sát giao dịch / abuse bất thường** | Điều 324 BLHS (pattern Pips/Shark Bình) — chống "biết dấu hiệu, vẫn xử lý" | ✗ **Chưa có** | (không có) — chưa monitor abuse pattern trên API `/chat`. SocratIQ không phải payment platform nhưng có abuse risk: jailbreak, scrape API bán lại, sinh viên chia sẻ tài khoản, dùng để generate code gian lận thi cử | Build trong **30 ngày** — alert rules + weekly review |
| 4 | **DPIA / CTIA đã nộp** | PDPL Điều 30 — tuân thủ chuyển dữ liệu xuyên biên giới | ✗ **CHƯA CÓ — đã trễ deadline luật** | (không có) — WS2 phát hiện DPIA trễ ~2 tháng (deadline 2/3/2026, hôm nay 8/5/2026) | **KHẨN — 7 ngày** |
| 5 | **Phê duyệt nội dung marketing** (founder ký) | Điều 198 BLHS — chứng minh founder đã review trước khi launch | ⚠️ **Một phần** | `marketing_claims_audit.md` đã có ký số founder, nhưng chưa có template recurring cho launch tương lai | Build template trong **7 ngày** + chu kỳ "trước mỗi launch / livestream / press release" |

### Đánh giá nhanh trạng thái

```
✓ Đã có đầy đủ: 0/5
⚠️ Một phần:    2/5  (#1, #5 — có 1 lần audit, thiếu hệ thống recurring)
✗ Chưa có:      3/5  (#2, #3, #4)
```

> **Đối chiếu pattern:** Kera đi tù vì thiếu #1 và #5. Shark Bình bị truy tố vì thiếu #3. Vụ CIC nổ vì thiếu #2 và #4. SocratIQ hiện tại **đang thiếu cả 5** ở mức độ khác nhau — tức là rủi ro với cả 3 pattern Việt Nam.

---

## 2. TOP 1 ưu tiên

### Lựa chọn

**Loại #4 — DPIA / CTIA**

### Lý do (1 câu theo yêu cầu workshop)

> **Đây là loại hồ sơ duy nhất đã có deadline cụ thể của luật và đã trễ — DPIA phải nộp trong 60 ngày từ 1/1/2026 (PDPL hiệu lực), tức deadline 2/3/2026, hôm nay 8/5/2026 đã trễ ~67 ngày; mỗi ngày trễ thêm là 1 ngày founder "biết rõ là không biết" theo cáo trạng kiểu Kera, và mức phạt PDPL Điều 8 đến 10× doanh thu liên quan đủ giết startup ngay lập tức trước khi BLHS Điều 198 kịp hỏi tới.**

### Tại sao không phải #1, #2, #3, #5?

| Loại | Lý do không chọn TOP 1 |
|------|------------------------|
| #1 (claim AI) | Đã có 1 phần qua WS1; rủi ro lớn nhưng chưa có deadline luật cụ thể (Điều 198 chỉ kích hoạt khi đã có evidence thổi phồng + thu lợi >50tr) |
| #2 (vendor T&C) | Quan trọng nhưng không có deadline cứng; có thể làm tuần 2 |
| #3 (abuse log) | SocratIQ chưa phải platform tài chính như Pips; rủi ro 324 thấp hơn — nhưng vẫn cần build trong 30 ngày |
| #5 (phê duyệt marketing) | WS1 đã đặt nền móng; chỉ cần thêm template recurring — không khẩn bằng #4 |

---

## 3. Hành động 1 tuần cho TOP 1

### 3.1 Người chịu trách nhiệm

| Vai trò | Người | Trách nhiệm cụ thể |
|---------|-------|---------------------|
| **Owner** | Founder | Ký nộp DPIA + CTIA, viết thư giải trình trễ |
| **Driver kỹ thuật** | CTO | Vẽ data flow diagram chính xác (loại dữ liệu nào → vendor nào → mục đích) |
| **Reviewer pháp lý** | DPO-as-a-Service vendor (chọn trong 48h: shortlist DPO Vietnam, VNCS Global, hoặc DataProtection.vn) | Review draft trước khi nộp + đại diện làm việc với cơ quan nếu được hỏi |
| **Coordinator** | Marketing/Ops lead | Track timeline, gom đủ tài liệu, liên hệ vendor xin DPA |

### 3.2 Tần suất cập nhật

| Loại sự kiện | Hành động bắt buộc |
|-------------|---------------------|
| **Initial submission** | 1 lần — nộp DPIA + 5 CTIA trong 7 ngày tới |
| **Vendor mới** | Trước khi tích hợp — viết CTIA bổ sung, founder ký, lưu vào folder |
| **Đổi loại dữ liệu xử lý** | Trong 30 ngày — cập nhật DPIA |
| **Đổi region của vendor cũ** (vd AWS SG → AWS US) | Trong 7 ngày — cập nhật CTIA |
| **Định kỳ review** | Mỗi 6 tháng — re-validate DPIA & CTIA còn đúng thực tế không |
| **Có sự cố dữ liệu** | Trong 72h — báo cáo Cục An ninh mạng (PDPL yêu cầu) |

### 3.3 Template DPIA — mẫu 5 dòng (rút gọn để workshop)

```markdown
# DPIA — SocratIQ — [DD/MM/YYYY] — v[N]

## 1. Loại dữ liệu cá nhân xử lý (5 loại)
[#1 định danh / #2 học vấn / #3 hành vi / #4 chat content / #5 vị trí]
→ chi tiết bảng tại WS2 (territorial_scope.md §2)

## 2. Mục đích xử lý + cơ sở pháp lý
- Cung cấp dịch vụ học tập theo hợp đồng người dùng (Điều 11 PDPL)
- Phân tích cải thiện sản phẩm dựa trên đồng thuận (Điều 11 PDPL)

## 3. Luồng dữ liệu + vendor xuyên biên giới
[Sơ đồ: User VN → SocratIQ backend (AWS SG) → OpenAI (US) cho chat / PostHog (EU) cho analytics / SendGrid (US) cho email]

## 4. Đánh giá rủi ro + biện pháp giảm thiểu
- Rủi ro cao: chat content có thể chứa MSSV/tên giảng viên → biện pháp: PII redaction trước khi gửi OpenAI (deadline build: 30 ngày)
- Rủi ro trung: log retention 30 ngày tự động xóa → đã có cron job
- Rủi ro thấp: email transactional → đã có DPA với SendGrid

## 5. Quyền của chủ thể dữ liệu + cơ chế thực hiện
- Quyền truy cập / xóa / chỉnh sửa: form `/privacy/request` trong app
- Cơ chế thu hồi đồng thuận: 1 click trong settings
- DPO contact: [email DPO-as-a-Service vendor]

---
**Founder ký:** [tên + chữ ký số]
**Ngày:** [DD/MM/YYYY]
**Phiên bản:** v1
**Lý do trễ deadline 60 ngày (kèm thư giải trình):** [link đến thư giải trình]
```

### 3.4 Template CTIA — mẫu 5 dòng (cho từng vendor, làm 5 cái)

```markdown
# CTIA — SocratIQ ↔ [Tên vendor] — v[N]

## 1. Vendor + quốc gia tiếp nhận
[OpenAI Inc. — Hoa Kỳ — không có adequacy decision với VN]

## 2. Loại dữ liệu chuyển + tần suất
[Loại #4 chat content / realtime mỗi request user / ~10k req/ngày]

## 3. Cơ sở pháp lý chuyển + DPA đã ký
[Standard Contractual Clause kiểu EU + DPA OpenAI Enterprise — đã ký ngày DD/MM/YYYY — link]

## 4. Biện pháp bảo mật bổ sung
[TLS 1.3, API key rotation 90 ngày, không log full prompt phía SocratIQ, PII redaction trước gửi (build trong 30 ngày)]

## 5. Đánh giá tác động + ngày review tiếp theo
[Rủi ro: trung. Đã có technical mitigation. Review tiếp: 8/11/2026]

---
**Founder ký:** [tên + chữ ký số]
**Ngày:** [DD/MM/YYYY]
```

### 3.5 Lịch 7 ngày cụ thể

| Ngày | Hành động | Owner | Output |
|------|-----------|-------|--------|
| **T+1** (9/5) | Shortlist + chọn DPO-as-a-Service vendor (gọi 3 hãng, ký NDA) | Founder | Vendor đã chọn |
| **T+2** (10/5) | CTO vẽ data flow diagram chính xác | CTO | `dataflow_v1.png` |
| **T+3** (11/5) | Viết draft DPIA v1 (dùng template trên) | Founder + DPO | `DPIA_v1.md` |
| **T+4** (12/5) | Viết 5 CTIA cho 5 vendor, song song xin DPA mới nếu chưa ký | Founder + Ops | 5 file CTIA + DPA list |
| **T+5** (13/5) | DPO review toàn bộ + chỉnh sửa | DPO | Draft đã review |
| **T+6** (14/5) | Viết thư giải trình trễ deadline (mạch *"founder mới biết → đã chủ động khắc phục"*) | Founder | `letter_DPIA_late.pdf` |
| **T+7** (15/5) | Founder ký số + nộp Cục An ninh mạng + lưu folder `evidence/` | Founder | Receipt nộp |

---

## 4. Kết nối ngược lại 4 hồ sơ còn lại (lộ trình 30 ngày)

Sau khi xong TOP 1, đây là thứ tự build 4 cái còn lại:

| Tuần | Build hồ sơ | Lý do thứ tự |
|------|-------------|--------------|
| Tuần 1 | #4 DPIA/CTIA | Đã trễ deadline luật |
| Tuần 2 | #2 Vendor T&C review | Liên đới với #4 (DPA cho từng vendor đã thu thập) |
| Tuần 3 | #1 Nhật ký kiểm thử claim AI (template recurring) | Build trên nền WS1 |
| Tuần 3 | #5 Phê duyệt marketing template | Build trên nền WS1 |
| Tuần 4 | #3 Abuse monitoring + weekly review | Cần sau cùng vì không có deadline cứng và rủi ro 324 thấp với SocratIQ |

> **Sau 30 ngày sẽ có:** 5 hồ sơ chứng cứ + lịch tái đánh giá. Khi cơ quan điều tra hỏi *"anh đã thẩm định chưa?"* — câu trả lời là folder `evidence/` với 5 file có ngày tháng + chữ ký số + version log. Đây chính là **hồ sơ bảo hiểm pháp lý dạng tài liệu thật** mà handbook đề cập.

---

## 5. Câu chốt cho founder

Khác biệt giữa Shark Bình tháng 5/2020 (chưa truy tố) và Shark Bình tháng 2/2026 (bị truy tố theo Điều 324) = **5 file này, ký từ tháng 5/2020 với chữ ký số có timestamp**.

Khác biệt giữa SocratIQ tháng 5/2026 và một SocratIQ bị phạt PDPL 10× doanh thu vào 11/2026 = **DPIA + 5 CTIA nộp xong trong 7 ngày tới, kèm thư giải trình trễ chứ không giấu đi**.

> *Phanh giữ bạn không đâm vào gốc cây. Giấy phép giữ bạn không vào đồn.*
> *5 hồ sơ này là giấy phép.*

---

*Hết Workshop 3. 3/3 workshop hoàn thành. Tiếp theo (nếu cần): Lab 4 — AI Compliance Audit (`compliance_audit_v2.md`).*
