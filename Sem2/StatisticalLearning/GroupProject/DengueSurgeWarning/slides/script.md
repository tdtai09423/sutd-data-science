# Presentation script / Kịch bản thuyết trình

Deck: `slides/deck.html` (19 slides). Target length about 14 minutes, then 5-7 minutes of
questions. Each slide has the English text to say, then a Vietnamese version for understanding
and rehearsal. Numbers match the report and `analysis/outputs/`.

Bộ slide: `slides/deck.html` (19 slide). Thời lượng mục tiêu khoảng 14 phút, sau đó 5–7 phút hỏi
đáp. Mỗi slide có phần tiếng Anh để nói, kèm bản tiếng Việt để hiểu và tập. Các con số khớp với
report và `analysis/outputs/`.

| Part | Presenter | Slides | Time |
|---|---|---|---|
| 1. Question and data | Nguyen Thi Quynh Thu | 1–7 | ~4:30 |
| 2. Methods and main results | Tran Duy Tai | 8–12 | ~6:00 |
| 3. Decision use and conclusions | Do Nhat Thanh | 13–18 | ~5:00 |

---

## Part 1 — Nguyen Thi Quynh Thu (slides 1–7, ~4:30)

### Slide 1 · Title (0:20)

**EN.** Good morning everyone. We are Thu, Tai and Thanh. Our project asks a simple question:
can data that Singapore's surveillance teams already have — recent dengue case counts and
weather — tell us which weeks are likely to see a dengue surge? I will introduce the question and
the data, Tai will explain our methods and main results, and Thanh will discuss what this means
for decisions and conclude.

**VI.** Chào mọi người. Nhóm mình gồm Thu, Tài và Thành. Project đặt ra một câu hỏi đơn giản:
dữ liệu mà các đội giám sát ở Singapore đã có sẵn, tức số ca sốt xuất huyết gần đây và thời tiết,
có giúp biết tuần nào sắp có bùng dịch không? Mình sẽ giới thiệu câu hỏi và dữ liệu, Tài trình bày
phương pháp và kết quả chính, Thành bàn về ý nghĩa cho việc ra quyết định và kết luận.

### Slide 2 · The question (0:35)

**EN.** More precisely: standing at week *t*, and using only information available at that
moment, can we tell whether week *t* plus *h* will be a surge? We look at three horizons: one,
two and four weeks ahead. One week ahead is the easiest; four weeks ahead would give the most
time to prepare. One important point: this is a retrospective comparison of predictions. We do
not claim that weather *causes* dengue, and none of this is a live alert system.

**VI.** Cụ thể hơn: đứng ở tuần *t*, chỉ dùng thông tin có tại thời điểm đó, ta có biết tuần
*t + h* có bùng dịch không? Nhóm xét ba mốc: 1, 2 và 4 tuần tới. Một tuần là dễ nhất; bốn tuần thì
cho nhiều thời gian chuẩn bị nhất. Một điểm quan trọng: đây là so sánh dự báo hồi cứu. Nhóm không
khẳng định thời tiết *gây ra* sốt xuất huyết, và đây không phải hệ thống cảnh báo thật.

### Slide 3 · Data (0:40)

**EN.** We use three public sources. Case counts come from the Ministry of Health weekly
bulletin on data.gov.sg: 2012 to 2022, 574 weeks, with no missing or duplicate weeks. Our target
is dengue fever; dengue haemorrhagic fever is kept separate because it is rare. Rainfall and
temperature come from the Changi weather station, and humidity from Open-Meteo, checked against
NEA's monthly figures. A quality note: temperature agrees well with a second source, with a
correlation of 0.91, but rainfall only 0.48. So our weather inputs are noisier than they look.

**VI.** Nhóm dùng ba nguồn công khai. Số ca lấy từ bản tin tuần của Bộ Y tế trên data.gov.sg:
2012–2022, 574 tuần, không thiếu và không trùng tuần nào. Biến mục tiêu là sốt xuất huyết thường;
sốt xuất huyết thể nặng được để riêng vì quá hiếm. Lượng mưa và nhiệt độ lấy từ trạm Changi, độ ẩm
từ Open-Meteo, đối chiếu với số liệu tháng của NEA. Về chất lượng: nhiệt độ khớp tốt với nguồn thứ
hai, tương quan 0,91, nhưng lượng mưa chỉ 0,48. Nghĩa là dữ liệu thời tiết nhiễu hơn vẻ ngoài.

### Slide 4 · Long waves (0:40)

**EN.** Here is the whole series. Two things stand out. First, dengue comes in waves that last
for months, so this week already tells us a lot about next week. Keep that in mind, because it
will matter for the results. Second, the waves are very different in size: the peaks range from
about 400 to almost 1,800 cases a week. The bottom panel shows the same data on a log scale,
where the slope is the growth rate. That is why we model log counts.

