# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 13 trang (L08-1-01, L08-1-10, L08-1-05, L08-1-07, L08-1-09, L08-2-01, L08-1-08, L08-1-02, L08-1-03, L08-1-04, L08-3-15, L08-1-06, L08-2-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,75).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 07 để lại: hàm tuyến tính trên đặc trưng do người thiết kế chọn trước không đủ khi quan sát lớn (ảnh, nhiều biến); với hàm phi tuyến, bộ ba bất ổn (xấp xỉ hàm, bootstrap, dữ liệu khác chính sách) vẫn còn;
- bài toán: điều khiển từ quan sát lớn, học giá trị hành động bằng một mạng nơ-ron $Q_\theta(o,a)$;
- ví dụ chung là xe đua (Mát, Nóng, Quá nhiệt; chậm, nhanh), $\gamma=\tfrac12$, $\alpha=\tfrac14$, quan sát là mức nóng, chạy tay bằng mạng không tầng ẩn (trùng Q-learning bán gradient tuyến tính của Bài 07);
- ứng dụng thực tế có nguồn (Atari, Mnih và cộng sự 2015).

Phần lõi:
- **Cách làm thô:** Q-learning trực tuyến với mạng đi vòng rút gọn, rồi hai tính chất được đo bằng số trên ví dụ: các mẫu liền nhau tương quan, và mục tiêu di động khi cùng một tham số vừa dự đoán vừa tạo mục tiêu.
- **Thuật toán chính:** DQN (bộ nhớ phát lại, lô rút đều, mạng mục tiêu đồng bộ mỗi $C$ bước) đi vòng đầy đủ các bước 5–8: ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá. Phần đánh giá gồm phép thử loại bỏ thành phần, và giới hạn: mạng mục tiêu không cứu phản ví dụ hai trạng thái.
- **Hai cải tiến** đi vòng rút gọn: bộ tối ưu thích nghi (RMSProp, Adam) và tiền xử lý quan sát ảnh (chồng khung). Mỗi cải tiến nêu giới hạn bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng dữ liệu → kết quả.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": Q-learning bán gradient tuyến tính là trường hợp riêng của mạng Q không tầng ẩn; DQN với bộ nhớ dung lượng 1, lô một mẫu, $C=1$ trở về Q-learning trực tuyến;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới:
- Với Bài 06–07: chỉ nhắc lại Q-learning, bán gradient, đặc trưng cặp, bộ ba bất ổn; không định nghĩa lại.
- Với Bài 09: DQN kép, dueling, phát lại ưu tiên thuộc Bài 09; Bài 08 chỉ nêu chệch dương của phép cực đại như một giới hạn mở.
- Giả thiết phải đúng như ghi chú: DQN không có bảo đảm hội tụ tổng quát; bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối; mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ; số liệu Atari là điểm kiểm định cao nhất theo đúng điều kiện của Mnih và cộng sự (2015).

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20–30, trần 40 (NT-RL-20, tác giả nới trần 2026-12-27); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 80 (NT-RL-20, theo `deck_lint.py`); trung vị deck ≤ 35; số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
- Trang "Mục tiêu" (một dòng mỗi mục tiêu, 3–5 dòng, NT-RL-13) và "Nội dung" (một dòng mỗi mạch) không chịu trần 4 mục danh sách.
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Bài 01–03 là bài khái niệm: thuật toán của bài đi vòng rút gọn có thêm một trang "Cài đặt" (điểm lưu ý, không mã); không đòi tính chất, cải tiến đầy đủ như Bài 04–13.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ (ở mạch Tổng kết, "Liên kết ví dụ–toán" không đòi dòng thay số; chấm theo việc mỗi ký hiệu trên trang có nghĩa); sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.
- Ngoại lệ (NT11): trang "Vấn đề trung tâm" ở mạch mở đầu chỉ có một hộp "Câu hỏi:"; câu trả lời có điều kiện của từng mạch nằm ở ghi chú diễn giả của trang đó và ở trang kết luận của "Tổng kết". Không trừ điểm vì trang này thiếu câu trả lời.
- Trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" được trần 50 âm tiết.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 80 khi có hình (NT-RL-20); nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-1-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

**Thang có mốc** (dùng cho mọi tiêu chí; với mỗi điểm, ghi ở cột Mốc mốc đã dùng):

Thang điểm có mốc (áp cho mọi tiêu chí; ghi mốc đã dùng cạnh mỗi điểm, ví dụ "8 (mốc 8: còn chỗ phải đoán ở 3-07)"). Điểm lẻ 0,5 chỉ dùng giữa hai mốc liền nhau.

Mốc chung
- 6: thiếu một phần cần cho mục đích của mạch, hoặc có lỗi làm sinh viên hiểu sai.
- 7: ý chính đúng và đủ, nhưng sinh viên cần người giảng để nối các trang hoặc hiểu một bước.
- 8: sinh viên tự đọc hiểu được từ mặt trang; còn ít nhất một chỗ phải đoán (một bước nhảy, một ký hiệu chưa nhắc, một con số không có đường tính, một hình phải đọc kèm chữ ở chỗ khác).
- 9: sinh viên kể lại được mạch từ mặt trang, không còn chỗ phải đoán; các điểm còn góp ý chỉ là tinh chỉnh.
- 10: như 9 và không còn góp ý nào có ích.

