# Nhật ký phiên bản

## v1.20.0 (01/12/2026 21:34)
### Mới
- Gom Speaking về một chỗ: trang `suon-va-bai-mau.html` (sườn + bài mẫu Part 1, Part 2, Feeling bored, bản "Cách nói khác"), có nút trên thanh trên.
- Mục PROJECT STRUCTURE trong quy tắc: mỗi kỹ năng chỉ một bộ nhớ (1 kho, 1 file .md, 1 skill, 1 file bộ nhớ).
### Bỏ
- QUY-UOC-PROJECT.md (gộp vào quy-tac-cham-speaking.md).

## v1.19.0 (01/12/2026 21:29)
### Mới
- Thêm QUY-UOC-PROJECT.md: quy ước mọi chat trong Project đọc GitHub khi bắt đầu và lưu lại khi xong.
- Thêm quy tắc buổi học 01/12 của anh Hiếu vào RULES, FIXED_RULES và quy-tac-cham-speaking.md: không lặp câu hỏi, mỗi câu ít nhất một cụm sáng nói trọn cụm, không dùng lại cụm, kill time và make the most of my downtime, useful/helpful/productive, callback script, got injured, cách luyện fluency.

## v1.18.1 (01/12/2026 20:55)
### Sửa
- Part 2 clothing viết lại đúng câu chuyện thật: 2 năm đó là học các đồ án nhỏ (mỗi đồ án 6 đến 9 weeks), làm 16 đến 18 giờ liên tục, có lúc thức trắng hơn 24 giờ, nhiều deadline trong một đêm, mưa vẫn đi xa gặp giáo viên hướng dẫn, giữ GPA cao để có học bổng; nhận áo trên sân khấu lễ vinh danh của trường. Bỏ ý sai "làm project cho đội". Từ vựng 15 mục (design project, scale model, exhausted, feel discouraged, keep going…), bài mẫu 256 từ.

## v1.18.0 (01/12/2026 20:49)
### Mới
- Part 2 "Describe a piece of clothing you wear" hoàn thiện theo áo polo UAH đen của Phúc (huy hiệu danh dự sau 2 năm dựng portfolio và làm project cho đội): Idea Flow 3 màn, 12 từ/cụm dùng được, bài nói mẫu 209 từ (ý thêm có (*)). Có trong mục Part 2, Luyện nói (đề Part 2) và bảng Từ vựng/Anki (tag "Clothing").
### Sửa
- Bỏ mục clothing rỗng cũ trong danh sách đề Part 2 của Luyện nói.
- Chưa có chi tiết thật: tên dự án cụ thể trong 2 năm, ngày nhận áo.

## v1.17.0 (29/11/2026 19:06)
### Mới
- Phần chữa bài có **hai bản mẫu**: "Bài của bạn, đã sửa" (sườn + giữ nguyên lời và ý của bạn, chỉ sửa lỗi, cắt cho vừa độ dài) và "Cách nói khác" (cùng ý nhưng mỗi lần đổi cách mở đầu, từ nối, kiểu câu và thêm 2-3 từ hoặc Lexi mới in đậm, không lặp lại bản mẫu cũ). Khóa JSON mới `ban_mau_2`; lịch sử cũ vẫn hiện bình thường.

## v1.16.1 (29/11/2026 19:04)
### Sửa
- Quy tắc "BREVITY": JSON chấm bài gọn hơn để đỡ tốn token. Không trích bảng tiêu chí IELTS trong phần ghi chú (vẫn dùng ngầm để chấm); phát âm chỉ liệt kê từ nghi vấn kèm gợi ý ngắn, không ghi % độ tin cậy; bỏ dòng độ dài bản mẫu; mỗi giải thích tối đa 12 chữ; ít mục hơn.

## v1.16.0 (29/11/2026 19:02)
### Mới
- Nút **Chọn thư mục lưu** (Chrome/Edge trên máy tính): chọn một lần thư mục riêng, ví dụ "IELTS ghi âm"; từ đó "Tải file cho Claude" lưu thẳng vào thư mục đó, không còn lẫn vào Downloads. Trình duyệt có thể hỏi lại quyền một lần mỗi phiên. Không chọn hoặc trình duyệt không hỗ trợ thì vẫn tải về Downloads như cũ.
- Tên file bắt đầu bằng `IELTS__` nên nếu vẫn nằm trong Downloads thì các file ghi âm tự đứng cạnh nhau khi sắp theo tên, dễ nhận ra.

