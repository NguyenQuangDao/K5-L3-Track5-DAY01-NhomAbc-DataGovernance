# Báo cáo nhóm · Mổ xẻ một sự cố

Chấm theo [`Rubric.md`](../../Rubric.md). Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ.

- **Nhóm:** NhomAbc
- **Thành viên:** Nguyễn Quang Đạo - 2A202603614
- **Ca được giao:** Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

- **Kết luận:** Mars Climate Orbiter bị mất vì không có quyết định chính thức kích hoạt quy trình xử lý bất thường (ISA), tạm dừng sử dụng tệp AMD và yêu cầu xác minh đơn vị với đặc tả SIS khi phát hiện sai lệch, khiến dữ liệu xung lực theo đơn vị Anh (lbf·s) tiếp tục bị hiểu thành hệ mét (N·s) với sai số hệ số 4,45.
- **Con số đáng chú ý nhất:** Khoảng 5 tháng trễ từ khi phát hiện dấu hiệu bất thường (tháng 04/1999) đến khi xác định nguyên nhân (29/09/1999, sau khi tàu mất 6 ngày), dẫn đến tổn thất tàu trị giá khoảng 75 triệu USD chi phí phát triển (ước tính làm lại thêm 0,1–0,9 triệu USD).
- **Đề nghị:** Systems Engineering Lead phê duyệt và triển khai kiểm soát Unit & Schema Contract Validation (Thẻ 1), bắt buộc xác minh đơn vị N·s tự động tại cả đầu ra SM_FORCES và đầu vào Navigation, trước ngày **14/12/2026**.

## Dòng thời gian

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (báo cáo gốc, trang) |
| :--- | :--- | :--- | :--- |
| Trước 11/12/1998 (không rõ ngày cụ thể) | **Lỗi bắt đầu:** Phần mềm mặt đất `SM_FORCES` xuất dữ liệu xung lực theo đơn vị Anh (lbf·s) thay vì hệ mét (N·s) như đặc tả giao tiếp SIS. | Ground Software Development Team (nhà thầu phát triển phần mềm mặt đất) | NASA MCO Phase I Report (10/11/1999), tr. 16–17 |
| 11/12/1998 | **Mốc bắt đầu vận hành bay:** Mars Climate Orbiter được phóng; phần mềm mặt đất chứa lỗi đơn vị bắt đầu đi vào chu kỳ vận hành nhiệm vụ. | Mars Surveyor Operations Project (MSOP) | NASA MCO Phase I Report (10/11/1999), tr. 6 |
| 12/1998–03/1999 | Tệp AMD chưa được dùng trong tính toán quỹ đạo do lỗi định dạng và thông số quaternion; nhóm điều hướng phải theo dõi sự kiện AMD qua email từ nhà thầu. | Operations Navigation Team; nhà thầu vận hành tàu | NASA MCO Phase I Report (10/11/1999), tr. 17 |
| 04/1999 (trong vòng 1 tuần sau khi dùng tệp AMD) | **Phát hiện dấu hiệu bất thường đầu tiên:** Sau khi đưa tệp AMD đã sửa định dạng vào sử dụng, nhóm điều hướng nhận thấy tác động của các lần xả mô-men bị đánh giá thấp bất thường. | Operations Navigation Team | NASA MCO Phase I Report (10/11/1999), tr. 17 |
| Mùa xuân – mùa hè 1999 | Liên tục xuất hiện sai lệch giữa dự báo quỹ đạo và dữ liệu Doppler; lo ngại chỉ trao đổi qua email, không mở phiếu bất thường chính thức (ISA). | Operations Navigation Team; các kỹ sư vận hành | NASA MCO Phase I Report (10/11/1999), tr. 13, tr. 21 |
| 08/09/1999 & 15/09/1999 | Tính toán (08/09) và thực hiện (15/09) lần hiệu chỉnh quỹ đạo cuối cùng theo kế hoạch (TCM-4) dựa trên mô hình chứa sai lệch đơn vị. | Operations Navigation Team; Flight Operations Team | NASA MCO Phase I Report (10/11/1999), tr. 13 |
| 23/09/1999 (09:00:46–09:04:52 UTC) | **Sự cố mất tàu:** Khởi động động cơ vào quỹ đạo sao Hỏa (MOI); tàu mất tín hiệu sớm hơn dự kiến 49 giây khi đi khuất sau sao Hỏa. | Flight Operations Team | NASA MCO Phase I Report (10/11/1999), tr. 13 |
| 25/09/1999 | Kết thúc các nỗ lực tìm kiếm và khôi phục tín hiệu không thành công. | Flight Operations Team | NASA MCO Phase I Report (10/11/1999), tr. 13 |
| 27/09/1999 | Nhóm điều hướng làm việc trực tiếp với kỹ sư tàu vũ trụ để rà soát sai lệch trong mô hình tính thay đổi vận tốc (ΔV). | Operations Navigation Team; Spacecraft Engineers | NASA MCO Phase I Report (10/11/1999), tr. 13 |
| 29/09/1999 | **Được phát hiện chính thức (nguyên nhân gốc):** Xác định tệp AMD xuất đơn vị lbf·s thay vì N·s, làm ΔV bị đánh giá thấp 4,45 lần. | Operations Navigation Team; Spacecraft Engineers | NASA MCO Phase I Report (10/11/1999), tr. 13 |
| 15/10/1999 – 10/11/1999 | **Được xử lý / điều tra chính thức:** NASA thành lập Mishap Investigation Board (15/10), họp rà soát tại JPL (18–22/10) và công bố Báo cáo Điều tra Giai đoạn I (10/11). | Associate Administrator for Space Science; Mishap Investigation Board | NASA MCO Phase I Report (10/11/1999), trang bìa, tr. 15 |