**VI.** Đây là toàn bộ chuỗi số liệu. Có hai điều nổi bật. Thứ nhất, dịch đến theo từng đợt kéo
dài nhiều tháng, nên tuần này đã cho biết rất nhiều về tuần sau. Hãy nhớ điều này vì nó quan trọng
khi xem kết quả. Thứ hai, các đợt dịch có quy mô rất khác nhau: đỉnh từ khoảng 400 đến gần 1.800
ca mỗi tuần. Hình dưới là cùng dữ liệu trên thang log, nơi độ dốc chính là tốc độ tăng. Đó là lý do
nhóm mô hình hoá log số ca.

### Slide 5 · Season (0:35)

**EN.** If we group the weeks by time of year, cases tend to rise in the middle of the year,
around weeks 22 to 30. But look at how tall the boxes and whiskers are: the difference between
years is much bigger than the seasonal shift. So the calendar alone is a weak predictor. We still
keep it as a baseline.

**VI.** Nếu gom các tuần theo thời điểm trong năm, số ca có xu hướng tăng vào giữa năm, khoảng
tuần 22 đến 30. Nhưng hãy nhìn độ cao của các hộp và râu: chênh lệch giữa các năm lớn hơn nhiều so
với dao động theo mùa. Vì vậy riêng lịch năm thì dự báo kém. Nhóm vẫn giữ nó làm mô hình nền.

### Slide 6 · Weather (0:40)

**EN.** For weather, we correlated cases with weather at lags from zero to twenty weeks. No
correlation reaches 0.3. For growth, on the right, the signs even flip as the lag changes. There
is also a confounding problem: the warm months are also the dengue months, so part of this may
just be season. So we did not assume weather helps. We treated it as a hypothesis to test.

**VI.** Với thời tiết, nhóm tính tương quan giữa số ca và thời tiết ở độ trễ từ 0 đến 20 tuần.
Không tương quan nào đạt 0,3. Với tốc độ tăng, ở bên phải, dấu tương quan còn đổi chiều khi đổi độ
trễ. Thêm vào đó là vấn đề gây nhiễu: tháng nóng cũng là mùa dịch, nên một phần mối liên hệ này có
thể chỉ là do mùa. Vì vậy nhóm không mặc định thời tiết có ích, mà coi nó là một giả thuyết cần
kiểm tra.

### Slide 7 · What counts as a surge (1:00)

**EN.** Before modelling, we had to decide what a "surge" is, and we fixed three definitions in
advance. Definition A: cases above the mean plus two standard deviations of the past 52 weeks —
unusually high compared with the last year. Definition S: above the 90th percentile for the same
time of year in earlier years — unusually high for the season. Definition G: a fast rise, at
least 25 percent in a week and at least 50 cases. We also built "onset" versions of A and S, which
only count weeks when cases are still below the line. That is true early warning. These
definitions pick quite different weeks: A and S overlap by only 31 percent, so we report each one
separately. Now Tai will explain how we built and tested the models.

**VI.** Trước khi mô hình hoá, nhóm phải quyết định thế nào là "bùng dịch", và đã cố định ba định
nghĩa từ trước. Định nghĩa A: số ca vượt trung bình cộng hai độ lệch chuẩn của 52 tuần trước, tức
cao bất thường so với năm vừa qua. Định nghĩa S: vượt phân vị 90 của cùng thời điểm ở các năm
trước, tức cao bất thường so với mùa. Định nghĩa G: tăng nhanh, ít nhất 25% trong một tuần và ít
nhất 50 ca. Nhóm còn làm phiên bản "khởi phát" (onset) của A và S, chỉ tính những tuần số ca vẫn
còn dưới ngưỡng. Đó mới là cảnh báo sớm thật sự. Các định nghĩa này chọn ra những tuần khá khác
nhau: A và S chỉ trùng 31%, nên nhóm báo cáo riêng từng cái. Giờ Tài sẽ trình bày cách nhóm xây
dựng và kiểm định mô hình.

---

## Part 2 — Tran Duy Tai (slides 8–12, ~6:00)

### Slide 8 · Models (1:20)

