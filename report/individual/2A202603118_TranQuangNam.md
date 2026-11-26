# Báo cáo Day 13 — Trần Quang Nam, 2A202603118

## 1. Kết luận trước
- Mã số `2A202603118`, task `D13-2A202603118`. 10 frame: s01f16, s01f33, s02f08, s02f42, s03f23, s03f48, s04f04, s04f26, s05f04, s05f43.
- macOS 26 (Apple M4), trình duyệt Chromium, CVAT 2.84.0 (Docker trên máy). Bạn ngồi cạnh: TODO(học viên): MSSV.

**120 cuboid**: Car 97, Truck 3, Bus 3, Cyclist 10, Pedestrian 7. Frame ít nhất là s01f33, 5 hộp: đường vắng, chỉ có 4 xe con và 1 người ngồi trên xe máy. Phần còn lại là cây, hàng rào và xe máy đỗ không người. `selfcheck` cờ 5/120 cuboid. Tin nhất: hướng và đáy của xe con trong 30 m, vì đã đối chiếu camera và chỉnh đáy theo mặt đường. Yếu nhất: vật xa 40–50 m (ít điểm, tâm và đáy khó chắc) và class của xe van.

Cách dùng CVAT:
- Góc nhìn: kéo chuột trái để xoay, chuột phải để dời, con lăn để phóng to. Xoay cho tới khi nhìn thẳng xuống để có ảnh nhìn từ trên xuống.
- Cuboid: chọn label → **Shape** → nháy đúp lên cụm điểm. Chỉnh dài, rộng, yaw ở Top; chỉnh đáy và chiều cao ở Side/Front.
- Hướng: bật Appearance → Cuboid orientation. Xem cuboid trên 7 ảnh camera bằng `python scripts/lab.py preview`.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-s01f16-3d.png`, `t1-s01f16-top.png`, `t1-s01f33-3d.png`, `t1-s01f33-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f16 | Cạnh trên (−y). +x sang trái, +y xuống dưới (phía sau) | Phẳng, thấp hơn LiDAR ~1,8 m | Xe con phía sau ~47 m | Xe con, xe buýt | Xe xanh sát bên trái phía sau ~6 m; 2 xe đi theo phía sau ~18–20 m | Cụm cao, dày bên trái 20–30 m, sau hàng rào: cây hay bãi đỗ? |
| s01f33 | Cạnh trên (−y). +x sang trái, +y xuống dưới | Phẳng, thấp hơn LiDAR ~1,8 m | Xe con phía sau ~46 m | Xe con, xe máy đỗ, người ngồi trên xe máy | 2 xe đi theo phía sau ~9 m và ~17 m | Cụm cao hơn 2,2 m vắt ngang đường ~29 m phía trước: nghi giàn biển báo |

**Chỉ camera cho biết:**
1. Loại xe: xe buýt hay xe tải, sedan hay SUV.
2. Màu xe và đèn phanh, đèn giao thông, biển báo.
3. Xe máy dựng bên đường có người ngồi hay không.

**Chỉ LiDAR cho biết:**
1. Khoảng cách theo mét: xe trắng phía trước bên trái cách 10,0 m.
2. Kích thước thật: xe buýt dài ~10,4 m.
3. Xe sau hàng rào bụi cây vẫn có điểm khi camera gần như không thấy: s01f16, xe bên trái ~31 m.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f08 | Cạnh trên | Ngã tư đông: 2 xe buýt, nhiều xe đạp và xe máy |
| s02f42 | Cạnh trên | Đường trong công viên, nhiều cây. Cụm điểm nằm dưới mặt đường ~20 m phía trước |
| s03f23 | Cạnh trên | Xe ngược chiều sau dải bụi cây. Người kéo vali ~24 m phía sau |
| s03f48 | Cạnh trên | Xe đạp trên làn riêng sau hàng rào, ~9 m bên phải |
| s04f04 | Cạnh trên | Xe MPV sát bên phải ~4 m che hẳn một góc phía sau |
| s04f26 | Cạnh trên | Đường dốc xuống phía trước: đáy xe phía trước ~−2,4 m |
| s05f04 | Cạnh trên | Kẹt xe, MPV sát hai bên, xe ben phía sau ~8 m |
| s05f43 | Cạnh trên | Ngã tư, 2 xe van chở hàng, xe ben xanh ở xa |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f16, 1 | Car | Có, 269,8° (cùng chiều, phía trước) | Có, −1,82 m | Có | Dài 4,39 m, cao 1,43 m: trong khoảng. Rộng 1,61 m: hẹp hơn 1,70 m |
| (b) xe buýt hoặc xe tải | s01f16, 9 | Bus | Có, 276,0° | Có, −1,95 m | Có | 10,35 × 2,62 × 3,23 m: trong khoảng (rộng nhỉnh 0,02 m) |
| (c) người đi bộ hoặc xe hai bánh | s02f08, 8 | Cyclist | Có, 320,9°, khớp hướng đạp xe trên camera | Có, −1,88 m | Có | 1,81 × 0,67 × 1,72 m: trong khoảng xe đạp có người |

