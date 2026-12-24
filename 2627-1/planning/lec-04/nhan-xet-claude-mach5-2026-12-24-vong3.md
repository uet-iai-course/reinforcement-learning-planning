# Nhận xét của Claude CLI (thay Codex): mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 15 trang (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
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

Tôi đã đọc 15 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tính lại các số mới:
- L04-5-01: đánh giá luôn chậm từ v_πnh cần 9 lượt để xuống dưới 0,01 (sai số ở lượt 8 là 0,0105, ở lượt 9 là 0,0052). Có 4/3 và 7/4.
- L04-5-05: cả bảng, gồm câu dừng "trả V₂, sai số 7/4 ≤ 2, π_V = π₁".
- L04-5-06: hình cột 25/2, 25/6, 7/4; chặn (b) 25/2, 25/4, 25/8; chặn (c) 50/3, 29/6, 7/4.
- L04-5-08: ℓ = 1, 2, 3 cần 13, 7, 5 vòng để xuống dưới 10⁻³.
- L04-5-09: ba dải số; sai số 3/8, 33/128, 43/128.
- L04-5-10: bậc thang 7/2, 3/2, 5/8; phản ví dụ 8/3, thiếu 5/6.
- L04-5-14: lời giải với c = 13.

Chặn mới 2γε/(1−γ) ở L04-5-04 đúng (đây là chặn chuẩn cho chính sách tham lam theo bảng có sai số ≤ ε). Tôi không tìm thấy lỗi tính. Tôi vẫn không kiểm được con số 736 lượt trên CartPole.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 4, lặp chính sách đánh giá mỗi chính sách tới hội tụ. L04-5-01 cho thấy cái giá của việc đó. Ở vòng 2, đánh giá luôn chậm bằng lượt quét mất 9 lượt, trong khi chính sách tham lam đã thành π₁ từ lượt 1. Như vậy 8 lượt sau không đổi gì cho chính sách. Mạch này bớt dần phần đánh giá thừa qua ba bước:
- lặp giá trị: lấy cực đại ngay trong mỗi lượt;
- lặp chính sách tổng quát: mỗi vòng chỉ quét ℓ lượt;
- quy hoạch động bất đồng bộ: mỗi bước chỉ gán một ô do lịch chọn.

Mỗi bước có kèm điều kiện hội tụ. Lần này tôi kể được phần ý đồ trọn vẹn từ L04-5-01, L04-5-07 và L04-5-09. Câu "Lặp chính sách, vòng 2" đã nối hình với mạch 4.

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 → L04-5-07)
- *Ý tưởng:* trong mỗi lượt quét, mỗi ô lấy ngay hành động tốt nhất theo bảng hiện có, thay vì theo một chính sách cố định.
- *Các bước:*
  1. Với mọi cặp trạng thái–hành động, tính giá trị nhìn trước.
  2. Mỗi ô nhận giá trị lớn nhất. Hành động đầu tiên đạt cực đại được ghi làm chính sách tham lam.
  3. Đo phần dư: ô đổi nhiều nhất bao nhiêu.
  4. Nếu phần dư không quá ngưỡng, trả bảng cũ, chính sách tham lam và nhãn "đạt ngưỡng". Nếu hết ngân sách, trả với nhãn "chưa đạt ngưỡng". Nếu không, nhận bảng mới và quét tiếp.
- *Vì sao giải được bài toán:*
  - Phép cực đại vẫn co γ lần (L04-5-03).
  - v* là điểm bất động duy nhất. Nó tồn tại nhờ chính sách ổn định của mạch 4 và duy nhất nhờ tính co (L04-5-06a).
  - Do đó bảng tiến về v*, và phần dư nhân 2 chặn được sai số. Hình cột ở L04-5-06 cho thấy chặn (c) khít ở lượt 2.
- *Khác lặp chính sách:* không giải hệ và không đánh giá tới hội tụ. Đổi lại, chính sách trả về "chưa chứng nhận".
- **Phải đoán (L04-5-01):** số 4/3 trong dòng thứ hai chính là giá trị mà đánh giá luôn chậm cho ra. Trang không ghi điều này, nên người đọc phải tự nhận ra "cải thiện ngay trong lượt" là việc 7/4 thay cho 4/3.
- **Chặn "kém v* ≤ 2γε/(1−γ)": không rút ra được từ trang chiếu (L04-5-04).** Chặn chỉ có trong chú thích của listing. Trang không cho lý do, không thay số (ở xe đua, ε = 2 cho chặn 4), và không có ví dụ nào trong mạch mà π_V thật sự kém tối ưu.

