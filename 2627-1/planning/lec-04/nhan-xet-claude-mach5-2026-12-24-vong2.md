# Nhận xét của Claude CLI (thay Codex): mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 15 trang (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp giá trị và các biến thể" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/5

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
# Nhận xét bản sửa: Mạch 5 "Lặp giá trị và các biến thể" (L04-5-00 → L04-5-14)

Tôi đã đọc 15 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tính lại các số trên trang. Các số sau đều đúng:
- L04-5-01: 9 lượt tới 0,01; tham lam là π₁ từ lượt 1; 4/3 và 7/4.
- L04-5-03: chuỗi 13/12 ≤ 29/12 ≤ 25/6.
- L04-5-05, L04-5-06: bảng chạy tay và hai chặn.
- L04-5-07: đường đi trên mặt phẳng; 13 lượt tới 10⁻³; 1,4·10⁸ và 1,5·10⁸.
- L04-5-08: ℓ = 1, 2, 3 cho 13, 7, 5 vòng; hai lượt (2/3; −5/3) → (4/3; 3/4).
- L04-5-09: ba dải, sai số 3/8, 33/128, 43/128.
- L04-5-10: bậc thang 7/2, 3/2, 5/8 với tỉ lệ 3/7, 5/12; phản ví dụ 8/3.
- L04-5-14: lời giải với c = 13.

Tôi không kiểm được con số 736 lượt trên CartPole. Bản sửa không có lỗi tính. Các góp ý dưới đây chỉ về cách trình bày và trình tự.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Lặp chính sách ở mạch trước tìm được chính sách tối ưu, nhưng mỗi vòng phải đánh giá tới hội tụ. Hình ở L04-5-01 cho thấy đánh giá "luôn chậm" bằng lượt quét, bắt đầu từ giá trị của "luôn nhanh", mất 9 lượt mới xuống dưới 0,01. Trong khi đó, chính sách tham lam đã là π₁ ngay sau lượt 1, nên 8 lượt sau không đổi gì cho chính sách. Mạch này bớt dần phần đánh giá thừa:
- lặp giá trị: lấy cực đại ngay trong mỗi lượt;
- lặp chính sách tổng quát: cải thiện, rồi ℓ lượt đánh giá; ℓ ở giữa hai đầu thì rẻ hơn (L04-5-08);
- quy hoạch động bất đồng bộ: mỗi bước chỉ gán một ô do lịch chọn (L04-5-09).

Mỗi biến thể đi kèm một điều kiện hội tụ.

Còn hai chỗ phải đoán:
- L04-5-01 không có chữ nào nói hình là **vòng 2 của lặp chính sách**. Tôi tự ghép từ nhãn "sai số tới v_πch", "từ v_πnh" và bảng chạy tay ở L04-4-08. Mạch trước đánh giá bằng giải hệ, không bằng lượt quét, nên chỗ nối này phải đoán.
- **Vì sao cần lịch tùy chọn**: không rút ra được từ trang chiếu (L04-5-09). Trên hình, lịch tùy chọn (sai số 0,34) kém hơn lịch tại chỗ M, N, … (0,26). Lịch tại chỗ lại là cập nhật tại chỗ của mạch 3. Tôi không thấy lịch tự do đem lại lợi gì.

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 → L04-5-07)
- *Ý tưởng:* trong mỗi lượt quét, mỗi ô lấy ngay hành động tốt nhất theo bảng hiện có, không theo một chính sách cố định.
- *Các bước:*
  1. Với mọi cặp trạng thái–hành động, tính giá trị nhìn trước: thưởng cộng γ lần giá trị bảng ở ô kế, lấy trung bình theo xác suất chuyển.
  2. Mỗi ô nhận giá trị lớn nhất trong các hành động. Ghi hành động đầu tiên đạt cực đại làm chính sách tham lam.
  3. Đo phần dư: ô đổi nhiều nhất là bao nhiêu.
  4. Phần dư không quá ngưỡng thì trả bảng cũ và chính sách tham lam, kèm nhãn "đạt ngưỡng". Hết ngân sách thì trả kèm nhãn "chưa đạt ngưỡng". Nếu chưa dừng thì nhận bảng mới và quét tiếp.