**EN.** Thank you, Thu. Every model here tests one idea from the exploration. We start with
baselines, because a model is only useful if it beats something simple. Persistence says next
week looks like this week. The seasonal baseline says next week looks like this time of year.
Then logistic regression on fifteen case features — the level, lags, rolling means and recent
growth — and versions with weather only and with everything. The full model has 57 features but
few surges, so it can overfit; lasso uses an L1 penalty to drop weak features. Trees and random
forests check for non-linear effects. A tree can learn a rule such as "cases rose for two weeks
and it is the mid-year season, so the risk is high". That rule combines an interaction with a
threshold, and logistic regression cannot fit it unless we add it by hand. The depth-3 tree
stays readable; the forest averages 300 trees to be more stable. Finally, counts grow
multiplicatively: a wave that grows 30% a week goes from 100 to 130 to 169 cases, which is a
straight line on the log scale. So we fit count models — Poisson and ridge on log counts — that
forecast next week's count once, then ask how likely that forecast is to cross each surge line.
One count forecast serves every surge definition.

**VI.** Cảm ơn Thu. Mỗi mô hình ở đây kiểm tra một ý từ phần khám phá dữ liệu. Nhóm bắt đầu với
mô hình nền, vì một mô hình chỉ có ích nếu thắng được cái đơn giản. Persistence nói tuần sau giống
tuần này. Mô hình nền theo mùa nói tuần sau giống thời điểm này các năm trước. Tiếp theo là hồi
quy logistic trên 15 đặc trưng số ca, gồm mức hiện tại, độ trễ, trung bình trượt và tốc độ tăng
gần đây, cùng các phiên bản chỉ dùng thời tiết và dùng tất cả. Mô hình đầy đủ có 57 đặc trưng
nhưng ít đợt dịch, nên dễ overfit; lasso dùng phạt L1 để loại đặc trưng yếu. Cây quyết định và
random forest kiểm tra quan hệ phi tuyến. Một cây có thể học quy tắc kiểu "số ca đã tăng hai tuần
liền và đang vào mùa giữa năm thì rủi ro cao". Quy tắc đó vừa có tương tác giữa hai biến, vừa có
ngưỡng, và hồi quy logistic không học được nếu nhóm không tự thêm vào. Cây độ sâu 3 vẫn dễ đọc;
random forest lấy trung bình 300 cây nên ổn định hơn. Cuối cùng, số ca tăng theo cấp số nhân: một
đợt dịch tăng 30% mỗi tuần đi từ 100 lên 130 rồi 169 ca, tức là một đường thẳng trên thang log. Vì
vậy nhóm dùng mô hình đếm, Poisson và ridge trên log số ca, dự báo số ca tuần sau một lần, rồi hỏi
khả năng con số đó vượt từng ngưỡng surge là bao nhiêu. Một dự báo số ca dùng được cho mọi định
nghĩa surge.

#### Slide 8 · If asked: the last two rows in more detail / Nếu được hỏi: giải thích kỹ hai dòng cuối

**EN — Trees.** A CART tree splits the data again and again on one feature at a time, for
example "growth over the last week > 0.2?", then "week of year between 20 and 35?". Each leaf
gives the share of surge weeks. With depth 3 there are at most eight leaves, and each leaf needs
at least 20 weeks, so the tree cannot memorise single outbreaks. A random forest grows 300 such
trees, each on a bootstrap sample and with a random subset of features at each split, and
averages their probabilities. In our results the tree is below persistence on every one-week
target. The forest helps only for growth (PR-AUC 0.25 against 0.17), close to ridge, and is
weaker on the level targets, so extra flexibility mainly helps when the question is about change.

**VI — Cây.** Cây CART chia dữ liệu lần lượt theo từng đặc trưng, ví dụ "tốc độ tăng tuần qua
> 0,2?", rồi "tuần trong năm từ 20 đến 35?". Mỗi lá cho tỉ lệ tuần có surge. Độ sâu 3 nghĩa là tối
đa 8 lá, mỗi lá cần ít nhất 20 tuần, nên cây không học thuộc từng đợt dịch riêng lẻ. Random forest
trồng 300 cây như vậy, mỗi cây trên một mẫu bootstrap và chỉ xét một phần ngẫu nhiên các đặc
trưng ở mỗi lần chia, rồi lấy trung bình xác suất. Trong kết quả, cây đơn thua persistence ở mọi
mục tiêu 1 tuần. Random forest chỉ giúp ở mục tiêu tăng trưởng (PR-AUC 0,25 so với 0,17), gần bằng
ridge, nhưng yếu hơn ở các mục tiêu theo mức, nên độ linh hoạt chủ yếu có ích khi câu hỏi là về
sự thay đổi.

**EN — Count models.** Poisson regression models the log of the expected count as a linear
function of the features, so each feature multiplies the expected count rather than adding to
it. Ridge regression on log(1+y) does the same on the log scale, with an L2 penalty that shrinks
the many correlated lags instead of dropping them. To get a probability we assume the log count
is normal around the forecast, with spread equal to the residual SD in the training window, and
take the probability above the surge line. Example: forecast 300 cases, threshold 350, SD 0.2 on
the log scale; (log 351 − log 301) / 0.2 ≈ 0.77, so P(surge) ≈ 22%, just above our 20% alarm
level. This is why ridge helps growth targets: PR-AUC 0.26 against 0.17 for persistence.