**Lặp chính sách tổng quát** (L04-5-08)
- *Ý tưởng:* xen kẽ cải thiện tham lam với ℓ lượt đánh giá theo chính sách vừa chọn. ℓ = 1 là lặp giá trị; ℓ → ∞ là lặp chính sách.
- *Các bước theo listing:* cải thiện tham lam theo bảng, quét ℓ lượt T_π, lặp lại K vòng, rồi trả (π, V).
- *Vì sao có lợi:* chú thích ghi "T_π: O(n²), rẻ hơn T* m lần", tức mỗi lượt đánh giá rẻ hơn một lượt cực đại.
- *Khác hai thuật toán trước:* chỉ khác lượng đánh giá mỗi vòng. Dòng tô cho thấy đúng chỗ thay ĐÁNH-GIÁ(π).
- **Khi nào dừng: không rút ra được từ trang chiếu (L04-5-08).** Listing chạy đủ K vòng và không có phép kiểm. Các con số "13, 7, 5 vòng tới 10⁻³" được đo bằng khoảng cách tới v*, mà thuật toán không biết v*.
- **ℓ ở giữa rẻ hơn bao nhiêu: không rút ra được từ trang chiếu (L04-5-08).**
  - Hình ghi 13, 14, 15 lượt và "tổng gần bằng".
  - Nếu tính theo listing, mỗi vòng gồm CẢI-THIỆN-THAM-LAM (n²m) cộng ℓ lượt T_π (n²). Khi đó ℓ = 1 tốn 13·(n²m + n²), đắt hơn lặp giá trị.
  - Người đọc phải tự nghĩ ra rằng lượt T_π đầu dùng lại được Q của bước tham lam.
- **Một vòng trên xe đua: không rút ra được từ trang chiếu (L04-5-08).** Hộp tính tay ℓ = 2 của bản trước đã bị bỏ.
- Hội tụ khi ℓ ở giữa được ghi "đọc thêm". Đây là phần hoãn có chủ ý, tôi chấp nhận được.

**Quy hoạch động bất đồng bộ** (L04-5-09 → L04-5-11)
- *Ý tưởng:* mỗi bước chỉ gán lại một ô σ_t do lịch chọn; các ô khác giữ nguyên.
- *Các bước:* lịch chọn ô; ô đó nhận giá trị nhìn trước tính từ bảng hiện thời, dạng cực đại hoặc dạng theo π; sang bước sau.
- *Vì sao giải được bài toán:*
  - Ô vừa gán lệch không quá γ lần độ lệch lớn nhất. Sau một đoạn lịch phủ đủ mọi ô, cả bảng co lại; bậc thang ở L04-5-10 cho tỉ lệ ×3/7 và ×5/12.
  - Mỗi ô phải được gán vô hạn lần. Phản ví dụ: không bao giờ gán Nóng thì Mát dừng ở 8/3, thiếu 5/6 so với 7/2.
- *Khác lặp giá trị:* không đòi quét đủ cả bảng. Cùng 6 lần gán, lịch tại chỗ cho sai số 0,26, còn đồng bộ cho 0,375.
- **Lợi của lịch tự do so với tại chỗ theo một thứ tự tốt: không rút ra được từ trang chiếu (L04-5-09).**
  - Dòng "Lợi: … như quét ngược dãy năm ô" dẫn về mạch 3. Ở đó, quét ngược chỉ là một thứ tự quét tại chỗ.
  - Dải "lịch tùy chọn" trên hình lại kém hơn tại chỗ (0,34 so với 0,26). Không có chữ nào nói dải này có mặt để cho thấy lịch bất kỳ vẫn hội tụ, chứ không phải để cho thấy nó nhanh hơn.

### 3. Các công thức chính

- **(T*V)(s) = max_a Q_V(s,a)** (L04-5-02).
  - Q_V(s,a) là giá trị khi làm a một bước rồi dùng bảng V cho phần còn lại.
  - max_a chọn hành động tốt nhất; kết quả là giá trị mới của ô s.
  - Thay số: từ v_πnh, T*V = T_πch V = (2/3; −5/3). Như vậy T* là cải thiện tham lam rồi một lượt T_π. Đọc được trọn.
