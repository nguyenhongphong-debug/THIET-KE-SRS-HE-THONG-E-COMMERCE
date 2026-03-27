# THIET-KE-SRS-HE-THONG-E-COMMERCE
SRS for Kochi Lens PIM
1. Project Background

Công ty Kochi Lens mong muốn xây dựng một website bán thiết bị ngành ảnh như máy ảnh, ống kính, tripod, đèn studio và phụ kiện.
Hệ thống cho phép khách hàng:

Xem sản phẩm
Chọn biến thể sản phẩm (màu sắc, kích thước)
Đặt hàng trực tuyến
Thanh toán qua cổng thanh toán điện tử

Sau khi khách hàng đặt hàng, dữ liệu đơn hàng sẽ được chuyển về BackEnd hệ thống để:

Bộ phận kho chuẩn bị và đóng gói sản phẩm
Bộ phận kế toán xuất hóa đơn

Trong dự án này, chức năng được đặc tả là Quản lý sản phẩm (Product Information Management – PIM).

Chức năng PIM cho phép quản lý:

Thông tin sản phẩm
Biến thể sản phẩm (màu sắc, kích thước)
Tồn kho hiển thị theo thời gian thực
2. Business Flow
2.1 Actors

Hệ thống có 3 Actor chính:

Actor	Mô tả
Admin	Quản lý sản phẩm, biến thể và tồn kho
Customer	Khách hàng xem và mua sản phẩm
Warehouse Staff	Nhân viên kho cập nhật tồn kho
2.2 Use Case Diagram
Các Use Case chính

Admin

Thêm sản phẩm mới
Cập nhật thông tin sản phẩm
Quản lý biến thể sản phẩm
Cập nhật giá bán
Xóa sản phẩm

Customer

Xem danh sách sản phẩm
Xem chi tiết sản phẩm
Chọn biến thể sản phẩm
Thêm sản phẩm vào giỏ hàng

Warehouse Staff

Cập nhật tồn kho
Kiểm tra trạng thái tồn kho
Mô tả Use Case tổng quát
Actors:
Admin
Customer
Warehouse Staff

Use Cases:
- Manage Product
- Manage Product Variants
- View Product
- Update Inventory
- Add Product to Cart

2.3 Activity Diagram (Luồng đặt hàng)

Luồng hoạt động từ khi khách hàng chọn sản phẩm đến khi thanh toán thành công:

Start
   |
Customer truy cập website
   |
Xem danh sách sản phẩm
   |
Chọn sản phẩm
   |
Chọn biến thể (màu sắc / kích thước)
   |
Kiểm tra tồn kho
   |
Thêm vào giỏ hàng
   |
Tiến hành Checkout
   |
Nhập thông tin giao hàng
   |
Chọn phương thức thanh toán
   |
Thanh toán thành công
   |
Hệ thống tạo đơn hàng
   |
End

3. Functional Requirements (User Story)

Các yêu cầu chức năng được mô tả dưới dạng User Story.

FR1 – Xem danh sách sản phẩm
User Story
Là một khách hàng, tôi muốn xem danh sách sản phẩm để có thể lựa chọn thiết bị phù hợp.

FR2 – Xem chi tiết sản phẩm
User Story
Là một khách hàng, tôi muốn xem chi tiết sản phẩm để hiểu rõ thông tin như giá, mô tả và biến thể.

FR3 – Chọn biến thể sản phẩm
User Story
Là một khách hàng, tôi muốn chọn các biến thể sản phẩm như màu sắc hoặc kích thước để mua đúng phiên bản mình cần.

FR4 – Hiển thị tồn kho
User Story
Là một khách hàng, tôi muốn biết tình trạng tồn kho của sản phẩm để tránh đặt hàng khi sản phẩm đã hết hàng.

FR5 – Quản lý sản phẩm
User Story
Là một Admin, tôi muốn thêm và chỉnh sửa thông tin sản phẩm để hệ thống luôn hiển thị thông tin chính xác.

FR6 – Quản lý biến thể sản phẩm
User Story
Là một Admin, tôi muốn quản lý các biến thể sản phẩm như màu sắc hoặc kích thước để khách hàng có nhiều lựa chọn.

FR7 – Cập nhật tồn kho
User Story
Là một nhân viên kho, tôi muốn cập nhật số lượng tồn kho để hệ thống hiển thị chính xác số lượng sản phẩm còn lại.

4. Data Schema
4.1 Partner (Customer)
Thông tin khách hàng:
Field	Description
Partner_ID	ID khách hàng
Name	Tên khách hàng
Tax_Code	Mã số thuế (nếu là công ty)
Email	Email
Phone	Số điện thoại
Shipping_Address	Địa chỉ giao hàng
Customer_Type	B2C / B2B
4.2 Product

Thông tin sản phẩm:

Field	Description
Product_ID	ID sản phẩm
Product_Name	Tên sản phẩm
SKU	Mã SKU
Barcode	Mã vạch
Description	Mô tả sản phẩm
Price	Giá bán
VAT	Thuế VAT
Color	Màu sắc
Size	Kích thước
Stock_Quantity	Số lượng tồn kho
Status	Available / Out of Stock
4.3 Order

Thông tin đơn hàng:

Field	Description
Order_ID	Số đơn hàng
Customer_ID	ID khách hàng
Order_Date	Ngày đặt hàng
Total_Amount	Tổng tiền
Payment_Method	Phương thức thanh toán
Order_Status	Draft / Confirmed / Cancelled
5. Order Workflow

Luồng xử lý đơn hàng trong hệ thống:

Draft Order
     ↓
Sale Order
     ↓
Delivery
     ↓
Invoice


Mô tả:

Draft Order: đơn hàng được tạo khi khách thêm sản phẩm vào giỏ
Sale Order: đơn hàng được xác nhận sau khi thanh toán
Delivery: bộ phận kho chuẩn bị và giao hàng
Invoice: kế toán xuất hóa đơn
