# Nhận xét của Codex: storyboard mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 9 trang (L08-5-00, L08-5-08, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Tiền xử lý quan sát Atari", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-5-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard mạch 5 — Tiền xử lý quan sát Atari

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và mô tả hình dự kiến của `L08-5-00`–`L08-5-08`. Tôi chưa dùng lời giải thích của người viết storyboard hay ghi chú bài giảng để bổ sung những chỗ thiếu.*

### 1.1. Ý đồ của mạch

Một khung ảnh có thể ứng với hai trạng thái khác nhau của trò chơi, nên mạng Q nhận cùng đầu vào dù quả bóng đang bay theo hai hướng khác nhau. Mạch này giới thiệu cách chồng nhiều khung để mạng nhận biết chuyển động, rồi cho thấy việc cắt phần thưởng có thể làm thay đổi hành động tối ưu.

Vì sao việc thiếu hướng bay ảnh hưởng đến khả năng dùng lại mẫu cũ, và vì sao DQN cần đưa phần thưởng của nhiều trò chơi về cùng thang đo, **không rút ra được từ trang chiếu** (`L08-5-00`, `L08-5-01`, `L08-5-03`).

### 1.2. Các phương pháp và cách chúng hoạt động

#### Dùng một khung ảnh làm quan sát — `L08-5-01`

**Ý tưởng.** Mạng Q nhìn ảnh hiện tại để dự đoán giá trị của từng hành động.

- Trò chơi cung cấp một ảnh có quả bóng ở ô (5;3).
- Mạng đọc ảnh và trả các giá trị hành động.
- Nếu quả bóng đổi hướng nhưng mọi điểm ảnh vẫn giống nhau, mạng vẫn trả cùng kết quả.
- Trong khi đó, vị trí tiếp theo của quả bóng lại phụ thuộc hướng bay.

Em hiểu được vì sao một ảnh có thể thiếu thông tin. Tuy nhiên, một tình huống cụ thể trong đó hai hướng bay đòi hỏi hai hành động khác nhau **không rút ra được từ trang chiếu** (`L08-5-01`).

#### Chồng khung hình — `L08-5-02`

**Ý tưởng.** Giữ một đoạn lịch sử ảnh theo thứ tự thời gian để mạng có thể nhận biết chuyển động.

- Lấy những khung ảnh gần nhất.
- Xếp từ khung cũ nhất đến khung hiện tại.
- Đưa cả chồng ảnh vào mạng Q.
- Nhìn sự thay đổi vị trí của quả bóng giữa các khung để phân biệt hướng bay.

So với một khung, chồng khung cung cấp thêm thông tin về chuyển động. Ảnh trung bình làm mất thứ tự thời gian.

Em thấy DQN sử dụng bốn khung, dù hai khung đã cho biết hướng bay trong ví dụ. Vì sao bốn khung vẫn có thể thiếu thông tin để quan sát có tính Markov **không rút ra được từ trang chiếu** (`L08-5-02`, `L08-5-05`).

#### DQN có tiền xử lý ảnh Atari — `L08-5-03`

**Ý tưởng.** Thay quan sát đầu vào bằng chồng ảnh đã xử lý và lưu phần thưởng đã cắt vào bộ nhớ.

Em đọc được các thao tác sau từ mã giả.

1. Dùng chồng ảnh hiện tại để chọn hành động.
2. Giữ hành động đó trong bốn khung ảnh thô.
3. Lấy hai khung thô cuối, giữ giá trị lớn hơn tại từng điểm ảnh.
4. Giữ thông tin độ sáng và thu nhỏ ảnh.
5. Bỏ khung cũ nhất trong chồng, thêm ảnh vừa xử lý.
6. Cắt phần thưởng và lưu mẫu chuyển vào bộ nhớ.

So với DQN trước đó, đầu vào và phần thưởng được lưu đã thay đổi.

Lý do lấy cực đại hai khung, giữ hành động trong bốn khung thô, bỏ thông tin màu và cách thiết lập chồng ảnh đầu lượt **không rút ra được từ trang chiếu** (`L08-5-03`).

#### Cắt phần thưởng — `L08-5-03`–`L08-5-05`

**Ý tưởng.** Giữ dấu của phần thưởng và bỏ thông tin về độ lớn của nó.

- Thưởng dương được đổi thành một.
- Thưởng âm được đổi thành âm một.
- Thưởng bằng không được giữ nguyên.
- Mạng học trên phần thưởng đã đổi, còn kết quả chơi được đánh giá bằng điểm gốc.

Trên xe đua, đi nhanh ở Mát từng nhận thưởng lớn hơn đi chậm. Sau khi cắt, hai hành động đều nhận một, và chính sách luôn chậm cũng trở thành tối ưu.

Em hiểu cái giá của phép cắt. Khó khăn ban đầu mà phép cắt giúp giải quyết **không rút ra được từ trang chiếu** (`L08-5-03`–`L08-5-04`).

#### Coi mất lượt là kết thúc khi huấn luyện — `L08-5-05`

**Ý tưởng.** Chia quá trình huấn luyện thành những lượt ngắn hơn khi tác tử mất lượt chơi.

Em biết cờ kết thúc được bật và khi đánh giá vẫn dùng điểm gốc. Cờ này tác động thế nào đến mục tiêu học và khác kết thúc toàn bộ trò chơi ở đâu **không rút ra được từ trang chiếu** (`L08-5-05`).

