# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: ...............................  Mã sinh viên: ...............

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Hai phần tử khớp liền nhau và phần tử khớp ở cuối (`tail`), xóa hết cả bảng | `test_em_remove_all_lien_nhau_va_cuoi`, `test_em_remove_all_o_cuoi`, `test_em_remove_all_tat_ca` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'next'` ở dòng 19 khi xóa node cuối; ngoài ra bỏ sót node liền kề và không cập nhật `board.tail`) | **sửa** | Dòng 24 luôn chạy `prev = prev.next` kể cả khi vừa xóa node: đưa `prev = prev.next` vào nhánh `else:` để không nhảy qua node liền kề và không biến `prev` thành `None` khi xóa node cuối; thêm `board.tail = prev` trước `return removed`. | Xanh (cả 3 test đều đạt, `tail` và `size` đúng) |
| `count_with_prefix` | Bảng rỗng, khớp ở đầu, khớp ở cuối, hai phần tử khớp liền nhau, mọi phần tử đều khớp | `test_em_count_with_prefix_bien` | Xanh | **giữ** | Không có lỗi; vòng `while current is not None` duyệt đủ mọi node từ `head` đến `None` và đếm đúng ở mọi trường hợp biên. | Xanh |
| `oldest` | Bảng tin rỗng (`board.tail is None`) | `test_em_oldest_bang_rong` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'value'` ở dòng 41) | **sửa** | Dòng 41 truy cập thẳng `board.tail.value` khi `board.tail` là `None`: thêm `if board.tail is None: return None` trước khi trả về `board.tail.value`. | Xanh |

Kết quả cuối cùng của `test_ai_bang_tin.py`: **9/9 hàm test đạt** (4 test có sẵn + 5 test `test_em_`; ghi chú: môi trường máy chưa cài `pytest` nên chạy kiểm tra trực tiếp bằng Python).

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

Bộ 4 test do AI viết chỉ thử các trường hợp thông thường (ví dụ `remove_all` chỉ xóa ở đầu/giữa không liền nhau và không kiểm tra `tail`, `oldest` chỉ thử trên bảng có 3 phần tử) nên không chạm vào các trường hợp biên như xóa phần tử cuối, hai phần tử khớp liền nhau, hay bảng tin rỗng. Khi gặp các trường hợp biên này, lỗi cập nhật con trỏ `prev`/`tail` và thiếu kiểm tra `None` lập tức làm sai dữ liệu hoặc gây `AttributeError`.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: (Không sử dụng AI bên ngoài; tự đọc mã nguồn `ai_bang_tin.py`, thiết kế test biên và sửa lỗi trực tiếp.)
- Chỗ không đồng ý và bằng chứng: (Không áp dụng.)