- *Vì sao giải được bài toán:*
  - Phép cực đại vẫn co mọi cặp bảng ít nhất γ lần (L04-5-03).
  - v* là điểm bất động duy nhất: tồn tại nhờ chính sách ổn định, duy nhất nhờ tính co (L04-5-06a).
  - Vì vậy bảng tiến về v*, và phần dư nhân 1/(1 − γ) chặn được sai số.
- *Khác lặp chính sách:* không giải hệ, không đánh giá tới hội tụ. Đổi lại, điểm dừng chỉ bảo đảm bảng có sai số ≤ ε; chính sách trả về "chưa chứng nhận" (L04-5-04, L04-5-07).
- **Hậu quả của "chưa chứng nhận"**: không rút ra được từ trang chiếu (L04-5-04, L04-5-07). Trên xe đua, chính sách tham lam đúng từ lượt 1 (L04-5-05). Trong cả mạch, không có lần nào lặp giá trị trả về chính sách kém tối ưu.
- L04-5-05: trang ghi "η = 1: dừng ở lượt 2" nhưng không nói trả bảng nào, chính sách nào, ε bằng bao nhiêu. Tôi phải tự suy ra trả V₂ = (7/4; 3/4) với π₁, và 7/4 ≤ ε = 2.

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* xen kẽ cải thiện tham lam với ℓ lượt đánh giá. ℓ = 1 là lặp giá trị; giải hệ là lặp chính sách.
- *Các bước:* tham lam theo bảng, quét ℓ lượt theo chính sách vừa chọn, rồi lặp lại. Hộp ℓ = 2 cho một vòng tính tay: vòng 1 chọn luôn chậm, hai lượt (2/3; −5/3) → (4/3; 3/4); vòng 2 chọn π₁.
- *Vì sao có lợi:* dòng dẫn ghi "ℓ = 2: 7 lượt cực đại, 7 lượt T_π rẻ hơn m lần". Hình ghi ℓ = 2 tốn 14 lượt. Để thấy 14 = 7 + 7, tôi phải tự nhớ L04-5-02: "T* là cải thiện tham lam rồi một lượt T_π", tức lượt đầu của mỗi vòng là một lượt cực đại. Tổng chi phí rẻ hơn bao nhiêu thì trang không tính.
- *Khác hai thuật toán trước:* chỉ khác lượng đánh giá mỗi vòng.
- **ℓ đặt vào dòng nào của LẶP-CHÍNH-SÁCH, và khi nào dừng**: không rút ra được từ trang chiếu (L04-5-08).
- Hội tụ khi ℓ ở giữa: trang ghi "đọc thêm". Đây là phần được hoãn có chủ ý, tôi chấp nhận được.

**Quy hoạch động bất đồng bộ** (L04-5-09 → L04-5-11)
- *Ý tưởng:* mỗi bước chỉ gán lại một ô do lịch chọn; các ô khác giữ nguyên.
- *Các bước:* lịch chọn một ô; ô đó nhận giá trị nhìn trước tính từ bảng hiện thời (dạng cực đại hoặc dạng theo π); chuyển sang bước sau.
- *Vì sao giải được bài toán:* ô vừa gán lệch không quá γ lần sai số lớn nhất. Một đoạn lịch phủ đủ mọi ô làm sai số lớn nhất của cả bảng giảm ít nhất γ lần; bậc thang cho thấy tỉ lệ 3/7 và 5/12 (L04-5-10).
  - Lịch phải chọn mỗi ô vô hạn lần. Phản ví dụ: không bao giờ gán Nóng thì Mát dừng ở 8/3 thay vì 7/2.
  - Câu hỏi ở L04-5-11 phân biệt "vô hạn lần" với "thường xuyên": phương án a có Nóng ở các bước 2^k, thưa nhưng vẫn vô hạn lần.
- *Khác lặp giá trị:* không đòi quét đủ cả bảng mỗi lượt. Cùng 6 lần gán ô, lịch tại chỗ cho sai số 0,26, còn đồng bộ cho 0,375.
- **Lợi của lịch tùy ý so với lịch tại chỗ**: không rút ra được từ trang chiếu (L04-5-09).

### 3. Các công thức chính

- **(T*V)(s) = max_a Q_V(s,a)** (L04-5-02).
  - Q_V(s,a) đo giá trị khi làm a một bước rồi dùng bảng V cho phần còn lại.
  - max_a chọn hành động tốt nhất; kết quả là giá trị mới của ô s.
  - Thay số từ giá trị của luôn nhanh: T*V = T_πch V = (2/3; −5/3). Như vậy T* chính là cải thiện tham lam (ra luôn chậm) rồi một lượt T_π.
