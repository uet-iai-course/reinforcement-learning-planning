# Nhận xét của Claude CLI (thay Codex): mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 15 trang (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp giá trị và các biến thể" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/5

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với hai bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 03 để lại: giải hệ tốn $n^3$; phương trình tối ưu phi tuyến, chỉ kiểm được một ứng viên cho sẵn;
- hai bài toán: đánh giá chính sách khi biết mô hình, tìm chính sách tối ưu khi biết mô hình;
- ví dụ chung là xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi gồm hai thuật toán chính, mỗi thuật toán đi vòng đủ các bước 4–8: tính chất → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → hội tụ và chi phí.
- Thuật toán thứ nhất là đánh giá chính sách lặp, cho bài toán 1.
- Thuật toán thứ hai là lặp chính sách, cho bài toán 2.

Các cải tiến đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → kết quả. Các cải tiến gồm:
- cập nhật tại chỗ và thứ tự quét;
- lặp giá trị;
- lặp chính sách tổng quát;
- quy hoạch động bất đồng bộ.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02–03:
- Bài 04 chỉ nhắc lại các khái niệm đã có: MDP, $v_\pi$, $q_\pi$, phương trình Bellman, thứ tự chính sách, phương trình tối ưu. Không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn, biết hàm động lực.
- Sự tồn tại của $v_*$ được chứng minh qua lặp chính sách, và không bước nào được giả thiết trước $v_*$ tồn tại.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 15 trang của phần này, đúng thứ tự trình chiếu (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo góp ý: Mạch 5 "Lặp giá trị và các biến thể" (L04-5-00 → L04-5-14)

Tôi đã đọc 15 ảnh trang, `mach.md`, `cac-mach-khac.md`, và tính lại mọi con số trên trang. Các phép tính trong bảng chạy tay, hình bất đồng bộ, phản ví dụ 8/3 và lời giải bài tập chi phí c = 13 đều đúng. Các góp ý dưới đây chỉ về cách trình bày và trình tự, không có lỗi tính toán.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, lặp chính sách tìm được chính sách tối ưu, nhưng mỗi vòng phải đánh giá chính sách tới hội tụ. Trang L04-5-01 cho thấy trên xe đua, đánh giá "luôn chậm" mất 9 lượt quét, trong khi chính sách tham lam đã thành π₁ ngay sau lượt 1. Như vậy 8 lượt sau không làm đổi chính sách. Mạch này bớt phần đánh giá theo ba bước:
- Lặp giá trị: chỉ quét một lượt rồi cải thiện ngay.
- Lặp chính sách tổng quát: quét ℓ lượt rồi cải thiện; lặp giá trị và lặp chính sách là hai đầu của trục ℓ.
- Quy hoạch động bất đồng bộ: mỗi bước chỉ cập nhật một ô.

Mỗi biến thể đi kèm điều kiện hội tụ.

Chỉ từ mặt trang, tôi thấy rõ vì sao cần lặp giá trị. Với hai biến thể sau thì không:
- Lặp chính sách tổng quát: không rút ra được từ trang chiếu (L04-5-08). Hình cho thấy ℓ = 1, 2, 3 tốn 13, 14, 15 lượt, "tổng gần bằng". Sinh viên không thấy ℓ ở giữa đem lại lợi gì.
- Bất đồng bộ: trang L04-5-09 nêu được giới hạn "736 lượt × 324 ô", nhưng không có con số nào cho thấy cập nhật từng ô có lợi hơn.

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 → L04-5-07)
- *Ý tưởng:* mỗi lượt quét lấy luôn hành động tốt nhất theo bảng hiện có, thay cho việc theo một chính sách cố định.
- *Các bước:*
  1. Với mọi cặp trạng thái–hành động, tính giá trị nhìn trước: thưởng cộng γ lần giá trị bảng ở trạng thái kế, lấy trung bình theo xác suất chuyển.
  2. Mỗi ô nhận giá trị lớn nhất trong các hành động; ghi lại hành động đạt cực đại làm chính sách tham lam.
  3. Đo phần dư: ô thay đổi nhiều nhất là bao nhiêu.
  4. Phần dư dưới ngưỡng thì trả bảng cũ và chính sách tham lam. Hết ngân sách thì trả kèm nhãn "chưa đạt ngưỡng". Nếu chưa dừng thì nhận bảng mới và quét tiếp.
