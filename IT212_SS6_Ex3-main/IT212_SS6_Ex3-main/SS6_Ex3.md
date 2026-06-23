**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

### 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

Đoạn mã gốc `OrderPlacementService` là một ví dụ điển hình của việc code "chạy được nhưng không an toàn", chứa các lỗi chí mạng có thể làm sập toàn bộ hệ thống e-commerce:

* **Thiếu tính Nguyên tử (Atomicity - Transaction):** Đây là lỗi nặng nhất. Hàm này trừ kho (lưu xuống DB) xong mới gọi thanh toán. Nếu thanh toán thất bại (khách hết tiền, cổng thanh toán lỗi mạng) hoặc lưu đơn hàng bị lỗi ở bước cuối, số lượng trong kho đã bị trừ đi vĩnh viễn và không được hoàn lại (Rollback). Dữ liệu bị bất đồng bộ nghiêm trọng.
* **Lỗi NullPointerException (NPE):** Phương thức `inventoryRepository.findById(item.getProductId()).orElse(null);` sẽ gán `null` cho `product` nếu không tìm thấy. Dòng tiếp theo gọi `product.setStock(...)` sẽ làm chương trình văng lỗi NPE ngay lập tức.
* **Lỗ hổng Logic Nghiệp vụ (Thiếu Validation):** Không kiểm tra `order` hay `order.getItems()` có rỗng hay không. Không kiểm tra số lượng tồn kho trước khi trừ (`product.getStock() - item.getQuantity()`). Nếu khách mua số lượng lớn hơn tồn kho, số lượng trong kho sẽ biến thành số âm.
* **Không bắt lỗi Payment và Thiếu Logging:** Lỗi từ `PaymentGateway` bị bỏ ngỏ, không được chuyển đổi thành exception nghiệp vụ có ý nghĩa. Không có log ghi nhận ID đơn hàng, số lượng trừ kho, hay nguyên nhân thất bại, khiến việc dò lỗi (troubleshooting) trên Production gần như bất khả thi.

### 2. Chi tiết 3 lượt Prompt cải tiến (Refinement Chain)

**Vòng 1 (Robustness - Tính mạnh mẽ):**
> "Tôi có lớp `OrderPlacementService` xử lý đặt hàng. Hãy đóng vai trò là Senior Java Developer. Hãy refactor đoạn code này để đảm bảo tính an toàn dữ liệu:
> 1. Kiểm tra đầu vào: `order` rỗng hoặc `items` rỗng.
> 2. Xử lý tồn kho: Ném ngoại lệ `ProductNotFoundException` nếu không tìm thấy sản phẩm. Ném ngoại lệ `OutOfStockException` nếu số lượng tồn kho không đủ.
> 3. Xử lý thanh toán: Bắt các ngoại lệ phát sinh từ cổng thanh toán và ném ra `PaymentFailedException`.
> Chỉ cần viết lại logic cơ bản, tôi sẽ yêu cầu thêm ở bước sau."

**Vòng 2 (Maintainability & Clean Code - Tính bảo trì):**
> "Rất tốt. Bây giờ hãy nâng cấp đoạn code lên chuẩn Production trong Spring Boot:
> 1. Thêm annotation `@Transactional` vào phương thức `placeOrder` để đảm bảo tính ACID. Nếu thanh toán lỗi, kho phải tự động rollback.
> 2. Dùng `@RequiredArgsConstructor` của Lombok để thực hiện Dependency Injection.
> 3. Dùng `@Slf4j` để ghi log nghiệp vụ chuyên nghiệp: Log INFO khi bắt đầu, trừ kho, thanh toán và hoàn tất. Log ERROR nếu có ngoại lệ xảy ra."

**Vòng 3 (Context-specific Tuning - Tinh chỉnh & Kiểm thử):**
> "Tuyệt vời. Để hoàn thiện quy trình, hãy làm 2 việc cuối cùng:
> 1. Thay đổi kiểu trả về của phương thức từ `void` sang một object `OrderPlacementResult` (chứa boolean `success`, String `message`, và String `transactionId`).
> 2. Viết class Unit Test bằng JUnit 5 và Mockito (`OrderPlacementServiceTest`). Chỉ cần viết 1 test case giả lập kịch bản: Thanh toán thất bại. Hãy `verify` (xác minh) rằng `PaymentFailedException` được ném ra và hàm `orderRepository.save()` KHÔNG BAO GIỜ được gọi."

### 3. Minh chứng chạy thực tế (Phản hồi của AI sau 3 vòng)

Dưới đây là mã nguồn `OrderPlacementService` và Unit Test đã đạt chuẩn doanh nghiệp (Production-ready).

#### Mã nguồn `OrderPlacementService.java`

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        String txId = UUID.randomUUID().toString();
        log.info("[TxID: {}] Bắt đầu xử lý đặt hàng cho Customer ID: {}", txId, order.getCustomerId());

        // 1. Validation đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("[TxID: {}] Đơn hàng rỗng hoặc không có sản phẩm", txId);
            throw new IllegalArgumentException("Đơn hàng không hợp lệ");
        }

        // 2. Trừ kho an toàn
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("[TxID: {}] Không tìm thấy sản phẩm ID: {}", txId, item.getProductId());
                        return new ProductNotFoundException("Sản phẩm không tồn tại: " + item.getProductId());
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("[TxID: {}] Sản phẩm ID {} hết hàng. Tồn kho: {}, Yêu cầu: {}", 
                        txId, product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Không đủ tồn kho cho sản phẩm: " + product.getName());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("[TxID: {}] Đã trừ kho thành công {} đơn vị cho sản phẩm ID: {}", txId, item.getQuantity(), product.getId());
        }

        // 3. Thanh toán qua Gateway
        try {
            log.info("[TxID: {}] Đang tiến hành thanh toán số tiền: {}", txId, order.getTotalAmount());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("[TxID: {}] Thanh toán thất bại cho Customer ID: {}. Lỗi: {}", txId, order.getCustomerId(), e.getMessage());
            // Spring Boot @Transactional sẽ tự động Rollback các thao tác inventoryRepository.save() ở trên
            throw new PaymentFailedException("Lỗi cổng thanh toán: " + e.getMessage());
        }

        // 4. Lưu đơn hàng
        orderRepository.save(order);
        log.info("[TxID: {}] Xử lý đơn hàng thành công!", txId);

        return new OrderPlacementResult(true, "Đặt hàng thành công", txId);
    }
}