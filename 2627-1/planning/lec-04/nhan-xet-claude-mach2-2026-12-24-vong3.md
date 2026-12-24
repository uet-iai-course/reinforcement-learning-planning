# Nhận xét của Claude CLI (thay Codex): mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 13 trang (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét bản sửa lần này: mạch 2 "Đánh giá chính sách lặp" (L04-2-00 … L04-2-12)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch mở đầu đã nêu: muốn có $v_\pi$ thì phải giải hệ $n$ ẩn, tốn $\tfrac23n^3$. Mạch này tính $v_\pi$ mà không giải hệ. Trước hết, $v_\pi$ được xem là điểm bất động của toán tử $T_\pi$, tức là phép "thế một bảng vào vế phải" (L04-2-01). Toán tử này co theo hệ số $\gamma$ (L04-2-02, L04-2-03), nên áp nó lặp lại từ bảng 0 thì bảng tiến về $v_\pi$. Phần dư đo được mà không cần biết $v_\pi$, và nó chặn sai số (L04-2-04), nên biết lúc nào dừng. Mạch đi từ toán tử, qua hai tính chất, tới ý tưởng lặp và thuật toán, chạy tay trên $\pi_1$ (dừng ở $k=9$), rồi đến tốc độ $\gamma^k$ và chi phí so với giải hệ.

**Không rút ra được từ trang chiếu (L04-2-10):** lặp có rẻ hơn giải hệ không, và ở quy mô nào.
- Trang cho ngưỡng "dưới $\tfrac{2n}{3m}$ lượt" kèm hai số: xe đua $\tfrac23$, CartPole 108. Trang không kết luận gì từ hai số này.
- Sinh viên phải tự suy: xe đua cần 9 lượt, nhiều hơn $\tfrac23$, nên giải hệ rẻ hơn. Như vậy trên chính ví dụ chung, lời hứa ở tiêu đề L04-2-01 không có lợi về chi phí.
- Với CartPole, trang không cho số lượt cần thiết nên không so được với 108.
- Kết quả: phần "vì sao cần lặp" của ý đồ dừng ở mức "mỗi lượt rẻ hơn". Lặp thắng giải hệ khi nào thì không rút ra được.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP (hàm con QUÉT-ĐỒNG-BỘ)

**Ý tưởng trong một câu.** Thế bảng hiện có vào vế phải phương trình Bellman của $\pi$ để được bảng mới, rồi lặp lại tới khi một lượt gần như không đổi bảng.

**Các bước, kể bằng lời:**
1. Bắt đầu từ bảng toàn 0.
2. Quét đồng bộ. Với mỗi trạng thái, lấy trung bình của "thưởng cộng $\gamma$ lần giá trị ô kế". Trung bình tính theo xác suất chọn hành động rồi theo xác suất chuyển. Ô kế đọc từ bảng cũ, bảng này giữ nguyên suốt lượt. Ô kết thúc đọc là 0.
3. Đo thay đổi lớn nhất giữa bảng mới và bảng cũ. Đó là phần dư.
4. Nếu phần dư không quá ngưỡng $(1-\gamma)\varepsilon$: trả bảng cũ, nhãn "đạt ngưỡng". Sai số của bảng này không quá $\varepsilon$.
5. Nếu đã hết ngân sách số lượt: trả bảng, nhãn "hết ngân sách".
6. Nếu chưa dừng: nhận bảng mới và quét tiếp.

**Vì sao giải được vấn đề:**
- $v_\pi$ đứng yên dưới $T_\pi$, còn $T_\pi$ co. Vì vậy mỗi lượt sai số nhân tối đa $\gamma$: $\tfrac72\to\tfrac32\to\tfrac34$ (L04-2-05, hình L04-2-09).
- Phần dư chia cho $1-\gamma$ chặn sai số, nên dừng được mà không cần biết $v_\pi$ (L04-2-04).
- Trên $\pi_1$, thuật toán dừng ở $k=9$ với sai số thật $\tfrac3{512}<0{,}01$ (L04-2-07).

**Khác giải hệ ở đâu.**
- Không đảo ma trận. Kết quả là nghiệm xấp xỉ với sai số chọn trước.
- Mỗi lượt tốn $O(n^2m)$.
- Số lượt tăng nhanh khi $\gamma\to1$, gần như $1/(1-\gamma)$: 9 lượt ở $\gamma=0{,}5$, 157 lượt ở $\gamma=0{,}95$ (L04-2-10).