- *Vì sao giải được bài toán:*
  - Phép cực đại vẫn co hai bảng lại ít nhất γ lần (L04-5-03).
  - Giá trị tối ưu là điểm bất động duy nhất: tồn tại nhờ chính sách ổn định của lặp chính sách, duy nhất nhờ tính co (L04-5-06a).
  - Vì vậy bảng tiến về v* và phần dư chặn sai số.
- *Khác lặp chính sách:* không giải hệ, không chờ đánh giá hội tụ. Bù lại, điểm dừng chỉ bảo đảm bảng có sai số ≤ ε; chính sách trả về "chưa chứng nhận" (L04-5-07).
  - Không rút ra được từ trang chiếu: "chưa chứng nhận" thì có hại gì. Trên xe đua, chính sách tham lam đã đúng từ lượt 1 (L04-5-01, L04-5-05), nên trang không có trường hợp nào chính sách trả về kém hơn tối ưu.
  - Không rút ra được từ trang chiếu (L04-5-07): bên nào rẻ hơn trên CartPole. "6 vòng so với 736 lượt" là hai đơn vị khác nhau, trang không quy về số phép tính.

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* xen kẽ cải thiện tham lam với một lượng đánh giá ℓ tùy chọn.
- *Các bước:* cải thiện tham lam theo bảng, quét ℓ lượt theo chính sách vừa chọn, rồi lặp lại. Thứ tự này đọc được từ nhãn hình "tham lam, rồi ℓ lượt" và từ ô ví dụ ℓ = 2.
- *Vì sao giải được bài toán:* hai đầu trục đã có bảo đảm (sai số ≤ ε và chính sách tối ưu); đoạn giữa ghi "hội tụ: đọc thêm".
- *Khác hai thuật toán trước:* chỉ khác lượng đánh giá mỗi vòng.
- Không rút ra được từ trang chiếu (L04-5-08): ℓ đặt vào dòng nào của listing, và khi nào nên chọn ℓ ở giữa.

**Quy hoạch động bất đồng bộ** (L04-5-09 → L04-5-11)
- *Ý tưởng:* mỗi bước chỉ cập nhật một ô do lịch chọn; các ô khác giữ nguyên.
- *Các bước:* lịch chọn một ô, ô đó nhận giá trị nhìn trước (dạng cực đại hoặc dạng theo π) đọc từ bảng hiện thời, rồi chuyển sang bước sau.
- *Vì sao giải được bài toán:* nếu mỗi trạng thái được chọn vô hạn lần thì mỗi đoạn lịch phủ đủ mọi trạng thái làm sai số lớn nhất giảm ít nhất γ lần (L04-5-10). Phản ví dụ: không cập nhật Nóng thì Mát dừng ở 8/3 thay vì 7/2.
- *Khác lặp giá trị:* không đòi quét đủ cả bảng mỗi lượt.
- Không rút ra được từ trang chiếu:
  - Vì sao ô vừa gán lệch không quá γ lần sai số lớn nhất (L04-5-10). Ý này mạch 3 có ở L04-04, ở đây trang không nhắc.
  - Lịch nào thì có lợi (L04-5-09).

### 3. Các công thức chính

- **(T*V)(s) = max_a Q_V(s,a)** (L04-5-02).
  - Q_V(s,a) đo giá trị khi làm a một bước rồi dùng bảng V cho phần còn lại.
  - max_a chọn hành động tốt nhất; kết quả là giá trị mới của ô s.
  - Dòng thay số: từ v_πnh, Mát được max{2/3; −2/3} = 2/3.
  - Câu "T* là cải thiện tham lam rồi một lượt T_π" kiểm được bằng số: T*V = T_πch V = (2/3; −5/3).
- **Ba dòng co** (L04-5-03).
  - (1): khoảng cách giữa hai cực đại không quá độ lệch lớn nhất theo từng hành động.
  - (2): hai giá trị nhìn trước lệch không quá γ lần khoảng cách hai bảng, vì thưởng triệt tiêu và xác suất cộng lại không quá 1.
  - (3): ghép (1) với (2), rồi lấy cực đại theo s.
  - Hình cho đủ ba số 13/12, 29/12, 25/6. Sinh viên phải tự ghép chuỗi 13/12 ≤ 29/12 ≤ 25/6 với (1) và (2), vì hình không ghi nhãn chuỗi này.
