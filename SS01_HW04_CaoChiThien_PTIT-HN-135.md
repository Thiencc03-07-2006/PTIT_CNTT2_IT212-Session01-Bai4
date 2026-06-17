### Đáp án lựa chọn

**Prompt 2**

> "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

---

### Lý do chọn Prompt 2

Prompt 2 tốt hơn vì nó đáp ứng các tiêu chuẩn thiết kế prompt hiệu quả trong Lesson 2:

* **Mục tiêu rõ ràng**: yêu cầu chuyển từ vòng lặp `for` sang **Java Stream API**.
* **Nêu rõ kết quả mong muốn**: code cần **ngắn gọn và dễ bảo trì hơn**.
* **Có ràng buộc cụ thể**: AI biết chính xác kỹ thuật cần áp dụng (Stream API), thay vì tự suy đoán cách tối ưu.
* **Yêu cầu giải thích**: giúp người học hiểu được lý do và lợi ích của việc tối ưu.

Do đó AI sẽ tạo ra kết quả sát nhu cầu hơn, ví dụ:

```java
public static boolean hasLargeNumber(List<Integer> numbers) {
    return numbers.stream().anyMatch(number -> number > 100);
}
```

---

### Vì sao Prompt 1 chưa tốt?

> "Tối ưu hóa code Java này giúp tôi chạy nhanh hơn."

Prompt 1 quá mơ hồ vì:

* Không chỉ rõ **muốn tối ưu theo hướng nào** (đọc dễ hơn, bảo trì tốt hơn hay hiệu năng).
* Hàm hiện tại đã có độ phức tạp **O(n)** và sử dụng **early return**, nên gần như không có cải thiện đáng kể về tốc độ.
* AI có thể đưa ra nhiều hướng khác nhau hoặc kết luận rằng code hiện tại đã đủ nhanh, dẫn đến kết quả không đúng với mục tiêu bài toán.

**Kết luận:** Prompt 2 là lựa chọn chính xác hơn vì có **mục tiêu cụ thể, yêu cầu rõ ràng và ràng buộc kỹ thuật rõ**, giúp AI tạo ra kết quả nhất quán và phù hợp với nhu cầu tối ưu mã nguồn.