Vòng hiệu chuẩn: không tham gia, không tạo task chung `D13-HC485087`.

Bỏ qua vì không đủ cơ sở:
- s01f33, người đi bộ ~30 m phía trước bên phải, ~20 điểm: LOW_VISIBILITY.
- s01f16 và s01f33: người đứng ở trạm xe buýt, trong công viên, 29–31 m: LOW_VISIBILITY, UNCERTAIN_SCOPE.
- s03f23: người sau hàng rào ~13 m bên phải, bị che gần hết: LOW_VISIBILITY.
- s02f08: người mặc áo mưa trên xe máy ~28 m bên phải, điểm lẫn với hàng rào: UNCERTAIN_CLASS.
- Xe máy, xe đạp dựng bên đường không người: không vẽ, theo guideline.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Cả bốn lấy từ frame của tôi.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s04f04 / `t4-1-bong-che.png` | MPV tối màu sát bên phải (idx 14, 3,9 m) chặn tia | Sau MPV là một hình quạt gần như không có điểm; hai bên hình quạt vẫn dày điểm. Camera bên phải cũng bị chính xe này che | Vùng trống là chưa quan sát được, không vẽ vật trong đó. Vật lộ một phần thì bật occluded, hộp bao phần suy luận được |
| 2. Thưa ở xa | s01f33 / `t4-2-thua-o-xa.png` | Tia LiDAR toả ra, càng xa càng thưa | Xe con phía sau 46,3 m (idx 4) chỉ có 39 điểm; cam09 vẫn thấy rõ xe | Vẽ vì camera xác nhận và đủ suy luận hình dạng; kích thước theo bảng 4.3; ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | s02f08 / `t4-3-phan-xa-thap.png` | Sơn tối, kính phản xạ yếu, hoặc bị xe van bên cạnh che một phần | Xe idx 7 ở 33,5 m có 55 điểm, trong khi idx 1 (33,7 m) có 148 và idx 4 (33,6 m) có 102 | Không thu hộp theo cụm điểm; giữ kích thước hợp lý, ghi giả thuyết, không khẳng định |
| 4. Điểm lạ | s02f42 / `t4-4-diem-la.png` | Phản xạ nhiều lần (kính, mặt nước) hoặc nhiễu cảm biến | 12 điểm ở z ≈ −9,3 m, ~20 m phía trước hơi lệch phải, thấp hơn mặt đường quanh đó (~−1,8 m) khoảng 7,5 m | Không gán thành vật |

