# BÀI 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Tình huống nghiệp vụ

Business Rule: *"Đơn hàng từ 500.000 VNĐ trở lên (>=) mới được freeship."*

Code hiện tại (lỗi logic — dùng sai toán tử so sánh):

```java
public class ShippingService {
    public double calculateShippingFee(Order order) {
        double fee;
        if (order.getTotalAmount() > 500000) {
            fee = 0;
        } else {
            fee = 30000;
        }
        return fee;
    }
}
```

→ Toán tử `>` khiến đơn hàng đúng **500.000 VNĐ** không được freeship, sai với Business Rule (`>=`).

---

## 2. Vì sao "giao phó hoàn toàn cho AI tìm lỗi" (prompt "Tìm lỗi và sửa code giúp tôi") thất bại

* **AI không có quyền truy cập vào tài liệu nghiệp vụ (SRS/Business Rule):** Về mặt cú pháp, `order.getTotalAmount() > 500000` hoàn toàn hợp lệ và không gây lỗi biên dịch hay runtime exception — AI không có căn cứ nào để biết ngưỡng đúng phải là `>=` thay vì `>` nếu không được cung cấp luật nghiệp vụ.
* **AI mặc định tối ưu hóa theo tín hiệu dễ thấy nhất:** Với một đoạn `if-else` ngắn gọn gán giá trị cho biến rồi return, tín hiệu "dễ thấy" nhất với AI là cơ hội rút gọn thành toán tử ba ngôi (ternary) theo chuẩn Clean Code — đây là loại lỗi "style/cấu trúc" mà AI được huấn luyện để ưu tiên phát hiện, trong khi lỗi sai toán tử so sánh là **lỗi ngữ nghĩa nghiệp vụ (semantic bug)**, đòi hỏi phải biết ngưỡng chính xác từ bên ngoài code.
* **Bản chất của lỗi là "lỗi logic ẩn", không phải "lỗi cú pháp":** Nếu không chỉ rõ đâu là nguồn sự thật (source of truth) về ngưỡng freeship, AI sẽ coi con số `500000` và toán tử `>` trong code chính là "đặc tả đúng", từ đó chỉ tối ưu hình thức xung quanh nó thay vì nghi ngờ chính giá trị/toán tử đó.
* **Hệ quả:** Prompt mơ hồ dẫn đến AI sửa "sai chỗ" — cải thiện được code style nhưng giữ nguyên bug nghiệp vụ, khiến khách hàng vẫn tiếp tục bị thu phí sai ở mốc 500.000đ, tạo cảm giác "đã nhờ AI sửa mà vẫn lỗi".

---

## 3. Prompt nâng cao

```text
[Vai trò - Role]
Hãy đóng vai một Senior Java Developer kiêm QA Engineer, có trách nhiệm đối chiếu mã nguồn với tài liệu đặc tả nghiệp vụ (Business Rule) để phát hiện lỗi logic ẩn, không chỉ dừng ở việc rà soát lỗi cú pháp hay tối ưu hình thức code.

[Mục tiêu - Goal]
Đối chiếu đoạn code `ShippingService.calculateShippingFee` dưới đây với Business Rule được cung cấp, chỉ ra chính xác lỗi sai toán tử logic đang gây ảnh hưởng đến khách hàng, sau đó Refactor lại toàn bộ hàm theo chuẩn Clean Code (loại bỏ khối if-else thừa, dùng hằng số thay vì magic number).

[Ngữ cảnh - Context]
- Dự án: TechShop — hệ thống thương mại điện tử.
- Business Rule (nguồn sự thật, ưu tiên cao hơn code hiện tại): "Đơn hàng có tổng giá trị (totalAmount) từ 500.000 VNĐ trở lên (bao gồm đúng bằng 500.000 VNĐ) thì được miễn phí vận chuyển (freeship). Nếu không, phí vận chuyển tiêu chuẩn là 30.000 VNĐ."
- Đoạn code cần rà soát:
  ```java
  public class ShippingService {
      public double calculateShippingFee(Order order) {
          double fee;
          if (order.getTotalAmount() > 500000) {
              fee = 0;
          } else {
              fee = 30000;
          }
          return fee;
      }
  }
  ```
- Bối cảnh phát sinh: Khách hàng đang khiếu nại vì đơn hàng đúng 500.000 VNĐ vẫn bị thu phí vận chuyển.

[Ràng buộc - Constraints]
- Bắt buộc so sánh CHÍNH XÁC toán tử trong code (`>`) với Business Rule ("từ ... trở lên", tức `>=`); phải nêu rõ đây là lỗi sai toán tử logic (off-by-boundary bug), không phải lỗi cú pháp.
- Sau khi xác định lỗi, Refactor toàn bộ hàm `calculateShippingFee`:
  + Sửa đúng toán tử thành `>=`.
  + Loại bỏ khối `if-else` khai báo biến trung gian `fee`, thay bằng biểu thức toán tử ba ngôi (ternary) trả về trực tiếp.
  + Thay các "magic number" (`500000`, `30000`) bằng hằng số (`static final`) có tên ý nghĩa.
- Không được thay đổi chữ ký (signature) của phương thức hoặc tên class.

[Định dạng - Format]
Trả về theo 2 phần:
1. Một đoạn ngắn (bullet point) nêu rõ: lỗi tìm thấy là gì, tại dòng nào, vi phạm Business Rule nào.
2. Toàn bộ mã nguồn Java sau khi Refactor, đặt trong một code block Java duy nhất.
```

---

## 4. Kết quả Refactor do AI trả về

**Lỗi phát hiện được:**

* Tại dòng `if (order.getTotalAmount() > 500000)`, code đang dùng toán tử **lớn hơn (`>`)**, trong khi Business Rule quy định freeship áp dụng khi đơn hàng **"từ 500.000 VNĐ trở lên"**, tức phải dùng toán tử **lớn hơn hoặc bằng (`>=`)**.
* Đây là lỗi **sai điều kiện biên (off-by-boundary bug)**: các đơn hàng có `totalAmount` đúng bằng 500.000 VNĐ bị rơi vào nhánh `else`, bị tính phí vận chuyển 30.000 VNĐ dù đáng lẽ phải được freeship — khớp chính xác với khiếu nại của khách hàng.

**Mã nguồn sau khi Refactor:**

```java
public class ShippingService {

    /** Ngưỡng giá trị đơn hàng tối thiểu để được miễn phí vận chuyển (VNĐ). */
    private static final double FREESHIP_THRESHOLD = 500000;

    /** Phí vận chuyển tiêu chuẩn áp dụng khi đơn hàng chưa đạt ngưỡng freeship (VNĐ). */
    private static final double STANDARD_SHIPPING_FEE = 30000;

    /**
     * Tính phí vận chuyển cho đơn hàng theo Business Rule:
     * đơn hàng có tổng giá trị từ {@link #FREESHIP_THRESHOLD} VNĐ trở lên (>=) được freeship,
     * ngược lại áp dụng phí vận chuyển tiêu chuẩn {@link #STANDARD_SHIPPING_FEE} VNĐ.
     *
     * @param order Đơn hàng cần tính phí vận chuyển.
     * @return Phí vận chuyển (VNĐ): 0 nếu đủ điều kiện freeship, ngược lại là phí tiêu chuẩn.
     */
    public double calculateShippingFee(Order order) {
        return order.getTotalAmount() >= FREESHIP_THRESHOLD ? 0 : STANDARD_SHIPPING_FEE;
    }
}
```