## v1.15.1 (29/11/2026 18:58)
### Mới
- Quy tắc "REFLEX PRACTICE": bản mẫu (`ban_mau`) mở đầu bằng **Sườn** (ý 1 → ý 2 → ý 3, kèm Lexi), sau đó là **Một cách nói** để tham khảo chứ không phải để học thuộc. Khi chấm lần nói lại, Claude không trừ điểm vì nói khác bản mẫu; chỉ xét bạn có đi đủ sườn, đúng và tự nhiên, có dùng Lexi và vừa độ dài hay không.

## v1.15.0 (29/11/2026 18:56)
### Mới
- Quy tắc chấm thêm mục "SCORING SOURCES": mọi điểm phải dựa trên bảng tiêu chí chấm Speaking chính thức của IELTS (ielts.org) và hướng dẫn của IDP, British Council; ghi rõ câu tiêu chí làm căn cứ trong `ghi_chu`; lỗi từ vựng, collocation đối chiếu Cambridge Dictionary hoặc Oxford Learner's Dictionaries. Đã cập nhật `FIXED_RULES` và `quy-tac-cham-speaking.md`.

## v1.14.2 (29/11/2026 18:46)
### Sửa
- Điểm trung bình: khi chấm bằng file ghi âm (`nghe_am` true) nhưng không có điểm phát âm (`null`), trang tính phát âm thành 0 nên trung bình bị kéo xuống (5 + 5 + 4,5 + 0 → 3,5). Giờ bỏ qua điểm trống, chỉ lấy trung bình các tiêu chí có điểm, nên lần này thành 5.0. Lịch sử cũ tự tính lại.

## v1.14.1 (29/11/2026 18:44)
### Sửa
- Tên file "Tải file cho Claude": các cụm Lexi giờ ngăn bằng dấu `_` thay cho `+`, vì khi gửi vào chat Claude dấu `+` bị xóa làm các cụm dính liền nhau.

## v1.14.0 (29/11/2026 18:38)
### Mới
- Nút **Tải file cho Claude** cạnh "Tải file ghi âm": tên file chứa sẵn Part, đề và Lexi gợi ý (dạng `P1__when-would-you-feel-bored__lexi-make-the-most-of-my-downtime_...__2026-11-29_1830.webm`). Chỉ cần kéo file vào một chat mới trong Project IELTS, không cần gõ hay copy gì. Bấm nút cũng tạo sẵn lần luyện để dán JSON vào lưu như bình thường.
- Quy tắc chấm thêm mục "AUDIO-ONLY MESSAGES": nhận file ghi âm thì Claude chấm luôn, không hỏi lại; tự đọc đề, Lexi từ tên file, thời lượng từ bản ghi, trọng tâm lần trước từ bộ nhớ Project. Đã cập nhật `FIXED_RULES` và `quy-tac-cham-speaking.md`.

## v1.13.0 (29/11/2026 18:25)
### Mới
- Quy tắc chấm thêm "Kiểm tra độ dài": mỗi lần chữa, Claude so thời lượng bạn nói với mức hợp lý (Part 1: 15-20 giây, Part 2: 1:45-2:00, Part 3: 30-45 giây), nói rõ cần cắt hay thêm bao nhiêu giây/từ, và ghi độ dài của bản mẫu. Đã cập nhật prompt đầy đủ, `FIXED_RULES` và `quy-tac-cham-speaking.md`.

## v1.12.1 (29/11/2026 18:20)
### Sửa
- Trình phát bản ghi âm: hiện đúng tổng thời lượng, thanh chạy theo thời gian và tua được. Trước đây Chrome ghi file webm không có thông tin độ dài nên trình phát hiện 0:00 và không tua được.

## v1.12.0 (29/11/2026 18:10)
### Sửa
- Mic: khi bấm dừng (hoặc Chrome tự ngắt rồi bật lại), câu đang nghe dở chưa được chốt không còn bị xóa mà được ghi vào ô chữ. Trước đây hay mất câu cuối.
### Mới
- Quy tắc chấm: chỉ trả về một khối JSON, không viết nhận xét bên ngoài; chấm và gợi ý vừa sức band 5-7; có file ghi âm thì Claude chép lại bằng Whisper trước. Đã cập nhật cả prompt đầy đủ, `FIXED_RULES` và `quy-tac-cham-speaking.md`.

