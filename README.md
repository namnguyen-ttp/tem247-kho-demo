# TEM247 · Kho demo (GitHub: namnguyen-ttp/tem247-kho-demo · chủ: Nam Nguyễn)

Nơi chứa các ứng dụng demo cho kỹ thuật test và đi demo khách. Đẩy lên nhánh `main` là GitHub Pages (Settings → Pages → Deploy from branch: main, thư mục /root) tự cập nhật link sau 1–2 phút.

Link kho demo: https://namnguyen-ttp.github.io/tem247-kho-demo/

## Quy tắc đặt tên dự án
- Mã dự án: `NN-xx` (NN-01, NN-02, ...) + tên ngắn tiếng Việt.
- Thư mục: `nnxx-ten-ngan` (không dấu, gạch ngang). VD: `nn01-serial-npp`.
- Mỗi thư mục có: `index.html` (phần mềm), `huong-dan.html` (hướng dẫn kỹ thuật), `video/`, file gửi khách.
- Thêm dự án mới: thêm 1 dòng vào mảng `P` trong `index.html`.

## Danh sách dự án
| Mã | Tên | Thư mục | Phiên bản |
|---|---|---|---|
| NN-01 | Quản lý Serial NPP | nn01-serial-npp | 1.0.0 (14/12/2026) |
| NN-02 | Nam Nguyễn Label | repo riêng: tem247-nn02-nam-nguyen-label (bản thử: nam-nguyen-label--thu-lziinaoz.web.app · bản thật: intem.namnguyeninfotech.com) | bản đang chạy |

## Cập nhật phiên bản
1. Sửa phần mềm, tăng `APP.ver` + ghi `APP.moi` (có gì mới) trong `index.html` của dự án.
2. Nếu đổi dữ liệu demo: đổi `demoVer` → máy kỹ thuật đang dùng dữ liệu demo tự nạp lại.
3. Ghi lịch sử vào mục 6 của `huong-dan.html`.
4. Không để mật khẩu thật, khóa bí mật hay dữ liệu thật của khách trong kho này (kho công khai).