#### Một bước DQN trên lô có cắt phần thưởng — `L08-5-07`–`L08-5-08`

**Ý tưởng.** So sánh tác động của việc cắt phần thưởng lên cùng một lần cập nhật DQN.

- Lấy hai mẫu chuyển trong đó xe đều đi nhanh.
- Cắt phần thưởng của từng mẫu.
- Tính mục tiêu và dự đoán, rồi lấy hiệu của chúng.
- Dùng hai sai số để thay đổi tham số của hành động nhanh.
- So sánh hai hành động ở Nóng sau cập nhật.
- Đối chiếu với kết quả khi giữ phần thưởng gốc.

Em đọc được kết quả là xe chuyển sang đi chậm ở Nóng, và bước cập nhật khi cắt phần thưởng ngắn hơn.

Cách hai sai số được kết hợp thành bước cập nhật, cùng đường tính của trường hợp không cắt, **không rút ra được từ trang chiếu** (`L08-5-08`).

Phần cuối còn kiểm tra mạng mục tiêu trên mảnh hai trạng thái. Em hiểu kết luận là tham số vẫn tăng sau mỗi chu kỳ. Lý do chuyển từ bài toán xe đua sang phép kiểm tra này **không rút ra được từ trang chiếu** (`L08-5-07`).

### 1.3. Các công thức chính

#### Cùng ảnh, cùng dự đoán — `L08-5-01`

Trong \(\mathbf q_\theta(x)\), \(x\) là ảnh mà mạng nhìn thấy. Hai trường hợp có cùng ảnh nên mạng trả cùng các giá trị hành động. Hình giúp em hiểu trực tiếp quan hệ này.

#### Chồng khung — `L08-5-02`

\[
\varphi_t=(x_{t-L+1},\ldots,x_t).
\]

- \(x_t\) là khung hiện tại.
- \(x_{t-L+1}\) là khung cũ nhất còn được giữ.
- \(L\) là số khung trong chồng.
- \(\varphi_t\) là toàn bộ chồng ảnh dùng làm đầu vào DQN.

Với bốn ảnh kích thước \(84\times84\), mạng nhận \(28\,224\) số. Hình cho biết thứ tự các khung và vị trí của bóng thay đổi qua từng khung.

Đây là công thức em có thể kể lại rõ nhất trong mạch.

#### Kích thước một lô — `L08-5-03`

\[
[32,4,84,84]\longrightarrow[32,|\mathcal A|]\longrightarrow[32].
\]

Em nhận ra mỗi đầu vào chứa bốn ảnh kích thước \(84\times84\). Ý nghĩa của từng chiều còn lại và thao tác biến đầu ra có nhiều giá trị hành động thành một giá trị cho mỗi mẫu **không rút ra được từ trang chiếu**.

#### Giá trị tối ưu sau cắt — `L08-5-04`

Em đọc được phần thưởng tức thời sau cắt là \(1\) hoặc \(-1\). Hệ số \(\gamma=\tfrac12\) làm giảm phần giá trị tương lai. Với hành động nhanh ở Mát, biểu thức trong ngoặc lấy trung bình hai giá trị kế tiếp.

\[
q(\mathrm M,\mathrm{nh})
=1+\tfrac12\left(\tfrac12\cdot2+\tfrac12\cdot2\right)=2.
\]

Nhưng các nội dung sau **không rút ra được từ trang chiếu** (`L08-5-04`).

- Vì sao thử \(v=(2;2)\).
- Vì sao sau khi thử có thể ghi kết quả thành \(q_*\).
- Vì sao hành động nhanh ở Nóng chỉ còn phần thưởng tức thời.
- Vì sao hành động chậm ở Nóng chỉ viết một số \(2\), dù cũng có hai khả năng chuyển trạng thái.

Em tính được chênh lệch giữa hai hành động ở Mát trước cắt là \(\tfrac72-\tfrac{11}4=\tfrac34\). Sau cắt, chênh lệch bằng không.

#### Mức thiệt của chính sách luôn chậm — `L08-5-05`

Trang cho biết luôn chậm kém \(\tfrac32\) ở Mát. Vì sao con số này khác \(\tfrac34\) ở trang trước và cách tính nó **không rút ra được từ trang chiếu**.

#### Mục tiêu, dự đoán và cập nhật DQN — `L08-5-07`–`L08-5-08`

Em nhận ra \(y\) là mục tiêu, \(q\) là dự đoán và \(\delta\) là hiệu giữa chúng. Mẫu thứ nhất có phần thưởng đã cắt cộng với giá trị tương lai. Mẫu thứ hai có mục tiêu bằng \(-1\).

Các số \(\tfrac{33}{16}\), \(\tfrac18\), \(-\tfrac{49}{8}\) và kết quả không cắt \(-\tfrac{111}{64}\) xuất hiện mà chưa có đủ thông tin để em tự dựng lại phép tính. Những bước này **không rút ra được từ trang chiếu** (`L08-5-08`).

#### Hệ số chu kỳ — `L08-5-08`

Em so sánh được \(\tfrac{39}{32}<\tfrac{81}{64}\) và cả hai đều lớn hơn một. Vì vậy, mạng mục tiêu vẫn chưa ngăn được phân kỳ trên phản ví dụ.

