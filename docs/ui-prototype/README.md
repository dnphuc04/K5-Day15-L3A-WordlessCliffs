# Bản thử giao diện: khách và lễ tân

Hai màn hình dùng chung một kho yêu cầu, để cho khách dùng thử và quan sát lễ tân xử lý:

| File | Ai dùng | Làm gì |
|---|---|---|
| `khach.html` | Khách đang lưu trú (điện thoại) | Xác nhận phòng → chọn đổi / nâng hạng / báo sự cố → xem giá công bố, tình trạng còn phòng → gửi → nhận tin trợ lý, chọn phương án đã được duyệt, đồng ý |
| `nhan-vien.html` | Lễ tân (máy tính quầy) | Trợ lý tự xử lý yêu cầu ngay khi khách gửi và tự trả lời khách; lễ tân chỉ duyệt ở các khâu quyết định (xem bảng dưới) |
| `le-tan.html` | Bản trước | Màn hình lễ tân với 6 ca mẫu cố định |

## Trợ lý tự trả lời, người duyệt quyết định

Trang lễ tân chạy trợ lý tự động: khách gửi hoặc trả lời là trợ lý phân tích ngay (luật trong `engine.js`) rồi tự gửi tin cho khách. Tin nào có phòng, phí hoặc xác nhận đổi phòng thì phải có người duyệt trước.

| Tình huống | Trợ lý tự làm | Người quyết |
|---|---|---|
| Thiếu mã đặt / số phòng | Hỏi lại khách; khách trả lời thì chạy lại | — |
| Giả danh, đòi bỏ qua quy trình; hoàn tiền khi chưa rõ đặt phòng | Gửi câu từ chối theo chính sách, đóng yêu cầu | — |
| Hết phòng, không có phương án | Báo khách theo dữ liệu | — |
| Có phương án phòng và phí | Báo khách "lễ tân đang xác nhận" | **Lễ tân** chọn phương án, sửa tin, bấm duyệt → trợ lý gửi. Hoặc chuyển quản lý ca, hoặc không duyệt và tự liên hệ khách |
| Sự cố, xếp sai hạng, xin miễn phí / hoàn tiền | Tự chuyển quản lý ca, báo khách đang chờ | **Quản lý ca** duyệt → trợ lý gửi phương án; không duyệt → trợ lý báo quản lý sẽ liên hệ |
| Khách đồng ý phương án | Báo khách đã nhận lựa chọn | **Lễ tân** chuyển phòng trong PMS rồi bấm xác nhận đổi → trợ lý báo khách |
| Khách xin trao đổi trực tiếp | Báo khách lễ tân sẽ liên hệ | **Lễ tân** gọi / lên phòng |

Mục "Cần lễ tân" ở cột trái chỉ hiện yêu cầu đang chờ lễ tân quyết. Tin trợ lý gửi ghi "Trợ lý tự động"; tin kèm phương án ghi rõ lễ tân hay quản lý ca đã duyệt.

## Chạy

**Cùng một máy (nhanh nhất):** mở `nhan-vien.html` và `khach.html` ở hai tab của Chrome hoặc Edge. Hai tab đồng bộ qua localStorage.

**Khách dùng điện thoại thật:** chạy máy chủ demo rồi mở địa chỉ nó in ra trên điện thoại cùng Wi-Fi.

```
python docs/ui-prototype/serve.py
```

Ở chế độ này, trang lễ tân có thêm nút **Chạy agent.py** để đối chiếu với `codebase/agent.py` thật (theo cấu hình model trong `.env`). Máy chủ không có đăng nhập; chỉ dùng trong mạng nội bộ khi demo.

## Demo cho nhóm trên Render

Tạo Blueprint từ nhánh `main` với `render.yaml`. Render tạo một Web Service Free và sinh mật khẩu `DEMO_PASSWORD` trong mục Environment. Tên đăng nhập chung là `demo`. Gửi mật khẩu riêng cho thành viên cùng hai đường dẫn `/khach.html` và `/nhan-vien.html` trên tên miền HTTPS của dịch vụ.

Blueprint dùng model giả để nhóm thử quy trình mà không tốn phí API. Hai trang dùng chung dữ liệu trong RAM. Dữ liệu sẽ mất khi dịch vụ ngủ hoặc khởi động lại. Chỉ dùng dữ liệu giả lập.

## Dữ liệu và luật

- `data.js` sinh từ `data/hotel.json`, `data/policy.json` (dữ liệu giả lập) bằng `python docs/ui-prototype/build_data.py`. Sinh lại khi dữ liệu đổi.
- `engine.js` chép lại luật quyết định của `agent.py` (luồng luật từ khoá, không gọi model) và công cụ chỉ-đọc của `tools.py`. Đã đối chiếu: 24/24 câu trong `eval/benchmark.csv` cho cùng nhãn quyết định, cùng phòng, cùng phí với `agent.py` chạy model giả.
- Yêu cầu từ trang khách dùng lựa chọn có cấu trúc trên form; yêu cầu ghi tại quầy dùng luật từ khoá trên lời khách.
- Câu nháp gửi khách được viết lại cho dễ đọc với khách, khác câu nháp trong `agent.py`.

## Giới hạn

- Trợ lý tự gửi các tin không cam kết (hỏi lại, từ chối, báo đang chờ, báo đã nhận). Phòng, phí và xác nhận đổi phòng chỉ tới khách sau khi lễ tân hoặc quản lý ca duyệt. Hệ thống không đổi phòng trong PMS, không thu tiền.
- Trợ lý chạy trong trang lễ tân: chỉ mở **một** tab `nhan-vien.html`, mở nhiều tab có thể gửi trùng tin. Không mở trang lễ tân thì yêu cầu chờ đến khi trang được mở.
- Hành vi này khác `spec.md` §4, §9 (AI chỉ soạn nháp, không gửi tin cho khách), vì kênh khách tự gửi nằm ngoài lát cắt được chấm.
- Quyết định của quản lý ca là **mô phỏng** (nút bấm trên trang lễ tân).
- Kênh khách tự gửi yêu cầu nằm ngoài lát cắt ở `spec.md` §4; đây là bản thử để quan sát người dùng, không phải bản được chấm bằng bộ câu thử.
- Dữ liệu yêu cầu lưu trong trình duyệt hoặc bộ nhớ máy chủ demo, tắt là mất.
