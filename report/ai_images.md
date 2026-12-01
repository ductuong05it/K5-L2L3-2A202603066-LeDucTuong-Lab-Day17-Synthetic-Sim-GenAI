# Ảnh sinh bằng AI
- **Model / công cụ:**
  - **Sinh ảnh:** Gemini Image Generation (`Nano Banana` / công cụ `image-generator` sinh 15 ảnh đầu; Gemini web sinh 10 ảnh còn lại).
  - **Hỗ trợ pre-label & rà nhãn:** Ensemble **YOLO11x** (`imgsz=1280`, TTA) + **RT-DETR-X** (gộp bằng Weighted Boxes Fusion) để tạo nhãn khởi tạo, sau đó rà sửa thủ công bằng `scripts/label_ai.py` (`out/label_ai.html`) và xuất `ai_images/boxes.xml`.

- **Prompt (ghi các prompt đã dùng):**
  Tất cả ảnh dùng khung hình `16:9`, góc nhìn `dashcam` qua kính lái ô tô tại Việt Nam, không chèn chữ/timestamp:
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ — giữ 4 ảnh `g1_01`, `g1_03`–`g1_05`):**
    - `dashcam photo, Vietnamese residential street in daytime, yellow-and-green city bus parked at the roadside, a young schoolchild with a backpack stepping out from behind the rear of the parked bus onto the road, parked sedan nearby, realistic natural lighting`
    - Các biến thể: xe buýt xanh trắng gần cổng trường (`g1_02` — *đã loại*), minibus trắng xanh buổi chiều muộn (`g1_03`), xe buýt đỏ vàng khu chung cư (`g1_04`), xe khách đỗ lề trái đường thị trấn (`g1_05`).
  - **G2 (Đêm mưa, người băng qua đường — giữ 5 ảnh `g2_01`–`g2_05`):**
    - `dashcam photo, Hanoi city street at night in heavy rain, headlights illuminating wet asphalt reflections, pedestrian in a raincoat crossing at a crosswalk ahead of a city bus and cars`
    - Các biến thể: người cầm ô qua ngã tư có giọt mưa trên kính lái (`g2_02`), hai người đi bộ băng ngang đại lộ đêm mưa (`g2_03`), vệt mưa trước đèn pha và xe buýt đối diện (`g2_04`), đường ngập nước phản chiếu đèn phố (`g2_05`).
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ — giữ 5 ảnh `g3_01`–`g3_05`):**
    - `dashcam photo, narrow Vietnamese residential alley in daytime, tube houses with balconies and overhead power lines, sedans parked along one side, several pedestrians walking along the lane`
    - Các biến thể: ngõ phố sáng sớm xe SUV/hatchback đỗ sát lề (`g3_02`), ngõ chợ có xe tải nhỏ Suzuki và người đi chợ (`g3_03`), phố cũ xe đỗ hai bên chỉ chừa lối hẹp ở giữa (`g3_04`), ngõ đông người lách qua xe đỗ (`g3_05`).
  - **G4 (Sương mù hoặc ngược sáng — giữ 5 ảnh `g4_01`–`g4_05`):**
    - `dashcam photo, Vietnamese suburban road in dense morning fog, low visibility, silhouettes of a city bus and cars ahead with glowing taillights, a pedestrian walking on the roadside`
    - Các biến thể: cao tốc sương mù dày (`g4_02`), nắng chiều ngược sáng gắt lóa kính lái (`g4_03`), hoàng hôn ngược sáng trên đại lộ (`g4_04`), đường thị trấn miền Bắc trong sương mù xám (`g4_05`).
  - **G5 (Giờ tan tầm đông đúc — giữ 5 ảnh `g5_01`–`g5_05`):**
    - `dashcam photo, crowded Hanoi arterial street at evening rush hour, dusk lighting, heavy traffic with city buses, cars, and motorbike riders, pedestrians waiting and crossing near the curb`
    - Các biến thể: ngã tư TP.HCM giờ cao điểm sáng (`g5_02`), điểm dừng xe buýt đông người chờ (`g5_03`), ùn tắc dưới cầu vượt đô thị (`g5_04`), ngã tư chập tối đèn phanh dày đặc (`g5_05`).