## v1.11.0 (29/11/2026 17:48)
### Mới
- Khối "Quy tắc cố định" (tiếng Anh cho đỡ tốn token, có nút Copy) để dán một lần vào Instructions của Project; cũng lưu trong repo ở `quy-tac-cham-speaking.md`.
- Ô chọn "Prompt gọn": prompt gửi Claude chỉ còn câu hỏi, gợi ý, bài nói, thời lượng (khoảng 415 ký tự thay vì 3.600), dựa vào quy tắc cố định trong Project. Nếu Claude không thấy quy tắc sẽ báo ngay.

## v1.10.0 (29/11/2026 17:41)
### Mới
- Lặp lại ngắt quãng cho các câu đã chữa: lịch ôn 1 - 3 - 7 - 14 - 30 ngày (`spk_sr`). Tab Lịch sử hiện hạn ôn từng câu, sắp theo hạn; tự đánh giá Nhớ rõ (sang mốc kế), Hơi quên (ôn lại sau khoảng nửa mốc), Quên (về 1 ngày). Banner trong Luyện nói báo số câu đến hạn hôm nay và nút Ôn câu đầu tiên.
- Có phần giải thích cơ sở: đường cong quên Ebbinghaus, Cepeda 2008.

## v1.9.1 (29/11/2026 17:40)
### Mới
- Nhãn phiên bản cạnh logo hiện thêm ngày giờ cập nhật (giờ Việt Nam).

## v1.9.0 (29/11/2026)
### Mới
- Tải lại trang không mất phiên luyện: câu hỏi, Lexi, chữ đang nói/gõ, bài chờ dán JSON và kết quả chữa gần nhất được khôi phục (`spk_session`).
- Bấm chấm tròn trong "Lần luyện gần đây" hoặc nút "Mở lại trong phòng luyện" ở Lịch sử để mở lại đúng lần đó (câu hỏi, chữ đã nói, nhận xét) và luyện tiếp.

## v1.8.0 (29/11/2026)
### Mới
- Vòng luyện ngay trong màn Luyện nói: sau khi lưu bài chữa có nút "OK, nói lại câu này"; ô nói được xóa, nhận xét lần trước vẫn nằm bên dưới, ô dán JSON luôn hiện để cập nhật; dải "Các lần nói câu này" cho thấy điểm ước lượng từng lần.
- Mỗi lần luyện nhớ phiên bản JSON (v1, v2, ...). Dán JSON mới khi chưa bấm Copy sẽ cập nhật lần gần nhất thành bản v mới, bản cũ được giữ (`rev`); lịch sử hiện "JSON bản vN".

## v1.7.0 (29/11/2026)
### Mới
- Luyện lại: sau khi lưu bài chữa có nút "Luyện lại câu này" (nạp đúng câu và đúng Lexi cũ) và "Đã ổn, qua câu khác".
- Tab Lịch sử có khu "Cần luyện lại": mỗi câu đã chữa hiện số lần luyện, điểm qua các lần, nút Luyện lại và Đã ổn; câu đã ổn gom vào mục "Đã ổn" (bấm "Chưa ổn" để đưa lại). Trạng thái lưu `spk_done`.

## v1.6.1 (29/11/2026)
### Sửa
- Điểm không có cơ sở được ghi rõ: Phát âm hiện "không chấm được, chưa nghe giọng" và không tính vào điểm trung bình (trừ khi có phân tích âm thanh thật, `nghe_am:true`); Fluency, Lexical, Grammar có nhãn "ước lượng". Prompt chữa bài yêu cầu Claude không chấm phát âm khi chưa nghe.

## v1.6.0 (29/11/2026)
### Mới
- Tab Lịch sử đổi thành nhật ký dạng thẻ: nhóm theo ngày, giờ, Part, câu hỏi, vòng điểm màu (xanh/vàng/đỏ), điểm từng tiêu chí, Lexi dùng (✓) và nên thử, đoạn bạn nói, việc tập trung lần sau; bấm để mở nhận xét đầy đủ. Có ô thống kê đầu trang.
- Khối bản ghi nhớ MD chuyển xuống cuối, thu gọn.

## v1.5.0 (29/11/2026)
### Mới
- Khi dán phản hồi của Claude vào Luyện nói, các cụm Lexi gợi ý của câu đó (và cụm Claude ghi là đã dùng) được coi là "đã luyện": tự tick sẵn trong mục Từ vựng và Anki, có bộ lọc "✓ Đã luyện, cần học", gắn thêm tag DaLuyen khi xuất Anki. Từ nào bạn bỏ tick thì lần sau không bị tick lại.