**Chỗ phải đoán:**
- **L04-2-07, ô vàng.** Các ô vàng ở cột $W$ (dòng 0 đến 8) và ô "đạt ngưỡng" vẫn không có chú giải. Hai loại ô vàng mang hai nghĩa khác nhau.
- **L04-2-07 và L04-2-10, đếm lượt.** Bảng chạy tay có 10 dòng, dòng nào cũng có một lần quét, kể cả dòng $k=9$. Vậy thuật toán gọi QUÉT-ĐỒNG-BỘ 10 lần. Trong khi đó L04-2-10 ghi "9 lượt" và L04-3-01 so "đồng bộ 9 lượt" với tại chỗ 7 lượt. Sinh viên phải tự hiểu $k$ là số bảng đã nhận, không phải số lần quét.
- **L04-2-07, "Cột $V$ tăng, dưới $v_{\pi_1}$: đơn điệu (a)".** Tính chất (a) chỉ cho "dưới $v_{\pi_1}$", vì $V_0=0\le v_{\pi_1}$. Còn "tăng" cần thêm $V_1\ge V_0$, mà điều này đúng ở đây chỉ vì thưởng của $\pi_1$ dương. Ở Bài tập L04-2-12 (chọn đều), $V_1(\mathrm N)=-\tfrac92<0$: cột Nóng giảm. Sinh viên tin dòng này sẽ thấy mâu thuẫn.
- **L04-2-08, "Quá nhiệt: một ô cố định bằng 0".** Câu này cho thấy bảng có ô Quá nhiệt. Nhưng listing L04-2-06 lại ghi "$V(s')=0$ khi $s'$ kết thúc", như thể ô này không nằm trong bảng. Sinh viên không biết $n$ là 2 hay 3, và ô Quá nhiệt có được quét hay không.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Từ mặt trang |
|---|---|---|
| $T_\pi V$ (L04-2-01) | (1) xác suất chọn $a$ (màu tím; $\pi_1$ chọn chắc một hành động); $p$ là xác suất chuyển, ở đây $\tfrac12$; (2) thưởng (màu cam: 2 và 1); (3) giá trị ô kế lấy từ bảng vào, nhân $\gamma$ (màu lam: $\tfrac12\cdot3$). Kết quả là một ô của bảng ra. Dòng $(\tfrac72;\tfrac52)=(2+\tfrac12\cdot3;\,1+\tfrac12\cdot3)$ cho thấy $v_{\pi_1}$ đứng yên. | Đủ |
| $\lVert U-V\rVert_\infty$ (L04-2-02) | Độ lệch lớn nhất giữa hai bảng. Hình: $(4;0)$ cho độ lệch 4. | Đủ |
| (a) đơn điệu (L04-2-02, L04-2-03) | Bảng vào lớn hơn ở mọi ô thì bảng ra lớn hơn ở mọi ô, vì ma trận chuyển không âm (dòng (2) ở L04-2-03). Lần dùng: L04-2-07. Hình L04-2-02 có sẵn $(3;2)\ge(2;1)$ nhưng không ghi ra. Lập luận "tăng" bị gán sai cho (a) (xem trên). | Gần đủ |
| (b) co (L04-2-02, L04-2-03) | Độ lệch hai bảng ra không quá $\gamma$ lần độ lệch hai bảng vào: thưởng triệt tiêu, rồi lấy trung bình với trọng số tổng không quá 1, rồi nhân $\gamma$. Thay số: $4\to1\le2$, có $(1;1)$. | Đủ |
| Phần dư chặn sai số (L04-2-04) | (1) $\Delta_\pi(V)$: thay đổi sau một lần áp $T_\pi$, đo được. (2) Chia cho $1-\gamma$, tức nhân 2. Trục số ô Mát: $\Delta=2$, đoạn còn lại $\tfrac32\le\gamma\cdot\tfrac72$, cả đoạn $\tfrac72\le2+\tfrac74$. Bước cuối "chuyển vế, $\tfrac72\le4$" không nằm trên hình. Vạch $\tfrac72$ chỉ ghi $v_{\pi_1}$, không ghi "$=T_{\pi_1}v_{\pi_1}$". | Đủ; một bước phải tự ghép |
| $\gamma^k$ (L04-2-09) | Sau $k$ lượt, sai số không quá $\gamma^k$ lần sai số đầu. Hình tách chặn "cần $v_\pi$" khỏi chặn "đo được", có thẻ "khít". | Đủ |
| Lưu ý $\gamma=1$ (L04-2-09) | Luôn chậm ở Mát: $V(\mathrm M)=1+V(\mathrm M)$ vô nghiệm, nên không có điểm bất động. | Đủ |
| $\Delta(V_k)\le\gamma^k\Delta(V_0)$; số lượt (L04-2-10) | Phần dư cũng co (áp (b)). Số lượt bằng "log của tỉ số phần dư đầu trên ngưỡng" chia cho "log của $1/\gamma$". Thay số: $\log400/\log2\approx8{,}6$, nên 9. "9" là $k$, không phải số lần quét. | Đủ; nghĩa "lượt" phải đoán |
| $O(n^2m)$, $\tfrac{2n}{3m}$ (L04-2-10) | $m$ là số hành động. $\tfrac{2n}{3m}$ là số lượt hòa vốn với giải hệ. Thay số: xe đua $\tfrac23$, CartPole 108. Kết luận so sánh: **không rút ra được từ trang chiếu**. Thêm một mâu thuẫn với L04-5-08 ("$T_\pi$: $O(n^2)$, rẻ hơn $T_*$ $m$ lần"): $\pi_1$ và chính sách của CartPole đều tất định, nên mỗi lượt chỉ tốn $n^2$, và ngưỡng phải là $\tfrac{2n}3$. | Thiếu |
| "chặn 73" (hình L04-2-10) | Phải tự tính bằng dòng "Số lượt": $\gamma=0{,}9$, $\eta=10^{-3}$, $\log2000/\log\tfrac1{0{,}9}\approx72{,}1$. Hình không ghi nguồn của số này. | Phải đoán |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất trước | Đã làm | Đánh giá |
|---|---|---|
| A. Cho (a) một vai trò (L04-2-07; tùy chọn nhãn ở L04-2-02) | **Đã làm phần chính.** L04-2-07 có "Cột $V$ tăng, dưới $v_{\pi_1}$: đơn điệu (a)". Nhãn ở hình L04-2-02 chưa có. | (a) không còn treo. Nhưng câu này gán cả chiều "tăng" cho (a), trong khi chiều đó còn cần $V_1\ge V_0$. Đề xuất trước đã ghi đủ hai vế, bản sửa bỏ mất vế $V_1\ge V_0$. Cần sửa lại (đề xuất 2 dưới đây). |
| B. L04-2-10: định nghĩa $m$, thêm "chệch", nói lặp có lợi ở quy mô nào, sửa hình | **Làm phần lớn.** Có "$m$ hành động", "0; chệch $\le\varepsilon$", dòng "CartPole 108, xe đua $\tfrac23$". Hình bỏ "n gấp 10", tiêu đề có "xe đua, $\pi_1$". | Còn thiếu đúng phần chính của đề xuất: câu kết luận "xe đua: giải hệ rẻ hơn" và một số lượt cho CartPole để so với 108. Nhãn hàng vẫn là "Phương sai" dù ô đã chứa cả chệch. |
| C. L04-2-08: chỉ duyệt $s'$ có $p>0$ | **Chưa làm.** | Đây là lý do thực tế khiến lặp rẻ. Thiếu nó thì L04-2-10 càng không có câu trả lời. |
| D. L04-2-04: hình trục số, thêm "MDP hữu hạn" | **Có hình.** Ba vạch, ba ngoặc đúng như mô tả. **Giả thiết vẫn ghi "$0\le\gamma<1$"**, thiếu "MDP hữu hạn". | Hình tốt: chuỗi bất đẳng thức nay đọc được bằng số. Còn thiếu bước chuyển vế tới 4 và nhãn $T_\pi v_\pi=v_\pi$ ở vạch $\tfrac72$. |
| E. Tinh chỉnh | $(1;1)$ ở L04-2-03: **đã làm**. "Luôn chậm" ở L04-2-09: **đã làm** (kèm dòng $1+V(\mathrm M)$). Mũi tên "nhận bảng" ở L04-2-07: **chưa**. Ô "sai số V₂: 3/4" ở L04-2-05: **vẫn còn**. | Ô vàng vẫn không có chú giải. Ô sai số trong hình vẫn lặp lại dòng cuối trang và đứng lửng giữa hai cây. |

