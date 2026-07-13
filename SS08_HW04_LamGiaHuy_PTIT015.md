# Bài 4: Thực hành Viết Unit Test (Session 08)

## Phần 1: Phác thảo kịch bản kiểm thử (Test Cases Outline)

Dưới đây là danh sách các trường hợp kiểm thử biên (edge cases) cho 2 class `TransactionParser` và `LedgerBalanceCalculator`:

### 1. Class `TransactionParser`
- **Trường hợp 1:** Chuỗi JSON rỗng hoặc null (Empty/Null JSON string).
- **Trường hợp 2:** Chuỗi JSON bị lỗi định dạng (Malformed JSON).
- **Trường hợp 3:** Dữ liệu JSON chứa số tiền âm hoặc bằng 0 (Negative/Zero amount).
- **Trường hợp 4:** Chuỗi JSON đúng định dạng (Happy path).

### 2. Class `LedgerBalanceCalculator`
- **Trường hợp 1:** Danh sách Account đầu vào là null (Null list).
- **Trường hợp 2:** Danh sách Account rỗng (Empty list).
- **Trường hợp 3:** Danh sách chứa tài khoản có số dư âm hoặc null (Negative/Null balance account).
- **Trường hợp 4:** Logic lọc theo trạng thái hoạt động (`activeOnly` = true và false).

---

## Phần 2: Nội dung Prompt kiểm thử logic do tôi thiết kế

**Đóng vai:** Senior QA Engineer

**Nhiệm vụ:** Viết bộ Unit Test toàn diện cho 2 class `TransactionParser` và `LedgerBalanceCalculator`.

**Công nghệ sử dụng:** JUnit 5, Mockito.

**Ràng buộc:**
- Tuân thủ nghiêm ngặt mô hình AAA (Arrange - Act - Assert) trong mọi hàm kiểm thử.
- Sử dụng các annotation `@Mock`, `@InjectMocks` của Mockito một cách hợp lý.
- Bắt buộc phải có chú thích (comment) tiếng Việt rõ ràng cho từng phần.
- Phải bao phủ toàn bộ các Test Cases đã được liệt kê ở Phần 1 (Test Cases Outline).
- Xử lý các ngoại lệ (Exceptions) phù hợp bằng `assertThrows`.

---

## Phần 3: Minh chứng chạy thực tế (Simulate phản hồi của AI)

**Xác nhận từ AI:**
> Chào bạn, tôi đã hiểu rõ yêu cầu. Với tư cách là một Senior QA Engineer, tôi sẽ tiến hành viết các Unit Test toàn diện cho `TransactionParser` và `LedgerBalanceCalculator` bằng JUnit 5 và Mockito. Các hàm test dưới đây đều tuân thủ chặt chẽ mô hình AAA, xử lý các trường hợp biên và có chú thích rõ ràng bằng tiếng Việt.

