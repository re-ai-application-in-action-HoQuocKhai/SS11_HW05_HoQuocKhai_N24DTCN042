# BÀI 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

## 1. Thiết kế luồng (Input / Output / Sơ đồ xử lý)

- **Input (Dữ liệu đầu vào):**
  - `orderAmount` (double): Tổng giá trị đơn hàng để quy đổi điểm (100k = 1 điểm).
  - `isWeekend` (boolean): Cờ xác định đơn hàng mua vào cuối tuần (Thứ 7, CN).
  - `isVip` (boolean): Cờ xác định hạng thành viên của khách hàng.
- **Output (Dữ liệu trả về):**
  - `loyaltyPoints` (int): Số điểm thưởng cuối cùng khách hàng nhận được.

- **Sơ đồ xử lý (ASCII Workflow):**
```text
[Input Data] -> (orderAmount, isWeekend, isVip)
     |
     v
[1. Tính Base Points] -> base = orderAmount / 100,000
     |
     v
[2. Check Weekend] -> Nếu isWeekend = true => points = base * 2
     |
     v
[3. Check VIP] -> Nếu isVip = true => points = points + (points * 0.2)
     |
     v
[Output Data] -> Trả về kết quả (Làm tròn số nguyên)
```

## 2. Nội dung Mega-Prompt đã sử dụng

```text
Đóng vai trò là một AI Solution Architect và Senior Java Developer.
[Ngữ cảnh]: Hệ thống TechShop cần triển khai tính năng "Tính điểm thưởng (Loyalty Points)".
[Luật nghiệp vụ (Business Rules)]:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng (Base Point). Phần lẻ dưới 100.000 VNĐ bị cắt bỏ (Không làm tròn lên).
2. Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được NHÂN ĐÔI.
3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác).
[Mục tiêu & Ràng buộc]: Thực hiện đồng thời 2 công việc đạt chuẩn Production:
- Viết mã nguồn Java cho class `LoyaltyService` chứa hàm `calculatePoints(double orderAmount, boolean isWeekend, boolean isVip)`. Đảm bảo có comment Javadoc giải thích rõ ràng và xử lý ngoại lệ nếu orderAmount < 0. Kết quả cuối cùng trả về kiểu số nguyên `int` (cắt bỏ phần thập phân).
- Viết class `LoyaltyServiceTest` bằng JUnit 5 bao phủ toàn bộ các luật nghiệp vụ trên và các Edge Cases (Ví dụ: orderAmount âm, hoặc orderAmount < 100k).
[Định dạng]: Đặt code vào các khối Java Code block. Không cần giải thích thêm.
```

## 3. Kiểm chứng thực tế (Text Log cuộc hội thoại với AI)

```markdown
Dưới đây là bộ mã nguồn hoàn chỉnh bao gồm logic nghiệp vụ và Unit Test tuân thủ tuyệt đối các quy tắc kinh doanh mà bạn đã yêu cầu.

### 1. Source Code: LoyaltyService.java
```java
package com.techshop.service;

public class LoyaltyService {

    /**
     * Tính toán số điểm thưởng (Loyalty Points) khách hàng nhận được từ đơn hàng.
     *
     * @param orderAmount Tổng giá trị đơn hàng (VNĐ)
     * @param isWeekend   Cờ đánh dấu giao dịch diễn ra vào cuối tuần
     * @param isVip       Cờ đánh dấu khách hàng hạng VIP
     * @return            Số điểm thưởng cuối cùng (kiểu số nguyên)
     * @throws IllegalArgumentException Nếu tổng đơn hàng là số âm
     */
    public int calculatePoints(double orderAmount, boolean isWeekend, boolean isVip) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được nhỏ hơn 0.");
        }

        // 1. Tính Base Points: 100.000 VNĐ = 1 điểm, cắt bỏ phần dư.
        int basePoints = (int) (orderAmount / 100000);

        // Nếu điểm gốc = 0, kết thúc sớm để tiết kiệm tài nguyên
        if (basePoints == 0) {
            return 0;
        }

        double totalPoints = basePoints;

        // 2. Nhân đôi điểm nếu vào cuối tuần
        if (isWeekend) {
            totalPoints *= 2;
        }

        // 3. Khách VIP cộng thêm 20% vào số điểm cuối cùng
        if (isVip) {
            totalPoints += totalPoints * 0.20;
        }

        // Chuyển đổi và cắt bỏ phần thập phân thành int
        return (int) totalPoints;
    }
}
```

### 2. Unit Test Code: LoyaltyServiceTest.java
```java
package com.techshop.service;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

public class LoyaltyServiceTest {

    private LoyaltyService loyaltyService;

    @BeforeEach
    void setUp() {
        loyaltyService = new LoyaltyService();
    }

    @ParameterizedTest(name = "Đơn hàng {0}đ, Cuối tuần: {1}, VIP: {2} => Nhận {3} điểm")
    @CsvSource({
            "200000, false, false, 2",     // Bình thường: 2 điểm
            "250000, false, false, 2",     // Lẻ 50k bị cắt: 2 điểm
            "200000, true, false, 4",      // Cuối tuần x2: 4 điểm
            "200000, false, true, 2",      // VIP + 20% của 2đ = 2.4 => int = 2
            "500000, false, true, 6",      // VIP + 20% của 5đ = 6 điểm
            "500000, true, true, 12",      // Cuối tuần x2(5đ) = 10đ. VIP + 20% của 10 = 12đ
            "99000, false, false, 0",      // < 100k => 0 điểm
            "0, true, true, 0"             // Bằng 0 => 0 điểm
    })
    @DisplayName("Kiểm tra các kịch bản tính điểm Loyalty")
    void testCalculatePoints(double amount, boolean isWeekend, boolean isVip, int expectedPoints) {
        int actualPoints = loyaltyService.calculatePoints(amount, isWeekend, isVip);
        assertEquals(expectedPoints, actualPoints, "Số điểm thưởng tính toán không chính xác.");
    }

    @Test
    @DisplayName("Ném ngoại lệ IllegalArgumentException khi đơn hàng < 0")
    void testNegativeOrderAmount() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            loyaltyService.calculatePoints(-50000, false, false);
        });
        assertEquals("Giá trị đơn hàng không được nhỏ hơn 0.", exception.getMessage());
    }
}
```
```