**VI — Mô hình đếm.** Hồi quy Poisson mô hình log của số ca kỳ vọng là hàm tuyến tính của các
đặc trưng, nên mỗi đặc trưng *nhân* số ca kỳ vọng lên chứ không *cộng* thêm. Ridge trên log(1+y)
làm điều tương tự trên thang log, với phạt L2 co nhỏ các độ trễ tương quan với nhau thay vì loại
hẳn. Để có xác suất, nhóm giả sử log số ca phân phối chuẩn quanh giá trị dự báo, độ lệch chuẩn
bằng SD phần dư trong cửa sổ huấn luyện, rồi lấy xác suất vượt ngưỡng surge. Ví dụ: dự báo 300
ca, ngưỡng 350, SD 0,2 trên thang log; (log 351 − log 301) / 0,2 ≈ 0,77, nên P(surge) ≈ 22%, vừa
trên mức báo động 20%. Đây là lý do ridge giúp ích cho mục tiêu tăng trưởng: PR-AUC 0,26 so với
0,17 của persistence.

### Slide 9 · Validation (1:00)

**EN.** Validation has to respect time. At every week from 2016, we train only on the past,
forecast week *t* plus *h*, then move one week forward and refit. Training rows whose outcome is
not yet known at week *t* are removed — we call this purging. A random K-fold split, on the right,
would let the model learn from later years to predict earlier ones, which can never happen in
practice and makes results look too good. Target weeks from 2016 to 2021 are our development
period. 2022 is reported separately, but we were honest about one thing: we saw 2022 during early
exploration, so it is a final-period check, not a completely clean test. For uncertainty we use a
block bootstrap with 26-week blocks, which keeps the correlation between neighbouring weeks.

**VI.** Kiểm định phải tôn trọng thời gian. Tại mỗi tuần từ 2016, nhóm chỉ huấn luyện trên quá
khứ, dự báo tuần *t + h*, rồi tiến lên một tuần và huấn luyện lại. Những dòng huấn luyện mà kết quả
chưa biết tại tuần *t* sẽ bị loại bỏ, gọi là purging. Chia K-fold ngẫu nhiên, ở bên phải, sẽ cho mô
hình học từ các năm sau để đoán các năm trước, điều không bao giờ xảy ra ngoài đời và làm kết quả
đẹp giả tạo. Các tuần mục tiêu từ 2016 đến 2021 là giai đoạn phát triển. Năm 2022 được báo cáo
riêng, nhưng nhóm nói thẳng: 2022 đã được nhìn thấy khi khám phá ban đầu, nên đây là kiểm tra giai
đoạn cuối, không phải tập test hoàn toàn sạch. Về độ bất định, nhóm dùng block bootstrap với khối
26 tuần để giữ tương quan giữa các tuần liền kề.

### Slide 10 · Metrics (1:00)

**EN.** Only about 14 percent of weeks are surges. A lazy model that always says "no surge" is 86
percent accurate and catches nothing, so accuracy is the wrong score. We use precision — how many
alarms are real — and recall — how many surges we catch. The left panel shows one model: as we
lower the alarm threshold, recall goes up and precision goes down. The curve on the right
summarises every threshold, and its area is the PR-AUC. A random guess scores the base rate,
about 0.14. To pick one threshold, we use costs: if missing a surge is four times worse than a
false alarm, we raise an alarm when the probability is at least 0.2. We also check calibration,
whether 20 percent really means 20 percent, using the Brier score.

**VI.** Chỉ khoảng 14% số tuần là bùng dịch. Một mô hình lười, lúc nào cũng nói "không có dịch",
có độ chính xác 86% mà không bắt được đợt nào, nên accuracy là thước đo sai. Nhóm dùng precision,
tức bao nhiêu báo động là thật, và recall, tức bắt được bao nhiêu đợt dịch. Hình trái là một mô
hình: khi hạ ngưỡng báo động, recall tăng và precision giảm. Đường cong bên phải tóm tắt mọi
ngưỡng, và diện tích dưới nó là PR-AUC. Đoán ngẫu nhiên chỉ đạt bằng tỷ lệ nền, khoảng 0,14. Để
chọn một ngưỡng, nhóm dùng chi phí: nếu bỏ sót một đợt dịch tệ gấp bốn lần báo động giả, thì báo
động khi xác suất từ 0,2 trở lên. Nhóm cũng kiểm tra calibration, tức 20% có thật là 20% không,
bằng Brier score.

