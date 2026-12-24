# Nhận xét của Claude CLI (thay Codex): mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-01, L04-3-02, L04-3-03, L04-3-04, L04-3-05, L04-3-06, L04-3-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét bản sửa: Mạch 3, "Cập nhật tại chỗ và thứ tự quét" (L04-3-00 → L04-3-07)

**Tóm tắt.** Lần sửa này xử lý xong chỗ hổng lớn nhất của lần trước, ở L04-3-04: Kết luận nay ghi rõ "(a) với $U=v_\pi$, rồi (b)" và có dòng thay số $\tfrac32\le2$. Ở L04-3-05, câu dẫn có thêm "xe đua chuyển hai chiều", và mũi tên đứt nét có nhãn "còn 0". Nhờ vậy, mục Kể lại không còn chỗ nào "không rút ra được từ trang chiếu". Ý đồ của mạch và Cân bằng trực giác–chứng minh lên 9.

Ba chỗ vẫn bắt sinh viên phải đoán:
- L04-3-03: công thức $G_\pi V$ trông y hệt $T_\pi$, ô vàng không có chú giải, và $\tfrac58$, $\tfrac34$ chưa nối với $\gamma$.
- L04-3-05: hai mũi tên đọc ngược chiều quy ước của L04-3-01.
- L04-3-05: biểu đồ xe đua và dãy năm ô không cùng hiện.

Mọi số liệu đều đã được kiểm lại và đều đúng: L04-3-03, L04-3-04, biểu đồ, dãy năm ô, L04-3-06, và đáp số bài tập L04-3-07 là $\tfrac{11}{16}$, tỉ số $\tfrac{11}{24}<\tfrac12$.

---

## Kể lại như sinh viên

*Chỉ dựa vào ảnh và chữ trên 8 trang, cùng những gì mạch 1–2 đã dạy: $T_\pi$, phần dư, xe đua với $\pi_1$, đồng bộ cần 9 lượt.*

### 1. Ý đồ của phần này

- **Vấn đề:** đánh giá lặp đồng bộ trên xe đua tốn 9 lượt. Lý do là trong một lượt, ô sau vẫn đọc bảng cũ: Nóng đọc 0 dù Mát vừa có 2 (L04-3-01).
- **Cách giải:** chỉ giữ một bảng và ghi đè ngay theo một thứ tự quét. Ô tính sau nhờ đó đọc được giá trị mới, gần đích hơn. Trục số ở L04-3-01 cho thấy điều này: tại chỗ được $\tfrac32$, đồng bộ được 1, đích là $\tfrac52$.
- **Đi từ đâu tới đâu:**
  - ý tưởng (L04-3-01);
  - listing (L04-3-02);
  - chạy tay hai lượt (L04-3-03);
  - chứng minh cách mới vẫn về đúng $v_\pi$, cùng chặn co $\gamma$, cùng cách dừng theo $\Delta$, và bảng trả về còn tốt hơn $\gamma$ lần (L04-3-04);
  - cuối cùng (L04-3-05): $\gamma$ chỉ là chặn trên, tốc độ thật phụ thuộc thứ tự. Xe đua chuyển hai chiều nên chỉ lợi 2 lượt (7 so với 9). Dãy năm ô chuyển một chiều nên quét ngược chỉ cần 1 lượt, quét xuôi cần 4.

Kể lại được đầy đủ từ mặt trang.

### 2. Các phương pháp

**(a) ĐÁNH-GIÁ-TẠI-CHỖ**

- **Ý tưởng:** một bảng duy nhất. Ô vừa tính xong được các ô sau trong cùng lượt đọc ngay.
- **Các bước, kể bằng lời:**
  1. Bắt đầu từ bảng toàn 0.
  2. Đi qua các trạng thái theo thứ tự cho trước, mỗi trạng thái đúng một lần.
  3. Ở mỗi trạng thái, tính giá trị nhìn trước một bước theo $\pi$, đọc bảng đúng như nó đang là lúc đó.
  4. So giá trị mới với giá trị cũ của ô, giữ độ đổi lớn nhất, rồi ghi đè.
  5. Hết lượt thì đếm thêm một lượt. Dừng khi độ đổi lớn nhất không vượt ngưỡng, hoặc khi hết ngân sách.
