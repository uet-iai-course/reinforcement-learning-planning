# Nhận xét của Claude CLI (thay Codex): mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-01, L04-3-02, L04-3-03, L04-3-04, L04-3-05, L04-3-06, L04-3-07).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Cập nhật tại chỗ và thứ tự quét" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/3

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L04-3-00, L04-3-01, L04-3-02, L04-3-03, L04-3-04, L04-3-05, L04-3-06, L04-3-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 3, "Cập nhật tại chỗ và thứ tự quét" (L04-3-00 → L04-3-07)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 8 trang, cùng những gì các mạch trước đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 2, mỗi lượt quét đồng bộ tính bảng mới hoàn toàn từ bảng cũ. Vì vậy trong lượt đầu, Nóng vẫn đọc giá trị 0 của Mát, dù Mát vừa tính ra 2 (L04-3-01). Mạch này cho mỗi ô ghi đè ngay lên một bảng duy nhất theo một thứ tự quét. Sau đó mạch chứng minh cách này vẫn hội tụ về $v_\pi$, với cùng hệ số co $\gamma$ và cùng quy tắc dừng theo $\Delta$ (L04-3-04). Cuối cùng mạch cho thấy thứ tự quét làm đổi tốc độ: trên xe đua cần 7 lượt thay vì 9; trên dãy năm ô, quét ngược cần 1 lượt thay vì 4 (L04-3-05).

- **Kể được:** "vì sao cần" nhìn thấy trên trục số ở L04-3-01: tại chỗ cho 3/2, gần đích 5/2 hơn giá trị 1 của đồng bộ.
- **Không rút ra được từ trang chiếu (L04-3-01):** giới hạn của đồng bộ chưa được nêu như một chi phí, tức số lượt phải chạy. Trang chỉ so một ô sau một lượt. Con số 9 lượt mãi đến L04-3-05 mới xuất hiện.

### 2. Các phương pháp

**(a) ĐÁNH-GIÁ-TẠI-CHỖ**

- **Ý tưởng:** ô nào đã có giá trị mới trong lượt thì các ô sau dùng ngay giá trị đó, thay vì chờ hết lượt.
- **Các bước, kể bằng lời:**
  - Bắt đầu từ bảng toàn 0.
  - Đi qua các trạng thái theo thứ tự cho trước, mỗi trạng thái đúng một lần.
  - Ở mỗi trạng thái, tính giá trị nhìn trước một bước theo $\pi$. Phép tính đọc bảng đúng như nó đang là: ô đã đi qua trong lượt này mang giá trị mới, ô chưa đi qua mang giá trị cũ.
  - So giá trị vừa tính với giá trị cũ của ô và giữ lại độ đổi lớn nhất. Sau đó ghi đè ngay.
  - Hết lượt thì đếm thêm một lượt. Dừng khi độ đổi lớn nhất không vượt ngưỡng, hoặc khi hết ngân sách.
- **Vì sao giải được bài toán 1:** một lượt là một ánh xạ $G_\pi$. Bảng $v_\pi$ đứng yên dưới $G_\pi$, và $G_\pi$ kéo hai bảng lại gần nhau ít nhất $\gamma$ lần (L04-3-04). Vì vậy lặp $G_\pi$ hội tụ về $v_\pi$ như ở mạch 2, và $\Delta$ chặn sai số giống phần dư.
- **Khác đánh giá lặp ở chỗ:**
  - chỉ giữ một bảng;
  - đọc giá trị mới nhất;
  - đo $\Delta$ ngay trong lượt;
  - trả về bảng cuối lượt;
  - kết quả phụ thuộc thứ tự quét: Mát trước Nóng cho Mát = 2 (L04-3-03), Nóng trước Mát cho 9/4 (L04-3-06).
- **Không rút ra được từ trang chiếu:**
  - (i) Vì sao bảng trả về có chặn $\gamma\Delta/(1-\gamma)$ (chú thích ở L04-3-02). L04-3-04 chỉ nói "còn gần hơn", không có dòng nào dùng (a) với $U=v_\pi$.
  - (ii) Vì sao phải tính $\Delta$ trước khi ghi đè. Listing đặt đúng thứ tự nhưng không nói lý do; dòng $\Delta$ cũng không được tô là dòng đổi (L04-3-02).
  - (iii) Vì sao cách này nhanh hơn trong khi "cùng hệ số co $\gamma$". Câu hỏi này bị đẩy sang Bài tập (c) ở L04-3-07; giữa L04-3-04 và L04-3-05 không có lời giải thích.
  - (iv) Con số "7 lượt" trên xe đua không có đường tính, và trang không ghi đó là thứ tự nào (L04-3-05).

