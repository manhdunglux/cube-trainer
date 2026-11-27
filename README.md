# Cube Trainer – CFOP & Roux

Ứng dụng web học giải Rubik 3×3, cài được lên điện thoại và máy tính như một app (PWA), dùng được cả khi không có mạng.

- **Cách giải**: CFOP (Cross 17 · F2L 41 · OLL 57 · PLL 21 · kỹ thuật nâng cao) và Roux (42 CMLL). Mỗi case có hình, công thức, setup từ khối đã giải và trình phát từng bước.
- **Bấm giờ** kiểu csTimer: scramble random-state chuẩn WCA, quan sát 15 giây (tuỳ chọn), ao5/ao12/ao50/ao100, nhiều phiên, hình khối sau khi tráo.
- **Luyện tập**: rút case ngẫu nhiên, setup rồi giải, bấm giờ từng case.
- **Ký hiệu**: cube 3D quay mô phỏng tay người, hình bàn tay chỉ ngón thực hiện finger trick.
- **Chuỗi**: đếm ngày tập liên tiếp, lịch 18 tuần, biểu đồ tiến bộ theo ngày.

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `cube-trainer`), để **Public**.
2. Tải toàn bộ file trong thư mục này lên (kéo thả vào trang repo → **Commit changes**), giữ nguyên thư mục `icons/`.
3. Vào **Settings → Pages** → *Build and deployment* → Source: **Deploy from a branch** → Branch: **main**, thư mục **/ (root)** → **Save**.
4. Sau 1–2 phút, app chạy tại `https://<tên-tài-khoản>.github.io/cube-trainer/`.

## Cài vào điện thoại

**Android (Chrome)**: mở link GitHub Pages → menu ⋮ → **Cài đặt ứng dụng** (hoặc **Thêm vào màn hình chính**) → **Cài đặt**.

**iPhone / iPad (Safari)**: mở link bằng Safari → nút **Chia sẻ** → **Thêm vào MH chính** → **Thêm**. (Phải dùng Safari; Chrome trên iOS không cài được PWA ở mọi phiên bản.)

App mở toàn màn hình như app thường và vẫn chạy khi mất mạng sau lần mở đầu tiên.

## Cài vào máy tính

**Chrome / Edge (Windows, macOS, Linux)**: mở link GitHub Pages → biểu tượng **Cài đặt** (màn hình có mũi tên) ở cuối thanh địa chỉ → **Cài đặt**. App có biểu tượng riêng trên Desktop/Start menu/Launchpad.

**Chạy hoàn toàn offline từ máy (không cần GitHub)**: tải repo về, rồi trong thư mục chạy

```bash
python -m http.server 8000
```

và mở `http://localhost:8000`. Từ đây cũng có thể bấm **Cài đặt** như trên. (Mở trực tiếp `index.html` bằng cách nhấp đúp vẫn dùng được, nhưng không cài được thành app và không có chế độ offline.)

## Đăng nhập & đồng bộ giữa các thiết bị (tuỳ chọn, miễn phí)

Không bật thì app vẫn chạy, chỉ lưu trên từng máy. Muốn đăng nhập để điện thoại và máy tính dùng chung tiến độ:

1. Vào https://console.firebase.google.com → **Create a project** (đặt tên, ví dụ `cube-trainer`; có thể tắt Google Analytics).
2. **Build → Authentication → Get started** → tab *Sign-in method*: bật **Google** và **Email/Password**.
3. Cũng trong Authentication → **Settings → Authorized domains** → **Add domain**: `<tên-tài-khoản>.github.io`.
4. **Build → Firestore Database → Create database** → chọn vị trí (ví dụ `asia-southeast1`) → **Production mode**.
5. Tab **Rules** của Firestore: xoá nội dung cũ, dán nội dung file `firestore.rules` trong repo → **Publish**. (Quy tắc này đảm bảo mỗi người chỉ đọc/ghi được dữ liệu của chính mình.)
6. **Project settings** (bánh răng) → *Your apps* → biểu tượng **</>** (Web) → đặt tên → **Register app** → copy khối `firebaseConfig`.
7. Trên GitHub mở file `firebase-config.js` → biểu tượng bút chì → thay `window.FIREBASE_CONFIG = null;` bằng `window.FIREBASE_CONFIG = { ...cấu hình vừa copy... };` → **Commit changes**.
8. Mở lại app (có thể cần tải lại 2 lần) → góc trên bên phải có nút **Đăng nhập**. Đăng nhập cùng một tài khoản trên mọi thiết bị.

Lần đăng nhập đầu, dữ liệu đang có trên máy được gộp vào tài khoản. Đăng xuất vẫn giữ dữ liệu trên máy.

## Dữ liệu

Khi chưa đăng nhập, lịch sử giải, chuỗi ngày và trạng thái học lưu trong trình duyệt của từng thiết bị. Để chuyển sang thiết bị khác: **Chuỗi → Sao lưu dữ liệu → Xuất file sao lưu**, rồi trên máy kia chọn **Nhập file…** (dữ liệu được gộp, không ghi đè).

## Cập nhật app

Sửa `index.html` rồi commit lên GitHub. Lần mở tiếp theo khi có mạng, app tự lấy bản mới. Nếu thay đổi lớn, tăng `CACHE` trong `sw.js` (ví dụ `cube-trainer-v2`).

## Nguồn công thức

F2L/OLL/PLL: SpeedCube Australia, Speedsolving.com Wiki · CMLL: scheopner.com. Mọi công thức đã được kiểm tra bằng trình mô phỏng khối trước khi đưa vào.
