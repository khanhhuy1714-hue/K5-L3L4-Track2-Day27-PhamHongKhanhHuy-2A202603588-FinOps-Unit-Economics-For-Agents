# Bài làm Ngày 27 · FinOps

**Họ tên** Phạm Hồng Khánh Huy

**Mã sinh viên** 2A202603588

## Bài 1 · Unit economics

1. Haiku tốn **$0.0005/call**, bằng 1/20 mức **$0.0100/call** của Sonnet. Chi phí trên mỗi ticket agent giải quyết lại cao gấp **3.93 lần** ($0.6486 so với $0.1652). Human escalation chiếm $45.00 trong $45.40 tổng chi của Haiku, tương đương **99.1%**.
2. Gọi `h` là phí mỗi lần chuyển cho người. Hai cấu hình hòa vốn khi `(3.20 + 8h) / 92 = (0.40 + 30h) / 70`, tức **$0.08509/lần**. Dưới mức này, Haiku rẻ hơn theo ticket giải quyết. Trên mức này, Sonnet rẻ hơn.
3. Requests served và cost per token bỏ qua kết quả của agent. Retry có thể làm số request tăng dù ticket vẫn chưa được giải quyết, còn giá token thấp có thể đi kèm nhiều model call và nhiều lượt chuyển cho người. Cost per resolved ticket đưa toàn bộ chi phí vào tử số và số ticket agent thực sự giải quyết vào mẫu số.

## Bài 2 · Visibility & attribution

1. Trong log prod của Lab, `acme` có mức chi được gán cao nhất, **$0.1320 (40.8%)**. Nhóm chưa gán tenant là **$0.0270 (8.3%)**. Khoảng cách giữa `acme` và `lawfirm` chỉ $0.0160, nên phân bổ phần thiếu có thể đổi thứ hạng. Tỷ lệ spend thiếu một trong ba tag bắt buộc là **5.8%**, với tiêu chí đo riêng.
2. Gateway lấy `user_id` từ danh tính đã xác thực, dùng service principal cho job hệ thống, lấy `feature` từ route đã đăng ký và điền `model` theo cấu hình upstream sau routing. Kiểm tra metadata trước khi dispatch và chuyển các trường hợp thiếu mapping sang luồng xử lý lỗi cấu hình. Client hợp lệ được gateway điền tag ngay cả khi payload không tự khai báo metadata.
3. Bắt đầu bằng **showback** để tenant đối soát số liệu và làm rõ phần chưa phân bổ trước khi dùng chi phí cho thanh toán nội bộ. Rủi ro là tenant ít động lực tối ưu nếu số liệu chưa ảnh hưởng đến ngân sách của họ.

## Bài 3 · Routing & cascade theo Pareto

1. Với `human_cost_usd=0` và gate 90%, ngưỡng **0.6** đạt resolution **90.5%** ở **$0.001994/resolved**, tiết kiệm **75.64%** so với Sonnet-only ($0.008186/resolved, resolution 98.3%). Cascade chuyển **17.4%** ticket sang Sonnet.
2. Khi `human_cost_usd=1.5`, ngưỡng tối ưu **trong cascade** là **1.0** ($0.034536/resolved), so với $0.159453/resolved ở ngưỡng 0.6. Chênh lệch 78 ticket cần người xử lý giữa hai ngưỡng tương đương $117 tiền escalation. Nếu xét cả Sonnet-only, cấu hình đó rẻ hơn cascade 1.0 ở **$0.034127/resolved**.
3. Với `human_cost_usd=0`, ngưỡng **1.0** là điểm duy nhất trong grid đắt hơn Sonnet-only. 100% ticket trả phí cho cả Haiku và Sonnet nhưng resolution vẫn là 98.3%, khiến cost per resolved tăng 5%.
4. Trên tập holdout đại diện cho traffic thực, cần kiểm resolution theo nhóm độ khó và loại ticket, độ tin cậy của confidence dùng để route, chi phí retry và xử lý bởi người, cùng p95 latency và TTFT khi phải chạy hai model liên tiếp. Kiểm trên canary trước khi áp dụng rộng.

## Bài 4 · Prompt caching

