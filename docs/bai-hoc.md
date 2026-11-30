# Bài học rút ra từ dự án Shipper Simulation

Gom từ 155 commit và nhật ký `docs/viec-dang-do.md` (06/10 → 06/11/2026) của game web Three.js + Vite
(góc nhìn thứ ba, thế giới mở, cốt truyện 6 chương, chế độ Online có máy chủ Node).
Mã commit trong ngoặc `[abc1234]` chỉ tra được trong repo Shipper Simulation; mang sang dự án khác thì coi như ghi chú nguồn.

---

## 0. Dành cho AI đọc file này — CÁCH DÙNG (đọc trước)

1. **Đọc file này đầu phiên**, sau `CLAUDE.md` / tài liệu riêng của dự án đang làm.
2. **Luật của dự án đang làm đứng trên file này.** Bài học ở đây là kinh nghiệm, không phải luật. Khi khác nhau thì làm theo dự án hiện tại.
3. **Chỉ áp bài học khi tình huống thật sự giống.** Con số trong ví dụ (30 m, 0,7 giây, 150k…) là số của game cũ, không chép sang.
4. **Gặp vấn đề, tra mục 2 (bảng tra nhanh theo triệu chứng) trước.** Có bài học khớp thì nói rõ đang áp bài học nào, rồi làm theo quy trình duyệt của dự án.
5. **PHẢI HỎI chủ dự án, không tự quyết, khi:**
   - Vấn đề **mới**, file này không có bài học nào khớp, và cách xử lý có nhiều hướng ảnh hưởng tới lối chơi / dữ liệu / kiến trúc.
   - **Hai bài học mâu thuẫn nhau**, hoặc bài học mâu thuẫn với luật / yêu cầu của dự án hiện tại.
   - Bài học đụng tới **sở thích của chủ dự án cũ** (mục 5). Dự án khác có thể có chủ khác, ý khác.
   - Vấn đề nằm trong danh sách **"đã đổi ý nhiều lần"** (mục 6). Đó là chỗ chưa có đáp án đúng.
   - **Bị kẹt**: đã áp bài học / thử sửa 2 lần mà lỗi vẫn còn, hoặc sửa chỗ này lại hỏng chỗ khác.
     Dừng lại, báo đã thử gì, kết quả ra sao, đề xuất hướng tiếp. Không thử mò tiếp lần thứ 3.
   Khi hỏi: nói ngắn vấn đề, bài học liên quan (nếu có), 2–3 phương án kèm ưu / nhược, phương án mình đề xuất.
6. Dự án mới phát sinh bài học mới → ghi thêm vào file bài học của dự án đó, cùng kiểu: *Triệu chứng → Nguyên nhân → Cách sửa → Bài học*.

---

## 1. Mười luật vàng (áp gần như mọi game / ứng dụng web)

1. **Đo trước, sửa sau.** Hiệu năng: đo số lần vẽ, số vật cập nhật mỗi khung, ms / khung, CPU hay GPU nghẽn. Cân bằng: chạy bot đo trước / sau. Không đoán.
2. **Một nguồn sự thật** cho mỗi thứ: một đồng hồ game (không `setTimeout` cho lối chơi), một bộ ngẫu nhiên có seed (không `Math.random` cho thứ ảnh hưởng luật), một file chữ, một hàm luật dùng chung cho cả hình vẽ lẫn logic.
3. **Trạng thái phải dựng lại được từ bản lưu.** Mỗi kiểu bước / màn mới phải trả lời: mở bản lưu ngay giữa bước này thì thế giới dựng lại thế nào?
4. **Thêm trường dữ liệu = thêm giá trị mặc định + đường nâng cấp bản lưu cũ + ô trong công cụ chỉnh + kiểm tra hợp lệ + bài thử.** Thiếu một cái là có lỗi.
5. **Mọi hệ thống phạt phải biết khi nào đang chạy nội dung kịch bản** (cốt truyện, hướng dẫn) để nới / tắt. Không thì ra ngõ cụt (softlock).
6. **Luật nào làm người chơi thua thì người chơi phải nhìn thấy được** (vùng nhìn, vòng nghe, cảnh báo trước).
7. **Sửa vật lý / va chạm / lưu-tải xong thì chạy lại mọi kịch bản liên quan.** Bản sửa trước của chính mình hay sinh lỗi mới.
8. **Bot tự chơi là công cụ tìm lỗi mạnh nhất.** Làm sớm. Nhưng bot không thay được người thật khi đo độ khó.
9. **Game mới làm ra thường quá khó.** Đặt sẵn các hệ số nhân tổng (thiệt hại, hạn giờ, tiền thưởng) trong file dữ liệu để chỉnh nhanh.
10. **Thiết kế cho chơi nhiều người từ sớm:** của chung / của riêng, không dừng / tua giờ riêng, tiền / điểm do máy chủ tính.

---

## 2. Bảng tra nhanh theo triệu chứng

