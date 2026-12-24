# Nhận xét của Claude CLI (thay Codex): mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Đánh giá chính sách lặp" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/2

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét bản sửa: mạch 2 "Đánh giá chính sách lặp" (L04-2-00 … L04-2-12)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 03 để lại một giới hạn: muốn có $v_\pi$ thì phải giải hệ $n$ ẩn, tốn $\tfrac23 n^3$ phép tính (đã nêu ở mạch mở đầu). Mạch này tính $v_\pi$ mà không giải hệ. Cách làm là nhìn $v_\pi$ như điểm bất động của toán tử $T_\pi$ (L04-2-01). Toán tử này co hệ số $\gamma$ theo độ lệch lớn nhất (L04-2-02, L04-2-03), nên từ bảng 0 có thể áp $T_\pi$ lặp lại. Phần dư đo được mà không cần biết $v_\pi$, và nó chặn sai số (L04-2-04), nên biết lúc nào dừng. Mạch đi từ định nghĩa toán tử, qua hai tính chất, tới thuật toán, lượt chạy tay trên $\pi_1$ (dừng ở lượt 9), rồi tốc độ hội tụ $\gamma^k$ và chi phí.

**Không rút ra được từ trang chiếu (L04-2-10):**
- $m$ trong $O(n^2m)$ là gì.
- Điều kiện "rẻ hơn giải hệ khi dưới $\tfrac{2n}{3m}$ lượt" nói gì trên chính xe đua. Tự thay $n=m=2$ được $\tfrac23$ lượt, trong khi chạy tay cần 9 lượt. Như vậy với xe đua, giải hệ rẻ hơn, ngược với lời hứa ở tiêu đề L04-2-01. Trang không nói phương pháp lặp có lợi ở quy mô nào.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP (hàm con QUÉT-ĐỒNG-BỘ)

**Ý tưởng trong một câu.** Thế một bảng giá trị vào vế phải phương trình Bellman của $\pi$ để được bảng mới. Lặp lại cho tới khi bảng gần như không đổi.

**Các bước, kể bằng lời:**
1. Bắt đầu từ bảng toàn 0.
2. Mỗi lượt quét đồng bộ: với từng trạng thái, lấy trung bình của "thưởng cộng $\gamma$ lần giá trị ô kế". Trung bình tính theo xác suất chọn hành động và xác suất chuyển. Ô kế đọc từ bảng cũ, bảng này giữ cố định cả lượt. Ô kết thúc luôn bằng 0.
3. Đo thay đổi lớn nhất giữa bảng mới và bảng cũ. Đó là phần dư.
4. Nếu phần dư không quá ngưỡng $(1-\gamma)\varepsilon$: trả bảng cũ, nhãn "đạt ngưỡng". Bảng này là bảng mà chặn sai số áp dụng (L04-2-08).
5. Nếu hết ngân sách số lượt: trả bảng, nhãn "hết ngân sách".
6. Nếu chưa dừng: nhận bảng mới, quét tiếp.

**Vì sao giải được vấn đề:**
- $v_\pi$ đứng yên dưới $T_\pi$, còn $T_\pi$ co. Vì thế mỗi lượt, khoảng cách tới $v_\pi$ nhân tối đa $\gamma$: $7/2 \to 3/2 \to 3/4$ (L04-2-05, hình L04-2-09).
- Phần dư chia cho $1-\gamma$ là chặn trên của sai số, nên biết lúc dừng.
- Chạy tay: dừng ở $k=9$, sai số thật $3/512<0{,}01$ (L04-2-07).

**Khác giải hệ ở đâu.** Không đảo ma trận. Kết quả là nghiệm xấp xỉ với sai số chọn trước. Số lượt tăng nhanh khi $\gamma\to1$, gần như $1/(1-\gamma)$ (L04-2-10). Mỗi lượt rẻ, nhưng rẻ hơn giải hệ đến đâu thì xem mục 1.