Đại lượng nào được nhân với hệ số chu kỳ và nguồn gốc của \(\tfrac9{16}\) **không rút ra được từ trang chiếu** nếu chỉ đọc mạch này.

---

## 2. Nhận định chung sau khi đối chiếu nguồn

**Điểm mạnh nhất** là mạch có một hiện tượng mở đầu dễ hình dung và một kết quả cuối đáng nhớ. Một ảnh có thể che giấu hướng bay. Hai hành động có thể mất sự khác biệt về giá trị sau khi cắt phần thưởng.

**Điểm yếu lớn nhất** nằm ở đoạn `L08-5-02` → `L08-5-03` → `L08-5-04`. Sinh viên vừa hiểu lý do chồng khung thì gặp đồng thời nhiều thao tác tiền xử lý, sau đó chuyển ngay sang tính giá trị tối ưu của xe đua. Phương pháp được giải thích bằng hình và phương pháp được chạy tay là hai phép khác nhau.

Ghi chú §5.1–§5.2 đã có hầu hết những lời giải thích cần thiết. Việc ưu tiên khi dựng trang là đưa các quan hệ nhân quả quan trọng lên mặt trang bằng hình, phép tính ngắn và chú thích.

Tôi đã kiểm tra độc lập các phép tính của `L08-5-04`, `L08-5-05`, `L08-5-08`. **Các kết quả số đều đúng**, kể cả hai mức chênh \(\tfrac34\) và \(\tfrac32\).

## 3. Kiểm tra trình tự NT-RL-14 theo mười bước

Phần kiểm tra toàn bài dựa trên bản đồ và ánh xạ trong `storyboard-chung.md`. Chỉ mạch 5 có đầy đủ nội dung từng trang để kiểm tra trực tiếp.

### 1. Bài toán

**Đạt về trình tự** — `L08-1-05`, `L08-1-08`.

Bài toán quan sát lớn được đưa ra trước ví dụ và ứng dụng. Việc phát biểu chính xác hơn sau ví dụ xe đua hợp lý, vì sinh viên đã có đối tượng cụ thể để liên hệ.

### 2. Ví dụ chung

**Đạt** — `L08-1-06`, `L08-2-04`, `L08-2-06`.

Xe đua, mức nóng, mạng không tầng ẩn và quan hệ trường hợp riêng với Q-learning bán gradient tuyến tính được giữ nhất quán. Mạch 5 tiếp tục dùng đúng ví dụ này khi cần tính tay.

### 3. Ứng dụng thực tế có nguồn

**Đạt ở mức kế hoạch** — `L08-1-09`, `L08-3-16`.

Atari và Mnih và cộng sự (2015) được đặt đúng chỗ. Khi dựng `L08-3-16`, cần giữ rõ điều kiện của phép thử loại bỏ trong ghi chú §3.4. Các ô là điểm lượt trung bình cao nhất qua các lần kiểm định trong \(10^7\) khung huấn luyện, mỗi cấu hình thử ba bước học. Bảng này không cho biết độ phân tán giữa các lần chạy.

### 4. Tính chất của bài toán và giới hạn của cách làm thô

**Đạt** — `L08-2-01`–`L08-2-13`.

Có quan hệ giữa mạng Q, hàm mất mát và cập nhật bán gradient. Cách làm thô được chạy trước khi đo hai nguồn bất ổn bằng số. Đây là trình tự tốt để sinh viên thấy nhu cầu của DQN.

### 5. Ý tưởng thuật toán và một cập nhật tính tay

**Đạt với DQN** — `L08-3-01`–`L08-3-08`.

Hai cơ chế được dẫn từ hai bất ổn vừa đo. `L08-3-08` có một cập nhật trên lô hai mẫu trước listing.

### 6. Listing và chạy tay hiện dần

**Đạt với DQN** — `L08-3-09`–`L08-3-12`.

Thân chính và hàm con đứng liền nhau, tiếp theo là chạy tay. Trường hợp riêng trở về Q-learning trực tuyến có đủ các điều kiện về dung lượng, cỡ lô, thời điểm bắt đầu, tần suất cập nhật và đồng bộ.

### 7. Cài đặt

**Đạt về vị trí** — `L08-3-13`, `L08-3-14`.

Phần cài đặt đứng sau chạy tay. Cần giữ sự phân biệt giữa bước môi trường, bước tối ưu và khung ảnh thô khi sang `L08-5-03`.

### 8. Đánh giá

**Đạt phần lớn** — `L08-3-15`–`L08-3-19`.

Có chi phí, bằng chứng thực nghiệm, phép thử loại bỏ và phản ví dụ hội tụ. Bản đồ chung chưa cho thấy đầy đủ cách trình bày điểm bất động và độ chệch–phương sai trên mặt trang.

**Điểm trừ của Mạch dẫn dắt — `L08-3-15`–`L08-3-19`, mục 1.4 của storyboard chung.** Phần giới hạn của phép cực đại đang được dành cho ghi chú diễn giả. Nên dành một câu trên trang đánh giá hoặc tổng kết cho khả năng chệch dương của phép cực đại, đồng thời giữ rõ giới hạn của bằng chứng thực nghiệm. Không cần giới thiệu phương pháp của bài kế tiếp.

