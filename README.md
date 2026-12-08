# KSCL Showroom · VinFast SAMCO Bình Tân

https://kscl.vinfastsamcobinhtan.com · bản **v3.6.3**

## Kiến trúc
Giao diện (GitHub Pages) → Apps Script (link `/exec` trong `config.js`) → Google Sheet + Drive.
Code Apps Script (`.gs`) **không** để ở repo này; bản lưu nằm ở repo riêng tư `samco-apps-script`.
App một file (`index.html`). Từ 3.6.2 dùng đủ bộ chung `samco-core/v1` như Phòng KD, Xe Demo: `style.css` (màu, chữ, nút, thẻ, form, bảng, tab), `api.js` (gọi máy chủ), `ui.js` (`$` = querySelector nên viết `$("#id")`, `esc`, `toast`, `store`, `appFoot`). `<style>` trong `index.html` chỉ còn phần riêng của KSCL (phiếu chấm, ảnh, bàn phím số, xem ảnh lớn). Ảnh chụp và báo cáo lưu trong thư mục Drive "Kiểm soát chất lượng".

## Đường dẫn
| Link | Ai dùng | Nội dung |
|---|---|---|
| `/` | Người kiểm, các bộ phận | Kiểm tra 105 tiêu chí VinFast SR_4_026 (Ngày / Tuần / Tháng), báo cáo + PDF, việc cần xử lý |
| `/?trang=khac-phuc` | Bộ phận được giao lỗi | Cập nhật khắc phục |
| `/quanly`, `/khac-phuc` | link cũ | Tự chuyển về đúng trang |

## File
| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ giao diện |
| `config.js` | Link `/exec` của Apps Script |
| `version.json` | Số phiên bản hiện tại (app so sánh để báo "Đã có bản mới") |
| `icon.svg`, `icon-180.png`, `favicon.ico` | Biểu tượng |
| `logo.png` | Logo SAMCO trên báo cáo |
| `quanly.html`, `khac-phuc.html` | Trang chuyển hướng |
| `CNAME` | Tên miền |

## Google Sheet
`TieuChi` (105 tiêu chí, cột Lộ trình) · `AnhMau` (64 ảnh mẫu, cột Mã tiêu chí) · `BoPhan` · `Xe` · `BaoCao` · `ChiTiet` · `ViecCanXuLy`

## Cập nhật
1. Sửa Apps Script → Lưu → Triển khai → Quản lý các bản triển khai → bút chì → **Phiên bản mới** → Triển khai. Link `/exec` giữ nguyên.
2. Tải file giao diện lên repo này (nhánh `main`). GitHub Pages cập nhật sau 1–2 phút.
3. Đổi link Apps Script: chỉ sửa `config.js`.

## Phiên bản
- v3.6.3 (08/12/2026): sửa lỗi 3.6.2 "null is not an object (CR.checkpoints)" khi bấm Ngày/Tuần/Tháng, Nhóm trực hoặc Xem kết quả lúc tiêu chí chưa tải xong. Nút Lưu kết quả khóa tới khi tải xong.
- v3.6.2 (12/2026): giao diện theo samco-core: nạp `style.css` + `ui.js`, bỏ phần CSS trùng; thanh tab, nút, chip trạng thái, KPI, form, bảng, chân trang giống Phòng KD và Xe Demo. Không đổi Apps Script (vẫn 3.6.x).
- v3.6 (03/12/2026): chạm 2 lần không phóng to; gọi máy chủ qua samco-core `api.js`; chân trang hiện phiên bản máy chủ (đỏ "chưa cập nhật" khi Apps Script cũ hơn). Cần Apps Script 3.6: đọc/ghi cột theo tên tiêu đề, menu KSCL → Kiểm tra tiêu đề cột.
- v3.5 (17/11/2026): mã truy cập 4 số (tự đổi từ mã 6 số); mở lại vào thẳng trang của mình; ảnh gửi lỗi có nút Thử lại; bỏ 2 lệnh xóa dữ liệu khỏi menu; sao lưu hằng tuần, sheet _Log; chân trang phiên bản.
- v3.4: ảnh chụp theo từng tiêu chí; tự xóa phiếu nháp cũ hơn 60 ngày; link Apps Script chuyển sang `config.js`.
- v3.2: bộ tiêu chí VinFast SR_4_026, lộ trình 13 khối, 64 ảnh mẫu, điểm VinFast x/105 + PDF.
- v2: giao lỗi, hạn xử lý, khắc phục, xác nhận.
