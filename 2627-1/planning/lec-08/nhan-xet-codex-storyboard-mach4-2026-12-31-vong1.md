# Nhận xét của Codex: storyboard mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 8 trang (L08-4-00, L08-4-07, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Bộ tối ưu thích nghi", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Bài 08 — Mạch 4. Bộ tối ưu thích nghi

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và hình dự kiến của `L08-4-00`–`L08-4-07`. Những thông tin tìm được khi đối chiếu ghi chú bài giảng được dành cho phần nhận xét phía sau.*

### 1.1. Ý đồ của mạch

DQN dùng một bước học chung, nhưng trên lô đang xét, hai tọa độ gradient có độ lớn lệch nhau mười lần. Phần này giới thiệu RMSProp và Adam để điều chỉnh bước riêng cho từng tọa độ, rồi so sánh chúng với SGD trên cùng một lô. Cuối cùng, phần này cho thấy đổi bộ tối ưu vẫn để lại bộ ba bất ổn.

Vì sao sự chênh lệch mười lần gây khó khăn cho việc học, ngoài việc hai tọa độ đi xa khác nhau, **không rút ra được từ trang chiếu** `L08-4-00`, `L08-4-01`.

### 1.2. Các phương pháp và cách chúng hoạt động

#### SGD — `L08-4-01`, `L08-4-02`, `L08-4-03`

**Ý tưởng.** Dùng cùng một hệ số để chuyển gradient thành bước thay đổi tham số.

Em hiểu cách thực hiện như sau.

1. Với mỗi mẫu trong lô, lấy mục tiêu trừ dự đoán cho hành động đã thực hiện.
2. Kết hợp sai số của từng mẫu với gradient của dự đoán, rồi lấy trung bình và đổi dấu để có gradient của lô.
3. Nhân gradient với bước học và đi ngược chiều gradient.

Trong ví dụ này, tham số nhanh thay đổi nhiều gấp mười lần tham số chậm. Nếu tăng bước học, cả hai mức thay đổi đều tăng.

SGD là cách cập nhật dùng làm mốc so sánh. Tên đầy đủ của SGD và việc đây chính là phép cập nhật đã dùng trong DQN ở mạch trước **không rút ra được từ trang chiếu** `L08-4-01`.

#### RMSProp — `L08-4-01`, `L08-4-03`

**Ý tưởng.** Mỗi tọa độ có một đại lượng riêng để đo độ lớn gradient và dùng nó làm số chia khi cập nhật.

Em đọc công thức và hiểu cách thực hiện như sau.

1. Bình phương gradient của từng tọa độ.
2. Kết hợp bình phương vừa tính với đại lượng đã lưu từ trước.
3. Lấy căn kết quả của từng tọa độ.
4. Chia gradient từng tọa độ cho số tương ứng, có cộng thêm một hằng số nhỏ ở mẫu số.
5. Nhân với bước học và cập nhật tham số theo chiều ngược lại.

Khác với SGD, RMSProp chia hai tọa độ cho hai số khác nhau. Trong ví dụ, gradient lớn gấp mười lần cũng được chia cho một số lớn gấp mười lần. Hai tọa độ vì thế thay đổi cùng độ lớn.

Tuy nhiên, em chưa giải thích được ba điều.

- Đại lượng lưu ban đầu bằng bao nhiêu và hệ số trộn cũ–mới được hiểu thế nào, **không rút ra được từ trang chiếu** `L08-4-01`.
- Vì sao cần lưu cả lịch sử gradient thay vì chỉ dùng gradient hiện tại, **không rút ra được từ trang chiếu** `L08-4-01`, `L08-4-03`.
- Câu “Tọa độ có gradient lớn nhận bước ngắn” đang so với tọa độ còn lại hay so với chính bước SGD của tọa độ ấy, **không rút ra được từ trang chiếu** `L08-4-01`.

#### Adam — `L08-4-02`, `L08-4-03`, `L08-4-06`, `L08-4-07`

**Ý tưởng.** Ngoài việc theo dõi bình phương gradient như RMSProp, Adam còn theo dõi trung bình trượt của chính gradient và hiệu chỉnh cả hai đại lượng.

Em có thể lần theo listing như sau.

1. Tính gradient của lô giống cách trước.
2. Tăng bộ đếm số lần tối ưu.
3. Cập nhật hai trung bình trượt, một cho gradient và một cho bình phương gradient.
4. Hiệu chỉnh hai trung bình bằng các hệ số phụ thuộc số lần cập nhật.
5. Chia trung bình gradient đã hiệu chỉnh cho căn của trung bình bình phương đã hiệu chỉnh, riêng từng tọa độ.
6. Dùng kết quả để thay đổi tham số.

Ở lần đầu, sau hiệu chỉnh, tử số trở về gradient và mẫu số trở về độ lớn của gradient. Vì vậy, khi bỏ qua hằng số nhỏ ở mẫu số, mỗi tọa độ khác không chỉ còn ảnh hưởng qua dấu của nó. Nhân đôi gradient vẫn cho cùng một bước.

RMSProp là trường hợp riêng của quy tắc Adam trên trang khi bỏ hiệu chỉnh, bỏ ảnh hưởng của gradient quá khứ ở tử số và dùng cùng hệ số cho bình phương gradient.

Những điều em chưa kể lại được:

- Vì sao phải lấy trung bình gradient ở tử số, **không rút ra được từ trang chiếu** `L08-4-02`.
- Hai trung bình bị chệch về đâu, do nguyên nhân gì và vì sao phép chia ở dòng 3 sửa được điều đó, **không rút ra được từ trang chiếu** `L08-4-02`, `L08-4-03`.
- Các đại lượng nào phải được giữ lại để dùng cho lô tiếp theo, **không rút ra được từ trang chiếu** `L08-4-02`.
- Lợi ích riêng của Adam so với RMSProp qua nhiều lần cập nhật, **không rút ra được từ trang chiếu** `L08-4-03`.

#### DQN sau khi thay bộ tối ưu — `L08-4-02`, `L08-4-04`, `L08-4-05`

DQN vẫn tính sai số và gradient từ lô. Chỗ thay đổi là cách biến gradient thành tham số mới. Mục tiêu học, dữ liệu, lớp hàm và hành vi vẫn giữ nguyên.