- **Hai dòng cập nhật ở L04-5-01.**
  - Dòng 1, ô Mát: max{2/3, −2/3} = 2/3, chọn chậm.
  - Dòng 2, ô Mát: max{1 + ½·2/3, 2 + ½·(−½)} = 7/4, chọn nhanh.
  - Hai chỗ phải tự làm: số −½ là trung bình ½·2/3 + ½·(−5/3), trang không viết ra; vế trái chưa ghi đây là V₁(M) và V₂(M).
  - Chỗ phải đoán: 4/3 chính là giá trị mà "đánh giá luôn chậm" sẽ cho. Không ghi điều này thì người đọc khó thấy ngay "cải thiện ngay trong lượt" ở đâu.
- **Ba dòng co** (L04-5-03).
  - (1): khoảng cách giữa hai cực đại không quá độ lệch lớn nhất theo từng hành động.
  - (2): hai giá trị nhìn trước lệch không quá γ lần khoảng cách hai bảng, vì thưởng triệt tiêu và xác suất cộng lại không quá 1.
  - (3): ghép (1) với (2), rồi lấy cực đại theo s.
  - Trên hình đã có chuỗi 13/12 ≤₍₁₎ 29/12 ≤₍₂₎ 25/6, đọc được mà không phải đối chiếu chữ.
  - Dòng Trực quan giải thích vì sao không dùng lại P_π: hành động đạt cực đại đổi theo bảng (với g là chậm, với f là nhanh).
- **Listing** (L04-5-04).
  - Dòng Q là nhìn trước; dòng W là cực đại thay cho tổng có trọng số π; Δ là phần dư Δ*.
  - Dòng trả kết quả có chú thích "V sai số ≤ ε; π_V chưa chứng nhận".
