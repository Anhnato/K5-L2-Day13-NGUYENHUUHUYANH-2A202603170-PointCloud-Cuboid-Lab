# Báo cáo Day 13 — Nguyễn Hữu Huy Anh, 2A202603170

## 1. Kết luận trước

Nguyễn Hữu Huy Anh — mã số `2A202603170`, task `D13-2A202603170`. Môi trường làm bài là Windows, tài khoản CVAT là `huyanh261002`, phiên bản CVAT khoảng 2.82/2.83. Chưa ghi nhận MSSV của người ngồi cạnh vì chưa hoàn thành bước đổi kiểm trực tiếp. Trong bảng A hiện có 94 cuboid trên 10 frame. Frame ít cuboid nhất là `s01f29` với 6 cuboid; các frame `s02f39` và `s04f52` cũng có 7 cuboid.

Mỗi cuboid được tạo bằng công cụ Shape trong khung 3D, sau đó xem và chỉnh tâm/kích thước ở Top, chỉnh chiều cao và đáy ở Side/Front, rồi bật Cuboid orientation để căn hướng. Phiếu tự kiểm tạm tính được 90/94 cuboid có ít nhất một cảnh báo. Tôi tương đối tự tin ở số lượng vật gần và công đoạn xác định class; phần còn yếu rõ nhất là kích thước dài/rộng có nhiều cuboid bị cảnh báo đảo chiều, yaw đang là `0.0°` ở toàn bộ bảng A, và cuboid xa cần kiểm lại kỹ trước khi chốt.

## 2. Đọc frame (Bước 2)

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f00` | Phía trước là -y; +x sang trái, +y về sau | Chưa đối chiếu view Side/Front trực tiếp; một số `z_bottom` ở gần -1,7 m | Cuboid xa nhất trong frame: 41,29 m | Car, Bus, Cyclist | Chưa xác nhận vì thiếu ảnh Top/Camera | 16 cuboid; cụm phía xa chưa đủ cơ sở xác nhận |
| `s01f29` | Phía trước là -y; +x sang trái, +y về sau | Chưa đối chiếu view Side/Front trực tiếp; `z_bottom` thay đổi từ -1,83 m đến -1,60 m | 24,62 m | Car, Truck | Chưa xác nhận vì thiếu ảnh Top/Camera | 6 cuboid; chưa xác nhận cụm ở vùng xa |

Ba điều có thể chỉ camera cho biết là màu và mã loại xe, đầu/đuôi xe để xác định yaw, và vật bị che một phần nhưng vẫn có hình ảnh. Ba điều chỉ LiDAR cho biết là hình khối và mặt tiếp xúc theo trục z, phạm vi vật ở cả hai bên/phía sau trong không gian 360°, và điểm bao xung quanh vật ở những góc camera không phủ. Camera và LiDAR khác nhau ở vùng khuất: LiDAR có thể nhận cụm điểm quanh vật che, trong khi camera có thể rõ hơn ở bề mặt vật.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s01f29` | -y ở phía trước | Frame ít cuboid trong nhóm s01 |
| `s02f09` | -y ở phía trước | Có Pedestrian và Cyclist |
| `s02f39` | -y ở phía trước | Có Cyclist và khoảng cách xa |
| `s03f14` | -y ở phía trước | Nhiều Car gần và xa |
| `s03f57` | -y ở phía trước | Có Bus và cảnh báo đáy |
| `s04f06` | -y ở phía trước | Có Bus, Truck và nhiều xe |
| `s04f52` | -y ở phía trước | Có Cyclist |
| `s05f15` | -y ở phía trước | Có Truck; một số đáy đang xem lại |

Ảnh thực tế cần nộp: `t1-s01f00-3d.png`, `t1-s01f00-top.png`, `t1-s01f29-3d.png`, `t1-s01f29-top.png`.

## 3. Ba cuboid có hướng dẫn (Bước 3)

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) Xe con gần | `s01f00`, idx 1 | Car | Chưa xác nhận; bảng ghi `yaw_deg = 0.0°` | Có; `z_bottom = -1.762 m`, cách mặt đường 0.062 m | ![xe con gầnn](images/xe_con_gan.png) | Không; `length = 1.908 m`, `width = 4.426 m` bị đảo chiều |
| (b) Xe buýt | `s01f00`, idx 7 | Bus | Chưa xác nhận; bảng ghi `yaw_deg = 0.0°` | Chìm giả định 0.417 m so với mặt đường tham chiếu | ![xe bus](images/xe_bus.png) | `length = 11.958 m`, `width = 3.172 m`, `height = 3.624 m`; chiều dài hợp lý với Bus, phiếu cảnh báo đáy |
| (c) Xe hai bánh | `s02f09`, idx 6 | Pedestrian | Chưa xác nhận; bảng ghi `yaw_deg = 0.0°` | Có; `z_bottom = -1.863 m`, gần mặt đường | ![xe hai bánh](images/xe_hai_banh.png) | `length = 0.8 m`, `width = 2.01 m`, `height = 1.64 m` |

## 4. Bốn hiện tượng chất lượng (Bước 4)

