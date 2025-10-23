# WORKBOOK: 9. Automated Testing & TDD

## Mục tiêu học tập

- Trình bày được tư duy Test-First.
- Trình bày được mô hình TDD.
- Mô tả được vòng vận hành của TDD.
- Trình bày được hoạt động refactoring và lợi ích của refactoring.
- Trình bày được khái niệm UnitTest.
- Giải thích cách viết Test-Case đơn giản.
- Triển khai được UnitTest với JUnit.
- Áp dụng tư duy Test-first vào code.
- Viết được UnitTest.
- Chạy được UnitTest.

## Hướng dẫn sử dụng workbook

- Mỗi chủ đề (topic) tương ứng với một hoạt động trong hệ thống CodeGym Learning Platform.
- Ghi chú toàn bộ phần “Câu hỏi phản tư” bằng Cornell Notes.
- Cuối mỗi ngày học, hoàn thành nhật ký ngắn trên blog học tập cá nhân.
- Cuối tuần, giảng viên sẽ giao nhiệm vụ tổng hợp MindMap riêng.

## Các chủ đề học tập trong ngày

### Chủ đề 1: Tổng quan về Kiểm thử và Kiểm thử tự động

Mục tiêu

- Hiểu khái niệm kiểm thử phần mềm và vai trò của nó trong phát triển phần mềm.
- Nhận biết sự khác biệt giữa kiểm thử thủ công và kiểm thử tự động.

Hoạt động học tập

- Đọc bài “Tổng quan về Kiểm thử và Kiểm thử tự động”.
- Quan sát các ví dụ minh họa về lỗi phần mềm và hậu quả của việc không kiểm thử.

Câu hỏi phản tư

- Kiểm thử phần mềm nhằm mục đích gì?
- Sự khác biệt lớn nhất giữa kiểm thử thủ công và kiểm thử tự động là gì?
- Theo bạn, kiểm thử có thể loại bỏ hoàn toàn lỗi phần mềm không?
- Lập trình viên có cần biết về kiểm thử không? Tại sao?
- Hãy liên hệ đến trải nghiệm bản thân: bạn từng gặp lỗi nào đáng lẽ có thể phát hiện sớm nhờ kiểm thử?

Tự đánh giá  
[ ] Tôi hiểu được mục đích của kiểm thử phần mềm.  
[ ] Tôi phân biệt được kiểm thử thủ công và kiểm thử tự động.  
[ ] Tôi có thể nêu ví dụ về hậu quả khi bỏ qua kiểm thử.

---

### Chủ đề 2: Các cấp độ trong Kiểm thử

Mục tiêu

- Mô tả được các cấp độ kiểm thử trong quy trình phát triển phần mềm.
- Hiểu vị trí của Unit Test trong toàn bộ quy trình kiểm thử.

Hoạt động học tập

- Đọc bài “Các cấp độ trong Kiểm thử”.
- Vẽ sơ đồ tóm tắt 4 cấp độ kiểm thử: Unit Test, Integration Test, System Test, Acceptance Test.

Câu hỏi phản tư

- Bốn cấp độ kiểm thử khác nhau như thế nào về phạm vi và mục tiêu?
- Unit Test tập trung vào phần nào của hệ thống?
- Kiểm thử tích hợp (Integration Test) nhằm giải quyết vấn đề gì?
- Khi nào nên dừng ở Unit Test, khi nào cần kiểm thử sâu hơn?
- Làm thế nào để phối hợp kiểm thử tự động ở nhiều cấp độ?

Tự đánh giá  
[ ] Tôi mô tả được 4 cấp độ kiểm thử.  
[ ] Tôi hiểu vị trí và vai trò của Unit Test.  
[ ] Tôi có thể giải thích khi nào nên dùng từng loại kiểm thử.

---

### Chủ đề 3: TDD (Test Driven Development) – Phát triển hướng kiểm thử

Mục tiêu

- Hiểu triết lý và mô hình phát triển phần mềm hướng kiểm thử (TDD).
- Nhận biết quy trình Red – Green – Refactor trong TDD.

Hoạt động học tập

- Đọc bài “TDD – Phát triển hướng kiểm thử”.
- Quan sát ví dụ minh họa về quá trình viết test trước khi viết code.

Câu hỏi phản tư

