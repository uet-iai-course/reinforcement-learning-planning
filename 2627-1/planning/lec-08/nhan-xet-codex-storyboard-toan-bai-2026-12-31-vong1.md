# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 71 trang (L08-2-15, L08-3-21, L08-4-07, L08-5-07, L08-5-08, L08-1-10, L08-6-03, L08-1-03, L08-2-01, L08-2-07, L08-3-07, L08-3-08, L08-2-08, L08-3-01, L08-3-02, L08-3-05, L08-3-16, L08-3-03, L08-3-04, L08-5-01, L08-5-03, L08-5-06, L08-3-17, L08-3-20, L08-4-01, L08-5-04, L08-5-05, L08-2-05, L08-2-10, L08-2-11, L08-2-12, L08-2-14, L08-3-11, L08-3-12, L08-5-02, L08-3-18, L08-3-19, L08-4-03, L08-4-06, L08-6-02, L08-6-06, L08-1-05, L08-1-08, L08-1-06, L08-1-09, L08-2-13, L08-2-09, L08-3-09, L08-3-10, L08-4-02, L08-3-13, L08-3-14, L08-4-04, L08-3-15, L08-4-05, L08-2-04, L08-2-06, L08-3-06, L08-1-02, L08-2-02, L08-2-03, L08-1-07, L07-1-08, L08-1-01, L08-1-04, L08-2-00, L08-3-00, L08-4-00, L08-5-00, L08-6-00, L08-6-01).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 08, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 08 — Mạng Q sâu

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục «Mặt trang» và hình dự kiến trong `storyboard-cac-mach.md`. Em chưa dùng ghi chú bài giảng để bổ sung những gì mình chưa hiểu.*

### 1.1. Ý đồ của cả bài

Ở bài trước, em học cách thay bảng giá trị bằng một hàm tuyến tính, nhưng ví dụ xe đua cho thấy có những chính sách tối ưu mà hàm này không biểu diễn được. Bài này dùng mạng nơ-ron để học giá trị hành động từ quan sát lớn, thử cách học trực tiếp, rồi tìm cách giảm hai nguồn bất ổn bằng bộ nhớ phát lại và mạng mục tiêu. Cuối cùng, em học cách điều chỉnh bước cập nhật và đầu vào của mạng, đồng thời thấy rằng các cách làm này vẫn chưa bảo đảm hội tụ.

### 1.2. Các phương pháp và thuật toán

#### Mạng Q và cách biểu diễn giá trị — L08-1-05–L08-2-04

**Ý tưởng.** Cho mạng học cách biến quan sát thành thông tin hữu ích để đánh giá từng hành động.

Em hiểu cách mạng hoạt động như sau.

1. Đưa mức nóng của xe vào mạng.
2. Các nơ-ron ẩn biến mức nóng thành hai tín hiệu phân biệt Mát và Nóng.
3. Tầng ra dùng hai tín hiệu này để tính giá trị của chậm và nhanh.
4. Chọn hành động có giá trị lớn hơn.

Hàm tuyến tính cũ buộc chậm và nhanh có cùng thứ tự ở cả hai trạng thái. Mạng có tầng ẩn trong hình cho phép đảo thứ tự ấy, nên chọn được nhanh ở Mát và chậm ở Nóng.

Em cũng thấy bảng Q và hàm tuyến tính là các trường hợp riêng của mạng không tầng ẩn.

Tuy nhiên:

- Vì sao mạng nhận cặp quan sát–hành động vẫn là mạng Q khi định nghĩa vừa yêu cầu trả cả vector sau một lần tính — **không rút ra được từ trang chiếu** (`L08-2-01`, `L08-2-03`).
- Vì sao sau khi giới thiệu mạng biểu diễn đúng chính sách tối ưu, các phép chạy tay lại quay về mạng không biểu diễn được chính sách ấy — **không rút ra được từ trang chiếu** (`L08-2-02`, `L08-2-04`, `L08-2-08`).

#### Q-learning trực tuyến với mạng — L08-2-05–L08-2-15

**Ý tưởng.** Sau mỗi lần xe chuyển trạng thái, sửa dự đoán của mạng theo phần thưởng vừa nhận và giá trị tốt nhất mà mạng dự đoán ở trạng thái kế.

Em thực hiện lần lượt như sau.

1. Quan sát mức nóng và dùng mạng để chọn hành động, đôi khi khám phá.
2. Thực hiện hành động, nhận thưởng và quan sát mới.
3. Nếu xe Quá nhiệt, dùng ngay phần thưởng làm mục tiêu. Nếu chưa kết thúc, cộng thêm giá trị tốt nhất ở quan sát kế, đã chiết khấu.
4. So sánh mục tiêu với dự đoán cho hành động vừa thực hiện.
5. Sửa mạng theo sai số đó, coi mục tiêu là hằng số trong lúc tính đạo hàm.
6. Tiếp tục hoặc bắt đầu lượt mới.

Cách làm này cho phép học mạng từ những chuyển quan sát được. Với mạng không tầng ẩn trên xe đua, em thu được đúng kết quả của Bài 07.

Nhưng em thấy hai vấn đề.

- Khi dùng lại cùng một chuyển, dự đoán tăng bao nhiêu thì mục tiêu tăng bấy nhiêu. Sai số vẫn bằng 2.
- Khi sáu mẫu liên tiếp đều ở Mát, mạng đổi cả hành động ở Nóng, dù không vừa học thêm gì về Nóng.

Em hiểu tại sao cần giữ mục tiêu đứng yên và trộn dữ liệu. Tuy nhiên, sáu mẫu ở Mát cho thấy hậu quả của việc học liên tiếp trên một vùng dữ liệu. Mức tương quan giữa các mẫu và tác động của tương quan lên độ chính xác của trung bình — **không rút ra được từ trang chiếu** (`L08-2-12`, `L08-2-13`).

#### DQN — L08-3-01–L08-3-21

**Ý tưởng.** Tách việc thu dữ liệu khỏi việc học và dùng một bản sao của mạng để tạo mục tiêu trong một khoảng thời gian.

Em hiểu DQN có hai vòng.

**Vòng thu thập**

1. Mạng đang học chọn hành động.
2. Xe thực hiện hành động.
3. Lưu chuyển vừa xảy ra vào bộ nhớ. Nếu bộ nhớ đầy, thay mẫu cũ nhất.
4. Nếu lượt kết thúc hoặc hết thời gian, bắt đầu lượt mới.

**Vòng tối ưu**

1. Chờ bộ nhớ đủ mẫu và đến lượt cập nhật.
2. Chọn đều một số vị trí khác nhau trong bộ nhớ.
3. Dùng mạng mục tiêu tính nhãn cho từng mẫu.
4. Dùng mạng đang học tính dự đoán cho hành động đã thực hiện.
5. Gộp ảnh hưởng của các sai số trong lô để sửa mạng đang học.
6. Tăng bộ đếm cập nhật. Đủ một chu kỳ thì sao chép mạng đang học sang mạng mục tiêu.

Bộ nhớ cho xe cơ hội nhớ lại lần Quá nhiệt trong lúc học các chuyển ở Mát. Mạng mục tiêu cho phép dự đoán tiến gần nhãn mà nhãn chưa lập tức chạy theo.

Nếu bộ nhớ chỉ chứa một mẫu, mỗi lần lấy một mẫu, học ngay và đồng bộ ngay, em trở về Q-learning trực tuyến.

Kết quả Atari cho thấy bỏ một trong hai thành phần thường làm điểm giảm. Phản ví dụ hai trạng thái cho thấy dù từng lần học tiến gần nhãn, sau mỗi lần đồng bộ giá trị vẫn có thể tăng không chặn.

Những chỗ em chưa tự giải thích được:

- Tại sao mẫu được ghi từ trước lần đồng bộ vẫn thỏa giả thiết rằng mạng mục tiêu độc lập với phần tiếp nối của mẫu — **không rút ra được từ trang chiếu** (`L08-3-03`, `L08-3-04`, `L08-3-11`).
- Trộn mẫu có làm dữ liệu độc lập cùng phân phối hay không — **không rút ra được từ trang chiếu** (`L08-3-01`–`L08-3-04`).
- Vì sao cấu hình huấn luyện phải chờ một số mẫu và tại sao không cập nhật ở mọi bước môi trường — **không rút ra được từ trang chiếu** (`L08-3-09`, `L08-3-14`).

