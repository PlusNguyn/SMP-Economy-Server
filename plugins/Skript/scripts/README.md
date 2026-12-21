# Bộ Skript sự kiện Survival SMP

**Tương thích đã kiểm tra:** Paper 26.3, Skript 2.17.2, Vault 1.7.3 và EssentialsX 2.22.0. Vault đã kết nối với Essentials Economy trong lần thử nghiệm. `tiemnang.sk` dùng lệnh attribute modifier vanilla (`minecraft:max_health`, `attack_damage`, `armor`, `movement_speed`, `luck`), không cần SkQuery.

## Cài đặt

1. Sao lưu `plugins/Skript/scripts`.
2. Chép tất cả 25 file `.sk` trong thư mục này vào `plugins/Skript/scripts`.
3. Tắt những bản sự kiện cũ đang hoạt động dưới dạng `.sk`, để mỗi sự kiện chỉ có một script xử lý. Các file đuôi `.sk.disabled` không cần chép lên server.
4. Kiểm tra tên world ở đầu `EventManager.sk` (`em-world`, `em-dimension`), `supplydrop.sk` (`world`), `nightboss.sk` (`world`), `kienthiet.sk` (`world`) và `hardwither.sk` (`time-world`). Giá trị mặc định là `world` và `minecraft:overworld`.
5. Khởi động lại server hoặc chạy `/sk reload all`. Khi reload, các hòm tiếp tế còn lại được thu hồi.
6. Chạy `/eventmanager status`. Nếu biết ngày Minecraft hiện tại, đặt bộ đếm đúng bằng `/eventmanager setday <ngày>` để pha `mod(ngày, 8)` khớp lịch server.

Các hàm trong `EventManager.sk` gọi trực tiếp hàm global của `nightboss.sk`, `supplydrop.sk`, `boithu.sk`, `cauca.sk`, `randomeffect.sk`, `truyna.sk` và `kienthiet.sk`. `muagiai.sk`, `sukientuan.sk`, `bian.sk`, `phamchat.sk`, `cauca.sk`, `supplydrop.sk` và `xoso.sk` dùng hàm từ `cuocdoi.sk`, `phamchat.sk`, `cauca.sk`, `tiemnang.sk`, `vongquay.sk` và `sukientuan.sk`; `cauca.sk` và `phamchat.sk` đồng thời đọc chỉ số May Mắn từ `tiemnang.sk`. Hãy giữ tất cả các file này cùng bật.

## Lịch sự kiện (Chu kỳ 8 ngày Mặt Trăng — `mod(ngày, 8)`)

- **Pha 0 (Trăng Tròn):** Ban ngày nghỉ; **19:00 → 18:00 Pha 1** kích hoạt **Chúc Phúc Nguyệt Thần** (ban Hồi Phục I, Kháng Cự I và Sức Mạnh I).
- **Pha 1:** **06:00 → 18:00** tiếp tục hưởng buff Nguyệt Thần; không mở thêm sự kiện mới (Ngày Nghỉ / Farm tự do).
- **Pha 2:** **06:00 → 18:00** chọn ngẫu nhiên **Bội Thu (50%)** hoặc **Hội Câu Cá (50%)**. Hệ số tỉ lệ đồ hiếm: x2 (75%) hoặc x3 (25%; **50%** trong Tuần Lễ Vận May).
- **Pha 3:** **06:00 → 18:00** **Ngày Nghỉ** hoàn toàn.
- **Pha 4 (Trăng Non):** Ban ngày nghỉ; **19:00 → 06:00 Pha 5** kích hoạt **Đêm Trăng Máu (75%)** hoặc **Đêm Kinh Hoàng (25%)**. Chỉ cấm ngủ khi còn boss sống; kết thúc lúc bình minh.
- **Pha 5:** **06:00 → 18:00** **Ngày Nghỉ** hồi phục sau đêm boss.
- **Pha 6:** **06:00 → 18:00** xoay vòng 1:1 giữa **Truy Nã Treo Thưởng** và **Ngày Kiến Thiết**.
- **Pha 7:** **06:00 → 18:00** **Hòm Thính Tiếp Tế** (Supply Drop), đếm ngược 60 giây từ 06:00 rồi thả tối đa 3 hòm, tự thu hồi sau 30 phút thực (hoặc khi đã lấy sạch đồ). Chuột phải với chai kinh nghiệm tiếp tế để nhận trực tiếp 3–11 điểm XP.
- **Mỗi 2 giờ thực:** Sự Kiện May Rủi (`/mayrui`); bộ đếm tạm dừng khi không có người chơi hoặc đang có sự kiện chính.
- **Mỗi 10 phút thực:** Xổ Số May Mắn.
- **Mỗi Mùa Giải (8 ngày trong game, đồng bộ `{season::cycle}`):** Tự động làm mới **Vòng Quay 12 Ô** (`/vongquay`), bốc ngẫu nhiên Ô 1 (Vật Phẩm Đặc Biệt) + Ô 2 (Vật Phẩm Quý), xáo trộn 12 ô, reset lượt quay về `0/12` và phát thông báo toàn server.
- **Mỗi Mùa Giải (1 lần ngẫu nhiên, ưu tiên Pha 3 — Ngày Nghỉ):** **Thần Tài Giáng Trần** (`thantai.sk`), triệu hồi Piglin Bạo Chúa Khổng Lồ (scale `2.5`, full giáp vàng, `Glowing`, hiền hòa không đánh trả, miễn nhiễm lửa & biến dị Overworld) mang quỹ **`200.000$`** / **`10.000 HP`** tồn tại tối đa `10 phút thực` (`+20.000$` kết liễu, chống auto-click và kháng đẩy lùi 95%).

