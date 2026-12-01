# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm/chập tối tại ngã tư rộng, mặt đường ướt có phản chiếu đèn nhưng không thấy hạt mưa rơi. `bus #1` nằm chắn ngang gần hết lòng đường; `person #3` đi bộ phía trước (giữa camera và xe buýt) nên không bị che khuất, chưa đúng ý đồ người bước ra từ vùng khuất của xe buýt. Không thấy xe nào khác dù có 14 vật bị che hoàn toàn.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `579×242`) và `person #3` (`vis=1.00`, `42×128`) ôm sát vật thể, không thiếu nhãn vật thể nhìn thấy.
- Cần cải thiện kịch bản: Đặt `person #3` xuất phát phía sau hoặc đầu xe buýt để tạo ca che khuất thật; tăng hiệu ứng hạt mưa rơi và đa dạng hóa góc đỗ xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm tối trên đoạn đường sát tường chắn bê tông bên phải, mặt đường ướt phản chiếu đèn nhưng không thấy mưa rơi. `bus #1` đỗ ngang đường sát mép cây bên trái; `person #3` (cùng mẫu người áo đỏ) đi phía trước đầu xe buýt, không bị che khuất.
- Nhận xét nhãn: Box `bus #1` (`vis=0.94`, `659×271`) và `person #3` (`vis=1.00`, `48×145`) sát vật; tán cây bên trái che nhẹ phần nóc/đuôi xe buýt được phản ánh đúng qua `vis=0.94`.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang ngay sát tường chắn và gốc cây; thêm người đi bộ thứ hai ló ra từ sau xe buýt và đổi blueprint người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư ban đêm có cột đèn tín hiệu, mặt đường ướt nhưng không thấy hạt mưa. `bus #1` chắn ngang giữa giao lộ; `person #3` đi phía trước thân xe buýt (`vis=1.00`), không có xe con nào xuất hiện trong khung hình.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`, `569×240`) và `person #3` (`vis=1.00`, `40×120`) chính xác, mask khớp với biên xe và người.
- Cần cải thiện kịch bản: Tăng mật độ xe cộ tự do để có thêm `car` xuất hiện ở giao lộ; cho `person` đi từ phía sau xe buýt thay vì luôn đi phía trước.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong sát tường chắn bê tông (tương tự cảnh 02), mặt đường ướt, thiếu hạt mưa rõ rệt. `bus #1` chắn ngang đường, cành cây bên trái che nhẹ đuôi xe; `person #3` đi phía trước đuôi xe buýt; có thêm `car #16` chạy ở nhánh đường bên phải.
- Nhận xét nhãn: Box `bus #1` (`vis=0.93`, `533×230`), `person #3` (`vis=1.00`, `44×123`) và `car #16` (`vis=1.00`, `129×39`) đều sát vật và đầy đủ.
- Cần cải thiện kịch bản: Giảm tần suất lặp lại vị trí đường sát tường chắn; đặt `person` bước ra từ phía bên kia xe buýt để tạo dữ liệu occlusion.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu vực đường rộng có chậu hoa và tòa nhà bên phải, mặt đường ướt bóng nhưng không thấy mưa rơi. `bus #1` chắn ngang đường với đầu xe sát lề phải; `person #3` đi phía trước giữa thân xe (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `713×316`) và `person #3` (`vis=1.00`, `46×156`) chuẩn. Tuy nhiên `car #4` (`vis=0.01`, `77×5` px) chỉ là một vệt rất mỏng dưới gầm xe buýt — nhãn nhiễu cần lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `visibility >= 0.2` và kích thước tối thiểu `>= 20×20` px để loại bỏ các nhãn vệt gầm xe; bổ sung hạt mưa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường tối gần khu dân cư, mặt đường ẩm ướt nhưng không thấy mưa. `bus #1` nằm ngang đường với đầu xe sát vỉa hè phải; `person #3` đi phía trước gần bánh trước xe buýt, hoàn toàn lộ diện.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, `628×255`) và `person #3` (`vis=1.00`, `44×138`) bám sát, không có vật bị sót nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí và góc nghiêng của xe buýt (ví dụ đỗ xiên hoặc đang di chuyển) và đặt người đi bộ băng qua từ sau đầu/đuôi xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã tư ban đêm, mặt đường ướt, chưa thấy mưa rơi. `bus #1` chắn ngang giao lộ; `person #3` đi phía trước; `car #12` ở sát mép trái khung hình (bị cắt nhẹ bởi biên ảnh). Có xe bị che khuất gần hết dưới gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, `207×71`) gán tốt. `car #7` (`vis=0.18`, `82×18` px) chỉ lộ dải gầm mỏng dưới bụng xe buýt, dễ gây nhiễu khi train detector.
- Cần cải thiện kịch bản: Lọc bỏ box có `visibility < 0.2` hoặc chiều cao quá nhỏ (`< 20` px) như `car #7`; cho xe con khác xuất hiện rõ hơn ở làn đối diện.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm **bên trong hầm chui/đường hầm** có đèn tường sáng, mặt đường ướt phản chiếu nhưng không phù hợp kịch bản "đêm mưa" ngoài trời. `bus #1` nằm chắn ngang toàn bộ chiều rộng hầm chui (phi thực tế); `person #3` đi phía trước.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, `606×260`) và `person #3` (`vis=1.00`, `49×138`) sát vật. `car #2` (`vis=0.03`, `38×9` px) chỉ là mẩu gầm nhỏ sau bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Loại trừ các điểm spawn trong hầm chui khi sinh kịch bản mưa S-01; lọc bỏ `car #2` có `vis=0.03`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà trắng có dàn nóng điều hòa, mặt đường ướt nhưng không có hạt mưa. `bus #1` nằm ngang đường với đầu xe chạm sát mép vỉa hè; `person #3` đi phía trước (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `614×275`) và `person #3` (`vis=1.00`, `43×133`) chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho xe buýt đỗ đúng làn/hướng lưu thông hoặc hơi xiên thay vì đâm thẳng vào lề đường; thêm xe chạy tự do ở hậu cảnh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ít đèn, mặt đường ướt nhưng không thấy mưa rơi. `bus #1` nằm ngang với đầu xe sát hàng cây/nhà bên phải; `person #3` đi phía trước bánh sau xe buýt (`vis=1.00`).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`, `604×255`) và `person #3` (`vis=1.00`, `45×129`) khớp sát biên đối tượng.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa và ánh đèn pha/đèn đường loang; đặt `person` bước ra từ phía sau xe buýt để đúng mục tiêu bài toán.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có tường gạch bên phải, mặt đường ướt bóng nhẹ, không thấy hạt mưa. `bus #1` chắn ngang giữa đường; `person #3` đi phía trước (`vis=1.00`), không có xe cộ nào khác xuất hiện.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `544×239`) và `person #3` (`vis=1.00`, `38×115`) chuẩn xác.
- Cần cải thiện kịch bản: Tăng mật độ xe và người đi bộ (thay vì chỉ có 1 xe buýt và 1 người); thêm biến thể thời tiết mưa rõ hơn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố ban đêm cạnh tòa chung cư bên phải, mặt đường ướt nhưng không thấy mưa. `bus #1` chắn ngang gần hết khung hình; `person #3` đi phía trước bánh sau (`vis=1.00`). Dù có 34 vật bị ẩn, không xe nào lộ diện.
- Nhận xét nhãn: Box `bus #1` (`vis=0.98`, `680×302`) và `person #3` (`vis=1.00`, `52×146`) ôm sát vật, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Giảm bớt kích thước/khoảng cách quá gần của xe buýt hoặc đổi góc đặt để không che kín toàn bộ hậu cảnh phía sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh lặp lại đoạn đường sát tường chắn bê tông (giống ảnh 02, 04), đèn pha xe buýt chiếu sáng vào tường, không thấy mưa rơi. `bus #1` chắn ngang; `person #3` đi phía trước (`vis=1.00`); có một góc xe con ló ở đuôi xe buýt bên trái.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #17` (`vis=0.27`, `23×29`) là ca che khuất ở đuôi xe buýt nên giữ lại được. `car #2` (`vis=0.03`, `80×6`) chỉ là vệt gầm mỏng, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ `car #2` (`vis=0.03`); đa dạng hóa vị trí spawn trên bản đồ `Town03` để tránh lặp cảnh tường chắn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh đêm gần khu vực tường chắn (tương tự ảnh 04, 13), mặt đường ướt nhưng thiếu hạt mưa. `bus #1` chắn ngang; `person #3` đi phía trước; `car #14` xuất hiện rõ ở làn bên phải (bị cắt nhẹ ở mép phải khung hình).
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, `615×263`), `person #3` (`vis=1.00`, `48×140`) và `car #14` (`vis=0.97`, `181×59`) đều sát vật và hợp lý.
- Cần cải thiện kịch bản: Cho `person #3` di chuyển từ phía sau xe buýt hoặc từ khoảng trống giữa `bus #1` và `car #14` để tăng độ khó tình huống.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường sát tường chắn bê tông bên phải (giống ảnh 02, 04, 13, 30), mặt đường ướt nhưng không thấy mưa rơi. `bus #1` nằm ngang sát tường; `person #3` đi phía trước đầu xe buýt (`vis=1.00`).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`, `564×230`) và `person #3` (`vis=1.00`, `38×122`) ôm sát, không sót nhãn.
- Cần cải thiện kịch bản: Hạn chế các góc đường cụt/tường chắn lặp lại quá nhiều trong lô; thêm người đi bộ phụ bị che khuất một phần.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường phố đêm có ghế đá và hàng rào cây bên phải, mặt đường ướt nhẹ, không thấy hạt mưa. `bus #1` chắn ngang; `person #3` đi phía trước đầu xe; ngoài ra có thêm `person #7` đứng trên vỉa hè bên phải gần đầu xe buýt.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, `53×187`) đều sát vật và đúng lớp.
- Cần cải thiện kịch bản: Cho `person #7` hoặc `person #3` có tương tác che khuất với xe buýt (ví dụ bước ra từ sau đầu xe buýt) thay vì cả hai đều `vis=1.00`.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng ban đêm có tường gạch bên phải và cầu vượt ở xa bên trái, mặt đường ướt nhưng không thấy mưa rơi. `bus #1` chắn ngang; `person #3` đi phía trước đuôi xe (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, `656×298`) và `person #3` (`vis=1.00`, `53×148`) chính xác.
- Cần cải thiện kịch bản: Bổ sung thêm xe con lưu thông trên đường, tăng cường hiệu ứng mưa và đổi mẫu người đi bộ/xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố có hàng rào trắng bên phải, mặt đường ướt phản chiếu nhẹ, chưa thấy hạt mưa. `bus #1` nằm ngang rất gần camera; `person #3` đi phía trước thân xe (`vis=1.00`).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`, `726×292`) và `person #3` (`vis=1.00`, `52×163`) bám sát, đầy đủ.
- Cần cải thiện kịch bản: Thay đổi khoảng cách camera–xe buýt (10–15 m) và góc quay để tránh xe buýt luôn chiếm cùng một tỉ lệ lớn giữa khung hình.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn giao thông và các tòa nhà gạch, mặt đường ướt nhưng không có hạt mưa rõ. `bus #1` chắn ngang vạch dừng; `person #3` đi phía trước theo hướng quay nghiêng/hướng lưng (`vis=1.00`).
- Nhận xét nhãn: Box `bus #1` (`vis=0.99`, `582×237`) và `person #3` (`vis=1.00`, `27×126`) khớp sát vật thể.
- Cần cải thiện kịch bản: Đa dạng hóa hướng di chuyển của người đi bộ và đặt thêm tình huống người băng qua từ phía sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường bên dưới cầu vượt/đường sắt trên cao, mặt đường ướt, không thấy mưa rơi (mái cầu che một phần). `bus #1` chắn ngang với đầu xe chạm sát trụ cầu bên phải; `person #3` đi phía trước (`vis=1.00`).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.99`, `594×258`) và `person #3` (`vis=1.00`, `41×128`) chính xác, không thiếu nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đâm sát trụ cầu; tận dụng trụ cầu để tạo thêm ca che khuất hợp lý cho người hoặc xe khác.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới cầu vượt ban đêm, mặt đường ướt, không thấy mưa rơi. `bus #1` chắn ngang; `person #3` đi phía trước; `car #4` ở bên trái bị đuôi xe buýt che một phần (`vis=0.58`) — đây là ca occlusion tốt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, `129×77`) gán tốt. `car #2` (`vis=0.00`, `6×2` px) chỉ là chấm nhiễu siêu nhỏ cạnh bánh sau xe buýt, bắt buộc phải lọc.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn có `visibility == 0.0` hoặc kích thước `< 20×20` px như `car #2`; bổ sung người đi bộ bị che một phần tương tự `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh nằm **bên trong hầm chui** (tương tự ảnh 08), mặt đường ướt phản chiếu đèn hầm, không có mưa. `bus #1` chắn ngang toàn bộ hầm và bị vách hầm bên trái che mất phần đuôi; `person #3` đi phía trước (`vis=1.00`).
- Nhận xét nhãn: Box `bus #1` (`vis=0.86`, `552×249`) và `person #3` (`vis=1.00`, `44×137`) bám sát phần nhìn thấy, phản ánh đúng độ che khuất.
- Cần cải thiện kịch bản: Loại các vị trí trong hầm chui khỏi kịch bản mưa đêm S-01; không để xe buýt chắn ngang kín hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới cầu vượt (cùng khu vực ảnh 20), mặt đường ướt, không thấy mưa. `bus #1` nằm ngang với bánh trước leo hẳn lên vỉa hè bên phải; `person #3` đi phía trước (`vis=1.00`).
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`, `683×282`) và `person #3` (`vis=1.00`, `49×153`) sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm/vị trí hợp lệ trên lòng đường (waypoint) để xe buýt không bị đặt leo lên vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh **trong hầm chui cong** (lặp lại bối cảnh hầm), trụ bê tông lớn của hầm đứng ngay giữa che khuất khoảng 1/3 thân `bus #1`; `person #3` đi ngay trước trụ tối nên nền phía sau rất tối.
- Nhận xét nhãn: Box `bus #1` (`vis=0.66`, `628×274`) bao trọn hai phần xe buýt bị trụ hầm chia cắt (đúng chuẩn modal 2D box); `person #3` (`vis=1.00`, `53×150`) sát người.
- Cần cải thiện kịch bản: Nếu giữ ca trụ cầu/trụ hầm che xe buýt làm dữ liệu occlusion thì nên đặt ở ngoài trời có mưa đúng kịch bản S-01 thay vì trong hầm kín.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ người đi bộ qua đường, mặt đường ướt nhưng không thấy hạt mưa. `bus #1` chắn ngang phía sau vạch kẻ; `person #3` đi phía trước (`vis=1.00`); `car #6` ló phần đầu ở bên phải phía sau đầu xe buýt (`vis=0.46`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, `57×36`) gán tốt. `car #2` (`vis=0.00`, `3×3` px) là điểm nhiễu cạnh bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ `car #2` (`vis=0.00`, `3×3` px); tận dụng vạch qua đường để cho `person` đi từ phía sau xe buýt bước ra.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới cầu vượt (lặp lại bối cảnh ảnh 20, 23), mặt đường ướt, không thấy mưa. `bus #1` nằm ngang với bánh trước chạm lề phải; `person #3` đi phía trước (`vis=1.00`); có một xe con rất nhỏ ở rất xa dưới gầm cầu bên trái.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. `car #4` (`vis=1.00`, `9×4` px) quá nhỏ (dưới ngưỡng `20×20` px), nên lọc bỏ hoặc không tính vào tập train/eval chuẩn.
- Cần cải thiện kịch bản: Thêm bộ lọc kích thước tối thiểu (`w >= 20` hoặc `h >= 20` px) cho các xe ở quá xa; giảm lặp cảnh dưới cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cửa hầm/đoạn đường kẹp giữa hai bức tường tối hai bên, ánh sáng bên trái rất tối, mặt đường ướt không có mưa. `bus #1` nằm ngang bị tường trái che mất phần đuôi (`vis=0.80`); `person #3` đi phía trước gần đuôi xe.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.80`, `492×243`) và `person #3` (`vis=1.00`, `29×131`) ôm sát phần nhìn thấy.
- Cần cải thiện kịch bản: Cải thiện ánh sáng môi trường hoặc tránh spawn ở đoạn đường hẹp tối kẹp tường nơi xe buýt không thể quay ngang hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố đêm trước tòa nhà lớn, mặt đường ướt nhưng thiếu hạt mưa rơi. `bus #1` chắn ngang đường; `person #3` đi phía trước đầu xe (`vis=1.00`); có thêm `person #29` mặc áo kẻ đứng trên vỉa hè bên phải (`vis=1.00`).
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`, `40×92`) đều chính xác, sát vật.
- Cần cải thiện kịch bản: Cho `person` thứ hai di chuyển băng qua đường từ vùng khuất sau xe buýt để tăng giá trị kịch bản.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông, mặt đường ướt nhưng không thấy mưa. `bus #1` chắn ngang với đầu xe sát cột đèn bên phải; `person #3` đi phía trước (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.98`, `598×245`) và `person #3` (`vis=1.00`, `40×131`) chính xác, không sót vật thể.
- Cần cải thiện kịch bản: Tăng mật độ xe cộ ở các hướng ngã tư; bổ sung hạt mưa và đặt `person` ở phía sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bối cảnh lặp lại đoạn đường sát tường chắn bê tông bên phải (giống ảnh 02, 04, 13, 15), đèn pha hắt sáng lên tường, không thấy mưa rơi. `bus #1` chắn ngang; `person #3` đi phía trước (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `539×226`) và `person #3` (`vis=1.00`, `38×117`) sát vật. `car #2` (`vis=0.09`, `81×11` px) chỉ là dải gầm mỏng dưới đuôi xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ `car #2` (`vis=0.09`); đa dạng hóa vị trí trên bản đồ để không lặp lại cảnh tường chắn nhiều lần.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Kịch bản che khuất không đạt mục tiêu:** Ở cả 30/30 ảnh, `person #3` (cùng 1 mẫu nhân vật áo đỏ) luôn đi **phía trước** xe buýt (`vis=1.00`), chưa có ca nào người đi bộ bước ra từ phía sau vùng khuất của xe buýt như mô tả S-01.
  2. **Đặt xe buýt phi thực tế & lặp bối cảnh:** `bus #1` (chỉ 1 mẫu Mitsubishi Fuso Rosa) luôn nằm chắn ngang vuông góc giữa đường ở cả 30 ảnh, nhiều ảnh đâm sát tường chắn, trụ cầu, leo vỉa hè hoặc chắn ngang trong hầm chui (ảnh 08, 22, 24); một số góc đường bị lặp nhiều lần (đường sát tường chắn ở ảnh 02, 04, 13, 15, 30; dưới cầu vượt ở ảnh 20, 23, 26).
  3. **Thời tiết mưa chưa rõ & nhãn nhiễu dưới gầm xe:** Mặt đường chỉ bóng ướt chứ không thấy hạt mưa rơi trong không khí (và có 3 ảnh nằm trong hầm kín). Nhiều ảnh giữ lại box `car` bị che gần hết chỉ còn dải gầm mỏng (`vis` 0.00–0.18, cao 2–18 px ở ảnh 05, 07, 08, 13, 21, 25, 30) hoặc xe quá xa (`9×4` px ở ảnh 26).