### 9. Hai cải tiến

**Cải tiến thứ nhất đạt trình tự** — `L08-4-01`–`L08-4-05`.

Gradient lệch nhau mười lần tạo nhu cầu, sau đó có ý tưởng, dòng đổi, chạy cùng dữ liệu và đánh giá.

**Cải tiến thứ hai còn thiếu một mắt xích** — `L08-5-01`–`L08-5-05`.

**Điểm trừ của Mạch dẫn dắt — `L08-5-02`–`L08-5-04`.** Ý tưởng là chồng khung, listing chuyển sang cả chồng khung lẫn cắt thưởng, còn chạy tay chỉ thực hiện phép cắt. Phần chồng khung chưa có một lần cập nhật chồng ảnh nhìn thấy được ngay sau listing. Phép cắt cũng chưa được dẫn từ khó khăn về thang phần thưởng.

Cách sửa gọn nhất là hoàn thành một lượt dịch chồng ảnh bằng hình ngay trên `L08-5-03`, sau đó mở `L08-5-04` bằng nhu cầu cắt phần thưởng.

Không cần bổ sung một vòng thuật toán đầy đủ cho cải tiến này.

### 10. Câu hỏi và bài tập

**Đạt về bố cục** — `L08-2-14`, `L08-3-20`, `L08-4-06`, `L08-5-06` và các trang bài tập tương ứng.

Bài tổng hợp có lời giải ở đúng cuối mạch nội dung cuối.

**Điểm trừ của Mạch dẫn dắt — `L08-5-07`–`L08-5-08`.** Ý (d) chuyển sang phản ví dụ hai trạng thái chưa có lời nối. Thứ tự hiện lời giải còn đưa phép tính của (d) lên trước kết luận của (b), (c). Nên hiện theo đúng thứ tự câu hỏi.

---

## 4. Góp ý chi tiết theo trang

### `L08-5-00` — Tách rõ hai mục đích của tiền xử lý

**Tiêu chí bị trừ — Ý đồ của mạch.**

Bốn cụm khóa hiện tại đúng dạng trang tiêu đề mạch. Tuy nhiên, cụm cuối “cả hai phép đổi bài toán được học” chưa giúp sinh viên phân biệt hai loại thay đổi. Đến `L08-5-05` lại xuất hiện ba phép.

Đề nghị thay bốn cụm khóa bằng các kết quả học được sau đây.

- Một khung có thể thiếu hướng bay.
- Chồng khung giữ thông tin chuyển động.
- Chồng khung không bảo đảm tính Markov.
- Cắt thưởng có thể đổi chính sách tối ưu.

Giữ nguyên bố cục tiêu đề mạch, không thêm câu dẫn.

### `L08-5-01` — Cho sinh viên thấy hậu quả của việc thiếu hướng bay

**Tiêu chí bị trừ — Ý đồ của mạch, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Hình hiện tại đủ để thấy hai ảnh giống nhau. Dòng “Mệnh đề về mẫu cũ cần quan sát Markov” lại yêu cầu sinh viên tự nhớ một kết quả cách đó gần hai mạch.

Quan hệ cần nhìn thấy là cùng ảnh và cùng hành động vẫn có thể dẫn đến hai phân phối khung kế khác nhau.

**Hình đề xuất.**

- Hai hàng cùng có bóng ở ô (5;3), cùng vị trí vợt và cùng hành động.
- Cột giữa là hai ảnh mà mạng thực sự nhận, giống hệt nhau.
- Cột bên phải cho bóng ở ô (4;3) và (6;3).
- Mũi tên nét đứt nằm ngoài khung ảnh để diễn tả hướng bị ẩn.
- Một dấu ngoặc nối hai ảnh giữa với cùng một đầu ra mạng Q.

Có thể thay phần chữ hiện tại bằng ba câu ngắn.

> Hai trạng thái cho cùng một ảnh.
> Cùng hành động vẫn dẫn tới hai ảnh kế khác nhau.
> Kỳ vọng mục tiêu có thể phụ thuộc hành vi đã ghi mẫu.

Thông tin về vị trí bóng chuyển vào hình. Đây là cầu nối trực tiếp với Mệnh đề 08.9 và Tình huống 08.2 của ghi chú.

### `L08-5-02` — Cho thấy thứ tự chính là thông tin được giữ

**Tiêu chí bị trừ — Trực quan hóa, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**

Công thức và dòng thay số hiện tại tốt. Điểm cần cải thiện là hình mới minh họa một chuyển động, còn phi ví dụ chỉ xuất hiện bằng chữ.

**Hình đề xuất.** Dùng dữ liệu của câu tự kiểm tra §5.2 trong ghi chú.

- Hàng trên có bóng lần lượt ở các hàng 2, 3, 4, 5 của cùng một cột.
- Hàng dưới có bóng lần lượt ở các hàng 5, 4, 3, 2.
- Bên phải mỗi hàng là ảnh trung bình, có bốn vị trí bóng cùng độ đậm \(1/4\).
- Hai chồng khung khác nhau được nối bằng dấu khác nhau. Hai ảnh trung bình được nối bằng dấu bằng.

Sinh viên có thể tự giải thích vì sao hai ảnh trung bình trùng nhau dù hướng chuyển động ngược nhau.

