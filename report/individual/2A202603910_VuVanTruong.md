# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Vũ Văn Trường
- MSSV: 2A202603910
- Repo: https://github.com/Sz3RO/K5-L3-DAY26-VuVanTruong-2A202603910-VLMVLA-AV

Mọi số lấy từ `src/av/results.json` và `src/av/results/*.csv`, chạy với `--mssv 2A202603910`:

- Seed tuning: 183632335, 1040626118, 1519118647, 1835700201, 918355009.
- Seed eval: 27854387, 263152491, 1604167472, 1946681722, 1294282699.

Mọi kết quả là **mô phỏng** trên AI20K-AV-SIM (`drive_course`): hệ 2 là ToyVLM tiêm lỗi, người lái là expert script, giao thông chạy theo kịch bản.

Quy ước trong các bảng:

- "Tới đích / va chạm / timeout" đếm trên 5 seed.
- "takeover/lần" là trung bình số lần người lái cầm lái trong một lượt.

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | "Khi hạ τ từ ∞ xuống 0,2 (guard mặc định bật), số takeover/lần tăng vì cổng chặn thêm đề xuất unsure, còn tới đích/5 gần như không đổi do guard đã bắt phần lớn lỗi; AUROC của lỗi unsure cao (>0,8), của lỗi confident quanh 0,5 vì K mẫu cùng sai thì độ bất đồng bằng 0." | Tuning: tới đích 5/5 ở mọi τ. Takeover/lần là 7,20 ở τ = ∞, 0,6 và 0,4, rồi lên 9,00 ở τ = 0,2. AUROC: `unsure` 0,90; `confident` 0,30 | Đúng phần lớn, sai về AUROC `confident` | AUROC `confident` không phải 0,5 mà thấp hơn hẳn. Lỗi `confident` có u = 0, còn đề xuất sạch vẫn có 8 % mẫu nhiễu nên đôi khi u = 0,2. Vì vậy đề xuất `confident` "trông chắc chắn hơn" đề xuất đúng. Takeover/lần chỉ tăng ở τ = 0,2: từ ∞ xuống 0,4, cổng τ chỉ nhận thay phần việc của guard (takeover do guard giảm từ 7,20 xuống 5,20/lần) |
| B | "Tắt cổng τ (τ=∞): guard none và contract sẽ có va chạm (khoảng 1–2/5) vì lỗi confident đổi làn vào xe bên cạnh hoặc KEEP lao vào xe tải đứng yên mà không ai chặn; lane giảm va chạm nhờ kiểm làn bị chiếm, lane_ttc3 tới đích 5/5 với 0 va chạm; lane_ttc4.5 thêm takeover/lần vì chặn cả các lần bám xe trước còn an toàn." | Tuning, τ = ∞: `none` và `contract` va chạm 2/5. `lane` và mọi `lane_ttc*` tới đích 5/5, 0 va chạm. Takeover/lần: `lane_ttc3` 7,20, `lane_ttc4.5` 6,80, `lane` 6,20 | Đúng phần va chạm, sai phần `lane_ttc4.5` | `lane_ttc4.5` không nhiều takeover/lần nhất mà ít hơn `lane_ttc3` (6,80 so với 7,20). Một lần takeover giữ ít nhất 2 s; ngưỡng TTC cao bắt xe chậm phía trước sớm hơn và gộp nhiều lần từ chối vào cùng một lần giữ, nên số lần takeover không tăng theo ngưỡng (đây là suy luận từ cột `r_ttc`, chưa kiểm từng khung) |
| C | "Ở độ trễ 0,25 và 0,5 s cổng tuổi (STALE_S=1,5) gần như không đổi gì vì đề xuất được làm mới mỗi khoảng 0,5 s; ở 2 s mọi đề xuất đến nơi đã cũ hơn 1,5 s nên cổng bật làm takeover_frac tăng mạnh (gần như người lái suốt) và thời gian tới đích dài hơn, nhưng cổng tắt có thể thêm va chạm do kế hoạch dựa trên giao thông 2 s trước." | Ở 0,25 và 0,5 s, cổng bật và tắt cho kết quả y hệt nhau. Ở 2 s: `takeover_frac` 0,965 khi bật so với 0,302 (tuning) và 0,163 (eval) khi tắt. Cổng tắt ở 2 s va chạm 3/5 trên tuning, 0/5 trên eval | Đúng, nhưng thiếu mức 1 s | Mình không đoán trước được rằng ở 1 s cổng đã đổi kết quả mạnh: `takeover_frac` 0,84 và eval có 2/5 timeout. Lý do: mỗi kế hoạch chỉ còn hợp lệ khoảng 0,5 s trên chu kỳ 1,05 s của nó (cơ chế ở mục 2) |
| E | "Với takeover ép 2 s lúc bận (0,5 s sau khi xe cắt làn) và τ=0,4, resume chạy lại kế hoạch cũ đã lỗi thời nên bị guard từ chối ngay, reject sau hand-back cao hơn replan (khoảng ≥0,5/lần so với gần 0) và takeover/lần nhiều hơn; lúc vắng (t=2 s) hai chế độ gần như ngang nhau. Tới đích/5 có thể như nhau vì người lái expert vẫn kéo xe về an toàn." | Eval, lúc bận: reject sau hand-back là 6,00 (`resume`) so với 2,60 (`replan`); takeover/lần 10,40 so với 7,80. Eval, lúc vắng: reject sau hand-back 7,60 so với 2,20; takeover/lần 12,40 so với 8,00. Tới đích: bận + `resume` 4/5 (1 va chạm), các ô còn lại 5/5 | Đúng chiều; sai về lúc vắng và về con số "gần 0" | `resume` không chỉ thua ở lúc ép. Mỗi takeover do cổng τ hay guard (không riêng lần ép) đều trả lại kế hoạch đã cũ hơn 1,5 s, nên bị từ chối "stale" ngay: `r_stale` 4,60–5,80/lần với `resume`, 0 với `replan`. Reject sau hand-back của `replan` không gần 0 (2,20–2,80/lần) vì đề xuất mới đến trong vòng 2 s sau hand-back vẫn có thể bị cổng τ hay guard chặn |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning. Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5 / 0, 7,20 | 5 / 0, 7,20 | 5 / 0, 7,20 | 5 / 0, 9,00 |

