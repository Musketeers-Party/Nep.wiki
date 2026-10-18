> Cập nhật ngày 18/10/2026. Hai luồng dưới đây là các luồng mang giá trị cốt lõi của Nép: (1) tìm và mở khóa lời nhắn, nơi kiểm chứng giả định A1; (2) để lại lời nhắn, nơi nội dung được tạo ra. Các luồng mô tả logic sản phẩm và tương tác, chưa phải thiết kế giao diện chi tiết. Story và tính năng tương ứng ở [User Stories](https://github.com/Musketeers-Party/Nep/wiki/User-Stories) và [Phạm vi & Ưu tiên MVP](https://github.com/Musketeers-Party/Nep/wiki/MVP-Scope-and-Prioritization).

## Luồng 1. Tìm và mở khóa lời nhắn

**Điểm bắt đầu:** người dùng mở app khi đang ở ngoài đường hoặc có thời gian rảnh.
**Kết quả mong đợi:** người dùng đến một Gem, mở khóa, đọc lời nhắn và đánh giá nó.
**Story:** US01, US02, US03, US04, US05, US07, US08. **Tính năng:** F1–F6.

```mermaid
flowchart TD
    A(["Mở ứng dụng"]) --> B{"Đã cấp quyền vị trí khi đang dùng?"}
    B -- "Chưa" --> C["Giải thích lý do cần vị trí"]
    C --> D{"Người dùng đồng ý cấp quyền?"}
    D -- "Không" --> E["Thông báo chưa thể mở khóa; cho phép cấp lại sau"]
    E --> Z1(["Kết thúc phiên"])
    D -- "Có" --> F
    B -- "Rồi" --> F["Hiển thị bản đồ, vị trí hiện tại và các Gems còn hạn"]
    F --> G{"Có Gem gần đây không?"}
    G -- "Không" --> H["Thông báo chưa có Gem trong khu vực; gợi ý khu vực có Gems"]
    H --> Z1
    G -- "Có" --> I["Chọn một Gem: xem gợi ý chủ đề, lý do đến và khoảng cách"]
    I --> J{"Quyết định đi đến Gem?"}
    J -- "Không" --> F
    J -- "Có" --> K["Di chuyển đến vị trí Gem"]
    K --> L{"Đã trong bán kính mở khóa?"}
    L -- "Chưa" --> M["Hiển thị khoảng cách còn lại"]
    M --> K
    L -- "Rồi" --> N{"Vị trí đủ tin cậy?"}
    N -- "Không" --> O["Hiển thị mức tin cậy vị trí; gợi ý ra nơi thoáng; nút Thử lại"]
    O --> N
    N -- "Có" --> P["Mở khóa và hiển thị lời nhắn"]
    P --> Q{"Người dùng đánh giá hoặc báo cáo?"}
    Q -- "Good hoặc Trap" --> R["Ghi nhận đánh giá"]
    Q -- "Báo cáo" --> S["Ghi nhận báo cáo để nhóm xử lý"]
    Q -- "Bỏ qua" --> Z2
    R --> Z2(["Quay lại bản đồ hoặc kết thúc"])
    S --> Z2

```

**Nhánh lỗi và lựa chọn thay thế**

| Tình huống | Hành vi mong đợi |
| --- | --- |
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

```mermaid
flowchart TD
    A(["Mở ứng dụng tại một địa điểm"]) --> B{"Đã cấp quyền vị trí khi đang dùng?"}
    B -- "Chưa" --> C["Giải thích lý do và xin quyền"]
    C --> D{"Người dùng đồng ý?"}
    D -- "Không" --> E["Thông báo chưa thể để lại lời nhắn"]
    E --> Z1(["Kết thúc"])
    D -- "Có" --> F
    B -- "Rồi" --> F["Lấy vị trí hiện tại"]
    F --> G{"Vị trí đủ tin cậy?"}
    G -- "Không" --> H["Hiển thị mức tin cậy; gợi ý ra nơi thoáng; nút Thử lại"]
    H --> G
    G -- "Có" --> I["Nhấn Để lại lời nhắn"]
    I --> J{"Vị trí nằm trong khu vực công cộng được hỗ trợ?"}
    J -- "Không" --> K["Giải thích chưa hỗ trợ đặt Gem ở đây vì lý do an toàn"]
    K --> Z1
    J -- "Có" --> L["Soạn lời nhắn chữ"]
    L --> M{"Nội dung hợp lệ: không rỗng, không quá dài?"}
    M -- "Không" --> N["Hiển thị lỗi và gợi ý sửa"]
    N --> L
    M -- "Có" --> O["Đăng lời nhắn"]
    O --> P{"Đăng thành công?"}
    P -- "Không, mất mạng" --> Q["Lưu nháp; thử lại khi có mạng"]
    Q --> O
    P -- "Có" --> R["Gem mới hiện trên bản đồ với thời hạn mặc định"]
    R --> Z2(["Kết thúc"])
```

**Nhánh lỗi và lựa chọn thay thế**

| Tình huống | Hành vi mong đợi |
| --- | --- |
| Vị trí không đủ tin cậy | Không cho đặt Gem; hướng dẫn thử lại để tránh Gem đặt sai chỗ |
| Địa điểm ngoài khu vực hỗ trợ | Từ chối kèm lý do an toàn; không im lặng bỏ qua |
| Nội dung rỗng hoặc quá dài | Báo lỗi tại chỗ, giữ nguyên nội dung đã gõ |
| Mất mạng khi đăng | Lưu nháp; không mất nội dung người dùng đã viết |

## Truy vết luồng

| Luồng | Story | Tính năng | Giả định được kiểm chứng |
| --- | --- | --- | --- |
| 1. Tìm và mở khóa | US01–US05, US07, US08 | F1–F6 | A1, A5, A6, A7 |
| 2. Để lại lời nhắn | US03, US06, US09 | F3, F7, F8 | A5 (an toàn khi đặt Gem tại nơi công cộng) |

**Ghi chú:** các nhánh liên quan đến khu vực công cộng được hỗ trợ (Luồng 2) và mức tin cậy vị trí (cả hai luồng) cần nhóm thống nhất cách xác định ở giai đoạn thiết kế, vì hiện chưa có dữ liệu về sai số vị trí thực tế.