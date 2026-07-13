# BÀI 3: Thực hành Refactor Clean Code – Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn code ban đầu có nhiều vấn đề về Clean Code và khả năng bảo trì.

Thứ nhất, tên hàm và biến không rõ nghĩa. Hàm `calc()` không thể hiện rõ đang tính tổng số dư tài khoản, biến `list` quá chung chung, biến `a` không cho biết đây là một đối tượng `Account`.

Thứ hai, code có quá nhiều câu lệnh `if` lồng nhau. Việc lồng nhiều tầng như vậy làm code khó đọc, khó bảo trì và dễ phát sinh lỗi khi bổ sung điều kiện mới.

Thứ ba, code dùng kiểu `double` để tính tiền. Trong hệ thống ngân hàng, `double` không phù hợp cho dữ liệu tiền tệ vì có thể gây sai số làm tròn. Nên dùng `BigDecimal`.

Thứ tư, code không xử lý an toàn khi `a.getBranch()` hoặc `a.getStatus()` bị `null`. Câu lệnh như `a.getBranch().equals(branch)` có thể gây `NullPointerException`.

Thứ năm, code không ghi log. Khi danh sách đầu vào bị `null`, branch bị rỗng hoặc có tài khoản lỗi dữ liệu, hệ thống không có thông tin để truy vết.

Thứ sáu, toàn bộ logic nằm trong một khối lặp dài, chưa tách điều kiện lọc thành các hàm nhỏ nên khó kiểm thử và khó mở rộng.

---

# 2. Chuỗi 3 Prompt cải tiến

## Vòng 1 – Robustness & Clean Code

```text
Hãy refactor class LedgerBalanceCalculator theo hướng Robustness và Clean Code.

Yêu cầu:
1. Đổi tên hàm calc thành tên rõ nghĩa hơn.
2. Đổi tên biến list thành accounts, biến a thành account.
3. Loại bỏ if-else lồng nhau sâu bằng Guard Clauses hoặc Return Early.
4. Kiểm tra danh sách accounts null hoặc rỗng.
5. Kiểm tra branch null hoặc blank.
6. Tránh NullPointerException khi account, branch, status hoặc balance bị null.
7. Tách các điều kiện kiểm tra thành method nhỏ, dễ đọc.
8. Nếu vẫn dùng dữ liệu tiền tệ thì ưu tiên BigDecimal thay vì double.
9. Giữ logic nghiệp vụ ban đầu: chỉ cộng số dư dương, đúng chi nhánh, và nếu activeOnly = true thì chỉ tính tài khoản ACTIVE.

Hãy trả về mã Java sau khi refactor và giải thích ngắn gọn.
```

---

## Vòng 2 – Maintainability & OOP

```text
Tiếp tục cải tiến trực tiếp mã nguồn ở Vòng 1, không quay lại code ban đầu.

Mục tiêu vòng này là Maintainability và OOP.

Yêu cầu:
1. Sử dụng Java 17 Stream API để viết logic lọc và tính tổng ngắn gọn, dễ đọc.
2. Tách predicate kiểm tra account hợp lệ thành các method riêng.
3. Sử dụng BigDecimal để tính tổng số dư.
4. Nếu class hoạt động trong môi trường Spring Boot, thêm @Service.
5. Bổ sung @Transactional(readOnly = true) cho method tính toán vì đây là thao tác chỉ đọc.
6. Giữ code rõ ràng, dễ test, không lạm dụng stream quá khó hiểu.

Hãy trả về phiên bản Java hoàn chỉnh sau Vòng 2.
```

---

## Vòng 3 – Logging & Context Tuning

```text
Tiếp tục tinh chỉnh trực tiếp phiên bản Vòng 2.

Yêu cầu:
1. Tích hợp Lombok @Slf4j.
2. Log ở cấp độ INFO khi bắt đầu tính toán, gồm branch và activeOnly.
3. Log số lượng tài khoản đầu vào được duyệt.
4. Log tổng số tiền tính được sau khi hoàn thành.
5. Log WARN nếu danh sách accounts null/rỗng hoặc branch không hợp lệ.
6. Không log dữ liệu nhạy cảm của tài khoản.
7. Trả về class LedgerBalanceCalculator hoàn chỉnh, đạt chuẩn Production-ready.
8. Có thể cung cấp thêm model Account tối giản để dễ hiểu.

Hãy trả về mã nguồn Java cuối cùng.
```

---

# 3. Minh chứng chạy thực tế – Phản hồi AI ở lượt cuối

## 3.1. `LedgerBalanceCalculator.java`