Cụ thể hóa theo tiêu chí
- Ý đồ của mạch: 7 nêu được việc của mạch nhưng không thấy vì sao cần; 8 thấy vì sao cần nhưng lời kể lại cần dựa vào kiến thức ngoài trang; 9 kể lại được mục đích và lý do từ trang mở mạch và trạm dừng.
- Hiểu trực quan thuật toán: 7 kể được các bước nhưng không nói được vì sao thuật toán giải được bài toán; 8 nói được vì sao nhưng một bước then chốt chỉ có công thức; 9 nói được ý tưởng, các bước bằng lời và lý do mỗi bước, khớp listing và lượt chạy tay.
- Mạch dẫn dắt: 7 các trang đúng nhưng có chỗ chuyển đột ngột; 8 mỗi trang đẩy câu hỏi của mạch thêm một bước, còn một chỗ chuyển thiếu lý do; 9 không có trang thừa hay chỗ chuyển thiếu lý do.
- Trực quan hóa: 7 có hình nhưng hình chỉ minh họa; 8 hình mang ý chính nhưng còn trang cấu trúc hay quá trình viết bằng chữ; 9 mọi cấu trúc, quá trình, so sánh được vẽ, hình đọc được mà không cần chữ ở chỗ khác.
- Liên kết ví dụ–toán: 7 ví dụ đúng nhưng không nối với các số hạng của công thức; 8 nối được, còn một số hạng chưa có nghĩa trên trang; 9 kể lại được mỗi số hạng của công thức chính đo gì và làm gì với kết quả, kèm dòng thay số từ ví dụ.
- Cân bằng trực giác–chứng minh: 7 có kết quả nhưng thiếu lý do hoặc thiếu trực giác; 8 có cả hai, còn một kết quả chính thiếu ý tưởng chứng minh hay thiếu trực giác; 9 mỗi kết quả chính có trực giác trên ví dụ và ý tưởng chứng minh hoặc dòng chứng minh.
- Từ lý thuyết đến thuật toán: 7 thuật toán có nhưng không thấy tính chất nào sinh ra nó; 8 thấy, còn một bước của listing không gắn với tính chất; 9 mỗi bước của listing gắn với một tính chất hay một mục tiêu con đã nêu.
- Trả lời câu hỏi trung tâm (mạch Tổng kết): 7 có câu trả lời nhưng thiếu điều kiện; 8 có điều kiện, còn một câu chưa định tính hoặc lặp số của ví dụ; 9 trả lời định tính, đủ điều kiện, khớp câu hỏi ở mở đầu.
- Bảng phương pháp và giới hạn (mạch Tổng kết): 7 bảng thiếu cột hoặc thiếu một phương pháp; 8 đủ, còn một giới hạn không dẫn tới cải tiến kế tiếp; 9 mỗi hàng có quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn mở cải tiến kế tiếp.
- Câu hỏi tự kiểm tra (mạch Tổng kết): 7 chỉ hỏi nhắc lại; 8 có câu khái niệm, thiếu câu vận dụng sang tình huống mới; 9 có cả hai, mỗi câu kiểm một giả thiết hay một phân biệt.
```

---
# Báo cáo rà soát storyboard Bài 08 — Mạch 1. Mở đầu

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và mô tả hình dự kiến của `L08-1-01`–`L08-1-10`. Riêng `L08-1-03`, em đọc năm dòng mục tiêu ở mục 1.3 của `storyboard-chung.md` vì storyboard chỉ định đưa nguyên văn năm dòng ấy lên trang.

### 1.1. Ý đồ của phần này

Em cần học cách chọn hành động khi quan sát là những ảnh rất lớn, khiến bảng giá trị không thể lưu được và việc chọn đặc trưng bằng tay phụ thuộc từng trò chơi. Ví dụ xe đua cho thấy ngay cả khi quan sát rất nhỏ, cách chọn đặc trưng cũng có thể khiến em không bao giờ chọn được hành động tối ưu ở cả hai trạng thái. Bài này chuyển sang mạng nơ-ron tự học đặc trưng và đặt vấn đề làm thế nào để học giá trị hành động một cách ổn định.

Em còn thiếu hai mắt xích.

- `L08-1-02`, `L08-1-10` — Vì sao chuyển từ hàm tuyến tính sang mạng nơ-ron vẫn còn nguy cơ bất ổn — **không rút ra được từ trang chiếu**. Em chỉ biết cách học cũ có bộ ba bất ổn.
- `L08-1-07`, `L08-1-08` — Vì sao bài về mạng sâu lại dùng hàm tuyến tính của xe đua để tính tay và hàm ấy tương ứng với mạng nào — **không rút ra được từ trang chiếu**.

### 1.2. Các phương pháp và thuật toán em nhận ra

#### Bảng giá trị hành động — `L08-1-05`, `L08-1-07`

**Ý tưởng.** Lưu riêng một giá trị cho mỗi cặp quan sát và hành động.

Em tìm hàng ứng với quan sát hiện tại, đọc các giá trị trong hàng rồi chọn hành động có giá trị lớn nhất nếu muốn hành động tham lam. Khi học từ một chuyển, em sửa ô liên quan đến chuyển đó.

Cách này dùng được trên xe đua vì chỉ cần bốn ô. Với ảnh Atari, số hàng có thể có quá lớn và nhiều hàng chưa từng được cập nhật.

#### Hàm tuyến tính và Q-learning bán gradient — `L08-1-02`, `L08-1-05`, `L08-1-07`, `L08-1-08`

**Ý tưởng.** Chọn trước cách mô tả quan sát, sau đó học các trọng số để dự đoán giá trị hành động.

Em thực hiện một hành động, nhận phần thưởng và xem trạng thái tiếp theo. Em lấy dự đoán tốt nhất ở trạng thái tiếp theo, giảm giá trị ấy theo hệ số chiết khấu rồi cộng phần thưởng để tạo mục tiêu. Em so mục tiêu với dự đoán cho hành động vừa thực hiện và điều chỉnh trọng số theo sai số cùng hướng tăng dự đoán.

Khác với bảng, em có thể dùng cùng một bộ trọng số cho nhiều quan sát.

Trên xe đua, em lấy mức nóng nhân với trọng số của từng hành động. Mức nóng ở Nóng gấp đôi ở Mát, nên hành động nào tốt hơn ở Mát cũng tốt hơn ở Nóng. Trong khi đó, bảng tối ưu yêu cầu chạy nhanh ở Mát và chậm ở Nóng.

Em hiểu vì sao cách biểu diễn này thất bại, dù chưa chạy một bước học nào.

Tuy nhiên, bước học cụ thể, trọng số ban đầu và thứ tự các trọng số để em tự chạy lượt xe đua — **không rút ra được từ trang chiếu** (`L08-1-02`, `L08-1-07`).

#### Mạng Q — `L08-1-05`, `L08-1-06`, `L08-1-09`

**Ý tưởng.** Để mạng học cách biểu diễn quan sát cùng với cách dự đoán giá trị hành động.

Em đưa ảnh vào mạng. Mạng tính đặc trưng từ ảnh rồi cho một giá trị ứng với mỗi hành động hợp lệ. Em so các giá trị để chọn hành động tham lam.

Điểm khác với hàm tuyến tính trên đặc trưng chọn trước là khối tạo đặc trưng cũng được học. Điều này có ích vì đặc trưng phù hợp với một trò chơi có thể không phù hợp với trò khác.

Em chưa thấy cách một mạng có tầng ẩn có thể đổi thứ tự hai hành động giữa Mát và Nóng. Cơ chế cụ thể ấy — **không rút ra được từ trang chiếu** (`L08-1-05`, `L08-1-08`). Em có thể chờ phần tiếp theo để học.

#### Q-learning trực tuyến với mạng — `L08-1-03`, `L08-1-04`

**Ý tưởng.** Học mạng từ từng chuyển vừa quan sát được.

Theo sơ đồ, em đoán rằng sau mỗi tương tác, em lấy chuyển vừa thu để sửa dự đoán của mạng rồi tiếp tục tương tác.

Em biết cách học này có hai nguồn bất ổn. Hai nguồn ấy cụ thể là gì, chúng xuất hiện ở đâu trong quá trình cập nhật và vì sao có liên quan đến cách học cũ — **không rút ra được từ trang chiếu** (`L08-1-02`, `L08-1-04`).

#### DQN — `L08-1-01`–`L08-1-04`, `L08-1-09`

**Ý tưởng.** Dùng mạng Q sâu cùng bộ nhớ phát lại và mạng mục tiêu để học giá trị hành động.

Em biết DQN lưu dữ liệu và rút một lô từ bộ nhớ. Trên Atari, tác tử nhận ảnh, xử lý ảnh, tính giá trị từng hành động và có thể chọn hành động đạt giá trị lớn nhất.

So với cách học trực tuyến, DQN có thêm bộ nhớ và một mạng khác mang tên mạng mục tiêu.

Những điều sau **không rút ra được từ trang chiếu**.

- `L08-1-04` — Mẫu được rút theo quy tắc nào và vì sao dùng lại mẫu cũ có ích.
- `L08-1-04` — Mạng mục tiêu làm gì, khác mạng đang học ở đâu và khi nào được cập nhật.
- `L08-1-04`, `L08-1-10` — Mỗi cơ chế giải quyết nguồn bất ổn nào.

#### Bộ tối ưu thích nghi — `L08-1-03`, `L08-1-04`

**Ý tưởng.** Điều chỉnh bước học theo từng tọa độ của tham số.

Em hiểu rằng một bước học chung có thể không phù hợp với mọi tọa độ. Bộ tối ưu thích nghi thay đổi cách tính bước cập nhật.

Cách xác định tọa độ nào cần bước lớn hay nhỏ và các phép tính cụ thể — **không rút ra được từ trang chiếu** (`L08-1-04`).

#### Tiền xử lý ảnh, chồng khung và cắt phần thưởng — `L08-1-03`–`L08-1-05`, `L08-1-09`

**Ý tưởng của chồng khung.** Dùng nhiều ảnh liên tiếp để cung cấp thông tin chuyển động mà một ảnh riêng lẻ còn thiếu.

Em nhận các khung ảnh, xử lý chúng rồi ghép bốn khung thành một quan sát đưa vào mạng. So với một khung, nhiều khung cho em cơ hội nhận ra vật đang chuyển động theo hướng nào.

Thứ tự xử lý ảnh chính xác, cách thay khung cũ bằng khung mới, cách cắt phần thưởng và hậu quả của việc cắt phần thưởng — **không rút ra được từ trang chiếu** (`L08-1-03`, `L08-1-04`, `L08-1-09`).

### 1.3. Các công thức chính em đọc được

#### Cập nhật Q-learning bán gradient — `L08-1-02`

\[
w\leftarrow w+\alpha
\underbrace{[Y_t-\hat q(S_t,A_t,w)]}_{(1)}
\underbrace{\nabla_w\hat q(S_t,A_t,w)}_{(2)}.
\]

- \(w\) là các trọng số đang được điều chỉnh.
- \(S_t,A_t\) xác định trạng thái hiện tại và hành động vừa làm.
- \(\hat q(S_t,A_t,w)\) là giá trị em đang dự đoán cho hành động ấy.
- \(Y_t\) là mục tiêu dùng để so sánh.
- Phần (1) đo dự đoán còn thiếu hay thừa bao nhiêu so với mục tiêu.
- Phần (2) cho biết phải thay đổi trọng số theo hướng nào để dự đoán tăng.
- \(\alpha\) điều chỉnh độ lớn của bước thay đổi.

Nếu dự đoán thấp hơn mục tiêu, em đi theo hướng tăng dự đoán. Nếu dự đoán cao hơn mục tiêu, em đi theo hướng ngược lại.

Vì sao gọi là *bán gradient*, cụ thể là phần nào được giữ cố định khi lấy đạo hàm — **không rút ra được từ trang chiếu** (`L08-1-02`), ngoài việc nhận ra đạo hàm chỉ được viết trên phần dự đoán.

#### Mục tiêu Q-learning — `L08-1-02`

\[
Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w).
\]

- \(R_{t+1}\) là phần thưởng vừa nhận.
- \(S_{t+1}\) là trạng thái tiếp theo.
- Phép cực đại lấy giá trị dự đoán tốt nhất trong các hành động ở trạng thái tiếp theo.
- \(\gamma\) làm giảm đóng góp của phần giá trị tương lai.

Em cộng hai phần để có mục tiêu cho hành động vừa làm.

Ở `L08-1-07`, Quá nhiệt được ghi giá trị bằng không, nên em có thể hiểu mục tiêu của chuyển cuối chỉ còn phần thưởng âm mười.

Em nhận ra cùng một \(w\) xuất hiện trong cả mục tiêu và dự đoán. Hậu quả của việc dùng chung trọng số này — **không rút ra được từ trang chiếu** (`L08-1-02`).

#### Kích thước quan sát Atari — `L08-1-05`

\[
84\cdot84\cdot4=28\,224,\qquad
2^{28\,224}\approx1{,}86\cdot10^{8\,496}.
\]

Mỗi khung có 84 hàng và 84 cột. Bốn khung cùng nhau cho 28 224 số.

Nếu mỗi số chỉ có hai khả năng thì mỗi vị trí lại nhân đôi số tổ hợp có thể có. Số tổ hợp này cho em biết bảng có thể cần đến bao nhiêu hàng nếu muốn dành một hàng cho mỗi quan sát có thể biểu diễn.

Em hiểu vì sao không thể lưu bảng đầy đủ. Tuy nhiên, quan sát lớn được xác định theo kích thước của từng ảnh hay theo số lần quan sát lặp lại trong dữ liệu — **không rút ra được từ trang chiếu** (`L08-1-05`, `L08-1-06`).

#### Giá trị hành động của mạng — `L08-1-06`

\[
Q_\theta(o,a).
\]

Em hiểu \(o\) là quan sát, \(a\) là hành động và \(\theta\) là tham số mạng. Kết quả là một giá trị để so với giá trị của các hành động khác tại cùng quan sát.

Em biết mình cần học hàm này từ tương tác để việc chọn hành động tham lam cho lợi tức kỳ vọng cao.

Quan hệ chính xác giữa \(S_t\) ở công thức cũ, \(O_t\) ở hình Markov và \(o(s)\) ở xe đua, cũng như quan hệ giữa \(w\) và \(\theta\) — **không rút ra được từ trang chiếu** (`L08-1-02`, `L08-1-06`–`L08-1-08`).

#### Hàm tuyến tính và chênh lệch giữa hai hành động — `L08-1-07`, `L08-1-08`

\[
\hat q(s,a,w)=o(s)w_a,
\qquad
\Delta(s)=o(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Em lấy mức nóng của trạng thái nhân với trọng số của hành động đang xét. Sau đó em lấy giá trị của nhanh trừ giá trị của chậm.

- Hiệu dương thì chọn nhanh.
- Hiệu âm thì chọn chậm.
- Hai trọng số khác nhau nên ở hai mức nóng dương sẽ không có trường hợp hòa.

Vì mức nóng đi từ một lên hai nên chênh lệch gấp đôi và giữ nguyên dấu.

\[
\Delta(\mathrm N)=2\Delta(\mathrm M).
\]

Còn với bảng giá trị tối ưu ở trang trước,

\[
\Delta_*(\mathrm M)=\frac72-\frac{11}4=\frac34,\qquad
\Delta_*(\mathrm N)=-10-\frac52=-\frac{25}2.
\]

Ở Mát, nhanh tốt hơn. Ở Nóng, chậm tốt hơn. Như vậy, em cần hai chênh lệch trái dấu, điều hàm tuyến tính đang dùng không làm được.

**Đây là đoạn em có thể tự kể lại đầy đủ nhất trong mạch.**

---

## 2. Nhận định chung về bản sau chỉnh sửa

**Bản sửa đã giải quyết được phần lớn vấn đề về trình tự và tính đúng của ví dụ xe đua.** Cải thiện đáng kể nhất là sinh viên có thể tự phát hiện giới hạn của đặc trưng mức nóng bằng một lập luận ngắn, có số liệu và có điều kiện loại trừ trường hợp hòa.

So với bản được nhận xét lần trước, trọng tâm cần sửa đã chuyển sang ba việc.

1. `L08-1-02`, `L08-1-04` — Làm rõ vì sao học được đặc trưng vẫn chưa giải quyết nguy cơ bất ổn.
2. `L08-1-06`–`L08-1-08` — Nối bài toán tổng quát với mạng không tầng ẩn dùng để chạy tay, đồng thời bổ sung dữ kiện còn thiếu.
3. `L08-1-09` — Đưa nguồn ứng dụng lên mặt trang và sửa cách biểu diễn đầu vào Atari.

Việc sinh viên chưa kể được toàn bộ DQN, RMSProp hay Adam ở mục 1 là kết quả của phép đọc thử. Tôi không trừ điểm vì mạch mở đầu chưa trình bày các thuật toán sẽ được dạy ở mạch sau. Điểm trừ tập trung vào những mối liên hệ mà mạch mở đầu cần thiết lập.

## 3. Đối chiếu từng đề xuất của lần nhận xét trước

Các mã trang dưới đây là mã của bản mới. Ba trang ở giữa mạch đã đổi thứ tự và được đánh lại mã.

### 3.1. `L08-1-05` — So sánh ba cách biểu diễn

**Đã thực hiện tốt.**

Bản mới tiếp thu gần như đầy đủ mục 3.1 của nhận xét trước.

- Hình có ba cột cùng nhận một quan sát.
- Bảng có ô vừa cập nhật và các hàng chưa gặp.
- Hàm tuyến tính có khối đặc trưng cố định với biểu tượng khóa.
- Mạng Q có khối đặc trưng học được.
- Giả thiết mỗi số chỉ nhận hai giá trị đã có trên mặt trang.
- Phép xấp xỉ \(1{,}86\cdot10^{8\,496}\) chính xác.
- Câu khẳng định quá mạnh về việc một cập nhật làm đổi mọi dự đoán đã được bỏ.

**Còn một điểm trừ — Trực quan hóa, Từ lý thuyết đến thuật toán.**

Cột cuối mang tên “Mạng Q”, trong khi các mạch sau còn dùng mạng Q không tầng ẩn. Sinh viên dễ hiểu mọi mạng Q đều có khối học đặc trưng.

Đổi tên cột cuối thành **“Mạng Q có tầng ẩn”**. Giữ hai thành phần được học cùng màu hoặc cùng kiểu đường viền, phân biệt với khối có biểu tượng khóa.

Nên bổ sung một chi tiết nhỏ ở cột bảng. Vẽ hai quan sát gần giống nhau nhưng nằm ở hai hàng khác nhau, một hàng có giá trị và một hàng còn trắng. Chi tiết này giúp sinh viên nhìn thấy vấn đề sử dụng kinh nghiệm cũ khi gặp một quan sát mới.

### 3.2. `L08-1-07` — Xe đua trở thành dữ liệu có thể sử dụng

Trang này tương ứng với `L08-1-06` của lần trước.

**Đã thực hiện khá tốt về hình, còn thiếu dữ kiện để chạy tay.**

Đã thực hiện:

- Ghi mức nóng dưới hai trạng thái.
- Che xác suất chuyển.
- Ghi rõ Quá nhiệt kết thúc và có giá trị bằng không.
- Chuyển bốn mẫu thành một dải đường đi, giữ \(\tau_0,\ldots,\tau_3\).
- Đánh dấu ô lớn nhất của từng hàng giá trị tối ưu.
- Chuyển mốc tham số cuối lượt sang `L08-2-10`.
- Công khai vai trò phi ví dụ của xe đua.

Chưa thực hiện:

- \(\alpha=\tfrac14\).
- Khởi tạo bằng không.
- Thứ tự tọa độ chậm rồi nhanh.
- Mạng không tầng ẩn tương ứng với hàm tuyến tính của Bài 07.
- Trình tự hiện dần của đồ thị, bảng và đường đi.

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**

Đề xuất giữ ba phần hiện có nhưng cho xuất hiện theo thứ tự sử dụng.

1. Hiện đồ thị, làm rõ tác tử thấy mức nóng và không biết xác suất chuyển.
2. Hiện bảng với tiêu đề **“Giá trị tối ưu để đối chiếu”**. Viền hai ô \(7/2\) và \(5/2\).
3. Hiện dải đường đi. Khi mỗi chuyển xuất hiện, cạnh tương ứng trên đồ thị sáng lên.

Điểm quan trọng là tách **thông tin tác tử được sử dụng** khỏi **thông tin người học được dùng để kiểm tra**. Chữ “đã biết” hiện nay chưa nói rõ ai biết bảng \(q_*\).

Có thể thay phần chữ của trang bằng:

> Tác tử chỉ thấy mức nóng. Xe đua chỉ thiếu điều kiện về độ lớn của tập quan sát.
>
> Mạng không tầng ẩn dùng lại đặc trưng của Bài 07.

Đưa quy ước chậm (ch), nhanh (nh) vào hình và dùng công thức hiển thị thứ hai bên cạnh dải đường đi.

\[
\gamma=\tfrac12,\qquad \alpha=\tfrac14,\qquad
w_0=(0;0),\qquad w=(w_{\mathrm{ch}};w_{\mathrm{nh}}).
\]

Cách sửa này vẫn giữ một ví dụ và một cách tham số hóa, không cần mở thêm trang.

Tôi đã kiểm lại bốn cập nhật theo `ghi-chu.md`. Dãy tham số tương ứng là

\[
(0;0)\to(0;\tfrac12)\to
(\tfrac58;\tfrac12)\to
(\tfrac58;\tfrac{33}{32})\to
(\tfrac58;-5).
\]

Giữ dãy này cho `L08-2-10`. Ở mạch mở đầu chỉ cần cung cấp đủ dữ kiện xuất phát.

### 3.3. `L08-1-08` — Câu hỏi về chính sách đạt được

Trang này tương ứng với `L08-1-07` của lần trước.

**Đã sửa tốt phần toán học. Đây là cải thiện quan trọng nhất của bản mới.**

Điều kiện \(w_{\mathrm{ch}}\ne w_{\mathrm{nh}}\) đã loại bỏ sự nhập nhằng khi hai hành động cùng cực đại. Phương án B đã chính xác. Hai phép trừ cho giá trị tối ưu cũng đúng.

Câu hỏi có một ưu điểm sư phạm đáng giữ. Sinh viên có thể bác bỏ khả năng học được chính sách tối ưu chỉ bằng cách xét lớp hàm, chưa cần biết thuật toán hội tụ hay chạy bao lâu.

**Còn một điểm trừ — Trực quan hóa, Cân bằng trực giác–chứng minh.**

Hình so sánh dấu được đề xuất ở lần trước chưa xuất hiện. Phần lời giải hiện vẫn dành cả hai công thức hiển thị cho lập luận đại số.

**Hình đề xuất cho phần hiện lời giải**

Dùng hai hàng Mát và Nóng, mỗi hàng có một đường ngang với điểm hòa ở giữa. Phía trái ghi “Chọn chậm”, phía phải ghi “Chọn nhanh”.

- Với \(w=(1;2)\), đặt hai điểm ở \(+1\) và \(+2\).
- Với \(w=(3;1)\), đặt hai điểm ở \(-2\) và \(-4\).
- Đặt cạnh đó hai dấu mốc tối ưu bằng ký hiệu khác, ở \(+3/4\) và \(-25/2\).

Hai bộ trọng số lấy ngay từ câu hỏi tự kiểm tra trong `ghi-chu.md` §1.3. Đây là hai lần thế số vào cùng hàm của xe đua.

Có thể dùng hai trục riêng cho chênh lệch dự đoán và chênh lệch tối ưu để tránh việc \(-25/2\) làm các điểm còn lại dồn sát gốc. Giữ cùng quy ước trái, phải và điểm hòa.

Hình này giúp sinh viên tự kiểm cả bốn lựa chọn. Hai chính sách luôn chậm và luôn nhanh đều đạt được, còn hai chính sách đổi hành động theo trạng thái đều bị loại.

**Lời giải thay thế**

> **Lời giải:** B. Hai chênh lệch luôn cùng dấu. Chính sách tối ưu cần chúng trái dấu.

Giữ dòng thay số của \(\Delta_*\). Dùng hình thay phần diễn giải lặp lại phép nhân đôi. Trang hiện đã khoảng 39 âm tiết, nên cần thay chữ khi thêm hình.

**Một chỗ cần sửa đồng bộ — Liên kết ví dụ–toán.**

`storyboard-chung.md` mục 2, hàng mạch 1 vẫn ghi “mọi \(w\) chỉ cho ‘luôn chậm’ hay ‘luôn nhanh’”. Phần “Câu chuyện” đầu `storyboard-mach.md` cũng chưa nhắc điều kiện hai trọng số khác nhau.

Đề nghị thống nhất với `L08-1-08`. Khi hai trọng số bằng nhau, cả hai hành động cùng cực đại ở cả hai trạng thái. Kết luận cần điều kiện loại trừ hòa hoặc một quy tắc phá hòa thích hợp.

### 3.4. `L08-1-02`, `L08-1-10` — Nguy cơ bất ổn còn lại

**Đã thực hiện một phần.**

Đưa bộ ba bất ổn trở lại mặt trang là một cải thiện đúng hướng. Câu hỏi cuối mạch đã có tiền đề rõ hơn bản trước.

Tuy nhiên, câu hiện nay là:

> Cách học này có đủ bộ ba bất ổn (deadly triad).

Sinh viên vẫn phải nhớ ba thành phần và tự suy ra chúng còn tồn tại khi dùng mạng phi tuyến.

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

Đây là chỗ cần sửa trước tiên. Bài học có hai khó khăn khác nhau.

- Chọn đặc trưng không phù hợp khiến chính sách mong muốn nằm ngoài khả năng biểu diễn.
- Cách cập nhật giá trị có thể bất ổn ngay cả khi đã chọn được một hàm có khả năng biểu diễn tốt.

`L08-1-08` giải quyết rất tốt khó khăn đầu. Khó khăn thứ hai cần một câu đủ rõ ở `L08-1-02`.

Đề xuất thay câu hiện tại bằng:

> **Nhắc lại:** Khi dùng mạng phi tuyến, Q-learning vẫn kết hợp xấp xỉ hàm, bootstrap và học khác chính sách.

Giữ tên “bộ ba bất ổn (deadly triad)” bằng cách đặt nó làm tiêu đề ngắn của phần nhắc lại hoặc gắn trực tiếp với ba thành phần trong hình.

Để có đủ chỗ, đưa “sai số TD” và “hướng tăng dự đoán” vào đúng hai ngoặc dưới công thức, bỏ chú giải số riêng. Có thể chia công thức hiện tại thành hai dòng hiển thị, mục tiêu trước và cập nhật sau, đúng thứ tự sinh viên thực hiện.

`L08-1-10` tiếp tục chỉ có một hộp câu hỏi. Nên thống nhất “để quá trình học ổn định” với mục 1.1 của `storyboard-chung.md` và `L08-6-03`. Khác biệt hiện tại chỉ là văn phong, không tính điểm trừ.

### 3.5. `L08-1-06` — Đặc tả bài toán và giả thiết

Trang này tương ứng với `L08-1-08` của lần trước.

**Đã thực hiện tốt về trình tự và hình Markov, chưa đầy đủ về định nghĩa.**

Việc đưa trang này lên trước xe đua đã sửa đúng vấn đề lớn nhất về trình tự ở bản cũ.

Hình mới cũng tốt hơn bảng chữ trước đây. Ba đầu ra gồm phần thưởng, quan sát kế và cờ kết thúc, có nhãn “phân phối”, giúp sinh viên tránh hiểu Markov là môi trường tất định.

**Tiêu chí bị trừ — Ý đồ của mạch, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

So với Định nghĩa 08.1 trong `ghi-chu.md` §1.2, còn thiếu hoặc chưa rõ bốn điểm.

1. “Lớn” là tính chất của tập quan sát trong tương quan với dữ liệu thu được. Một ảnh có nhiều điểm ảnh chưa đủ để kết luận các quan sát hiếm khi lặp lại.
2. Tác tử nhận một ảnh hoặc vector quan sát thay cho trạng thái.
3. Bài toán đòi học từ tương tác khi chưa có sẵn hàm đặc trưng thích hợp.
4. Các điều kiện có trạng thái kết thúc, phần thưởng bị chặn và hệ số chiết khấu nhỏ hơn một chưa được thể hiện đầy đủ.

Đề nghị phân bổ lại ngay trên hai trang hiện có.

**`L08-1-05`**

Giữ phép đếm và hình ba cột, rút phần chữ thành:

> Bốn khung Atari chứa 28 224 số. Ngay cả với hai giá trị mỗi số, bảng Q cũng quá lớn.
>
> Đặc trưng chọn tay phụ thuộc từng trò.

Gắn với các hàng trắng trong hình một chú thích ngắn về quan sát hiếm lặp. Cần trình bày đây là đặc điểm của dữ liệu đang xét. Phép đếm số tổ hợp tự nó chưa chứng minh tần suất lặp.

**`L08-1-06`**

Trên hình, đổi nhãn đầu vào thành “Quan sát hiện tại” và “Hành động”. Đặt chữ “Markov” trên quan hệ phân phối đã vẽ. Thêm đường nối từ trạng thái môi trường tới quan sát, có hình ảnh và vector làm hai dạng quan sát.

Đặt điều kiện định lượng vào một dòng hiển thị:

\[
|R_{t+1}|\le R_{\max},\qquad
0\le\gamma<1,\qquad |\mathcal A|<\infty.
\]

Phần chữ có thể viết:

> Tác tử không biết động lực cố định của môi trường. Phần lớn quan sát chỉ gặp một lần.
>
> **Định nghĩa.** Học \(Q_\theta(o,a)\) từ tương tác để chính sách tham lam đạt lợi tức kỳ vọng cao.

Trong hình giữ cờ kết thúc và thể hiện môi trường có trạng thái kết thúc. Khối đặc trưng học được ở `L08-1-05` đảm nhiệm việc giải thích cách tiếp cận mới.

#### Khung định nghĩa → ví dụ → phi ví dụ

**Điểm trừ về Mạch dẫn dắt, Liên kết ví dụ–toán — `L08-1-05`–`L08-1-09`.**

Bản mới đã công khai phi ví dụ nhưng chưa có một ví dụ dương rõ ràng của toàn bộ Định nghĩa 08.1 sau khi phát biểu định nghĩa.

- Atari minh họa kích thước quan sát rất tốt, nhưng bốn khung không bảo đảm Markov.
- Xe đua thỏa các giả thiết còn lại nhưng chỉ có hai quan sát.

Có thể hoàn thiện khung bằng một hình kết quả nhỏ ngay trong `L08-1-06`. Minh họa một trò chơi mô phỏng có ảnh thể hiện đầy đủ trạng thái và các ảnh hiếm lặp, dưới các giả thiết đã nêu trên trang. Đặt cạnh hình Markov với nhãn “Ảnh đủ thông tin”.

Sau đó, `L08-1-07` cho thấy xe đua chỉ thiếu thuộc tính về độ lớn. `L08-1-08` chỉ ra giới hạn biểu diễn và `L08-1-09` liên hệ ứng dụng thực tế.

Không cần mở ví dụ tính tay thứ hai.

### 3.6. `L08-1-09` — Ứng dụng DQN trên Atari

**Đã thực hiện tốt việc chọn ứng dụng, chưa hoàn thành yêu cầu về nguồn.**

Bỏ bảng ba hệ thống và tập trung vào Atari là quyết định hợp lý. Hình mới cho sinh viên nhìn thấy đầu vào, mạng, các giá trị hành động và cách chọn hành động.

Ba chi tiết vẫn cần sửa.

#### Nguồn chưa xuất hiện trên mặt trang

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Đề xuất trước yêu cầu đưa nguồn lên mặt trang. Bản mới còn ghi rõ năm và nguồn chỉ ở ghi chú diễn giả.

Việc trình kiểm tra tự động có thể nhận ra nguồn trong ghi chú chưa giúp sinh viên biết ai đã thực hiện thí nghiệm với 49 trò.

Có thể sửa thành:

> Mnih và cộng sự (2015) huấn luyện riêng DQN cho 49 trò Atari, dùng chung kiến trúc và bộ siêu tham số.

Thông tin này phù hợp với [bài báo gốc trên Nature](https://www.nature.com/articles/nature14236).

#### Bốn khung thô và bốn khung đầu vào đang bị lẫn

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán.**

Mô tả hiện tại bắt đầu bằng “bốn khung thô”. Trong khi đó, `L08-1-05` đếm bốn khung \(84\times84\) sau tiền xử lý.

Theo `ghi-chu.md` §5.1, còn có thao tác lấy cực đại hai khung, thu nhỏ, chồng khung và lặp hành động. Bốn khung đầu vào của mạng không đồng nghĩa với bốn khung thô liên tiếp.

Đề nghị vẽ theo thứ tự:

- Một dải ảnh màn hình thô.
- Khối tiền xử lý.
- Bốn ảnh đã xử lý, mỗi ảnh \(84\times84\), xếp theo thời gian.
- Khối học đặc trưng bằng mạng tích chập.
- Các giá trị ứng với hành động hợp lệ.

Dùng lại cách vẽ bốn khung ở `L08-1-05` và `L08-5-02`, để sinh viên nhận ra đây là cùng một đại lượng.

#### Hành động cực đại cần được gọi đúng vai trò

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Hình viết “giá trị lớn nhất viền đậm là hành động được chọn”. Cách ghi này dễ khiến sinh viên hiểu DQN luôn chọn hành động cực đại khi tương tác.

Nên ghi **“Hành động tham lam”** ở mũi tên đi ra từ ô lớn nhất. Chính sách hành vi còn có khám phá, sẽ được trình bày trong phần thuật toán.

Có thể tận dụng phần chữ còn lại trên trang để ghi:

> Bốn khung ảnh chưa bảo đảm quan sát có tính Markov.

Điều này đồng thời chuẩn bị cho giới hạn mở mạch tiền xử lý.

---

## 4. Các chỉnh sửa còn lại theo trang

### `L08-1-01` — Bìa

**Đạt.**

Tên bài ngắn, không có câu luận điểm, không có mã nội bộ. Không cần thêm trang tiêu đề riêng cho mạch mở đầu.

### `L08-1-02` — Giải thích tên ở lần dùng đầu

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Có sự khác biệt giữa cam kết trong `storyboard-chung.md` mục 1.8 và chữ thực tế của `L08-1-02`.

Mục 1.8 cho biết trang này giải thích TD, mạng Q, \(O_t\), \(Q_\theta(o,a)\) và \(\mathbf q_\theta(o)\). Mặt trang hiện chỉ giải thích DQN và tham số \(\theta\). Ngay phần “Lý do” của trang cũng nói TD đã có tên đầy đủ, trong khi chú giải chỉ ghi “sai số TD”.

Đề nghị phân bố theo nơi sinh viên cần sử dụng.

- `L08-1-02` — Ghi “sai phân thời gian (TD)” ngay dưới phần sai số. Giữ tên đầy đủ của DQN.
- `L08-1-05` — Gắn ý mạng Q trả giá trị cho từng hành động vào cột mạng.
- `L08-1-06` — Giải thích \(O_t\) bằng hình và \(Q_\theta(o,a)\) trong hộp định nghĩa.
- `L08-2-01` — Giới thiệu vector \(\mathbf q_\theta(o)\) khi thực sự sử dụng vector.

Không cần đưa toàn bộ ký hiệu lên một trang tiên quyết đã khoảng 38 âm tiết.

### `L08-1-03` — Mục tiêu học tập

**Đã thực hiện tốt đề xuất lần trước.**

Năm dòng phù hợp NT-RL-13. Việc gộp chạy DQN với điều kiện dùng mẫu cũ hợp lý. Tên Adam được để đến khi giới thiệu bộ tối ưu.

Có thể tinh chỉnh hai dòng mà không tính thành điểm trừ riêng.

- Dòng 3 nên viết “Chạy tay DQN và giải thích điều kiện dùng lại mẫu cũ” để giữ động từ đo được.
- Dòng 5 nên viết “Tính bước tối ưu thích nghi và đánh giá tác động của việc cắt phần thưởng”.

Dòng 5 hiện có cấu trúc “Tính bước tối ưu thích nghi, tác động cắt phần thưởng”, khiến người đọc phải tự bổ sung quan hệ giữa hai vế.

### `L08-1-04` — Sơ đồ nội dung

**Đã thực hiện một phần đề xuất lần trước.**

Sơ đồ có sáu khối và có các giới hạn dưới mũi tên. Hai khối cải tiến đã nêu được động lực tương đối rõ. Tuy nhiên, mũi tên quan trọng nhất của toàn bài vẫn chỉ ghi “hai nguồn bất ổn”.

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Đề nghị giữ danh sách sáu mạch và dành hình cho các quan hệ nguyên nhân.

Giữa Q-learning trực tuyến và DQN, tách thành hai đường nối:

- **Mẫu liền nhau → Rút lô ngẫu nhiên.** Vẽ bốn ô dữ liệu theo thời gian, sau đó đánh dấu hai ô cách nhau.
- **Mục tiêu di động → Giữ mục tiêu tạm thời.** Vẽ dự đoán và mục tiêu cùng dịch chuyển ở bên trái. Bên phải, dự đoán tiến gần một mục tiêu đứng yên trong một đoạn.

Hai hình chỉ cần biểu diễn định tính. Các con số sẽ có ở `L08-2-11`, `L08-2-12`.

Ở hai mạch cải tiến, dùng hai mũi tên dài ngắn khác nhau cho bước cập nhật theo tọa độ và hai vị trí liên tiếp của một quả bóng cho thông tin chuyển động.

Ngoài ra, nhãn “Tổng kết: kết quả, bài tập” vẫn còn nguyên. Nếu muốn chỉ bài tập về nhà, nên ghi rõ “Tự kiểm tra, bài về nhà”. Bài tổng hợp có lời giải thuộc cuối mạch 5.

### `L08-1-07`–`L08-1-08` — Phân biệt hai vai trò của xe đua

**Tiêu chí bị trừ — Ý đồ của mạch, Từ lý thuyết đến thuật toán.**

Đây là mối nối còn thiếu rõ nhất sau khi đã sửa thứ tự.

Sinh viên có thể tự hỏi vì sao vừa chứng minh cách biểu diễn này không đạt chính sách tối ưu, bài giảng lại tiếp tục dùng chính nó để chạy DQN.

Cần cho sinh viên biết rằng:

- Mạng có tầng ẩn được dùng để minh họa khả năng học đặc trưng.
- Mạng không tầng ẩn được dùng để sinh viên tính tay và so sánh các cơ chế học trên cùng dữ liệu.

Nếu chưa đủ chỗ ở `L08-1-07`, hãy đặt câu nối sau ở `L08-2-01` hoặc `L08-2-04`.

> Mạng có tầng ẩn có thể đổi thứ tự hai hành động. Mạng không tầng ẩn giúp đối chiếu từng cập nhật với Bài 07.

`L08-2-02` là nơi thích hợp để minh họa điều thứ nhất bằng chính mạng hai nơ-ron ẩn của Ví dụ 08.3 trong ghi chú. Hai mức nóng lần lượt cho đặc trưng \((1;0)\) và \((0;1)\), từ đó có thể tạo hai hàng giá trị tối ưu khác nhau.

Như vậy, kết luận ở `L08-1-08` trở thành câu hỏi có lời giải trực quan ngay khi sang mạch 2.

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Tôi đối chiếu mặt trang mạch 1 với mục 1.5, 1.7, 1.9, 1.10 và bản đồ mạch trong `storyboard-chung.md`, cùng nội dung nguồn trong `ghi-chu.md`.

Tệp chung được cung cấp kết thúc ngay đầu mục 3. Vì vậy, đối với các mạch 2–6, có thể kiểm tra trình tự và nội dung đã cam kết, chưa thể xác nhận từng dòng mã giả, từng hiệu ứng hiện dần hoặc từng câu thực tế trên mặt trang.

### 1. Bài toán — `L08-1-05`, `L08-1-06`

**Đã sửa đúng trình tự.**

Thứ tự hiện nay là hiện tượng quan sát lớn, giới hạn của cách biểu diễn, rồi phát biểu bài toán điều khiển. Sinh viên biết mình cần học gì trước khi đi vào xe đua.

Điểm trừ còn lại về **Mạch dẫn dắt** là khung định nghĩa, ví dụ dương và phi ví dụ chưa hoàn chỉnh như đã nêu ở mục 3.5.

Ngoài ra, `storyboard-chung.md` mục 1.10 vẫn liệt kê `L08-1-07` trước `L08-1-06`. Đây là dấu vết của thứ tự cũ. Cần sửa tài liệu chung cho khớp với thứ tự thực tế, không tính thêm một lỗi đảo trang cho bản mới.

### 2. Ví dụ — `L08-1-07`, `L08-1-08`

**Đúng vị trí, ví dụ phù hợp, thiếu một số dữ kiện.**

Xe đua đã đảm nhiệm được ba vai trò:

- Phi ví dụ chỉ thiếu thuộc tính về độ lớn của tập quan sát.
- Dữ liệu chung để chạy tay.
- Minh họa giới hạn của đặc trưng chọn trước.

Cần hoàn thiện dữ kiện khởi tạo và mạng không tầng ẩn theo mục 3.2.

Việc đặt câu hỏi về khả năng biểu diễn ngay sau xe đua là hợp lý. Câu hỏi kiểm tra cách biểu diễn đã học trước đó, chưa thay thế phần tính chất của thuật toán mới.

### 3. Ứng dụng thực tế có nguồn — `L08-1-09`

**Đúng vị trí, chưa đạt đầy đủ yêu cầu về nguồn trên mặt trang.**

**Điểm trừ — Mạch dẫn dắt.**

Nên đưa Mnih và cộng sự (2015) vào câu mô tả thí nghiệm. Giữ kết quả định lượng chi tiết cho `L08-3-15`, `L08-3-16`.

Không cần đưa TD-Gammon và các môi trường notebook trở lại mạch mở đầu.

### 4. Tính chất của bài toán — `L08-2-01`–`L08-2-07`

**Đúng theo bản đồ.**

Chuỗi mạng Q, các dạng biểu diễn, trường hợp riêng tuyến tính, hàm mất mát TD và bán gradient có quan hệ hợp lý.

Có một liên hệ nên làm nổi bật khi dựng `L08-2-01`, `L08-2-05`. Giả thiết Markov ở `L08-1-06` cho phép viết mục tiêu Q-learning theo quan sát kế tiếp. Nếu sinh viên thấy ngay giả thiết này được sử dụng ở đâu, phần Markov sẽ có ý nghĩa rõ hơn trước khi đến câu chuyện dùng mẫu cũ.

Cần giữ đúng chữ **“trường hợp riêng”** ở `L08-2-04` và `L08-2-06`, phân biệt quan hệ giữa hai lớp hàm với quan hệ giữa hai quy tắc cập nhật.

### 5. Ý tưởng thuật toán và một cập nhật tính tay — `L08-2-08`, `L08-3-01`–`L08-3-08`

**Đúng theo bản đồ.**

Hai phép tính được chọn phù hợp để so sánh.

- Q-learning trực tuyến, sau \(\tau_0\), cho \((0;\tfrac12)\).
- DQN, sau lô \(\{\tau_0,\tau_1\}\) với hai mạng khởi tạo bằng không, cho \((\tfrac14;\tfrac14)\).

Nên dùng cùng màu cho cùng một hành động ở cả hai trang. Mẫu nhanh ở Mát tác động lên tọa độ nhanh, mẫu chậm ở Nóng tác động lên tọa độ chậm.

Hai nguồn bất ổn đã được đặt trước hai cơ chế chính của DQN. Đây là quan hệ đúng với yêu cầu của bài.

### 6. Listing và chạy tay hiện dần — `L08-2-09`–`L08-2-10`, `L08-3-09`–`L08-3-12`

**Đúng theo bản đồ.**

Listing DQN gồm thân chính và hàm con trên hai trang kế tiếp, sau đó là chạy tay. Không có trang lý thuyết chen giữa.

Khi dựng, cần kiểm tra ba điểm.

- `L08-3-09`, `L08-3-10` mang nhãn “Thuật toán.”, có đủ các thủ tục có tên và tuân thủ giới hạn số dòng.
- `L08-3-11` hiện từng hàng và phân biệt bước môi trường với bước tối ưu. Trong ví dụ đã chọn, bước môi trường thứ ba là lần tối ưu thứ hai và lần đồng bộ đầu tiên.
- `L08-3-12` giải thích bằng lời vì sao Q-learning trực tuyến là **trường hợp riêng** của DQN.

Bộ nhớ một ô, lô một mẫu và \(C=1\) cần đi cùng \(N_{\mathrm{start}}=F=1\). Khi khẳng định trùng từng bước, cần cùng mạng, khởi tạo, lịch khám phá và các lựa chọn ngẫu nhiên tương ứng.

Bản chung đã bổ sung các điều kiện về lịch tối ưu. Đây là điểm tiếp thu tốt nhận xét trước.

### 7. Cài đặt — `L08-3-13`, `L08-3-14`

**Đúng theo bản đồ.**

Vị trí sau chạy tay phù hợp. Nội dung cần tập trung vào những quyết định có thể làm thay đổi kết quả tính tay như cờ kết thúc, cờ cắt ngắn, cách lấy trung bình hàm mất mát và thời điểm đồng bộ.

Không cần mở trang cài đặt riêng cho từng thuật toán phụ và cải tiến.

### 8. Đánh giá — `L08-2-11`–`L08-2-13`, `L08-3-15`–`L08-3-19`

**Đúng vị trí. Phần đánh giá vẫn chưa thể hiện đầy đủ các nội dung của NT-RL-14 trong bản đồ chung.**

Cách làm thô có hai hiện tượng định lượng rõ ràng.

- Khi lặp lại \(\tau_0\), dự đoán tăng nhưng mục tiêu tăng theo, sai số vẫn bằng \(2\).
- Sáu chuyển liên tiếp ở Mát có thể đổi hành động tham lam ở Nóng.

Cần diễn đạt chính xác hiện tượng thứ hai. Sáu chuyển cho thấy hậu quả của việc mẫu tập trung vào cùng một vùng quan sát khi dùng chung tham số. Đó chưa phải là phép ước lượng hệ số tương quan thống kê.

Đối với DQN, bản đồ đã có chi phí, kết quả thực nghiệm, phép thử loại bỏ và phản ví dụ phân kỳ. Hai nội dung lần trước yêu cầu kiểm tiếp vẫn chưa được ghi rõ.

**Khoảng trống về Mạch dẫn dắt ở cấp toàn bài — `L08-3-15`–`L08-3-19`.**

- Điểm bất động mong muốn và phạm vi bảo đảm hội tụ.
- Độ chệch và phương sai.

Có thể bổ sung trong các trang hiện có, theo cách sau.

**`L08-3-15` — Chi phí và kết quả chính.** Phân biệt bộ tham số dùng để dự đoán, bộ tham số mục tiêu và dữ liệu lưu trong bộ nhớ. Giữ riêng kết quả trên 49 trò.

**`L08-3-16` — Phép thử loại bỏ.** Giữ rõ điều kiện của thí nghiệm năm trò. Mỗi cấu hình được huấn luyện trên \(10^7\) khung với ba bước học được thử. Sau mỗi 250 000 khung huấn luyện có 135 000 khung kiểm định. Số báo cáo là **điểm lượt trung bình cao nhất qua các lần kiểm định**. Bảng không cung cấp phương sai giữa nhiều lần huấn luyện độc lập.

Điều kiện này đã được đối chiếu với [Extended Data Table 3 của Mnih và cộng sự (2015)](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf#page=12). Cần phân biệt với thí nghiệm chính trên 49 trò, có quy trình đánh giá khác.

**`L08-3-17` — Phạm vi bảo đảm.** Nêu \(q_*\) là nghiệm Bellman mong muốn dưới giả thiết của bài toán. Lớp hàm và phép cập nhật DQN không có bảo đảm hội tụ tổng quát tới nghiệm ấy. Phát lại có thể làm giảm ảnh hưởng của các mẫu liền nhau đối với phương sai của trung bình lô, nhưng không tạo dữ liệu độc lập cùng phân phối.

**`L08-3-18`, `L08-3-19` — Phản ví dụ.** Giữ điều kiện \(0<\alpha<1\), \(\gamma>\tfrac12\), \(w_0\ne0\) và chu kỳ hữu hạn \(C\ge1\). Mạng mục tiêu giữ cố định phần tạo mục tiêu cho một mẫu trong một chu kỳ. Sau đồng bộ, mục tiêu lại có thể thay đổi. Phản ví dụ cho thấy vòng phản hồi vẫn có thể gây phân kỳ.

Chệch dương do phép cực đại có thể được nhắc như giới hạn mở ở trang đánh giá hoặc `L08-6-06`, không đưa thuật toán của bài sau vào đây.

Các điểm trên là yêu cầu kiểm tra cấp toàn bài. Tôi không quy toàn bộ phần chưa thể xác minh của mạch 3 thành lỗi nội dung của mạch 1.

### 9. Cải tiến — `L08-4-01`–`L08-4-05`, `L08-5-01`–`L08-5-05`

**Đã tiếp thu đề xuất lần trước, cả hai vòng đều đúng trình tự theo bản đồ.**

Mạch tối ưu thích nghi có giới hạn bằng số, cùng một gradient cho ba phương pháp, dòng thay đổi và kết quả.

Trên dữ liệu đã chọn, có thể so sánh trực tiếp:

\[
g=(-1;10),\qquad
\text{SGD}=(\tfrac14;-\tfrac52),\quad
\text{RMSProp}=(\tfrac12;-\tfrac12),\quad
\text{Adam}=(\tfrac14;-\tfrac14).
\]

Ở mạch tiền xử lý, `L08-5-04` đã bổ sung việc chồng khung dịch một ô. Đây chính là phần chạy tay còn thiếu ở lần trước.

Khi dựng, nên giữ hai chuỗi chuyển động của cùng một quả bóng ở `L08-5-01`, `L08-5-02`, `L08-5-04`. Quả bóng hiện tại ở cùng ô \((5;3)\), nhưng khung trước khác nhau. Sau khi ghép theo thứ tự, hai đầu vào phân biệt được.

Phần cắt phần thưởng tiếp tục dùng xe đua. Như vậy vẫn giữ đúng TB25.

### 10. Câu hỏi và bài tập — `L08-1-08`, `L08-2-14`–`L08-5-08`

**Đúng theo bản đồ.**

- Mạch 1 có câu hỏi nhanh ở `L08-1-08`.
- Mạch 2–4 có câu hỏi và bài tập cuối mạch.
- Mạch 5 có câu hỏi ở `L08-5-06`, bài tổng hợp và lời giải ở `L08-5-07`, `L08-5-08`.

Cần giữ nhãn “Lời giải:” trên phần giải của bài tổng hợp. Không chuyển bài này sang Tổng kết.

Không phát hiện nhu cầu thêm bài tập riêng cho mạch mở đầu.

## 6. Kiểm yêu cầu xuyên suốt và mật độ

### 6.1. Quan hệ tổng quát và trường hợp riêng

`storyboard-chung.md` mục 1.5 đã xử lý đúng các quan hệ chính.

- `L08-2-04` — Hàm giá trị hành động tuyến tính là trường hợp riêng của mạng Q không tầng ẩn.
- `L08-2-06` — Q-learning bán gradient tuyến tính là trường hợp riêng của cập nhật trên lô một mẫu với mạng tương ứng.
- `L08-3-12` — Q-learning trực tuyến là trường hợp riêng của DQN với cấu hình thích hợp.

Việc còn thiếu ở `L08-1-07` là giới thiệu ngắn cho sinh viên biết họ đang sử dụng mạng không tầng ẩn để tính tay. Chứng minh quan hệ này vẫn nên để đúng vị trí trong mạch 2.

### 6.2. Mật độ và câu đủ nghĩa

Bản mới đã tiến bộ về việc bỏ bảng chứa các cụm cụt. Tuy nhiên, còn một số chỗ cần biên tập.

**Tiêu chí bị trừ — Mạch dẫn dắt, Trực quan hóa.**

- `L08-1-02` — “Nhắc lại: Q-learning bán gradient:” có hai tầng nhãn. Chỉ cần “Nhắc lại:” đặt trước công thức và một câu nhắc nguy cơ bất ổn.
- `L08-1-06` — “Động lực \(p\) cố định, tác tử không biết” có thể đổi thành “Tác tử không biết động lực cố định của môi trường.”
- `L08-1-07` — “Lượt 1, với ch: chậm, nh: nhanh:” nên chuyển thành chú giải trực tiếp trên hình.
- `L08-1-07` — “Phi ví dụ của bài toán: thiếu quan sát lớn” vừa là cụm cụt vừa dùng nhãn ngoài danh sách cho phép. Thay bằng câu “Xe đua chỉ thiếu điều kiện về độ lớn của tập quan sát.”
- `L08-1-09` — “Cùng một kiến trúc và một bộ siêu tham số cho 49 trò” nên hòa vào câu có chủ ngữ và vị ngữ, như đề xuất ở mục 3.6.

Ba trang cần kiểm mật độ kỹ nhất khi sửa là `L08-1-02` với khoảng 38 âm tiết, `L08-1-06` với khoảng 35 và `L08-1-08` với khoảng 39. Những đề xuất phía trên ưu tiên thay thế nội dung hiện có và giao một phần diễn giải cho hình.

Chưa thể xác nhận tổng âm tiết sau khi dựng SVG hoặc trung vị toàn deck từ các tệp hiện có. Nhãn hình dài hơn năm âm tiết vẫn phải được cộng vào số đếm.

### 6.3. Khung khái niệm mới

`L08-1-06` cần hoàn thiện ví dụ dương như đã phân tích. Việc gọi Định nghĩa 08.1 là “khung của bài” trong phần dành cho người viết chưa giải quyết được nhu cầu nhận biết ví dụ và phi ví dụ của sinh viên.

Các khái niệm còn lại đã có vị trí triển khai thích hợp trong bản đồ.

- Mạng Q ở `L08-2-01`–`L08-2-04`.
- Bộ nhớ phát lại ở `L08-3-01`–`L08-3-04`.
- Mạng mục tiêu ở `L08-3-05`–`L08-3-07`.
- Bộ tối ưu thích nghi và chồng khung ở mạch 4–5.

Cần kiểm tra khi dựng rằng mỗi phi ví dụ chỉ vi phạm đúng một thuộc tính. Không cần chuyển các định nghĩa đầy đủ này về mạch mở đầu.

### 6.4. Ranh giới với các bài khác

**Đạt ở mạch mở đầu.**

`L08-1-02` chỉ nhắc Q-learning bán gradient. Việc nhắc đủ ba yếu tố bất ổn vẫn nằm trong phạm vi kiến thức tiên quyết.

Chưa có nội dung vượt sang các thuật toán của Bài 09. Trong bản chung, `L08-6-06` đã dự kiến nêu giới hạn của phép cực đại. Khi dựng, nên viết rõ “Phép cực đại có thể gây chệch dương” để sinh viên biết giới hạn cụ thể.

### 6.5. Bố cục và tổng thời lượng

Bản đồ chung có sáu mạch, 72 trang và 120 phút. Mạch mở đầu có 10 trang, 12 phút.

**Không đề xuất thêm trang hoặc đổi thứ tự mạch mở đầu lần nữa.**

Bìa `L08-1-01` đã đảm nhiệm vị trí mở bài. Các trang tiêu đề `L08-2-00`–`L08-6-00` có vị trí trong bản đồ nhưng chưa có đủ mặt trang để kiểm nội dung dòng khóa. Khi dựng, cần giữ tiêu chí dòng khóa nêu kiến thức thu được sau mạch.

## 7. Thứ tự ưu tiên sửa trước khi dựng trang chiếu

### Ưu tiên cao nhất

1. **`L08-1-02` — Ý đồ của mạch.** Nêu rõ bộ ba bất ổn vẫn còn khi dùng mạng phi tuyến. Giải thích TD ở lần xuất hiện đầu.
2. **`L08-1-07` — Liên kết ví dụ–toán.** Bổ sung bước học, khởi tạo, thứ tự trọng số và vai trò mạng không tầng ẩn.
3. **`L08-1-09` — Mạch dẫn dắt.** Ghi nguồn Mnih và cộng sự (2015) trên mặt trang. Sửa hình bốn khung đầu vào.

### Ưu tiên tiếp theo

4. **`L08-1-04` — Hiểu trực quan thuật toán.** Ghép từng nguồn bất ổn với đúng cơ chế của DQN.
5. **`L08-1-06` — Liên kết ví dụ–toán.** Làm rõ độ lớn của tập quan sát, điều kiện Markov và phạm vi của định nghĩa.
6. **`L08-1-08` — Trực quan hóa.** Thêm hình hai phía của chênh lệch để sinh viên tự nhận ra giới hạn biểu diễn.

### Hoàn thiện trước khi chốt

7. **`L08-1-03`, `L08-1-07`, `L08-1-09` — Mạch dẫn dắt.** Biên tập các cụm chưa đủ nghĩa.
8. **`storyboard-chung.md` mục 1.8, 1.10 và 2 — Mạch dẫn dắt.** Đồng bộ lời hứa giải thích ký hiệu, thứ tự trang và điều kiện về hai trọng số.

Nếu hoàn thành sáu chỉnh sửa đầu, sinh viên có thể tự nối được hai lý do cần học Bài 08. Đặc trưng chọn trước có thể giới hạn chính sách đạt được. Việc thay bằng mạng có khả năng học đặc trưng vẫn để lại bài toán ổn định quá trình cập nhật.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi giữ nguyên và không trừ điểm cho ba quyết định sau:

- `L08-1-01` không có câu luận điểm và không có trang tiêu đề mạch mở đầu riêng.
- `L08-1-10` chỉ có một hộp “Câu hỏi:” theo NT11.
- `L08-1-07`–`L08-1-08` tiếp tục dùng xe đua với mức nóng làm ví dụ xuyên bài, dù chính cách biểu diễn này có giới hạn đã được chứng minh.

## 9. Bảng điểm

Điểm dưới đây dành cho **storyboard mạch 1 sau chỉnh sửa, trước khi áp dụng các đề xuất mới**. Các mạch sau được sử dụng để kiểm tra trình tự và sự nhất quán toàn bài. Những nội dung chưa đủ tài liệu để xác minh không được mặc nhiên coi là lỗi.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể được nhu cầu học đặc trưng và giới hạn của cách cũ, còn phải tự nối nguy cơ bất ổn khi chuyển sang mạng phi tuyến ở `L08-1-02`, `L08-1-10`. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. Hình ở `L08-1-05`, `L08-1-09` giải thích được cách dự đoán và chọn hành động, nhưng `L08-1-04` chưa nối từng cơ chế DQN với khó khăn mà nó xử lý. |
| Mạch dẫn dắt | 8 | Mốc 8. Đã sửa đúng thứ tự bài toán trước ví dụ, còn thiếu nguồn trên mặt trang `L08-1-09` và một số mối nối giữa giả thiết, ví dụ và nhu cầu ổn định. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình ba cách biểu diễn, giả thiết Markov và đường đi xe đua đều mang ý chính, còn thiếu hình so sánh dấu ở `L08-1-08` và hai đường nối nguyên nhân ở `L08-1-04`. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Phép đếm ảnh và hai chênh lệch tối ưu đã có đường tính rõ, nhưng `L08-1-07` thiếu bước học, khởi tạo và quan hệ giữa trọng số của hàm tuyến tính với tham số mạng. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. `L08-1-08` đã có điều kiện loại trừ hòa và lập luận đại số đúng, còn cần hình giúp sinh viên thấy ngay sự khác nhau giữa hai chênh lệch cùng dấu và trái dấu. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. `L08-1-05`–`L08-1-08` đã giải thích vì sao cần học đặc trưng, còn `L08-1-02`, `L08-1-04` chưa chỉ ra đầy đủ tính chất nào dẫn tới từng cơ chế ổn định của DQN. |
