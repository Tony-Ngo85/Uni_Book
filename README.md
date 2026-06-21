# 🎧 AudioBook App

Ứng dụng Windows desktop biến PDF / DOCX / EPUB / ảnh scan thành sách nói (audiobook)
bằng AI, với chế độ đọc song song văn bản + audio, tra từ điển Anh–Việt ngay trong sách,
và tính năng chuyển sách sang **song ngữ**.

Chạy hoàn toàn local trên Windows — không cần cài Node, Python (trừ khi dùng TTS local),
hay build tool nào. Một file `.cmd` duy nhất, double-click là chạy.

---

## ✨ Tính năng

| Nhóm | Tính năng |
|---|---|
| **Đọc sách** | Import PDF / DOCX / EPUB / TXT / ảnh scan (OCR), tự nhận diện chương, đọc với cỡ chữ/giãn dòng tùy chỉnh |
| **Nghe sách** | Text-to-Speech qua OpenAI TTS (cần API key) hoặc **VieNeu-TTS / Piper chạy local** (không cần key, không cần internet) |
| **Đồng bộ** | Audio highlight đúng câu đang đọc theo thời gian thực |
| **Ghi chú** | Bôi đen đoạn văn tô màu, bookmark theo chương, sổ ghi chú tổng hợp |
| **🆕 Tra từ điển** | Click vào 1 từ tiếng Anh bất kỳ trong sách → popup hiện nghĩa tiếng Việt + định nghĩa tiếng Anh + phát âm. Có sổ từ vựng lưu lại các từ đã tra |
| **🆕 Song ngữ** | Bấm "Chuyển song ngữ" cho 1 chương → app tự dịch từng đoạn văn và chèn ngay bên dưới bản gốc, học tiếng Anh qua sách đang đọc |

---

## 🚀 Cài đặt & Sử dụng (người dùng cuối)

1. Vào [Releases](../../releases) tải bản zip mới nhất
2. Giải nén ra một thư mục bất kỳ
3. Double-click **`AudioBook_Setup.cmd`**
   - Lần đầu Windows có thể cảnh báo SmartScreen → chọn **More info → Run anyway** (bình thường với file không có chữ ký số)
4. App tự tạo shortcut có icon trên Desktop, lần sau chỉ cần mở shortcut đó

**Yêu cầu:** Windows 10/11 + Chrome hoặc Edge (có sẵn).

### Để dùng tính năng nghe (TTS)

- **Cách 1 — OpenAI (đơn giản nhất):** vào tab *Cài đặt* → nhập API key của OpenAI
- **Cách 2 — VieNeu-TTS local (miễn phí, offline):** cài Python 3.9+, sau đó:
  ```
  pip install vieneu --extra-index-url https://pnnbao97.github.io/llama-cpp-python-v0.3.16/cpu/
  ```
  Server sẽ tự khởi động cùng app, hoặc chạy thủ công file `vieneu_server.py` trong
  `%LOCALAPPDATA%\AudioBookApp`.

### Để dùng tính năng tra từ điển & song ngữ

Không cần cài thêm gì — dùng [Free Dictionary API](https://dictionaryapi.dev/) và
[MyMemory Translation](https://mymemory.translated.net/) miễn phí làm nguồn mặc định.
Nếu đã có OpenAI API key, app sẽ ưu tiên dùng để dịch tự nhiên và chính xác hơn.

---

## 🛠️ Build từ source (developer)

Toàn bộ app là **1 file HTML/CSS/JS duy nhất** (`src/AudioBookApp.html`) — không có
framework, không cần `npm install`. Mở thẳng file này bằng trình duyệt là chạy được app
(trừ phần tạo shortcut Desktop, vốn chỉ chạy qua launcher PowerShell).

```bash
git clone https://github.com/<your-username>/audiobook-app.git
cd audiobook-app
python scripts/build.py
```

Script `build.py` sẽ nén `src/AudioBookApp.html`, `src/app_icon.ico`,
`src/vieneu_server.py` thành base64, nhúng vào `dist/launcher.ps1` (PowerShell tự giải
nén ra `%LOCALAPPDATA%\AudioBookApp` khi chạy) và sinh `dist/AudioBook_Setup.cmd` để
double-click.

Lý do đóng gói theo kiểu này thay vì Electron/Tauri: máy build hiện tại không có
toolchain Windows native, nhưng PowerShell có sẵn trên mọi máy Windows nên đây là cách
phân phối 1-file đáng tin cậy nhất mà không cần người dùng cài thêm runtime.

### Cấu trúc thư mục

```
audiobook-app/
├── src/
│   ├── AudioBookApp.html   # Toàn bộ app: UI + logic (HTML/CSS/JS thuần)
│   ├── app_icon.ico        # Icon hiển thị trên shortcut Desktop
│   └── vieneu_server.py    # HTTP server nhỏ wrap VieNeu-TTS cho chế độ offline
├── scripts/
│   └── build.py            # Đóng gói src/ thành dist/launcher.ps1 + .cmd
├── dist/                   # Output sau khi build (không commit, xem .gitignore)
└── docs/                   # Ghi chú kỹ thuật, ảnh chụp màn hình
```

---

## 🔌 Nguồn dữ liệu / API bên thứ ba

| Dịch vụ | Dùng để | Cần API key? |
|---|---|---|
| [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech) | Giọng đọc chất lượng cao | ✅ Có |
| [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) | Giọng đọc local, offline (license Apache 2.0) | ❌ Không |
| [Free Dictionary API](https://dictionaryapi.dev/) | Định nghĩa tiếng Anh khi tra từ | ❌ Không |
| [MyMemory Translation](https://mymemory.translated.net/) | Dịch nhanh Anh→Việt | ❌ Không |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Đọc nội dung PDF | ❌ Không |
| [Mammoth.js](https://github.com/mwilliamson/mammoth.js) | Đọc nội dung DOCX | ❌ Không |
| [Tesseract.js](https://tesseract.projectnaptha.com/) | OCR ảnh / PDF scan | ❌ Không |

Tất cả request đi thẳng từ trình duyệt người dùng đến các dịch vụ trên — app không có
backend riêng, không thu thập hay lưu trữ dữ liệu người dùng ở đâu khác ngoài máy local
(`localStorage` / `IndexedDB`).

---

## 📄 License

[MIT](LICENSE) — tự do dùng, sửa, phân phối lại.