- Tình huống còn thiếu: 
  - Người đi bộ (đặc biệt trẻ em/người thấp) **bị che khuất một phần** (`vis` 0.2–0.7) khi bước ra từ sau xe buýt.
  - Đa dạng mẫu xe buýt, mẫu người đi bộ (trang phục, tư thế chạy/đi nhanh, cầm ô/áo mưa) và phương tiện hai bánh.
  - Hiệu ứng hạt mưa rơi, vệt nước bắn, lóa đèn ban đêm trên kính lái và các góc đỗ/rẽ tự nhiên của xe buýt.
- Đề xuất kịch bản cho lần chạy sau: 
  - Đặt người đi bộ xuất phát từ **phía sau/đầu xe buýt** (xa camera hơn xe buýt) và lưu chuỗi frame liên tiếp để thu được các ca che khuất từng phần (`vis` 0.2–0.8).
  - Random hóa blueprint người/xe buýt, đặt xe buýt đỗ sát lề hoặc xiên góc hợp lý trên làn đường (kiểm tra waypoint tránh vỉa hè), và loại trừ spawn trong hầm chui khi chạy kịch bản mưa.
  - Tăng cường hiệu ứng hạt mưa rơi và áp dụng bộ lọc hậu xử lý nhãn: loại bỏ box có `visibility < 0.2` hoặc kích thước `< 20×20` px để sạch nhiễu.