- **Thời gian phát hiện:**
  - Từ lúc phóng (11/12/1998) đến khi thấy dấu hiệu bất thường đầu tiên (04/1999): **~4 tháng**; đến khi xác định nguyên nhân gốc (29/09/1999): **~9,5 tháng**.
  - Độ trễ từ dấu hiệu đầu tiên (04/1999) đến khi xác định nguyên nhân (29/09/1999): **~5 tháng** (xác định sau khi mất tàu **6 ngày**).

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (nguồn, ngày, trang) |
| :--- | :--- | :--- | :--- |
| 1 | Tóm tắt sự cố trong một câu | Mars Climate Orbiter bị mất ngày 23/09/1999 khi vào quỹ đạo sao Hỏa do phần mềm mặt đất xuất dữ liệu xung lực theo đơn vị Anh (lbf·s) thay vì hệ mét (N·s), và các sai lệch phát hiện từ tháng 04/1999 không được đưa vào quy trình xử lý bất thường chính thức. | NASA MCO Phase I Report (10/11/1999), tr. 6, tr. 13. |
| 2 | Lỗi gì tồn tại? | Lỗi không khớp đơn vị giao tiếp dữ liệu giữa bên tạo (Data Producer) và bên dùng (Data Consumer): phần mềm mặt đất `SM_FORCES` xuất tệp AMD theo đơn vị Anh (`lbf·s`), trái với đặc tả giao tiếp phần mềm (SIS) quy định hệ mét (`N·s`), khiến hệ thống điều hướng mặc định đúng chuẩn SIS và tính thiếu tác động lực đẩy 4,45 lần. | NASA MCO Phase I Report (10/11/1999), tr. 16–17. |
| 3 | Ai đã thấy, khi nào? | Tháng 04/1999 (trong vòng một tuần sau khi dùng tệp AMD đã sửa định dạng), Operations Navigation Team thấy bất thường về lực xả mô-men. Suốt mùa xuân–hè 1999, các kỹ sư điều hướng tiếp tục thấy sai lệch giữa quỹ đạo dự báo và dữ liệu Doppler nhưng chỉ trao đổi qua email. Ngày 27/09/1999 nhóm làm việc với Spacecraft Engineers và ngày 29/09/1999 mới xác định rõ lỗi `lbf·s` thay vì `N·s`. | NASA MCO Phase I Report (10/11/1999), tr. 13, tr. 17. |
| 4 | Quyết định nào đã không được ra? | **Quyết định kích hoạt quy trình xử lý bất thường chính thức (ISA), tạm dừng sử dụng tệp AMD trong tính toán quỹ đạo và yêu cầu xác minh đơn vị đối chiếu đặc tả SIS trước khi phê duyệt dùng lại.** Thay vì ra quyết định dừng và mở ISA khi thấy sai lệch từ tháng 04/1999, các bên chỉ trao đổi không chính thức qua email và tiếp tục dùng dữ liệu chưa xác minh cho đến khi mất tàu. | NASA MCO Phase I Report (10/11/1999), tr. 16, tr. 21. |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Vai trò: Owner.** **Chức danh: Mars Surveyor Operations Project Manager (Giám đốc dự án MSOP).** Lý do: Đây là chức danh chịu trách nhiệm giải trình cuối cùng (Accountable) ở cấp dự án vận hành đối với chất lượng dữ liệu phục vụ điều hướng nhiệm vụ; có thẩm quyền quyết định tạm dừng sử dụng dữ liệu AMD chưa đạt chuẩn, buộc mở phiếu ISA chính thức và chỉ ký cho dùng lại sau khi xác minh tuân thủ SIS. Operations Navigation Team (Consumer/Steward) đã phát hiện bất thường, nhưng chỉ Owner mới có thẩm quyền dừng vận hành và buộc liên tổ chức (JPL – nhà thầu) tuân thủ quy trình chính thức. | NASA MCO Phase I Report (10/11/1999), tr. 10, tr. 21, tr. 26. |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Gần nhất với **Kiểu 2 · Chính sách không ai thực thi** (quy tắc đã có trên giấy — đặc tả SIS quy định đơn vị `N·s` và quy trình báo cáo bất thường ISA đã ban hành — nhưng không có cơ chế bắt buộc thực thi và kiểm tra tuân thủ). **Dấu hiệu lẽ ra đo được từ trước:** (1) Số tệp AMD qua bước kiểm tra tự động đơn vị `N·s` theo SIS = 0; (2) Số phiếu ISA chính thức được mở cho sai lệch quỹ đạo/Doppler = 0 suốt 5 tháng (04–09/1999) dù tồn tại chuỗi email cảnh báo; (3) Phần dư sai lệch (residuals) giữa mô hình quỹ đạo và dữ liệu Doppler vượt ngưỡng kéo dài; (4) Tần suất sự kiện xả mô-men AMD thực tế cao gấp 10–14 lần dự kiến. | NASA MCO Phase I Report (10/11/1999), tr. 13, tr. 17, tr. 20–21, tr. 24. |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **1. Thiệt hại trực tiếp:** Khoảng **75 triệu USD** chi phí phát triển tàu vũ trụ MCO bị mất (số liệu công bố bởi GAO; chưa gồm đầy đủ chi phí phóng và vận hành chung).<br>**2. Chi phí làm lại:** Ước đoán **0,1–0,9 triệu USD** cho điều tra sự cố (MIB), rà soát phần mềm, kiểm thử giao diện và khắc phục quy trình cho các nhiệm vụ tiếp theo. *Giả định:* 5–10 FTE làm việc trong 2–6 tháng với chi phí quy đổi 10.000–15.000 USD/FTE/tháng (ước tính phân tích, không phải số liệu NASA công bố).<br>**3. Cơ hội bị lỡ:** Không quy đổi thành USD vì thiếu căn cứ tài chính chính thức; định lượng theo năng lực nhiệm vụ: mất **~22 tháng** quan sát khí hậu và lập bản đồ khoa học sao Hỏa theo kế hoạch (03/2000–01/2002) và mất **~3 tháng** vai trò chuyển tiếp dữ liệu dự kiến cho Mars Polar Lander (12/1999–03/2000). *Giả định:* đo theo kế hoạch nhiệm vụ gốc, không tính 100% mất năng lực relay vì Mars Global Surveyor có thể hỗ trợ một phần. | GAO-02-195 (01/2002), tr. 9 (75 triệu USD). NASA MCO Phase I Report (10/11/1999), tr. 6, tr. 11 (kế hoạch khoa học & relay), tr. 16–24 (hạng mục điều tra và rà soát). |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
| :--- | :--- |
| **Tên kiểm soát** | Unit & Schema Contract Validation – Kiểm tra tự động đơn vị đo và hợp đồng giao diện (SIS) |
| **Đặt ở đâu** | Điểm hai hệ thống trao đổi số liệu: tại đầu ra phần mềm mặt đất `SM_FORCES` và đầu vào hệ thống điều hướng (`Navigation Software`). |
| **Ngưỡng hoặc điều kiện** | Trường `impulse_unit` bắt buộc bằng `"N*s"` theo đúng phiên bản SIS hiện hành; nếu giá trị là `"lbf*s"`, thiếu metadata đơn vị, sai kiểu/schema hoặc lệch phiên bản SIS → **từ chối (REJECT) 100% tệp**, chặn nạp vào tính toán quỹ đạo, cấm tự động giả định hay âm thầm quy đổi. |
| **Người ký (một chức danh)** | **Systems Engineering Lead** (Trưởng kỹ thuật hệ thống) – người phê duyệt SIS và hợp đồng giao diện dữ liệu. |
| **Tự động thế nào** | Schema & unit-aware validator chạy tự động trong pipeline CI/CD mỗi lần build/phát hành và chạy ở tầng runtime trên từng tệp AMD trước khi hệ thống Navigation tiếp nhận; tự động chặn file lỗi và gửi cảnh báo kỹ thuật. |
| **Bằng chứng để lại** | Bản SIS đã ký; tệp schema có số phiên bản; log kiểm thử CI/CD (PASS/FAIL); log xác thực runtime từng tệp AMD kèm timestamp, checksum, phiên bản phần mềm và bản lưu payload bị từ chối. |
| **Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định)** | **Rất đáng làm.** Chi phí dựng: **2.000–6.000 USD**; chi phí chạy: **0,01–0,05 USD/lần × 1.000 lần/nhiệm vụ = 10–50 USD** → Tổng chi phí **2.010–6.050 USD**. So với rủi ro kỳ vọng: **0,1% × 75.000.000 USD = 75.000 USD/nhiệm vụ** (thấp hơn rủi ro 12–37 lần). *Giả định:* thiệt hại tham chiếu 75 triệu USD lấy từ GAO-02-195; chi phí dựng/chạy, tần suất 1.000 tệp/nhiệm vụ và xác suất lỗi 0,1% là ước đoán phân tích của nhóm. |