**Chỗ phải đoán:**
- L04-2-07: các ô vàng ở cột $W$ (dòng 0 đến 8, không có dòng 9) không có chú giải. Sinh viên phải tự đoán đó là "bảng được nhận" và dòng 9 không trả $W$.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Từ mặt trang |
|---|---|---|
| $T_\pi V$ (L04-2-01) | (1) xác suất chọn $a$; $p$ là xác suất chuyển; (2) thưởng; (3) giá trị ô kế, lấy từ bảng vào, nhân $\gamma$. Kết quả là một ô của bảng ra. Dòng $(\tfrac72;\tfrac52)=(2+\tfrac12\cdot3;\,1+\tfrac12\cdot3)$ cho thấy $v_{\pi_1}$ đứng yên. | Đủ |
| $\lVert U-V\rVert_\infty$ (L04-2-02) | Độ lệch lớn nhất giữa hai bảng. | Đủ |
| (a) đơn điệu (L04-2-02) | Bảng vào lớn hơn ở mọi ô thì bảng ra cũng lớn hơn ở mọi ô. Không có dòng thay số. Vai trò trong mạch: **không rút ra được từ trang chiếu** (L04-2-02, L04-2-03). | Thiếu |
| (b) co (L04-2-02, L04-2-03) | Độ lệch hai bảng ra không quá $\gamma$ lần độ lệch hai bảng vào. Thay số: $4\to1\le2$. Dòng (1)–(3) nay có $r_{\pi_1}=(2;1)$ và "mọi phần tử của $P_{\pi_1}$ là ½". | Đủ; ký hiệu $\mathbf 1$ phải đoán |
| Phần dư chặn sai số (L04-2-04) | (1) $\Delta_\pi(V)$: thay đổi sau một lần áp $T_\pi$, đo được; (2) chia cho $1-\gamma$. Bước chứng minh đã được gọi tên. Thay số: $7/2\le4$. | Đủ |
| $\gamma^k$ (L04-2-09) | Sai số sau $k$ lượt không quá $\gamma^k$ lần sai số đầu. Hình tách chặn "cần $v_\pi$" khỏi chặn "đo được", có nhãn "khít". | Đủ |
| Số lượt, $\Delta(V_k)\le\gamma^k\Delta(V_0)$ (L04-2-10) | Phần dư cũng co, vì áp (b) cho $V_k$, $V_{k-1}$. Số "bậc" cần giảm chia cho mức giảm mỗi lượt: $\log400/\log2\approx8{,}6$, nên cần 9 lượt. | Đủ |
| $O(n^2m)$, $\tfrac{2n}{3m}$ (L04-2-10) | So chi phí $k$ lượt với giải hệ. $m$: **không rút ra được từ trang chiếu**. Không có dòng thay số. | Thiếu |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất trước | Đã làm | Đánh giá |
|---|---|---|
| 1. L04-2-02/03: đổi cặp bảng thành $U=0$, $V=v_{\pi_1}$ | **Không đổi cặp.** Đã làm các phần phụ: L04-2-03 có $r_{\pi_1}=(2;1)$ và phần tử ½ của $P_{\pi_1}$; nhãn $T_{\pi_1}U$, $T_{\pi_1}0$ ở L04-2-02 nay nằm đúng dưới nhóm phải. | Giữ $U=(4;0)$ chấp nhận được, vì L04-3-04 dùng lại đúng cặp này cho $G_\pi$, nên hai mạch so được với nhau. Câu dẫn "gần $v_\pi$ hơn" nay được trả bằng số ở L04-2-05. Còn thiếu vai trò của (a); đề xuất A dưới đây sửa việc này rẻ hơn. |
| 2. L04-2-05: tách sai số khỏi phần dư | **Đã làm.** Có dòng "Sai số $7/2\to3/2\to3/4$: tính co"; ô $\Delta$ không còn trong hình. | Tốt: trang ý tưởng đã nói vì sao lặp hội tụ. Ô "sai số V₂: 3/4" trong hình nay lặp lại dòng cuối trang. |
| 3. L04-2-10: lợi so với giải hệ, chệch–phương sai, định nghĩa $m$ | **Làm một phần.** Có dòng "Phần dư" kèm lý do (b), dòng "Phương sai", dòng "Rẻ hơn … $\tfrac{2n}{3m}$"; chữ "chặn 73" không còn đè mép cột. | Chưa định nghĩa $m$; chưa có "chệch"; $\tfrac{2n}{3m}$ chưa thay số; nhãn "n gấp 10: gấp 100" vẫn nằm trong hình về $\gamma$. |
| 4. L04-2-04: một phần tử mới, gọi tên bước chứng minh, hình trục số | **Làm hai trong ba.** Bỏ "ngưỡng" khỏi Kết luận; gọi tên bước "chèn $T_\pi V$, dùng $T_\pi v_\pi=v_\pi$". | Chưa có hình. Câu "Trực quan" cũ đã bị bỏ, nên trang chỉ còn công thức và một dòng số. |
| 5. Tinh chỉnh (khít, trả $V$, ⌈…⌉) | **Đã làm cả ba.** Có nhãn "khít: hai ô lệch bằng nhau" (L04-2-09), "Trả $V$, bảng mà chặn phần dư áp dụng" (L04-2-08), "đủ khi $k\ge$" (L04-2-10). | Tốt. |

