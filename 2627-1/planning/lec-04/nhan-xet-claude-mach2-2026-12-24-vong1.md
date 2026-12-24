# Nhận xét của Claude CLI (thay Codex): mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Đánh giá chính sách lặp" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/2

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
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 2 "Đánh giá chính sách lặp" (L04-2-00 … L04-2-12)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 03, muốn có $v_\pi$ thì phải giải hệ $n$ ẩn, tốn $\tfrac23 n^3$ phép tính; $n$ gấp 10 thì chi phí gấp 1000 (L04-1-02, L04-1-05). Mạch này tính $v_\pi$ mà không giải hệ. Ý chính là $v_\pi$ đứng yên dưới phép "nhìn trước một bước" $T_\pi$ (L04-2-01). Vì vậy có thể xuất phát từ bảng 0 rồi áp $T_\pi$ nhiều lần. Tính co bảo đảm bảng tiến dần về $v_\pi$. Phần dư cho biết lúc dừng để sai số không quá $\varepsilon$. Mạch đi theo trình tự: định nghĩa $T_\pi$ → tính co → phần dư chặn sai số → thuật toán, chạy tay trên $\pi_1$ của xe đua → hội tụ và chi phí.

**Không rút ra được từ trang chiếu (L04-2-10):** lặp rẻ hơn giải hệ khi nào. Trang đặt cạnh nhau "$O(n^2m)$ mỗi lượt" và "giải hệ $\tfrac23n^3$" nhưng không kết luận gì. Trên xe đua ($n=2$), giải hệ $2\times2$ còn rẻ hơn 9 lượt quét. Vì thế lời hứa "không giải hệ" của tiêu đề L04-2-01 chưa được chứng minh bằng số.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP (kèm hàm con QUÉT-ĐỒNG-BỘ)

- **Ý tưởng trong một câu.** Thế một bảng giá trị vào vế phải phương trình Bellman của $\pi$ để được bảng mới, rồi lặp lại tới khi bảng gần như không đổi.
- **Các bước, kể bằng lời:**
  1. Bắt đầu với bảng toàn 0.
  2. Mỗi lượt, với từng trạng thái: lấy trung bình của "thưởng cộng $\gamma$ lần giá trị ô kế". Trung bình tính theo xác suất chọn hành động và xác suất chuyển. Giá trị ô kế lấy trong *bảng cũ*: mọi ô đọc cùng một bảng (đồng bộ). Ô kết thúc luôn bằng 0.
  3. Đo độ thay đổi lớn nhất giữa bảng mới và bảng cũ (phần dư).
  4. Nếu phần dư không quá ngưỡng $(1-\gamma)\varepsilon$: trả bảng cũ, nhãn "đạt ngưỡng".
  5. Nếu đã hết ngân sách số lượt: trả bảng, nhãn "hết ngân sách".
  6. Nếu chưa: nhận bảng mới và quét tiếp.