Mỗi thời điểm chỉ có tối đa một sự kiện chính chạy trên `EventManager`. `/eventmanager status` hiển thị sự kiện hiện tại, ngày, pha chu kỳ (`0..7`), pha giờ game và sự kiện Pha 6 kế tiếp.

Mỗi lần kích hoạt, tên sự kiện được bốc ngẫu nhiên từ một bộ tên khoảng 14–15 tên (không lặp lại tên vừa dùng) để hiển thị trên thông báo, title và BossBar — ví dụ Đêm Trăng Máu có thể là *Huyết Nguyệt Giáng Lâm*, *Khải Huyền Bóng Tối*… Bộ tên nằm ở hàm khởi động của từng script (gọi `emPickVariant`).

## Cửa hàng bí ẩn và vật phẩm vòng quay

Mở `/bian` (hoặc `/sukien` → Cửa hàng bí ẩn). Mỗi mùa 8 ngày Minecraft, toàn server dùng chung 2 vật phẩm đặc biệt khác nhau, 1 trang bị hiếm (Chùy, Đinh ba hoặc Cánh cứng) và 7 gói tiếp tế khác nhau. Mỗi người mua mỗi món ở hàng trên tối đa một lần. Hạn mức tính theo UUID và đặt lại khi đổi mùa. Nạp lại trong mùa giữ nguyên hàng và số lượt đã mua. Bản cũ chưa lưu lịch sử mua nên hạn mức được tính từ lúc nâng cấp.

Nhấp trái mua một gói. Pháo hoa giá 2.600$/64, tối đa 3 gói. Táo vàng thường 80.000$/64, tối đa 2 gói. Chai kinh nghiệm 18.000$/64, tối đa 1 gói. Các gói tiếp tế còn lại mua được nhiều lần.

Ô 1 của vòng quay chọn độc lập từ cùng 12 món đặc biệt mỗi mùa (8 ngày trong game). Hai loại vé xổ số dùng một lần, tách khỏi quỹ chung và vé quay miễn phí. Lá Bài Gian Lận đã phát vẫn dùng được, nhưng mỗi phôi rèn chỉ áp dụng tối đa 1 lá (không cộng dồn nhiều lá lên cùng một phôi).

