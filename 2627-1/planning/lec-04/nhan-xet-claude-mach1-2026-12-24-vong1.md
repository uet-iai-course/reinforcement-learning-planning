# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 04", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 04" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/1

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát: Học tăng cường · Bài 04, mạch 1 (Mở đầu): L04-1-01 → L04-1-09

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh 9 trang và chữ trên trang. Sinh viên đã học Bài 01–03 và biết các mạch sau qua `cac-mach-khac.md`. Riêng phần kể lại này không dùng kiến thức từ các mạch sau.)*

### 1. Ý đồ của phần này

Bài 03 để lại hai phương trình Bellman. Phương trình kỳ vọng là tuyến tính nên giải được bằng một hệ phương trình, nhưng tốn khoảng $\tfrac23n^3$ phép tính: số trạng thái gấp 10 thì công gấp 1000. Phương trình tối ưu có $\max$ nên phi tuyến. Với nó, Bài 03 chỉ kiểm được một bảng cho sẵn và chưa biết phương trình có nghiệm hay không. Muốn tìm bằng cách liệt kê thì phải giải $\prod|\mathcal A(s)|$ hệ; với CartPole 324 ô là $2^{324}$ hệ, không khả thi.

Phần này đặt hai bài toán, khi MDP hữu hạn, biết $p$ và $\gamma<1$: tính $v_\pi$ cho một $\pi$ cho trước, và tìm $\pi_*$. Phần này đi từ lời nhắc hai phương trình (1-02), qua hai bài toán và cái giá của cách giải cũ (1-05), ví dụ xe đua (1-06), ứng dụng thật (1-07) và con số bùng nổ trên CartPole (1-08), tới câu hỏi trung tâm (1-09): phép lặp nào giải được cả hai bài toán.

### 2. Các phương pháp xuất hiện trên trang

Mạch mở đầu chưa có thuật toán của bài. Trên trang có ba cách giải cũ và một gợi ý về cách mới.

**a) Giải hệ tuyến tính để đánh giá chính sách (1-02, 1-05)**
- Ý tưởng: phương trình của $v_\pi$ tuyến tính, nên viết $n$ phương trình cho $n$ ẩn rồi khử.
- Các bước bằng lời: với mỗi trạng thái, viết giá trị của nó bằng trung bình (theo chính sách và xác suất chuyển) của "thưởng cộng chiết khấu nhân giá trị kế". Gom lại thành hệ, rồi giải.
- Vì sao giải được: không có $\max$, nên nghiệm là duy nhất và tính trực tiếp được.
- Khác gì cách trước: chưa có cách trước. Giới hạn là chi phí bậc ba.
- **Không rút ra được từ trang chiếu (1-02):** $n$ là gì. Trang 1-02 viết "$\tfrac23n^3$" mà không có dòng ký hiệu. Phải sang 1-05 ("giải hệ $n$ ẩn") mới đoán được $n$ là số trạng thái.

**b) Liệt kê để tìm chính sách tối ưu (1-05, 1-06, 1-08)**
- Ý tưởng: thử mọi chính sách tất định, đánh giá từng cái, rồi so sánh.
- Các bước bằng lời: chọn một hành động cho mỗi trạng thái, giải hệ của chính sách đó, ghi bảng giá trị, lặp lại với mọi tổ hợp, rồi chọn chính sách có giá trị lớn nhất ở mọi trạng thái.
- Vì sao giải được: cố định hành động thì bỏ được $\max$, mỗi tổ hợp chỉ còn là một hệ tuyến tính.
- Khác gì (a): phải giải nhiều hệ thay vì một, nên số hệ tăng theo hàm mũ.
- **Không rút ra được từ trang chiếu:**
  - (1-05) Trang có "có max: phi tuyến" và "liệt kê $\prod|\mathcal A(s)|$ hệ", nhưng không nói vì sao bỏ $\max$ lại sinh ra một hệ cho mỗi tổ hợp.
  - (1-06) Không có chữ nào nói bảng bốn chính sách chính là phép liệt kê trên xe đua (4 hệ 2 ẩn). Mô tả hình trong `mach.md` có "2 · 2 = 4 chính sách", nhưng ảnh không có dòng này.
  - (1-05, 1-06) Không nói phải làm gì nếu không có chính sách nào thắng ở mọi trạng thái.

