# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách `tasks`, đúng phạm vi công việc được giao. | `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi tên thuộc tính `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi công việc được giao. | `git add src/filters.js` |
| `src/app.js` | Bỏ (khôi phục về commit trước) | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi yêu cầu đổi tên trường. | `git restore package.json src/app.js` |
| `package.json` | Bỏ (khôi phục về commit trước) | Agent tự ý thêm `"version": "1.0.1"` ngoài phạm vi yêu cầu đổi tên trường. | `git restore package.json src/app.js` |
| `src/tasks.backup.js` | Bỏ (xóa tệp thừa) | Tệp sao lưu do agent tự tạo thêm (untracked), không thuộc phạm vi công việc và gây rác repo. | `Remove-Item src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm trong thư mục `data/` (được `.gitignore` bỏ qua), cần giữ nguyên vẹn và không commit lên git. | Không đụng vào; kiểm tra bằng `git status --short --ignored` |

## Commit kết quả

- Commit chỉ gồm `src/filters.js` và `src/tasks.js` với thông điệp `Đổi tên trường ngày hạn thành dueDate` (`git commit -m "Đổi tên trường ngày hạn thành dueDate"`).