- **Hai dòng cập nhật** (L04-5-01).
  - Dòng 1, từ V₀: max{2/3, −2/3} = 2/3, chọn chậm.
  - Dòng 2, từ V₁: max{1 + ½·⅔, 2 + ½(½·⅔ − ½·5/3)} = 7/4, chọn nhanh. Số −½ nay đã viết đủ.
  - Phải đoán: số hạng 4/3 là "đánh giá luôn chậm" (xem phần 2).
- **Ba dòng co** (L04-5-03).
  - (1): khoảng cách giữa hai cực đại không quá độ lệch lớn nhất theo từng hành động. Lý do ghi bên cạnh, "Hai hàm bất kỳ", chỉ nêu phạm vi, không giải thích. Hình có mũi tên từ max f xuống g(a*) thì gánh được lý do này.
  - (2): thưởng triệt tiêu, xác suất cộng lại không quá 1.
  - (3): ghép (1) với (2), rồi lấy cực đại theo s.
  - Chuỗi 13/12 ≤ 29/12 ≤ 25/6 trên hình đọc được mà không cần chữ.
- **Listing** (L04-5-04).
  - Q là nhìn trước; W là cực đại thay cho tổng có trọng số π; Δ là phần dư Δ*.
  - Dòng trả có chặn 2γε/(1−γ) nhưng không rõ nguồn (xem phần 2).
- **(b) và (c)** (L04-5-06).
  - (b): sai số giảm ít nhất γ lần mỗi lượt.
  - (c): phần dư nhân 1/(1−γ) chặn sai số.
  - Có dòng thay số và hình cột. Đọc được trọn.
- **Chi phí** (L04-5-07).
  - Một vòng lặp chính sách tốn ⅔n³ cộng cải thiện; một lượt lặp giá trị tốn O(n²m).
  - Trên CartPole: 1,4·10⁸ so với 1,5·10⁸.
  - ε dùng để ra 736 lượt không có trên trang.
- **V ← T_πV, lặp ℓ lần** (L04-5-08).
  - ℓ là lượng đánh giá mỗi vòng.
  - Không có dòng thay số; chi phí phải tự tính (xem phần 2).
- **V_{t+1}(σ_t) ← (TV_t)(σ_t)** (L04-5-09).
  - σ_t là ô do lịch chọn; mọi ô khác giữ giá trị.
  - Lưới cho giá trị của từng lần gán.
- **Phản ví dụ** (L04-5-10).
  - Khi Nóng giữ 0, Mát lấy cực đại của 1 + ½V(M) và 2 + ¼V(M). Điểm bất động 2 + ¼x = x cho x = 8/3.
  - Hệ số ¼ = ½·½ vẫn phải tự suy, nhưng đây là tinh chỉnh.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-5-08 | Khối mã giả có dòng ℓ được tô | ✓ | Dòng tô đúng chỗ, chú thích "thay ĐÁNH-GIÁ(π)" tốt. Còn thiếu phép kiểm dừng. Hộp tính tay ℓ = 2 bị bỏ, nên vòng rút gọn mất bước chạy tay (lùi so với bản trước). |
