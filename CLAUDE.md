# Sổ tay IELTS Speaking của Nho

Trang web học IELTS Speaking (lớp anh Hiếu) của Phúc (Nho). Mục tiêu band 8.0.
Link trang: https://nhohoanglux-prog.github.io/ielts-speaking/

## Tiết kiệm token
- Làm việc nội bộ (code, lệnh, commit, ghi chú) bằng tiếng Anh; chỉ phần hiển thị cho Phúc mới viết tiếng Việt có dấu. Trả lời ngắn, không giảm chất lượng.

## Bắt đầu mỗi lần
0. Mỗi kỹ năng IELTS chỉ có MỘT bộ nhớ. Speaking = kho này + `quy-tac-cham-speaking.md` (mục PROJECT STRUCTURE) + skill so-tay-ielts-speaking + bộ nhớ areas/ielts-study.md. Mọi chat đọc ở đây khi bắt đầu, lưu lại khi xong việc.
1. Đọc file này, rồi đọc CHANGELOG.md để biết đang ở phiên bản nào.
2. Tài liệu buổi học (record, Lexi, đề) nằm trong Project claude.ai "MỤC TIÊU HỌC IELTS 8.0 CỦA NHO".
3. Trả lời Phúc bằng tiếng Việt có dấu.

## Cấu trúc
- `index.html`: toàn bộ trang, một file duy nhất, không cần build.
  - Thanh trên có 5 mục: `#so-tay`, `#part-1`, `#part-2`, `#luyen-noi`, `#tu-vung`.
  - Mỗi mục là một `<template id="t-...">`, được gắn vào Shadow DOM `#v-...` nên CSS không đè nhau.
  - JS: `initSotay(R)`, `initPart2(R)`, `initSpeak(R)`; `R` là shadow root của mục đó (dùng `R.getElementById`).
  - Dữ liệu trong JS: `LEX_BORED` (Lexi anh Hiếu), `TOPICS` (câu hỏi Part 1), `FRAME` (sườn Part 1), `D` (đề Part 2 Activities: flow + voc), `SAMPLES` (bài nói mẫu Part 2), `RULES` (quy tắc anh Hiếu dùng khi chữa bài).
  - Khối copy vào Google Docs: `<div class="doc" id="...">` + nút `<button class="btn" data-t="id">`. Định dạng Docs: Montserrat 11pt, dòng ý bắt đầu bằng "→ ", từ vựng dạng **Term** (pos): nghĩa (ví dụ).
- Mục Từ vựng và Anki (`initVocab`): gom từ `LEX_BORED`, `window.NB_V` (sổ tay), đề Part 2, `tu_moi` trong `localStorage spk_hist`, và từ tự thêm (`nho_vocab_custom`); xuất .txt Anki (tab, html, Basic, deck IELTS Speaking, cột 3 là tag). Từ mới thêm vào các mảng này sẽ tự vào bảng.
- `suon-va-bai-mau.html` (v1.20): sườn và bài mẫu Part 1/Part 2 (thay artifact cũ "Speaking: Sườn và bài mẫu"), mở từ nút "Sườn và bài mẫu" trên thanh trên. Thêm sườn/bài mẫu mới thì sửa file này.
- `CHANGELOG.md`: lịch sử phiên bản.

## Quy ước nội dung
- Chỉ dùng ý thật của Phúc; ý Claude tự thêm đánh dấu (*); chỗ chưa có ý ghi [ ].
- Part 1: trả lời thẳng (diễn đạt lại, tránh "Yes, I do…"), mở rộng 1–2 câu, 15–20 giây, 2–3 cụm Lexi của anh Hiếu.
- Part 2: 3 màn (bối cảnh và mục tiêu; một tình huống cụ thể; cảm xúc và kết), không liệt kê.
- Phúc là sinh viên kiến trúc năm 4, có studio riêng.
- Không xóa nội dung cũ của Phúc nếu chưa hỏi.

