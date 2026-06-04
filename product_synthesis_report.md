# Báo Cáo Tổng Hợp Sản Phẩm — Techcombank AI Chatbot Prototype (Q&A & Emergency Card Lock)

Tài liệu này tổng hợp đặc tả nghiệp vụ từ tài liệu thiết kế nhóm và chi tiết thực hiện kỹ thuật thực tế trên ứng dụng **Techcombank AI Chatbot Prototype**.

---

## 1. Tổng quan Sản phẩm & Phân khúc Người dùng
* **Ứng dụng:** Trợ lý ảo AI tích hợp trên giao diện di động **Techcombank Mobile**.
* **Khách hàng mục tiêu:** Khách hàng cá nhân cần tra cứu nhanh thông tin dịch vụ (lãi suất, biểu phí, thủ tục) hoặc yêu cầu hỗ trợ khẩn cấp (khóa thẻ) trực tiếp ngay trong app mà không cần thoát ra ngoài tra cứu Google.
* **Mô hình vận hành (Augmentation):** AI hỗ trợ quyết định và giải đáp nhanh, đi kèm nguồn dẫn thông tin chính thống và luôn cung cấp luồng thoát kết nối hỗ trợ viên (Human-in-the-loop) để đảm bảo độ chính xác tuyệt đối.

---

## 2. Gom cụm Điểm đau & Bằng chứng Thực tế (Evidence Pack)
Dựa trên khảo sát thực tế và phân tích giao diện ứng dụng hiện tại, dự án giải quyết các vấn đề cốt lõi sau:

| Điểm đau quan sát | Bằng chứng thực tế | Giải pháp thực tế trên Prototype |
| :--- | :--- | :--- |
| **Đứt gãy trải nghiệm** | Khách hàng phải thoát app lên Google để tra cứu lãi suất và biểu phí thường niên vì app thiếu ô tìm kiếm thông minh. Khi quay lại phải đăng nhập lại từ đầu. | Tích hợp nút Chatbot nổi góc dưới bên phải ứng dụng và trên thanh điều hướng Sidebar giúp mở khung chat tức thời mà không cần đăng nhập lại. |
| **Nản lòng với FAQ tĩnh** | Trang "Help & Support" chỉ liên kết đến cẩm nang tĩnh dài dòng, bắt khách hàng tự đọc và tìm kiếm thủ công. | Hệ thống **AI Q&A** tự động phân tích câu hỏi tự nhiên và tóm tắt câu trả lời ngắn gọn dưới 3 dòng kèm nguồn dẫn rõ ràng. |
| **Rủi ro lừa đảo & thông tin cũ** | Tìm kiếm Google dễ tiếp cận nguồn tin không chính thức hoặc biểu phí cũ, gây thiệt hại tài chính. | Cơ chế **RAG (Retrieval-Augmented Generation)** chỉ cho phép AI trả lời dựa trên tệp dữ liệu tri thức ngân hàng được cập nhật liên tục (`tcb_faq.json`). |

### Bằng chứng Hình ảnh Điểm đau trên Ứng dụng Hiện tại (AS-IS)

Để chứng minh tính xác thực của các điểm đau, nhóm đã chụp lại giao diện ứng dụng Techcombank hiện tại:

| 1. Trang chủ (Không có ô tìm kiếm/Chatbot) | 2. Menu Sidebar (Tĩnh, thiếu hỗ trợ thông minh) | 3. Help & Support (Cẩm nang FAQ tĩnh dài dòng) |
| :---: | :---: | :---: |
| ![Trang chủ hiện tại](./images/pain_point_home.jpg) | ![Sidebar hiện tại](./images/pain_point_sidebar.jpg) | ![Help & Support hiện tại](./images/pain_point_help.jpg) |

---

## 3. Quy trình Nghiệp vụ Trước và Sau khi Cải tiến (Workflows)

Chúng tôi thiết kế và tối ưu quy trình nghiệp vụ cho 2 tính năng cốt lõi nhằm giải quyết triệt để các điểm đau hiện tại của khách hàng:

### 3.1. Luồng Tra cứu Thông tin (Q&A Workflow)