- **(b) ‖V_k − v*‖ ≤ γ^k‖V₀ − v*‖**: sai số giảm ít nhất γ lần mỗi lượt. Thay số: 25/6 ≤ ½·25/2 = 25/4.
- **(c) ‖V − v*‖ ≤ Δ*(V)/(1 − γ)**: phần dư đo được, nhân 1/(1 − γ) = 2 thì chặn sai số. Thay số: 25/6 ≤ 2·29/12 = 29/6.
- **Chi phí** (L04-5-07): giải hệ ⅔n³ mỗi vòng, so với một lượt O(n²m). Trên CartPole: 6 vòng ≈ 1,4·10⁸ phép tính, 736 lượt ≈ 1,5·10⁸, gần ngang nhau. Trang không ghi ε đã dùng để ra 736 lượt.
- **Cập nhật bất đồng bộ** (L04-5-09): σ_t là ô lịch chọn ở bước t; chỉ ô đó nhận (TV_t)(σ_t), mọi ô khác giữ giá trị. Lưới cho giá trị từng lần gán.
- **Phản ví dụ** (L04-5-10): Nóng giữ 0, nên Mát lấy cực đại của 1 + ½V(M) và 2 + ¼V(M); hình cho thấy V(M) dừng ở 8/3. Hai chỗ phải tự giải: hệ số ¼ = ½·½, và điểm bất động của 2 + ¼x = x.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-5-01 | Bỏ câu dẫn mâu thuẫn với L04-4-07 ("đánh giá luôn chậm cần 9 lượt") | ✓ bỏ | Mâu thuẫn đã hết. Nhưng nay không còn chữ nào nói hình là vòng 2 của lặp chính sách (xem góp ý 2). |
| L04-5-01 | Ngoặc "chính sách không đổi" | ✓ | Tốt: đọc được ngay 8 lượt thừa. |
| L04-5-01 | Cho đường tính 4/3 và 7/4 | ✓ | Đã có V₁ = (2/3; −5/3). Còn số −½ bị nén, và vế trái chưa ghi V₁(M), V₂(M). |
| L04-5-03 | Ghi chuỗi bất đẳng thức lên hình | ✓ | Làm đúng như đề xuất. Hình đọc độc lập được. |
| L04-5-04 | "π_V chưa chứng nhận"; "a đầu tiên đạt max" | ✓ | Đủ. |
| L04-5-05 | Câu dừng đầy đủ: ε, bảng và chính sách trả về | ~ một phần | Chỉ có "η = 1: dừng ở lượt 2". |
| L04-5-06 | Dòng thay số cho (b) | ✓ | Làm bằng ngoặc dưới công thức. Tốt. |
| L04-5-06 | Hình cột ba chặn; viết rõ "(a) có nhờ ổn định" | ✗ | Chưa làm. Mức ưu tiên thấp. |
| L04-5-07 | Quy chi phí CartPole về cùng đơn vị, ghi γ | ✓ | Hai bên gần ngang nhau, nên câu "phụ thuộc n, γ, cách đánh giá" có căn cứ. Chưa ghi ε. |
| L04-5-08 | Khối mã giả có dòng ℓ được tô | ✗ | Chưa làm. Đây là chỗ hổng lớn nhất còn lại. |
| L04-5-08 | Lợi của ℓ ở giữa, có số | ~ | Có dòng "7 lượt cực đại, 7 lượt T_π rẻ hơn m lần", nhưng chưa tính tổng chi phí. |
| L04-5-09 | Trục "lần gán ô", cột sai số sau 6 lần gán | ✓ | Làm đúng, số đúng, so sánh công bằng. |
| L04-5-09 | Một dòng nêu lợi của lịch tự do | ✗ | Chưa làm. Dải lịch tùy chọn kém hơn tại chỗ mà không có lời giải thích. |
| L04-5-10 | "≤ γ lần mỗi đoạn", ghi tỉ lệ 3/7 và 5/12 | ✓ | Tốt. |
| L04-5-10 | Ý tưởng chứng minh ở mức ô | ✓ phần lớn | Câu đã đúng mức ô. Chưa dẫn về dòng (2) của tính co. |
| L04-5-11 | Thêm phương án "vô hạn lần nhưng thưa" | ✓ | Phương án a làm câu hỏi phân biệt được. Tốt. |
| L04-5-13/14 | Câu (d) về lặp giá trị để minh họa "chưa chứng nhận" | ✗ | Chưa làm. Bài tổng hợp vẫn chỉ luyện lặp chính sách. |
| L04-5-13/14 | Tiêu đề ghi rõ "Bài tập tổng hợp" | ✓ | Đã đổi. |
| Bố cục | Đưa tiêu đề lên đầu trang | ✗ | L04-5-05, 06, 10, 11, 12, 13, 14 vẫn có khoảng trống lớn phía trên tiêu đề. |

Tóm lại: 11 đề xuất làm đủ, 3 làm một phần, 5 chưa làm. Những đề xuất đã làm thì làm đúng ý và số đúng. Ba việc chưa làm có ảnh hưởng nhất: chỗ đổi của lặp chính sách tổng quát, ví dụ "chưa chứng nhận", và lý do cần lịch tự do.

---

## Kiểm trình tự NT-RL-14

**Cả bài (chỉ để định vị, không chấm):**
- Mạch mở đầu nêu đủ:
  - giới hạn của Bài 03: hệ n ẩn ⅔n³ (L04-1-05); phương trình có max, chỉ kiểm được bảng cho sẵn, chưa rõ có nghiệm (L04-1-02);
  - hai bài toán (L04-1-05), ví dụ xe đua (L04-1-06);
  - ứng dụng có nguồn: Golabi 1982, Rust 1987, Simão 2009 (L04-1-07).
- Bài toán 1: thuật toán chính ở mạch 2 đi vòng đủ, có hàm con QUÉT-ĐỒNG-BỘ; mạch 3 là cải tiến tại chỗ.
- Bài toán 2: lặp chính sách ở mạch 4 đi vòng đủ (L04-4-01 → L04-4-15); mạch 5 là mạch cải tiến.
- Thứ tự cải tiến khớp yêu cầu: tại chỗ (mạch 3) → lặp giá trị → tổng quát → bất đồng bộ.

**Vòng rút gọn trong mạch 5** (giới hạn có số → ý tưởng → chỗ đổi → kết quả):

