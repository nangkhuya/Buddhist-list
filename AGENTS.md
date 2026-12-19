# Project Rules

## Git Commit & Push Rules

Khi được yêu cầu commit hoặc làm việc với Git, bạn PHẢI tuân thủ nghiêm ngặt các quy tắc sau:

1. **Kiểm tra trước khi hành động (Bắt buộc):**
   - Luôn chạy `git status` và `git diff` (hoặc `git diff --staged`) để xem toàn bộ thay đổi trước khi stage/commit.
   - Tuyệt đối không dùng `git add .` hoặc `git add -A` một cách mù quáng; hãy chỉ định rõ từng file liên quan (`git add <file1> <file2>`).

2. **Bảo mật & File rác:**
   - KHÔNG BAO GIỜ commit các file nhạy cảm (`.env`, `.env.*`, API key, token, credentials, private key).
   - KHÔNG commit file build, cache, hoặc phụ thuộc (`node_modules/`, `dist/`, `build/`, `.DS_Store`, file log/temp). Nếu thấy file nhạy cảm hoặc rác chưa nằm trong `.gitignore`, hãy dừng lại và cảnh báo người dùng.

3. **Quy chuẩn Commit Message (Conventional Commits):**
   - Viết ngắn gọn, rõ ràng theo định dạng: `<type>(<scope>): <mô tả ngắn>`
   - Các `type` hợp lệ: `feat`, `fix`, `refactor`, `style`, `docs`, `chore`, `test`, `perf`.
   - Nếu có nhiều thay đổi không liên quan đến nhau, hãy đề xuất tách thành từng commit riêng theo nhóm logic.

4. **Quyền xác nhận (Human-in-the-loop):**
   - Trước khi chạy `git commit`, hãy trình bày: (1) Danh sách file sẽ stage, (2) Tóm tắt ngắn thay đổi, (3) Commit message đề xuất — và chờ người dùng duyệt.
   - KHÔNG BAO GIỜ tự ý chạy `git push`, `git push --force`, `git reset --hard`, `git rebase`, hoặc xóa nhánh khi chưa có lệnh rõ ràng từ người dùng.
