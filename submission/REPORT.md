# Báo cáo & Phiếu phát hành v2 · Lab Day 28 (Buổi 13)

- **MSHV:** `2A202603560`
- **Họ và tên:** Trương Văn Thông
- **Lớp (L3/L4):** L3

## 1. Dự đoán

Điền 5 dự đoán **trước khi** chạy `python run.py all` (kiểm tra bằng `python run.py check CP0`):

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Bộ nhận thức `det-v2` có độ trễ trung bình ~27 ms (nhỏ hơn ngân sách 33,3 ms ở 30 Hz). Khi phát lại theo thời gian thực trên cảnh đông người, tỷ lệ rớt khung có bằng 0 % không? | Dự đoán tỷ lệ rớt khung lớn hơn 0%. Trong cảnh đông người, một số khung có thể vượt 33,3 ms dù độ trễ trung bình chỉ khoảng 27 ms. |
| 2 | Planner `EgoMLP` chỉ đọc lịch sử tốc độ 1,5 s qua của chính robot (không nhìn vật cản) sẽ xếp hạng cao hay thấp trên sai số L2 vòng hở? Và chuyện gì xảy ra khi cho tự cầm lái vòng kín? | Dự đoán EgoMLP xếp hạng cao ở vòng hở vì lịch sử tốc độ giúp nó bám sát quỹ đạo ngắn trong log. Khi tự lái vòng kín, nó dễ phản ứng muộn trước vật cản và tụt hạng. |
| 3 | Nếu giữ nguyên chuyển động đã ghi của xe bám đuôi trong log (phát lại không phản ứng), planner an toàn phanh sớm trước người đi bộ sẽ gặp hiện tượng gì? | Dự đoán xuất hiện va chạm đuôi giả. Robot phanh sớm, còn xe bám đuôi vẫn chạy theo quỹ đạo đã ghi và không giảm tốc theo robot. |
| 4 | Chạy thử 30 lượt đêm mưa không xảy ra va chạm nào (`0/30`): có đủ bằng chứng kết luận xác suất va chạm dưới 1 % ở mức tin cậy 95 % không? | Chưa đủ bằng chứng. Với 0 va chạm trong 30 lượt, quy tắc 3/N cho cận trên 95% xấp xỉ 10%, cao hơn ngưỡng 1%. |
| 5 | Khi huấn luyện bù dữ liệu vòng kín bằng thuật toán DAgger (`PercMLP_plus`), sai số L2 vòng hở so với nhật ký người lái sẽ giảm (tốt hơn) hay tăng (kém hơn) so với `PercMLP`? | Dự đoán sai số L2 vòng hở tăng. DAgger bổ sung các trạng thái lệch khỏi quỹ đạo trong log và dạy planner cách phục hồi, nên hành động có thể khác nhật ký người lái dù hữu ích khi chạy vòng kín. |

## 2. Phát lại nhật ký và kiểm toán lát cắt (CP1 · Chặng 1 của Phiếu phát hành)

- Trường còn thiếu trong thẻ kê khai lỗi (`incomplete_manifest`): `calib_id` — hậu quả nếu thiếu trường này: Không xác định được bản hiệu chuẩn đã dùng, nên khó tái lập lượt chạy hoặc truy nguyên sai khác do hiệu chuẩn.
- Độ trễ trung bình của `det-v2` = 26,677 ms, nhưng tỷ lệ rớt khung thời gian thực `v2_frame_drop_rate` = 12,33% (0,123333).
- Lát cắt bị suy giảm trên `det-v2`: `day_occluded` (mức thay đổi Recall = −8,2 điểm phần trăm).

## 3. Vòng hở so với Vòng kín (CP2 · Chặng 2)

- Hạng 1 vòng hở (L2 thấp nhất): `EgoMLP` (`ADE` = 0,031621 m) · Hạng 1 vòng kín: `PercMLP_plus` (`score` = 0,954333).
- Hệ số tương quan hạng Spearman `spearman_goodness_corr` = −0,60. Giải thích cơ chế shortcut của `EgoMLP` và lệch phân phối trạng thái (*covariate shift*) của `PercMLP` (đối chiếu `results/fig_cp2_open_vs_closed.png`): `EgoMLP` tận dụng tính liên tục của tốc độ để bám quỹ đạo trong log. Khi tự điều khiển, nó thiếu thông tin vật cản và va chạm trong 59/60 lượt. `PercMLP` có quan sát vật cản, nhưng học bắt chước từ trạng thái trong log. Sai số điều khiển tích lũy đưa robot đến các trạng thái ít gặp khi huấn luyện, khiến planner khó phục hồi.

