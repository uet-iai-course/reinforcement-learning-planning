# Nhận xét của Codex: storyboard mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 26 trang (L08-3-00, L08-3-21, L08-2-12, L08-2-13, L08-3-01, L08-3-02, L08-3-12, L08-3-14, L08-3-10, L08-2-11, L08-3-05, L08-3-06, L08-3-16, L08-3-07, L08-3-13, L08-3-03, L08-3-04, L08-3-08, L08-3-09, L08-3-11, L08-5-03, L08-3-15, L08-3-17, L08-3-18, L08-3-19, L08-3-20).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-2-12). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Bài 08 – Mạch 3
## DQN: bộ nhớ phát lại và mạng mục tiêu

Phạm vi chấm là 22 trang `L08-3-00`–`L08-3-21`, thời lượng dự kiến 42 phút. Tôi dùng `storyboard-chung.md` để kiểm tra vị trí của mạch trong bài và `ghi-chu.md` để đối chiếu nội dung toán học. Các mạch khác được kiểm ở mức thông tin mà storyboard chung cung cấp.

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến của mạch 3. Tôi phân biệt những gì có thể đọc được với những gì phải tự suy đoán.*

### 1.1. Ý đồ của phần này

Em hiểu rằng DQN cải tiến Q-learning trực tuyến bằng hai việc. Nó cho mạng học lại từ những trải nghiệm trước đây và dùng một mạng riêng để giữ mục tiêu học ổn định trong một khoảng thời gian. Sau đó, phần này hướng dẫn em chạy thuật toán trên xe đua, xem kết quả trên Atari và tìm hiểu vì sao mạng mục tiêu vẫn có thể để xảy ra phân kỳ.

**Chưa kể lại được đầy đủ:** Vì sao chính hai việc này cần thiết, chúng tương ứng với hai hiện tượng nào đã đo ở phương pháp trước, và vì sao vấn đề trở nên quan trọng khi học từ quan sát lớn — **không rút ra được từ trang chiếu** `L08-3-00`, `L08-3-01`, `L08-3-05` nếu chỉ đọc phần mở mạch và các câu nối.

### 1.2. Các phương pháp và thuật toán

#### Q-learning trực tuyến với mạng — `L08-3-08`, `L08-3-10`, `L08-3-12`

**Ý tưởng.** Mạng học ngay từ chuyển vừa thu được.

Em kể lại cách chạy như sau:

1. Mạng chọn hành động rồi nhận kết quả từ môi trường.
2. Dùng ngay chuyển vừa nhận để tính mục tiêu.
3. Điều chỉnh mạng theo sai số giữa mục tiêu và dự đoán.
4. Dùng mạng vừa điều chỉnh để thực hiện bước tiếp theo.

Em biết đây là trường hợp riêng của DQN khi bộ nhớ chỉ giữ một mẫu, mỗi lần học dùng một mẫu và hai mạng được đồng bộ sau mỗi lần cập nhật.

Vì sao cách này làm mục tiêu di động và vì sao một chuỗi chuyển gần nhau gây bất ổn — **không rút ra được từ trang chiếu** `L08-3-12`. Em phải nhớ kết quả của mạch trước.

#### Bộ nhớ phát lại — `L08-3-01`–`L08-3-04`

**Ý tưởng.** Giữ lại những chuyển gần đây để mỗi lần học có thể sử dụng cả trải nghiệm cũ.

Cách chạy:

1. Ghi chuyển mới vào bộ nhớ.
2. Nếu bộ nhớ đầy, thay chuyển cũ nhất.
3. Chọn ngẫu nhiên các vị trí khác nhau, mọi lô cùng kích thước có cơ hội được chọn như nhau.
4. Dùng các chuyển được chọn để cập nhật mạng.

Em thấy một lô có trải nghiệm Quá nhiệt làm xe đổi từ nhanh sang chậm ở Nóng. Nếu luôn lấy hai chuyển mới nhất, xe vẫn chọn nhanh.

Em cũng hiểu rằng khi đã biết quan sát và hành động, kết quả tiếp theo do môi trường sinh ra. Việc hành động đó từng được chọn bởi mạng cũ không nhất thiết làm mất giá trị của mẫu.

Những điều em chưa giải thích được:

- Vì sao bộ nhớ ở `L08-3-02` có thứ tự khác bộ nhớ vừa thấy ở `L08-3-01` — **không rút ra được từ trang chiếu**.
- Rút đều có bảo đảm lô chứa cả mẫu cũ lẫn mẫu mới hay tạo ra dữ liệu độc lập hay không — **không rút ra được từ trang chiếu** `L08-3-00`–`L08-3-02`.
- Khi mạng mục tiêu đã học từ chính mẫu cũ, lập luận về kỳ vọng còn chính xác đến đâu — **không rút ra được từ trang chiếu** `L08-3-03`, `L08-3-04`.

#### Mạng mục tiêu — `L08-3-05`–`L08-3-07`

**Ý tưởng.** Dùng một bản sao của mạng đang học để tính mục tiêu, chỉ cập nhật bản sao sau một số lần học.

Cách chạy:

1. Sao chép tham số ban đầu sang mạng mục tiêu.
2. Mạng mục tiêu tính phần giá trị tương lai.
3. Mạng trực tuyến thay đổi để dự đoán gần mục tiêu hơn.
4. Đến kỳ đồng bộ, sao chép tham số mới sang mạng mục tiêu.
5. Lặp lại chu kỳ.

Em thấy trên cùng một chuyển, khi mục tiêu giữ ở 2, sai số giảm dần qua ba lần học. Mạng mục tiêu giúp mạng trực tuyến có thời gian tiến gần một nhãn cố định.

Nếu đồng bộ sau mỗi bước thì hai mạng luôn có cùng tham số trước khi cập nhật, nên tác dụng giữ nhãn qua nhiều bước biến mất.

Em chưa thấy trực tiếp mục tiêu của phương pháp cũ chạy nhanh đến mức nào so với mục tiêu mới — **không rút ra được từ trang chiếu** `L08-3-06` nếu không quay lại mạch 2.

#### DQN đầy đủ — `L08-3-07`–`L08-3-14`

**Ý tưởng.** Ghép bộ nhớ phát lại với mạng mục tiêu và tách nhịp thu thập dữ liệu khỏi nhịp học.

Em có thể kể lại thuật toán:

1. Khởi tạo mạng trực tuyến, sao chép sang mạng mục tiêu và tạo bộ nhớ rỗng.
2. Chọn hành động bằng mạng trực tuyến, có dành cơ hội khám phá.
3. Ghi lại quan sát, hành động, thưởng, quan sát kế và hai cờ dừng.
4. Nếu lượt đã kết thúc hoặc hết thời gian, bắt đầu lượt mới.
5. Khi bộ nhớ đủ mẫu và tới thời điểm học, rút đều một lô.
6. Tính mục tiêu cho từng mẫu bằng mạng mục tiêu.
7. So sánh với dự đoán của mạng trực tuyến và cập nhật mạng này.
8. Tăng bộ đếm tối ưu, rồi kiểm tra có cần đồng bộ hai mạng hay không.
9. Tiếp tục tới khi hết ngân sách tương tác.

Em hiểu vì sao hai bộ đếm có thể khác nhau. Môi trường vẫn sinh dữ liệu trong những bước chưa học.

