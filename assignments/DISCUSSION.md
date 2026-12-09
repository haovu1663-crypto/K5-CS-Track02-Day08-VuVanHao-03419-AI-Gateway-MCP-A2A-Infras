# Trả lời câu hỏi thảo luận

## A1 — Agent Card & task một lượt

**1. "Không tìm thấy vận đơn" là FAILED hay REJECTED? Còn yêu cầu hoàn tiền gửi nhầm?**
- Không tìm thấy vận đơn → `FAILED`: đúng việc của agent (tra vận đơn), nhưng thực thi không ra kết quả. Gọi lại với mã khác có thể thành công.
- Hoàn tiền gửi nhầm cho agent vận chuyển → `REJECTED`: việc nằm ngoài skill, agent không nhận. Gọi lại y nguyên sẽ luôn bị từ chối.
- Agent gọi tới: với `FAILED` có thể báo người dùng kiểm tra lại mã hoặc thử lại; với `REJECTED` phải đổi agent (tra lại registry/skill), không thử lại cùng agent.

**2. Vì sao artifact cần data part JSON?** Agent khác đọc bằng máy: parse `tracking_id`, `eta`, `status` trực tiếp, không phải đoán từ câu văn (dễ sai, đổi cách diễn đạt là vỡ). Text part chỉ để người đọc.

## A2 — Task nhiều lượt & huỷ task

**1. Session nằm trong RAM: restart hoặc 2 replica?**
- Restart: `self.sessions` mất, task vẫn `INPUT_REQUIRED` ở phía client nhưng agent không còn biết mã vận đơn nào, đã sai mấy lần → lượt trả lời bị coi như lượt đầu.
- 2 replica sau load balancer: lượt trả lời có thể đến replica không có session → hành xử sai. Cần lưu session và task store vào nơi chia sẻ (DB), như bài Capstone.

**2. Vì sao nhập sai ngày để `INPUT_REQUIRED` thay vì `FAILED`?** Nhập sai là lỗi sửa được. `FAILED` là trạng thái cuối, SDK từ chối mọi tin nhắn thêm, người dùng phải bắt đầu lại. Chỉ `FAILED` khi hết `MAX_ATTEMPTS`.

## A3 — Router

**1. Danh sách URL của registry nằm đâu, ai được đăng ký?** Trong registry nội bộ (service catalog/DB) do nền tảng quản lý; đăng ký phải qua duyệt (review, ký/hash Agent Card). Giống admission gate ở 4b: lưu fingerprint khi duyệt, đổi card/skill sau đó → suspend, tránh agent giả mạo hoặc đổi mô tả độc hại (rug pull).

**2. Hai agent cùng `shipping.track` (v1, v2)?** Thay vì báo lỗi, chọn theo quy tắc: version cao nhất không deprecated, hoặc theo tag/ưu tiên cấu hình, hoặc theo team/tenant; vẫn có thể cho client ghim version. Lỗi chỉ khi không có quy tắc phân xử.

**3. Vì sao `reply` đi theo `task_owner`?** Task chỉ tồn tại ở agent đã tạo ra nó. Tìm lại theo skill có thể trúng agent khác (v2, replica khác) → `TaskNotFound` hoặc, tệ hơn, tạo task mới sai ngữ cảnh. Cần task affinity.

## R1 — Durable journal

**1. Vì sao không gọi `time.time()`, `random()`, đọc DB trực tiếp?** Replay chạy lại code từ đầu và phải ra cùng quyết định. Các lời gọi này cho giá trị khác mỗi lần → đường rẽ nhánh khác → lệch journal. Đi qua `step` thì kết quả được ghi và replay ra đúng giá trị cũ.

**2. Deploy bản mới đổi thứ tự hai bước khi còn run cũ?** Replay gặp tên bước khác journal tại cùng `seq` → `NonDeterminismError`, run kẹt. Temporal xử lý bằng workflow versioning/patching (`patched()`/`getVersion`): code mới rẽ nhánh theo version đã ghi trong history, run cũ vẫn đi đường cũ.