---

## Kiểm trình tự NT-RL-14 (bài toán 1, thuật toán chính)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L04-1-05 | Đạt. |
| 2. Ví dụ chung | L04-1-06 | Đạt: xe đua; $\pi_1$ dùng xuyên suốt mạch. |
| 3. Ứng dụng có nguồn | L04-1-07 | Có nguồn (Golabi, Rust, Simão). Trang ghi "cả ba cần điều khiển", nên bài toán 1 không có ứng dụng riêng. Việc này thuộc mạch 1, không tính điểm ở đây. |
| 4. Tính chất | L04-2-01 → L04-2-04 | Đạt: điểm bất động, đơn điệu và co, phần dư chặn sai số. |
| 5. Ý tưởng, một cập nhật tay | L04-2-05 | Đạt: $V_2(\mathrm M)=11/4$, kèm lý do "tính co". |
| 6. Listing, hàm con có tên | L04-2-06 | Đạt: QUÉT-ĐỒNG-BỘ; mỗi dòng có chú thích gắn với tính chất. |
| 7. Chạy tay hiện dần, ngay sau listing | L04-2-07 | Đạt: 10 lượt bấm; số đúng (đã kiểm $V_8$, $V_9$, $\Delta=3/512>0{,}005$, $3/1024\le0{,}005$). |
| 8. Cài đặt, không mã | L04-2-08 | Đạt. |
| 9. Đánh giá | L04-2-09, L04-2-10 | Có điểm bất động, điều kiện hội tụ (phản ví dụ $\gamma=1$), chi phí, phương sai. **Thiếu "chệch".** |
| 10. Cải tiến | Mạch 3 (L04-3-01: "Đồng bộ, 9 lượt") | Đạt; giới hạn được nêu bằng một con số. |
| Câu hỏi, bài tập | L04-2-11, L04-2-12 | Đạt. Đã kiểm $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$: đúng. |

**Ranh giới với Bài 02–03:**
- Không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman. Toán tử $T_\pi$ là phần tử mới.
- Giả thiết khớp ghi chú: "MDP hữu hạn, $\gamma<1$" ở L04-2-02 và L04-2-09; hàm động lực ở Đầu vào L04-2-06.
- Lệch nhỏ: L04-2-04 chỉ ghi "$0\le\gamma<1$", thiếu "MDP hữu hạn".
- Không nhắc $v_*$, nên không bước nào giả thiết trước $v_*$ tồn tại.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L04-2-10: chưa định nghĩa $m$. Điều kiện $\tfrac{2n}{3m}$ chưa được thay số, nên sinh viên không biết lặp thắng giải hệ ở quy mô nào. Trên xe đua, giải hệ rẻ hơn mà trang không nói ra.

**Hiểu trực quan thuật toán**
- L04-2-07: ô vàng ở cột $W$ không có chú giải. Đây chỉ là tinh chỉnh.

**Mạch dẫn dắt**
- L04-2-10: bước đánh giá của NT-RL-14 thiếu "chệch"; mới có phương sai. Đây là chỗ lệch trình tự.
- L04-2-02, L04-2-03: (a) được nêu và chứng minh (dòng (2)) nhưng mạch không dùng tới, thành phần tử treo. Kết quả này có được dùng về sau trong bài (L04-4-05 "mọi số hạng không âm"; L04-6-03, Cách khác), nhưng mạch 2 không cho thấy điều đó.

**Trực quan hóa**
- L04-2-04: chuỗi bất đẳng thức then chốt để dừng chỉ viết bằng công thức. Chú giải (1), (2) nằm cách các ngoặc tới hai dòng.
- L04-2-10: nhãn "n gấp 10: gấp 100" đặt trong hình có trục $\gamma$, trông như thuộc về hình. Hình không ghi MDP và chính sách nào.
- L04-2-05: ô "sai số V₂: 3/4" lặp lại dòng cuối trang.