Ở lượt xe đua, em thấy lần học đầu diễn ra sau chuyển thứ hai, lần đồng bộ đầu diễn ra sau chuyển thứ ba. Đến chuyển cuối, mẫu Quá nhiệt chỉ chiếm một nửa lô nên tác động của nó khác cách làm trực tuyến.

Những điểm còn thiếu:

- Vì sao phải chờ đủ một lượng mẫu trước khi học, ngoài việc có đủ số mẫu để rút — **không rút ra được từ trang chiếu** `L08-3-09`, `L08-3-13`.
- Vì sao mục tiêu của chuyển đầu đổi từ 2 thành \(79/32\) sau đồng bộ — **không rút ra được từ trang chiếu** `L08-3-11` một cách trực tiếp.
- Hai phương pháp cuối cùng có chọn hành động khác nhau trên xe đua hay không — **không rút ra được từ trang chiếu** `L08-3-11` nếu không tự tính lại.

#### Phép thử loại bỏ thành phần — `L08-3-16`

**Ý tưởng.** Tháo từng cơ chế ra khỏi DQN để xem kết quả thay đổi thế nào.

Em đọc bốn cấu hình theo thứ tự có cả hai cơ chế, chỉ có bộ nhớ, chỉ có mạng mục tiêu và bỏ cả hai. Em so sánh điểm trên cùng một trò chơi.

Dùng đủ hai cơ chế cho điểm cao nhất ở cả năm trò. Bỏ bộ nhớ làm giảm điểm nhiều hơn ở bốn trò, riêng Seaquest thì ngược lại. Bảng không cho em biết kết quả dao động bao nhiêu giữa các lần chạy.

Em chưa biết những con số này được lấy từ bài báo nào và mỗi lần kiểm định kéo dài bao lâu — **không rút ra được từ trang chiếu** `L08-3-16`.

#### Kiểm tra phân kỳ trên hai trạng thái — `L08-3-17`–`L08-3-20`

**Ý tưởng.** Giữ nguyên tình huống có nguy cơ phân kỳ, thêm mạng mục tiêu và kiểm tra tham số sau mỗi chu kỳ.

Em hiểu rằng hai trạng thái dùng chung một tham số, nhưng giá trị ở trạng thái thứ hai lớn gấp đôi. Mạng mục tiêu giữ tham số cũ để tạo nhãn. Sau một chu kỳ, tham số mới lại được dùng để tạo nhãn cho chu kỳ kế.

Mỗi bước có thể tiến gần nhãn hiện tại, nhưng sau nhiều chu kỳ, độ lớn tham số vẫn tăng. Mạng mục tiêu làm chậm phản hồi trên ví dụ này.

Vì sao chỉ có một chuyển được cập nhật liên tục, và đây là bài toán dự đoán giá trị trạng thái hay điều khiển bằng DQN — **không rút ra được từ trang chiếu** `L08-3-18`.

### 1.3. Các công thức chính

#### Xác suất rút lô — `L08-3-01`

Có bốn vị trí và cần chọn hai vị trí khác nhau. Sáu cặp được liệt kê trong hình, mỗi cặp có xác suất \(1/6\).

Em hiểu cách chọn. Em chưa thấy từ hình rằng ba trong sáu cặp vẫn là các chuyển liền nhau.

#### Cập nhật trên lô trộn — `L08-3-02`

- \(97/32\) là mục tiêu của mẫu thứ nhất.
- \(33/32\) là dự đoán hiện tại cho mẫu đó.
- Hiệu bằng \(2\) là phần mạng đang dự đoán thấp.
- \(-10\) là thưởng của chuyển kết thúc.
- \(33/16\) là dự đoán cho hành động nhanh ở Nóng.
- Sai số âm lớn kéo tham số của hành động nhanh xuống.

Em đọc được kết quả \(-111/64\). Nguồn gốc của \(97/32\), hệ số \(1/8\) và việc \(-193/16\) biến thành \(-193/8\) — **không rút ra được từ trang chiếu** `L08-3-02` nếu không nhớ công thức cập nhật của mạch trước.

#### Kỳ vọng của mục tiêu trên mẫu cũ — `L08-3-03`, `L08-3-04`