- **Số ảnh sinh ra:** `25` (5 nhóm, mỗi nhóm 5 ảnh) · **Số ảnh loại:** `1` (`g1_02.png` — trẻ em xuất hiện đi phía trước đầu xe buýt thay vì bước ra từ sau xe buýt) · **Số ảnh giữ lại:** `24` (`G1`: 4, `G2`: 5, `G3`: 5, `G4`: 5, `G5`: 5).

- **Lỗi thường gặp ở ảnh AI:**
  - **Lỗi chữ viết & chi tiết nhỏ (hallucination):** Biển hiệu cửa hàng, bảng LED tuyến xe buýt và biển số xe ở xa thường bị sai dấu/loạn ký tự khi phóng to (`g1_01`, `g3_02`, `g4_03`).
  - **Lỗi logic chi tiết trang phục/góc máy:** Một số người đi bộ trên vạch qua đường lại đội mũ bảo hiểm (`g5_02`) hoặc trẻ em đi bộ cầm mũ bảo hiểm (`g1_01`); góc đặt dashcam ở `g5_03` hơi cao giống góc cabin xe buýt/xe tải; có logo/watermark nhỏ của Gemini ở góc dưới phải trên 10 ảnh sinh từ web (`g1_03`–`g1_05`, `g2_04`–`g2_05`, `g3_04`–`g3_05`, `g4_05`, `g5_04`–`g5_05`).
  - **Chưa bám sát quan hệ che khuất theo prompt:** Ở nhóm `G1`, model đôi khi đặt trẻ em đi ở phía trước mũi xe buýt (`g1_02` phải loại bỏ) hoặc quá sát bên ngoài thay vì khuất sau thân xe.
  - **Mật độ quá dày ở cảnh đông đúc (`G5`):** Nhiều người lái xe máy và người đi bộ bị che khuất chồng chéo ở hậu cảnh, gây khó khăn cho việc gán đủ từng box thủ công.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:**
    1. **Tính chân thực và đúng bối cảnh Việt Nam:** Tái hiện sát thực tế giao thông Việt Nam (ngõ hẹp, nhà ống, dây điện, xe máy dày đặc, biển hiệu tiếng Việt, xe buýt nội đô), giảm rõ rệt khoảng cách *Sim-to-Real*.
    2. **Thời tiết và ánh sáng đa dạng, đúng kịch bản:** Thể hiện tốt hạt mưa rơi, giọt nước bám kính lái ban đêm (`G2`), sương mù dày làm mờ hậu cảnh (`G4`) và lóa nắng ngược sáng — những yếu tố lô CARLA `S-01` chưa đạt.
    3. **Tư thế và bố cục tự nhiên:** Người đi bộ và phương tiện đa dạng trang phục, độ tuổi, hướng di chuyển; xe buýt dừng đỗ hợp lý dọc lề đường, không bị lỗi đâm ngang tường/leo vỉa hè hay chui trong hầm như lô CARLA.
  - **Kém CARLA:**
    1. **Không có ground-truth tự động:** Phải dùng detector pre-label rồi kiểm tra/sửa thủ công (`boxes.xml`), không có sẵn segmentation mask từng pixel hay chỉ số `visibility` chính xác, và dễ sót các `person` nhỏ ở hậu cảnh quá đông (`G5`).
    2. **Khó kiểm soát thông số chính xác và tính liên tục (temporal consistency):** Không đặt được khoảng cách mét, góc pitch/FOV hay sinh chuỗi frame liên tiếp của cùng một tình huống như môi trường mô phỏng CARLA; vẫn có nguy cơ xuất hiện lỗi chi tiết nhỏ (chữ giả, trang phục phi logic).