Seed tuning, τ = ∞ (cổng τ tắt). Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 3 / 2, 0,00 | 3 / 2, 1,00 | 5 / 0, 6,20 | 5 / 0, 6,20 | 5 / 0, 7,20 | 5 / 0, 6,80 |

**τ được chọn: 0,4.** Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 7,80.

- Theo `experiments.choose`, τ = ∞, 0,6 và 0,4 hoà nhau: tới đích 5/5, 0 va chạm, 7,20 takeover/lần. Hàm chọn bộ tham số nhỏ nhất, nên ra 0,4.
- Ở τ = 0,4, số đề xuất lỗi đã được chạy giảm từ 5,80/lần (τ = ∞) xuống 3,80/lần, trong khi takeover/lần giữ nguyên 7,20 (tuning).

**Guard được chọn: `lane`.** Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 5,40.

- `lane` và `lane_ttc1.5` hoà nhau (5/5, 0 va chạm, 6,20 takeover/lần trên tuning) và cho cùng số ở mọi cột.
- Trên 5 seed tuning, TTC 1,5 s không lần nào cắt: `r_ttc` = 0. Hàm chọn lấy tên nhỏ hơn là `lane`.

**AUROC của độ bất đồng K mẫu** (`tau.info`, τ = ∞, 442 đề xuất, 24,9 % lỗi): chung 0,57; lỗi `unsure` 0,90 (40 đề xuất); lỗi `confident` 0,30 (59 đề xuất).

- `vote_uncertainty` chỉ đo các mẫu có đồng ý nhau không. Nó không đo câu trả lời có đúng không.
- Với lỗi `unsure`, khoảng 45 % mẫu là câu sai, 30 % là câu đúng và 25 % là câu khác, nên u thường ≥ 0,4. Cổng τ tách được loại này khỏi đề xuất sạch: AUROC 0,90.
- Với lỗi `confident`, cả 5 mẫu cùng một câu sai, nên u = 0 đúng như một đề xuất hoàn hảo. Đề xuất sạch còn 8 % mẫu nhiễu, nên đôi khi có u = 0,2. Kết quả là lỗi `confident` có điểm thấp hơn đề xuất sạch: AUROC 0,30, tức dưới mức đoán ngẫu nhiên.
- Hạ τ không bao giờ bắt được lỗi `confident`; nó chỉ tăng takeover: ở τ = 0,2, takeover/lần 9,00 và `takeover_frac` 0,51 trên tuning.