Trên phản ví dụ hai trạng thái, gradient âm nên cả ba cách đều làm tham số tăng. Vì thế, thay bộ tối ưu chưa giải quyết được bộ ba bất ổn.

Vì sao Adam luôn làm tham số tăng trong phản ví dụ này, kể cả khi nó có lưu gradient quá khứ, **không rút ra được từ trang chiếu** `L08-4-05`.

### 1.3. Các công thức chính

#### Gradient trên lô xe đua — `L08-4-01`, `L08-4-02`

\[
g=-\frac12[1\cdot(2;0)+(-10)\cdot(0;2)]=(-1;10).
\]

Em hiểu rằng:

- Hai số \(1,-10\) là sai số của hai mẫu, suy ra khi đọc tiếp listing.
- Hai vector đi kèm cho biết dự đoán của từng mẫu phụ thuộc vào tọa độ tham số nào.
- Hệ số một phần hai lấy trung bình trên hai mẫu.
- Dấu âm xuất phát từ việc sai số được tính bằng mục tiêu trừ dự đoán.
- Kết quả là gradient chuyển cho bộ tối ưu.

Hai mẫu cụ thể là những chuyển nào của xe đua, vì sao cả hai vector đều có thành phần khác không bằng \(2\), **không rút ra được từ trang chiếu** `L08-4-01` nếu chỉ đọc mạch này.

#### Bước SGD — `L08-4-01`, `L08-4-03`

\[
\Delta\theta=(1/4;-5/2).
\]

Bước học một phần tư biến gradient âm một thành bước tăng một phần tư, còn gradient dương mười thành bước giảm hai phẩy năm. Trên hình, đó là mũi tên dài gần song song với trục tham số nhanh.

Quy tắc tổng quát phải suy ngược từ số liệu vì trang chưa viết riêng phép cập nhật SGD.

#### Trung bình bình phương và bước RMSProp — `L08-4-01`

\[
\nu_j\leftarrow\rho\nu_j+(1-\rho)g_j^2,\qquad
\theta_j\leftarrow\theta_j-\alpha
\frac{g_j}{\sqrt{\nu_j}+\epsilon_{\mathrm{opt}}}.
\]

- \(j\) chỉ tọa độ đang xét.
- \(g_j\) cho biết chiều và mức độ thay đổi của hàm mất mát theo tọa độ đó.
- \(\nu_j\) kết hợp giá trị cũ với bình phương gradient mới.
- \(\rho\) quyết định phần giữ lại của giá trị cũ.
- \(\sqrt{\nu_j}\) là đại lượng dùng để điều chỉnh độ lớn bước.
- \(\alpha\) quyết định mức thay đổi chung sau khi chia.

Từ bảng, em thấy hai số chia là \(1/2\) và \(5\), cho bước \((1/2;-1/2)\).

Vai trò của \(\epsilon_{\mathrm{opt}}\), điều kiện khởi tạo và lý do được bỏ qua nó khi thay số **không rút ra được từ trang chiếu** `L08-4-01`.

#### Hai trung bình và hiệu chỉnh của Adam — `L08-4-02`, `L08-4-03`

\[
m\leftarrow\beta_1m+(1-\beta_1)g,\qquad
\nu\leftarrow\beta_2\nu+(1-\beta_2)g^2.
\]

Em hiểu \(m\) giữ cả dấu của gradient, còn \(\nu\) giữ thông tin về độ lớn. Hai hệ số quyết định mức giữ lại lịch sử của từng đại lượng.

\[
\hat m=\frac{m}{1-\beta_1^k},\qquad
\hat\nu=\frac{\nu}{1-\beta_2^k}.
\]

Bộ đếm \(k\) cho biết đã cập nhật bao nhiêu lần. Hai đại lượng có dấu mũ là kết quả sau hiệu chỉnh, được dùng trong bước cập nhật thay cho hai trung bình ban đầu.

Ý nghĩa của hai mẫu số hiệu chỉnh **không rút ra được từ trang chiếu** `L08-4-02`. Bảng ở `L08-4-03` cho ngay kết quả sau hiệu chỉnh nên em chưa nhìn thấy phép hiệu chỉnh đã làm thay đổi những số nào.

#### Bước đầu của Adam — `L08-4-03`, `L08-4-06`

\[
\frac{\hat m}{\sqrt{\hat\nu}}=\frac{g}{|g|}.
\]

Chia từng thành phần cho độ lớn của chính nó giữ lại dấu. Sau khi đổi dấu và nhân bước học, hai tọa độ thay đổi cùng độ lớn một phần tư.

Điều kiện bỏ qua hằng số ổn định xuất hiện ở `L08-4-03`, nhưng không được nhắc lại trong câu hỏi `L08-4-06`.

#### Phản ví dụ hai trạng thái — `L08-4-05`

\[
\gamma=\frac34,\qquad \delta=\frac12w>0,\qquad g=-\delta<0.
\]

Em hiểu sai số dương tạo gradient âm, nên cập nhật ngược gradient làm \(w\) tăng.

Nguồn gốc hệ số một phần hai, việc đang dùng tham số hiện tại hay tham số mạng mục tiêu, và lý do dấu được giữ qua mọi bước **không rút ra được từ trang chiếu** `L08-4-05`.

---

## 2. Nhận định chung

**Điểm mạnh nhất của mạch là phép so sánh trên cùng một gradient ở `L08-4-03`.** Sinh viên có thể nhìn thấy ngay ba phương pháp tạo ra ba vector cập nhật khác nhau. Việc dùng lại xe đua, giữ nguyên tham số hóa và đặt câu hỏi nhân đôi gradient sau phép so sánh đều phù hợp với mục tiêu học tập.

**Điểm yếu nhất là khoảng cách giữa việc tính được bước và hiểu được lý do thiết kế bước đó.** Sinh viên có thể thực hiện listing Adam nhưng vẫn chưa biết vì sao cần trung bình trượt, vì sao phải hiệu chỉnh và việc thay đổi độ dài bước giải quyết được giới hạn nào của SGD.

Có một phát hiện quan trọng khi kiểm tra số liệu. Chính lô đang dùng chưa chứng minh được SGD đi quá xa hay quá ngắn. Điều này ảnh hưởng trực tiếp đến cách đặt vấn đề của cả mạch.

Các đề xuất dưới đây giữ nguyên tám trang và một ví dụ chung. Tổng số trang của bài theo `storyboard-chung.md` đã là 72.