**(b) Quét ngược hướng chuyển (chọn thứ tự quét)**

- **Ý tưởng:** chọn thứ tự sao cho mỗi ô đọc ô kế tiếp của nó sau khi ô kế tiếp đã được ghi.
- **Các bước:** trên dãy năm ô, bắt đầu từ c4 sát đích. c4 đúng ngay (10). c3 đọc c4 vừa ghi nên cũng đúng (8). Cứ thế lùi về, hết một lượt thì mọi ô đều đúng. Quét xuôi thì c3 đọc c4 khi c4 chưa được ghi, nên mỗi lượt chỉ có thêm một ô đúng: 4 lượt, như đồng bộ.
- **Vì sao:** giá trị đúng lan theo chiều ngược với chiều chuyển. Quét cùng chiều lan thì giá trị đúng lan hết trong một lượt.
- **Khác (a) ở chỗ:** phép gán giữ nguyên, chỉ đổi thứ tự.
- **Không rút ra được từ trang chiếu (L04-3-05):** khi chuyển đi cả hai chiều như ở xe đua (Mát ↔ Nóng), "ngược hướng chuyển" là thứ tự nào, và vì sao ở đó chỉ lợi được 2 lượt.

### 3. Các công thức chính

| Trang | Công thức | Kể lại thành phần | Chỗ thiếu |
|---|---|---|---|
| L04-3-01 | $1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ | 1 là thưởng của "chậm" ở Nóng; ½ ngoài ngoặc là $\gamma$; ½·2 là xác suất sang Mát nhân giá trị Mát vừa ghi; ½·0 là xác suất ở lại Nóng nhân giá trị cũ. Kết quả ghi đè ô Nóng. | Đủ. Nhãn ghi ngay dưới công thức. |
| L04-3-02 | $x\leftarrow\sum_a\pi(a\mid s)\sum p(s',r\mid s,a)[r+\gamma V(s')]$ | Kỳ vọng của thưởng cộng $\gamma$ nhân giá trị ô kế, đọc từ bảng hiện thời; giống $T_\pi$ của 2-01. | Đủ nhờ 2-01. |
| L04-3-02 | $\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$ | Độ đổi lớn nhất trong lượt, so với giá trị trước khi ghi. | "Trước khi ghi đè" chỉ suy được từ thứ tự dòng. |
| L04-3-02 | ▷ sai số ≤ $\gamma\Delta/(1-\gamma)$ | Chặn sai số của bảng trả về. | **Không rút ra được từ trang chiếu** (L04-3-02, L04-3-04): thừa số $\gamma$ đến từ đâu. |
| L04-3-03 | $V(\mathrm M)\leftarrow 2+\tfrac12(\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N))$ | 2 là thưởng của "nhanh"; ½ là $\gamma$; hai số ½ trong ngoặc là xác suất về Mát/Nóng. | Hai vế phải giống hệt nhau; muốn biết dòng thứ hai đọc $V(\mathrm M)$ mới phải nhìn cột "đọc" tô vàng. Cột "đồng bộ" thật ra là *sai số* của đồng bộ, nhưng tiêu đề cột không ghi như vậy. |
| L04-3-03 | $G_\pi$ khác $T_\pi$ | Bảng vào, bảng ra sau một lượt tại chỗ. | Ký hiệu không cho thấy $G_\pi$ phụ thuộc thứ tự quét. |
| L04-3-04 | (a) $\lVert G_\pi U-G_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ | Sau một lượt tại chỗ, độ lệch lớn nhất giữa hai bảng nhỏ đi ít nhất $\gamma$ lần. Hệ quả: lặp lại thì mọi bảng đầu dồn về một điểm. | Dòng ví dụ dùng $U$ và $V$ mà không nói chúng là gì. Phải lấy $U=(4;0)$, $V=0$ từ 2-02. |
| L04-3-04 | (b) $G_\pi v_\pi=v_\pi$ | $v_\pi$ đứng yên dưới $G_\pi$. | **Không rút ra được từ trang chiếu** (L04-3-04): vì sao (mỗi phép gán tại $v_\pi$ chính là phương trình Bellman). |
| L04-3-04 | (b) $\lVert V-v_\pi\rVert_\infty\le\Delta/(1-\gamma)$ | Độ đổi đo được của một lượt, nhân 2 (vì $\gamma=\tfrac12$), chặn sai số của bảng đầu lượt; ví dụ 7/2 ≤ 4. | Không có dòng "chứng minh như phần dư, thay $T_\pi$ bằng $G_\pi$". |

