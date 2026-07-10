# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch


## 1. Phân tích lỗ hổng nghiêm trọng của code ban đầu

Đoạn code thô có nhiều vấn đề production-critical: không validate `order`, `items`, `product`; gọi `orElse(null)` rồi dùng trực tiếp gây `NullPointerException`; không kiểm tra tồn kho âm; trừ kho trước khi thanh toán nhưng không có transaction nên nếu payment fail thì kho vẫn bị giảm; không có exception nghiệp vụ rõ ràng; không có logging; dependency injection không rõ ràng; không trả kết quả chuẩn; khó test vì logic trộn lẫn và thiếu boundary rõ.

## 2. Refinement Chain - 3 lượt Prompt

### Vòng 1 - Robustness

```text
Bạn là Senior Java Backend Engineer. Hãy refactor class OrderPlacementService sau để tăng robustness.

Yêu cầu:
- Validate order không null, danh sách items không null/empty.
- Validate từng item có productId hợp lệ, quantity > 0.
- Khi tìm product không thấy thì ném ProductNotFoundException.
- Kiểm tra tồn kho: nếu stock < quantity thì ném OutOfStockException.
- Gọi PaymentGateway cần bắt lỗi; nếu thanh toán thất bại thì ném PaymentFailedException.
- Không dùng orElse(null).
- Trả code Java rõ ràng.

Code hiện tại:
[đính kèm code OrderPlacementService ban đầu]
```

### Vòng 2 - Maintainability & Clean Code

```text
Dựa trên phiên bản đã refactor ở vòng 1, tiếp tục cải tiến theo chuẩn enterprise Spring Boot.

Yêu cầu:
- Thêm @Service và constructor injection bằng Lombok @RequiredArgsConstructor.
- Thêm @Transactional để đảm bảo ACID, đặc biệt nếu payment lỗi thì thao tác trừ kho phải rollback.
- Thêm @Slf4j để log INFO ở các bước: bắt đầu đặt hàng, kiểm tra tồn kho, trừ kho, gọi payment, lưu đơn hàng, hoàn tất.
- Log ERROR khi có lỗi payment hoặc lỗi nghiệp vụ.
- Tách method nhỏ để code dễ đọc.
- Giữ exception nghiệp vụ rõ ràng.
```

### Vòng 3 - Context-specific Tuning

```text
Tiếp tục cải tiến phiên bản vòng 2 cho đúng context SpeedyCart.

Yêu cầu:
- Method placeOrder trả về OrderPlacementResult gồm orderId, status, message, placedAt.
- Sinh code hoàn chỉnh cho OrderPlacementService production-ready.
- Viết JUnit 5 test class dùng Mockito.
- Mock InventoryRepository, PaymentGateway, OrderRepository.
- Viết test case payment thất bại:
  + Product tồn tại và đủ kho.
  + inventoryRepository.save(product) được gọi khi trừ kho.
  + paymentGateway.charge(...) ném PaymentGatewayException.
  + placeOrder ném PaymentFailedException.
  + orderRepository.save(order) không được gọi.
  + Giải thích rằng rollback DB thật được Spring @Transactional đảm bảo khi chạy với transaction manager.
- Code có logging @Slf4j.
```

## 3. Minh chứng chạy thực tế - Text log phản hồi ở lượt chat cuối

