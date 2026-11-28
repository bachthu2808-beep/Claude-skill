---
name: "cap-nhat-gia-xay-dung"
description: "Tra và ghi lại giá vật liệu xây dựng, đơn giá nhân công, giá hoàn thiện/thiết bị và chỉ số giá xây dựng ở Việt Nam (mặc định Hà Nội) vào bảng giá có nguồn và ngày lấy giá. Dùng khi cần cập nhật giá hằng ngày, hỏi giá thép/xi măng/bê tông/nhân công hiện tại, hoặc trước khi lập dự toán bằng skill du-toan-xay-dung."
---

# Cập nhật giá xây dựng

## Tổng quan
Skill này giữ một bảng giá luôn mới, mỗi giá có nguồn rõ ràng, để các skill du-toan-xay-dung và du-toan-hoan-thien-thiet-bi lấy đơn giá. Bảng giá nằm ở `data/gia-xay-dung/<khu-vuc>.csv` trong repo `bachthu2808-beep/Claude-skill`. Mỗi lần cập nhật chỉ **thêm dòng mới** vào cuối file, không sửa và không xóa dòng cũ, nhờ vậy file giữ được lịch sử giá theo ngày.

## Khi nào dùng
- Tác vụ định kỳ hằng ngày gọi đến skill này.
- Người dùng hỏi giá vật liệu hoặc nhân công hiện tại.
- Trước khi lập dự toán: đọc giá mới nhất trong bảng. Giá nào cũ hơn 7 ngày (với giá thị trường) hoặc đã qua kỳ công bố mới (với giá của Sở Xây dựng) thì tra lại.

Không dùng skill này để tự tính dự toán. Phần đó thuộc skill du-toan-xay-dung.

## Hai loại giá: đừng trộn lẫn
| loai_gia | Ý nghĩa | Tần suất thay đổi | Mỗi ngày làm gì |
|---|---|---|---|
| `cong-bo` | Giá do Sở Xây dựng hoặc UBND tỉnh công bố: công bố giá vật liệu, đơn giá nhân công, chỉ số giá xây dựng | Theo tháng, quý hoặc năm | Chỉ kiểm tra xem đã có kỳ công bố mới chưa. Có thì ghi lại, chưa có thì không ghi gì. |
| `thi-truong` | Bảng giá của nhà sản xuất hoặc đại lý, bản tin giá thị trường | Có thể đổi hằng ngày | Tra và ghi các mặt hàng có giá **khác** với dòng gần nhất, hoặc chưa có trong bảng |

Hồ sơ dự toán dùng vốn nhà nước phải dùng giá `cong-bo`. Giá `thi-truong` dùng để đối chiếu và cho dự án tư nhân.

## Danh mục theo dõi (mặc định)
1. **Vật liệu chính:** thép xây dựng CB240/CB300/CB400 (ghi rõ hãng: Hòa Phát, Việt Ý, VAS…); xi măng PCB30/PCB40; bê tông thương phẩm B15–B30 (M200–M400); cát vàng, cát đen, đá 1x2, đá 4x6; gạch đặc, gạch lỗ, gạch không nung, gạch AAC.
2. **Nhân công:** đơn giá nhân công xây dựng theo nhóm và bậc thợ do UBND/Sở Xây dựng công bố; giá công thợ thị trường (thợ chính, thợ phụ, tính theo ngày hoặc theo m²).
3. **Hoàn thiện và thiết bị:** gạch ốp lát, sơn nước, chống thấm, dây và cáp điện, ống cấp thoát nước, thiết bị vệ sinh phổ thông. Mỗi loại ghi cả hãng và phân khúc.
4. **Chỉ số giá xây dựng:** chỉ số theo loại công trình và chỉ số giá vật liệu, nhân công, máy do Sở Xây dựng công bố.