| L04-5-08 | Hàng chi phí 26 · 21 · 20; ghi "lượt T_π đầu = một lượt cực đại" | ✗ | Kết luận vẫn chỉ là "tổng gần bằng". |
| L04-5-01 | Nói rõ hình là vòng 2 của lặp chính sách | ✓ | "Lặp chính sách, vòng 2: quét 9 lượt…". Chỗ nối đã liền. |
| L04-5-01 | Viết đủ −½ | ✓ | |
| L04-5-01 | Ghi vế trái V₁(M), V₂(M) | ~ | Đổi thành tiền tố "V₀ = …:" và "V₁ = …:". Thấy được bảng nguồn, chưa thấy kết quả là ô nào của bảng nào. |
| L04-5-01 | Ngoặc dưới số hạng "luôn chậm: 4/3" và "cực đại: 7/4" | ✗ | Chỗ này mang cả ý của trang. |
| L04-5-01 | Thống nhất ngưỡng 10⁻³ | ✗ | Tinh chỉnh. |
| L04-5-13/14 | Câu (d) về lặp giá trị, minh họa "chưa chứng nhận" | ~ | Không làm câu (d). Thay vào đó, tác giả thêm chặn 2γε/(1−γ) vào chú thích listing. Như vậy đã nói được π_V tốt đến đâu, nhưng chưa có lý do và chưa có ví dụ. |
| L04-5-09 | Một dòng nêu lợi của lịch tự do | ✓ | Đã thêm, nhưng nhãn "Lợi:" không có trong danh sách nhãn được phép, và dẫn chứng lại là thứ tự quét tại chỗ. |
| L04-5-09 | Đổi nhãn dải thành "lịch bất kỳ", ghi "vẫn hội tụ" | ✗ | Dải 0,34 vẫn bị đọc thành "kém mà vẫn dạy". |
| L04-5-05 | Câu dừng đầy đủ | ✓ | Đúng. Nhưng trang có khoảng 7 ký hiệu nội dòng, quá trần 4. |
| L04-5-07 | Chuyển số CartPole vào bảng, ghi ε | ✗ | Còn khoảng 7 ký hiệu nội dòng ngoài bảng. |
| L04-5-06 | Viết rõ (a) | ✓ | "chính sách ổn định cho v_π = T*v_π; co nên duy nhất". |
| L04-5-06 | Hình cột ba chặn | ✓ | Làm đúng như đề xuất, số đúng, thẻ "(c) khít" ở k = 2. Làm rất tốt. |
| L04-5-10 | Nối lý do ở mức ô với dòng (2) của tính co | ✗ | |
| L04-5-10 | Ghi 2 + ¼x = x ⇒ 8/3 | ✓ | |
| L04-5-14 | Rút câu "Vòng 2: …" | ✗ | |
| Bố cục | Đưa tiêu đề lên đầu trang | ~ | L04-5-06 và L04-5-10 đã đưa lên. L04-5-05, 11, 12, 14 vẫn có khoảng trống lớn phía trên tiêu đề. |

Tóm lại: 8 đề xuất làm đủ, 4 làm một phần, 6 chưa làm. Phần đã làm thì làm đúng, nhất là hình cột ở L04-5-06 và câu nối ở L04-5-01.

Bản sửa cũng sinh ra bốn vấn đề mới:
- L04-5-08 mất bước chạy tay.
- L04-5-04: chú thích chặn tràn ra ngoài khung mã giả (trên ảnh, chữ "2γε/(1−γ)" vượt mép phải). Chặn này cũng là một kết quả mới, không có lý do.
- L04-5-05 vượt trần ký hiệu nội dòng.
- L04-5-09 dùng nhãn "Lợi:".

---

## Kiểm trình tự NT-RL-14

**Cả bài (chỉ để định vị, không chấm):**
- Mạch mở đầu nêu đủ giới hạn của Bài 03:
  - hệ n ẩn tốn ⅔n³ (L04-1-05);
  - phương trình có max, chỉ kiểm được bảng cho sẵn, chưa rõ có nghiệm (L04-1-02).
- Có hai bài toán (L04-1-05), ví dụ xe đua (L04-1-06), ứng dụng có nguồn: Golabi 1982, Rust 1987, Simão 2009 (L04-1-07).
- Bài toán 1: đánh giá lặp đi vòng đủ ở mạch 2; cập nhật tại chỗ là cải tiến ở mạch 3.
- Bài toán 2: lặp chính sách đi vòng đủ ở mạch 4; mạch 5 là mạch cải tiến.
- Thứ tự cải tiến khớp yêu cầu: tại chỗ → lặp giá trị → tổng quát → bất đồng bộ.

**Vòng rút gọn trong mạch 5:**

| Cải tiến | Giới hạn bằng số | Ý tưởng + cập nhật tính tay | Chỗ đổi | Một bước chạy tay | Kết quả |
|---|---|---|---|---|---|
| Lặp giá trị | ✓ 9 lượt; tham lam xong ở lượt 1 (L04-5-01) | ✓ L04-5-01, 02 | ✓ hai dòng tô (L04-5-04) | ✓ hiện dần (L04-5-05) | ✓ L04-5-06, 07 |
| Tổng quát | ~ chỉ có "phụ thuộc … cách đánh giá" và CartPole 1,4 so với 1,5·10⁸ (L04-5-07) | ✓ định nghĩa và trục ℓ | ✓ dòng tô (mới) | **✗ đã bỏ** | ~ "tổng gần bằng", không có tổng chi phí |
| Bất đồng bộ | ✓ "736 lượt × 324 ô" | ✓ | ✓ công thức σ_t | ✓ lưới | ✓ L04-5-10 |

