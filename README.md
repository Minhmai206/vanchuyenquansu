# Điều phối đội xe dân sự

## Chạy ứng dụng trên Windows

1. Cài Node.js 18 trở lên.
2. Mở PowerShell trong thư mục dự án.
3. Điền `TOMTOM_API_KEY` và `GROQ_API_KEY` trong file `.env`; model Groq mặc định là `openai/gpt-oss-20b`.
4. Chạy `node server.js` (khởi động lại sau mỗi lần đổi key).
5. Mở `http://127.0.0.1:8765` trong trình duyệt để dùng đầy đủ tính năng.

Nếu mở bằng Live Server hoặc `file://`, ứng dụng vẫn thử gọi trực tiếp Open-Meteo và OSRM cho geocoding/định tuyến cơ bản. Phân tích giao thông, hạ tầng, trạm nhiên liệu và AI cần `node server.js`. Máy chủ chỉ lắng nghe trên máy của bạn (`127.0.0.1`), không ghi key vào log; `.env` chỉ được đọc bởi máy chủ và bị loại khỏi Git. Khi đặt key trong `.env`, chúng không được gửi xuống trình duyệt.

## Giao thông trực tiếp

Ứng dụng chỉ tô màu các đoạn giao thông đã nhận được dữ liệu trên tuyến đang chọn; không bật lớp giao thông toàn bản đồ. Khi có khóa hợp lệ, xe con dùng chế độ định tuyến ô tô; xe tải nặng/siêu trường dùng chế độ xe tải và áp dụng tải trọng, chiều cao. Tối đa ba phương án được tính, tuyến nhanh nhất hiển thị trước. Cao tốc không bị loại trừ, nhưng cũng không bị ép buộc nếu phương án khác nhanh/phù hợp hơn. Nếu dịch vụ định tuyến theo loại xe không dùng được, ứng dụng dùng tuyến dự phòng và cảnh báo rằng tải trọng/chiều cao có thể chưa được lọc. Dữ liệu tốc độ và thời gian dự kiến lấy từ dịch vụ giao thông trực tiếp. Tra cứu trạm dùng dịch vụ tìm kiếm, sau đó dự phòng bằng dữ liệu bản đồ. Tạo key tại [MyTomTom API Keys](https://my.tomtom.com/keys), bật quyền Traffic, Routing và Search trong project, rồi điền key vào `TOMTOM_API_KEY` trong `.env`. Có thể nhập key trong ứng dụng làm phương án thay thế; key đó chỉ lưu trong local storage của trình duyệt. Không chép key vào mã nguồn hoặc commit. Key đã chia sẻ trong chat/email cần được thu hồi và thay mới. Giới hạn miễn phí và điều khoản có thể thay đổi; kiểm tra bảng [TomTom pricing](https://docs.tomtom.com/pricing).

Key giả lập không thể xác thực. Khi TomTom trả về 401/403, ứng dụng báo rõ lỗi xác thực và dừng các truy vấn Flow còn lại để tránh lặp request bằng key không hợp lệ.

## Trợ lý AI

Trợ lý AI xuất hiện trong chi tiết tuyến sau khi chọn tuyến. Sau khi kiểm tra nhiên liệu, ứng dụng tự thu thập giao thông và công trình nếu chưa có dữ liệu, rồi tổng hợp báo cáo chuyến đi. Báo cáo có quãng đường, thời gian, lộ trình, tốc độ trung bình ước tính hoặc mẫu tốc độ trực tiếp nếu có, kế hoạch nhiên liệu và lưu ý từ dữ liệu công trình. Có thể tạo lại báo cáo bằng nút tương ứng. Các nút tóm tắt công trình và nhiên liệu gửi cho AI những dữ liệu đã tải; AI không tự tạo điểm trên bản đồ hoặc thay đổi tuyến. Câu hỏi và thông tin tuyến đã tổng hợp được gửi tới dịch vụ AI; tọa độ GPS không được gửi. Phản hồi AI được làm sạch định dạng Markdown, nhưng AI có thể sai và không thay thế biển báo hoặc xác minh thực địa. Chỉ cần điền `GROQ_API_KEY` trong `.env`; có thể đổi model bằng `GROQ_MODEL`.

## Nguồn dữ liệu và giới hạn

- Bản đồ: Leaflet, MapLibre GL JS và ô bản đồ OpenStreetMap (cần ghi công OpenStreetMap).
- Địa điểm: Open-Meteo; tuyến cơ sở: OSRM.
- Tên đường và chiều dài từng đoạn: các bước chỉ dẫn từ OSRM. Cầu, hầm, công trình đang thi công và giao cắt đường sắt: OpenStreetMap/Overpass. Danh sách đường vẫn hiện khi Overpass quá tải; dữ liệu công trình OSM có thể thiếu/cũ.
- Nhiên liệu được ước tính từ mức tiêu hao và dự trữ đã nhập. Nếu đủ nhiên liệu để đến đích mà vẫn giữ mức dự trữ, trạm không được truy vấn hoặc hiển thị. Nếu thiếu, ứng dụng chỉ xét trạm có tên nằm trong tầm nhiên liệu còn lại ước tính; ưu tiên trạm bám tuyến, không hiển thị trạm ngoài tầm. AI xếp hạng tối đa ba trạm, còn khi AI không khả dụng ứng dụng dùng thứ tự dự phòng theo độ bám tuyến và quãng tiếp cận ước tính. Bấm tên trạm trong danh sách để đưa bản đồ tới vị trí đó. Khoảng cách tiếp cận trạm ngoài tuyến là ước tính đường vòng từ khoảng cách bản đồ, không thay thế chỉ đường thực tế.
- Giao thông thời gian thực yêu cầu TomTom key và kết nối Internet. Flow được lấy tại thời điểm phân tích; thời gian đi cho giờ xuất phát tương lai là ước tính của dịch vụ, không phải dự báo bảo đảm.
- Mức tiêu hao, nhiên liệu hiện có, dung tích bình và dự trữ là dữ liệu do người dùng nhập; kết quả không thay thế số đo thực tế hoặc xác minh tuyến đường.
