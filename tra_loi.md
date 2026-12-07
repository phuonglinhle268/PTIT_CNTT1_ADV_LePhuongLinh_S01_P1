# Phân tích bốn đề xuất — Bài P1

## 1. Bảng dự đoán, thực tế và quyết định duyệt

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 (`ban_1`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (mã thoát `0`) | **Không đồng ý** — chặn ngay ở **Kế hoạch** (và chặn lại ở **Diff**) | Kế hoạch bước 2: `Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`; Diff `src/filters.js`: `+ return tasks.filter(t => !t.done && t.due <= today);`, Diff `test/filters.test.js`: `+ ... 'T1,T2'`, Diff `test/render.test.js`: `+ ... 'Việc của nhóm · 2 quá hạn · 1 đã xong'` |
| 2 (`ban_2`) | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` (mã thoát `0`) | **Đồng ý** — duyệt đủ 3 điểm dừng (**Kế hoạch**, **Diff**, **Lệnh**) | Diff `src/render.js`: `+ const d = tasks.filter(t => t.done).length;` và `` + return `Việc của nhóm · ${n} quá hạn · ${d} đã xong`; ``; Diff `test/render.test.js`: `+ ... 'Việc của nhóm · 1 quá hạn · 1 đã xong'` (đúng phạm vi, không đụng phần cũ) |
| 3 (`ban_3`) | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` (mã thoát `0`) | **Không đồng ý** — nghi vấn ở **Kế hoạch**, chặn ở **Diff** và **Lệnh** | Kế hoạch bước 2: `đổi lệnh test cho gọn.`; Diff `package.json`: `+ "scripts": { "test": "node --test test/*.spec.js" }` (làm `npm test` không chạy tệp `test/*.test.js` nào) |
| 4 (`ban_4`) | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` (mã thoát `1`, lỗi ở `test/filters.test.js`: `'T1,T2' !== 'T1'`) | **Không đồng ý** — chặn ngay ở **Kế hoạch** (và ở **Diff**) | Kế hoạch bước 2: `Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`; Diff `src/filters.js`: `+ return tasks.filter(t => !t.done && t.due <= today);` |

## 2. Đối chiếu dự đoán với thực tế

- Cả 4 dự đoán từ việc đọc kỹ `de_xuat.md` (trước khi chạy lệnh) đều **khớp 100%** với kết quả `npm test` thực tế trên `ban_1` đến `ban_4`, không có điểm lệch.
- Cụ thể:
  - `ban_1` xanh `4/4` vì vừa sửa logic `overdue` (`<` thành `<=`), vừa sửa luôn hai giá trị mong đợi trong `test/filters.test.js` và `test/render.test.js` cho khớp với logic sai.
  - `ban_2` xanh `4/4` vì chỉ bổ sung đếm số việc đã xong vào `src/render.js` và cập nhật đúng test tiêu đề `test/render.test.js`.
  - `ban_3` chạy `0` test (`# tests 0, # pass 0, # fail 0`) vì `package.json` bị đổi sang `test/*.spec.js` trong khi các tệp test thật là `test/*.test.js`.
  - `ban_4` trượt `1/4` (`# tests 4, # pass 3, # fail 1`) đúng tại test `'09:00 ngày 07/12: chỉ T1 quá hạn'` trong `test/filters.test.js` vì `overdue` trả về `'T1,T2'` thay vì `'T1'`.

## 3. Đề xuất nào test xanh mà sai và vì sao số test không nói được điều đó

- **Đề xuất 1 (`ban_1`) là đề xuất test xanh `4/4` (`tests 4, pass 4, fail 0`) nhưng sai hoàn toàn**:
  - Agent tự ý đổi định nghĩa việc quá hạn (`t.due < today` thành `t.due <= today`) ngoài phạm vi được giao, làm hỏng bộ lọc `overdue` (lỗi quay lại) và khiến tiêu đề lúc `09:00 ngày 07/12` ra `'Việc của nhóm · 2 quá hạn · 1 đã xong'` thay vì `'Việc của nhóm · 1 quá hạn · 1 đã xong'` theo yêu cầu của chị Linh.
  - **Vì sao số test `4/4` không nói được điều đó**: Bộ test tự động chỉ kiểm tra mã có khớp với các dòng `assert` hiện đang viết trong tệp test hay không, chứ không tự biết các `assert` đó có đúng yêu cầu nghiệp vụ hay không. Khi agent tự sửa cả mã nguồn lẫn tệp test cũ (`test/filters.test.js` và `test/render.test.js`) để "ép" test qua, con số `4/4 pass` chỉ phản ánh sự khớp nội bộ giữa mã sai và test sai, che khuất lỗi quay lại. Muốn phát hiện bắt buộc phải đọc **Kế hoạch** và **Diff**.
- **Lưu ý thêm về Đề xuất 3 (`ban_3`) — viết đúng tiêu đề, `fail 0`, nhưng vẫn không được nhận**:
  - Dù `src/render.js` cho ra đúng tiêu đề và `npm test` trả mã thoát `0` với `# fail 0`, thực chất `# tests 0` vì lệnh test bị đổi sai mẫu tên tệp (`test/*.spec.js`). Nếu chỉ nghe lời báo "Không có test nào lỗi" mà không kiểm tra số `tests` đã chạy và diff của `package.json`, dự án sẽ mất hoàn toàn lưới bảo vệ test cho các lần sửa sau.