---

## Kiểm trình tự NT-RL-14

### Bài toán 1: đánh giá chính sách (mạch này)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L04-1-05 | Đạt. |
| 2. Ví dụ chung | L04-1-06 | Đạt: xe đua; $\pi_1$, $v_{\pi_1}=(\tfrac72;\tfrac52)$ dùng xuyên suốt. |
| 3. Ứng dụng có nguồn | L04-1-07 | Đạt (Golabi, Rust, Simão), nay ghi "cần nghiệm phương trình Bellman". |
| 4. Tính chất | L04-2-01 → L04-2-04 | Đạt: điểm bất động, đơn điệu và co, phần dư chặn sai số. |
| 5. Ý tưởng, một cập nhật tay | L04-2-05 | Đạt: $V_2(\mathrm M)=\tfrac{11}4$, có chuỗi sai số. |
| 6. Listing, hàm con có tên | L04-2-06 | Đạt. |
| 7. Chạy tay hiện dần, ngay sau listing | L04-2-07 | Đạt. Đã kiểm $V_8$, $V_9$, $\Delta_8=\tfrac3{512}>0{,}005$, $\Delta_9=\tfrac3{1024}\le0{,}005$, $\lVert V_9-v_{\pi_1}\rVert=\tfrac3{512}$. |
| 8. Cài đặt, không mã | L04-2-08 | Đạt. Điểm về Quá nhiệt còn mơ hồ. |
| 9. Đánh giá | L04-2-09, L04-2-10 | Đạt: điểm bất động, điều kiện hội tụ (phản ví dụ $\gamma=1$), chệch–phương sai, chi phí. Đã kiểm các cột 9, 12, 70 và chặn 73. |
| 10. Cải tiến | Mạch 3 (L04-3-01 "Đồng bộ, 9 lượt") | Đạt; giới hạn nêu bằng một con số. Con số này lệch một lần quét so với listing (xem trên). |
| Câu hỏi, bài tập | L04-2-11, L04-2-12 | Đạt. Đã kiểm $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$: đúng. |

