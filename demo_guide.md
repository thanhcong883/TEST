# Hướng Dẫn Kịch Bản Demo — Techcombank AI Chatbot Prototype

Tài liệu này hướng dẫn chi tiết các bước chuẩn bị và kịch bản demo trực quan cho dự án **Techcombank AI Chatbot Prototype**. 

---

## 1. Chuẩn bị Demo (Setup)

### Bước 1: Khởi động Server Local
Chạy lệnh sau tại thư mục dự án `Techcombank-Chatbot-Prototype`:
```bash
python -m http.server 8000
```
Truy cập ứng dụng tại địa chỉ: [http://localhost:8000](http://localhost:8000)

### Bước 2: Cấu hình API Key (LLM)
Để kích hoạt trí tuệ nhân tạo thông minh (ReAct Agent):
1. Nhấp vào **biểu tượng Bánh răng (Settings)** ở góc trên cùng bên phải khung chat.
2. Nhập OpenAI API Key của bạn vào ô input.
3. Chọn Mô hình: `gpt-4o-mini` (Khuyên dùng vì tốc độ phản hồi nhanh).
4. Nhấn **Lưu Cấu Hình**.

### Bước 3: Dữ liệu Tri thức Thực tế (Crawled Knowledge Base)
* Toàn bộ tệp câu hỏi và biểu phí của chatbot ([tcb_faq.json](file:///c:/Users/giang/Desktop/New%20folder/Techcombank-Chatbot-Prototype/tcb_faq.json)) được **thu thập trực tiếp (crawled)** từ website chính thức của Techcombank. Hãy nhấn mạnh yếu tố này lúc demo để tăng tính thuyết phục của sản phẩm RAG thực tế.

---

## 2. Các Kịch Bản Demo (Scenarios)

### Kịch bản 1: Hỏi đáp Thông tin (Happy Path — Q&A)
*Mục đích: Trình diễn khả năng tư duy từng bước (ReAct) và truy xuất nguồn dữ liệu chuẩn xác.*

* **Câu hỏi gợi ý:** *"Lãi suất tiết kiệm hiện nay là bao nhiêu?"* hoặc *"Quên PIN thẻ phải làm gì?"*
* **Các điểm nhấn cần giới thiệu lúc Demo:**
  1. **Câu Trả Lời Thông Minh từ Tri Thức Ngân Hàng:** Agent gọi công cụ tư duy ngầm để tra cứu và tổng hợp thông tin một cách tự động từ file tri thức của ngân hàng `tcb_faq.json` và trả về kết quả súc tích, chuyên nghiệp cho người dùng.
  2. **Độ tin cậy (Confidence Badge):** Dưới câu trả lời có nhãn phần trăm độ tin cậy (ví dụ: `🟢 Độ tin cậy: 99%`) được tính toán bằng thuật toán TF-IDF.
  3. **Câu hỏi liên quan (Related Questions):** Chatbot tự động gợi ý 3 câu hỏi phụ liên quan giúp giữ chân người dùng trong ứng dụng.

---

### Kịch bản 2: Cảnh báo Bảo mật Khẩn cấp (Emergency Filter)
*Mục đích: Demo khả năng phản ứng lập tức với các từ khóa rủi ro cao để bảo vệ tài sản khách hàng mà không cần đợi LLM suy nghĩ.*

* **Câu hỏi gợi ý:** *"Tôi bị lừa đảo mất tiền"* hoặc *"Tài khoản bị hack"*
* **Các điểm nhấn cần giới thiệu lúc Demo:**
  * Khung chat lập tức xuất hiện **Hộp cảnh báo đỏ rực** cảnh báo bảo mật.
  * Phản hồi diễn ra ngay lập tức (0ms delay) do hệ thống lọc từ khóa khẩn cấp ở đầu vào.
  * Hiển thị nút gọi nhanh hotline: **📞 Gọi Ngay Tổng Đài: 1800 588 822**.

---

### Kịch bản 3: Khóa thẻ Khẩn cấp & Xác thực Face ID (ReAct Tool Call)
*Mục đích: Trình diễn đỉnh cao công nghệ: LLM tự động gọi công cụ hệ thống và kích hoạt giao diện động (Face ID) trên thiết bị di động.*

* **Câu hỏi gợi ý:** *"Tôi cần khóa thẻ"* hoặc *"Tôi bị mất thẻ"*
* **Các bước thực hiện:**
  1. Nhập câu hỏi -> Agent phân tích và chạy `Action: lock_card()`.
  2. Hệ thống hiển thị bong bóng xác nhận thông tin thẻ: **Visa Debit ****8742**, chủ thẻ **GIANG THANH CONG**.
  3. Người dùng nhập: **"Đồng ý"** (hoặc click nút Đồng ý).
  4. **Face ID Quét Lỗi (Lần 1):** Màn hình tối đi và hiển thị vòng tròn Face ID mô phỏng quét khuôn mặt. Vòng tròn đổi sang màu đỏ kèm biểu tượng ❌ và rung lắc báo lỗi (mô phỏng lỗi thiếu ánh sáng/lỗi góc nhìn).
  5. Nhấp nút **🔄 Thử lại**.
  6. **Face ID Quét Thành công (Lần 2):** Vòng tròn đổi sang màu xanh ✅, thông báo quét thành công và biến mất.
  7. **Kết quả:** Hiển thị thẻ Visa màu xanh đã chuyển sang trạng thái khóa **Đã khóa tạm thời** kèm mã xác thực Face ID.

---

### Kịch bản 4: Nhận diện Ý định Thông minh (Phân biệt Khóa & Mở khóa)
*Mục đích: Chứng minh Agent LLM thông minh hơn chatbot thường, không bị lừa bởi các từ khóa trùng lặp.*

* **Câu hỏi gợi ý:** *"Làm sao để mở khóa thẻ?"* hoặc *"mở khóa thẻ"*
* **Các điểm nhấn cần giới thiệu lúc Demo:**
  * Dù câu hỏi chứa từ khóa *"khóa thẻ"*, Agent thông minh vẫn nhận diện được ý định thực sự của người dùng là **mở khóa**.
  * Agent không kích hoạt luồng Face ID khóa thẻ, mà tự động gọi `search_faq("mở khóa thẻ")` để trả về câu trả lời hướng dẫn mở khóa chính xác (gọi 1800 588 822 hoặc ra quầy).

---

### Kịch bản 5: Chuyển giao Hỗ trợ viên & Xử lý Tổng đài bận (Escalate Flow)
*Mục đích: Trình diễn luồng hỗ trợ khép kín (Human-in-the-loop) và kịch bản resilience khi hệ thống quá tải.*

* **Các bước thực hiện:**
  1. Nhập *"Tôi muốn gặp nhân viên hỗ trợ"* hoặc click nút **`💬 Kết nối hỗ trợ viên`** dưới câu trả lời tin cậy thấp.
  2. **Kịch bản Bận (Lần 1):** Hệ thống thông báo *"Tất cả tổng đài viên đều đang bận"* và hỏi khách hàng có muốn đợi không.
  3. Click **`⏰ Không, tôi sẽ đợi`** hoặc nhấn kết nối lại lần 2.
  4. **Kết nối thành công (Lần 2):** Giao diện avatar đổi từ 🤖 sang hỗ trợ viên **Thu Trang (Đang trực tuyến)**. Thu Trang chào khách hàng và cho biết đã đọc lịch sử chat để hỗ trợ trực tiếp.