#### Quy trình Hiện tại (AS-IS) — Tra cứu ngoài ứng dụng (Đứt gãy trải nghiệm & Rủi ro bảo mật)
```mermaid
flowchart TD
    A[Bắt đầu: Khách hàng gặp thắc mắc] --> B[Tra cứu trực tiếp trên Techcombank Mobile App]
    B --> C{Có thanh tìm kiếm\nhoặc Chatbot hỗ trợ?}
    C -- Không --> D[Truy cập mục 'Trợ giúp & Hỗ trợ']
    D --> E[Nhận danh sách câu hỏi FAQ tĩnh dài dòng]
    E --> F[Không tìm thấy thông tin cần thiết]
    F --> G[Thoát ứng dụng Techcombank Mobile]
    G --> H[Mở trình duyệt & Tìm kiếm trên Google]
    H --> I[Chắt lọc thông tin từ Google]
    I --> J{Rủi ro thông tin?\nVD: Biểu phí cũ/lừa đảo}
    J -- Có rủi ro --> K[Gây thiệt hại tài chính / mất niềm tin]
    J -- Không có --> L[Tìm thấy thông tin mong muốn]
    L --> M[Quay lại app Techcombank Mobile]
    M --> N[Phải xác thực đăng nhập lại\n(Nhập mật khẩu/quét Face ID)]
    N --> O[Tiếp tục thực hiện giao dịch/tác vụ]
    O --> P[Kết thúc]
    K --> P
```

#### Quy trình Cải tiến (TO-BE) — Trợ lý ảo AI giải đáp tức thời, khép kín trong App
```mermaid
flowchart TD
    A[Bắt đầu: Khách hàng gặp thắc mắc] --> B[Nhấp vào biểu tượng Chatbot nổi trên App]
    B --> C[Nhập câu hỏi bằng ngôn ngữ tự nhiên]
    C --> D{Chatbot AI nhận diện ý định\n& đánh giá độ tin cậy}
    
    D -- Độ tin cậy cao\n(Happy Path) --> E[Truy xuất cơ sở tri thức cục bộ tcb_faq.json]
    E --> F[Trả về câu trả lời tóm tắt dưới 3 dòng\nkèm link nguồn chính thức]
    F --> G[Khách hàng nhận thông tin và tiếp tục giao dịch]
    
    D -- Độ tin cậy thấp\n(Low-Confidence) --> H[AI xin lỗi & Đề xuất kết nối hỗ trợ viên]
    H --> I{Khách hàng đồng ý?}
    I -- Có --> J[Chuyển tiếp đoạn chat + Lịch sử câu hỏi sang hỗ trợ viên]
    J --> K[Hỗ trợ viên giải đáp trực tiếp trực tuyến]
    I -- Không --> L[Quay lại khung chat hỏi câu khác]
    
    G --> M[Kết thúc]
    K --> M
    L --> M
```

---

### 3.2. Luồng Khóa Thẻ Khẩn Cấp (Emergency Card Lock Workflow)

#### Quy trình Hiện tại (AS-IS) — Khóa thẻ thủ công (Tốn thời gian, rủi ro bị lạm dụng tài khoản)
```mermaid
flowchart TD
    A[Bắt đầu: Phát hiện mất thẻ / Giao dịch lạ] --> B{Lựa chọn kênh xử lý}
    
    B -- Qua Hotline tổng đài --> C[Tìm kiếm số Hotline Techcombank]
    C --> D[Gọi điện thoại đến tổng đài]
    D --> E{Hệ thống bận / Quá tải?}
    E -- Có --> F[Đợi máy hoặc cúp máy gọi lại sau\n(Tăng rủi ro thất thoát tiền)]
    E -- Không --> G[Xác minh danh tính với tổng đài viên]
    G --> H[Tổng đài viên thực hiện khóa thẻ trên hệ thống]
    
    B -- Trên Techcombank Mobile --> I[Đăng nhập vào ứng dụng]
    I --> J[Tìm kiếm menu quản lý thẻ ẩn sâu]
    J --> K[Chọn thẻ cần khóa & bấm nút Khóa]
    
    F --> D
    H --> L[Khóa thẻ thành công]
    K --> L
    L --> M[Kết thúc\n(Mất từ 5 - 15 phút)]
```

#### Quy trình Cải tiến (TO-BE) — Khóa thẻ siêu tốc qua Chatbot với xác thực Face ID
```mermaid
flowchart TD
    A[Bắt đầu: Phát hiện mất thẻ / Giao dịch lạ] --> B[Mở Chatbot & Gõ 'khóa thẻ']
    B --> C[Chatbot AI xác định ý định\n& yêu cầu xác nhận khóa thẻ]
    C --> D{Khách hàng nhấn 'Đồng ý'?}
    D -- Không --> E[Hủy yêu cầu & tiếp tục chat]
    D -- Có --> F[Kích hoạt quét Face ID xác thực]
    
    F --> G{Quét Face ID lần 1}
    G -- Lỗi (Ánh sáng/Góc nghiêng) --> H[Vòng quét đổi màu đỏ ❌\nRung lắc báo lỗi]
    H --> I[Hiển thị nút 'Thử lại' trực quan]
    I --> J[Người dùng bấm 'Thử lại' & quét lần 2]
    
    J -- Thành công --> K[Khóa thẻ tạm thời ngay lập tức]
    G -- Thành công --> K
    
    K --> L[Hiển thị thẻ đã chuyển trạng thái 'Đã khóa'\nkèm mã xác thực Face ID]
    L --> M[Kết thúc\n(Hoàn thành dưới 1 phút, an toàn cao)]
    E --> M
```