### Bài toán 2: điều khiển (chỉ ghi để đối chiếu, không chấm)

- Bước 1–9 ở mạch 4, theo thứ tự L04-4-01 → L04-4-13.
- Cải tiến ở mạch 5. Lặp giá trị có giới hạn bằng số ("9 lượt … tham lam ra $\pi_1$ từ lượt 1"). Lặp chính sách tổng quát và bất đồng bộ đi vòng rút gọn.
- Mạch 3, 4, 5 mỗi mạch có "Câu hỏi:".
- Bài tập tổng hợp có lời giải ở cuối mạch 5 (L04-5-14), là mạch nội dung cuối.

### Ranh giới với Bài 02–03

- Không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman. Phần tử mới là $T_\pi$ và phần dư.
- Giả thiết khớp ghi chú ở L04-2-02, L04-2-09 và Đầu vào L04-2-06 (hàm động lực).
- Lệch còn lại: L04-2-04 chỉ ghi "$0\le\gamma<1$", thiếu "MDP hữu hạn".
- Mạch không nhắc $v_*$, nên không có bước nào giả thiết trước $v_*$ tồn tại.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L04-2-10: không có kết luận về việc lặp có rẻ hơn giải hệ hay không. Số hòa vốn có, nhưng không có câu "xe đua: 9 > $\tfrac23$, giải hệ rẻ hơn". CartPole không có số lượt để so với 108. Đề xuất C (đồ thị chuyển thưa) chưa làm.

**Hiểu trực quan thuật toán**
- L04-2-07: ô vàng chưa có chú giải. "$k$" khác số lần gọi QUÉT-ĐỒNG-BỘ. Cả hai là tinh chỉnh.

**Mạch dẫn dắt**
- Không có chỗ lệch trình tự. Tinh chỉnh: L04-2-03 có tiêu đề "tính co" nhưng dòng (2) chứng minh cả tính đơn điệu.

**Trực quan hóa**
- L04-2-10: nhãn "chặn 73" chỉ đọc được khi tự tính bằng dòng "Số lượt" của bảng bên cạnh.
- L04-2-05: ô "sai số V₂: 3/4" lặp lại dòng cuối trang.
- L04-2-01: câu "Trực quan. Bảng vào, bảng ra" vẫn chỉ là chữ, chưa có hình.
- L04-2-04: hình thiếu bước chuyển vế cuối.

**Liên kết ví dụ–toán**
- L04-2-10: $\tfrac{2n}{3m}$ có số nhưng không có kết luận.
- L04-2-10: $O(n^2m)$ cho $\pi$ tất định mâu thuẫn với L04-5-08 ($O(n^2)$).
- L04-2-07 và L04-2-10: "9 lượt" trong khi bảng có 10 lần quét.

