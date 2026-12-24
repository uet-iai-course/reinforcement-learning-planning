# Nhận xét của Claude CLI (thay Codex): mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 8 trang (L04-3-00, L04-3-01, L04-3-02, L04-3-03, L04-3-04, L04-3-05, L04-3-06, L04-3-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Cập nhật tại chỗ và thứ tự quét" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/3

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
# Nhận xét bản sửa lần này: Mạch 3, "Cập nhật tại chỗ và thứ tự quét" (L04-3-00 → L04-3-07)

**Tóm tắt.** Lần sửa này làm được ba việc: thêm ngoặc $G_\pi V$ ở 3-03, thêm câu dẫn "γ chỉ là chặn trên" ở 3-05, thêm biểu đồ sai số của xe đua ở 3-05. Nhờ vậy, chỗ chuyển 3-04 → 3-05 đã có lý do. Hai chỗ khác vẫn để sinh viên phải đoán: thừa số $\gamma$ trong Kết luận ở 3-04, và chỗ khác nhau giữa $G_\pi$ và $T_\pi$ trên công thức ở 3-03. Ngoài ra, hình xe đua không còn trong ảnh trạng thái cuối của 3-05. Mạch dẫn dắt lên 9. Các tiêu chí còn lại giữ như lần trước.

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 8 trang, cùng những gì mạch 1–2 đã dạy: $T_\pi$, phần dư, xe đua với $\pi_1$, 9 lượt đồng bộ.)*

### 1. Ý đồ của phần này

- **Vấn đề:** đánh giá lặp đồng bộ trên xe đua cần 9 lượt. Trong một lượt, mọi ô đều đọc bảng cũ: Nóng vẫn đọc 0 dù Mát vừa có 2 (L04-3-01).
- **Cách giải:** dùng một bảng và ghi đè ngay theo một thứ tự quét, để ô tính sau đọc được giá trị mới hơn, gần đích hơn. Trục số ở 3-01 cho thấy điều này: tại chỗ được 3/2, đồng bộ được 1, đích là 5/2.
- **Phần này đi từ đâu tới đâu:** từ ý tưởng (3-01), qua listing (3-02) và chạy tay (3-03), tới chứng minh rằng cách mới vẫn hội tụ về $v_\pi$ với cùng chặn $\gamma$ và cùng cách dừng theo $\Delta$ (3-04). Sau cùng, 3-05 cho thấy $\gamma$ chỉ là chặn trên: thứ tự quét đổi tốc độ thật. Dãy năm ô cần 1 lượt nếu quét ngược, 4 lượt nếu quét xuôi.

Kể lại được đủ ý đồ. Nghịch lý "cùng $\gamma$ mà nhanh hơn" mà lần trước còn treo nay được câu dẫn ở 3-05 gỡ.

Phải đoán một chỗ: **con số "7 lượt" của xe đua (L04-3-05)**. Theo `mach.md`, con số này nằm trên biểu đồ xe đua. Nhưng ảnh trạng thái cuối của 3-05 chỉ còn hình dãy năm ô. Nhiều khả năng biểu đồ bị lớp dãy năm ô thay ở lượt bấm 1. Như vậy, trạm cuối của vòng cải tiến (9 → 7) không còn trên mặt trang sau cùng.

### 2. Các phương pháp

**(a) ĐÁNH-GIÁ-TẠI-CHỖ**

- **Ý tưởng:** chỉ giữ một bảng. Ô nào vừa tính xong thì các ô sau trong cùng lượt đọc ngay giá trị đó.
- **Các bước, kể bằng lời:**
  - Bắt đầu từ bảng toàn 0.
  - Đi qua các trạng thái theo thứ tự cho trước, mỗi trạng thái đúng một lần.
  - Ở mỗi trạng thái, tính giá trị nhìn trước một bước theo $\pi$, đọc bảng đúng như nó đang là.
  - So giá trị vừa tính với giá trị cũ của ô, giữ độ đổi lớn nhất, rồi ghi đè.
  - Hết lượt thì tăng bộ đếm. Dừng khi độ đổi lớn nhất không vượt ngưỡng, hoặc khi hết ngân sách.
