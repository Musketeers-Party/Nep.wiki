# Luồng Người dùng Cốt lõi

> **Cập nhật:** 18/10/2026  
> Tài liệu mô tả hai luồng mang giá trị cốt lõi của Nép: (1) tìm và mở khóa lời nhắn, nơi kiểm chứng giả định A1; (2) để lại lời nhắn, nơi nội dung được tạo ra. Các luồng mô tả logic sản phẩm và tương tác, chưa phải thiết kế giao diện chi tiết. Story và tính năng tương ứng ở [User Stories](https://github.com/Musketeers-Party/Nep/wiki/User-Stories) và [Phạm vi & Ưu tiên MVP](https://github.com/Musketeers-Party/Nep/wiki/MVP-Scope-and-Prioritization).

## Luồng 1. Tìm và mở khóa lời nhắn

**Điểm bắt đầu:** người dùng mở app khi đang ở ngoài đường hoặc có thời gian rảnh.
**Kết quả mong đợi:** người dùng đến một Gem, mở khóa, đọc lời nhắn và đánh giá nó.
**Story:** US01, US02, US03, US04, US05, US07, US08. **Tính năng:** F1–F6.

![Luồng 1: Tìm và mở khóa lời nhắn](https://raw.githubusercontent.com/Musketeers-Party/Nep/3744e84a3fdc0c588c947fdcf6c8bc7ce61f811e/.github/resources/critical_flow_1.png)

**Nhánh lỗi và lựa chọn thay thế**

| Tình huống | Hành vi mong đợi |
|---|---|
| Từ chối quyền vị trí | Nói rõ app không thể mở khóa nếu thiếu vị trí; không ép; cho cấp lại sau |
| Gem hết hạn trong lúc đang đi | Thông báo Gem không còn; quay lại bản đồ |
| Mất kết nối | Hiển thị trạng thái mất mạng; giữ Gem đã chọn; thử tải lại khi có mạng |
| Vị trí sai lệch, mở khóa thất bại | Không kết luận người dùng đi sai chỗ; hiển thị mức tin cậy và cho thử lại (US05) |
| Người dùng bỏ giữa đường | Có thể quay lại bản đồ bất cứ lúc nào; ghi nhận Gem đã chọn nhưng chưa đến (dữ liệu cho chỉ số A1) |

**Điểm đo cho A1:** số người bước vào nhánh "Quyết định đi" so với số người đến được "Mở khóa", chia theo khoảng cách Gem.

## Luồng 2. Để lại lời nhắn

**Điểm bắt đầu:** người dùng đang ở một nơi đáng nhớ và muốn để lại dấu ấn.
**Kết quả mong đợi:** lời nhắn xuất hiện trên bản đồ như một Gem có thời hạn.
**Story:** US03, US06, US09. **Tính năng:** F3, F7, F8.

![Luồng 2: Để lại lời nhắn](https://raw.githubusercontent.com/Musketeers-Party/Nep/3744e84a3fdc0c588c947fdcf6c8bc7ce61f811e/.github/resources/critical_flow_2.png)

**Nhánh lỗi và lựa chọn thay thế**

| Tình huống | Hành vi mong đợi |
|---|---|
| Vị trí không đủ tin cậy | Không cho đặt Gem; hướng dẫn thử lại để tránh Gem đặt sai chỗ |
| Địa điểm ngoài khu vực hỗ trợ | Từ chối kèm lý do an toàn; không im lặng bỏ qua |
| Nội dung rỗng hoặc quá dài | Báo lỗi tại chỗ, giữ nguyên nội dung đã gõ |
| Mất mạng khi đăng | Lưu nháp; không mất nội dung người dùng đã viết |

## Truy vết luồng

| Luồng | Story | Tính năng | Giả định được kiểm chứng |
|---|---|---|---|
| 1. Tìm và mở khóa | US01–US05, US07, US08 | F1–F6 | A1, A5, A6, A7 |
| 2. Để lại lời nhắn | US03, US06, US09 | F3, F7, F8 | A5 (an toàn khi đặt Gem tại nơi công cộng) |

**Ghi chú:** các nhánh liên quan đến khu vực công cộng được hỗ trợ (Luồng 2) và mức tin cậy vị trí (cả hai luồng) cần nhóm thống nhất cách xác định ở giai đoạn thiết kế, vì hiện chưa có dữ liệu về sai số vị trí thực tế.