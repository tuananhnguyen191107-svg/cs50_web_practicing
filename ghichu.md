# CS50W - Lecture 1 - Git: Tổng hợp lệnh (tới mốc ~00:34:12)

Nguồn tham chiếu: [CS50W - Lecture 1 - Git](https://www.youtube.com/watch?v=NcoBAfJ6l2Q) (mốc hiện tại: `34:12 / 53:15` - phần `git log` / `git reset`, trước khi sang **Merge Conflicts & Branching**).

## Bảng tổng hợp lệnh

| Lệnh | Ý nghĩa / Công dụng | Mốc tham chiếu |
|---|---|---|
| `git clone <URL>` | Tải repository từ GitHub về máy | `00:09:30` |
| `ls` | Liệt kê file và thư mục hiện có (macOS/Linux/Git Bash; trên PowerShell dùng `dir`) | `00:09:58` |
| `cd <folder>` | Di chuyển vào thư mục | `00:10:24` |
| `touch <file>` | Tạo file mới trống (macOS/Linux/Git Bash) | `00:11:07` |
| `git add <file>` | Đưa file vào staging area để chuẩn bị commit | `00:14:18` |
| `git commit -m "<msg>"` | Lưu snapshot các file đã stage kèm thông điệp | `00:15:05` |
| `git status` | Xem trạng thái working tree, staging và upstream | `00:18:25` |
| `git push` | Đẩy các commit local lên remote (GitHub) | `00:19:12` |
| `git commit -am "<msg>"` | Stage tất cả file đã sửa (đang được track) và commit luôn | `00:22:52` |
| `git pull` | Tải và gộp thay đổi mới nhất từ remote về máy | `00:26:15` |
| `git log` | Xem lịch sử commit (hash, tác giả, ngày, message) | `00:34:00` |
| `git reset --hard <hash>` | Đưa repo về trạng thái của một commit cũ (xóa thay đổi sau đó) | `00:34:50` |
| `git reset --hard origin/master` | Reset repo local về đúng trạng thái trên remote (`origin/main` nếu repo dùng `main`) | `00:35:28` |

## Ghi chú thực hành trên Windows (PowerShell)

- **Nhánh mặc định:** Repo mới trên GitHub dùng `main` thay vì `master` (video cũ dùng `master`).
- **Push lần đầu & đặt upstream:**
  ```powershell
  git push -u origin main

## Phần còn lại (từ ~00:34:12 đến hết video - 53:15)

### Lệnh Git bổ sung

| Lệnh | Ý nghĩa / Công dụng | Mốc tham chiếu |
|---|---|---|
| `git branch` | Liệt kê các nhánh hiện có và đánh dấu `*` ở nhánh đang đứng | `00:40:47` |
| `git checkout -b <branch>` | Tạo nhánh mới và chuyển sang nhánh đó ngay | `00:41:09` |
| `git checkout <branch>` | Chuyển sang một nhánh đã tồn tại | `00:42:29` |
| `git merge <branch>` | Gộp thay đổi từ `<branch>` vào nhánh hiện tại | `00:43:57` |

### Merge Conflicts (Xung đột khi gộp)

- Xảy ra khi hai nhánh (hoặc local và remote) cùng sửa **cùng một dòng** trong cùng một file.
- Git chèn các marker: `<<<<<<<`, `=======`, `>>>>>>>` kèm hash commit.
- Cách xử lý: mở file → chọn/kết hợp nội dung mong muốn → xóa toàn bộ marker → `git commit -am "fix merge conflict"` → `git push`.

### Branching Workflow

- **HEAD:** Con trỏ cho biết nhánh/snapshot bạn đang làm việc hiện tại.
- Tách nhánh để thử nghiệm hoặc sửa bug mà không làm hỏng nhánh chính (`main` / `master`), sau đó `git merge` lại.

### Tính năng GitHub nâng cao

- **Fork & Pull Request:** Tạo bản sao repo mã nguồn mở về tài khoản của bạn để chỉnh sửa, rồi gửi Pull Request đề xuất gộp ngược lại.
- **GitHub Pages:** Lưu trữ và deploy website tĩnh miễn phí từ repository (thường theo quy ước `<username>.github.io`, có thể bật trong **Settings**).