## Luyện nói (trang tĩnh)
- Ghi âm giọng thật bằng MediaRecorder song song với nhận diện chữ; có trình phát nghe lại và nút tải file; chọn giọng nhận diện (`spk_lang`). Chữ do Chrome nhận diện có thể sai, bản ghi là bản gốc để đối chiếu.
- Khi dán phản hồi, các cụm Lexi gợi ý của câu (`hints`) và `lexi_dung` được coi là "đã luyện": mục Từ vựng và Anki tự tick sẵn (`nho_vocab_auto`), có bộ lọc riêng, tag DaLuyen.
- Tab Lịch sử (v1.6): nhật ký dạng thẻ nhóm theo ngày (giờ, Part, câu hỏi, điểm, Lexi ✓/thử, đoạn nói, nhận xét mở rộng), ô thống kê đầu trang, khối MD thu gọn ở cuối.
- Chấm điểm trung thực (v1.6.1): Claude chỉ thấy chữ nên KHÔNG chấm phát âm (pronunciation null, nghe_am false); Fluency/Lexical/Grammar ghi là ước lượng. Muốn chấm có cơ sở: Phúc tải file ghi âm từ trang, gửi vào chat; Claude chạy Whisper (faster-whisper, model base.en, pip + HuggingFace chạy được trong workspace) lấy chữ chuẩn hơn Chrome, thời gian từng từ (đo ngắt nghỉ, tốc độ thật) và độ tin cậy từng từ (từ nào khó nghe); khi đó mới đặt nghe_am true. Vẫn không đánh giá được ngữ điệu, trọng âm một cách chắc chắn.
- Luyện lại (v1.7): `redo()` nạp lại đúng câu và Lexi; khu "Cần luyện lại" trong tab Lịch sử; `spk_done` lưu câu đã ổn.
- Vòng luyện (v1.8): `redoSame()` giữ nhận xét cũ, xóa ô nói; mỗi lần Copy tạo `pending` mới (lần nói mới); dán JSON không có `pending` thì cập nhật lần gần nhất: `fbv` (số bản), `rev` (bản cũ). `updateTrail()` hiện điểm các lần.
- Khôi phục phiên (v1.9): `saveSess()` ghi `spk_session` (câu, Lexi, chữ, pending); `restoreSession()` chạy sau `loadHist()`; `openAttempt(a)` mở lại một lần luyện từ chấm tròn hoặc Lịch sử.
- Lặp lại ngắt quãng (v1.10): `spk_sr` {câu: {step, due, log}}, mốc `INTV=[1,3,7,14,30]` ngày; `srEnsure` khi lưu lần chữa đầu, `srRate` khi Phúc tự đánh giá; banner `#srBan`. Từ vựng thì Anki lo lịch ôn riêng.
- Quy tắc cố định (v1.11): hằng `FIXED_RULES` trong index.html và file `quy-tac-cham-speaking.md` (giữ hai nơi khớp nhau). Phúc dán vào Instructions của Project; ô "Prompt gọn" (`spk_compact`) gửi bản ngắn dựa vào đó. Khi đổi quy tắc anh Hiếu phải sửa cả `RULES`, `FIXED_RULES` và file này.
- Mic (v1.12): `lastPart` giữ đoạn chưa chốt; `flushPart()` ghi nó vào ô chữ khi `onend` hoặc 1,5 giây sau khi bấm dừng, để không mất câu cuối.
- Phản hồi (v1.12): Claude chỉ trả một khối JSON, chấm và gợi ý ở mức band 5-7.
- Gửi chỉ file ghi âm (v1.14): nút `#audClaude` tải bản ghi với tên `IELTS__P<part>__<slug đề>__lexi-<slug1>_<slug2>__<ngày_giờ>.webm` (hàm `slug()`), đồng thời tạo `pending` (có trường `audio`). Nút `#audDir` (v1.16) chọn thư mục riêng bằng `showDirectoryPicker`, handle lưu IndexedDB `spk_fs`; `saveToDir()` ghi thẳng vào đó, không được thì tải về Downloads như cũ. Claude nhận file là chấm luôn theo mục AUDIO-ONLY MESSAGES trong quy tắc cố định, không hỏi lại.
- Nguồn chấm (v1.15): điểm dựa trên bảng tiêu chí Speaking chính thức của IELTS (mục SCORING SOURCES trong quy tắc cố định); dùng ngầm, không trích trong JSON (v1.16.1 BREVITY).
- Hai bản mẫu (v1.17): `ban_mau` = sườn + bài của Phúc đã sửa; `ban_mau_2` = cách nói khác, mỗi lần thêm từ/cách diễn đạt mới; `renderFb` hiện cả hai.
- Mic dùng Web Speech API (Chrome). Lịch sử lưu `localStorage` key `spk_hist` trên trình duyệt.
- Nút "Copy gửi Claude chữa" chép prompt (quy tắc anh Hiếu + bài nói) để Phúc dán vào chat; Claude chỉ trả một khối ```json; Phúc dán lại vào ô "Dán phản hồi" để lưu.
- Không đặt khóa API nào vào trang (kho là public).

## Phát hành phiên bản
1. Sửa `index.html`.
2. Tăng số phiên bản (MAJOR.MINOR.PATCH) ở nhãn `v...` cạnh logo trong `index.html` và sửa dòng "cập nhật dd/mm/yyyy hh:mm" ngay bên cạnh (giờ Việt Nam, lấy từ công cụ current_time vì đồng hồ máy chủ có thể lệch).
3. Ghi mục mới lên đầu CHANGELOG.md: ngày, Mới / Sửa / Bỏ.
4. Commit và push lên `main`. GitHub Pages tự cập nhật sau khoảng 1 phút.
5. Cập nhật lại file này nếu cấu trúc thay đổi.

## ⛔ Làm theo ảnh ref (Phúc, 17.12.2026, BẮT BUỘC)
Trước khi làm theo ảnh ref: phóng to ảnh, lập bảng cho từng thành phần (số lượng, ngang/dọc, kích thước và tỷ lệ, cách mỗi mép, khoảng cách giữa các cái, lớp trong/ngoài, xử lý góc). Số ước từ ảnh ghi là SUY LUẬN; không rõ thì hỏi. Làm xong đối chiếu lại từng dòng với ref.