**Các mục khác:**
- Câu hỏi: có ở L04-5-11.
- Bài tập không có lời giải: có ở L04-5-12 (04.5).
- Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối: có ở L04-5-13 và L04-5-14. Nội dung chỉ luyện lặp chính sách, cộng một câu nhắc V = T*V.

**Ranh giới với Bài 02–03 và giả thiết:**
- Không định nghĩa lại khái niệm cũ. T* là toán tử mới. Q_V có từ L04-4-06. v* được nhắc lại ở L04-5-05.
- Giả thiết "MDP hữu hạn, γ < 1, biết p" có ở L04-5-04, L04-5-06 và L04-5-10. Ở L04-5-03 chỉ ghi 0 ≤ γ < 1, nhưng ngữ cảnh đủ.
- Sự tồn tại của v* đến từ chính sách ổn định (L04-5-06a). Chứng minh tính co không dùng v*. Phần này đạt yêu cầu.

**Lệch trình tự** (tính vào Mạch dẫn dắt):
- L04-5-08: vòng rút gọn của lặp chính sách tổng quát thiếu "một bước chạy tay". Bản trước có bước này, bản sửa đã bỏ.
- L04-5-13/14: bài tổng hợp không chạm công cụ chính của mạch (lặp giá trị, phần dư Δ*).

---

## Góp ý theo trang (ưu tiên các chỗ "không rút ra được")

**1. L04-5-08: thêm phép kiểm dừng, tách chi phí, đưa lại một vòng tính tay**

Sửa listing như sau. Mã giả trong khối `<pre>` không tính âm tiết, khoảng 11 dòng, dưới trần 14:
```
TỔNG-QUÁT-ℓ(p, γ, V₀, π⁽⁰⁾, ℓ, η, K)
  V ← V₀;  π ← π⁽⁰⁾
  với k = 1, …, K:
    π ← CẢI-THIỆN-THAM-LAM(V, π)          ▷ tính Q: O(n²m)
    W ← maxₐ Q;  Δ ← ‖W − V‖∞             ▷ = T*V: lượt T_π đầu, dùng lại Q
    nếu Δ ≤ η: trả (V, π, Δ, k), "đạt ngưỡng"
    V ← W
    lặp ℓ − 1 lần: V ← T_π V              ▷ (tô) thay ĐÁNH-GIÁ(π); O(n²)
  trả (V, π, Δ, K), "hết ngân sách, chưa đạt ngưỡng"
  ▷ ℓ = 1: đúng LẶP-GIÁ-TRỊ; ℓ → ∞: lặp chính sách
```
- Với listing này, ℓ = 1 trùng từng dòng với L04-5-04. Phép kiểm dừng là Δ* có sẵn, không cần v*.
- Dưới hàng "13 lượt · 14 lượt · 15 lượt" của hình, thêm hàng "chi phí (đơn vị n², m = 2): 26 · 21 · 20" và bỏ nhãn "tổng gần bằng". Đã kiểm: 13·2 = 26; 7·(2+1) = 21; 5·(2+2) = 20. Như vậy "rẻ hơn" thành một con số kết quả.
- Thêm một công thức hiển thị hiện dần (trang chưa có công thức hiển thị nào), không tính âm tiết:
  `ℓ = 2: V₀ →(tham lam) π_ch: (2/3; −5/3) → (4/3; 3/4) →(tham lam) π₁`. Đã kiểm: tham lam theo (4/3; 3/4) cho M là nhanh (121/48 > 5/3), N là chậm.

**2. L04-5-04 và L04-5-07: chặn chính sách phải có chỗ đứng, lý do và số**
- L04-5-04: rút chú thích thành "▷ V sai số ≤ ε; π_V: xem bảo đảm". Như vậy hết tràn khung, và trang không phải mang thêm một kết quả mới.
- L04-5-07 (trang "So sánh", trần 60): đổi ô "Bảo đảm" của lặp giá trị thành "bảng sai số ≤ ε; chính sách kém ≤ 2γε/(1−γ)". Thêm một công thức hiển thị làm dòng chứng minh: `T_{π_V}V = T_*V ⇒ ‖v_* − v_{π_V}‖ ≤ γ‖v_* − V‖ + γ‖V − v_{π_V}‖ ⇒ ≤ 2γε/(1−γ)`.
- L04-5-07, cùng chỗ: đưa số CartPole vào bảng thành cột "CartPole (n = 324, m = 2, γ = 0,99)", với hai ô "6 vòng ≈ 1,4·10⁸" và "736 lượt (ε = …) ≈ 1,5·10⁸". Việc này kéo số ký hiệu nội dòng về dưới 4 và trả lời câu hỏi về ε.
- Trên hình mặt phẳng, ghi cạnh chấm (2/3; −5/3) và (7/4; 3/4) nhãn "không là v_π nào". Đối chiếu với bốn chấm chính sách ở L04-4-10, người đọc thấy ngay nghĩa của "chưa chứng nhận".