| Cải tiến | Giới hạn bằng số | Ý tưởng + cập nhật tính tay | Chỗ đổi | Chạy tay | Kết quả |
|---|---|---|---|---|---|
| Lặp giá trị | ✓ 9 lượt, tham lam đổi xong ở lượt 1 (L04-5-01); thiếu chữ nối với lặp chính sách | ✓ L04-5-01, L04-5-02 | ✓ hai dòng tô (L04-5-04) | ✓ hiện dần (L04-5-05) | ✓ L04-5-06, L04-5-07 |
| Tổng quát | ~ suy từ L04-5-07 "phụ thuộc… cách đánh giá" | ✓ trục ℓ | ✗ không có mã giả, không có dòng tô | ✓ hộp ℓ = 2 | ~ "rẻ hơn m lần", chưa có tổng |
| Bất đồng bộ | ✓ "736 lượt × 324 ô" | ✓ L04-5-09 | ✓ công thức σ_t | ✓ lưới | ✓ sai số 0,26 so với 0,375; thiếu lợi của lịch tự do |

**Các mục khác:**
- Câu hỏi: có ở L04-5-11.
- Bài tập không có lời giải: có ở L04-5-12 (04.5).
- Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối: có ở L04-5-13 và L04-5-14. Nội dung vẫn chỉ dùng lặp chính sách, chỉ có một câu nhắc V = T*V.

**Ranh giới với Bài 02–03 và giả thiết:**
- Không định nghĩa lại khái niệm cũ. T* là toán tử mới. Q_V có từ L04-4-06. v* được nhắc lại ở L04-5-05.
- Giả thiết "MDP hữu hạn, γ < 1, biết p" có ở L04-5-03 (3), L04-5-04, L04-5-06 và L04-5-10.
- Sự tồn tại của v* lấy từ chính sách ổn định (L04-5-06a). Phép chứng minh tính co ở L04-5-03 không dùng v*. Phần này đạt yêu cầu.

**Lệch trình tự** (tính vào Mạch dẫn dắt):
- L04-5-08 thiếu bước "chỗ đổi" của vòng rút gọn.
- L04-5-01 nêu giới hạn qua hình nhưng không nói đó là bước nào của lặp chính sách.

---

## Góp ý theo trang (ưu tiên các chỗ "không rút ra được")

**1. L04-5-08: thêm chỗ đổi bằng khối mã giả, thay hình vòng π ↔ V**

Hình vòng chỉ minh họa và không chứa ℓ. Thay bằng khối `<pre>` (chữ trong khối không tính âm tiết), dùng lại các tên đã có ở L04-2-06 và L04-4-07:
```
LẶP-CHÍNH-SÁCH-TỔNG-QUÁT(p, γ, V₀, ℓ, η, K)
  V ← V₀;  k ← 0
  lặp:
    π ← CẢI-THIỆN-THAM-LAM(V, π)          ▷ đo Δ*(V) ngay khi tính Q
    nếu Δ*(V) ≤ η hoặc k = K: trả (V, π)
    lặp ℓ lần: V ← QUÉT-ĐỒNG-BỘ(p, π, γ, V)   ▷ (tô) thay ĐÁNH-GIÁ(π): giải hệ
    k ← k + 1
```
- Dưới hàng "13 lượt · 14 lượt · 15 lượt", thêm hàng "chi phí, đơn vị n², m = 2: 26 · 21 · 20". Đã kiểm: 13·2 = 26; 7·2 + 7·1 = 21; 5·2 + 10·1 = 20. Khi đó "rẻ hơn m lần" thành một con số kết quả, và nhãn "tổng gần bằng" có thể bỏ.
- Cạnh điểm ℓ = 1, đổi nhãn thành "cải thiện + lượt T_π đầu = một lượt cực đại", để thấy 14 = 7 + 7.

**2. L04-5-01: nói rõ hình là bước nào của lặp chính sách, và chỉ ra chỗ cực đại khác đánh giá**
- Thêm nhãn trên hình: "vòng 2 của lặp chính sách, đánh giá luôn chậm bằng lượt quét" (khoảng 13 âm tiết). Trang hiện khoảng 13 âm tiết, sau khi thêm khoảng 26, vẫn dưới trần 30.
- Trong công thức hiển thị (không tính âm tiết):
  - ghi vế trái là V₁(M) và V₂(M);
  - viết đủ trung bình 2 + ½·(½·⅔ + ½·(−5/3));
  - đặt ngoặc dưới 1 + ½·⅔ ghi "luôn chậm: 4/3", và dưới số hạng nhanh ghi "cực đại: 7/4".

  Như vậy "cải thiện ngay trong lượt" thấy được bằng một cặp số.
