# Nghiên cứu Người dùng & Thị trường

> **Cập nhật:** 18/10/2026  
> Tài liệu này trình bày kết quả nghiên cứu người dùng gồm khảo sát 70 người và phỏng vấn trực tiếp, phân tích hành vi tìm kiếm địa điểm, rào cản sử dụng và phản ứng ban đầu với ý tưởng Nép. Kết quả được dùng làm căn cứ để xác định giả định cốt lõi và định hướng tính năng MVP.

## 1. Tóm tắt

Khảo sát 70 người trẻ cho thấy nhu cầu khám phá địa điểm mới là có thật nhưng ở mức vừa phải. Rào cản lớn nhất của Nép nằm ở yếu tố an toàn chứ không phải động lực.

*   **Hành vi tìm kiếm hiện tại:** 
    *   86% tìm chỗ mới trong vòng 1 tháng qua.
    *   Kênh chủ yếu: Review trên mạng xã hội (79%) và Google Maps (63%).
*   **Vấn đề:**
    *   73% từng gặp chỗ thực tế khác xa review (23% rất thất vọng).
    *   *Tuy nhiên*, nỗi đau chưa thực sự gay gắt: 41% vẫn hài lòng với các công cụ hiện có và chỉ 7% thất vọng.
*   **Phản ứng với ý tưởng Nép:**
    *   **Khám phá:** 49% hứng thú đi bộ đến một vị trí thật; 40% hứng thú đi để đọc một lời nhắn.
    *   **Tạo nội dung:** Sẵn sàng để lại lời nhắn (33% chắc chắn có, 54% tùy nội dung, chỉ 13% từ chối).
*   **Rào cản cần xử lý:**
    *   *Cơ chế 24 giờ:* Không làm tăng động lực mở app (chỉ 24% đồng ý, trong khi 29% phản đối).
    *   *An toàn cá nhân:* 64% lo ngại khi đến nơi lạ, chỉ 3% không ngại điều gì.

---

## 2. Phương pháp và người tham gia