**Guard bắt được lỗi `confident`: các guard có kiểm làn** (`lane` và các `lane_ttc*`).

- Guard kiểm lời đề xuất trên giao thông nhận thức được, không nhìn mẫu:
  - LEFT ở làn trái cùng hay RIGHT ở làn phải cùng → `no_lane`;
  - đổi làn vào chỗ có xe trong 0–3 s tới → `lane_occupied`;
  - đi tiếp vào xe chậm phía trước → `ttc`.
- Ở τ = ∞, số đề xuất lỗi đã được chạy giảm từ 15,80/lần (`none`) và 15,00/lần (`contract`) xuống 4,80/lần (`lane`). Va chạm giảm từ 2/5 xuống 0/5 (tuning).
- Lý do từ chối của `lane` (tuning, trung bình/lần): `no_lane` 3,20, `lane_occupied` 2,00, `contract` 1,00.
- `contract` chỉ bắt đề xuất hỏng định dạng (1,00/lần), nên cho cùng kết quả 3/5 tới đích, 2/5 va chạm như `none`.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

τ = 0,4, guard mặc định; "cổng tắt" là guard đầy đủ nhưng bỏ kiểm `stale`. Mỗi ô: tới đích / va chạm / timeout (trên 5), takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5 / 0 / 0, 8,60 | 5 / 0 / 0, 8,60 | 5 / 0 / 0, 8,40 | 5 / 0 / 0, 8,40 |
| 0,5 s | 5 / 0 / 0, 7,20 | 5 / 0 / 0, 7,20 | 5 / 0 / 0, 7,80 | 5 / 0 / 0, 7,80 |
| 1 s | 4 / 1 / 0, 4,00 | 5 / 0 / 0, 15,00 | 5 / 0 / 0, 4,00 | 3 / 0 / 2, 17,80 |
| 2 s | 2 / 3 / 0, 2,20 | 5 / 0 / 0, 1,00 | 5 / 0 / 0, 1,60 | 5 / 0 / 0, 1,00 |

**Cổng tuổi bắt đầu đổi kết quả ở độ trễ 1 s.**

- Ở 0,25 và 0,5 s, cổng bật và tắt cho cùng mọi số trên cả hai tập: `r_stale` = 0.
- Ở 1 s, trên tuning, cổng bật xoá va chạm (1/5 → 0/5) nhưng takeover/lần tăng từ 4,00 lên 15,00. Trên eval, cổng tắt không có va chạm nào, còn cổng bật gây 2/5 timeout.
- Ở 2 s, trên tuning, cổng bật xoá va chạm (3/5 → 0/5). Trên eval, cổng tắt cũng 0/5 va chạm.
- Vậy lợi ích an toàn của cổng tuổi chỉ thấy trên tuning (4 va chạm tránh được trên 10 lượt ở 1–2 s). Trên eval nó không tránh thêm va chạm nào. Với 5 seed mỗi tập, mình chưa đủ số để nói cổng giảm va chạm một cách chắc chắn.

**Cái giá của cổng bật.**

- `takeover_frac`:
  - ở 1 s, 0,84 khi bật so với 0,34 khi tắt (tuning), và 0,84 so với 0,29 (eval);
  - ở 2 s, 0,965 khi bật so với 0,30 (tuning) và 0,16 (eval).
- Thời gian tới đích trung bình của các lượt tới đích: ở 1 s, 56,9 s khi bật so với 49,9 s khi tắt (tuning), và 57,0 s so với 49,3 s (eval); ở 2 s, 56,8 s so với 49,3 s (tuning), và 56,9 s so với 49,5 s (eval).
- Hai lượt timeout (eval, 1 s, cổng bật; seed 27854387 và 1604167472) dừng ở khoảng 70 % quãng đường. Mình chạy lại seed 27854387 bằng một script riêng (thí nghiệm thêm, không commit), từ `src/av/`: `ep = make_episode(27854387, latency=1.0); out = run_episode(ep, 0.4, check=guard)`, rồi đếm `out["authority"][-200:].count("human")` và lấy tốc độ ở cột 3 của `np.asarray(ep.env.trajectory())` trong 200 bước cuối. Kết quả: 10 s cuối xe đứng yên (tốc độ trung bình 0,03 m/s), sau một xe đứng yên cách khoảng 11,5 m trong cùng làn, và người lái cầm 173/200 bước cuối. Mình suy ra người lái expert không tìm được khe đổi làn nên chờ sau xe đứng yên tới hết giờ; điểm này chưa kiểm từng khung.