- **Listing** (L04-5-04): dòng Q là nhìn trước; dòng W là cực đại thay cho tổng có trọng số π; Δ là phần dư Δ*. Mỗi dòng có chú thích nói nó làm gì.
- **(b) ‖V_k − v*‖ ≤ γ^k‖V₀ − v*‖** (L04-5-06): sai số giảm ít nhất γ lần mỗi lượt. Trang không có dòng thay số cho (b).
- **(c) ‖V − v*‖ ≤ Δ*(V)/(1 − γ)**: phần dư đo được, nhân với 1/(1 − γ) = 2 thì chặn được sai số. Dòng thay số: 25/6 ≤ 2·29/12.
- **Cập nhật bất đồng bộ** (L04-5-09): σ_t là ô do lịch chọn ở bước t; chỉ ô đó đổi, mọi ô khác giữ giá trị. Hình cho giá trị từng bước.
- **Phản ví dụ** (L04-5-10): Nóng giữ 0, nên Mát lấy cực đại của 1 + ½V(M) và 2 + ¼V(M). Điểm bất động là 8/3. Trang không ghi đường tính 8/3, nhưng sinh viên giải được từ 2 + ¼x = x.
- **Chi phí** (L04-5-07): giải hệ 2/3·n³ so với một lượt O(n²m). Không rút ra được từ trang chiếu: thay n = 324, m = 2 của CartPole thì được bao nhiêu.
- Không rút ra được từ trang chiếu (L04-5-01): các số 4/3 và 7/4 ở lượt 2. Trang chưa cho V₁ = (2/3; −5/3), mà hai số này tính từ V₁.

---

## Kiểm trình tự NT-RL-14

Vị trí của mạch trong bài:
- Bài toán 1 (đánh giá): thuật toán chính ở mạch 2, cải tiến tại chỗ ở mạch 3.
- Bài toán 2 (điều khiển): thuật toán chính lặp chính sách ở mạch 4, đi vòng đầy đủ từ L04-4-01 đến L04-4-15.
- Mạch 5 là mạch cải tiến của bài toán 2. Thứ tự cải tiến đúng yêu cầu: lặp giá trị, rồi tổng quát, rồi bất đồng bộ.

Vòng rút gọn của từng cải tiến (giới hạn có số → ý tưởng → chỗ đổi → kết quả):

| Cải tiến | Giới hạn bằng số | Ý tưởng + một cập nhật tính tay | Chỗ đổi (listing / dòng tô) | Chạy tay | Kết quả |
|---|---|---|---|---|---|
| Lặp giá trị | ✓ "9 lượt", L04-5-01 (lệch, xem dưới) | ✓ L04-5-01 | ✓ dòng tô, L04-5-04 | ✓ hiện dần, L04-5-05 | ✓ L04-5-06, L04-5-07 |
| Tổng quát | ✗ không có số trên L04-5-08 | ✓ hình trục ℓ | ✗ không listing, không dòng tô | ✓ ô ℓ = 2 | ~ "tổng gần bằng", không nói lợi ở đâu |
| Bất đồng bộ | ✓ "736 lượt × 324 ô" | ✓ L04-5-09 | ~ công thức thay cho dòng tô | ✓ lưới giá trị | ~ chỉ có hội tụ, không có số cho thấy lợi |

Các mục khác:
- Câu hỏi: có ở L04-5-11.
- Bài tập không lời giải: có ở L04-5-12.
- Bài tập có lời giải ở cuối mạch nội dung cuối: có ở L04-5-13 và L04-5-14. Tuy vậy, bài này chỉ luyện lặp chính sách (xem điểm trừ).

Ranh giới với Bài 02–03 và giả thiết:
- Không định nghĩa lại khái niệm cũ. T* là toán tử mới của bài; Q_V đã định nghĩa ở mạch 4.
- Giả thiết "MDP hữu hạn, γ < 1, biết p" có ở L04-5-04, L04-5-06 và L04-5-10.
- Tồn tại v* đến từ chính sách ổn định của lặp chính sách (L04-5-06a). Phép chứng minh tính co ở L04-5-03 không dùng v*. Phần này đạt yêu cầu.
- Số trang của bài: 70/72. Mọi đề xuất dưới đây đều sửa trên trang đang có, không thêm trang.