### Slide 11 · All targets (1:20)

**EN.** This heatmap shows every model on every target. Each row is a model; each column is one
surge definition at one horizon, and the number under it is how many surge weeks it has in
development. The numbers in the cells are PR-AUC. The colour compares each model with
persistence: blue is better, red is worse, white is a tie. The top row is the base rate, so it
tells us what guessing would score.

Three patterns stand out. First, the level surges, A and S. Persistence already scores 0.93 and
0.97 one week ahead, and the best models only tie. Much of what looks like forecasting is
simply "the wave is still going". Second, the weather-only row is red everywhere: 0.34 and
0.16, close to the base rate. Weather alone does not tell us which weeks will surge. Third, the
blue cells sit in growth and S-onset, the early-warning targets. For growth one week ahead,
ridge reaches 0.26 against 0.17 for persistence. For S-onset it reaches 0.89 against 0.26. But
look at the counts under those columns: S-onset has only five positive weeks, so we read it as
a promising sign, not a firm result.

**VI.** Bảng nhiệt này cho thấy mọi mô hình trên mọi mục tiêu. Mỗi hàng là một mô hình; mỗi cột
là một định nghĩa surge ở một tầm dự báo, con số bên dưới là số tuần surge trong giai đoạn phát
triển. Số trong ô là PR-AUC. Màu so sánh mỗi mô hình với persistence: xanh là tốt hơn, đỏ là kém
hơn, trắng là ngang nhau. Hàng trên cùng là tỉ lệ nền, tức là mức điểm của việc đoán mò.

Có ba điều nổi bật. Thứ nhất, surge theo mức, A và S. Persistence đã đạt 0,93 và 0,97 khi dự báo
một tuần, và mô hình tốt nhất cũng chỉ ngang bằng. Phần lớn cái trông như dự báo thực ra chỉ là
"đợt dịch vẫn đang tiếp diễn". Thứ hai, hàng chỉ dùng thời tiết đỏ ở mọi cột: 0,34 và 0,16, gần tỉ
lệ nền. Thời tiết một mình không cho biết tuần nào sẽ có surge. Thứ ba, các ô xanh nằm ở tăng
trưởng và S-onset, tức các mục tiêu cảnh báo sớm. Với tăng trưởng một tuần, ridge đạt 0,26 so với
0,17 của persistence. Với S-onset, ridge đạt 0,89 so với 0,26. Nhưng hãy nhìn số tuần dưới các cột
đó: S-onset chỉ có 5 tuần dương tính, nên nhóm xem đây là tín hiệu đáng chú ý, chưa phải kết quả
chắc chắn.

#### Slide 11 · If asked: more detail / Nếu được hỏi: chi tiết hơn

**EN — Horizons.** Skill falls as the horizon grows. For A, persistence drops from 0.93 at one
week to 0.77 at four weeks, because a wave can end within a month. **Onset.** Removing the weeks
already above the line makes persistence fall to about 0.2–0.3. No model is reliably good for
A-onset (best about 0.3). For S-onset, ridge stays ahead at all three horizons (0.89, 0.60,
0.68), with 5, 6 and 11 positives. **Seasonal baseline.** It beats persistence for growth two
and four weeks ahead (0.25 and 0.27 against 0.17 and 0.16), so the time of year carries some
information about when waves start. **Intervals.** For growth one week ahead, the 95% interval
of ridge minus persistence is 0.00 to 0.20, so the gain is just above zero. For S-onset it is
0.29 to 0.70, clearly positive, but based on five events.

**VI — Tầm dự báo.** Độ chính xác giảm khi nhìn xa hơn. Với A, persistence giảm từ 0,93 (1 tuần)
xuống 0,77 (4 tuần), vì một đợt dịch có thể kết thúc trong vòng một tháng. **Onset.** Khi bỏ các
tuần đã ở trên ngưỡng, persistence tụt còn khoảng 0,2–0,3. Không mô hình nào tốt ổn định cho
A-onset (cao nhất khoảng 0,3). Với S-onset, ridge dẫn trước ở cả ba tầm (0,89; 0,60; 0,68), với 5,
6 và 11 tuần dương tính. **Baseline theo mùa.** Nó thắng persistence ở tăng trưởng 2 và 4 tuần
(0,25 và 0,27 so với 0,17 và 0,16), nghĩa là thời điểm trong năm có chứa thông tin về lúc đợt dịch
bắt đầu. **Khoảng tin cậy.** Với tăng trưởng 1 tuần, khoảng tin cậy 95% của hiệu ridge −
persistence là 0,00 đến 0,20, tức lợi ích chỉ vừa trên 0. Với S-onset là 0,29 đến 0,70, rõ ràng
dương, nhưng chỉ dựa trên 5 sự kiện.

