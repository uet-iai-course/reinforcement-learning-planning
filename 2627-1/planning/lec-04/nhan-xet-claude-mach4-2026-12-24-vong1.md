# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lặp chính sách", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 16 trang (L04-4-00, L04-4-01, L04-4-02, L04-4-03, L04-4-04, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14, L04-4-15).
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp chính sách" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/4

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L04-4-00, L04-4-01, L04-4-02, L04-4-03, L04-4-04, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14, L04-4-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Bài 04, mạch 4 "Lặp chính sách" (L04-4-00 → L04-4-15)

Tôi đã đọc 16 ảnh trang, `mach.md` và `cac-mach-khac.md`, và tính lại mọi con số của xe đua trên các trang: không có số sai.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở hai mạch trước, em tính được giá trị của một chính sách cho sẵn, nhưng việc đó chưa cho biết nên đổi sang chính sách nào (L04-4-01). Liệt kê thì không làm nổi: CartPole rời rạc hóa có $2^{324}$ chính sách tất định (L04-4-03). Phương trình tối ưu có $\max$ nên chỉ kiểm được một bảng cho sẵn, và Bài 03 chưa biết nó có nghiệm hay không (L04-4-01).

Mạch này đi qua các bước sau:
- đổi hành động ở một bước thì giá trị tăng (L04-4-02);
- định lý cải thiện cho biết khi nào đổi hẳn vẫn có lợi (L04-4-04, 4-05);
- chọn tham lam theo giá trị nhìn trước thì thỏa điều kiện của định lý (L04-4-06);
- lặp "đánh giá, rồi tham lam" (L04-4-07, 4-08);
- thuật toán dừng sau hữu hạn vòng, và chính sách lúc dừng là tối ưu, nên phương trình tối ưu có nghiệm (L04-4-10 → 4-12);
- trên CartPole thuật toán dừng sau 6 vòng (L04-4-13).

### 2. Các phương pháp và thuật toán

**a) Đổi hành động một bước và định lý cải thiện chính sách** (L04-4-02, 4-04, 4-05)
- *Ý tưởng:* ở mỗi trạng thái, nếu đổi hành động một lần rồi theo chính sách cũ mà có lợi, thì đổi hẳn cũng có lợi, và lợi ít nhất bằng lợi của lần đổi đó.
- *Kể bằng lời:* lấy giá trị của chính sách cũ. Ở từng trạng thái, so giá trị "làm hành động mới một lần rồi quay về chính sách cũ" với giá trị cũ. Nếu không chỗ nào thiệt thì chính sách mới không thua ở trạng thái nào. Chỗ nào có lợi thật sự thì chính sách mới hơn hẳn ở đó.
- *Vì sao đúng:* lợi của một lần đổi được hưởng lại mỗi khi xe quay lại trạng thái đó, mỗi lần nhân thêm $\gamma$. Cột chồng ở L04-4-05 cho thấy $4/3 + 2/3 + 1/3 + \dots = 8/3$. Lưu ý ở L04-4-05 có phản ví dụ: khi một chỗ thiệt thì giá trị giảm cả ở trạng thái không bị đổi.
- *Khác mạch trước:* mạch 2–3 giữ nguyên chính sách và chỉ tính giá trị. Ở đây giá trị được dùng để so sánh hai chính sách.