**3. Crash nào khiến `charge_card` bị gọi hai lần dù có journal?** Sau khi API đã trừ tiền xong nhưng **trước** khi `INSERT`+`commit` vào journal. Journal không có dòng → replay coi như chưa chạy → gọi lại. R2 đóng kẽ hở này.

## R2 — Idempotency ledger

**1. Vì sao ghi `pending` trước khi gọi API?** Để sau crash còn dấu vết "đã định làm". Nếu ghi sau: crash giữa lúc gọi API và lúc ghi → ledger không biết gì → retry gọi lại, hoàn hai lần, và không thể đối soát vì không có ý định nào được lưu.

**2. API đối tác không có `find_by_reference`?** Đối soát bằng: tra lịch sử giao dịch theo order_id/số tiền/thời gian, báo cáo/sao kê cuối ngày, webhook xác nhận lưu lại, hoặc hỏi lại bên đối tác. Nếu không có cách nào chắc chắn, đưa vào hàng đợi xử lý thủ công thay vì tự gọi lại.

**3. Vì sao "cùng key, khác số tiền" là lỗi?** Cùng key nghĩa là "cùng một thao tác". Khác nội dung là bug hoặc va chạm key. Lặng lẽ trả kết quả cũ khiến người gọi tưởng 9.000.000đ đã được hoàn trong khi thực tế chỉ hoàn 5.000.000đ.

## R3 — LangGraph duyệt qua restart

**1. Đặt `notifier.send` ngay trước `interrupt()` trong `approval` thì test nào hỏng?** `test_approve_after_restart` (và `test_reject_after_restart`): resume chạy lại node `approval` từ đầu nên thông báo được gửi lần hai, `len(notifier.sent) == 1` thất bại.

**2. Worker chết giữa node `refund` thì ai bảo vệ?** Checkpoint chỉ lưu sau khi node xong, nên node `refund` chạy lại từ đầu. Idempotency key `<thread_id>:refund` gửi cùng giá trị mỗi lần giúp API thanh toán nhận ra và không hoàn lần hai (R2 là lớp bảo vệ bền hơn khi key hết hạn).

**3. R1 (journal theo bước) vs LangGraph (checkpoint theo node)?** R1: ranh giới "đã xong" là từng side effect (`step`), mịn hơn, kẽ hở chỉ là khoảng giữa gọi API và ghi journal. LangGraph: ranh giới là cả node, thô hơn; trong một node có nhiều side effect thì chạy lại là lặp hết, nên phải tách mỗi side effect một node hoặc dùng idempotency key.

## Capstone

**1. Đã chạy được 2 replica chưa?** Chưa hẳn. Task store và pending nằm trong SQLite file cục bộ; 2 replica cần DB dùng chung (Postgres), khoá/ghi nhận để hai replica không cùng xử lý một task, và payments idempotent theo key (đã có). Còn cần sticky routing hoặc xử lý tranh chấp ghi đồng thời.

**2. Trạng thái chờ duyệt nằm hai nơi, có cách chỉ dùng một?** Có: đọc trạng thái và dữ liệu đơn từ chính task (metadata/message trong task store) thay vì bảng riêng. Đánh đổi: ít thành phần, không lệch nhau, nhưng gắn chặt vào schema task store của SDK, khó truy vấn "mọi khoản đang chờ duyệt" và phụ thuộc phiên bản SDK. Bảng riêng dễ truy vấn/báo cáo hơn nhưng phải giữ đồng bộ hai nơi.

**3. Nối `task_id` A2A với `thread_id` LangGraph?** Dùng tiền tố tenant/user: `thread_id = f"{user_id}:{task_id}"` (như R3), tạo graph khi task mới, và lượt trả lời của người duyệt → `Command(resume=...)` với cùng `thread_id`. Lưu ánh xạ nếu hai ID không suy ra được từ nhau, và lấy `user_id` từ token chứ không từ client.