| Vật phẩm | Giá | Cách dùng |
|---|---:|---|
| Bùa Hộ Mệnh | 45.000$ | Texture riêng (`survival_events:bua_ho_menh`). Mang trong túi hoặc gắn trước, giữ túi đồ, giáp và XP khi chết một lần. |
| Vé Số Thường | 15.000$ | Chuột phải mở kỳ riêng đủ 7 hạng theo tỉ lệ xổ số định kỳ. |
| Vé Số Hoàng Kim | 60.000$ | Chuột phải mở kỳ riêng từ 48.000$ đến 1.000.000$. Cực Hiếm 90% (48.000$), Huyền Thoại 6,75% (60.000–79.999$), Siêu Cấp 2,5% (80.000–250.000$), Độc Đắc 0,75% (1.000.000$). |
| Bùa Bảo Hiểm Cược Đôi | 25.000$ | Mang theo hoặc gắn trước, tự hoàn 50% giá trị phôi khi vỡ phôi ở chế độ **Rèn Đôi** của `/ren`. Lượt test không tiêu bùa. |
| Cuộn Rèn Miễn Phí | 18.000$ | Chuột phải trước khi mở đe, sửa đồ hoặc ép sách một lần với 0 XP. |
| Bùa Tĩnh Lặng | 12.000$ | Chuột phải để chặn rung động của người dùng trong 5 phút. |
| Mồi Câu Huyền Thoại | 35.000$ | Trong 10 phút, x2 tỉ lệ 3 phẩm dưới Thủy Thần, mỗi cá có 5% thêm sách, 5% thêm kho báu. |
| Lệnh Bài Bội Thu Cá Nhân | 30.000$ | Trong 30 phút, 50% cơ hội thêm một lượt sản vật thường từ quặng tự nhiên hoặc cây trồng chín hợp lệ. |
| Rương Mù Định Mệnh | 10.000$ | Chuột phải mở, 12% trúng Totem, thỏi Netherite hoặc táo vàng phù phép, 33% hoàn 10.000$, 55% chậm, mù hoặc đói trong 60–120 giây. |
| Cần Câu Hồi Hương | 20.000$ | Chuột phải để dịch chuyển về nhà (`/home`). Dùng một lần rồi biến mất; cần đặt nhà trước bằng `/sethome`. |
| Dịch Chuyển Thú Cưng | 20.000$ | Quả cầu (`survival_events:dich_chuyen_thu_cung`; trứng sau khi thu hồi dùng bản đèn xanh `dich_chuyen_thu_cung_active`): chuột phải vào thú cưng đã thuần hóa của bạn (chó, mèo, vẹt, ngựa, lừa, la, cáo, ...) để thu hồi thành trứng thú cưng (giữ nguyên tên, màu vòng cổ, biến thể, máu, chủ sở hữu...), rồi chuột phải xuống mặt đất để thả ra tại nơi muốn (dùng một lần). |
| Lá Bài Gian Lận | 50.000$ | Chuột phải để ép lần đập búa `/ren` tiếp theo (Rèn Thường hoặc Rèn Đôi) chắc chắn thành công. Mỗi phôi rèn chỉ áp dụng tối đa 1 lá. |
| Khiên Phản Đòn | 55.000$ | Cầm trên tay hoặc đeo tay phụ: giảm 50% sát thương nhận vào và phản 30% sát thương gốc lên kẻ tấn công, mỗi điểm phản tốn 1 độ bền (tổng phản tối đa 64 sát thương = 64 độ bền, hết thì chỉ còn giảm sát thương; khiên vỡ khi hết độ bền thật). Tự kích hoạt (trừ sát thương Gai). |

Thời gian của ba hiệu ứng cá nhân chỉ tính khi online. Xem thời gian còn lại tại `/vongquay`. Cấu hình giá và số lượng gói tại `on load` trong `bian.sk`.

## Sửa nhanh bằng tiền

`/suado` hoặc `/suanhanh` mở danh sách trang bị có phù phép Sửa Chữa bị hao độ bền. Nhấp trái vào món để sửa đầy theo giá hiển thị. Khi đồ cầm tay hoặc đang mặc còn dưới 50 độ bền, trò chơi gợi ý sửa tối đa một lần mỗi phút cho từng loại. Người chơi có thể mở menu sớm hơn. Phù phép Sửa Chữa vẫn hồi độ bền khi nhặt XP như bình thường.

Giá mỗi điểm thiếu tính bằng tiền Vault, gỗ 5$, đá 7$, sắt 8$, vàng 10$, kim cương 10$ (tối đa 15.000$), Netherite 15$ (tối đa 25.000$), cánh cứng 40$, chùy và đinh ba 15$, trang bị khác 8$.

## Nhiệm Vụ Mùa Giải (8 ngày = 1 tuần trăng) & `/sukien`

`muagiai.sk` tự động bốc ngẫu nhiên không lặp (tránh 5 chủ đề gần nhất trong `{season::history::*}`) trong **10 chủ đề** theo `cycle = floor(day / 8)`, mỗi chủ đề có **4 mốc Đồng / Bạc / Vàng / Kim Cương** nhận qua `/sukien` (Slot 3); mốc **Kim Cương** trao **vật phẩm VIP** riêng của mùa. Mỗi chu kỳ, chủ đề còn được gán một **biệt danh ngẫu nhiên** (`{season::alias}`, bốc từ 10 tên mỗi chủ đề, không lặp tên vừa dùng) hiển thị trên thông báo và giao diện; tên gốc vẫn giữ trong `/muagiai info` và `/muagiai set`. Khi sang chu kỳ mới, hệ thống quét `{season::progress::*}` trao danh hiệu + tiền/quà đua **Top 1 - 3 Mùa Giải** (`50.000$ / 30.000$ / 15.000$` kèm Vé Quay, Mảnh Tiềm Năng, vật phẩm đặc biệt; quà chưa trao được — do người chơi offline hoặc túi đồ đầy — được lưu vào danh sách chờ, trao khi vào lại qua `on join` hoặc bằng `/muagiai nhan`; không rơi xuống đất):

