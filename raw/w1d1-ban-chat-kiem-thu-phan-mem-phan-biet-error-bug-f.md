---
type: ai-export
tool: notebooklm
domain: qa-quality-engineering
track: core-trunk-hoc-phan-1
topic: Bản chất Kiểm thử Phần mềm, Phân biệt Error - Bug - Failure & 7 Nguyên lý Vàng
mode: core-trunk
level: foundation
exported: 2026-11-26
status: ingested
tags:
  - software-testing
  - istqb
  - 7-testing-principles
  - error-defect-failure
  - core-trunk
original_sources:
  - Introduction to Software Testing - GeeksforGeeks
  - Software testing - Wikipedia
  - Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB
---

# W1D1 — Bản chất Kiểm thử Phần mềm, Phân biệt Error – Defect/Bug – Failure & 7 Nguyên lý Vàng

## 1. Bản chất Kiểm thử & Phân biệt Error – Defect/Bug – Failure

### 1.1 Kiểm thử phần mềm (Software Testing) là gì?
* **Định nghĩa:** **Kiểm thử phần mềm** là quá trình đánh giá một ứng dụng phần mềm để kiểm tra xem **hành vi thực tế** của nó có khớp với **hành vi kỳ vọng** hay không, nhằm phát hiện khuyết tật và đảm bảo phần mềm hoạt động đúng như mục đích đề ra. Hoạt động này bao phủ cả khía cạnh **chức năng** (*functional* — phần mềm làm được gì) lẫn **phi chức năng** (*non-functional* — độ ổn định, bảo mật, hiệu năng...), có thể thực hiện thủ công (*manual*) hoặc bằng công cụ tự động (*automation*), và diễn ra xuyên suốt các giai đoạn của vòng đời phát triển phần mềm.
* **Ẩn dụ đời thường:** Kiểm thử giống như việc **nghiệm thu một ngôi nhà**: bạn không chỉ nhìn bản vẽ (kiểm tra tĩnh — *static testing*, rà soát tài liệu/mã nguồn), mà còn mở vòi nước xem có rò rỉ không, bật công tắc điện xem đèn có sáng không (kiểm tra động — *dynamic testing*, chạy trực tiếp phần mềm).
* **Vì sao nó tồn tại?** Phần mềm do con người làm ra nên khó tránh khỏi sai sót. Kiểm thử giúp **giảm thiểu rủi ro** khi phát hành sản phẩm có lỗi gây ảnh hưởng đến người dùng, dữ liệu hoặc hoạt động kinh doanh, đồng thời cung cấp thông tin **khách quan, độc lập** về chất lượng phần mềm và nguy cơ sự cố cho các bên liên quan.

### 1.2 Phân biệt Error – Defect/Bug – Failure (Chuẩn ISTQB)
Chuẩn **ISTQB CTFL v4.0** phân biệt rạch ròi 3 khái niệm này theo một chuỗi nhân quả:

* **Error (Mistake — Sai sót của con người):** Hành động sai sót do con người (lập trình viên, chuyên viên phân tích nghiệp vụ, hoặc người dùng) tạo ra dẫn đến lỗi trong sản phẩm. *(Ẩn dụ: Đầu bếp đọc nhầm công thức, cho nhầm muối thay vì đường vào nồi chè).*
* **Defect (Fault / Bug — Khuyết tật):** Khuyết tật tồn tại ngay bên trong tài liệu yêu cầu, bản thiết kế hoặc mã nguồn phần mềm do *Error* gây ra. Khi khuyết tật này khiến hành vi thực tế khác với yêu cầu kỳ vọng, ta thường gọi là *Defect/Bug*. *(Ẩn dụ: Hạt muối nằm sẵn trong nồi chè dù chưa ai múc ăn).*
* **Failure (Sự cố):** Sự sai lệch giữa **hành vi quan sát được** của phần mềm khi đang chạy thực tế (*runtime*) so với **hành vi mong đợi**. *(Ẩn dụ: Thực khách múc thìa chè lên ăn và nhăn mặt vì thấy mặn chát).*

```mermaid
flowchart TD
    A["1. Con người mắc sai sót<br/>Error (Mistake)"] --> B["2. Sinh ra khuyết tật ẩn<br/>Defect / Bug (trong code hoặc tài liệu)"]
    B --> C["3. Phần mềm chạy & bộc lộ<br/>Failure (Sự cố thực tế khi runtime)"]
```