**Cơ chế.**

- `ToyVLM` chỉ có một yêu cầu đang bay. Yêu cầu kế tiếp chỉ đi khi câu trả lời trước đã về, nên kế hoạch được làm mới khoảng mỗi `latency + 0,05` s.
- Kế hoạch đang chạy dựa trên quan sát lúc `t_obs`. Đến khi đề xuất kế tiếp về, nó đã cũ khoảng `2 × latency + 0,05` s:
  - ở 0,5 s là 1,05 s < `STALE_S` = 1,5 s, nên cổng không bao giờ bắn;
  - ở 1 s là 2,05 s, nên kế hoạch bị bộ giám sát (kiểm lại mỗi bước) coi là `stale` sau 1,5 s và người lái cầm lái khoảng 0,5 s trước khi đề xuất mới kịp về;
  - sau hand-back kiểu `replan`, vòng này lặp lại. Vì thế ở 1 s có `r_stale` 15,0/lần (tuning) và 17,6/lần (eval), với reject sau hand-back 14,0 và 16,8/lần.
- Ở 2 s, đề xuất về nơi đã cũ 2 s > 1,5 s ngay lúc đến, nên không đề xuất nào được nhận. Takeover đầu tiên không bao giờ được trả quyền: takeover/lần 1,00, người lái cầm 96,5 % số bước.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval, τ = 0,4, guard mặc định. Takeover ép 2 s.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 5 / 0 / 0 | 7,80 | 2,80 |
| bận | replan | 5 / 0 / 0 | 7,80 | 2,60 |
| bận | resume | 4 / 1 / 0 | 10,40 | 6,00 |
| vắng | replan | 5 / 0 / 0 | 8,00 | 2,20 |
| vắng | resume | 5 / 0 / 0 | 12,40 | 7,60 |

**So `resume` với `replan` (eval, τ = 0,4):**

- Lúc bận: `resume` có nhiều takeover/lần hơn (10,40 so với 7,80) và nhiều reject sau hand-back hơn (6,00 so với 2,60). Nó cũng có 1/5 va chạm (seed 1604167472), còn `replan` 0/5.
- Lúc vắng: `resume` có 12,40 takeover/lần và 7,60 reject sau hand-back, so với 8,00 và 2,20 của `replan`. Cả hai tới đích 5/5.
- So với đối chứng không ép + `replan` (7,80 takeover/lần, 2,80 reject sau hand-back, `takeover_frac` 0,394), `replan` sau lần ép 2 s cho số gần bằng: lúc bận 7,80 takeover/lần, 2,60 reject, `takeover_frac` 0,395; lúc vắng 8,00 takeover/lần, 2,20 reject, nhưng `takeover_frac` cao hơn một chút (0,417). Vậy với `replan`, lần ép 2 s chỉ làm tăng nhẹ phần thời gian người lái, chủ yếu lúc vắng.
- Trên tuning, chiều so sánh giống vậy: lúc bận, takeover/lần 13,40 (`resume`) so với 7,00 (`replan`); `resume` có 1/5 timeout cả lúc bận lẫn lúc vắng.

**Cơ chế: vì sao `resume` gây takeover lặp.**

- Sau lần takeover do cổng τ hay guard, `plan_before` là kế hoạch đang chạy lúc đó. Sau ít nhất 2 s giữ quyền, nó đã cũ hơn `STALE_S` = 1,5 s.
- Vì vậy `resume` trả lại một kế hoạch mà bộ giám sát từ chối ngay bước kế tiếp vì `stale`:
  - `r_stale` là 4,60/lần (bận) và 5,80/lần (vắng) với `resume`, so với 0 với `replan`;
  - mỗi lần như vậy là một takeover mới trong vòng 2 s sau hand-back.