1. Sonnet hòa vốn ở hit rate **20.83%** với TTL 5 phút và **51.28%** với TTL 1 giờ. TTL 1 giờ đáng dùng khi prefix được reuse đủ nhiều ngoài cửa sổ 5 phút và chi phí kỳ vọng thấp hơn cả TTL 5 phút. Có thể kiểm từ hit rate theo từng TTL bằng biểu thức `1.25 − 1.20 × h_5m` và `2.00 − 1.95 × h_1h` cho hệ số giá prefix.
2. Khi order ID đứng đầu, mỗi ID mới đổi ngay prefix key dù system, policy và tools giống nhau, nên request phải ghi cache và trả write premium. Mô phỏng bỏ qua TTL cho **2 hit/8 miss** vì hai ID lặp lại, còn prefix ổn định đứng trước cho **9 hit/1 miss**. Nếu mọi ID đều khác, layout order ID lên đầu có 0 hit.
3. Với hit rate 80%, output 500 token vẫn tốn **$0.00500** trên tổng **$0.01004/request**, tức **49.8%**. Đòn bẩy tiếp theo là giảm số output token bằng câu trả lời gọn hoặc schema có cấu trúc, rồi đo lại resolution rate.
4. Thí nghiệm llama.cpp là phần tùy chọn. Số liệu trong bài này đến từ mô phỏng prefix offline. TTFT trên llama.cpp chưa được đo.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **0.85**, có **7 false hits trên 8 hits**, tức **87.5%**. Khách có thể nhận trạng thái của đơn khác hoặc kết quả tra cứu của số điện thoại khác. Entity guard giữ lại một true hit và loại cả bảy false hits tại ngưỡng này trên dataset.
2. Ngưỡng **0.95** loại toàn bộ hit trong 16 cặp, bao gồm tất cả cơ hội reuse đúng. Tập này có near-miss đạt khoảng 0.930, cao hơn điểm paraphrase tốt nhất khoảng 0.924. Ngưỡng similarity đơn lẻ không tách sạch hai nhóm.
3. Guard so tập entity chứa chữ số nên có thể bỏ sót phủ định, ngày viết bằng chữ hoặc trường hợp chứa cùng hai mã nhưng đảo vai trò của chúng, ví dụ đổi từ đơn A1 sang B2 so với đổi từ B2 sang A1.
4. Nếu embedding thật nâng điểm paraphrase nhiều hơn near-miss, có thể tăng true hits và hạ tỷ lệ false hits. Nếu embedding cũng đưa nhiều near-miss qua ngưỡng vì chúng có cùng ý định, số false hits có thể tăng. Chưa đo Gemini vì phiên chạy không có `GEMINI_API_KEY`.

## Bài 6 · Log sampling

1. Giữ **8,538/50,000** log, tức giảm **5.86×** và giữ **98/98** log ERROR. Có 567 trace bắt buộc giữ toàn bộ 10 log, tương đương 11.34% tổng volume trước khi cộng sampling trên trace bình thường. Do đó workload này giảm ít hơn mức 10–100× trên slide. Chi phí ước tính giảm từ **$2.10** xuống **$0.36/ngày** ở 1 triệu log/ngày và 4 KB/log.
2. Bucket cố định theo `trace_id` cho các log cùng level quyết định nhất quán. Với trace bình thường, nếu giữ DEBUG thì đồng thời giữ INFO của trace đó. Cách này giữ ngữ cảnh phục vụ debug và cho kết quả lặp lại khi chạy lại policy.
3. Khi head sampling quyết định lúc request bắt đầu, tổng latency và chi phí cuối cùng chưa có. Request bị loại từ đầu có thể phát sinh retry, gọi thêm model rồi vượt 10 giây hoặc $1. Tail sampling có thể giữ các trace đó dựa trên kết quả cuối.
4. Giữ nguyên các luật ưu tiên, phân tầng mẫu traffic bình thường theo feature hoặc route và dành một phần quota cố định cho trace đầy đủ. Có thể tạm nâng tỷ lệ DEBUG của route cần điều tra với TTL và ngân sách event giới hạn, rồi theo dõi kept volume.

## Bài 7 · Cut-validation gate

1. **Haiku-only** rẻ nhất ở **$0.00049/resolved**, thấp hơn khoảng 94% so với baseline fixture. Eval **81.8%** thấp hơn ngưỡng 90% và giảm **10.2 điểm phần trăm** so với baseline 92.0%, vượt giới hạn 2 điểm phần trăm. Chỉ cascade 0.6 qua đủ các điều kiện.
2. Dùng lịch pre-warm theo giờ có traffic kết hợp warm replica tối thiểu hoặc route sang endpoint đang warm cho request đầu tiên khi cần. Sau đó replay traffic ngoài giờ có burst để kiểm p95 TTFT ≤ 800 ms, p95 latency ≤ 4,000 ms và mức tiết kiệm còn lại.
3. Layout order ID lên đầu đạt eval và SLO nhưng cost tăng từ **$0.00819** lên **$0.00910/resolved** (khoảng **11.1%**). Một thay đổi dự kiến cắt chi phí phải hạ cost trên mỗi ticket giải quyết để đạt mục tiêu của gate.
4. Chạy gate trong CI cho PR đổi model, router, cache hoặc provisioning, dùng exit code để chặn rollout nếu FAIL. Chạy lại với metrics canary trước khi tăng traffic. Override cần phê duyệt có thời hạn từ người chịu trách nhiệm chất lượng/SLO và FinOps, cùng lý do, guardrail và điều kiện rollback được ghi nhận.