> **Lưu ý quan trọng:** Không phải mọi *Defect* đều lập tức gây ra *Failure* (ví dụ: khuyết tật nằm trong đoạn mã không bao giờ được gọi tới — *dead code*). Tuy nhiên, một *Defect* hôm nay chưa gây sự cố có thể bùng phát thành *Failure* trong tương lai khi môi trường thay đổi (phần cứng mới, dữ liệu thay đổi hoặc tương tác với phần mềm khác), và **một *Defect* duy nhất có thể gây ra nhiều triệu chứng *Failure* khác nhau**.

| Tiêu chí | Error (Mistake) | Defect (Fault / Bug) | Failure |
| :--- | :--- | :--- | :--- |
| **Bản chất** | Hành động sai sót của con người | Khuyết tật nằm trong tài liệu, thiết kế hoặc mã nguồn | Sự sai lệch hành vi quan sát được khi chạy phần mềm |
| **Ai/Cái gì tạo ra?** | Con người (Dev, BA/Analyst, User) | Hệ quả của *Error* trong sản phẩm phần mềm | Hệ quả của *Defect* khi phần mềm được thực thi |
| **Khi nào thấy?** | Tại thời điểm con người thao tác/viết code/viết tài liệu | Khi rà soát tài liệu/code (Static) hoặc điều tra nguyên nhân | Khi chạy phần mềm (Dynamic) hoặc người dùng sử dụng |

**Ví dụ thực tế (Ứng dụng Ngân hàng trực tuyến):**
* **Error:** Khi viết code tính năng chuyển tiền, lập trình viên vô tình gõ nhầm dấu trừ (`-`) thành dấu cộng (`+`) ở dòng tính số dư người gửi, hoặc quên kiểm tra điều kiện số dư đủ trước khi chuyển.
* **Defect / Bug:** Trong mã nguồn tồn tại đoạn logic sai khiến số dư người gửi bị cộng thêm tiền (hoặc trừ âm) khi chuyển khoản.
* **Failure:** Khi Tester chạy **Test Case** chuyển 1.000.000đ, màn hình báo giao dịch thành công nhưng số dư người gửi lại tăng lên thay vì giảm đi. Tester ghi nhận sự cố này lên hệ thống quản lý lỗi như **Jira** để đội ngũ phát triển xử lý.

---

## 2. 7 Nguyên lý Kiểm thử Vàng — Nhóm 1 (Nguyên lý 1–4)

### 2.1 Nguyên lý 1: Kiểm thử chứng minh sự hiện diện của lỗi (*Testing shows presence of defects*)
* **Bản chất:** Kiểm thử có thể chứng minh phần mềm **có lỗi**, nhưng **không thể chứng minh phần mềm hoàn toàn không có lỗi**. Kiểm thử chỉ xác định được tính đúng đắn cho các kịch bản cụ thể đã chạy, chứ không thể đảm bảo đúng trong mọi tình huống.
* **Ẩn dụ:** Khám sức khỏe tổng quát có thể phát hiện ra bệnh nếu xét nghiệm dương tính, nhưng nếu các chỉ số bình thường, bác sĩ chỉ có thể kết luận *"hiện chưa phát hiện bất thường ở các hạng mục đã khám"*, chứ không thể khẳng định 100% cơ thể không có mầm bệnh nào.

### 2.2 Nguyên lý 2: Kiểm thử cạn kiệt là bất khả thi (*Exhaustive testing is impossible*)
* **Bản chất:** Kiểm thử **tất cả mọi tổ hợp đầu vào và điều kiện tiền đề** (*preconditions*) là bất khả thi, ngay cả với một sản phẩm đơn giản. Thay vào đó, ta buộc phải dựa vào **phân tích rủi ro và độ ưu tiên** để chọn lọc những gì cần test.
* **Ẩn dụ:** Một màn hình nhập liệu có nhiều trường thông tin, trạng thái hệ thống và trình duyệt khác nhau sẽ tạo ra số tổ hợp vô tận. Không thể thử từng hạt cát trên bãi biển để tìm kim cương — cần dùng bản đồ rủi ro để khoanh vùng nơi đáng nghi nhất.