Giữ công thức trung tâm. Thay những câu rời ở phần dưới bằng lời ngắn hơn.

> \(L\) là số khung đã xử lý gần nhất.
> Ảnh trung bình làm mất thứ tự.
> **Trực quan.** Thứ tự khung cho biết hướng bay.

Đưa trường hợp riêng \(L=1\) vào nhãn ngắn trên hình nếu còn chỗ.

**Lưu ý về phạm vi kết luận.** Hai khung cho biết hướng trong tình huống minh họa. Bốn khung là lựa chọn của DQN trong ứng dụng Atari. Không nên để người học hiểu bốn là số khung tối thiểu hoặc luôn đủ để khôi phục trạng thái.

### `L08-5-03` — Trang cần sửa nhiều nhất

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Trang đang chứa đồng thời chọn hành động, lặp hành động, cực đại hai ảnh, kênh độ sáng, thu nhỏ, dịch chồng ảnh, cắt thưởng và kích thước lô. Số âm tiết ngoài mã thấp nhưng lượng thao tác mới rất lớn.

Có ba vấn đề cần xử lý.

**Thứ nhất, hai con số bốn dễ bị hiểu là một.**

Bốn khung thô trong lúc giữ hành động tạo ra một khung đã xử lý. Bốn khung đã xử lý tạo thành một quan sát của mạng.

**Thứ hai, thiếu lý do của từng thao tác.**

Ghi chú §5.1 đã có đủ lời giải thích. Có thể đưa chúng vào chính listing bằng chú thích ngắn.

- Lặp hành động để giảm số lần chọn hành động.
- Lấy cực đại để giữ những vật chỉ hiện ở khung chẵn hoặc lẻ.
- Giữ độ sáng và thu nhỏ để giảm kích thước đầu vào.
- Chồng khung để giữ thông tin chuyển động.

**Thứ ba, còn thiếu thao tác chuyển sang chồng ảnh kế tiếp.**

Dòng “các dòng khác giữ nguyên” có thể khiến sinh viên giữ nguyên cả phép gán \(O\leftarrow O'\) và thao tác khởi tạo của DQN cũ. Khi đã đổi sang \(\varphi\), cần chỉ rõ cách tiếp tục và cách bắt đầu lượt mới.

**Bố cục đề xuất.**

Giữ listing bên trái và thay cột hàm con bên phải bằng hình quá trình có chú thích hoặc đưa hàm con xử lý ảnh ngay dưới thân chính, trong giới hạn dòng mã. Chuyển định nghĩa cắt thưởng sang `L08-5-04`.

Hình hiện dần theo ba lần bấm.

- Hiện bốn khung thô, tô hai khung cuối đi vào phép cực đại.
- Hiện một ảnh độ sáng \(84\times84\).
- Hiện chồng cũ \([a,b,c,d]\), gạch khung \(a\), thêm khung \(e\), thu được \([b,c,d,e]\).

Đây là một lần chạy trực quan trên chính hình Atari, không phát sinh ví dụ tính tay thứ hai.

Trong listing, cần thể hiện rõ khi chưa kết thúc lượt thì dùng chồng mới cho lần chọn tiếp theo. Khi bắt đầu lượt mới, tạo chồng từ ảnh của lượt mới. Không để ảnh của lượt trước lọt sang lượt sau.

Dòng kích thước lô có thể giữ nếu có chú thích ở hai mũi tên.

\[
[32,4,84,84]
\xrightarrow{\text{mạng Q}}
[32,|\mathcal A|]
\xrightarrow{\text{chọn hành động đã làm}}
[32].
\]

Khi dựng thực tế, đặt chú thích tiếng Việt ngoài KaTeX theo quy ước của storyboard.

### `L08-5-04` — Giải thích vì sao cắt thưởng và vì sao phép thử cho nghiệm tối ưu

**Tiêu chí bị trừ — Ý đồ của mạch, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Sinh viên đang được yêu cầu thực hiện một phép đổi phần thưởng trước khi biết khó khăn mà nó giải quyết. Ngoài ra, phép thử \(v=(2;2)\) xuất hiện khá đột ngột.

Nên đưa lên mặt trang hai ý trong ghi chú §5.2.

> Thưởng giữa các trò chênh lệch lớn, khó dùng chung bước học.
> Cắt phần thưởng (reward clipping) chỉ giữ dấu của thưởng.

Dùng hàm con ngắn chuyển từ `L08-5-03` để thể hiện quy tắc và kết quả \(1,2,-10\) thành \(1,1,-1\). Dòng thay đổi khi lưu mẫu được tô ngay bên cạnh.

**Hình hoặc bảng chạy tay đề xuất.**

Giữ bảng bốn cột hành động. Cho hiện dần hàng thưởng gốc, hàng thưởng sau cắt và giá trị tối ưu sau cắt. Tô chung hai ô giá trị 2 ở Mát.

Với phép tính Bellman, có thể giảm sự lặp lại bằng cách nhấn vào hai kết quả kiểm tra.

\[
\begin{aligned}
q(\mathrm M,\mathrm{nh})
 &=1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot2)=2,\\
q(\mathrm N,\mathrm{nh})&=-1.
\end{aligned}
\]

Hai hành động chậm đều cho \(1+\tfrac12\cdot2=2\), có thể đặt trong cùng khối công thức.

