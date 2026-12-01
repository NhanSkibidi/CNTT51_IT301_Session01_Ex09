Phân tích và thiết kế: khung giờ cao điểm

1. Input và Output của từng hàm
Hàm parse_hour(text): đầu vào là chuỗi text (str). Nếu hợp lệ trả về số nguyên giờ từ 0 đến 23. Trong bẫy 1 (" 09:05 ") trả về 9. Trong bẫy 2 ("24:10", "07:60", "9:05", "ab:cd", "") trả về None.
Hàm count_by_hour(times): đầu vào là list các chuỗi thời điểm (list str). Trả về bộ gồm list 24 số nguyên và số dòng lỗi. Trong bẫy 1 vẫn đếm bình thường, bẫy 2 thì bỏ qua và cộng 1 vào số dòng lỗi, bẫy 5 (rỗng hoặc toàn lỗi) trả về 24 số 0 và số dòng lỗi bằng len(times).
Hàm peak_hour_message(times): đầu vào là list các chuỗi thời điểm (list str). Khi hợp lệ trả về câu thông báo giờ cao điểm kèm số đơn và số dòng lỗi. Trong bẫy 3 (bằng nhau) chọn giờ sớm hơn, bẫy 4 (giờ 1 chữ số) đệm số 0 phía trước như 00:00 hay 08:00, bẫy 5 (không có đơn hợp lệ) trả về câu "Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi.".

2. Vì sao 24 ô đếm là đủ và các ô khác 0 sau kịch bản chạy thử
Một ngày chỉ có 24 khung giờ từ 0 đến 23, đề chỉ yêu cầu biết mỗi giờ có bao nhiêu đơn chứ không cần lưu từng đơn hay số phút. Nên chỉ cần tạo list 24 ô đếm, gặp đơn hợp lệ ở giờ nào thì cộng 1 vào ô của giờ đó.
Các ô khác 0 sau khi chạy danh sách mẫu:
Giờ 9: 1 đơn
Giờ 13: 2 đơn
Giờ 20: 3 đơn
Giờ 21: 2 đơn
(3 dòng lỗi "24:10", "07:60", "9:05" bị bỏ qua).

3. Các bước kiểm tra trong parse_hour
Bước 1: xóa khoảng trắng hai đầu bằng strip().
Bước 2: kiểm tra độ dài chuỗi có đúng bằng 5 và ký tự ở vị trí 2 có phải dấu : không, nếu sai trả về None.
Bước 3: tách 2 ký tự đầu làm giờ và 2 ký tự cuối làm phút, kiểm tra cả hai đều là chữ số bằng isdigit(), nếu sai trả về None.
Bước 4: đổi giờ và phút sang số nguyên bằng int().
Bước 5: kiểm tra giờ từ 0 đến 23 và phút từ 0 đến 59, nếu ngoài khoảng trả về None, đúng thì trả về giờ.
Phải kiểm tra độ dài và dấu : trước khi gọi int() để tránh lỗi IndexError khi chuỗi quá ngắn, tránh ValueError làm dừng chương trình khi chuỗi có chữ cái hoặc ký tự lạ, và loại được chuỗi thiếu số 0 như "9:05".

4. Mã giả của peak_hour_message
hàm peak_hour_message(times):
    counts, invalid = count_by_hour(times)
    best_hour = -1
    best_count = 0
    với hour từ 0 đến 23:
        nếu counts[hour] > best_count:
            best_count = counts[hour]
            best_hour = hour
    nếu best_count == 0:
        trả về thông báo chưa có đơn hàng hợp lệ kèm số dòng lỗi
    trả về thông báo giờ cao điểm với best_hour đệm 2 chữ số, best_count và invalid
Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau là vòng lặp duyệt hour tăng dần từ 0 đến 23 và dùng dấu > (không dùng >=), nên giờ sau có số đơn bằng best_count sẽ không ghi đè best_hour.

5. Độ phức tạp
Hàm parse_hour: thời gian O(1), bộ nhớ phụ O(1).
Hàm count_by_hour: thời gian O(n), bộ nhớ phụ O(1).
Hàm peak_hour_message: thời gian O(n), bộ nhớ phụ O(1).
So với cách lưu tất cả các giờ vào một list rồi sắp xếp: cách lưu vào list rồi sắp xếp tốn thời gian O(n log n) và bộ nhớ phụ O(n), còn cách dùng 24 ô đếm chỉ tốn thời gian O(n) nên nhanh hơn và bộ nhớ phụ O(1) nên tốn ít RAM hơn rất nhiều khi có hàng trăm nghìn đơn.

6. Thêm khung giờ vắng nhất
Dùng luôn list counts gồm 24 ô đã có, duyệt thêm một vòng lặp hour từ 0 đến 23, bỏ qua ô nào có counts[hour] == 0, rồi tìm giờ có counts[hour] nhỏ nhất (dùng dấu < để ưu tiên giờ sớm hơn nếu bằng nhau).
Độ phức tạp không thay đổi, vẫn là O(n) thời gian và O(1) bộ nhớ phụ vì duyệt 24 phần tử chỉ mất O(1).