### 2.3 Nguyên lý 3: Kiểm thử càng sớm càng tốt (*Early testing*)
* **Bản chất:** Đưa hoạt động kiểm thử vào càng sớm càng tốt trong vòng đời phát triển phần mềm giúp **tiết kiệm chi phí sửa lỗi gấp nhiều lần**. Cách tiếp cận hiện đại gọi là **Shift-left testing** — tích hợp kiểm thử sớm để phát hiện khuyết tật ngay ở giai đoạn ít tốn kém nhất. Các nghiên cứu thực nghiệm cho thấy *Shift-left testing* giúp giảm **40–60%** thời gian phát hiện lỗi và giảm **75–85%** chi phí loại bỏ lỗi so với việc dồn kiểm thử về cuối quy trình.
* **Ẩn dụ:** Sửa kích thước cửa trên bản vẽ giấy chỉ mất vài giây tẩy đi vẽ lại; đợi xây xong nhà mới đập tường sửa cửa sẽ tốn kém gấp bội.

### 2.4 Nguyên lý 4: Khiếm khuyết tập trung theo cụm (*Defect clustering*)
* **Bản chất:** Lỗi phần mềm không rải đều ngẫu nhiên mà thường **tập trung theo cụm** tại một số ít mô-đun hoặc tính năng nhất định, tuân theo **quy tắc Pareto 80/20** (khoảng 80% lỗi thường nằm ở 20% mô-đun phức tạp hoặc hay thay đổi).
* **Ẩn dụ:** Tai nạn hay kẹt xe thường tập trung vào một số nút giao thông trọng điểm phức tạp thay vì rải đều mọi con hẻm.

```mermaid
flowchart TD
    A["Không thể test 100% mọi thứ<br/>(Nguyên lý 1 & 2)"] --> B["Bắt đầu test ngay từ đầu<br/>(Nguyên lý 3: Early testing / Shift-left)"]
    B --> C["Phân tích Rủi ro & Độ ưu tiên<br/>(Nguyên lý 2)"]
    C --> D["Dồn lực vào cụm 20% hay lỗi<br/>(Nguyên lý 4: Defect clustering 80/20)"]
```

| Nguyên lý | Bản chất cốt lõi | Chiến lược hành động của Tester |
| :--- | :--- | :--- |
| **1. Chứng minh có lỗi** | Chỉ chứng minh được *có lỗi*, không chứng minh được *sạch lỗi* | Tập trung tìm rủi ro và khuyết tật thay vì cố tuyên bố "app 100% không bug" |
| **2. Cạn kiệt bất khả thi** | Không thể test hết mọi tổ hợp đầu vào & trạng thái | Phân tích rủi ro và sắp xếp độ ưu tiên cho các ca kiểm thử quan trọng |
| **3. Kiểm thử sớm** | Phát hiện lỗi sớm giúp giảm mạnh thời gian và chi phí sửa | Tham gia rà soát tài liệu yêu cầu, thiết kế ngay từ đầu (*Shift-left*) |
| **4. Cụm lỗi (80/20)** | Phần lớn lỗi dồn vào một số ít mô-đun trọng tâm | Khi một mô-đun phát sinh nhiều lỗi, cần tăng cường rà soát sâu hơn ở khu vực đó |

**Ví dụ thực tế:** Khi chuẩn bị ra mắt tính năng Chuyển tiền ngân hàng, Tester ưu tiên cao nhất cho luồng chuyển tiền chính xác, cập nhật số dư và xử lý giao dịch thất bại (Nguyên lý 2); rà soát logic kiểm tra số dư âm ngay từ lúc BA viết tài liệu (Nguyên lý 3); dồn thời gian đào sâu mô-đun *Tính phí giao dịch quốc tế* nếu thấy khu vực này liên tục phát sinh bug (Nguyên lý 4); và báo cáo theo phạm vi đã kiểm tra chứ không khẳng định hệ thống "0 lỗi" (Nguyên lý 1).

---

## 3. 7 Nguyên lý Kiểm thử Vàng — Nhóm 2 (Nguyên lý 5–7)

