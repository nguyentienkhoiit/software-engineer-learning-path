# Câu hỏi Java thường gặp

Tài liệu này tổng hợp một số câu hỏi phổ biến trong Java để phục vụ việc học và ôn tập phỏng vấn.

---

# 1. HashMap và ConcurrentHashMap khác nhau như thế nào?

## Trả lời

### HashMap

* Không thread-safe
* Phù hợp với môi trường **single-thread**
* Hiệu năng cao khi không có nhiều thread truy cập cùng lúc

### ConcurrentHashMap

* Thread-safe
* Cho phép **nhiều thread đọc/ghi đồng thời**
* Sử dụng cơ chế **locking nội bộ để giảm contention**

### Ví dụ

```java
Map<String, String> map = new HashMap<>();

Map<String, String> concurrentMap = new ConcurrentHashMap<>();
```

---