1. **Mùa Săn Bắn (`40 / 100 / 280 / 500`):** Hạ quái tự nhiên (chặn Spawner / Spawn Egg; quái trong `NEW_MOON` tính `x2` điểm). VIP Kim Cương: **Kiếm Netherite Huyết Nguyệt**.
2. **Mùa Khai Mỏ (`80 / 200 / 550 / 1.050`):** Đào quặng tự nhiên (chặn Silk Touch và block người chơi đặt). VIP Kim Cương: **Cúp Netherite Địa Tâm** (đào 3x3).
3. **Mùa Nông Nghiệp (`120 / 300 / 800 / 1.500`):** Thu hoạch nông sản chín (`age=7` / `age=3`, bí ngô / dưa hấu tự nhiên). VIP Kim Cương: **Cuốc Ruộng Thần Nông** (thu hoạch 3x3).
4. **Mùa Ngư Phủ (`20 / 50 / 140 / 250`):** Câu cá thành công (cả 4 phẩm cá quý tính `x3` tiến độ). VIP Kim Cương: **Cần Câu Hải Vương** (tự kéo khi cá cắn).
5. **Mùa Thám Hiểm (`3.000 / 8.000 / 22.000 / 40.000` block + `1 / 2 / 5 / 8` rương):** Di chuyển đường dài (chặn dịch chuyển) + mở Hòm Thính hoặc rương tự nhiên có loot table. VIP Kim Cương: **Giày Netherite Lữ Khách**.
6. **Mùa Đại Chiến (`50 / 130 / 400 / 700`):** Hạ quái ở Nether/The End (`+2đ`), Đêm Trăng Máu/Kinh Hoàng (`+5đ`), hạ Boss Đêm (`nightboss.sk`, `+50đ`) hoặc hoàn thành Truy Nã (`truyna.sk`, `+25/+50đ`). Thưởng gồm **Mảnh Tiềm Năng** (thức tỉnh miễn phí tại `/tiemnang`), sách Bảo Vệ IV / Vô Tận, giáp Netherite và Totem. VIP Kim Cương: **Giáp Ngực Chiến Thần**.
7. **Mùa Thương Nhân & Kho Báu (`30 / 80 / 250 / 500`):** Săn hoặc bán Kim Loại Quý & Cá Quý qua `/banpc`, `/banca` (`+5/+20/+50đ`, chống tính trùng lặp) + mở Hòm Thính (`+30đ`). Thưởng gồm **Vé Quay /vongquay** (dùng lượt miễn phí), Vật Phẩm Đặc Biệt và khối khoáng sản. VIP Kim Cương: **Mũ Netherite Chiêu Tài**.
8. **Mùa Kiến Thiết & Chế Tạo (`100 / 200 / 400 / 1.000`):** Đặt block xây dựng đã chế tác (`+1đ`, chống đập-đặt lại cùng vị trí) & chế tạo khối kim loại / bánh ngọt / giáp & dụng cụ Kim Cương / Beacon / Conduit / nâng cấp Netherite (`+3..+30đ`, chống tháo-ghép lại khối kim loại). VIP Kim Cương: **Rìu Đại Kiến Trúc Sư** (chặt cây hàng loạt).
9. **Mùa Giả Kim & Phù Phép (`50 / 130 / 400 / 700`):** Phù phép đồ (`+10đ`, mốc 30 cấp `+25đ`), ghép đồ trên Đe (`+15đ`, hỗ trợ cả Cuộn Rèn Miễn Phí) và pha thuốc hoàn chỉnh (`+5đ/bình`). VIP Kim Cương: **Quần Pháp Sư Cổ Ngữ**.
10. **Mùa Chăn Nuôi & Thuần Hóa (`40 / 100 / 300 / 550`):** Nhân giống động vật (`+5đ`), cắt lông cừu / thu hoạch mật ong tổ ong (`+2đ`) và thuần hóa thú cưỡi / thú cưng (`+20đ`). VIP Kim Cương: **Xẻng Netherite Địa Chủ** (xúc đất 3x3).