### 3.1 Nguyên lý 5: Nghịch lý thuốc trừ sâu (*Pesticide paradox*)
* **Bản chất:** Nếu chỉ **chạy đi chạy lại mãi một bộ test** (các ca kiểm thử cũ), chúng sẽ **không bắt thêm được lỗi mới**.
* **Ẩn dụ:** Phun mãi một loại thuốc trừ sâu trên cánh đồng: sâu bọ sống sót sẽ "kháng thuốc", phun tiếp loại thuốc cũ sẽ không diệt thêm được con nào mới.
* **Áp dụng:** Các bộ test cũ vẫn cần được giữ lại để **kiểm thử hồi quy (*regression testing*)** — đảm bảo tính năng cũ không bị hỏng sau khi sửa code. Tuy nhiên, để bắt được lỗi mới ở các tính năng bổ sung hoặc vùng thay đổi, bộ test phải được cập nhật và viết mới liên tục.

### 3.2 Nguyên lý 6: Kiểm thử phụ thuộc vào ngữ cảnh (*Testing is context dependent*)
* **Bản chất:** **Không có một công thức hay quy trình test duy nhất nào** áp dụng y hệt cho mọi loại phần mềm. Mỗi hệ thống có mức độ rủi ro và **mức dung thứ lỗi (*defect tolerance*)** khác nhau.
* **Ẩn dụ:** Không thể kiểm định máy bay chở khách bằng quy trình kiểm tra xe đạp đi chợ. Một trò chơi mô phỏng bay (*flight simulator video game*) có thể chấp nhận tỷ lệ lỗi cao hơn rất nhiều so với phần mềm điều khiển máy bay thực tế (*actual airplane*). Quy trình test cũng thay đổi tùy mô hình dự án (*Waterfall* hay *Agile*).

### 3.3 Nguyên lý 7: Ảo tưởng về sự vắng bóng của lỗi (*Absence-of-errors fallacy*)
* **Bản chất:** Nếu một phần mềm **chạy không có lỗi** nhưng lại **không đáp ứng đúng nhu cầu người dùng**, thì sản phẩm đó **vẫn thất bại**.
* **Ẩn dụ:** May một chiếc áo vest không một lỗi đường kim mũi chỉ, nhưng khách hàng lại cần áo mưa để đi bão — sản phẩm tuy "không có lỗi" nhưng hoàn toàn vô dụng.

```mermaid
flowchart TD
    A["Xác định ngữ cảnh & mức dung thứ lỗi<br/>(Nguyên lý 6: Context dependent)"] --> B["Kiểm tra đúng nhu cầu người dùng<br/>(Nguyên lý 7: Validation)"]
    B --> C["Làm mới & cập nhật bộ test liên tục<br/>(Nguyên lý 5: Tránh Pesticide paradox)"]
```

| Nguyên lý | Bản chất cốt lõi | Chiến lược hành động của Tester |
| :--- | :--- | :--- |
| **5. Nghịch lý thuốc trừ sâu** | Chạy mãi một bộ test cũ sẽ không tìm thêm được lỗi mới | Giữ bộ test cũ để kiểm thử hồi quy (*regression*), đồng thời liên tục viết thêm test case mới và kiểm thử khám phá |
| **6. Phụ thuộc ngữ cảnh** | Cách test thay đổi tùy bản chất hệ thống và mức độ chấp nhận lỗi | Điều chỉnh độ kỹ, công cụ và quy trình theo rủi ro thực tế của từng dự án |
| **7. Ảo tưởng vắng bóng lỗi** | Phần mềm sạch lỗi nhưng sai nhu cầu người dùng vẫn thất bại | Luôn đối chiếu lại giá trị thực tế với người dùng (*Validation*), không chỉ chăm chăm bắt lỗi kỹ thuật |

---

## 4. Áp dụng thực tiễn & Giao tiếp khách quan với Dev/PM

Trong thực tế dự án, kiểm thử là hoạt động điều tra sản phẩm để cung cấp **thông tin khách quan, độc lập** về chất lượng phần mềm và **rủi ro sự cố** cho các bên liên quan (*stakeholders*). Tester không đóng vai "người phán xét Dev" và cũng không ký cam đoan *"phần mềm 100% không có lỗi"*.

```mermaid
flowchart TD
    A["1. Đối chiếu chuẩn mực (Test Oracle)<br/>Tài liệu đặc tả / Hợp đồng / Kỳ vọng"] --> B["2. Ghi nhận bằng chứng rõ ràng<br/>Bước tái hiện / Video (Visual Testing) / Jira"]
    B --> C["3. Phân tích & Phân loại lỗi<br/>Dev + PM/Client: Sửa / Từ chối / Hoãn"]
    C --> D["4. Báo cáo chất lượng & Rủi ro<br/>Dữ liệu khách quan trước Release"]
```

