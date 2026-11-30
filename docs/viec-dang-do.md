# Việc đang dở — Shipper Simulation

Ghi lại những việc đã bàn mà chưa làm / còn treo, để đổi máy hay đổi tài khoản Claude vẫn làm tiếp được.
Làm xong mục nào thì xóa (hoặc chuyển xuống "Đã xong gần đây"). Cập nhật lần cuối: 24/10/2026.

## ⏸ Hoãn có chủ đích

### 🚲 Đi xe đạp thì KHÔNG bị phạt (14/10 — chủ game yêu cầu, khi nào bật lại chủ game sẽ báo)
- Công tắc: thẻ ⚖️ Cân bằng → `economy.pedalNoFines` (1 = bật luật, 0 = phạt như mọi xe). Đang dùng xe đạp (gs.power = pedal) thì:
  không dán phạt đỗ xe, không cẩu xe, không phạt sân bay / cản đường / vượt đèn đỏ, chốt CSGT + CSGT tuần tra cho qua (game.js `noFines()`).
  Xe máy / xe điện vẫn bị phạt như cũ.

### 💬 Tin nhóm tài xế: TẮT HẲN (15/10 — chủ game: "khi nào tôi nói bật lại thì bật, vì liên quan cốt truyện")
- game.js `GROUP_CHAT_ON = false` → không có tin nhóm Hội Shipper (dự báo, quảng cáo, mẹo, kẹt xe…). Vào hãng chỉ có tin chào mừng của hãng.
  Bật lại: đổi thành true (mỗi ngày vào nhóm 1 lần — flags.groupDay, trước đây mở lại game là thêm 3 tin nữa).

### Đăng nhập tài khoản + lưu save trên mạng (Firebase)
- **Chỉ làm khi đã xong hết tính năng** (chủ game muốn nối Firebase 1 lần cho gọn).
- Đã chốt:
  - Firebase (Auth + Firestore), vẫn đăng game trên GitHub Pages như cũ.
  - Đăng nhập bằng **tên tự đặt + mật khẩu**, không dùng Gmail/email: ngầm đổi tên → email giả `ten@shipper-sim.game`.
    Tên 3–16 ký tự (chữ không dấu, số, `_`, không phân biệt hoa thường), mật khẩu ≥ 6 ký tự.
  - **Bắt buộc đăng nhập mới được chơi.**
  - Quên mật khẩu: lúc đầu chủ game đặt lại bằng tay trong trang quản lý Firebase; mã khôi phục để sau (cần Cloud Functions / gói Blaze).
  - **Không được làm mất save cũ**: save hiện ở `localStorage` (`SAVE_KEY` trong `src/game.js`, ghi lúc 06:00 / ngủ dậy qua `saveGame()`)
    → chuyển vào tài khoản đầu tiên đăng nhập trên máy đó.
  - Chủ game tự tạo dự án Firebase (Claude hướng dẫn từng bước), dán cấu hình vào code.

## 💬 Đang bàn
### 📚 File bài học `docs/bai-hoc.md` (30/11 — XONG, commit 82c23c0)
- Gom mọi lỗi đã sửa + bài học từ 155 commit và file này, để mang sang dự án khác cho AI đọc. Mục 0 dặn AI: áp khi khớp, HỎI khi vấn đề mới / bài học mâu thuẫn / bị kẹt.
- Có bài học mới đáng giữ thì ghi thêm vào đó (mẫu: Triệu chứng → Nguyên nhân → Cách sửa → Bài học).

### 💰 Tiền nhà 150k · tinh thần hao ½ · tiền đơn ×1,3 (06/11 — XONG, commit bed105f)
- Tiền nhà: rentBase 150, rentStep 0 → kỳ nào cũng 150k.
- Tinh thần: mọi khoản trừ ≈ ½ (kẹt xe 0,3 → 0,12/phút, sao 1★ −12 → −6…), thức quá 16 tiếng ×2 → ×1,5, ngồi ghế hồi 0,2/phút tới 80.
- Tiền đơn: ô mới `order.fareMul` = 1,3 (⚖️ Cân bằng) nhân giá món + tiền theo km (OrderManager.buildOrder + economy.js); phụ phí giữ nguyên.
  Máy chủ Online dùng chung OrderManager → tiền đơn Online cũng ×1,3.
- Game dễ hơn nhiều; nếu sau này thấy quá dễ: kéo order.fareMul xuống 1,15 hoặc cho tiền nhà tăng lại nhẹ (rentStep 50).

### 🔧 Màn dí cướp: tự sửa xe (06/11 — XONG, commit 0999df1)
- Lỗi: tên cướp chạy = 85% tốc độ tối đa của LOẠI xe, xe hư chỉ chạy 60–100% → hư dưới ~60% là không bao giờ đuổi kịp.
- Sửa: bắt đầu dí (việc "chase" người chơi phải đuổi, không tính "follow") và mỗi lần mất dấu chơi lại → xe 100%, hết chết máy,
  xăng/pin ≥ nửa bình (`storyChaseFixBike` trong game/story.js; báo bằng thông báo `story.chase.fixed`, đang chiếu cảnh phim thì báo lúc hết cảnh phim).
- Thêm: màn đua chương 6 (xe anh Đạt mượn) không còn bị chậm theo độ hư xe của người chơi (game.js bike.update hp, race.js canh tàu hỏa).
- Chơi nhiều người: chỉ đụng xe của chính người chơi (cốt truyện chơi riêng).