## 3. Những điểm cần sửa trước khi dựng trang chiếu

### 3.1. Phân biệt bước lệch nhau với bước học không phù hợp

**Trang `L08-4-00`, `L08-4-01`, `L08-4-03` — Ý đồ của mạch, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**

Storyboard mở bằng nhận định một bước học chung không hợp với hai tọa độ gradient lệch mười lần. Tuy nhiên, số liệu hiện tại mới chứng minh được rằng một hệ số chung giữ nguyên tỉ lệ độ lớn giữa hai bước.

Đối chiếu với `ghi-chu.md`, §2.2 và §4, có thể kiểm tra thêm ngay trên lô đang dùng.

Hai mẫu đều xuất phát từ Nóng, nên dự đoán sau cập nhật là \(2\theta_{\mathrm{ch}}\) và \(2\theta_{\mathrm{nh}}\). Giữ nguyên mục tiêu \((1;-10)\) của lô khi đánh giá bước vừa tính, ta có:

- Ban đầu, sai số là \((1;-10)\).
- Sau SGD, dự đoán là \((1/2;-5)\), sai số là \((1/2;-5)\).
- Sau RMSProp, dự đoán là \((1;-1)\), sai số là \((0;-9)\).
- Sau Adam, dự đoán là \((1/2;-1/2)\), sai số là \((1/2;-19/2)\).

SGD giảm một nửa sai số của **cả hai mẫu**. Trong phép thử một bước này, hàm mất mát trên lô với mục tiêu cố định cũng nhỏ nhất sau SGD.

Bởi vậy, sinh viên có lý do chính đáng để thắc mắc vì sao phải làm cho hai tọa độ đi đều hơn.

**Đề xuất sửa**

- `L08-4-00` thay cụm khóa đầu bằng “bước học chung giữ nguyên tỉ lệ độ lớn gradient”.
- `L08-4-01` đặt vấn đề về khả năng điều chỉnh riêng từng tọa độ.
- `L08-4-03` giới hạn kết luận ở thay đổi hình học của bước cập nhật.

Câu đề xuất cho `L08-4-01`:

> Tăng bước học để tọa độ chậm đi xa hơn cũng làm tọa độ nhanh đi xa hơn.

Câu kết đề xuất cho `L08-4-03`:

> Trên lô này, hai tọa độ của mỗi bước thích nghi có cùng độ lớn.

Không cần đưa phép tính hàm mất mát bổ sung lên trang. Phép kiểm tra trên phục vụ việc lựa chọn phát biểu chính xác cho storyboard.

### 3.2. Sửa trực giác dễ gây hiểu sai về RMSProp

**Trang `L08-4-01` — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Câu hiện tại:

> Tọa độ có gradient lớn nhận bước ngắn.

Trong chính ví dụ ngay phía trên, hai tọa độ nhận bước dài bằng nhau. Ở những bước tiếp theo, độ lớn của bước còn phụ thuộc lịch sử bình phương gradient.

Cần phân biệt ba đại lượng:

- Gradient hiện tại.
- Căn trung bình trượt của bình phương gradient.
- Độ lớn bước sau khi chia.

Đại lượng thứ hai càng lớn thì hệ số nhân gradient hiện tại càng nhỏ, với các yếu tố khác giữ nguyên. Đây là trực giác đúng mà sinh viên có thể sử dụng ở những lần cập nhật sau.

**Đề xuất thay dòng trực quan**

> **Trực quan.** Cùng một gradient hiện tại, trung bình bình phương càng lớn thì bước càng ngắn.

Đồng thời, thay chú giải “độ lớn trung bình của nó” bằng “căn trung bình trượt của bình phương gradient”.

Hai cách nói này có ý nghĩa toán học khác nhau.

### 3.3. Làm rõ nguồn gốc của các số trên lô xe đua

**Trang `L08-4-01`, `L08-4-03` — Liên kết ví dụ–toán, Trực quan hóa.**

Lô \(\{\tau_1,\tau_3\}\) có chủ ý rất tốt. Cả hai mẫu có cùng mức nóng nhưng chọn hai hành động khác nhau, nên tách được đóng góp của từng tọa độ.

Tuy nhiên, sinh viên vừa trải qua một lượt chạy DQN với các lô khác ở mạch 3. Khi gặp ngay biểu thức dài ở `L08-4-01`, các em phải nhớ lại cả đường đi của xe lẫn quy tắc lấy gradient.

**Đề xuất hình cho `L08-4-01`**

Dùng hai hàng ngắn đặt thẳng với hai số hạng của công thức gradient hiện có.

- Hàng trên vẽ xe ở Nóng, hành động chậm, thưởng \(1\), đến Mát. Bên phải là \((2;0)\).
- Hàng dưới vẽ xe ở Nóng, hành động nhanh, thưởng \(-10\), đến Quá nhiệt. Bên phải là \((0;2)\).
- Hai thành phần khác không được đặt thẳng theo hai cột chậm và nhanh.
- Dùng đường nối mảnh từ mỗi hàng tới số hạng tương ứng trong công thức.

Giữ hai công thức hiển thị hiện có. Hình thay cho phần diễn giải dài về nguồn gốc từng số, không bổ sung một phép tính tay mới.

Nếu không đủ diện tích, ưu tiên một chú giải ngắn ngay trong dòng dữ kiện:

> Cả hai mẫu đều ở Nóng, lần lượt chọn chậm và nhanh.

### 3.4. Cho sinh viên nhìn thấy lý do tồn tại của hiệu chỉnh độ chệch

**Trang `L08-4-02`, `L08-4-03`, `L08-4-07` — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Đây là điểm thiếu quan trọng nhất đối với Adam.

`L08-4-02` chỉ gọi tên dòng 3 là hiệu chỉnh độ chệch. `L08-4-03` chuyển thẳng sang \(\hat m=g,\hat\nu=g^2\). `L08-4-07` lại yêu cầu sinh viên tính cả trường hợp bỏ hiệu chỉnh.

Theo `ghi-chu.md`, §4.1, hai trung bình đều khởi tạo bằng không. Vì vậy, ở những bước đầu, chúng còn chịu ảnh hưởng của giá trị khởi tạo. Đây là lý do sinh viên cần biết trước khi đọc hai phép chia.

**Đề xuất sửa `L08-4-02`**

Thay dòng “Hiệu chỉnh độ chệch (bias correction): dòng 3.” bằng câu có nguyên nhân:

> Hai trung bình khởi tạo bằng không nên ban đầu bị kéo về không.

Đặt tên “Hiệu chỉnh độ chệch (bias correction)” ngay cạnh dòng 3 của listing dưới dạng chú thích. Giữ tên trong đúng lần giới thiệu.

**Đề xuất sửa `L08-4-03`**

Hàng Adam hiện dần thêm một nhịp trước khi hiện bước cuối. Dùng chính các hệ số của bài tập 08.5 hoặc giữ dạng tổng quát để sinh viên nhìn thấy sự triệt tiêu:

\[
m_1=(1-\beta_1)g
\ \longrightarrow\ \hat m_1=g,
\qquad
\nu_1=(1-\beta_2)g^2
\ \longrightarrow\ \hat\nu_1=g^2.
\]

Dùng đường nối hai vế với nhãn ngắn “hiệu chỉnh”. Sau đó mới hiện số chia và vector bước Adam.

Phép biến đổi này vừa là một dòng giải thích tính đúng ở bước đầu, vừa chuẩn bị cho bài tập. Không cần chứng minh tổng hình học qua nhiều bước.

### 3.5. Bổ sung phi ví dụ đúng nghĩa cho Adam

**Trang `L08-4-02`, `L08-4-03`, `L08-4-07` — Mạch dẫn dắt, Hiểu trực quan thuật toán.**

Storyboard xác định trường hợp bỏ hiệu chỉnh là phi ví dụ, nhưng lại để nó ở ghi chú diễn giả và câu hỏi của bài tập. Sinh viên đọc mặt trang chưa được nhìn thấy phi ví dụ hoàn chỉnh trước khi chuyển sang ứng dụng.

Nên giữ nguyên gradient, hệ số, khởi tạo và hai trung bình, chỉ bỏ đúng phép hiệu chỉnh. Đây là phi ví dụ đạt yêu cầu vi phạm một thuộc tính của định nghĩa Adam đang học.

**Đề xuất**

Ở `L08-4-03`, sau khi hiện hàng Adam, cho hiện một nhánh ngắn đi từ hai trung bình chưa hiệu chỉnh:

- Nhánh chính đi qua phép hiệu chỉnh rồi đến bước Adam.
- Nhánh phụ đi thẳng tới phép chia, có dấu gạch tại thao tác hiệu chỉnh.
- Chú thích “Bỏ hiệu chỉnh” và kết luận “Bước đầu thay đổi”.

Giữ kết quả số cụ thể của nhánh phụ cho sinh viên tự tính ở `L08-4-07`. Như vậy, bài tập vẫn còn giá trị.

Với RMSProp, có thể dùng chính SGD làm đối chứng cho thuộc tính chuẩn hóa theo từng tọa độ, hoặc đánh dấu trường hợp đã tính \(\nu\) nhưng vẫn chia cả hai tọa độ cho cùng một số. Trường hợp sau cô lập chính xác thuộc tính bị vi phạm.

### 3.6. Làm rõ Adam phải nhớ gì giữa hai lần gọi

**Trang `L08-4-02` — Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán.**

Listing hiện có ưu điểm là chỉ ra đúng vị trí thay đổi của `BƯỚC-GRADIENT`. Tuy nhiên, `BƯỚC-TỐI-ƯU` chỉ nhận tham số, gradient và bước học, rồi trả tham số mới.

Ba đại lượng \(k,m,\nu\) được cập nhật bên trong mà chưa nói rõ chúng được giữ ở đâu. Sinh viên cài đặt theo listing có thể khởi tạo lại chúng mỗi lần gọi, khiến Adam luôn hoạt động như lần đầu.

`ghi-chu.md`, §4.1, đã thể hiện rõ việc nhận và trả các trung bình trong hàm `adam_step`.

**Đề xuất**

- Trong listing `L08-4-02`, ghi rõ \(m,\nu\) là trạng thái được lưu qua các lần gọi.
- Dùng bộ đếm bước tối ưu \(k_{\mathrm{opt}}\) đã có từ mạch 3. Nếu giữ \(k\) riêng cho Adam, giải thích đó là bộ đếm của bộ tối ưu và nêu quan hệ với bộ đếm DQN.
- Giữ khởi tạo bằng không đúng một lần.
- Tô dòng chuyển từ gradient sang bộ tối ưu và phần trạng thái cần giữ.

Cần tránh tăng bộ đếm DQN hai lần khi ghép listing mới với thuật toán ở `L08-3-09`, `L08-3-10`.

Một dòng chú thích ngắn phía trên thủ tục có thể giải quyết phần lớn vấn đề:

> Hai trung bình được lưu qua các lần gọi.

## 4. Góp ý trực quan hóa và cài đặt

### 4.1. Biến hình ba mũi tên thành hình có thể tự đọc

**Trang `L08-4-03` — Trực quan hóa, Liên kết ví dụ–toán.**

Hình `optimizer-steps-deck.svg` là lựa chọn phù hợp nhất của mạch. Tuy nhiên, mô tả dự kiến nói hai mũi tên RMSProp và Adam được vẽ lệch nhau để dễ đọc. Nếu dịch hướng hoặc điểm cuối, hình sẽ làm sai mất một kết quả đáng chú ý của ví dụ.

**Đề xuất hình**

- Trục ngang biểu diễn thay đổi tham số chậm, trục đứng biểu diễn thay đổi tham số nhanh.
- Hai trục dùng cùng tỉ lệ.
- Cả ba vector xuất phát đúng từ gốc.
- SGD kết thúc tại \((0{,}25;-2{,}5)\).
- RMSProp kết thúc tại \((0{,}5;-0{,}5)\).
- Adam kết thúc tại \((0{,}25;-0{,}25)\).
- Hai mũi tên thích nghi nằm đúng trên cùng đường chéo. Dùng đầu mũi tên khác kiểu hoặc nét đứt để phân biệt, chỉ dịch nhãn.
- Dùng đường chiếu mảnh từ các đầu mũi tên về trục để đọc độ lớn từng tọa độ.

Cho từng hàng bảng và mũi tên tương ứng hiện cùng một lần bấm. Nhịp cuối làm nổi bật hai đường chiếu bằng nhau của mỗi bước thích nghi.