| Tình huống | ❌ Cách giao tiếp dễ gây căng thẳng / sai nguyên lý | ✅ Cách giao tiếp khách quan theo chuẩn kiểm thử |
| :--- | :--- | :--- |
| **Khi báo Bug cho Dev** | *"Code tính năng này lỗi tùm lum, chẳng chạy được gì cả!"* | *"Theo tài liệu đặc tả, ở bước thanh toán kết quả kỳ vọng là X nhưng thực tế ra Y. Mình đã tạo ticket trên Jira kèm video quay lại các bước để bạn xem trực tiếp nguyên nhân."* |
| **Khi Dev bảo "Máy tôi chạy bình thường"** | *"Chắc chắn máy bạn có vấn đề, ở đây tôi thấy lỗi rõ ràng!"* | *"Đây là kết quả thực tế trên môi trường test. Mình gửi kèm bản ghi thao tác từ đầu đến lúc phát sinh sự cố để chúng ta đối chiếu lại dữ liệu và môi trường nhé."* |
| **Khi PM hỏi "App hết bug chưa, release được chưa?"** | *"Em test kỹ lắm rồi, đảm bảo 100% không còn lỗi đâu anh!"* | *"Bộ test ưu tiên theo rủi ro đã chạy xong và đạt các kịch bản chính. Tuy nhiên kiểm thử không thể chứng minh vắng bóng mọi lỗi; đây là báo cáo chi tiết phạm vi đã test và các rủi ro còn lại để team quyết định phát hành."* |

---

## 5. Sai lầm phổ biến (Pitfalls) & Cách phòng tránh

```mermaid
flowchart TD
    A["1. Phân tích Rủi ro & Độ ưu tiên<br/>(Tránh bẫy test dàn trải 100%)"] --> B["2. Tối ưu tổ hợp & Test sớm<br/>(Combinatorics + Shift-left)"]
    B --> C["3. Cập nhật Test + Khám phá<br/>(Regression + Exploratory Testing)"]
    C --> D["4. Đối chiếu nhu cầu thực tế<br/>(Validation cùng người dùng)"]
```

| Sai lầm phổ biến (Pitfall) | Hậu quả thực tế | Cách phòng tránh chuẩn QA |
| :--- | :--- | :--- |
| **1. Cố test hết 100% tổ hợp đầu vào** | Cháy tiến độ, mất sức vào các ca ít rủi ro trong khi lỗi ở điều kiện bất thường vẫn khó tìm | Áp dụng **phân tích rủi ro & độ ưu tiên**; dùng kỹ thuật tổ hợp (*combinatorics*) để tối đa độ phủ mà vẫn tối thiểu số lượng test |
| **2. Không cập nhật bộ test cũ** | Bộ test cũ chỉ bắt được lỗi hồi quy cũ, bỏ sót hoàn toàn lỗi mới phát sinh | Duy trì bộ test cũ cho *Regression Testing*, đồng thời viết mới kịch bản theo thay đổi và kết hợp **kiểm thử khám phá (*Exploratory testing*)** để săn lỗi nhanh |
| **3. Chỉ bám sát tài liệu, bỏ qua trải nghiệm thật** | Sản phẩm không có lỗi kỹ thuật nhưng khó dùng hoặc sai mục đích, người dùng từ chối | Kết hợp cả **Verification** (đúng đặc tả) lẫn **Validation** (đáp ứng nhu cầu khách hàng), chú ý các yếu tố phi chức năng như tính dễ dùng (*usability*) |

---

## 💡 Kiến thức Mở rộng & Lưu ý Thực tế