## v1.4.1 (29/11/2026)
### Sửa
- Khung ghi âm hiện ngay khi bắt đầu nói, có dòng trạng thái (đang ghi, lỗi mic, không thu được âm thanh) để biết vì sao chưa có bản nghe lại; ghi theo từng giây để không mất dữ liệu.

## v1.4.0 (29/11/2026)
### Mới
- Luyện nói: ghi âm giọng thật song song với nhận diện chữ; sau khi bấm Dừng có trình phát để nghe lại và nút "Tải file ghi âm" (.webm/.m4a) để gửi cho người khác kiểm tra.
- Chọn giọng nhận diện (en-US, en-GB, en-AU, en-IN), nhớ lựa chọn.
### Ghi chú
- Chữ hiện ra do Chrome tự nhận diện (gửi âm thanh lên máy chủ Google), nên có thể sai khác so với giọng thật; bản ghi âm là bản gốc để đối chiếu.

## v1.3.0 (29/11/2026)
### Mới
- Mục "Từ vựng và Anki": một bảng gom Lexi anh Hiếu, từ vựng sổ tay, từ Part 2, từ gom từ các lần chữa bài và từ tự thêm; lọc theo nguồn, tìm kiếm, chọn dòng.
- Xuất file .txt nhập thẳng vào Anki (Basic, deck "IELTS Speaking", cột tag); nút copy bảng dán vào Excel/Sheets; form thêm từ mới.

## v1.2.1 (29/11/2026)
### Sửa
- Bỏ dòng mục tiêu thời gian; đồng hồ ẩn mặc định (vẫn chạy ngầm để tính từ/phút), nút "Hiện giây" để bật khi cần, nhớ lựa chọn.

## v1.2.0 (29/11/2026)
### Mới
- Giám khảo đọc câu hỏi thành tiếng (giọng tiếng Anh của trình duyệt): nút "Giám khảo hỏi", tự đọc khi rút đề, tự mở mic sau khi hỏi xong, phím tắt H nghe lại.

## v1.1.2 (29/11/2026)
### Sửa
- Nút "Bắt đầu nói" có biểu tượng micro và to hơn để dễ nhận ra.

## v1.1.1 (29/11/2026)
### Sửa
- Nút mic luôn hiện; nếu trình duyệt không nhận giọng nói thì bấm vào sẽ báo cách xử lý (dùng Chrome hoặc gõ tay).

## v1.1.0 (29/11/2026)
### Mới
- Đổi giao diện sang tông bạc hà và kem ấm, nút chính màu cam đỏ, thanh mục dạng tab (lấy cảm hứng cách dùng màu của Youpass).
- Luyện nói chia hai cột trên máy tính; điểm 4 tiêu chí hiện thành ô tròn (xanh từ 6.5, cam, đỏ dưới 5.5); chỗ sai gạch đỏ, cách sửa xanh lá.
- Hàng ô tròn "Lần luyện gần đây" theo điểm; phím tắt Space (nói/dừng) và R (rút đề).
- Thêm `.nojekyll` để GitHub Pages phục vụ file trực tiếp.

## v1.0.0 (29/11/2026)
### Mới
- Gộp 4 phần vào một trang web: Sổ tay (buổi 1), Part 1, Part 2, Luyện nói.
- Part 1: so sánh cách anh Hiếu và cách video luyennoi; sườn nộp anh Hiếu và câu mẫu (Feeling bored, Computers/tablets, Collecting things, Work or study), có nút Copy vào Docs.
- Part 2: 5 đề Activities (sinh nhật 24/5, họp lớp cấp 3, bóng rổ, phở, commute) với Idea Flow, từ vựng và bài nói mẫu; 4 script đã sửa theo anh Hiếu 10/11 (Odyssey, vẽ tượng, phở, bóng rổ); bảng đối chiếu đã sửa gì.
- Luyện nói: rút đề Part 1/Part 2, gợi ý Lexi, mic (Chrome), đồng hồ, nút "Copy gửi Claude chữa" và "Copy xin câu mẫu", dán phản hồi để lưu lịch sử, gom từ mới, Lexi chưa dùng, xuất bản ghi nhớ MD.
- Quy tắc chữa bài thêm các góp ý của anh Hiếu buổi 27/11 (exclusive, cost a fortune, graphic, release/drop, không đi quá sâu).

### Chưa làm
- Sổ tay các buổi 16/10, 23/10, 27/10, 29/10, 10/11, 13/11, 27/11.
- Commute: chờ Phúc cho biết đi bằng gì, bao lâu, nghe nhạc gì.