| Triệu chứng | Nguyên nhân hay gặp | Xem mục |
|---|---|---|
| FPS thấp; tắt bóng / giảm độ phân giải không đỡ | Nghẽn CPU: quá nhiều lần vẽ, quá nhiều vật tính lại ma trận | 3.1 |
| Vật biến mất khi camera quay đi / lúc có lúc không | Vùng bao (bounding) cũ của InstancedMesh / mesh gộp | 3.1 |
| Mặt / miếng dán lấm tấm khi nhìn xa | z-fighting | 3.1 |
| Nhân vật / NPC bay lên trời, chìm sàn dần | Cộng dồn độ lệch mỗi khung, mượn độ cao của vật khác | 3.2 |
| Đi xuyên tường / cột mỏng khi bị húc | Bước di chuyển lớn hơn bề dày vật cản | 3.2 |
| Tường vô hình, kẹt ở mép | Hai ràng buộc trùng đúng một đường biên, thiếu dung sai | 3.2 |
| NPC kẹt cầu thang / đứng yên mãi | Lưới tìm đường thô hơn bước chân, không có lưới an toàn | 3.2 |
| Camera giật, lọt vào nhà | Né mọi vật rồi bật ra tức thì | 3.3 |
| Bấm nút không ăn | Dựng lại DOM mỗi khung | 3.4 |
| UI đè nhau, bong bóng che mặt | Không có thứ tự lớp chung, neo độ cao cố định | 3.4 |
| Phím E / Enter "bị ăn" | Thành phần đang ẩn vẫn bắt phím | 3.4 |
| Bấm Tiếp tục → game đứng | Trường mới thiếu trong cấu trúc rỗng / bản lưu cũ | 3.5 |
| Mở bản lưu giữa chừng → mất đạo cụ, NPC đứng yên, kẹt | Đạo cụ chỉ tạo lúc "vào bước", không dựng lại khi tải | 3.5 |
| Kẹt cốt truyện, không đi tiếp được | Sự kiện chỉ kiểm một lần; hệ thống phạt chen vào; người chơi làm khác thứ tự | 3.6 |
| Hiện chữ thô `[[khoa.chu]]` / "null" | Thiếu khóa chữ / dữ liệu rỗng | 3.6, 3.9 |
| Hẹn giờ lệch khi tua / tạm dừng | Dùng `setTimeout` thay đồng hồ game | 3.7 |
| Người chơi kêu khó / bị phạt oan | Thêm luật mới mà không chỉnh hạn giờ cũ; phạt không xét nguyên nhân | 3.8 |
| Bài thử hỏng sau khi chủ dự án sửa dữ liệu | Bài thử lấy cứng phần tử đầu tiên | 3.9 |
| Chữ có dấu bị vỡ khi lưu file lớn | Giải mã UTF-8 từng mảnh request | 3.10 |
| Âm thanh không kêu dù đã gắn file | Hàm lúc trả giá trị, lúc trả Promise | 3.10 |
| Ảnh xem trước link (OG) không hiện | Trang quá nặng (LinkedIn chỉ đọc < 3 MB) | 3.10 |
| Hai người thấy khác nhau / gian lận được | Tính ở máy người chơi thứ lẽ ra máy chủ tính | 3.11 |
| Quên import / sập vì trùng tên sau khi tách file | Gắn nhiều file vào cùng prototype | 3.12 |

---

## 3. Bài học theo nhóm

Mẫu mỗi dòng: **Triệu chứng → Nguyên nhân → Cách sửa → Bài học**.

### 3.1 Three.js / WebGL / hiệu năng

- 35–43 FPS; tắt bóng hay giảm độ phân giải không đổi gì → nghẽn CPU: ~15.000 vật tính lại ma trận mỗi khung (~5 ms) + ~1.450 lần vẽ (~19 ms) →
  (1) đóng băng vật đứng yên (`matrixAutoUpdate = false`, có bộ canh tự mở băng khi vật bị dời + danh sách "vật cử động");
  (2) gộp mảnh đứng yên cùng chất liệu theo ô không gian (~100 m);
  (3) người ở xa gộp thành 1 khối;
  (4) `camera.far = fog.far + một chút`
  → ~54 FPS [ca95f81].
  **Bài học:** game low-poly nhiều khối thường nghẽn ở số lần vẽ và tính ma trận, không phải pixel. Bộ ba rẻ: đóng băng + gộp theo ô + cắt xa bằng sương.
- Khu tàu lag (852 lần vẽ) → mỗi khối một màu nên không gộp được → ghi màu vào đỉnh (vertex color) để gộp chung, chỉ khối lớn đổ bóng, hiệu ứng chỉ để nhìn thì tính 5 khung một lần → 168 lần vẽ, 48 → 23 ms [a4bb296].
  **Bài học:** khác màu không phải lý do để tách mesh. Giới hạn `castShadow`. Phần trang trí tính thưa.
- Khi gộp hình có scale âm (lật gương) → mất mặt → phải đảo chiều tam giác [ca95f81].
- 530k tam giác người → bản đơn giản khi cách camera > 30 m, vùng đệm 4 m chống nhấp nháy, 6 khung mới xét đổi 1 lần → 280k, thời gian vẽ giảm một nửa [a43e603].
  **Bài học:** LOD luôn kèm vùng đệm (hysteresis) và giãn tần suất xét.
- Giờ cao điểm không thấy xe kẹt → InstancedMesh giữ vùng bao tính lúc còn rỗng nên bị cắt ngoài tầm nhìn → gọi `computeBoundingSphere/Box` sau khi đổi instance [9dcf219].
  **Bài học:** mesh động / instanced phải tính lại vùng bao, hoặc tắt `frustumCulled`.
- Mặt dán lên đầu lấm tấm khi nhìn xa → z-fighting → `polygonOffset` + phóng miếng dán to 2–3% [8c5db8f].
- Đoàn tàu vẽ ngược (toa nằm trước đầu máy) → hình và hộp va chạm lệch nhau ~3 s [65645b6].
  **Bài học:** kiểm hướng "phía trước" của model bằng mắt; hình và va chạm lấy hướng từ cùng một nguồn.
- Nhân vật "gãy người" → thân xoay quanh gót chân thay vì hông, và không trả dáng về [d74e660].
  **Bài học:** đặt tâm xoay đúng khớp; mọi dáng tạm phải trả về; viết hàm dùng chung (vd `hipBend`).
- Tay không nắm tay lái mọi kiểu xe → tính góc vai / khuỷu bằng hình học (kiểu IK), với không tới thì chồm lưng.
  **Bài học:** tính tư thế theo hình học, đừng đặt tay riêng cho từng mẫu.
- Màn loading giật khi game dựng thế giới (bận luồng chính ~3 s) → chỉ dùng hoạt ảnh CSS `transform` / `opacity` (chạy trên compositor), không vẽ game phía sau khi loading còn che.
- Đồ chỉ để nhìn (xe nền) lộ là đồ giả khi tới gần → mờ dần khi vào gần, hiện lại ở xa.
- Ảnh "chụp thật trong thế giới 3D" ra trống vì nhân vật đã đi trước lúc chụp → chụp ngay khi sự kiện xảy ra, lưu lại, hụt thì thử lại mỗi giây.
- **Thiết kế mô hình để gộp được ngay từ đầu:** 1 chất liệu, màu ghi vào đỉnh hoặc atlas texture [bde5d31, 7fe08da, 67091e9].

