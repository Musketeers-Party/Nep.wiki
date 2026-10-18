> **Cập nhật:** 18/10/2026. 
> MVP được đúc kết từ bằng chứng tại [Đánh giá Bằng chứng & Quyết định](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Evaluation-and-Product-Decision) và các User Story tại [User Stories](https://github.com/Musketeers-Party/Nep/wiki/User-Stories). 
> *Lưu ý:* Mức Effort trong tài liệu này là _ước lượng_, cần team Frontend xác nhận lại.

## 1. Mục tiêu Người dùng và Đường đi Giá trị

**Mục tiêu chính của người dùng:** Khám phá một địa điểm thật trong chuyến di chuyển thường ngày và mở khóa một lời nhắn mang lại giá trị (đáng cất công đi).

**Đường đi giá trị cốt lõi (User Journey):**
*   **Luồng 1 (Khám phá):** Mở app → Thấy Gem gần mình (kèm lý do đến) → Di chuyển đến tọa độ → Mở khóa → Đọc nội dung → Đánh giá (Good/Trap).
*   **Luồng 2 (Đóng góp):** Đến một địa điểm → Để lại lời nhắn → Lời nhắn xuất hiện trên bản đồ cho người khác. *(Cần thiết để tạo nguồn cung nội dung).*

**Định nghĩa MVP:** Phiên bản sản phẩm nhỏ nhất (Minimum Viable Product) có khả năng trả lời được câu hỏi cốt lõi: *"Người dùng có thực sự chịu cất bước đi để mở khóa không, và lời nhắn có đủ hấp dẫn để bù đắp công sức đó không?"* (A1), đồng thời phải đảm bảo đủ an toàn để đưa nghiệm thu với người dùng thật.

---

## 2. Phạm vi MVP

| Mã | Tính năng | User Story | Lý do đưa vào MVP |
| :--- | :--- | :--- | :--- |
| **F1** | Bản đồ và hiển thị Gems quanh vị trí | US01 | Tính năng nền tảng. Không có thì người dùng không biết phải đi đâu. |
| **F2** | Gợi ý chủ đề/lý do đến và khoảng cách | US02 | Giải quyết nỗi sợ "đến nơi không có gì" (49% khảo sát). Giữ được sự bí ẩn nhưng vẫn cung cấp lý do di chuyển. |
| **F3** | Chỉ định vị khi đang mở app (Foreground) | US03 | 74% người dùng chỉ chấp nhận mức cấp quyền này. Đây cũng là điều kiện kỹ thuật bắt buộc để mở khóa. |
| **F4** | Mở khóa theo bán kính & Hiển thị trạng thái định vị | US04, US05 | Cốt lõi của sản phẩm. Cần cơ chế "thử lại" và báo sai số để tránh việc người dùng lầm tưởng họ đi sai đường. |
| **F5** | Đánh giá Good/Trap sau khi đọc | US07 | Cơ chế phản hồi chất lượng. Dữ liệu phỏng vấn cho thấy người dùng cực kỳ quan tâm đến chất lượng nội dung. |
| **F6** | Nút Báo cáo (Report) nội dung | US08 | Biện pháp an toàn bắt buộc (64% người dùng lo ngại an toàn, phỏng vấn lo sợ tin rác lừa đảo). Tính năng Good/Trap là chưa đủ. |
| **F7** | Để lại lời nhắn (Text) tại vị trí hiện tại | US06 | 87% sẵn sàng viết. Bắt buộc có để tạo User-Generated Content (UGC), chứng minh được người dùng thực sự có đóng góp. |
| **F8** | Quản lý điểm công cộng & Seeding nội dung mồi | US09 | Đảm bảo an toàn và tính minh bạch. Khắc phục bài toán "bản đồ trống" (Cold Start) khi mới ra mắt thử nghiệm. |

**Ghi chú Giao diện:** Thiết kế **Dark Mode tối giản** được áp dụng làm giao diện mặc định (không có nút chuyển Light/Dark). Đây là quyết định về định hướng phong cách (Style Guide) chứ không tính là một tính năng lập trình.

---

## 3. Các hạng mục bị loại khỏi MVP (Out of Scope)

| Hạng mục | Lý do loại trừ |
| :--- | :--- |
| **Lời nhắn Hình ảnh** | Có nhu cầu nhưng làm tăng vọt chi phí lưu trữ (Storage) và công sức kiểm duyệt (Moderation). Chỉ làm sau khi luồng Text (F7) đã chạy ổn định. |
| **Lời nhắn Giọng nói (Voice)** | Chi phí phát triển cao, nặng app. Nhu cầu thấp hơn Text/Ảnh. |
| **Gửi riêng cho bạn bè (US10)** | Mới chỉ có tín hiệu giả thuyết từ 3 cuộc phỏng vấn. Cần kiểm chứng thêm hành vi trước khi phát triển. |
| **Tùy chỉnh thời gian tồn tại (US11)** | Chưa kiểm chứng được nhu cầu. Trong MVP, vòng đời (TTL) sẽ do hệ thống thiết lập cứng (ví dụ: 24h hoặc dài hơn) để thử nghiệm. |
| **Bình luận / Trả lời (Reply)** | Tăng rủi ro nội dung độc hại và làm phình to phạm vi MVP. |
| **Thông báo đẩy (Push Notification)** | Chưa có bằng chứng đây là nhu cầu thiết yếu để người dùng mở app. |
| **Định vị ngầm (Background Location)** | Đi ngược lại kết quả khảo sát về quyền riêng tư (chỉ 26% đồng ý) và gây hao pin. |
| **Gamification (Điểm, Chuỗi, Rank)** | Chưa xác định được loại phần thưởng nào thực sự tạo động lực. Sẽ kiểm chứng động lực qua nội dung Gem trước. |
| **Tính năng Mạng xã hội (Follow, Add Friend)** | Mở rộng phạm vi không cần thiết và tăng rủi ro về quyền riêng tư cá nhân. |
| **Offline mode / Smartwatch / Tracking** | Nằm ngoài phạm vi của sản phẩm và không có bằng chứng nhu cầu. |

---

## 4. Ma trận Impact – Effort

**Định nghĩa tiêu chí:**
*   **Impact (Tác động):** Mức độ ảnh hưởng đến việc chứng minh giá trị cốt lõi (A1) và đảm bảo an toàn cho người dùng.
*   **Effort (Nỗ lực):** Chi phí phát triển, kiểm thử và vận hành (phù hợp với nguồn lực của một đồ án môn học).

| Tính năng | Impact | Effort | Phân loại | Quyết định |
| :--- | :--- | :--- | :--- | :--- |
| **F1** - Bản đồ & hiển thị Gems | Cao | Trung bình | Dự án lớn (Cần thiết) | **MVP** |
| **F2** - Gợi ý & Khoảng cách | Cao | Thấp | Thắng nhanh (Quick Win) | **MVP** |
| **F3** - Quyền vị trí Foreground | Cao | Thấp | Thắng nhanh (Quick Win) | **MVP** |
| **F4** - Mở khóa & Trạng thái | Cao | TB - Cao | Dự án lớn (Cần thiết) | **MVP** |
| **F5** - Đánh giá Good/Trap | Trung bình | Thấp | Thắng nhanh (Quick Win) | **MVP** |
| **F6** - Nút Báo cáo (Report) | Cao (An toàn) | Thấp | Thắng nhanh (Quick Win) | **MVP** |
| **F7** - Tạo lời nhắn Text | Cao | Trung bình | Dự án lớn (Cần thiết) | **MVP** |
| **F8** - Điểm an toàn & Seeding | Cao | Thấp (Vận hành) | Thắng nhanh (Quick Win) | **MVP** |
| Haptic (Rung khi mở khóa) | Thấp | Thấp | Việc phụ (Fill in) | *Nếu dư thời gian* |
| Lời nhắn Hình ảnh | Trung bình | TB - Cao | Cân nhắc sau | *Sau MVP* |
| Nhắn cho bạn bè riêng | Chưa rõ | Trung bình | Thiếu bằng chứng | *Sau MVP* |
| Push Notification | Thấp - TB | Trung bình | Việc phụ | *Ngoài MVP* |
| Gamification (Điểm, Rank) | Chưa rõ | Cao | Nên tránh | *Ngoài MVP* |
| Lời nhắn Voice | Thấp | Cao | Nên tránh | *Ngoài MVP* |

**Ghi chú về phân loại:** Các tính năng F1, F4, F7 dù tốn nhiều công sức nhưng bắt buộc phải có mặt trong MVP vì thiếu chúng, chuỗi giá trị cốt lõi sẽ gãy. F6 được đánh giá Impact rất cao dù tốn ít Effort vì nó trực tiếp giải quyết rào cản lớn nhất của người dùng (An toàn - 64%).

---

## 5. Rủi ro và Giả định chưa giải quyết

| Rủi ro / Giả định | Yếu tố liên quan | Phương án xử lý |
| :--- | :--- | :--- |
| Người dùng lười, không chịu đi thật. | Chỉ số A1 | Thử nghiệm thực địa. Nếu thất bại, phải xem xét lại F2, F4 và toàn bộ cơ chế mở khóa tại chỗ. |
| Bản đồ trống không có điểm nào quanh người dùng. | Cold Start | Sử dụng F8: Tự tạo nội dung mồi (Seeding) quanh các khu vực thử nghiệm được quy hoạch sẵn. |
| Nỗi lo an toàn vượt quá động lực tò mò. | Chỉ số A5 | Vận hành F6, F8: Chỉ đặt Gem ở khu vực công cộng. Đo lường kỹ qua phỏng vấn sau thử nghiệm. |
| Mở khóa thất bại do GPS kém. | Rủi ro kỹ thuật | F4: Thiết kế UI hiển thị rõ mức độ sai số và cho phép thử lại. Bán kính mở khóa có thể config linh hoạt. |
| Giới hạn 24h không tạo FOMO. | Chỉ số A8 | Cấu hình TTL ở Backend để test A/B giữa mức 24h và thời gian dài hơn. |
| Nhầm lẫn giữa nội dung Seed (Admin) và UGC. | Tính minh bạch | Hiển thị rõ Badge/Nhãn mác trên nội dung của Admin. |
| Dữ liệu bị thiên lệch do tệp sinh viên (18-22 tuổi). | Mở rộng thị trường | Bắt buộc bổ sung tệp người đi làm vào tập thử nghiệm trước khi scale up. |

> **Quyết định Kỹ thuật cần chốt:** Chọn nhà cung cấp Map API, cơ chế định danh thiết bị (ẩn danh không cần login), xử lý bán kính sai số GPS. (Dự án hiện đang thống nhất dùng React Native).

---

## 6. Tiêu chí Thành công của MVP

| Câu hỏi đánh giá | Chỉ số đo lường (Metrics) | Mục tiêu chứng minh |
| :--- | :--- | :--- |
| **Người dùng có chịu đi không?** | Tỷ lệ di chuyển thành công đến Gem (theo khoảng cách). | **A1** (Động lực) |
| **Nội dung có đủ hấp dẫn không?** | Tỷ lệ "Good" vs "Trap" / Feedback sau khi đọc. | **A1** (Giá trị nội dung) |
| **Người dùng có tự đóng góp không?** | Số lượng lời nhắn UGC (không tính nội dung Admin seed). | **N8** (Nhu cầu chia sẻ) |
| **App có đủ an toàn không?** | Tỷ lệ từ chối quyền vị trí / Số lượt Report / Phản hồi phỏng vấn. | **A5, A6** (An toàn & Quyền riêng tư) |
| **Người dùng có quay lại không?** | Tỷ lệ mở app lần 2 trong vòng vài ngày. | **Retention** (Giá trị lâu dài) |

*(Các ngưỡng chỉ tiêu cụ thể sẽ được thiết lập trong [Kế hoạch Thu thập Bằng chứng](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Plan)).*

---

## 7. Bảng Truy vết Tổng thể (Từ Bằng chứng đến Task)

| Bằng chứng cốt lõi | Mã Nhu cầu | Mã Yêu cầu | User Story | Tính năng | Luồng (Journey) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 86% tìm chỗ mới thường xuyên | N7 | R8 | US01 | **F1** | Khám phá (Luồng 1) |
| 49% sợ đến nơi "không có gì" | N3 | R4 | US02 | **F2** | Khám phá (Luồng 1) |
| 74% chỉ cấp quyền vị trí khi mở app | N2 | R3 | US03 | **F3** | Cả hai luồng |
| Giới hạn nền tảng (Sai số GPS) | N9 | R9 | US04, US05 | **F4** | Khám phá (Luồng 1) |
| 29% dọa xóa app nếu dính Trap rác | N4 | R5 | US07 | **F5** | Khám phá (Luồng 1) |
| 64% lo sợ an toàn / tin rác | N1, N4 | R2 | US08 | **F6** | Khám phá (Luồng 1) |
| 87% sẵn sàng để lại lời nhắn | N8 | R10 | US06 | **F7** | Đóng góp (Luồng 2) |
| Nỗi lo an toàn vật lý | N1 | R1 | US09 | **F8** | Khám phá (Luồng 1) |