---

## Vấn đề theo trang và đề xuất

### L04-3-01, Ý tưởng
- **Mạnh:** hình hai khung (đồng bộ: 2 bảng; tại chỗ: 1 bảng) có mũi tên "đọc cũ"/"đọc mới". Cập nhật tính tay có nhãn từng số hạng. Trục số $V(\text{Nóng})$ cho thấy tại chỗ gần đích hơn.
- **Vấn đề 1:** giới hạn của thuật toán trước chưa được nêu bằng một con số chi phí. Câu dẫn chỉ có "Nóng vẫn đọc 0 dù Mát đã có 2".
- **Đề xuất 1:** đổi câu dẫn thành *"Đồng bộ, 9 lượt: Nóng đọc 0 dù Mát đã có 2."* Thêm khoảng 2 âm tiết. Con số 9 sinh viên đã biết từ 2-07/2-10.
- **Vấn đề 2:** dòng định nghĩa đưa vào hai thuật ngữ mới cùng lúc (cập nhật tại chỗ, thứ tự quét).
- **Đề xuất 2:** chuyển "(sweep order)" sang dòng Đầu vào của L04-3-02, nơi thứ tự quét đã được giới thiệu chính thức. Trang 3-01 bớt khoảng 6 âm tiết, còn khoảng 24/30.

### L04-3-02, Thuật toán
- **Đề xuất 1:** tô cả dòng `Δ ← max{Δ, |x − V(s)|}`, vì đây cũng là dòng đổi so với ĐÁNH-GIÁ-LẶP. Đổi chú thích thành `▷ so với giá trị cũ, trước khi ghi đè`. Chữ trong `<pre>` không tính âm tiết, số dòng giữ nguyên.
- **Đề xuất 2:** đổi chú thích dòng trả về thành `▷ sai số ≤ γΔ/(1−γ): (a) với U = vπ`. Như vậy chú thích gắn vào mệnh đề ở 3-04 thay vì đứng một mình.
- **Lưu ý:** 2-08 đã dặn "Trả $V$, bảng mà chặn phần dư áp dụng", nhưng ở đây trả bảng cuối lượt. Sinh viên sẽ thắc mắc vì sao lại khác. Đề xuất 2 và lời Kết luận sửa ở 3-04 trả lời đúng chỗ này.

### L04-3-03, Chạy tay
- Mọi số đều đúng. Đã kiểm: 23/8, 67/32, các sai số, Δ = 2 và Δ = 7/8.
- **Đề xuất 1:** đổi tiêu đề cột "đồng bộ" thành "sai số đồng bộ".
- **Đề xuất 2:** viết dòng $G_\pi$ thành *"Một lượt là ánh xạ $G_\pi$, phụ thuộc thứ tự, khác lượt đồng bộ $T_\pi$."*
- **Đề xuất 3:** thêm một dòng hiện dần: *"Lượt 2: sai số lớn nhất 5/8, đồng bộ 3/4."* Dòng này lần đầu cho thấy lợi ích tính theo chuẩn $\infty$. Ở lượt 1 cả hai cách đều có sai số lớn nhất 3/2, nên sinh viên dễ tưởng là không có lợi gì. Tổng khoảng 36/40 âm tiết.

### L04-3-04, Hội tụ
- **Vấn đề 1:** dòng ví dụ đầu tiên dùng $U$, $V$ chưa được gán. **Đề xuất:** mở dòng bằng "$U=(4;0),\ V=0:$" (nằm trong công thức, không thêm âm tiết).
- **Vấn đề 2:** ý tưởng chứng minh chưa nêu bất biến, tức điều làm (a) đúng: ô vừa gán chỉ đọc các ô lệch không quá $\lVert U-V\rVert_\infty$. Còn (b) thì không có ý tưởng chứng minh nào.
- **Đề xuất (giữ trang không hình, trần 50):** thay hai câu cuối bằng:
  - *"Ý tưởng chứng minh. Ô vừa gán đọc các ô lệch không quá $\lVert U-V\rVert_\infty$, rồi nhân $\gamma$; $v_\pi$ đứng yên vì thỏa Bellman."*
  - *"Kết luận: bảng trả về sai số không quá $\gamma\Delta/(1-\gamma)$."*

  Tổng khoảng 46/50. Chuỗi $(4;0)\to(1;0)\to(1;\tfrac14)$ ngay phía trên khi đó minh họa đúng bất biến này: ở bước N, ô Nóng đọc Mát đã gán (lệch 1) và Nóng chưa gán (lệch 0).
