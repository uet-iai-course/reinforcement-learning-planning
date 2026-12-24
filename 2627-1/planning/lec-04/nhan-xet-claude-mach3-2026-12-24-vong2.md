# Nhận xét của Claude CLI (thay Codex): mạch 3 "Cập nhật tại chỗ và thứ tự quét", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 8 trang (L04-3-00, L04-3-01, L04-3-02, L04-3-03, L04-3-04, L04-3-05, L04-3-06, L04-3-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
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

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 8 trang, cùng những gì mạch 1–2 đã dạy.)*

### 1. Ý đồ của phần này

- **Vấn đề:** đánh giá lặp đồng bộ cần 9 lượt trên xe đua. Trong mỗi lượt, ô nào cũng đọc bảng cũ: Nóng vẫn đọc 0 dù Mát vừa có 2 (L04-3-01).
- **Hướng giải:** mạch này cho mỗi ô ghi đè ngay lên một bảng duy nhất theo một thứ tự quét. Sau đó mạch chứng minh cách này vẫn hội tụ về $v_\pi$, với cùng chặn co $\gamma$ và cùng cách dừng theo $\Delta$ (L04-3-04).
- **Kết quả:** thứ tự quét làm đổi tốc độ. Trên xe đua, quét Mát trước Nóng cần 7 lượt thay vì 9. Trên dãy năm ô, quét ngược hướng chuyển cần 1 lượt thay vì 4 (L04-3-05).

Kể được đủ ý đồ: con số giới hạn (9 lượt) có ở trang mở mạch, kết quả (7 lượt) có ở trạm cuối.

Có một chỗ nghịch lý còn treo, ghi là **không rút ra được từ trang chiếu (L04-3-04 → L04-3-05)**. Trang 3-04 nói "cùng hệ số co $\gamma$", trang 3-05 lại nói "đổi tốc độ". Không trang nào nói rằng $\gamma$ chỉ là chặn trên, còn tốc độ thật có thể nhanh hơn.

### 2. Các phương pháp

**(a) ĐÁNH-GIÁ-TẠI-CHỖ**

- **Ý tưởng:** ô nào vừa có giá trị mới thì các ô sau trong cùng lượt dùng ngay giá trị đó.
- **Các bước, kể bằng lời:**
  - Bắt đầu từ bảng toàn 0.
  - Đi qua các trạng thái theo thứ tự cho trước, mỗi trạng thái đúng một lần.
  - Ở mỗi trạng thái, tính giá trị nhìn trước một bước theo $\pi$, đọc bảng đúng như nó đang là.
  - So giá trị vừa tính với giá trị cũ của ô và giữ độ đổi lớn nhất. Sau đó ghi đè ngay.
  - Hết lượt thì tăng bộ đếm. Dừng khi độ đổi lớn nhất không vượt ngưỡng, hoặc khi hết ngân sách.
- **Vì sao giải được bài toán 1:** một lượt là một ánh xạ $G_\pi$, và ánh xạ này co ít nhất $\gamma$ lần (3-04a). $v_\pi$ đứng yên dưới $G_\pi$, vì phép gán tại $v_\pi$ chính là phương trình Bellman (3-04b). Vậy lặp $G_\pi$ dồn bảng về $v_\pi$. $\Delta$ chặn sai số giống phần dư.
- **Khác đánh giá lặp ở chỗ:**
  - chỉ giữ một bảng;
  - đọc giá trị mới nhất;
  - đo $\Delta$ ngay trong lượt;
  - trả về bảng sau lượt, với chặn chặt hơn, có thêm thừa số $\gamma$;
  - kết quả phụ thuộc thứ tự: Mát trước Nóng cho Mát = 2 (3-03), Nóng trước Mát cho 9/4 (3-06).