---

## Góp ý theo trang (ưu tiên trước các chỗ "không rút ra được")

**L04-5-01: nói rõ giới hạn, và cho đường tính 4/3, 7/4**
- Dòng dẫn hiện tại "Vòng 2 lặp chính sách: đánh giá luôn chậm cần 9 lượt" mâu thuẫn với L04-4-07, nơi bước đánh giá là giải hệ. Đề xuất thay bằng: "Đánh giá luôn chậm bằng đánh giá lặp, từ v_πnh: 9 lượt tới 0,01; tham lam đã là π₁ sau lượt 1." (khoảng 22 âm tiết).
- Trên hình, thêm một ngoặc trên dải vàng từ lượt 2 đến lượt 9, nhãn "chính sách không đổi" (5 âm tiết).
- Dưới công thức hiển thị, ghi "V = v_πnh = (−2/3; −10)".
- Thay câu ⟨bấm 1⟩ bằng: "Lượt 2, từ V₁ = (2/3; −5/3): chậm 1 + ½·2/3 = 4/3, nhanh 7/4; cực đại chọn nhanh." Như vậy 4/3 và 7/4 có đường tính, và tổng âm tiết vẫn quanh 30.

**L04-5-08: thêm chỗ đổi, giới hạn bằng số, và lợi của ℓ ở giữa**
- Bỏ hình vòng π ↔ V bên trái (hình này chỉ minh họa). Thay bằng khối `<pre>` 5–6 dòng, chữ trong `<pre>` không tính âm tiết:
  ```
  TỔNG-QUÁT(p, γ, V₀, ℓ, η, K)
    lặp:
      π ← tham lam theo V          ▷ CẢI-THIỆN-THAM-LAM
      lặp ℓ lần: V ← T_π V         ▷ (tô) ℓ = 1: lặp giá trị; ℓ → ∞: lặp chính sách
      nếu phần dư ≤ η: trả (V, π)
  ```
- Dưới trục ℓ, thêm một hàng chi phí. Lượt có cực đại tốn O(n²m); lượt T_π tốn O(n²), rẻ hơn m lần. Với ℓ = 2 là 7 lượt cực đại cộng 7 lượt T_π, so với 13 lượt cực đại khi ℓ = 1. Nhãn đề xuất: "m hành động: lượt T_π rẻ hơn m lần".
- Dòng dẫn mang giới hạn có số: "Lặp chính sách: giải hệ 2,3·10⁷ phép tính mỗi vòng; lặp giá trị: 736 lượt cực đại".

**L04-5-07: quy về cùng một đơn vị**
- Thay "Trên CartPole: 6 vòng so với 736 lượt" bằng: "CartPole, n = 324, m = 2: 6 × 2,3·10⁷ ≈ 1,4·10⁸ so với 736 × 2,1·10⁵ ≈ 1,5·10⁸ phép tính." Sinh viên sẽ thấy hai bên gần ngang nhau, nên câu ⟨bấm 1⟩ "phụ thuộc n, γ và cách đánh giá" có căn cứ, và câu này dẫn thẳng sang L04-5-08.
- Ghi γ và ε dùng để ra con số 736, để sinh viên đối chiếu được với chặn số lượt ở L04-2-10.

**L04-5-09: so sánh theo cùng số lần gán ô**
- Hiện mỗi cột đồng bộ là hai lần gán, còn mỗi cột tại chỗ là một lần. Vì thế hình làm dải đồng bộ trông nhanh hơn, trong khi thực tế ngược lại.
- Đề xuất: đổi trục ngang thành "số lần gán ô" từ 1 đến 6; mỗi cột đồng bộ chiếm hai ô liền nhau.
- Thêm cột cuối "sai số sau 6 lần gán":
  - đồng bộ: 3/8;
  - tại chỗ: 33/128 ≈ 0,26;
  - lịch tùy chọn: 43/128 ≈ 0,34.

  Đây là con số "kết quả" mà vòng rút gọn đang thiếu.