- **Vì sao giải được bài toán 1:**
  - Cả lượt là một ánh xạ $G_\pi$ (ngoặc nhọn ở L04-3-03).
  - $G_\pi$ co ít nhất $\gamma$ lần (L04-3-04a). $v_\pi$ đứng yên dưới $G_\pi$, vì tại $v_\pi$ phép gán chính là phương trình Bellman (L04-3-04b). Vậy lặp $G_\pi$ dồn bảng về $v_\pi$.
  - $\Delta$ đo ngay trong lượt bằng đúng $\lVert G_\pi V-V\rVert_\infty$, nên chặn sai số giống phần dư ở mạch 2.
  - Bảng trả về là bảng sau lượt, nên được thêm thừa số $\gamma$. Kết luận ở L04-3-04 nói rõ lý do: (a) với $U=v_\pi$, rồi (b).
- **Khác đánh giá lặp ở chỗ:**
  - một bảng thay hai;
  - đọc giá trị mới nhất;
  - đo $\Delta$ trong lượt;
  - trả bảng sau lượt;
  - kết quả từng lượt phụ thuộc thứ tự: Mát trước Nóng cho Mát $=2$ (L04-3-03), Nóng trước Mát cho $\tfrac94$ (L04-3-06).
- **Chỗ phải đoán:**
  - (i) **L04-3-03, công thức $G_\pi V$.** Hai dòng gán có đúng dạng $T_\pi$, nên không gì trên công thức cho thấy $V(\mathrm M)$ ở dòng Nóng là giá trị vừa ghi. Sinh viên phải ghép với cột "đọc", mà ở cột này ba ô tô vàng (hàng 2, 3, 4) không có chú giải. Ô vàng ở hàng 3 còn gây nhiễu: Mát ở lượt 2 đọc bảng đầu lượt, tức là đọc đúng như $T_\pi$ trên bảng đó.
  - (ii) **L04-3-03, dòng cuối.** "Lượt 2: $\tfrac58$ so với $\tfrac34$" không nói rằng $\tfrac34=\gamma\cdot\tfrac32$ chạm đúng chặn, còn $\tfrac58$ nằm dưới chặn. Sinh viên phải tự ghép dòng này với câu "$\gamma$ chỉ là chặn trên" ở L04-3-05.

**(b) Chọn thứ tự quét: quét ngược hướng chuyển (L04-3-05)**

- **Ý tưởng:** chọn thứ tự sao cho mỗi ô đọc ô kế tiếp khi ô đó đã được ghi.
- **Các bước:**
  - Quét ngược, từ c4 về c1: c4 có ngay 10, c3 đọc c4 vừa ghi nên được 8, rồi tiếp 6,2 và 4,58. Một lượt là đúng cả dãy.
  - Quét xuôi: mỗi ô đọc ô bên phải còn cũ ("còn 0"), nên vùng "đã đúng" chỉ lùi một ô mỗi lượt, mất 4 lượt.
- **Vì sao:** giá trị đúng lan ngược chiều chuyển. Xe đua chuyển hai chiều nên thứ tự nào cũng có ô đọc ô chưa ghi, và chỉ lợi được 2 lượt.
- **Khác (a) ở chỗ:** phép gán giữ nguyên, chỉ đổi thứ tự.
- **Chỗ phải đoán:**
  - Hai mũi tên đọc ở L04-3-05 có đầu mũi tên đặt ở **ô bị đọc**: c4 ở hàng quét ngược, c3 ở hàng quét xuôi. Ở L04-3-01 thì ngược lại: mũi tên "đọc mới" và "đọc cũ" chỉ vào **ô đang tính**. Theo quy ước của L04-3-01, sinh viên sẽ đọc thành "c4 đọc c3", tức giá trị lan theo chiều chuyển. Cách đọc này trái với ý "lan ngược chiều chuyển". Lưu ý: `mach.md` mô tả mũi tên đi "từ c4 tới c3", nghĩa là ý tác giả đúng, chỉ hình vẽ ngược.
  - Trang không nói rằng quét xuôi trên dãy này cho đúng các số của đồng bộ.