**c) Kiểm một ứng viên bằng phương trình tối ưu (1-02, 1-06)**
- Ý tưởng: thế bảng của ứng viên vào vế phải có $\max$. Nếu nhận lại đúng bảng đó thì ứng viên đạt yêu cầu.
- Các bước bằng lời: ở Mát, tính giá trị nhìn trước của "chậm" và của "nhanh" theo bảng của $\pi_1$, lấy cái lớn hơn và so với giá trị của $\pi_1$ ở Mát. Làm tương tự ở Nóng.
- Vì sao giải được: chỉ kiểm, không tìm được ứng viên. Đúng như giới hạn "chỉ kiểm bảng cho sẵn".
- Khác gì (b): mỗi lần kiểm chỉ cần một phép tính, nhưng phải có ứng viên trong tay.
- **Không rút ra được từ trang chiếu (1-06):**
  - "Kết luận: $\pi_1$ tối ưu" dựa vào bảng (thắng ba chính sách tất định kia) hay vào phép kiểm $\max$? Trang không nêu định lý chứng nhận của Bài 03.
  - Kết luận này cũng không được đặt cạnh câu "chưa rõ tồn tại" ở 1-05.

**d) Gợi ý "thế vào vế phải, lặp" (1-05, 1-09)**
- Ý tưởng: không giải hệ, mà lấy một bảng, thế vào vế phải để được bảng mới, rồi lặp lại.
- **Không rút ra được từ trang chiếu (1-05):** bắt đầu từ bảng nào, khi nào dừng, và với phương trình có $\max$ thì lặp ra sao. Mấy điều này để dành cho các mạch sau là hợp lý.
- Tuy vậy, trên 1-06 đã có sẵn một lần "thế vào vế phải": thế $v_{\pi_1}$ vào và nhận lại chính $v_{\pi_1}$. Trang không chỉ ra điều đó, nên sinh viên không nối được gợi ý này với một phép tính cụ thể.

### 3. Các công thức chính