## Sự Kiện Tuần (Chu kỳ 8 ngày đồng bộ `{em::day}`) & `/sukientuan`

`sukientuan.sk` vận hành song song với Mùa Giải theo `cycle = floor(day / 8)`, xoay vòng **6 Sự Kiện Tuần** mang lại **Buff Toàn Server** kèm bảng **Đua Top Đóng Góp Tuần 1 - 3** riêng (tách biệt hoàn toàn với 3 mốc cá nhân của Mùa Giải; quà Top chưa trao được do offline hoặc túi đầy được giữ chờ và trao qua `on join` hoặc `/sukientuan nhan`). Giống Mùa Giải, mỗi tuần có thêm biệt danh ngẫu nhiên (`{weekly::alias}`, 10 tên mỗi chủ đề) hiển thị trên thông báo và giao diện:

1. **Tuần Lễ Rèn Đúc (Blacksmith Week):** Giảm **50%** cấp độ XP khi dùng Đe (Anvil) và nhận **+50%** XP khi nung quặng/nấu ăn trong lò; đóng góp qua ghép Đe & nung lò.
2. **Tuần Lễ Hưng Thịnh (Prosperity Week):** Cộng thêm **+20%** XP kinh nghiệm rơi ra từ mọi nguồn; đóng góp qua đào quặng, hạ quái, câu cá & nhân giống.
3. **Tuần Lễ Săn Đêm (Night Hunter Week):** Tăng **+25%** sát thương lên quái vật ban đêm & tại Nether/The End; quái vật rơi thêm tiền Vault & XP.
4. **Tuần Lễ Vận May (Fortune Week):** Tăng **x1.25** tỉ lệ rơi đồ hiếm (Kim Loại Quý & Cá Quý, trừ Thủy Thần) + Luck I, giảm **20%** thời gian chờ Sự Kiện May Rủi (`/mayrui`) và tăng cơ hội kích hoạt sự kiện thưởng (x3 Kinh Tế, tỉ lệ Boss/Hòm Thính/Lò Rèn).
5. **Tuần Lễ Thám Hiểm & Kiến Thiết (Pioneer Week):** Giảm **50%** sát thương rơi (Fall Damage), chạy nhanh (**Tốc Độ II**) trên đường mòn/khối đường & tăng tốc độ hồi thể lực; đóng góp qua di chuyển, đặt block kiến trúc & mở rương/Hòm Thính.
6. **Tuần Lễ Thu Hoạch (Harvest Week):** Cây trồng lớn nhanh hơn, nhân giống động vật nhận **x2 XP** và giảm một nửa thời gian hồi sinh sản của thú nuôi; đóng góp qua thu hoạch & nhân giống.

## Lệnh chính