- **Vì sao giải được bài toán 1:**
  - Một lượt là ánh xạ $G_\pi$. Ở 3-03, ngoặc nhọn gom hai phép gán thành $G_\pi V$.
  - $G_\pi$ co ít nhất $\gamma$ lần (3-04a), và $v_\pi$ đứng yên dưới $G_\pi$ vì phép gán tại $v_\pi$ là phương trình Bellman (3-04b). Vậy lặp $G_\pi$ dồn bảng về $v_\pi$.
  - $\Delta$ đo trong lượt chính là $\lVert G_\pi V-V\rVert_\infty$ (ngoặc "$=\Delta$"), nên chặn sai số giống phần dư ở mạch 2.
- **Khác đánh giá lặp ở chỗ:**
  - chỉ giữ một bảng;
  - đọc giá trị mới nhất;
  - đo $\Delta$ ngay trong lượt;
  - trả bảng sau lượt, với chặn có thêm thừa số $\gamma$;
  - kết quả từng lượt phụ thuộc thứ tự: Mát trước Nóng cho Mát = 2 (3-03), Nóng trước Mát cho 9/4 (3-06).
- **Chỗ phải đoán, hoặc không rút ra được từ trang chiếu:**
  - (i) **$G_\pi$ khác $T_\pi$ ở đâu, nhìn trên công thức (L04-3-03).** Ngoặc "$G_\pi V$" cho biết $G_\pi$ là hai phép gán gộp lại. Nhưng hai dòng có đúng dạng của $T_\pi$, và vế phải đều ghi $V(\mathrm M)$, $V(\mathrm N)$. Không có gì trên công thức cho thấy dòng thứ hai đọc $V(\mathrm M)$ vừa ghi. Sinh viên chỉ thấy chỗ khác khi ghép với cột "đọc" tô vàng, mà màu vàng không có chú giải.
  - (ii) **Thừa số $\gamma$ trong "Kết luận: bảng trả về sai số $\le\gamma\Delta/(1-\gamma)$" (L04-3-04): không rút ra được từ trang chiếu.** Trang không nói đây là (a) với $U=v_\pi$ ghép với (b). Trang cũng không có dòng thay số.
  - (iii) **Vì sao xe đua chỉ lợi 2 lượt, còn dãy năm ô lợi 3 trong 4 (L04-3-05): không rút ra được từ trang chiếu.** Trang có ghi "chuyển một chiều" cho dãy năm ô. Nhưng trang không nói xe đua chuyển hai chiều (Mát ↔ Nóng), nên không thứ tự nào để mọi ô chỉ đọc ô đã ghi.

**(b) Chọn thứ tự quét: quét ngược hướng chuyển**

- **Ý tưởng:** chọn thứ tự sao cho mỗi ô đọc ô đứng sau nó khi ô đó đã được ghi.
- **Các bước:**
  - Quét ngược, từ c4 về c1: c4 có ngay 10; c3 đọc c4 vừa ghi nên được 8; cứ thế đến c1 = 4,58. Một lượt là đúng cả dãy.
  - Quét xuôi: mỗi lượt vùng "đã đúng" chỉ lùi thêm một ô, nên cần 4 lượt.
- **Vì sao:** giá trị đúng lan ngược chiều chuyển. Quét theo đúng chiều lan thì một lượt là lan hết.
- **Khác (a) ở chỗ:** phép gán giữ nguyên, chỉ đổi thứ tự.
- **Chỗ phải đoán (L04-3-05):**
  - Ở hàng "quét xuôi: lượt 1", mũi tên "đọc ô chưa ghi" chỉ vào c3, mà ô c3 trên hình ghi −1. Thật ra lúc được đọc, c3 còn bằng 0. Sinh viên tính lại $-1+0{,}9\cdot(-1)$ thì ra $-1{,}9$, không khớp $-1$ của c2.
  - Trang không nói rằng quét xuôi trên dãy này cho đúng các số của đồng bộ. Hai hàng số trùng nhau, nhưng không có nhãn nào chỉ ra.

### 3. Các công thức chính