## Quy trình
1. **Đọc bảng hiện có.** Mở `data/gia-xay-dung/<khu-vuc>.csv`, lấy dòng mới nhất của từng mặt hàng (khớp theo `ten` + `quy_cach` + `nguon`), và ghi nhận kỳ công bố mới nhất đang có cho mỗi nhóm.
2. **Kiểm tra giá công bố.** Tìm trên trang Sở Xây dựng của khu vực và trên các văn bản liên quan để xem đã có kỳ công bố mới hơn chưa. Chỉ lấy số liệu từ văn bản gốc, tức file PDF hoặc trang của cơ quan nhà nước, không lấy từ trang tổng hợp lại. Có kỳ mới thì ghi các mặt hàng trong danh mục, điền `ky_cong_bo` (ví dụ `T10/2026`, `Q3/2026`, `QĐ 1234/QĐ-UBND`).
3. **Tra giá thị trường.** Với mỗi mặt hàng chính, tìm ít nhất một nguồn có ghi ngày, ưu tiên bảng giá của chính nhà sản xuất. Nếu hai nguồn lệch nhau quá 10% thì ghi cả hai và nêu lý do trong `ghi_chu`.
4. **Ghi dòng mới.** Chỉ ghi khi giá thay đổi hoặc là mặt hàng mới. Định dạng các cột:
   - `ngay_lay_gia`: YYYY-MM-DD, là ngày tra giá
   - `gia_vnd`: số nguyên, không có dấu chấm hay dấu phẩy
   - `da_gom_vat`: `co`, `khong` hoặc `khong-ro`
   - `don_vi`: kg, tấn, m³, bao 50kg, viên, m², công…
   - `url`: link tới chính nguồn đã lấy số liệu
   - Giá trị nào có dấu phẩy thì đặt trong ngoặc kép
5. **Kiểm tra trước khi ghi.** Chạy code đọc lại file để chắc chắn số cột đúng và `gia_vnd` là số. Giá nào biến động quá ±15% so với dòng gần nhất thì kiểm tra lại nguồn rồi ghi chú `bien-dong-lon`.
6. **Báo cáo ngắn.** Trình bày: số mặt hàng đã cập nhật, các mặt hàng biến động lớn nhất (giá cũ → giá mới, %), kỳ công bố mới (nếu có), và những mặt hàng không tìm được nguồn.

## Những lối tắt thường gặp (và vì sao không được dùng)
| Lối tắt | Thực tế |
|---|---|
| "Không tìm được giá hôm nay, chép lại giá hôm qua cho đủ dòng." | Làm vậy là tạo ra giá giả. Không có nguồn thì không ghi, và nêu rõ trong báo cáo. |
| "Lấy giá trên trang tổng hợp hoặc báo điện tử, nhanh hơn." | Chỉ được dùng để đối chiếu. Giá `cong-bo` phải lấy từ văn bản gốc. |
| "Ước lượng giá theo % trượt giá." | Đó là việc tính toán của dự toán, không phải dữ liệu giá. Không ghi vào bảng. |
| "Sửa dòng cũ cho gọn." | Bảng chỉ được thêm dòng. Sửa dòng cũ làm mất lịch sử. |

## Dấu hiệu sai
- Có dòng không có `url` hoặc `nguon`.
- Giá `cong-bo` không có `ky_cong_bo`.
- Nhiều mặt hàng cùng đổi một tỷ lệ % giống hệt nhau, dấu hiệu của ước lượng chứ không phải tra giá.
- Ngày lấy giá ở tương lai, hoặc kỳ công bố mới hơn ngày lấy giá.

## Kiểm tra cuối
- [ ] File CSV đọc được, mỗi dòng đủ 13 cột
- [ ] Mọi dòng mới đều có `nguon`, `url` và `ngay_lay_gia` của hôm nay
- [ ] Không dòng cũ nào bị sửa (`git diff` chỉ có dòng thêm ở cuối file)
- [ ] Báo cáo có danh sách mặt hàng không tìm được nguồn