### Slide 12 · Next week with intervals (1:20)

**EN.** The heatmap gave single numbers; this slide adds their uncertainty. We zoom in on one
week ahead, our primary horizon and the one where the models are strongest. Each panel is one
surge definition and each row is a model. The dot is PR-AUC, and the grey bar is its 95 percent
block-bootstrap interval. The red dashed line is persistence, and the dotted line is the base
rate, which means no skill.

Three things to read. In the first two panels, A and S, every good model sits on the red line
and their intervals overlap it, so nothing clearly beats persistence. Weather alone is far to the
left, close to no skill. In the third panel, growth, all the dots move left: this is a much
harder question. Several models sit right of the red line, but ridge on log counts is furthest,
at 0.26 against 0.17, and it is ahead in 98 percent of the bootstrap draws. It is the only model
whose gain over persistence does not drop below zero. That is a small but real gain. Finally, adding weather to the case features moves no dot to the right. Thanh will now
explain what this means for someone who has to act on the alarms.

**VI.** Bảng nhiệt chỉ cho một con số; slide này thêm độ bất định của con số đó. Nhóm phóng to
dự báo một tuần, là tầm dự báo chính và là nơi mô hình mạnh nhất. Mỗi ô là một định nghĩa surge,
mỗi hàng là một mô hình. Chấm tròn là PR-AUC, thanh xám là khoảng tin cậy 95% từ block bootstrap.
Đường đỏ gạch là persistence, đường chấm là tỉ lệ nền, tức không có kỹ năng.

Có ba điều cần đọc. Ở hai ô đầu, A và S, mọi mô hình tốt đều nằm sát đường đỏ và khoảng tin cậy
chồng lên nó, nên không mô hình nào thắng persistence rõ ràng. Mô hình chỉ dùng thời tiết nằm tít
bên trái, gần mức không có kỹ năng. Ở ô thứ ba, tăng trưởng, mọi chấm dịch sang trái: đây là câu
hỏi khó hơn nhiều. Vài mô hình nằm bên phải đường đỏ, nhưng ridge trên log số ca xa nhất, 0,26 so
với 0,17, và hơn persistence trong 98% số lần bootstrap. Đây là mô hình duy nhất có lợi ích so với
persistence không xuống dưới 0. Đó là cải thiện nhỏ nhưng có thật. Cuối
cùng, thêm thời tiết vào đặc trưng số ca không đẩy chấm nào sang phải. Giờ Thành sẽ giải thích ý
nghĩa của kết quả này cho người phải hành động dựa trên báo động.

**Conclusion from this chart / Kết luận từ biểu đồ.** EN: For next week, recent counts are enough
to flag level surges; the only clear gain from a model is ridge on growth, and it is small;
weather adds nothing. VI: Với tuần tới, số ca gần đây là đủ để báo surge theo mức; lợi ích rõ
ràng duy nhất từ mô hình là ridge ở mục tiêu tăng trưởng, và nó nhỏ; thời tiết không thêm gì.

#### Slide 12 · If asked / Nếu được hỏi

**EN — Why h = 1 and not h = 4?** "We show one week ahead because it is our primary horizon and
where the models are strongest: if a model cannot beat persistence at one week, it is unlikely to
at four. The heatmap on the previous slide already covers two and four weeks. At four weeks the
picture is the same but with wider intervals. For growth, ridge scores 0.25 against 0.16, but
the interval of the difference is −0.03 to 0.32, so it is no longer clearly above zero."

**VI — Vì sao h = 1 mà không phải h = 4?** "Nhóm trình bày một tuần vì đây là tầm dự báo chính
và là nơi mô hình mạnh nhất: nếu mô hình không thắng persistence ở một tuần thì khó thắng ở bốn
tuần. Bảng nhiệt ở slide trước đã có cả hai và bốn tuần. Ở bốn tuần, bức tranh giống vậy nhưng
khoảng tin cậy rộng hơn. Với tăng trưởng, ridge đạt 0,25 so với 0,16, nhưng khoảng tin cậy của
hiệu là −0,03 đến 0,32, nên không còn chắc chắn trên 0."

**EN — Why are the S intervals so wide?** "S surges come in a few long waves, so resampling
26-week blocks sometimes keeps or drops a whole wave. With about 44 positive weeks in a handful
of waves, the score can swing widely."

**VI — Vì sao khoảng tin cậy của S rộng vậy?** "Surge S đến theo vài đợt dài, nên khi lấy mẫu lại
từng khối 26 tuần, có lúc giữ cả một đợt, có lúc mất cả đợt. Khoảng 44 tuần dương tính nằm gọn
trong vài đợt dịch, nên điểm số dao động mạnh."