### 1. Kiểm thử Tĩnh vs. Kiểm thử Động (*Static vs. Dynamic Testing*)
* **Bản chất:** **Kiểm thử tĩnh (*Static testing*)** là việc rà soát mã nguồn và tài liệu liên quan (thông qua *reviews*, *walkthroughs*, *inspections*) hoặc để trình biên dịch/công cụ tự kiểm tra cú pháp và luồng dữ liệu mà không cần chạy chương trình. **Kiểm thử động (*Dynamic testing*)** diễn ra khi chạy trực tiếp phần mềm với các *test case* để đối chiếu kết quả thực tế với kỳ vọng. Kiểm thử tĩnh gắn với *verification*, còn kiểm thử động bao hàm cả *validation*.
* **Ví dụ minh họa:** Nhóm QA đọc rà soát tài liệu đặc tả (*Static testing*) để bắt lỗi logic ngay trên giấy; sau đó khi có bản dựng (*build*), Tester chạy thử từng hàm hoặc luồng nghiệp vụ bằng *stubs/drivers* hoặc *debugger* (*Dynamic testing*).

### 2. Verification vs. Validation (V&V)
* **Bản chất:** **Verification** trả lời câu hỏi: *"Chúng ta có đang xây dựng phần mềm đúng cách không?"* (*Have we built the software right?*) — sản phẩm của một giai đoạn có đáp ứng đúng thông số kỹ thuật và tài liệu đầu vào hay không. **Validation** trả lời câu hỏi: *"Chúng ta có đang xây dựng đúng thứ khách hàng cần không?"* (*Have we built the right software?*) — sản phẩm có thực sự giải quyết bài toán của người dùng hay không.
* **Ví dụ minh họa:** Mang tài liệu SRS ra trao đổi với các bên liên quan (*stakeholders*) hoặc dựng *prototype* cho khách hàng chạy thử lấy phản hồi là **Validation** cho SRS. Kiểm tra bản thiết kế kiến trúc bám sát SRS hay code bám sát bản thiết kế là **Verification**.

### 3. Các Cấp độ Kiểm thử & Tháp Kiểm thử (*Testing Levels & Test Pyramid*)
* **Bản chất:** Kiểm thử gồm các cấp độ theo phạm vi: **Unit testing** (kiểm tra từng đoạn mã cô lập); **Integration testing** (kiểm tra sự tương tác và trao đổi dữ liệu giữa các thành phần/dịch vụ); **System testing / End-to-End** (kiểm tra toàn bộ hệ thống hoàn chỉnh); và **Acceptance testing** (kiểm tra đáp ứng kỳ vọng khách hàng, gồm UAT, OAT, *Alpha testing* nội bộ và *Beta testing* cho người dùng bên ngoài). Khi tự động hóa, mô hình **Tháp kiểm thử (*Test Pyramid*)** gợi ý số lượng *unit test* nhiều nhất ở đáy, ít hơn là *integration test* ở giữa, và ít nhất là *end-to-end test* ở đỉnh.
* **Ví dụ minh họa:** Với tính năng chuyển khoản ngân hàng: kiểm tra hàm tính lãi suất là *Unit test*; kiểm tra dịch vụ chuyển tiền gọi sang dịch vụ gửi SMS OTP là *Integration test*; kiểm tra trọn vẹn luồng đăng nhập ➔ chuyển tiền ➔ trừ số dư là *System test*; cho khách hàng thật dùng thử trước ngày ra mắt là *Beta testing*.

### 4. Bộ Hiện vật & Công cụ Thực chiến của QA (*Test Artifacts & Tools*)
* **Bản chất:** QA tổ chức công việc dựa trên 3 hiện vật nền tảng: **Test Plan** (kế hoạch tổng thể: phạm vi, mục tiêu, nguồn lực, lịch trình, cách tiếp cận), **Test Case** (kịch bản chi tiết: điều kiện, dữ liệu đầu vào, các bước thao tác, kết quả kỳ vọng), và **Test Suite** (tập hợp các *test case* liên quan được gom nhóm). Công cụ hỗ trợ phổ biến gồm: **Jira** (quản lý lỗi và quy trình test), **Postman** (kiểm thử API), **Selenium / Playwright** (tự động hóa trình duyệt web), và **BrowserStack** (kiểm tra tương thích đa trình duyệt/thiết bị trên đám mây).
* **Ví dụ minh họa:** Test Lead lập *Test Plan* cho giỏ hàng; Tester viết 20 *Test Case* gom thành *Test Suite* "Giỏ hàng". Khi thấy lỗi không cập nhật tổng tiền, Tester log bug lên *Jira*, dùng *Postman* kiểm tra API, và dùng *BrowserStack* kiểm tra tương thích trên Safari và Chrome.