- `/scoreboard` (`/sb`): bật/tắt bảng Scoreboard bên phải màn hình (`SkBee FastBoard`: Rank, Tiền rút gọn, Giờ chơi, Mùa & Chu kỳ 8 ngày, Mốc cày cuốc tiếp theo, Sự kiện đang diễn ra; không hiện domain; tùy chọn K/D qua `sb-show-kd` trong `scoreboard.sk`). Tắt mục `scoreboard` trong `TAB/config.yml` để tránh xung đột.
- `/sukien` (`/events`, `/season`): mở menu GUI tổng hợp 4 hàng tinh gọn (Trạng thái & Lịch 8 Pha ở `/sukien lich`, Mùa Giải, Sự Kiện Tuần, Tiềm Năng, Minigame, Thần Tài, Cửa Hàng Bí Ẩn và Chuột phải bán nhanh `/banpc` / `/banca`)
- `/sukientuan` (`/tuankle`, `/weekly`): mở GUI 6 Sự Kiện Tuần, Buff Toàn Server & BXH Đóng Góp Tuần; `/sukientuan top|nhan|info|set <1..6>|reset|add ...`
- `/muagiai [top|nhan|info|set <1..10>|reset|add|addchest|vip|give]`: xem BXH, nhận quà Top, xem/quản trị Mùa Giải; `/muagiai vip <1..10> [player]` cấp vật phẩm VIP mùa; `/muagiai give <player> <ticket|shard|charm> [số lượng | mã]` cấp lẻ Vé Quay, Mảnh Tiềm Năng hoặc Vật Phẩm Đặc Biệt (mã bỏ trống = ngẫu nhiên, ví dụ `charm home_rod`)
- `/eventmanager status`, `/eventmanager gui` (bảng điều khiển GUI admin), `/eventmanager start <newmoon|fullmoon|supply|harvest|fishing|bounty|builders|random>`, `/eventmanager stop`, `/eventmanager setday <ngày>`
- `/truyna` (`/bounty`): mở GUI Bảng Truy Nã & Top 5 Thợ Săn; `/truyna start|stop`
- `/kienthiet` (`/buildersday`), `/kienthiet start|stop`
- `/homthinh` (`/supplydrop`): mở GUI tọa độ, khoảng cách & trạng thái Hòm Thính; `/homthinh start|stop`
- `/boithu` / `/phamchat`: mở GUI trạng thái Bội Thu, tỉ lệ rơi kim loại quý (mỗi quặng quay độc lập cả 3 bậc — Vàng: Mithril `2%`/Adamantite `0,25%`/Orichalcum `0,02%`; Kim Cương: `4%`/`0,6%`/`0,08%`; Ancient Debris: `8%`/`1,5%`/`0,25%`, trước hệ số Bội Thu/May Mắn/Tuần) & bảng giá gốc 3 loại kim loại (Mithril `1.500$`, Adamantite `5.000$`, Orichalcum `10.000$`); nông sản và ngọc lục bảo không còn phẩm chất; `/banpc` hoặc `/banpc tay`; `/laybo <mithril|adamantite|orichalcum>` (quyền `admin.vatpham`); `/donmodelcu [all|<player>]` dọn item model vàng/kim cương cũ (`survival_events:vang_*`/`kimcuong_*` đã xoá khỏi gói texture, tự động chạy khi người chơi vào server; quyền `admin.vatpham`); đào được Orichalcum broadcast log `[Khai Mỏ]` 1 dòng kèm title + âm thanh cho toàn server, Mithril/Adamantite chỉ action bar cho người đào
- `/bannhanh` (`/autosell`): mở GUI chọn loại vật phẩm rác/quặng phổ thông (Đá Cuội, Đá, Đá Sâu, Diorite, Andesite, Granite, Tuff, Netherrack, Đất, Sỏi, Than, Quặng Đồng/Sắt/Vàng Thô, Lapis, Redstone, Thạch Anh Nether) để tự động bán ngay khi nhặt vào túi; `/bannhanh on` / `/bannhanh off` bật/tắt. Thuê `20.000$`/1 ngày game, sang ngày mới tự trừ phí gia hạn hoặc tạm ngắt kèm thông báo nếu không đủ tiền
- `/kylucca` (`/cauca`, `/choica`): mở GUI Kỷ Lục, bảng giá cá & nút bán nhanh; `/banca`. Tỉ lệ gốc mỗi lần kéo trúng cá là Đột Biến 8,5%, Khổng Lồ 4%, Thủy Quái 2%, Thủy Thần 0,5%. Thưởng tỉ lệ chỉ áp dụng cho 3 phẩm đầu. Thủy Thần nặng 150–1.000 kg, giá 1.000$/kg. Trước thưởng cần và mũ, 1% cá Thủy Thần đạt 1 triệu. Giá bán sau thưởng tối đa 1.000.000$/con.
- `/mayrui` (`/hieuung`): mở GUI Sự Kiện May Rủi (*Phúc Họa Song Hành* — 6 Buff 10 phút + 6 Debuff 2 phút, BossBar đếm ngược theo Buff, tẩy Debuff 25.000$ giữ nguyên Buff); `/randomeffect start|clear`
- `/xoso`: mở GUI Xổ Số May Mắn (Độc Đắc `1.000.000$` tỉ lệ `0.5%`, các giải còn lại ngẫu nhiên theo khoảng để cạnh tranh Kỷ Lục), **Quỹ Jackpot Cộng Dồn** (rèn hụt góp 10%–50% giá trị phôi, phần chưa trúng tự giữ sang kỳ sau đến khi có người nổ hũ) & bảng 7 hạng giải; `/xoso start`, `/xoso resetrecord`
- `/vongquay` (`/quay`, `/spin`, `/luckywheel`): mở GUI Vòng Quay 12 Ô (1 kỳ = 1 mùa trong game / 8 ngày, tối đa 12 lượt mỗi kỳ, lượt 1 `1.000$`, lượt 2 `Miễn phí`, lượt 3–12 tăng dần `2.000$ → 35.000$`, tổng `120.000$`, **tối đa 1 vé miễn phí mỗi kỳ, chỉ dùng được cho lượt quay thứ 3** và vé vẫn chiếm 1 lượt nên bậc giá không reset về `1.000$`, ô trúng rồi không trúng lại trong chu kỳ, tự giảm tốc quán tính & có thông báo khi reset); `/vongquay nhan`, `/vongquay reroll`, `/vongquay reset [player]`
- `/ren` (`/tinhluyen`, `/dapdo`): mở Lò Rèn Kim Loại Quý. Cầm kim loại quý trên tay (Mithril/Adamantite/Orichalcum nhận từ quặng hoặc Hòm Thính) rồi gõ `/ren` để đưa vào lò. Hai chế độ: **Rèn Thường** an toàn, tăng chậm `y = 1.0 + 0.0031·x²` (tối đa 100 bậc x32; tỉ lệ 5 chặng `98%` bậc 1–20 / `95%` 21–40 / `92%` 41–60 / `90%` 61–80 / `88%` 81–100; phí mỗi nhát = 5% giá gốc kim loại — Mithril 75$, Adamantite 250$, Orichalcum 500$ — thu cả khi trượt, phiên test miễn phí; thất bại không mất phôi, tụt 2–3 bậc) và **Rèn Đôi** `x2 → x4 → x8 → x16 → x32 → x64` (tỉ lệ `55/50/45/40/35/30%`, miễn phí búa, thất bại vỡ phôi). Thất bại ở Rèn Đôi vỡ phôi sẽ tự dùng Bùa Bảo Hiểm (nếu có) hoàn 50% giá trị và góp 10%–50% giá trị vào Quỹ Jackpot Xổ Số; Lá Bài Gian Lận ép thành công 1 lần đập búa/phôi là cách cứu vỡ phôi (Rèn Đôi) hoặc tránh tụt bậc (Rèn Thường). Thông báo theo kiểu log 1 dòng: rèn thành công thường chỉ báo người rèn, chỉ broadcast khi Rèn Thường đạt bậc 50/100, Rèn Đôi đạt bậc 5–6; dừng rèn nhận phôi hoặc vỡ phôi từ `50.000$` trở lên mới broadcast, dưới ngưỡng chỉ báo người rèn và phiên test không broadcast. Phôi nằm trong lò cho đến khi lấy ra (`/ren lay`) hoặc bán (`/banpc`), không còn bộ đếm 30 giây; đào nhiều phôi cùng lúc sẽ xếp hàng chờ; admin test: `/ren test [mithril|adamantite|orichalcum|win|cancel]`; Lá Bài Gian Lận ép 1 lần đập búa thành công cho mỗi phôi)
- `/tiemnang` (`/tn`, `/potential`): mở GUI Thức Tỉnh Tiềm Năng (nâng cấp vĩnh viễn ATK, Crit, HP, Armor, Speed, Luck; Tái Tạo hoàn trả 70%). Mảnh Tiềm Năng thức tỉnh miễn phí nhưng chỉ dùng được khi chỉ số còn dưới `60%` trần; `/tiemnang info|reset|set ...` cho quản trị
- `/nightboss spawn|kill`
- `/thantai` (`/godofwealth`, `/bossvang`): xem tọa độ, quỹ vàng còn lại & trạng thái Boss Thần Tài; `/thantai spawn|despawn|resetcycle`
- `/hardwither` (`/hw`): xem trạng thái Hard Wither; `/hardwither spawn|despawn` (quyền `hardwither.admin` hoặc `eventmanager.admin`). Một Wither được triệu hồi (đặt khối hoặc spawn) sẽ tự trở thành **Hard Wither**: nổ lớn ~9x9 khi xuất hiện, 3.000 HP, khóa trời đêm 18.000 tới khi bị hạ, kháng sát thương mũi tên/nỏ khi dưới 60% HP, mỗi 10s lao tới người chơi gần nhất trong 40 block và phá khối quanh điểm lao, mỗi 20s Sóng Xung Kích gây 50% HP tối đa (sát thương chuẩn bỏ qua giáp/kháng cự) cho người chơi trong 15 block, dưới 50% HP triệu hồi 2 Wither Skeleton mỗi 8s (giới hạn 8 con gần boss). Khi chết: nổ lớn ~9x9, trả lại thời gian cũ và thưởng trực tiếp người kết liễu 30 cấp kinh nghiệm, 100.000$ và 1 Orichalcum (túi đầy thì quặng rơi tại chỗ)