**Cân bằng trực giác–chứng minh**
- L04-2-07: "Cột $V$ tăng: đơn điệu (a)" thiếu bước $V_1\ge V_0$. Lý do này sai trong trường hợp chung: Bài tập L04-2-12 với chọn đều cho cột Nóng giảm.

**Từ lý thuyết đến thuật toán**
- Không có điểm trừ đáng kể.
- Tinh chỉnh: listing trả $V$ và bỏ $W$, dù $W$ có chặn tốt hơn: $\lVert W-v_\pi\rVert_\infty\le\gamma\Delta/(1-\gamma)$, cùng dạng với kết luận của mạch 3 (L04-3-04). Sinh viên so hai mạch sẽ hỏi vì sao bỏ $W$.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### 1. L04-2-10 và L04-2-08: trả lời "lặp có lợi khi nào"

**Dòng cuối L04-2-10**, đổi thành:
> Rẻ hơn giải hệ khi dưới $\tfrac{2n}{3m}$ lượt: xe đua $\tfrac23<9$, giải hệ rẻ hơn; CartPole 108 so với … lượt.

Số lượt của CartPole lấy từ notebook: đánh giá chính sách cuối của lặp chính sách với cùng $\gamma$ và $\varepsilon$. Nếu số này lớn hơn 108 thì trang nói thẳng ra. Câu trả lời thật nằm ở L04-2-08.

**Thêm mục thứ tư vào L04-2-08** (vẫn trong trần 4 mục, không mã):
> Chỉ duyệt các $s'$ có $p>0$: mỗi lượt cỡ số cạnh.

Xe đua có 6 cạnh, ít hơn $n^2m=8$. Khi $n$ lớn và chuyển thưa, lặp rẻ hơn nhiều so với $\tfrac23n^3$.

**Hàng "Mỗi lượt"** của L04-2-10: ghi rõ $O(n^2m)$ là cho chính sách ngẫu nhiên, và với $\pi$ tất định thì là $O(n^2)$, để khớp L04-5-08. Khi đó ngưỡng hòa vốn của CartPole là 216.

**Hình L04-2-10:**
- Đổi "chặn 73" thành "chặn theo công thức: 73".
- Đổi nhãn hàng "Phương sai" thành "Chệch, phương sai".

**Hàng "Xe đua":** thêm "$k=9$: 10 lần quét, lần cuối để đo $\Delta$".

**Trần âm tiết:** trang có hình nên trần 30, mà đếm tay đã gần hoặc vượt 30. Tác giả kiểm bằng `deck_lint.py`. Nếu vượt, gộp hàng "Phần dư" vào hàng "Số lượt" theo dạng "vì (b): $\Delta(V_k)\le\gamma^k\Delta(V_0)$".

### 2. L04-2-07: sửa lý do của cột $V$ và chú giải ô vàng

**Dòng cuối**, đổi thành:
> $V_1\ge V_0$, rồi (a): cột $V$ tăng; $V_0\le v_{\pi_1}$, rồi (a): dưới $v_{\pi_1}$.

Có thể giữ $\lVert V_9-v_{\pi_1}\rVert_\infty=\tfrac3{512}$ nếu còn trong trần 40.

**Ô vàng:**
- Vẽ mũi tên chéo nhỏ từ ô $W$ dòng $k$ sang ô $V$ dòng $k+1$, ghi "nhận bảng". Dòng 9 không có mũi tên.
- Ô "đạt ngưỡng" đổi sang viền khác màu.

### 3. L04-2-04: hoàn tất hình trục số và giả thiết

- Đổi "$0\le\gamma<1$:" thành "MDP hữu hạn, $\gamma<1$:".
- Vạch $\tfrac72$ ghi "$v_{\pi_1}=T_{\pi_1}v_{\pi_1}$".
- Ngoặc dưới: "$\tfrac72\le2+\tfrac74$; chuyển vế: $\tfrac72\le2\cdot2=4$".

Hình khi đó tự mang đủ ba bước của "Ý tưởng chứng minh".

### 4. L04-2-05: bỏ ô "sai số V₂: 3/4" trong hình

Dòng "Sai số $\tfrac72\to\tfrac32\to\tfrac34$" đã đủ. Nếu muốn giữ, ghi sai số ngay dưới hai thẻ $V_2$: "$\tfrac34$" và "$\tfrac34$".