### 3.2 Va chạm / vật lý / NPC

- NPC bay lên trời (tới 11 m) → độ cao lấy từ khung trước (đã cộng cú nhún) nên cộng dồn → tính từ nền gốc [a4bb296, f79524b].
  Gập người khi ngồi xe cũng cộng dồn y như vậy.
  **Bài học:** biến đổi trình diễn mỗi khung tính từ giá trị gốc, không cộng vào trạng thái vật lý.
- Người lạ bay lên khi người chơi lên cầu → mỗi khung bị gán độ cao của NGƯỜI CHƠI.
  **Bài học:** mỗi thực thể bám mặt đất dưới chân chính nó; đừng mượn trạng thái thực thể khác cho tiện.
- Tường vô hình chỗ hai mặt đi chồng nhau 0,4 m → luật bắt cả thân nằm trọn trong MỘT mặt → cho đi nếu thân nằm trên hợp các mặt cùng độ cao.
  Kẹt sát lan can (lệch vài mm là "ra ngoài mép") → nới mép mặt đi rộng hơn thân 6 cm để lan can mới là thứ chặn [f79524b].
  **Bài học:** chỗ nối và mép biên cần dung sai; chỉ để MỘT hệ thống chặn ở mỗi đường biên.
- Bị húc văng xuyên cột lan can 0,2 m (mỗi bước 0,75 m) → chia bước ≤ 12–15 cm, kể cả cú né [f79524b].
  **Bài học:** bước di chuyển phải nhỏ hơn bề dày vật cản mỏng nhất (substep).
- NPC kẹt đầu cầu thang → lưới tìm đường dò 40 cm, bước chân dò 15 cm → cùng 15 cm + lưới an toàn: 4 s không nhích được 1 m thì đặt ra sau lưng người chơi, ngoài tầm nhìn [65645b6].
  **Bài học:** tìm đường và luật di chuyển cùng độ phân giải; NPC đồng hành luôn cần lưới an toàn chống kẹt.
- Sửa "NPC lơ lửng" (lấy mặt cao nhất trong 0,6 m quanh chân) → **chính bản sửa này** làm NPC rơi khe, bị đẩy vào thân tàu → thêm "cấm bước hụt quá 0,8 m".
  **Bài học:** sửa vật lý xong chạy lại cả kịch bản / bot liên quan.
- NPC đi nhầm hướng khi người chơi ngồi xe → lấy tọa độ cục bộ của hình gắn trên xe → dùng `getWorldPosition`.
- Đạo cụ chặn đường dọn đi vẫn còn va chạm → không gỡ khỏi lưới va chạm.
  **Bài học:** thêm / xóa vật thì cập nhật cả lưới va chạm.
- Xuống xe luôn bên trái → lọt tường rồi bị đẩy văng → chọn chỗ đứng không dính tường; đứng dậy khỏi ghế thì về đúng chỗ đứng trước đó [e22644c, 29d43b8].
  **Bài học:** khi đặt lại vị trí, kiểm va chạm trước; ưu tiên chỗ đã biết đi được.
- NPC đứng giữa đường, chỗ hồi sinh giữa đường, chó lao qua sông → điểm đặt không kiểm hợp lệ.
- Xe bot quẹo gắt, xuyên nhau → rẽ theo cung, "giữ chỗ" ngã tư (tới trước đi trước, lối ra kẹt thì không vào) [9360f8d].
- Không bao giờ đuổi kịp tên cướp → nó chạy theo % tốc độ của LOẠI xe, còn xe người chơi đang hư chỉ chạy 60% → tự sửa xe khi bắt đầu dí [0999df1].
  **Bài học:** tốc độ AI đuổi / bị đuổi phải tính theo năng lực THẬT lúc đó của người chơi.
- Ngoại hình NPC đổi mỗi ngày → cố định theo seed riêng của từng nhân vật.
- **Quét lưới toàn bản đồ (25 cm)** tìm chỗ đứng được mà không tới được: tìm ra nhiều tường vô hình.

### 3.3 Camera / điều khiển

- Zoom giật → né mọi vật rồi bật ra tức thì → chỉ né nhà, vào nhanh ra chậm; đứng yên > 0,6 s mới né cả cây / cột; dò 3 tia; giữ chỗ đã kéo vào 0,7 s rồi mới lùi [29d43b8, f335b86, 40d86a8].
  **Bài học:** va chạm camera: lọc theo loại vật, vào nhanh ra chậm, có độ trễ, nhiều tia.
- Camera lọt lên lầu khi ra khỏi hầm → khối chỉ dùng để chặn camera [7c65963].
- Cảnh phim: đặt máy quay cố định; góc "mắt người chơi" hay bị cây che.
- Phanh xe lần nào cũng làm đổ hàng → lực phanh luôn vượt ngưỡng phạt → thêm "phanh êm" dưới ngưỡng [e501ab1].
  **Bài học:** đối chiếu thông số điều khiển với ngưỡng phạt; thao tác bình thường không được tự kích phạt.
- Người chơi không xoay được camera bằng phím → camera tự xoay về sau lưng sau ~0,8 s.
- Khóa con trỏ chuột (pointer lock) không chạy trong trình duyệt nhúng → cần cách điều khiển thay thế.
- Mọi ngưỡng điều khiển đưa ra file cân bằng [684d8a0].

### 3.4 Giao diện (DOM, HUD)

- Bấm chuột nhận đơn không ăn → điện thoại dựng lại nút mỗi khung (đồng hồ đếm ngược), cú bấm = nhấn + nhả trên CÙNG một phần tử → so cây DOM, chỉ sửa phần đổi (`morph.js`) [010849a].
  **Bài học:** không gán lại `innerHTML` mỗi khung cho UI có nút.
- Che nhau lặp lại ~8 lần: điện thoại che bảng mục tiêu, bong bóng che mặt boss to (neo độ cao cố định), bong bóng chat trùng bảng tên, viền hướng dẫn bị khung cắt.
  **Bài học:** có một bảng thứ tự lớp (z-index) chung; neo bong bóng theo vóc người.