| Trang | Công thức | Kể lại thành phần | Chỗ thiếu |
|---|---|---|---|
| 3-01 | $1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ | 1 là thưởng của "chậm" ở Nóng. ½ ngoài ngoặc là $\gamma$. ½·2 là xác suất sang Mát nhân giá trị Mát vừa ghi (ô có khung). ½·0 là xác suất ở lại Nóng nhân giá trị cũ. Kết quả ghi đè ô Nóng. | Đủ, có nhãn dưới từng số hạng. |
| 3-02 | $x\leftarrow\sum_a\pi(a\mid s)\sum p\,[r+\gamma V(s')]$ | Kỳ vọng của thưởng cộng $\gamma$ nhân giá trị ô kế, đọc từ bảng hiện thời. | Đủ, nhờ $T_\pi$ ở mạch 2. |
| 3-02 | $\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$, rồi $V(s)\leftarrow x$ | Độ đổi lớn nhất trong lượt, so với $V(s)$ cũ. Dòng này đặt trước dòng "ghi đè ngay". | Đủ. |
| 3-03 | $V(\mathrm M)\leftarrow2+\tfrac12(\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N))$, ngoặc $G_\pi V$ | 2 là thưởng của "nhanh"; ½ là $\gamma$; hai số ½ trong ngoặc là xác suất về Mát hay sang Nóng. Ngoặc gom hai phép gán thành một lượt. | Vế phải của dòng N không đánh dấu $V(\mathrm M)$ là giá trị mới. Ô vàng ở cột "đọc" không có chú giải. |
| 3-03 | "Lượt 2: $\tfrac58$ so với $\tfrac34$" | Sai số lớn nhất sau lượt 2, tại chỗ so với đồng bộ. | Không nói rằng $\tfrac34=\gamma\cdot\tfrac32$ đúng bằng chặn, còn $\tfrac58$ nằm dưới chặn. Câu "γ chỉ là chặn trên" ở 3-05 phải tự ghép với dòng này. |
| 3-04 | (a) $\lVert G_\pi U-G_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ | Sau một lượt, độ lệch lớn nhất giữa hai bảng nhỏ đi ít nhất $\gamma$ lần. Chuỗi số: $(4;0)\xrightarrow{M}(1;0)\xrightarrow{N}(1;\tfrac14)$, và $1\le\tfrac12\cdot4$. | Đủ. Ý tưởng chứng minh khớp chuỗi số. |
| 3-04 | (b) $G_\pi v_\pi=v_\pi$; $\lVert V-v_\pi\rVert_\infty\le\Delta/(1-\gamma)$ | $v_\pi$ đứng yên dưới $G_\pi$. $\Delta$ đo được, nhân $\tfrac1{1-\gamma}=2$ thì chặn sai số của bảng đầu lượt: $\tfrac72\le4$. | Đủ. Dạng công thức giống trang phần dư ở mạch 2. |
| 3-04 | Kết luận $\le\gamma\Delta/(1-\gamma)$ | Chặn sai số của bảng sau lượt. | **Không rút ra được từ trang chiếu (L04-3-04):** không biết thừa số $\gamma$ từ đâu ra, và không có dòng thay số $\tfrac32\le\tfrac12\cdot4$. |
| 3-05 | Các số 8; 6,2; 4,58 | Mỗi số bằng −1 cộng 0,9 nhân ô bên phải. Sinh viên tự tính được từ nhãn "+10, −1, γ = 0,9". | Trên hình không có đường tính nào. Một nhãn $-1+0{,}9\cdot10$ dưới c3 là đủ. |
| 3-06 | $V(\mathrm M)\leftarrow2+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot1)=\tfrac94$ | Mát đọc Nóng vừa ghi bằng 1. | Đủ. |

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Mức độ |
|---|---|---|
| 1. 3-03: định nghĩa $G_\pi$ | Làm một phần | Có ngoặc "$G_\pi V$" gom hai phép gán, nên ký hiệu đã có nghĩa. Nhưng công thức vẫn trông như $T_\pi$, vì dòng N không đánh dấu $V(\mathrm M)$ mới. Câu "$G_\pi$ khác $T_\pi$" vẫn đứng một mình. |
| 1. 3-03: so tốc độ với $\gamma$ ngay trên số của bảng | Chưa làm | Dòng cuối giữ nguyên "Lượt 2: $\tfrac58$ so với $\tfrac34$". |
| 1. 3-03: tô màu lục riêng số vừa ghi đè, bỏ ô vàng | Chưa làm | Vẫn tô vàng cả ô, không chú giải. |
| 2. 3-04: Kết luận nêu "(a) với $U=v_\pi$" | Chưa làm | Đây là chỗ hổng lớn nhất còn lại của mạch. |
| 2. 3-04: dòng thay số $\tfrac32\le\gamma\cdot4$ | Chưa làm | |
| 3. 3-05: câu dẫn về chặn trên | Đã làm, theo cách khác | Câu "$\gamma$ chỉ là chặn trên; thứ tự quét đổi tốc độ thật." gỡ được nghịch lý 3-04 → 3-05. Tốt. |
| 3. 3-05: đường tính cho "7 lượt" | Đã làm bằng biểu đồ (theo `mach.md`) | Biểu đồ thang log cho sai số từng lượt (3,5; 1,5; 0,625; …; 0,0073) và vạch 0,01. Đây là một đường tính tốt, và mạnh hơn đề xuất lần trước. Nhưng ảnh trạng thái cuối không còn biểu đồ (xem đề xuất 3). |
| 3. 3-05: nhãn "như đồng bộ", lý do xe đua lợi ít | Chưa làm | Dòng cuối "Dãy năm ô, chuyển một chiều…" vẫn còn. Không có câu "xe đua chuyển hai chiều". |
| 4. 3-02: dòng chi phí $O(n^2m)$, chú thích "bảng sau lượt" | Chưa làm | |

