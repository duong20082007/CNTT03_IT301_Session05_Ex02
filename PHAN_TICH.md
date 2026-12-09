# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |Tiền gửi: number, lãi xuất: str |Lưu thông tin và in ... |Tiền hoặc lãi suất sai định dạng/ngoài miền in lỗi, giữ nguyên dữ liệu cũ |
| 2 |Số tháng: number |In 'Sau <n> tháng: <số dư>' |Chưa đằng nhập chức năng 1 in ... .Số tháng ngoài 1–600 hoặc chữ: in lỗi |
| 3 |Tiền mục tiêu: number |In 'Cần <k> tháng để đạt <tiền>' |Chưa nhập chức năng 1: nhắc nhập chức năng 1. Mục tiêu <= tiền gửi: trả 0 tháng. Lãi 1 tháng bằng 0 in lỗi. Cần > 600 tháng in lỗi |
| 4 |Số năm: number |In từng dòng từ 1 đến năm cuối |Chưa nhập chức năng 1: nhắc nhập chức năng 1. Số năm ngoài 1–50 hoặc chữ in lỗi |
| Menu |Lựa chọn chức năng: str |Chạy chức năng tương ứng; chọn 5 thì in 'Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!' và thoát |Nhập ngoài 1–5 in ... và hỏi lại. |

## 2. Luồng chương trình
1. Khởi tạo 2 biến và lưu trạng thái principal = None và rate_bp = None
2. Bắt đầu vòng lặp vô hạn để in 5 menu chức năng và nhập lựa chọn
3. Kiểm tra lựa chọn: 
    - Chọn 1: Đọc tiền gửi và lãi suất qua parse_money và parse_rate. Nếu hợp lệ thì cập nhật principal và rate_bp nếu sai thì bắt ValueError và in Lỗi
    - CHọn 2, 3 hoặc 4: Trước tiên kiểm tra nếu principal is None hoặc rate_bp is None thì in Chưa nhập tiền gửi và lãi suất và quay lại menu. Nếu đã có dữ liệu: 
        - Chọn 2: Đọc số tháng 1–600, tính số dư bằng đệ quy balance_after và in kết quả
        - CHọn 3: Đọc tiền mục tiêu, tính số tháng bằng đệ quy months_to_reach và in kết quả
        - Chọn 4: Đọc số năm 1–50, gọi đệ quy yearly_table lấy danh sách số dư cuối mỗi năm và in từng dòng
    - Chọn 5: In lời chào cảm ơn và thoát vòng lặp
    - Nhập sai: In thông báo nhắc nhập lại và quay về bước 2

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after |months == 0 -> trả về principal |Tính interest = principal * rate_bp // 120000, gọi balance_after(principal + interest, rate_bp, months - 1) |Tham số months là số nguyên không âm giảm đi 1 sau mỗi lần gọi nên chắc chắn về 0 |
| months_to_reach |principal >= target -> trả về months; months >= 600 hoặc interest == 0 -> báo ValueError |Tính `interest = principal * rate_bp // 120000, gọi months_to_reach(...) |Nếu interest == 0 hàm dừng ngay bằng ngoại lệ; nếu interest > 0 thì principal tăng chặt và months tăng 1 mỗi bước nên chắc chắn chạm target hoặc chạm ngưỡng 600 |
| yearly_table |years == 0 -> trả về [] |Tính số dư cuối năm hiện tại b = balance_after(principal, rate_bp, 12), trả về [b] + yearly_table(...) |Tham số years giảm đi 1 sau mỗi lần gọi nên chắc chắn về 0 |

## 4. Độ sâu đệ quy và giới hạn 600 tháng
- Tối đa 601 tầng. Tại tầng 601, nếu principal vẫn nhỏ hơn target, hàm lập tức ném ngoại lệ ValueError thay vì gọi tiếp
- Giới hạn ngăn xếp đệ quy mặc định của Python sys.getrecursionlimit() khoảng 1.000 tầng. Việc chặn ở 600 tháng vừa sát thực tế nghiệp vụ ngân hàng, vừa giữ độ sâu call stack luôn dưới ngưỡng 1.000 tầng của Python nên không bao giờ xảy ra tràn ngăn xếp RecursionError.