**3. L04-5-13 và L04-5-14: ví dụ duy nhất có π_V kém tối ưu**
- L04-5-13: thêm câu "d. Lặp giá trị từ bảng 0, η = 1: dừng ở lượt nào, trả chính sách nào, kém v* bao nhiêu?". Trang lên 4 mục, dưới trần 60.
- L04-5-14:
  - rút câu "Vòng 2: …" còn "Vòng 2: V = T*V";
  - thêm một công thức hiển thị hiện dần: `(d) Δ_*(V_4) = 23/32 ≤ 1: trả V_4 = (−337/16; −353/16), π_V = π₁; v_* − v_{π₁} = (1/6; 1/2) ≤ 2γε/(1−γ) = 4`.
- Đã kiểm:
  - V₁ = (−11; −12), V₂ = (−67/4; −71/4), V₃ = (−157/8; −165/8), V₄ = (−337/16; −353/16);
  - Δ*(V₃) = 23/16 > 1, Δ*(V₄) = 23/32;
  - sai số của V₄ là 61/48 ≤ ε = 2.
- Như vậy, chặn mới ở góp ý 2 có ngay một lần thay số, và bài tổng hợp chạm được công cụ của mạch.

**4. L04-5-01: chỉ ra chỗ cực đại khác đánh giá**
- Trong công thức hiển thị thứ hai (không tính âm tiết), đặt ngoặc dưới 1 + ½·⅔ ghi "đánh giá luôn chậm: 4/3", và dưới số hạng nhanh ghi "cực đại: 7/4".
- Có thể đổi tiền tố thành "V₂(M) từ V₁ = (2/3; −5/3)" để thấy kết quả là ô nào.
- Tinh chỉnh: với ngưỡng 10⁻³, đánh giá luôn chậm cần 12 lượt. Con số này đặt cạnh "13 lượt cho cả bài toán" ở L04-5-07 sẽ rất thuyết phục.

**5. L04-5-09: sửa nhãn và vai trò của dải thứ ba**
- Đổi "Lợi: gán trước ô cần, như quét ngược dãy năm ô." thành "Ý nghĩa: lịch tự do gán trước ô cần, như quét ngược dãy năm ô." "Ý nghĩa:" là nhãn được phép.
- Đổi tên dải "lịch tùy chọn" thành "lịch bất kỳ", và dưới ô 0,34 ghi "vẫn hội tụ". Người đọc khi đó hiểu dải này cho thấy tính đúng, không phải tốc độ.
- Ghi nhỏ cạnh dải "tại chỗ": "= mạch 3, với T*".

**6. L04-5-05: đưa câu dừng vào công thức hiển thị**
- Trang chưa có công thức hiển thị. Chuyển câu cuối thành `η = 1: Δ_*(V_2) = 7/8 ≤ 1 ⇒ trả V_2,\ ‖V_2 − v_*‖_∞ = 7/4 ≤ ε = 2,\ π_V = π₁`.
- Số ký hiệu nội dòng giảm từ khoảng 7 xuống 2, và ε được ghi tên.

**7. L04-5-03: lý do cho dòng (1)**
- Thay "Hai hàm bất kỳ." bằng "a* đạt max f: max f − max g ≤ f(a*) − g(a*); đổi vai." Thêm khoảng 3 âm tiết, trang vẫn dưới trần 40.
- Trên hình, đánh dấu thêm "a* của g: chậm" để thấy hành động đạt cực đại đổi giữa hai bảng. Đây đúng là ý của dòng Trực quan.

**8. L04-5-10:** sửa câu thành "Ô vừa gán lệch ≤ γ lần lệch lớn nhất, theo (2) của tính co; đoạn phủ đủ: cả bảng."