- Tư duy “Test-First” nghĩa là gì và tại sao lại quan trọng?
- Ba bước Red – Green – Refactor thể hiện điều gì trong quy trình TDD?
- Nếu bỏ qua bước viết test đầu tiên, điều gì có thể xảy ra trong dự án thực tế?
- Bạn thấy TDD có ảnh hưởng như thế nào đến cách bạn suy nghĩ khi viết code?
- Khi nào TDD không phù hợp để áp dụng?

Tự đánh giá  
[ ] Tôi hiểu được triết lý của TDD.  
[ ] Tôi mô tả được chu trình Red – Green – Refactor.  
[ ] Tôi biết khi nào nên áp dụng hoặc không nên áp dụng TDD.

---

### Chủ đề 4: Giới thiệu JUnit

Mục tiêu

- Nắm được khái niệm JUnit và vai trò của framework này trong Java.
- Biết cách cài đặt và cấu hình JUnit trong dự án Java.

Hoạt động học tập

- Đọc bài “Giới thiệu JUnit”.
- Xem video hoặc tài liệu minh họa cấu trúc một class test trong JUnit.

Câu hỏi phản tư

- JUnit là gì và giúp ích thế nào cho lập trình viên Java?
- JUnit hỗ trợ quy trình TDD ra sao?
- Một class test trong JUnit gồm những phần chính nào?
- @Test annotation dùng để làm gì?
- Khi chạy JUnit test, điều gì xảy ra nếu kết quả không khớp với mong đợi?

Tự đánh giá  
[ ] Tôi hiểu được vai trò của JUnit.  
[ ] Tôi nhận biết được cấu trúc cơ bản của class test.  
[ ] Tôi cài đặt được JUnit trong môi trường phát triển Java.

---

### Chủ đề 5: Sử dụng JUnit

Mục tiêu

- Viết và chạy được Unit Test cơ bản bằng JUnit.
- Hiểu cách sử dụng assert để so sánh kết quả mong đợi với kết quả thực tế.

Hoạt động học tập

- Đọc bài “Sử dụng JUnit”.
- Thực hành viết một test case đơn giản kiểm thử hàm tính tổng hai số.
- Chạy test và quan sát kết quả pass/fail.

Câu hỏi phản tư

- Cấu trúc một test case gồm những thành phần nào?
- Phương thức assertEquals hoạt động như thế nào?
- Tại sao cần tách code test riêng biệt với code sản phẩm?
- Làm thế nào để tổ chức nhiều test case trong cùng một project?
- Bạn học được điều gì từ việc nhìn test thất bại (fail)?

Tự đánh giá  
[ ] Tôi viết được test case cơ bản bằng JUnit.  
[ ] Tôi hiểu cách sử dụng các phương thức assert.  
[ ] Tôi biết phân biệt giữa code test và code chính.

---

### Chủ đề 6: Quiz – TestFirst và TDD

Mục tiêu

- Củng cố kiến thức lý thuyết về TDD và Unit Test.
- Kiểm tra khả năng ghi nhớ các bước trong quy trình Red – Green – Refactor.

Hoạt động học tập

- Làm quiz “TestFirst và TDD” trên hệ thống.
- Xem lại kết quả và ghi chú các câu sai để ôn tập.

Câu hỏi phản tư

- Câu hỏi nào bạn trả lời sai và vì sao?
- Kiến thức nào bạn cảm thấy chưa vững?
- Bạn có nhận thấy điểm chung giữa Test-First và TDD không?
- Việc làm quiz giúp bạn nhận ra điều gì trong cách hiểu của mình?

Tự đánh giá  
[ ] Tôi hoàn thành quiz với kết quả trên 80%.  
[ ] Tôi biết rõ các bước của chu trình TDD.  
[ ] Tôi xác định được nội dung cần ôn tập thêm.

---

### Chủ đề 7: Thực hành – Ứng dụng máy tính đơn giản (v.2023)

Mục tiêu

- Áp dụng TDD để phát triển chương trình máy tính đơn giản.
- Viết test trước khi viết code chức năng thật.

Hoạt động học tập

- Viết test cho các phép tính cơ bản: cộng, trừ, nhân, chia.
- Sau đó, viết code thực hiện từng phép tính cho đến khi test pass.

Câu hỏi phản tư

- Bạn đã viết test trước hay sau khi viết code? Vì sao?
- Khi test fail, bạn sửa code hay sửa test?
- Làm sao để biết test của bạn thực sự có ý nghĩa?
- Bạn cảm thấy vòng lặp Red–Green–Refactor diễn ra như thế nào trong bài này?
- Phần nào của quy trình khiến bạn thấy hứng thú nhất?