### 🎮 Giảm độ khó + lái dễ hơn + mã cheat (03/11 — XONG, commit e501ab1)
- Chủ game: người chơi kêu giao hàng / chở khách quá khó (giảm 70%), lái khó, phanh khó, dùng phím mũi tên không xoay được camera, CSGT phạt nhiều.
- Đã làm:
  - **Hư hàng / khách sợ × 0,3** (`driving.damageMul`, nhân trong `DeliveryItem.tick/event` — xếp túi sai không nhân) · **thời hạn đơn × 1,3** (`order.deadlineMul`).
  - Xe đạp 18 → **27 km/h** (gear.json xeDap maxSpeed 7,5, accel 3,1) · chạy bộ Shift 22 → **16 km/h** (`driving.runSpeed`).
  - **Phanh êm**: Space hoặc S / ↓ (1 phím) giảm tốc `driving.softBrake` = 6 m/s² (dưới ngưỡng 6,5 → không đổ hàng); giữ Space + S = phanh gấp như cũ.
    Thêm phím phanh Ctrl phải / số 0 bàn phím số. (Trước đây xe máy phanh lần nào cũng vượt ngưỡng → lần nào cũng đổ hàng.)
  - **Camera tự xoay** (Cài đặt → ô "Camera tự xoay", mặc định bật): lái xe thả chuột 0,8 giây là về sau xe (trước 2 giây; chuột rung nhẹ không tính);
    đi bộ đi tới / sang ngang thì camera từ từ quay ra sau lưng (đi lùi thì không).
  - **Đèn giao thông trên HUD**: giữa dưới màn hình hiện đèn ngã tư phía trước (≤ 45 m) + số giây còn lại + "📷 có camera"; đỏ mà còn chạy nhanh sát vạch → nháy đỏ.
    Bóng đèn 3D to hơn (0,1 → 0,13). Code: `lightPhase` (sim/lights.js), `lightAhead` (game/roadRules.js), `hudLight` (visuals.js), `Hud.light`.
  - **CSGT dễ hơn**: chạy đúng luật + có mũ → chốt vẫy cho qua (không dừng xe); quá tốc độ dưới `economy.policeGraceKmh` = 5 km/h cho qua.
    Tiền phạt giảm hết: CSGT 100 → 40k · không mũ 60 → 25k · đèn đỏ 100 → 40k (ghi hình 15% → 8%, camera 70% → 40%, tối đa 1 lần/ngày) ·
    cản đường 50 → 20k · dán phạt đậu xe 50 → 20k (xác suất /2) · cẩu xe 150 → 60k (xác suất /2) · sân bay 50 → 20k · quá hạn +50% → +30% · trừ tinh thần /2.
  - **Mã cheat kiểu GTA** (cả bản build, chỉ Offline): phím ` → ô nhập mã. GIAUTO · HOISUC · DAYXANG · NAMSAO · XOANO · HANGBEN · BATTU · XEXIN
    (`interactions/cheatCodes.js`, `ui/cheatBox.js`; dùng rồi ghi `gs.flags.cheated`). Online gõ mã → báo không dùng được.
- Chơi nhiều người: số cân bằng nằm ở balance.json / gear.json (máy chủ dùng chung); phanh, camera, HUD đèn chỉ là cảm giác điều khiển trên từng máy;
  mã cheat khóa khi Online. Lưu ý: đồng hồ đèn (`lightT`) đang tính riêng từng máy từ lúc mở game — khi làm đèn chung cho Online cần lấy theo giờ máy chủ.
### 🚀 Tăng FPS (03/11 — XONG, commit ca95f81)
- Chủ game: "FPS tụt lắm". Đo (Chrome ẩn dùng GTX 1660, 1600×900): đang chơi 35–43 FPS — có từ trước (bản trước màn loading y vậy), nghẽn ở CPU
  (tắt bóng / giảm nửa độ phân giải không đổi): 15.133 vật thể tính lại vị trí mỗi khung (~5 ms) + ~1.450 lần vẽ (~19 ms).
- Đã làm (chủ game duyệt cả 4): ① đóng băng đồ đứng yên (`world/freeze.js`, có bộ canh tự mở băng vật bị dời) · ② gộp mảnh đứng yên cùng chất liệu
  theo ô 104 m (`world/mergeStatic.js`, 1.530 → 763 mảnh) · ③ người ở xa > 30 m gộp 10 khối thành 1 (`person.js` farBody, tay chân ở xa đứng yên) ·
  ④ không vẽ thứ đã chìm trong sương (`sky.js`: camera.far = fog.far + 15; vòm trời luôn vẽ ở tận cùng nên không bị cắt).
- Kết quả: lần vẽ khung chính 1.460 → 741, đang chơi ~54 FPS (menu 60). Còn lại: bảng hiệu có hình riêng (không gộp được), người gần, xe NPC.
  Muốn hơn nữa: gộp bảng hiệu vào 1 tấm hình lớn (atlas), xe NPC dùng InstancedMesh.

### ⏳ Màn loading (02/11 — XONG, commit 3cad8f0; phác họa duyệt: `sketches/loading/loading.html`)
- Chủ game chốt: tách file cho giống game thật (bỏ build 1 file) · luồng **logo nhà phát hành → loading lớn → menu → loading nhỏ** · vào game lần nào
  cũng chạy đủ (bấm để bỏ qua logo) · loading nhỏ: không thanh %, xe chạy tại chỗ, ảnh + mẹo đổi mỗi 5 giây, ảnh = **ảnh chụp game thật** (cách b).
- Sửa 02/11 (chủ game: "giật quá", "loading lớn không dùng game thật à"): loading lớn giờ là **ảnh phố thật** (dải 416 m chụp thẳng góc đường số 3,
  nền trời trong suốt, 8 khách giơ tay vẫy — `public/loading/pano.webp`) + **xe + người lái chụp từ game** (6 khung bánh quay — `rider.webp`, dùng cả
  loading nhỏ). Mọi chuyển động là hoạt ảnh CSS transform / opacity → chạy trên luồng vẽ riêng, game dựng thành phố (bận ~3 s) phố vẫn trôi, chỉ thanh
  tải đứng. Bong bóng khách gọi canh giờ bằng hoạt ảnh (tính 1 lần theo cỡ màn hình). Game không vẽ phía sau khi màn loading còn che
  (`window.__bootCover`: vẽ 1 khung chuẩn bị đồ họa rồi thôi). Chụp lại khi bản đồ đổi: `?debug` → F12 `panorama()` / `captureRider()` (src/devtools/panorama.js).
- Code: `src/boot/loader.js` + `loader.css` + `moto.svg` (vite.config.js `bootLoaderPlugin` chép vào chỗ `<!--boot-->` của index.html; bản build
  thay thẻ `<script>` code game bằng `window.__BOOT_ENTRY` → loader tự fetch, đếm byte = % thật, rồi `import()` — lần 2 trình duyệt chỉ hỏi lại 300 byte)
  · `main.js` gọi `window.__boot.start(dựngGame)` · `src/ui/miniLoader.js` + `game.enterWorld(kind, go)` (Offline chờ đủ `miniMinSec` rồi mới vào ván;
  Online vào ngay, lỗi kết nối thì tắt loading và trả lỗi cho màn hình chính) · `src/data/loading.json` (logo, mẹo + ảnh, số giây) · thẻ ⏳ Loading
  trong ?editor · validate.js `validateLoading` · ảnh trong `public/loading/` (5 ảnh mẹo chụp bằng Chrome ẩn: mưa, kẹt xe, ngập, đậu xe đêm, xem đơn).
- 03/11 (commit 2d036ac): gắn logo **Flynt Khuong Games** (`public/loading/logo-flynt-khuong.webp`, ảnh gốc chủ game làm bằng ChatGPT, đã bỏ chấm lấm tấm + cắt sát).
  Logo 2 (commit 08780d7) = logo game Shipper Simulation (`logo-shipper-simulation.webp`, linh vật thằn lằn đội nón shipper — mẫu số 4 chủ game chọn,
  ChatGPT vẽ theo lời nhắn "linh vật tự nghĩ, không giống nhân vật có sẵn"; không dùng hình Pokémon vì vướng bản quyền).
- Ghi chú: code game ~23 MB (nén ~14,5 MB) vì âm thanh gói trong code (tránh IDM bắt link .mp3). Muốn vào nhanh hơn: tách âm thanh ra tải sau (việc riêng, chưa bàn).
  Chạy `?editor` / `?relationship` không có màn loading. Khung trình duyệt trong app Claude bị ẩn thì không có khung hình → thanh tải đứng (không phải lỗi game).

### 🙂 Mặt anime pixel cho người (21–26/10 — XONG, đã đẩy lên GitHub 8c5db8f)
- Chủ game chốt 26/10: **KHÔNG làm bộ lọc PS1, KHÔNG texture bẩn** (quần áo / tường / nhà / xe giữ nguyên) — **chỉ đổi mặt người**.
  Cách A: bộ kiểu mặt có sẵn · **giữ nguyên mũi** của mô hình · **người chơi không chọn mặt** (nam chinhNam / nữ chinhNu).
- Code: `src/data/faces.js` (FACES 12 kiểu, EYE_COLORS, defaultFace, playerFace — dữ liệu thuần) · `src/world/faces.js` (vẽ mặt 64×64 nét pixel,
  miếng mặt = chép nửa trước headGeo, phóng 2–3 %, người già uốn theo AGE_BEND, trán + 2 bên trong suốt cho thấy mái tóc; polygonOffset chống lấm tấm
  ở xa; khẩu trang vẽ lên mặt) · `world/person.js` buildPerson gắn miếng mặt vào parts.body, người ở xa (bản đơn giản) bỏ miếng mặt.
- Dữ liệu: `faceStyle` + `eyeColor` (mã) ở relations.json → look và places.json → npc; sửa ở /?relationship (thẻ Ngoại hình) và ?editor
  (Địa điểm & NPC → NPC). validate.js báo kiểu / màu lạ. Đã gán: anh Đạt ngau · chị Nhi tuoiTan · anh Hoàng khoTinh · chú Tư ongBongDua · Tí Đô duTon ·
  chị Linh diuDang · Dì Hai baHien · Dượng Hai ongXoiLoi · em Minh treTrung. Người không đặt: tự lấy kiểu hợp giới tính + tuổi, cố định theo màu áo / quần / tóc / da
  (không gọi thêm số ngẫu nhiên → ngoại hình người cũ không đổi). Mặt "dữ tợn" không phát cho người đi đường.
- Nét mặt KHÔNG cute (chủ game dặn). Phác họa giữ ở `sketches/ps1-nhan-vat/` (có cả bản PS1 cũ để tham khảo).
- Còn để ý: mỗi người thêm 1 khối vẽ (~400 người quanh người chơi) — máy yếu thấy chậm thì cho người ở gần hơn mới có mặt.
  Tí Sún chưa có ngoại hình riêng (dùng dáng "dân chơi" chung → mặt tự lấy).

### 🏗️ Chuẩn bị dự án nặng hơn + làm gọn tool cốt truyện (16/10 — chủ game duyệt thứ tự: Đợt 1 → tool cốt truyện → Đợt 2 → Đợt 3)
- **Đợt 1 (xong)**: nén âm thanh (cài ffmpeg; 8,9 MB → 3,9 MB, bản đăng 14,8 MB → 7,9 MB) + lệnh `npm run nen-am-thanh` cho file mới.
  Giữ editor trong bản đăng (README ghi chủ game có dùng "editor online"; bỏ thì nhẹ thêm ~0,9 MB — chủ game chốt 16/10: GIỮ editor).
- **Tool cốt truyện (xong, theo phác thảo `sketches/story-tool.png`)**: 1 bước chia 3 thẻ con (🎬 Diễn biến · 👀 Người chơi thấy gì · ⚙️ Luật trong bước,
  số = đã đặt bao nhiêu thứ) · khung chưa dùng thu gọn · ô hiếm dùng của "Người lạ xuất hiện" gấp vào "▸ Thêm" · "Thêm việc" / "Xong bước khi" chia nhóm
  (ACTION_GROUPS / UNTIL_GROUPS trong tabStory.js) · ẩn mục chưa ai dùng (say, give, fuel, read, talk kiểu cũ, hướng dẫn reply — bước đang dùng vẫn
  hiện ở nhóm "Kiểu cũ") · 3 việc remove / leave / goto = 1 mục "🚶 Rời cảnh" + ô Cách rời (bộ chạy giữ nguyên 3 mã) · "Chặn đơn thường" chỉ hiện ở bước
  trước tên chương · danh sách bước có biểu tượng (🎬🧍💬🎯❗⏰🏍️🎥🏁). story.json không đổi; đã mở thử đủ 100 bước 3 chương.
- Đợt 2 (HOÃN — chủ game "1. ok"): chia story.json + chữ cốt truyện theo chương; file còn nhỏ, chia ra dễ hỏng → để khi nào nặng hẳn.
- **Đợt 3 (xong 16/10)**: game.js 3570 → ~1070 dòng (khởi tạo, vòng đời ngày, vòng lặp); phần còn lại dời nguyên văn sang `src/game/`
  (events · roadRules · navigation · story · visuals · phoneData — lớp "phần" gắn vào Game.prototype bằng `mixParts`, trùng tên hàm thì báo lỗi ngay;
  hằng số chung ở `game/shared.js`). interactions.js 1771 dòng → `src/interactions/` (common · nearby · phone · delivery · places · road),
  interactions.js chỉ xuất lại 15 hàm cũ. Đã so từng dòng: chỉ dời chỗ, không đổi code. `scripts/kiem-ten.js` (dò tên quên import) chạy kèm `npm test`.
  tests/run.js chưa tách (chỉ chạy bằng node, không vào bản đăng). **Máy kia: kéo bản mới về trước khi sửa game.js / interactions.js.**

### 🎬 Trong chương thì không có đơn (16/10 — đã làm, chủ game chốt: "sau bước hiện tên chương là không nhận được đơn nào, xong chương mới có đơn lại")
- `sim/story.js inChapter()`: đã hiện tên chương (bước có việc "title") mà chưa hết chương → app không phát đơn thường (om.hold), trong app nhận
  đơn có dòng "🎬 Đang trong Chương N…"; bật công tắc → không cho + thông báo (trừ bước cốt truyện bắt bật công tắc — hướng dẫn chương 1).
- Đơn do cốt truyện mời (bún mọc Cô Yến, cuốc chở thử chương 1) vẫn có như cũ. Cuốc chở thử chương 1 KHÔNG có thanh đếm ngược (chủ game chốt 16/10).
- Tới bước hiện tên chương mà: đang chạy đơn → chờ giao xong / hủy mới hiện tên chương (nhắc mỗi 30 giây) · có đơn mời chưa nhận → bỏ đơn mời,
  không tính bỏ đơn (OrderManager.dismissOffer). Xong chương → thông báo "giờ nhận đơn lại được rồi" (trễ hạn quay lùi trong chương thì không báo).
- Chưa làm (chờ chủ game nếu cần): các bước TRƯỚC tên chương (vd chương 3: chờ chị Linh lúc 8h) vẫn cho nhận / chạy đơn như thường.

### 🕸️ Công cụ sơ đồ quan hệ nhân vật `/?relationship` (16/10 — đã làm, chờ chủ game vẽ / sửa)
- Phác thảo đã duyệt: `sketches/relationship.png` + `relationship-check.png`. Dữ liệu `src/data/relations.json`, hàm game `src/data/relations.js`,
  công cụ `src/devtools/relationship/`, bộ luật kiểm tra `validateRelations` (validate.js, có bộ thử).
- Thẻ nhân vật (hồ sơ: tuổi, vai, tính cách, ghi chú; gắn với người trong cốt truyện / NPC địa điểm; ngoại hình riêng nhiều bộ đồ chọn từ goods.json,
  xem 3D) · dây quan hệ (loại, nhãn 2 chiều, **xưng hô 2 chiều**, tình cảm −3…+3, từ / tới chương, 🔒 bí mật, ghi chú) · loại dây sửa được ·
  lọc "Tới chương" · tìm · ＋ Lấy từ game · hoàn tác · ✅ Kiểm tra (lỗi / cảnh báo / gợi ý, Nhảy tới, Bỏ qua) · "📝 Ghi chú của Claude" (mảng notes).
- Game dùng: xưng hô {toi} {ban} {khach} {minh} trong thoại cốt truyện, tin nhắn, lời NPC địa điểm có dây với người chơi (thay cho đoán theo tên);
  người lạ cốt truyện dáng "Theo sơ đồ quan hệ" (look: "char", chọn bộ đồ). Trang phục mới có ô **"Chỉ cho NPC"** (không bán, người chơi không có).
- Đã vẽ sẵn 11 nhân vật chương 1–2 + 14 dây theo thoại hiện có. ✅ Kiểm tra đang báo (để chủ game quyết):
  thiếu xưng hô Mẹ ↔ Cô Hai, Cô Hai ↔ Chú Hai; Chú Hai chương 1 gọi người chơi "cháu" nhưng chương 2 gọi "con"; bảo vệ trường xưng "mày" (khi hỏi hỗn);
  câu "Dạ để con đi tìm chị" (chữ "chị" = chị Linh — báo nhầm, bấm Bỏ qua).
- 16/10 (sau): chủ game đổi Cô Hai → **Dì Hai** (chị gái của mẹ), Chú Hai → **Dượng Hai** (chồng Dì Hai) → Claude đã sửa 55 câu chữ + tên
  2 địa điểm (giữ "chú Hai" ở câu chị Linh nói). Mã nội bộ vẫn là coHai / chuHai (không hiện ra ngoài).
- **Đồng bộ editor ↔ sơ đồ (phương án A, đã làm)**: nhân vật gắn với game thì tên / biểu tượng / giới tính là 1 nguồn — sửa trong /?relationship
  ghi thẳng vào places.json (NPC) + story.json / vi.json (danh bạ), chỉ gộp đúng ô đã sửa; ?editor lưu → tool tự tải lại; tool lưu → ?editor tự
  cập nhật file đó (nếu không đang sửa dở). Tên NPC ≠ tên danh bạ → tool lấy theo NPC + nhắc Lưu. Mở thẳng: /?relationship#place=home | #story=linh | #char=man.
- **Đã làm theo phác thảo** `sketches/sync-ui.png`: hộp ✏️ Đổi tên khắp nơi (tool: nút cạnh ô Tên — tìm câu chữ + tên / biển hiệu địa điểm,
  hoa / thường / VIẾT HOA, tick từng chỗ, giữ sẵn câu người nói cố ý gọi tên cũ, đổi cả chữ tự xưng trong lời người đó) · ô 🕸️ Quan hệ trong ?editor
  (trang NPC địa điểm + danh bạ / người nói cốt truyện; chưa có → "Thêm vào sơ đồ" = /?relationship#add=place:<mã>) · luật "tên cũ còn sót"
  (nhân vật có oldNames — tự nhớ khi đổi tên). Lưu mà relations.json vừa bị lưu chỗ khác → hỏi trước khi ghi đè (từng bị 1 tab cũ ghi đè 16/10).
- Khi chủ game vẽ xong / nhắn "soát quan hệ": Claude đọc relations.json, sửa thoại cho khớp, ghi ý kiến vào notes (hiện ở ✅ Kiểm tra).

### 📖 Chương 3 "Xui xẻo" (16/10 — XONG tới đoạn qua cầu; cutscene sau cầu chủ game tính sau)
- Luồng (story.json c3, 26 bước, lời thoại nháp story.c3.* — chủ game tự sửa):
  Dượng Hai nhắn cảm ơn (3 câu trả lời) → ngủ qua ngày → sáng chị Linh nhắc "8h nhớ qua" (3 câu) → chờ 8h–9h →
  8h chị Linh đứng trước Tiệm Trà A Di Đà (!) → E nói chuyện → "đi thôi" → hiện "Chương 3: Xui xẻo" → chị lên xe →
  chở tới ĐH Mỹ thuật **trước 9h** (quá 9h: báo thất bại + chị nhắn tin → quay lại chờ 8h **sáng hôm sau**, đồng hồ chung không quay ngược) →
  chị Nhi chạy lại (?) → hỏi đáp → 😅 → anh Hoàng chạy lại (!) → "Giờ này còn đứng đây…" → Linh, Nhi (!) → lần lượt chạy vào trường, "Bye em" → 😆 →
  🎬 cảnh phim: chợ Hòa Bình, cô Tư bán cá la "Cướp!" → tên cướp (dáng trẻ trâu) bốc đầu xe, camera bám theo →
  mục tiêu "Đuổi theo tên cướp!" (không bị phạt) → dí: Chợ → ĐH Mỹ thuật → Nhà thờ → ngã tư [7,5] quẹo trái → [7,2] quẹo phải → qua cầu Sông Ngân → [10,2] →
  🎬 cảnh phim MẪU ở chân cầu (chủ game sửa / thêm cảnh) → bước "wip" (Chưa viết tiếp — dừng ở đây, chơi bình thường).
- Máy mới (sửa được ở ?editor → Cốt truyện):
  - Việc: 🎬 Cảnh phim (cine — cảnh quay: nhìn địa điểm / người lạ / người chơi, giây, cách xa, cao, góc, bám theo) · 🏍️ Chạy trốn (chase — lộ trình địa điểm / ngã tư [cột, hàng],
    cách người chơi, tốc độ, chờ, bốc đầu) · Dấu ? / ! (react) · Đi / chạy vào địa điểm (goto) · Phát tiếng (sound) · "Người lạ đi tới" có ô Chạy.
  - Điều kiện: Cảnh phim chiếu xong (cine) · Người lạ chạy hết lộ trình (chased) · Chưa viết tiếp (never).
  - Bước: ⏰ Hạn giờ (deadline: giờ, quay lại bước, thông báo, tin nhắn) · NPC vắng mặt (hideNpc — bước + cả chương) · Không bị phạt (noFines).
  - Người lạ là nhân vật của NPC địa điểm (vd chị Linh ↔ tiệm trà) đang có mặt → NPC đó tự vắng (không bị 2 chị Linh).
  - ?cheat: "⏩ Bỏ qua cảnh phim"; "Xong mục tiêu" ở bước dí xe → tên cướp tới cuối lộ trình.
- Sơ đồ quan hệ: chị Nhi (chiNhi → story "nhi"), anh Hoàng (nhanVatMoi → story "hoang") — đã gắn cốt truyện, thêm ngoại hình riêng (Nhi: tóc xoăn nâu, sơ mi trắng + chân váy be;
  Hoàng: gầy, áo bà ba kem + quần tây) + dây với người chơi (Nhi: chị – bé · Hoàng: anh – em). Chủ game sửa lại tùy ý.
- Âm thanh: mới `city.thiefShout` (la "Cướp!"), dùng lại `city.rev` (nẹt pô bốc đầu).
- Lỗi cũ sửa luôn: người lạ "đi tới / chạy lại" khi người chơi đang ngồi xe bị chạy nhầm hướng (lấy nhầm tọa độ hình người chơi gắn trên xe) → game.js storyPlayerAt().
- Chơi nhiều người: cốt truyện riêng từng người — tên cướp, chị Linh, Nhi, Hoàng chỉ máy người đó thấy; cảnh phim không dừng giờ (1 giây = 1 phút game);
  hạn 9h theo giờ chung, thất bại thì chờ hôm sau. Sau này "không bị phạt lúc dí xe" cần máy chủ biết người chơi đang ở bước noFines.
- Đợt sửa 2 (16/10): Nhi, Hoàng chạy tới rồi **đứng lại** (việc "Người lạ đi tới" có ô "Tới nơi thì đứng lại": chọn 1 chỗ trống quanh người chơi ~1,9 m, không chồng người khác,
  quay về phía người đang nói — game.js storyCircleSpot) · dấu cảm xúc (react) đổi thành ? vàng / ! đỏ **không khung** (textures.js makeReactTexture); dấu nhiệm vụ vẫn khung tròn vàng ·
  tên cướp: bỏ cột sáng (bước có noBeacon) + dấu "dot" = chấm đỏ nhấp nháy · hết cảnh cướp (cine.endRide = thief) → người chơi tự ngồi lên xe (xe xa thì dắt lại),
  xe + camera quay theo hướng lộ trình dí (game.js storyRideAfterCine, interactions.js mountBike).
- Nhạc dí cướp (16/10): mã mới `music.chase`; bước có ô "Nhạc riêng" (story.json → music) thay nhạc ngày / đêm — đặt cho robbery → chaseMount → chase → bridgeCut,
  phát liền mạch, qua cầu (wip) về nhạc thường. CHỜ chủ game tìm bài (gợi ý: Pixabay Music "chase music loop", 140–160 bpm, 1–2 phút, 96–128 kbps) rồi gắn ở thẻ 🔊 Âm thanh.
- Dí cướp sửa (16/10): tên cướp KHÔNG dừng chờ nữa — chạy đều pct% (85) tốc độ tối đa xe người chơi, tới gần thì rồ ga bỏ ra; cách 70% mốc → "Sắp mất dấu";
  cách quá lose (700 m màn hình = 70 đơn vị) → thua: màn tối, về chỗ bắt đầu dí (gs.story.chaseStart, lưu lúc hết cảnh cướp) — không chiếu lại cảnh phim.
  Thử: xe đạp hết ga bám được tới cầu (xa nhất ~22 đơn vị, kể cả khựng 2 giây); đứng yên ~11 giây thì thua. Nẹt pô (city.rev) giờ phát lúc tên cướp lướt ngang người chơi (revAt 'pass').
  Chủ game đã chỉnh gap = 10 trong editor.
- Còn để ý: mở lại game giữa cảnh phim → bỏ qua cảnh đó; giữa lúc dí → tên cướp hiện trước người chơi ~30 m trên lộ trình.

### 🏍️ Chương 3 — cảnh dí cướp phần 2 (17/10 — XONG, CHỜ chủ game xem trong game; phác họa duyệt: sketches/canh-di-cuop/storyboard.jpg)
- Chủ game chốt: làm kiểu khối dùng lại được (A) · công trình đặt hẳn ở khối 5,7 (a) · tháo nón khi người chơi tới (2 tay gỡ nón) · nâng nhạc trước · quay chậm 3 giây.
- Luồng: dí qua cầu sắt 1 → xuống đường ven sông qua sân bóng → quẹo phải lên cầu 2 → **qua nửa cầu** (until "reach" [182, 0]) → 🎬 cảnh phim lớn ~37 giây (bước bigChase):
  ① mắt người chơi nhìn tới (pô gầm sau lưng `city.motoPass`) ② ngoái lại ③ xe vượt mặt, lia theo ④ trên cao ⑤ góc nhà thờ: drift + khói ⑥ bám theo qua cầu kênh
  ⑦ ngã tư bến cảng: xe tải container lao ra (còi `city.truckHorn`), tên cướp lạng trái lọt qua ⑧ lên tấm ván bay qua xe tải (quay chậm 0,6 ≈ 3 giây)
  ⑨ bám theo tới công viên ⑩ chó lao ra, té xe (`city.bikeFall`) ⑪ bỏ xe chạy bộ, anh mô tô vượt lên thắng gấp xoay ngang chặn ⑫ người chơi chạy tới từ xa →
  bước arrive2 (anh mô tô xuống xe, người chơi lại gần) → phần cuối chương (mục "🤼 Chương 3 — cuối chương" bên dưới).
- Máy mới (đều chỉnh được ở ?editor → Cốt truyện):
  - Cảnh quay: kiểu máy (quanh vật / góc nhìn thứ nhất / cố định ở tọa độ), quay đầu yaw→yawTo, nhìn theo (lookAt), tới mốc thì sang cảnh sau (until "người:mốc"),
    quay chậm (slow — chỉ diễn viên, đạo cụ, xe người chơi; đồng hồ chung vẫn chạy), góc rộng (fov), tiếng lúc vào cảnh. Cảnh phim: xe người chơi tự chạy theo (ride),
    dọn xe NPC quanh người chơi (clear — chỉ máy mình, hết cảnh hiện lại).
  - Chạy trốn: điểm tọa độ [x, z] (chạy thẳng), mốc, hành động (drift / té xe → chạy bộ), lệch ngang, cao (ván), bay, tốc độ từ điểm; kiểu xe (supersport), màu,
    đuổi theo người khác (follow — người đó té thì vượt lên chặn), xuất hiện sau lưng, né xe / người / chó (dodge), dáng "theo sơ đồ quan hệ" + bộ đồ.
  - Việc mới: 🚛 Đạo cụ (prop: xe tải / tấm ván / chó, chạy khi tới mốc) · Xuống xe (dismount) · Tháo nón (helmetOff). Điều kiện mới: Tới chỗ [x, z] (reach).
- Mô hình mới: xe `supersport` (đen sọc xanh lá — dùng chung chương 2 + 3), áo `racing` (chữ RACE, sọc trắng), nón `race` (kính khói, sọc, cánh gió), tóc `crop`
  (chỉ NPC — không có ở màn tạo nhân vật), xe tải container + tấm ván (world/storyProps.js). Đồ đua NPC: aoDaDua_den, muFullfaceDua, gangDa_den, quanDua_den, botDua_den.
  Sơ đồ quan hệ: bộ đồ có thể có "Kiểu tóc riêng" (anh mô tô bộ "Đi đua (dí cướp)" → slick); bộ "Thường ngày" lúc nói chuyện với chị Linh giữ nguyên.
- Công trình đang xây: địa điểm mới `congTrinhCang` (khối 5,7 lô E1). Nhạc dí cướp: nén lại từ bản gốc + nâng to ~12 dB, âm lượng 160% (cũ 200%).
- Bốc đầu tên cướp giờ đúng lúc nẹt pô (lướt ngang người chơi).
- Âm thanh mới (đang dùng tạm file có sẵn, CHỜ người làm sound): drive.skid, city.motoPass, city.truckHorn, city.bikeFall (docs/am-thanh.md).
- Sửa 17/10: tiếng máy xe (loop.engine) không kêu dù đã gắn file — lỗi audio.js (file tải sẵn rồi thì vòng lặp không bao giờ phát), đã sửa ·
  tiếng mô tô vụt qua phát khi anh mô tô tới cách người chơi ~20 (chase.nearSound / nearDist) · tách tiếng cuối: city.thiefCrash (té xe vì đâm chó, gắn ở điểm
  lộ trình "Té xe") + city.thiefDog (con chó lao ra, đạo cụ dog1) · tóc slick làm lại bằng các sợi chải ngược (hết giống búi len).
- Sửa 17/10 (2): tiếng ở điểm lộ trình phát SỚM cho khoảnh khắc mạnh nhất trong file (tự dò, hoặc ô "rầm lúc") trùng lúc tới điểm, tên cướp tự chỉnh tốc độ
  để tới đúng lúc (kể cả có quay chậm chen giữa) — file am_thanh_te_xe "rầm" ở giây 5,3 · tiếng chó (yodguard) phát đúng lúc bị đâm (gắn ở điểm té xe, bỏ ở đạo cụ chó) ·
  tiếng máy xe anh mô tô: mã lặp loop.motoChase (chase.loop), to nhỏ theo khoảng cách camera · tóc: 5 mẫu xem thử slickA–E (sketches/canh-di-cuop/mau-toc.jpg),
  → chủ game chốt (17/10): tóc "crop" (ngắn tỉa, mái rủ trán, đen — theo ảnh mẫu, làm gọn) cho bộ "Đi đua"; kính gọng mày đen (kinhGongMay_den,
  kiểu browline) đeo ở MỌI bộ đồ của anh mô tô. Đã bỏ tóc slick + các mẫu thử. Kính có gọng mới (5 kiểu: roundBig, roundThick, squareBig, aviator, browline)
  chọn được cho món "Phụ kiện đầu" ở ?editor.
- Sửa 17/10 (3): lúc chiếu cảnh dí lớn TẮT HẾT xe thường (cine.clearAll: xe NPC, xe buýt, xe nền — chỉ máy mình, hết cảnh chạy lại) · thay bằng 6 xe diễn viên
  (đạo cụ car / moto: xeW1–W3 đường trước nhà thờ, xeS1–S3 đường xuống bến cảng) chạy đúng làn, hiện khi tên cướp tới mốc west / south, có xe tấp lề dừng (keep) ·
  2 xe dí + xe người chơi tự chạy đều né xe diễn viên (sửa lỗi hàm né: đo lệch sai + bỏ né khi đang chạy ngang hàng). Đo: gần nhất 1,6 (tâm-tâm), không xuyên qua nhau.

### 🚢 Chương 6 — con tàu (24/10 — ĐANG BÀN, chưa viết code game)
- Mẫu tàu container "HẢI LONG" (dài 120, rộng 22) **chủ game duyệt**: `sketches/ship/` (mở `/sketches/ship/index.html`).
  Có lối đi ~2 m sát lan can 2 bên + 2 khoang trống làm lối ngang (để lén đi trên tàu).
- Luồng chủ game chốt: nhắn anh tờ rơi giả xin "việc nhẹ lương cao" → phải cải trang → hẹn ra bến tàu (Kho 7) → lên tàu bị bắt
  → thấy anh Đạt cũng bị bắt → tìm cách mở trói anh Đạt → đánh nhau thoát xuống tàu → lên xe anh Đạt → màn đua (bản đồ riêng).
- Đánh nhau: **cách B (đánh tự do)** nhưng người chơi cầm **cây gỗ**, người chơi tự điều khiển; anh Đạt là đồng đội máy, đánh mở đường.
  Người chơi là shipper không có võ → vung chậm, sát thương ít, lực tay yếu. Thanh máu / HUD đánh nhau: phác thảo trước.
- Màn đua: **người chơi lái** (anh Đạt ngồi sau), kiểu Wolverine bỏ phần đánh: lách xe, bấm phím nhanh né, bị ép rẽ, nhảy cầu gãy; bản đồ riêng. HUD: phác thảo trước.
- Đề xuất chia đợt: (1) mở khúc sông cuối bản đồ + Kho 7 + tàu đậu (phác thảo `sketches/chuong6/dot1.png`)
  → (2) cơ chế "bản đồ riêng" + bản đồ con tàu + mở trói → (3) đánh nhau → (4) bản đồ đua → (5) ráp cốt truyện.
- **Đợt 1 XONG (24/10, CHƯA commit)** — chủ game duyệt: sương lùi xa chỉ khi gần cửa sông (a), tàu chỉ có khi cốt truyện cho cập bến (a):
  - map.json sông Ngân `"mouth": "end"` (thẻ 🗺️ Bản đồ → Sông & cầu → "Chảy ra ngoài bản đồ"): `src/world/riverMouth.js` vẽ nước loe dần ~470 m,
    bãi bùn, dừa nước, phao luồng, 3 cẩu cảng + bãi container bờ đông, đồi xa; bỏ nhà vùng ven chắn cửa sông; mặt đất nền 1800 m.
  - Sương mù: đứng cách cửa sông < ~110 m thì sương lùi tới 560 m (mưa 260 m), xa dần về như cũ (sky.openAt).
  - Địa điểm mới **Kho 7** (`kho7`, khối 7,9 cả khối, kiểu Kho hàng cảng, không có đơn) — cho phép kiểu "Kho hàng cảng" chọn cỡ "Cả khối" (WHOLE_BLOCK_LOOKS).
  - Việc cốt truyện mới **🚢 ship** (cập bến [x, z] + hướng / rời bến / biến mất), lưu `gs.story.ship`; mặc định đậu [163, 265] mũi về nam,
    cầu thang mạn bên trái xuống bờ Kho 7. Cheat: 📖 → "🚢 Tàu HẢI LONG". Mẫu tàu thật: `src/world/cargoShip.js`.
- **Đợt 2 XONG (24/10, CHƯA commit)** — chủ game duyệt "theo đề xuất" (1 cảnh 3D, bản đồ riêng đặt thật xa; điện thoại bị tịch thu):
  - Bản đồ riêng "Trên tàu HẢI LONG" (`src/sim/zones.js` mã + chỗ đứng có tên; `src/world/shipMap.js` dựng; `src/game/zone.js` vào / ra, lưu
    `gs.story.zone`): tàu bản đi lại được (`cargoShip.js` walk: boong + lối đi 1,7 m sát lan can, 2 khoang trống đi ngang, sàn mũi có cầu thang,
    tầng trệt lầu chỉ huy có cửa + bàn + tủ + cầu thang chắn, container nhốt người 2 cánh cửa mở được, cầu thang mạn có cổng chặn),
    bến Kho 7 dưới chân thang (kho, container, cẩu khung, đèn, hàng rào), bờ bên kia có phố lên đèn. Biên đi lại: grid.zones (physics.js).
    Ở bản đồ riêng: tắt giao thông / chướng ngại thành phố, ẩn bản đồ nhỏ, tên khu = "Tàu HẢI LONG · bến Kho 7"; đồng hồ, đơn, cốt truyện vẫn chạy.
  - Việc cốt truyện mới: 🗺️ zone (vào / chỉ mở–đóng cổng, cửa / về phố) · 📵 phone (tịch thu / trả) · 🪢 tie · ✂️ untie (bấm E liên tục,
    ngừng thì tụt) + điều kiện "untied"; người lạ có ô "🪢 Bị trói". Cheat 📖: Lên tàu (trói) / Cởi trói / Mở cửa / Về phố.
  - Sửa chung (có ảnh hưởng cả cầu / dốc thành phố): elevated.js — bước lên dốc phải vào hẳn trong mép (hết kẹt khi bước lên mép dốc);
    trượt dọc mép dốc thì độ cao theo chỗ mới (hết lệch dần rồi kẹt). Camera: chỗ hẹp cho lại gần tới 0,7 m (limit.min).
- Đợt 3 đánh nhau — chủ game duyệt cách chơi (24/10): chuột trái vung gỗ (chậm, 3–4 cú hạ 1 tên, mệt thì chậm hơn, gỗ gãy → nhặt ván khác),
  **chuột phải giữ = đỡ**, Space né, E đập lén sau lưng (không bị thấy → gục luôn); anh Đạt máy điều khiển đi trước mở đường (1–2 đòn),
  đánh sau lưng tên đang đánh anh Đạt = gấp đôi; 3 chỗ: gác cửa container · rải rác trên boong · trận chính ở cầu thang mạn (3–4 tên);
  hết máu → chơi lại từ đầu chỗ đánh đó. 24/10 tối: chủ game đổi sang **góc nhìn thứ 1**, lúc đánh không cần thể lực / tinh thần;
  cần máu mình, máu anh Đạt, thời gian chờ vung, máu địch → phác thảo mới `sketches/chuong6/combat-fps.png` — CHỜ duyệt.
- **Đợt 3 XONG phần lõi (24/10 khuya, CHƯA commit)** — góc nhìn thứ 1 từ lúc cắt dây tới khi xuống tàu (chủ game chọn a);
  đồ chủ game chốt: thanh gỗ, gậy bóng chày, cục gạch (ném), chảo gang, phao cứu sinh (ném); Tí Sún boss phụ, **Tí Đô** boss chính (mới).
  - `src/sim/fight.js` (luật: máu, đỡ 3 nấc / chảo 4, né, đánh sau lưng ×2, đập lén, AI địch + anh Đạt, Tí Sún tự đỡ + đánh 2 cú,
    Tí Đô lao húc → đâm container choáng, còn nửa máu nổi điên gọi đàn em + ném gạch, đường đi vòng nav) · `src/game/fight.js` (camera mắt,
    2 tay cầm đồ, chuột trái vung / ném, chuột phải giữ đỡ, Space né, E nhặt / đập lén, đồ bay, thua → Chơi lại từ đầu trận)
    · `src/ui/fightHud.js` (theo phác thảo combat-fps.png) · `src/world/fightModels.js` · `src/interactions/fight.js` · input.js nút chuột.
  - Dữ liệu story.json: `weapons`, `foes`, `fights` (3 trận thử: test, testSun, testDo) — ?editor 📖 → ⚔️ Đánh nhau; việc "👁️ fpv", "⚔️ fight",
    điều kiện "fightWon"; 15 mã âm thanh fight.* (docs/am-thanh.md); cheat 📖 → ⚔️ Thử trận. relations.json: thêm Tí Đô + 4 dây (ghi chú cho chủ game).
  - Chưa làm: xếp 6 trận thật lên tàu (cần đoạn mở đầu chương 6 + thoại) → làm cùng đợt 5 (ráp cốt truyện).
  - 24/10: thêm `?cheat&fight=test|testSun|testDo` mở game vào thẳng trận (ván thử, không ghi bản lưu — g.noSave);
    khung trình duyệt nhúng không khóa được con trỏ → di chuột là nhìn, con trỏ chạm mép thì quay tiếp, bấm chuột vẫn đánh.
- **Đợt 4 màn đua XONG (25/10, CHƯA commit)** — chủ game: đường dài ~10 phút, camera cố định sát sau lưng (không xoay / phóng),
  Tí Đô lái bán tải, cuối là đường cụt (xuống xe → trò khác, chưa nghĩ), bỏ thanh tiến độ trên cùng.
  - `src/sim/race.js` (đường tự dựng từ đoạn, bọn rượt bám dai, sự cố) · `src/world/raceTrack.js` (hình) · `src/game/race.js` · `src/ui/raceHud.js`.
  - story.json → `races.escape`: 11 đoạn, 14,65 km (bến → cổng → khu CN → quốc lộ → đường làm → đường đất → xóm → bờ kênh → cầu gãy → đê → đường cụt),
    14 sự cố (container rơi, barie, bán tải vào / húc, xe khách xoay ngang, ổ gà, vịt, vũng nước, sạp hàng, cầu gãy); bot chạy hết 8,6 phút.
  - Thua: té 3 lần trong 1 đoạn / bị bám sát 4 giây / rớt cầu (< 80 km/h) / barie đóng → chơi lại từ đầu đoạn. Việc "🏍️ race", điều kiện "raceWon".
  - ?editor 📖 → 🏍️ Màn đua; `?cheat&race=escape`; cheat 📖 → 🏍️ Thử đua (Tới đoạn sau, Hết té). 10 mã âm thanh race.*.
  - 25/10 sửa theo chơi thử: quốc lộ không có xe máy · có xe ngược chiều mọi đường (làn trái) · camera cao hơn (2,55 m, lùi 4,8 m)
    · bỏ hết lời anh Đạt hét (21 câu) · quẹt hông xe cùng chiều chỉ bị xô ra (tông đuôi / đâm đầu mới té)
    · ở bản đồ riêng (tàu, đua) thể lực / tinh thần không giảm (trước đó chạy lâu bị ngất giữa màn).
  - 25/10 đợt 2: BỎ HẾT nút bấm nhanh → chướng ngại thật tự né: 2 container rơi chắn làn (so le), xe khách xoay ngang chừa khe trái,
    sạp hàng đẩy ra chắn nửa phải, bán tải nháy đèn 1,4 giây rồi lao theo làn mình (đổi làn né). Sửa người chơi đạp chân như xe đạp
    (xe mình là xe đạp → màn đua tính là mô tô: không đạp, có tiếng máy, không trừ xăng).
  - 25/10 đợt 3: bỏ xe khách xoay ngang · thêm 7 loại chướng ngại (thùng phuy, rào công trình có đèn nháy, xe hư + tam giác + đèn khẩn cấp,
    cây dừa ngã, trâu băng ngang, xe nâng chạy ngang, xe ba gác đậu lấn) — tổng 35 sự cố · giang hồ thỉnh thoảng vượt lên ném 3 cục gạch
    (chỉ khi đường vắng 130 m, cách nhau ≥ 22 giây; gạch rơi nằm trên đường, cán qua thì xóc) · bọn rượt + bán tải né xe cộ (không xuyên xe),
    kẹt thì chạy theo sau · tông xe giang hồ chạy cạnh → nó té · đua ban đêm: trời sáng trăng hơn + đèn pha rọi 70 m.
    Bot chạy hết 9,6 phút, 5 lần té, không thua; 3 trận đánh bot thắng cả 3; ra khỏi đua trả xe đạp đúng chỗ.
  - 25/10 đợt 4: gạch to gấp đôi, bay vòng cung cao ~3 m trong 1,5 giây · xe tối đa 130 km/h (bọn rượt 144, bán tải 137),
    đường dài thêm 20% → 17,4 km (~10 phút) · 2 xe giang hồ cùng vượt lên 2 làn, mỗi xe 2 đứa (đứa sau quay ra ném, so le)
    · sửa: xe giang hồ đang chạy phía trước không tính là bám lưng (trước bị "tóm" vô lý) · té xong 2 giây miễn đụng (xe nhấp nháy),
    bọn đang ném thì thôi (trước bị gạch ném trúng liên tiếp lúc vừa té). Bot: hết đường 9,9 phút, không thua.
  - 25/10 đợt 5: kẻ rượt chỉ còn bán tải Tí Đô (rượt từ đầu; thanh khoảng cách + "bị tóm" chỉ tính xe này; bị bỏ xa > 60 m thì rồ thêm,
    chướng ngại thì húc văng, chỉ né xe cộ) · xe giang hồ ném gạch = sự cố "🧱 throwers" đặt trong đoạn (5 chỗ), tới nơi đợi đường vắng
    (≤ 700 m), ném xong phóng đi mất; đường hẹp chạy nối đuôi · bán tải húc "💥 ram" kiểu mới: lên ngang hông (thấy rõ), nháy đèn + còi 1,2 giây
    rồi tạt vào — phanh / lách xa là né; chỉ đường ≥ 9 m · mỗi đoạn rút còn 80% → 14,2 km (~8 phút) · bỏ cầu tạm + đường cụt,
    đoạn cuối "🌉 Cầu cất" (drawbridge): 2 nửa cầu nâng dần từ lúc còn 450 m (2,2°/giây), hết ga tới nơi ~27°, dốc > 42° = thua,
    bay ~55 m (trọng lực kiểu game 18), bán tải phanh dừng trước chân cầu; thua mới: "Cầu dựng đứng" / "Hụt mép cầu".
    Âm thanh mới race.gang, race.bridge. Bot: thắng, thua 1 lần ở quốc lộ, ~8,4 phút.
  - 25/10 đợt 6 — chương 6 đã có trong story.json (tên tạm "Chuyến tàu HẢI LONG"), tạm gồm: title → 🏍️ màn đua → kết chương.
    Kết: xe dừng sau cầu cất, anh Đạt bước xuống ("Qua… qua rồi") → chọn 1/3 câu (tốt/thường/xấu) → anh Đạt bị dính dao lúc bị nhốt,
    nhờ chở vô Bệnh Viện Quốc Tế, "đừng gọi Linh vội" → màn đen "Ít phút sau…" (+20 phút) → đứng trước cổng bệnh viện (chỗ hẹn spot:benhVien),
    xe anh Đạt (đạo cụ datBike) đậu cạnh → Hết chương 6. Xe của người chơi vẫn ở chỗ cũ trong thành phố (màn đua trả về).
    Sửa kèm: chỗ hẹn "spot:…" khi ra khỏi bản đồ riêng trước tra sai (luôn rỗng — lỗi của Claude) · màn đua không hiện túi giao hàng trên xe anh Đạt.
    ⚠️ Ai chơi xong chương 5 lúc này sẽ vào thẳng màn đua (chưa có đầu chương 6). Chèn đoạn mở đầu / lên tàu / bị bắt / mở trói / đánh nhau
    vào giữa bước "title" và "race" khi chủ game chốt.
  - Đã commit + push 470b4eb (25/10): toàn bộ chương 6 tới giờ (tàu, đánh nhau, màn đua, kết chương).
- **Đợt 5 — mở đầu chương 6 XONG (26/10, đã đẩy lên GitHub 8c5db8f)**. Chủ game chốt: người chơi TỰ suy ra (anh tờ rơi dắt em sinh viên vô hẻm ở chương 4 ↔ Kho 7)
  → nhắn số trên tờ rơi → hẹn 22h bến Kho 7 → đưa tin nhắn + tờ rơi cho công an (1b) → công an tới kiểm tra, Tí Đô đưa giấy tờ "chở gạo",
  không bằng chứng, công an về → giao đồ ăn cho thủy thủ (lấy tiền xong bị đuổi về) → lén vào sâu (2) → chìa khóa Kho 7 mở **tủ thuyền trưởng**
  dưới lầu chỉ huy lấy tài liệu (3b) → Tí Sún nhận ra → bị nhốt chung container với anh Đạt → cọ đứt dây, cởi trói anh Đạt → 3 trận
  (phá cửa container · boong tàu Tí Sún · bến Kho 7 Tí Đô) → lên xe anh Đạt → màn đua (đã có). Không có chị Linh (4).
  - 35 bước mới trong c6 (sleep → … → toBike, rồi race / safe / … như cũ). Danh bạ mới: toRoi (số trên tờ rơi), congAn (Anh công an, ở congan1).
    Vật phẩm taiLieu. Tàu cập bến ở bước waitNight, rời bến (gone) ở màn đen "later". NPC Kho 7 (chú bảo vệ) vắng từ lúc núp tới lúc bị đuổi về.
  - Minigame LẺN (Claude thiết kế, chủ game cho "theo ý bạn"): trận có `stealth: { goal, r }` — người gác đi tuần (`patrol`, có sẵn trong sim/fight.js),
    tầm nhìn ~11 m bị container / vách che (dò tầm nhìn ở game/fight.js), sát bên thì nghe; bị thấy → "Ê! Đứa nào đó?!" → màn đen, làm lại từ đầu màn;
    tới goal = thắng (dọn người gác). Đập lén sau lưng (E) vẫn được. c6Sneak1: bãi container → cầu thang mạn → lầu chỉ huy (3 người gác) ·
    c6Sneak2: lầu chỉ huy → lối mạn trái tới giữa tàu (2 người gác) rồi bị bắt (cảnh có sẵn, không thua).
  - Mới: điều kiện "useAt" (bấm E tại chỗ — chỗ đứng có tên / [x, z]) · chỗ đứng `captainLocker` · đơn đồ ăn cốt truyện có `to` (giao tới địa điểm) + tên khách.
    ?editor: ô cho cả 3 + "🤫 Màn lẻn" và "Đi tuần" trong ⚔️ Đánh nhau; validate.js kiểm tra hết.
  - Đã chơi thử bằng trình duyệt cả chuỗi (đánh nhau thật chưa đánh tay — dùng hạ nhanh để kiểm tra chuyển cảnh). Cần chủ game chơi thật: độ khó 2 màn lẻn,
    vị trí người gác, lời thoại nháp.
- **Đợt 6 — sửa theo góp ý chơi thử (27/10, đã đẩy lên GitHub 006b801)**. Chủ game chốt 27/10: điểm 1–4 theo đề xuất · màn lẻn: mọi khúc đường đều có lính quét tới,
  phải canh giờ + núp, không chạy 1 mạch được, Claude tự mô phỏng + chơi lại · xe: cách A (chương 6 chạy xe anh Đạt), giao đồ ăn thì gửi xe ở bãi gần nhất
  rồi đi bộ vào, chạy xuống tàu xong màn đen tới lúc ngồi lên xe (vốn đã vậy).
  - Núp: bỏ thùng rác Kho 7 → núp sau XE HÀNG RONG bên kia đường (mọi xe hàng rong núp được lúc bước cốt truyện đang chờ núp / bám theo lén:
    city.vendorCarts từ streetDecor) · đạo cụ mới "📍 Điểm đánh dấu vô hình" (kind mark) đặt ngay chiếc xe (121,5; 200,9) để hiện "!" + chỉ đường ·
    điều kiện núp có "quay mặt về" (until.watch): ngồi phía bên kia chỗ núp, camera tự nhìn về người đó (WATCH_CAM thấp, ngang) → thấy cảnh + thoại.
    Ngồi núp bị người đi đường va lệch không còn tự đứng dậy (chỉ đứng khi dời > 1,5 m / bấm đi).
  - Thoại công an không hiện: LỖI THẬT ở speakerOf('prop:…') lấy nhầm cops[0] (object) thay vì cops[0].mesh → đã sửa. Xe công an dừng (136; 207,5) cho khỏi che.
  - Màn lẻn: không hiện tên / máu trên đầu lính (kể cả lúc vừa bị thấy) · đang ở bản đồ riêng (tàu, đường đua) không bị phạt / cẩu xe + noFines từ hideKho tới hết c6.
  - Màn lẻn làm lại: VÙNG SÁNG (quạt tầm nhìn từng lính, cắt theo vật cản, cộng sáng) + đèn pin · lính khác tầng không thấy nhau (PLAYER.level 2,2 m: dưới bến
    ↔ boong; nửa dưới cầu thang khuất) · điểm tuần [x, z, dừng, hướng nhìn] + quét đèn (sweep / sweepT) + nhìn xa (sight) + lệch nhịp (phase) · chốt làm lại
    (stealth.checkpoints — phải là chỗ an toàn lúc làm lại) · chỗ núp mới trên bến (shipMap COVER: container nằm ngang, chồng thùng gỗ, pallet phuy).
    c6Sneak1: 5 lính (3 dưới bến, 2 trên boong), chốt giữa cầu thang · c6Sneak2: 3 lính (trước cửa lầu, mạn trái, khe ngang), chốt trong khe ngang.
  - Kiểm bằng bộ mô phỏng (sketches/stealthPlan.js: tính trước đường tuần, tìm cách đi canh giờ, bản đồ an toàn, thử "đợi rồi chạy 1 mạch") + bot chơi thật
    (đi bằng phím, va chạm thật): màn 1 qua 30 giây, màn 2 qua 39,7 giây; chạy 1 mạch từ đầu luôn bị bắt. Còn: vài khe hẹp (~3 giây) nếu đứng đợi đúng lúc ở
    chỗ bắt đầu rồi chạy 1 mạch theo 2 đường vòng (vẫn là canh giờ) — nhịp tuần lặp lại nên không bịt tuyệt đối được.
  - Xe anh Đạt: xe cốt truyện xeDat trong gear.json (story: true — không bán, không có ở cửa hàng; ô "Xe cốt truyện" ở thẻ Xe) · việc mới "🏍️ Mượn xe"
    (borrow: lấy ngay đạo cụ xe dựng sẵn, xe mình vào hầm nhà trọ / off: trả) · bước mới takeBikeGo (bấm E ở tiệm trà) → takeBike · điều kiện mới
    "parked" (gửi xe ở bãi …) → bước parkLot (Bãi Giữ Xe Khách canhquan2_2, đi bộ ~250 m; bãi gần hơn ở bên kia sông phải vòng cầu ~700 m) → deliver ·
    atHospital trả xe (xe mình trong hầm nhà trọ, xe anh Đạt dựng trước bệnh viện). Đang mượn xe: không đổi xe trong hầm.
  - Bộ thử 327 đạt (thêm: tầng / quét / dừng / lệch nhịp, mượn – trả xe, bộ kiểm tra mượn xe + gửi xe + ô màn lẻn sai).
- **Đợt 7 — góp ý chơi thử lần 2 (27/10, đã đẩy lên GitHub — xem mã ở đợt 9)**
  - Lỗi "Đi đến [[story.propName.bigbike]]": thiếu tên đạo cụ → thêm tên cho MỌI loại đạo cụ + bài thử canh.
  - Trước khi nhận đơn giao tới Kho 7: người chơi nói "Ủa… nhắc Tào Tháo là Tào Tháo tới liền — có đơn giao tới Kho 7 kìa!" (story.c6.order.think).
  - Bãi gửi xe: chủ game thêm bãi canhquan2_6 (khối 6,8 — cách Kho 7 ~43 m, places.json sửa bằng ?editor) → chỉ đường tới bãi này; bước gửi xe nhận BÃI NÀO CŨNG ĐƯỢC.
  - Chưa gửi xe mà chạy tới Kho 7: luật mới "⛔ Chặn lại gần địa điểm" (step.keepOut { place, r, text }: đẩy ra mép vùng + nhắc, như leash ngược lại) —
    bước parkLot chặn 30 m quanh Kho 7. ?editor + validate.
  - Âm thanh chương 6 (mã mới, có trong soundSpec + docs/am-thanh.md): fight.sneak (vào màn lẻn) · fight.locker (mở tủ thuyền trưởng — gắn bằng ô
    "Tiếng lúc bấm E" mới của điều kiện bấm E tại chỗ) · fight.rope (cọ dây trói) · fight.door (cửa container bật mở) · city.shipHorn (tàu cập / rời bến) ·
    city.hide (ngồi núp). Dùng lại: money.pay (trả tiền gửi xe), place.takeVehicle (trả xe mượn), progress.objective (lấy được tài liệu), fight.alert (bị Tí Sún
    bắt), fight.ko (bị đánh ngất).
- **Đợt 8 — góp ý chơi thử lần 3 (27/10, đã đẩy lên GitHub — xem mã ở đợt 9)**
  - Bị trói ngồi bệt chìm dưới sàn container (đùi nằm dưới sàn gỗ): hông nâng thêm TIED_SEAT 0,16 m (models.js) — cả người chơi lẫn anh Đạt.
  - Không đi tới cởi trói anh Đạt được: việc untie người khác giờ cho đi lại tới sát (≤ 1,5 m, nhắc "Lại gần …") rồi mới hiện thanh bấm E + đứng yên.
  - Mở lại game giữa trận đánh / màn lẻn / màn đua: trước bị kẹt (trận bị bỏ mà bước vẫn "đã chạy") + đứng dưới đất trong thân tàu → dựng lại trận / đua
    từ đầu; đang ở trên tàu thì đặt lên đúng mặt boong / cầu thang (zoneApply restore).
  - Dòng phím xe / điện thoại / túi đồ ẩn khi ở trên tàu, đường đua (.in-zone .hud-keys).
  - "Tới mũi tàu không thấy anh Đạt": đích màn lẻn 2 thật ra ở GIỮA tàu (mạn trái) mà chữ ghi "phía mũi" → sửa chữ + VÒNG SÁNG XANH đánh dấu đích mọi màn lẻn.
  - "Không trong vùng sáng mà vẫn bị phát hiện": do bị NGHE tiếng chân (đi bộ sát 1 m, chạy 4 m — không vẽ) → vẽ VÒNG TAI NGHE màu cam quanh chân từng lính
    (chạy thì to ra) + câu nhắc.
  - "Bấm chơi không vào được": bản lưu đang ở trên tàu → bấm Tiếp tục văng lỗi (zoneApply: this.zone & this.zones đều rỗng lúc mới mở game nên
    "khác nhau" = sai → không dựng bản đồ tàu → this.zone.setGate lỗi) — lỗi có từ lúc làm bản đồ tàu, đã sửa. Dựng lại trận / màn đua khi mở game
    dời xuống cuối lúc tải (storyResumeRun) — làm sớm thì bị đặt xe / loại xe ghi đè (đua mà đi bộ, xe đạp). Đã thử bản lưu: màn lẻn 1, 2, container, màn đua.
  - Màn lẻn khó hơn: lính nhìn xa 13 m (trừ 2 lính canh phía cầu thang 11 m — 13 m thì không còn đường lên), màn 1 thêm g8 (giữa container – chồng thùng),
    màn 2 thêm g5 (mạn trái phía mũi, nhìn về đích); lệch nhịp dò lại bằng bộ mô phỏng (bước 1/30 giây như game, chừa 0,4 giây) + bot chơi thật.
- **Đợt 9 — góp ý chơi thử lần 4 (28/10, đã đẩy lên GitHub d74e660 — gồm cả đợt 7, 8)**
  - Vùng sáng lấn vào chỗ khuất: tia dò thưa (20 tia, bước 0,5 m) nên lấn ra sau góc container + thùng gỗ / phuy (cao 2,2 m) không được tính là che.
    Giờ: 36 tia, bước 0,25 m, chia thêm 7 tia ở mép vật che · vật nào cao hơn tầm mắt đều che (luật "thấy" cũng vậy — SEE_BLOCK) · lính trên boong:
    vùng sáng dừng ở mép boong (khác tầng không thấy). Tính lại mỗi 3 khung hình, chia lượt giữa các lính. Bot chơi thật màn lẻn 1: qua 56,7 giây, chạy 1 mạch vẫn bị bắt.
  - Bị Tí Sún bắt: bỏ màn lẻn thứ 2 (c6Sneak2) → lấy tài liệu xong bước ra cửa lầu chỉ huy (đuôi tàu) là bị chặn ngay (bước leaveBridge → caught).
  - Đánh nhau liền mạch: ô mới "🚶 Đánh tại chỗ" (fights.keepPos — không dịch chuyển, anh Đạt đứng đâu đánh đó, thua thì làm lại từ chỗ bắt đầu).
    container → đi bộ ra lối mạn trái (toDeck) → tới giữa tàu thì Tí Sún chặn (deckFight) → đi xuống cầu thang mạn (toQuay) → chân cầu thang thì đánh
    Tí Đô (quayFight) → màn đen tới lúc ngồi lên xe (như cũ). Giữa các trận anh Đạt tự đi theo. ?editor + validate.
  - Tí Đô "bị cắt người": thân trên xoay quanh gót chân thay vì quanh hông (lúc cúi lấy đà / húc) và không được trả về → trượt khỏi chân. Hàm chung
    hipBend (models.js — gập / vặn thân quanh hông) dùng cho đánh nhau, NPC lưng còng, cảnh vật ngã.
  - Dáng đánh mới (world/fightModels.js fighterPose): thủ 2 nắm tay trước mặt · đỡ che mặt · đòn: jab (thẳng tay trước) · cross (thẳng tay sau) · hook (móc ngang)
    · upper (móc lên) · over (bổ — cầm đồ) · side (quét ngang — cầm đồ); vặn mình + nhoài người theo cú đấm. Kiểu địch có ô "Đòn đánh (lần lượt)" (foes.moves —
    Tí Đô jab → hook → upper → cross, Tí Sún bổ / quét ống tuýp, đàn em jab / cross / hook); anh Đạt đổi đòn mỗi cú. 2 tay người chơi: tay không thì thủ 2 nắm tay,
    đấm thẳng trái → thẳng phải → móc; cầm đồ thì bổ / quét xen kẽ. Chỉ khác dáng, sát thương / thời gian như cũ. Trang soi dáng: sketches/fight-poses.html.
    (⚠️ fight-poses.html KHÔNG có trên GitHub — máy này dựng lại trang khác: sketches/chuong6/ti-do.html.)
- **Đợt 10 — chơi thử lần 5 (28/10, làm ở máy này; đã đẩy lên GitHub a4bb296)**. Sơ đồ duyệt: `sketches/chuong6/so-do-tau.html`.
  - Chủ game chốt: bị bắt **sau container nhốt** (mũi tàu) · đợt 2 chạm **mạn trái HOẶC mạn phải** · thêm **đợt ở lầu chỉ huy** (anh Đạt lấy đồ) ·
    **tủ** làm lại cho giống tủ, có mở cửa · **cảnh phim Tí Đô + đàn em** trước khi đánh · lên xe ở **góc bến sau Kho 7** · **từng giai đoạn tuần tự,
    không bỏ qua được** (chạy thẳng tới xe cũng không được). Đoạn tủ → container: đi tự do (chưa có lính). Đợt 4: Tí Đô + 2 đàn em từ đầu (bỏ 2 tên vào khi nổi điên).
  - Thứ tự mới: docs → leaveBridge (dấu "!" + mũi tên tới sau container) → caught → … → breakout (đợt 1) → toDeck (2 chỗ) → deckFight (đợt 2) → toBridge →
    bridgeFight (đợt 3: g9–g11, c6Bridge) → datGear (anh Đạt mở tủ 0, trả điện thoại — bỏ chỗ trả ở toBike) → toQuay (mở cổng cầu thang) → quayCine
    (cảnh phim 3 khung, Tí Đô 2 câu) → quayFight (đợt 4) → toExit (xe datBikeQuay hiện ở [-56, -52], bấm E "Lên xe anh Đạt") → toBike → race (nhạc music.race).
  - Không bỏ qua được: mỗi trận có "giữ trong vùng" (leash — mới nhận chỗ trên tàu `at`), cổng cầu thang khóa tới hết đợt 3, xe chỉ hiện sau đợt 4.
  - Mới: điều kiện "tới chỗ" nhận nhiều chỗ ([[x, z], …]) · leash / keepOut có `at` (chỗ đứng có tên / [x, z]) · việc zone { locker: số tủ } + tủ sắt 2 cánh
    (cargoShip.js, zone.setLocker, lưu gs.story.zone.lockers) · nhạc music.race (chưa gắn file → tạm music.chase; ghi ở docs/am-thanh.md).
  - Sửa lỗi: **Tí Đô bay lên trời** (lấy đà nhún mà trên bến không có mặt đứng → độ cao cộng dồn mỗi lần, đo được tới 11 m; giờ giữ nền cũ, cao nhất 0,3 m) ·
    **lag trên tàu**: gộp khối tàu + bến (326 khối → ~90; màu ghi vào đỉnh để mọi màu gộp chung; phần động — cánh tủ / cửa / cổng — gộp bên trong),
    chỉ khối lớn đổ bóng, vùng sáng tính lại mỗi 5 khung (chỉ để nhìn): 852 → 168 lần vẽ, khung hình ~48 → ~23 ms (khung trình duyệt ẩn) ·
    vào màn đua không còn còi bán tải (raceTruckOn quiet).
  - Còn: cần chủ game chơi thật (độ khó đợt 3 lầu chỉ huy, góc máy cảnh phim Tí Đô).
- **Đợt 11 — Tí Đô 3 giai đoạn (29/10, XONG, đã đẩy lên GitHub 00c4a97)**. Phác họa duyệt: `sketches/chuong6/ti-do-phase.html`.
  - Chủ game chốt: mỗi đòn 1 **vòng cố định, điều kiện cố định** (chơi vài lần là thuộc, không quá khó) · **chỉ 1 màu đỏ** cho mọi cảnh báo
    (đòn nào thì nhìn dáng) · thêm **superman punch** (giai đoạn 3, sau dậm đất, đỡ đúng lúc) · giữ **húc liền 2 lần**.
  - Vòng đòn (story.json foes.tiDo.phases): ① 100%→65% combo thẳng→móc, khựng 1,5 giây · ② 65%→30% đạp đẩy (chỉ khi gần ≤ 2 m) → lao húc → combo, đỡ trước mặt,
    đàn em (đang đứng xem) vào · ③ 30%→0 bổ 2 tay → dậm đất + superman → húc 2 lần → dậm đất + nhử + superman, đàn em bỏ chạy (tay đôi);
    theo điều kiện: đứng xa > 7 m quá 2 giây → ném gạch · đấm liền 4 cú vào thế đỡ → ôm cổ (bấm 6 lần trong 2 giây để thoát, không thì 3 cú gối).
  - Luật ở sim/fight.js (bossTick, SKILL_DEFAULT — số từng đòn ghi đè ở foes.tiDo.skills): đánh không vọt qua mốc, gầm 1,6 giây không trúng đòn,
    không khựng khi trúng (vòng chạy đúng nhịp), đỡ đúng lúc = mới bấm đỡ ≤ 0,35 giây. Thua → chơi lại từ đầu giai đoạn đang dở (F.bossCp).
  - Hiển thị (game/fight.js): lóe đỏ quanh người · vệt đỏ đường húc · vòng sóng đỏ · dáng từng đòn · thanh máu boss chia vạch · chậm cảnh + câu nói lúc đổi giai đoạn.
    Tiếng mới fight.roar / fight.stomp / fight.parry (chưa có file → tổng hợp, ghi ở docs/am-thanh.md). ?editor: thẻ ⚔️ Đánh nhau → kiểu địch có "🎚 Chia giai đoạn",
    trận có "👀 Đứng xem". Sửa kèm lỗi cũ ở ô "Đòn đánh" của editor (tách theo chữ "s").
  - Còn: chủ game chơi thật để chỉnh độ khó (máu 220, cửa đỡ 0,35 giây…) — mọi số sửa ở ?editor.
- **Đợt 12 — Claude tự chơi lại chương 6, sửa lỗi kẹt góc / mất người (29/10, đã đẩy lên GitHub — xem mã ở đợt 13)**. Bot tự chơi: sketches/c6bot.js (__c6run).
  - **Tường vô hình ở mũi tàu** (đúng chỗ bị Tí Sún bắt, sau container nhốt): boong chính và boong phía mũi chỉ chồng nhau 0,4 m, luật mặt đi bắt người nằm lọt
    hẳn trong 1 mặt (cách mép 1 bán kính thân, cần ~0,7 m) → không đi qua được. Sửa chung (world/elevated.js seamAt): cả vòng thân đứng trên các mặt cùng độ cao là đi được.
    Quét toàn boong (ô 25 cm): trước có 2 vùng mũi tàu đứng được mà không tới được, giờ cả boong liền 1 khối.
  - **Kẹt khi đi sát lan can** (vd mạn trái qua đầu cầu thang mạn): lan can đẩy người ra đúng sát mép mặt đi, lệch vài mm là "ra ngoài mép" → không trượt
    dọc được. Mép mặt đi giờ nới hơn thân 6 cm (lan can mới là thứ chặn). Thử đi sát lan can 2 mạn, 2 chiều: qua hết (luật cũ kẹt ở -10,2; -35,7).
  - Lối mạn trái cạnh container nhốt chỉ rộng 1 m → dời container sang phải 0,8 m (cargoShip CAPTIVE; chỗ cửa / đồ dưới đất dời theo) · lưới đường tàu thêm
    3 điểm ở mũi tàu (anh Đạt / địch trước không tìm được đường ra sau container).
  - **Mất anh Đạt khi mở lại game** (lưu bằng app Máy ảnh sau khi lấy lại điện thoại): anh Đạt bị dựng lại trong container nhốt ở mũi tàu, cách 60–80 m.
    Giờ đồng đội đã đánh chung (từ lúc xuất hiện) đứng ngay sau lưng người chơi khi mở game, và vẫn đi theo ở các đoạn đi bộ (fightFollow).
  - **Hết chương đứng sai chỗ**: bước atHospital đưa người chơi về (146; 206) — chỗ mặc định "về phố" cạnh Kho 7 — trong khi bệnh viện + xe anh Đạt ở (78; -201).
    Sửa: đứng trước cửa bệnh viện (78; -201,8), quay ra đường.
  - Bot chơi trọn: màn lẻn → tủ → bị bắt → cởi trói → 4 đợt đánh → cảnh phim Tí Đô → lên xe → màn đua → hết chương: không kẹt, anh Đạt luôn ≤ 8 m.
    Trận Tí Đô đủ 3 giai đoạn, không ai kẹt / bay / biến mất. Đoạn Kho 7 (núp, công an) chạy đúng. Chưa cho bot chạy: nhận đơn / gửi xe / giao đồ ăn (đã thử ở đợt 6–7).
- **Đợt 13 — góp ý 29/10 tối (đã đẩy lên GitHub f79524b — gồm cả đợt 12)**
  - Cảnh phim Tí Đô bị bong bóng che mặt: bong bóng neo ở độ cao cố định (người thường) mà Tí Đô to 1,25 lần → giờ neo nhân theo vóc người (ui/bubbles headOf,
    áp cho mọi người: trẻ em thấp hơn, người to cao hơn) + góc máy thứ 2 đặt ngang mặt (cao 2,05 m, nhìn 1,85 m).
  - Tí Đô 220 → 400 máu (bot cùng cách đánh: ~36 → ~60 giây).
  - Thanh máu boss chỉ còn tên + máu: bỏ tên giai đoạn, bỏ vạch mốc; bỏ cả thông báo "Tí Đô — Giai đoạn …" lúc đổi giai đoạn (vẫn gầm + nói 1 câu).
    Tên giai đoạn vẫn để trong dữ liệu (?editor) cho chủ game đọc.
  - **Anh Đạt bay lên trời lúc đánh Tí Đô**: đi xuống cầu thang mạn lệch tâm 0,3 m là luật tìm mặt đứng (game/fight.js fightPlace) không thấy cầu thang
    → giữ độ cao boong 6,2 m mãi, lơ lửng suốt trận dưới bến. Giờ lấy mặt cao nhất không cao hơn chân quá 0,6 m (đất bến = 0) → lệch / bước khỏi mép thì rơi xuống.
    Bot chơi lại cả đoạn tàu: không còn lơ lửng (bot có thêm kiểm tra "anh Đạt LƠ LỬNG").
  - **Đánh nhau kiểu shipper — XONG (chủ game duyệt phác thảo sketches/chuong6/do-shipper.png, đổi áo mưa → bao ni lông)**:
    · Túi đồ (gs.story.kit, lưu trong bản lưu; luật sim/fight.js kitGive / kitTake / kitNext): thanh 10 ô dưới màn hình (phím 1–0 / lăn chuột), dòng mô tả món đang cầm,
      vệt chấm trắng đường bay. KHÔNG còn tay không đánh (chuột trái không có đồ: "Hết đồ rồi — kiếm gì quăng đi!"). Đỡ (chuột phải) chỉ khi có ⛑️ trong túi (giơ nón lên).
    · 11 món (story.json weapons — sửa ở ?editor thẻ ⚔️ Đánh nhau): 🥤 trà sữa (lóa mắt 2 s + vũng trân châu) · 🍱 hộp cơm (choáng, cơm dính tóc) · 💧 chai nước (nhặt lại)
      · 🧊 đá viên (vũng trơn 6 s — Tí Đô húc / bay qua là ngã sấp) · 🌶️ tương ớt (cay chạy vòng) · ⛑️ nón (đập cốp + đỡ) · 📯 kèn (tên đang lấy đà trong 4 m giật mình khựng, chờ 8 s)
      · 🥚 trứng ×4 (giữ chuột ném liên tiếp) · 📦 gói COD (nặng, ngã; móp 3 lần bung ra 🔋 cục sạc) · 🛍️ bao ni lông (trùm đầu 3 s) · 🔋 cục sạc.
      Dính đồ: không đánh được, trúng đau gấp rưỡi; boss "dính đồ lâu ×0,6" (Tí Đô) / ×0,8 (Tí Sún) và bỏ đòn đang ra.
    · Ném xong: món "nhặt lại" rơi xuống (E nhặt — cả lúc đi giữa các trận; đồ dưới đất mang sang trận sau), món vỡ thì mất. Thua → túi + đồ dưới đất trở lại như lúc bắt đầu trận.
      Hết đồ ném (cả trong 12 m quanh mình): anh Đạt quăng 1 chai nước "Nè, chụp!" mỗi ~8 giây.
    · Truyện: thùng giao hàng nằm góc container nhốt (đạo cụ mới "bag") → cởi trói xong anh Đạt "kiếm gì đó đại đi" → bước mới grabBag (E "Lục túi giao hàng")
      → việc mới "🎒 Túi đồ" (kit: give / clear) cho 10 món → đánh. datGear: anh Đạt đưa thêm thùng đồ tụi nó giật của shipper khác. toBike: dọn túi.
      Bỏ hết gỗ / gậy / chảo / phao (+ đồ nằm sẵn trên tàu); Tí Đô vẫn ném gạch. Tiếng mới: fight.bonk (thay fight.pan) / splash / box / horn / slip / bag; bỏ fight.break.
    · Bot ném đồ (god): container 11 s · boong 24 s · lầu chỉ huy 9 s · Tí Đô 52 s (ném 74, nhặt 54). Anh Đạt bị bỏ xa > 8 m thì chạy nhanh đuổi kịp.
    · Còn: chủ game chơi thật để chỉnh số (số món, sát thương, giây tác dụng — ?editor). Soi hình 3D: sketches/chuong6/do-3d.html.
  - **Góp ý 29/10 đêm (chủ game duyệt phác thảo sketches/chuong6/tui-do-ui.png) — XONG, đã đẩy lên GitHub**:
    · Bớt đồ: 8 món (bỏ hộp cơm, trứng) · món nhặt lại / giữ trên tay chỉ 1 cái (💧 📦 🛍️ ⛑️ 📯) · món vỡ 🥤×2 🧊×2 🌶️×1 · trước Tí Đô anh Đạt chỉ bù 🥤1 🧊1 🌶️1.
    · Thẻ "Trong túi có gì" (bước mới bagRead, điều kiện mới kitCard, việc 🎒 Túi đồ có ô "hiện thẻ"): tác dụng + "Dùng khi" từng món, ♻ / 💥; bấm E cất (chặn 1 giây đầu
      để bấm E lục túi 2 lần không lỡ cất) rồi mới đánh. Phím I (đang góc nhìn thứ 1 + có túi): thẻ nhỏ góc trái, bật / tắt — không mở túi đồ điện thoại.
    · Thanh ô: chữ tác dụng ngắn dưới ô, dấu ♻, số còn ở góc trên; dòng xanh "Dùng khi: …" dưới tên món đang cầm. Dữ liệu: weapons.<mã>.short / when (?editor).
    · Gợi ý đúng lúc (game/fight.js fightHint): địch lóe đỏ → ô món khắc chế sáng xanh + 1 dòng (húc / bay → 🧊 · sắp ra đòn → 🥤 · bị vây → 🌶️ · né không kịp → 📯),
      mỗi kiểu tối đa 3 lần (gs.story.hintN). Ném trúng lúc địch lóe đỏ / lấy đà = "ĐÚNG LÚC! ×2" (sát thương + tác dụng ×2 — sim/fight.js timedItem).
    · Lỗi tìm ra khi bot chơi lại: (1) bị Tí Đô húc / đạp văng 0,75 m/đoạn → xuyên cột lan can mỏng 0,2 m vào TRONG thân tàu → chia đoạn ≤ 12 cm (cả cú né);
      người trong trận đi từng đoạn ≤ 15 cm. (2) Tí Đô / anh Đạt đi lệch khỏi cầu thang mạn → rơi xuống khe nước rồi bị đẩy vào trong thân tàu, đứng dưới boong đánh
      xuyên sàn (một phần do lần sửa "lơ lửng" trước của Claude) → không cho bước hụt xuống > 0,8 m (đứng lại ở mép như người chơi), tìm đường không đi đường
      phải bước hụt. (3) Tấm ván chân cầu thang mạn rộng 1,2 → 2 m (đi xiên ra / vào hay vướng góc).
- **Đợt 15 — góp ý chơi thử c6 (31/10, XONG, commit 65645b6)** — phác thảo duyệt: sketches/chuong6/noi-man/canh-phim.png
  - Âm thanh: fight.ko (file choáng váng) CHỈ cho người chơi (đập lưng vào vật cản, gục thua) · mã mới fight.foeDown "Địch gục" (địch gục / đập lén /
    Tí Đô choáng sau húc container) · fight.nylon "Ném bao ni lông" (trước dùng nhầm tiếng kéo dây kéo 7 giây) · anh Đạt trả điện thoại + nhét đồ: ui.interact.
    Chờ chủ game gắn file cho fight.foeDown, fight.nylon, race.clash.
  - Tí Đô: máu 400 → 650 · húc 25 → 40 · bổ 2 tay 30 → 45 · bay đấm 20 → 35 · dậm đất 12 → 25 · gối lúc ôm cổ 8 → 12 (đấm thường đỡ được giữ 18).
    Bot (bất tử, ném hết đồ) mất ~4,5 phút mới hạ — CẦN CHỦ GAME CHƠI THỬ, dài quá thì hạ máu ở ?editor (foes.tiDo.hp).
  - Tàu hỏa: hình đoàn tàu bị vẽ NGƯỢC (toa nằm trước đầu máy — có từ bc2a996) → thấy tàu chắn sớm ~3 giây rồi chạy xuyên qua được. Lật lại · canh giờ theo
    tốc độ thật lúc đèn chớp (giữ hết ga = tới ray trước 0,6–0,9 giây; nhả ga = bị chắn) · chặn lọt khi xe nhanh / máy giật · đang được miễn va chạm cũng không qua.
  - Kẹp xe + đọ gậy: sự cố brawlers có squeeze (quốc lộ đoạn sau + bờ đê): 2 xe ép sát 0,95 m, phang luân phiên 1,4 giây, lái nặng 60% · quật lúc nó đang vung
    xuống (hoặc cú đầu màn kẹp) = ĐỌ GẬY: thanh kéo co, bấm E liên tục (~10 lần / 2–3 giây) → văng; thua = mất 20% tốc, nó áp lại (sim/race.js SQUEEZE, CLASH).
  - Anh Đạt kẹt đầu cầu thang mạn (vào trận Tí Đô): đầu cầu thang có bậc hụt 0,7 m, bộ tìm đường dò mỗi 40 cm nên lúc bảo đi, lúc bảo quay lại →
    dò 15 cm đúng như bước chân (27 điểm trên tàu: 11 → 1 chỗ kẹt — đuôi tàu, đường nối cắt qua cột). Thêm lưới an toàn: 4 giây không nhích được 1 m →
    đặt ra sau lưng người chơi (ngoài tầm nhìn).
  - Cảnh phim nối bến → đường đua (~12 giây): tới gần xe ~8 m là phim tự chạy (bỏ bấm E + màn đen 2 giây) · 0 chạy vội ra xe (anh Đạt chạy theo — board run)
    · 1 góc nhìn 1 trên xe · 2 xe vọt dọc bến, bán tải + 2 xe máy bật đèn lao theo (không vượt lên) · 3 lướt sát bánh + vệt nhòe — đổi bản đồ giữa khung · 4 góc
    nhìn 1 trên đường đua · 5 camera lùi ra góc nhìn 3, cầm lái luôn, xe không dừng. Số giây sửa ở ?editor (races.escape.intro). Mở game giữa màn / cheat: bỏ qua.
    Hướng phóng: dọc bến về phía đông (phía tây ranh bản đồ chỉ còn 14 m). Không có câu "Đuổi theo!!" của Tí Sún (không có người đó ở bến) — chỉ tiếng rồ máy.
- **Ảnh xem trước link (Open Graph) (01/11, XONG)** — index.html có description + og:* + twitter:card; ảnh public/og.png 1200×627 (~490 KB, Vite chép ra dist/og.png):
  xe GoShip trên đại lộ lúc 16:20, thẻ đơn mời trên điện thoại, chữ SHIPPER SIMULATION. Chụp bằng Chrome ẩn qua cổng gỡ lỗi (không cần Playwright).
  LinkedIn chỉ đọc trang < 3 MB (trang game 24 MB → "cannot display a preview") → chủ game chọn cách B: trang chia sẻ riêng public/share.html (~2 KB, thẻ meta + tự chuyển vào game).
  Dán link LinkedIn: https://khuongnguyen2908.github.io/Shipper-Simulation/share.html (link gốc vẫn chơi bình thường nhưng không có ảnh xem trước trên LinkedIn).
- **🌐 CHƠI ONLINE — đã chốt hướng (01/11); M1 LÀM XONG (01/11) — phác thảo đã duyệt: sketches/online-m1.png**
  - Một thành phố chung chạy liên tục, có máy chủ riêng ngay từ đầu (KHÔNG làm kiểu phòng P2P). Máy chủ Node.js (thư mục server/ mới, dùng lại src/sim + src/data),
    nối bằng WebSocket. Thử trước ~10 người MIỄN PHÍ: máy chủ chạy trên máy chủ game + Tailscale Funnel (địa chỉ cố định *.ts.net, không cần thẻ).
    Muốn 24/24 sau này: Oracle miễn phí hoặc thuê ~2–5 USD/tháng — code máy chủ giữ nguyên.
  - Mượn kỹ thuật từ tài liệu "Company Not Home: kỹ thuật chơi online" (game kia): khung truyền tin chung + mạng giả để thử, một cửa lệnh, vị trí 10–20 lần/giây + làm mượt,
    gói đầy đủ / gói thay đổi có số thứ tự, chống dồn hàng đợi, nhịp tim, vào lại đúng nhân vật, danh sách lệnh cho phép. Code game kia là TypeScript → viết lại bằng JS.
  - Luật CHỈ cho Online (Offline giữ nguyên, npm test / npm run sim phải ra như cũ): không tua giờ (≈28 chỗ g.advance → thanh tiến độ, 1 phút game = 1 giây thật);
    ngủ = thoát game ở phòng trọ hoặc nằm giường ~1 phút thật; tiền nhà / đói / mệt chỉ tính khi đang online, kỳ tiền nhà theo số ngày đã chơi; không có cốt truyện;
    tiến độ online tách riêng, lưu trên máy chủ (M1: file JSON server/data/city.json); đăng nhập kiểu khách (tên + mã bí mật lưu trên máy).
  - Đợt: M1 thành phố chung (giờ chung, thấy nhau tên + biển số, chat Chung/Gần, danh sách người — giữ O, chip mạng, bỏ tua giờ; tiền tạm tính ở máy, XÓA TRẮNG trước khi mở
    chính thức) → M2 kinh tế trên máy chủ (đơn chung ai nhận trước được, máy chủ tính tiền/sao, xếp hạng) → M3 tương tác (chở nhau, tặng đồ, nhóm, sự kiện) → M4 đăng nhập Google, nhiều thành phố, quản trị.
  - **M2 — LÀM XONG M2a + M2b + M2c (02/11, chưa commit)** — phác thảo đã duyệt: sketches/m2/m2.png: cách B = máy chủ giữ kho đơn chung + sổ tiền, máy người chơi vẫn chạy cảnh giao hàng,
    máy chủ chạy song song bộ luật đơn (src/sim) để tự tính tiền / sao. Chia M2a (đơn chung, ai nhận trước được — đơn mang hãng của khách, ai chạy hãng nào thấy đơn hãng đó;
    số đơn tăng ~80% theo số người online) · M2b (máy chủ kiểm vị trí lúc lấy / giao, tính tiền + sao, app 🏆 Xếp hạng theo thu nhập ngày + tuần, thanh hãng nào nhiều đơn)
    · M2c (chi tiêu qua máy chủ theo bảng giá, xong thì XÓA TRẮNG tiền thử nghiệm M1). Chưa vào hãng = không có đơn (như Offline) — chủ game nhắc.
    - Đã làm: server/jobs.js (JobBoard: sinh đơn bằng OrderManager theo GameState dựng từ bản lưu người chơi, mời chung đơn ở gần — online.orderShare / orderShareM /
      orderTtlMin, khóa ai nhận trước, bản sao đơn trên máy chủ từ lúc nhận → picked (đứng ≤ 30 m cửa quán) → settle chạy OrderManager.handOver / quitRide
      với độ nguyên vẹn máy người chơi báo (kẹp) → tiền, sao, boa) · server/wallet.js (ví máy chủ: chi luôn trừ, thu chỉ lý do trong EARN_CAP kẹp trần, tiền đơn
      máy chủ tự cộng) · room.js: jobReq/jobTake/jobPass/jobStep/jobDone/jobCancel/tx/board, sổ thu nhập theo ngày thành phố (acc.days, giữ 14 ngày), ECON = 2 xóa
      trắng tiền M1 (sao lưu city.truoc-kinh-te-2.json) · OrderManager.source / receiveOffer (Online xin đơn máy chủ) · g.settleReceipt thay gs.applyReceipt ở 3 chỗ ·
      gs.onTx (GameState báo mỗi khoản thu / chi) · app 🏆 Xếp hạng (phoneApps onlineOnly, thay chỗ Máy ảnh khi Online).
    - Sửa luật: thoát game ở phòng trọ KHÔNG còn cộng ngày (vào ra nhiều lần làm tiền nhà tới quá nhanh).
    - CÒN: mua đồ / xe vẫn trừ ở máy người chơi rồi báo (không báo = gian lận được) → muốn chặn hẳn phải để máy chủ giữ túi đồ / xe; chưa thử 2 máy thật.
    Nguyên tắc: logic máy chủ không dính chỗ chạy (room.js thuần; lưu trữ + nối mạng ở file riêng) để sau chuyển Cloudflare Durable Objects (chuasen.com làm kiểu đó).
  - **M1 đã làm (01/11)** — hướng dẫn chạy + Tailscale: docs/online.md. Biển số: máy chủ cấp ngẫu nhiên lúc vào lần đầu, không trùng, gắn theo người
    (chủ game: sau này dùng biển số để kết bạn). Đi xe đạp / đi bộ chỉ hiện tên.
    - Máy chủ: server/index.js (http /status + WebSocket, npm run server, cổng 8787) · server/room.js (logic thuần: vào/ra, mã bí mật, biển số, vị trí 10 lần/giây —
      người xa > 250 m 1 lần/giây, chat Chung/Gần 40 m, lưu / reset, cắt người im lặng 8 giây, đủ người thì từ chối, cùng tài khoản vào tab khác → đá phiên cũ) · server/store.js.
    - Dùng chung: src/net/protocol.js (giờ thành phố worldMinAt từ giờ máy chủ, biển số, làm sạch tên / gói vị trí). Trình duyệt: src/net/client.js (nối lại khi rớt mạng,
      đo độ trễ + lệch giờ, nhịp ping bằng Web Worker cho tab ẩn, nhớ máy chủ + tài khoản trong localStorage, ?server=… trên link mời).
    - Game: src/game/online.js (OnlinePart), world/remotePlayers.js (người + xe + bảng tên/biển số, làm mượt), ui/onlineHud.js (ô mạng, danh sách giữ O, thanh tiến độ),
      chat thẻ Chung/Gần (Tab khi gõ), chấm người khác trên bản đồ tròn, bảng 🌐 ở màn hình chính (tình trạng máy chủ, tên, địa chỉ máy chủ thu gọn).
    - advance(min, act, opts, then): Offline tua ngay rồi gọi then (như cũ); Online = thanh tiến độ, xong mới gọi then. Mọi chỗ g.advance trong interactions/ đã chuyển sang then;
      sleep(min, done) · nap(min, done) đổi sang gọi lại. Ngủ / nằm nghỉ Online rút ngắn (online.sleepRealSec cho 1 giấc online.sleepToHours).
    - Ngày riêng: startGame({ …, pday }) · gs.dayShift = ngày thành phố − ngày mình · rentDueAt cộng dayShift · rollDay theo ngày mình · thời tiết theo ngày thành phố.
      Thoát ở phòng trọ → hồi sức theo thời gian vắng (KHÔNG cộng ngày — 02/11 bỏ luật cũ vì vào ra nhiều lần làm tiền nhà tới quá nhanh); thoát ngoài đường → thời gian vắng không tính là thức.
    - Online: writeSave bị chặn (không đè bản lưu Offline), app Máy ảnh không chụp lưu, tạm dừng không có nút Chơi lại, thua → máy chủ xóa bản lưu (bắt đầu lại giữ tên + biển số).
    - Thẻ ⚖️ Cân bằng có mục 🌐 Chơi online (online.* trong balance.json). Bộ thử: 8 bài Online (máy giả, không cần mạng).
    - CÒN THIẾU / để đợt sau: đơn hàng vẫn sinh ở máy từng người (cùng seed → 2 người có thể thấy cùng đơn) — M2 máy chủ sinh đơn + tính tiền/sao;
      mọi người chung 1 nhà trọ / hầm xe; chưa thử Tailscale thật + bạn bè máy khác.
    - Tạo nhân vật cho Online (01/11): lần đầu vào máy chủ (máy chưa có tài khoản) → màn tạo nhân vật của Chơi mới (nút cuối = Vào thành phố) → hello gửi profile,
      máy chủ giữ acc.profile (cleanProfile) → newCarry dùng ngoại hình đó (cả khi thua chơi lại). Lần sau vào thẳng.
    - Ảnh giới thiệu LinkedIn (6 ảnh 1600×900, chụp từ game): sketches/linkedin/ (không commit). Ảnh Online là cảnh dựng sẵn, nhãn IN DEVELOPMENT.
- **Sửa theo góp ý (04/11, XONG, commit 40d86a8)** — (1) đèn giao thông: bảng đáy màn hình → bong bóng bám trụ đèn ngã tư phía trước (roadRules lightAhead trả pole, visuals chiếu ra màn hình, hud.light đặt chỗ + đuôi la-tail, ra ngoài khung thì dính mép + mũi tên) · (2) phím mũi tên vốn lái được; thêm nhãn "A ← / D →" ở nút lách màn đua + chữ hướng dẫn ghi ↑←↓→ · (3) mục tiêu đơn/ngày 10 → 5, sửa ở ⚖️ Cân bằng → objectives.ordersGoal · (4) camera (chủ game chọn cách 1 kéo camera sát): né thêm xe buýt (rig.blockers hộp theo hướng xe), dò 3 tia (góc nhà), giữ chỗ kéo vào 0,7 giây rồi mới lùi ra.
  - Biểu tượng nổi trên cửa chỗ quan trọng (phác thảo sketches/fix4/shop-sketch.png, chủ game duyệt + dặn ĐỪNG ĐỂ RỐI MÀN HÌNH): ui/placePins.js (shouldPin: loại
    gas/garage/charger/swap/office/shop/taphoa/market/police/home + chỗ bán túi / xe / mũ cho khách; places.json pin true/false ở ?editor) · game/pins.js luật chống rối:
    tối đa 3 biểu tượng trong 60 m · chưa ghé = nhún + nhãn MỚI, đã ghé (tới sát cửa 5 m, gs.flags.seen lưu cùng bản lưu) = nhỏ, chỉ hiện < 25 m ·
    chỉ 1 bong bóng (gần nhất < 15 m, đi bộ / xe < 3 m/s, không khi đang có bong bóng đèn đỏ) · ẩn lúc hộp thoại / cảnh phim / đánh nhau / đua / trên tàu / chờ / chỗ đang lấy-giao đơn.
- **Màn hình chính tách khỏi ván chơi (01/11)** — chủ game: "menu chỉ là video nền, không dính gì bên trong game". game.js titleHide(on): về màn hình chính thì
  ẩn khung chat + bong bóng + FPS, giấu người chơi / xe / vòng chỉ đường / dấu trên đầu NPC, gỡ khách + người lạ cốt truyện; vào game lại thì hiện lại, log chat lần trước xóa sạch.
- **Bản quyền (01/11, XONG, commit 2b72de8)** — chủ game chọn: tên "Khương (Flynt) Nguyễn", GIỮ MỌI QUYỀN. LICENSE song ngữ (chỉ chơi qua link chính thức),
  screen.credit (màn hình chính) + screen.copyright (cuối màn tạm dừng), meta author/copyright ở index.html + public/share.html, README mục Bản quyền, package.json author/license.
- **Màn hình chính 2 chế độ (01/11, XONG, commit 4f7333d)** — chủ game chọn Cách B (phác thảo sketches/menu-online.png): mở game là màn chọn chế độ
  (thẻ 👤 Offline = chơi một mình như cũ · thẻ 🌐 Online "SẮP RA MẮT" → bảng giới thiệu + nút Về chơi Offline · ⚙️ Cài đặt). Menu Offline thêm "↩️ Đổi chế độ chơi".
  Enter ở màn chọn = Offline · Esc lùi từng bước. Code: ui/screens.js (t.side home/offline, onlineHtml), chữ menu.offline* / menu.online* / menu.soon.
- **Theo đề xuất sau QA (01/11, XONG, commit ae4761c)**
  - (1) Tiền nhà lúc đang có chương: tới hạn mà chưa trả → Dì Hai cho khất từng ngày (rentState.ext), không phạt, không tính trễ; kỳ sau lùi theo (ít nhất 1 ngày sau hạn cũ).
    GameState.tickRent tự xét inChapter(story) (mở bản lưu quá hạn giữa chương cũng không bị đuổi). Toast toast.rentDeferred. Có bộ thử.
  - (2) Chương 6: trận thật (không phải màn lẻn) vào với máu < 60 → anh Đạt dúi bánh mì, máu lên 60 (PLAYER.startHp) · thua chơi lại đầy máu (retryHp 100) · trận boong còn 4 tên (bỏ g16).
  - Bảng đo kinh tế có thêm kiểu chơi "story" (tests/economy-sim.js): bot chơi cốt truyện c1 → c6 ngay khi được, dùng đúng bộ chạy sim/story.js
    (giờ hẹn, qua ngày, đếm đơn, hạn giờ, tiền công, đơn cốt truyện thật), chạy xe thật tới địa điểm mỗi bước + STORY_PACE phút (ước theo bot QA).
    Kết quả 100 lượt × 12 ngày: qua ngày 12 còn 69% (normal 46%) · 8,7 đơn/ngày · tiền cuối 1774k · KHÔNG trễ tiền nhà, không cần khất lần nào ·
    tiền công truyện ~250k · xong c6 khoảng ngày 11,4. Thua đều do ĐIỂM ĐÁNH GIÁ < 4,0 (như các kiểu bot khác) — CẦN CHỦ GAME QUYẾT (careful/normal chỉ còn ~50%).
  - Điểm đánh giá (chủ game: "theo đề xuất"): nguyên nhân = hạn giao tính từ trước khi có đèn giao thông → chạy đúng luật chờ đèn ~12 phút/đơn, 20–30% đơn trễ (−1 sao).
    Sửa: thời hạn đơn cộng chờ đèn trung bình (sim/lights.js avgLightWait = 3,6 phút) × số ngã tư có đèn trên đường (lightsOnRoute, bỏ rẽ phải) × order.lightAllow (mặc định 1, ô ở ⚖️ Cân bằng).
    Đo nhanh 30 lượt × 9 ngày: careful 53% → 97% · normal 63% → 97% · story 63% → 90% · rush giữ 93% (vượt đèn nên không được lợi).
    Bảng đầy đủ 100 lượt × 12 ngày (qua ngày 12): careful 46 → 97% · normal 46 → 85% · picky 84 → 95% · story 69 → 95% (92% xong c6, ngày 11,5) · rush 85% giữ nguyên · greedy 10 → 40%.
  - (3) Nút "Chờ tới giờ hẹn" (đã duyệt phác thảo sketches/cho-gio-hen.png): bước until clock chưa tới giờ → bảng mục tiêu có dòng "⏳ Ngồi chờ tới …" + dòng phím "Z chờ giờ hẹn";
    Z → hộp hỏi lại → màn đen ngắn, tua giờ (advance idle: no/khát giảm, không hồi sức như ngủ). Ẩn khi chở đơn / có đơn mời / chạy xe / đánh nhau / đua / cảnh phim / bám lén / trên tàu.
    Code: game/story.js storyWaitInfo · interactions/road.js waitForAppointment · hud #objWait #kWait. Bước "qua ngày mới" vẫn ngủ ở nhà.
- **QA cả game chương 1 → 6 (01/11, XONG, commit ae4761c)** — bot QA sketches/qabot.js (thao tác như người chơi; đường xa thì dịch chuyển, có ghi quãng đường)
  - Lỗi đã sửa: (1) mở bản lưu giữa bước "chở người lạ tới …" → người đó đứng yên, kẹt (dựng lại lệnh lên xe) · (2) mở bản lưu giữa lúc vật ngã
    / cởi trói → không chạy lại, kẹt · (3) mở bản lưu giữa chương → mất hết đạo cụ (thùng rác núp, giá vẽ…), kẹt (dựng lại đạo cụ các bước đã qua) ·
    (4) vật ngã lúc tên cướp còn trên xe → lỗi JS sập game (cho xuống xe trước, hipBend bỏ qua khi không phải người) · (5) bước bày trận vào lúc đang
    có hộp thoại khác → bảng không mở, kẹt (mở lại khi rảnh) · (6) xe mình bị cẩu rồi mượn xe anh Đạt → mở lại game xe mượn bị dời về đồn, đòi tiền,
    đang trong chương không có đơn → kẹt (cất trạng thái bị cẩu theo xe mình) + xe mượn không bị phạt / cẩu + đang trong chương không cẩu xe ·
    (7) màn thua trận đánh / đua chỉ bấm chuột được → E / Enter như màn bị rượt · (8) mở điện thoại che chữ bảng mục tiêu → bảng thu gọn trên đỉnh điện thoại.
  - CẦN CHỦ GAME QUYẾT: (a) kinh tế — chơi cốt truyện liền mạch tới ngày 6 thì tiền nhà 400k mà chỉ có ~360–390k (đang trong chương không có đơn) ·
    (b) chương 6 khó vọt sau đợt 16–18 — máu giữ qua trận + 5 lính: bot trung bình chết 6 lần trận boong (Tí Sún), vào trận Tí Đô còn 12 máu, chết liên tục ·
    (c) camera bị tán cây che (nhỏ).
- **Đợt 18 — đồ chạm trúng là dính, bom cục pin, thêm lính (01/11, XONG, commit 65645b6)**
  - Món có tác dụng (trùm / lóa / cay / ngã / vũng trơn / bom — sim/fight.js hasFx) chạm trúng địch là dính đủ thời gian: không đỡ, không kháng (bỏ luật kháng 6 giây
    của đợt 17). Ném lệch vẫn trượt (KHÔNG bay bám theo — chủ game nói rõ). Chai nước (chỉ sát thương) vẫn bị đỡ. Choáng của nón / gạch không tính là "tác dụng".
  - Chống khóa boss mãi: bao ni lông trúng Tí Đô / Tí Sún thì trùm đủ, thoát ra là "🛍️ Xé rách bao!" — bao mất (trúng lính thường vẫn rơi lại nhặt được).
  - Món nhặt lại được (nước, COD, ni lông): trong túi tối đa 1 cái, đã có thì không nhặt thêm; sửa lỗi nhân đôi khi chơi lại (túi trả về + món ném ra trận trước còn dưới đất).
  - Cục pin = bom (weapons.powerbank.bomb): chạm đất nháy đỏ + bíp dồn (fight.beep), 2,5 giây sau nổ (fight.boom, cầu lửa + vòng khói): mọi tên trong 3 m mất 30 máu + ngã 1 giây.
    Anh Đạt, mình không sao. Dùng 1 lần; COD móp 3 lần bung ra cục pin này. Ô 💣 Bom ở ?editor.
  - Thêm lính: container / boong / lầu mỗi trận thêm 2 tên chạy tới sau 8 và 14 giây (5 tên / trận); bến thêm 2 đàn em vào lúc Tí Đô nổi điên (cũng đứng xem trong cảnh phim).
    Tên nào gục cũng rớt 1 món.
  - Đo: bot kém đánh Tí Đô — chết 2 lần (ở 344/650 và 65/650), thắng sau 210 giây, né 19 lần, ăn 12 lần.
- **Đợt 17 — cân bằng đánh nhau theo bot tự chơi (31/10, XONG, commit 65645b6)** — bot "chơi như người" ở sketches/c6bot.js (fightSmart: phản xạ / lỡ tay / ngắm lệch)
  - Lính gục rớt 1 món (fights.*.foes[].drop, ô "Gục thì rớt" ở ?editor): container ớt/sữa/đá · boong Tí Sún bánh mì, sữa, ớt · lầu sữa/đá/ớt · bến 2 đàn em sữa, bánh mì.
    Đồ ăn hồi ít lại: bánh mì +20, sữa +8.
  - Sát thương: boss đang đánh anh Đạt không còn ×2 · ĐÚNG LÚC với boss chỉ ×2 tác dụng · mọi hệ số nhân tối đa ×2 sát thương gốc (PLAYER.dmgCap) ·
    lính 45 máu, ở xa > 6 m lao tới ×1,5 (rush) · lính bị mình ném trúng thì bỏ anh Đạt lao sang mình 4 giây (PLAYER.aggro) · Tí Đô ném gạch sau 1 giây
    (giai đoạn cuối) · đứng xa Tí Đô > 7 m liền 10 giây → nó lao húc (skills.farCharge) · Tí Đô chạy 3,2 → 3,6 m/s · đánh nhau đi lùi còn 60% (PLAYER.backpedal).
  - LỖI tìm ra khi bot chơi: (1) ném bao ni lông trùm Tí Đô → nhặt → ném lại = khóa nó mãi; (2) chạm mốc giai đoạn lúc đang bị trùm thì kẹt mãi ở mốc
    (đánh không mất máu). Sửa: boss hết dính kiểu nào thì kháng kiểu đó 6 giây (ccImmune, Tí Sún 4) · đổi giai đoạn xét trước khi bị khống chế.
  - Đo (Tí Đô, đầy máu, túi như lúc vào trận): bot thường 0 lần chết (40–59 giây) · bot kém 1 lần chết (thắng sau ~3 phút) · bot ẩu 1 lần chết.
    Trận lính (container, boong): bot vẫn thắng 14–31 giây không mất máu — lính đi tới từng tên dọc lối hẹp nên bị ném hạ trước khi tới gần (do cách đặt lính).
    → ĐÃ LÀM cả 2: kiểu lính mới thugThrow "Giang hồ ném gạch" (cầm gạch, 3 giây ném 1 viên 10 máu) — mỗi trận 1 tên · đặt lại chỗ đứng: container 2 tên
    sát 2 bên cửa + tên ném gạch phía sau · boong Tí Sún chặn trước 7 m, 1 tên chặn sau 7 m, tên ném gạch bên hông · lầu chỉ huy kẹp trái phải + ném gạch phía trước.
    Đứng yên thì 3 giây là bị đánh, nhưng bot (ném trúng gần hết — bán kính trúng 0,6 m, có vệt chấm đường bay) vẫn hạ trận lính trong 7–14 giây.
    CẦN CHỦ GAME CHƠI THỬ bằng tay; nếu vẫn dễ: thu bán kính trúng đồ ném (0,6 → 0,45 m) hoặc bỏ vệt chấm đường bay ở trận sau.
- **Đợt 16 — đồ ăn, máu giữ qua các trận, nhạc đánh nhau (31/10, XONG, commit 65645b6)**
  - Đồ ăn (giữ chuột trái, đi chậm còn 35%, cạp từng miếng có tiếng fight.eat + vụn rơi, món nhỏ dần; nhả chuột / bị đánh trúng = bỏ dở, còn món;
    máu đầy thì không ăn): 🥖 bánh mì +35 / 1,2 giây / 4 miếng · 🧃 hộp sữa +15 / 0,5 giây / 2 miếng (weapons.*.eat — sửa ở ?editor; luật sim/fight.js eatTick).
  - Máu KHÔNG tự đầy mỗi trận (gs.story.hp, lưu trong bản lưu; bỏ túi lúc lên xe thì bỏ luôn). Thua → chơi lại với máu lúc vào trận, ít nhất 50 (PLAYER.retryHp).
    Máu mình hiện cả lúc đi giữa các trận. Đồ ăn rớt sẵn: container hộp sữa · boong bánh mì · lầu chỉ huy hộp sữa · bến hộp sữa — chưa nhặt thì còn nằm đó (nhặt sau được).
  - Túi: bỏ kèn bóp + trà sữa (định nghĩa vẫn giữ trong weapons, không cho vào túi) · lục túi: nước, COD, ni lông, nón, đá 1, ớt 1, bánh mì 1, sữa 1 ·
    anh Đạt nhét thêm: đá 1, ớt 1 · anh Đạt KHÔNG quăng nước nữa · gợi ý "Máu thấp — lùi ra ăn" (≤ 35 máu) · gợi ý "sắp ra đòn" giờ chỉ gói ớt.
  - Tí Đô giai đoạn cuối: bổ → dậm + bay đấm → húc 2 lần → đấm liền (dậm 1 lần / vòng 4 đòn; bỏ "dậm + giả bay đấm" khỏi vòng).
    Bot không né / không ăn: thua sau ~1 phút ở giai đoạn cuối — CẦN CHỦ GAME CHƠI THỬ độ khó.
  - Chỗ đánh nhau (ZONES.ship.battle): ẩn bảng góc trái, không nhạc ngày / đêm · nhạc: lẻn tới lúc rời lầu = music.sneak · bị bắt / nhốt / lục túi: im ·
    phá container → xuống bến + chạy ra xe = music.fight (mới, chưa gắn file → tạm music.chase) · Tí Đô = music.boss · lên xe → music.race.
  - Mã tiếng mới chờ gắn file: fight.eat, fight.eatDone, music.fight (cùng fight.foeDown, fight.nylon, race.clash của đợt 15).
- **Sửa lỗi không vào được "Tiếp tục" (31/10, commit 65645b6)**
  - Bản lưu ở đoạn đi bộ giữa các trận chương 6 (anh Đạt đi theo — toDeck … toBike): "trận rỗng" fightFollow thiếu danh sách vũng trơn → fightSlipTick
    báo lỗi mỗi khung, game đứng hình. Lỗi do Claude thêm vũng trơn (đợt 13) mà quên trận rỗng → thêm slips: [] + chặn thiếu.
  - Chương 2 bước search (vòng tròn tím vùng tìm kiếm) sập: thuộc tính vòng tròn tên this.storyZone trùng hàm storyZone (vào bản đồ riêng, game/zone.js)
    → đổi tên storyZoneRing. Đã dò cả code: không còn tên thuộc tính nào trùng tên hàm.
  - Đã thử: mọi bước của chương 1–6 → lưu → mở lại → chạy 5 khung: không còn lỗi · nút "Tiếp tục" ở màn hình chính vào game bình thường.
- **Đợt 14 — âm thanh / nhạc chương 6 (31/10, đã đẩy lên GitHub df0cc8c)**
  - Lục túi: màn đen "Kéo khóa túi, lục từng món…" 7 giây (0,7 tối dần + giữ 6,3) khớp tiếng kéo dây kéo chủ game gắn cho fight.bag (7 giây, phát lúc bấm E),
    xong mới hiện thẻ "Trong túi có gì" (việc kit có after 7) · việc kit có thẻ không phát lại fight.bag.
  - Mã nhạc mới: music.sneak (bước sneakIn) · music.boss (quayCine + quayFight; chưa gắn file → tạm music.chase) · tiếng mới progress.chapter (tên chương hiện lên,
    dùng chung mọi chương). Đã ghi docs/am-thanh.md — chờ chủ game gắn file ở thẻ 🔊.
  - Dáng anh Đạt cầm gậy trên xe (màn đua) — XONG theo phác thảo sketches/chuong6/gay/so-sanh.png, chủ game chốt: Q quật bằng tay TRÁI ra mép trái, E bằng tay PHẢI
    ra mép phải (đối xứng). Chạy thường: vác gậy trên vai trái; E thì chuyền gậy sang tay phải lúc quật. Gậy nằm dọc nắm tay, bẻ cổ tay theo cú vung; vác vai → vắt gậy ra
    sau giơ cao → vụt NGANG ra mép xe ngang vai → thu về (game/race.js DAT_POSE + raceDatPose). Trước: gậy cắm ngược, quật = rủ gậy xuống đất.
  - ĐANG BÀN: chỗ có thể thêm nhạc riêng (Claude đề xuất, chờ chọn).
- **Đợt 14 — Màn đua thêm thử thách (30/10, XONG, commit bc2a996)**. Phác họa duyệt: `sketches/chuong6/dua-xe.html`.
  - Chủ game chốt "theo đề xuất" + **xe giang hồ không hiện nút** (người chơi tự canh), giữ nút bấm nhanh ở cửa xe / dây phơi / bốc đầu / phanh gấp.
  - **Xe giang hồ áp sát** (sự cố `brawlers`, n = 1 / 2): lên ngang hông, đứa ngồi sau lóe đỏ giơ ống tuýp 0,8 giây rồi phang (trúng: xe chao, còn 80% tốc, không tính té).
    Anh Đạt cầm gậy: **Q quật trái · E quật phải**; 2 cú văng, quật đúng lúc nó lóe đỏ = văng luôn (đòn hủy); hụt chờ 0,8 giây. Bị quật văng vào lề / xe cộ thì té;
    xe cộ chắn làn thì nó tụt lại chờ (không tự té). Dòng nhắc phím ở đáy màn hình lúc có xe áp sát. Đặt: KCN 1 xe · quốc lộ 2 lần 2 xe · xóm 1 · đê 1.
  - **Tàu hỏa** (KCN, `train`): hết ga (~126 km/h) thì vượt kịp sát mũi tàu, chậm hơn ~10% là bị chắn (bán tải cũng phải đứng chờ); tông tàu = té, dội lại trước ray.
  - **Cửa xe bật mở** (`door`, nút A / D — chọn bên sao cho phía lách tới trống xe) · **xe tải rớt 5 thùng hàng** chừa 1 làn (`cargo`) · **dây phơi** (`line`, Space cúi; bờ kênh) ·
    **hàng xe chờ cầu + barie hạ dần** (`queue`, trước cầu cất) · thêm thùng phuy ở đê.
  - **Cầu cất**: phải **bốc đầu** (Space khi còn ≤ 0,45 giây tới mép; sớm = lỡ nhịp; không bấm → hụt mép rớt sông). **Đáp xuống → PHANH GẤP** (Space trong 0,8 giây,
    khóa bánh trượt + khói) trước rào đường cụt; trễ → tông rào, chơi lại đoạn cầu. Đoạn cầu cất rút còn 330 m (cuối là rào + container + biển ĐƯỜNG CỤT). Bỏ tự phanh ở cuối.
  - Luật thuần ở sim/race.js (BRAWL, BOOST, SKID, TRAIN, brawlTarget / brawlHit / boostResult / skidDist / trainBlocks) · tiếng mới race.bat / gangHit / train / door / cargo / boost / skid.
  - Sửa kèm: vào màn đua cất thẻ "Trong túi có gì" (trước đó thẻ lớn ẩn vẫn ăn mất lần bấm E đầu tiên) · gập người ngồi trên xe không cộng dồn độ cao (bendSeated).
  - Còn: chủ game chạy thật cả màn (độ khó, nhịp các nút bấm, chỗ đặt sự cố — sửa ở ?editor 📖 → 🏍️ Màn đua).
- **Đợt 15 — Nhận việc cốt truyện + hết chương 6 (30/10, XONG, commit bc2a996)**
  - Chủ game chốt: **chương 2–6 người chơi tự tới chỗ giao việc bấm E "❗ Nhận việc"** mới vào chương (không có nút trong điện thoại) — chưa nhận thì vẫn chạy đơn;
    **chương 1 giữ tự động** (hướng dẫn chơi) · **chương 5 vào chương lúc gặp Tí Sún ở gầm cầu** (trước đây tên chương hiện ở bước 27).
  - Điều kiện mới `accept` { place (địa điểm / spot:…) | who (người lạ), from, to } (sim/story.js acceptOpen) · nút E ở interactions/nearby.js
    (ngoài giờ: "quay lại lúc …", đang chạy đơn: "giao xong đơn rồi mới nhận") · mục tiêu ❗ + mũi tên + dấu ! trên bản đồ.
  - Chỗ nhận: c2 Dịch vụ 4 (sau 17:30) · c3 gặp chị Linh ở quán trà (từ 8h; bỏ hạn 9h trước khi nhận — nhận sau 9h thì hạn chở chị tới trường dời sang 9h hôm sau)
    · c4 Sân bay 16:30–18:00 (bỏ hạn 18h ở bước lấy tranh) · c5 gầm cầu sắt 20–24h · c6 đồn công an.
  - Hết chương cuối: thẻ "⏳ Hết phần cốt truyện hiện có — chờ hồi tiếp theo" + thông báo, cốt truyện xong → chạy đơn bình thường.
  - validate: chương (trừ chương đầu) có tên chương mà thiếu bước "Nhận việc" trước đó → cảnh báo · ?editor: điều kiện "❗ Nhận việc" (chỗ nhận + khung giờ).

### 🔧 Chương 4–5 sửa đợt 2 (24/10 tối — XONG, CHƯA commit)
- 🛵 Chạy đơn trong lúc chờ giờ: ô mới "Cho chạy đơn trong lúc chờ" (step.orders) — bật cho c4 sleep2 / wait8 / mingle / waitOpen, c5 waitMeet / addr / goMeet / waitNight.
  Hết bước chờ mà đang chạy đơn → cốt truyện đứng chờ (sim/story.js orderGate), nhắc mỗi 30 giây "Giao xong đơn đang chạy rồi quay lại", đơn mời chưa nhận thì bỏ.
- 📷 Máy ảnh 10 ô (PHOTO_SLOTS).
- Tích Tắc: ảnh tin cốt truyện chụp sẵn lúc đăng (story.ttShots, lưu cùng bản lưu; chụp hụt thì thử lại mỗi giây) — trước bị 😎 vì Tí Sún đã đi trước khi ảnh chụp (lỗi của Claude đợt trước).
  Tin cốt truyện nằm thứ 6 (lướt 5 tin mới tới). Tí Sún đi sau khi xem tin 2 giây.
- Dấu ! trên đầu Tí Sún tới lúc bấm E "Hỏi chuyện mua xe" (bước ask).
- Bong bóng thoại chia trang bằng [tiếp] (bấm E qua; câu tự tắt thì trang sau tự hiện). Đã chia: chị Linh nhờ hoa/bánh, chị Nhi đưa thiệp, anh Đại câu 2,
  chú Tư nhờ chở thuốc, Dượng Hai chỉ chú Tư, + trang dài trong thoại Dì Hai / Dượng Hai / anh tờ rơi. validate cảnh báo đoạn > 100 chữ.
- Chú Tư: người chơi kể đầu đuôi (3 câu) → chú đáp, thử bằng cuốc chở thuốc bà Năm → giao xong mới vô nhóm.
- Đọc tin nhóm xong → chú Tư hẹn ra Công viên 29/8 khu B (📍 trong tin) → gặp chú Tư + Hùng + chị Mai (dấu !) → E "Bàn kế hoạch" → mới mở bày trận.
  Bày trận: Đặt lại / bấm ngã tư dùng được cả lúc Tí Sún đang chạy thử (trước bị bỏ qua).

### 🔧 Chương 5 sửa theo góp ý (24/10 — XONG, CHƯA commit; phác họa bày trận duyệt: sketches/bay-tran/sketch.png)
- Không khung vàng từ chương 2 trở đi (gỡ c2 chuHaiMsg + 8 bước c5). Ghi nhớ đã lưu: chỉ chương 1 dạy chơi mới có guide.
- Tí Sún: lúc lướt Tích Tắc đứng khoe xe trước Cà Phê Võng Ven Kênh (chỉ để chụp ảnh tin), xem tin xong thì đi mất (seeBike remove).
  Chờ 20h (không mũi tên) → 20h nhắn "Chỗ này nè…" kèm 📍 Gầm cầu sắt ven kênh → bấm 📍 mới có đường → tới sớm thì chờ → 21h Tí Sún + 2 đàn em
  xuất hiện (dấu ! trên đầu Tí Sún). 2 đàn em dời lên vỉa hè (trước: đàn em 2 đứng giữa lòng đường).
- Mới: 📍 Chỗ hẹn theo tọa độ (story.json spots, mã 'spot:<mã>') — gửi kèm tin nhắn, mũi tên, điều kiện "Đã bấm 📍" (?editor: Danh bạ · người nói → 📍 Chỗ hẹn).
- Lỗi bộ chạy (bay lên trời): người lạ "đứng đúng tọa độ" bị gán độ cao của NGƯỜI CHƠI mỗi khung hình → người chơi lên cầu thì cả đám nhấc theo
  (chương 4 cũng dính). Sửa: đứng yên giữ chỗ đứng, đi lại bám mặt đất / mặt cầu dưới chân (game/story.js storyActorsTick).
- Tin nhóm "Hội nhóm shipper" hiện sau khi chữ tên chương tắt (5,5 / 7 / 8,5 / 10 giây).
- Bày trận 3 màn vẽ tự do, khó dần (ambush.rounds: lưới 4×3 đặt 1 chốt → 5×4 đặt 2 → 6×5 đặt 3, đoạn đường đứt ✕, lối thoát 🚪);
  thắng màn mới qua màn sau (nhớ màn đang chơi: story.ambushRound), "Màn x/3" + chấm tiến độ. ?editor sửa từng màn + tự đếm lời giải
  (sim/ambush.js roundDef / roundNb). Cảnh vây đêm: anh em đứng ở ngã tư thật cố định (ambushCrew.nodes), không theo màn vẽ.

### 📖 Chương 5 "Hội nhóm shipper" (19/10 — XONG bản đầu, đã đẩy lên GitHub d05cbe2; lời thoại nháp, chủ game tự sửa ở ?editor)
- Cả chương đã duyệt (19/10): 4 giờ sáng ngủ dậy → chị Linh hỏi anh Đạt → gọi không được → nhiệm vụ "Lướt Tích Tắc" thấy Tí Sún khoe xe anh Đạt →
  nhắn tin hỏi mua (chốt 20 triệu, hẹn 21h gầm cầu sắt ven kênh) → gặp mặt nó đòi 100 triệu, đàn em nhận ra người chơi (hẻm chương 4), dọa, đuổi về →
  Tí Sún chặn tin nhắn → Dượng Hai chỉ chú Tư xe ôm ở bến xe → thử thách chở thuốc cho bà Năm (chấm điểm thật, cần ≥ 4★) → vào nhóm "Hội nhóm shipper"
  (hiện tên chương), anh em góp ý → mini game 🗺️ Bày trận (3 chốt, chú Tư giữ sẵn 2 chốt, có đúng 2 lời giải) → đêm: anh em đứng chốt, bóp còi,
  Tí Sún lao vào đường cụt ngập, chết máy (quay chậm) → người chơi lội Cub tới, anh em vây, Tí Sún bỏ xe chạy bộ → chú Tư nói đùa → đẩy xe ra →
  xe dựng ở tiệm trà, chị Linh mở cốp: điện thoại anh Đạt (hết pin) + chìa khóa "Kho 7 – Bến cảng" → hết chương.
- Tên "Tí Sún" là tạm (chủ game đổi sau, sẽ gặp lại). Nước ngập là "cách 2": chỉ vẽ trên máy người chơi này (đạo cụ water), không ngập thật cả thành phố.
- Nhóm "Hội nhóm shipper" là nhóm chat CỐT TRUYỆN (danh bạ story.json, group: true) — khác tin nhóm tài xế GROUP_CHAT_ON (vẫn tắt).
- Mới trong bộ chạy + ?editor (thẻ Cốt truyện): việc 📱 Tin Tích Tắc (ttPost) · ⛔ Chặn (block) · 🗺️ Bày trận (ambush, sim/ambush.js + ui/ambush.js; editor tự đếm
  số lời giải) · 🛵 Anh em đứng chốt (ambushCrew) · "Làm sau … giây" cho mọi việc · mời đơn 📦 chở hàng (kind parcel: lấy ở, món, giao tới, chấm điểm thật,
  cần ít nhất … sao, câu khi chưa đủ sao) · tin nhắn nhóm có tên người gửi / dòng hệ thống · rời cảnh "bỏ xe chạy bộ" · người lạ đứng đúng tọa độ có xe
  đi kèm (chỗ dựng + đầu xe) · đạo cụ 🌊 nước ngập / 🏍️ mô tô dựng · lộ trình chạy trốn "chết máy giữa nước" · điều kiện: đã lướt tới tin Tích Tắc /
  đi xa khỏi người lạ / đã bày chốt đúng · hướng dẫn "Mở app …" · danh bạ: ô "Nhóm chat". validate.js kiểm tra hết (bày trận không lời giải → lỗi).
- Đã thử trong trình duyệt cả chương (tin Tích Tắc có ảnh thật, nhắn tin, gặp mặt, chặn, đơn thuốc đủ / thiếu sao, nhóm chat, bày trận, cảnh đêm, vây, hết chương).
  Sửa khi thử: nước ban đêm sáng hơn · hết cảnh đêm người chơi ngồi sẵn trên Cub quay về phía Tí Sún (endRide) · màn đen chỉ dọn đạo cụ có lúc bắt đầu tối
  (không xóa nhầm xe anh Đạt ở bước sau) · 😈 đứng lại chỗ dừng sau khi chạy thử · câu báo thiếu sao không dùng ngoặc kép.
- Sửa 20/10 (đã đẩy lên GitHub 9c29e28; chủ game báo chương 4 lấy tranh mà túi còn hũ chao + tàu hũ của chương 1 — do cheat "Nhảy tới bước" không dọn túi):
  hết chương dọn túi hàng cốt truyện (finishChapter) · xếp hàng chỉ giữ gói chương này đã cho xếp ở bước trước (sim/story.js carryAt — bản lưu bị sót tự hết) ·
  cheat "Nhảy tới bước" đặt túi đúng như chơi tới bước đó (vd giữa đoạn chở hoa thì có sẵn bó hoa).
- Còn để ý: mở lại game giữa đoạn lội nước / vây thì nước + xe vây không vẽ lại (đạo cụ chỉ có lúc vào bước) — chủ game thấy cần thì làm.
- Chơi nhiều người: cốt truyện của riêng từng người (Tí Sún, nước, anh em chốt chỉ máy mình vẽ); tiền / sao đơn thuốc đi qua OrderManager như đơn thường.

### 🧭 Sửa sau chương 4 + bảng mục tiêu mới (18/10 — XONG, đã đẩy lên GitHub 7c0f470; phác họa duyệt: sketches/hud-muc-tieu/hud-sketch2.jpg)
- Chỉ đường: bước cốt truyện không có chỗ đến (vd "Đi ngủ") mà người chơi tự bấm 📍 Chỉ đường trên bản đồ → chỉ tới chỗ đó (trước bị nuốt, navigation.js currentTarget).
- Màn hình: bỏ bảng mục tiêu cũ dưới bảng giờ/tiền. **Thanh giữa trên** (mũi tên + "Đi đến …" + khoảng cách) CHỈ hiện khi bước cốt truyện có chỗ đến;
  chữ mẫu `goal.goTo` ("Đi đến {place}") ở Chữ & hội thoại, từng bước muốn ghi khác: thẻ 📖 → "Người chơi thấy gì" → "＋ Chữ thanh 'Đi đến …' riêng" (st.goTo).
  **Góc phải "📋 Mục tiêu"** = danh sách: ⭐ mục tiêu cốt truyện (vàng) · 📦 đơn · 🧭 tự chỉ đường · ⚠️/😴/🚌… rồi tới mục tiêu hôm nay.
  Chạy đơn / tự chỉ đường: không có mũi tên giữa trên, chỉ còn đường trên bản đồ tròn + dòng "Rẽ phải sau …" (chủ game chốt).
- Chị Nhi vào danh bạ, đưa thiệp xong nhắn 3 địa chỉ (anh Đại, em Minh, Lan Anh — bấm vào là chỉ đường).
- Khung vàng hướng dẫn xếp túi: ô "Hướng dẫn xếp túi (khung vàng)" trong việc nói chuyện (talk.guide); chỉ chương 1 bật. Tắt = xếp như đơn thường.
- Đứng game sau khi nói với anh Đại (lỗi của Claude: khóa đứng yên cả khi bước sau chờ người khác) → đã sửa. Giờ người chơi nói trước 1 câu
  ("chị Linh gửi thiệp mời…") rồi anh Đại / em Minh / Lan Anh mới trả lời (story.c4.player.toDai / toMinh / toLan — sửa được).

### 🔧 Chương 4 sửa thêm (18/10 chiều — XONG, đã đẩy lên GitHub 7ab35e3)
- Nhạc bị rượt to hơn: bước cốt truyện có nhạc riêng (dí cướp, bị rượt) → tiếng lặp (máy xe, mưa, phố) hạ còn 40% (audio.js loopBus + setLoopDuck). File music.flee vốn đã to hơn nhạc menu (−10,5 vs −13,4 LUFS).
- Thùng rác thứ 4 (bin4, [-35.4, -181.5]) sát tụi giang hồ + bước mới "hideBin": tới cuối hẻm → mục tiêu "Núp vào thùng rác gần đó để nghe lén" (mũi tên + dấu ! trên thùng),
  núp rồi thoại nghe lén mới bắt đầu. Điều kiện mới "🗑️ Đang núp sau thùng rác" (until hidden), mũi tên / dấu chỉ vào đạo cụ (target "prop:<mã>", mark.prop) — có ở ?editor.
- Lấy bánh: bó hoa còn nằm sẵn đúng ô cũ trong túi (khóa, không dời), chỉ xếp thêm bánh; giao chị Linh cả hai (packing.js preset, story.carrySlots).
- 8h15 chị Linh nhờ (mingle until.from 8.25).
- Lỗi của Claude từ 23ab10c: chị Nhi nhận tranh chỉ bỏ tranh A → tranh B nằm mãi trong túi. Đã sửa: bỏ hết tranh đã chở.

### 🧪 Chơi thử chương 1 → 4 (18/10) — ĐÃ SỬA 19/10 theo đề xuất, đã đẩy lên GitHub d05cbe2 (chủ game duyệt "theo đề xuất hết")
- Đã sửa:
  - Đơn cốt truyện (forced): không tính trễ, giao được là 5★; thông báo / thẻ đơn ghi "không giới hạn giờ"; thẻ đơn giao đồ ăn ghi "🎓 Đơn giao thử".
  - Bị rượt: chạy được bất kể thể lực, chạy không tốn thêm thể lực (game.js walker phys + drain).
  - Xe bị giữ ở ĐỒN mà thiếu tiền: lấy được xe khác trong hầm ("Lấy … ra chạy (xe kia để lại đồn, chuộc sau)"), xe kia vào gs.impound;
    chuộc ở đồn (phí + phạt nguội) → xe về hầm. Bãi giữ xe thường không đổi (vẫn lấy hết tiền đang có rồi trả xe).
  - Kiệt sức lúc bước đang chạy / 12 bước tới có khung giờ / hạn giờ / onlyBefore-After → chỉ nằm energy.collapse.storyHours (2 giờ, sửa ở ⚖️ Cân bằng);
    cảnh báo "Thể lực / Tinh thần sắp cạn" khi < 15.
  - Tiền nhà: việc mới 💵 "Nhận tiền" (pay) — chị Linh trả: c3 arrive 50k · c4 nhiTake 150k · thanksOk 60k / thanksLate 40k · arriveTra 40k (sửa ở ?editor).
  - Chữ: bảo vệ 3 câu đáp riêng (guard.a1/a2, câu láo giữ guard.a) · c3.call.a1/a2 có chữ · "Phần cơm chay Dượng Hai" · GripBike · "2 bức" ·
    "Bấm Gắn vào" · 🔥 Nóng · "5h chiều qua sân bay…" · tin chị Nhi có 3 nút 📍 (traiCay, nhasach, dichvu3) ·
    thẻ điều kiện câu thoại [day] [night] [late] [damaged] (content/index.js COND_TAGS): ban đêm không than nắng, không chê "trễ / hư" khi không trễ / hư ·
    việc mới "Đổi tên hiển thị" (rename): anh Đạt tự giới thiệu → bong bóng ghi "Anh Đạt" (gs.story.names) ·
    chị bán hoa (people hoaBan, dáng girl) đứng cạnh cửa chợ, nói thay cô bán cá (talk.who — ô "Người nói thay NPC" trong thẻ Nói chuyện).
  - Giao diện: chương / bước chặn đơn thì không nhắc "Bật nhận đơn" · thanh "Đi đến …" tắt khi cách < 3 đơn vị (~30 m) · dấu trên đạo cụ cùng cỡ ·
    nút E: "Lên phòng" và "Lấy xe … ra chạy" cái nào gần hơn thì được (bằng nhau → Lên phòng) · xe đạp: câu nhắc đậu xe riêng (chỉ nói chuyện trộm).
  - Cốt truyện: diveThoi 2 câu tự tắt (câu 2 sau 3 giây), không giữ chờ E · chỗ làm lại khi bị phát hiện → vỉa hè [-7.4, -168] ·
    "nói / phát tiếng sau … giây" đếm theo vòng lặp game (storyAfter) như cảnh phim, không dùng setTimeout.
- Chủ game chốt 19/10:
  - Tiền chị Linh trả trong cốt truyện (việc 💵 Nhận tiền): GIỮ. Tiền thưởng cốt truyện không tính vào cân bằng kinh tế — không cần đo bằng npm run sim.
  - Nhiệm vụ ví anh Minh: để nguyên (ngẫu nhiên khi chở khách, vẫn ẩn khỏi danh sách mục tiêu).
  - Nhiệm vụ phụ (dấu ! ? xanh dương, kiếm thêm tiền / đồ — khác chính tuyến dấu vàng): HOÃN, tập trung làm xong cốt truyện trước.
    Đã phác cách làm: dùng chung bộ chạy bước của cốt truyện, chạy song song, tiến độ riêng từng người, phần thưởng ghi trong dữ liệu (máy chủ kiểm tra được).
- Ghi chú cũ (để đối chiếu):
- Quan trọng: 2 đơn hướng dẫn chương 1 vẫn tính trễ hạn (2★, 3★ → sao 4.58 ngay ngày đầu) dù thẻ đơn ghi "không hết hạn"; thông báo nhận đơn lại ghi "Hạn: 56 phút".
- Quan trọng: đoạn bị rượt rơi vào cuối ngày → thể lực thấp (<8 không chạy được Shift, <15 đi chậm) → gần như chắc chắn bị tóm. Đề xuất: lúc bị rượt cho chạy bất kể thể lực (hoặc hồi thể lực).
- Quan trọng: xe hãng bị cẩu mà không đủ tiền chuộc → không lấy được xe đạp cũ trong hầm (lấy xe hầm đòi xe đang dùng dựng trong hầm) → không có xe đi sân bay.
- Quan trọng: tinh thần về 0 trong chương (thức khuya) → nằm 6 tiếng → lỡ mốc giờ (khai mạc 10h dời sang hôm sau).
- Tiền nhà tăng mỗi kỳ (balance rentStep 200: 200k → 400k → 600k) trong khi chương 3/4 chặn đơn thường; chạy đơn cả sáng ngày 5 thì vẫn đủ 400k.
- Thoại / chữ: chú bảo vệ (c2 guardAsk) 3 câu chọn dùng chung 1 câu đáp "…Nói chuyện bố láo thế?" · story.c3.call.a2 trống (bong bóng anh Đạt rỗng) ·
  "Phần cơm chay Chú Hai" (goods.json, nên là Dượng Hai) · app Xe "Xe GoShip cấp khi vào hãng" · tin Dì Hai "GribBike" ≠ nút "GripBike" ·
  chị nhân viên sân bay "3 bức" (giờ 2 bức) · tin chị Nhi "bấm vô là chỉ đường 👇" nhưng loc rỗng (không có nút 📍) · thẻ đơn giao bún ghi "Cuốc chở thử" ·
  hướng dẫn "Bấm Mặc" nhưng nút là "Gắn vào" · pack.help thiếu 🔥 trước "Nóng" · goal sleep1 "Chiều mai 5h" khi đã qua ngày · người đi đường nói "Trời nắng quá" lúc 20h ·
  lời khách "đồ còn hư" khi hàng 100% · anh Đạt tự giới thiệu rồi tên bong bóng vẫn "Người đàn ông chạy xe moto" · người đưa hoa ở chợ là "Cô Tư bán cá".
- Giao diện: trong chương, bước không có mục tiêu thì góc phải hiện "• Bấm Tab → Bật nhận đơn" (dù đang chặn đơn) · nhiệm vụ phụ trả ví không hiện trong danh sách ·
  thanh "Đi đến …" vẫn hiện khi đã đứng tại chỗ (10–20 m) · dấu ! trên thùng rác đã thu nhỏ · E "Lên phòng" bị "Lấy xe đạp cũ ra chạy" giành khi đứng sát xe để dành ·
  nhắc phạt đậu xe hiện cả khi đi xe đạp (luật xe đạp không phạt).
- Cốt truyện: câu chờ E ở bước diveThoi ("Xong rồi, đi về thôi") treo suốt đoạn bám theo, chiếm nút E (phải bấm qua mới núp được) ·
  chỗ làm lại khi bị phát hiện [-3, -176] nằm giữa đường (xe bóp còi) · bong bóng "sau … giây" tính giờ thật, cảnh phim tính giờ game.

### 🗑️ Chương 4: ghé Triangle K · núp thùng rác · bị rượt phải lên xe (18/10 — XONG, đã đẩy lên GitHub 7c0f470; phác họa duyệt: sketches/trianglek/storyboard.png)
- Đường về: "Ghé Triangle K mua chai nước" (dichvu1_5, khối 5,1 lô f8, đối diện hẻm) → tới cửa (không bắt mua) → 🎬 cảnh phim ngang tầm mắt (máy quay đặt cố định trước cửa tiệm, cao 1,6 m —
  không dùng "mắt người chơi" vì cây ngay trước cửa che khuất) → anh tờ rơi + cậu SV nói qua lại 5 câu (3 câu cũ dời từ lúc bám theo + 2 câu mới) → "Hỏi nhiều quá… Đi lẹ đi!" → tắt cảnh phim, 2 người đi vô hẻm luôn.
  Chỗ đứng nói chuyện dời xuống [-7.6, -173.6] (cây ở miệng hẻm che), thêm làm điểm đầu lộ trình bám theo.
- Thùng rác (đạo cụ bin) chặn đường thật (lưới va chạm, SpatialGrid.remove khi dọn) · đứng sát bấm E "Núp sau thùng rác" → ngồi thụp (Walker.crouch), người kia ngoái lại không thấy,
  E / bấm đi → đứng dậy. Editor: ô "Núp được (E)" của thùng rác.
- Bị rượt: "Chỉ thoát bằng xe" (bikeOnly) — lên xe thì bọn kia đuối (80% tốc độ), xe chạy được 45 (quãng đường) thì biến mất (tính quãng xe chạy vì xe đạp chỉ nhanh ngang người chạy bộ).
  "Bị tóm = thua" (fail): màn "Bị tụi nó tóm rồi…" + nút ↻ Chơi lại (E / Enter cũng được) → chơi lại từ lúc vấp lon, xe để nguyên chỗ đậu. Mục tiêu bước này chỉ tới xe.
- Nhạc mới music.flee (bước trip + flee), chưa gắn file → tạm phát music.chase (MUSIC_FALLBACK trong soundSpec.js). Tiếng mới city.caught (màn thua).
- Bong bóng cốt truyện đè nhau (2 người đứng sát) → câu cũ tự đẩy lên trên câu mới (ui/bubbles.js) — có tác dụng cho mọi cảnh.

### 🖼️ Chương 4 "Bức tranh dang dở" (17/10 — XONG, đã đẩy lên GitHub 23ab10c; chủ game tự sửa lời thoại trong ?editor)
- Luồng (story.json c4, 51 bước): chiều tối chị Linh nhắn (sáng mốt khai mạc, chiều mai 5h qua sân bay) → ngủ → 17h Sân bay: tên chương + xếp 3 bức tranh dễ vỡ
  (trễ 18h → quay lại hôm sau) → trường: chị Nhi nhận tranh, anh Hoàng chê (chọn 3 câu) → ⬛ "2 tiếng sau…" (tua giờ thật như ngủ) → chị Nhi đưa thiệp →
  anh Đại (sạp Trái Cây Ba Miền, NPC địa điểm) → em Minh (đứng trước Nhà Sách) → Lan Anh (trước tiệm thú cưng) → về trọ ngang khối 4,1: anh phát tờ rơi dắt
  cậu sinh viên (dáng người lạ mới "student": áo thun, quần jean, balo) vào hẻm → 🕵️ bám theo lén → nghe lỏm đại ca ("thằng đó dạo này đánh hơi tụi mình… mai dọn cho gọn") → vấp lon, 🏃 2 đàn em rượt (người chơi TỰ chạy, không cảnh phim — chủ game chốt 17/10; bị tóm → làm lại từ chỗ núp; thoát = lên xe chạy / bỏ xa) → chạy về trọ →
  nhắn anh Đạt (3 câu) → "Hẹn em ngày mai :)" → ngủ → 8h triển lãm trong sân trường (giá tranh, khách, người quen nói "idle"; anh Đại câu 2 kể xe hơi đen) →
  8h30 chị Linh nhờ lấy hoa (Chợ Hòa Bình) + bánh (Tiệm Bánh Hạnh Phúc) trước 9h50 (kịp / trễ = 2 câu khác nhau, không thua) → 10h 🎬 khai mạc →
  ⬛ "30 phút trước…" → 🎬 anh Đạt (bó hoa buộc trên đuôi xe — chase.carry "bouquet") chạy lên trường bị 3 ô tô đen ép (📱 Linh đang gọi…) → ⬛ "Gần trưa…" (tua tới 11h) → chở chị Linh về (dọc đường gọi anh Đạt:
  thuê bao) → tiệm trà → nhắn anh Đạt (3 câu) → không ai đọc ("Đã gửi") → hết chương.
- Hẻm mới khối 4,1: kiểu `snake` (ngoằn ngoèo ~99 m, cụt, hẻm đi bộ 2 m, nhà mặt phố mỏng 5 m), miệng hẻm quay ra đường dọc x ≈ 0; Lẩu Dê Bảy Hiền dời lô f14 (sát miệng hẻm).
- Việc mới (có ở ?editor): 🕵️ Bám theo lén (sneak + điều kiện sneaked) · 🏃 Bị rượt (pursue + điều kiện escaped: chạy theo dấu chân người chơi) · ⬛ Màn đen tua giờ (fade.skip / skipTo, dọn đạo cụ chọn lẻ) · 🚧 Giữ vùng vắng xe (traffic) ·
  Cảnh phim: người chơi tự chạy bộ (playerRun, runSpeed, runDelay, bikeAt) · Người lạ đứng đúng tọa độ (spot "at") · câu "idle" nhiều câu · bước chỉ chạy trước / từ giờ
  (onlyBefore / onlyAfter) · bong bóng / tiếng "sau … giây" (after) · đạo cụ giá vẽ / thùng rác / lon. App Tin nhắn: "Đã gửi" dưới tin cuối của mình (cách A, đã duyệt phác họa).
- Dáng người lạ "jetjet" giờ cố định theo người (không đổi theo ngày) — anh phát tờ rơi chương 1 gặp lại vẫn y vậy (tên cướp chương 3 cũng đổi mặt theo).
- Âm thanh mới chờ gắn file: city.applause, city.canKick, city.sneakCaught, city.caught, music.flee.
- Sửa 17/10 tối: ô "Giao gói hàng" trong ?editor chọn được nhiều gói (trước chỉ 1 → giao 3 bức tranh hiện thành "Hũ chao" — lỗi hiển thị editor, game vẫn đúng).
- Còn để ý: lấy hoa + bánh 8h30 → 9h50 ≈ 80 giây thật, đường đi ~530 đơn vị — xe máy kịp, xe đạp dễ trễ (trễ chỉ đổi câu thoại). Bám theo lén núp kỹ ~85 giây.

### 🤼 Chương 3 — cuối chương: bắt cướp → công an → làm quen anh Đạt (17/10 — XONG, đã đẩy lên GitHub 247f977; phác họa duyệt: sketches/canh-bat-cuop/storyboard.jpg)
- Chủ game chốt: cách 1 (anh Đạt vật ngã) + nút E · công an kiểu gọn (xe tới → màn đen "Ít phút sau…") · không cần nút lưu danh bạ, chỉ tự nhắn qua
  (chữ tin nhắn chủ game sửa sau — khóa story.c3.dat.m1) · không cài câu móc · đổi tên "Người đàn ông chạy xe moto" → **Đạt** trong sơ đồ quan hệ (giữ tên cũ).
- Luồng (story.json chương 3, sau bigChase): arrive2 (tới gần tên cướp) → catch (tên cướp vùng chạy về phía người chơi, nút "E — Chặn lại!" 2 giây;
  bấm kịp: dang tay chặn · trễ: nó lách qua; anh Đạt vẫn quật xuống — quay chậm, ghì nằm sấp) → callPolice (chọn 3 câu) → callAns → call113 (điện thoại lên tai)
  → police (xe CẢNH SÁT hú còi `city.siren` chạy tới góc ngã tư, 2 anh công an đi tới tên cướp) → copSay → later (màn đen; dọn tên cướp + đạo cụ, anh Đạt đứng
  dậy trước mặt) → helmetOff → hi (vẫy tay) → who / whoAns → realize / realizeAns → name ("Anh tên Đạt…") → rideOff (đội nón, lên xe, nẹt pô, chạy đúng làn phải)
  → datMsg (tin nhắn từ "Anh Đạt" — danh bạ mã `man`, 3 câu trả lời) → done (hết chương 3).
- Việc mới (dùng lại được, có ở ?editor): 🤼 Vật ngã (tackle) + điều kiện "Vật ngã xong" (tackled) · ⬛ Màn đen (fade) · Đội nón lại (helmetOn) · Vẫy tay (wave)
  · Lên xe chạy đi (rideOff) · Người chơi gọi điện (phoneCall) · đạo cụ 🚓 xe công an (prop police: cops, copsTo; bong bóng "Ai nói" → prop:<mã>).
  Từ lúc vật ngã tới lúc anh Đạt chạy đi: giữ vùng 55 m quanh đó không có xe NPC (traffic.holdNear kiểu vùng) — chỉ máy mình.
- Xe anh Đạt (supersport) làm lại: vỏ "nặn" thon (models.js loftGeo), đèn đôi xếch, kính chắn gió, gương trên đầu xe, mảng xanh kiểu Ninja, mâm 3 chấu kép
  (so sánh: sketches/xe-dat/so-sanh.jpg). Dùng chung chương 2 + 3, chỗ ngồi / tay lái giữ nguyên.
- Âm thanh mới CHỜ gắn file: `city.siren` (còi hú — tạm tiếng tổng hợp), `city.tackle` (vật ngã), `city.qte` (nút bấm hiện).
- Còn để ý: dáng ghì / quỳ đặt bằng tay (không có hoạt cảnh mẫu) — thấy cứng thì chỉnh ở game/scene.js tackleTick.
- Còn để ý: xe NPC ở khu bến cảng vẫn chạy (để 2 xe có cái mà né) nên đôi khi chắn ống kính; mở lại game giữa cảnh phim → bỏ qua cảnh, anh mô tô + tên cướp đặt ở cuối đường.

### 🗣️ Xưng hô "anh/chị" theo giới tính người chơi (16/10 — XONG)
- Ô Tự xưng / Gọi là trên dây trong ?relationship gõ `anh/chị` (hoặc `chị/anh`) → người chơi nam thành "anh", nữ thành "chị".
  Dùng cho: NPC gọi người chơi (Gọi là) + người chơi tự xưng (Tự xưng). sim/people.js isAnhChi / anhChiOf, data/relations.js voiceOfChar.
- ✅ Kiểm tra: ô có `{…}` → lỗi; "anh/chị" trên dây giữa 2 NPC hoặc ở ô nói về NPC → cảnh báo.
- Dây Người chơi ↔ Em Minh: đã điền anh/chị vào 2 ô trống (người chơi tự xưng, Em Minh gọi người chơi).

### 👵 Tuổi + vóc dáng cho ngoại hình (16/10 — XONG, chờ chủ game xem)
- Ô mới ở `?editor` → Địa điểm & NPC (NPC đứng ở cửa) và `?relationship` → 👕 Ngoại hình (nhân vật có ngoại hình riêng):
  - **Vóc dáng**: Vừa · Gầy · Đầy đặn · Mập (`build`: thin/chubby/fat) — nở ngang thân + tay chân, đầu giữ nguyên; người mập tay dang ra hơn.
  - **Tuổi**: Bình thường · Lớn tuổi (~60, lưng trên hơi cong, đầu đưa ra trước) · Cao tuổi (còng hơn) (`age`: old/elder). Không chống gậy.
  - Danh sách: `sim/people.js` LOOK_AGES / LOOK_BUILDS · hình: `world/person.js` (BUILD_W, bend) + `world/models.js` (AGE_BEND, AGE_HUNCH) · kiểm: validate.js.
- Dì Hai + Dượng Hai: `age: old`, tóc bạc #8d8d8d; Dì Hai đổi tóc mái bằng → búi. Chủ game đổi lại được trong ?editor.
- Lưu ý: hồ sơ trong sơ đồ quan hệ vẫn ghi Dì Hai 55 tuổi, Dượng Hai 58 tuổi → chủ game sửa thành 60+ nếu muốn khớp.
- Không có ở màn tạo nhân vật của người chơi (chủ game chọn chỉ làm trong công cụ).
- Luật ngoại hình (16/10, chủ game chốt): nhân vật gắn NPC địa điểm → game LUÔN dùng hình NPC (places.json), kể cả khi ra cảnh cốt truyện / lên xe;
  ngoại hình riêng chỉ dùng cho nhân vật không gắn địa điểm (vd người đàn ông chạy moto). game.js storyActorLook + storyHelmetLook.

### 🧪 Chơi thử chương 1 như người chơi (16/10) — đã sửa theo ý chủ game
- **Từ nay mọi lời thoại cốt truyện là bong bóng** (chủ game chốt): nói chuyện ở địa điểm (talk), việc "say", câu "nhắn mẹ chưa?" →
  bong bóng trên đầu NPC (game.storyConverse: bấm E "Nghe tiếp" qua câu, câu "ok" = người chơi đáp; đứng yên + camera xích lại; dấu !/? ẩn khi đang nói).
  CÒN dạng bảng (là menu chọn, không phải lời thoại): mua bán, trả tiền nhà, CSGT phạt, hãng… — hỏi chủ game nếu muốn đổi.
- Đã sửa: ô phím trang giới thiệu đọc được + mục 🎮 Điều khiển (menu chính + Esc) · khoảng cách mục tiêu theo đường đi thật, dưới 1 km ghi mét
  · bảng "Mục tiêu hôm nay" không lặp mục tiêu cốt truyện · biển trạm xe buýt / bảng tên NPC mờ khi camera sát hoặc chắn trước người chơi
  · thông báo tối đa 2 cái một lúc (còn lại xếp hàng), màn ≤ 1100px lên giữa phía trên · màn tạo nhân vật: hàng nút Quay lại / Tiếp bám đáy
  · bảng nhắc Shift chỉ tới Esc → 🎮 Điều khiển · xếp túi cốt truyện phải đúng luật mới đi; đơn hàng thường xếp sai phải bấm 2 lần ("Vẫn đi…")
  · đứng yên > 0,6 giây: camera né cả cột điện / cây / biển (CAM_BLOCK_STILL).
- Chủ game: đi bộ xa đầu game "không sao" (giữ nguyên).
- (16/10) Đơn hướng dẫn cố định: đơn đầu = giao bún mọc ở **Bún Mọc Cô Yến** (bước firstOrder: offer kind food place bunmoc, không sự cố,
  không xét giờ mở cửa; swFood + firstOrder chặn đơn ngẫu nhiên) · cuốc chở thử: khách người lớn bình thường (OrderManager.plainName).
  Nút E trên bong bóng cốt truyện cố định ở góc phải dưới.
- (16/10 khuya) Không còn bong bóng người chơi tự đáp cuối cuộc nói chuyện (talk.ok không dùng nữa; câu cuối nút E = "Xong").
  · Xếp túi: lúc hướng dẫn bấm Xoay, ô món đang xoay trong túi cũng sáng (spotlight `also`, không khung).
  · Còn tin chưa đọc mà máy cất → hình điện thoại nhỏ rung lại mỗi ~4 giây (chỉ rung hình).
  · Khách xe ôm dễ chịu hơn 20% (driving.rider*: 2,88 / 4,8 / 2,4 / 0,29 / 14,4). Sim 20×6 ngày: sao +0,02–0,09, normal qua ngày 6: 60% → 80%.
  · Cuốc chở thử là **Cô Hằng**; thêm bước rideDone (chở tới nơi) → CSGT → hết chương 1. Bảng mục tiêu: hết chương 1 mới có "Giao 10 đơn".
- (16/10 tối) Nói chuyện: khóa camera (không xoay / phóng) · Cô Hai đã gặp rồi mà chưa tới lượt nói → câu `story.coHaiLater` (không hỏi lại "Ủa con tới rồi hả?")
  · đã nói xong / đang xếp túi thì không hiện lại nút nói chuyện của cốt truyện · bảng "Mục tiêu hôm nay" bỏ mục trả tiền nhà (bảng trống thì ẩn).
- Chưa chơi tới: chạy tới quán Chú Hai → 2 hãng → xăng → đơn đầu → CSGT (đường xa, cần chơi tay).

### 📖 Chương 2 "Bạn mới ở thành phố" (16/10 — XONG bản đầu, lời thoại nháp, chủ game tự sửa sau)
- Luồng: hết chương 1 → giao thêm 10 đơn (đếm dồn, qua ngày không mất; bảng mục tiêu "Giao 10 đơn (n/10)") → 🛏️ nghỉ ngơi qua ngày mới
  (điều kiện newDay; ngày mới bắt đầu 6:00) → ngày đó từ 17h30 →
  chú Hai nhắn → đọc tin mới hiện tên chương → lấy hộp cơm chay (xếp túi) → Tiệm Trà A Di Đà ĐÓNG (tới hết chương 2) →
  sư cô (!) nói + 3 câu → "Chị Linh đâu rồi?" → bảo vệ: bấm E mở lời (3 câu) → 3 câu → vòng tím quanh trường → chị Linh + người đàn ông
  (sau trường, đối diện Đồ Chơi Bé Yêu, mô tô xịn) → hỏi (3 câu, dấu ? giật mình 2 người) → 3 câu → thoại qua lại → anh ta đội full-face lên mô tô đi
  → "Chở chị Linh về" (chị tự đội mũ, không qua app) → về tiệm đưa cơm → chị Linh nhắn số → hết chương 2 (tiệm trà mở lại).
- Máy mới: địa điểm **"Mở từ chương"** (places.json → openChapter; thay "mở từ ngày" của địa điểm — món ăn vẫn "có đơn từ ngày"):
  tiệm trà = 3 (đóng tới hết chương 2), chùa = 2 (chương 1 không có đơn ở chùa). Chưa mở: "🔒 Đóng cửa", không đơn, NPC ẩn, mờ trên bản đồ.
- Cốt truyện có thêm: điều kiện ordersSince / clock / bring · việc board / alight / drop · người nói 'place:<mã>' (NPC địa điểm) ·
  choose.ask (bấm E mới hiện câu) + choose.react (dấu ? giật mình) · actor spot 'place' (dist / lat / faceTo / vehicle moto) ·
  zone (vòng tím) · talkLabel (chữ nút E) · mark nhiều dấu (mảng). Camera nói chuyện canh cả nhóm (2 người) — TALK_CAM_GROUP.
- Thoại tuần tự (16/10): mỗi lúc chỉ 1 bong bóng chờ E — câu người chơi chọn giữ tới khi bấm E rồi người kia mới đáp; câu thoại / bảng chọn câu mới
  xếp hàng (storyQueue) tới khi bấm E. Bán kính trong thẻ Cốt truyện tính theo đơn vị bản đồ (1 ≈ 10 m trên màn hình, cột sáng vàng ≈ 1).
- (16/10) Chương 2: chị Linh + người đàn ông dùng dáng "Theo sơ đồ quan hệ" (man → bộ thuongNgay; lên mô tô tự mặc bộ có mũ bảo hiểm — "Đi mô tô";
  chị Linh chưa có bộ riêng → lấy hình NPC tiệm trà, ngồi sau xe đội mũ hồng). Hàm game.storyHelmetLook.
- Cheat (?cheat → 📖 Cốt truyện): ✅ Xong mục tiêu này (×5) — làm luôn phần đi kèm (nhận gói hàng, chọn câu đầu, đọc tin…) · ⏩ Nhảy tới bước bất kỳ · bảng soi ghi chương / bước / điểm tính cách.
- Bản lưu đã xong chương 1 từ hồi chưa có chương 2 (story.ch = null) → mở game tự vào chương 2 (resumeNewChapters).
- CHƯA làm: mở lại game giữa lúc đang chở chị Linh → chị đứng lại ở sau trường (phải quay lại đón).

### 📖 Cốt truyện chơi một mình (14/10 — chương 1 XONG, chờ chủ game chơi thử; chương 2+ chủ game tự viết)
- Hướng truyện (chủ game chốt): sinh viên nghèo lên thành phố học + chạy shipper → dính đường dây tội phạm → làm đặc tình phối hợp công an.
  Gợi ý đã đưa (chưa chốt): đường dây trộm xe + lừa đảo qua app; 5 chương; nhiều kết. Mầm chương 2: **tờ rơi "Việc nhẹ lương cao"** (anh Tâm) nằm trong túi đồ.
- **Bộ chạy cốt truyện bằng dữ liệu**: `src/data/story.json` (thẻ **📖 Cốt truyện** trong ?editor) + `src/sim/story.js` (thuần, có bộ thử)
  + game.js (runStoryActions, storyGoal, storyGuide). Chữ ở vi.json khóa `story.*` (gõ ngay trong thẻ Cốt truyện).
  - Bước: delay (phút game) → on (việc: title, say, msg + định vị, replies 3 câu, item, bike, give, toast, end) → until (none, wait, read, reply,
    arrive, talk, mount, brand, wear, switch) · talk (nút E riêng ở địa điểm: pack = xếp gói hàng vào túi, drop = giao, give = tặng đồ)
    · goal / hint / target (mũi tên) · guide (làm sáng nút trên điện thoại: thread, route, reply, wear, switch).
  - Tiến độ lưu trong save (GameState.story). Chơi mới → chương 1 bắt đầu sau màn "tới thành phố"; bản lưu cũ coi như đã xong.
  - Bước "bấm 📍 Chỉ đường": chưa bấm thì chưa có mũi tên. (Nút "Bỏ qua hướng dẫn" đã bỏ 15/10.)
  - **Người lạ trong cảnh (15/10)**: việc `actor` (hiện người lạ — dáng jetjet / bình thường; chỗ đứng `xeOm` = gốc cây kế chú xe ôm ở địa điểm …,
    cố định, mở lại game vẫn dựng lại · hoặc `near` = chếch trước người chơi, không dựng lại), câu `call` (có dấu ! thì ~6 giây gọi 1 lần),
    câu `idle` (bấm E lúc hết chuyện) · `remove` (biến mất) · `approach` / `leave` (đi tới / chạy mất — hiện chưa dùng) · `bubble` (+ `hold` giữ tới câu sau).
    Điều kiện `talkActor` = người chơi đứng gần bấm E (mỗi E một câu). Bước có `leash` {place, r, text}: chưa xong thì bị giữ trong vùng + nhắc.
    Mũi tên mục tiêu tới người lạ: target `actor:<mã>`. Người lạ chỉ máy mình thấy.
    Bong bóng cốt truyện (16/10): viền vàng + tên người nói + chữ hiện dần kèm tiếng `ui.talk` (E lúc chữ đang chạy = hiện hết) + dấu [E] nhấp nháy;
    đang nói chuyện thì người chơi quay mặt + camera xích lại nhìn qua vai (không khóa điều khiển, không dừng giờ). Việc `choose` (2–3 câu trả lời trên đầu,
    phím 1/2/3, người lạ đáp theo câu chọn) + điều kiện `chosen`; lựa chọn lưu ở `story.picks` (chương sau rẽ nhánh — CHƯA có điều kiện đọc picks).
    Người lạ ở bước đầu chương đứng sẵn từ lúc vào game (actorsPresent).
  - **Tính cách → kết cục (16/10)**: 3 tính cách good (Công dân gương mẫu → kết vui) · neutral (trung lập → kết bình thường) · bad (xấu tính → kết xấu, tha hóa).
    Mỗi câu trả lời — chọn câu ngoài thế giới (choose.gains) lẫn trả lời nhanh trong tin nhắn (replies.gains) — cộng điểm vào `story.traits` (lưu trong save, mỗi lựa chọn tính 1 lần); người chơi không thấy số, chỉ thông báo "😇 Gương mẫu ↑".
    `leaning(story)`: nhiều điểm nhất thắng, bằng nhau → trung lập. Bước có `onlyTrait` chỉ chạy khi đang nghiêng về tính cách đó (nội dung riêng).
    **CHƯA làm**: màn kết cục cuối game (xét leaning) + nội dung độc quyền cụ thể — chủ game viết khi tới.
    Câu anh phát tờ rơi: o1 → xấu tính +1, o2 → trung lập +1, o3 → gương mẫu +1 (gợi ý, chủ game đổi được).
    Bong bóng cốt truyện được ưu tiên: bong bóng người đi đường chồng lên thì tạm ẩn.
- **Chương 1 "Cuộc sống mới, công việc mới"** (23 bước, sửa theo ý chủ game 14/10 tối): tên chương chữ to tự mờ dần (~5 giây, cảnh game tối hẳn rồi sáng lại) → mờ hết mới tới anh phát tờ rơi
  (16/10 bản 3: anh jetjet đứng sẵn ở gốc cây kế chú xe ôm từ lúc vào game; tên chương mờ hết + 1 giây mới có dấu ! + gọi "Ê nhóc!"; người chơi lại bấm E từng câu
  (2 câu, nhận tờ rơi) → E → chọn 1 trong 3 câu trả lời (anh ta đáp theo câu chọn, lưu picks.flyerAsk) → E → "???" trên đầu người chơi → Mẹ nhắn. Chưa nói xong mà đi quá 30 m khỏi bến xe → bị giữ lại + "Có người kêu kìa…".
  Anh ta vẫn đứng đó (E → "Nhớ gọi anh!") tới khi người chơi tới nhà Cô Hai thì biến mất. Chờ chủ game chơi thử đoạn này)
  → Mẹ nhắn tin 1, làm sáng dòng mục tiêu "Điện thoại rung" (chỉ cho bấm Tab) → mở tin của Mẹ rồi mới tính 5 giây ra tin 2, 5 giây ra định vị nhà Cô Hai
  → bấm 📍: điện thoại tự cất → làm sáng bản đồ tròn (tự tắt sau 2 giây) → bảng nhắc "Giữ Shift chạy nhanh" (bấm ra ngoài / 2 giây)
  → tới nhà, Cô Hai dấu **!** → chào lần 1, Cô Hai nhắc nhắn mẹ → điện thoại tự bật vào tin của Mẹ (không hướng dẫn), người chơi tự trả lời
  → dấu đổi **?** → nói chuyện lần 2: xe đạp, xếp **hũ chao**, Cô Hai nhắn định vị quán Chú Hai → bấm 📍 → leo xe → giao cho Chú Hai (`dichvu4`,
  tặng **phần cơm chay**) → hướng dẫn mở túi, Dùng cơm chay → Cô Hai nhắn từng tin (5 giây) → trả lời → Cô Hai gửi định vị 2 hãng → ký hợp đồng
  (chỉ nhận tin chào mừng của hãng) → mặc đồng phục + mũ → bật Giao hàng → bật Chở khách → hoàn thành, lưu game.
  - Sửa sau khi tự chơi thử (14/10 khuya): câu hỏi "có muốn chạy thử" không còn hướng dẫn (tự trả lời); lúc gửi 2 hãng làm sáng đúng tin 2 văn phòng;
    mục tiêu chỉ hiện khi tin nhắn của bước đã tới; mũi tên còn sau khi tới nơi (đã bấm 📍 1 lần là nhớ); điện thoại đang cất mà tới bước mặc đồ / ăn /
    bật công tắc → sáng dòng mục tiêu (cho bấm I / Tab); chờ nói chuyện theo truyện thì không hiện nút E thường của nơi đó; tự đi tới nơi trước khi
    bấm 📍 cũng tính (≤ 15 m, không bị kẹt); vào hãng → xe hãng dựng trước văn phòng, tính giờ đậu lại (trước đây có thể bị cẩu ngay vì xe đạp
    để ngoài đường lâu).
  - Bấm 📍 quán Dượng Hai: điện thoại tự cất như lần đầu (bước "mount" có việc closePhone — chủ game chốt 16/10).
  - Sửa 15/10: hướng dẫn Shift = làm sáng dòng phím dưới cùng (bỏ bảng nhắc giữa màn hình — bị màn đen); xe đạp dựng sẵn trong hầm từ đầu;
    dấu ! giữ tới khi Mẹ trả lời xong mới thành ?; Cô Hai gửi 2 món (hũ chao dễ vỡ + bịch tàu hũ món nước) — màn xếp túi có hướng dẫn
    chọn món → bấm ô → xoay → xếp xong (game.packGuide); Chú Hai tặng 2 phần cơm chay; ăn xong giải thích thanh Thể lực → Tinh thần → Xe
    (bấm để sang / tự sang sau 4 giây); emoji mới (Windows 10 hiện ô vuông) đổi sang emoji cũ + editor cảnh báo (validate.tooNewEmoji);
    lưu game lúc bắt đầu / kết thúc chương kèm chỗ đứng + chỗ xe (mở lại đứng đúng chỗ).
  - **Đợt 15/10 (đã làm, chờ chủ game chơi thử)**:
    - **Hình điện thoại cạnh bản đồ tròn** (phác thảo `sketches/phone-icon.png` đã duyệt): yên · tin mới (rung 3 cái, chấm đỏ đếm tin chưa đọc,
      bong bóng xem trước 3 giây thay cho thông báo trên đầu màn hình) · đơn mời (đổ chuông liên tục, tiếng lặp mỗi 3 giây, vạch vàng = thời gian
      còn) · cuốc cốt truyện (không vạch giờ). Bấm vào = Tab. Màn hình ≤ 1100px: hình nằm trên bản đồ. **Có đơn KHÔNG tự bật máy nữa.**
    - Hướng dẫn "bấm Tab" giờ làm sáng hình điện thoại ("Bấm Tab (hoặc bấm vào điện thoại)"); đang hướng dẫn thì thả con trỏ chuột.
    - Hướng dẫn chữ (bản đồ tròn, Shift, 3 thanh chỉ số, xăng, hồ sơ, CSGT) có nút **Tiếp ▸ / Đã rõ** (hoặc Enter / Space) — bỏ tự tắt 2 giây,
      bỏ "bấm ra ngoài". **Bỏ nút "Bỏ qua hướng dẫn".**
    - Chương 1 nối dài sau khi mặc đồ: giải thích thanh xăng / pin (chữ riêng theo xe xăng / điện) → app Xe 📍 cây xăng / trụ sạc gần nhất
      → nạp đầy (≥ 90%; xe hãng giao còn 15%) → bật Giao hàng → nhận + giao đơn đầu (hướng dẫn bấm Nhận) → Hồ sơ tài xế + luật thua
      (dưới 4.0 sao khóa app · trễ tiền phòng 2 kỳ liền mất phòng) → bật Chở khách → **cuốc chở thử** (khách gần mình, không hết hạn, nút Bỏ qua
      khóa) → đón khách → app CSGT tự mở giải thích phạt nguội → Đã rõ → hết chương. Từ bước Hồ sơ tới hết: app không phát đơn thường (`hold`).
    - **App 📷 Máy ảnh** (phím 9, không ẩn được): 3 ô ảnh = 3 bản lưu (ảnh nhỏ + ngày giờ + tên đường), chụp đè / quay lại đều hỏi trước;
      không chụp được khi có đơn, đang ngồi trên xe, đi phà, đang dở hội thoại. Ảnh mới nhất cũng là "Tiếp tục" ở màn hình chính.
    - **Bỏ tự lưu cũ** (06:00, ngủ dậy, chợp mắt, ngất, nút 💾 ở Cô Hai). Lưu chỉ còn: bắt đầu / kết thúc chương + Máy ảnh.
      "Thử lại" khi thua = bản lưu gần nhất.
    - Bộ chạy thêm: điều kiện `fuel` (xăng / pin ≥ …%), `order` (mốc: có đơn mời / đã nhận / đã đón – lấy hàng / đã giao); việc `offer`
      (cuốc chở thử: OrderManager.storyRide + forceOffer), `fuel` (đặt % xăng), openPhone mở app bất kỳ; hướng dẫn `fuel`, `order`, `profile`;
      ô bước `hold` (chặn đơn thường); nút hướng dẫn `btn: next | ok`; chữ có bản riêng theo xe: khóa + `.gas` / `.electric`.
    - Chưa làm: màn hình chính chưa có chỗ xem album (vào game rồi mở app Máy ảnh mới quay lại ảnh cũ được).
  - Kiểu mới trong bộ chạy: điều kiện open (đang mở tin của …), routed (đã bấm 📍 tới …), ack (bấm tắt hướng dẫn / hết … phút), use (đã dùng món …);
    việc openPhone / closePhone; hướng dẫn minimap, hint (bảng nhắc không làm tối), use; `mark` = dấu ! / ? trên đầu NPC theo bước.
- Đi kèm: app **Tin nhắn** kiểu điện thoại thật (danh sách → cuộc trò chuyện, nút 📍 Chỉ đường, trả lời nhanh, lưu trong save — GameState.inbox);
  **Hồ sơ tài xế** gộp vào app nhận đơn (nút 👤), app Hồ sơ riêng ẩn (phone.json); vào hãng được **tặng túi cơ bản** (apps.json brands.*.bag,
  thẻ App & Đơn → Hãng); đang theo cốt truyện thì vào hãng KHÔNG tự mặc đồng phục / mũ (bước "mặc đồ" hướng dẫn).
- Chơi nhiều người: cốt truyện + tin nhắn là của riêng từng người (save của mình), không dừng / tua đồng hồ chung.
- Giao diện cố định cỡ (14/10 tối): ô trang bị bảng "Đang mặc" 90×56 (chữ dài cắt …), khung chi tiết món trong túi cao 132px,
  dòng mục tiêu giữa trên màn hình rộng cố định; nút "👤 Hồ sơ" trong app nhận đơn có chữ.
- Chưa làm: chương 2 trở đi; thử kỹ trên Chrome thật (đã chạy hết chương 1 bằng ?debug trong trình duyệt của Claude).

### 🧍 Đổi kiểu người sang "low-poly mượt" (14/10 — đã duyệt 4 đợt; P1 xong, CHỜ chủ game xem)
- Mẫu chủ game chốt: `src/devtools/personSample.js` (trình xem thử, game không dùng). Khung khớp giữ nguyên → mọi dáng / tư thế / tay nắm lái dùng lại.
- **P1 (xong)** `src/world/person.js` (buildPerson) — `models.makePerson` giữ nguyên tham số, gọi sang file mới; kiểu cũ còn trong `makePersonClassic`,
  xem lại bằng `?nguoicu` (để so / làm bản "người đơn giản" ở P4). Thân 10 cạnh, tay chân 8 cạnh; ~2.200 tam giác / người (cũ ~1.000),
  đo trong game: vẽ người ~2,7 ms / khung (cũ ~2,6 ms).
  - 16 kiểu tóc (`sim/people.js` HAIR_BY_GENDER): nam ngắn vuốt lệch · rẽ ngôi 7/3 · two block · mái ngố · húi cua · xoăn ngắn · dài buộc sau · trọc;
    nữ dài thẳng · ngang vai · bob · đuôi ngựa · búi cao · hai bím · mái bằng · xoăn dài. Đội mũ bảo hiểm: bỏ phần đỉnh, búi cao → búi thấp.
    Màn tạo nhân vật chỉ hiện kiểu của giới tính đang chọn; bản lưu cũ chọn kiểu giới kia → kiểu gần nhất (`hairFor`). NPC đặt sẵn chọn kiểu nào cũng được (?editor).
  - Tạo nhân vật thêm chọn **áo thun tay ngắn / tay dài + quần short / quần dài + giày đen / trắng** (món có sẵn giá 0: thêm `aoThunDai`, `quanDaiCu`, `giayTrangCu` vào goods.json;
    `goods.startOutfit`). Người đi đường ngẫu nhiên: 55% áo cộc tay, 25% đàn ông quần short.
  - Màn tạo nhân vật (phương án A): bảng rộng 780 px, hình 3D to 300×450 bên trái (nút Toàn thân / Cận mặt), ô chọn bên phải;
    kiểu tóc chọn kiểu lật trang ‹ Kiểu 2/8 › (phím ← →, đổi giới tính → về kiểu 1). Bảng hẹp (< 640 px) tự xếp hình lên trên.
  - Mũ bảo hiểm nửa đầu / fullface, nón lá, mũ công an, kính, khẩu trang, găng, thùng hàng, đồng phục hãng, áo khoác chống nắng, áo mưa: đã dựng lại
    theo đầu / thân mới ở mức dùng được — P2 làm kỹ.
  - Kho đồ: 6 món chọn lúc tạo nhân vật có ô `start` (goods.json, ?editor) → chỉ có món đã chọn; bản lưu cũ có món đầu như trước.
- **Mũ bảo hiểm (14/10, b1)**: thành phụ kiện (tháo / đội trong 🎒 Túi đồ, dừng xe). Lúc đầu KHÔNG có mũ (đi xe đạp đầu trần) —
  hãng cấp mũ khi đăng ký (quà vào hãng, đội luôn); nghỉ hãng trả mũ → còn mũ tự mua thì đội, không thì đầu trần. Mũ ở cửa hàng vẫn mua được.
  Xe máy / xe điện đầu trần: nhắc khi lên xe + dòng đỏ "⛑️ Chưa đội mũ" trên HUD; qua chốt CSGT hoặc gần xe tuần tra → dừng xe phạt
  `ECONOMY.noHelmetFine` (60k, thẻ ⚖️ Cân bằng), cộng dồn với lỗi quá tốc độ / vượt đèn đỏ. Xe đạp thường không bị.
  "Mũ bảo hiểm bể" (muXanh, giá 0) giờ không ai có → ?editor báo cảnh báo; chủ game chọn: đặt giá + nơi bán, hoặc xóa.
  🌐 Đội mũ là của riêng người chơi; máy chủ kiểm tra được (vị trí người chơi so với chốt / tuần tra theo lịch chung). Nộp phạt vẫn tua 15 phút (cần bỏ khi chơi nhiều người).
- **P2 (xong 14/10)**: mũ fullface có phần che cằm + gờ kính + khe gió; khẩu trang nhỏ lại, che kín mũi, có nếp gấp + quai tai; găng ngắn có cổ găng,
  găng ống dài kéo lên tới tay áo cộc (hết lởm chởm ở khuỷu); áo khoác chống nắng / đồng phục dài phủ hông (che thắt lưng) + viền gấu; mũ trùm sau gáy có lòng mũ;
  thùng hàng đeo lưng đổi màu theo đồng phục hãng + ô logo. Áo mưa, mũ nửa đầu, nón lá, mũ công an, kính giữ như P1.
- **P2b (xong 14/10, chủ game: "làm hết cho tôi xem thử")**: 88 món mới (chỉ để mặc đẹp, không tác dụng → npm run sim y hệt trước), bán ở
  Shop Quần Áo (64 món — dài, chủ game có thể chia bớt sang shop khác ở ?editor), Shop Giầy Dép, Shop Phụ Kiện.
  - Áo: polo, sơ mi, sơ mi caro, hoodie, ba lỗ, khoác kéo khóa, khoác jean, khoác da, vest + cà vạt, gile phản quang, bà ba, đá banh số 10,
    đội tuyển sao vàng, thun I ❤ SG, len cổ lọ · nữ: croptop, hai dây, áo dài (có tà trước theo chân / nằm trên đùi khi ngồi xe), đầm.
    Liền bộ: đầm (chân trần), yếm jean, đồ ngủ sọc (quần cùng màu).
  - Quần: jean, quần tây, jogger, túi hộp, 3 sọc, lửng, quần đùi · nữ: ống rộng, legging, chân váy, váy xòe, váy bút chì.
  - Giày: dép lê / quai ngang, xỏ ngón, sandal quai hậu, bata vải cổ cao, giày tây, giày lười, bốt, ủng · nữ: búp bê, cao gót.
  - 3 chỗ đeo mới (phụ kiện, tháo / đeo trong túi đồ): mũ lưỡi trai (đội mũ bảo hiểm thì không thấy), đồng hồ / vòng tay (tay trái), balo / túi đeo chéo.
  - goods.json thêm ô color2 (màu phụ) + gender 'f' (chỉ nữ: cửa hàng ghi "Chỉ dành cho nhân vật nữ", nam không mua / mặc được). ?editor có 2 ô này.
  - Sửa (chủ game xem trang tất cả quần áo): dây áo ba lỗ / hai dây / yếm vắt ngay trên vai (person.js strap); tà áo dài liền thân (taLathe);
    áo mưa thành áo mưa dài tay kiểu áo khoác chống nắng, dài tới mắt cá, có mũ trùm + vạt trước theo chân, ngồi xe thì thu ngắn và phủ lên đùi
    (bỏ áo mưa cánh dơi ở kiểu người mới). Áo khoác chống nắng / áo mưa giờ lấy đúng màu món đang mặc (trước luôn xanh nhạt / xanh dương).
  - Người đi đường / khách / người ngồi quán (cờ casual) mặc ngẫu nhiên các kiểu mới; NPC có đồ riêng (CSGT, ba gác…) giữ nguyên.
- **P3 (xong 14/10)**: đồ gắn thêm của NPC đặc biệt (npcStyles.PROPS) khớp thân mới — balo / cặp có quai vắt vai, khăn quàng đỏ có nút thắt,
  hình xăm ôm đúng phần da tay áo cộc, dây chuyền, áo choàng + bịt mắt, cà vạt áp ngực (ngực nam 0,118 / nữ 0,107 m — parts.female).
  Thay đồ rời bằng đồ có sẵn: jetjet mặc sơ mi caro thật (shirtStyle plaid + jean; bỏ PROPS.plaid + vải caro canvas), khách vội sơ mi + quần tây + giày tây,
  học sinh sơ mi, vé số túi đeo chéo (carry).
  Sửa thêm (chủ game xem): hình xăm thành nét tribal gọn + hoa hồng nhỏ (trước: mảng mực kín tay); áo choàng cong ôm vai, có cổ buộc + khuy;
  cụ ông / cụ bà luôn chống gậy (gậy tròn có tay cầm cong); dây dắt chó nối đúng bàn tay (có vòng dây trong tay); chai bia nâu có nhãn + nắp, cầm dựng đứng;
  CSGT (chốt + tuần tra, models.csgtLook): nguyên bộ vàng (áo kiểu police: cổ bẻ, cầu vai đỏ, bảng tên, phù hiệu, 2 túi ngực, thắt lưng đen to + khóa + bao súng),
  mũ bảo hiểm 3/4 vàng (helmetStyle open — che tai + gáy, chữ CSGT; cũng chọn được cho món mũ ở ?editor), dây chéo + bao bộ đàm, giày da đen, ~50% khẩu trang.
  ngồi xe banh 2 đùi ra 2 bên theo kiểu xe (BIKE_SPECS spread; người ngồi sau 0,3–0,32 — yên sau rộng); sọc xanh xe tuần tra thành 2 sọc mỏng áp hông xe → chân không lún vào yếm / thân xe. Đã xem: 12 vai người đi đường, 6 loại khách, 6 xe NPC (jetjet, đối thủ, ba gác, trộm chó, CSGT, xe ôm nằm).
- **P4 (xong 14/10)**: người ở xa (> 30 m, chừa 4 m chống nhấp nháy) vẽ bản đơn giản — person.js lite(): ít cạnh, bỏ chi tiết < 4,5 cm (giữ mắt,
  lông mày, miệng); ~960 tam giác / người (chi tiết ~2.190). Đổi hình theo khoảng cách camera (updatePeopleLod, 6 khung hình / lần). Người chơi + ô xem nhân vật
  luôn chi tiết (userData.keepDetail). Cài đặt → "Người đi đường: Chi tiết / Đơn giản" (settings.people). Đo trong game (414 người, ~220 trong khung):
  tam giác người 530k → 280k, thời gian vẽ người ~3,2 → ~1,6 ms / khung (kiểu cũ ~2,6 ms). CHỜ chủ game: có xóa kiểu người cũ (makePersonClassic, ?nguoicu)
  và file mẫu devtools/personSample.js không.
- 🌐 Nhiều người chơi: ngoại hình người chơi (tóc, áo quần) là của riêng từng người, gửi kèm hồ sơ để máy khác vẽ; người đi đường chỉ để nhìn.

### 🏘️ Nhà địa điểm "kiểu A" (14/10 — A1 + A2 xong, chủ game ok)
- Chủ game chọn hướng A: giữ kiểu khối vuông của game, học chi tiết từ mẫu nhà "đồ chơi" — KHÔNG đặt đồ ăn khổng lồ trên nóc (nhà Việt không có).
  Mẫu thử phong cách bo tròn (người xấu, nặng máy ~25 nghìn tam giác / người) đã bỏ, file thử đã xóa.
- **A1 (xong)** `placeBuildings.js` decoA / eateryInside: nhà ống mặt tiền phẳng (quán ăn, bánh mì, tạp hóa, sửa xe, trái cây, đồ chơi; tiệm vàng / xe máy chỉ sân thượng):
  tầng lầu đầu có cửa sổ lá sách + bồn hoa + lan can; sân thượng chậu cây, hoa giấy rủ, ăng-ten, dây phơi; mái hiên sọc + diềm + lồng đèn (quán ăn);
  quán ăn mặt tiền mở (`houses.js` ground 'open') thấy bàn inox, ghế nhựa, quầy nồi nước lèo, bàn thờ thần tài, quạt trần.
  Biển dọc chỉ quán bật ô "Biển dọc" (places.json signV / signVText, ?editor Địa điểm) — bật sẵn: Phở Bà Tư, Bún Mọc, Cơm Tấm, Hủ Tiếu, Lẩu Dê.
- **A2 (xong)** `cafeFront`: kiểu modern (trà sữa, tiệm bánh, nhà sách, cửa hàng tiện lợi…) thêm dây đèn bóng tròn, dù che + bàn ghế (lô ≥ 6 m),
  chậu cây; modern + cafe thêm sân thượng kiểu A. Biển dọc tím có sẵn của mọi nhà modern: chủ game chọn giữ nguyên.
- Ô giữa khối thường (trước là sân trống) → nhà phía sau 1–3 tầng không cửa (cityLayout centerFills + city.js), ngẫu nhiên theo khối.
- 2 trường đại học chọn được cỡ "Cả khối" (CAMPUS_LOOKS) → khuôn viên: Mỹ thuật chữ U kiểu Pháp; RMEET tòa kính + thư viện + căng tin + sân bóng rổ + nhà xe.
  Chưa đổi lô của 2 trường trên bản đồ — chủ game tự chọn ở ?editor nếu muốn.

### 🧍 Hình NPC khớp lời thoại — chia 3 đợt (14/10, đã duyệt; đợt 1 xong, CHỜ chủ game xem)
- **Đợt 1 (xong)** — `world/npcStyles.js` (pedStyle / riderStyle / suitcaseOnBike) + `models.applyPose` (ngồi bệt, còng lưng, lắc lư, gục, đi nghênh ngang, giơ tay định kỳ):
  người đi đường theo thẻ vai trên tên (ăn xin ngồi bệt + lon ở cổng chùa / chợ / nhà thờ / bệnh viện / bến xe, tối đa 5 người · vé số nón lá + túi + xấp vé ·
  anh / chị đại xăm tay, kính đen, dây chuyền · thằng khùng áo choàng đỏ giơ tay "bay" · ngoại quốc ba lô to + máy ảnh · sinh viên ba lô ·
  `[dacho]` người dắt chó (tên mới trong ped.names) · con nít đồng phục, khăn quàng đỏ · người già còng lưng, chống gậy, nón lá);
  khách xe ôm theo loại (say: mặt đỏ, cầm chai, ngồi gục · vali: kéo vali, lên xe thì vali luôn kẹp giữa người lái và khách ·
  ngoại quốc · học sinh · khách vội: áo trắng, cà vạt, cặp, xem đồng hồ). Khách lừa đảo cố ý mặc đồ thường.
- Sửa sau khi chủ game xem (14/10): anh đại to con + xăm kín 2 tay (hoa văn vẽ canvas), chị đại xăm tay; lắc lư / gục / đi nghênh ngang xoay quanh hông
  (trước bị đứt ngang người); tay người lái nắm đúng tay lái mọi kiểu xe (`models.gripBar`: tự tính góc vai / khuỷu + chồm lưng tới khi tay không với tới) —
  người chơi, xe máy NPC, xe trên phà.
- **Đợt 2 (xong 14/10, CHỜ chủ game xem trong game)** — hình ở `world/npcVehicles.js`, chạy ở `world/traffic.js` (spawnSpecials / specialTick / thiefTick),
  số liệu ở thẻ ⚖️ Cân bằng → 🧢 Xe NPC đặc biệt: Jetjet A (3 nhóm 2–3 xe nối đuôi theo xe dẫn, 19–24h, lạng lách, bốc đầu, nẹt pô `city.rev`, câu trêu),
  shipper đối thủ (15% xe máy NPC + 5 người đứng chờ trước quán ăn), ba gác (3 xe, 5–20h, chạy làn ô tô, né đường nhỏ),
  trộm chó B (`sim/dogThief.js`: 2 vụ / đêm 22–04h theo ngày + seed thế giới; chó luôn thoát; bấm còi gần → trộm bỏ chạy, chủ chó cảm ơn 30k / vụ;
  tin Tích Tắc `tt.hot.dogThief` sáng hôm sau).
  Câu thoại bổ sung: `[dacho]` người dắt chó, `[elder]` ông / bà cụ (ped.smallTalk, bubble.ped); khách chào khi lên xe (bubble.riderHi) theo loại khách
  ([drunk] [vali] [hurry] [hocSinh] [nuocNgoai] [sinhVien] + [elder]) — interactions.js boardPassenger dùng pickFor với role = loại khách. Thùng hàng của NGƯỜI CHƠI nhuộm màu bị lệch (thùng gốc màu xanh) — chưa sửa, chờ chủ game.
- **Đợt 3 (xong 14/10, CHỜ chủ game xem)**: CSGT tuần tra (`sim/patrol.js`: 2 tổ / ngày 7–21h, tuyến + giờ theo ngày + seed thế giới; xe mô tô
  2 thùng hai bên + đèn xanh đỏ; chạy quá tốc độ trong 25 m → `patrolStop` phạt như ở chốt; vượt đèn đỏ trước mặt → phạt luôn tiền phạt vượt đèn;
  mỗi tổ dừng mình tối đa 1 lần / 20 phút game; số liệu thẻ Cân bằng → npcFlavor.patrol*) · xe CSGT đậu trên vỉa hè cạnh mỗi chốt (đèn nháy)
  · chú xe ôm nằm ngủ trên xe trước địa điểm bật "Có chú xe ôm" (places.json xeOm; bật sẵn bến xe buýt, chợ Hòa Bình, bệnh viện), mời "xe ôm không?".
  Tính năng riêng của chú xe ôm: bàn sau. Lưu ý chơi nhiều người: nộp phạt đang tua 15 phút (như phạt ở chốt cũ) — tua giờ riêng cần bỏ khi chơi nhiều người.
- 🌐 Nhiều người chơi: hình NPC chỉ để nhìn, mỗi máy tự vẽ. NPC có ảnh hưởng luật chơi (CSGT, trộm chó, xe ôm) phải chạy theo lịch giờ chung như xe buýt.

### 🌐 Chuẩn bị chơi nhiều người: lương cứng 2 hãng · biển số tài xế · bỏ tua thời gian (14/10 — đã góp ý, CHỜ chủ game chọn)
- **Số đo (bot 6 ngày × 30 lượt, tiền kiếm/ngày sau phí sàn, chưa trừ tiền nhà)**: normal ~530k GripBike / ~510k CamSM (~11 đơn) ·
  careful ~480k / ~460k · picky ~400k / ~390k · rush ~740k / ~680k (bị phạt ~190k). Xăng + nhớt ~60k/ngày, sạc + đổi pin ~15k/ngày.
  Script đo: cộng dồn `gs.stats` mỗi ngày (vá `GameState.startDay`), thu nhập thật = income − codAdvance.
- **1. Lương cứng** (đề xuất, ≈ 10–30% thu nhập, mỗi hãng một kiểu người chơi):
  - GripBike "tự do + thưởng": 60k/ngày nếu bật app ≥ 4 giờ game; thưởng mốc 8 đơn +30k · 12 đơn +60k · 16 đơn +100k; phí sàn 20%; đơn ×1,1.
  - CamSM "lương cao + ràng buộc": 160k/ngày nếu bật app ≥ 8 giờ trong ca 7h–22h, nhận ≥ 80% đơn mời, điểm ≥ 4,5; phí sàn 25%; đơn ×0,9.
  - Ước tính/ngày: normal Grip ~620k vs Cam ~637k · rush 860k vs 793k · picky 490k vs ~364k (rớt chỉ tiêu) · careful 570k vs 586k.
  - Trả lương: chốt lúc app đóng (24h), cộng vào ví 06:00 hôm sau. Đổi hãng: mất cọc + chờ 1 ngày (chọn phe là quyết định thật).
  - Hướng mở khi có máy chủ: thị phần theo khu phố, bảng xếp hạng hãng theo tuần, giờ vàng riêng mỗi hãng.
- **2. Biển số = mã tài xế**: 1 người 1 số cố định dạng `59-G1 234.56` (G = GripBike, C = CamSM), đổi xe vẫn giữ số;
  hiện ở biển sau xe (mô hình xe có sẵn tấm biển), áo đồng phục, hồ sơ app. Tố cáo ẩn danh ở văn phòng hãng (lỗi dịch vụ)
  hoặc công an (lỗi giao thông): chỉ tố được người đã gặp (≤ 30 m trong 30 phút trước), tối đa 3 lần/ngày, cần ≥ 3 người khác nhau
  mới bị phạt, hay tố sai thì giảm uy tín; che biển số bị CSGT phạt. Làm được ngay: phần hiển thị; tố cáo chờ có máy chủ.
- **3. Bỏ tua thời gian** (đồng hồ: 1 giây thật = 1 phút game; 1 ngày = 24 phút thật). Chỗ đang tua: `g.advance` ở game.js
  (ngủ, chợp mắt, ngất 6 tiếng, chờ phà, phím T) và interactions.js (hoạt động, xe buýt cả chuyến, sạc / đổi pin / thay nhớt,
  chờ quán / chờ khách, leo thang, CSGT giữ 6–15 phút, dùng đồ 1–10 phút, mua đồ 2 phút).
  Hoạt động: 32/50 ≤ 15 phút · 11 ở 16–30 · 6 ở 31–60 · "đi làm văn phòng" 480 phút. Đề xuất:
  - Việc tốn thời gian: thanh tiến độ + động tác, đồng hồ vẫn chạy, đơn vẫn đổ về; dừng / bước đi lúc nào cũng được → nhận đúng phần đã làm.
    Tiền: món ăn / vé trả trước; dịch vụ tính giờ (karaoke, massage, thuê phòng, sạc) trả theo phút đã dùng.
  - Rút hoạt động còn tối đa ~20–30 phút game, giữ tổng tác dụng; "đi làm văn phòng 8 tiếng" bỏ hoặc thành ca 30 phút.
  - Ngủ: (a) ngủ thật hồi nhanh (~1 phút thật là đầy) + (b) đăng xuất ở nhà trọ = ngủ; bỏ luật "buồn ngủ sau 16 giờ thức" (= 16 phút thật).
  - Xe buýt: lên đúng xe đang chạy trên bản đồ, tới trạm bấm E xuống. Ngất: ~1 phút màn hình mờ, tỉnh ở bệnh viện, mất tiền + đơn.
  - Phím T / tua trong cheat chỉ còn ở ?debug / ?cheat. Câu hỏi để sau: có chậm đồng hồ chung lại khi chơi nhiều người không.
- Thứ tự đề xuất: (3) bỏ tua → (1) lương cứng (cân lại trên nền mới, đo bot trước/sau) → (2) biển số (phần hiển thị).
- **Chờ chủ game chọn**: kiểu lương 2 hãng · luật đổi hãng · dạng biển số + chỉ làm phần hiển thị · cách ngủ (a)+(b) và bỏ luật 16 giờ ·
  cách tính tiền dịch vụ (trả trước / trả theo phút).

### 🏙️ Phố giống Việt Nam hơn — đã làm A (13/10, chờ chủ game xem trong game)
- Đã làm (giữ lưới đường, không đổi tên đường): nhà ống 2–3 căn / lô (3,4–6,3 m, `houses.js splitFrontage`), biển hiệu to ngang mặt tiền,
  bậc dắt xe, cơi nới mái tôn, thêm màu tường; gạch vỉa hè lộn xộn (gạch đỏ, terrazzo, mảng vá, lặp mỗi 8 m); ~45% cây thân cao;
  xe máy đậu xiên sát lề (trước nhà dân + trước địa điểm, né cửa) + quán cóc ghế nhựa ngồi được (căn có cửa hàng); xe hàng rong ở mọi khu
  theo độ đông. Độ đông theo khu: `districts[mã].street = { bikes, stalls, vendors }` (thẻ 🗺️ Bản đồ → Khu phố, để trống = theo "người đi bộ").
  Lối đi bộ dời về 2,05 m từ lề (`traffic.js PED_LANE`).
- Làm thêm (13/10 tối): khách ngồi quán cóc (`world/stallPeople.js`, 12 người dùng lại, ~55% ghế có khách, ghế có khách thì người chơi
  không ngồi được); quán cóc luôn có bạt che; kho chữ biển hiệu 22 chữ (`city.shopSigns`), vẫn giữ nhà ở bình thường;
  **nhà góc 2 mặt tiền**: căn ngoài cùng ở góc khối (phía hông ra đường thật, không phải sông / khối gộp) có mặt hông sơn màu,
  cửa sổ từng tầng, trệt mở cửa hàng, biển chữ L chạy sang hông (`houses.js h.corner`, `city.js cornerDirOf`) — đã xem trong game: ổn.
- Có thể làm sau: B (ngã ba bằng gộp khối, vòng xoay).

### 🏍️ Xe nền (chỉ để nhìn) — đã làm A (13/10 tối)
- `src/world/bgTraffic.js`: xe máy khối đơn giản (~220 tam giác) chạy theo làn xe máy trong vùng 35–140 m quanh người chơi,
  rẽ ở ngã tư như xe NPC, không va chạm. Vào gần < 35 m (hoặc ra quá xa) thì mờ dần lấm tấm rồi hiện lại phía xa.
  Rải nhiều trên đường người chơi đang đứng; xe ở đường khuất sau 15–30 giây thì nhường chỗ. Đèn pha / đèn hậu luôn sáng.
  Dừng sau đuôi xe NPC thật cùng làn; qua ngã tư KHÔNG nhường xe khác (ở xa nên khó thấy).
- Số liệu: thẻ ⚖️ Cân bằng → 🏍️ Xe nền (tối đa 150, gần 35 m, xa 140 m, tốc độ); độ đông theo khu: thẻ 🗺️ Bản đồ → Khu phố →
  🏍️ Xe chạy nền (`districts[mã].street.flow`, để trống = theo "người đi bộ"). Cả đàn 5 lần vẽ, đo không thấy chậm hơn.
- Có thể làm sau (B): xe nền chạy vào gần thì chuyển thành xe NPC thật nếu còn chỗ (khỏi thấy xe mờ đi giữa đường).

### 🚦 Đèn giao thông — đã làm (13/10 khuya)
- `sim/lights.js` + `world/trafficLights.js`: đèn ở ngã tư đại lộ cắt đường thường / đại lộ (gợi ý tự động 27 đèn, 10 camera;
  sửa ở thẻ 🗺️ Bản đồ → 🚦), 2 pha theo giây thật (xanh 8 / vàng 2), xe NPC + xe nền dừng đỏ / vàng, rẽ phải luôn được.
- Vượt đèn đỏ (game.js redLightTick): lần đầu mỗi ngày chỉ nhắc; sau đó % bị ghi hình (thường 15%, camera 70%, chốt CSGT 100%),
  tối đa 2 lần phạt / ngày, 30–60 phút sau app CSGT báo phạt nguội 100k (nộp ở đồn như phạt nguội khác). Mỗi sáng nhóm tài xế báo
  ngã tư có camera. Số ở thẻ ⚖️ Cân bằng → 🚦 (đặt 3 ô % = 0 là chỉ để nhìn).
- Sim 9 ngày (trước → sau): bot tuân thủ chờ đèn ~70 phút game / ngày → normal 10,9 → 10,1 đơn/ngày, tiền cuối 2765k → 2372k;
  bot ẩu (vượt đèn) bị phạt 1,75 lần / ngày → tiền cuối 3688k → 2036k. Muốn nhẹ hơn: giảm giây đèn xanh / vàng hoặc bớt đèn.
- Chưa làm: xe buýt chạy theo lịch nên không dừng đèn; đường một chiều, 11c (chạy vỉa hè, bấm điện thoại, cấm rẽ trái) để sau.

## ✅ Đã xong (13/10/2026 khuya)
- App điện thoại **⏱️ Tích Tắc** (tên chọn để tránh trùng nhãn hiệu TikTok): lướt tin, thả tim, xem bình luận — chỉ để vui.
  Tin nóng theo chuyện trong game (dự báo, mưa, ngập, triều cường, kẹt xe, chốt CSGT, khai trương, điểm nóng lừa đảo, ví anh Minh),
  tin về mình (tân binh, số đơn, điểm), tin vui ngẫu nhiên. Ảnh = chụp thật trong thế giới 3D (game.snapPhoto), clip = vẽ 2D.
  Mẫu tin ở vi.json `tt.*` ("[loại ảnh] @tác_giả | chú thích | nhạc | chữ trên ảnh"), kiểm tra ở validate.js `validateFeedLines`.
  Tiếng mới `phone.swipe`, `phone.like` (chưa gắn file).
  Thêm: 18 tin theo trend TikTok VN (tháng 10/2026: "Ai đưa em về", 20/10, cạn phước, trùng sinh chắc luôn, delulu…),
  nhóm `tt.spot` (tin quán quen, luôn có 2 tin) = Tiệm Trà A Di Đà chị Linh; `photo:<mã địa điểm>` chụp đúng nơi đó.
- Người đi đường **TikToker** (vai `[tiktok]`): kiểu A giơ điện thoại trước mặt / kiểu B gậy tự sướng, đi chậm (models.holdPhone).
- Xưng hô: thẻ tuổi / giới tính trước tên ("[kid] Con nít", "[f] …"); tên không rõ nam nữ → mỗi người đi đường ngẫu nhiên;
  "Thằng …" = thanh niên ("Thằng nhóc / bé …" = trẻ con); tên Tây chỉ đoán theo danh sách tên quen.
- Người đi đường: chép câu ped.smallTalk sang bubble.ped (bỏ ngoặc kép); người có câu riêng 70% nói câu đúng vai (content/index.js ROLE_SHARE).
- `?editor`: sửa lỗi "Lưu thất bại … reading '0'" (thẻ Địa điểm vẽ bản đồ lô khi có địa điểm chưa đặt); lưu xong mà vẽ lại lỗi thì báo riêng.

## ✅ Đã xong (13/10/2026 tối) — 16 lỗi chủ game báo
- Điện thoại: tới văn phòng hãng thì hướng dẫn "bấm E đăng ký" (không quay lại bước mở Bản đồ) · có đơn mới khi đang xem app khác
  chỉ hiện thông báo (không tự nhảy app) · sửa Bản đồ bị đen (lỗi cập nhật giao diện khi nhảy thẳng từ Bản đồ sang app khác)
  · điện thoại nằm trên bong bóng thoại (lớp 7).
- Đổ xăng / sạc xong không chỉ đường về nhà nữa: nhắc trả tiền nhà chỉ vào ngày hạn trả.
- Cản trở giao thông: không tính khi đang kẹt xe, khi xe phía sau vốn đã bị xe khác chặn, khi mình đang chạy theo dòng;
  xe buýt xét xe NPC chắn trước rồi mới tới người chơi.
- Tiếng sấm chỉ khi trời bắt đầu mưa lúc đang chơi (không phát khi tua giờ: ngủ, chợp mắt, phím T…).
- Trạm sạc: chỗ sạc dưới mái che cạnh trụ (cityLayout.chargeSpot), phải chạy vào sân (≤ 3,5 m) mới sạc.
- Xuống xe không giật camera · đi bộ không xuyên qua xe của mình.
- Xe đậu lề đường giảm một nửa; không đậu trước bệnh viện, đồn công an, trường, bến xe, cây xăng, trạm sạc / đổi pin, nhà thờ,
  bưu điện, sân bay, bến phà, góc ngã tư (vạch qua đường), trạm xe buýt.
- Độ khó giao hàng / chở khách giảm 40% (mọi mức hư hại do chạy xe; số viết cứng chuyển ra thẻ Cân bằng → Lái xe).
  Sim 9 ngày: rush qua ngày 9 từ 20% → 97%, sao TB 3,85 → 4,18; careful 4,34 → 4,40; normal 4,30 → 4,43.
- Vựa ve chai: nút "♻️ Bán đồ cũ" (places.json `buys`): quần áo / trang bị đã mua 30% giá (economy.resalePct), vỏ chai / vỏ lon
  1k mỗi cái (goods `voChai`, `scrapPrice`); uống nước suối / soda / trà xanh / nước tăng lực xong còn vỏ (`use.leaves`).
- Chó: mẫu chó ta vàng; không lao qua sông, chạy xong về lại khối nhà của mình.
- Xưng hô (sim/people.js personOf + pronouns): lời thoại dùng {toi} {ban} {khach} {minh} {anhchi} theo người nói (giới tính + tuổi
  đoán từ tên, nhân viên quán lễ phép) và giới tính nhân vật mình; câu / tên gắn thẻ vai "[veso] …" (vé số, xe ôm, ăn xin,
  bán kẹo). Thêm người đi đường "Ông lão ăn xin", "Thằng nhóc bán kẹo". Bác Năm (mẹ anh Minh) là nữ.
- Lưu game: vẫn tự lưu lúc 06:00 (có báo "💾 Đã tự lưu"), thêm nút "💾 Lưu game" khi nói chuyện Cô Hai ở nhà trọ
  (đang chạy đơn thì không lưu được). Ngủ dậy / chợp mắt / bị ngất vẫn tự lưu như cũ.

## ✅ Đã xong (13/10/2026 chiều)
- Khách lừa đảo khó nhận ra hơn (A + D): khách app thường đôi khi cũng hiện "Tài khoản mới" (8%) / "Đòi trả tiền mặt" (10%);
  mỗi tối 20:30 nhóm Hội Shipper đồn 1 "điểm nóng" (`scamHotspot`, đổi theo ngày) — kẻ lừa đảo 70% đón ở đó.
  Số ở thẻ Cân bằng → 🧍 Sự cố khi chở khách. Bot cẩn thận chỉ từ chối khi thấy đủ 2 dấu hiệu (không còn "nhìn trộm" nhãn ẩn).
- Âm thanh: chủ game đánh dấu "Xong" cả 86 mã trong `docs/am-thanh.md` (có gì cập nhật sau). Bỏ theo dõi: `night.mp3` nặng,
  nhạc ngày ngắn (chủ game: "kệ đi"); IDM, điện thoại ở cửa sổ hẹp, lỗi Esc (chủ game đã thử: ổn / tạm xong).
- Chữ "GoShip" còn sót: `npc.goship.greet` → `npc.officeGoship.greet` (câu chào văn phòng GripBike chạy lại), `phone.app` = "Nhận đơn".
- Phụ phí ngập: đơn mà chỗ lấy hoặc chỗ giao đang ngập (từ mức xăm xắp) cộng `floodSurcharge` (apps.json, mặc định 5k, thẻ 📲 App & Đơn),
  thẻ đơn có nhãn "🌊 Đường ngập". Khách quen gọi thẳng không có.
- Bảng cheat: gộp 2 ô loại khách thành 1 ô "Loại khách" (dùng cho cả Gọi đơn ngay lẫn đơn tự đến, nhớ qua F5).

## ✅ Đã xong gần đây (13/10/2026 sáng — đã đẩy lên GitHub)
- Sửa bong bóng chat nhảy chữ (gần mép màn hình bị bóp hẹp → xuống dòng lại): rộng theo câu, làm tròn vị trí, giữ trong màn hình.
  Sửa thêm: bản đồ hụt 10px bên phải, biển nổi dài bị cắt chữ (tự co chữ), đang ngồi bị người đi đường đẩy trượt, bấm E việc khác
  khi đang ngồi thì đứng dậy trước, bảng giữ xe không mở khi đang chạy nhanh, mũi tên xe buýt giữ trạm đã chọn (không nhảy),
  bộ thử đổi tuyến thử thật, bảng "Đang mặc" ở màn hình hẹp cao theo nội dung.
- Ngồi ghế (E Ngồi / Đứng dậy, bấm đi cũng đứng dậy): đôn quán ăn, ghế cà phê, ghế đá công viên, ghế trạm / bến xe buýt, sân bay,
  sân tennis / pickleball, đại học. Ngồi hồi tinh thần chậm tới mức tối đa (thẻ Cân bằng → energy.seat). Quán trà chưa ngồi được
  (đôn bị sàn hiên che), võng không ngồi được (khách không vào trong).
- Camera chỉ né nhà (bỏ qua cây, cột, xe đậu), lùi ra từ từ → hết zoom giật.
- Tài xế chửi khi bị chắn đầu xe (1,5 giây câu nhẹ, 8 giây câu gắt) / bị tông — câu ở `bubble.driverMild / driverAngry / busMild / busAngry / driverHit`.
- Xe máy đậu lề đường / bãi giữ xe / sân bay / đồn / showroom: xe thật 1 kiểu (underbone, `PARKED_MODELS` trong world/parkedBikes.js),
  lề đường còn ~40% số xe cũ, chỉ hiện trong ~70 m quanh người chơi (không hiện trong thẻ 🏗️ Xây dựng).
- Bãi giữ xe: biển nổi + E "Xem bảng giữ xe" (phí gửi, luật đậu ngoài đường, số lấy từ thẻ Cân bằng).
- Túi đồ 4 × 5 ô / trang, lật trang ◀ ▶, đồ đang mặc không nằm trong túi. Điện thoại + bảng "Đang mặc" cỡ cố định 340 × 640, thu nhỏ đều khi cửa sổ thấp.
- Hoạt động ở địa điểm: thể lực = 0 hết (chỉ còn tinh thần). 11 đồ ăn uống mới bán ở 6 tiệm Triangle K (nước suối, sữa, soda, trà xanh,
  xúc xích, snack, mì ly, bánh mì, cơm nắm, bánh bao, cơm hộp). Bot mua đồ ăn ở tiệm thay cho số "meal/drink" cũ (đã bỏ khỏi balance.json).
- App Bản đồ: hiện trạm xe buýt (bật lọc 🚌), nút "🚏 Trạm gần nhất", thẻ trạm + Chỉ đường tới trạm. Xe đang ở đồn công an:
  chỉ đường đi bộ ra trạm → tuyến nào (đổi tuyến 1 lần nếu cần) → xuống đâu, hiện ở mục tiêu, app CSGT và thẻ địa điểm.

## ✅ Đã xong trước đó (12/10/2026)
- Âm thanh: kho tiếng Kenney + nghe thử / dừng trong editor, nghe tiếng tổng hợp, nhạc lặp liền.
- Ngập đường + triều cường (thẻ 🗺️ Bản đồ → 🌊 Đường ngập, thẻ ⚖️ Cân bằng → 🌊), hủy đơn vì ngập (chưa lấy hàng, không trừ sao).
- Bảng cheat `?cheat` (chỉ localhost).
- Xe buýt dừng khi bị chắn / bóp còi; người đi bộ né vật cản nhẹ nhàng; biển + vòng xanh ở trạm xe buýt; hộp thoại trạm xổ theo tuyến;
  công an phạt cản trở giao thông (đứng chắn xe 15 phút → đưa vào lề, phạt nguội 100k); thanh cuộn mảnh; cỡ túi theo số ô.
