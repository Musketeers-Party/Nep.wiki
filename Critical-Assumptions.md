Tài liệu này tổng hợp và đánh giá các giả định (assumptions) có thể ảnh hưởng nghiêm trọng đến tính khả thi của dự án Nép. Mọi nội dung trong danh sách này hiện tại hoàn toàn là **giả định cần được kiểm chứng**, không phải là các phát hiện đã được xác thực. Việc phát triển sản phẩm sẽ phụ thuộc vào kết quả thu thập được từ dữ liệu thực tế để chuyển đổi các giả định này thành quyết định chính thức.

## 1. Các Giả định Cốt lõi

### 1.1. Tính khả thi trong môi trường vật lý (Physical-world Feasibility)
*   **Độ chính xác GPS:** GPS trên các thiết bị di động phổ thông có đủ độ chính xác và ổn định để nhận diện người dùng trong bán kính 15–20 mét, ngay cả trong môi trường đô thị dày đặc (hẻm hẹp, chung cư cao tầng) mà không gây ra sai số làm gián đoạn trải nghiệm mở khóa.
*   **Rào cản vật lý:** Người dùng sẵn sàng đánh đổi công sức, đi bộ chệch khỏi lộ trình thông thường (khoảng 200m – 300m) để tiếp cận chính xác tọa độ yêu cầu nhằm mở khóa một thông điệp bí ẩn.

### 1.2. Bài toán Khởi động lạnh (Cold-start)
*   **Giá trị ban đầu:** Những người dùng đầu tiên (early adopters) vẫn sẽ tìm thấy động lực để mở ứng dụng, tương tác và chủ động ghim các "Gems" (lời nhắn) mới tại khu vực của họ, ngay cả khi bản đồ ban đầu gần như trống rỗng và có rất ít nội dung để khám phá.
*   **Sự kiên nhẫn:** Người dùng sẽ không xóa ứng dụng ngay trong tuần đầu tiên nếu họ không tìm thấy bất kỳ lời nhắn nào xung quanh vị trí của mình.

### 1.3. Giao tiếp và Tương tác (Communication & Interaction)
*   **Giao tiếp qua khuôn mẫu:** Hệ thống ghép từ (Template-based Messaging) cung cấp đủ sự tự do và linh hoạt để người dùng diễn đạt các thông điệp có ý nghĩa, mà không khiến họ cảm thấy bức bối vì thiếu tính năng gõ văn bản tự do.
*   **Kiểm duyệt cộng đồng:** Cơ chế đánh giá (Appraisal system - Good/Trap) kết hợp với vòng đời 24 giờ là đủ mạnh để cộng đồng tự điều chỉnh chất lượng nội dung, loại bỏ các tin nhắn rác mà không cần hệ thống kiểm duyệt bằng AI hoặc con người phức tạp.

### 1.4. Động lực, An toàn và Quyền riêng tư (Motivation, Safety & Privacy)
*   **Động lực khám phá:** Sự tò mò về một địa điểm "ẩn" mạnh hơn thói quen đi đến các quán cà phê hoặc tuyến đường quen thuộc vào dịp cuối tuần.
*   **An toàn vật lý:** Người dùng cảm thấy an toàn khi đi bộ đến các tọa độ chưa từng biết do người lạ chỉ định trên bản đồ, đặc biệt là vào buổi tối hoặc tại các khu vực vắng vẻ.
*   **Quyền riêng tư:** Người dùng tin tưởng ứng dụng và sẵn sàng cấp quyền theo dõi vị trí (Location - Always On/While Using) vì ứng dụng đảm bảo tính ẩn danh và dữ liệu lời nhắn sẽ tự động biến mất sau 24 giờ.

## 2. Đánh giá Mức độ Tác động và Độ bất định

Bảng dưới đây ước tính mức độ Tác động (Impact - Hậu quả nếu giả định sai) và Độ bất định (Uncertainty - Mức độ thiếu dữ liệu thực tế hiện tại), từ đó đưa ra thứ tự ưu tiên kiểm chứng.

| ID | Nhóm Giả định | Giả định cụ thể | Tác động | Độ bất định | Mức độ Ưu tiên |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | **Vật lý** | Người dùng sẵn sàng đi chệch lộ trình 200m - 300m để mở khóa. | Rất Cao | Cao | **1 (Cao nhất)** |
| **A2** | **Cold-start** | Người dùng mới vẫn tương tác dù bản đồ có rất ít "Gems". | Rất Cao | Cao | **2 (Cao)** |
| **A3** | **Vật lý** | Sai số GPS đô thị không làm hỏng cơ chế mở khóa bán kính 20m. | Cao | Trung bình | **3 (Trung bình)** |
| **A4** | **Giao tiếp** | Hệ thống "Ghép từ" đủ để biểu đạt thông điệp và giữ chân user. | Cao | Trung bình | **4 (Trung bình)** |
| **A5** | **An toàn** | Người dùng cảm thấy an toàn khi đi theo tọa độ lạ. | Cao | Cao | **5 (Trung bình)** |
| **A6** | **Quyền riêng tư**| Người dùng sẵn sàng cấp quyền Location để chơi game. | Trung bình | Thấp | **6 (Thấp)** |

## 3. Lý giải Thứ tự Ưu tiên (Prioritization Rationale)

Các giả định được ưu tiên kiểm chứng dựa trên nguyên tắc: **"Nếu giả định này sai, sản phẩm có thể bị hủy bỏ hoặc phải thay đổi hoàn toàn kiến trúc cốt lõi."**

1.  **Ưu tiên 1 (A1 - Sẵn sàng di chuyển):** Đây là rủi ro sống còn của ứng dụng. Nếu sự tò mò không đủ để thắng được sự lười biếng vật lý, cơ chế "Geo-locked" sẽ thất bại hoàn toàn. Cần test ngay bằng các khảo sát đo lường cam kết thực tế hoặc Painted Door Test.
2.  **Ưu tiên 2 (A2 - Khởi động lạnh):** Nếu không giải quyết được vấn đề bản đồ trống trong tuần đầu ra mắt, dự án sẽ không bao giờ có cơ hội đạt được lượng người dùng đủ lớn để kích hoạt cơ chế "Kiểm duyệt cộng đồng" (A4). Cần thử nghiệm bằng việc seeding thủ công một khu vực cụ thể (VD: Làng Đại học).
3.  **Ưu tiên 3 (A3 - Sai số GPS):** Đây là một rào cản kỹ thuật cứng. Nếu phần cứng di động không đáp ứng được trong môi trường hẻm hẹp ở Việt Nam, đội ngũ phải nhanh chóng mở rộng bán kính mở khóa (từ 20m lên 50m hoặc 100m) trước khi bắt tay vào code các module khác.
4.  **Các ưu tiên sau (A4, A5, A6):** Các rủi ro về giao tiếp, tính an toàn và cấp quyền vị trí vẫn quan trọng, nhưng có thể được giải quyết và điều chỉnh dần dần (iterate) trong quá trình phát triển MVP hoặc bằng cách bổ sung thêm các điều khoản/cảnh báo trên giao diện ứng dụng. Cần kiểm chứng thông qua các bản thử nghiệm Prototype với người dùng thực.