- **Mật độ:** nếu ba dòng số (bấm 1–3) là ba công thức hiển thị riêng thì trang có 4, vượt trần 2. Nên gộp thành một khối `aligned` có ba hàng (xem Câu hỏi cho tác giả 2).

### L04-3-05, Thứ tự quét
- **Mạnh:** hình dãy năm ô rất tốt. Vùng "đã đúng" lùi một ô mỗi hàng, có hai mũi tên "đọc ô vừa ghi" và "đọc ô chưa ghi". Mọi số đã kiểm, đều đúng.
- **Vấn đề 1:** "tại chỗ 7 lượt, đồng bộ 9" không có đường tính và không nói thứ tự nào. Chuyển từ 3-04 ("cùng hệ số co") sang 3-05 ("đổi tốc độ") thì nghịch lý không được giải thích.
- **Đề xuất (hình mới, khung trái nhỏ):** thay câu dẫn bằng biểu đồ "Xe đua, Mát trước Nóng: sai số lớn nhất theo lượt", trục dọc theo log.
  - Đường đồng bộ: 3,5; 1,5; 0,75; 0,38; 0,19; 0,094; 0,047; 0,023; 0,012; 0,006.
  - Đường tại chỗ: 3,5; 1,5; 0,63; 0,26; 0,11; 0,044; 0,018; 0,007.
  - Vạch ngang 0,01. Đánh dấu "tại chỗ: 7 lượt", "đồng bộ: 9 lượt". Đường đứt "chặn $\gamma^k$".

  Không vẽ thứ tự Nóng trước Mát, để Bài tập 3-07 vẫn còn việc cho sinh viên làm.
- **Đề xuất (dòng chữ):** dưới hình thêm *"Nhận xét. Xe đua chuyển hai chiều: chỉ lợi 2 lượt."* Tổng khoảng 22/30. Dòng này nối hai ví dụ: chuyển một chiều thì quét ngược lợi nhiều, chuyển hai chiều thì lợi ít.
- **Vấn đề 2:** nhãn "−1 mỗi bước, +10 vào đích" mơ hồ, vì $V(c_4)=10$ cho thấy bước vào đích không bị trừ 1. **Đề xuất:** ghi "bước vào đích: +10".

### L04-3-06, Câu hỏi
- Câu hỏi tốt, kiểm đúng chỗ phụ thuộc thứ tự quét. Đáp án 9/4 đúng. Không cần sửa.

### L04-3-07, Bài tập
- **Vấn đề:** ở mục (c), "Kết quả (b)" dễ bị đọc nhầm thành mệnh đề (b) ở 3-04.
- **Đề xuất:** viết *"Các sai số ở mục b có trái với hệ số co chung $\gamma$ không?"*
- **Gợi ý thêm:** khi có biểu đồ ở 3-05, câu (c) trở thành phép kiểm thật: sinh viên so tỉ số giảm sai số của mình với $\gamma$.

### Chi phí (cả mạch)
- Thiếu một dòng đánh giá chi phí. **Đề xuất:** sửa câu dẫn ở 3-02 thành *"Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai; mỗi lượt vẫn $O(n^2m)$."*

---

## Kiểm trình tự NT-RL-14 cho Bài 04 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| Giới hạn của Bài 03 | 1-02: $\tfrac23n^3$; có max, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm | (chung) | ✓ |
| 1. Bài toán | 1-05 | 1-05, 4-01 | ✓ |
| 2. Ví dụ (xe đua) | 1-06 | 1-06, 4-02 | ✓ Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-07 (Golabi, Rust, Simão) | 4-03 (nguồn chỉ là notebook của học phần) | Ngoài mạch 3, không chấm |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | ✓ |
| 5. Ý tưởng, cập nhật tính tay | 2-05 | 4-06 | ✓ |
| 6. Thuật toán (listing) | 2-06 | 4-07 | ✓ |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | ✓ |
| 8. Cài đặt | 2-08 | 4-09 | ✓ |
| 9. Hội tụ và chi phí | 2-09, 2-10 | 4-10 → 4-13 | ✓ |
| 10. Cải tiến | Mạch 3 (tại chỗ, thứ tự) | Mạch 5 (lặp giá trị, tổng quát, bất đồng bộ) | ✓ Đúng vị trí theo NT-RL-14 |
| Câu hỏi / Bài tập | 2-11 / 2-12; 3-06 / 3-07 | 4-14 / 4-15; 5-11 / 5-12 | ✓ |
| Bài tập tổng hợp có Lời giải | — | 5-13, 5-14, cuối mạch nội dung cuối | ✓ |
| Tồn tại $v_*$ | Mạch 3 không dùng $v_*$ | 4-11(c), 5-06(a) "có nhờ ổn định" | ✓ Không bước nào giả thiết trước |