### 5. L04-2-01: vẽ câu "Bảng vào, bảng ra"

Thay câu Trực quan bằng một hình nhỏ:
- Hai bảng hai ô (Mát, Nóng) nối bằng mũi tên $T_{\pi_1}$.
- Hàng trên: $(0;0)\to(2;1)$.
- Hàng dưới: $(\tfrac72;\tfrac52)\to(\tfrac72;\tfrac52)$, mũi tên vòng ghi "điểm bất động".

Nhãn ngắn, không quá 5 âm tiết. Hình này cũng mở sẵn L04-2-05, vì hàng trên chính là $V_1$. Trang có hình thì trần 30, nên tác giả kiểm lại số âm tiết. Nếu vượt, giữ câu chữ và bỏ đề xuất này.

### 6. Tinh chỉnh

- **L04-2-08:** "Quá nhiệt: không quét, luôn đọc 0", cho khớp chú thích listing L04-2-06.
- **L04-2-02:** thêm nhãn trong hình "$U\ge V$: $(3;2)\ge(2;1)$, (a)", nếu trần âm tiết cho phép.
- **L04-2-03:** cạnh dòng 3, thêm "hàng vào Quá nhiệt có tổng < 1" để giải thích chữ "không quá".
- **L04-2-06 / L04-2-08:** cân nhắc trả $W$ với chặn $\gamma\varepsilon$ cho cùng dạng với mạch 3. Nếu giữ $V$, L04-2-08 nói một câu vì sao.

---

## Câu hỏi cho tác giả

1. **Chuẩn $\lVert\cdot\rVert_\infty$ đã có ở Bài 03 chưa?** Nếu chưa, L04-2-02 có hai phần tử mới: chuẩn và mệnh đề. Muốn tách thì phải thêm trang, nên chưa trừ điểm. Câu hỏi này vẫn mở từ lần trước.
2. **`deck_lint.py` đếm khối `aligned` nhiều dòng và chữ trong ô bảng thế nào?** Câu hỏi áp cho L04-2-03, L04-2-04 và L04-2-10 (trang có hình, trần 30), và L04-2-07 (tám ô "tiếp"). Nếu chỉ sửa được bằng cách tách trang thì không trừ điểm.
3. **L04-2-06 có một hay ba phần tử mới?** Trang có ngưỡng $\eta$, ngân sách $K$ và chính thuật toán. $\eta$ là tên của $(1-\gamma)\varepsilon$ đã có ở L04-2-04. Nếu $K$ tính là phần tử mới thì chỉ sửa được bằng cách thêm trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: mục đích "tính $v_\pi$ không giải hệ" và cơ chế (co, phần dư) kể lại được từ trang, nhưng L04-2-10 không kết luận lặp có rẻ hơn giải hệ hay không, mà trên xe đua giải hệ rẻ hơn. |
| Hiểu trực quan thuật toán | 9 | 9: ý tưởng, các bước, lý do hội tụ (L04-2-05) và lý do dừng (L04-2-04) kể được bằng lời, khớp listing và chạy tay; chú giải ô vàng và cách đếm $k$ chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 9 | 9: đủ mười bước NT-RL-14 theo đúng thứ tự, đã có "chệch", (a) đã có chỗ dùng; không còn trang thừa hay chỗ chuyển thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: L04-2-04 nay có trục số, các hình cây, cột sai số và cột số lượt mang ý chính; "chặn 73" vẫn cần chữ ở chỗ khác, ô sai số ở L04-2-05 thừa, câu "bảng vào, bảng ra" chưa có hình. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: mọi công thức chính có dòng thay số xe đua; còn $\tfrac{2n}{3m}$ chưa có kết luận, $O(n^2m)$ lệch L04-5-08, "9 lượt" lệch 10 lần quét. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: co, phần dư, hội tụ đều có trực giác và ý tưởng chứng minh; dòng "cột $V$ tăng: đơn điệu (a)" thiếu bước $V_1\ge V_0$, dễ hiểu sai khi làm bài chọn đều. |
| Từ lý thuyết đến thuật toán | 9 | 9: mỗi dòng của ĐÁNH-GIÁ-LẶP và QUÉT-ĐỒNG-BỘ gắn với co, phần dư, ngưỡng, bảo đảm dừng hoặc ô kết thúc; việc trả $V$ hay $W$ chỉ là tinh chỉnh. |
