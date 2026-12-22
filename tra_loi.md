
## Giải thích vì sao bỏ z-index thì nút bị thẻ món đè

Thuộc tính `position: fixed` giúp nút cố định theo khung nhìn khi cuộn trang, nhưng không đảm bảo nút luôn nằm trên các phần tử khác.
Trong HTML, nút `.call-button` được viết trước phần tử `main`. Khi không có `z-index` phù hợp, thứ tự vẽ các phần tử có thể khiến nội dung của `main`, bao gồm các thẻ món, hiển thị đè lên nút.
Vì vậy, cần đặt `z-index: 20` cho nút để nút nằm trên các thẻ món. Đồng thời, đặt `z-index: 10` cho `header` để phần đầu trang luôn nằm trên các thẻ món khi cuộn.
## Giải thích position và điểm tựa
Thành phần| Position| Điểm tựa
|---|---|---|
Nút `.call-button`|`fixed`|Khung nhìn (viewport), cách mép phải và mép dưới 1rem (16px).
Phần đầu trang `header`| `sticky`| Mép trên của khung nhìn, với `top: 0`.
Thẻ món `.menu-item`| `relative`| Vị trí ban đầu của chính thẻ món, không bị dịch chuyển.
Nhãn `.new-tag`|`absolute`| Thẻ `.menu-item` gần nhất có `position: relative`, cách mép trên và mép phải 0.75rem (12px).