#### SGD, RMSProp và Adam — L08-4-01–L08-4-07

**Ý tưởng.** Điều chỉnh bước đi của từng tham số theo độ lớn gradient đã quan sát được.

- **SGD** lấy gradient hiện tại, nhân với bước học chung rồi đi ngược hướng gradient. Trong ví dụ, một tọa độ thay đổi lớn gấp mười lần tọa độ kia.
- **RMSProp** lưu trung bình trượt của bình phương gradient từng tọa độ, lấy căn rồi dùng nó để chia bước. Tọa độ có gradient lớn được giảm mức tác động.
- **Adam** lưu thêm trung bình trượt của chính gradient, hiệu chỉnh hai trung bình rồi dùng chúng để tính bước mới.

Trên cùng một lô, RMSProp và Adam cho hai tọa độ thay đổi cân đối hơn SGD. Cả ba vẫn học từ cùng dữ liệu và cùng mục tiêu, nên thay bộ tối ưu chưa loại được bộ ba bất ổn.

Vì sao Adam phải hiệu chỉnh độ chệch, vì sao cần thêm trung bình của gradient và hằng số cộng vào mẫu số dùng để làm gì — **không rút ra được từ trang chiếu** (`L08-4-01`–`L08-4-03`).

#### Chồng khung và tiền xử lý ảnh — L08-5-01–L08-5-06

**Ý tưởng.** Cho mạng nhìn một đoạn chuyển động thay vì chỉ nhìn vị trí hiện tại của vật.

Em hiểu trình tự như sau.

1. Chọn hành động và giữ hành động đó trong một số khung hình.
2. Lấy cực đại từng điểm ảnh của hai khung cuối.
3. Giữ độ sáng và thu nhỏ ảnh.
4. Bỏ khung cũ nhất, ghép khung mới vào cuối dãy.
5. Dùng dãy làm quan sát để chọn hành động và lưu chuyển vào bộ nhớ.

Một khung không phân biệt được bóng đang bay lên hay xuống. Nhiều khung có thứ tự cho phép phân biệt. Ảnh trung bình làm mất thứ tự nên không có tác dụng tương tự.

Em hiểu thêm rằng chồng khung chưa bảo đảm quan sát có tính Markov.

Tuy nhiên, lý do lấy cực đại hai khung, cách một dãy cụ thể được dịch đi sau một bước và kết quả của việc chạy tay thao tác chồng khung — **không rút ra được từ trang chiếu** (`L08-5-02`–`L08-5-04`).

#### Cắt phần thưởng — L08-5-03–L08-5-08

**Ý tưởng.** Khi huấn luyện, đưa thưởng dương về 1, thưởng âm về −1 và giữ nguyên thưởng bằng 0.

Em thay phần thưởng trước khi lưu vào bộ nhớ rồi chạy DQN như cũ. Việc này đưa phần thưởng của các trò về cùng thang, nhưng cũng làm mất khác biệt giữa những phần thưởng cùng dấu.

Trên xe đua, chậm và nhanh ở Mát trở nên ngang giá trị sau khi cắt. Chính sách luôn chậm cũng tối ưu trong bài toán mới, dù kém hơn khi tính bằng thưởng gốc.

Vì sao cần thao tác này ngay sau bài toán thiếu thông tin chuyển động và vì sao chính sách luôn chậm kém đúng \(3/2\) theo thưởng gốc — **không rút ra được từ trang chiếu** (`L08-5-03`–`L08-5-05`).

### 1.3. Các công thức chính, kể bằng lời

**Kích thước quan sát — L08-1-05.** Mỗi khung có 84 hàng và 84 cột. Ghép bốn khung được 28.224 số. Công thức tiếp theo đếm số cấu hình nếu mỗi số có hai khả năng. Giả thiết mỗi số chỉ có hai khả năng **không rút ra được từ trang chiếu** (`L08-1-05`).

**Giá trị tuyến tính và mạng có tầng ẩn — L08-1-06–L08-2-04.** Mạng tuyến tính nhân mức nóng với trọng số của từng hành động. Hiệu hai giá trị cùng dấu vì mức nóng luôn dương. Hai nơ-ron ẩn trong ví dụ tạo hai chỉ thị trạng thái để tầng ra chọn đúng nhóm trọng số. Hình cho thấy các giá trị tối ưu, nhưng cách đếm đủ tám tham số **không rút ra được từ trang chiếu** (`L08-2-02`).

**Mục tiêu, dự đoán và mất mát TD — L08-2-05–L08-2-07.**

- \(R_i\) là thưởng nhận ngay.
- \(\gamma\) giảm trọng số của giá trị tương lai.
- \(1-Z_i\) loại phần tương lai khi lượt kết thúc thực sự.
- Phép cực đại lấy giá trị hành động tốt nhất ở quan sát kế.
- \(q_i\) lấy đúng đầu ra ứng với hành động đã thực hiện.
- \(\delta_i\) đo mục tiêu cao hơn hoặc thấp hơn dự đoán bao nhiêu.
- \(L_B\) lấy một nửa trung bình bình phương các sai số. Trên chuyển đầu tiên, mục tiêu bằng 2, dự đoán bằng 0, mất mát bằng 2.
- Phép dừng gradient giữ nguyên giá trị mục tiêu nhưng ngăn việc sửa tham số qua nhánh tạo mục tiêu.

**Bước gradient — L08-2-06–L08-2-10.** Mỗi sai số cho biết cần nâng hay hạ dự đoán. Gradient cho biết thay đổi tham số nào và theo hướng nào. Lấy trung bình các đóng góp rồi nhân bước học. Chuyển đầu tiên chỉ thay đổi trọng số nhanh, từ 0 lên \(1/2\).

Vì sao ở Nóng hướng cập nhật có hệ số 2, còn ở Mát có hệ số 1, có thể suy từ hình mạng tuyến tính. Nhưng mối liên hệ trực tiếp với đặc trưng cặp đã học **không rút ra được từ trang chiếu** (`L08-2-04`, `L08-3-08`).

**Hai phép đo bất ổn — L08-2-11–L08-2-12.** Trong phép thử thứ nhất, mục tiêu và dự đoán chứa cùng trọng số nhanh nên khoảng cách giữ nguyên. Trong phép thử thứ hai, mỗi cập nhật đưa trọng số nhanh đến gần một giá trị cố định, còn lại ba phần tư khoảng cách trước đó. Đường cong vượt trọng số chậm sau sáu mẫu.

Nguồn gốc hệ số \(117/16\) và điều kiện để công thức còn dùng được đến mẫu thứ sáu **không rút ra được từ trang chiếu** (`L08-2-12`).

**Lô phát lại và kỳ vọng mục tiêu — L08-3-01–L08-3-04.** Bốn vị trí cho sáu cách chọn hai vị trí khác nhau. Mỗi cách có xác suất \(1/6\). Khi biết quan sát và hành động, công thức kỳ vọng lấy trung bình thưởng và giá trị kế theo động lực của môi trường. Em hiểu vì sao hành vi ghi mẫu không xuất hiện trong biểu thức ấy nếu các giả thiết thỏa.

Sự khác nhau giữa *cùng kỳ vọng* và *cùng giá trị mục tiêu trên từng mẫu* chưa rõ ở `L08-3-00`, `L08-6-01`.

**Mục tiêu DQN và hai bộ đếm — L08-3-05–L08-3-14.** Mạng mục tiêu cung cấp giá trị tương lai. Mạng trực tuyến cung cấp dự đoán hiện tại. Cờ kết thúc tắt giá trị tương lai, còn cờ cắt ngắn chỉ dừng lượt. Một bộ đếm theo bước môi trường, bộ còn lại theo số lần học. Sau hai lần học trong ví dụ, mạng mục tiêu được sao chép.