- Một dòng lý do (khoảng 12 âm tiết): "Lịch dồn phép tính vào ô cần, như quét ngược ở dãy năm ô."

**L04-5-05: cho chạy tay chạm tới dòng dừng của listing**
- Thêm câu hiện dần cuối trang: "ε = 2, η = 1: lượt 2 có Δ* = 7/8 ≤ 1, trả V₂ = (7/4; 3/4), sai số 7/4 ≤ 2, π_V = π₁."
- Khi đó cả bốn dòng của listing (nhìn trước, cực đại, phần dư, kiểm dừng và trả) đều có số tương ứng.

**L04-5-06: dùng hình cho ba chặn**
- Thay dòng Ý nghĩa bằng hình cột, giống L04-2-09:
  - cột sai số thật với k = 0, 1, 2: 25/2, 25/6, 7/4;
  - đường đứt cho chặn (b): 25/2, 25/4, 25/8;
  - chấm cho chặn (c): 50/3, 29/6, 7/4.

  Ở k = 2, chặn (c) trùng sai số thật. Vậy là (b) có dòng thay số, và sinh viên thấy được lý do (c) là điều kiện dừng dùng được.
- Câu "(a) có nhờ ổn định" nên viết rõ: "có: chính sách ổn định của lặp chính sách cho v_π = T*v_π".

**L04-5-03: ghi chuỗi bất đẳng thức lên hình**
- Thêm nhãn nối ba ngoặc: "13/12 ≤₍₁₎ 29/12 ≤₍₂₎ 25/6", đặt (1) cạnh ngoặc 13/12 → 29/12 và (2) cạnh 29/12 → vạch xanh. Khi đó hình đọc được mà không cần đối chiếu từng dòng chữ.

**L04-5-04: nói rõ phạm vi bảo đảm trong listing**
- Chú thích "▷ sai số ≤ ε" nên thành "▷ sai số của V ≤ ε; π_V chưa chứng nhận".
- "a nhỏ nhất đạt max" cần một thứ tự cố định cho các hành động. Nên ghi "a đầu tiên theo thứ tự cố định".

**L04-5-10: ghi đúng tỉ lệ và lý do ở mức ô**
- Nhãn "nhân γ mỗi đoạn" nên là "≤ γ lần mỗi đoạn", vì tỉ lệ thật là 3/7 và 5/12. Ghi hai tỉ lệ này cạnh bậc thang.
- Ý tưởng chứng minh nên nêu lý do ở mức ô: "Ô vừa gán: sai số ≤ γ lần sai số lớn nhất; ô khác giữ; đoạn phủ đủ: cả bảng ≤ γ lần." Câu này dài gần bằng câu hiện tại, nên trang vẫn dưới trần 40.

**L04-5-11: làm câu hỏi khó hơn**
- Phương án c ("rồi chỉ Mát") trùng gần y hệt hình phải của L04-5-10, nên đọc là ra đáp án.
- Đề xuất đổi một phương án thành "Mát mọi bước, Nóng ở các bước 2, 4, 8, 16, …". Lịch này vô hạn lần nhưng thưa, và vẫn thỏa giả thiết. Câu hỏi sẽ phân biệt được "vô hạn lần" với "thường xuyên".

**L04-5-13 và L04-5-14: biến thành bài tập tổng hợp thật sự**
- Thêm câu (d) ở L04-5-13 (sẽ thành 4 mục, khoảng 58 âm tiết, dưới trần 60): "Lặp giá trị từ bảng 0: tham lam theo V_k thành luôn nhanh từ lượt nào?"
- Ở L04-5-14, rút "Vòng 2: … tức V = T*V" còn "Vòng 2: V = T*V". Thêm dòng kết quả: "Lặp giá trị: tham lam là π₁ tới k = 4, luôn nhanh từ k = 5; với ε = 2 thì dừng ở k = 4 và trả π₁, không tối ưu."
  - Tôi đã tính: V₁ = (−11; −12), …, V₄ ≈ (−21,06; −22,06), Δ*(V₄) ≈ 0,72 ≤ 1.
  - Đây là ví dụ cụ thể cho "chưa chứng nhận" mà cả mạch đang thiếu.
- Tiêu đề nên ghi rõ là bài tập tổng hợp.