```java
package com.securebank.ledger;

import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

@Service
@Slf4j
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính tổng số dư dương của các tài khoản thuộc một chi nhánh.
     *
     * Nếu activeOnly = true, chỉ tính các tài khoản có status = ACTIVE.
     * Method này chỉ đọc dữ liệu, không ghi database.
     */
    @Transactional(readOnly = true)
    public BigDecimal calculateBranchBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly
    ) {
        if (accounts == null || accounts.isEmpty()) {
            log.warn(
                    "Cannot calculate branch balance because account list is null or empty"
            );
            return BigDecimal.ZERO;
        }

        if (branch == null || branch.isBlank()) {
            log.warn(
                    "Cannot calculate branch balance because branch is null or blank"
            );
            return BigDecimal.ZERO;
        }

        log.info(
                "Starting ledger balance calculation: branch={}, activeOnly={}, inputAccountCount={}",
                branch,
                activeOnly,
                accounts.size()
        );

        BigDecimal totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> belongsToBranch(account, branch))
                .filter(account -> matchesActiveFilter(account, activeOnly))
                .map(Account::getBalance)
                .filter(Objects::nonNull)
                .filter(this::isPositiveBalance)
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        log.info(
                "Finished ledger balance calculation: branch={}, activeOnly={}, totalBalance={}",
                branch,
                activeOnly,
                totalBalance
        );

        return totalBalance;
    }

    /**
     * Kiểm tra tài khoản có thuộc đúng chi nhánh cần tính hay không.
     */
    private boolean belongsToBranch(
            Account account,
            String branch
    ) {
        return branch.equals(account.getBranch());
    }

    /**
     * Nếu activeOnly = true thì chỉ nhận tài khoản ACTIVE.
     * Nếu activeOnly = false thì không lọc theo trạng thái.
     */
    private boolean matchesActiveFilter(
            Account account,
            boolean activeOnly
    ) {
        if (!activeOnly) {
            return true;
        }

        return ACTIVE_STATUS.equals(account.getStatus());
    }

    /**
     * Chỉ cộng các số dư dương.
     */
    private boolean isPositiveBalance(
            BigDecimal balance
    ) {
        return balance.compareTo(BigDecimal.ZERO) > 0;
    }
}
```

---

## 3.2. `Account.java` mẫu tối giản

```java
package com.securebank.ledger;

import java.math.BigDecimal;

public class Account {

    private String branch;
    private String status;
    private BigDecimal balance;

    public Account(
            String branch,
            String status,
            BigDecimal balance
    ) {
        this.branch = branch;
        this.status = status;
        this.balance = balance;
    }

    public String getBranch() {
        return branch;
    }

    public String getStatus() {
        return status;
    }

    public BigDecimal getBalance() {
        return balance;
    }
}
```

---

# 4. Giải thích phiên bản cuối

Phiên bản cuối đã cải thiện các điểm chính sau:

1. Đổi tên hàm từ `calc()` thành `calculateBranchBalance()` để thể hiện đúng nghiệp vụ.
2. Đổi tên biến rõ nghĩa như `accounts`, `account`, `branch`, `activeOnly`.
3. Không còn cấu trúc `if` lồng nhau sâu.
4. Sử dụng Java Stream API để lọc và cộng tổng rõ ràng.
5. Sử dụng `BigDecimal` thay vì `double` cho dữ liệu tiền tệ.
6. Bổ sung `@Service` để phù hợp với môi trường Spring Boot.
7. Bổ sung `@Transactional(readOnly = true)` vì đây là thao tác đọc và tính toán.
8. Tích hợp Lombok `@Slf4j` để log thông tin xử lý.
9. Có log cảnh báo khi input không hợp lệ.
10. Không log dữ liệu nhạy cảm của từng tài khoản.

---

# 5. Kết luận

Chuỗi Refinement gồm ba vòng giúp cải tiến code theo từng mục tiêu rõ ràng:

```text
Vòng 1: Robustness & Clean Code
        ↓
Đổi tên rõ nghĩa, giảm if lồng nhau,
kiểm tra dữ liệu đầu vào.

Vòng 2: Maintainability & OOP
        ↓
Dùng Stream API, BigDecimal,
@Service và @Transactional(readOnly = true).

Vòng 3: Logging & Context Tuning
        ↓
Thêm @Slf4j, log input count
và tổng số dư tính được.
```

So với mã nguồn ban đầu, class mới dễ đọc hơn, an toàn hơn, phù hợp hơn với môi trường Spring Boot và đạt mức Production-ready cơ bản.