**Phương trình Bellman kỳ vọng (1-02)**
- $v_\pi(s)$ (lục) là giá trị cần tính ở $s$.
- $\sum_a\pi(a\mid s)$ (tím, tô vàng) lấy trung bình theo xác suất chọn hành động.
- $p(s',r\mid s,a)$ là xác suất sang $s'$ và nhận thưởng $r$.
- $r$ (cam) là thưởng ngay.
- $\gamma\,v_\pi(s')$ (lam nhân lục) là giá trị ở trạng thái kế, đã chiết khấu.
- Dòng chú giải màu cuối trang giúp đọc được hết các thành phần. Kể lại được.

**Phương trình tối ưu (1-02)**
- Giống phương trình trên, chỉ đổi trung bình theo chính sách thành $\max_a$ (tô vàng), tức là chọn hành động tốt nhất.
- $v$ không có chỉ số là một bảng chưa biết. Cách viết này đúng ý "chưa rõ có nghiệm". Kể lại được.

**$\tfrac23n^3$ (1-02, 1-05)**
- Đây là số phép tính để giải hệ $n$ ẩn. Dòng "n gấp 10: gấp 1000" cho thấy ý nghĩa của mũ 3.
- $n$ chưa được định nghĩa trên 1-02.

**$\prod|\mathcal A(s)|$ (1-05)**
- Đây là số chính sách tất định, tức số hệ phải giải khi liệt kê.
- Không có chỉ số $s$ dưới $\prod$.
- **Không rút ra được từ trang chiếu (1-05, 1-06):** dòng thay số trên xe đua ($2\cdot2=4$). Chỉ trên 1-08 mới thấy $2^{324}$.

**Hai dòng kiểm trên xe đua (1-06)**
- Dòng Mát:
  - $\max\{1+\tfrac12\cdot\tfrac72,\ 2+\tfrac12\cdot3\}$.
  - Số 1 (cam) là thưởng của "chậm". $\tfrac72$ (lục) là giá trị Mát, vì chậm thì ở lại Mát.
  - Số 2 (cam) là thưởng của "nhanh". Số 3 là trung bình $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$, vì nhanh thì nửa ở Mát, nửa sang Nóng.
  - Cực đại bằng $\tfrac72$, đúng bằng giá trị của $\pi_1$.
- Dòng Nóng:
  - Số hạng $1+\tfrac12\cdot3$ là "chậm" (nửa về Mát, nửa ở lại).
  - Số hạng $-10+\tfrac12\cdot0$ là "nhanh", vào Quá nhiệt có $v=0$.
- **Không rút ra được từ trang chiếu (1-06):**
  - $\gamma=\tfrac12$ không được ghi ở đâu trên trang (cả 1-02). Sinh viên chỉ suy ra từ chỗ số $\tfrac12$ màu lam trùng màu "chiết khấu".
  - Số hạng thứ nhất trong mỗi $\max$ là hành động nào: chỉ số hạng của $\pi_1$ có ngoặc dưới. Số hạng còn lại phải đối chiếu thưởng với đồ thị.
  - Vì sao "max bằng bảng" thì kết luận được là tối ưu.

**$\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ và $2^{324}$ (1-08)**
- Lần lượt là chi phí một hệ và số hệ phải giải. Kiểm lại: $\tfrac23\cdot34\,012\,224\approx2{,}27\cdot10^7$, đúng.
- Trang không ghi $2^{324}\approx3{,}4\cdot10^{97}$, nên "không khả thi" chỉ là một khẳng định, không có cảm nhận về độ lớn.
- **Không rút ra được từ trang chiếu (1-08):** CartPole là gì, "324 ô" chia từ những biến nào.

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước, hai bài toán)

Ở cột "Bài toán 2", mã 4-01 → 4-03 nghĩa là các trang từ L04-4-01 tới L04-4-03; mọi mã ở các ô khác đều thuộc bài L04.

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | 1-05 | 1-05, nêu lại ở 4-01 | Đúng |
| 2. Ví dụ | 1-06 (bảng $v_{\pi_1}$) | 1-06 (kiểm $\pi_1$), 4-02 | Đúng; xe đua là ví dụ chung |
| 3. Ứng dụng có nguồn | 1-07: cả ba cột đều là bài toán tìm chính sách hoặc ước lượng | 1-07; 4-03 chỉ dẫn notebook | **Lệch (1-07):** bài toán 1 không có ứng dụng được gắn nhãn; trang không chỉ cột nào ứng với bài toán nào |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | Đúng |
| 5. Ý tưởng kèm một cập nhật tính tay | 2-05 | 4-06 | Đúng. Riêng 1-05 đã gợi "thế vào vế phải, lặp" trước bước tính chất; chấp nhận vì đó là lời hứa của câu hỏi trung tâm |
| 6. Listing | 2-06 | 4-07 | Đúng |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | Đúng |
| 8. Cài đặt | 2-08 | 4-09 | Đúng |
| 9. Hội tụ, chi phí | 2-09, 2-10 | 4-10 → 4-13 | Đúng; sự tồn tại được chứng minh ở 4-11 (c), 4-12 |
| 10. Cải tiến (vòng rút gọn) | Mạch 3: tại chỗ (giới hạn bằng số ở 3-01), thứ tự quét | Mạch 5: lặp giá trị (5-01, "9 lượt"), lặp chính sách tổng quát (5-08), bất đồng bộ (5-09, "736 lượt × 324 ô") | Ngoài phạm vi chấm: 5-08 không tự nêu giới hạn bằng một con số mà dựa vào 5-07 |
| Câu hỏi, bài tập | 1-08, 2-11, 2-12, 3-06, 3-07 | 4-14, 4-15, 5-11, 5-12; bài tập tổng hợp có lời giải ở 5-13, 5-14 (cuối mạch nội dung cuối) | Đúng |

**Ranh giới với Bài 02–03, chỉ xét trong mạch 1:**
- 1-02 chỉ "Nhắc lại", không định nghĩa lại khái niệm nào. Bảng ở 1-06 dẫn "giá trị: Bài 03". Đúng.
- Giả thiết ở 1-02 khớp ghi chú: MDP hữu hạn, biết $p$, $\gamma<1$. Đúng.
- Không có chỗ nào giả thiết trước $v_*$ tồn tại. Phương trình tối ưu viết bằng $v$, không phải $v_*$. Ô $\pi_*$ vẽ viền đứt và ghi "chưa rõ tồn tại". Đúng.
- Có hai chỗ dễ gây hiểu nhầm:
  - **1-01:** dòng bìa "đưa mọi bảng giá trị về nghiệm Bellman" khẳng định có nghiệm ngay ở bìa.
  - **1-06:** "Kết luận: $\pi_1$ tối ưu" không nói phạm vi ("ở xe đua, nhờ có ứng viên"), nên đặt cạnh "chưa rõ tồn tại" ở 1-05 thì đọc như mâu thuẫn.
- Ngoài phạm vi chấm: 4-01 viết "Tìm $\pi$ có $v_\pi=v_*$" trước 4-11. Cách viết này ổn nếu Bài 03 đã định nghĩa $v_*$ là cận trên đúng theo mọi chính sách. Xem mục câu hỏi cho tác giả.

---

## Nhận xét và đề xuất theo trang (ưu tiên giảm dần)

### L04-1-06: Ví dụ xe đua (chỗ cần sửa trước hết)

**Vấn đề:**
1. Không ghi $\gamma=\tfrac12$. Mô tả hình trong `mach.md` có ghi, nhưng ảnh thì không.
2. Các số hạng trong $\max$ không có nhãn hành động.
3. "Kết luận" nằm trên các công thức (ở ảnh trạng thái cuối) dù hiện sau công thức. Người đọc sẽ hiểu kết luận rút ra từ bảng.
4. Kết luận không nêu lý do và không nêu phạm vi.
5. Ô vàng "Nóng, chậm: về Mát" dùng màu nhấn mà không gắn với ý nào của trang.
6. Số âm tiết ước tính khoảng 33, vượt trần 30 của trang có hình. Phần lớn đến từ bảng và dòng nguồn.

**Đề xuất (không thêm trang):**
- Thêm chip "$\gamma=\tfrac12$" cạnh nút Quá nhiệt trên đồ thị.
- Tô các cạnh của $\pi_1$ (Mát: nhanh; Nóng: chậm) cùng màu tím và gắn thẻ "$\pi_1$". Bỏ ô vàng.
- Thêm nhãn dưới từng số hạng của $\max$: "chậm", "nhanh". Ngoặc dưới số hạng đang có nhãn "$\pi_1$" giữ nguyên.
- Gắn thẻ ngắn trên bảng: "liệt kê: 4 hệ 2 ẩn". Gắn thẻ ngắn trên hai dòng công thức: "kiểm $\pi_1$: vào $(\tfrac72;\tfrac52)$, ra $(\tfrac72;\tfrac52)$". Thẻ thứ hai biến dòng kiểm thành một lần "thế vào vế phải" đứng yên, nối thẳng sang gợi ý ở 1-05 và sang khái niệm điểm bất động ở 2-01.
- Chuyển "Kết luận" xuống dưới hai dòng công thức và viết lại: "Kết luận: ở xe đua, $\pi_1$ tối ưu (thỏa phương trình tối ưu, Bài 03); cần ứng viên có sẵn."
- Để vừa trần âm tiết, bỏ dòng nguồn "Theo Klein và Abbeel, CS188". Nguồn này đã có ở trang tài liệu tham khảo 6-08.

### L04-1-05: Hai bài toán

**Vấn đề:**
- $n$ và $m$ chưa được định nghĩa, trong khi các mạch sau dùng $O(n^2m)$ (2-10) mà không định nghĩa lại $m$.
- Chưa có cầu nối "có max ⇒ cố định hành động ⇒ một hệ cho mỗi tổ hợp".
- Ô Điều khiển chỉ ghi "giải", không vẽ ra con đường liệt kê.
- Hai ý "chưa rõ tồn tại" (của $\pi_*$) và "chưa rõ có nghiệm" (của phương trình tối ưu, ở 1-02) chưa được tách bạch.

**Đề xuất:**
- Trong ô Điều khiển, thay "giải" bằng một chuỗi ba hộp nhỏ: "cố định 1 hành động/ô" → "$m^n$ hệ" → "so bảng" → $\pi_*$ (viền đứt, có dấu "?").
- Nhãn dưới ô Đánh giá: "$n$ trạng thái: hệ $n$ ẩn". Nhãn dưới ô Điều khiển: "$m$ hành động/ô: $m^n$ hệ". Nếu giữ $\prod_s|\mathcal A(s)|$ thì thêm chỉ số $s$.
- Ngoặc chung dưới hai ô có thể ghi "thế bảng vào vế phải, lặp".
- Nhờ hai nhãn trên, 1-08 chỉ còn là phép thay số $m=2$, $n=324$.

### L04-1-02: Tiên quyết

**Vấn đề:**
- $\tfrac23n^3$ xuất hiện trước khi có $n$.
- Trang trùng ý với 1-05: chi phí và "chưa rõ" được nêu hai lần.
- Số âm tiết sát trần 40 nếu tính cả dòng chú giải màu.

**Đề xuất:**
- Giữ trên 1-02 các giới hạn định tính, đặt thành thẻ ở bên phải mỗi phương trình thay cho chữ "Trên:" và "Dưới:": "tuyến tính → một hệ" và "có max → phi tuyến; chỉ kiểm".
- Chuyển con số $\tfrac23n^3$ sang 1-05, nơi định nghĩa $n$. Cách này đồng thời giảm số ký hiệu nội dòng của 1-02.

### L04-1-07: Ứng dụng

**Vấn đề:**
- Hàng "bài toán" không ánh xạ được về hai bài toán của 1-05. Riêng "tham số chi phí" (Rust) là bài toán ước lượng, không thuộc bài toán nào trong hai bài toán.
- Hàng "quy mô" trộn ba đơn vị khác nhau (dặm, động cơ, tài xế), nên không so được với $n$ và $\tfrac23n^3$.
- Chỉ một trong ba cột giải bằng điểm bất động Bellman. Hai cột kia (quy hoạch tuyến tính, xấp xỉ hàm giá trị) không nói được vì sao cần đến bài này.

**Đề xuất:**
- Thêm hàng thẻ "bài toán 1" hoặc "bài toán 2" cho mỗi cột. Với Rust, ghi "điều khiển, lồng trong ước lượng".
- Đổi "quy mô" thành "số trạng thái $n$" và lấy số liệu đúng từ nguồn gốc (tác giả cần kiểm lại theo bài báo).
- Đổi chú giải thành "viền: lặp Bellman; vàng: bảng quá lớn". Như vậy trang tự nói phạm vi áp dụng của bài.

### L04-1-08: Câu hỏi CartPole

**Vấn đề:**
- CartPole xuất hiện đột ngột: không có dòng nào nói 324 ô đến từ đâu.
- Có hai phần tử mới trên một trang (CartPole và "rời rạc hóa"). Luật cho tối đa một.
- Độ lớn "không khả thi" chỉ được viết bằng chữ.

**Đề xuất:**
- Thêm một dòng kết quả: "CartPole rời rạc hóa: các biến trạng thái chia thành 324 ô (notebook Bài 04)".
- Viết lời giải bằng công thức của 1-05: "$m^n=2^{324}\approx3{,}4\cdot10^{97}$ hệ".
- Thêm một biểu đồ cột ngang, trục log, ghi "số phép tính", gồm các cột:
  - "xe đua, liệt kê: 4 hệ";
  - "CartPole, 1 hệ: $2{,}3\cdot10^7$";
  - "CartPole, liệt kê: $\approx8\cdot10^{104}$";
  - một vạch tham chiếu "$10^9$ phép/giây × tuổi vũ trụ $\approx4\cdot10^{26}$".

### L04-1-04: Nội dung

**Vấn đề:**
- "lặp $T_\pi$" và "lặp $T_*$" dùng ký hiệu chưa định nghĩa (đến 2-01 và 5-02 mới có).
- Khối 5 không nhắc lặp chính sách tổng quát.

**Đề xuất:**
- Ghi bằng lời: "lặp vế phải theo $\pi$" và "lặp vế phải có max".
- Khối 5 ghi đủ ba thẻ: "lặp giá trị · tổng quát · bất đồng bộ".

### L04-1-01 và L04-1-03

- **1-01:** đổi dòng bìa thành "Lặp phép nhìn trước một bước thay cho giải hệ và liệt kê" (13 âm tiết). Câu này không khẳng định trước sự tồn tại nghiệm, và khớp với hai giới hạn nêu ở 1-02 và 1-05.
- **1-03:** mục tiêu 4 sửa "chứng minh tối ưu" thành "chứng minh chính sách ổn định là tối ưu". Mục tiêu khi đó gắn với cách bài chứng minh sự tồn tại.

---

## Điểm trừ (mỗi điểm: trang · tiêu chí · cách sửa)

1. **L04-1-06 · Liên kết ví dụ–toán:** thiếu $\gamma=\tfrac12$ trên trang, các số hạng trong $\max$ không có nhãn hành động. Sửa: thêm chip $\gamma$ và nhãn "chậm"/"nhanh".
2. **L04-1-06 · Cân bằng trực giác–chứng minh:** "Kết luận: $\pi_1$ tối ưu" không nêu lý do (định lý chứng nhận của Bài 03) và không nêu phạm vi. Sửa: viết lại câu kết luận như ở phần đề xuất.
3. **L04-1-06 · Mạch dẫn dắt:** ở trạng thái cuối, kết luận nằm trước phép kiểm. Đọc cùng "chưa rõ tồn tại" ở 1-05 thì như mâu thuẫn. Sửa: đổi vị trí và ghi "ở xe đua".
4. **L04-1-06 · Trực quan hóa:** ô vàng trên đồ thị không gắn với ý nào. Sửa: tô các cạnh của $\pi_1$. Trang ước tính vượt trần 30 âm tiết. Sửa: bỏ dòng nguồn (đã có ở 6-08).
5. **L04-1-07 · Mạch dẫn dắt (lệch trình tự, bước 3 của bài toán 1):** không cột nào được gắn với bài toán đánh giá; hàng "bài toán" không ánh xạ về hai bài toán. Sửa: thêm thẻ bài toán 1/2 và hàng "số trạng thái $n$".
6. **L04-1-04 · Mạch dẫn dắt:** dùng $T_\pi$, $T_*$ trước khi định nghĩa. Sửa: ghi bằng lời.
7. **L04-1-02, L04-1-05 · Hiểu trực quan thuật toán:** chưa có định nghĩa $n$, $m$; chưa vẽ con đường liệt kê. Sửa: thêm nhãn $n$, $m$ và chuỗi ba hộp ở 1-05.
8. **L04-1-08 · Trực quan hóa và Mạch dẫn dắt:** CartPole xuất hiện không có dòng giới thiệu; độ lớn bùng nổ chỉ viết bằng chữ; hai phần tử mới trên một trang. Sửa: thêm một dòng kết quả và biểu đồ cột log.
9. **L04-1-05 · Từ lý thuyết đến thuật toán:** gợi ý "thế vào vế phải, lặp" chưa gắn với phép tính nào đã thấy. Sửa: thẻ "vào $v_{\pi_1}$, ra $v_{\pi_1}$" ở 1-06 làm cầu nối.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn ba câu hỏi cần tác giả xác nhận:

- **1-06:** mô tả hình trong `mach.md` có "γ = 1/2 và 2 · 2 = 4 chính sách", nhưng ảnh chụp không có hai nhãn này. Bản hình mới đã bỏ chúng có chủ ý không?
- **4-01 (ngoài phạm vi chấm):** "Tìm $\pi$ có $v_\pi=v_*$" dùng $v_*$ trước 4-11. Bài 03 có định nghĩa $v_*$ là cận trên đúng theo mọi chính sách không? Nếu có thì cách viết này không vi phạm yêu cầu "không giả thiết trước $v_*$ tồn tại".
- **1-07:** cần số trạng thái thật trong Golabi (1982) và Rust (1987) để thay hàng "quy mô".

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (giữa 8 và 9): 1-02, 1-05 và 1-08 nêu rõ việc cần làm và lý do bằng con số, nhưng phần kể lại còn chỗ không rút ra được (γ, lý do kết luận ở 1-06) nên chưa đạt 9. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đặc tả hai bài toán rõ, nhưng bước "cố định hành động → một hệ" của liệt kê và lý do "max bằng bảng ⇒ tối ưu" chỉ có công thức (1-05, 1-06). |
| Mạch dẫn dắt | 7,5 | Mốc 7 (giữa 7 và 8): thứ tự bài toán → ví dụ → ứng dụng đúng, nhưng còn hai chỗ chuyển thiếu lý do (kết luận đặt trước phép kiểm ở 1-06, CartPole xuất hiện đột ngột ở 1-08) và một chỗ lệch trình tự (1-07 không gắn với bài toán 1), cộng ký hiệu dùng trước định nghĩa ở 1-04. |
| Trực quan hóa | 8 | Mốc 8: hình ở 1-04, 1-05, 1-06 mang ý chính, nhưng sự bùng nổ ở 1-08 và các giới hạn ở 1-02 vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: màu nối được thưởng, chiết khấu và giá trị với các số của xe đua, nhưng γ = ½ và hành động của từng số hạng chưa có nghĩa trên trang 1-06. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: có trực giác và con số cho giới hạn chi phí, nhưng kết quả "π₁ tối ưu" ở 1-06 thiếu lý do (định lý chứng nhận của Bài 03). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: hai giới hạn được nêu thành mục tiêu con dẫn tới phép lặp, nhưng gợi ý "thế vào vế phải, lặp" ở 1-05 chưa gắn với phép tính kiểm π₁ đã có ở 1-06. |