### Thẻ 2

| Mục | Nội dung |
| :--- | :--- |
| **Tên kiểm soát** | Independent End-to-End Data Verification – Kiểm thử độc lập chuỗi dữ liệu từ nguồn đến điều hướng |
| **Đặt ở đâu** | Trước khi đưa dữ liệu/phần mềm vào sử dụng (môi trường Integration Testing / Staging trước mỗi đợt phát hành). |
| **Ngưỡng hoặc điều kiện** | Chạy bộ dữ liệu chuẩn (Golden Dataset) qua toàn bộ chuỗi `SM_FORCES → AMD → Navigation`: đơn vị phải khớp tuyệt đối `N·s` và sai lệch giá trị `impulse` / `ΔV` so với bộ tính toán tham chiếu độc lập phải **≤ 0,1%** (hoặc trong dung sai SIS đã ký). Sai đơn vị hoặc vượt ngưỡng → **FAIL và tự động khóa phát hành (block release)**. |
| **Người ký (một chức danh)** | **Independent Verification and Validation Lead** (Trưởng nhóm kiểm định và xác nhận độc lập). |
| **Tự động thế nào** | Pipeline kiểm thử tự động chạy Golden Dataset qua toàn chuỗi sau mỗi thay đổi mã nguồn hoặc giao diện, tự so sánh kết quả với bộ tính độc lập, xuất báo cáo PASS/FAIL và khóa cổng phát hành (release gate) nếu FAIL. |
| **Bằng chứng để lại** | Bộ Golden Dataset có phiên bản; báo cáo kiểm thử tự động (so sánh `impulse` và `ΔV`); mã commit/phiên bản phần mềm; checksum tệp AMD; biên bản ký duyệt phát hành. |
| **Đáng làm không** | **Rất đáng làm.** Chi phí dựng: **5.000–15.000 USD**; chi phí chạy tự động: **5–15 USD/lần × 50 lần phát hành/nhiệm vụ = 250–750 USD** → Tổng chi phí **5.250–15.750 USD**. So với rủi ro kỳ vọng: **0,1% × 75.000.000 USD = 75.000 USD/nhiệm vụ** (thấp hơn rủi ro ~5–14 lần), đồng thời chặn được cả lỗi "gắn nhãn đúng `N·s` nhưng giá trị vẫn là `lbf·s`". *Giả định:* thiệt hại 75 triệu USD theo GAO-02-195; chi phí dựng/chạy, 50 lần phát hành và xác suất sót lỗi 0,1% là ước đoán phân tích của nhóm. |