- **Không rút ra được từ trang chiếu:**
  - (i) **$G_\pi$ là gì (L04-3-03).** Ký hiệu xuất hiện lần đầu trong câu "$G_\pi$ khác $T_\pi$" mà không có câu định nghĩa. Muốn biết đó là "một lượt tại chỗ theo thứ tự đã chọn" thì phải đoán từ tiêu đề 3-04 và vế "mọi thứ tự qua mỗi trạng thái một lần".
  - (ii) **Thừa số $\gamma$ trong "Kết luận: bảng trả về sai số $\le\gamma\Delta/(1-\gamma)$" (L04-3-04).** Trang không nói đây là (a) với $U=v_\pi$ ghép với (b). Sinh viên khá có thể tự ghép, nhưng trên trang không có dòng nào làm việc đó.
  - (iii) **Vì sao nhanh hơn trong khi cùng $\gamma$ (L04-3-04 → L04-3-05).** Bảng ở 3-03 có đủ số để thấy điều này (sai số lớn nhất $\tfrac32\to\tfrac58$, tỉ số $\tfrac5{12}<\tfrac12$), nhưng không câu nào rút ra.
  - (iv) **Số "7 lượt" (L04-3-05).** Trang đã ghi thứ tự và ngưỡng, nhưng con số vẫn không có đường tính.

**(b) Quét ngược hướng chuyển (chọn thứ tự quét)**

- **Ý tưởng:** chọn thứ tự sao cho mỗi ô đọc ô đứng sau nó khi ô đó đã được ghi.
- **Các bước:** trên dãy năm ô, quét từ c4 lùi về c1. c4 đúng ngay (10). c3 đọc c4 vừa ghi nên được 8. Cứ thế đến c1 = 4,58, hết một lượt thì đúng cả dãy. Quét xuôi thì c3 đọc c4 khi c4 chưa ghi, nên mỗi lượt chỉ thêm một ô đúng, mất 4 lượt.
- **Vì sao:** giá trị đúng lan ngược chiều chuyển. Quét theo đúng chiều lan thì giá trị đúng lan hết trong một lượt.
- **Khác (a) ở chỗ:** phép gán giữ nguyên, chỉ đổi thứ tự.
- **Không rút ra được từ trang chiếu (L04-3-05):**
  - Trang không nói rằng ở dãy này quét xuôi cho đúng các số của đồng bộ. Hai hàng số trùng nhau nhưng trang không chỉ ra.
  - Với xe đua chuyển hai chiều (Mát ↔ Nóng), trang không nói vì sao không có thứ tự nào "ngược hướng chuyển", và vì sao chỉ lợi 2 lượt.

### 3. Các công thức chính