Em có thể lần ngược từ bảng để tính mục tiêu \(79/32\), nhưng phải tự nhớ mạng mục tiêu vừa nhận bộ tham số nào. Việc tính chính xác số lần đồng bộ khi phải chờ bộ nhớ đủ mẫu **không rút ra được từ trang chiếu** (`L08-3-11`, `L08-3-14`).

**Hệ số chu kỳ — L08-3-18–L08-3-20.** \(2\gamma\) cho biết nhãn cố định lớn gấp bao nhiêu lần trọng số đầu chu kỳ. Lũy thừa của \(1-\alpha\) biểu thị phần khoảng cách chưa khớp sau nhiều lần học. Hiệu hai phần tạo hệ số nhân trọng số qua một chu kỳ. Với dữ liệu trên trang, hệ số \(39/32\) lớn hơn 1 nên trọng số vẫn tăng.

**Bộ tối ưu — L08-4-01–L08-4-03.** \(g\) là gradient hiện tại. \(\nu\) tích lũy bình phương gradient. Căn của nó tạo thang chia cho từng tọa độ. Adam dùng thêm \(m\) để tích lũy gradient có dấu. Dấu mũ biểu thị đã hiệu chỉnh. Bước đầu của Adam đổi hai tọa độ cùng độ lớn \(1/4\).

Ý nghĩa chính xác của \(\rho,\beta_1,\beta_2,\epsilon_{\mathrm{opt}}\) và nguyên nhân của các mẫu số hiệu chỉnh **không rút ra được từ trang chiếu** (`L08-4-01`, `L08-4-02`).

**Chồng khung và giá trị sau cắt thưởng — L08-5-02–L08-5-08.** \(\varphi_t\) là dãy khung theo thời gian, từ khung cũ nhất còn giữ đến khung hiện tại. Khi thử giá trị 2 ở cả Mát và Nóng, các hành động không kết thúc đều cho thưởng 1 cộng với một nửa của 2. Hành động gây Quá nhiệt chỉ cho −1.

Tại sao có thể chọn thử \(v=(2;2)\), vì sao xuất hiện các xác suất \(1/2\) từng bị che và làm sao xác nhận đây là nghiệm tối ưu — **không rút ra được từ trang chiếu** (`L08-1-06`, `L08-5-04`).

---

## 2. Nhận xét tổng thể về mạch truyện

**Khung chung tốt, nên giữ thứ tự nội dung hiện tại.** Phần mạnh nhất là cách dùng lại xe đua để đi từ giới hạn biểu diễn, qua hai hiện tượng bất ổn, tới hai cơ chế của DQN. Đặc biệt, cặp `L08-2-11` và `L08-3-06` có thể trở thành hình ảnh sinh viên nhớ lâu nhất của cả bài.

Ba vấn đề lớn cần sửa trước khi dựng trang chiếu là:

1. **Mở đầu chưa làm rõ hai bài toán khác nhau của mạng Q:** biểu diễn được chính sách tốt và học được chính sách ấy một cách ổn định.
2. **Phần DQN chưa thể hiện đủ giới hạn của phép phát lại và ý nghĩa của ổn định thực nghiệm.**
3. **Mạch tiền xử lý đặt câu hỏi về chồng khung nhưng lại chạy tay một phép khác là cắt thưởng.**

Tôi kiểm được 72 mã trang khác nhau, sáu mạch, tổng thời lượng dự kiến 120 phút. Trung vị tính lại từ bảng số đếm của storyboard là 35 âm tiết. Các đề xuất dưới đây giữ trần 72 trang. Mật độ sau khi dựng hình và sắp chữ thực tế vẫn cần được kiểm lại.

### 2.1. Câu hỏi trung tâm

**L08-1-10, L08-6-03 — Ý đồ của mạch; Mạch dẫn dắt.**

Câu hỏi hiện tại có đúng đối tượng, phương tiện và mục đích. Điểm yếu nằm ở cụm “để việc học ổn định”. Sinh viên dễ hiểu rằng cuối bài sẽ có một thuật toán giải quyết xong vấn đề hội tụ.

Có thể sửa đồng thời câu hỏi ở hai trang thành:

> **Câu hỏi:** Khi quan sát quá lớn để chọn trước đặc trưng, làm thế nào để học giá trị hành động bằng mạng nơ-ron và giảm nguy cơ bất ổn?

Câu hỏi này phù hợp với cả kết quả thực nghiệm lẫn phản ví dụ cuối mạch 3.

Giữ `L08-1-10` đúng một hộp câu hỏi theo NT11. Không cần đưa câu trả lời lên trang đó.

### 2.2. Câu hỏi và đầu ra của từng mạch

Dưới đây là các câu hỏi dẫn dắt nên dùng khi viết lại storyboard. Chúng giúp kiểm tra chức năng của từng mạch, không cần thêm sáu trang câu hỏi.

#### Mạch 1 — Vì sao cần mạng Q?

**L08-1-01–L08-1-10 — Ý đồ của mạch; Mạch dẫn dắt.**

Đầu ra cần đạt là sinh viên phân biệt được ba giới hạn.

- Bảng không khả thi khi số quan sát quá lớn.
- Đặc trưng chọn trước có thể giới hạn chính sách biểu diễn được.
- Chuyển sang mạng phi tuyến vẫn còn bộ ba bất ổn.

Hai giới hạn đầu đã có bằng chứng. Giới hạn thứ ba đến `L08-3-17` mới xuất hiện trên mặt trang. Vì vậy, vấn đề ổn định xuất hiện ở câu hỏi trung tâm trước khi sinh viên biết vì sao phải lo.

**Cách sửa.** Ở `L08-1-02`, giữ một dòng nhắc lại cập nhật bán gradient, đưa việc giải thích các thành phần sang `L08-2-05`. Dùng phần chữ tiết kiệm được để nhắc lại:

> **Nhắc lại:** Xấp xỉ hàm, bootstrap và học khác chính sách có thể gây phân kỳ. Dùng mạng phi tuyến vẫn còn cả ba.

Chỉ nhắc tên và kết quả đã học, không định nghĩa lại.

#### Mạch 2 — Có thể học mạng Q ngay từ từng chuyển không?

**L08-2-00–L08-2-15 — Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Mạch có đầu ra tốt nhất về mặt kể chuyện. Sinh viên được chạy một thuật toán có vẻ tự nhiên, rồi tự thấy nó có vấn đề.

Đầu ra quan trọng nhất ở `L08-2-13` nên là hai yêu cầu thiết kế cho thuật toán kế tiếp:

- Giữ mục tiêu của cùng một mẫu cố định trong một khoảng thời gian.
- Giảm việc học liên tiếp trên các chuyển gần nhau.

Hiện tượng quan sát được và nguyên nhân cần được tách rõ hơn. Sáu chuyển ở Mát gây thay đổi ở Nóng nhờ **tham số dùng chung**. Sự liền nhau của dữ liệu khiến những cập nhật cùng loại liên tục tích lũy. Hai điều này phối hợp với nhau.

#### Mạch 3 — DQN thay đổi hai việc gì và bảo đảm được đến đâu?

**L08-3-00–L08-3-21 — Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Đây là mạch chính, được dành 42 phút là hợp lý. Các đầu ra cần được phân biệt:

- Chạy được DQN với hai bộ đếm.
- Giải thích được điều kiện dùng lại mẫu cũ.
- Hiểu lợi ích thực nghiệm của hai thành phần.
- Biết vì sao vẫn không có bảo đảm hội tụ tổng quát.

Điểm cần sửa là dòng khóa `L08-3-00` hiện viết “mạng mục tiêu chỉ làm phân kỳ chậm lại”. Kết luận đó vượt phạm vi phản ví dụ.

Nên thay bằng:

> Trên phản ví dụ hai trạng thái, mạng mục tiêu vẫn không ngăn được phân kỳ.

Tương tự, thay “mẫu cũ cho cùng mục tiêu một bước” bằng “điều kiện để mục tiêu một bước có cùng kỳ vọng”.

#### Mạch 4 — Nếu các tọa độ gradient khác thang, nên cập nhật thế nào?

**L08-4-00–L08-4-07 — Hiểu trực quan thuật toán; Mạch dẫn dắt.**