Kết thúc bằng phép kiểm tra mà trang hiện tại đang thiếu.

\[
\bigl(\max(2,2),\max(2,-1)\bigr)=(2,2).
\]

Sinh viên nhìn thấy nghiệm thử tự tái tạo qua phương trình Bellman tối ưu. Câu kết luận về chênh lệch và chính sách luôn chậm chuyển sang `L08-5-05` để giữ mật độ.

**Khung khái niệm cần chỉnh.** Trong phần “Cụm khái niệm”, câu “phần bootstrap không bị cắt” chưa tạo thành một phi ví dụ rõ ràng cho phép cắt phần thưởng. Có thể dùng một đối chiếu nhỏ ở `L08-5-08` với cùng mục tiêu.

- Đúng, cắt riêng thưởng rồi cộng phần bootstrap.
- Sai, lấy dấu của cả mục tiêu sau khi cộng.

Hai cách chỉ khác vị trí thực hiện phép cắt. Trường hợp sai cho \(1\), trong khi mục tiêu đúng là \(65/32\).

### `L08-5-05` — Phân biệt chênh lệch hành động với chênh lệch chính sách

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Mạch dẫn dắt.**

Đây là chỗ dễ khiến sinh viên cho rằng hai trang tính mâu thuẫn.

Ở `L08-5-04`, \(\tfrac34\) là chênh lệch khi **chỉ thay hành động đầu tiên**, sau đó tiếp tục tối ưu theo thưởng gốc.

\[
q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})
=\tfrac72-\tfrac{11}4=\tfrac34.
\]

Ở `L08-5-05`, \(\tfrac32\) là chênh lệch khi **luôn đi chậm**, vẫn đánh giá theo thưởng gốc.

\[
v_*(\mathrm M)-v_{\text{luôn chậm}}(\mathrm M)
=\tfrac72-2=\tfrac32.
\]

Giá trị 2 ở đây có thể giải thích ngay bằng việc luôn nhận thưởng 1 với hệ số chiết khấu một nửa.

**Hình đề xuất.** Dùng ba thanh ngang cùng gốc, biểu diễn giá trị ở Mát theo thưởng gốc.

- Tối ưu từ đầu đạt \(7/2\).
- Chậm một lần rồi tối ưu đạt \(11/4\).
- Luôn chậm đạt \(2\).

Hai ngoặc đo khoảng cách lần lượt ghi \(3/4\) và \(3/2\). Hiện dòng “Sau cắt, luôn chậm cũng tối ưu” cuối cùng.

Nên đổi tiêu đề thành **“So sánh tác động của các phép tiền xử lý”**, giữ bảng ngắn để kết luận về ba thao tác. Cách đặt tiêu đề này phù hợp với nội dung so sánh và trần mật độ của loại trang.

Hai ý còn lại cần diễn đạt chính xác hơn.

- Chồng bốn khung có thể vẫn thiếu thông tin từ quá khứ xa hơn.
- Khi huấn luyện, mất lượt làm mục tiêu dừng bootstrap. Khi đánh giá, điểm được tính trên cả trò.

Cách trình bày này giải thích được giới hạn của chồng khung và tác động thực sự của cờ kết thúc.

### `L08-5-06` — Làm cho đáp án C có cơ sở duy nhất

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Cân bằng trực giác–chứng minh.**

Phần “Quyết định” của storyboard nói đã thêm dữ liệu bốn ô, nhưng dữ liệu này chưa có trong “Mặt trang”.

Câu hỏi hiện tại vẫn cho phép người đọc đặt hai nghi vấn.

- Ảnh trung bình có thể khác nhau nếu hai quỹ đạo đi qua những tập vị trí khác nhau.
- Phần thưởng có thể tiết lộ hướng bay nếu luật chơi thưởng khác nhau theo hướng.

Ngay cả khi dùng hai dãy đảo ngược trong ghi chú, khung cuối của chúng cũng khác nhau. Do đó, nếu chỉ hỏi phân biệt hai dãy cụ thể, một ảnh cuối đã có thể giúp phân biệt.

**Đề nghị dùng một hình kiểm tra mới**, vẫn trên chính quả bóng của `L08-5-01`. Hai dãy vị trí theo hàng, cùng cột 3, được dựng như sau.

- Dãy trên đi qua \(4,5,6,5\), cuối cùng bay lên.
- Dãy dưới đi qua \(6,5,4,5\), cuối cùng bay xuống.

Các vật khác giống nhau và thưởng ở hai trường hợp đều bằng không. Hai dãy có cùng khung cuối và cùng ảnh trung bình, nhưng thứ tự khác nhau. Đây là dữ liệu minh họa đề xuất thêm, chưa có nguyên dạng trong ghi chú.

Giữ bốn phương án hiện tại với hình đặt bên cạnh.

> **Câu hỏi:** Đầu vào nào phân biệt được hai hướng bay cuối?

Lời giải hiện dần có thể viết ngắn.

> **Lời giải:** C. Hai ảnh cuối, hai ảnh trung bình và hai phần thưởng đều trùng nhau.

Dùng nhãn hình ngắn và bỏ các câu trùng thông tin trong hình để nằm trong trần 40 âm tiết.