**EN — What does "ahead in 98% of draws" mean?** "In 98 of every 100 bootstrap resamples, ridge
scored higher than persistence. The interval of the difference is 0.00 to 0.20, so the gain is
positive but its lower end touches zero."

**VI — "Hơn trong 98% số lần bootstrap" nghĩa là gì?** "Cứ 100 lần lấy mẫu lại thì có 98 lần
ridge đạt điểm cao hơn persistence. Khoảng tin cậy của hiệu là 0,00 đến 0,20, nên lợi ích dương
nhưng cận dưới chạm 0."

---

## Part 3 — Do Nhat Thanh (slides 13–18, ~5:00)

### Slide 13 · Alarms per year (0:50)

**EN.** Thank you, Tai. For a decision maker, the real question is: how many alarms per year do I
have to handle, and how many surges do I catch? Each point here is a different cost ratio, from
one-to-one to nine-to-one. At our four-to-one ratio, about 9 to 12 alarms a year catch 85 to 98
percent of A and S surge weeks, while the seasonal baseline, the orange line, is far below. For
growth the curves are lower: extra alarms buy little recall. Which ratio to use is a policy
choice for the health agency, not something the data can decide.

**VI.** Cảm ơn Tài. Với người ra quyết định, câu hỏi thật là: mỗi năm phải xử lý bao nhiêu báo
động, và bắt được bao nhiêu đợt dịch? Mỗi điểm ở đây là một tỷ lệ chi phí khác nhau, từ 1:1 đến
9:1. Ở tỷ lệ 4:1 của nhóm, khoảng 9 đến 12 báo động mỗi năm bắt được 85–98% số tuần bùng dịch theo
A và S, trong khi mô hình nền theo mùa, đường cam, thấp hơn nhiều. Với tăng trưởng thì các đường
thấp hơn: thêm báo động cũng chỉ tăng recall một chút. Chọn tỷ lệ nào là quyết định chính sách của
cơ quan y tế, dữ liệu không quyết định được.

### Slide 14 · 2022 (0:45)

**EN.** Now 2022, reported separately. The ranking holds. For A and S, persistence and the
selected models both score about 0.97 to 0.98. For growth, ridge again beats persistence, 0.31
against 0.14 — but that comes from only 8 positive weeks. The onset targets had only two positive
weeks in 2022, which is too few to compare models. And as Tai said, this is a final-period check,
not a clean test.

**VI.** Giờ đến năm 2022, báo cáo riêng. Thứ hạng vẫn giữ nguyên. Với A và S, persistence và các
mô hình được chọn đều đạt khoảng 0,97–0,98. Với tăng trưởng, ridge lại thắng persistence, 0,31 so
với 0,14, nhưng chỉ dựa trên 8 tuần dương tính. Các mục tiêu khởi phát chỉ có 2 tuần dương tính
trong 2022, quá ít để so sánh. Và như Tài đã nói, đây là kiểm tra giai đoạn cuối, không phải test
sạch.

### Slide 15 · Failure case (0:50)

**EN.** We also want to show where it goes wrong. On the 4th of July 2022, the Poisson model
forecast about 1,400 cases for the next week, with a probability of 0.52, so it raised an alarm.
The next week had 918 cases: the wave had already peaked. The model simply carried the recent
growth past the turning point. It also missed the January onset, with a probability of 0.18, just
under our 0.2 threshold. This failure led to our follow-up question: can we tell when a wave is
about to turn?

**VI.** Nhóm cũng muốn cho thấy chỗ mô hình sai. Ngày 4/7/2022, mô hình Poisson dự báo khoảng
1.400 ca cho tuần sau, xác suất 0,52, nên phát báo động. Tuần đó thực tế có 918 ca: đợt dịch đã qua
đỉnh. Mô hình chỉ đơn giản kéo dài đà tăng gần đây vượt qua điểm đổi chiều. Nó cũng bỏ lỡ đợt khởi
phát tháng 1, với xác suất 0,18, chỉ dưới ngưỡng 0,2 một chút. Thất bại này dẫn đến câu hỏi tiếp
theo: liệu có biết được khi nào đợt dịch sắp đổi chiều?

### Slide 16 · When does a wave turn? (1:00)

**EN.** This part is exploratory, added after the main results. A natural idea is that a wave
stops at some fixed level. The table shows it does not: peaks range from 400 to almost 1,800
cases, a factor of four and a half. So we asked a different question: during a wave, will cases
fall clearly in the next few weeks? We added features inspired by the SIR model: slowing growth,
cumulative cases, and the length of the wave. Four weeks ahead, the best model reaches a PR-AUC of
0.56, but the seasonal baseline already gets 0.45. And in the chart, the probabilities rise mostly
at or after the peak. So the turn of a wave is hard to see in advance.