---

## 🃏 BỘ FLASHCARDS TỔNG HỢP

### Cấp 1 — Kiến thức Cốt lõi (Từ bài học)

#### 🌱 Foundation
**Q1:** Kiểm thử phần mềm (*Software Testing*) là gì và vì sao nó tồn tại?
> **A:** Là quá trình đánh giá xem hành vi thực tế của phần mềm có khớp với hành vi kỳ vọng hay không (cả chức năng lẫn phi chức năng). Nó tồn tại để phát hiện khuyết tật, giảm thiểu rủi ro khi phát hành và cung cấp thông tin khách quan về chất lượng phần mềm.

**Q2:** Phân biệt chuỗi nhân quả **Error – Defect/Bug – Failure** theo chuẩn ISTQB?
> **A:** **Error** là sai sót của con người (Dev gõ nhầm code, BA viết nhầm tài liệu) ➔ tạo ra **Defect/Bug** (khuyết tật ẩn trong tài liệu hoặc mã nguồn) ➔ khi chạy phần mềm thực tế mới bộc lộ thành **Failure** (sự cố quan sát được so với kỳ vọng).

**Q3:** Mọi *Defect* có luôn lập tức gây ra *Failure* không?
> **A:** Không. Một *Defect* nằm ở đoạn mã không bao giờ được gọi tới (*dead code*) sẽ chưa gây ra *Failure*, nhưng có thể bùng phát khi môi trường hoặc dữ liệu thay đổi; ngược lại, một *Defect* duy nhất có thể gây ra nhiều triệu chứng *Failure* khác nhau.

**Q4:** **Nguyên lý 1 & 2** nói gì về giới hạn của kiểm thử và cách giải quyết?
> **A:** Kiểm thử chỉ chứng minh được **sự hiện diện của lỗi** chứ không chứng minh phần mềm 100% sạch lỗi (Nguyên lý 1), và **kiểm thử cạn kiệt mọi tổ hợp là bất khả thi** (Nguyên lý 2). Giải pháp là phải dựa vào **phân tích rủi ro và độ ưu tiên** để chọn lọc ca kiểm thử quan trọng.

**Q5:** Tại sao cần **Kiểm thử sớm (Early testing / Shift-left)** và tập trung theo **Cụm lỗi (Defect clustering)**?
> **A:** Kiểm thử càng sớm càng giảm mạnh thời gian và chi phí sửa lỗi so với để đến cuối quy trình (Nguyên lý 3). Lỗi thường tập trung theo quy tắc 80/20 vào một số ít mô-đun phức tạp hoặc hay thay đổi (Nguyên lý 4), nên khi thấy một khu vực nhiều lỗi cần dồn lực rà soát sâu khu vực đó.

**Q6:** Tóm tắt nhanh ý nghĩa của **3 Nguyên lý cuối (5, 6, 7)**?
> **A:** **Nghịch lý thuốc trừ sâu (5):** Chạy mãi bộ test cũ sẽ không bắt được lỗi mới. **Phụ thuộc ngữ cảnh (6):** Cách test phải thay đổi tùy loại phần mềm và mức dung thứ lỗi. **Ảo tưởng vắng bóng lỗi (7):** Phần mềm không có lỗi kỹ thuật nhưng không đáp ứng đúng nhu cầu người dùng thì vẫn thất bại.

#### 💡 Practical
**Q7:** Khi PM hỏi *"App đã 100% hết bug để release chưa?"* hoặc khi báo lỗi cho Dev, Tester nên giao tiếp như thế nào?
> **A:** Không ký cam đoan "100% không có lỗi". Thay vào đó, cung cấp báo cáo khách quan về **phạm vi đã test theo rủi ro và các rủi ro còn tồn đọng** để team cùng quyết định; khi báo lỗi trên Jira, luôn đối chiếu chuẩn mực (*test oracle*) kèm bằng chứng trực quan (bước tái hiện, video) thay vì nhận xét cảm tính.

**Q8:** Làm sao để tránh 3 sai lầm phổ biến: *cố test 100%*, *lặp lại bộ test cũ*, và *chỉ bám tài liệu bỏ quên người dùng*?
> **A:** Áp dụng **phân tích rủi ro & kỹ thuật tổ hợp** thay vì test dàn trải; duy trì bộ test cũ cho *Regression* nhưng luôn **viết mới và kết hợp kiểm thử khám phá (*Exploratory testing*)**; và kết hợp cả **Verification** (đúng đặc tả) lẫn **Validation** (đúng nhu cầu thực tế của người dùng).