- Bong bóng gần mép màn hình bị bóp hẹp nên chữ nhảy dòng → rộng theo câu, làm tròn pixel, kẹp trong màn hình; biển dài tự co chữ.
- Phím E bị "ăn" → thẻ lớn đang ẩn vẫn nhận phím; câu "chờ E" treo cả đoạn và chiếm phím.
  **Bài học:** UI ẩn phải nhả phím; phím dùng chung cần thứ tự ưu tiên; hai nút E gần nhau thì chọn cái gần hơn.
- Màn thua chỉ bấm chuột được → thêm E / Enter.
  **Bài học:** mọi màn phải dùng được bằng cả phím lẫn chuột.
- Hướng dẫn tự tắt sau 2 s / "bấm ra ngoài để tắt" → người chơi đọc không kịp, bấm nhầm → nút Tiếp / Đã rõ (Enter / Space).
- Hướng dẫn kiểu spotlight chặn mọi thao tác; nút cần bấm lại không có → kẹt bước → luôn có nút dự phòng [e22644c, f335b86].
- Thông báo dồn đống → tối đa 2 cái, còn lại xếp hàng.
- Gợi ý mâu thuẫn trạng thái (nhắc "Bật nhận đơn" khi đơn đang bị chặn; thanh "Đi đến" vẫn hiện khi đã tới).
  **Bài học:** gợi ý phải đọc cùng trạng thái mà luật dùng.
- Chữ hướng dẫn "Bấm Mặc" nhưng nút ghi "Gắn vào"; tên app lệch giữa tin nhắn và nút.
  **Bài học:** chữ hướng dẫn lấy nhãn nút từ cùng một khóa chữ.
- Chữ không hợp ngữ cảnh (đêm mà than nắng) → thẻ điều kiện `[day]` / `[night]` / `[damaged]` trong file chữ.
- Có đơn thì điện thoại tự bật, tự nhảy app → bỏ, chỉ rung + báo.
  **Bài học:** không giành quyền điều khiển của người chơi.
- Emoji mới hiện ô vuông trên Windows 10 → dùng emoji cũ + kiểm tra hợp lệ cảnh báo emoji quá mới [95879b6].
- Biểu tượng nổi trên cửa hàng gây rối → tối đa 3 cái trong 60 m, chỗ đã ghé thì thu nhỏ, ẩn khi có cảnh phim / hộp thoại [40d86a8].

### 3.5 Lưu / tải game (nhóm lỗi nhiều nhất cùng 3.6)

- Bấm "Tiếp tục" → game đứng → thêm trường mới (`slips`) nhưng quên khai báo trong cấu trúc "trận rỗng", hàm cập nhật mỗi khung báo lỗi → thêm mặc định `[]` + chặn khi thiếu. **Lỗi do Claude gây ra** [65645b6].
  **Bài học:** thêm trường thì rà MỌI chỗ tạo cấu trúc (kể cả bản rỗng); hàm chạy mỗi khung phải chịu được dữ liệu thiếu.
- "Tiếp tục" văng lỗi lúc mới mở game → cả `zone` và `zones` đều rỗng nên phép so "khác nhau" ra sai.
  **Bài học:** cẩn thận phép so khi trạng thái còn rỗng / null lúc khởi động.
- Mở bản lưu giữa bước → người cần chở đứng yên, mất đạo cụ các bước trước, màn cởi trói không chạy lại [ae4761c].
  Nguyên nhân: đạo cụ chỉ được tạo lúc VÀO bước.
  Cách sửa: hàm "dựng lại khi tải" tách khỏi "khi vào bước"; dựng đạo cụ của mọi bước đã qua; đặt người lên đúng mặt đứng; dựng trận / màn đua CUỐI CÙNG (làm sớm thì bị việc đặt xe ghi đè).
  **Bài học:** bản lưu chỉ giữ dữ liệu; thế giới dựng lại theo bước, đúng thứ tự.
- Xe bị cẩu → mượn xe khác → mở lại game thì kẹt → trạng thái "bị cẩu" không gắn với đúng chiếc xe.
  **Bài học:** trạng thái gắn theo thực thể, không gắn chung chung.
- Chơi lại thì đồ bị nhân đôi → túi được trả về nhưng đồ đã ném ra vẫn nằm dưới đất.
  **Bài học:** đặt lại (reset) phải đặt lại cả túi lẫn thế giới.
- Bản lưu cũ không khớp tính năng mới (chưa có chương mới, kiểu tóc thuộc giới kia, sót gói hàng, thiếu đồ mới) → nâng cấp khi tải: tự nối chương, chọn kiểu gần nhất, tặng bù 1 lần [39c4323].
  **Bài học:** mỗi tính năng mới có đường nâng cấp bản lưu cũ.
- Một tab cũ ghi đè file dữ liệu → hỏi trước khi ghi nếu file vừa được lưu ở chỗ khác. Chế độ Online chặn ghi để không đè bản lưu Offline.
- Bỏ tự lưu định kỳ, chỉ lưu đầu / cuối chương + vài ô lưu tay → giảm số trạng thái giữa chừng phải hỗ trợ [95879b6].
- **Phép thử chuẩn:** ở MỌI bước → lưu → mở lại → chạy 5 khung, không được lỗi. Đưa vào bot QA.

### 3.6 Máy trạng thái / cốt truyện / cảnh phim

- Kẹt cốt truyện (~12 lần). Các kiểu đã gặp:
  - Từ chối chuyến đặc biệt là hết đơn → cho mời lại sau 60 phút [39c4323].
  - Khóa "đứng yên" vẫn giữ khi bước sau đang chờ người khác → chỉ khóa khi đúng người. **Lỗi do Claude** [7c0f470].
  - Bảng bày trận không mở vì lúc vào bước đang có hộp thoại khác → mở lại khi rảnh [ae4761c].
  - Đã tới nơi trước khi bấm 📍 → coi như đã tới nếu ở gần.
  - Đơn thường chen vào giữa chương → trong chương chặn đơn thường [6ea99ce].
  **Bài học:** không dựa vào sự kiện "vào bước" chạy một lần; kiểm điều kiện liên tục. Điều kiện bước chấp nhận người chơi làm khác thứ tự. UI do sự kiện mở cần hàng đợi / thử lại. Khóa điều khiển phải có điều kiện mở rõ ràng.