**VI.** Phần này là khám phá thêm, làm sau khi có kết quả chính. Một ý tưởng tự nhiên là đợt dịch
dừng ở một mức cố định. Bảng cho thấy không phải vậy: đỉnh dao động từ 400 đến gần 1.800 ca, gấp
4,5 lần. Vì vậy nhóm đặt câu hỏi khác: trong một đợt dịch, số ca có giảm rõ trong vài tuần tới
không? Nhóm thêm các đặc trưng lấy cảm hứng từ mô hình SIR: tốc độ tăng chậm lại, số ca tích luỹ
và độ dài đợt dịch. Ở mốc 4 tuần, mô hình tốt nhất đạt PR-AUC 0,56, nhưng mô hình nền theo mùa đã
đạt 0,45. Trong biểu đồ, xác suất chủ yếu tăng tại hoặc sau đỉnh. Nên rất khó thấy trước khi nào
đợt dịch đổi chiều.

### Slide 17 · Limitations (0:50)

**EN.** Some limitations. First, few events: the S-onset result rests on just five weeks, the
interval is wide, and it does not repeat for A-onset. Second, missing drivers: we have no
serotype, immunity or location data, and only one weather station. Third, the data change over
time: testing and reporting practices shift, the COVID years were unusual, and the MOH data on
data.gov.sg stop in 2022. Fourth, the four-to-one cost ratio is our assumption. So this is a
research comparison. Using these scores as a real alert would need a prospective test and human
review first.

**VI.** Một số hạn chế. Thứ nhất, ít sự kiện: kết quả S-onset chỉ dựa trên 5 tuần, khoảng tin cậy
rộng, và không lặp lại với A-onset. Thứ hai, thiếu các yếu tố quan trọng: không có dữ liệu chủng
virus, miễn dịch hay vị trí, và chỉ có một trạm thời tiết. Thứ ba, dữ liệu thay đổi theo thời
gian: cách xét nghiệm và báo cáo thay đổi, các năm COVID bất thường, và dữ liệu Bộ Y tế trên
data.gov.sg dừng ở 2022. Thứ tư, tỷ lệ chi phí 4:1 là giả định của nhóm. Vì vậy đây là một so sánh
mang tính nghiên cứu. Muốn dùng làm cảnh báo thật cần kiểm định tiến cứu và có con người xem xét
trước.

### Slide 18 · Conclusions (0:55)

**EN.** To conclude, five points. One: how you define a surge changes the forecasting problem.
Two: a warning model has to beat persistence before it counts as early warning. Three: count
models help for growth and onset, but those results rest on few events. Four: weather adds no
measurable skill beyond recent counts at one to four weeks. Five: the turn of a wave is hard to
see in advance. As a next step, we would test this prospectively on data after 2022, adding
cluster-level and serotype information. Thank you, and we are happy to take your questions.

**VI.** Để kết luận, có năm điểm. Một: cách định nghĩa bùng dịch làm thay đổi bài toán dự báo.
Hai: một mô hình cảnh báo phải thắng persistence thì mới được coi là cảnh báo sớm. Ba: mô hình đếm
giúp ích cho tăng trưởng và khởi phát, nhưng các kết quả đó dựa trên ít sự kiện. Bốn: thời tiết
không thêm kỹ năng đo được nào ngoài số ca gần đây ở mốc 1–4 tuần. Năm: rất khó thấy trước khi nào
đợt dịch đổi chiều. Bước tiếp theo, nhóm sẽ kiểm định tiến cứu trên dữ liệu sau 2022, bổ sung dữ
liệu ổ dịch và chủng virus. Cảm ơn mọi người, nhóm sẵn sàng nhận câu hỏi.

---

## Slide 19 · Backup (only if asked / chỉ dùng khi được hỏi)

**EN.** If asked how to reproduce the work: the whole pipeline runs with
`.venv/bin/python analysis/run.py all`. The weekly refit takes about nine hours, and
`run.py evaluate` re-scores the saved forecasts in minutes. Data sources, licences and retrieval
dates are in `MANIFEST.json`, and our AI use is documented in `AI_USE.md`.

**VI.** Nếu được hỏi cách chạy lại: toàn bộ pipeline chạy bằng
`.venv/bin/python analysis/run.py all`. Huấn luyện lại hằng tuần mất khoảng 9 giờ, còn
`run.py evaluate` chấm lại các dự báo đã lưu trong vài phút. Nguồn dữ liệu, giấy phép và ngày tải
nằm trong `MANIFEST.json`, việc dùng AI được ghi trong `AI_USE.md`.