Khi đó, sinh viên có thể nhìn hình và tự phát biểu được ba điều: SGD giữ tỉ lệ mười lần, RMSProp và Adam cùng hướng trong ví dụ này, và hai bước thích nghi có độ dài khác nhau.

### 4.2. Vẽ quá trình xử lý gradient của Adam

**Trang `L08-4-02` — Trực quan hóa, Hiểu trực quan thuật toán.**

Listing hiện đang gánh cả việc mô tả thuật toán lẫn giải thích ý tưởng. Cột bên phải chủ yếu là ba dòng chữ.

Nên thay phần lớn cột này bằng sơ đồ hai nhánh.

- Một gradient đi vào hai nhánh.
- Nhánh trên giữ dấu, cập nhật trung bình gradient.
- Nhánh dưới bình phương rồi cập nhật trung bình bình phương.
- Hai nhánh cùng qua khâu hiệu chỉnh.
- Nhánh dưới lấy căn.
- Hai nhánh gặp nhau ở phép chia, sau đó tạo bước cập nhật.

Nhãn ngắn có thể dùng “gradient”, “bình phương”, “trung bình”, “hiệu chỉnh”, “lấy căn”, “chia”.

Đặt hai mũi tên vòng nhỏ quay về hai ô trung bình để cho thấy chúng được dùng lại ở lần sau. Đây là phần trực quan mà hình ba vector ở trang tiếp theo chưa thể hiện được.

### 4.3. Phân biệt RMSProp trong bài với cấu hình Atari thực tế

**Trang `L08-4-04` — Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán.**

Đối chiếu `ghi-chu.md`, §4.1, bảng hiện tại dễ tạo ấn tượng rằng thay trực tiếp các số liệu Atari vào công thức `L08-4-01` là thu được đúng bộ tối ưu của Mnih và cộng sự.

Ghi chú nêu ba chi tiết cần giữ:

- Công bố Atari có cả hệ số trung bình gradient và hệ số trung bình bình phương gradient, đều bằng \(0{,}95\).
- Hằng \(0{,}01\) được mô tả là cộng vào bình phương gradient ở mẫu số.
- Bảng của công trình gốc không đưa đầy đủ công thức. Định nghĩa 08.18 sử dụng phiên bản RMSProp giản lược.

Ngoài ra, hàng “sai số TD” đặt “cắt vào \([-1,1]\)” cạnh “bình phương” chưa cùng cấp nghĩa. Một bên là thao tác xử lý sai số, bên kia là dạng hàm mất mát.

**Đề xuất sửa `L08-4-04`**

Đổi tiêu đề thành **“So sánh cấu hình tối ưu của DQN Atari và notebook”**. Đây là trang so sánh thực sự, phù hợp với trần mật độ dành cho loại trang này.

- Ghi rõ tên cột “Atari — Mnih và cộng sự (2015)” và “CartPole — notebook”.
- Tách hệ số trung bình gradient khỏi hệ số trung bình bình phương.
- Đổi tên hàng cuối thành “Xử lý sai số TD”.
- Thay dòng tên hai hàm bằng lưu ý có giá trị cài đặt.

Câu đề xuất:

> **Lưu ý:** RMSProp trong bài dùng công thức giản lược. Cấu hình Atari còn có trung bình gradient.

Giữ thông tin về vị trí hằng ổn định trong bảng nếu còn chỗ. Tránh suy diễn công thức đầy đủ từ bảng siêu tham số của công trình.

### 4.4. Khép kín lập luận bộ tối ưu không loại bỏ bất ổn

**Trang `L08-4-05` — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Mạch dẫn dắt.**

Một sinh viên vừa học ở `L08-3-18` rằng sai số trên mảnh hai trạng thái là \(2\gamma w^- -w\). Sang `L08-4-05`, sai số trở thành \(\tfrac12w\) mà không báo điều kiện chuyển trường hợp.

Theo §4.2 của ghi chú, trang này trở lại phản ví dụ ban đầu, tương ứng trường hợp mục tiêu được đồng bộ sau mỗi bước.

Đề xuất dùng một dòng công thức hiển thị:

\[
C=1,\quad\gamma=\tfrac34,\quad w_0>0:
\qquad \delta=2\gamma w-w=\tfrac12w>0.
\]

Sau đó trình bày bằng sơ đồ dấu:

\[
g<0\ \longrightarrow\ m<0
\ \longrightarrow\ \Delta w>0
\ \longrightarrow\ w_{\mathrm{mới}}>0.
\]

Khi dựng KaTeX, dùng \(w_{k+1}>0\) thay cho chữ Việt trong công thức theo quy ước chung của storyboard.

Câu diễn giải đề xuất:

> Mọi gradient trước đó đều âm nên trung bình gradient của Adam cũng âm. Cả ba bộ tối ưu đều làm \(w\) tăng.

Sơ đồ cần phân biệt nhánh SGD và RMSProp dùng trực tiếp gradient âm, còn Adam dùng trung bình âm. Từ đó sinh viên hiểu được lập luận quy nạp theo dấu.

Giữ câu kết về bộ ba bất ổn. Không suy rộng thành khẳng định Adam phân kỳ với mọi chu kỳ đồng bộ từ phép tính riêng này.

### 4.5. Làm câu hỏi nhanh chính xác và gắn với cài đặt

**Trang `L08-4-06` — Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Câu hỏi lựa chọn hiện tại tốt vì kiểm tra được hiểu nhầm “gradient gấp đôi thì bước Adam gấp đôi”.

Có hai chỗ nên sửa.

**Thứ nhất**, cần nêu giả thiết bỏ qua \(\epsilon_{\mathrm{opt}}\). Nếu giữ hằng số dương trong mẫu số, đáp án C chỉ là gần đúng.

**Thứ hai**, ghi chú §4.2 đã có nguyên nhân thực tế khiến gradient gấp đôi. Notebook dùng hàm mất mát bình phương không có hệ số một phần hai. Nên tận dụng để nối với trang cài đặt.

Câu hỏi đề xuất:

> **Câu hỏi:** Bỏ hệ số một phần hai của hàm mất mát làm gradient gấp đôi. Bỏ qua \(\epsilon_{\mathrm{opt}}\), bước đầu của Adam bằng bao nhiêu?

Giữ dữ kiện số trong một dòng hiển thị và bốn phương án hiện có.

Ở phần lời giải hiện dần, thay vì chỉ nói A là SGD, có thể cho hiện phép rút gọn:

\[
(-2;20)\div(2;20)=(-1;1).
\]

Như vậy, sinh viên thấy trực tiếp vì sao hai hệ số tăng cùng nhau bị triệt tiêu.

### 4.6. Giữ bài tập cuối mạch và giảm trùng lặp

**Trang `L08-4-07` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Bài tập 08.5 phù hợp với mục tiêu tính bước Adam. Câu (c) là phần có giá trị nhất vì buộc sinh viên nhận ra hai trung bình cùng nhỏ đi nhưng tỉ số của chúng có thể lớn lên.

Câu (d) gần như lặp nguyên câu hỏi vừa giải ở `L08-4-06`. Có thể giữ đúng đề nguồn và yêu cầu sinh viên giải thích bằng kết quả câu (b), thay vì chỉ nhắc lại đáp án.

Đề xuất cách trình bày câu (d):

> Khi gradient gấp đôi, dùng kết quả câu (b) để giải thích sự thay đổi của bước đầu Adam.

Không đưa lời giải lên mặt trang. Bài tập tổng hợp có lời giải vẫn thuộc `L08-5-07`, `L08-5-08`.

## 5. Kiểm tra trình tự NT-RL-14 theo mười bước

Phạm vi kiểm tra chi tiết là tám trang mạch 4. Với các mạch còn lại, tôi dựa vào ánh xạ, bản đồ mạch và quy ước trong `storyboard-chung.md`, đối chiếu `ghi-chu.md`. Tệp chung được cung cấp kết thúc ở đầu mục 3, nên chưa thể xác nhận từng câu chữ trên mặt trang của các mạch khác.

### Bước 1. Bài toán

**Đạt về cấu trúc** — `L08-1-05`, `L08-1-08`.

Bài toán quan sát lớn được nêu trước ví dụ, sau đó chính thức hóa khi sinh viên đã có ngữ cảnh xe đua. Cách tổ chức này hợp lý.

Cần giữ đồng thời giới hạn của bảng và giới hạn của đặc trưng chọn tay. Bản đồ mạch đã có cả hai.

### Bước 2. Ví dụ chung

**Đạt** — `L08-1-06`, `L08-2-04`, `L08-2-10`, `L08-3-11`, `L08-4-01`.

Xe đua, tham số hóa theo mức nóng và mạng không tầng ẩn được sử dụng xuyên suốt. Mạch 4 đổi lô để cô lập hai tọa độ nhưng không đổi ví dụ.

Điểm cần cải thiện ở `L08-4-01` là nhắc lại nguồn gốc hai mẫu như đã phân tích ở mục 3.3.

### Bước 3. Ứng dụng thực tế có nguồn

**Đạt về vị trí** — `L08-1-09`.

Theo tài liệu chung, nguồn và năm hiện được ghi ở ghi chú diễn giả của trang ứng dụng.

**Điểm trừ về Mạch dẫn dắt nếu mặt trang thiếu nguồn** — `L08-1-09`, `L08-4-04`. Sinh viên cần thấy trực tiếp “Mnih và cộng sự (2015)” ở nơi trình bày kết quả hoặc cấu hình thực nghiệm. Riêng `L08-4-04` có thể xác nhận đang thiếu thông tin này.

### Bước 4. Tính chất của bài toán

**Đạt về cấu trúc** — `L08-2-01`–`L08-2-07`, `L08-2-11`–`L08-2-13`.

Mạng Q, hàm mất mát, dừng gradient và hai nguồn bất ổn tạo cơ sở cho DQN.

Hai nhận định cần giữ nguyên khi dựng trang là phát lại chỉ giảm sự liền nhau của mẫu và mạng mục tiêu chỉ giữ mục tiêu đứng yên trong một chu kỳ. Ghi chú §3.1–3.2 đã phân biệt đúng.

### Bước 5. Ý tưởng thuật toán và một cập nhật tính tay

**DQN đạt về cấu trúc** — `L08-3-01`–`L08-3-08`.

**Mạch 4 đạt một phần** — `L08-4-01`, `L08-4-02`.

Đã có giới hạn bằng số và một cập nhật RMSProp. Adam được đưa vào bằng tên và listing khi lý do cần trung bình gradient và hiệu chỉnh chưa xuất hiện.

**Điểm trừ về Mạch dẫn dắt.** Bổ sung lý do vào phần giải thích của `L08-4-02` trước khi sinh viên đọc listing. Không cần một trang ý tưởng riêng cho Adam.

### Bước 6. Listing và chạy tay hiện dần

**Đạt về thứ tự** — `L08-3-09`–`L08-3-12`, `L08-4-02`, `L08-4-03`.

Listing DQN và listing cải tiến đều có chạy tay ngay sau. Mạch 4 tô phần thay đổi và giữ SGD cạnh hai phương pháp mới.

**Điểm trừ về Mạch dẫn dắt** — `L08-4-02`, `L08-4-03`. Chạy tay Adam bỏ qua trạng thái trước hiệu chỉnh nên không lần được đầy đủ các dòng của thủ tục. Sửa bằng nhịp hiện dần ở mục 3.4.

Listing hiện tại nằm trong giới hạn số dòng cho phép.

### Bước 7. Cài đặt

**Đạt về vị trí** — `L08-3-13`, `L08-3-14`, `L08-4-04`.

Trang cài đặt không có đoạn mã. Mạch 4 còn thiếu lưu ý về việc lưu trạng thái và sự khác biệt giữa RMSProp giản lược với cấu hình Atari.

Không yêu cầu các cải tiến phải có vòng cài đặt đầy đủ như DQN.

### Bước 8. Đánh giá

**Đạt phần lớn** — `L08-3-15`–`L08-3-19`, `L08-4-05`.

DQN có chi phí, thực nghiệm, phép thử loại bỏ thành phần và phản ví dụ về phạm vi bảo đảm.

Có ba điều cần kiểm khi dựng các trang này:

- `L08-3-15`, `L08-3-16` cần phân biệt kết quả 49 trò với thí nghiệm loại bỏ trên năm trò. Theo §3.4, bảng loại bỏ dùng \(10^7\) khung, ba bước học cho mỗi cấu hình và báo cáo điểm lượt trung bình cao nhất qua các lần kiểm định.
- `L08-3-15`–`L08-3-19` chưa thấy trong bản đồ một nội dung riêng về chệch–phương sai và điểm bất động. Nên dùng ngay giới hạn của bảng thực nghiệm để nói nó không cung cấp độ phân tán giữa các lần chạy, đồng thời giữ rõ phạm vi không có bảo đảm hội tụ tổng quát.
- `L08-4-05` cần khôi phục điều kiện \(C=1\) và lập luận về dấu trước khi kết luận.