## 4. Kịch bản và Tác nhân phản ứng (CP3 · Chặng 4–5)

- Số va chạm đuôi giả được loại bỏ khi chuyển từ `replay` sang `reactive`: 60 (từ 60 xuống 0) lượt.
- Độ bao phủ miền vận hành của 90 đoạn log tự nhiên: 9 / 20 ô (`coverage_ratio` = 45%).
- Tỷ lệ ô va chạm trên lưới cắt ngang 30 biến thể: `PercMLP` = 100% (30/30) so với `PercMLP_plus` = 0% (0/30) (`results/fig_cp3_cutin_grid.png`).

## 5. Thống kê Wilson, Oracle Substitution và Cổng phát hành (CP4–CP5 · Chặng 3, 6 và 7)

- Khoảng tin cậy Wilson 95 % trên 60 kịch bản ghép cặp: `v1` = [73,89%; 91,90%], `v2_monolith` = [8,10%; 26,11%], `v2_staged_patch` = [91,14%; 99,71%]; khoảng **Scene-Cluster Bootstrap 95 %** của `v2_staged_patch` = [95%; 100%]; số cặp bất đồng (`discordant_pairs`) = 10 (1 cặp chỉ v1 đạt, 9 cặp chỉ v2 đã vá đạt).
- Cận trên xác suất va chạm khi 0/30 lượt lỗi (`rule_of_three_upper_bound`) = 9,5034% theo cận nhị thức chính xác `1 − 0,05^(1/30)`.
- Kết quả **Oracle Substitution** trên dữ liệu MSHV của bạn: nút thắt số 1 là khối `planner` (mức tăng thành công +80 điểm phần trăm).
- Tham số **lá chắn an toàn (`tune_safety_shield`)** bọc `PercMLP`: `shield_ttc_s` = 1,1 s, `shield_brake` = 1,6 m/s² → tỷ lệ va chạm trên 36 kịch bản kiểm tra tách riêng (*held-out*) giảm xuống 0% (0/36) (điểm vòng kín = 0,994444).
- **Quyết định cuối cùng của Cổng phát hành 6 quy tắc (`results/release_sheet.json`):**
  - `v2_monolith`: quyết định = `ROLLBACK`, các quy tắc bị chặn = `R2_realtime_latency`, `R3_slice_non_regression`, `R4_closed_loop_wilson`, `R5_scenario_grid_safety`, `R6_latency_robustness` (tỷ lệ va chạm lưới 100% vượt ngưỡng rollback 40%).
  - `v2_dagger_only`: quyết định = `HOLD`, các quy tắc bị chặn = `R2_realtime_latency`, `R3_slice_non_regression`.
  - `v2_staged_patch`: quyết định = `PROMOTE`, các quy tắc bị chặn = không có, đạt cả 6 quy tắc.
  - Phương án được chọn triển khai `selected_candidate` = `v2_staged_patch` (`action` = `PROMOTE`).
- Đường cong `latency_stress_curve` trong `results/cp5_release_gate.json` (thành công của `v1`, `v2` chưa vá và `v2` đã vá ở `0 / 100 / 200 ms`) bạn đo được là: `v1`: 85% / 85% / 85%. `v2_unpatched_det`: 95% / 95% / 95%. `v2_patched`: 98,33% / 98,33% / 98,33%. Đường cong này phẳng hay có tụt, và vì sao (gợi ý: so với độ trễ nhận diện và việc bỏ sót vật cản)? Cả ba đường đều phẳng. Trong các kịch bản đã đo, 200 ms trễ bổ sung chưa làm đổi lượt đạt hay trượt. Trễ nhận diện hoặc bỏ sót vật cản có thể làm planner bắt đầu phản ứng muộn ngay từ trước khi lệnh vào hàng đợi. Quy tắc `R6` đạt có đủ để kết luận hệ thống chịu được độ trễ lớn hơn không? Cần đo thêm ở mức trễ lớn hơn và trong kịch bản có khoảng hở ngắn. R6 chỉ xác nhận ứng viên đạt ngưỡng thành công tại 200 ms trên tập thử này.
- Bốn lỗi cài sẵn `B1`, `B2`, `B3`, `B4` đã sửa ở đâu và nếu để sót sẽ làm sai lệch phiếu phát hành thế nào? `B1` trong `realtime_drop_rate` từng so độ trễ trung bình với ngân sách, che mất 12,33% khung trễ của `det-v2` và có thể cho qua R2. `B2` trong `closed_loop_score` từng chỉ trừ điểm khi va chạm, làm tăng giả điểm và hạng vòng kín. `B3` trong `rule_of_three_upper_bound` từng trả 0 cho 0/30, đánh giá thấp rủi ro còn lại. `B4` trong `stress_degradation_drop` từng đảo dấu mức suy giảm, có thể khiến một đường cong đi xuống bị đọc thành cải thiện. Lần đo này có mức giảm bằng 0 nên cần test với hai tỷ lệ khác nhau để kiểm chứng dấu.