- Kế hoạch cũ còn có thể sai với giao thông hiện tại, như đổi làn vào làn vừa có xe tới. Lượt va chạm của bận + `resume` dừng ở 42 % quãng đường; mình chưa kiểm từng khung để biết kế hoạch nào gây ra nó.

**Cơ chế: vì sao ít takeover hơn chưa chắc an toàn hơn.**

- `replan` ít takeover vì nó nhận đề xuất mới, chứ không phải vì đề xuất mới đúng hơn.
- Số đề xuất lỗi đã được chạy (`faults_run`, eval) cao hơn với `replan`: 5,60 so với 4,40 lúc bận, 5,00 so với 3,80 lúc vắng. Đối chứng không ép là 6,20.
- Lỗi `confident` có u = 0 và lời đề xuất hợp lý (ví dụ KEEP khi lẽ ra nên đổi làn) qua được cả hai cổng. Mỗi lần nhận đề xuất mới là thêm một cơ hội chạy lỗi.
- Đối chứng không ép cũng không có va chạm (0/5) mà vẫn chạy 6,20 đề xuất lỗi/lần. Va chạm 0/5 của `replan` vì thế phần lớn là nhờ guard và người lái, không phải nhờ cách trao quyền.
- Mình cũng không thể nói "`replan` an toàn hơn" chỉ dựa trên 1 va chạm trên 5 lượt.

**Dữ liệu (`frames.csv`, seed tuning 183632335, ép lúc bận + `replan`):** 982 khung, trong đó 383 khung takeover (39 %) chia thành 6 đoạn; 599 khung còn lại là hệ 2 lái.

- Mỗi dòng có `frame_index`, `timestamp`, `authority`, `is_takeover`, `segment_id` và hành động `[steer, accel]`, giống một dòng dữ liệu LeRobot.
- Cách dùng:
  - lọc `is_takeover` để lấy các đoạn sửa lỗi của người (dữ liệu kiểu DAgger hay HG-DAgger);
  - dùng `segment_id` để cắt từng đoạn thành một episode;
  - dùng `authority` để gán trọng số khác nhau cho khung người lái và khung policy.
- Rủi ro:
  - Khung takeover không phải "phản ứng với lỗi". Trong lượt này có 6 takeover: 1 lần ép 2 s và 5 lần do guard từ chối (`no_lane` 2, `lane_occupied` 2, `ttc` 1, `contract` 1; không lần nào do `stale`). Lần ép không phản ứng với lỗi nào, và một số đề xuất bị guard chặn có thể vẫn đúng (suy luận, chưa kiểm từng khung).
  - Mỗi đoạn kéo dài ít nhất `HOLD_S` = 2 s, nên phần lớn khung trong đoạn là người lái chạy bình thường sau khi đã hết nguy hiểm.
  - Học từ các khung này sẽ dạy policy bắt chước cả phần lái thường và lẫn lộn nguyên nhân của takeover.
  - Thêm nữa, "người lái" là expert script với ACC và luật khoảng trống, nên dữ liệu chỉ dạy lại đúng luật đó.

## 4. Giới hạn

Bốn phần là mô phỏng, mỗi phần kèm một hệ quả cho kết luận ở trên.

1. **Hệ 2 (ToyVLM tiêm lỗi).**
   - ToyVLM đọc giao thông thật rồi tiêm lỗi theo tỉ lệ 25 %, chia đều `unsure` và `confident`, với 8 % mẫu nhiễu khi đúng.
   - Hệ quả: AUROC 0,90 / 0,30 ở mục 1 là tính chất của mô hình lỗi này, không phải của một VLM thật. Một VLM thật có thể sai "tự tin" nhiều hơn hoặc ít hơn, và độ bất đồng K mẫu của nó có thể tương quan khác với lỗi. Khi đó τ = 0,4 không còn là lựa chọn tốt.