### `L08-5-07` — Khôi phục dữ kiện cần cho bài tổng hợp

**Tiêu chí bị trừ — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Dữ liệu tham số đã đủ, nhưng sinh viên cần quay lại mạch 1 và 2 để nhớ quan sát và cách mạng không tầng ẩn tạo dự đoán.

Nên tận dụng trần 80 âm tiết của trang bài tập để nhắc lại đúng dữ kiện đang dùng.

\[
o(\mathrm M)=1,\qquad o(\mathrm N)=2,\qquad
Q_\theta(o,a)=o\theta_a.
\]

Đây là công thức hiển thị thứ hai của trang, dùng lại cách tham số hóa đã học.

Giữ bốn ý bài tập. Sửa ý (c) và (d) thành câu đủ nghĩa.

- (c) So sánh độ dài bước cập nhật khi giữ phần thưởng gốc.
- (d) Kiểm tra mạng mục tiêu có ngăn phân kỳ trên mảnh hai trạng thái hay không.

Đưa bộ tham số riêng của (d) và hệ số cần so sánh vào một cụm dữ kiện cạnh ý này. Phân biệt bằng bố cục để sinh viên không lấy nhầm \(\gamma=\tfrac12\) của xe đua.

### `L08-5-08` — Hiện lời giải theo từng quyết định

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Mạch dẫn dắt.**

Các phép tính đúng nhưng đã rút gọn mất hai thao tác có giá trị sư phạm nhất, gồm lấy trung bình lô và nhân sai số với mức nóng.

Nên thay dòng cập nhật hiện tại bằng dạng chưa rút gọn.

\[
\begin{aligned}
\theta_{\mathrm{nh}}
&\leftarrow \tfrac{33}{32}
+\underbrace{\tfrac14\cdot\tfrac12}_{(1)}
\left(1\cdot1-\tfrac{49}{16}\cdot2\right)\\
&=\tfrac{33}{32}-\tfrac{41}{64}
=\tfrac{25}{64}.
\end{aligned}
\]

Chú giải (1) ghi “bước học chia cỡ lô”. Hai thừa số 1 và 2 trong ngoặc là mức nóng của hai mẫu.

Vì cả hai mẫu đều có hành động nhanh, tham số chậm giữ nguyên \(5/8\).

**Trình tự hiện dần đề xuất.**

1. Hiện hai mục tiêu, dự đoán và sai số. Đánh dấu phần thưởng đã cắt, giữ nguyên phần bootstrap.
2. Hiện cập nhật tham số nhanh và so sánh hai hành động ở Nóng.
3. Hiện hai độ dài bước cập nhật \(41/64\) và \(177/64\) trên cùng một trục.
4. Hiện phản ví dụ hai trạng thái với hệ số \(39/32\), so với \(81/64\) sau cùng hai cập nhật.

Kết luận cuối nên giới hạn đúng phạm vi.

> Trên mảnh hai trạng thái, mạng mục tiêu làm chậm sự tăng của tham số nhưng vẫn để tham số phân kỳ.

Để giữ hai công thức hiển thị, dùng bảng số cho các mục tiêu, dự đoán và sai số. Dành hai khối công thức cho cập nhật tham số và hệ số chu kỳ.

---

## 5. Kiểm tra các yêu cầu chung

### Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Chồng khung hình — `L08-5-01`–`L08-5-03`.** Đã có hầu hết các thành phần. Cần định nghĩa rõ \(x_t\) là khung đã xử lý, \(L\) là số khung được giữ. Phi ví dụ nên hiện bằng hình. Liên hệ thực tế cần định vị bốn khung là cấu hình DQN dùng trên Atari.

**Cắt phần thưởng — `L08-5-03`–`L08-5-08`.** Đã có định nghĩa và ví dụ số. Thiếu động cơ, tên tiếng Anh ở lần giới thiệu chính thức và phi ví dụ thực sự có phép tính đối chiếu.

**Điểm trừ của Từ lý thuyết đến thuật toán — `L08-5-03`, `L08-5-04`.** Hai liên hệ còn thiếu này khiến sinh viên dễ học thuộc các dòng mã giả mà chưa biết chúng phục vụ mục đích nào.

### Mật độ và số phần tử mới

- `L08-5-01` có năm biểu thức nội dòng nếu đếm theo các đoạn KaTeX hiện tại. Đưa tọa độ và ký hiệu trạng thái vào hình.
- `L08-5-02` đã gần trần với khoảng 39 âm tiết. Nên thay chữ bằng hình minh họa có nội dung tương ứng, tránh cộng thêm đoạn giải thích.
- `L08-5-03` có khối mã đúng giới hạn dòng, nhưng cần giảm số thao tác mới phải tiếp nhận cùng lúc.
- `L08-5-04` có nhiều biểu thức nội dòng ngay trong câu mở đầu. Chuyển các giá trị thưởng thành một hàng dữ liệu trong bảng chạy tay.
- `L08-5-06` đã ở khoảng 40 âm tiết. Khi đưa hình vào cần rút gọn lời giải.
- `L08-5-07` có sáu biểu thức nội dòng theo cách đánh dấu hiện tại. Gom dữ kiện vào khối hiển thị.
- `L08-5-08` có thể dùng bảng số để giữ chỗ cho các bước tính có ý nghĩa.