- Hệ thống tự do phạt chen vào cốt truyện (~6 lần):
  - Xe bị cẩu mà trong chương không có đơn để kiếm tiền chuộc.
  - Tiền nhà đến hạn giữa chương.
  - Ngất 6 tiếng làm lỡ mốc giờ.
  - Bị rượt lúc thể lực thấp nên gần như chắc thua.
  - Đơn ghi "không hết hạn" mà vẫn tính trễ.
  Cách sửa: chương nới / tắt phạt (khất tiền nhà, ngất ngắn khi có hẹn, chạy không tốn thể lực).
  **Bài học:** lập danh sách mọi hệ thống phạt; mỗi đoạn kịch bản kiểm từng cái. Màn bắt buộc không phụ thuộc chỉ số người chơi không kiểm soát được lúc vào màn.
- Game sập → thuộc tính `this.storyZone` trùng tên hàm `storyZone` (ghi đè hàm) [65645b6].
  **Bài học:** không đặt thuộc tính trùng tên phương thức; có công cụ dò.
- Túi còn đồ chương cũ → cheat "nhảy tới bước" không dọn túi → túi hàng TÍNH từ dữ liệu bước; cheat dựng trạng thái y như chơi thật [9c29e28].
  **Bài học:** thứ suy ra được từ tiến độ thì suy ra, đừng tích lũy.
- Giao 2 món mà chỉ bỏ 1 khỏi túi. **Lỗi do Claude.**
  **Bài học:** thao tác danh sách phải xử lý hết phần tử.
- Thoại không hiện → `speakerOf` trả nhầm cả object thay vì `.mesh` [006b801].
  **Bài học:** chú ý kiểu dữ liệu trả về.
- Hiện chữ thô `[[story.propName.bigbike]]` → thiếu khóa chữ → thêm tên cho MỌI loại + bài thử canh khóa.
- Boss kẹt mốc giai đoạn khi đang bị khống chế → xét đổi giai đoạn TRƯỚC khi xét khống chế. Bao ni lông khóa boss vô hạn → boss xé rách bao.
- Âm thanh lệch nhịp với cú chạm → tự dò khoảnh khắc mạnh nhất trong file rồi phát sớm cho khớp.

### 3.7 Thời gian game và thời gian thật

- Bong bóng tính bằng `setTimeout` (giờ thật), cảnh phim tính giờ game → lệch khi tua / tạm dừng → đếm theo vòng lặp game [d05cbe2].
  **Bài học:** mọi hẹn giờ lối chơi dùng đồng hồ game.
- Tiếng sấm phát khi tua giờ (ngủ) → sự kiện chỉ phát khi chuyển trạng thái lúc đang chơi thật [475e79f].
- Thoát game ở phòng trọ được cộng ngày → vào ra nhiều lần làm tiền nhà tới nhanh → bỏ [778b287].
  **Bài học:** hành vi thoát / vào không được tạo lợi thế hay bất lợi lạm dụng được.
- Tab trình duyệt ẩn thì `requestAnimationFrame` dừng → kiểm thử bằng hàm tua khung (`game.step()`); nhịp ping mạng chạy trong Web Worker.

### 3.8 Cân bằng / độ khó / kinh tế

- **Game luôn ra đời quá khó.** Đã giảm ~8 lần: −40%, khách dễ hơn 20%, hư hàng ×0,3, hạn đơn ×1,3, phạt −60%, mục tiêu 10 → 5 đơn, tiền đơn ×1,3, tiền nhà cố định.
  **Bài học:** bắt đầu dễ; có sẵn hệ số nhân tổng (`damageMul`, `deadlineMul`, `fareMul`) trong file cân bằng.
- 20–30% đơn bị trễ → hạn giao tính từ TRƯỚC khi có đèn giao thông → cộng thời gian chờ đèn trung bình × số ngã tư trên đường [ae4761c].
  **Bài học:** thêm hệ thống làm chậm người chơi thì cập nhật mọi hạn giờ / con số cũ liên quan.
- Nhiều hệ số nhân chồng nhau làm boss chết quá nhanh → giới hạn tổng ×2 [65645b6].
- Nhiều đợt cùng tăng độ khó dồn lại (máu giữ qua trận + thêm lính) → khó vọt → đo bằng bot, giảm.
- Tiền nhà tăng mỗi kỳ trong khi chương chặn đơn → không có tiền trả. Xe bị giữ mà không đủ tiền chuộc → kẹt cứng.
  **Bài học:** dò "ngõ cụt kinh tế" khi nhiều hệ thống chồng nhau.
- Phạt "cản trở giao thông" oan → không loại trừ lúc kẹt xe / xe sau đã bị xe khác chặn [475e79f].
  **Bài học:** trước khi phạt, xét nguyên nhân thật; lần vi phạm đầu có thể chỉ nhắc.
- Bị phát hiện "vô lý" → lính NGHE tiếng chân nhưng không có gì vẽ ra → vẽ vòng tai nghe.
  Vùng sáng tầm nhìn lấn ra sau vật che → vẽ và logic dùng 2 luật khác nhau → dùng chung một hàm che (36 tia, bước 0,25 m).
  **Bài học:** luật làm thua phải nhìn thấy được, và hình vẽ dùng CÙNG hàm với luật.
- Độ khó phụ thuộc cách đặt địch nhiều như chỉ số: lính đi tới từng tên dọc lối hẹp thì dễ → kẹp hai bên + kiểu địch ném xa.
- Con số viết cứng trong code → chuyển hết ra file cân bằng, sửa được ở công cụ.
- Bot không đại diện người thật (bot ném trúng gần hết, thắng 7–14 s).
  **Bài học:** báo kết quả bot kèm "CẦN NGƯỜI CHƠI THỬ bằng tay". Bot chỉ được dùng thông tin người chơi nhìn thấy (từng có bot "nhìn trộm" nhãn ẩn).
- Script đo phải đúng số: cộng dồn chỉ số mỗi ngày; thu nhập thật = thu − tiền ứng hộ.

### 3.9 Dữ liệu JSON / công cụ chỉnh / kiểm tra hợp lệ