Giả thiết $\gamma<1$, MDP hữu hạn, biết $p$ được ghi ở 1-02 và lặp lại trong Mệnh đề ở 3-04 ✓. Mạch 3 chỉ nhắc lại $v_\pi$ và phương trình Bellman, không định nghĩa lại ✓.

**Vòng rút gọn của mạch 3** (giới hạn bằng một con số → ý tưởng → chỗ thay đổi → kết quả):

| Khâu | Trang | Đánh giá |
|---|---|---|
| Giới hạn bằng một con số | 3-01 | ⚠ Chỉ có một ô sau một lượt (1 so với 3/2), chưa có số lượt |
| Ý tưởng | 3-01 | ✓ |
| Chỗ thay đổi | 3-02, các dòng tô | ✓ Thiếu tô dòng $\Delta$ |
| Kết quả | 3-05 | ⚠ "7 so với 9" không có đường tính; chuyển từ 3-04 sang 3-05 thiếu lý do |

Hai chỗ ⚠ là điểm trừ của tiêu chí "Mạch dẫn dắt".

---

## Câu hỏi cho tác giả

1. **L04-3-05, TB25:** hình dãy năm ô có bốn hàng số của lượt quét xuôi. Đây có còn là "hình kết quả, không tính tay" theo quyết định của điều phối viên không, hay đã là lần tính tay thứ hai trên một ví dụ khác? Báo cáo không trừ điểm, vì xe đua chuyển hai chiều nên không thể hiện được hiệu ứng "quét ngược hướng chuyển".
2. **L04-3-04, mật độ:** ba dòng số (bấm 1–3) được `deck_lint.py` tính là một công thức hiển thị (bảng) hay ba? Nếu là ba thì trang có 4 công thức, vượt trần 2. Cách sửa trong luật là gộp thành một khối `aligned`.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: thấy vì sao cần nhờ trục số ở 3-01 và kết quả ở 3-05, nhưng giới hạn của đồng bộ chưa được nêu bằng số lượt ở đầu mạch. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước và lý do hội tụ, nhưng chặn $\gamma\Delta/(1-\gamma)$ của bảng trả về (3-02) và lý do nhanh hơn dù cùng $\gamma$ (3-04/3-05) không rút ra được từ trang. |
| Mạch dẫn dắt | 8 | Mốc 8: các trang đi đúng vòng rút gọn, nhưng giới hạn ở 3-01 thiếu con số chi phí, và chỗ chuyển 3-04 → 3-05 ("cùng hệ số co" → "đổi tốc độ") thiếu lý do. |
| Trực quan hóa | 8,5 | Mốc 8: hình ở 3-01 và 3-05 mang ý chính rất tốt, nhưng quá trình độ lệch lan theo từng ô ở 3-04 và so sánh tốc độ trên xe đua ở 3-05 vẫn chỉ viết bằng chữ và số. |
| Liên kết ví dụ–toán | 8 | Mốc 8: thay số xe đua đầy đủ ở 3-01, 3-03, 3-04, nhưng $U$, $V$ ở dòng ví dụ 3-04 chưa được gán, và con số 7 lượt ở 3-05 không có đường tính. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: (a) có ý tưởng chứng minh kèm chuỗi số, còn (b), cả $G_\pi v_\pi=v_\pi$ lẫn chặn qua $\Delta$, chỉ có dòng kiểm số mà không có ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng tô của listing gắn với ý tưởng ở 3-01 và mệnh đề ở 3-04, trừ chú thích "sai số ≤ γΔ/(1−γ)" chưa được suy ra và việc chọn thứ tự quét chỉ có ví dụ dãy năm ô. |