Tôi đã kiểm lại số liệu: 3-03 (23/8; 67/32; sai số (5/8; 13/32); Δ = 2 và 7/8), 3-04 ($G_{\pi_1}U=(3;\tfrac74)$, hiệu $(1;\tfrac14)$), biểu đồ xe đua (tại chỗ: 0,258; 0,106; 0,0435; 0,0178; 0,0073, tức 7 lượt; đồng bộ: 0,0117 ở $k=8$ và 0,0059 ở $k=9$, tức 9 lượt), dãy năm ô, 3-06. **Tất cả đều đúng.**

---

## Vấn đề theo trang và đề xuất (theo thứ tự ưu tiên)

### 1. L04-3-04: nêu nguồn gốc thừa số $\gamma$ trong Kết luận
*(Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Hiểu trực quan thuật toán)*

- **Vấn đề:** Kết luận là kết quả được listing dùng ở 3-02 ("▷ sai số ≤ γΔ/(1−γ)"). Nhưng trên trang, kết quả này không có dòng chứng minh và không có dòng thay số. Đây là chỗ "không rút ra được" duy nhất ở ý 3 của mục Kể lại.
- **Đề xuất 1:** đổi Kết luận thành:
  > Kết luận: (a) với $U=v_\pi$, rồi (b): bảng trả về sai số $\le\gamma\Delta/(1-\gamma)$.
- **Đề xuất 2:** thêm vào hàng thứ ba của bảng số, chỉ thêm công thức nên không tốn âm tiết:
  > $\lVert G_{\pi_1}V-v_{\pi_1}\rVert_\infty=\tfrac32\le\gamma\cdot4=2$
- **Mật độ:** trang hiện khoảng 47/50 âm tiết. Để vừa trần sau khi thêm, rút ý tưởng chứng minh thành "Ô vừa gán đọc ô lệch $\le\lVert U-V\rVert_\infty$, nhân $\gamma$; tại $v_\pi$, phép gán là phương trình Bellman." (bớt "các" và "rồi"). Tổng khoảng 49/50.

### 2. L04-3-03: cho công thức thấy chỗ khác $T_\pi$; nối $\tfrac58$, $\tfrac34$ với $\gamma$
*(Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Trực quan hóa)*

- **Trong công thức hiển thị** (không tính âm tiết):
  - ở dòng $V(\mathrm N)$, tô $V(\mathrm M)$ màu lục, đúng màu "đọc mới" của 3-01, và ghi dưới nó nhãn "vừa ghi";
  - đổi nhãn ngoặc thành $G_\pi V$ kèm chữ nhỏ "một lượt, M rồi N".

  Khi đó sinh viên thấy ngay trên công thức: hai dòng chỉ khác $T_\pi$ ở một ô đọc.