2. **Người lái (expert script).**
   - Người lái cầm lái ngay ở bước takeover, không có trễ phản xạ, không mất tập trung, và luôn thấy cùng danh sách xe với guard.
   - Hệ quả: va chạm 0/5 của các guard kiểm làn ở TN A (tuning, mọi τ) và TN B (tuning, τ = ∞) là cận dưới lạc quan, vì người thật cần thời gian để nắm lại tay lái (giả định khoảng 1–2 s, mình không đo trong lab). Ngay cả với expert phản xạ tức thì, vẫn có cấu hình có guard bị va chạm: guard `contract` 2/5 (TN B, tuning), cổng tuổi tắt 1/5 ở 1 s và 3/5 ở 2 s (TN C, tuning), bận + `resume` 1/5 (TN E, eval).
   - Takeover/lần từ 7,20 (TN A, tuning, τ = 0,4) tới 17,80 (TN C, eval, độ trễ 1 s, cổng bật) sẽ là quá tải với người thật. Ngược lại, expert có thể kẹt sau xe đứng yên tới timeout (mục 2), điều một người thật có thể xử lý khác.
3. **Cảm biến và giao thông kịch bản.**
   - Cảm biến là danh sách vật thể AV-SIM có nhiễu và rớt 3 %, không phải camera hay LiDAR. Xe khác chạy theo kịch bản và không nhường hay phản ứng với xe mình.
   - Hệ quả: `lane_occupied` và `ttc` dự đoán bằng vận tốc không đổi trong 0–3 s, nên khớp tốt với giao thông kịch bản. Giao thông thật có xe phanh hay chen, làm dự đoán sai thường hơn, nên guard `lane` có thể bỏ sót nhiều hơn 4,80 đề xuất lỗi đã chạy/lần (TN B, tuning, τ = ∞).
   - Mỗi tập chỉ có 5 seed của một đường duy nhất. Vì thế các khác biệt 1/5 (ví dụ va chạm của bận + `resume`) chưa đủ để kết luận chắc chắn.
4. **Độ trễ đặt sẵn.**
   - Độ trễ hệ 2 là một hằng số (0,25–2 s), không dao động và không đo trên phần cứng.
   - Hệ quả: ngưỡng "cổng tuổi bắt đầu đổi kết quả ở 1 s" ở mục 2 đến từ công thức `2 × latency + 0,05 > STALE_S` với độ trễ cố định. Độ trễ thật dao động sẽ làm cổng bắn rải rác ngay cả ở độ trễ trung bình 0,5 s, nên cái giá về `takeover_frac` sẽ khác.

## 5. Bonus

**Giảm tốc thay cho takeover** (`guard --fallback`, seed tuning, τ = ∞). Mỗi ô: tới đích / va chạm / timeout (trên 5), số lần fallback/lần.

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| có fallback | 3 / 2 / 0, 0,00 | 3 / 2 / 0, 0,80 | 5 / 0 / 0, 14,40 | 5 / 0 / 0, 14,80 | 4 / 0 / 1, 20,60 | 5 / 0 / 0, 20,00 |
| không fallback (TN B) | 3 / 2 / 0 | 3 / 2 / 0 | 5 / 0 / 0 | 5 / 0 / 0 | 5 / 0 / 0 | 5 / 0 / 0 |

- Takeover/lần khi có fallback bằng 0 ở mọi guard; không có fallback là 0,00 / 1,00 / 6,20 / 6,20 / 7,20 / 6,80. Người lái không phải cầm lái lần nào.
- Va chạm không đổi:
  - 2/5 với `none` và `contract`, vì hai guard này không bắt lỗi `confident`;
  - 0/5 với các guard kiểm làn.
- Cái giá:
  - Với `lane`, số đề xuất lỗi đã chạy tăng từ 4,80 lên 7,80/lần. Fallback chỉ đi chậm trong làn, sau đó hệ 2 lại đề xuất tiếp, và một đề xuất lỗi không bị guard bắt có thể được nhận.
  - `lane_ttc3` có 1/5 timeout khi có fallback, so với 0/5 khi không. Mình suy đoán SLOW sau xe chậm lặp lại nhiều lần (20,60 fallback/lần), nhưng chưa kiểm.

**D · cửa sổ nhãn** (seed tuning, τ = 0,4; trung bình qua seed, recall chỉ tính trên 4 seed có khung lỗi):

| W (s) | 0,5 | 1 | 2 | 3 |
|---|---|---|---|---|
| precision | 0,15 | 0,13 | 0,08 | 0,05 |
| recall | 0,39 | 0,59 | 0,66 | 0,66 |