- Tinh chỉnh: L04-5-01 dùng ngưỡng 0,01, còn L04-5-07 và L04-5-08 dùng 10⁻³. Nếu thống nhất 10⁻³ thì đánh giá luôn chậm cần 12 lượt (tôi đã tính: sai số 0,0013 ở lượt 11, 0,00065 ở lượt 12). Con số này đặt cạnh "lặp giá trị: 13 lượt cho cả bài toán" ở L04-5-07 rất có sức thuyết phục.

**3. L04-5-13 và L04-5-14: cho một ví dụ "chưa chứng nhận" và để bài tổng hợp chạm vào lặp giá trị**
- L04-5-13: thêm câu "d. Lặp giá trị từ bảng 0, η = 1: dừng ở lượt nào, trả chính sách nào?" Trang có 4 mục, dưới trần 60.
- L04-5-14:
  - rút câu "Vòng 2: cực đại mỗi cặp… tức V = T*V" còn "Vòng 2: V = T*V";
  - thêm dòng hiện dần: "(d) Δ*(V₄) = 23/32 ≤ 1: dừng ở k = 4, trả π₁, thua v* 1/2 ở Nóng; tham lam thành luôn nhanh từ k = 5."
- Đã kiểm:
  - V₄ = (−337/16; −353/16), V₅ = (−21,78; −22,78);
  - sai số của V₄ là 61/48 ≤ ε = 2;
  - v_π₁ − v* = (−1/6; −1/2).
- Đây là ví dụ duy nhất trong bài cho thấy "sai số bảng ≤ ε" không kéo theo "chính sách tối ưu".
- Ở ô "chưa chứng nhận" của L04-5-07, có thể thêm chú thích "(xem bài tổng hợp, câu d)".

**4. L04-5-09: nêu lợi của lịch tự do**
- Thêm một dòng ngắn (khoảng 10 âm tiết): "Lịch tự do: gán ô cần trước, như quét ngược dãy năm ô." Như vậy dải lịch tùy chọn (0,34) không bị đọc thành "kém mà vẫn dạy".
- Đổi nhãn dải này thành "lịch bất kỳ" và ghi dưới ô sai số "vẫn hội tụ". Trên xe đua hai ô, không lịch nào thắng lịch tại chỗ. Tôi đã thử lịch ưu tiên phần dư lớn: nó trùng M, N, … Vì thế lợi phải dẫn về dãy năm ô của mạch 3, không dựng thêm ví dụ.
- Trang có hình nên trần là 30. Cần chạy `deck_lint.py` sau khi thêm.

**5. L04-5-05: cho lượt chạy tay chạm tới dòng trả của mã giả**
- Thêm vào câu cuối một lượt bấm: "ε = 2: trả V₂ = (7/4; 3/4), sai số 7/4 ≤ 2, π_V = π₁." Trang hiện khoảng 29 âm tiết, sau khi thêm khoảng 38, vẫn dưới trần 40.

**6. L04-5-07: số công thức nội dòng**
- Trang có khoảng 11 công thức nội dòng, gồm 4 trong bảng và 7 ở hai câu dưới, so với trần 4.
- Đề xuất: chuyển số CartPole vào bảng thành cột "CartPole, γ = 0,99", ghi "6 vòng ≈ 1,4·10⁸" và "736 lượt ≈ 1,5·10⁸" (số trong ô bảng không tính). Ghi thêm ε dùng cho 736 lượt để đối chiếu với chặn số lượt ở L04-2-10.

**7. L04-5-06: làm rõ (a), có thể thêm hình**
- "(a) … có nhờ ổn định" nên viết "có: chính sách ổn định cho v_π = T*v_π". Trang vẫn dưới trần 50 và 4 ký hiệu nội dòng.
- Không bắt buộc: thay dòng Ý nghĩa bằng hình cột như L04-2-09.
  - Sai số thật ở k = 0, 1, 2: 25/2, 25/6, 7/4.
  - Đường đứt cho chặn (b): 25/2, 25/4, 25/8.
  - Chấm cho chặn (c): 50/3, 29/6, 7/4. Ở k = 2, chấm trùng đỉnh cột.