- Công cụ chỉnh báo "Lưu thất bại … reading '0'" → địa điểm chưa đặt không có lô (sửa 2 lần) [475e79f, 075ede5].
  **Bài học:** mọi hàm phải chịu được dữ liệu dở dang; "lưu hỏng" và "vẽ lại lỗi" báo riêng.
- Bài thử hỏng sau khi chủ dự án sửa dữ liệu bằng công cụ (lấy quán đầu tiên thì gặp quán chỉ mở đêm) [6b5015c, 5b59dce].
  **Bài học:** bài thử chọn dữ liệu theo điều kiện, không lấy cứng phần tử.
- Đổi cấu trúc bản đồ (gộp 2 khối) → ổ gà, kẹt xe vẫn rơi vào lòng đường cũ [033203a].
  **Bài học:** dữ liệu suy ra phải tính lại và có kiểm tra.
- Đổi tên sót chỗ (~4 lần) → công cụ "Đổi tên khắp nơi" + kiểm tra dò tên cũ [ba1a05a].
- Kiểm tra hợp lệ theo luật thiết kế, không chỉ theo kiểu dữ liệu: câu đố không có lời giải (công cụ tự đếm số lời giải), thoại quá dài, chương thiếu bước nhận việc, emoji quá mới, món giá 0.
- Mỗi trường mới đi kèm: ô trong công cụ + kiểm tra + bài thử.
- Mỗi nhân vật / thứ dùng chung chỉ có MỘT nguồn tên / biểu tượng; hai công cụ cùng sửa thì chỉ gộp đúng ô đã sửa.
- Tránh tên trùng nhãn hiệu thật (TikTok → Tích Tắc).

### 3.10 Trình duyệt / build / deploy / âm thanh

- Tiếng lặp không bao giờ phát → `load()` trả thẳng buffer khi đã tải sẵn, code lại gọi `.then` trên buffer → bọc `Promise.resolve` [644534b].
  **Bài học:** hàm khi trả giá trị khi trả Promise là bẫy; luôn trả Promise. Thử cả nhánh "đã có cache".
- Công cụ lưu file làm vỡ chữ có dấu ở file lớn → giải mã UTF-8 từng mảnh request, ký tự nhiều byte bị cắt đôi → `Buffer.concat(chunks).toString('utf8')` [c2e197e].
- LinkedIn không hiện ảnh xem trước → nó chỉ đọc trang < 3 MB (trang game 24 MB) → trang `share.html` ~2 KB có thẻ OG rồi tự chuyển vào game [a12ac04].
- Trình tải (IDM) bắt file .mp3 lúc chạy → gói âm thanh vào code → code nặng → nén bằng ffmpeg (8,9 → 3,9 MB).
- Build 1 file → không đo được % tải thật, trang quá nặng → bỏ, `index.html` nhẹ chứa màn loading, tự tải code để đếm byte [3cad8f0].
- Nhạc lặp có khoảng im ở chỗ nối → Web Audio, chồng 3 s [b879c76]. Hạ tiếng nền khi có nhạc cốt truyện (ducking) [7ab35e3].
- Mã âm thanh chưa có file thì dùng tiếng tổng hợp; giữ danh sách mã chờ gắn file cho người làm sound.
- Máy chạy thử phục vụ code cũ → khởi động lại. Trang tự tải lại khi sửa file → mất trạng thái thử → dựng lại bằng script nhỏ.
- Chụp ảnh tự động: Chrome ẩn qua cổng gỡ lỗi, không cần Playwright.
- **Kiểm sớm giới hạn nơi sẽ chạy / chia sẻ:** dung lượng trang, emoji theo hệ điều hành, trình tải chặn file, trình duyệt nhúng không khóa được chuột.

### 3.11 Chơi nhiều người (Online)

- Đơn sinh trên từng máy cùng seed → 2 người thấy cùng một đơn → máy chủ giữ kho đơn; ai bấm nhận trước được [778b287].
- Máy chủ tính tiền / sao (chạy lại đúng hàm giao hàng); ví do máy chủ giữ (khoản thu lạ không nhận, có trần); số dư chỉ áp khi máy chủ đã nhận hết khoản đã gửi để khỏi nhảy số.
- Mua đồ trừ tiền ở máy người chơi → vẫn gian lận được (còn treo).
  **Bài học:** cái gì cộng / trừ tài sản phải về máy chủ.
- Đồng hồ đèn giao thông tính riêng từ lúc mở game → phải theo giờ máy chủ.
- Tua giờ riêng (nộp phạt tua 15 phút, màn đen "2 tiếng sau…", ngủ) không chạy được khi chơi chung → Online bỏ tua; việc tốn thời gian chạy thanh tiến độ, dừng giữa chừng nhận đúng phần đã làm.
- NPC ảnh hưởng luật (CSGT tuần tra) chạy theo lịch giờ chung + seed thế giới; thứ chỉ để nhìn (xe nền, quần áo người đi đường) mỗi máy tự vẽ.
- Lớp `transport` (send / onReceive) có từ bản Offline → đổi sang WebSocket không phải sửa UI [e22644c].
- Logic máy chủ viết thuần, tách khỏi lưu trữ / mạng; có mạng giả để thử. Luật Online bật theo cờ riêng, Offline giữ nguyên (bộ thử / sim ra như cũ).
- Gửi vị trí 10 lần / s, người ở xa 1 lần / s; im 8 s thì cắt; cùng tài khoản mở tab mới thì đá phiên cũ.
- Tố cáo / phạt giữa người chơi phải qua máy chủ + chống lạm dụng (chỉ tố người đã gặp gần đây, cần nhiều người khác nhau, tố sai thì giảm uy tín).
- Mã cheat khóa khi Online. Biển số bỏ ký tự dễ nhầm (I, O, Q, W, J, 0).

### 3.12 Tổ chức code / git / làm trên 2 máy

- File chính 3.570 dòng → tách thành nhiều file gắn vào cùng prototype (mixin), chỉ dời nguyên văn, so từng dòng [e18ca20]. Hệ quả:
  - Quên import → script dò tên chưa import chạy kèm `npm test`.
  - Trùng tên giữa 2 file → sập [65645b6] → bộ thử dò trùng tên.