Câu hỏi này hợp lý sau DQN vì sinh viên vừa thấy thuật toán sử dụng một bước học chung. Ví dụ gradient lệch mười lần và hình ba mũi tên cho một kết quả dễ quan sát.

Đầu ra nên là sinh viên giải thích được:

- SGD giữ một hệ số bước chung.
- RMSProp điều chỉnh theo thang của từng tọa độ.
- Adam dùng thêm lịch sử hướng đi và hiệu chỉnh độ chệch.
- Các thay đổi ấy không loại bộ ba bất ổn.

Hiện mục thứ ba chủ yếu được trình bày bằng listing. Đây là nơi cần bổ sung trực giác nhất.

#### Mạch 5 — Mạng đang thiếu thông tin gì và tiền xử lý thay đổi điều gì?

**L08-5-00–L08-5-08 — Mạch dẫn dắt; Hiểu trực quan thuật toán.**

Mạch này thực tế có hai câu hỏi con.

- Một ảnh thiếu hướng chuyển động thì phải thay đổi quan sát thế nào?
- Khi thưởng giữa các trò khác thang, có thể chuẩn hóa thưởng với cái giá nào?

Câu hỏi thứ nhất được mở bằng một hình rõ. Câu hỏi thứ hai chưa có tình huống phát sinh trên mặt trang. Sinh viên vừa hiểu về chuyển động của bóng đã phải chuyển sang tính giá trị chính sách xe đua sau khi cắt thưởng.

Cần tách hai đóng góp trong lời kể và hình minh họa, vẫn giữ chúng trong cùng mạch.

#### Mạch 6 — Sau tất cả những thay đổi ấy, DQN giải quyết được đến đâu?

**L08-6-00–L08-6-06 — Ý đồ của mạch; Mạch dẫn dắt.**

Mạch có đủ thành phần về hình thức. Chất lượng tổng hợp còn thấp hơn chất lượng phần chạy tay.

Sinh viên cần rời lớp với ba kết luận:

- Mạng Q mở rộng khả năng biểu diễn.
- Phát lại và mạng mục tiêu giải quyết hai khó khăn cụ thể trong quá trình học.
- Bộ tối ưu và tiền xử lý giải quyết những khó khăn khác, trong khi bảo đảm hội tụ tổng quát vẫn còn thiếu.

Dòng khóa `L08-6-00` hiện thiên về danh mục nội dung như “bài tập về nhà và tài liệu”. Nên thay bằng kiến thức thu được, chẳng hạn “điều kiện dùng mẫu cũ”, “phạm vi ổn định của DQN”, “giới hạn của tiền xử lý”.

### 2.3. Liên kết giữa các mạch

**L08-1-07 → L08-2-02 — Mạch dẫn dắt.** Liên kết khá tốt. Nên dùng lại chính bảng hai hành động ở `L08-1-06`, đánh dấu hành động tham lam bằng cùng một cách ở `L08-2-02`. Sinh viên nhìn thấy ngay tầng ẩn đã làm được điều mà mô hình cũ không làm được.

**L08-2-13 → L08-3-01 — Trực quan hóa; Mạch dẫn dắt.** Đây là liên kết mạnh nhất. Tuy nhiên, thứ tự hai hàng đang ngược với thứ tự trình bày hai cơ chế của DQN. Đổi hàng mẫu liền nhau lên trước, mục tiêu di động xuống sau. Giữ cùng màu và cùng biểu tượng khi chuyển sang `L08-3-01`, `L08-3-05`.

**L08-3-21 → L08-4-01 — Mạch dẫn dắt.** Mạch 3 kết thúc bằng phân kỳ, mạch 4 bắt đầu bằng chênh lệch gradient. Sinh viên có thể nghĩ Adam được đưa vào để chữa phân kỳ. Mở `L08-4-01` bằng câu:

> DQN vừa dùng cùng một bước học cho mọi tham số.

Sau đó mới hiện lô có hai tọa độ gradient lệch mười lần.

**L08-4-05 → L08-5-01 — Mạch dẫn dắt.** Đây là chuyển đoạn cần cải thiện. Bộ tối ưu không sinh ra vấn đề thiếu thông tin ảnh. Mạch 5 quay lại một giả thiết của mạch 3. Có thể thay câu đầu `L08-5-01` bằng:

> Đổi bước học vẫn không giúp mạng nhìn thấy hướng bay trong một ảnh.

Tiếp đó, dùng hình nối về giả thiết Markov ở `L08-3-03`.

**L08-5-05 → L08-6-02 — Ý đồ của mạch.** Sơ đồ neo nên chỉ rõ bộ tối ưu thay đổi **cách cập nhật**, chồng khung thay đổi **quan sát**, cắt thưởng thay đổi **tín hiệu học**. Tránh để sinh viên hiểu đây là ba phiên bản thuật toán thay thế tuần tự cho nhau.

---

## 3. Kiểm tra trình tự mười bước NT-RL-14

Các sai lệch trình tự dưới đây được tính vào **Mạch dẫn dắt**.

### Bước 1. Bài toán — Đạt một phần

**L08-1-05, L08-1-08.** Trang đầu cho thấy bảng quá lớn, nhưng yêu cầu học giá trị hành động từ quan sát lớn đến sau ví dụ mới được phát biểu đầy đủ.

Thứ tự mã trang vượt được phép kiểm lần xuất hiện đầu tiên. Về mặt nhận thức, sinh viên vẫn phải đoán xe đua đang minh họa bài toán nào.

**Sửa:** đưa yêu cầu học giá trị hành động vào câu cuối `L08-1-05`. Giữ `L08-1-08` làm trang chính xác hóa giả thiết sau ví dụ.

### Bước 2. Ví dụ chung — Đạt một phần

**L08-1-06.** Đủ ba trạng thái, hai hành động, quan sát mức nóng, hệ số chiết khấu, lượt dữ liệu và kết quả Bài 07. Thiếu bước học \(1/4\) và lời xác nhận rằng đây là mạng không tầng ẩn dùng trong mọi lượt chạy tay.

**Sửa:** thay dòng mốc Bài 07 bằng một khối hiển thị ngắn:

\[
\mathbf q_\theta(o)=o(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}}),
\qquad \gamma=\tfrac12,\quad\alpha=\tfrac14.
\]

Đưa kết quả \( (5/8;-5) \) thành dòng cuối bảng lượt 1 hoặc nhãn kết quả bên dưới. Giữ nguyên mạng này trong các lượt chạy tay.

### Bước 3. Ứng dụng thực tế có nguồn — Đạt một phần

**L08-1-09.** Có ứng dụng Atari, nhưng mặt trang không có tác giả và năm. Tài liệu tham khảo cuối bài chưa giúp sinh viên xác định ngay nguồn của từng hàng.

**Sửa:** ưu tiên một hàng về DQN trên Atari, ghi “Mnih và cộng sự (2015)” ngay trong hàng. Có thể bỏ hàng TD-Gammon để dành chỗ giải thích đầu vào điểm ảnh và việc dùng chung kiến trúc cho nhiều trò.

### Bước 4. Tính chất của bài toán — Đạt một phần

**L08-2-01–L08-2-07, L08-2-11–L08-2-13.** Các trang đầu chủ yếu định nghĩa công cụ và mất mát. Hai tính chất thực sự dẫn tới DQN được phát hiện sau cách làm thô, đúng với ý đồ riêng của bài này.

Không cần chuyển hai phép thử lên trước cách làm thô. Cần sửa cách phát biểu `L08-2-12` để có bằng chứng định lượng về tính liền nhau của dữ liệu, ngoài hậu quả của tham số chung.

Ở `storyboard-chung.md`, mục 1.5, sửa dẫn chiếu giới hạn của đặc trưng mức nóng từ `L08-2-08` về `L08-1-07`.

### Bước 5. Ý tưởng và một cập nhật tính tay — Đạt

**L08-2-08, L08-3-08.** Cả hai thuật toán đều có một cập nhật trước listing. Lô hai mẫu của DQN cho kết quả \( (1/4;1/4) \), đúng và dễ đối chiếu với cách làm trực tuyến.

Nên giữ phần này nguyên vị trí.

### Bước 6. Listing và chạy tay hiện dần — Đạt với DQN