**b) Cải thiện tham lam (CẢI-THIỆN-THAM-LAM)** (L04-4-06, 4-07)
- *Ý tưởng:* ở mỗi trạng thái, chọn hành động có giá trị nhìn trước lớn nhất theo bảng hiện có.
- *Kể bằng lời:* với mỗi trạng thái, tính cho từng hành động "thưởng ngay cộng $\gamma$ nhân giá trị trung bình của ô kế". Nếu hành động đang dùng đã đạt cực đại thì giữ nguyên (kể cả khi hòa). Nếu không thì đổi sang một hành động đạt cực đại.
- *Vì sao giải được:* ô cực đại không nhỏ hơn ô của hành động đang dùng, nên điều kiện "không chỗ nào thiệt" của định lý luôn đúng. Lý do ô của hành động đang dùng chính là $v_\pi(s)$ thì **không rút ra được từ trang chiếu (L04-4-06)**: trang chỉ ghi "Ô đậm ≥ ô viền", trong khi trên ảnh các ô cực đại được tô vàng chứ không in đậm. Trang không nói ô viền bằng cột $V$, và cũng không nói hiệu "ô vàng − ô viền" chính là $d(s)$.
- *Khác (a):* (a) kiểm tra một chính sách mới cho sẵn. Ở đây chính sách mới được sinh ra sao cho chắc chắn qua được phép kiểm đó.

**c) Lặp chính sách (LẶP-CHÍNH-SÁCH)** (L04-4-07 → 4-13)
- *Ý tưởng:* đánh giá chính xác, cải thiện tham lam, lặp lại cho tới khi chính sách không đổi.
- *Kể bằng lời:*
  1. Bắt đầu từ một chính sách tất định.
  2. Giải hệ tuyến tính để có đúng giá trị của nó.
  3. Cải thiện tham lam.
  4. Nếu không ô nào đổi thì dừng với nhãn "ổn định". Khi đó ô đang chọn ở mọi trạng thái đã đạt cực đại.
  5. Nếu có ô đổi thì đánh giá chính sách mới và lặp lại. Nếu hết ngân sách vòng thì trả chính sách đã đánh giá với nhãn "chưa chứng nhận".
- *Vì sao giải được:*
  - Mỗi vòng có đổi thì giá trị tăng chặt ở chỗ đổi, nên không gặp lại chính sách cũ. Chỉ có hữu hạn chính sách tất định ($2\cdot2=4$ với xe đua), nên thuật toán phải dừng (L04-4-10, 4-12).
  - Lúc dừng, $v_\pi(s)$ bằng cực đại của các giá trị nhìn trước, tức là thỏa phương trình tối ưu. Theo định lý chứng nhận của Bài 03, chính sách đó tối ưu (L04-4-11, 4-12).
  - Nội dung của định lý chứng nhận **không rút ra được từ trang chiếu (L04-4-12, dòng (3))**: trang chỉ ghi tên, em phải nhớ lại Bài 03.