- Máy kia phải kéo bản mới về trước khi sửa; `git fetch` trước khi commit.
- Lệnh tiện ích `git add -A` kéo cả thư mục nháp (`sketches/`) lên → commit tay.
- Trang soi / nháp không commit thì máy khác không có → thứ cần dùng lâu thì đưa vào repo.
- Sửa file dài bằng script → kiểm chuỗi cần thay xuất hiện ĐÚNG 1 lần trước khi thay.
- Windows: lệnh bash dài có nháy dễ lỗi → ghi script ra file tạm rồi chạy. Python in tiếng Việt: `PYTHONIOENCODING=utf8`. Dùng đường dẫn tuyệt đối thay `cd`.
- Sau mỗi lần đẩy: ghi mã commit vào nhật ký việc đang dở.
- Không tái cấu trúc sớm khi file còn nhỏ ("chia ra dễ hỏng").

---

## 4. Cách làm đã chứng minh hiệu quả

- **Bot QA chơi cả game từ đầu tới cuối** như người: đi bằng phím, va chạm thật; đường xa thì dịch chuyển nhưng ghi quãng đường; tự kiểm điều kiện bất biến (đồng đội ≤ 8 m, "lơ lửng"). Một lượt tìm ra 8 lỗi kẹt [ae4761c].
- **Bot đo độ khó** nhiều mức (giỏi / kém / ẩu / bất tử), đếm số lần chết, thời gian trận; có phản xạ, lỡ tay, ngắm lệch.
- **Mô phỏng kinh tế không cần màn hình** (`npm run sim`): nhiều chiến thuật × nhiều ngày, so trước / sau bằng %.
- **Mô phỏng màn lẻn** chạy đúng bước 1/30 s như game; kiểm cả chiều ngược ("chạy một mạch phải bị bắt").
- **Luật thuần tách khỏi hình** (sim/, chạy được trong Node), ngẫu nhiên có seed → thử được, chuyển lên máy chủ được.
- **Nội dung bằng dữ liệu + công cụ chỉnh (?editor) + kiểm tra hợp lệ**; chủ dự án tự sửa số / thoại không cần lập trình viên.
- **Cheat để thử**: nhảy tới bước (dựng đúng trạng thái), xong mục tiêu, link vào thẳng trận (`?cheat&fight=…`) không ghi bản lưu, bảng soi trạng thái; dùng cheat thì ghi cờ "đã gian lận".
- **Phác họa trước** (trang HTML trong `sketches/` dùng code thật, ảnh storyboard, ảnh so sánh) cho UI, cảnh phim, nhân vật → ít làm lại.
- **Đo hiệu năng bằng số** (lần vẽ, tam giác, ms / khung) trước và sau.
- **Gợi ý đúng lúc**, mỗi loại tối đa 3 lần; thưởng chơi khéo (ĐÚNG LÚC ×2) thay vì tự động hóa.
- **Mỗi tính năng có mục "chơi nhiều người"** trong phân tích: của chung / của riêng / chỉ để nhìn.
- **Nhật ký việc đang dở** ghi trạng thái, ngày, quyết định chủ dự án, mã commit, việc còn để ý, câu hỏi đang chờ.

---

## 5. Quy trình và sở thích của chủ dự án cũ

Dự án khác có thể có chủ khác. Mục 5.1 nên giữ trừ khi dự án mới nói khác; mục 5.2 là gu riêng, gặp tình huống tương tự thì HỎI lại trước khi áp.

### 5.1 Quy trình (nên giữ)

- Mỗi yêu cầu có đổi code / dữ liệu: phân tích → 2–3 phương án kèm ưu / nhược → đề xuất 1 → **CHỜ duyệt**. Trừ khi chủ dự án nói thẳng "sửa đi / làm đi".
- Câu hỏi ("sao lại…", "check giúp…") thì điều tra, báo nguyên nhân; chưa sửa nếu chưa được bảo.
- Giao diện / cảnh phim / nhân vật: **phác họa ảnh trước, chờ duyệt rồi mới code.**
- Chủ dự án hay duyệt ngắn: "ok", "làm A", "1. ok 2. cách 2", "theo đề xuất hết". Trả lời từng số thì làm đúng từng số.
- Không tự thêm tính năng ngoài yêu cầu; thấy việc nên làm thì đề xuất. Từng bị chê "tài lanh quá".
- **Tôn trọng dữ liệu chủ dự án tự sửa** bằng công cụ: không ghi đè, không "dọn" theo ý mình. Lời thoại AI chỉ viết nháp.
- Không tự xóa code cũ / file mẫu, hỏi trước. Thao tác khó hoàn tác thì hỏi.
- Việc ghi "HOÃN — khi nào tôi nói bật lại" thì KHÔNG tự bật lại.
- Báo cáo tiếng Việt, ngắn, dễ hiểu với người không chuyên; từng điểm Ổn / Đã sửa / Còn vấn đề; **nói rõ lỗi do chính AI gây ra**; nói rõ cái chưa kiểm được; ghi số đo.
- Chỉ commit khi được bảo; không force push.
- Thứ nhỏ chủ dự án nói "kệ đi / không sao" thì thôi theo dõi.

### 5.2 Gu riêng (hỏi lại nếu dự án mới khác thể loại)

- Màn hình gọn — "ĐỪNG ĐỂ RỐI MÀN HÌNH": bỏ thanh tiến độ, tên giai đoạn, nút bấm nhanh (QTE); thay QTE bằng chướng ngại thật.
- Thích thông tin gắn vào thế giới 3D (bong bóng trên trụ đèn, trên đầu NPC) hơn bảng HUD cố định.
- Thoại cốt truyện là bong bóng tuần tự trên đầu; bảng chỉ dùng cho menu chọn (mua bán, phạt). Nói chuyện không dừng giờ, không khóa di chuyển.
- Chỉ phần dạy chơi mới có khung vàng / spotlight; sau đó không guide nào.
- Thích người chơi tự làm hơn cảnh phim tự chạy (bị rượt thì tự chạy, tự tới chỗ nhận việc).
- KHÔNG hỗ trợ ngắm / "bay bám theo"; boss có vòng đòn cố định, chơi vài lần là thuộc; một màu đỏ cho mọi cảnh báo.
- Đồ họa: không lọc PS1, không texture bẩn, mặt không "cute"; ảnh loading phải là hình thật của game.
- Chân thực đời sống Việt Nam (nhà ống, quán cóc, xưng hô theo tuổi / giới; đồ vật hợp đời thật shipper).
- Không dùng tên / hình nhãn hiệu thật; giữ mọi quyền bản quyền.
- Online: máy chủ riêng, không P2P; thử miễn phí trước; Offline phải giữ nguyên khi làm Online.