Phần hiện tượng dưới đây chưa có ảnh CVAT thực tế trong thư mục báo cáo; nguồn là bảng A và quy tắc guideline. Đây là giả thuyết cần đối chiếu lại camera và point cloud.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s02f09` / ![bóng che](images/bong_che.png) / task cá nhân | Một chiếc xe máy che một phần người. | Cần xem vùng bề mặt bị mất điểm trong Top/Side/Front | Nếu vật bị che, bật occluded và bao phần suy luận được thay vì bỏ phần bị che |
| 2. Thưa ở xa | `s05f46` / ![thưa ở xa](images/thua_o_xa.png) / bảng A | Khoảng cách 57.47 m làm số điểm trong hộp giảm | Phiếu tự kiểm cho 75 điểm trong cuboid | Chỉ vẽ nếu thấy khoảng 15–20% thể tích có đủ cơ sở; nếu không, bỏ qua và ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | `s02f39` / ![phan xa thap](images/phan_xa_thap.png) / bảng A | Có thể do vật ít điểm hoặc do vật nằm ở góc quan sát kém | Cyclist có `z_bottom = -2.359 m`, lệch 0.659 m so với mặt đường tham chiếu | Giả thuyết, không khẳng định; phải kiểm Side/Front và camera trước khi sửa đáy hoặc kích thước |
| 4. Điểm lạ | `s01f00` / ![diem la](images/diem_la.png) / bảng A | Hộp ở xa có thể đặt nhầm cụm điểm tách biệt hoặc dữ liệu không chắc | `z_bottom = -0.203 m`, cao hơn mặt đường 1.497 m | Không gán cụm điểm lạ thành vật; kiểm lại đáy và vị trí, giữ vật nghi ngờ để hỏi coach |

## 5. Số từ cuboid của tôi (Bước 5)

Mặt đường khoảng -1,7 m. Ba cuboid sau được lấy trực tiếp từ `submission/D13-2A202603170-bangA.csv`.

| Cuboid (frame, idx, class) | z | h | z đáy = z - h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f00`, idx 1, Car | -1.019 m | 1.486 m | -1.762 m | 3.32 m | 3.50 m | 0.0° | Chạm đường gần: cách mặt đường 0.062 m |
| `s01f00`, idx 6, Car | -1.204 m | 1.848 m | -2.128 m | 23.04 m | 23.09 m | 0.0° | Chìm: thấp hơn mặt đường 0.428 m |
| `s02f09`, idx 6, Pedestrian | -0.965 m | 1.796 m | -1.863 m | 14.78 m | 14.81 m | 0.0° | Chạm đường gần: thấp hơn mặt đường 0.163 m |

Cuboid gần nhất là `s01f00`, idx 1: `dist_m = 3.32 m`, `r = 3.50 m`. Cuboid xa nhất là `s05f46`, idx 6: `dist_m = 57.47 m`, `r = 57.47 m`.

Pedestrian `s02f09`, idx 7 có kích thước `length = 1.044 m`, `width = 0.956 m`, `height = 2.057 m`. So với bảng người lớn 0,4–0,9 m, 0,5–0,9 m, 1,50–1,95 m thì chiều rộng và chiều cao đều ngoài khoảng; chiều cao cao hơn 0.107 m. Xe con `s01f00`, idx 1 có kích thước `length = 1.908 m`, `width = 4.426 m`, `height = 1.486 m`; chiều dài ngoài khoảng 3,8–5,3 m và chiều rộng ngoài khoảng 1,70–2,10 m. Đây là dấu hiệu rõ rằng chiều dài/rộng đã bị đổi chỗ hoặc cuboid chưa chỉnh chuẩn; chiều cao vẫn nằm trong khoảng 1,40–1,60 m.

Bảng hiện không có cuboid yaw khoảng 270° hoặc 90°: tất cả dòng có `yaw_deg = 0.0°`. Vì vậy chưa thể kết luận xe cùng chiều hay ngược chiều từ bảng A hiện tại; cần quay lại Top, căn mũi tên theo hướng xe và chạy lại xuất bảng.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| `s01f00`, idx 1, Car | 3.3 m | 3084 |
| `s01f29`, idx 1, Car | 12.0 m | 965 |
| `s02f09`, idx 6, Pedestrian | 14.8 m | 159 |
| `s05f46`, idx 6, Car | 57.5 m | 75 |

So với 4 mẫu trên, khi khoảng cách tăng khoảng 17 lần (từ 3.3 m đến 57.5 m), số điểm trong cuboid giảm mạnh theo khoảng cách. Hai xe ở 3.3 m và 12.0 m có 3084 và 965 điểm, giảm khoảng 3.2 lần. Tuy nhiên xu hướng của người đi bộ không trực tiếp so sánh được với xe con vì kích thước và diện tích phản xạ khác nhau. Kết quả này phù hợp định tính với đường cong xe con của bài giảng: nhiều điểm ở gần và ít điểm ở xa.

Tự kiểm tạm phát hiện 90/94 cuboid còn cảnh báo. Chưa ghi nhận hai cuboid đã sửa sau preview/selfcheck vì chưa có phiếu sửa và chưa chạy preview trong repo. Các cảnh báo giữ nguyên có hai lý do chính: phần lớn cuboid có chiều dài/rộng nghi ngờ đảo chiều, và một số đáy ở xa/cụm điểm không rõ; cần xem lại Top/Side/Front thay vì chỉnh chỉ để hết cờ.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D đo vật bằng mét để mô hình học kích thước, khoảng cách, hướng và hình dạng trong không gian thực. Pixel trong ảnh camera phụ thuộc tiêu cự và góc nhìn nên không thay thế độ dài vật lý. Vật thưa điểm cần quy tắc riêng vì mô hình không thể chắc chắn biên ngoài chỉ từ vài điểm; quy tắc 15–20% thể tích, LOW_VISIBILITY và kiểm camera giúp tránh chấp nhận vật hoặc kích thước không có đủ bằng chứng.

AI: không dùng công cụ AI để tạo nhãn hoặc quyết định cuboid. Công việc phân tích trong báo cáo này chủ yếu đối chiếu trực tiếp bảng A, quy tắc guideline và phiếu tự kiểm tạm.