**Bố cục (nhẹ):** ở L04-5-05, L04-5-06, L04-5-10, L04-5-11 và L04-5-12 đến L04-5-14, tiêu đề bị đẩy xuống giữa trang, phía trên trống nhiều. Nên căn tiêu đề lên đầu như các trang khác.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L04-5-08: lặp chính sách tổng quát không có giới hạn bằng số, nên không thấy vì sao cần.
  - L04-5-09: bất đồng bộ không có số cho thấy lợi.
- **Hiểu trực quan thuật toán**
  - L04-5-08: không thấy ℓ nằm ở bước nào của thuật toán.
  - L04-5-01: hai số 4/3 và 7/4 không có đường tính.
  - L04-5-07: "chưa chứng nhận" không có ví dụ nào cho thấy hậu quả.
- **Mạch dẫn dắt**
  - L04-5-01: con số "9 lượt" gắn với một biến thể lặp chính sách chưa từng xuất hiện, trong khi L04-4-07 giải hệ.
  - L04-5-08: thiếu giới hạn bằng số và chỗ đổi, nên vòng rút gọn không đủ.
  - L04-5-13 và L04-5-14: "bài tập tổng hợp" chỉ dùng lặp chính sách.
- **Trực quan hóa**
  - L04-5-09: trục thời gian lệch đơn vị (cột đồng bộ là hai lần gán, cột tại chỗ là một), làm sai ấn tượng so sánh.
  - L04-5-06: không có hình.
  - L04-5-07: so sánh chi phí chỉ viết bằng chữ.
- **Liên kết ví dụ–toán**
  - L04-5-06: chặn (b) không có dòng thay số.
  - L04-5-07: chi phí không thay n = 324, m = 2.
  - L04-5-01: 4/3 và 7/4 không có nguồn.
- **Cân bằng trực giác–chứng minh**
  - L04-5-10: ý tưởng chứng minh thiếu lý do ở mức ô.
  - L04-5-08: hội tụ của ℓ ở giữa không có trực giác. Có thể thêm một dòng ý tưởng, hoặc đưa vào Phụ lục.
- **Từ lý thuyết đến thuật toán**
  - L04-5-04: dòng trả π_V không gắn với kết quả nào; bảo đảm chỉ nói về V.
  - L04-5-08: không có listing để gắn ℓ với tính chất.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên đều sửa trên trang hiện có, không thêm trang (bài đang 70/72). Có một câu hỏi cần làm rõ:

- Ở TB25, hai bài tập dùng biến thể của xe đua (γ = 0,9 ở L04-5-12; chi phí c = 13 ở L04-5-13 và L04-5-14), và biến thể c = 13 có lời giải tính tay đầy đủ. Hai biến thể này có được xem là "một cách tham số hóa" không? Đề xuất câu (d) ở trên dùng lại đúng biến thể c = 13, không thêm biến thể mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L04-5-01 cho thấy vì sao cần lặp giá trị, nhưng lý do cần ℓ ở giữa (L04-5-08) và cần bất đồng bộ (L04-5-09) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: lặp giá trị kể lại được trọn vẹn và khớp listing với lượt chạy tay; lặp chính sách tổng quát không có listing, và "chưa chứng nhận" không có ví dụ. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng, nhưng có ba chỗ chuyển thiếu lý do (con số 9 lượt ở L04-5-01, vòng rút gọn thiếu ở L04-5-08, bài tập tổng hợp ở L04-5-13 chỉ dùng lặp chính sách). |
| Trực quan hóa | 8 | Mốc 8: hình mang ý chính (dải tham lam, hình co, mặt phẳng hai đường đi, bậc thang), nhưng hình L04-5-09 lệch đơn vị và L04-5-06, L04-5-07 còn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: hầu hết công thức có dòng thay số xe đua, còn chặn (b), chi phí CartPole và hai số 4/3, 7/4 chưa có đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: tính co của T* có cả trực giác lẫn hình chứng minh; còn bất đồng bộ thiếu lý do ở mức ô và ℓ ở giữa thiếu trực giác hội tụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng của LẶP-GIÁ-TRỊ gắn với nhìn trước, cực đại và phần dư, nhưng dòng trả π_V không gắn bảo đảm nào và ℓ không có listing. |