\[
\mathbb E[y_i\mid O_i=o,A_i=a]
=
\mathbb E_{p(\cdot\mid o,a)}
\left[R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')\right].
\]

Em hiểu vế trái hỏi mục tiêu trung bình khi đã biết quan sát và hành động. Vế phải lấy trung bình theo những kết quả môi trường có thể sinh ra từ cặp đó.

Phần thưởng được cộng với giá trị tương lai tốt nhất đã chiết khấu. Nếu chuyển kết thúc thì phần tương lai bị loại bỏ.

Em thấy công thức không chứa xác suất mà mạng cũ đã dùng để chọn hành động. Tuy nhiên, sự khác nhau giữa *cùng kỳ vọng có điều kiện* và *cùng giá trị mục tiêu trên từng mẫu* — **không rút ra được từ trang chiếu** `L08-3-00`, `L08-3-03` một cách nhất quán.

#### Mục tiêu cố định — `L08-3-05`, `L08-3-06`

Em hiểu phép gán tham số là sao chép mạng đang học. \(C\) cho biết sau bao nhiêu lần tối ưu thì sao chép lại.

Các sai số \(2,\frac32,\frac98\) cho thấy sau mỗi bước chỉ còn ba phần tư khoảng cách trước đó. Vì sao hệ số này đúng bằng \(3/4\) — **không rút ra được từ trang chiếu** `L08-3-06` nếu không tự khôi phục bước học.

#### Mục tiêu DQN — `L08-3-07`

\[
y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a').
\]

Em hiểu đủ ý nghĩa của công thức:

- \(R_i\) là phần thưởng nhận ngay.
- \(\gamma\) giảm trọng số của tương lai.
- \(1-Z_i\) quyết định có tính tiếp giá trị tương lai hay không.
- \(O'_i\) là quan sát kế.
- Phép cực đại chọn giá trị hành động lớn nhất do mạng mục tiêu dự đoán tại quan sát kế.

Chuyển đầu cho mục tiêu 2 khi mạng mục tiêu bằng không. Chuyển kết thúc cho mục tiêu \(-10\).

Em đọc được quy tắc cờ cắt ngắn không tắt bootstrap. Một trường hợp cụ thể cho thấy dùng sai cờ sẽ làm mất bao nhiêu giá trị — **không rút ra được từ trang chiếu** `L08-3-07`, `L08-3-13` trước khi tự làm bài tập.

#### Bước cập nhật DQN — `L08-3-08`, `L08-3-11`

\[
\theta\leftarrow
\tfrac14\cdot\tfrac12
\left[2(0;1)+1(2;0)\right]
=(\tfrac14;\tfrac14).
\]

Em nhận ra \(1/4\) là bước học, \(1/2\) dùng để lấy trung bình hai mẫu, còn \(2\) và \(1\) là hai sai số.

Hai vector cho biết mỗi mẫu thay đổi tham số nào. Vì sao mẫu thứ nhất tác động với hệ số 1 và mẫu thứ hai tác động với hệ số 2 — **không rút ra được từ trang chiếu** `L08-3-08` nếu thiếu liên hệ với mức nóng.

Ở bảng chạy tay, em đọc được mục tiêu, dự đoán, sai số và tham số sau từng bước. Đường tính từ hàng thứ ba sang hàng thứ tư còn phải tự dựng lại.

#### Hai nhịp huấn luyện trên Atari — `L08-3-14`

Em hiểu rằng lấy ngân sách tương tác chia cho khoảng cách giữa các lần tối ưu sẽ cho số lần học. Chia tiếp cho chu kỳ đồng bộ sẽ cho số lần sao chép mạng.

Lô có 32 mẫu và cứ bốn bước môi trường mới học một lần, nên trung bình rút tám mẫu cho mỗi chuyển mới.

Vì sao số lần học được ghi bằng dấu bằng dù thuật toán phải chờ 50.000 mẫu ban đầu — **không rút ra được từ trang chiếu** `L08-3-09`, `L08-3-14`.

#### Hệ số tăng sau một chu kỳ — `L08-3-18`–`L08-3-20`

\[
\kappa_C=2\gamma-(2\gamma-1)(1-\alpha)^C.
\]

Em hiểu \(2\gamma\) là hệ số tạo nhãn từ tham số mục tiêu. \(1-\alpha\) là phần khoảng cách còn lại sau một cập nhật. Lũy thừa \(C\) cho biết phần khoảng cách còn lại sau cả chu kỳ.

Lấy hệ số nhãn trừ phần chưa khớp cho hệ số nhân tham số sau một chu kỳ. Với chu kỳ hai bước, hệ số này bằng \(39/32\). Bốn cập nhật gồm hai chu kỳ nên kết quả là bình phương của hệ số đó.

Công thức

\[
\kappa_C-1=(2\gamma-1)[1-(1-\alpha)^C]>0
\]

cho em thấy hệ số lớn hơn 1 khi hệ số chiết khấu lớn hơn một nửa và bước học nằm giữa 0 và 1.

Em còn phải tự nối phép co sai số trong một chu kỳ với phép nhân tham số qua nhiều chu kỳ. Ý nghĩa hàng \((9/8)^C\) trong bảng so sánh cũng **không rút ra được từ trang chiếu** `L08-3-19` nếu không tự suy luận.

---

## 2. Nhận định chung

**Mạch có cấu trúc thuật toán tốt. Điểm yếu lớn nhất là sinh viên nhìn thấy nhiều kết quả đúng nhưng phải tự khôi phục quan hệ nhân quả giữa chúng.**

Ba đoạn đáng giữ nhất:

- `L08-3-01`–`L08-3-02` dùng cùng một bộ nhớ để đối chiếu hai cách chọn lô.
- `L08-3-08`–`L08-3-12` có đủ ý tưởng, listing, chạy tay hiện dần và trường hợp riêng.
- `L08-3-18`–`L08-3-20` đi từ phản ví dụ tới chứng minh rồi kiểm tra vận dụng.

Ba việc nên sửa trước khi dựng trang:

1. Làm rõ phạm vi đúng của việc dùng lại mẫu cũ và của việc giữ mục tiêu cố định.
2. Cho sinh viên nhìn thấy mạng mục tiêu được dùng ở từng hàng của bảng chạy tay.
3. Hoàn thiện phần đánh giá về điểm bất động, chệch–phương sai và phạm vi bảo đảm.

Tôi đã tính lại bằng phân số chính xác các cập nhật ở `L08-3-02`, `L08-3-06`, `L08-3-08`, `L08-3-11`, `L08-3-18`–`L08-3-21`. Các kết quả số của xe đua và phản ví dụ đều khớp ghi chú.

## 3. Kiểm tra trình tự NT-RL-14 theo mười bước

Tôi sử dụng cách đánh số của `storyboard-chung.md` §1.5, trong đó listing và chạy tay thuộc cùng bước 6.

### 1. Bài toán — Đạt, cần kiểm tra câu nối

`L08-1-05`, `L08-1-08` đặt vấn đề quan sát lớn trước khi giới thiệu thuật toán. Bìa `L08-1-01` không có câu luận điểm, đúng yêu cầu.

**Mạch dẫn dắt — `L08-1-05`, `L08-1-08`, `L08-2-01`.** Bản đồ mạch nhấn mạnh bảng quá lớn. Cần bảo đảm mặt trang cũng nối được giới hạn của đặc trưng thiết kế tay với nhu cầu học đặc trưng, tránh để sinh viên hiểu rằng chỉ cần chuyển từ bảng sang bất kỳ mạng nào là đủ.

Có thể dùng câu:

> Đặc trưng chọn trước có thể bỏ mất thông tin cần để chọn hành động.

### 2. Ví dụ — Đạt

`L08-1-06` giới thiệu xe đua trước ứng dụng. Các thông số và cách tham số hóa được duy trì xuyên suốt mạch 2 và mạch 3.

`L08-2-04`, `L08-2-06` đã dự kiến nêu đúng quan hệ trường hợp riêng với Q-learning bán gradient tuyến tính.

### 3. Ứng dụng có nguồn — Đạt về vị trí, cần củng cố nguồn trên mặt trang

`L08-1-09` đứng đúng sau ví dụ. Storyboard chung xác nhận nguồn và năm có trong ghi chú diễn giả.

**Mạch dẫn dắt — `L08-1-09`, `L08-3-15`, `L08-3-16`.** Chưa có bằng chứng đầy đủ rằng sinh viên nhìn thấy nguồn ngay trên trang ứng dụng. Ba trang thực nghiệm của mạch 3 cũng chưa ghi nguồn trên mặt trang.

Nên ghi ngắn “Mnih và cộng sự (2015)” tại lần xuất hiện số liệu, đồng thời giữ tài liệu đầy đủ ở cuối bài.

### 4. Tính chất của bài toán — Có nhưng còn một chỗ đảo nhịp

`L08-2-01`–`L08-2-07` cung cấp nền tảng mạng Q, hàm mất mát và bán gradient. Vòng rút gọn của cách làm thô ở `L08-2-08`–`L08-2-13` đo được hai hiện tượng bằng số.

**Mạch dẫn dắt — `L08-3-01`–`L08-3-05`.** Bộ nhớ đã được giới thiệu và sử dụng trước khi sinh viên biết điều kiện cho phép sử dụng mẫu cũ. Sau đó, mệnh đề về mẫu cũ dùng tham số của mạng mục tiêu trước khi mạng mục tiêu được định nghĩa.

Không cần đảo toàn bộ cụm trang. Nên giới thiệu \(\theta^-\) ở `L08-3-03` như một bộ tham số cho trước dùng để tính mục tiêu. Đến `L08-3-05` mới trình bày cách DQN tạo và duy trì bộ tham số đó.

Như vậy, tính chất được phát biểu trước khi sinh viên học cơ chế khai thác đầy đủ tính chất.

### 5. Ý tưởng và một cập nhật tính tay — Đạt

`L08-3-01`–`L08-3-08` có hai cơ chế và một cập nhật cụ thể. `L08-3-08` đứng ngay trước listing, đúng trình tự.

**Mạch dẫn dắt — `L08-3-05`, `L08-3-08`.** Cần câu nối giải thích tại sao bộ nhớ vẫn chưa xử lý được việc mục tiêu di động. Nếu thiếu câu này, hai cơ chế dễ bị nhớ như hai thành phần bắt buộc học thuộc.

### 6. Listing và chạy tay hiện dần — Đạt tốt

`L08-3-09`, `L08-3-10` là một listing liên tục, có tên hàm con. `L08-3-11` đứng ngay sau và hiện từng hàng.

`L08-3-12` đặt trường hợp riêng sau lượt chạy là hợp lý. Sinh viên đã có hai kết quả để so sánh.

Không có trang đánh giá hoặc lý thuyết chen giữa listing và chạy tay.

### 7. Cài đặt — Đạt về vị trí, còn thiếu liên hệ

`L08-3-13`, `L08-3-14` đứng sau chạy tay. Không có đoạn mã cài đặt trên mặt trang.

**Mạch dẫn dắt — `L08-3-13`.** Bảng chuyển quá nhanh từ quy tắc toán sang tên hàm, đặc biệt ở phép chọn hành động và dừng gradient. Sinh viên chưa thấy hậu quả của từng lỗi.

Nên thay cột tên hàm bằng cột hậu quả hoặc điều cần kiểm tra, giữ tên hàm khi thật sự cần định vị trong notebook.

### 8. Đánh giá — Chưa đủ

`L08-3-15`–`L08-3-19` đã có chi phí, kết quả thực nghiệm, phép thử loại bỏ và phản ví dụ phân kỳ.

**Mạch dẫn dắt — `L08-3-15`–`L08-3-19`.** Hai nội dung của vòng đầy đủ còn thiếu trên mặt trang:

- Điểm bất động của bài toán và điều kiện để phân biệt nó với kết quả học của DQN.
- Độ chệch–phương sai, đặc biệt tác động của tương quan mẫu và độ trễ của mạng mục tiêu.

Bảng điểm Atari không cung cấp thông tin thay thế cho hai nội dung này. Có thể hoàn thiện ngay trên các trang hiện có, như đề xuất ở mục 4.7.

### 9. Hai cải tiến — Cải tiến thứ nhất đạt, cải tiến thứ hai lệch đối tượng chạy tay

`L08-4-01`–`L08-4-05` có gradient lệch mười lần, ý tưởng chuẩn hóa, dòng thay đổi, chạy tay cùng dữ liệu và đánh giá. Đây là vòng rút gọn phù hợp.

**Mạch dẫn dắt — `L08-5-01`–`L08-5-05`.** Giới hạn và ý tưởng nói về chồng khung, nhưng trang chạy tay `L08-5-04` chuyển sang cắt phần thưởng. Sinh viên chưa được thực hiện chính phép biến đổi đầu vào vừa học.

Nên dùng một phần `L08-5-04` cho thao tác nhận thêm một khung, bỏ khung cũ nhất và đọc hướng chuyển động. Giữ kết quả cắt phần thưởng trên xe đua ở `L08-5-05`.

Đây là minh họa trực tiếp cho phép tiền xử lý trên hình đã có, không tạo thêm ví dụ tính tay thứ hai.

### 10. Câu hỏi và bài tập — Đạt

- `L08-3-20` có câu hỏi nhanh và lời giải hiện dần.
- `L08-3-21` là bài tập 08.4, không đưa lời giải lên mặt trang.
- `L08-2-14`, `L08-4-06`, `L08-5-06` có câu hỏi tương ứng theo storyboard chung.
- `L08-5-07`, `L08-5-08` đặt bài tổng hợp 08.6 kèm lời giải ở cuối mạch nội dung cuối.

Không cần chuyển bài tổng hợp về mạch 3.

---

## 4. Góp ý chi tiết và phương án trực quan hóa

### 4.1. Mở mạch bằng đúng hai nhu cầu học tập

**Tiêu chí bị trừ: Ý đồ của mạch, Mạch dẫn dắt.**
**Trang:** `L08-3-00`, `L08-3-01`, `L08-3-05`.

Dòng khóa hiện tại có ba phát biểu dễ được nhớ quá phạm vi đúng:

- Rút đều được diễn đạt như thể mọi lô đều trộn mẫu cũ với mẫu mới.
- Mẫu cũ được nói là cho cùng mục tiêu một bước.
- Mạng mục tiêu được nói là chỉ làm phân kỳ chậm lại, thiếu phạm vi phản ví dụ.

Đề nghị giữ đúng năm cụm kiến thức trên trang tiêu đề mạch:

- Rút đều giúp giảm việc học từ các chuyển liền nhau.
- Mẫu cũ dùng được dưới những giả thiết xác định.
- Mạng mục tiêu giữ nhãn của từng mẫu trong một chu kỳ.
- Q-learning trực tuyến là trường hợp riêng của DQN.
- DQN không có bảo đảm hội tụ tổng quát.

Không thêm dòng dẫn vào trang tiêu đề mạch.

Thay câu nối ở `L08-3-01` bằng:

> Sáu chuyển ở Mát đã làm xe chọn sai ở Nóng.

Thay câu nối ở `L08-3-05` bằng:

> Trộn mẫu vẫn để mục tiêu thay đổi theo mạng đang học.

Hai câu này khôi phục mục đích của từng cơ chế và sử dụng lại đúng kết quả của mạch 2.

### 4.2. Làm rõ bộ nhớ phát lại giải quyết được điều gì

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**
**Trang:** `L08-3-01`, `L08-3-02`.

#### Hình đề xuất cho `L08-3-01`

Giữ bộ đệm vòng bốn ô và sáu lô hiện có. Chia sáu lô thành hai nhóm bằng viền và khoảng cách:

- Ba lô chứa hai chuyển kề nhau là \(\{\tau_0,\tau_1\}\), \(\{\tau_1,\tau_2\}\), \(\{\tau_2,\tau_3\}\).
- Ba lô còn lại chứa hai chuyển không kề nhau.

Mỗi lô vẫn có xác suất \(1/6\). Đánh dấu ba lô kề nhau bằng cùng một kiểu viền và ghi kết quả \(3/6\).

Câu kết nên là:

> Rút đều vẫn có thể chọn hai chuyển liền nhau.

Hình này cho sinh viên thấy ngay cả tác dụng lẫn giới hạn của bộ nhớ. Khi cần rút chữ, giữ phần định nghĩa ở hộp và bỏ câu mở hiện tại vốn lặp ý của hình.

#### Hình đề xuất cho `L08-3-02`

Đặt một dải bốn ô chung ở trên, ghi thứ tự từ cũ đến mới. Ô đầu là chuyển kết thúc từ trước, sau đó là \(\tau_0,\tau_1,\tau_2\).

Từ dải này tách hai nhánh:

- Nhánh trái tô hai ô được rút đều trong lần minh họa. Mũi tên dẫn tới tham số nhanh \(-111/64\), rồi tới hành động chậm ở Nóng.
- Nhánh phải tô hai ô cuối. Mũi tên dẫn tới tham số nhanh \(41/32\), rồi tới hành động nhanh ở Nóng.

Chú thích ngắn cho ô đầu là “mẫu từ lượt trước”. Cách này giải thích được việc thứ tự bộ nhớ thay đổi giữa hai trang.

**Điểm toán học cần sửa:** Phi ví dụ phải là **quy tắc luôn lấy hai chuyển mới nhất**. Bản thân lô hai chuyển mới nhất vẫn là một kết quả hoàn toàn hợp lệ của phép rút đều.

Câu thay thế:

> Luôn lấy hai chuyển mới nhất vi phạm điều kiện rút đều.

Đồng thời ghi rõ cả hai nhánh đều dùng chính mạng hiện hành để tính mục tiêu, đúng với Ví dụ 08.8 trong ghi chú. Nhờ đó phép so sánh chỉ thay đổi cách lấy lô.

### 4.3. Sửa phát biểu về mẫu cũ trước khi sinh viên học thuộc

**Tiêu chí bị trừ: Ý đồ của mạch, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**
**Trang:** `L08-3-00`, `L08-3-03`, `L08-3-04`, `L08-3-11`.

Đây là điểm cần sửa nhất về nội dung.

Ghi chú §3.1, Mệnh đề 08.9 nêu một đẳng thức về **kỳ vọng có điều kiện**, dưới giả thiết tham số mục tiêu độc lập với phần tiếp nối của mẫu.

Trong DQN thực tế, mạng mục tiêu có thể đã học trên chính mẫu được rút lại. Ghi chú đã giải thích trường hợp này chỉ còn lập luận xấp xỉ. Storyboard chưa đưa giới hạn ấy lên mặt trang.

Hơn nữa, bảng `L08-3-11` tự cho một minh họa rất tốt. Cùng một \(\tau_0\) có mục tiêu 2 ở lần học đầu và \(79/32\) sau đồng bộ.

#### Cách sửa `L08-3-03`

Giữ công thức kỳ vọng. Rút câu kết thành:

> Với cùng quan sát và hành động, kỳ vọng này không phụ thuộc hành vi ghi mẫu.

Nêu giả thiết bằng các cụm có quan hệ rõ với công thức, bao gồm quan sát Markov, động lực không đổi, rút đều và tham số mục tiêu độc lập với phần tiếp nối.

#### Cách sửa `L08-3-04`

Thay danh sách thuần chữ bằng sơ đồ hiện dần theo chiều ngang:

- Bên trái là hai nguồn sinh hành động, một mạng cũ và một mạng mới.
- Hai mũi tên gặp nhau tại cùng cặp Mát–nhanh.
- Từ đó, một khối môi trường duy nhất sinh phần thưởng, quan sát kế và cờ kết thúc.
- Mạng mục tiêu đọc kết quả này để tính nhãn.

Dùng các nhãn ngắn như “hành vi cũ”, “hành vi mới”, “cùng hành động”, “môi trường”, “nhãn tính lại”.

Giữ một câu giải thích:

> Hành động đã biết và phép cực đại xét đủ các hành động kế.

Đưa cảnh báo sau lên `L08-3-11`, nơi sinh viên vừa nhìn thấy việc dùng lại mẫu:

> Nếu mạng mục tiêu đã học từ mẫu cũ, lập luận độc lập chỉ còn gần đúng.

Như vậy, sinh viên thấy được cả lý do dùng lại mẫu và giới hạn của lý do đó.

### 4.4. Cho thấy mục tiêu đứng yên giúp ích thế nào

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**
**Trang:** `L08-3-05`, `L08-3-06`.

Hình bậc thang ở `L08-3-05` phù hợp để giải thích lịch đồng bộ. Tuy nhiên, bảng ở `L08-3-06` chỉ cho kết quả của phương pháp mới. Sinh viên phải nhớ lại bảng ở mạch 2 để nhận ra sự khác biệt.

#### Hình đề xuất cho `L08-3-06`

Dùng hai ô đồ thị nhỏ cạnh nhau, cùng trục ngang là số lần cập nhật trên \(\tau_0\), cùng trục dọc là giá trị.

- **Ô trực tuyến:** đường dự đoán đi qua \(0,\frac12,1,\frac32\). Đường mục tiêu đi qua \(2,\frac52,3,\frac72\). Khoảng cách luôn bằng 2.
- **Ô mạng mục tiêu:** đường dự đoán đi qua \(0,\frac12,\frac78,\frac{37}{32}\). Đường mục tiêu nằm ngang ở 2.

Dùng đường liền cho dự đoán, đường đứt cho mục tiêu. Giữ màu xanh và tím theo quy ước chung. Vẽ một đoạn thẳng đứng biểu diễn sai số ở mỗi lần hiện dần.

Câu kết:

> Cùng một mẫu, sai số giữ ở 2 khi học trực tuyến và giảm khi giữ nhãn.

Có thể thay một phần bảng bằng hình này, giữ phép tính:

\[
2-\theta_{\mathrm{nh}}^{\,\text{mới}}
=(1-\tfrac14)(2-\theta_{\mathrm{nh}}).
\]

Khi dựng KaTeX, dùng chỉ số số hoặc ký hiệu đã quy ước trong bài thay cho chữ Việt trong công thức.

**Về phi ví dụ:** Mạng khác kiến trúc ở `L08-3-06` là lựa chọn hợp lý nếu nói cụ thể hai mạng có số tham số khác nhau nên không thể sao chép trực tiếp. Tránh diễn đạt rằng mọi khác biệt kiến trúc đều làm phép gán bất khả thi.

### 4.5. Biến bảng chạy tay thành nơi nhìn thấy hai mạng hoạt động

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**
**Trang:** `L08-3-08`–`L08-3-12`.

Đây là cụm trang quan trọng nhất đối với sinh viên muốn tự cài đặt DQN.

#### `L08-3-08` — Giải thích hai vector của bước cập nhật

Giữ bước tính tay hiện tại. Dưới hai vector, dùng nhãn ngắn:

- \((0;1)\) ứng với “Mát, nhanh”.
- \((2;0)\) ứng với “Nóng, chậm”.

Trong hình hai vòng, thể hiện hai đường tính riêng xuất phát từ cùng lô:

- Quan sát hiện tại và hành động đã làm đi tới mạng trực tuyến để tính dự đoán.
- Thưởng, quan sát kế và cờ kết thúc đi tới mạng mục tiêu để tính nhãn.

Hai đường gặp nhau ở sai số TD. Chỉ đường trở về mạng trực tuyến mang cập nhật gradient.

Hiện tại mô tả hình chủ yếu nêu mạng mục tiêu cho nhãn và gradient cập nhật mạng trực tuyến. Vẽ rõ cả hai đầu vào giúp sinh viên trả lời được mạng nào nhìn quan sát nào.

#### `L08-3-09` — Làm rõ các điều kiện trước khi học

Listing có 14 dòng nếu tính cả dòng tên thủ tục, vừa đúng trần một cột. Không nên thêm dòng.

Có thể bổ sung điều kiện vào phần tham số hoặc bảng bên phải:

\[
|B|\le N_{\mathrm{start}}\le N.
\]

Điều kiện đầu tránh yêu cầu rút lô lớn hơn số mẫu đang có. Điều kiện sau tránh cấu hình khiến thuật toán không bao giờ bắt đầu tối ưu.

Thay câu “Dòng tô khác Q-HỌC-TRỰC-TUYẾN.” bằng:

> Các dòng tô đánh dấu thay đổi so với Q-learning trực tuyến.

Các dấu `[đổi]` trong storyboard chỉ nên được thực hiện bằng định dạng tô dòng khi dựng trang.

#### `L08-3-11` — Hiện rõ tham số mục tiêu trước mỗi lần học

Bảng hiện tại có tám cột nhưng thiếu đại lượng quyết định sự khác biệt quan trọng nhất của DQN.

Nên tận dụng việc trong lượt này \(|\mathcal D|=t\), thay cột dung lượng đang dùng bằng cột **mạng mục tiêu trước bước**.

Bốn hàng lần lượt thể hiện:

- \(t=1\) chưa tối ưu.
- \(t=2\) dùng \((0;0)\).
- \(t=3\) vẫn dùng \((0;0)\).
- \(t=4\) dùng \((3/8;15/32)\).

Khi hiện hàng thứ ba, vẽ mũi tên sao chép từ tham số sau bước sang mạng mục tiêu của hàng thứ tư. Khi hiện hàng thứ tư, đánh dấu ô \(79/32\) và dòng thay số:

\[
y_0=2+\tfrac12\max(\tfrac34,\tfrac{15}{16})
=\tfrac{79}{32}.
\]

Đây là phép tính đáng dành chỗ nhất của trang. Nó chứng minh bằng chính lượt chạy rằng mục tiêu chỉ cố định giữa hai lần đồng bộ.

Có thể đưa kết quả so sánh với cách làm thô sang `L08-3-12` để dành chỗ cho phép tính này.

#### `L08-3-12` — Hoàn thiện trường hợp riêng

Ngoài cấu hình năm đại lượng bằng 1, cần nêu cùng mạng, cùng khởi tạo, cùng lịch khám phá và nguồn ngẫu nhiên tương ứng, đúng với Hệ quả 08.13.

Đề xuất diễn đạt:

> Q-learning trực tuyến là trường hợp riêng của DQN khi mỗi bước chỉ học từ chuyển vừa thu và đồng bộ ngay.

Giữ cấu hình cụ thể trong công thức hiển thị. Dùng phần còn lại cho kết quả cùng lượt và hành động cuối:

> Cả hai cách đều chọn chậm ở Mát và Nóng.

Kết luận này còn giúp tránh ngộ nhận rằng bộ nhớ và mạng mục tiêu đã khắc phục giới hạn biểu diễn của mạng không tầng ẩn.

### 4.6. Chuyển quy tắc về hai cờ thành một tình huống có thể kiểm tra

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**
**Trang:** `L08-3-07`, `L08-3-13`, `L08-3-21`.

Ở `L08-3-07`, hai ví dụ đang có đều chưa làm nổi bật tác dụng của cờ cắt ngắn. Đặc biệt, khi mạng mục tiêu bằng không, việc tắt nhầm bootstrap cũng cho cùng con số.

#### Hình đề xuất cho `L08-3-13`

Dùng hai nhánh xuất phát từ một biểu tượng kết thúc lượt:

- **Quá nhiệt:** xe đã đến trạng thái kết thúc, giữ phần thưởng \(-10\), tắt phần giá trị tương lai.
- **Hết giờ ở Nóng:** môi trường dừng thu thập, vẫn dùng quan sát Nóng vừa nhận để tính phần giá trị tương lai.

Từ cả hai nhánh vẽ mũi tên sang quan sát đầu lượt mới. Riêng nhánh hết giờ giữ thêm mũi tên đi tới mạng mục tiêu trước khi đặt lại.

Câu kết:

> Cả hai cờ bắt đầu lượt mới. Chỉ cờ kết thúc tắt bootstrap.

Giữ bài tập `L08-3-21` để sinh viên tự tính hậu quả số của việc dùng sai mặt nạ. Không đưa đáp án của bài tập lên trang.

**Lỗi cần chỉnh ở `L08-3-13`:** `gather` hiện được xếp chung trong hàng dừng gradient. Theo Nhận xét 08.14, hai thao tác có chức năng khác nhau:

- `gather` chọn dự đoán ứng với hành động đã thực hiện.
- `torch.no_grad()` ngăn gradient đi qua mục tiêu.

Nên tách hai chức năng và chuyển điều kiện đủ mẫu về `L08-3-09`, nơi điều kiện này đã xuất hiện.

### 4.7. Hoàn thiện đánh giá và điều kiện của số liệu Atari

**Tiêu chí bị trừ: Mạch dẫn dắt, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**
**Trang:** `L08-3-14`–`L08-3-19`.

#### `L08-3-14` — Phân biệt số xấp xỉ và số chính xác

Theo listing, lần học đầu tiên diễn ra khi \(t=50\,000\), sau đó cứ bốn bước học một lần.

Với ngân sách đã cho, số bước tối ưu theo đúng listing là:

\[
\frac{50\,000\,000-50\,000}{4}+1
=12\,487\,501.
\]

Số lần đồng bộ sau cập nhật là \(1\,248\).

Ghi chú Ví dụ 08.12 dùng từ “khoảng”, trong khi storyboard chuyển thành dấu bằng. Cách sửa gọn nhất là giữ số tròn và ghi “khoảng 12,5 triệu bước tối ưu”, “khoảng 1.250 lần đồng bộ”.

Phát biểu một mẫu được sử dụng trung bình tám lần cũng cần điều kiện bộ nhớ đã đầy và mẫu có đủ thời gian lưu trước khi bị ghi đè.

#### `L08-3-15` — Gắn chi phí với cái giá của ổn định

Nên ghi rõ bộ nhớ gồm hai bộ tham số và tối đa \(N\) chuyển. Một lần lan truyền ngược chỉ qua mạng trực tuyến.

Giữ kết quả vượt phương pháp học tăng cường tốt nhất trước đó ở 43 trong 49 trò và Montezuma's Revenge đạt 0 điểm. Hai kết quả này có giá trị sư phạm vì đặt thành công cạnh một giới hạn cụ thể. [Mnih và cộng sự, 2015, Extended Data Table 2](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf#page=11).

#### `L08-3-16` — Giữ bảng số và làm nổi bật suy luận

Tôi đã đối chiếu 20 ô điểm với [Mnih và cộng sự, 2015, Extended Data Table 3](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf#page=12). Các số và kết luận bốn trò so với Seaquest đều đúng.

Cần phân biệt rõ ba mức **tốc độ học** với ba lần cập nhật. Bài báo kiểm định sau mỗi 250.000 khung huấn luyện, mỗi lần kiểm định dùng 135.000 khung và báo cáo điểm lượt trung bình cao nhất. Các lượt kiểm định trong phép thử này không bị cắt ở năm phút như thí nghiệm chính.

Đề xuất thay đoạn dẫn bằng:

> Mnih và cộng sự (2015) thử ba mức tốc độ học trong \(10^7\) khung. Mỗi ô ghi điểm lượt trung bình cao nhất qua các lần kiểm định.

Có thể dùng phần chữ còn lại trong trần 80 âm tiết để nêu nhịp kiểm định hoặc giới hạn thời gian của lượt.

**Trực quan hóa:** Trong mỗi hàng, khoanh ô thấp hơn giữa hai cột “Chỉ bộ nhớ” và “Chỉ mạng mục tiêu”. Dùng viền khác cho hàng Seaquest. Sinh viên sẽ nhìn thấy ngay bốn hàng cùng chiều và một hàng đảo chiều.

Giữ câu “Bảng không cho độ phân tán”. Không suy rộng bảng này thành kết luận cả hai cơ chế luôn cần thiết trên mọi môi trường.

#### `L08-3-17` — Bổ sung đánh giá chệch–phương sai và điểm bất động

Trang hiện chủ yếu nhắc lại ba yếu tố sinh viên đã biết. Có thể chuyển bảng ba yếu tố sang dạng sơ đồ ba nhánh nhỏ, rồi dành phần chữ cho các kết luận còn thiếu.

Phương án phân bố nội dung trong số trang hiện có:

- `L08-3-01` cho thấy mẫu rút vẫn có thể tương quan. `L08-3-15` bổ sung nhận xét rằng tương quan dương làm giảm lợi ích giảm phương sai của lấy trung bình lô.
- `L08-3-17` nhắc đích lý thuyết \(q_*\) là điểm bất động Bellman tối ưu dưới giả thiết Markov. DQN không được bảo đảm hội tụ đến đích đó.
- `L08-3-19` kết luận mạng mục tiêu vẫn để tham số phân kỳ trên phản ví dụ.
- `L08-6-02` hoặc `L08-6-06` đưa giới hạn chệch dương của phép cực đại lên mặt trang, theo yêu cầu ranh giới của tác giả.

Câu gợi ý cho `L08-3-17`:

> Giá trị tối ưu là điểm bất động Bellman. DQN vẫn có đủ bộ ba bất ổn nên không có bảo đảm hội tụ tổng quát.

Câu gợi ý cho `L08-6-02`:

> Phép cực đại trên các ước lượng có nhiễu có thể gây chệch dương.

Không cần giới thiệu thuật toán giải quyết độ chệch trong Bài 08.

### 4.8. Làm cho phản ví dụ hai trạng thái tự giải thích được

**Tiêu chí bị trừ: Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**
**Trang:** `L08-3-18`–`L08-3-20`.

Đoạn này có nền toán tốt. Điểm khó là sinh viên vừa học mạng Q, sau đó đột ngột gặp \(\hat v\), \(w\), \(w^-\) và hai trạng thái.

#### `L08-3-18` — Nêu đủ giả thiết ngay trong hình

Giữ hai nút và mũi tên chuyển trạng thái như storyboard, bổ sung:

- Nhãn “dự đoán” bên cạnh \(w\).
- Nhãn “giá trị kế” bên cạnh \(2w\).
- Một mũi tên cập nhật nét đứt mang nhãn \(2\gamma w^-\).
- Chú thích “chỉ học chuyển này” trên chuyển có thưởng 0.
- Mốc khởi tạo \(w^-=w_0\).

Câu nối thay thế:

> Xét lại phản ví dụ dự đoán hai trạng thái khi thêm mạng mục tiêu.

Nên giữ rõ \(\gamma=3/4\) thuộc phản ví dụ này. Xe đua vẫn dùng \(\gamma=1/2\).

#### `L08-3-19` — Cho thấy hai quá trình trái chiều

Hiện tượng cần sinh viên nhớ là **sai số giảm trong chu kỳ nhưng độ lớn tham số tăng qua các chu kỳ**.

Có thể dùng hình nhỏ thay cho một phần bảng số:

- Trục ngang biểu diễn bốn cập nhật, chia thành hai chu kỳ.
- Đường nhãn bậc thang giữ ở \(1,5\) trong chu kỳ đầu.
- Đường tham số đi từ \(1\) đến \(39/32\) ở cuối chu kỳ đầu.
- Tại mốc đồng bộ, đường nhãn nhảy lên vì tham số vừa tăng.

Chỉ cần minh họa quá trình và giữ kết quả một chu kỳ. Để sinh viên tự tính giá trị cuối chu kỳ thứ hai ở `L08-3-20`.

Nếu giữ bảng hiện tại, đổi tên hai hàng thành “Có mạng mục tiêu” và “Không dùng mạng mục tiêu”, kèm hệ số tương ứng. Hai hàng phải được hiểu là so sánh trên **cùng số cập nhật**.

Chứng minh nên kết thúc bằng nhận xét:

> Mỗi lần đồng bộ lại nhân tham số với một hệ số lớn hơn 1.

Câu này nối trực tiếp phép chứng minh với kết luận phân kỳ và câu hỏi sau đó.

#### `L08-3-20` — Giữ câu hỏi, hoàn thiện bối cảnh

Đáp án C và các phương án nhiễu có căn cứ tốt. Nên ghi lại \(\gamma=3/4,\alpha=1/4\) trong phần dữ kiện, có thể chuyển toàn bộ dữ kiện sang một công thức hiển thị để giảm mật độ ký hiệu nội dòng.

---

## 5. Kiểm tra khung khái niệm, văn phong và mật độ

### 5.1. Khung định nghĩa – ví dụ – phi ví dụ – tính chất – thực tế

**Bộ nhớ phát lại, `L08-3-01`–`L08-3-04`, `L08-3-14`.** Đủ các thành phần chính. Cần sửa phi ví dụ thành quy tắc luôn lấy hai mẫu mới nhất và ghi rõ rút các vị trí khác nhau ngay từ định nghĩa.

**Mạng mục tiêu, `L08-3-05`, `L08-3-06`, `L08-3-14`, `L08-3-18`.** Đủ thành phần. Nên sắp lại các dòng ở `L08-3-06` để phi ví dụ đứng trước phần tính chất và trường hợp riêng.

**Mục tiêu DQN với hai cờ, `L08-3-07`, `L08-3-13`, `L08-3-21`.** Thiếu phi ví dụ được giải thích trên phần giảng. Mặt nạ sai chỉ xuất hiện trong đề bài tập, còn phần giải thích nằm ở ghi chú diễn giả.

**Tiêu chí bị trừ: Mạch dẫn dắt, Từ lý thuyết đến thuật toán.** Đưa quy tắc sai “hết giờ cũng tắt bootstrap” vào hình ở `L08-3-13`. Quy tắc này chỉ vi phạm một thuộc tính của định nghĩa, giữ nguyên các phần khác của mục tiêu.

### 5.2. Thuật ngữ và câu đủ nghĩa

**Tiêu chí bị trừ: Ý đồ của mạch, Mạch dẫn dắt.**

Các câu nên chỉnh trước khi dựng trang:

- `L08-3-02` — “ở Nóng về chậm” nên thành “ở Nóng, mạng chuyển sang chọn chậm”.
- `L08-3-03` — “Mẫu cũ do \(\theta\) cũ sinh” nên thành “Mẫu cũ được thu bằng chính sách trước đây”.
- `L08-3-04` — “cực đại tính trọn” nên thành “phép cực đại xét mọi hành động kế”.
- `L08-3-05` — “Nhãn đứng yên: mỗi bước là hồi quy” cần giới hạn trong một chu kỳ và trên cùng mẫu.
- `L08-3-11` — “Mỗi hàng: một bước môi trường, lô đã rút” nên thành “Mỗi hàng ghi một bước môi trường và lô được dùng để học”.
- `L08-3-12` — Dòng cuối bắt đầu bằng “vì” đang tách khỏi câu trước, nên nối thành câu hoàn chỉnh.
- `L08-3-15` — “49 trò: hơn phương pháp tốt nhất trước ở 43 trò” cần có chủ ngữ DQN và nêu rõ nhóm phương pháp so sánh.
- `L08-3-18` — “Chậm vòng phản hồi, không cắt nó” nên thành “Mạng mục tiêu làm chậm vòng phản hồi trên ví dụ này”.

`L08-3-04` còn thiếu tên tiếng Anh của tỉ số lấy mẫu quan trọng như đã cam kết ở `storyboard-chung.md` §1.8. Có thể chú thích ngắn *importance sampling ratio* tại lần dùng đầu trong phần nội dung.

Các nhãn “Phi ví dụ:” ở `L08-3-02`, `L08-3-06` không thuộc danh sách nhãn cho phép. Nên diễn đạt bằng câu hoàn chỉnh mô tả thuộc tính bị vi phạm, vẫn giữ đủ chức năng phi ví dụ.

### 5.3. Mật độ và giới hạn trình bày

**Tiêu chí bị trừ: Trực quan hóa, Mạch dẫn dắt.**
**Trang:** `L08-3-02`, `L08-3-04`–`L08-3-07`, `L08-3-18`–`L08-3-21`.

Deck đã ở trần 72 trang, sáu mạch. Mọi đề xuất trong báo cáo đều sử dụng lại trang hiện có.

Số đếm của storyboard cho thấy năm trang cần đặc biệt chú ý:

- `L08-3-04` khoảng 49/50 âm tiết. Nếu chuyển thành trang có hình, phải rút xuống trần 40.
- `L08-3-06` khoảng 40/40.
- `L08-3-07` khoảng 39/40.
- `L08-3-18` khoảng 39/40.
- `L08-3-20` khoảng 39/40.

Vì vậy, các hình và câu đề xuất ở trên phải **thay thế** chữ hiện có.

Tôi cũng đếm sơ bộ số khối công thức nội dòng ngoài bảng và listing trong Markdown. `L08-3-04` có 5, `L08-3-05` có 6, `L08-3-06` có 5, `L08-3-07` có 6, `L08-3-18` có 7, `L08-3-19` có 8, `L08-3-20` có 9 và `L08-3-21` có 15. Đây là các trang cần xử lý để đáp ứng trần bốn ký hiệu nội dòng.

Cách xử lý phù hợp gồm:

- Gom dữ kiện toán học có quan hệ trực tiếp thành một dòng hiển thị.
- Dùng lời ở những chỗ đang lặp ký hiệu đã có trong hình hoặc công thức.
- Giữ các phép tính có cùng mục đích trong một khối căn hàng.
- Rút bớt danh sách biến ở đề bài `L08-3-21` bằng cách yêu cầu lập lại bảng theo mẫu đã học.

`L08-3-09` đồng thời đưa \(T,N_{\mathrm{start}},F\) vào lần đầu. Nên gắn ý nghĩa của điều kiện chờ và nhịp học vào hình `L08-3-08`, để bảng ký hiệu ở listing trở thành chỗ tra cứu.

Chưa có HTML và SVG cuối cùng nên chưa thể xác nhận trung vị mật độ toàn deck, độ rộng thực của công thức, nhãn hình dài hoặc kết quả từ `deck_lint.py`.

---

## 6. Thứ tự ưu tiên sửa trước khi dựng trang

### Ưu tiên 1 — Ngăn hiểu sai kiến thức

1. `L08-3-00`, `L08-3-03`, `L08-3-04` — Phân biệt kỳ vọng có điều kiện với mục tiêu từng mẫu, nêu giới hạn độc lập.
2. `L08-3-01`, `L08-3-02` — Làm rõ rút đều không bảo đảm trộn mọi lô và không tạo dữ liệu độc lập cùng phân phối.
3. `L08-3-13` — Tách chức năng chọn dự đoán và dừng gradient.
4. `L08-3-14` — Sửa số lần tối ưu, đồng bộ thành xấp xỉ.
5. `L08-3-17`, `L08-3-18` — Nêu phạm vi bảo đảm tổng quát và giả thiết của phản ví dụ.

### Ưu tiên 2 — Giúp sinh viên tự chạy thuật toán

1. `L08-3-08` — Nối vector gradient với mức nóng và hành động.
2. `L08-3-11` — Cho thấy tham số mục tiêu trước từng bước, đường sao chép sau cập nhật và cách tính \(79/32\).
3. `L08-3-06` — Đặt hai quá trình học trên cùng chuyển cạnh nhau.
4. `L08-3-19` — Nối sai số giảm trong chu kỳ với tham số tăng qua chu kỳ.

### Ưu tiên 3 — Hoàn thiện vòng NT-RL-14

1. `L08-3-15`–`L08-3-19` — Bổ sung điểm bất động, chệch–phương sai và nguồn thực nghiệm.
2. `L08-5-04` — Chạy tay đúng phép chồng khung đã giới thiệu.
3. `L08-6-02` hoặc `L08-6-06` — Nêu giới hạn chệch dương của phép cực đại.
4. Rà lại các trang sát trần chữ và vượt số ký hiệu nội dòng trước khi dựng HTML.

## 7. Câu hỏi cho tác giả

Các điểm sau không tính vào điểm mạch 3.

- **`L08-1-03` — Số mục tiêu học tập.** Storyboard chung §1.3 yêu cầu giữ nguyên sáu mục tiêu của ghi chú, trong khi luật NT-RL-13 giới hạn trang mục tiêu ở 3–5 dòng. Tác giả muốn giữ sáu mục tiêu theo ngoại lệ đã duyệt hay gộp chúng thành năm dòng trên trang chiếu?
- **`L08-3-18`–`L08-3-20` — Phạm vi phản ví dụ.** Báo cáo xem mảnh hai trạng thái là phản ví dụ lý thuyết được yêu cầu riêng, chỉ dùng để chứng minh giới hạn, không xem đây là ví dụ chạy tay thứ hai theo TB25. Tác giả có muốn ghi rõ cách phân loại này trong quy ước storyboard chung để các vòng rà sau chấm nhất quán không?

## 8. Bảng điểm

Điểm dành cho storyboard hiện tại, trước khi áp dụng các đề xuất sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 – Nhận ra hai cơ chế và mục đích ổn định, nhưng cần nhớ mạch trước để giải thích đầy đủ nhu cầu ở `L08-3-00`–`L08-3-05`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 – Kể được quy trình DQN, còn phải tự nối việc đồng bộ với mục tiêu mới ở `L08-3-11`. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8 – Listing và chạy tay nối tốt, nhưng tính chất mẫu cũ xuất hiện khi cơ chế chưa được giải thích đủ và phần đánh giá còn thiếu ở `L08-3-15`–`L08-3-19`. |
| Trực quan hóa | 8 | Mốc 8 – Hình bộ nhớ, lịch đồng bộ và hai vòng mang ý chính, còn quá trình thay đổi nhãn và phân kỳ chủ yếu dựa vào bảng số ở `L08-3-06`, `L08-3-11`, `L08-3-19`. |
| Liên kết ví dụ–toán | 8 | Mốc 8 – Các kết quả tính tay đúng, nhưng nguồn gốc một số hệ số gradient và mục tiêu sau đồng bộ còn phải tự dựng lại ở `L08-3-02`, `L08-3-08`, `L08-3-11`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8 – Có chứng minh cho hai kết quả chính, còn thiếu trực giác về phạm vi độc lập của mẫu cũ và sự tăng tham số qua chu kỳ ở `L08-3-04`, `L08-3-19`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 – Hai cơ chế xuất phát từ đúng hai nguồn bất ổn, nhưng lý do chờ đủ mẫu và quan hệ giữa phép chọn, gradient, hai cờ chưa hiện rõ ở `L08-3-09`, `L08-3-13`. |