### Cấp 2 — Kiến thức Mở rộng (Từ tài liệu nguồn)

**Q9:** Điểm khác biệt cốt lõi giữa *Static Testing* và *Dynamic Testing* là gì?
> **A:** *Static testing* kiểm tra tài liệu và mã nguồn mà không chạy chương trình (như *review*, *walkthrough*, *inspection*, phân tích tĩnh), còn *Dynamic testing* bắt buộc phải chạy trực tiếp phần mềm với bộ *test case* để so sánh đầu ra thực tế với kỳ vọng.

**Q10:** Cặp câu hỏi kinh điển nào giúp phân biệt nhanh *Verification* và *Validation*?
> **A:** **Verification:** *"Have we built the software right?"* (Làm đúng theo đặc tả/yêu cầu kỹ thuật chưa?); **Validation:** *"Have we built the right software?"* (Làm đúng thứ khách hàng thực sự cần chưa?).

**Q11:** Theo mô hình *Test Pyramid*, tỷ lệ số lượng các bài test tự động nên phân bổ như thế nào giữa các cấp độ?
> **A:** Phần lớn là **Unit tests** (ở đáy tháp), tiếp theo là một tập hợp nhỏ hơn các **Integration tests** (ở giữa), và ít nhất là các bài **End-to-End (E2E) tests** (ở đỉnh).

**Q12:** Phân biệt nhanh vai trò của *Test Plan*, *Test Case* và *Test Suite*?
> **A:** **Test Plan** là tài liệu kế hoạch tổng thể (phạm vi, mục tiêu, nhân sự, lịch trình, hướng tiếp cận); **Test Case** là kịch bản chi tiết cho 1 chức năng (điều kiện, đầu vào, các bước, kết quả kỳ vọng); còn **Test Suite** là tập hợp nhiều *Test Case* liên quan được nhóm lại để thực thi có tổ chức.

---

## 🎒 DEEP-DIVE BACKLOG (ĐỂ DÀNH CHO TRACK SAU)
- [ ] **White-box Testing & Độ đo Statement/Branch Coverage:** Kiểm thử cấu trúc mã nguồn bên trong như *Statement coverage* và *Decision/Branch coverage* → **Track đích:** `Track 2 — Enterprise Automation` (Nguồn: *Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB / Software testing - Wikipedia*)

## NGUỒN TRÍCH DẪN (SOURCE MAPPING)
- **Định nghĩa kiểm thử, quy trình báo lỗi, Jira, Postman, Selenium, Playwright, BrowserStack, ví dụ Ngân hàng trực tuyến** ← *Introduction to Software Testing - GeeksforGeeks*
- **Chuỗi Error – Defect/Bug – Failure (ISTQB CTFL v4.0), 7 Nguyên lý Kiểm thử Vàng, số liệu Shift-left testing (40–60% thời gian, 75–85% chi phí)** ← *Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB*
- **Vai trò cung cấp thông tin khách quan, Test oracle, Visual testing, Defect analysis, Static vs. Dynamic testing, Verification vs. Validation, Testing Levels, Test Pyramid, Test Plan/Case/Suite, Combinatorics & Exploratory testing** ← *Software testing - Wikipedia*

## CHƯA CHẮC CHẮN / CẦN KIỂM CHỨNG (UNVERIFIED / GAP)
- [ ] Các chỉ số thực nghiệm về *Shift-left testing* (giảm 40–60% thời gian phát hiện lỗi và 75–85% chi phí loại bỏ lỗi) được trích từ tài liệu tổng hợp *Đúc kết 7 Nguyên lý Kiểm thử Vàng & Phân loại Lỗi ISTQB* — cần đối chiếu lại bài nghiên cứu gốc cụ thể tùy theo quy mô dự án thực tế khi áp dụng vào báo cáo quản trị.
- [ ] Phần kiểm thử hộp trắng (*White-box Testing*) và các độ đo phủ mã (*Statement/Branch Coverage*) chưa được đi sâu trong buổi học này và đã được chuyển sang `Track 2 — Enterprise Automation`.
