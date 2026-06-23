# BÁO CÁO BÀI TẬP SESSION 06: XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP

---

## BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

### 1. Tầm quan trọng của thứ tự ưu tiên tính toán
Trong nghiệp vụ kế toán/tài chính, việc áp dụng sai thứ tự tính toán sẽ dẫn đến "lỗi lũy kế". Nếu chiết khấu thành viên được áp dụng *trước* mã giảm giá thay vì *sau*, tổng số tiền được giảm sẽ bị tính sai, dẫn đến thất thoát doanh thu hoặc tranh chấp với khách hàng. Đặc biệt, việc tính Thuế VAT phải luôn thực hiện trên giá trị cuối cùng sau khi đã khấu trừ tất cả các chiết khấu để đảm bảo tuân thủ đúng luật định.

### 2. Prompt CoT (Chain-of-thought)
**[Role]:** Bạn là Senior Software Engineer chuyên về hệ thống Core Billing/E-commerce.
**[Task]:** Thiết kế thuật toán tính tiền `calculateTotal` cho "SpeedyCart".
**[Chain-of-thought Requirement]:** Trước khi viết code, bạn hãy thực hiện các bước sau:
1. **Analyze:** Xác định thứ tự ưu tiên (Discount -> Coupon -> Loyalty -> VAT -> Shipping).
2. **Formula:** Liệt kê công thức chi tiết từng bước.
3. **Dry-run:** Thực hiện tính toán tay cho trường hợp: 2 sp A (400k, giảm 10%), 1 sp B (300k), Coupon 50k (min 500k), Hạng Gold (5%), 12km (30k + 2km*5k).
4. **Code:** Sinh class `OrderCalculator` bằng Java sử dụng `BigDecimal`.

### 3. Minh chứng thực thi từ AI

#### A. Phân tích thứ tự ưu tiên & Dry-run
* **Thứ tự:** 1. Giảm giá sản phẩm (Product Discount).
  2. Mã giảm giá (Coupon).
  3. Chiết khấu thành viên (Loyalty).
  4. Thuế VAT (10%).
  5. Phí vận chuyển (Shipping).

* **Dry-run chi tiết:**
  - Giá gốc: (2 * 400,000) + 300,000 = 1,100,000 VND.
  - Sau giảm giá sp A (10%): (800,000 * 0.9) + 300,000 = 1,020,000 VND.
  - Sau Coupon (50k): 1,020,000 - 50,000 = 970,000 VND.
  - Sau chiết khấu Gold (5%): 970,000 * 0.95 = 921,500 VND.
  - Thuế VAT (10%): 921,500 * 1.1 = 1,013,650 VND.
  - Phí vận chuyển: Tổng đơn (921,500) < 1,000,000 -> Có tính phí. 12km = 30k + (2*5k) = 40,000 VND.
  - **Kết quả cuối:** 1,013,650 + 40,000 = 1,053,650 VND.

#### B. Mã nguồn Java (OrderCalculator)
```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {
    public BigDecimal calculateTotal(Order order, int distance, String loyaltyType) {
        // 1. Tính tiền sau giảm giá sản phẩm
        BigDecimal total = order.getItems().stream()
            .map(item -> item.getPrice().multiply(item.getDiscountRate()))
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        // 2. Coupon
        if (total.compareTo(new BigDecimal("500000")) >= 0) {
            total = total.subtract(order.getCouponValue());
        }

        // 3. Loyalty
        BigDecimal loyaltyRate = loyaltyType.equals("Gold") ? new BigDecimal("0.95") : new BigDecimal("0.90");
        total = total.multiply(loyaltyRate);

        // 4. VAT
        total = total.multiply(new BigDecimal("1.10"));

        // 5. Shipping
        if (total.compareTo(new BigDecimal("1000000")) < 0) {
            BigDecimal shipping = new BigDecimal("30000");
            if (distance > 10) {
                shipping = shipping.add(new BigDecimal((distance - 10) * 5000));
            }
            total = total.add(shipping);
        }

        return total.setScale(0, RoundingMode.HALF_UP);
    }
}