**Điểm trừ về Mạch dẫn dắt của mạch 4** nằm ở việc chuyển trường hợp của phản ví dụ mà không báo trước. Không yêu cầu thêm đánh giá đầy đủ cho từng bộ tối ưu.

### Bước 9. Cải tiến

**Đạt cấu trúc vòng rút gọn** — `L08-4-01`–`L08-4-05`, `L08-5-01`–`L08-5-05`.

Mạch 4 có giới hạn bằng số, ý tưởng, chỗ thay đổi, chạy tay và đánh giá. Mạch 5 tiếp tục với giới hạn thông tin của một khung ảnh.

**Điểm trừ về Mạch dẫn dắt** — `L08-4-05` → `L08-5-01`. Lời chuyển trong bản đồ mạch rất hợp lý nhưng chưa xuất hiện trên mặt trang `L08-4-05`. Có thể đặt ngay ở đầu `L08-5-01`:

> Đổi bộ tối ưu vẫn không giúp mạng biết hướng chuyển động từ một khung ảnh.

Câu này chuyển được từ giới hạn của cải tiến trước sang vấn đề mới, đồng thời tránh làm quá tải trang đánh giá.

### Bước 10. Câu hỏi và bài tập

**Đạt** — `L08-2-14`, `L08-2-15`, `L08-3-20`, `L08-3-21`, `L08-4-06`, `L08-4-07`, `L08-5-06`–`L08-5-08`.

Các mạch có câu hỏi nhanh và bài tập ở đúng vị trí. Bài tổng hợp có lời giải được đặt cuối mạch nội dung cuối.

Không đề xuất thêm bài tập hay chuyển lời giải bài 08.5 lên mặt trang mạch 4.

## 6. Kiểm tra yêu cầu chung và ranh giới

### 6.1. Khung giới thiệu khái niệm mới

**Trang `L08-4-01`–`L08-4-04` — Mạch dẫn dắt.**

Khung hiện tại thực hiện được phần lớn yêu cầu, nhưng thiếu một số mắt xích.

- **Định nghĩa.** RMSProp có công thức, Adam có listing. Cần một câu định nghĩa chung về bộ tối ưu thích nghi và giải thích ý nghĩa trung bình trượt.
- **Ví dụ.** `L08-4-03` đã có ví dụ chung tốt.
- **Phi ví dụ.** Hiện chưa có trên phần trình bày khái niệm mà sinh viên nhìn thấy.
- **Tính chất.** Tính chất thay đổi hướng và độ dài đã có. Tính bất biến khi nhân gradient với hằng dương được kiểm tra ở `L08-4-06`, sau trang ứng dụng.
- **Liên hệ thực tế.** `L08-4-04` đã đúng vị trí cho ứng dụng, cần phân biệt phiên bản thuật toán.

Nên đưa tính chất bước đầu chỉ còn phụ thuộc dấu vào nhịp cuối `L08-4-03`, rồi để `L08-4-06` kiểm tra khả năng vận dụng. Như vậy, khái niệm hoàn thành trước khi sang ứng dụng.

### 6.2. Quan hệ tổng quát–riêng

**Trang `L08-2-04`, `L08-2-06`, `L08-3-12`, `L08-4-02`.**

Bản đồ chung đã xác định đúng các quan hệ cần nêu, kể cả điều kiện khởi động và tần suất tối ưu khi thu DQN về Q-learning trực tuyến.

Riêng `L08-4-02`, nên giữ rõ điều kiện của phát biểu:

> RMSProp là trường hợp riêng của Adam khi bỏ hiệu chỉnh, đặt \(\beta_1=0\) và \(\beta_2=\rho\).

Không rút gọn còn mỗi điều kiện \(\beta_1=0\), vì khi đó hiệu chỉnh trung bình bình phương vẫn tồn tại.

### 6.3. Tên gọi, câu đủ nghĩa và nhãn

**Trang `L08-4-01`, `L08-4-02`, `L08-4-04`, `L08-4-05` — Hiểu trực quan thuật toán, Mạch dẫn dắt.**

Có một số khác biệt giữa quy ước chung và chuỗi thực tế trong “Mặt trang”.

- `L08-4-01` chưa giải thích SGD như cam kết tại `storyboard-chung.md`, §1.8. Nên giới thiệu “hạ gradient ngẫu nhiên (stochastic gradient descent, SGD)” ở lần dùng phù hợp, ưu tiên nơi phép cập nhật đã xuất hiện trong mạch 3.
- `L08-4-01` cần giải thích RMSProp qua tên và ý nghĩa phép chia cho căn trung bình bình phương.
- `L08-4-02` đã có tên tiếng Anh của Adam, nhưng cần giải thích bằng tiếng Việt về việc ước lượng hai mômen.
- `L08-4-04` có cụm “Hai cấu hình công bố.” và nhãn “Ghi chú:” không nằm trong danh sách nhãn được phép. Có thể bỏ cả hai và dùng câu lưu ý đề xuất ở mục 4.3.
- `L08-4-05` có các cụm “Giữ nguyên: …”, “Gradient …: …” nên chuyển thành câu hoàn chỉnh hoặc sơ đồ có chú giải.

Trang `L08-4-00` đúng khuôn tiêu đề mạch, gồm bốn cụm kiến thức. Không cần thêm câu dẫn.

### 6.4. Mật độ và số phần tử mới

**Trang `L08-4-01`, `L08-4-02`, `L08-4-05`–`L08-4-07` — Trực quan hóa, Mạch dẫn dắt.**

`L08-4-01` đang ở khoảng 39 âm tiết theo storyboard nhưng chứa đồng thời phép tính gradient, giới hạn SGD, quy tắc RMSProp và một lần thay số. `L08-4-02` giới thiệu thêm trung bình gradient, hiệu chỉnh và quan hệ trường hợp riêng.

Dù số âm tiết nằm sát trần cho phép, hai trang này có nguy cơ vượt mức một phần tử mới.

Ngoài ra, đếm trực tiếp các cụm KaTeX nội dòng ngoài bảng và công thức hiển thị cho thấy:

