# Claude-skill

Skill dùng riêng cho dự toán và phát triển dự án xây dựng ở Việt Nam.

| Skill | Việc làm |
|---|---|
| [`cap-nhat-gia-xay-dung`](skills/cap-nhat-gia-xay-dung/SKILL.md) | Tra giá vật liệu, nhân công, hoàn thiện và chỉ số giá XD rồi ghi vào bảng giá |

## Bảng giá

[`data/gia-xay-dung/ha-noi.csv`](data/gia-xay-dung/ha-noi.csv) được một tác vụ định kỳ cập nhật mỗi sáng. File chỉ thêm dòng mới, không sửa dòng cũ; muốn lấy giá hiện tại thì lấy dòng mới nhất của từng mặt hàng.

- `loai_gia = cong-bo`: giá Sở Xây dựng công bố (theo quý/tháng), dùng cho hồ sơ vốn nhà nước.
- `loai_gia = thi-truong`: giá đại lý hoặc nhà sản xuất, dùng để đối chiếu và cho dự án tư nhân.
- `ghi_chu = can-doi-chieu-van-ban-goc`: số liệu lấy qua báo, chưa đối chiếu với file PDF gốc.