**L08-2-09–L08-2-10, L08-3-09–L08-3-11.** Listing có thủ tục con, dòng thay đổi, lượt chạy tay ngay sau listing, không bị chen bởi trang chứng minh hay cài đặt.

Tôi tính lại các cập nhật với đúng lô đã cho. Hai kết quả cuối đều đúng:

- Q-learning trực tuyến ở `L08-2-10` cho \((5/8;-5)\).
- DQN ở `L08-3-11` cho \((3/8;-129/64)\).

Điểm cần cải thiện là cách biểu diễn mạng mục tiêu trong bảng, trình bày ở mục 4.3 dưới đây.

### Bước 7. Cài đặt — Đạt một phần

**L08-3-13–L08-3-14.** Vị trí đúng, không có đoạn mã cài đặt dài. Tuy nhiên, việc ghép `torch.no_grad()` và `gather` vào cùng hàng “dừng gradient ở mục tiêu” dễ khiến sinh viên hiểu sai chức năng.

**Sửa:** dùng bốn hàng thao tác có mục đích rõ ràng:

- Chỉ cờ kết thúc mới tắt bootstrap.
- Lưu quan sát kế trước khi đặt lại môi trường.
- Mạng mục tiêu không nhận gradient.
- Chỉ đầu ra của hành động đã làm nhận gradient.

Điều kiện đủ bộ nhớ đã có trong listing `L08-3-09`.

### Bước 8. Đánh giá — Chưa đủ

**L08-3-15–L08-3-19.** Có chi phí, thực nghiệm, phép thử loại bỏ, bộ ba bất ổn và phản ví dụ hội tụ. Đây là một phần đánh giá có giá trị.

Còn thiếu hai nội dung:

- Phân biệt điểm bất động của phép cập nhật trên phản ví dụ với khả năng tiến tới điểm đó.
- Phân tích định tính độ chệch–phương sai của việc phát lại và giữ mạng mục tiêu.

**Sửa:** ở `L08-3-19`, thay một phần bảng số bằng nhận xét rằng \(w=0\) là điểm bất động nhưng các giá trị khởi đầu khác 0 đi xa điểm này khi hệ số chu kỳ lớn hơn 1. Ở `L08-3-17`, trình bày thêm đánh đổi giữa giảm sự liền nhau của dữ liệu và sử dụng giá trị mục tiêu đã cũ.

Không đặt ra yêu cầu chứng minh hội tụ tổng quát cho DQN.

### Bước 9. Cải tiến — Mạch 4 đạt, mạch 5 thiếu một mắt xích

**L08-4-01–L08-4-05.** Có giới hạn bằng số, ý tưởng, dòng thay đổi, chạy tay trên cùng lô và đánh giá. Vòng rút gọn đúng cấu trúc.

**L08-5-01–L08-5-05.** Ý tưởng chính là chồng khung. Listing thực hiện chồng khung và cắt thưởng. Trang chạy tay chỉ tính cắt thưởng. Sinh viên chưa được chạy thao tác vừa học.

Đây là sai lệch trình tự quan trọng nhất của bài.

**Sửa:** dùng chính phần trống bên phải listing `L08-5-03` để hiện dần một lần dịch dãy khung ngay sau khi trình bày dòng thay đổi. Giữ `L08-5-04` cho phép cắt thưởng trên xe đua. Không cần thêm trang.

### Bước 10. Câu hỏi và bài tập — Đạt về vị trí, còn thiếu về đối chiếu nguồn

**L08-1-07, L08-2-14–L08-2-15, L08-3-20–L08-3-21, L08-4-06–L08-4-07, L08-5-06–L08-5-08.**

Mỗi mạch nội dung có câu hỏi nhanh. Bài tổng hợp có trang “Lời giải:” và nằm đúng cuối mạch nội dung cuối. Vị trí này nên giữ.

Có hai điểm cần xử lý:

- Các đề `L08-2-15`, `L08-3-21`, `L08-4-07` lấy từ ghi chú, trong khi luật yêu cầu đề của tệp bài tập. `L08-6-05` cũng phân biệt hai nguồn. Cần đồng bộ những đề được chọn với `exercises.md`. Tệp đó không có trong bộ tài liệu được gửi nên tôi chưa xác minh được tình trạng thực tế.
- `L08-5-07` chuyển từ cập nhật có cắt thưởng sang hệ số chu kỳ khá đột ngột. Có thể viết ý cuối thành một yêu cầu kiểm tra giới hạn của kết luận vừa tính được, chẳng hạn “Bước cập nhật ngắn hơn có đủ để ngăn phân kỳ trên mảnh hai trạng thái không?”.

### Bố cục mạch theo NT-RL-14

**`storyboard-chung.md`, mục 1.10 và 2 — Mạch dẫn dắt.** Kế hoạch khai báo hai mạch `chinh` và hai mạch `cai-tien` cho một bài toán. Luật chung quy định một mạch tính chất và thuật toán chính, tiếp theo một mạch cải tiến.

Có thể giữ sáu phần kể chuyện hiện tại nhưng tổ chức lại thành bốn mạch chính thức:

- Mở đầu.
- Mạng Q, cách làm trực tuyến và DQN.
- Hai cải tiến của DQN.
- Tổng kết.

Các trang `L08-3-00`, `L08-5-00` khi đó có thể chuyển thành trang nội dung so sánh hoặc chuyển ý trong mạch lớn, dùng chính hai vị trí ấy để giải quyết các thiếu hụt về điều kiện phát lại và chạy tay chồng khung. Không tăng số trang.

---

## 4. Những chỉnh sửa có tác động lớn nhất tới khả năng tự học

### 4.1. Làm rõ mạng nào để biểu diễn, mạng nào để chạy tay

**L08-1-06–L08-1-07, L08-2-01–L08-2-04 — Ý đồ của mạch; Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Đây là điểm cần giải quyết trước khi dựng hình. Sinh viên vừa thấy mạng hai nơ-ron biểu diễn đúng \(q_*\), sau đó lại chạy tay nhiều trang bằng mạng không đạt được chính sách tối ưu. Nếu không giải thích, họ có thể nghĩ DQN sẽ sửa được giới hạn biểu diễn của mạng tuyến tính.

**Hình đề xuất cho L08-2-04.** Thay ba khung lồng nhau hiện tại bằng hai phần đặt cạnh nhau.

- Bên trái là mạng có hai nơ-ron ẩn của `L08-2-02`. Dưới mạng ghi kết quả “Mát chọn nhanh”, “Nóng chọn chậm”.
- Bên phải là một đầu vào mức nóng nối trực tiếp với hai đầu ra. Ghi hai trọng số theo thứ tự chậm, nhanh. Bên dưới ghi “Dùng để chạy tay”.
- Đường nối hai phần ghi “Bỏ tầng ẩn”. Một nhãn nhỏ chỉ trường hợp đầu vào chỉ thị cho bảng Q.

Câu kết trên mặt trang:

> Các lượt chạy tay dùng mạng không tầng ẩn để đối chiếu với Q-learning bán gradient tuyến tính của Bài 07.

Ở `L08-2-06`, sửa câu trường hợp riêng thành:

> Q-learning bán gradient tuyến tính là trường hợp riêng với mạng không tầng ẩn và lô một mẫu.

Ở `L08-1-07`, cần nói rõ điều kiện xử lý hòa. Khi hai trọng số bằng nhau, cả hai hành động đều đạt cực đại ở mỗi trạng thái. Kết luận “chỉ luôn chậm hoặc luôn nhanh” cần giả thiết hai trọng số khác nhau hoặc quy tắc phá hòa cố định giống nhau ở mọi trạng thái.

### 4.2. Biến hai nguồn bất ổn thành hai thí nghiệm đối chiếu

**L08-2-10–L08-2-13, L08-3-01–L08-3-06 — Trực quan hóa; Cân bằng trực giác–chứng minh.**

Nên thiết kế hai cặp hình có cùng bố cục trước và sau khi thêm cơ chế DQN.

**Cặp thứ nhất — L08-2-11 và L08-3-06.**

Dùng ba cột trên cùng trục giá trị, cùng màu và cùng thời điểm đo trước cập nhật.