**8. L04-5-10: nối lý do ở mức ô với tính co**
- Sửa câu thành: "Ô vừa gán lệch ≤ γ lần lệch lớn nhất, theo (2) của tính co; ô khác giữ; đoạn phủ đủ: cả bảng." Dưới công thức phản ví dụ, ghi thêm "2 + ¼x = x ⇒ x = 8/3".

**9. Bố cục (nhẹ):** đưa tiêu đề lên đầu trang ở L04-5-05, 06, 10, 11, 12, 13 và 14.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L04-5-01: hình không nói đó là vòng 2 của lặp chính sách; phải tự ghép với L04-4-08.
  - L04-5-09: không thấy vì sao cần lịch tùy ý.
- **Hiểu trực quan thuật toán**
  - L04-5-08: không có chỗ đổi; không thấy ℓ nằm ở dòng nào và dừng theo gì.
  - L04-5-04, L04-5-07: "chưa chứng nhận" không có ví dụ cho thấy hậu quả.
- **Mạch dẫn dắt**
  - L04-5-08: lệch NT-RL-14, vì vòng rút gọn thiếu bước "chỗ đổi".
  - L04-5-01: chỗ nối từ lặp chính sách sang lặp giá trị thiếu một câu.
  - L04-5-13, L04-5-14: bài tổng hợp không tổng hợp công cụ của mạch 5.
- **Trực quan hóa**
  - L04-5-08: hình vòng π ↔ V chỉ minh họa, không mang ℓ.
  - L04-5-06: phép so sánh sai số với hai chặn chỉ có công thức.
- **Liên kết ví dụ–toán:** chỉ còn tinh chỉnh.
  - L04-5-01: số −½ bị nén.
  - L04-5-10: hệ số ¼ và số 8/3 chưa có đường tính.
- **Cân bằng trực giác–chứng minh**
  - L04-5-08: hội tụ khi ℓ ở giữa không có trực giác (chỉ ghi "đọc thêm").
  - π_V trả về không có kết quả hay ví dụ nào nói nó tốt đến đâu.
- **Từ lý thuyết đến thuật toán**
  - L04-5-08: không có mã giả để gắn ℓ với tính chất.
  - L04-5-04: dòng trả π_V được chú thích trung thực nhưng không gắn với bảo đảm nào.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên đều sửa trên trang hiện có, không thêm trang.

Có một câu hỏi nhắc lại từ lần trước, chưa thấy trả lời: theo TB25, biến thể xe đua γ = 0,9 (L04-5-12) và biến thể chi phí c = 13 (L04-5-13, L04-5-14, có tính tay đầy đủ) có được xem là "một cách tham số hóa" không? Đề xuất câu (d) ở trên dùng lại đúng biến thể c = 13, không thêm biến thể mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vì sao cần lặp giá trị và ℓ ở giữa nay đọc được từ L04-5-01, L04-5-07, L04-5-08, nhưng L04-5-01 không nói hình là vòng 2 của lặp chính sách, và lý do cần lịch tự do (L04-5-09) không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: lặp giá trị và bất đồng bộ kể lại được trọn và khớp lượt chạy tay; lặp chính sách tổng quát chưa có chỗ đổi (L04-5-08), và "chưa chứng nhận" chưa có ví dụ. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, chỗ chuyển L04-5-07 → L04-5-08 nay có lý do; còn lệch NT-RL-14 ở L04-5-08 (thiếu chỗ đổi) và bài tổng hợp chưa dùng công cụ của mạch. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình co có chuỗi bất đẳng thức, lưới bất đồng bộ cùng đơn vị lần gán, bậc thang có tỉ lệ; còn hình vòng ở L04-5-08 không mang ℓ và L04-5-06 chưa vẽ phép so sánh chặn. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi công thức chính (T*, ba dòng co, (b), (c), chi phí, cập nhật σ_t, phản ví dụ) có dòng thay số xe đua hay CartPole; chỉ còn tinh chỉnh (−½ ở L04-5-01, ¼ và 8/3 ở L04-5-10). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính co, hội tụ và bất đồng bộ đều có cả trực giác trên ví dụ lẫn ý tưởng chứng minh; còn hội tụ khi ℓ ở giữa và chất lượng của π_V thiếu trực giác. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mọi dòng của LẶP-GIÁ-TRỊ gắn với nhìn trước, T* hay chặn (c); lặp chính sách tổng quát chưa có mã giả, và dòng trả π_V không gắn với bảo đảm nào. |
