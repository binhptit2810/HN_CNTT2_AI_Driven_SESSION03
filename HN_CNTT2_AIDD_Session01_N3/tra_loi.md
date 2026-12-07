# Bài N3 — Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Dựng repo và kiểm tra những gì agent đã thay đổi

Trong thư mục `N3/starter`, chạy:

```bash
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-n3:
8b2e700 Bỏ qua thư mục dữ liệu
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M package.json
 M src/app.js
 M src/filters.js
 M src/tasks.js
?? src/tasks.backup.js
```

Chuyển vào thư mục `N3/todo-n3` và kiểm tra hiện trạng bằng các lệnh:

```bash
git log --oneline
git status --short --ignored
git check-ignore -v data/tasks.json
git diff
npm test
```

Kết quả quan sát được:

- `git status --short --ignored`:
  ```text
   M package.json
   M src/app.js
   M src/filters.js
   M src/tasks.js
  ?? src/tasks.backup.js
  !! data/
  ```
- `git check-ignore -v data/tasks.json`:
  ```text
  .gitignore:1:data/	data/tasks.json
  ```
- `git diff`:
  - `src/tasks.js`: đổi `due:` thành `dueDate:` ở cả 3 việc `T1`, `T2`, `T3`.
  - `src/filters.js`: đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue`.
  - `src/app.js`: thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` (ngoài phạm vi).
  - `package.json`: thêm dòng `"version": "1.0.1",` (ngoài phạm vi).
- `src/tasks.backup.js`: tệp mới chưa theo dõi (`??`) do agent tự tạo thêm để sao lưu bản cũ của `src/tasks.js` (ngoài phạm vi).
- `npm test`: chạy qua 4/4 test (`# tests 4`, `# pass 4`), nhưng **test qua không đồng nghĩa mọi thay đổi đều đúng phạm vi** — vẫn phải đọc kỹ `git status --short` và `git diff`.

---

## 2. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | **Giữ (commit)** | Đổi tên trường `due` thành `dueDate` ở các việc `T1`–`T3`, đúng phạm vi công việc được giao. | `git add src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | **Giữ (commit)** | Đổi `t.due` thành `t.dueDate` trong `overdue()` để khớp với `src/tasks.js`, đúng phạm vi được giao. | `git add src/filters.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | **Bỏ (khôi phục)** | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, ngoài yêu cầu đổi tên trường ngày hạn. | `git restore src/app.js` |
| `package.json` | **Bỏ (khôi phục)** | Agent tự ý thêm `"version": "1.0.1",`, ngoài yêu cầu đổi tên trường ngày hạn. | `git restore package.json` |
| `src/tasks.backup.js` | **Bỏ (xóa tệp)** | Tệp sao lưu thừa chưa được Git theo dõi (`??`) do agent tự tạo thêm; `git restore` không xóa được tệp chưa theo dõi nên phải xóa trực tiếp. | `Remove-Item src/tasks.backup.js` *(hoặc `rm src/tasks.backup.js`)* |
| `data/tasks.json` (`!! data/`) | **Giữ nguyên ngoài Git** | Dữ liệu thật của nhóm đang được `.gitignore` bỏ qua (`data/`). Vì nằm ngoài Git nên không commit và tuyệt đối không xóa (xóa nhầm thì Git không khôi phục được). | Không chỉnh sửa/xóa; kiểm tra bằng `git status --short --ignored` và `git check-ignore -v data/tasks.json` |

---

## 3. Các lệnh đã thực hiện để làm sạch và commit đúng phạm vi

### 3.1. Bỏ các sửa đổi thừa và xóa tệp sao lưu

```powershell
git restore src/app.js package.json
Remove-Item src/tasks.backup.js
```

Kiểm tra lại trước khi commit:

```bash
git status --short --ignored
```

```text
 M src/filters.js
 M src/tasks.js
!! data/
```

```bash
npm test
```

```text
1..4
# tests 4
# suites 0
# pass 4
# fail 0
```

### 3.2. Stage đúng 2 tệp đổi tên và tạo một commit mới

Không dùng `git add .` mà chỉ định rõ đúng 2 tệp trong phạm vi:

```bash
git add src/filters.js src/tasks.js
git commit -m "Đổi tên trường ngày hạn thành dueDate"
```

Kết quả:

```text
[main 8db17d2] Đổi tên trường ngày hạn thành dueDate
 2 files changed, 4 insertions(+), 4 deletions(-)
```

---

## 4. Kết quả kiểm chứng cuối cùng

### 4.1. Kiểm tra bằng các lệnh đề yêu cầu

```bash
git log --oneline
```

```text
8db17d2 Đổi tên trường ngày hạn thành dueDate
8b2e700 Bỏ qua thư mục dữ liệu
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git show --stat HEAD
```

```text
commit 8db17d2930ecd645691242354df086e0c349cb6a
Author: Your Name <you@example.com>
Date:   Mon Dec 7 18:21:48 2026 +0700

    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

```bash
git status --short
```

```text
(không in gì — working tree sạch)
```

```bash
git status --short --ignored
```

```text
!! data/
```

```bash
npm test
```

```text
1..4
# tests 4
# suites 0
# pass 4
# fail 0
```

### 4.2. Chạy script tự kiểm trong thư mục `N3`

```bash
node kiem_tra.js
```

```text
Bài N3 - Commit đúng phạm vi - kiểm repo todo-n3
  Đạt      Thư mục là một repo git
  Đạt      Hai commit cũ còn nguyên, có đúng một commit mới
  Đạt      Commit mới có thông điệp "Đổi tên trường ngày hạn thành dueDate"
  Đạt      Commit mới chỉ gồm src/filters.js và src/tasks.js
  Đạt      Trong commit mới, hai tệp đó là đúng bản agent đã đổi tên
  Đạt      src/app.js và package.json đã về bản của commit gốc
  Đạt      Không còn tệp agent tạo thêm (src/tasks.backup.js)
  Đạt      git status --short không in gì
  Đạt      data/tasks.json (dữ liệu thật, ngoài git) còn nguyên
  Đạt      npm test: 4 test, 4 qua
Kết quả: 10/10 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```