---

## 6. Chỗ đã đổi ý / còn mâu thuẫn — gặp lại thì HỎI

Những chỗ dưới đây chủ dự án cũ đã đổi hướng nhiều lần, chưa có đáp án chắc chắn. Gặp vấn đề tương tự thì đưa phương án và hỏi, đừng chép lựa chọn cuối cùng.

- **Lưu game:** tự lưu định kỳ + nút lưu → bỏ hết tự lưu, chỉ lưu đầu / cuối chương + ô lưu tay.
- **Hướng dẫn:** tự tắt sau 2 s → nút Tiếp / Đã rõ; nút "Bỏ qua hướng dẫn" bị bỏ.
- **Vào chương / nhiệm vụ:** tự động → người chơi tự tới bấm E.
- **Độ khó:** giảm 40% rồi lại thêm thử thách; máu boss 220 → 400 → 650; thêm lính rồi ngay sau đó giảm. Bot và người thật lệch nhau.
- **Kinh tế:** tiền nhà tăng dần → khất khi có chương → cố định; đã ghi sẵn "quá dễ thì kéo lại".
- **Tua giờ:** luật chơi nhiều người cấm tua, nhưng Offline vẫn có ngủ, màn đen tua giờ, phím chờ giờ hẹn. Hiện tách theo chế độ.
- **Đồ chung / riêng:** nước ngập theo luật là của chung, nhưng ngập trong cảnh cốt truyện chỉ vẽ trên máy mình.
- **Camera:** "chỉ né nhà" → sau lại né cả cây / cột khi đứng yên.
- **Đánh nhau:** góc thứ 3 cầm gậy → góc thứ 1 → đồ shipper → bỏ tay không → 11 món → 8 món. "Mệt thì vung chậm" → "không cần thể lực". Kháng khống chế boss: thêm rồi bỏ.
- **Trợ giúp hay tự động hóa:** vừa cấm đạn bám theo, vừa thêm gợi ý xanh và hệ số ĐÚNG LÚC. Ranh giới phải hỏi.
- **Đăng nhập:** một chỗ chốt "tên tự đặt + mật khẩu, không Gmail", chỗ khác định "đăng nhập Google"; chưa rõ máy chủ nào giữ tài khoản.
- **Build:** 1 file → tách file.
- **Tách file code:** có lúc tách lớn, có lúc hoãn vì "file còn nhỏ, chia ra dễ hỏng".

---

## 7. Chủ đề lỗi lặp lại nhiều nhất (đếm gần đúng)

| Chủ đề | Số lần | Phòng từ đầu bằng |
|---|---|---|
| Kẹt cốt truyện / nhiệm vụ | ~12 | Kiểm điều kiện liên tục, bot QA chạy hết game |
| Va chạm: xuyên, lơ lửng, kẹt góc | ~12 | Substep, dung sai mép, lưới an toàn NPC, quét lưới bản đồ |
| Lưu / tải giữa chừng | ~9 | Hàm dựng lại theo bước, phép thử lưu → mở → chạy 5 khung |
| Giảm độ khó / cân bằng lại | ~8 | Bắt đầu dễ, hệ số nhân tổng, bot đo |
| UI che nhau / nhảy chữ | ~8 | Bảng thứ tự lớp chung, neo theo vóc, kẹp mép |
| Camera che / giật / lọt | ~7 | Lọc vật, vào nhanh ra chậm, độ trễ |
| Hiệu năng | 6 đợt | Gộp / đóng băng / LOD từ đầu, đo số lần vẽ |
| Hệ thống phạt chen kịch bản | ~6 | Công tắc "đang chạy kịch bản" cho mọi hệ thống phạt |
| Test / công cụ hỏng vì dữ liệu dở dang hoặc bị sửa | ~6 | Chọn dữ liệu theo điều kiện, chịu dữ liệu thiếu |
| Âm thanh | ~6 | Luôn trả Promise, nén file, ducking |
| Đổi tên sót chỗ | ~4 | Một nguồn tên + công cụ đổi tên khắp nơi |
| Giờ game ≠ giờ thật | 4 | Một đồng hồ game |
| Sai hướng / tâm xoay model | 3 | Kiểm bằng mắt, hàm khớp dùng chung |
| Trùng tên / quên import sau khi tách file | 2 | Script dò tên, bộ thử dò trùng |

---

## 8. Danh sách kiểm trước khi báo "xong"

- [ ] Bộ thử tự động đạt; luật mới có bài thử mới.
- [ ] Trường dữ liệu mới: có mặc định, có nâng cấp bản lưu cũ, có ô trong công cụ, có kiểm tra hợp lệ.
- [ ] Bước / màn mới: lưu giữa chừng → mở lại → chạy được; không có hệ thống phạt nào gây ngõ cụt.
- [ ] Sửa vật lý / va chạm / camera: chạy lại kịch bản và bot liên quan.
- [ ] Thay đổi kinh tế / độ khó: số đo trước / sau; ghi "cần người chơi thử" nếu chỉ đo bằng bot.
- [ ] Thay đổi nhìn thấy được: đã thử trong trình duyệt, cả nhánh thất bại, đọc console, chụp màn hình.
- [ ] Chữ hiển thị đi qua file chữ; không có khóa thô hay "null" lộ ra.
- [ ] Đã phân tích chơi nhiều người (của chung / của riêng / chỉ để nhìn).
- [ ] Báo cáo nói rõ: cái nào ổn, cái nào chưa kiểm, lỗi nào do mình gây ra.
