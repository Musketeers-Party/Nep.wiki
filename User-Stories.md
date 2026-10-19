# User Stories

> **Cập nhật:** 18/10/2026  
> Nhu cầu (N1–N6) và yêu cầu (R1–R7) được kế thừa từ [Đánh giá Bằng chứng & Quyết định](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Evaluation-and-Product-Decision). Phạm vi MVP và mã tính năng (F1–F8) tham chiếu từ [Phạm vi & Ưu tiên MVP](https://github.com/Musketeers-Party/Nep/wiki/MVP-Scope-and-Prioritization).

## 1. Nhu cầu và Yêu cầu bổ sung

Các hạng mục dưới đây được bổ sung vào bảng truy vết nhằm đảm bảo tính đồng bộ hoàn toàn với trang Đánh giá Bằng chứng.

| Mã | Nội dung Nhu cầu / Yêu cầu | Cơ sở Bằng chứng / Giả thuyết | Phân loại |
| :--- | :--- | :--- | :--- |
| **N7** | Biết có gì đáng khám phá quanh vị trí hiện tại. | 86% tìm chỗ mới trong tháng; chủ yếu qua MXH và Google Maps. | Tự khai quá khứ |
| **N8** | Để lại dấu ấn hoặc chia sẻ trải nghiệm tại một địa điểm. | 87% sẵn lòng để lại lời nhắn (33% chắc chắn, 54% tùy nội dung). | Ý định tương lai |
| **N9** | Hiểu được lý do vì sao chưa thể mở khóa Gem. | Suy ra từ hạn chế kỹ thuật nền tảng (sai số định vị). | **Giả thuyết thiết kế** |
| **R8** | Hiển thị Gems trên bản đồ theo vị trí hiện tại. | Phục vụ Nhu cầu N7. | Yêu cầu hệ thống |
| **R9** | Mở khóa trong bán kính 15–20m; hiển thị trạng thái định vị & cho phép thử lại. | Cốt lõi giải pháp; Phục vụ Nhu cầu N9. | Yêu cầu hệ thống |
| **R10** | Cho phép để lại lời nhắn dạng văn bản (text) tại vị trí hiện tại. | Phục vụ Nhu cầu N8. | Yêu cầu hệ thống |

---

## 2. Danh sách User Story

**Cấu trúc định dạng:** *Là một [Người dùng], tôi muốn [Hành động/Mục tiêu], để [Giá trị nhận được].*

| ID | User Story | Mã tham chiếu (N / R) | Tính năng | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| **US01** | **Là một** người trẻ đang ở trong thành phố, **tôi muốn** xem các Gems quanh vị trí hiện tại trên bản đồ, **để** biết gần mình có gì đáng đi. | N7 / R8 | F1 | **MVP** |
| **US02** | **Là một** người đang cân nhắc có nên đi hay không, **tôi muốn** thấy gợi ý chủ đề/lý do đến (cảnh đẹp, phần thưởng) và khoảng cách, **để** không phải cất công đến nơi không có gì. | N3 / R4 | F2 | **MVP** |
| **US03** | **Là một** người quan tâm quyền riêng tư, **tôi muốn** app chỉ dùng vị trí khi đang mở và giải thích rõ lý do, **để** tôi yên tâm cấp quyền. | N2 / R3 | F3 | **MVP** |
| **US04** | **Là một** người đã đến gần một Gem, **tôi muốn** mở khóa lời nhắn khi ở đúng tọa độ, **để** nhận được điều bất ngờ chỉ có tại đó. | Cốt lõi / R9 | F4 | **MVP** |
| **US05** | **Là một** người đứng gần Gem nhưng chưa mở khóa được, **tôi muốn** biết độ chính xác định vị hiện tại và được thử lại, **để** không lầm tưởng mình đi sai chỗ. | N9 / R9 | F4 | **MVP** |
| **US06** | **Là một** người vừa có trải nghiệm tại một địa điểm, **tôi muốn** để lại một lời nhắn chữ, **để** người đến sau thấy được câu chuyện của tôi. | N8 / R10 | F7 | **MVP** |
| **US07** | **Là một** người vừa đọc xong lời nhắn, **tôi muốn** đánh giá nó là Good hoặc Trap, **để** ghi nhận nội dung tốt và cảnh báo cho người đi sau. | N4 / R5 | F5 | **MVP** |
| **US08** | **Là một** người gặp nội dung rác/đáng ngờ, **tôi muốn** báo cáo nó ngay lập tức, **để** nội dung xấu bị gỡ bỏ và duy trì môi trường an toàn. | N1, N4 / R2 | F6 | **MVP** |
| **US09** | **Là một** người hay đi một mình, **tôi muốn** Gems chỉ nằm ở điểm công cộng an toàn và nội dung từ Admin phải gắn nhãn, **để** yên tâm di chuyển và biết nguồn gốc lời nhắn. | N1 / R1 | F8 | **MVP** |
| **US10** | **Là một** người hay đi cùng bạn bè, **tôi muốn** gửi lời nhắn riêng cho người quen, **để** việc đến nơi đó mang ý nghĩa cá nhân hơn. | N5 / R6 | — | *Giả thuyết (Ngoài MVP)* |
| **US11** | **Là một** người để lại lời nhắn, **tôi muốn** chọn thời gian tồn tại của lời nhắn, **để** nội dung không bị biến mất quá sớm. | N6 / R7 | — | *Giả thuyết (Ngoài MVP)* |

---

## 3. Tiêu chí Chấp nhận (Acceptance Criteria)

*Mục đích: Xác định ranh giới hoàn thành cho các story trong MVP, phục vụ trực tiếp cho thiết kế UI/UX và kiểm thử. Các tiêu chí kỹ thuật sâu hơn sẽ được phân rã trong từng Sprint.*

| ID | Tiêu chí chấp nhận (AC) |
| :--- | :--- |
| **US01** | Bản đồ phải hiển thị chính xác vị trí người dùng theo thời gian thực và các Gems còn hạn. Không hiển thị Gems đã hết hạn. |
| **US02** | Mỗi Gem trên bản đồ chỉ hiển thị: Chủ đề/Gợi ý và Khoảng cách ước tính. Tuyệt đối không hiển thị nội dung lời nhắn trước khi mở khóa. |
| **US03** | Chỉ trigger xin quyền định vị (Foreground Location) khi người dùng chủ động mở app. Có màn hình giải thích (Pre-permission). Nếu bị từ chối, hiển thị thông báo chặn luồng mở khóa và cung cấp nút mở lại Cài đặt hệ thống. |
| **US04** | Hệ thống so khớp tọa độ và cho phép mở khóa thành công khi khoảng cách $\le$ bán kính cấu hình (15-20m). |
| **US05** | Khi mở khóa thất bại, UI phải hiển thị: (1) Khoảng cách ước tính hiện tại, (2) Mức độ tin cậy của tín hiệu GPS, (3) Nút "Thử lại". Thông báo lỗi không được khẳng định người dùng đang sai vị trí. |
| **US06** | Form tạo lời nhắn có giới hạn số lượng ký tự. Lời nhắn tạo thành công phải lập tức xuất hiện trên bản đồ với một vòng đời mặc định (Time-to-live). |
| **US07** | Nút đánh giá (Good/Trap) chỉ khả dụng sau khi Gem được mở khóa. Mỗi tài khoản chỉ được đánh giá 1 lần cho 1 Gem. |
| **US08** | Tích hợp nút "Báo cáo" (Report) hiển thị rõ ràng bên cạnh mọi lời nhắn đã mở khóa. Hệ thống ghi nhận log báo cáo vào database để Admin xử lý. |
| **US09** | Danh sách Gems ban đầu chỉ được render từ tập dữ liệu các địa điểm công cộng đã qua phê duyệt. UI có nhãn phân biệt (Badge) rõ ràng cho lời nhắn do Admin/System tạo. |

---

## 4. Kiểm tra Truy vết & Quản trị Rủi ro

* **Tính bao phủ MVP:** 100% User Story nằm trong phạm vi MVP đều được ánh xạ trực tiếp đến ít nhất 1 Nhu cầu và 1 Yêu cầu. Các Story không bắt nguồn từ bằng chứng trực tiếp (US05, US10, US11) được đánh dấu minh bạch là **Giả thuyết**.
* **Loại trừ rủi ro phạm vi:** Nhu cầu chia sẻ cho bạn bè (N5) và cấu hình thời hạn (N6) mới chỉ có tín hiệu yếu thông qua các cuộc phỏng vấn trực tiếp ([🎧 Phỏng vấn 1](https://github.com/Musketeers-Party/Nep/blob/bc991a7f1b4ddce04c9654e3799266163fce0904/.github/resources/interview/interview_before_project_1.m4a), [🎧 Phỏng vấn 2](https://github.com/Musketeers-Party/Nep/blob/bc991a7f1b4ddce04c9654e3799266163fce0904/.github/resources/interview/interview_before_project_2.m4a)). Nhóm quyết định **không đưa vào MVP** (US10, US11 bị loại trừ) cho đến khi có thêm bằng chứng xác thực để tránh lãng phí nguồn lực.
* **Kế hoạch điều chỉnh hậu kiểm (Post-test Pivot):** Sau khi có kết quả thực nghiệm chỉ số A1 (Tỷ lệ chuyển đổi di chuyển thực tế), nếu giả định cốt lõi bị bác bỏ, nhóm sẽ ưu tiên đánh giá và đập bỏ/làm lại các Story **US02**, **US04** và **US09** đầu tiên.