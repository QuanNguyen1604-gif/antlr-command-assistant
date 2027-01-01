# ANTLR Command Assistant

🇬🇧 [English version](README.md)

Trợ lý cá nhân nhỏ hiểu các câu lệnh tiếng Anh đơn giản như `show weather vung tau 16/12/2024` hay `set pomodoro 25`. Câu lệnh được phân tích bằng văn phạm phi ngữ cảnh viết bằng **ANTLR 4**, được visitor chuyển thành đối tượng lệnh, rồi chuyển tới các module lịch, thời tiết và Pomodoro. Đồ án môn Nguyên lý Ngôn ngữ Lập trình (PPL).

## Các phiên bản trong repo
| Thư mục | Mô tả |
|---|---|
| `ppl_assistant_refined/` | Bản chính: chat trên terminal, chạy một lệnh, giao diện Tkinter và test |
| `Khaku/ppl_assistant_refined Khaku ver/` | Bản của thành viên nhóm: thêm giao diện web Flask và lấy thời tiết thật từ OpenWeather (tùy chọn) |

Mỗi thư mục có README chi tiết riêng.

## Cách chạy (bản chính)
**Cần cài:** Python 3.9 trở lên.

```bash
cd ppl_assistant_refined
pip install -r requirements.txt
python main.py --chat                                        # chat trên terminal
python main.py --command "show weather vung tau 16/12/2024"  # chạy một lệnh
python main.py --gui                                         # cửa sổ Tkinter
python -m pytest -q                                          # chạy test (cần pip install pytest)
```

## Cách chạy (bản Khaku)
```bash
cd "Khaku/ppl_assistant_refined Khaku ver"
pip install -r requirements.txt flask
python main.py --web        # rồi mở http://127.0.0.1:5000
```
Muốn lấy thời tiết thật: đặt biến môi trường `OPENWEATHER_API_KEY` trước khi chạy. Không đặt thì chương trình dùng dữ liệu mẫu trong `data/`.

## Ví dụ lệnh
```text
show calendar 30/12/2024
show weather vung tau 16/12/2024
tell weather quang ngai sunny 17/12/2024
set pomodoro 25
start pomodoro
set event 13:30 04/01/2025
```

## Cách hoạt động
1. `Cfg.g4` định nghĩa ngôn ngữ lệnh; ANTLR sinh ra lexer và parser (đã sinh sẵn trong `assistant/generated/`).
2. Câu nhập vào được phân tích thành cây cú pháp.
3. Visitor trích xuất ý định và các trường thành một `Command`.
4. Response engine chuyển lệnh tới module phù hợp.