- **Bảng:** bỏ khung vàng cả ô ở cột "đọc". Chỉ tô lục các số vừa ghi trong lượt:
  - hàng 2: số 2;
  - hàng 3: số $\tfrac32$ (đồng bộ ở lượt 2 sẽ đọc 1);
  - hàng 4: số $\tfrac{23}8$.

  Màu đã có nghĩa từ 3-01, nên không cần chú giải.
- **Dòng cuối:** thay bằng một công thức hiển thị thứ hai (trang mới có một):
  $$\text{lượt 2: }\max(\tfrac58;\tfrac{13}{32})=\tfrac58\;<\;\gamma\cdot\tfrac32=\tfrac34=\max(\tfrac34;\tfrac34)\ \text{(đồng bộ)}$$
  Dòng này nói thẳng: đồng bộ chạm đúng chặn $\gamma$, tại chỗ xuống dưới chặn. Câu dẫn ở 3-05 khi đó có chỗ dựa ngay ở trang trước.

### 3. L04-3-05: giữ biểu đồ xe đua trên mặt trang cuối; sửa mũi tên "đọc ô chưa ghi"
*(Trực quan hóa, Mạch dẫn dắt, Liên kết ví dụ–toán)*

- **Kiểm trước:** biểu đồ xe đua có trong `mach.md` nhưng không có trong ảnh trạng thái cuối.
  - Nếu biểu đồ bị lớp dãy năm ô thay ở bấm 1: hai kết quả (xe đua 7 so với 9; dãy năm ô 1 so với 4) không bao giờ cùng hiện. Trang cuối mất con số đóng vòng cải tiến mà 3-01 đã mở ("9 lượt").
  - Nếu biểu đồ không hiện ra được: sai số "7 lượt" không có trên trang.
- **Đề xuất bố cục:** đặt hai hình cạnh nhau, không chồng lớp.
  - Trái: biểu đồ xe đua, thu gọn còn hai đường và thẻ "7 lượt / 9 lượt".
  - Phải: dãy năm ô.
  - Đổi tiêu đề thành "Thứ tự quét đổi tốc độ: xe đua và dãy năm ô".
- **Nhãn hình**, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
  - trên biểu đồ: "Mát ↔ Nóng: hai chiều";
  - trên mũi tên chuyển của dãy: "một chiều";
  - cạnh khối quét xuôi: "như đồng bộ".

  Có ba nhãn này thì bỏ được dòng cuối "Dãy năm ô, chuyển một chiều: …". Tổng chữ khoảng 12/30. Sinh viên tự kể được vì sao xe đua chỉ lợi 2 lượt: hai chiều thì luôn có ô đọc ô chưa ghi.
- **Sửa mũi tên đứt nét:** vẽ lại ở hàng "quét xuôi: lượt 1", từ c4 sang c3, ghi "c4 còn 0". Mũi tên này đối xứng với mũi tên lục "đọc ô vừa ghi" (c4 = 10 → c3) ở hàng quét ngược. Hai mũi tên cùng một ô cho hai kết quả: −1 và 8. Mũi tên hiện tại chỉ vào ô c3 đang ghi −1, nên gây nhầm.
- **Đường tính:** dưới ô c3 của hàng quét ngược, thêm nhãn công thức $-1+0{,}9\cdot10=8$.

### 4. L04-3-02: thêm dòng chi phí; chú thích dòng trả về
*(Từ lý thuyết đến thuật toán, Mạch dẫn dắt)*

- **Câu dẫn:** "Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai; mỗi lượt vẫn $O(n^2m)$." Khoảng 14 âm tiết. Vòng rút gọn khi đó có đủ khâu "đánh giá một dòng" về chi phí và bộ nhớ.
- **Dòng trả về trong `<pre>`** (không tính âm tiết): `trả (V, Δ)  ▷ bảng sau lượt; (a) với U = vπ: sai số ≤ γΔ/(1−γ)`.
  - Chú thích này trả lời trước câu sinh viên sẽ hỏi: trang 2-08 dặn "trả $V$, bảng mà chặn phần dư áp dụng", vậy sao ở đây lại trả bảng sau lượt.
  - Dòng trả về nên được tô như dòng đổi, vì nghĩa của $k$ và của bảng trả về đã khác ĐÁNH-GIÁ-LẶP.
