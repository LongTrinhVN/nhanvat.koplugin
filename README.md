# Nhân vật (AI): plugin KOReader cho Kindle

Đang đọc sách mà quên nhân vật này là ai? **Bôi đen tên → bấm "Nhân vật"** để xem người đó là ai, làm gì. Tên viết tắt (như TSMC, EUV) cũng tra được. Chỉ hiện những gì đã xuất hiện **trước chỗ bạn đang đọc**, nên không bị lộ nội dung phía sau.

**Cần dịch sách tiếng Anh sang tiếng Việt (kèm sẵn thông tin nhân vật)?** Dùng web dịch: [https://epub-translator-english2vietnamese.streamlit.app/](https://epub-translator-english2vietnamese.streamlit.app/) (mã nguồn: [Epub-translator](https://github.com/LongTrinhVN/Epub-translator)).

> Trạng thái: chưa kiểm chứng đầy đủ trên máy Kindle thật. Nếu gặp lỗi, xem mục "Gặp sự cố" bên dưới.

## 1. Cài đặt

1. Tải repo này về (nút **Code → Download ZIP**) và giải nén.
2. Chép **thư mục `nhanvat.koplugin`** (bên trong, có `main.lua` và `_meta.lua`) vào thư mục `koreader/plugins/` trên Kindle (nối Kindle với máy tính bằng cáp USB).
3. Mở lại KOReader. Vào **Tools (biểu tượng bánh răng/công cụ) → Nhân vật (AI)**. Thấy mục này là cài xong.

Chép sai chỗ là lỗi hay gặp nhất: bên trong `koreader/plugins/nhanvat.koplugin/` phải thấy ngay file `main.lua`.

## 2. Nhập API key (chỉ cần khi plugin phải hỏi AI)

Plugin dùng Gemini miễn phí của Google. Lấy key tại Google AI Studio (aistudio.google.com), rồi:

1. Trên Kindle, bật wifi, vào **Tools → Nhân vật (AI) → Đặt API key mới (quét QR)**.
2. Dùng điện thoại (cùng wifi) quét mã QR, dán key vào trang hiện ra, bấm gửi.
3. Kiểm tra: **Tools → Nhân vật (AI) → Trạng thái / API key**.

Đừng gửi key cho người khác hay dán lên mạng.

## 3. Cách dùng

**Cách A: sách đã được dịch bằng [Epub-translator](https://epub-translator-english2vietnamese.streamlit.app/) (khuyên dùng)**
Bật tuỳ chọn *Nhân vật* khi dịch. Thông tin nhân vật nằm sẵn trong file EPUB. Bạn chỉ cần bôi đen tên rồi bấm **Nhân vật**. Không cần wifi, không cần API key, không cần quét.

**Cách B: quét cả sách một lần, rồi tra offline**
Vào **Tools → Nhân vật (AI) → Quét cả sách**. Cần wifi lúc quét; có thể tạm dừng và quét tiếp. Quét xong thì tra không cần mạng. Muốn quét lại thì chọn **Xóa dữ liệu quét + bộ nhớ đệm**.

**Cách C: tra trực tiếp, không quét**
Bôi đen tên nhân vật, bấm **Nhân vật**. Plugin đọc các trang trước đó và hỏi AI (cần wifi). Mục **Đọc ngược** là số trang plugin đọc lại để hiểu ngữ cảnh.

Nếu một từ vừa là tên người vừa là từ viết tắt, kết quả hiện đánh số: 1. người, 2. viết tắt.

## Gặp sự cố

| Triệu chứng | Cách xử lý |
|---|---|
| Không thấy mục "Nhân vật (AI)" | Kiểm tra thư mục đặt đúng `koreader/plugins/nhanvat.koplugin/main.lua`, rồi khởi động lại KOReader. |
| "Chưa tìm thấy API key" | Làm lại mục 2. Hoặc tự tạo file `koreader/settings/nhanvat.json`: `{"provider":"gemini","gemini_api_key":"KEY CỦA BẠN"}` |
| Lỗi 429 | Hết hạn mức miễn phí tạm thời; chờ rồi thử lại. |
| Lỗi 503 | Máy chủ Google đang bận; plugin tự thử lại, nếu vẫn lỗi thì thử sau. |
| Mã QR không mở được | Điện thoại và Kindle phải cùng wifi. Nếu vẫn không được, dùng cách tạo file `nhanvat.json` ở trên. |
| Dòng "Dữ liệu trong sách" ghi "không có" với sách đã dịch bằng Epub-translator | Kiểm tra bạn tải EPUB sau khi đã bật tuỳ chọn *Nhân vật*; mở **Trạng thái / API key** để xem. |

## Chọn model (tuỳ chọn)

Mặc định là `gemini-3.5-flash-lite`. Muốn đổi, thêm dòng `"model"` vào `koreader/settings/nhanvat.json`. Lưu ý: đặt lại key bằng QR sẽ ghi đè file này và xoá dòng `model`.

## Dữ liệu lưu ở đâu

Trong `koreader/settings/`: `nhanvat.json` (key, model), `nhanvat_<tên sách>.lua` (dữ liệu quét từng sách), `nhanvat_cache.lua` (kết quả đã tra). Xoá plugin không xoá các file này.