| Trang | Công thức | Kể lại thành phần | Chỗ thiếu |
|---|---|---|---|
| 3-01 | $1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ | 1 là thưởng của "chậm" ở Nóng; ½ ngoài ngoặc là $\gamma$; ½·2 là xác suất sang Mát nhân giá trị Mát vừa ghi; ½·0 là ở lại Nóng nhân giá trị cũ. Kết quả ghi đè ô Nóng. | Đủ, có nhãn dưới từng số hạng. |
| 3-02 | $x\leftarrow\sum_a\pi(a\mid s)\sum p\,[r+\gamma V(s')]$ | Kỳ vọng của thưởng cộng $\gamma$ nhân giá trị ô kế, đọc từ bảng hiện thời ("đọc V hiện thời"). | Đủ, nhờ $T_\pi$ ở mạch 2. |
| 3-02 | $\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$ | Độ đổi lớn nhất trong lượt, so với $V(s)$ cũ. Dòng này đặt trước "ghi đè ngay". | Đủ. Dòng đã được tô. |
| 3-03 | $V(\mathrm M)\leftarrow2+\tfrac12(\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N))$ | 2 là thưởng của "nhanh"; ½ là $\gamma$; hai số ½ trong ngoặc là xác suất về Mát hay về Nóng. | Ô vàng ở cột "đọc" không có chú giải. Không rõ tô vàng nghĩa là "đọc giá trị đã ghi đè" hay "khác đồng bộ". |
| 3-03 | "$G_\pi$ khác $T_\pi$" | (không kể được) | **Không rút ra được từ trang chiếu (L04-3-03):** $G_\pi$ chưa được định nghĩa. |
| 3-04 | (a) $\lVert G_\pi U-G_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ | Sau một lượt tại chỗ, độ lệch lớn nhất giữa hai bảng nhỏ đi ít nhất $\gamma$ lần. Ví dụ: $U=(4;0)$, $V=0$, chuỗi $(4;0)\to(1;0)\to(1;\tfrac14)$, và $1\le\tfrac12\cdot4$. | Đủ. Ý tưởng chứng minh khớp chuỗi số: ở bước N, Nóng đọc Mát lệch 1 và Nóng lệch 0, cả hai $\le4$. |
| 3-04 | (b) $G_\pi v_\pi=v_\pi$ | $v_\pi$ đứng yên; mỗi phép gán tại $v_\pi$ là phương trình Bellman. Kiểm bằng số: $G_{\pi_1}v_{\pi_1}=(\tfrac72;\tfrac52)$. | Đủ. |
| 3-04 | (b) $\lVert V-v_\pi\rVert_\infty\le\Delta/(1-\gamma)$ | $\Delta$ đo được, nhân 2 (vì $\gamma=\tfrac12$), chặn sai số của bảng đầu lượt: $\tfrac72\le4$. | Lý do chỉ đoán được vì dạng giống phần dư ở mạch 2. Trang không nói. |
| 3-04 | Kết luận $\le\gamma\Delta/(1-\gamma)$ | Chặn sai số của bảng sau lượt. | **Không rút ra được từ trang chiếu (L04-3-04):** thừa số $\gamma$ từ đâu ra. Cũng không có dòng thay số: $(2;\tfrac32)$ có sai số $\tfrac32\le\tfrac12\cdot4$. |

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Mức độ |
|---|---|---|
| 3-01: nêu giới hạn bằng con số "Đồng bộ, 9 lượt" | Đã làm | Tốt. Vòng rút gọn giờ có đủ "giới hạn bằng số → ý tưởng → chỗ đổi → kết quả" (9 → 3-01 → 3-02 → 7). |
| 3-01: chuyển "(sweep order)" sang 3-02 | Đã làm | Tốt. 3-01 còn một định nghĩa; 3-02 đưa thuật ngữ vào dòng Đầu vào. |
| 3-02: tô dòng $\Delta$, chú thích "so với giá trị cũ" | Đã làm | Tốt. Chú thích "so với V(s) cũ" đi liền với "ghi đè ngay" ở dòng dưới, nên thứ tự hai dòng tự giải thích. |
| 3-02: chú thích trả về "(a) với $U=v_\pi$" | Chưa làm | Chú thích vẫn là "sai số ≤ γΔ/(1−γ)". Kết luận ở 3-04 có nêu chặn này nhưng không nêu nguồn gốc. |
| 3-03: đổi tiêu đề cột thành "sai số đồng bộ" | Đã làm | Tốt. |
| 3-03: dòng so sánh lượt 2 | Làm một phần | Có "Lượt 2: $\tfrac58$ so với $\tfrac34$", nhưng không nói đó là sai số lớn nhất, cũng không so với $\gamma$. |
| 3-03: định nghĩa $G_\pi$ ("một lượt, phụ thuộc thứ tự") | Chưa làm | Còn nguyên câu "$G_\pi$ khác $T_\pi$", ký hiệu không có nghĩa. Đây là chỗ sửa ưu tiên. |
| 3-04: gán $U=(4;0)$, $V=0$ | Đã làm | Tốt. Dòng số đọc được độc lập. |
| 3-04: viết lại ý tưởng chứng minh, thêm Kết luận | Đã làm | Tốt. Đã nêu bất biến và lý do của $G_\pi v_\pi=v_\pi$. Kết luận chưa nói nguồn gốc thừa số $\gamma$. |
| 3-04: gộp ba dòng số | Đã làm | Ba dòng thành một bảng có kẻ ngang, đọc gọn. |
| 3-05: ghi thứ tự và ngưỡng của "7 so với 9" | Đã làm | Có "Mát trước Nóng, tới sai số 0,01". Con số 7 vẫn chưa có đường tính. |
| 3-05: biểu đồ sai số theo lượt; câu "xe đua chuyển hai chiều" | Chưa làm | Chỗ chuyển "cùng $\gamma$ → đổi tốc độ" vẫn thiếu lý do. |
| 3-05: nhãn "vào đích: +10", "bước khác: −1" | Đã làm | Tốt. Hết mơ hồ. |
| 3-07 (c): "Các sai số ở mục b…" | Đã làm | Tốt. |
| 3-02: dòng chi phí "mỗi lượt vẫn $O(n^2m)$" | Chưa làm | Mạch vẫn thiếu một dòng chi phí. |

Đã kiểm lại toàn bộ số liệu, tất cả đều đúng:
- 3-03: 23/8, 67/32, sai số (5/8; 13/32), Δ = 2 và 7/8.
- 3-04: $G_{\pi_1}U=(3;\tfrac74)$, hiệu $(1;\tfrac14)$.
- 3-05: các hàng 4,58; 6,2; 8; 10 và −1,9; −2,71.
- 3-05: 7 và 9 lượt. Sai số lớn nhất của cách tại chỗ là 1,5; 0,625; 0,258; 0,106; 0,044; 0,018; 0,0073.
- 3-06: 9/4.

---

## Vấn đề theo trang và đề xuất (theo thứ tự ưu tiên)

### 1. L04-3-03: định nghĩa $G_\pi$ và nêu lý do nhanh hơn ngay trên số của bảng
*(Liên kết ví dụ–toán, Hiểu trực quan thuật toán, Mạch dẫn dắt)*

- **Đề xuất:** thay dòng cuối "Lượt 2: $\tfrac58$ so với $\tfrac34$; $G_\pi$ khác $T_\pi$." bằng:

  > Ký hiệu: $G_\pi$: một lượt tại chỗ theo thứ tự đã chọn. Lượt 2: $\tfrac32\to\tfrac58<\gamma\cdot\tfrac32$; đồng bộ $\tfrac34=\gamma\cdot\tfrac32$.

- **Mật độ:** khoảng 35/40 âm tiết. $G_\pi$ vẫn là phần tử mới duy nhất của trang.
- **Tác dụng:**
  - sinh viên có nghĩa của $G_\pi$ trước khi gặp nó ở 3-04;
  - $\gamma$ hiện ra là một chặn trên: đồng bộ chạm đúng chặn, tại chỗ xuống dưới chặn;
  - chỗ chuyển sang 3-05 có lý do.
- **Trực quan (không tốn âm tiết):** trong cột "đọc", tô màu lục riêng số vừa ghi đè (số 2 ở hàng 2, số 23/8 ở hàng 4). Đây là đúng màu "đọc mới" của 3-01, nên không cần chú giải. Bỏ khung vàng ở cả ô.

### 2. L04-3-04: nêu nguồn gốc thừa số $\gamma$ và thêm dòng thay số
*(Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán)*

- **Đề xuất 1:** đổi Kết luận thành:

  > Kết luận: (a) với $U=v_\pi$: bảng trả về sai số $\le\gamma\Delta/(1-\gamma)$.

  Thêm khoảng 2 âm tiết, tổng khoảng 49/50.
- **Đề xuất 2:** nối vào hàng thứ ba của bảng số, chỉ thêm công thức nên không tốn âm tiết:

  > $\lVert G_{\pi_1}V-v_{\pi_1}\rVert_\infty=\tfrac32\le\gamma\cdot4=2$

  Nếu hàng quá dài thì tách thành hàng thứ tư trong cùng khối.
- **Còn lại (tinh chỉnh):** chặn của (b) chưa có câu "như phần dư Bellman". Trang đã gần trần 50, nên chấp nhận được, vì dạng công thức trùng với trang phần dư ở mạch 2 và có ngoặc "$=\Delta$".

### 3. L04-3-05: viết đường tính cho "7 lượt", nói rõ vì sao xe đua lợi ít
*(Mạch dẫn dắt, Liên kết ví dụ–toán, Trực quan hóa)*

- **Đề xuất câu dẫn:**

  > Xe đua, Mát trước Nóng: sai số nhân khoảng $\tfrac5{12}$ mỗi lượt, đồng bộ $\tfrac12$; tới 0,01: 7 lượt so với 9.

  Từ đây sinh viên tự kiểm được: $\tfrac32\cdot(\tfrac5{12})^6\approx0{,}008<0{,}01$, còn $\tfrac32\cdot(\tfrac12)^8\approx0{,}006$.
- **Bỏ dòng cuối** "Dãy năm ô, chuyển một chiều: quét ngược 1 lượt, quét xuôi 4.", vì hình đã cho đủ thông tin này. Đưa điều kiện vào nhãn hình, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
  - mũi tên "chuyển" → "chuyển một chiều";
  - cạnh khối quét xuôi thêm ngoặc "như đồng bộ".

  Tổng chữ khoảng 21/30.
- **Vì sao "như đồng bộ" quan trọng:** nhãn này nói thẳng rằng tại chỗ chỉ có lợi khi ô đọc ô đã ghi. Xe đua chuyển hai chiều nên luôn có ô đọc ô chưa ghi, vì vậy lợi ít.

### 4. L04-3-02: thêm dòng chi phí và lý do trả bảng sau lượt
*(Từ lý thuyết đến thuật toán)*

- **Đề xuất 1:** câu dẫn thành *"Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai; mỗi lượt vẫn $O(n^2m)$."* Khoảng 30/40 âm tiết. Vòng rút gọn khi đó có đủ "đánh giá một dòng" về chi phí.
- **Đề xuất 2:** chú thích dòng trả về thành `▷ bảng sau lượt (bảng cũ đã ghi đè); sai số ≤ γΔ/(1−γ)`. Chữ trong `<pre>` không tính âm tiết. Chú thích này trả lời trước câu sinh viên sẽ hỏi: trang cài đặt ở mạch 2 dặn "trả bảng mà chặn phần dư áp dụng", vậy sao ở đây lại khác.

### 5. Các trang không cần sửa
- **L04-3-00:** đúng NT-RL-18.
- **L04-3-01:** nên giữ nguyên. Hai khung có mũi tên đọc cũ/đọc mới, công thức có nhãn từng số hạng, trục số cho thấy tại chỗ gần đích hơn.
- **L04-3-06:** câu hỏi kiểm đúng chỗ phụ thuộc thứ tự quét. Hai phương án nhiễu (2 là kết quả của Mát trước Nóng, 5/2 là đích) chọn hợp lý.
- **L04-3-07:** câu (c) trở thành phép kiểm thật khi 3-03 và 3-05 đã nêu tỉ số so với $\gamma$. Đáp số Nóng trước Mát ở lượt 2 là $\tfrac{11}{16}$: chậm hơn Mát trước Nóng nhưng nhanh hơn đồng bộ, và không trái với $\gamma$.

---

## Kiểm trình tự NT-RL-14 cho Bài 04 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| Giới hạn của Bài 03 | 1-02, 1-05: $\tfrac23n^3$; có max, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm | (chung) | ✓ |
| 1. Bài toán | 1-05 | 1-05, 4-01 | ✓ |
| 2. Ví dụ (xe đua) | 1-06 | 1-06, 4-02 | ✓ Một ví dụ chung |
| 3. Ứng dụng có nguồn | 1-07 | 1-07; 4-03 (CartPole, nguồn là notebook) | Ngoài mạch 3, không chấm. 1-07 ghi "cả ba cần điều khiển", nên bài toán 1 không có ứng dụng riêng. |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | ✓ |
| 5. Ý tưởng, cập nhật tính tay | 2-05 | 4-06 | ✓ |
| 6. Listing | 2-06 | 4-07 | ✓ |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | ✓ |
| 8. Cài đặt | 2-08 | 4-09 | ✓ |
| 9. Hội tụ, chệch–phương sai, chi phí | 2-09, 2-10 | 4-10 → 4-13 | ✓ |
| 10. Cải tiến | **Mạch 3** (tại chỗ, thứ tự quét) | Mạch 5 (lặp giá trị, tổng quát, bất đồng bộ) | ✓ Đúng vị trí: mạch cải tiến đi ngay sau mạch thuật toán chính của cùng bài toán |
| Câu hỏi / Bài tập | 2-11 / 2-12; **3-06 / 3-07** | 4-14 / 4-15; 5-11 / 5-12 | ✓ |
| Bài tập tổng hợp có Lời giải | — | 5-13, 5-14, cuối mạch nội dung cuối | ✓ |
| Tồn tại $v_*$ | Mạch 3 không dùng $v_*$ | 4-01 "chưa rõ có nghiệm"; 4-11(c); 5-06(a) "có nhờ ổn định" | ✓ Không bước nào giả thiết trước |

**Giả thiết và ranh giới:** mệnh đề ở 3-04 ghi đúng "MDP hữu hạn, $\gamma<1$". Hàm động lực $p$ là đầu vào của listing 3-02 (qua "như ĐÁNH-GIÁ-LẶP"). Mạch 3 chỉ nhắc lại $v_\pi$ và phương trình Bellman, không định nghĩa lại ✓.

**Vòng rút gọn của mạch 3:**

| Khâu | Trang | Đánh giá |
|---|---|---|
| Giới hạn bằng một con số | 3-01 ("Đồng bộ, 9 lượt") | ✓ Mới sửa |
| Ý tưởng, kèm một cập nhật tính tay | 3-01 | ✓ |
| Chỗ thay đổi | 3-02, các dòng tô (cả dòng $\Delta$) | ✓ |
| Một bước chạy tay | 3-03 | ✓ |
| Đánh giá | 3-04 (hội tụ), 3-05 (tốc độ) | ⚠ Thiếu dòng chi phí mỗi lượt. Chỗ chuyển 3-04 → 3-05 thiếu lý do. |
| Kết quả | 3-05 ("7 lượt so với 9") | ⚠ Con số chưa có đường tính |

Chỗ chuyển 3-04 → 3-05 là điểm trừ còn lại của "Mạch dẫn dắt". Đề xuất 1 và 3 ở trên sửa được điểm trừ này trong trần âm tiết.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

- Câu hỏi TB25 lần trước về hình dãy năm ô ở 3-05: hình là kết quả cho một khái niệm mà xe đua (chuyển hai chiều) không thể hiện được, nên thuộc diện được phép.
- Câu hỏi về mật độ công thức ở 3-04: ba dòng số đã gộp thành một bảng.

Hai câu hỏi này coi như đã đóng.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: trang mở mạch (9 lượt, đọc bảng cũ) và trạm cuối (7 lượt) cho kể lại được mục đích và lý do. Chưa lên 9 vì mục Kể lại còn chỗ hổng: "cùng $\gamma$ mà nhanh hơn" ở 3-04 → 3-05. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước, lý do và lượt chạy tay khớp listing. Còn $G_\pi$ chưa định nghĩa (3-03) và thừa số $\gamma$ của bảng trả về chưa có nguồn gốc (3-04). |
| Mạch dẫn dắt | 8,5 | Mốc 8: vòng rút gọn đã đủ (9 → ý tưởng → dòng tô → 7). Còn một chỗ chuyển thiếu lý do: 3-04 "cùng hệ số co" sang 3-05 "đổi tốc độ". |
| Trực quan hóa | 8,5 | Mốc 8: hình 3-01 và 3-05 mang ý chính rất tốt. Còn so sánh tốc độ trên xe đua chỉ bằng chữ (3-05), và ô vàng ở 3-03 không có chú giải. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: $U$, $V$ đã gán và mọi công thức ở 3-04 có thay số. Còn $G_\pi$ chưa có nghĩa trên trang, Kết luận chưa có dòng thay số, con số 7 lượt chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: (a) và $G_\pi v_\pi=v_\pi$ có ý tưởng chứng minh khớp chuỗi số. Kết luận $\gamma\Delta/(1-\gamma)$ và kết quả "nhanh hơn chặn $\gamma$" còn thiếu lý do trên trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng tô của listing gắn với ý tưởng ở 3-01, ngoặc "$=\Delta$" và Kết luận ở 3-04, hoặc thứ tự quét ở 3-05. Hai góp ý còn lại (dòng chi phí, lý do trả bảng sau lượt) chỉ là tinh chỉnh. |
