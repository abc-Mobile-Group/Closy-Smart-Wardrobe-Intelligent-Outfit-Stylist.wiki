# 👗 Closy — Smart Wardrobe & Intelligent Outfit Stylist

> **Môn học:** Phát triển Ứng dụng Di động – CO3043 (Trường Đại học Bách Khoa – ĐHQG TP.HCM)  
> **Giai đoạn:** Assignment 1 – Product Discovery & Foundation  
> **Tổ / Nhóm:** Tổ L01 – Nhóm L01 abc  
> **Thời gian:** Tháng 10/2026

---

## 👥 Thành viên nhóm

| STT | Họ và tên | MSSV | Vai trò |
| :-: | :--- | :---: | :--- |
| 1 | **Lê Thanh Huy** | 2311159 | Nhóm trưởng |
| 2 | **Nguyễn Bá Nam** | 2312167 | Thành viên |
| 3 | **Phan Trần Trung Nam** | 2312184 | Thành viên |
| 4 | **Lê Quốc Thái** | 2313097 | Thành viên |

---

## 📑 Mục lục Wiki

1. [Project Direction & Problem Definition](#1-project-direction--problem-definition)
2. [Mobile Product Rationale](#2-mobile-product-rationale)
3. [Critical Assumptions & Evidence Plan](#3-critical-assumptions--evidence-plan)
4. [User & Market Research Findings](#4-user--market-research-findings)
5. [Existing Solutions & Alternatives Analysis](#5-existing-solutions--alternatives-analysis)
6. [Evidence Evaluation & Product Decisions](#6-evidence-evaluation--product-decisions)
7. [Business Canvas](#7-business-canvas)
8. [MVP Scope & Prioritization](#8-mvp-scope--prioritization)
9. [User Stories](#9-user-stories)
10. [Critical User Flows](#10-critical-user-flows)
11. [Project Foundation & Traceability](#11-project-foundation--traceability)
12. [References & Project Entry Links](#12-references--project-entry-links)

---

## 1. Project Direction & Problem Definition

### 1.1. Vấn đề cần giải quyết
**Closy – Smart Wardrobe & Intelligent Outfit Stylist** hướng đến người trẻ 18–26 tuổi có nhiều quần áo nhưng khó chọn bộ phù hợp trước khi ra ngoài. Vấn đề cụ thể là khoảng cách giữa sở hữu trang phục và biết kết hợp những món đang có: không nhớ hết tủ đồ, thiếu ý tưởng phối màu và thiếu tự tin về mức độ phù hợp với hoạt động sắp tới. Closy giúp người dùng chọn bộ từ tủ cá nhân nhanh hơn và tận dụng đồ ít mặc.

Tình huống Closy tập trung giải quyết là người dùng thử nhiều bộ nhưng cuối cùng vẫn quay về vài lựa chọn quen thuộc. Hệ quả là mất thời gian chuẩn bị, muộn giờ, căng thẳng, bỏ quên đồ còn tốt và mua thêm dù chưa khai thác hết tủ hiện tại.

Định hướng sản phẩm được xây dựng từ ba nhu cầu:
* **Giảm thời gian lựa chọn**
* **Phối đồ phù hợp bối cảnh**
* **Tăng khả năng sử dụng lại trang phục**

### 1.2. Người dùng mục tiêu

| Khía cạnh | Chân dung người dùng mục tiêu |
| :--- | :--- |
| **Đối tượng** | Học sinh, sinh viên và người đi làm trẻ 18–26 tuổi; ưu tiên tiếp cận sinh viên và người mới đi làm có nhiều bối cảnh sinh hoạt khác nhau. |
| **Điều kiện liên quan** | Có smartphone, có nhiều trang phục để lựa chọn và từng gặp khó khăn khi phối lại đồ đang sở hữu. |
| **Mục tiêu** | Ăn mặc chỉn chu, hợp hoạt động và sở thích, đa dạng cách mặc mà không phải mua thêm ngay. |
| **Hành vi trong phạm vi nghiên cứu** | Lặp lại bộ an toàn, thử nhiều món trước gương hoặc tìm ảnh tham khảo trên mạng. |
| **Khó khăn trọng tâm** | Không nhớ hết đồ, khó áp dụng ảnh mẫu vào tủ thực tế, phân vân về màu sắc và bối cảnh. |
| **Động lực** | Tiết kiệm thời gian, tăng tự tin và tận dụng quần áo đã mua. |

### 1.3. Bối cảnh xuất hiện vấn đề
* **Bối cảnh chính:** Lúc người dùng chuẩn bị ra ngoài, đứng trước tủ hoặc gương và cần quyết định trang phục cho một hoạt động cụ thể (đi học, đi làm, cà phê, hẹn hò). Khi thời gian chuẩn bị ngắn, việc phải nhớ các món đang có, cân nhắc màu và thử nhiều cách phối làm quyết định trở nên khó khăn.
* **Bối cảnh bổ sung:** Lúc dọn tủ (gặp lại món lâu chưa mặc nhưng không biết ghép với gì) và trước khi mua đồ mới (cần đối chiếu món định mua với tủ ở nhà).

### 1.4. Cách người dùng hiện giải quyết vấn đề
* **Mặc lại vài bộ quen thuộc:** Quyết định nhanh và giảm lo ngại phối sai, nhưng giới hạn sự đa dạng và tiếp tục bỏ qua các món ít dùng.
* **Lấy đồ ra thử trực tiếp:** Kiểm tra được độ vừa, chất liệu và tổng thể trước gương, nhưng mất công thay đồ, sắp xếp lại tủ và nhớ các kết hợp đã thử.
* **Tìm ảnh mẫu trên mạng:** Có nhiều ý tưởng về màu sắc và phong cách, nhưng phải tự xác định món thay thế vì trang phục trong ảnh có thể khác đồ đang sở hữu.

### 1.5. Hướng giải pháp đề xuất
Chuỗi giá trị của Closy:
`Thêm món đang sở hữu` $\rightarrow$ `Chọn bối cảnh` $\rightarrow$ `Xem gợi ý` $\rightarrow$ `Điều chỉnh` $\rightarrow$ `Xác nhận mặc`

* **Số hóa tủ đồ:** Bằng ảnh chụp, ảnh trong thư viện hoặc mẫu Capsule Basics; xác nhận danh mục, màu và nhãn bối cảnh. Mẫu chỉ đại diện cho món người dùng thực sự sở hữu.
* **Gợi ý & Điều chỉnh:** Kết hợp quy tắc phối màu và nhãn (đi học, đi làm, đi chơi/hẹn hò) để đưa ra 2–3 bộ. Cho phép **khóa món yêu thích (Lock)** và đổi các món còn lại.
* **Lịch sử & Tận dụng đồ cũ:** Ghi nhận bộ đã mặc để xây lịch sử và hỗ trợ ưu tiên món lâu chưa dùng. Thời tiết là dữ liệu phụ trợ, không phải điều kiện bắt buộc để phối đồ.
* **Mục tiêu trải nghiệm:** Chốt được một bộ phù hợp trong **dưới 20 giây** kể từ khi chọn bối cảnh (với điều kiện tủ đã có đủ dữ liệu để phối).

---

## 2. Mobile Product Rationale

### 2.1. Tác vụ người dùng và bối cảnh thực hiện
Tác vụ chính là ghi nhận quần áo ở tủ vật lý và chọn nhanh bộ trước khi ra ngoài. Điện thoại có thể được mang đến tủ, đặt cạnh gương hoặc dùng ở cửa hàng; cùng một thiết bị vừa chụp món đồ vừa hiển thị lựa chọn. Giá trị của mobile nằm ở hỗ trợ ngay tại nơi quyết định mặc đồ xảy ra, giảm bước chuyển ảnh sang máy tính.

### 2.2. Năng lực di động và giá trị cho người dùng

| Năng lực | Giá trị gắn với tác vụ | Giới hạn và xử lý đề xuất |
| :--- | :--- | :--- |
| **Camera, thư viện ảnh** | Chụp món tại tủ hoặc nhập ảnh sản phẩm đã lưu; giảm chuyển ảnh giữa thiết bị. | Ánh sáng gây sai màu, tách nền có thể lỗi $\rightarrow$ Cho sửa ảnh, màu và nhãn. Có luồng nhập ảnh/mẫu khi từ chối quyền camera. |
| **Thiết bị cá nhân, lưu cục bộ** | Truy cập tủ và lịch sử cá nhân tại chỗ; dữ liệu đã nhập có thể dùng cho gợi ý theo quy tắc khi mất mạng. | Ảnh chiếm dung lượng $\rightarrow$ Cần nén và xuất/sao lưu. Thiết kế *local-first* ưu tiên dữ liệu trên thiết bị cho luồng cốt lõi. |
| **Cảm ứng** | Chọn bối cảnh, khóa món và đổi bộ bằng ít thao tác khi đứng trước gương. | Màn hình nhỏ khó xem nhiều món $\rightarrow$ Dùng bộ lọc và ít gợi ý. Canvas kéo-thả có mức ưu tiên sau luồng chọn và đổi món. |
| **Vị trí, thời tiết** | Hỗ trợ lựa chọn theo nóng, mưa ở khu vực chuẩn bị đi. | GPS không tự cung cấp dự báo; cần dịch vụ thời tiết và mạng $\rightarrow$ Cho chọn địa điểm thủ công, ghi độ mới dữ liệu và vẫn phối đồ khi thiếu dự báo. |
| **Thông báo, widget** | Nhắc hoặc xem lại bộ đã chuẩn bị trước giờ đi. | Có thể gây phiền $\rightarrow$ Thiết kế dưới dạng tùy chọn, cho tự bật và đặt giờ. |

### 2.3. Ràng buộc và rủi ro
* **Nhập liệu:** Số hóa cả tủ đòi hỏi thời gian. Luồng khởi tạo cho phép nhập dần 5–7 món thuộc các danh mục đủ để tạo bộ, sau đó bổ sung khi cần.
* **Hiệu năng, pin:** Tách nền trên máy có thể chậm ở thiết bị cấu hình thấp. Cần đo trên máy mục tiêu, báo tiến trình và cho lưu ảnh gốc khi xử lý lỗi.
* **Quyền riêng tư, mất dữ liệu:** Ảnh có thể chứa không gian sống; chỉ xin quyền lúc cần, cho xóa dữ liệu và giải thích nếu phải gửi ảnh ra dịch vụ ngoài.
* **Chất lượng gợi ý:** Ảnh không thể hiện đầy đủ độ vừa, cảm giác chất liệu. Cho sửa nhãn, từ chối gợi ý và tự chọn bộ cuối cùng.

### 2.4. Đánh giá các nền tảng thay thế
* **Web trên điện thoại / PWA:** Khả thi để thử luồng mà không cần cài qua cửa hàng, nhưng cần kiểm tra giới hạn lưu trữ, offline và tích hợp hệ điều hành.
* **Web / Desktop:** Thuận tiện chỉnh sửa hàng loạt trên màn hình lớn, nhưng bất tiện khi đứng trước tủ quần áo chuẩn bị ra ngoài. Có thể làm nền tảng bổ trợ về sau.
* **Album ảnh / Ghi chú:** Ít công khởi tạo nhưng việc lọc bối cảnh, kết hợp món và theo dõi lịch mặc hoàn toàn phụ thuộc thao tác thủ công.

### 2.5. Lý do lựa chọn ứng dụng di động
Ứng dụng di động tạo quy trình liền mạch giữa 3 bước tại chỗ: **Ghi nhận món ở tủ vật lý $\rightarrow$ Xem các kết hợp $\rightarrow$ Đối chiếu với trang phục thật trước gương**. Hiệu quả được đo qua tỷ lệ hoàn thành nhập đồ, thời gian chốt bộ và khả năng hoạt động khi mất mạng.

---

## 3. Critical Assumptions & Evidence Plan

### 3.1. Các giả định rủi ro

| ID | Giả định | Rủi ro | Cách kiểm chứng | Tiêu chí đạt |
| :-: | :--- | :-: | :--- | :--- |
| **A1** | Người dùng gặp khó khăn khi phối đồ từ tủ hiện có (mất thời gian, bí ý tưởng phối màu, khó chọn đồ hợp thời tiết/bối cảnh). | TB | Khảo sát định lượng (Google Forms) và phỏng vấn khám phá về tần suất gặp "nghịch lý tủ đồ" và khó khăn trước khi ra ngoài. | $\ge 60\%$ gặp vấn đề thường xuyên/thỉnh thoảng; $\ge 60\%$ xác nhận khó khăn về bối cảnh/thời tiết hoặc phối màu. |
| **A2** | Người dùng sẵn sàng số hóa tủ đồ nếu có công cụ giảm tải (chụp ảnh tự tách nền, ảnh màn hình TMĐT, kho mẫu Capsule Basics). | Cao | Khảo sát cách nạp 5–7 món đầu tiên "ít lười" nhất và Usability Testing đo thời gian nạp đồ thực tế qua 3 luồng. | $\ge 70\%$ hoàn thành nạp 5–7 món trong $< 2\text{--}3$ phút ($< 10\text{--}15\text{s}$/món); ít nhất 1 phương thức đạt tỷ lệ thành công $> 80\%$. |
| **A3** | Gợi ý cá nhân hóa (theo bánh xe màu, bối cảnh và thời tiết) hữu ích và đúng gu hơn cách chọn thủ công hiện tại. | Cao | Khảo sát tính năng giá trị nhất, sự phân hóa phong cách (Style) và Usability Testing chọn bộ đồ kết hợp Khóa/Đổi món. | $\ge 70\%$ chốt được bộ đồ ưng ý trong $< 20$ giây từ khi chọn bối cảnh; tỷ lệ phải sửa nhãn màu thủ công thấp. |
| **A4** | Người dùng duy trì cập nhật dữ liệu trang phục (bấm "Xác nhận mặc", lên lịch) và tận dụng đồ lâu chưa mặc. | TB | Khảo sát mức độ quan tâm quản lý tủ đồ (thang 1–5), nhu cầu "hồi sinh đồ cũ" và theo dõi hành vi sau 7 ngày dùng thử. | Điểm quan tâm trung bình $\ge 3.5/5.0$; người dùng chấp nhận cơ chế xác nhận mặc và tự nạp thêm đồ sau 7 ngày. |

### 3.2. Kế hoạch kiểm chứng

| Phương pháp | Đối tượng / Cỡ mẫu | Thời điểm | Bằng chứng đầu ra |
| :--- | :--- | :---: | :--- |
| **Phỏng vấn khám phá** | 5–7 sinh viên và người đi làm trẻ (18–26 tuổi) có nhiều quần áo, thường xuyên đi học, đi làm, đi chơi. | 05/10/2026 – 08/10/2026 | Ghi chú, trích dẫn thực tế về "nghịch lý tủ đồ", các chủ đề lặp lại. |
| **Khảo sát (Survey)** | 17 học sinh/sinh viên tham gia (13 người gặp vấn đề thường xuyên/thỉnh thoảng; 12 người trả lời đầy đủ câu cốt lõi; 4 người chọn "Hiếm khi / Chưa bao giờ" nên dừng sớm). | 08/10/2026 – 13/10/2026 | Kết quả tổng hợp định lượng (tần suất, khó khăn, cách nhập đồ, tính năng ưu tiên, rào cản từ chối app) và giới hạn mẫu ($n = 12$). |
| **Usability Testing** | 10–15 sinh viên/người trẻ (mở rộng 15–20 người khi kiểm thử đối chứng 3 luồng nạp đồ A/B/C) có gu ăn mặc đa dạng. | Tuần 3–4 (Giai đoạn Prototype) | Tỷ lệ hoàn thành nạp $\ge 5$ món dưới 2 phút ($< 10\text{s}$/món), thời gian chốt bộ ($< 20\text{s}$), điểm vướng mắc và quan sát. |

---

## 4. User & Market Research Findings

### 4.1. Kết quả nghiên cứu người dùng

| Phát hiện | Bằng chứng | Hàm ý sản phẩm |
| :--- | :--- | :--- |
| **1. "Nghịch lý tủ đồ" xảy ra phổ biến; người dùng quan tâm quản lý tủ đồ nhưng app phải dễ dùng.** | Khảo sát ($N=17$): $13/17$ ($76.5\%$) gặp tình trạng "tủ đầy nhưng không biết mặc gì" ($7/17$ [$41.2\%$] Thường xuyên, $6/17$ [$35.3\%$] Thỉnh thoảng). Điểm quan tâm quản lý tủ đồ trung bình $3.83/5.0$ ($8/12$ chấm 4–5 điểm). $12/12$ sẵn lòng dùng app ($6/12$ "Chắc chắn có", $6/12$ "Có thể, nếu dễ sử dụng"). | Nhu cầu là có thật nhưng tỷ lệ giữ chân phụ thuộc vào tính đơn giản. Cần tối ưu luồng cốt lõi ngắn gọn, ít thao tác nhất. |
| **2. Công sức nhập liệu là rào cản lớn, nhưng người dùng thích chụp ảnh thật tự tách nền nhất.** | $5/12$ ($41.7\%$) từ chối app nếu mất nhiều thời gian nhập đồ lúc đầu; góp ý mở nêu: *"hỗ trợ input áo quần từ đầu nhanh chóng"*. Để nạp 5–7 món đầu tiên: $8/12$ ($66.7\%$) chọn chụp ảnh đồ thật (tự tách nền), $2/12$ ($16.7\%$) chọn tải screenshot Shopee/TikTok/IG, $2/12$ ($16.7\%$) chọn kho mẫu. | Thiết kế Onboarding 3 tùy chọn, tập trung làm mượt luồng chụp ảnh liên tiếp tích hợp AI tách nền; hạ ngưỡng khởi tạo xuống 5–7 món. |
| **3. Khó khăn lớn nhất là mặc hợp thời tiết/bối cảnh và phối màu; tính năng kỳ vọng nhất là Bánh xe màu.** | Khó khăn lớn nhất ($n=12$): mặc sao cho hợp thời tiết/bối cảnh ($5/12$, $41.7\%$), không biết phối màu ($3/12$, $25.0\%$), quên đồ trong tủ ($3/12$, $25.0\%$), đồ nhàu/chưa giặt ($1/12$, $8.3\%$). Tính năng giá trị nhất: gợi ý theo bánh xe màu dẫn đầu ($7/12$, $58.3\%$), xếp trên lên lịch cả tuần ($2/12$), hồi sinh đồ cũ ($2/12$) và thời tiết ($1/12$). | Đặt **Color Harmony Engine** kết hợp lọc bối cảnh nhanh (Đi học, Đi làm, Đi chơi) và thời tiết làm trụ cột MVP. Giữ "Hồi sinh đồ cũ" và "Lịch mặc" ở mức bổ trợ. |
| **4. Sợ gợi ý "lệch gu thẩm mỹ" là rào cản số 1; sở thích phong cách phân hóa rất mạnh.** | $6/12$ ($50.0\%$) từ chối app vì sợ gợi ý không đúng gu. Ưu tiên khi mặc ($n=13$): sự thoải mái ($5/13$), phong cách cá nhân ($3/13$), xu hướng ($3/13$), hợp hoàn cảnh ($2/13$). Phong cách: Minimalism có $9/11$ ($81.8\%$) Rất thích; Vintage $5/11$ Rất thích; riêng Streetwear có $4/12$ ($33.3\%$) Không thích. | Cho chọn preset phong cách khi Onboarding; cung cấp nút **Khóa món (Lock)** để đổi phần còn lại và nút Like/Dislike để học gu cá nhân. |
| **5. Yêu cầu ứng dụng nhẹ, bảo mật ảnh cá nhân và một số đề xuất mở rộng.** | $1/12$ ($8.3\%$) ngại tốn dung lượng máy. Góp ý mở (8 phản hồi): mong app *"Nhẹ"*, *"đề xuất phù hợp tình huống là đủ"*, *"Tránh lộ thông tin/quần áo cá nhân"*, kết nối Google Calendar ($1/12$), thử đồ với avatar ($1/12$), gợi ý theo số đo/kiểu tóc ($1/12$). | Nén ảnh tự động, lưu trữ local-first kết hợp Cloud và minh bạch quyền riêng tư. Đưa Avatar 3D, số đo, Google Calendar vào Backlog. |

### 4.2. Kết quả Usability Testing (Pilot Walkthrough)

| Nhiệm vụ | Trạng thái | Điểm vướng ghi nhận | Mức độ / Trích dẫn |
| :--- | :---: | :--- | :--- |
| **UT01:** Nạp 5–7 món đầu tiên qua 3 nguồn (Chụp ảnh / Ảnh TMĐT / Kho mẫu) trong $< 2$ phút. | Đang kiểm chứng (Pilot) | Ánh sáng phòng yếu dễ làm lệch màu tự nhận diện khiến phải sửa nhãn tay; chuyển app lấy ảnh TMĐT tốn thao tác. | **Cao.** $41.7\%$ ($5/12$) từ chối app nếu nhập đồ mất thời gian; kỳ vọng *"hỗ trợ input áo quần từ đầu nhanh chóng"*. |
| **UT02:** Chọn bối cảnh (Đi học/Đi làm/Đi chơi) và nhận 2–3 bộ gợi ý trong $< 20$ giây. | Đang kiểm chứng (Pilot) | Người dùng muốn thao tác ít bước và hiểu rõ lý do vì sao các món đồ được ghép với nhau. | **Trung bình.** Trích dẫn: *"Vẫn ưu tiên nhất là tính tiện lợi"*, *"đề xuất trang phục phù hợp tình huống là đủ"*. |
| **UT03:** Khóa 1 món yêu thích (Lock), đổi các món còn lại và bấm "Xác nhận mặc". | Đang kiểm chứng (Pilot) | Kéo thả nhiều lớp trên màn hình nhỏ dễ rối khi đang vội; bấm Khóa món và Đổi nhanh trực quan hơn. | **Thấp – TB.** Giải quyết nỗi sợ *"gợi ý không đúng gu thẩm mỹ"* ($6/12$, $50.0\%$) bằng cách giữ quyền kiểm soát món chính. |

> **Ghi chú thực hiện:** Khảo sát định lượng thực hiện trực tuyến từ 08/10/2026 đến 13/10/2026 với 17 học sinh/sinh viên. Các điểm vướng ở bảng Usability Testing được ghi nhận qua bước chạy thử nghiệm sơ bộ (Pilot Walkthrough) trên luồng thiết kế và sẽ được đo lường định lượng chính thức trên 10–15 người dùng khi hoàn thiện Prototype.

---

## 5. Existing Solutions & Alternatives Analysis

### 5.1. Bảng so sánh tổng quan các giải pháp hiện có

| Giải pháp | Đối tượng & Điểm mạnh | Giới hạn chính | Hàm ý thiết kế cho Closy |
| :--- | :--- | :--- | :--- |
| **Acloset** | Quản lý trang phục, tách nền, nhận diện thuộc tính, gợi ý theo thời tiết/dịp. Có *Style with an Item* giữ món đã chọn. | Gợi ý phụ thuộc nhiều vào số lượng, cơ cấu món và độ chính xác thuộc tính nhập ban đầu. | Hướng dẫn bổ sung danh mục còn thiếu; cho sửa nhãn dễ dàng; tối ưu tốc độ chọn đồ đi học/đi làm và giải thích lý do gợi ý. |
| **Indyx** | Tách nền ảnh, tạo bộ, lịch mặc, thống kê *cost-per-wear* và dịch vụ thuê stylist thật. | Mất khoảng ~2 phút nhập/món khi đã quen; tư vấn stylist thiên về chuyên sâu hơn là quyết định nhanh mỗi sáng. | Giảm thao tác khởi tạo bằng ảnh có sẵn và Capsule Basics; cho phép nhập dần 5–7 món rồi nhận gợi ý ngay. |
| **Whering** | Thêm đồ từ ảnh chụp, cơ sở dữ liệu hoặc web bán lẻ; có tính năng khám phá, mạng xã hội, *Dress Me*. | Nhiều tính năng khám phá/xã hội dễ làm loãng luồng; vẫn phải tự tổ chức dữ liệu cá nhân. | Giữ phạm vi tập trung: `Nhập món` $\rightarrow$ `Chọn bối cảnh` $\rightarrow$ `Chốt bộ` trong một luồng ngắn, ít thao tác. |
| **Stylebook** | Phối trực quan trên canvas, *Outfit Shuffle* (sinh ngẫu nhiên), lịch mặc, danh sách hành lý. | *Outfit Shuffle* ghép ngẫu nhiên theo danh mục, chưa đánh giá sâu độ hợp hoàn cảnh và quy tắc màu. | Kết hợp nhãn hoạt động với quy tắc bánh xe màu (Color Harmony) và hiển thị lý do gợi ý ngắn gọn. |
| **Quy trình thủ công** *(Thử trước gương / Lưu ảnh)* | Không tốn công nhập tủ đồ số; cảm nhận ngay độ vừa và chất liệu thật. | Phụ thuộc trí nhớ; tốn công thay đồ, dọn tủ; ảnh mẫu trên mạng không tự khớp với đồ đang có. | Liên kết dữ liệu từng món với bối cảnh và lịch sử mặc trong khi giữ chi phí khởi tạo ở mức tối thiểu. |

### 5.2. Khoảng trống sản phẩm & Hướng khác biệt khả thi của Closy
Khoảng trống mà Closy lựa chọn là **giảm khoảng cách từ lúc bắt đầu nhập tủ đến khi có bộ đầu tiên đủ phù hợp để mặc**, sau đó hỗ trợ chọn nhanh trong các bối cảnh đi học, đi làm và gặp gỡ.

**3 hướng thiết kế cốt lõi:**
1. **Khởi tạo tủ nhỏ nhưng đủ phối:** Nhập dần 5–7 món bằng camera, thư viện ảnh hoặc Capsule Basics, đồng thời báo danh mục còn thiếu.
2. **Chọn bộ theo hoạt động với lý do rõ ràng:** Dùng nhãn đi học, đi làm, đi chơi/hẹn hò kết hợp quy tắc phối màu; trình bày ít gợi ý (2–3 bộ) kèm giải thích ngắn. Hỗ trợ **Khóa món (Lock) & Đổi nhanh (Swap)**.
3. **Đưa đồ ít mặc trở lại lựa chọn hằng ngày:** Liên kết lịch sử bấm "Xác nhận mặc" với trọng số ưu tiên món lâu chưa dùng (khi vẫn đảm bảo hợp màu và bối cảnh). Ưu tiên kiến trúc *local-first*.

---

## 6. Evidence Evaluation & Product Decisions

### 6.1. Đánh giá Keep / Revise / Kill

| Giả thuyết / Tính năng | Quyết định | Bằng chứng | Lý do | Bước tiếp theo |
| :--- | :---: | :--- | :--- | :--- |
| **1. Động cơ phối màu (Color Harmony) kết hợp lọc bối cảnh và thời tiết** | 🟢 **Keep** | Khảo sát ($n=12$): $7/12$ ($58.3\%$) chọn phối đồ theo bánh xe màu là giá trị nhất; $5/12$ ($41.7\%$) khó chọn đồ hợp thời tiết/bối cảnh; $3/12$ ($25.0\%$) không biết phối màu. | Giải quyết trực tiếp nỗi đau lớn nhất của người dùng và tạo giá trị cốt lõi cho MVP. | Xây dựng thuật toán phối màu Rule-based (Đơn sắc, Tương phản, Tương đồng, Trung tính) và lọc theo bối cảnh + thời tiết GPS. |
| **2. Luồng Onboarding nhập liệu tủ đồ ban đầu** | 🟡 **Revise** | Khảo sát: $8/12$ ($66.7\%$) chọn chụp ảnh thật tách nền, $2/12$ chọn screenshot TMĐT, $2/12$ chọn kho mẫu; nhưng $5/12$ ($41.7\%$) từ chối app nếu nhập đồ mất thời gian. | Nếu bắt nhập cả tủ đồ hoặc chỉ hỗ trợ nhập thủ công, rào cản thời gian sẽ khiến gần một nửa người dùng bỏ cuộc ngay phiên đầu. | Rút gọn ngưỡng kích hoạt xuống 5–7 món; triển khai cả 3 nguồn nạp, ưu tiên tối ưu tốc độ chụp ảnh tự tách nền AI. |
| **3. Cá nhân hóa phong cách & Cơ chế Khóa/Đổi món (Lock & Swap)** | 🟡 **Revise** | Khảo sát: $6/12$ ($50.0\%$) sợ gợi ý lệch gu thẩm mỹ; $5/13$ ưu tiên sự thoải mái, $3/13$ ưu tiên phong cách cá nhân. Sở thích phân hóa: Minimalism $9/11$ rất thích, Streetwear $4/12$ không thích. | Gợi ý tự động một chiều dễ lệch gu cá nhân và độ thoải mái mong muốn, làm mất niềm tin vào ứng dụng. | Cho chọn preset phong cách khi Onboarding; thêm nút Khóa món (Lock) để đổi phần còn lại và nút Like/Dislike. |
| **4. Tính năng "Hồi sinh đồ lâu chưa mặc" & Lịch trang phục (Calendar)** | 🟡 **Revise** | Khảo sát: $3/12$ ($25.0\%$) quên đồ trong tủ; nhưng "hồi sinh đồ lâu chưa mặc" và "lên lịch cả tuần" mỗi tính năng chỉ được $2/12$ ($16.7\%$) chọn là giá trị nhất. | Người dùng ưu tiên chọn nhanh bộ đồ đẹp, hợp hoàn cảnh trong ngày trước khi quan tâm đến việc giải cứu đồ cũ hay lên lịch tuần. | Giữ ở mức tính năng bổ trợ: lưu lịch sử khi bấm "Xác nhận mặc" và chỉ cộng điểm ưu tiên cho món lâu chưa mặc khi đã đạt màu sắc, bối cảnh. |
| **5. Lưu trữ ảnh nhẹ, Local-first & Bảo mật quyền riêng tư** | 🟡 **Revise** | Khảo sát: $1/12$ ($8.3\%$) từ chối vì tốn dung lượng máy; góp ý mở yêu cầu app *"Nhẹ"* và *"Tránh bị lộ thông tin cá nhân và quần áo cá nhân"*. | Ảnh quần áo tách nền nếu không nén sẽ gây nặng máy và tạo tâm lý e ngại về quyền riêng tư. | Tự động nén ảnh khi lưu, ưu tiên xử lý cục bộ (local-first) kết hợp Cloud tối ưu, thông báo rõ quyền riêng tư ngay khi mở app. |
| **6. Thử đồ với Avatar 3D, Gợi ý theo số đo/kiểu tóc & Google Calendar** | 🔴 **Kill** *(khỏi MVP)* | Khảo sát (góp ý mở): thử đồ với avatar ($1/12$), gợi ý theo chiều cao/cân nặng/kiểu tóc ($1/12$), kết nối Google Calendar ($1/12$). Chưa đủ đại diện số đông. | Tốn tài nguyên xử lý (GPU cho Avatar 3D), tăng độ phức tạp nhập liệu và làm loãng mục tiêu chốt đồ dưới 20 giây của MVP. | Loại bỏ Avatar 3D và số đo cơ thể khỏi MVP học kỳ; đưa ý tưởng kết nối Google Calendar vào Backlog để kiểm chứng thêm. |

---

## 7. Business Canvas

### 7.1. Business Model Canvas – 3x3

| Khối | Nội dung chi tiết |
| :--- | :--- |
| **1. PROBLEM (Idea)** | • **Nghịch lý tủ đồ (Wardrobe Paradox):** Nhiều quần áo nhưng "không có gì để mặc", tốn nhiều thời gian chọn đồ.<br>• **"Bẫy" mua sắm cảm tính:** Không nắm quy tắc phối màu.<br>• **Hiệu ứng đồ cũ "lãng quên":** Rất nhiều quần áo chìm dưới đáy tủ. |
| **2. SOLUTION (Idea)** | • **Đồng bộ phối màu tự động (Color Harmony Engine)** và gợi ý theo bối cảnh.<br>• **Thuật toán hồi sinh tủ quần áo.**<br>• **Onboarding "lười nhập liệu":** Nạp nhanh quần áo qua chụp ảnh, album, ảnh màn hình TMĐT (auto-crop) và kho mẫu. |
| **3. VALUE (Idea)** | • Gợi ý tức thì set đồ chuẩn màu, đúng bối cảnh.<br>• Giúp người dùng mặc đẹp, tự tin mà không tốn công suy nghĩ hay mua sắm lãng phí.<br>• Tối đa hóa giá trị tủ đồ cũ. |
| **4. ADVANTAGE (Sell)** | • Thuật toán phối màu tự động và cá nhân hóa theo phong cách thời trang cá nhân.<br>• Rào cản nhập liệu cực thấp nhờ AI (Background Removal) và Capsule mẫu.<br>• Tối ưu hóa điều kiện thực tế (thời tiết, bản địa, bối cảnh, ưu tiên đồ cũ). |
| **5. CUSTOMER / USER (Sell)** | • Học sinh, sinh viên và người đi làm trẻ tuổi (18–26 tuổi).<br>• Người sở hữu nhiều quần áo, muốn ăn mặc có gu.<br>• Người bận rộn muốn tiết kiệm thời gian chuẩn bị trang phục. |
| **6. METRICS (Sell)** | • Tỷ lệ Onboarding thành công.<br>• Lượt tải app và tỷ lệ người dùng hoạt động (DAU/MAU).<br>• Số lượt bấm "Xác nhận mặc" (chốt set đồ).<br>• Tỷ lệ giữ chân người dùng (Retention Rate). |
| **7. CHANNELS (Business Model)** | • Các cộng đồng sinh viên, hội nhóm Gen Z trên mạng xã hội.<br>• Micro-influencers (Review/Styling) trên TikTok và Instagram.<br>• Tối ưu hóa cửa hàng ứng dụng (ASO). |
| **8. COSTS (Business Model)** | • Chi phí lưu trữ Cloud (ảnh đồ, cơ sở dữ liệu tủ đồ).<br>• Chi phí API bên thứ ba (dự báo thời tiết, tự động gỡ nền ảnh).<br>• Chi phí thiết kế UI/UX và phát triển ứng dụng.<br>• Chi phí Marketing và vận hành hệ thống. |
| **9. REVENUE (Business Model)** | • **Gói Premium (Freemium):** Mở rộng dung lượng tủ đồ số, thêm các tag bối cảnh nâng cao.<br>• **Affiliate Marketing:** Gợi ý mua thêm phụ kiện từ sàn TMĐT.<br>• **Quảng cáo** và hợp tác thương hiệu thời trang nội địa. |

### 7.2. Giả định cần kiểm chứng trên Canvas
* **Khối có độ bất định cao nhất:** `Solution` (Onboarding "lười nhập liệu"), đo bằng chỉ số `Tỷ lệ Onboarding thành công` trong khối `Metrics`.
* **Giả định:** Người dùng sẵn sàng nạp đủ số món đồ tối thiểu để app gợi ý được set đầu tiên nếu có công cụ hỗ trợ tự động.
* **Cách kiểm chứng:** Usability testing với 15–20 người thuộc nhóm sinh viên và người đi làm trẻ, đo riêng từng phương thức nạp (chụp ảnh, tải từ album/sàn TMĐT, chọn kho đồ mẫu).
* **Tiêu chí đạt:** Ít nhất $70\%$ người tham gia hoàn thành onboarding trong dưới 3 phút và ít nhất một phương thức đạt tỷ lệ thành công trên $80\%$.

---

## 8. MVP Scope & Prioritization

*(Phần này đã được hoàn thiện dựa trên quyết định ở Mục 6 và Traceability ở Mục 11)*

### 8.1. Phạm vi MVP (MoSCoW Prioritization)

| Tính năng | Ưu tiên | Giá trị / Bằng chứng | Tiêu chí hoàn tất (Definition of Done) |
| :--- | :---: | :--- | :--- |
| **Onboarding nạp nhanh tủ đồ (5–7 món)** qua Camera tách nền, ảnh thư viện/TMĐT và kho mẫu Capsule Basics | **Must** | Giải quyết rào cản $41.7\%$ từ chối app vì ngại nhập lâu; $66.7\%$ thích chụp ảnh tự tách nền (T01). | Người dùng nạp thành công $\ge 5$ món đủ danh mục (Áo, Quần/Váy, Giày) trong $< 2\text{--}3$ phút; tự động tách nền và nhận diện nhãn màu cơ bản. |
| **Color Harmony Engine & Lọc bối cảnh** (Đi học, Đi làm, Đi chơi/Hẹn hò) | **Must** | $58.3\%$ chọn bánh xe màu là tính năng giá trị nhất; $41.7\%$ gặp khó khăn chọn đồ hợp bối cảnh (T02, T04). | Sinh ra 2–3 bộ trang phục hợp quy tắc màu (Đơn sắc, Tương đồng, Tương phản, Trung tính) và đúng nhãn bối cảnh trong $< 20\text{s}$ kèm giải thích ngắn. |
| **Khóa món yêu thích (Lock) & Đổi nhanh (Swap) + Xác nhận mặc** | **Must** | $50.0\%$ sợ gợi ý lệch gu cá nhân; cần giữ quyền kiểm soát món đồ chính (T05). | Cho phép khóa 1 món đồ trên màn hình gợi ý và bấm đổi các món còn lại tức thì; nút "Xác nhận mặc" lưu bộ đồ vào lịch sử. |
| **Tích hợp Thời tiết theo vị trí (GPS / Thủ công)** | **Should** | Hỗ trợ chọn đồ theo nhiệt độ/mưa thực tế ($41.7\%$ khó chọn đồ hợp thời tiết/bối cảnh - T04). | Hiển thị nhiệt độ/thời tiết hiện tại để lọc trang phục; hoạt động bình thường với dữ liệu mặc định nếu người dùng từ chối quyền GPS hoặc mất mạng. |
| **Hồi sinh đồ lâu chưa mặc (Revive Forgotten Items)** | **Could** | $25.0\%$ quên đồ trong tủ, nhưng chỉ $16.7\%$ coi là tính năng quan trọng nhất (T03). | Ghi nhận số ngày chưa mặc dựa trên lịch sử "Xác nhận mặc" và cộng điểm ưu tiên nhẹ khi gợi ý (sau khi đã thỏa mãn điều kiện màu sắc và bối cảnh). |
| **Thử đồ với Avatar 3D, gợi ý theo số đo/kiểu tóc & đồng bộ Google Calendar** | **Won't** | Chỉ $1/12$ người dùng đề cập mỗi ý trong câu hỏi mở; tốn tài nguyên xử lý và làm chậm luồng cốt lõi (T07). | Đưa vào Product Backlog cho các giai đoạn sau, không triển khai trong phạm vi MVP học kỳ. |

### 8.2. Ma trận Impact–Effort

| | Effort thấp | Effort cao |
| :--- | :--- | :--- |
| **Impact cao** | **Ưu tiên / Làm nhanh (Quick Wins):**<br>• Lọc nhanh theo nhãn bối cảnh (Đi học, Đi làm, Đi chơi).<br>• Cơ chế Khóa món (Lock) & Đổi nhanh (Swap).<br>• Kho mẫu Capsule Basics & chọn preset phong cách ban đầu. | **Cân nhắc đầu tư (Major Projects):**<br>• Luồng chụp ảnh liên tiếp tích hợp AI tự động tách nền & nhận diện màu.<br>• Thuật toán phối màu Rule-based (Color Harmony Engine).<br>• Kiến trúc lưu trữ Local-first & tự động nén ảnh. |
| **Impact thấp** | **Nếu phù hợp nguồn lực (Fill-ins):**<br>• Bộ đếm số ngày chưa mặc & ưu tiên "Hồi sinh đồ cũ".<br>• Nút phản hồi Like / Dislike cho từng bộ gợi ý.<br>• Lọc phụ trợ theo thời tiết (GPS). | **Để sau / Loại bỏ (Thankless Tasks):**<br>• Thử đồ trực quan trên Avatar 3D.<br>• Gợi ý trang phục theo số đo cơ thể và kiểu tóc.<br>• Đồng bộ lịch trình tự động với Google Calendar. |

---

## 9. User Stories

### 9.1. Danh sách User Stories cốt lõi

| ID | User Story (As a... I want... so that...) | Acceptance Criteria (Tiêu chí chấp nhận) | Ưu tiên |
| :-: | :--- | :--- | :---: |
| **US01** | **As a** người dùng mới ngại tốn thời gian nhập liệu,<br>**I want** nạp nhanh 5–7 món đồ đầu tiên bằng cách chụp ảnh tự tách nền, tải ảnh sẵn có hoặc chọn từ kho mẫu Capsule Basics,<br>**so that** tôi sớm có tủ đồ số đủ dùng để nhận gợi ý đầu tiên mà không bị nản. | • Cho phép chọn 1 trong 3 nguồn nạp (Camera, Thư viện ảnh, Capsule Basics).<br>• Ảnh chụp/tải lên được tự động tách nền, nén dung lượng và gợi ý màu sắc/danh mục.<br>• Cho phép người dùng sửa lại nhãn màu, danh mục và bối cảnh trước khi lưu.<br>• Hiển thị thanh tiến độ số món cần nạp tối thiểu (5–7 món) để mở khóa tính năng phối đồ. | **Must** |
| **US02** | **As a** sinh viên / người đi làm trẻ bận rộn mỗi sáng,<br>**I want** chọn nhanh bối cảnh sắp tới (Đi học, Đi làm, Đi chơi/Hẹn hò) và nhận ngay 2–3 bộ đồ phối sẵn theo quy tắc bánh xe màu,<br>**so that** tôi chốt được trang phục chỉn chu, hợp hoàn cảnh trong dưới 20 giây. | • Màn hình chính cho phép chọn bối cảnh chỉ với 1 chạm.<br>• Hệ thống trả về 2–3 bộ gợi ý hoàn chỉnh từ tủ đồ hiện có trong $< 3$ giây.<br>• Mỗi bộ gợi ý hiển thị tag giải thích ngắn gọn quy tắc phối màu được áp dụng (VD: *Phối tương đồng*, *Trung tính an toàn*).<br>• Vẫn tạo được gợi ý theo quy tắc cục bộ khi thiết bị không có kết nối mạng hoặc không cấp quyền vị trí. | **Must** |
| **US03** | **As a** người dùng có gu thẩm mỹ riêng hoặc đã nhắm sẵn 1 món muốn mặc hôm nay,<br>**I want** khóa (Lock) món đồ yêu thích đó và bấm đổi nhanh (Swap) các món đi kèm,<br>**so that** tôi kiểm soát được bộ đồ đúng ý thích mà không phải tự lục tủ phối lại từ đầu. | • Mỗi món đồ trong bộ gợi ý có biểu tượng **Lock/Unlock** trực quan.<br>• Khi khóa 1 món và bấm **"Đổi gợi ý"**, món đã khóa giữ nguyên, các món còn lại thay đổi nhưng vẫn đảm bảo quy tắc hòa hợp màu sắc và bối cảnh.<br>• Có nút **"Xác nhận mặc"** để chốt bộ đồ và lưu vào lịch sử mặc. | **Should** |
| **US04** | **As a** người có nhiều quần áo bị bỏ quên dưới đáy tủ,<br>**I want** ứng dụng ghi nhận lịch sử mặc và ưu tiên gợi ý những món lâu chưa dùng,<br>**so that** tôi tận dụng tối đa tủ đồ hiện tại và tránh mua sắm lãng phí. | • Khi bấm "Xác nhận mặc", hệ thống cập nhật ngày mặc gần nhất cho từng món đồ trong bộ.<br>• Hiển thị nhãn nhắc nhở nhẹ (VD: *"30 ngày chưa mặc"*) trên thẻ món đồ.<br>• Thuật toán cộng điểm ưu tiên cho món lâu chưa mặc nếu món đó thỏa mãn bối cảnh và màu sắc đang chọn. | **Could** |

### 9.2. Nguyên tắc viết Tiêu chí chấp nhận (Acceptance Criteria)
Mọi tiêu chí chấp nhận của Closy đều phải đảm bảo **có thể kiểm thử được (Testable)**, **quan sát được trên giao diện** và bám sát hai chỉ số mục tiêu:
1. Thời gian khởi tạo 5–7 món đầu tiên $< 2\text{--}3$ phút.
2. Thời gian từ lúc chọn bối cảnh đến khi bấm "Xác nhận mặc" $< 20$ giây.

---

## 10. Critical User Flows

### 10.1. Luồng người dùng cốt lõi (Core User Flow)

```text
[1. Mở Closy] 
      │
      ▼
[2. Kiểm tra dữ liệu tủ đồ] ──(Chưa đủ 5-7 món)──► [3. Thêm trang phục (Camera AI / Ảnh TMĐT / Capsule Basics)]
      │                                                                      │
 (Đã đủ món) ◄───────────────────────────────────────────────────────────────┘
      │
      ▼
[4. Chọn bối cảnh (Đi học / Đi làm / Đi chơi) + Thời tiết phụ trợ]
      │
      ▼
[5. Nhận 2-3 bộ gợi ý phối đồ (Color Harmony Engine)]
      │
      ▼
[6. Đánh giá & Điều chỉnh: Khóa món (Lock) / Đổi món (Swap)]
      │
      ▼
[7. Bấm "Xác nhận mặc" & Lưu lịch sử / Phản hồi Like-Dislike]
```

### 10.2. Nhánh thay thế và điểm rủi ro (Alternative Branches & Drop-off Risks)
* **Nếu gợi ý chưa phù hợp:** Người dùng có thể bấm **Khóa (Lock)** món đồ mình muốn giữ và bấm **Đổi (Swap)** để hệ thống tìm các món ghép khác, hoặc bấm nút **Dislike** để hệ thống loại bỏ tổ hợp đó và nạp bộ gợi ý mới. Nếu nhãn màu của món đồ bị nhận diện sai lúc đầu, người dùng có thể bấm nhanh vào món đồ để chỉnh lại màu đúng.
* **Nếu người dùng chưa có dữ liệu tủ đồ (hoặc chưa đủ danh mục tạo bộ):** Hệ thống hiển thị trạng thái *Empty/Incomplete State* thân thiện, chỉ rõ danh mục còn thiếu (ví dụ: *"Bạn đã có 3 chiếc áo, hãy thêm ít nhất 2 chiếc quần/chân váy để bắt đầu phối đồ!"*) và mở ngay 3 tùy chọn nạp nhanh (bao gồm kho mẫu **Capsule Basics** chỉ cần tick chọn trong 10 giây).
* **Điểm có nguy cơ khiến người dùng bỏ cuộc (Drop-off Risks):**
  1. **Bước nhập đồ lần đầu (Onboarding):** Ánh sáng phòng yếu làm AI tách nền lỗi hoặc nhận diện sai màu nhiều lần khiến người dùng phải sửa tay lâu. *Giải pháp:* Cho phép chụp liên tiếp, xử lý bất đồng bộ và dùng kho mẫu Capsule Basics làm phao cứu sinh.
  2. **Bước chờ tải hoặc thiếu quyền truy cập:** Bắt buộc cấp quyền GPS hoặc Camera ngay khi mở app. *Giải pháp:* Chỉ xin quyền đúng lúc phát sinh tác vụ (Contextual Permission) và luôn có luồng dự phòng (chọn ảnh thư viện, phối đồ không cần thời tiết).

---

## 11. Project Foundation & Traceability

### 11.1. Nền tảng dự án

| Hạng mục | Liên kết truy cập |
| :--- | :--- |
| **GitHub Organization** | [https://github.com/abc-Mobile-Group](https://github.com/abc-Mobile-Group) |
| **Repository / Source Code** | [https://github.com/abc-Mobile-Group/Closy-Smart-Wardrobe-Intelligent-Outfit-Stylist](https://github.com/abc-Mobile-Group/Closy-Smart-Wardrobe-Intelligent-Outfit-Stylist) |
| **Project Board** | [https://github.com/orgs/abc-Mobile-Group/projects/1](https://github.com/orgs/abc-Mobile-Group/projects/1) |
| **Prototype / Design File (Figma)** | [Closy Figma Prototype](https://www.figma.com/design/275uX1MaT8FUdPYXBMhre6/Untitled?node-id=0-1&p=f&t=HdZvF3J60As1D3RJ-0) |

### 11.2. Liên kết bằng chứng với quyết định (Traceability Matrix)

Bảng dưới đây liên kết kết quả khảo sát sơ bộ ($N=17$ phản hồi; $n=12$ người trả lời đầy đủ các câu cốt lõi) với các quyết định thiết kế và task triển khai của Closy:

| ID | Bằng chứng / Nguồn | Quyết định liên quan | Issue / Task triển khai |
| :-: | :--- | :--- | :--- |
| **T01** | Khảo sát: $8/12$ ($67\%$) chọn chụp ảnh đồ thật (tự động tách nền) là cách nhập 5–7 món đầu tiên ít ngại nhất; $2/12$ chọn screenshot từ sàn TMĐT, $2/12$ chọn kho đồ mẫu. Tuy nhiên $5/12$ ($42\%$) cho rằng mất quá nhiều thời gian và công sức nhập đồ là lý do có thể từ chối app. | Onboarding 3 tùy chọn: chụp ảnh (làm tốt nhất, tự động tách nền), tải screenshot từ TMĐT, chọn nhanh từ kho đồ mẫu. Rút gọn thao tác nhập để giảm rào cản thời gian. | **Task:** Implement UI/UX và tích hợp API tách nền cho luồng Onboarding, hỗ trợ chụp nhiều món liên tiếp. |
| **T02** | Khảo sát: gợi ý phối đồ theo quy tắc bánh xe màu là tính năng được chọn nhiều nhất ($7/12$, $58\%$). Ngoài ra $3/12$ người nêu khó khăn chính là không biết cách phối màu. | Xem **Color Harmony Engine** là tính năng cốt lõi, ưu tiên hoàn thiện trước các tính năng khác. | **Task:** Viết logic thuật toán Color Harmony theo quy tắc bánh xe màu. |
| **T03** | Khảo sát: $3/12$ người không nhớ trong tủ đang có những món gì; tuy nhiên tính năng ưu tiên "hồi sinh đồ lâu chưa mặc" chỉ được $2/12$ ($17\%$) chọn là giá trị nhất. | Phát triển "Revive Forgotten Items" như tính năng bổ trợ: ưu tiên các món lâu chưa mặc chỉ khi đã đạt điều kiện phối màu và bối cảnh. | **Task:** Thêm bộ đếm số ngày chưa mặc và trọng số xếp hạng gợi ý. |
| **T04** | Khảo sát: "không biết mặc sao cho phù hợp với thời tiết/bối cảnh" là khó khăn được chọn nhiều nhất ($5/12$, $42\%$). Về yếu tố ưu tiên khi chọn trang phục ($n=13$): sự thoải mái (5), phong cách cá nhân (3), xu hướng (3), hoàn cảnh/sự kiện (2). Góp ý mở: *"đề xuất trang phục phù hợp tình huống là đủ"*. | Gợi ý theo bối cảnh (Casual, Dating,...) và thời tiết thực tế; chọn bối cảnh nhanh với giá trị mặc định thay vì bắt buộc nhập nhiều bước. Xin quyền vị trí chỉ khi cần dữ liệu nhiệt độ/mưa. | **Task:** Xây dựng màn hình Chọn bối cảnh và lấy dữ liệu thời tiết theo vị trí (xin quyền GPS) để lọc danh sách trang phục. |
| **T05** | Khảo sát: lý do từ chối app phổ biến nhất là sợ gợi ý không đúng gu thẩm mỹ ($6/12$, $50\%$). Sở thích phong cách phân hóa rõ: Minimalism được $9/11$ người rất thích, trong khi Streetwear có $4/12$ người không thích. | Cá nhân hóa ngay từ đầu: cho người dùng chọn phong cách yêu thích khi onboarding, cung cấp nút Khóa món (Lock) và nút thích/không thích trên mỗi gợi ý để app điều chỉnh dần. | **Task:** Thiết kế bước chọn phong cách, cơ chế Lock/Swap và phản hồi (like/dislike) cho engine gợi ý. |
| **T06** | Khảo sát: $1/12$ người từ chối app vì tốn dung lượng điện thoại; một góp ý mở mong ứng dụng "nhẹ", một góp ý mở lo ngại lộ thông tin cá nhân và hình ảnh quần áo. | Lưu trữ local-first kết hợp Cloud với ảnh được nén, thông báo rõ cách dùng dữ liệu và quyền riêng tư ngay khi onboarding. | **Task:** Nén ảnh khi tải lên, thiết kế màn hình quyền riêng tư và tối ưu lưu trữ. |
| **T07** | Khảo sát (góp ý mở, mỗi ý chỉ 1 người nêu): thử đồ bằng avatar; gợi ý dựa trên số đo cơ thể và kiểu tóc; kết nối Google Calendar để báo trước lịch trình. | Chưa đưa vào bản đầu tiên; ghi vào backlog và kiểm chứng thêm nhu cầu trước khi phát triển. | **Task:** Tạo mục backlog và đánh giá lại sau khi thu thêm phản hồi. |

> **Lưu ý về độ tin cậy:** Cỡ mẫu nhỏ ($n=12$ người trả lời đầy đủ) và chỉ gồm học sinh/sinh viên, nên kết quả dùng để định hướng thiết kế ban đầu. Trong số 12 người này, 6 người "chắc chắn" và 6 người "có thể, nếu dễ sử dụng" sẵn sàng dùng ứng dụng số để phối đồ, cho thấy nhu cầu tồn tại nhưng phụ thuộc mạnh vào độ dễ dùng.

---

## 12. References & Project Entry Links

### 12.1. Tài liệu tham khảo
1. **Acloset**, *"Support & FAQ"*, [https://www.acloset.app/support/](https://www.acloset.app/support/). [Truy cập: 17/10/2026].
2. **Indyx**, *"Catalog, Style, Resell Your Closet"*, [https://www.myindyx.com/home](https://www.myindyx.com/home). [Truy cập: 17/10/2026].
3. **Whering**, *"The Social Wardrobe & Styling App"*, [https://whering.co.uk/](https://whering.co.uk/). [Truy cập: 17/10/2026].
4. **Whering**, *"Styling & Outfits"*, [https://whering.co.uk/faq/styling-and-outfits](https://whering.co.uk/faq/styling-and-outfits). [Truy cập: 17/10/2026].
5. **Stylebook**, *"90+ Features to Organize and Manage Your Real Clothes and Outfits"*, [https://www.stylebookapp.com/features.html](https://www.stylebookapp.com/features.html). [Truy cập: 17/10/2026].
6. **Stylebook**, *"FAQ"*, [https://stylebookapp.com/faq.html](https://stylebookapp.com/faq.html). [Truy cập: 17/10/2026].
7. **Stylebook**, *"Stylebook 7.0 – The Details On Stylebook's Latest Update"*, [https://www.stylebookapp.com/stylebook7.html](https://www.stylebookapp.com/stylebook7.html). [Truy cập: 17/10/2026].

### 12.2. Liên kết nộp bài công khai
* 📄 **Báo cáo LaTeX / Prism:** [Xem báo cáo gốc](https://prism.openai.com/?u=1521c302-ba4b-4207-91af-ca082d12759c&pg=1&m=Assignment_report.tex&d=7)
* 💻 **GitHub Organization:** [https://github.com/abc-Mobile-Group](https://github.com/abc-Mobile-Group)
* 📦 **Source Code Repository:** [Closy-Smart-Wardrobe-Intelligent-Outfit-Stylist](https://github.com/abc-Mobile-Group/Closy-Smart-Wardrobe-Intelligent-Outfit-Stylist)
* 📋 **Project Board:** [https://github.com/orgs/abc-Mobile-Group/projects/1](https://github.com/orgs/abc-Mobile-Group/projects/1)
* 🎨 **Figma Prototype:** [Xem thiết kế trên Figma](https://www.figma.com/design/275uX1MaT8FUdPYXBMhre6/Untitled?node-id=0-1&p=f&t=HdZvF3J60As1D3RJ-0)