---

## 4. Bản đồ Tính năng Đã Xây dựng (Features Implemented)

### Hình ảnh Giao diện Thực tế trên Prototype (TO-BE)

Dưới đây là giao diện ứng dụng **Techcombank AI Chatbot Prototype** đã được thiết kế và vận hành thành công:

| 1. Trang chủ mới (Có nút Chatbot nổi) | 2. Khung Chatbot AI thông minh (Đang trả lời) | 3. Luồng Khóa thẻ & Face ID thành công |
| :---: | :---: | :---: |
| ![Trang chủ mới](./images/new_app_home.png) | ![Khung chat AI](./images/new_app_chatbot.png) | ![Khóa thẻ thành công](./images/new_app_card_locked.png) |

Chúng tôi đã hoàn thiện sản phẩm thực tế với các tính năng sau:

```mermaid
graph TD
    A[Chatbot UI / Mobile App Clone] --> B[AI ReAct Agent]
    A --> C[TF-IDF Search Engine]
    A --> D[Khóa thẻ khẩn cấp]
    A --> E[Settings UI]

    B --> B1[Thought -> Action -> Observation -> Final Answer]
    B --> B2[Tư duy suy luận ReAct chạy ngầm]
    B --> B3[Gọi Tool: search_faq, search_web, escalate_to_agent]
    B --> B4[Hỗ trợ tích hợp OpenAI & Mistral AI]

    C --> C1[Tự động Tokenize Tiếng Việt]
    C --> C2[Tính toán Cosine Similarity]
    C --> C3[Hiển thị Độ tin cậy & Câu hỏi liên quan]
    C --> C4[Chế độ Offline Fallback khi không có API Key]

    D --> D1[Xác nhận đồng ý khóa thẻ]
    D --> D2[Quét Face ID mô phỏng]
    D --> D3[Kịch bản Lỗi: Quét thất bại lần 1, Thử lại và Thành công lần 2]
    D --> D4[Hiển thị Card Khóa thẻ thành công]

    E --> E1[Cấu hình API Key & Chọn mô hình]
    E --> E2[Hỗ trợ Mistral AI key & model]
```

### 4.1. Trợ Lý Thông Minh (AI ReAct Agent)
* **Quy trình hoạt động:** Sử dụng mô hình ReAct (Reasoning & Acting) để lập luận từng bước. Hệ thống tự động thực hiện quy trình tư duy (`Thought -> Action -> Observation`) một cách an toàn và mượt mà dưới nền để đưa ra câu trả lời cuối cùng chính xác nhất mà không làm phiền giao diện người dùng.
* **Các công cụ tích hợp (Tools):**
  * `search_faq`: Tìm kiếm cơ sở dữ liệu câu hỏi thường gặp của ngân hàng.
  * `search_web`: Đề xuất các liên kết chính thức từ website Techcombank.
  * `escalate_to_agent`: Kích hoạt chuyển giao cho tổng đài viên hỗ trợ trực tiếp.
* **Tương thích đa mô hình:** Tự động phát hiện và hỗ trợ API của cả **OpenAI** (GPT-4o-mini, GPT-4o) và **Mistral AI** (`mistral-large-latest`, `mistral-small-latest`) dựa trên API Key được cung cấp.

### 4.2. Công cụ Tìm kiếm Cục bộ (TF-IDF Search Engine)
* Tự động tiền xử lý, tách từ Tiếng Việt không dấu và tính điểm tương đồng Cosine.
* Hiển thị **Mức độ tin cậy** trực quan (`🟢 Cao`, `🟡 Trung bình`, `🔴 Thấp`) kèm danh sách **Câu hỏi liên quan** gợi ý dưới dạng chip phản hồi nhanh.
* **Chế độ Ngoại tuyến (Fallback):** Tự động kích hoạt khi chưa cấu hình API Key để đảm bảo chatbot luôn hoạt động ổn định.

### 4.3. Luồng Khóa Thẻ khẩn cấp & Xác thực Face ID (Emergency & Error/Retry cases)
Khách hàng có thể yêu cầu khóa thẻ trực tiếp thông qua Chatbot (bằng AI hoặc bằng cách nhờ hỗ trợ viên):
* **Xác thực bảo mật Face ID:** Khi đồng ý khóa thẻ, hệ thống hiển thị màn hình quét khuôn mặt trực quan.
* **Kịch bản Lỗi & Khắc phục (Error & Retry Path):** 
  * *Lần 1:* Quét thất bại do lỗi ánh sáng/góc nhìn (vòng xoay đổi màu đỏ ❌, rung lắc báo lỗi).
  * *Nút Thử lại:* Người dùng bấm "Thử lại", quá trình quét lần 2 thành công (vòng xoay màu xanh lá ✅).