**Liên kết ví dụ–toán**
- L04-2-10: $m$ và $\tfrac{2n}{3m}$ không có nghĩa hay số trên trang.
- L04-2-02: (a) không có dòng thay số.
- L04-2-03: ký hiệu $\mathbf 1$ chưa được giải thích.
- L04-2-09: $\pi_{\mathrm{ch}}$ chưa được gọi tên "luôn chậm".

**Cân bằng trực giác–chứng minh**
- L04-2-02: (a) có dòng chứng minh nhưng không có trực giác trên ví dụ.
- L04-2-04: dòng chứng minh không có bản thay số.

**Từ lý thuyết đến thuật toán**
- Không có điểm trừ đáng kể. Mỗi dòng listing gắn với một tính chất: co, phần dư, ngưỡng, bảo đảm dừng, ô kết thúc.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### A. Cho (a) một vai trò thấy được (L04-2-07, có thể thêm L04-2-02)

Cột $V$ của lượt chạy tay đã cho thấy bằng số điều mà (a) nói:
- $0\to2\to\tfrac{11}4\to\tfrac{25}8\to\dots$: bảng tăng dần.
- Mọi ô luôn dưới $(\tfrac72;\tfrac52)$.
- Lý do: $V_1=(2;1)\ge V_0=0$ và $V_0\le v_{\pi_1}$. Áp (a) lặp lại thì $V_k\le V_{k+1}\le v_{\pi_1}$.

**Sửa ở L04-2-07.** Thêm vào dòng cuối, cùng lượt bấm 10: "cột $V$ tăng, luôn dưới $v_{\pi_1}$: tính đơn điệu (a)." Trang hiện ước khoảng 30 âm tiết, còn dưới trần 40.

**Nếu muốn, sửa thêm ở hình L04-2-02.** Thêm một nhãn ngắn dưới (a): "$0\le v_{\pi_1}\Rightarrow T0\le v_{\pi_1}$: $(2;1)\le(\tfrac72;\tfrac52)$".

**Kết quả.** (a) không còn là phần tử treo, và có trực giác trên ví dụ. Việc này sửa được hai tiêu chí: Mạch dẫn dắt và Cân bằng trực giác–chứng minh.

### B. L04-2-10: nói rõ lặp có lợi ở quy mô nào, thêm "chệch", định nghĩa $m$

**Dòng "Mỗi lượt":** "$O(n^2m)$, $m$ hành động; giải hệ $\tfrac23n^3$".

**Dòng "Phương sai"** đổi thành "Chệch, phương sai | chệch ≤ ε do dừng; phương sai 0: không lấy mẫu".

**Dòng sau lượt bấm 2:** "Rẻ hơn giải hệ khi dưới $\tfrac{2n}{3m}$ lượt: xe đua $\tfrac23$, giải hệ rẻ hơn; CartPole 324 ô: 108 lượt."
- CartPole đã có ở L04-1-08.
- Trang nên nói thẳng, vì chính L04-5-07 cho thấy với $\gamma=0{,}99$ cần vài trăm lượt, nhiều hơn 108. Khi đó giải hệ vẫn rẻ hơn. Lặp chỉ có lợi khi $n$ lớn hơn nhiều so với số lượt.
- Tác giả kiểm lại số lượt bằng notebook.

**Hình:**
- Bỏ ô "n gấp 10: gấp 100". Ý này đã nằm trong dòng "Mỗi lượt".
- Thêm tên vào tiêu đề hình: "xe đua, $\pi_1$: lượt tới sai số 0,01".
- Số âm tiết: phần bỏ khỏi hình bù phần thêm vào dòng; tác giả kiểm lại bằng `deck_lint.py` với trần 30.

### C. L04-2-08: thêm một điểm cài đặt làm mạnh lợi thế của lặp

Thêm mục thứ tư: "Chỉ duyệt các $s'$ có $p>0$: mỗi lượt tốn cỡ số cạnh của đồ thị chuyển."
- Xe đua có 6 cạnh, ít hơn $n^2m=8$.
- MDP lớn thường thưa, và đây mới là lý do thực tế khiến lặp rẻ.
- Mục này không có mã, nằm trong trần 4 mục.

### D. L04-2-04: thay dòng số bằng một trục số