- Tăng W làm recall tăng tới 0,66 rồi dừng, còn precision giảm từ 0,15 xuống 0,05. Nhãn "W giây trước takeover" chủ yếu đánh dấu khung đề xuất đúng.
- Ba lý do:
  1. Nhiều takeover không do đề xuất đang chạy sai: đề xuất mới bị cổng τ chặn, hay bị guard chặn lúc nhận khi kế hoạch cũ vẫn đúng.
  2. Lỗi `confident` mà guard không bắt thì không gây takeover, nên khung của nó không bao giờ được gắn nhãn. Recall dừng ở 0,66; seed 1835700201 chỉ đạt 0,11–0,125 ở mọi W.
  3. Seed 1040626118 có 8 takeover nhưng 0 khung lỗi đã chạy, nên mọi nhãn của nó đều sai.
- Vì vậy đây là nhãn nhiễu cho dữ liệu sửa lỗi: nó gộp "đã sai" với "sắp có người cầm lái vì lý do khác".

**F · jerk lúc đổi quyền** (seed tuning, τ = 0,4; trung bình qua 5 seed của jerk lớn nhất, đơn vị m/s³):

| `blend_s` | Gần chỗ đổi quyền (±0,5 s) | Phần còn lại | `n_switch` (tổng 5 seed) |
|---|---|---|---|
| 0 | 135,00 | 11,43 | 72 |
| 0,5 s | 15,97 | 11,56 | 76 |

- Không làm mượt (`blend_s` = 0), jerk gần chỗ đổi quyền gấp khoảng 12 lần phần còn lại. Lý do: lệnh ga của expert và của hệ 1 khác nhau, và được chuyển trong một bước 0,05 s.
- `blend_switch` 0,5 s nội suy tuyến tính hai lệnh trong 10 bước, nên jerk lớn nhất giảm còn 15,97, gần mức 11,56 của phần còn lại.
- Cái giá nhỏ: số lần đổi quyền tăng từ 72 lên 76, và tới đích vẫn 5/5, 0 va chạm.

## Ghi chú về các lần chạy

- `results/runs.csv` ghi `guard` 2 lần: lần 1 là TN B, lần 2 là `guard --fallback` cho bonus B+.
- Lần 2 chạy lại cùng lưới TN B (kết quả trùng lần 1) và thêm phần fallback. Mình chạy lần 2 để có bonus B+, không phải để đổi kết quả TN B.
- Các phần khác chạy đúng 1 lần.
- Trước khi chạy thí nghiệm, mình chỉ thử `run_episode` trên seed 1–8. Các seed này không thuộc seed tuning hay eval của MSSV, và mình dùng chúng để kiểm code chạy, không để chọn tham số.

## Ghi nhận hỗ trợ

Dùng Claude Code (Anthropic) để:

- đọc đề và viết code `solution.py` (TODO 1–10 và 3 bonus);
- chạy các thí nghiệm theo đúng trình tự predict → run;
- viết báo cáo này (mình đã đọc lại toàn bộ và đối chiếu với kết quả trước khi nộp);
- giải thích cho mình các thuật ngữ của bài, gồm:
  - hệ 1 / hệ 2, meta-action;
  - K mẫu và độ bất đồng `vote_uncertainty`, cổng τ, AUROC;
  - guard, hợp đồng dữ liệu, TTC, quan sát cũ (`stale`);
  - takeover, hand-back `resume` / `replan`;
  - nhãn quyền điều khiển và dữ liệu kiểu LeRobot, jerk;
- giải thích ý tưởng và mục tiêu của bài toán: xây bộ giám sát an toàn quanh một policy kiểu VLA có thể sai mà vẫn tự tin, thay vì huấn luyện VLA;
- giải thích cách làm và logic của từng phần:
  - thứ tự các bước trong vòng kín `run_episode`;
  - vì sao phải kiểm lại kế hoạch mỗi bước;
  - vì sao cổng τ bắt được lỗi `unsure` mà không bắt được lỗi `confident`;
  - vì sao `resume` gây takeover lặp;
  - vì sao chọn cấu hình trên seed tuning rồi báo số trên seed eval.

Các con số lấy từ `results.json` và `results/*.csv`. Mình đã đọc lại code và các cơ chế giải thích ở trên để trả lời được câu hỏi của coach.