- Khi dùng chung mạng, dự đoán lần lượt là \(0,1/2,1\). Mục tiêu là \(2,5/2,3\). Ba đoạn nối đều dài 2.
- Khi giữ mạng mục tiêu, dự đoán lần lượt là \(0,1/2,7/8\). Mục tiêu đều bằng 2. Ba đoạn nối có độ dài \(2,3/2,9/8\).

Mỗi lần bấm hiện thêm một cột. Sinh viên nhìn thấy sự khác nhau giữa dừng gradient trong một cập nhật và giữ nguyên tham số mục tiêu qua nhiều cập nhật.

**Cặp thứ hai — L08-2-12 và L08-3-02.**

Giữ đồ thị sáu mẫu ở Mát. Thêm một dải nhỏ thể hiện giá trị ở Nóng đi qua ngưỡng chọn nhanh. Sang `L08-3-02`, dùng hai bộ nhớ giống hệt nhau, tô mẫu Quá nhiệt bằng cùng màu với cạnh gây thưởng −10 ở `L08-1-06`.

Đặc biệt, ở `L08-3-01` có thể khoanh ba cặp liền nhau trong sáu lô có thể rút:

\[
\Pr(\text{hai vị trí liền nhau})=\frac36=\frac12.
\]

So với quy tắc luôn lấy hai mẫu gần nhất, xác suất này giảm từ 1 xuống \(1/2\). Đây là phép đo trực quan về **sự liền nhau**, không được gọi là hệ số tương quan thống kê.

Câu kết nên là:

> Rút đều giảm khả năng lấy các mẫu liền nhau. Dữ liệu vẫn có thể phụ thuộc nhau.

### 4.3. Cho sinh viên nhìn thấy bản sao của mạng khi chạy DQN

**L08-3-05, L08-3-08–L08-3-11 — Hiểu trực quan thuật toán; Trực quan hóa; Từ lý thuyết đến thuật toán.**

Hình hai vòng ở `L08-3-08` rất đáng giữ. Tuy nhiên, điều quan trọng nhất của hình biến mất khỏi bảng chạy tay. Bảng có \(\theta\) và bộ đếm nhưng không ghi giá trị \(\theta^-\).

Thay cột dung lượng bộ nhớ ở `L08-3-11` bằng cột **mạng mục tiêu trước cập nhật**. Dung lượng 1, 2, 3, 4 vốn đã có thể đọc từ số bước trong lượt này.

Khi hiện hàng thứ ba, làm nổi bật mũi tên sao chép từ \((3/8;15/32)\) sang cột mạng mục tiêu của hàng kế. Khi hiện hàng thứ tư, cho xuất hiện phép tính:

\[
y(\tau_0)=2+\tfrac12\max\left(\tfrac34,\tfrac{15}{16}\right)
=\tfrac{79}{32}.
\]

Nhờ đó, sinh viên tự trả lời được tại sao cùng chuyển đầu tiên từng có mục tiêu 2, bây giờ lại có mục tiêu khác.

Ở cuối bảng, thay lời nhận xét hiện tại bằng:

> Hai cách học cùng chọn chậm ở cả hai trạng thái. Trong DQN, mẫu Quá nhiệt chỉ chiếm nửa lô.

Đây là thời điểm tốt để khép lại vấn đề biểu diễn từ mạch 1.

### 4.4. Đưa giới hạn của mệnh đề về mẫu cũ lên mặt trang

**L08-3-00, L08-3-03–L08-3-04, L08-6-01, L08-6-03 — Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Đây là thiếu hụt lý thuyết đáng chú ý nhất.

Theo `ghi-chu.md`, §3.1, mạng mục tiêu có thể đã học trên chính mẫu được rút lại. Điều kiện độc lập với phần tiếp nối của mẫu không tự động đúng cho mọi phần tử của bộ nhớ.

**Hình đề xuất cho L08-3-04.** Một trục thời gian, một vạch đồng bộ và hai mẫu nằm hai phía vạch.

- Mẫu cũ bên trái có mũi tên nét đứt đi vào quá trình học tạo ra bản sao hiện tại.
- Mẫu mới bên phải được thu khi bản sao đã cố định.
- Hai nhãn ngắn “Có thể phụ thuộc” và “Đã cố định trước”.

Thay bớt lời chứng minh trùng công thức ở `L08-3-03` để có chỗ cho câu:

> Với mẫu thu trước lần đồng bộ gần nhất, điều kiện độc lập có thể không còn đúng.

Đồng thời, `L08-3-02` cần ghi rõ mẫu Quá nhiệt ở đầu bộ nhớ được thu từ trước lượt 1. Nếu thiếu chú thích này, sinh viên sẽ nghĩ thứ tự bộ nhớ ở `L08-3-01` vừa bị đổi tùy ý.

### 4.5. Hoàn thiện đánh giá DQN

**L08-3-14–L08-3-19 — Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Có bốn điều chỉnh cần thiết.

**Thứ nhất, số bước tối ưu.** `L08-3-14` dùng dấu bằng cho \(T/F\). Theo chính điều kiện listing ở `L08-3-09`, phải chờ 50.000 mẫu. Với bước đầu đủ điều kiện được tính luôn, số cập nhật thực tế là 12.487.501, tương ứng 1.248 lần đồng bộ sau khởi tạo.

Giữ các số tròn của ghi chú nhưng dùng “khoảng 12,5 triệu lần tối ưu” và “khoảng 1.250 lần đồng bộ”. Mỗi mẫu được dùng trung bình tám lần là kết quả khi bộ nhớ đã đầy và xét giai đoạn ổn định.

**Thứ hai, điều kiện thí nghiệm Atari.** `L08-3-15` và `L08-3-16` cần ghi nguồn trực tiếp và phân biệt hai thí nghiệm.