**Điểm trừ của Trực quan hóa — `L08-5-03`, `L08-5-04`, `L08-5-07`.** Bố cục hiện tại khiến sinh viên phải tìm quan hệ giữa nhiều ký hiệu và thao tác trong chữ. Các sửa đổi trên đồng thời giúp đáp ứng giới hạn mật độ.

Số âm tiết mới cần được đo lại khi dựng HTML, đặc biệt với nhãn hình. Tôi chưa có bản dựng và tệp `deck_lint.py` để xác nhận số đếm sau chỉnh sửa.

### Các giả thiết và ranh giới kiến thức

- `L08-3-01`–`L08-3-04` cần giữ rõ việc rút đều chỉ giảm sự liền nhau của mẫu. Bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối.
- `L08-3-05`–`L08-3-07` cần giới hạn việc giữ cố định mục tiêu cho cùng mẫu trong một chu kỳ đồng bộ.
- `L08-5-01` cần giữ kết luận có điều kiện về kỳ vọng mục tiêu trên mẫu cũ.
- `L08-5-02`, `L08-5-05` cần tránh suy ra chồng khung luôn tạo quan sát Markov.
- `L08-5-08` nên giới hạn kết luận phân kỳ cho phản ví dụ đã xét. Kết luận chung của bài là DQN không có bảo đảm hội tụ tổng quát.
- `L08-6-02` có thể nêu chệch dương của phép cực đại như giới hạn mở, không nêu tên phương pháp hay số hiệu bài tiếp theo.

### Các yêu cầu hình thức toàn bài

Bìa theo mục 1.2 của storyboard chung không có câu luận điểm. Các quan hệ trường hợp riêng được bố trí đúng theo mục 1.5. Mạch 5 có câu hỏi và bài tổng hợp đúng vị trí. Không thấy mã trang hay huy hiệu số xuất hiện trong nội dung dự kiến trình chiếu.

Riêng `L08-1-03` có sáu mục tiêu, vượt quy định 3–5 dòng của NT-RL-13. Có thể gộp mục tiêu chạy tay DQN và kiểm tra giới hạn của mạng mục tiêu thành một dòng “Chạy tay DQN và chỉ ra trường hợp phân kỳ”. Giữ chi tiết sáu mục tiêu trong bảng ánh xạ của storyboard. Đây là vấn đề của mạch mở đầu, không trừ vào điểm riêng của mạch 5.

## 6. Phương án chỉnh sửa ưu tiên trong chín trang hiện có

Deck đã đủ 72 trang. Tôi đề nghị giữ nguyên toàn bộ mã trang và dành thời lượng 15 phút của mạch cho chuỗi giải thích sau.

1. **`L08-5-00`** nêu bốn kết quả cần nhớ.
2. **`L08-5-01`** cho thấy một ảnh che giấu hai diễn biến kế tiếp.
3. **`L08-5-02`** cho thấy thứ tự thời gian giải quyết hiện tượng vừa nêu.
4. **`L08-5-03`** minh họa một lần tạo và dịch chồng ảnh đúng theo listing.
5. **`L08-5-04`** dẫn từ chênh lệch thang thưởng đến phép cắt, rồi chạy tay trên xe đua.
6. **`L08-5-05`** so sánh hai mức thiệt và kết luận giới hạn của từng thao tác.
7. **`L08-5-06`** kiểm tra khả năng phân biệt hai lịch sử có cùng ảnh cuối.
8. **`L08-5-07`** giao bài tổng hợp với đủ dữ kiện.
9. **`L08-5-08`** hiện lời giải theo thứ tự đề bài.

Nếu chỉ có thể sửa ba chỗ trước khi dựng, tôi ưu tiên **`L08-5-03` để sinh viên thấy thuật toán chạy, `L08-5-04`–`L08-5-05` để phân biệt hai phép so sánh giá trị, và `L08-5-06` để câu hỏi có đáp án duy nhất**.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần. Các đề xuất đều sử dụng chín trang hiện có, giữ một ví dụ tính tay chung và giữ vòng rút gọn của cải tiến.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy rõ nhu cầu chồng khung, nhưng động cơ cắt phần thưởng còn phải đọc ngoài `L08-5-03`–`L08-5-04`. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. Kể được cách chồng khung và cắt thưởng, còn cần người giảng giải thích nhiều thao tác của `L08-5-03`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Trình tự tổng thể đúng, nhưng `L08-5-03`–`L08-5-04` đổi đối tượng chạy tay đột ngột và `L08-5-08` đảo thứ tự lời giải. |
| Trực quan hóa | 8 | Mốc 8. Hai hình đầu mang ý chính, còn quá trình dịch chồng ảnh và so sánh chính sách ở `L08-5-03`–`L08-5-05` cần được vẽ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Công thức chồng khung có dòng thay số tốt, nhưng mức thiệt tại `L08-5-05` và các hệ số cập nhật tại `L08-5-08` chưa tự giải thích được. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Có trực giác và phép tính đúng, còn thiếu bước xác nhận nghiệm Bellman ở `L08-5-04` và lý do bốn khung chưa bảo đảm Markov. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Thấy quan hệ giữa thiếu thông tin chuyển động và chồng khung, nhưng một số dòng tiền xử lý tại `L08-5-03` chưa gắn với nhu cầu cụ thể. |