**9. L04-5-11:** thêm vào lời giải "a: thưa nhưng vô hạn lần, vẫn thỏa". Câu hỏi dựng ra để phân biệt hai ý này, lời giải nên nói ra.

**10. Bố cục:** đưa tiêu đề lên đầu trang ở L04-5-05, 11, 12, 14.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L04-5-09: lợi riêng của lịch tự do so với tại chỗ không rút ra được, và dải 0,34 gây hiểu ngược.
- **Hiểu trực quan thuật toán**
  - L04-5-08: không thấy khi nào dừng, không tính được chi phí, không có vòng tính tay.
  - L04-5-04: chặn chính sách không có nguồn.
- **Mạch dẫn dắt**
  - L04-5-08: lệch NT-RL-14 vì vòng rút gọn thiếu bước chạy tay.
  - L04-5-13/14: bài tổng hợp không dùng công cụ của mạch.
- **Trực quan hóa**
  - L04-5-08: hình không chuyển "rẻ hơn" thành số.
  - L04-5-07: hình chưa mang ý "chưa chứng nhận".
  - L04-5-04: chú thích tràn khung.
- **Liên kết ví dụ–toán**
  - L04-5-08: dòng V ← T_πV không có thay số.
  - L04-5-04: chặn 2γε/(1−γ) không có thay số.
  - L04-5-01: 4/3 chưa được gọi tên.
- **Cân bằng trực giác–chứng minh**
  - L04-5-04: một kết quả mới (chặn chính sách) không có trực giác và không có ý tưởng chứng minh.
  - L04-5-03: dòng (1) chỉ được hình gánh.
- **Từ lý thuyết đến thuật toán**
  - L04-5-08: listing không có phép kiểm dừng gắn với Δ*.
  - L04-5-04: dòng trả gắn với một bảo đảm chưa được nêu ở đâu khác.
- **Ràng buộc trình bày** (ghi kèm, đã tính vào các tiêu chí trên):
  - L04-5-05 và L04-5-07 vượt trần 4 ký hiệu nội dòng.
  - L04-5-09 dùng nhãn "Lợi:" ngoài danh sách.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên đều sửa trên trang hiện có, không thêm trang.

Câu hỏi nhắc lại từ hai lần trước, chưa thấy trả lời: theo TB25, biến thể γ = 0,9 (L04-5-12) và biến thể chi phí c = 13 (L04-5-13/14, có tính tay đầy đủ) có được xem là "một cách tham số hóa" của xe đua không? Câu (d) ở góp ý 3 dùng lại đúng biến thể c = 13, không thêm biến thể mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: vấn đề và lý do của cả mạch nay kể lại được từ L04-5-01 ("Lặp chính sách, vòng 2"), L04-5-07 và L04-5-09; còn lợi riêng của lịch tự do (L04-5-09) không rút ra được, nên mục Kể lại chưa trọn. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: lặp giá trị và bất đồng bộ kể lại được trọn, khớp listing và lượt chạy tay; lặp chính sách tổng quát chưa có phép dừng, chi phí và vòng tính tay (L04-5-08), và chặn chính sách ở L04-5-04 không có nguồn. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, chỗ nối L04-5-01 với mạch 4 đã liền; còn lệch NT-RL-14 vì L04-5-08 mất bước chạy tay, và bài tổng hợp chưa dùng công cụ của mạch. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình cột ba chặn mới ở L04-5-06, hình co có chuỗi bất đẳng thức, lưới và bậc thang bất đồng bộ đều mang ý chính; còn L04-5-08 không vẽ chi phí, L04-5-07 không vẽ "chưa chứng nhận", L04-5-04 tràn khung. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: T*, ba dòng co, (b), (c), σ_t và phản ví dụ đều có thay số xe đua; dòng V ← T_πV (L04-5-08) mất phần thay số, chặn 2γε/(1−γ) (L04-5-04) chưa có số, nên ý 3 chưa trọn. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính co, hội tụ lặp giá trị và bất đồng bộ đều có cả trực giác trên ví dụ lẫn ý tưởng chứng minh; chặn chính sách mới ở L04-5-04 thiếu cả hai. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mọi dòng của LẶP-GIÁ-TRỊ gắn với nhìn trước, T* hay chặn (c), và TỔNG-QUÁT-ℓ đã có dòng đổi; còn listing tổng quát không có phép kiểm dừng theo Δ*, và dòng trả π_V dựa vào một bảo đảm chưa nêu ở đâu khác. |