- `L08-4-05` có sáu cụm.
- `L08-4-06` có tám cụm, gồm cả các phương án.
- `L08-4-07` có chín cụm.

Cần điều chỉnh trước khi dựng để đáp ứng giới hạn bốn ký hiệu nội dòng theo cách đếm của học phần.

Có thể xử lý ngay trong số trang hiện tại:

- `L08-4-01` dùng lại tên SGD đã được giải thích trước, dành phần tử mới cho RMSProp.
- `L08-4-02` tập trung vào cấu trúc Adam, chuyển phần minh họa hiệu chỉnh bằng số sang `L08-4-03`.
- `L08-4-05` chuyển chuỗi dấu thành công thức hiển thị.
- `L08-4-06` bố trí bốn đáp án thành một khối công thức hiển thị có bốn phương án.
- `L08-4-07` gom dữ kiện vào một khối hiển thị và viết yêu cầu tính các trung bình bằng lời.

Không thu nhỏ chữ. Các đề xuất bổ sung ở những mục trước cần được thực hiện bằng cách thay văn bản cũ, không cộng dồn vào trang đã sát trần.

### 6.5. Ranh giới với các bài khác

Mạch 4 giữ đúng phạm vi Bài 06–07 khi sử dụng lại Q-learning, bán gradient và bộ ba bất ổn. Nên duy trì cách nhắc lại phản ví dụ ở `L08-4-05`, chỉ bổ sung giả thiết cần cho phép tính hiện tại.

Mạch 4 cũng không lấn sang các thuật toán của Bài 09.

Riêng `storyboard-chung.md`, §1.4 và §1.11, dự kiến chỉ nêu giới hạn chệch dương của phép cực đại trong ghi chú diễn giả. Theo yêu cầu của tác giả, nên đưa giới hạn này lên một dòng định tính ở `L08-6-02` hoặc `L08-6-06`:

> Phép cực đại trên các ước lượng có nhiễu có thể gây chệch dương.

Không ghi tên hay số hiệu bài sau, không trình bày thuật toán xử lý chệch.

## 7. Phương án chỉnh sửa trong tám trang hiện có

Nếu cần ưu tiên công việc trước khi dựng, tôi đề xuất giữ thứ tự trang hiện tại và phân lại trọng tâm như sau.

1. **`L08-4-00` — Kết quả cần nắm.** Sửa cụm khóa về bước học chung, giữ bốn cụm kiến thức.
2. **`L08-4-01` — Vì sao cần điều chỉnh riêng.** Nối hai mẫu xe đua với gradient, trình bày RMSProp và một bước tay, nêu điều kiện khởi tạo.
3. **`L08-4-02` — Adam thay đổi điều gì.** Giữ listing hai thủ tục, thêm sơ đồ hai trung bình và lý do hiệu chỉnh.
4. **`L08-4-03` — Ba cách đi từ cùng gradient.** Đồng bộ bảng với hình, hiện phép hiệu chỉnh của Adam, thêm nhánh phi ví dụ và kết luận có điều kiện.
5. **`L08-4-04` — Cấu hình thực tế.** Phân biệt phiên bản giản lược và Atari, nêu lưu ý về trạng thái bộ tối ưu.
6. **`L08-4-05` — Giới hạn của cải tiến.** Khôi phục điều kiện của phản ví dụ, minh họa quy nạp theo dấu.
7. **`L08-4-06` — Kiểm tra hiểu biết.** Dùng gradient gấp đôi từ quy ước hàm mất mát của notebook, ghi rõ giả thiết bỏ qua hằng ổn định.
8. **`L08-4-07` — Bài tập vận dụng.** Giữ bài 08.5, làm nổi bật so sánh có và không hiệu chỉnh.

Ba sửa đổi ưu tiên cao nhất là **đặt lại vấn đề ở `L08-4-01`, giải thích hiệu chỉnh ở `L08-4-02`–`L08-4-03` và khôi phục giả thiết ở `L08-4-05`**. Đây là những sửa đổi giúp sinh viên chuyển từ tính được sang tự giải thích được thuật toán.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào của riêng mạch 4 buộc phải sửa bằng cách vi phạm luật cố định.

Có một điểm cần xác nhận ở cấp toàn bài, ngoài phạm vi chấm điểm mạch 4.

- **`L08-1-03`, `storyboard-chung.md` §1.3.** Tài liệu chung yêu cầu giữ nguyên sáu mục tiêu của ghi chú, trong khi NT-RL-13 quy định 3–5 dòng. Có thể gộp hai mục tiêu liên quan đến DQN thành một mục tiêu trên trang chiếu và vẫn giữ sáu mục tiêu trong ghi chú hay không?

## 9. Bảng điểm

Điểm dưới đây chấm **storyboard hiện tại của mạch 4**, trước khi thực hiện các đề xuất. Các nội dung ngoài mạch chỉ dùng để kiểm tra trình tự và sự nối tiếp.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. `L08-4-00`–`L08-4-01` cho thấy nhu cầu điều chỉnh riêng, nhưng sinh viên phải tự suy đoán vì sao bước lệch mười lần là một hạn chế. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. `L08-4-02`–`L08-4-03` cho phép kể lại thao tác, còn lý do dùng trung bình gradient và hiệu chỉnh độ chệch cần người giảng giải thích. |
| Mạch dẫn dắt | 8 | Mốc 8. Vòng cải tiến đúng thứ tự, nhưng Adam xuất hiện trước khi đủ động cơ và `L08-4-05` chuyển trường hợp phản ví dụ chưa có lời nối. |
| Trực quan hóa | 8 | Mốc 8. Hình ba vector ở `L08-4-03` mang ý chính, còn quá trình hai trung bình của Adam và lập luận theo dấu chưa được vẽ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Các bước số đều đúng, nhưng `L08-4-01`–`L08-4-03` thiếu nguồn gốc một số đại lượng, điều kiện khởi tạo và phép tính trung gian của Adam. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. `L08-4-05` có phản ví dụ hữu ích, còn thiếu điều kiện áp dụng, lập luận về lịch sử gradient và lý do hiệu chỉnh ở `L08-4-02`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. `L08-4-02` chỉ đúng chỗ thay đổi trong DQN, nhưng chưa gắn đầy đủ việc lưu trạng thái và dòng hiệu chỉnh với mục tiêu của chúng. |
