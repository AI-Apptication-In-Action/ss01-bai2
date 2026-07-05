# BÀI TẬP VỀ NHÀ: BUỔI 01 - AI APPLICATION IN ACTION

**Họ và tên:** Phạm Huỳnh Tiến Đạt  
**Mã sinh viên:** PTIT-HCM-043  

---

## BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

### 1. Nội dung Prompt sau khi tối ưu
```text
Hãy phân tích và giải thích ngắn gọn các điều kiện rẽ nhánh logic cùng ý nghĩa của các giá trị trả về trong hàm Java checkLevel dưới đây:

public class MemberCheck {
    public static String checkLevel(int points) {
        if (points >= 1000) {
            return "VIP";
        }
        return "Standard";
    }
}
```

### 2. Đoạn phản hồi nhận được từ AI sau khi chạy thử prompt đã tối ưu
```text
Đoạn code Java trên thực hiện việc kiểm tra hạng thành viên của khách hàng dựa trên tham số đầu vào `points` (điểm tích lũy). Cụ thể như sau:

1. Các điều kiện rẽ nhánh logic:
   - Nhánh 1: Nếu `points` (điểm tích lũy) lớn hơn hoặc bằng 1000 (`points >= 1000`), điều kiện thỏa mãn và hàm trả về hạng "VIP". Khi này, hàm sẽ kết thúc ngay lập tức.
   - Nhánh 2 (Mặc định): Nếu `points` nhỏ hơn 1000, điều kiện `if` không thỏa mãn, luồng xử lý đi qua câu lệnh `if` và hàm trả về hạng "Standard".

2. Ý nghĩa giá trị đầu ra (Trả về String):
   - "VIP": Hạng thành viên cao cấp (dành cho khách tích lũy từ 1000 điểm trở lên).
   - "Standard": Hạng thành viên tiêu chuẩn (dành cho khách tích lũy dưới 1000 điểm).
```