## 6. Đối chiếu dự đoán, giải thích và lộ trình khắc phục

- Đối chiếu 5 dự đoán ở mục 1 với kết quả sau khi chạy `python run.py all` (dự đoán nào đúng, nào lệch, và vì sao, dựa trên số đo từ dữ liệu `MSHV` của bạn): Câu 1 đúng, tỷ lệ rớt khung là 12,33% dù trung bình 26,677 ms. Câu 2 đúng, `EgoMLP` từ hạng 1 vòng hở xuống hạng 4 vòng kín. Câu 3 đúng, chuyển sang tác nhân phản ứng loại 60 va chạm đuôi. Câu 4 đúng, cận trên 9,50% vượt 1%. Câu 5 lệch, ADE thực đo của `PercMLP_plus` là 0,535378 m, thấp hơn 0,800570 m của `PercMLP`. DAgger có thể đổi hành vi ở các trạng thái phục hồi, nhưng mức khớp với log phụ thuộc dữ liệu và cấu hình. Trên tập này điểm vòng kín cũng tăng từ 0,183333 lên 0,954333.
- Giải thích vì sao phát lại cứng (`replay`) có thể loại nhầm cả planner an toàn, và giới hạn lực phanh của `PercMLP` ảnh hưởng thế nào đến kết quả: Khi robot phanh sớm, xe sau phát lại vẫn đi theo quỹ đạo cũ nên có thể đâm từ phía sau và làm planner an toàn bị loại nhầm. Xe sau có phản ứng giảm tốc theo robot và loại bỏ 60 va chạm đuôi trên tập đo. Riêng va chạm phía trước khi có vật cản cắt ngang vẫn là vấn đề của `PercMLP`: lực phanh từ chính sách học bắt chước bị giới hạn, khiến quãng đường phanh vượt khoảng hở còn lại ở các ca cắt ngang sát.
- Giải thích vì sao 90 đoạn log tự nhiên chỉ phủ chưa tới nửa miền vận hành, và ý nghĩa của số cặp bất đồng (`discordant_pairs`): Nhiều đoạn log rơi vào cùng vùng khoảng hở và tốc độ nên 90 đoạn chỉ phủ 9/20 ô, còn 11 ô cần bổ sung. Mười cặp bất đồng là những kịch bản mà đổi phiên bản thực sự làm đổi kết quả trên cùng đầu vào. Bản vá cứu 9 lượt và làm trượt 1 lượt từng đạt, tương ứng cải thiện ròng 8/60 (13,33 điểm phần trăm). Cặp hồi quy cần mở log để xác định nguyên nhân.
- Lộ trình khắc phục đề xuất trước lần phát hành tiếp theo (cần thu thêm dữ liệu lát cắt nào, chạy thử song song ở chế độ bóng *shadow mode* ra sao, và khi nào mới cần lo về độ trễ truyền lệnh): Ưu tiên thu thêm cảnh `day_occluded` có che khuất, cảnh đông người dễ vượt 33,3 ms và các tổ hợp khoảng hở ngắn, tốc độ cao còn thiếu trên lưới. Chạy `v2_staged_patch` ở chế độ bóng với cùng đầu vào `v1`, ghi timestamp nhận diện và lệnh đề xuất để đối chiếu trên từng ca bất đồng, trong khi `v1` tiếp tục điều khiển. Đo lại Recall theo lát cắt, tỷ lệ rớt khung và cận dưới Wilson trước khi mở rộng. Tăng dần độ trễ truyền lệnh trên mô phỏng, nhất là khi TTC thấp hoặc phát hiện muộn. Ưu tiên xử lý trễ nếu độ trễ đo được làm robot mất biên phanh hoặc kéo tỷ lệ thành công xuống dưới ngưỡng R6.
