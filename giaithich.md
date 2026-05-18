## PHẦN 1: THIẾT KẾ REST API SPEC

Dưới đây là bảng đặc tả cấu trúc hệ thống RESTful API cho ứng dụng đặt vé xe khách trực tuyến (Phiên bản `v1`):

| STT | HTTP Method | Endpoint URL | Mô tả nghiệp vụ | Request Body / Param | Response (Mã & Dữ liệu trả về) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `GET` | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe có sẵn trong hệ thống. | *Không có* | **200 OK**: Mảng danh sách các chuyến xe (`[]`) |
| **2** | `GET` | `/api/v1/trips/{tripId}` | Lấy thông tin chi tiết một chuyến xe cụ thể theo ID. | **Path Variable**: `tripId` | **200 OK**: Đối tượng chi tiết chuyến xe <br>**404 Not Found**: Nếu mã ID không tồn tại |
| **3** | `GET` | `/api/v1/trips/search` | Tìm kiếm chuyến xe theo tuyến đường (Nơi đi, Nơi đến). | **Query Param**: `from`, `to` <br> *(Ví dụ: ?from=Hanoi&to=HCM)* | **200 OK**: Mảng danh sách các chuyến xe khớp bộ lọc |
| **4** | `POST` | `/api/v1/tickets` | Đặt vé mới cho một chuyến xe cụ thể. | **Request Body (JSON)**: `tripId`, `passengerName`, `phone`, `seatNumber` | **201 Created**: Đối tượng Vé (Ticket) kèm `ticketId` sinh tự động |
| **5** | `DELETE` | `/api/v1/tickets/{ticketId}` | Hủy vé xe đã đặt dựa trên mã ID vé. | **Path Variable**: `ticketId` | **200 OK**: Chuỗi thông báo xác nhận hủy thành công <br>**404 Not Found**: Vé không tồn tại |
| **6** | `PATCH` | `/api/v1/tickets/{ticketId}/passenger` | Cập nhật thông tin cá nhân của hành khách đi xe (Họ tên, SĐT). | **Path Variable**: `ticketId`<br>**Request Body (JSON)**: `passengerName`, `phone` | **200 OK**: Đối tượng Vé xe sau khi sửa đổi dữ liệu mới |

---

## PHẦN 2: GIẢI THÍCH QUYẾT ĐỊNH THIẾT KẾ

### 1. Lý do lựa chọn các HTTP Method cho từng Endpoint

* **Endpoint 1 & 2 (`GET`)**: Được sử dụng cho các thao tác đọc và truy vấn dữ liệu (toàn bộ danh sách hoặc một thực thể đơn lẻ). Phương thức này đảm bảo tính an toàn (Safe) và tính lặp lại (Idempotent) – không làm thay đổi hay phá vỡ trạng thái dữ liệu đang lưu giữ trên cơ sở dữ liệu cho dù Client có gọi lại nhiều lần.
* **Endpoint 3 (`GET` với Query Param)**: Bản chất nghiệp vụ vẫn là hành động truy vấn dữ liệu từ tập hợp tài nguyên chung `/trips`. Tiêu chí tìm kiếm điểm đi và điểm đến đóng vai trò làm bộ lọc (Filter) thu hẹp phạm vi hiển thị, do đó sử dụng Query Parameter (`?from=...&to=...`) là giải pháp chuẩn RESTful nhất, giúp URL không bị lầm tưởng sang định danh tài nguyên độc lập.
* **Endpoint 4 (`POST`)**: Hành động đặt vé thực chất là tạo mới hoàn toàn một bản ghi dữ liệu (`Ticket`) vào trong hệ thống. Tại thời điểm gửi lệnh, Client hoàn toàn chưa biết mã vé, việc sinh mã định danh duy nhất (`ticketId`) do Server toàn quyền xử lý, vì vậy sử dụng `POST` gửi lên tập hợp `/tickets` là hoàn hảo.
* **Endpoint 5 (`DELETE`)**: Thao tác hủy bỏ chiếc vé xe đồng nghĩa với việc xóa bỏ hoặc chấm dứt hoàn toàn hiệu lực của tài nguyên đó dựa trên một mã định danh cụ thể (`ticketId`), do đó áp dụng phương thức `DELETE` là chính xác nhất.
* **Endpoint 6 (`PATCH`)**: Yêu cầu bài toán chỉ đòi hỏi cập nhật thông tin cá nhân của hành khách đi xe (họ tên, SĐT) mà không làm thay đổi các thuộc tính cốt lõi khác liên quan trực tiếp đến cấu trúc vé (chuyến xe, số ghế, giá tiền, ngày thanh toán). Phương thức `PATCH` được lựa chọn để thực hiện cập nhật một phần dữ liệu (Partial Update) giúp tối ưu hóa băng thông truyền tải.

### 2. Các tình huống bẫy logic và phân vân khi thiết kế

#### Tình huống 1: Nghiệp vụ tìm kiếm chuyến xe — Chọn `GET` hay `POST`?
* **Lý do phân vân:** Khi form tìm kiếm chuyến xe trên ứng dụng Mobile mở rộng nhiều trường nhập liệu phức tạp (Nơi đi, Nơi đến, Ngày đi, Loại xe, Hãng xe, Mức giá), nhiều lập trình viên có thói quen chọn `POST` để đẩy toàn bộ các bộ lọc này gọn gàng vào trong Request Body, giúp URL nhìn ngắn và mang lại cảm giác bảo mật hơn.
* **Quyết định lựa chọn:** Vẫn quyết định lựa chọn **`GET` kết hợp Query Parameter**. Xét về mặt bản chất, tác vụ tìm kiếm không sinh ra tài nguyên mới và không làm biến đổi dữ liệu hệ thống (Mang tính chất Safe). Thêm vào đó, việc dùng `GET` mang lại lợi ích thực tế cực lớn cho trải nghiệm người dùng: họ có thể sao chép liên kết URL kết quả tìm kiếm để chia sẻ trực tiếp cho bạn bè, hoặc lưu lại đường dẫn (Bookmark) trên trình duyệt để sử dụng cho lần sau.

#### Tình huống 2: Nghiệp vụ sửa đổi thông tin hành khách — Chọn `PUT` hay `PATCH`?
* **Lý do phân vân:** Cả hai phương thức `PUT` và `PATCH` đều hỗ trợ cập nhật dữ liệu. Trong đó, phương thức `PUT` phổ biến và dễ viết mã xử lý ở Backend hơn vì cơ chế hoạt động của nó chỉ đơn giản là tìm bản ghi cũ theo ID rồi ghi đè toàn bộ một đối tượng mới nhận được từ Client sang.
* **Quyết định lựa chọn:** Quyết định lựa chọn **`PATCH`**. Vì Client chỉ gửi lên đúng những trường thông tin thực sự cần sửa (Họ tên, SĐT). Nếu sử dụng phương thức `PUT`, Client bắt buộc phải thu thập lại toàn bộ các thông tin cố định không đổi của chiếc vé (Mã chuyến xe, số ghế, ngày đặt, giá tiền) rồi gửi kèm lên. Nếu ứng dụng Mobile vô tình gửi thiếu bất kỳ trường thông tin cố định nào, phương thức `PUT` sẽ ghi đè giá trị rỗng (`null`) vào cơ sở dữ liệu, phá vỡ tính toàn vẹn của dữ liệu và gây ra lỗi nghiêm trọng cho hệ thống đặt vé.