## 5. Số từ cuboid của tôi (Bước 5)
Số lấy từ `submission/D13-2A202603118-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f16, 1, Car | −1,108 m | 1,426 m | −1,821 m | 9,98 m | 10,04 m | 269,8° | Chạm đường |
| s01f16, 9, Bus | −0,341 m | 3,227 m | −1,954 m | 29,65 m | 29,65 m | 276,0° | Chạm đường, thấp hơn xe gần ~0,13 m |
| s02f42, 6, Pedestrian | −1,011 m | 1,631 m | −1,827 m | 11,57 m | 11,62 m | 247,0° | Chạm đường |

(a) Gần nhất: s05f04, idx 13, Car, dist_m 3,35 m, r 3,46 m. Xa nhất: s02f08, idx 14, Car, dist_m 49,83 m, r 49,83 m.

(b) Kích thước:
- Người đi bộ s02f42 idx 6: 0,57 × 0,55 × 1,63 m, cả ba chiều trong khoảng người lớn.
- Xe con s01f16 idx 1: 4,39 × 1,61 × 1,43 m. Chiều rộng hẹp hơn 1,70 m vì LiDAR chỉ thấy một mặt bên và đuôi xe, nên hộp bám sát cụm điểm.

(c) Yaw:
- Xe cùng chiều phía trước, s01f16 idx 1: 269,8°, gần 270°.
- Xe ngược chiều, s04f26 idx 2: 88,4°, gần 90°.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s01f33, 1, Car | 8,81 m | 1475 |
| s01f16, 4, Car | 18,05 m | 473 |
| s02f42, 1, Car | 24,10 m | 254 |
| s02f08, 1, Car | 33,68 m | 148 |

Quy luật: xa gấp đôi (9 → 18 m) thì số điểm còn khoảng 1/3; xa gấp ~4 lần (9 → 34 m) thì còn khoảng 1/10. Cùng xu hướng với slide (1968 → 718 → 214 → 72). Gần thì tôi ít điểm hơn slide, vì nhiều xe chỉ lộ một mặt. Ở 30–40 m thì nhiều hơn, vì xe này nằm ngang và lộ trọn mặt bên.

Tự kiểm, các cuboid đã sửa sau `preview` / `selfcheck`:
- s04f26 idx 13: hộp ngắn hơn cụm điểm. Sửa 3,40 × 1,55 m → 4,40 × 1,80 m, dời tâm 0,4 m dọc thân xe.
- s03f23 idx 7 và idx 9: mặt bên xe lệch ~0,1 m ra ngoài hộp. Dời tâm 0,1 m về phía thân xe.
- 13 hộp ở xa (28–50 m) bị đặt đáy theo đỉnh bụi cây, lơ lửng ~0,5–0,9 m. Hạ về độ cao đáy mà model dự đoán.

Giữ nguyên các cảnh báo:
- s04f26 idx 4: điểm sát mép là hàng rào vàng cạnh xe.
- s01f16 idx 5 và s05f43 idx 5: điểm sát mép là bụi cây.
- s04f04 idx 13: người đứng sát người khác.
- s02f42 idx 8: người đi bộ 21 m chỉ có 4 điểm, camera xác nhận có người.

Đổi kiểm: TODO(học viên): MSSV người đã kiểm chéo với bạn, hai con số nào được đối chiếu với bảng A, khớp hay lệch (lệch thì đã sửa gì).

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Model 3D phải dự đoán vị trí và kích thước thật để xe tự lái phanh, tránh đúng chỗ. Vì vậy nhãn đo bằng mét trong hệ LiDAR: pixel đổi theo khoảng cách và góc camera. Vật thưa điểm cần quy tắc riêng: nếu đoán bừa, model sẽ học tạo vật từ vài điểm nhiễu; nếu bỏ hết, model sẽ không học được vật ở xa.

(b) Dùng AI, đã được giảng viên cho phép:
- Công cụ: PointPillars (OpenPCDet, trọng số KITTI) chạy cục bộ trên máy để pre-label; Claude Code (Anthropic) để chạy model, QC và soạn báo cáo.
- Việc chính: model đề xuất hộp. Claude lọc hộp sai, thêm vật model bỏ sót (xe buýt, xe tải, người), chỉnh hướng và đáy bằng cách đối chiếu point cloud với ảnh camera, rồi import vào CVAT và soạn báo cáo này.
- Cách tôi dùng: kiểm lại kết quả trên CVAT và ảnh `preview`, chạy `sync` để sinh bảng A và phiếu tự kiểm. Dữ liệu và ảnh camera đã được AI xem trong quá trình QC.

(c) Còn chưa chắc:
- Class 2 xe van ở s05f43 (Truck hay Car): UNCERTAIN_CLASS.
- Chiều dài xe ben ở s05f04 (8 m) là ước lượng, vì không có điểm ở đuôi xe.
- Hướng của vài người đi bộ và xe máy đứng yên.
- Tâm và đáy các xe 40–50 m. Ví dụ s02f08 idx 14 có đáy −0,80 m: mặt đường ở đó có thể cao hơn, hoặc hộp lơ lửng.