- Kết quả 43/49 trò thuộc thí nghiệm chính, xem [Mnih và cộng sự, 2015, Extended Data Table 2](https://web.stanford.edu/class/psych209/Readings/MnihEtAlHassibis15NatureControlDeepRL.pdf#page=11).
- Phép thử loại bỏ dùng năm trò, 10 triệu khung huấn luyện, ba mức bước học. Cứ 250.000 khung huấn luyện, mỗi tác tử được kiểm định trong 135.000 khung. Số báo cáo là điểm lượt trung bình cao nhất qua các lần kiểm định, với lượt kiểm định không bị cắt ở năm phút. Xem [Extended Data Table 3](https://web.stanford.edu/class/psych209/Readings/MnihEtAlHassibis15NatureControlDeepRL.pdf#page=12).

`L08-3-16` đã đúng về loại điểm báo cáo. Nên dùng tiêu đề và chú thích nguồn để chứa điều kiện, rút bớt câu diễn giải bằng cách tô các ô cần so sánh. Giữ nhận xét ngoại lệ Seaquest và không suy ra độ phân tán từ bảng này.

**Thứ ba, chệch–phương sai.** `L08-3-17` có thể rút phần nhắc lại bộ ba vì đã chuyển một lần xuất hiện về mở đầu. Dùng phần còn lại cho hai nhận xét:

- Mẫu tương quan làm giảm lợi ích giảm phương sai của việc lấy trung bình.
- Mạng mục tiêu giữ nhãn ổn định trong chu kỳ nhưng có thể sử dụng giá trị đã cũ.

**Thứ tư, giới hạn của phản ví dụ.** `L08-3-18–L08-3-19` nên ghi ngắn gọn rằng chỉ chuyển từ trạng thái thứ nhất sang trạng thái thứ hai được cập nhật và phần thưởng bằng 0. Đây là giả thiết thiết yếu để hiểu hệ số chu kỳ.

### 4.6. Làm cho Adam trở thành một ý tưởng có thể kể lại

**L08-4-01–L08-4-06 — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

`L08-4-01` hiện giới thiệu cùng lúc gradient mới, SGD, RMSProp, trung bình trượt, hệ số lưu và hằng ổn định số. Trang khó dù số âm tiết chưa vượt trần.

Có thể phân vai lại các trang hiện có.

- `L08-4-01` tập trung vào giới hạn của SGD và cách RMSProp tạo thang riêng cho từng tọa độ. Ghi rõ \(\nu\) ban đầu bằng 0 và phép tính tay bỏ qua hằng ổn định số.
- `L08-4-02` dùng câu đầu để giải thích Adam giữ thêm trung bình có dấu. Thay dòng “Hiệu chỉnh độ chệch: dòng 3” bằng câu “Khởi tạo bằng 0 kéo các trung bình đầu tiên về 0.”
- `L08-4-03` giữ hình ba mũi tên, cho xuất hiện lần lượt theo bảng.
- `L08-4-04` giải thích vai trò hằng mẫu số và hệ số lưu thay cho dòng tên hàm Python cuối trang.

Ở `L08-4-05`, công thức \(\delta=w/2\) thuộc phản ví dụ dùng tham số hiện hành ở cả hai vế. Cần ghi rõ đang xét trường hợp đồng bộ mỗi bước. Với mạng mục tiêu giữ cố định nhiều bước, sai số phải phụ thuộc cả \(w^-\) và \(w\).

Ở `L08-4-06`, đáp án bất biến khi nhân gradient với hằng dương cần giữ điều kiện bỏ qua \(\epsilon_{\mathrm{opt}}\).

### 4.7. Chạy tay đúng cải tiến chồng khung

**L08-5-01–L08-5-05 — Mạch dẫn dắt; Trực quan hóa; Từ lý thuyết đến thuật toán.**

Đề xuất dùng hình minh họa sẵn ở mạch 5 để thực hiện đúng một lần cập nhật quan sát.

**Hình dự kiến cho L08-5-03.**

- Dãy trên gồm bốn ô ảnh. Quả bóng lần lượt ở hàng 2, 3, 4, 5 của cùng một cột.
- Khi bấm, xuất hiện khung mới với bóng ở hàng 6.
- Khung hàng 2 mờ đi. Ba khung còn lại dịch trái. Khung mới vào cuối dãy.
- Dãy dưới hiện các vị trí 3, 4, 5, 6.
- Một mũi tên dẫn từ dãy mới đến ô quan sát kế trong bộ nhớ.

Đây là một hình kết quả của thao tác tiền xử lý trên tình huống Atari đã có trong bài, không tạo thêm ví dụ điều khiển tính tay đầy đủ.

Để có chỗ, chuyển dòng kích thước tensor từ cuối `L08-5-03` sang phần hình hoặc bỏ khỏi mặt trang này. Có thể gắn chú thích ngắn “giữ vật nhấp nháy” vào phép cực đại hai khung.

**L08-5-04.** Trước khi tính cắt thưởng, cần nêu nguyên nhân:

> Điểm thưởng giữa các trò Atari khác thang nên khó dùng chung một bước học.

Phép tính sau cắt có thể giản lược đáng kể. Vì cả hai trạng thái chưa kết thúc đều đang được thử với giá trị 2, mọi phân phối chuyển giữa chúng đều cho kỳ vọng 2. Không cần bất ngờ đưa trở lại xác suất từng bị che ở `L08-1-06`.

Thay biểu thức dài bằng:

\[
1+\tfrac12\cdot2=2,\qquad
q(\mathrm N,\mathrm{nh})=-1.
\]

Sau bảng, kết luận rằng cực đại ở cả hai trạng thái đều bằng giá trị thử, nên phương trình Bellman tối ưu được thỏa mãn.

**L08-5-05.** Giải thích kết quả \(3/2\) bằng một dòng thay số:

\[
v_*(\mathrm M)-v_{\text{luôn chậm}}(\mathrm M)
=\tfrac72-\frac{1}{1-\tfrac12}
=\tfrac32.
\]

Cần phân biệt hiệu giá trị của hai hành động tại Mát trước khi cắt là \(3/4\) với thiệt hại của cả chính sách luôn chậm theo thưởng gốc là \(3/2\).

---

## 5. Kiểm tra khung khái niệm, thuật ngữ và quy cách

### 5.1. Định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**L08-2-01–L08-2-04 — Hiểu trực quan thuật toán.** Định nghĩa mạng Q trên mặt trang chặt hơn định nghĩa của ghi chú. Sửa thuộc tính thứ hai thành “cho một giá trị với mỗi hành động”. Việc trả toàn bộ vector trong một lần tính là kiến trúc dùng trong bài. Khi đó mạng nhận cặp là ví dụ hợp lệ và mạng giá trị trạng thái là phi ví dụ vi phạm đúng thuộc tính này. Bảng khung khái niệm mục 9 của storyboard cũng cần bỏ mạng nhận cặp khỏi cột phi ví dụ.

**L08-2-05–L08-2-07 — Mạch dẫn dắt.** Ví dụ gradient đầy đủ là phi ví dụ tốt vì chỉ thay đổi việc lấy đạo hàm qua mục tiêu. Có thể trình bày hình đối chiếu trước khi kết luận hệ quả bán gradient, hoặc hiện phần hệ quả sau khi sinh viên đã thấy hai hướng khác nhau.

**L08-3-01–L08-3-04 — Hiểu trực quan thuật toán.** Phi ví dụ đúng phải là **quy tắc luôn lấy hai mẫu mới nhất**. Một lô tình cờ gồm hai mẫu mới nhất hoàn toàn có thể được rút đều. Câu hiện tại ở `L08-3-02` dễ đánh đồng kết quả rút với quy tắc rút.

**L08-3-05–L08-3-07 — Hiểu trực quan thuật toán.** Mạng khác kiến trúc là phi ví dụ có thể vi phạm đồng thời điều kiện kiến trúc và khả năng sao chép. Nên dùng một bản sao cùng kiến trúc nhưng bị cập nhật bằng gradient ở giữa chu kỳ. Nó vi phạm đúng thuộc tính giữ cố định.

**L08-4-02–L08-4-03 — Cân bằng trực giác–chứng minh.** Phi ví dụ Adam bỏ hiệu chỉnh mới nằm trong phần ngoài mặt trang và đề cuối mạch. Có thể thêm một hàng đối chiếu ngắn trong bảng chạy tay, ghi rõ bỏ riêng hiệu chỉnh làm thay đổi bước đầu. Đừng gọi quy tắc này là Adam đầy đủ.

**L08-5-02, L08-5-04 — Hiểu trực quan thuật toán.** Dùng cùng bốn khung nhưng đảo thứ tự để kiểm tra thuộc tính thời gian. Với cắt thưởng, phi ví dụ nên là cắt cả mục tiêu thay vì chỉ cắt phần thưởng. Việc giữ nguyên bootstrap ở `L08-5-08` là cách làm đúng, chưa phải phi ví dụ.

### 5.2. Thuật ngữ, câu đủ nghĩa và mật độ

**L08-1-03 — Ý đồ của mạch.** Sáu mục tiêu vượt giới hạn 3–5 dòng NT-RL-13. Gộp mục tiêu chạy DQN với giải thích vì sao dùng lại mẫu cũ. Có thể dùng năm dòng sau:

1. Tính hàm mất mát TD trên một lô.
2. Đo hai nguồn bất ổn của Q-learning trực tuyến.
3. Chạy DQN và giải thích điều kiện dùng mẫu cũ.
4. Chứng tỏ mạng mục tiêu vẫn có thể cho phân kỳ.
5. Tính bước Adam và tác động của cắt thưởng.

**L08-1-02, L08-1-09, L08-2-02, L08-4-01, L08-5-03 — Hiểu trực quan thuật toán.** Kế hoạch mục 1.8 hứa giải thích tên ở lần đầu, nhưng mặt trang chưa thực hiện đầy đủ với ReLU, SGD, RMSProp, một số ký hiệu tối ưu và cắt phần thưởng. Ưu tiên tên tiếng Việt, nghĩa ngắn và tên tiếng Anh ở lần dùng đầu. Có thể bỏ các tên ứng dụng phụ để dành chỗ cho thuật ngữ thực sự dùng tiếp.

**L08-2-04, L08-2-06, L08-2-14, L08-3-12, L08-3-20 — Mạch dẫn dắt.** Các dòng bắt đầu bằng “vì” đứng độc lập và những lời giải kiểu “A nhãn yên, B giữ…” tạo cảm giác đọc ghi chép tắt. Nên viết thành câu hoàn chỉnh. Chẳng hạn, ở `L08-2-14`:

> **Lời giải:** C. Dự đoán và mục tiêu cùng tăng \(1/4\), nên sai số vẫn bằng 2.

**L08-2-11, L08-4-04 — Trực quan hóa.** Bỏ các nhãn “trước bước 1, 2, 3” trong hình, thay bằng trục số lần cập nhật đã thực hiện, từ 0 đến 2. Bỏ nhãn “Ghi chú:” và tên hàm triển khai không có vai trò giải thích ở trang bộ tối ưu.

**`storyboard-cac-mach.md`, mục 4 — Trực quan hóa.** Bảng mật độ tự chấp nhận một số ngoại lệ chưa có trong luật người chấm nhận được, đặc biệt ở `L08-2-14`, `L08-3-20`, `L08-4-06`. Có thể chuyển dữ kiện và lựa chọn số sang một khối hiển thị hoặc bảng đáp án, giữ lời giải bằng câu ngắn. Không cần thu nhỏ chữ.

Ngoài ra, phần mô tả nói có bảy trang tiêu đề mạch trong khi danh sách thực tế có năm trang tiêu đề mạch và một bìa. Sửa lại số đếm ở mục 4 để tránh nhầm khi dựng.

---

## 6. Mạch tổng kết và câu trả lời cuối bài

### 6.1. Bảng phương pháp

**L08-6-01–L08-6-02 — Ý đồ của mạch; Từ lý thuyết đến thuật toán.**

Bảng phương pháp hiện có quy tắc cập nhật, dữ liệu và giới hạn, nhưng thiếu cột bảo đảm. Đây là Bài 08 có thuật toán chính nên không áp dụng ngoại lệ bảng ba cột của bài khái niệm.

Nên phân lại chức năng hai trang:

- `L08-6-01` dành cho bảng phương pháp với đủ quy tắc cập nhật, dữ liệu, bảo đảm và giới hạn.
- `L08-6-02` dành cho sơ đồ neo và các điều kiện dễ bị quên. Rút các công thức đã dùng nhiều lần để tránh lặp và giữ mật độ.

Ở cột bảo đảm, dùng các phát biểu cụ thể như “mục tiêu của cùng mẫu cố định trong chu kỳ”, “bước được điều chỉnh theo tọa độ”, “đầu vào giữ thứ tự thời gian”. Không biến chúng thành lời khẳng định hội tụ.

### 6.2. Câu trả lời có điều kiện

**L08-6-03 — Ý đồ của mạch; Cân bằng trực giác–chứng minh.**

Câu trả lời hiện thiếu một số điều kiện của mẫu cũ, chưa nhắc hai cải tiến, đồng thời khái quát kết quả phản ví dụ quá mức.

Đề nghị bốn dòng kết luận:

- Mạng Q có tầng ẩn học đặc trưng từ quan sát.
- Phát lại trộn dữ liệu. Mạng mục tiêu giữ nhãn cố định trong mỗi chu kỳ.
- Bộ tối ưu điều chỉnh bước học. Chồng khung bổ sung thông tin chuyển động.
- DQN có bằng chứng thực nghiệm về ổn định nhưng không có bảo đảm hội tụ tổng quát.

Điều kiện của mệnh đề về mẫu cũ đặt ở `L08-6-01`, liền trước phần trả lời. Nếu giữ phát biểu về kỳ vọng mẫu cũ ở chính `L08-6-03`, phải giữ cả giả thiết động lực cố định và tính độc lập của tham số mục tiêu với phần tiếp nối.

### 6.3. Tự kiểm tra và giới hạn mở

**L08-6-04 — Mạch dẫn dắt.** Hai trong ba câu hiện yêu cầu thay số trên ví dụ cũ, trái với yêu cầu tổng kết định tính. Đề nghị thay bằng ba câu:

1. Trong điều kiện nào DQN trở thành trường hợp riêng tương đương với Q-learning trực tuyến?
2. Nếu môi trường đã đổi quy luật chuyển, vì sao dùng lại mẫu cũ có thể gây sai lệch?
3. Một camera chụp rõ hơn nhưng vẫn chỉ cung cấp một ảnh. Mạng có phân biệt được hai hướng chuyển động không?

Câu thứ hai và thứ ba kiểm tra khả năng vận dụng vào tình huống mới.

**L08-6-06 — Mạch dẫn dắt.** Giữ giới hạn mở về độ chệch dương, bỏ cách giới thiệu “Bài tiếp theo”. Viết thành một nhận xét độc lập:

> **Lưu ý:** Phép cực đại trong mục tiêu DQN có thể gây độ chệch dương.

Các biến thể thuộc nội dung sau đã được giữ ngoài phạm vi bài, đúng yêu cầu.

---

## 7. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ có một lượt sửa storyboard trước khi dựng trang chiếu, tôi sẽ ưu tiên theo thứ tự sau.

1. **L08-1-02, L08-1-06, L08-2-04.** Hoàn thiện đầu bài, nhắc bộ ba bất ổn và xác định mạng dùng để chạy tay.
2. **L08-3-03–L08-3-04, L08-6-01–L08-6-03.** Sửa điều kiện về mẫu cũ và giới hạn bảo đảm.
3. **L08-2-11, L08-3-06, L08-3-11.** Làm hai phép đối chiếu mục tiêu di động–cố định và thể hiện mạng mục tiêu trong lượt chạy DQN.
4. **L08-5-03–L08-5-05.** Bổ sung lượt chạy chồng khung và phân biệt nó với cắt thưởng.
5. **L08-3-14–L08-3-19.** Hoàn thiện đánh giá, số bước tối ưu, điều kiện thực nghiệm và phân tích chệch–phương sai.
6. **L08-4-01–L08-4-05, L08-6-04.** Hoàn thiện trực giác Adam và các câu vận dụng cuối bài.

Các chỉnh sửa này có thể thực hiện bằng cách thay nội dung, tổ chức lại các hàng bảng và tận dụng các vị trí trang hiện có.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Có một lựa chọn sư phạm đáng cân nhắc ngoài phạm vi chấm điểm. Ở `L08-2-02` và `L08-2-04`, sinh viên có thể muốn thấy một lần cập nhật thật sự làm thay đổi tầng ẩn. Việc đưa thêm một lượt tính tay như vậy vào phần giảng sẽ phá quy ước một cách tham số hóa và gây áp lực lên trần trang. Tác giả có muốn giữ nội dung này hoàn toàn ở phần Đọc thêm của ghi chú như hiện nay không? Tôi không trừ điểm vì thiếu lượt chạy đó.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy rõ nhu cầu mạng Q và DQN, nhưng phải tự nối lý do quay về mạng không tầng ẩn ở L08-2-04 và nhu cầu ổn định ở mở đầu. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7 và 8. Kể lại được hai vòng DQN, còn cần người giảng giải thích điều kiện phát lại, hiệu chỉnh Adam và lượt chồng khung ở L08-3-04, L08-4-02, L08-5-03. |
| Mạch dẫn dắt | 7,5 | Mốc 7 và 8. Chuỗi cách làm thô đến DQN tốt, nhưng bước đánh giá chưa đủ và mạch chồng khung chuyển sang chạy tay cắt thưởng ở L08-5-04. |
| Trực quan hóa | 8 | Mốc 8. Hình mang được ý chính của hai nguồn bất ổn, nhưng quá trình đồng bộ trong L08-3-11 và cập nhật dãy khung ở L08-5-03 còn phải tự hình dung. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các lượt chạy tay đúng và nhất quán, còn thiếu đường tính hoặc ý nghĩa của một số thành phần ở L08-2-12, L08-3-14, L08-4-01 và L08-5-05. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7 và 8. Chứng minh hệ số chu kỳ tốt, nhưng điều kiện dùng mẫu cũ, hiệu chỉnh Adam và nghiệm sau cắt thưởng chưa được giải thích đủ ở L08-3-04, L08-4-02, L08-5-04. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Hai khó khăn dẫn rõ tới hai cơ chế DQN, còn một số quyết định trong listing ở L08-3-09 và L08-5-03 thiếu lý do trên mặt trang. |