```markdown
# Phiên bản OrderPlacementService production-ready

Dưới đây là phiên bản đã cải tiến theo 3 vòng: robust validation, transaction, clean code, logging, result object và test bằng Mockito.

## OrderPlacementService.java

```java
package com.speedycart.order;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;
import java.util.List;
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
        validateOrder(order);
        log.info("Start placing order. customerId={}, itemCount={}", order.getCustomerId(), order.getItems().size());

        try {
            reserveInventory(order.getItems());
            chargePayment(order);
            Order savedOrder = orderRepository.save(order);

            log.info("Order placed successfully. orderId={}, customerId={}", savedOrder.getId(), savedOrder.getCustomerId());
            return new OrderPlacementResult(
                    savedOrder.getId(),
                    OrderPlacementStatus.SUCCESS,
                    "Order placed successfully",
                    Instant.now()
            );
        } catch (PaymentFailedException | OutOfStockException | ProductNotFoundException ex) {
            log.error("Failed to place order. customerId={}, reason={}", order.getCustomerId(), ex.getMessage(), ex);
            throw ex;
        } catch (RuntimeException ex) {
            log.error("Unexpected error while placing order. customerId={}", order.getCustomerId(), ex);
            throw ex;
        }
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order must not be null");
        }
        if (order.getCustomerId() == null || order.getCustomerId().isBlank()) {
            throw new IllegalArgumentException("Customer id must not be blank");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order items must not be null or empty");
        }
        for (OrderItem item : order.getItems()) {
            if (item == null) {
                throw new IllegalArgumentException("Order item must not be null");
            }
            if (item.getProductId() == null || item.getProductId().isBlank()) {
                throw new IllegalArgumentException("Product id must not be blank");
            }
            if (item.getQuantity() <= 0) {
                throw new IllegalArgumentException("Item quantity must be greater than zero");
            }
        }
    }

    private void reserveInventory(List<OrderItem> items) {
        for (OrderItem item : items) {
            log.info("Checking inventory. productId={}, quantity={}", item.getProductId(), item.getQuantity());

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new ProductNotFoundException("Product not found: " + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Product " + item.getProductId() + " is out of stock");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Inventory reserved. productId={}, remainingStock={}", product.getId(), product.getStock());
        }
    }

    private void chargePayment(Order order) {
        try {
            log.info("Charging payment. customerId={}, amount={}", order.getCustomerId(), order.getTotalAmount());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Payment charged successfully. customerId={}", order.getCustomerId());
        } catch (PaymentGatewayException ex) {
            log.error("Payment failed. customerId={}, amount={}", order.getCustomerId(), order.getTotalAmount(), ex);
            throw new PaymentFailedException("Payment failed for customer: " + order.getCustomerId(), ex);
        }
    }
}
```

## OrderPlacementResult.java

```java
package com.speedycart.order;

import java.time.Instant;

public record OrderPlacementResult(
        String orderId,
        OrderPlacementStatus status,
        String message,
        Instant placedAt
) {}
```

## OrderPlacementStatus.java

```java
package com.speedycart.order;

public enum OrderPlacementStatus {
    SUCCESS,
    FAILED
}
```

## Exception classes

```java
package com.speedycart.order;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}

public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message);
    }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class PaymentGatewayException extends RuntimeException {
    public PaymentGatewayException(String message) {
        super(message);
    }
}
```

## OrderPlacementServiceTest.java

```java
package com.speedycart.order;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void placeOrder_whenPaymentFails_shouldThrowPaymentFailedExceptionAndNotSaveOrder() {
        Product product = new Product();
        product.setId("P001");
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId("P001");
        item.setQuantity(2);

        Order order = new Order();
        order.setId("O001");
        order.setCustomerId("C001");
        order.setTotalAmount(new BigDecimal("500000"));
        order.setItems(List.of(item));

        when(inventoryRepository.findById("P001")).thenReturn(Optional.of(product));
        when(inventoryRepository.save(product)).thenReturn(product);
        doThrow(new PaymentGatewayException("Gateway timeout"))
                .when(paymentGateway)
                .charge("C001", new BigDecimal("500000"));

        PaymentFailedException exception = assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        assertEquals("Payment failed for customer: C001", exception.getMessage());
        verify(inventoryRepository).findById("P001");
        verify(inventoryRepository).save(product);
        verify(paymentGateway).charge("C001", new BigDecimal("500000"));
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```

## Ghi chú về rollback

Trong unit test với Mockito, ta chỉ kiểm tra được luồng exception và việc `orderRepository.save()` không được gọi. Việc rollback dữ liệu tồn kho trong database thật được đảm bảo bởi Spring `@Transactional` khi method chạy trong application context có transaction manager. Khi `PaymentFailedException` là unchecked exception, transaction sẽ rollback toàn bộ thao tác ghi trước đó, bao gồm thao tác cập nhật tồn kho.
```