### 1. `TransactionParserTest.java`

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        transactionParser = new TransactionParser();
    }

    @Test
    void testParse_NullJson_ThrowsIllegalArgumentException() {
        // Arrange (Chuẩn bị dữ liệu: Chuỗi JSON là null)
        String json = null;

        // Act & Assert (Thực thi và Kiểm tra: Phải ném ra ngoại lệ IllegalArgumentException)
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            transactionParser.parse(json);
        });
        assertEquals("Chuỗi JSON không được rỗng hoặc null", exception.getMessage());
    }

    @Test
    void testParse_EmptyJson_ThrowsIllegalArgumentException() {
        // Arrange (Chuẩn bị dữ liệu: Chuỗi JSON rỗng)
        String json = "";

        // Act & Assert (Thực thi và Kiểm tra: Phải ném ra ngoại lệ IllegalArgumentException)
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            transactionParser.parse(json);
        });
        assertEquals("Chuỗi JSON không được rỗng hoặc null", exception.getMessage());
    }

    @Test
    void testParse_MalformedJson_ThrowsJsonParseException() {
        // Arrange (Chuẩn bị dữ liệu: Chuỗi JSON sai định dạng)
        String json = "{ id: 1, amount: ";

        // Act & Assert (Thực thi và Kiểm tra: Phải ném ra ngoại lệ JsonParseException)
        Exception exception = assertThrows(JsonParseException.class, () -> {
            transactionParser.parse(json);
        });
        assertTrue(exception.getMessage().contains("Lỗi định dạng JSON"));
    }

    @Test
    void testParse_NegativeOrZeroAmount_ThrowsInvalidAmountException() {
        // Arrange (Chuẩn bị dữ liệu: Chuỗi JSON đúng định dạng nhưng số tiền âm)
        String json = "{\"id\": \"TX123\", \"amount\": -50.0}";

        // Act & Assert (Thực thi và Kiểm tra: Phải ném ra ngoại lệ InvalidAmountException)
        Exception exception = assertThrows(InvalidAmountException.class, () -> {
            transactionParser.parse(json);
        });
        assertEquals("Số tiền giao dịch phải lớn hơn 0", exception.getMessage());
    }

    @Test
    void testParse_ValidJson_ReturnsTransactionObject() throws Exception {
        // Arrange (Chuẩn bị dữ liệu: Chuỗi JSON chuẩn xác - Happy path)
        String json = "{\"id\": \"TX123\", \"amount\": 1500.00}";

        // Act (Thực thi: Gọi hàm parse)
        Transaction transaction = transactionParser.parse(json);

        // Assert (Kiểm tra: Đối tượng trả về phải khác null và khớp dữ liệu)
        assertNotNull(transaction);
        assertEquals("TX123", transaction.getId());
        assertEquals(1500.00, transaction.getAmount());
    }
}
```

### 2. `LedgerBalanceCalculatorTest.java`

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Mock
    private Account account1;

    @Mock
    private Account account2;
    
    @Mock
    private Account account3;

    @BeforeEach
    void setUp() {
        // Các thiết lập ban đầu (nếu cần thiết)
    }

    @Test
    void testCalculate_NullList_ThrowsIllegalArgumentException() {
        // Arrange (Chuẩn bị dữ liệu: Danh sách null)
        List<Account> accounts = null;
        boolean activeOnly = true;

        // Act & Assert (Thực thi và Kiểm tra: Ném ra ngoại lệ khi danh sách null)
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            calculator.calculateTotalBalance(accounts, activeOnly);
        });
        assertEquals("Danh sách tài khoản không được null", exception.getMessage());
    }

    @Test
    void testCalculate_EmptyList_ReturnsZero() {
        // Arrange (Chuẩn bị dữ liệu: Danh sách rỗng)
        List<Account> accounts = Collections.emptyList();
        boolean activeOnly = true;

        // Act (Thực thi: Tính tổng)
        double totalBalance = calculator.calculateTotalBalance(accounts, activeOnly);

        // Assert (Kiểm tra: Tổng số dư phải bằng 0)
        assertEquals(0.0, totalBalance);
    }

    @Test
    void testCalculate_NegativeOrNullBalance_ThrowsInvalidBalanceException() {
        // Arrange (Chuẩn bị dữ liệu: Có tài khoản chứa số dư âm)
        when(account1.isActive()).thenReturn(true);
        when(account1.getBalance()).thenReturn(-100.0);
        List<Account> accounts = Arrays.asList(account1);
        boolean activeOnly = true;

        // Act & Assert (Thực thi và Kiểm tra: Ném ngoại lệ số dư không hợp lệ)
        Exception exception = assertThrows(InvalidBalanceException.class, () -> {
            calculator.calculateTotalBalance(accounts, activeOnly);
        });
        assertEquals("Số dư tài khoản không hợp lệ (âm hoặc null)", exception.getMessage());
    }

    @Test
    void testCalculate_ActiveOnlyTrue_CalculatesOnlyActiveAccounts() {
        // Arrange (Chuẩn bị dữ liệu: 2 tài khoản active, 1 tài khoản inactive)
        when(account1.isActive()).thenReturn(true);
        when(account1.getBalance()).thenReturn(1000.0);
        
        when(account2.isActive()).thenReturn(false); // Sẽ bị bỏ qua vì inactive
        
        when(account3.isActive()).thenReturn(true);
        when(account3.getBalance()).thenReturn(500.0);

        List<Account> accounts = Arrays.asList(account1, account2, account3);
        boolean activeOnly = true;

        // Act (Thực thi: Tính tổng với activeOnly = true)
        double totalBalance = calculator.calculateTotalBalance(accounts, activeOnly);

        // Assert (Kiểm tra: Chỉ cộng account1 và account3)
        assertEquals(1500.0, totalBalance);
        verify(account2, never()).getBalance(); // Đảm bảo không gọi getBalance trên account inactive
    }

    @Test
    void testCalculate_ActiveOnlyFalse_CalculatesAllAccounts() {
        // Arrange (Chuẩn bị dữ liệu: 1 tài khoản active, 1 tài khoản inactive)
        when(account1.isActive()).thenReturn(true); // Có thể không cần mock isActive tùy vào logic thực tế
        when(account1.getBalance()).thenReturn(1000.0);
        
        when(account2.isActive()).thenReturn(false);
        when(account2.getBalance()).thenReturn(200.0); // Vẫn được cộng vào vì activeOnly = false

        List<Account> accounts = Arrays.asList(account1, account2);
        boolean activeOnly = false;

        // Act (Thực thi: Tính tổng với activeOnly = false)
        double totalBalance = calculator.calculateTotalBalance(accounts, activeOnly);

        // Assert (Kiểm tra: Cộng tất cả account1 và account2)
        assertEquals(1200.0, totalBalance);
    }
}
```