**Thay dòng thứ ba của khối công thức** (dòng $V_0=0$: …) bằng hình trục số ô Mát:
- Vạch $0$ (ghi $V_0$), $2$ (ghi $T_{\pi_1}V_0$), $\tfrac72$ (ghi $v_{\pi_1}$).
- Ngoặc trên đoạn $0\to2$: "$\Delta=2$, đo được".
- Ngoặc trên đoạn $2\to\tfrac72$: "$\tfrac32\le\gamma\cdot\tfrac72$: $T_\pi v_\pi=v_\pi$, tính co".
- Ngoặc dưới cả đoạn: "$\tfrac72\le2+\tfrac74$, chuyển vế: $\tfrac72\le2/\tfrac12=4$".

Hình này chính là dòng hai của khối công thức, thay bằng số. Chú giải "(1) đo được · (2) nhân 2" chuyển vào nhãn hình để giữ trong trần 40.

Thêm "MDP hữu hạn" vào giả thiết của Hệ quả cho khớp với L04-2-02 và L04-2-09.

### E. Tinh chỉnh

- **L04-2-07:** vẽ mũi tên chéo nhỏ từ ô vàng $W$ dòng $k$ sang ô $V$ dòng $k+1$, ghi "nhận bảng". Dòng 9 không có mũi tên, khớp với "Trả $V$" ở L04-2-08.
- **L04-2-05:** bỏ ô "sai số V₂: 3/4" trong hình, vì dòng cuối trang đã mang chuỗi sai số. Hoặc ghi sai số ngay cạnh thẻ $V_2$.
- **L04-2-03:** thay "$\mathbf 1$" bằng "$(1;1)$".
- **L04-2-09:** viết "Lưu ý: $\gamma=1$, luôn chậm ở Mát: không có điểm bất động."

---

## Câu hỏi cho tác giả

Hai câu hỏi lần trước vẫn mở; mặt trang chưa đổi ở các chỗ này.

1. **Chuẩn $\lVert\cdot\rVert_\infty$ đã có ở Bài 03 chưa?** Nếu chưa, L04-2-02 có hai phần tử mới: chuẩn và mệnh đề. Muốn tách thì phải thêm trang, nên chưa trừ điểm.
2. **`deck_lint.py` đếm khối `aligned` nhiều dòng thế nào?** Câu hỏi này áp cho L04-2-03 (khối ba dòng cộng một công thức hiển thị) và L04-2-04. Nếu mỗi dòng tính là một công thức hiển thị thì chỉ sửa được bằng cách tách trang, nên chưa trừ điểm. Theo đếm tay, L04-2-02 (trang có hình, trần 30) cũng sát hoặc vượt trần nếu tính đủ âm tiết của hai tên tiếng Anh; nhờ chạy lint xác nhận.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: mục đích "tính $v_\pi$ không giải hệ" và lý do kể lại được từ trang, nhưng $m$ chưa định nghĩa và ngưỡng $\tfrac{2n}{3m}$ không thay số, nên không biết lặp thắng ở quy mô nào (L04-2-10). |
| Hiểu trực quan thuật toán | 9 | 9: ý tưởng, các bước, lý do hội tụ (L04-2-05) và lý do dừng (L04-2-04) đều kể được bằng lời, khớp listing và lượt chạy tay; chỉ còn tinh chỉnh chú giải ô vàng ở L04-2-07. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: trình tự NT-RL-14 đủ, các chỗ chuyển đã có lý do; còn thiếu "chệch" ở bước đánh giá (L04-2-10) và (a) treo trong mạch (L04-2-02). |
| Trực quan hóa | 8,5 | Giữa 8 và 9: hình cây một bước, cột sai số có nhãn "khít" và cột số lượt mang ý chính; L04-2-04 vẫn chỉ có công thức, nhãn hình L04-2-10 đặt sai chỗ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: mọi công thức chính có dòng thay số xe đua, kể cả $r_{\pi_1}$ và $P_{\pi_1}$; còn $m$, $\tfrac{2n}{3m}$ (L04-2-10) và (a) (L04-2-02) chưa có nghĩa bằng số. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: tính co, phần dư, hội tụ, phần dư co đều có trực giác và ý tưởng chứng minh; (a) còn thiếu trực giác trên ví dụ. |
| Từ lý thuyết đến thuật toán | 9 | 9: mỗi dòng của ĐÁNH-GIÁ-LẶP và QUÉT-ĐỒNG-BỘ gắn với một tính chất hay mục tiêu đã nêu (co, phần dư, ngưỡng, bảo đảm dừng, ô kết thúc) và khớp lượt chạy tay. |