### 3. Các công thức chính

| Trang | Công thức | Kể lại thành phần | Chỗ thiếu |
|---|---|---|---|
| 3-01 | $1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ | 1 là thưởng của "chậm". ½ ngoài ngoặc là $\gamma$. ½·2 là xác suất sang Mát nhân giá trị Mát vừa ghi (ô có khung). ½·0 là Nóng, giá trị cũ. Kết quả ghi đè ô Nóng. | Đủ. |
| 3-02 | $x\leftarrow\sum_a\pi(a\mid s)\sum p\,[r+\gamma V(s')]$ | Kỳ vọng của thưởng cộng $\gamma$ nhân giá trị ô kế, đọc bảng hiện thời. | Đủ, nhờ $T_\pi$ ở mạch 2. |
| 3-02 | $\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$; $V(s)\leftarrow x$ | Độ đổi lớn nhất trong lượt, so với giá trị cũ, rồi mới ghi đè. | Đủ. |
| 3-03 | Hai dòng gán, ngoặc $G_\pi V$ | 2 và 1 là thưởng; ½ là $\gamma$; hai số ½ trong ngoặc là xác suất về Mát hay sang Nóng. Ngoặc gom hai dòng thành một lượt. | $V(\mathrm M)$ ở dòng Nóng chưa được đánh dấu là "vừa ghi". Phải đoán qua cột "đọc". |
| 3-03 | "Lượt 2: $\tfrac58$ so với $\tfrac34$" | Sai số lớn nhất sau lượt 2: tại chỗ so với đồng bộ. | Chưa nối với $\gamma\cdot\tfrac32$. |
| 3-04 | (a) $\lVert G_\pi U-G_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ | Sau một lượt, độ lệch lớn nhất giữa hai bảng nhỏ đi ít nhất $\gamma$ lần. Chuỗi số $(4;0)\to(1;0)\to(1;\tfrac14)$, và $1\le\tfrac12\cdot4$. | Đủ. |
| 3-04 | (b) $G_\pi v_\pi=v_\pi$; $\lVert V-v_\pi\rVert_\infty\le\Delta/(1-\gamma)$ | $v_\pi$ đứng yên. $\Delta$ đo được, nhân 2 thì chặn sai số của bảng đầu lượt: $\tfrac72\le4$. | Đủ. Phần chặn $\Delta$ không có ý tưởng chứng minh riêng, nhưng cùng dạng với L04-2-04. |
| 3-04 | Kết luận $\le\gamma\Delta/(1-\gamma)$ | Áp (a) với $U=v_\pi$: sai số sau lượt $\le\gamma\times$ sai số đầu lượt, rồi dùng (b). Thay số: $\tfrac32\le2$. | **Đã đủ.** Số $\tfrac32$ không ghi là $\lVert G_{\pi_1}V-v_{\pi_1}\rVert_\infty$, nhưng suy ra được từ hàng 1 và hàng 3 của bảng số. |
| 3-05 | 8; 6,2; 4,58 | Mỗi số bằng −1 cộng 0,9 nhân ô bên phải. Tự tính được từ nhãn "+10, −1, γ = 0,9". | Đủ đối với một ví dụ phụ (hình kết quả). |
| 3-06 | $V(\mathrm M)\leftarrow2+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot1)=\tfrac94$ | Mát đọc Nóng vừa ghi bằng 1. | Đủ. |

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Mức độ |
|---|---|---|
| 1. 3-04: Kết luận nêu "(a) với $U=v_\pi$, rồi (b)" | **Đã làm** | Tốt. Đây là chỗ hổng lớn nhất lần trước, nay đã đóng. |
| 1. 3-04: dòng thay số $\tfrac32\le\gamma\cdot4$ | **Đã làm**, dạng rút gọn "$V=0$: $\tfrac32\le2$" | Đủ dùng. $\tfrac32$ chưa có nhãn, xem tinh chỉnh 4. |
| 1. 3-04: rút ý tưởng chứng minh để vừa trần | **Đã làm** | Trang khoảng 49/50 âm tiết. |
| 2. 3-03: tô lục $V(\mathrm M)$ ở dòng Nóng, nhãn "vừa ghi" | Chưa làm | Còn là chỗ phải đoán chính của "Hiểu trực quan thuật toán". |
| 2. 3-03: bỏ ô vàng, tô lục số vừa ghi | Chưa làm | Lần này sửa lại đề xuất cho chính xác hơn, xem đề xuất 1. |
| 2. 3-03: dòng cuối thành công thức nối với $\gamma\cdot\tfrac32$ | Chưa làm | |
| 3. 3-05: lý do xe đua lợi ít | **Làm một phần** | Câu dẫn có "xe đua chuyển hai chiều, tại chỗ lợi 2 lượt". Chưa nói "hai chiều ⇒ luôn có ô đọc ô chưa ghi". |
| 3. 3-05: sửa mũi tên "đọc ô chưa ghi" | **Làm theo cách khác** | Thêm nhãn "còn 0" nên hết nhầm với số −1 trong ô. Nhưng hai mũi tên vẽ ngược chiều quy ước của 3-01, xem đề xuất 2. |
| 3. 3-05: đặt biểu đồ xe đua cạnh dãy năm ô | Chưa làm, chưa rõ | Ảnh trạng thái cuối vẫn chỉ có dãy năm ô. |
| 3. 3-05: nhãn "như đồng bộ" | Chưa làm | |
| 3. 3-05: nhãn đường tính $-1+0{,}9\cdot10$ | Chưa làm | **Không cần nữa.** Dãy năm ô là ví dụ phụ chỉ được phép như hình kết quả (TB25), và nhãn "+10, −1, γ" đã đủ để tự tính. |
| 4. 3-02: dòng chi phí; chú thích "bảng sau lượt" | Chưa làm | |
| 5. 3-00: "cùng hệ số co" thành "cùng chặn co $\gamma$" | Chưa làm | Tinh chỉnh. Cụm cũ khớp với chữ "hệ số co chung" ở 3-07(c), nên có thể giữ. |

---

## Vấn đề theo trang và đề xuất (theo thứ tự ưu tiên)

### 1. L04-3-03: cho công thức thấy chỗ $G_\pi$ khác $T_\pi$; nối $\tfrac58$, $\tfrac34$ với $\gamma$
*(Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Trực quan hóa)*

- **Trong công thức hiển thị** (không tính âm tiết): ở dòng $V(\mathrm N)$, tô $V(\mathrm M)$ màu lục, đúng màu "đọc mới" của L04-3-01, và đặt dưới nó $\underbrace{\ }_{\text{vừa ghi}}$. Khi đó sinh viên thấy ngay: hai dòng chỉ khác $T_\pi$ ở đúng một số hạng.
- **Trong bảng:** bỏ khung vàng cả ô. Chỉ tô lục số **vừa ghi trong cùng lượt**:
  - hàng 2 (lượt 1, Nóng): số $2$ trong $(2;0)$;
  - hàng 4 (lượt 2, Nóng): số $\tfrac{23}8$ trong $(\tfrac{23}8;\tfrac32)$;
  - hàng 1 và hàng 3 để trắng. Mát đứng đầu lượt nên đọc bảng đầu lượt, đúng như $T_\pi$.

  Đề xuất lần trước có tô cả hàng 3; nay bỏ, vì hàng 3 không thể hiện chỗ khác $G_\pi$ và $T_\pi$. Màu lục đã có nghĩa từ L04-3-01, nên không cần chú giải.
- **Dòng cuối:** đổi thành công thức hiển thị thứ hai (trang hiện có một):
  $$\text{lượt 2:}\quad \underbrace{\tfrac58}_{\text{tại chỗ}}\;<\;\underbrace{\tfrac34}_{\text{đồng bộ}}=\gamma\cdot\tfrac32$$
  Giữ chữ "$G_\pi$ khác $T_\pi$ ở ô lục." (khoảng 6 âm tiết). Sau lượt 1, cả hai cách cùng có sai số lớn nhất $\tfrac32$. Sang lượt 2, đồng bộ chạm đúng chặn $\gamma$, còn tại chỗ giảm $\tfrac5{12}$ lần. Hệ số $\tfrac5{12}$ này khớp với nhãn "× 5/12" ở hình bậc thang L04-5-10. Câu dẫn "$\gamma$ chỉ là chặn trên" ở L04-3-05 khi đó có chỗ dựa ngay ở trang trước. Câu (c) của bài tập L04-3-07 cũng có mẫu để so.
- **Mật độ:** dòng cuối chuyển thành công thức hiển thị nên số âm tiết giảm. Số ký hiệu nội dòng ở dòng này giảm từ 4 xuống 2.

### 2. L04-3-05: thống nhất chiều mũi tên đọc; cho hai kết quả cùng hiện
*(Trực quan hóa, Hiểu trực quan thuật toán, Mạch dẫn dắt)*

- **Chiều mũi tên.** Đổi đầu mũi tên sang ô đang tính, giống L04-3-01:
  - lục "đọc ô vừa ghi": từ c4 sang c3;
  - đứt nét "đọc ô chưa ghi": từ c3, có nhãn "còn 0", sang c2.

  Khi đó cả hai mũi tên chỉ ngược mũi tên "chuyển" ở trên đầu hình. Ý "giá trị đúng lan ngược chiều chuyển" được vẽ ra, không cần chữ.
- **Bố cục:** biểu đồ xe đua và dãy năm ô đặt cạnh nhau, không chồng lớp. Đổi tiêu đề thành "Thứ tự quét đổi tốc độ: xe đua và dãy năm ô".
  - **Trái:** biểu đồ thang log, chỉ giữ hai đường (đồng bộ liền, tại chỗ đứt) và vạch 0,01. Gắn hai thẻ "7 lượt" và "9 lượt" ở chỗ hai đường cắt vạch, cùng nhãn "Mát ↔ Nóng: hai chiều".
  - **Phải:** dãy năm ô như hiện tại, thêm nhãn "như đồng bộ" cạnh khối quét xuôi.
  - Mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm.
- **Câu dẫn:** "$\gamma$ chỉ là chặn trên; hai chiều thì luôn có ô đọc ô chưa ghi." (khoảng 15 âm tiết). Bỏ dòng cuối "Dãy năm ô, chuyển một chiều: …", vì nhãn hình đã mang ý đó.
- **Mật độ:** từ khoảng 28/30 xuống khoảng 15/30.
- **Hiệu quả:** sinh viên tự kể được vì sao xe đua chỉ lợi 2 lượt mà dãy năm ô lợi 3 trong 4, chỉ bằng cách nhìn hai hình.

### 3. L04-3-02: chú thích chi phí và bảng trả về ngay trong listing
*(Từ lý thuyết đến thuật toán, Mạch dẫn dắt; tinh chỉnh)*

Chữ trong khối `<pre>` không tính âm tiết. Các chú thích đề xuất:

- `lặp:  ▷ quét rồi kiểm dừng; mỗi lượt O(n²m), một bảng`. Vòng rút gọn nhờ đó có đủ khâu "đánh giá một dòng" về chi phí và bộ nhớ.
- `trả (V, Δ)  ▷ bảng sau lượt: sai số ≤ γΔ/(1−γ)`. Tô dòng này như các dòng đổi, vì L04-2-08 dặn "trả $V$, bảng mà chặn phần dư áp dụng", còn ở đây bảng trả về đã đổi nghĩa.
- Dưới dòng $x\leftarrow\dots$: `▷ đọc V hiện thời; Quá nhiệt giữ 0`, giống QUÉT-ĐỒNG-BỘ.
- `k ← k + 1  ▷ k = số lượt đã quét`. Câu này trả lời vì sao dòng đếm được tô.

### 4. L04-3-04: tinh chỉnh mật độ và nhãn số
*(Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh; tinh chỉnh)*

- **Nhãn cho $\tfrac32$.** Chuyển "$V=0$: $\tfrac32\le2$" ra khỏi dòng Kết luận, thành hàng thứ tư của bảng số (⟨bấm 4⟩):
  $$\lVert G_{\pi_1}V-v_{\pi_1}\rVert_\infty=\tfrac32\ \le\ \gamma\cdot4=2$$
  Số $\tfrac32$ nhờ đó có tên.
- **Ký hiệu nội dòng.** Hiện trang có khoảng 8 ký hiệu nội dòng ngoài ba hàng số, quá trần 4 nếu `deck_lint` đếm theo lần xuất hiện. Việc chuyển ở trên bớt được hai.
- **Ý tưởng chứng minh cho phần chặn $\Delta$.** Nếu còn chỗ (số âm tiết khoảng 47 sau khi chuyển), thêm "; chặn $\Delta$: như phần dư" vào cuối Ý tưởng chứng minh. Khi đó phần chặn $\Delta$ trong (b) có ý tưởng chứng minh ngay trên trang, không phải dựa vào trí nhớ về L04-2-04.

### 5. L04-3-00: từ khóa
*(Ý đồ của mạch; tinh chỉnh)*

"cùng hệ số co" đúng, và khớp chữ ở L04-3-07(c). Có thể đổi thành "cùng chặn co $\gamma$" để không đọc nhầm thành "cùng tốc độ". Không bắt buộc.

### 6. Các trang không cần sửa

- **L04-3-01:** trang mạnh nhất của mạch. Hai khung có mũi tên đọc cũ và đọc mới, công thức có nhãn từng số hạng, trục số so ba điểm. Chỉ cần lấy quy ước mũi tên của trang này áp cho L04-3-05 (đề xuất 2).
- **L04-3-06:** kiểm đúng chỗ phụ thuộc thứ tự. Các phương án nhiễu hợp lý: 2 là kết quả của Mát trước Nóng; $\tfrac52$ là đích.
- **L04-3-07:** đúng luật, có nguồn "Bài tập 04.3". Câu (c) thành phép kiểm thật khi L04-3-03 đã có "$\tfrac58<\gamma\cdot\tfrac32$".

---

## Kiểm trình tự NT-RL-14 cho Bài 04 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| Giới hạn của Bài 03 | 1-02 ("có max; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm"), 1-05 ($\tfrac23n^3$) | chung | ✓ |
| 1. Bài toán | 1-05 | 1-05, 4-01 | ✓ |
| 2. Ví dụ xe đua | 1-06 | 1-06, 4-02 | ✓ Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-07 (Golabi 1982; Rust 1987; Simão 2009) | 1-07; 4-03 (CartPole, notebook) | Ngoài mạch 3 |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | ✓ |
| 5. Ý tưởng, kèm cập nhật tính tay | 2-05 | 4-06 | ✓ |
| 6. Listing | 2-06 | 4-07 | ✓ |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | ✓ |
| 8. Cài đặt | 2-08 | 4-09 | ✓ |
| 9. Hội tụ, chệch–phương sai, chi phí | 2-09, 2-10 | 4-10 → 4-13 | ✓ |
| 10. Cải tiến | **Mạch 3** | Mạch 5 (lặp giá trị, tổng quát, bất đồng bộ) | ✓ Mạch cải tiến đi ngay sau thuật toán chính của cùng bài toán |
| Câu hỏi / Bài tập | 2-11 / 2-12; **3-06 / 3-07** | 4-14 / 4-15; 5-11 / 5-12 | ✓ |
| Bài tập tổng hợp có Lời giải | — | 5-13, 5-14, cuối mạch nội dung cuối | ✓ |
| Tồn tại $v_*$ | Mạch 3 không dùng $v_*$ | 4-01 "chưa rõ có nghiệm" → 4-11(c) → 5-06(a) | ✓ Không bước nào giả thiết trước |

**Vòng rút gọn của mạch 3:**

| Khâu | Trang | Đánh giá |
|---|---|---|
| Giới hạn bằng một con số | 3-01 ("Đồng bộ, 9 lượt") | ✓ |
| Ý tưởng, kèm một cập nhật tính tay | 3-01 | ✓ |
| Chỗ thay đổi | 3-02, các dòng tô | ✓ Dòng trả về đổi nghĩa nhưng chưa tô (đề xuất 3) |
| Một bước chạy tay | 3-03 | ✓ |
| Đánh giá | 3-04 (hội tụ, chặn), 3-05 (tốc độ) | ✓ Chi phí mỗi lượt chưa ghi (đề xuất 3) |
| Kết quả | 3-05 ("lợi 2 lượt"; dãy năm ô 1 so với 4) | ✓ Có trong câu dẫn; hình xe đua chưa chắc cùng hiện |

**Giả thiết và ranh giới:**
- Mệnh đề L04-3-04 ghi đúng "MDP hữu hạn, $\gamma<1$". $p$ là đầu vào của listing.
- Mạch chỉ nhắc lại $v_\pi$ và phương trình Bellman, không định nghĩa lại.
- Không còn chỗ lệch trình tự nào phải trừ ở "Mạch dẫn dắt".

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm cần tác giả xác nhận:

1. **L04-3-05:** biểu đồ xe đua (có trong `mach.md`) bị lớp dãy năm ô thay ở bấm 1 là cố ý, hay là lỗi hiển thị? Ảnh trạng thái cuối chỉ có dãy năm ô. Câu dẫn đã nêu "lợi 2 lượt" bằng chữ, nên điểm dưới đây không phụ thuộc vào câu trả lời. Nhưng nếu biểu đồ không bao giờ hiện, con số 7 không có đường tính trên trang.
2. **L04-3-04:** `deck_lint` đếm "≤ 4 ký hiệu nội dòng" theo lần xuất hiện hay theo ký hiệu khác nhau? Nếu theo lần xuất hiện, trang đang vượt trần, và đề xuất 4 bớt được hai.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: kể lại được vấn đề, lý do và đích từ mặt trang: 3-01 nêu 9 lượt và đọc bảng cũ; 3-04 nêu cùng $v_\pi$, chặn tốt hơn $\gamma$ lần; 3-05 nêu "chặn trên", hai chiều so với một chiều. Mục Kể lại không còn chỗ "không rút ra được". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước, lý do và lượt chạy tay khớp listing, nhưng công thức $G_\pi V$ ở 3-03 trông như $T_\pi$, ô vàng không chú giải, và mũi tên ở 3-05 ngược quy ước 3-01, nên vẫn phải đoán. |
| Mạch dẫn dắt | 9 | Mốc 9: vòng rút gọn đủ khâu, từ 9 lượt → ý tưởng → dòng tô → chạy tay → hội tụ → tốc độ, mỗi chỗ chuyển có lý do; dòng chi phí chỉ là tinh chỉnh. |
| Trực quan hóa | 8,5 | Mốc 8: hình ở 3-01 và dãy năm ô mang ý chính, nhưng hai mũi tên đọc ở 3-05 ngược quy ước, biểu đồ xe đua không cùng hiện với dãy năm ô, và ô vàng ở 3-03 không có nghĩa rõ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: Kết luận 3-04 nay có thay số, nhưng số hạng $V(\mathrm M)$ "vừa ghi" ở dòng Nóng của $G_\pi V$ chưa có nghĩa trên công thức, và $\tfrac58$, $\tfrac34$ chưa nối với $\gamma\cdot\tfrac32$. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: (a), $G_\pi v_\pi=v_\pi$ và Kết luận $\gamma\Delta/(1-\gamma)$ đều có chuỗi số trên xe đua và dòng chứng minh; "nhanh hơn chặn" có trục số 3-01 và dãy năm ô; còn lại chỉ là tinh chỉnh ý tưởng cho phần chặn $\Delta$. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với ý tưởng 3-01, ngoặc "$=\Delta$", Kết luận 3-04 hay giả thiết "mỗi trạng thái một lần"; chú thích chi phí và bảng trả về là tinh chỉnh. |