- **Vì sao giải được vấn đề.** $v_\pi$ đứng yên dưới $T_\pi$, và $T_\pi$ co, nên mỗi lượt khoảng cách lớn nhất tới $v_\pi$ nhân tối đa $\gamma$. Trên xe đua, khoảng cách đi $7/2 \to 3/2 \to 3/4$ (hình L04-2-09). Phần dư đo được mà không cần biết $v_\pi$; chia cho $1-\gamma$ được chặn trên của sai số, nên biết lúc dừng (L04-2-04). Trên lượt chạy tay: dừng ở $k=9$, sai số thật $3/512 < 0{,}01$ (L04-2-07).
- **Khác giải hệ ở đâu.** Không đảo ma trận. Mỗi lượt chỉ nhân và cộng theo các bộ $(s,a,s')$. Kết quả là nghiệm xấp xỉ với sai số chọn trước. Số lượt tăng như $1/(1-\gamma)$ (L04-2-10).
- **Chỗ phải đoán hoặc không rút ra được:**
  - L04-2-05: trang ý tưởng không nói vì sao lặp hội tụ. Sinh viên phải tự nối về L04-2-02.
  - L04-2-05: hai ô "Δ(V₁) = 3/4" và "sai số V₂: 3/4" trùng số, dễ khiến sinh viên tưởng phần dư chính là sai số.
  - L04-2-02, L04-2-03: tính đơn điệu (a) dùng vào việc gì trong mạch này: **không rút ra được từ trang chiếu.**
  - L04-2-10: lặp rẻ hơn giải hệ khi nào: **không rút ra được từ trang chiếu.**

### 3. Các công thức chính

| Công thức | Kể lại bằng lời | Từ mặt trang |
|---|---|---|
| $T_\pi V$ (L04-2-01) | (1) xác suất chọn $a$; $p(s',r\mid s,a)$ là xác suất chuyển; (2) thưởng; (3) giá trị ô kế lấy từ *bảng vào*, nhân $\gamma$. Kết quả là một ô của bảng ra. Dòng thay số $(7/2;5/2)=(2+\tfrac12\cdot3;\,1+\tfrac12\cdot3)$, với 3 là trung bình của $7/2$ và $5/2$, cho thấy $v_{\pi_1}$ đứng yên. | Đủ |
| $\lVert U-V\rVert_\infty$ (L04-2-02) | Độ lệch lớn nhất giữa hai bảng, lấy trên mọi ô. | Đủ |
| (a) Tính đơn điệu (L04-2-02) | Bảng vào lớn hơn ở mọi ô thì bảng ra cũng lớn hơn ở mọi ô. Không có dòng thay số; vai trò trong mạch không rút ra được. | **Thiếu** |
| (b) Tính co (L04-2-02) | Độ lệch của hai bảng ra không quá $\gamma$ lần độ lệch của hai bảng vào. Thay số: $4\to1\le2$. | Đủ, nhưng cặp $U=(4;0)$ không thuộc dãy lặp |
| Dòng (1)–(3) (L04-2-03) | (1) Thưởng triệt tiêu, chỉ còn $\gamma P_\pi$ nhân với hiệu. (2) $P_\pi\ge0$ nên giữ thứ tự. (3) Mỗi hàng của $P_\pi$ có tổng không quá 1, nên trung bình không vượt cực đại. Không ghi $r_{\pi_1}=(2;1)$, cũng không ghi rằng mỗi hàng của $P_{\pi_1}$ là $(\tfrac12;\tfrac12)$. | Phải đoán |
| Phần dư (L04-2-04) | (1) $\Delta_\pi(V)$ là thay đổi lớn nhất sau một lần áp $T_\pi$, đo được. (2) Chia cho $1-\gamma$ (nhân 2 khi $\gamma=\tfrac12$) được chặn sai số. Thay số: $7/2\le4$. Bước đầu của dòng chứng minh (chèn $T_\pi V$, dùng $T_\pi v_\pi=v_\pi$) không được gọi tên; trang chỉ ghi "Dòng hai, rồi chuyển vế". | Phải đoán một bước |
| $\gamma^k$ (L04-2-09) | Sai số sau $k$ lượt không quá $\gamma^k$ lần sai số ban đầu. Hình phân biệt rõ chặn "cần $v_\pi$" với chặn "đo được". | Đủ |
| Số lượt (L04-2-10) | $\log(\Delta(V_0)/\eta)$: phần dư phải giảm bao nhiêu "bậc"; chia cho $\log(1/\gamma)$: mức giảm mỗi lượt. Thay số: $\log400/\log2\approx8{,}6$, cần 9 lượt. Ký hiệu $m$ trong $O(n^2m)$ không được định nghĩa ở đâu trong bài. Lý do "phần dư cũng co" không được ghi. | Phải đoán $m$ |

---

## Kiểm trình tự NT-RL-14 (bài toán 1, thuật toán chính)

| Bước | Trang | Kết quả kiểm |
|---|---|---|
| 1. Bài toán | L04-1-05 | Đạt: "cho $\pi$, tính $v_\pi$", kèm giới hạn $\tfrac23n^3$. |
| 2. Ví dụ chung | L04-1-06 | Đạt: xe đua; mạch 2 dùng $\pi_1$ xuyên suốt. |
| 3. Ứng dụng có nguồn | L04-1-07 | Đạt: Golabi 1982, Rust 1987 (điểm bất động Bellman), Simão 2009. |
| 4. Tính chất | L04-2-01 → L04-2-04 | Đạt: điểm bất động, co, phần dư chặn sai số. |
| 5. Ý tưởng kèm cập nhật tay | L04-2-05 | Đạt: có $V_2(\mathrm M)=11/4$. Thiếu câu nối ý tưởng với tính co. |
| 6. Thuật toán (listing, hàm con có tên) | L04-2-06 | Đạt: hàm con QUÉT-ĐỒNG-BỘ, chú thích gắn với tính chất. |
| 7. Chạy tay hiện dần | L04-2-07 | Đạt: 10 lượt bấm, đúng số. |
| 8. Cài đặt, không mã | L04-2-08 | Đạt. |
| 9. Đánh giá | L04-2-09, L04-2-10 | Có điểm bất động và điều kiện hội tụ (phản ví dụ $\gamma=1$), có chi phí. **Thiếu chệch–phương sai.** |
| 10. Cải tiến | Mạch 3 | Mầm "đọc bảng cũ" đã có ở hình L04-2-05; con số giới hạn đặt ở L04-3-01. |
| Câu hỏi, bài tập | L04-2-11, L04-2-12 | Đạt (Bài tập 04.1, lời giải không trên mặt trang). |

**Ranh giới với Bài 02–03.**
- Mạch không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman. Định nghĩa duy nhất là toán tử $T_\pi$, một khái niệm mới.
- Giả thiết khớp ghi chú: "MDP hữu hạn, $\gamma<1$" ở L04-2-02 và L04-2-09; "hàm động lực" là Đầu vào ở L04-2-06.
- Mạch không nhắc tới $v_*$, nên không bước nào giả thiết trước $v_*$ tồn tại.
- Lệch nhỏ: L04-2-03 dùng $r_\pi$, $P_\pi$ của Bài 03 mà không có "Nhắc lại:".

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L04-2-10: không chứng minh được lợi ích so với giải hệ (xem mục 1).
- L04-2-10: $m$ chưa được định nghĩa.

**Hiểu trực quan thuật toán**
- L04-2-05: trang ý tưởng không nêu lý do hội tụ; hai ô trùng số $3/4$ dễ làm lẫn phần dư với sai số.
- L04-2-02, L04-2-03: tính đơn điệu (a) không có vai trò nào thấy được trong thuật toán.

**Mạch dẫn dắt**
- L04-2-09, L04-2-10: thiếu dòng chệch–phương sai mà bước đánh giá của NT-RL-14 đòi hỏi. Đây là chỗ lệch trình tự.
- L04-2-02: mệnh đề (a) được nêu và chứng minh (L04-2-03 dòng 2) nhưng mạch không dùng, nên thành phần tử thừa.
- L04-2-04: trang có hai phần tử mới, phần dư và "ngưỡng (threshold)". Ngưỡng $\eta=(1-\gamma)\varepsilon$ còn lặp lại nguyên văn ở Đầu vào L04-2-06.

**Trực quan hóa**
- L04-2-02: hình dùng cặp bảng tùy ý $U=(4;0)$, $V=0$, không thuộc dãy lặp. Nhãn "$T_{\pi_1}U=(3;2)$" lại nằm dưới nhóm cột "|U − V|", dễ đọc nhầm.
- L04-2-04: chỉ có chữ và công thức, dù là trang mang tính chất then chốt để dừng.
- L04-2-10: nhãn "n gấp 10: gấp 100" đặt ở đầu đường cong $1/(1-\gamma)$ nên trông như nhãn của đường cong. Chữ "chặn 73" đè lên mép cột.

**Liên kết ví dụ–toán**
- L04-2-03: không thay số $r_{\pi_1}$, $P_{\pi_1}$.
- L04-2-02: cặp $U,V$ không lấy từ lượt lặp.
- L04-2-10: $m$ không có nghĩa trên trang.

**Cân bằng trực giác–chứng minh**
- L04-2-02: (a) không có trực giác trên ví dụ.
- L04-2-04: dòng chứng minh không gọi tên bước dùng $T_\pi v_\pi=v_\pi$.
- L04-2-10: "phần dư cũng co" không có lý do. Chỉ cần một dòng: áp (b) với cặp $V_k$, $V_{k-1}$.

**Từ lý thuyết đến thuật toán**
- Mỗi dòng listing đều có chú thích nối với tính chất: co, phần dư, ngưỡng, bảo đảm dừng, ô kết thúc. Không có điểm trừ đáng kể.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### 1. L04-2-02 và L04-2-03: đổi cặp bảng thành $U=0$, $V=v_{\pi_1}$

Một hình mang cùng lúc cả điểm bất động, tính đơn điệu (a) và tính co (b).

**Mô tả hình:**
- **Nhóm trái "trước $T_{\pi_1}$":** hai cột Mát, Nóng của bảng 0 (cao 0), và khung viền của $v_{\pi_1}=(7/2;5/2)$. Ngoặc độ lệch ghi $7/2$ ở Mát, $5/2$ ở Nóng. Vạch $\lVert U-V\rVert=7/2$.
- **Nhóm phải "sau $T_{\pi_1}$":** cột đặc $T0=(2;1)$. Khung viền $Tv_{\pi_1}=(7/2;5/2)$ ghi nhãn "đứng yên". Độ lệch hai ô đều là $3/2$. Vạch đứt $\gamma\cdot7/2=7/4$ nằm trên.
- **Mũi tên** "trung bình, nhân γ" từ cặp độ lệch $(7/2;5/2)$ sang từng ô $3/2$.
- **Nhãn ngắn:** "(a): $T0\le Tv$" và "(b): $3/2\le7/4$".

**Sửa theo:**
- L04-2-03, dòng Trực quan: $\tfrac12(\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52)=\tfrac32\le\tfrac12\cdot\tfrac72=\tfrac74$.
- L04-2-03, mục 1: thêm "xe đua: $r_{\pi_1}=(2;1)$".
- L04-2-03, mục 2: thêm "với $\pi_1$, mọi phần tử của $P_{\pi_1}$ là ½" (chỉ thêm chữ).
- Tổng ký hiệu nội dòng của L04-2-03 vẫn ≤ 4.

**Kết quả:** sinh viên thấy ngay câu dẫn "để biết bảng gần $v_\pi$ hơn" được trả lời bằng số: $7/2\to3/2$. Tính đơn điệu cũng có vai trò: bảng 0 nằm dưới $v_\pi$, nên mọi bảng lặp nằm dưới và tăng dần, khớp cột $V$ của L04-2-07.

### 2. L04-2-05: tách sai số khỏi phần dư

- Thay hai ô "Δ(V₁) = 3/4" và "sai số V₂: 3/4" bằng một ô duy nhất: "sai số: 7/2 → 3/2 → 3/4, nhân ≤ γ (tính co)".
  - Lớp đầu hiện "7/2 → 3/2".
  - Lớp hiện dần thêm "→ 3/4".
- Phần dư để lại cho L04-2-06 và L04-2-07, nơi nó được dùng để dừng.
- Không tăng số âm tiết, và trang ý tưởng nói được *vì sao* lặp vế phải thì về $v_\pi$.

### 3. L04-2-10: nêu lợi ích so với giải hệ, thêm chệch–phương sai, định nghĩa $m$

- **Dòng "Mỗi lượt":** "mọi $(s,a,s')$, $m$ hành động: $O(n^2m)$; giải hệ $\tfrac23n^3$". Chuyển nhãn "n gấp 10: gấp 100" từ hình vào dòng này.
- **Bỏ dòng "Khi γ→1"**, vì nhãn đường cong trên hình đã mang ý này. Thay bằng dòng "Chệch–phương sai | mô hình đúng, không lấy mẫu: không phương sai; chệch ≤ ε do dừng".
- **Dòng sau lượt bấm:** giữ "chặn 8,6: đủ 9 lượt", thêm một dòng kết quả ví dụ khác: "CartPole, $n=324$, $m=2$: giải hệ ≈ 2,3·10⁷ ≈ 108 lượt quét".
  - Phép tính: $\tfrac23\cdot324^3\approx2{,}27\cdot10^7$; một lượt $324^2\cdot2\approx2{,}1\cdot10^5$; tỉ số ≈ 108.
  - Nếu số lượt của notebook (theo $\gamma$ thật) dưới 108 thì lặp rẻ hơn. Tác giả cần kiểm số lượt bằng notebook.
- **Sửa hình:** chữ "chặn 73" đặt ngoài cột, không đè mép.

### 4. L04-2-04: một phần tử mới và một hình cho dòng chứng minh

- **Bỏ chữ "ngưỡng (threshold)" khỏi Kết luận.** Viết lại thành "Kết luận: phần dư ≤ $(1-\gamma)\varepsilon$ thì sai số ≤ ε". Tên "ngưỡng" đã có ở Đầu vào L04-2-06.
- **Gọi tên bước chứng minh:** "Ý tưởng chứng minh. Chèn $T_\pi V$; dùng $T_\pi v_\pi=v_\pi$ và tính co; chuyển vế."
- **Nếu đủ trần (≤ 40 khi có hình):** thay câu "Trực quan. Bảng gần đứng yên thì gần nghiệm." bằng một trục số ô Mát.
  - Vạch $0$ ($V_0$), $2$ ($T V_0$), $7/2$ ($v_{\pi_1}$).
  - Đoạn $0\to2$ ghi "Δ = 2"; đoạn $2\to7/2$ ghi "3/2 ≤ γ·7/2".
  - Ngoặc dưới ghi "7/2 ≤ 2 + 7/4". Đây chính là dòng hai của khối công thức, thay bằng số.

### 5. Tinh chỉnh

- **L04-2-09:** thêm nhãn ngắn trên hình cạnh chỗ chấm trùng đỉnh cột: "khít: hai ô lệch bằng nhau". Không có nhãn này, sinh viên dễ khái quát rằng chặn $2\Delta$ luôn khít.
- **L04-2-08:** viết rõ hơn mục 2, ví dụ "Trả $V$: chặn phần dư ghi cho $V$; $W$ gần hơn nhưng chưa đo phần dư."
- **L04-2-10:** viết "số lượt ≤ ⌈…⌉" để khớp với "8,6 → 9".

---

## Câu hỏi cho tác giả

1. **Chuẩn $\lVert\cdot\rVert_\infty$ đã có ở Bài 03 chưa?** Nếu chưa, L04-2-02 có hai phần tử mới (chuẩn và mệnh đề). Tôi không thấy chỗ nào trong mạch để chuyển định nghĩa chuẩn đi mà không vượt trần phần tử mới ở trang khác: L04-2-01 đã có toán tử và điểm bất động. Nên chưa trừ điểm.
2. **`deck_lint.py` đếm khối `aligned` nhiều dòng thế nào?** L04-2-03 có khối ba dòng và thêm một công thức hiển thị; L04-2-04 có khối ba dòng. Nếu mỗi dòng tính là một công thức hiển thị thì hai trang này vượt trần 2, và chỉ sửa được bằng cách tách trang. Deck hiện 70/72 trang, nên cần chỉ ra trang được gộp. Chưa trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: thấy vì sao cần (tránh $\tfrac23n^3$), nhưng phải dựa vào L04-1-05; trong mạch không có con số cho thấy lặp rẻ hơn giải hệ (L04-2-10). |
| Hiểu trực quan thuật toán | 8,5 | Giữa 8 và 9: kể được ý tưởng, các bước và lý do; còn L04-2-05 không nêu lý do hội tụ và trùng số phần dư/sai số, vai trò của (a) không rút ra được. |
| Mạch dẫn dắt | 8 | 8: trình tự NT-RL-14 đúng, nhưng thiếu chệch–phương sai ở bước đánh giá (L04-2-09, L04-2-10), mệnh đề (a) thừa trong mạch, L04-2-04 có hai phần tử mới. |
| Trực quan hóa | 8 | 8: hình cây một bước, cột sai số và cột số lượt mang ý chính; L04-2-04 còn viết bằng chữ, hình L04-2-02 dùng cặp bảng tùy ý và đặt nhãn sai chỗ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: mọi công thức chính có dòng thay số xe đua; còn $r_{\pi_1}$, $P_{\pi_1}$ (L04-2-03) và $m$ (L04-2-10) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: tính co, phần dư, hội tụ đều có trực giác và ý tưởng chứng minh; (a) thiếu trực giác, bước $T_\pi v_\pi=v_\pi$ ở L04-2-04 chưa được gọi tên. |
| Từ lý thuyết đến thuật toán | 9 | 9: mỗi dòng của ĐÁNH-GIÁ-LẶP gắn với một tính chất hay mục tiêu đã nêu (co, phần dư, ngưỡng, bảo đảm dừng, ô kết thúc), khớp với lượt chạy tay. |
