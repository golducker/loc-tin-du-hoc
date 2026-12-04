# loc-tin-du-hoc

Skill cho AI để lọc tin du học từ bài đăng của trường, quỹ học bổng, group và page. Skill làm 4 việc:

- Chia bài vào 3 nhóm: **Học bổng**, **Cuộc thi**, **Tấm gương / hồ sơ nổi bật**. Câu hỏi, quảng cáo và tin hết hạn bị loại.
- Lấy tên cơ hội, đơn vị, đối tượng, hạn nộp và link. Thiếu thì để trống, không bịa.
- Chấm độ hot bằng cách so tương tác của mỗi bài với một bài bình thường của chính nguồn đó, rồi chia thành *Rất hot*, *Hot* và *Thường*.
- Trả kết quả gồm một đoạn tóm tắt (tin cần báo ngay, tin sắp hạn, nhóm được quan tâm nhất) và một bảng 18 cột cố định.

Kết quả đổ về đâu (Google Sheet, Excel, email hay ngay trong chat) là do bạn nói với AI mỗi lần chạy.

## Cài đặt bằng 1 prompt

Dùng cho Claude Code, Codex hoặc AI nào chạy được lệnh trên máy. Dán nguyên prompt này vào:

```text
Cài skill "loc-tin-du-hoc" từ https://github.com/golducker/loc-tin-du-hoc cho tôi:
1. Chọn thư mục đích theo AI bạn đang là:
   - Claude Code: ~/.claude/skills/loc-tin-du-hoc
   - Codex: ~/.agents/skills/loc-tin-du-hoc
   - AI khác: thư mục skill mà bạn tự đọc khi khởi động. Nếu bạn không có thư mục như vậy, dừng lại và báo tôi.
2. Nếu thư mục đích chưa có, chạy: git clone https://github.com/golducker/loc-tin-du-hoc <thư mục đích>
   Nếu đã có và là bản clone của repo này, chạy git pull trong đó để cập nhật. Nếu đã có mà không phải repo này, dừng lại và hỏi tôi, không ghi đè.
3. Kiểm tra có đủ SKILL.md và 3 file trong references/ (nguon.md, moc-tuong-tac.md, vi-du.md).
4. Báo tôi đường dẫn đã cài và nhắc tôi mở phiên mới để skill được nạp. Không sửa file nào khác trên máy.
```

Cập nhật bản mới: dán lại đúng prompt trên.

## Dùng với ChatGPT, Gemini (bản web)

1. Tải repo về: nút **Code → Download ZIP**, rồi giải nén.
2. Tạo GPT tùy chỉnh (ChatGPT) hoặc Gem (Gemini).
3. Dán toàn bộ nội dung `SKILL.md` vào phần **Instructions**.
4. Tải 3 file trong `references/` lên phần **Knowledge**.

AI không có phần hướng dẫn cố định: dán `SKILL.md` ở đầu cuộc trò chuyện, rồi dán bài cần lọc.

## Cách dùng

Ví dụ câu lệnh:
- "Lọc tin du học từ các bài này: ..." (dán bài, link hoặc file CSV)
- "Quét nguồn tuần này, đổ kết quả vào <link Google Sheet>"
- "Tin nào đang hot?"

Lần đầu dùng với một AI mới, hãy cho nó chạy ví dụ trong `references/vi-du.md` rồi so với kết quả đúng ghi trong file đó.

## Các file

| File | Nội dung |
|---|---|
| `SKILL.md` | Toàn bộ cách lọc, chấm điểm và trình bày kết quả |
| `references/nguon.md` | Nguồn nên quét và cách đếm tương tác trên từng nền tảng |
| `references/moc-tuong-tac.md` | Mức tương tác của một bài bình thường ở từng nguồn, dùng để chấm hot |
| `references/vi-du.md` | Ví dụ có sẵn đáp án, dùng để kiểm AI |

## Lưu ý

- Hạn nộp do AI đọc có thể sai. Luôn kiểm ở trang chính thức trước khi đăng lại; cột `can_xac_minh` có sẵn để đánh dấu việc này.
- Skill không đăng bài, không bình luận, không gửi email nếu bạn không nêu rõ người nhận.
- Mốc tương tác lấy từ dữ liệu tháng 8 đến 11/2026. Sau khi chạy đủ lâu, skill tự tính lại mốc từ dữ liệu của bạn.