- **Tinh chỉnh:** `▷ Quá nhiệt giữ 0` ở dòng "với mỗi s theo thứ tự", giống chú thích ô kết thúc trong QUÉT-ĐỒNG-BỘ.

### 5. L04-3-00: từ khóa "cùng hệ số co"
*(Ý đồ của mạch, tinh chỉnh)*

Sau mạch này, sinh viên cần nhớ: $\gamma$ là chặn chung, còn tốc độ thật đổi theo thứ tự. Cụm "cùng hệ số co" dễ đọc thành "cùng tốc độ" và nghịch với câu dẫn ở 3-05. Đề xuất đổi thành "cùng chặn co $\gamma$". Trang vẫn giữ 5 cụm, đúng NT-RL-18.

### 6. Các trang không cần sửa
- **L04-3-01:** giữ nguyên. Hai khung có mũi tên đọc cũ và đọc mới. Công thức có nhãn từng số hạng. Trục số cho thấy tại chỗ gần đích hơn. Đây là trang mạnh nhất của mạch.
- **L04-3-06:** câu hỏi kiểm đúng chỗ phụ thuộc thứ tự. Các phương án nhiễu hợp lý: 2 là kết quả của Mát trước Nóng; 5/2 là kết quả khi dùng nhầm 1 cho cả hai ô. Tinh chỉnh tùy chọn: thêm sau lời giải "khác 2 ở 3-03: thứ tự đổi từng lượt, không đổi đích".
- **L04-3-07:** đề đúng luật, có ghi nguồn "Bài tập 04.3". Câu (c) thành phép kiểm thật khi 3-03 đã nêu "$<\gamma\cdot\tfrac32$". Đáp số lượt 2 là $\max(\tfrac{31}{64};\tfrac{11}{16})=\tfrac{11}{16}$, tỉ số $\tfrac{11}{24}<\tfrac12$: không trái với $\gamma$.

---

## Kiểm trình tự NT-RL-14 cho Bài 04 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| Giới hạn của Bài 03 | 1-02 ("có max; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm"), 1-05 ($\tfrac23n^3$) | (chung) | ✓ |
| 1. Bài toán | 1-05 | 1-05, 4-01 | ✓ |
| 2. Ví dụ (xe đua) | 1-06 | 1-06, 4-02 | ✓ Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-07 (Golabi 1982, Rust 1987, Simão 2009) | 1-07; 4-03 (CartPole, nguồn là notebook) | Ngoài mạch 3, không chấm |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | ✓ |
| 5. Ý tưởng, kèm cập nhật tính tay | 2-05 | 4-06 | ✓ |
| 6. Listing | 2-06 | 4-07 | ✓ |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | ✓ |
| 8. Cài đặt | 2-08 | 4-09 | ✓ |
| 9. Hội tụ, chệch–phương sai, chi phí | 2-09, 2-10 | 4-10 → 4-13 | ✓ |
| 10. Cải tiến | **Mạch 3** | Mạch 5 (lặp giá trị, tổng quát, bất đồng bộ) | ✓ Mạch cải tiến đi ngay sau mạch thuật toán chính của cùng bài toán |
| Câu hỏi / Bài tập | 2-11 / 2-12; **3-06 / 3-07** | 4-14 / 4-15; 5-11 / 5-12 | ✓ |
| Bài tập tổng hợp có Lời giải | — | 5-13, 5-14, cuối mạch nội dung cuối | ✓ |
| Sự tồn tại của $v_*$ | Mạch 3 không dùng $v_*$ | 4-01 "chưa rõ có nghiệm" → 4-11(c) → 5-06(a) | ✓ Không bước nào giả thiết trước |