- *Khác liệt kê:* xe đua cần 3 lần đánh giá thay vì 4; CartPole cần 6 vòng thay vì $2^{324}$ hệ.
- *Vì sao phải giải hệ chính xác:* L04-4-09 ghi "Đánh giá có ngưỡng: mất chứng nhận và bảo đảm dừng". **Không rút ra được từ trang chiếu (L04-4-09)** vì sao sai số đánh giá làm mất bảo đảm dừng. Câu này còn đọc được theo hai nghĩa: "mất cả chứng nhận lẫn bảo đảm dừng", hoặc "mất chứng nhận, còn bảo đảm dừng".

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Có dòng thay số? |
|---|---|---|
| Phương trình tối ưu (L04-4-01) | $p$ là xác suất sang $s'$ kèm thưởng $r$; $r+\gamma v(s')$ là thưởng ngay cộng phần còn lại có chiết khấu; $\max_a$ chọn hành động tốt nhất. Trang này không ghi nghĩa từng số hạng; em nhớ từ Bài 03 và L04-1-02. | Có (L04-4-11) |
| $d(s)=\sum_a\pi'(a\mid s)q_\pi(s,a)-v_\pi(s)$ (L04-4-04) | $q_\pi(s,a)$ là giá trị làm $a$ rồi theo $\pi$; trọng số là cách $\pi'$ chọn hành động; trừ $v_\pi(s)$ ra lợi của một bước đổi. | Có: $d=(4/3;0)$ |
| $v_{\pi'}-v_\pi\ge d\ge0$ (L04-4-04) | Lợi thật không nhỏ hơn lợi một bước. | Có: $(8/3;0)\ge(4/3;0)$ |
| $(I-\gamma P_{\pi'})^{-1}=\sum_k\gamma^kP_{\pi'}^k$ (L04-4-05) | Lợi $d$ được hưởng lại sau mỗi bước theo $\pi'$, mỗi lần nhân $\gamma$; mọi số hạng không âm. | Có (cột chồng). Có lỗi đánh số, xem L04-4-05 bên dưới. |
| $Q_V(s,a)$ (L04-4-06) | (1) thưởng của $a$; (2) "phần còn lại". Nhãn (2) mơ hồ, và trọng số $p(s',r\mid s,a)$ không có nhãn. | Có: $1+\tfrac12(-\tfrac23)=\tfrac23$ |
| $I\le\prod_s\lvert\mathcal A(s)\rvert$; giá trị tăng (L04-4-10) | Số vòng không vượt số chính sách tất định; giá trị không giảm và khác nhau qua các vòng. Trang không ghi chỉ số $i$ chạy tới đâu. | Có (hình 4 chấm) |
| Ổn định ⇒ $v_\pi(s)=\max_aQ_{v_\pi}(s,a)$ (L04-4-11) | Ô đang chọn đạt cực đại, nên giá trị bằng cực đại. | Có: $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$ |
| $\tfrac23n^3$, $O(n^2m)$ (L04-4-13) | Chi phí giải hệ và chi phí cải thiện mỗi vòng. **Không rút ra được từ trang chiếu (L04-4-13)**: trang không ghi $n,m$ là gì và không thay $n=324$. | Không |

**Những chỗ cần sửa trước:** L04-4-06 (nối "ô vàng − ô viền = $d$"), L04-4-09 (lý do phải đánh giá chính xác), L04-4-12 dòng (3) (định lý chứng nhận chỉ có tên), L04-4-13 (chi phí không có số).

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

### Cả bài

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| 1–3. Bài toán, ví dụ, ứng dụng có nguồn | L04-1-05, 1-06 (xe đua), 1-07 (Golabi, Rust, Simão); giới hạn của Bài 03 ($\tfrac23n^3$; có $\max$, chỉ kiểm được bảng cho sẵn, chưa rõ có nghiệm) ở L04-1-02 ✓ | Như cột trái; nhắc lại trong mạch ở L04-4-01, 4-02, 4-03 |
| 4. Tính chất | L04-2-01 → 2-04 ✓ | L04-4-04, 4-05 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| 6. Listing, rồi chạy tay hiện dần | L04-2-06, 2-07 ✓ | L04-4-07, 4-08 ✓ |
| 7. Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ |
| 8. Hội tụ và chi phí | L04-2-09, 2-10 ✓ | L04-4-10 → 4-13 ✓ (thiếu dòng thay số chi phí) |
| 9. Cải tiến (vòng rút gọn, giới hạn nêu bằng số) | Tại chỗ và thứ tự quét: L04-3-01 ("Nóng vẫn đọc 0 dù Mát đã có 2") ✓ | Lặp giá trị: L04-5-01 ("cần 9 lượt") ✓. Lặp chính sách tổng quát: L04-5-08; dòng dẫn không nêu số, số chỉ nằm trong hình. Bất đồng bộ: L04-5-09 ("736 lượt × 324 ô") ✓ |
| 10. Câu hỏi và bài tập | L04-2-11, 2-12; L04-3-06, 3-07 ✓ | L04-4-14, 4-15; L04-5-11, 5-12 ✓; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L04-5-13, 5-14) ✓ |

### Mạch 4
- Thứ tự là bài toán → ví dụ → ứng dụng → tính chất → ý tưởng → listing → chạy tay → cài đặt → hội tụ, tính đúng → chi phí → câu hỏi → bài tập. Đúng NT-RL-14.
- Không thiếu bước nào. Mạch 2 không có trang nhắc lại bài toán, ví dụ, ứng dụng, còn mạch 4 có; xem Câu hỏi cho tác giả.

### Ranh giới với Bài 02–03
- **Không định nghĩa lại khái niệm cũ:** $v_\pi$, $q_\pi$, phương trình tối ưu, $(I-\gamma P)^{-1}$ đều chỉ được nhắc lại (L04-4-01, 4-05). Khái niệm mới là $Q_V$ (L04-4-06) và "chính sách ổn định" (L04-4-11) ✓.
- **Giả thiết:** "MDP hữu hạn, $\gamma<1$" có ở L04-4-04, 4-07, 4-10, 4-11; "biết $p$" có ở L04-4-07 ✓. L04-4-03 ghi "Mô hình: từ mẫu", và lưu ý ở L04-4-13 đã giới hạn kết luận cho MDP 324 ô ✓.
- **Không giả thiết trước $v_*$ tồn tại:** sự tồn tại được suy ra từ lặp chính sách ở L04-4-11 (c) và 4-12 ✓. Còn hai chỗ dễ đọc nhầm:
  - L04-4-01 viết "Tìm $\pi$ có $v_\pi=v_*$" mà không nói rằng chưa biết có một $\pi$ đạt cực đại ở mọi trạng thái cùng lúc.
  - L04-4-12 (3) dựa vào định lý chứng nhận của Bài 03 nhưng không nêu nội dung.

---

## Góp ý theo trang và điểm trừ

### Mạch dẫn dắt
1. **L04-4-02 → 4-03 → 4-04 (điểm trừ, Mạch dẫn dắt).** L04-4-02 kết bằng "Đổi ở mọi bước: chưa có bảo đảm", và L04-4-04 trả lời câu đó ("Từ đổi một bước đến đổi hẳn"). L04-4-03 chen vào giữa mà không nối với câu hỏi đang mở. Thứ tự này do luật quy định, nên chỉ sửa chữ, không đổi chỗ trang: thêm vào L04-4-03 dòng "Mỗi vòng phải đổi hàng trăm ô cùng lúc" (vòng 1 ở L04-4-13 đổi 173 ô). Khi đó ứng dụng cũng đặt ra câu hỏi "đổi nhiều ô có an toàn không".
2. **L04-4-06 → 4-07 (điểm trừ, Mạch dẫn dắt).** Trang ý tưởng mới cho một bước cải thiện. Lý do phải *lặp* và điều kiện *dừng* chỉ xuất hiện lần đầu trong dòng "Đánh giá, cải thiện, lặp lại." ở trang listing. Đề xuất: thay dòng "Trực quan." ở L04-4-06 bằng "Trực quan. Tham lam thỏa giả thiết định lý; đánh giá lại rồi tham lam tiếp, tới khi không ô nào đổi."
3. **L04-4-03 trùng L04-1-08.** Con số $2^{324}$ đã có ở mạch 1. Dòng "Mốc: 43,6 bước" chỉ được dùng lại ở L04-4-13, cách 10 trang, mà ở đó không nhắc lại mốc này. Xem đề xuất cho L04-4-13.

### Hiểu trực quan thuật toán
4. **L04-4-06 (điểm trừ).** Nhãn "Ô đậm" không khớp hình: các ô cực đại được tô vàng, không in đậm. Trang không nói ô viền $=V(s)=v_\pi(s)$. Đề xuất:
   - đổi nhãn thành "ô vàng: tham lam · ô viền: đang chọn, bằng cột $V$";
   - thêm một dòng hiện dần: $d=(\tfrac23+\tfrac23;\ -\tfrac53+10)=(\tfrac43;\tfrac{25}3)\ge0$.

   Để giữ trần 40 âm tiết: đặt "thưởng" và "phần còn lại" ngay dưới ngoặc nhọn, bỏ dòng chú thích "(1) … · (2) …".
5. **L04-4-09 (điểm trừ).** Viết rõ: "Đánh giá có ngưỡng: mất cả chứng nhận lẫn bảo đảm dừng: sai số tạo $d(s)>0$ giả, có thể đổi qua lại." Câu này cũng cho thấy vì sao listing gọi ĐÁNH-GIÁ ("giải hệ") chứ không gọi ĐÁNH-GIÁ-LẶP.
6. **L04-4-08 (đề xuất).** Thêm một dòng hiện dần dưới bảng để nối lượt chạy tay với định lý:
   - vòng 1: $d=(\tfrac43;\tfrac{25}3)$, hiệu thật $(\tfrac83;12)$;
   - vòng 2: $d=(1;0)$, hiệu thật $(\tfrac32;\tfrac12)$.

   Vòng 2 cho thấy Nóng vẫn tăng dù $d(\mathrm N)=0$, đúng nghĩa của "$\ge d$". Thêm nữa, "V như bảng mở đầu" nên ghi rõ thành "V: bảng bốn chính sách của xe đua".

### Trực quan hóa
7. **Vòng lặp chưa được vẽ (điểm trừ; L04-4-06 hoặc 4-07).** Đề xuất một sơ đồ vòng nhỏ:
   - hai hộp $\pi$ và $V$;
   - mũi tên "ĐÁNH-GIÁ (giải hệ)" từ $\pi$ sang $V$, mũi tên "CẢI-THIỆN-THAM-LAM" từ $V$ sang $\pi'$;
   - một nhánh ra "π′ = π: ổn định".

   L04-4-07 đã kín hai cột mã giả. Nên đặt sơ đồ thay cho dòng "Trực quan." ở L04-4-06, hoặc dùng trang để trống sau khi gộp L04-4-03 (mục 10).
8. **L04-4-07 (nit).** "Đầu ra" ở cột trái lại đọc trước "Đầu vào" ở cột phải. Nên đổi chỗ.
9. **L04-4-10 (đề xuất).** Hình mặt phẳng rất tốt. Hai chỉnh nhỏ:
   - ghi "với $i<I$" cho dòng $v_{\pi^{(i+1)}}\ge v_{\pi^{(i)}}$;
   - thêm thẻ "không quay lại" cạnh mũi tên, và ghi chú "$\pi_2$: không ghé".
10. **L04-4-13 (điểm trừ, Trực quan hóa và Liên kết ví dụ–toán).** Thêm cạnh biểu đồ ô đổi một biểu đồ ngang ba thanh:
    - mốc "đẩy theo chiều nghiêng" 43,6;
    - lặp chính sách 343,4;
    - trần 500.

    Thêm dòng thay số: "$n=324$: giải hệ $\approx2{,}3\cdot10^7$ mỗi vòng; 6 vòng $\approx1{,}4\cdot10^8$, so với $2^{324}$ hệ". Đổi lại, gộp L04-4-03 thành một dòng ở L04-4-01, chẳng hạn "CartPole rời rạc hóa: 324 ô, $2^{324}$ ứng viên; mô hình ước từ mẫu". Việc gộp này đụng luật về bước "ứng dụng"; xem Câu hỏi cho tác giả. Nếu giữ L04-4-03 thì vẫn thêm thanh mốc vào L04-4-13.

### Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh
11. **L04-4-05 (điểm trừ nhỏ).** Đánh số lệch: ghi chú "1. Nghịch đảo của Bài 03" nói về dòng đầu, nhưng nhãn (1) lại nằm ở dòng định nghĩa $d$. Nên chuyển nhãn (1) lên dòng đầu. Ở phần Lưu ý, ghi số cụ thể: "$d=(-\tfrac34;0)$".
12. **L04-4-12 (3) (điểm trừ, Cân bằng trực giác–chứng minh).** Bước then chốt chỉ được dẫn tên "Định lý chứng nhận của Bài 03". Đề xuất thay bằng một dòng dùng chính đẳng thức của L04-4-05 theo chiều ngược:

    $v_\pi=T_*v_\pi\Rightarrow T_{\pi'}v_\pi\le v_\pi\Rightarrow v_{\pi'}-v_\pi=\sum_k\gamma^kP_{\pi'}^k(T_{\pi'}v_\pi-v_\pi)\le0$ với mọi $\pi'$.

    Như vậy phép chứng minh tồn tại nằm gọn trong mạch, không giả thiết gì về $v_*$. Trang này có trần 50, hiện còn trống khoảng 25 âm tiết.
13. **L04-4-01 (đề xuất).** Đổi dòng nhắc lại thành: "Nhắc lại: Bài 03 kiểm được một bảng cho sẵn, chưa rõ có $\pi$ đạt $v_*$ ở mọi trạng thái cùng lúc." Dòng này khớp với (c) của L04-4-11 và với trang "Vấn đề trung tâm".
14. **L04-4-06 (nit).** "(2) phần còn lại" nên ghi thành "(2) giá trị ô kế theo $V$, chiết khấu".

---

## Câu hỏi cho tác giả

1. **NT-RL-14, bước 1–3 trong mạch thuật toán.** Mạch 4 nhắc lại bài toán, ví dụ và ứng dụng (L04-4-01 → 4-03), còn mạch 2 vào thẳng tính chất. Có cần thống nhất không? Nếu luật cho phép bỏ bước "ứng dụng" trong mạch thuật toán khi mạch 1 đã có, thì gộp L04-4-03 vào L04-4-01 và 4-13 sẽ liền mạch hơn. Tôi không trừ điểm vì việc giữ thứ tự này.
2. **Nguồn ứng dụng ở L04-4-03.** Trang chỉ dẫn notebook của học phần. Có nên thêm nguồn gốc bài toán CartPole (Barto, Sutton và Anderson, 1983) để thỏa "ứng dụng có nguồn" không?
3. **Định lý chứng nhận ở Bài 03 (kiểm vòng lập luận).** Ở L04-6-03, hàng 4 được chứng minh bằng đẳng thức (3) của định lý cải thiện, vốn chỉ có ở mạch này. Nếu định lý chứng nhận của Bài 03 cũng cần đẳng thức đó, thì L04-4-12 (3) dẫn ngược về một kết quả chưa chứng minh. Xin xác nhận Bài 03 đã chứng minh định lý chứng nhận độc lập. Nếu không, nên dùng đề xuất ở mục 12.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: mục đích (tìm π tối ưu không liệt kê) và lý do (đánh giá chưa chỉ ra π tốt hơn, $2^{324}$ ứng viên, phương trình tối ưu chưa rõ có nghiệm) kể lại được từ L04-4-01, 4-03 và trạm dừng L04-4-11 (c), 4-13. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước và lý do kể lại được, nhưng mắt xích "tham lam ⇒ $d\ge0$" ở L04-4-06 phải đoán (nhãn "ô đậm" lệch hình) và lý do phải đánh giá chính xác ở L04-4-09 không có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đúng NT-RL-14, mỗi trang đẩy câu hỏi thêm một bước, còn L04-4-03 cắt ngang câu hỏi mở của 4-02 và việc "lặp tới khi ổn định" chưa được dẫn trước listing. |
| Trực quan hóa | 8 | Mốc 8: cây nhìn trước, cột chồng chuỗi $\gamma^k$ và mặt phẳng bốn chính sách mang ý chính, nhưng vòng đánh giá–cải thiện và so sánh mốc–kết quả trên CartPole chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $d$, chuỗi Neumann, $Q_V$, chặn số vòng và điều kiện ổn định đều có dòng thay số xe đua, còn công thức chi phí ở L04-4-13 thiếu dòng thay $n=324$ và số hạng (2) của $Q_V$ có nhãn mơ hồ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý cải thiện và dừng hữu hạn có cả trực giác lẫn ý tưởng chứng minh, còn bước "ổn định ⇒ tối ưu" chỉ dẫn tên định lý của Bài 03 mà không có dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing có chú thích nối với một tính chất (giải hệ, thỏa giả thiết định lý, hòa: giữ, đổi: $d>0$, chứng nhận cực đại, ngân sách $\ge\prod_s\lvert\mathcal A(s)\rvert$). |