*(Chi tiết xem thêm tại [Kế hoạch Thu thập Bằng chứng - Evidence Plan](https://github.com/Musketeers-Party/Nep/wiki/Evidence-Plan))*

**Khảo sát trực tuyến**
*   **Thời gian:** 28/09/2026 – 12/10/2026.
*   **Quy mô:** 70 phản hồi, gồm 33 câu hỏi đánh giá thói quen, mức hứng thú, nỗi lo an toàn và phản ứng với các cơ chế (Trap, 24h).
*   **Cách thức:** Gửi qua mạng lưới quen biết của 5 thành viên nhóm và 1 kênh chia sẻ khác.

**Phỏng vấn trực tiếp**
*   **Thời gian:** 13/10/2026 theo kịch bản 16 câu hỏi.
*   **Quy mô:** Phỏng vấn 4 người (đưa vào phân tích 3 người).
*   **🔗 Nguồn file ghi âm:** 
    *   [Phỏng vấn Người dùng 1 (.m4a)](https://github.com/Musketeers-Party/Nep/blob/bc991a7f1b4ddce04c9654e3799266163fce0904/.github/resources/interview/interview_before_project_1.m4a)
    *   [Phỏng vấn Người dùng 2 (.m4a)](https://github.com/Musketeers-Party/Nep/blob/bc991a7f1b4ddce04c9654e3799266163fce0904/.github/resources/interview/interview_before_project_2.m4a)

**Hồ sơ người tham gia (Dựa trên 70 phản hồi)**

| Đặc điểm | Phân bố |
| :--- | :--- |
| **Nghề nghiệp** | Sinh viên 84% (59 người); Đang đi làm 16% (11 người) |
| **Độ tuổi** | 18 – 22 tuổi: 89% (62 người); 23 – 30 tuổi: 11% (8 người) |
| **Khu vực hoạt động** | Trung tâm TP.HCM (37%), Làng đại học (33%), Bình Dương cũ (20%), Thủ Đức (7%), Biên Hòa (3%) |
| **Mức đi bộ/chạy bộ** | 1-2 lần/tuần (44%); Hiếm/Không bao giờ (39%); 3-4 lần/tuần (10%); Gần mỗi ngày (7%) |
| **Kết nối mạng (4G/5G)** | Hầu như luôn có (76%); Thỉnh thoảng có (24%) |

---

## 3. Diễn giải Phỏng vấn

Dữ liệu phỏng vấn chỉ ra 3 vấn đề trọng tâm:

1.  **Chất lượng nội dung quan trọng hơn rủi ro cá nhân:** Nỗi lo khi đọc lời nhắn của người lạ chủ yếu là tin rác, lừa đảo (chứ không phải đe dọa vật lý). Có thể giải quyết mâu thuẫn "thích viết nhưng ngại đọc" bằng cơ chế kiểm duyệt nội dung tốt.
2.  **Cơ chế Trap & 24h vô thưởng vô phạt:** Không bị phản đối gắt gao (không ai dọa xóa app như khảo sát), nhưng cũng không tạo thêm động lực.
3.  **Yếu tố xã hội là then chốt:** Cả 3 người đều đi khám phá cùng người quen. Lời nhắn từ người quen có sức hút lớn hơn hẳn người lạ. "Bạn bè cùng dùng app" là điều kiện để họ quay lại.
    *   *Đề xuất "Khởi đầu lạnh":* 1 người gợi ý tạo các lời nhắn ảo/nội dung mồi khi app mới ra mắt. Tuy nhiên, cần gắn nhãn rõ ràng để tránh làm mất niềm tin.

---

## 4. Hạn chế và phần còn thiếu

*   **Mẫu khảo sát bị lệch:** 84% là sinh viên (18-22 tuổi) sống quanh TP.HCM và lân cận. Không đủ đại diện cho toàn bộ giới trẻ. Nhóm người đi làm (11 người) quá ít để so sánh.
*   **Dữ liệu tự báo cáo:** Người dùng có thể trả lời "nhiệt tình" hơn hành vi thực tế đối với một sản phẩm chưa tồn tại (thực tế 60% chưa từng cất công đến nơi khó tìm).
*   **4 mảng chưa có bằng chứng thực tế:**
    1. Mức độ chịu đựng khi GPS định vị sai lệch và "ngưỡng nội dung tối thiểu" để app không nhàm chán.
    2. Thiếu dữ liệu phỏng vấn sâu (mới có 3 mẫu, mục tiêu là 5-8).
    3. Thiếu dữ liệu về nhóm người dùng không phải sinh viên.
    4. Thiếu số liệu phân tích thị trường khách quan (từ Google Maps, các app đối thủ).

---

## 5. Kiến nghị cho Quyết định Sản phẩm

Nhóm cần thảo luận để chốt các hướng đi sau:

*   **Ưu tiên số 1 là An toàn (Safety First):**
    *   Chỉ gợi ý các địa điểm công cộng có thể xác minh.
    *   Khuyến khích/hỗ trợ đi theo nhóm.
    *   Chỉ lấy định vị khi đang mở app (74% chấp nhận).
    *   Tích hợp tính năng báo cáo nội dung đáng ngờ.
*   **Tái định vị Giá trị cốt lõi:**
    *   Trọng tâm là **khám phá địa điểm đáng đến** thay vì chỉ đọc lời nhắn. Mỗi địa điểm cần một "lý do" cụ thể (cảnh đẹp, thú vị) để xóa bỏ nỗi sợ "đến nơi không có gì".
*   **Điều chỉnh Cơ chế & Tính năng:**
    *   *Trap & 24h:* Chỉ nên thử nghiệm ở quy mô nhỏ trước khi đưa vào bản chính.
    *   *Định dạng:* Ưu tiên Văn bản (Text) và Hình ảnh trước, Âm thanh (Voice) để sau.
    *   *Yếu tố xã hội:* Thêm tính năng cho phép gửi lời nhắn trực tiếp cho bạn bè/người quen.
    *   *Kiểm duyệt:* Cần có cơ chế đánh giá để lọc lời nhắn rác.
*   **Giải pháp Khởi đầu:**
    *   Khu vực thử nghiệm đầu tiên (Trung tâm TP.HCM, Làng đại học) phải có nội dung "mồi" do chính team phát triển chuẩn bị trước. Cần gắn nhãn minh bạch các nội dung này để giữ uy tín.