### Thẻ 3

| Mục | Nội dung |
| :--- | :--- |
| **Tên kiểm soát** | Operational Data Anomaly Detection & ISA Escalation – Giám sát bất thường quỹ đạo và tự động kích hoạt ISA |
| **Đặt ở đâu** | Bước dùng dữ liệu (tại hệ thống tiếp nhận tệp AMD, tính toán điều hướng và bảng điều khiển vận hành). |
| **Ngưỡng hoặc điều kiện** | Tự động kích hoạt khi xảy ra bất kỳ điều kiện nào: (1) tần suất xả mô-men AMD vượt **> 2 lần** kế hoạch trong 7 ngày liên tiếp; hoặc (2) phần dư sai lệch Doppler/ΔV vượt ngưỡng **3σ** (hoặc ngưỡng SIS phê duyệt) trong **2 chu kỳ đo liên tiếp**. Khi chạm ngưỡng → **tự động cách ly tệp AMD, mở phiếu ISA và tạm dừng cập nhật kết quả điều hướng** cho đến khi có chữ ký phê duyệt tiếp tục. |
| **Người ký (một chức danh)** | **Flight Operations Manager** (Trưởng vận hành bay) – người ký quyết định Stop/Go và đóng phiếu ISA. |
| **Tự động thế nào** | Hệ thống giám sát thời gian thực đối chiếu dữ liệu AMD và Doppler với đường cơ sở; khi vượt ngưỡng, tự động gắn cờ cách ly dữ liệu, tạo phiếu ISA trên hệ thống quản lý sự cố, gán người xử lý và theo dõi vòng đời `Open → Investigating → Resolved → Approved`, không dựa vào email tự phát. |
| **Bằng chứng để lại** | Log giám sát & lịch sử cảnh báo; mã phiếu ISA kèm mốc thời gian phát hiện; gói dữ liệu bị cách ly; báo cáo phân tích nguyên nhân gốc (RCA); bản ghi quyết định Stop/Go có chữ ký điện tử của người ký. |
| **Đáng làm không** | **Rất đáng làm.** Chi phí dựng: **3.000–8.000 USD**; chi phí vận hành/giám sát: **100–250 USD/tháng × 12 tháng = 1.200–3.000 USD/năm** → Tổng chi phí **4.200–11.000 USD/năm**. So với rủi ro kỳ vọng: **0,5% × 75.000.000 USD = 375.000 USD/nhiệm vụ** (thấp hơn rủi ro >30 lần). *Giả định:* thiệt hại 75 triệu USD theo GAO-02-195; chi phí dựng/duy trì và xác suất bất thường vận hành không được leo thang kịp thời 0,5% là ước đoán phân tích của nhóm (cần tinh chỉnh ngưỡng để giảm cảnh báo giả). |