Các lệnh quản trị dùng quyền `eventmanager.admin`, `muagiai.admin`, `sukientuan.admin`, `thantai.admin`, `hardwither.admin`, `ren.admin` / `cuocdoi.admin`, `supplydrop.admin`, `nightboss.admin`, `randomeffect.admin`, `xoso.admin`, `vongquay.admin`, `truyna.admin`, `kienthiet.admin`, `tiemnang.admin` và `admin.vatpham` (lệnh `/laybo`, `/donmodelcu`). Gán các quyền quản trị này cho nhóm staff/OP theo thiết lập LuckPerms của server.

## Tệp trong gói

`EventManager.sk` điều phối lịch theo chu kỳ 8 ngày. `scoreboard.sk` hiển thị bảng Scoreboard bên phải bằng SkBee FastBoard (`/sb`) đồng bộ trực tiếp với Mùa Giải, Sự Kiện và Mốc cày cuốc. `muagiai.sk` quản lý Nhiệm Vụ Mùa Giải (10 chủ đề không lặp, 4 mốc + 10 vật phẩm VIP + đua Top 1-3) và giao diện `/sukien`. `sukientuan.sk` triển khai 6 Sự Kiện Tuần xoay vòng (Buff Toàn Server + Đua Top Đóng Góp Tuần) tại `/sukientuan`. `bian.sk` triển khai Cửa Hàng Bí Ẩn theo mùa (`/bian`). `bannhanh.sk` triển khai Bán Nhanh Tự Động theo ngày game (`/bannhanh`). `suado.sk` triển khai sửa nhanh trang bị Mending bằng tiền (`/suado`). `thantai.sk` triển khai Boss đặc biệt **Thần Tài Giáng Trần** (Piglin Brute khổng lồ mang quỹ `200.000$`). `hardwither.sk` triển khai boss **Hard Wither** tự kích hoạt khi có Wither được triệu hồi (nổ lớn, 3.000 HP, khóa đêm, kháng cung dưới 60% HP, lao phá khối mỗi 10s, Sóng Xung Kích mỗi 20s, triệu hồi Wither Skeleton dưới 50% HP, thưởng kết liễu 30 cấp + 100.000$ + 1 Orichalcum) kèm lệnh `/hardwither` (`/hw`). `tiemnang.sk` triển khai hệ thống Thức Tỉnh Tiềm Năng (`/tiemnang`) nâng cấp 6 chỉ số gốc vĩnh viễn (hỗ trợ Mảnh Tiềm Năng miễn phí) và liên kết chỉ số May Mắn sang `cauca.sk`, `phamchat.sk`. `cuocdoi.sk` triển khai Lò Rèn Kim Loại Quý (`/ren`) với 2 chế độ Rèn Thường (`y = 1.0 + 0.0031·x²`, tối đa 100 bậc x32, tỉ lệ 98/95/92/90/88%, phí 5% giá gốc/nhát, trượt tụt 2–3 bậc không mất phôi) và Rèn Đôi (`x2 → x64`, tỉ lệ 55/50/45/40/35/30%, vỡ phôi nếu thất bại), broadcast log 1 dòng chỉ ở mốc rèn cuối/dừng rèn nhận/vỡ phôi giá trị lớn, liên kết với `phamchat.sk`, `supplydrop.sk`, `vongquay.sk` (Lá Bài Gian Lận/Bùa Bảo Hiểm) và Quỹ Tích Lũy của `xoso.sk`. `nightboss.sk`, `supplydrop.sk`, `boithu.sk`, `cauca.sk`, `randomeffect.sk`, `phamchat.sk`, `truyna.sk`, `kienthiet.sk`, `vongquay.sk` và `xoso.sk` triển khai nội dung sự kiện. `commandfixes.sk`, `Rtp.sk`, `Store.sk` và `Tutorial.sk` là các script server hiện có, giữ lại trong gói cài đặt đầy đủ.

Trong thử nghiệm Paper 26.3 trước đó, Skript nạp 12 file gốc không lỗi cú pháp; đã kiểm tra điều phối trạng thái, Bội Thu/Câu Cá, thả ba hòm và metadata giá bán. Các script mới/cập nhật (`truyna.sk`, `kienthiet.sk`, `tiemnang.sk` và liên kết tại `cauca.sk`, `phamchat.sk`, `muagiai.sk`) cần nạp và kiểm tra trực tiếp trên server Paper/Skript khi cài đặt. EssentialsX 2.22.0 hiện cảnh báo server 26.3 chưa được hỗ trợ; Vault vẫn kết nối nền kinh tế thành công trong lần thử.