**Giả thiết và ranh giới:**
- Mệnh đề 3-04 ghi đúng "MDP hữu hạn, $\gamma<1$".
- Hàm động lực $p$ là đầu vào của listing 3-02.
- Mạch 3 chỉ nhắc lại $v_\pi$ ("Nhắc lại: … đích $v_{\pi_1}$") và phương trình Bellman ("phép gán tại $v_\pi$ là phương trình Bellman"), không định nghĩa lại ✓.

**Vòng rút gọn của mạch 3:**

| Khâu | Trang | Đánh giá |
|---|---|---|
| Giới hạn bằng một con số | 3-01 ("Đồng bộ, 9 lượt") | ✓ |
| Ý tưởng, kèm một cập nhật tính tay | 3-01 | ✓ |
| Chỗ thay đổi | 3-02, các dòng tô | ✓ Dòng trả về đổi nghĩa nhưng chưa tô (đề xuất 4) |
| Một bước chạy tay | 3-03 | ✓ |
| Đánh giá | 3-04 (hội tụ), 3-05 (tốc độ) | ✓ Chỗ chuyển 3-04 → 3-05 nay có lý do. ⚠ Còn thiếu dòng chi phí |
| Kết quả | 3-05 (biểu đồ: 7 so với 9; dãy năm ô: 1 so với 4) | ⚠ Biểu đồ xe đua không còn ở trạng thái cuối |

Không còn chỗ lệch trình tự nào phải trừ ở "Mạch dẫn dắt". Hai điểm ⚠ ở trên là tinh chỉnh, sửa được trong trần âm tiết.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu cần tác giả xác nhận:

- Ở 3-05, biểu đồ xe đua cố ý bị lớp dãy năm ô thay ở bấm 1 (chồng lớp), hay là lỗi hiển thị? Nếu là cố ý, đề xuất 3 (đặt hai hình cạnh nhau) vẫn nằm trong trần 30 âm tiết của trang có hình. Điểm dưới đây giả định biểu đồ hiện được trước bấm 1, như `mach.md` ghi. Nếu biểu đồ không hiện ra được, "Mạch dẫn dắt" nên hạ về 8,5.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: trang mở mạch (9 lượt, đọc bảng cũ) và câu dẫn mới ở 3-05 cho kể lại được mục đích và lý do. Chưa lên 9 vì mục Kể lại còn chỗ không rút ra được (thừa số $\gamma$ ở 3-04; vì sao xe đua chỉ lợi 2 lượt ở 3-05). |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước, lý do và lượt chạy tay khớp listing; $G_\pi$ đã có nghĩa nhờ ngoặc. Nhưng công thức ở 3-03 chưa cho thấy chỗ khác $T_\pi$, và ô vàng chưa có chú giải. |
| Mạch dẫn dắt | 9 | Mốc 9: vòng rút gọn đủ khâu (9 → ý tưởng → dòng tô → chạy tay → hội tụ → tốc độ). Chỗ chuyển 3-04 → 3-05 nay có lý do "$\gamma$ chỉ là chặn trên". Góp ý còn lại (dòng chi phí, giữ biểu đồ ở trạng thái cuối) là tinh chỉnh. |
| Trực quan hóa | 8,5 | Mốc 8: hình 3-01, biểu đồ xe đua và dãy năm ô mang ý chính. Còn mũi tên "đọc ô chưa ghi" chỉ vào ô ghi −1, hai hình xe đua và dãy năm ô không cùng hiện, ô vàng ở 3-03 không chú giải. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi công thức ở 3-01, 3-03, 3-04 có thay số. Còn Kết luận $\gamma\Delta/(1-\gamma)$ chưa có dòng thay số, và $\tfrac58$, $\tfrac34$ chưa nối với $\gamma\cdot\tfrac32$. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: (a) và $G_\pi v_\pi=v_\pi$ có ý tưởng chứng minh khớp chuỗi số; "nhanh hơn chặn" có trực giác (trục số 3-01, biểu đồ 3-05). Còn kết quả chính "bảng trả về sai số $\le\gamma\Delta/(1-\gamma)$" thiếu dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với ý tưởng ở 3-01, với ngoặc "$=\Delta$" và Kết luận ở 3-04, hoặc với thứ tự quét ở 3-05. Dòng chi phí và chú thích bảng trả về chỉ là tinh chỉnh. |