* **Kết quả:** Hiển thị thẻ ngân hàng trực quan đã chuyển sang trạng thái `Đã khóa tạm thời` kèm mã xác thực Face ID và hướng dẫn mở khóa.

### 4.4. Luồng Chuyển Giao Nhân Viên (Human Agent Connection - Busy Case)
* **Kịch bản lỗi bận (Agent Busy):** Lần đầu tiên người dùng bấm kết nối, hệ thống mô phỏng tất cả tổng đài viên đang bận và hỏi ý kiến người dùng có muốn đợi hay đổi câu hỏi khác.
* **Khắc phục:** Lần yêu cầu kết nối thứ hai sẽ chuyển tiếp thành công đến hỗ trợ viên.

### 4.5. Nguồn dữ liệu Tri thức (Knowledge Base Dataset - Crawled Data)
* **Thu thập dữ liệu (Web Crawling):** Toàn bộ cơ sở dữ liệu tri thức của chatbot ([tcb_faq.json](file:///c:/Users/giang/Desktop/New%20folder/Techcombank-Chatbot-Prototype/tcb_faq.json), [tcb_faq.csv](file:///c:/Users/giang/Desktop/New%20folder/Techcombank-Chatbot-Prototype/tcb_faq.csv), [tcb_faq.xlsx](file:///c:/Users/giang/Desktop/New%20folder/Techcombank-Chatbot-Prototype/tcb_faq.xlsx) với hàng trăm cặp Q&A thực tế) được **thu thập trực tiếp (crawled)** từ website chính thức của Techcombank (https://techcombank.com).
* **Các chủ đề dữ liệu thực tế đã crawl bao gồm:**
  * Lãi suất tiền gửi tiết kiệm, biểu phí tài khoản thanh toán và các loại thẻ.
  * Hướng dẫn giải quyết sự cố khẩn cấp (quên mã PIN, khóa/mở khóa thẻ, mất thẻ).
  * Quy trình và thủ tục đăng ký các dịch vụ ngân hàng số, vay vốn và mở thẻ tín dụng trực tuyến.
* **Chuẩn hóa dữ liệu:** Sau khi crawl từ website, dữ liệu được lọc bỏ nhiễu, làm sạch nội dung HTML và cấu trúc hóa dưới dạng JSON/CSV/XLSX để tối ưu hóa cho công cụ tìm kiếm TF-IDF và cơ chế RAG của AI Agent.

---

## 5. Kịch bản Lỗi nguy hiểm nhất & Giải pháp giảm thiểu (Most Dangerous Failure Mode)

* **Rủi ro lớn nhất:** AI bị ảo giác (hallucination) đưa ra thông tin sai lệch về lãi suất tiền gửi hoặc biểu phí (ví dụ báo miễn phí dịch vụ nhưng thực tế bị thu phí cao), gây khiếu nại và thiệt hại uy tín.
* **Cách khắc phục thực tế trên Prototype:**
  1. **Nhiệt độ sáng tạo (Temperature) = 0.2**: Hạn chế tính sáng tạo ngẫu nhiên của LLM.
  2. **RAG Cục bộ**: Bắt buộc AI chỉ lấy dữ liệu đã được định dạng sẵn từ tệp `tcb_faq.json`.
  3. **Hiển thị độ tin cậy và nguồn dẫn**: Dưới mỗi câu trả lời luôn có nhãn độ tin cậy kèm link đối chiếu tài liệu gốc của ngân hàng để khách hàng tự kiểm chứng.

---

## 6. Hướng dẫn Kiểm thử Prototype (Testing Guide)

Bạn có thể chạy thử nghiệm toàn bộ luồng trên local server của mình:
1. **Tra cứu thông tin (Happy Path):** Gõ *"Lãi suất tiết kiệm hiện nay là bao nhiêu?"* -> AI tự động chạy ReAct log, tìm kiếm FAQ và đưa ra câu trả lời chuẩn xác.
2. **Khóa thẻ khẩn cấp (Face ID Path):** Gõ *"Tôi cần khóa thẻ"* -> Nhấn *"Đồng ý"* -> Face ID quét lỗi (Lần 1) -> Nhấn *"Thử lại"* -> Quét thành công (Lần 2) -> Hiện thẻ đã khóa.
3. **Kết nối hỗ trợ viên (Busy Path):** Nhấp *"💬 Kết nối hỗ trợ viên"* (trong khung chat hoặc khi AI trả về độ tin cậy thấp) -> Mô phỏng tổng đài viên bận -> Nhấn thử lại lần 2 để kết nối thành công.