Tự đánh giá  
[ ] Tôi viết được test cho từng phép tính cơ bản.  
[ ] Tôi triển khai được code để test pass.  
[ ] Tôi hiểu được quy trình làm việc TDD qua thực hành.

---

### Chủ đề 8: Thực hành – Tìm giá trị tuyệt đối (v.2023)

Mục tiêu

- Rèn luyện kỹ năng viết test và chạy test trong JUnit.
- Củng cố vòng lặp Red – Green – Refactor.

Hoạt động học tập

- Viết test kiểm tra hàm tính giá trị tuyệt đối.
- Chạy test và kiểm tra các trường hợp đầu vào: số âm, số dương, số 0.

Câu hỏi phản tư

- Khi nào test của bạn fail và vì sao?
- Bạn có cần viết thêm test case nào nữa không?
- Cách tổ chức hàm test có thể cải thiện như thế nào?
- Bạn thấy điều gì thay đổi trong cách suy nghĩ khi viết test trước code?

Tự đánh giá  
[ ] Tôi viết được test cho hàm tính giá trị tuyệt đối.  
[ ] Tôi thực hiện được vòng lặp Red – Green – Refactor.  
[ ] Tôi hiểu rõ vai trò của test trong việc đảm bảo tính đúng đắn.

---

### Chủ đề 9: Bài tập – Tính ngày tiếp theo

Mục tiêu

- Ứng dụng TDD vào bài toán logic có nhiều điều kiện.
- Viết test bao quát các trường hợp đặc biệt.

Hoạt động học tập

- Viết test cho hàm tính ngày tiếp theo.
- Xem lại kết quả test với các trường hợp: cuối tháng, cuối năm, năm nhuận.

Câu hỏi phản tư

- Bạn xác định các trường hợp đặc biệt như thế nào?
- TDD giúp bạn phát hiện lỗi logic ở đâu?
- Khi gặp lỗi ở test, bạn phân tích thế nào để tìm nguyên nhân?
- Làm sao để biết test của bạn đủ bao quát?

Tự đánh giá  
[ ] Tôi hoàn thành bài toán tính ngày tiếp theo bằng TDD.  
[ ] Tôi viết đủ test case cho các trường hợp đặc biệt.  
[ ] Tôi rút ra được cách tư duy bao quát khi viết test.

---

### Chủ đề 10: Bài tập – Phân loại tam giác

Mục tiêu

- Viết test kiểm tra logic phân loại tam giác.
- Nhận biết tầm quan trọng của test coverage.

Hoạt động học tập

- Viết test cho hàm phân loại tam giác theo độ dài ba cạnh.
- Kiểm tra các trường hợp: tam giác thường, đều, cân, vuông, không hợp lệ.

Câu hỏi phản tư

- Bạn liệt kê được bao nhiêu trường hợp test?
- Khi nào cần thêm test mới?
- Bạn làm thế nào để đảm bảo code phân loại đúng mọi trường hợp?
- Tại sao việc test kỹ ở bài này lại quan trọng cho bài toán lớn hơn?

Tự đánh giá  
[ ] Tôi viết được test cho bài toán phân loại tam giác.  
[ ] Tôi đạt mức test coverage cao.  
[ ] Tôi hiểu cách viết test giúp giảm lỗi logic.

---

### Chủ đề 11: Bài tập – FizzBuzz

Mục tiêu

- Rèn luyện khả năng áp dụng TDD với bài toán cơ bản.
- Tăng tốc độ viết test và code theo quy trình Red – Green – Refactor.

Hoạt động học tập

- Viết test cho bài toán FizzBuzz.
- Viết code hoàn thiện theo đúng các bước TDD.

Câu hỏi phản tư

- Bạn viết test case đầu tiên như thế nào?
- Khi nào bạn cảm thấy tự tin rằng chương trình đã đủ test?
- TDD có giúp bạn viết code nhanh hơn hay chậm hơn?
- Bạn thấy lợi ích lớn nhất của TDD sau khi hoàn thành bài này là gì?

Tự đánh giá  
[ ] Tôi hoàn thiện được bài toán FizzBuzz theo TDD.  
[ ] Tôi nhận ra vai trò của test trong quá trình viết code.  
[ ] Tôi tự tin áp dụng TDD cho các bài tập tương tự.