## Đề xuất của nhóm

**Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố":** **Thẻ 1 – Unit & Schema Contract Validation** (Kiểm tra tự động đơn vị đo và hợp đồng giao diện).

**Lý do:** Thẻ 1 có tổng chi phí thấp nhất (~2.010–6.050 USD/nhiệm vụ) nhưng chặn trực tiếp nguyên nhân gốc ngay tại ranh giới hai hệ thống `SM_FORCES` và `Navigation`. Chỉ cần bắt buộc khai báo metadata đơn vị `N·s` theo SIS và từ chối tự động mọi tệp sai/thiếu đơn vị trong CI/CD lẫn runtime, dữ liệu `lbf·s` sẽ không bao giờ lọt vào tính toán quỹ đạo. Để khắc phục rủi ro phần mềm gắn nhầm nhãn `N·s` cho giá trị `lbf·s`, kế hoạch triển khai bổ sung bước đối chiếu mẫu với bộ dữ liệu tham chiếu.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
| :--- | :--- | :--- | :--- |
| Rà soát và chuẩn hóa đặc tả SIS, bắt buộc trường đơn vị `N·s` cho mọi tệp AMD. | Systems Engineering Lead | 02/12/2026 (T+2) | Cao |
| Cập nhật `SM_FORCES` chuyển đổi đầu ra sang `N·s` và xuất kèm metadata đơn vị. | Ground Software Development Lead | 05/12/2026 (T+5) | Cao |
| Xây dựng Unit & Schema Validator tại đầu ra `SM_FORCES` và đầu vào Navigation; từ chối 100% tệp sai/thiếu đơn vị. | Software Engineering Lead | 07/12/2026 (T+7) | Cao |
| Tạo bộ dữ liệu tham chiếu (Golden Dataset) kiểm tra giá trị thực tế, chống lỗi gán nhầm nhãn đơn vị. | Independent Verification and Validation Lead | 10/12/2026 (T+10) | Cao |
| Tích hợp validator vào CI/CD và runtime gate, tự động chặn phát hành/nạp nếu FAIL. | DevOps Lead | 12/12/2026 (T+12) | Cao |
| Thiết lập lưu trữ log kiểm tra PASS/FAIL, checksum và phiên bản dữ liệu phục vụ kiểm toán. | Data Steward | 14/12/2026 (T+14) | Vừa |
| Rà soát định kỳ tuân thủ SIS giữa hệ thống tạo và hệ thống dùng dữ liệu. | Systems Engineering Lead | Hằng tháng | Vừa |

**Kết quả kỳ vọng:** 100% tệp dữ liệu xung lực đi vào hệ thống Navigation được xác minh đơn vị `N·s` tự động trước khi tính toán quỹ đạo, có đầy đủ log và bằng chứng truy xuất.
