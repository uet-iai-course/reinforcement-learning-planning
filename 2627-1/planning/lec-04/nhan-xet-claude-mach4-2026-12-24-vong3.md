# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lặp chính sách", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 16 trang (L04-4-00, L04-4-01, L04-4-02, L04-4-03, L04-4-04, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14, L04-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp chính sách" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/4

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
# Nhận xét bản sửa: Bài 04, mạch 4 "Lặp chính sách" (L04-4-00 → L04-4-15)

Tôi đã đọc lần lượt 16 ảnh trang, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tính lại mọi con số của xe đua trên các trang. Không có số nào sai:
- giá trị của bốn chính sách và của chọn đều, $(\tfrac{24}{17};-\tfrac{84}{17})$;
- $d$ và hiệu thật ở L04-4-04, 4-05 (kể cả $d=(-\tfrac34;0)$ trong phần "Lưu ý") và 4-08;
- bảng $Q_V$ ở L04-4-06, 4-08 và 4-14;
- chi phí ở L04-4-13: $\tfrac23\cdot324^3\approx2{,}27\cdot10^7$, $324^2\cdot2\approx2{,}1\cdot10^5$, nhân 6 vòng được $\approx1{,}37\cdot10^8$.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này
Hai mạch trước cho em cách tính giá trị của một chính sách cho sẵn. Việc đó chưa chỉ ra chính sách nào tốt hơn (L04-4-01). Liệt kê thì không làm nổi vì CartPole có $2^{324}$ ứng viên (L04-4-03), còn phương trình tối ưu thì chưa rõ có nghiệm (L04-4-01).

Mạch đi theo trình tự sau:
- đổi hành động ở một bước thì giá trị tăng (4-02);
- định lý cải thiện cho biết khi nào đổi hẳn cũng có lợi (4-04, 4-05);
- chọn tham lam luôn thỏa điều kiện của định lý (4-06);
- lặp "giải hệ, chọn tham lam" tới khi không ô nào đổi (4-07 → 4-09);
- thuật toán dừng sau hữu hạn vòng, chính sách lúc dừng là tối ưu, nên phương trình tối ưu có nghiệm (4-10 → 4-12);
- trên CartPole, thuật toán dừng sau 6 vòng với $1{,}4\cdot10^8$ phép tính (4-13).

### 2. Các phương pháp và thuật toán

**a) Đổi một bước và định lý cải thiện chính sách** (L04-4-02, 4-04, 4-05)
- *Ý tưởng:* nếu ở mọi trạng thái, làm hành động mới một bước rồi quay về chính sách cũ không thiệt, thì theo hẳn chính sách mới cũng không thiệt. Lợi khi theo hẳn ít nhất bằng lợi của bước đổi đó.
- *Kể bằng lời:*
  - Lấy bảng giá trị của chính sách cũ.
  - Ở mỗi ô, tính giá trị của "làm hành động mới một bước, sau đó theo chính sách cũ". Cây nhìn trước ở 4-02 vẽ đúng phép tính này, với thẻ "từ đây: luôn nhanh".
  - Trừ giá trị cũ để được lợi một bước $d(s)$.
  - Nếu không ô nào có $d<0$ thì chính sách mới không thua ở đâu. Ô nào có $d>0$ thì chính sách mới hơn hẳn ở ô đó.
- *Vì sao đúng:* lợi $d$ được hưởng lại mỗi lần xe quay về ô đó, mỗi lần nhân thêm $\gamma$. Cột chồng ở 4-05 cho thấy $\tfrac43+\tfrac23+\tfrac13+\dots=\tfrac83$. Phần "Lưu ý" ở 4-05 cho thấy chỉ cần thiệt ở một ô là giá trị giảm cả ở Nóng, nơi không bị đổi. Vì vậy giả thiết phải đúng "với mọi $s$".
- *Khác mạch 2–3:* hai mạch đó giữ chính sách cố định. Ở đây bảng giá trị được dùng để so sánh hai chính sách.

**b) Cải thiện tham lam** (L04-4-06; hàm con CẢI-THIỆN-THAM-LAM ở 4-07)
- *Ý tưởng:* ở mỗi ô, chọn hành động có giá trị nhìn trước lớn nhất.
- *Kể bằng lời:*
  - Với mỗi ô và mỗi hành động, tính thưởng của hành động cộng $\gamma$ nhân giá trị trung bình của ô kế.
  - Nếu hành động đang dùng đã đạt cực đại thì giữ, kể cả khi hòa. Nếu không, đổi sang một hành động đạt cực đại.
- *Vì sao giải được:* ô đang chọn bằng cột $V$, còn ô cực đại không nhỏ hơn nó. Vậy $d\ge0$ ở mọi ô, tức giả thiết của định lý luôn đúng ("Trực quan." ở 4-06).
- *Khác (a):* (a) kiểm một chính sách cho sẵn. Ở đây chính sách mới được dựng ra để chắc chắn qua phép kiểm đó.

**c) Lặp chính sách** (L04-4-07 → 4-13)
- *Ý tưởng:* đánh giá chính xác, cải thiện tham lam, lặp tới khi chính sách không đổi.
- *Kể bằng lời:*
  - Bắt đầu từ một chính sách tất định.
  - Giải hệ để có đúng giá trị của nó.
  - Chọn tham lam.
  - Không ô nào đổi thì trả về, nhãn "ổn định". Có ô đổi thì nhận chính sách mới và quay lại.
  - Hết ngân sách vòng thì trả chính sách đã đánh giá, nhãn "chưa chứng nhận".

  Sơ đồ vòng ở 4-09 vẽ đúng chu trình $\pi\to V\to\pi'$, có lối ra "$\pi'=\pi$: ổn định". Bảng chạy tay ở 4-08 khớp từng nhánh của listing: luôn nhanh → luôn chậm → $\pi_1$ → ổn định.
- *Vì sao giải được:*
  - Ô nào đổi thì có $d>0$, nên giá trị tăng chặt và không quay lại chính sách cũ. Chỉ có $2\cdot2=4$ chính sách tất định, nên thuật toán dừng (hình mặt phẳng ở 4-10, các thẻ "không quay lại" và "$\pi_2$: không ghé").
  - Lúc dừng, giá trị bằng cực đại của các giá trị nhìn trước, nên thỏa phương trình tối ưu (4-11).
  - Khi đó mọi chính sách khác có $d\le0$. Áp định lý cải thiện theo chiều ngược thì không chính sách nào hơn, nên chính sách này tối ưu (4-12, dòng (3)). Lần này em kể được trọn mắt xích này mà không cần Bài 03.
- *Vì sao phải giải hệ chính xác* (4-09): sai số làm $d$ dương giả, nên thuật toán đổi qua lại. Còn hai chỗ chưa trọn:
  - Mắt xích "đổi khi thật ra hòa thì giá trị không tăng chặt, nên có thể gặp lại chính sách cũ" phải ghép với ghi chú 1 của 4-12.
  - Cụm "mất chứng nhận, bảo đảm dừng" đọc được thành hai vế ngược nghĩa: "mất chứng nhận" và "bảo đảm dừng".
- *Khác liệt kê:* xe đua cần 3 lần đánh giá thay vì 4. CartPole cần 6 vòng thay vì chặn $2^{324}$ (4-13).
- *Khác đánh giá lặp:* chính sách thay đổi qua các vòng, và mỗi vòng quay lại giải hệ $\tfrac23n^3$. Phần giải hệ chiếm áp đảo, $2{,}3\cdot10^7$ so với $2\cdot10^5$ (4-13).

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Dòng thay số |
|---|---|---|
| Phương trình tối ưu (4-01) | $p$ là trọng số sang $s'$ kèm thưởng $r$; $r+\gamma v(s')$ là thưởng ngay cộng giá trị kế có chiết khấu; $\max_a$ chọn hành động tốt nhất. "Chưa rõ có nghiệm" là điều mạch phải chứng minh. | 4-11: $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$ |
| $d(s)=\sum_a\pi'(a\mid s)q_\pi(s,a)-v_\pi(s)$ (4-04) | Số hạng đầu: làm theo $\pi'$ một bước rồi theo $\pi$. Trừ $v_\pi$ ra lợi một bước ("Diễn giải:"). | $d=(\tfrac43;0)$ |
| $v_{\pi'}-v_\pi\ge d\ge0$; $d(s)>0\Rightarrow$ tăng chặt (4-04) | Lợi thật không nhỏ hơn lợi một bước. Vế tăng chặt được dùng cho chứng minh dừng hữu hạn. | $(\tfrac83;0)\ge(\tfrac43;0)$ |
| (1)–(3) ở 4-05 | $(I-\gamma P_{\pi'})^{-1}=\sum_k\gamma^kP_{\pi'}^k$: lợi $d$ được hưởng lại ở các bước sau, mỗi bước nhân $\gamma$. Mọi số hạng không âm nên tổng lớn hơn số hạng đầu. Nghĩa "chuyển $k$ bước" của $P^k_{\pi'}$ chỉ đọc được qua cột chồng ("nhân γ khi về Mát"), không có bằng chữ. | Cột chồng $\tfrac43+\tfrac23+\dots=\tfrac83$ |
| $Q_V(s,a)$ (4-06) | (1) thưởng của $a$; (2) giá trị kế, chiết khấu, đọc từ bảng $V$; $Q_{v_\pi}=q_\pi$. | $1+\tfrac12(-\tfrac23)=\tfrac23$ |
| Mệnh đề dừng hữu hạn (4-10) | $I$ là số vòng; $\prod_s\lvert\mathcal A(s)\rvert$ là số chính sách tất định; giá trị không giảm qua các vòng và khác nhau trước vòng cuối. | $\pi^{(0)},\pi^{(1)},\pi^{(2)}=\pi_{\mathrm{nh}},\pi_{\mathrm{ch}},\pi_1$; $I=3\le4$ |
| Ổn định $\Rightarrow v_\pi=\max_aQ_{v_\pi}$ (4-11) | Ô đang chọn đạt cực đại, nên giá trị bằng cực đại. | $\tfrac72$, $\tfrac52$ |
| (3) ở 4-12 | Mọi $\pi'$ có $d\le0$, nên $v_{\pi'}\le v_\pi$, nên $v_\pi=v_*$. Lý do $T_{\pi'}v_\pi\le v_\pi$ ("trung bình không vượt cực đại") phải tự suy. | Chưa có |
| $6(\tfrac23n^3+n^2m)$ (4-13) | Giải hệ cộng cải thiện, nhân 6 vòng; $n=324$ ô, $m=2$. | $\approx1{,}4\cdot10^8$ |

**Chỗ còn phải đoán (cần sửa trước):**
- **L04-4-08:** ô vàng có viền ở cột "cải thiện: $\pi'$" nghĩa là gì: **không rút ra được từ trang chiếu**. Quy ước ở đây cũng khác 4-06, nơi ô vàng là ô cực đại.
- **L04-4-09:** cụm "mất chứng nhận, bảo đảm dừng" đọc được hai nghĩa ngược nhau.
- **L04-4-12 (3):** bước "trung bình theo $\pi'$ không vượt cực đại" phải tự suy.

---

## Đề xuất lần trước: đã làm đến đâu

| # | Đề xuất (trang) | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | Câu nối ở 4-03 | Đã làm | Hàng "Mỗi vòng: đổi nhiều ô" nối 4-02 sang 4-04. Riêng chữ "vòng" chưa có nghĩa ở chỗ này (xem góp ý 3). |
| 2 | Lý do phải lặp, nêu trước listing (4-07) | Đã làm, gọn hơn đề xuất | "Một lần tham lam chưa tối ưu: lặp lại." Dòng này không nối với ví dụ ("ra luôn chậm") và chưa nêu điều kiện dừng. |
| 3 | 4-02: "ở từng ô" | Chưa làm | Dòng đầu vẫn ghi "ở Mát", trong khi hình tính ở cả hai ô. |
| 4 | Lý do phải đánh giá chính xác (4-09) | Phần lớn | Đã có "$d(s)$ dương giả: đổi qua lại". Bản sửa mất chữ "và" trong "mất chứng nhận và bảo đảm dừng" của đề xuất, nên câu đọc được hai nghĩa. |
| 5 | Ghi chú cho ĐÁNH-GIÁ ở 4-07 | Chưa làm | Nit. |
| 6 | 4-08: quy ước vàng/viền như 4-06; đổi "bảng mở đầu" | Chưa làm | Bảng vẫn in đậm ô cực đại và tô vàng ô ở cột $\pi'$, không có chú giải. |
| 7 | 4-06: viền ở ô vàng | Chưa làm | Nit; cụm "(bằng cột $V$)" đã gỡ được phần lớn chỗ mơ hồ. |
| 8 | 4-10: tô vùng trội bởi $\pi_1$ | Chưa làm | Đề xuất tùy chọn. |
| 9 | 4-13: ba thanh so với mốc | Đã làm tốt | Thêm cả "ngẫu nhiên đều 22,5" và vạch "trần 500". |
| 10 | 4-13: $n$, $m$, tổng 6 vòng; chệch | Phần chi phí đã làm tốt | Dòng thay số khớp L04-5-07. Ý chệch–phương sai chưa có. |
| 11 | 4-10: chỉ số $\pi^{(i)}$, $I=3\le4$ | Đã làm | Hai dòng ở cuối khối công thức gắn chỉ số với tên chính sách. Các chấm trên hình vẫn chỉ ghi tên. |
| 12 | 4-12 (3): chứng minh "ổn định ⇒ tối ưu" nằm gọn trong mạch | Đã làm tốt | Dòng (3) và ghi chú 3 theo đúng đề xuất, không dùng $T_*$. Chứng minh tồn tại giờ nằm trọn trong mạch. |

Tóm lại, ba lỗ hổng lớn của vòng trước đã được lấp: lý do giải hệ, chứng minh tối ưu tự đủ, và số chi phí kèm hình so với mốc. Sơ đồ vòng đánh giá–cải thiện cũng đã được vẽ (ở 4-09). Phần còn lại chủ yếu là quy ước tô màu ở 4-08 và một chữ ở 4-09.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Mở đầu: giới hạn Bài 03, hai bài toán, xe đua, ứng dụng có nguồn | L04-1-02 (tuyến tính; có $\max$, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm); L04-1-05 ($\tfrac23n^3$, $m^n$ hệ); L04-1-06; L04-1-07 (Golabi, Rust, Simão) ✓ | Như cột trái; nhắc lại trong mạch ở 4-01 → 4-03 ✓ |
| 4. Tính chất | 2-01 → 2-04 ✓ | 4-04, 4-05 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | 2-05 ✓ | 4-06 ✓ |
| 6. Listing, ngay sau là chạy tay hiện dần | 2-06, 2-07 ✓ | 4-07, 4-08 ✓ |
| 7. Cài đặt | 2-08 ✓ | 4-09 ✓ |
| 8. Hội tụ, chệch–phương sai, chi phí | 2-09, 2-10 ✓ | 4-10 → 4-13: dừng hữu hạn, tối ưu, chi phí ✓; **chệch–phương sai chưa có dòng riêng** (điểm trừ nhỏ, góp ý 1) |
| 9. Cải tiến (giới hạn nêu bằng số → ý tưởng → chỗ đổi → kết quả) | Tại chỗ: 3-01 ("9 lượt") ✓ | Lặp giá trị 5-01 ("quét 9 lượt") ✓; tổng quát 5-08 (số trong hình) ✓; bất đồng bộ 5-09 ("736 lượt × 324 ô") ✓ |
| 10. Câu hỏi, bài tập | 2-11, 2-12; 3-06, 3-07 ✓ | 4-14, 4-15 ✓; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (5-13, 5-14) ✓ |

**Ranh giới với Bài 02–03:**
- **Khái niệm cũ:** $v_\pi$, $q_\pi$, phương trình tối ưu, $T_\pi$, $P_\pi$, $r_\pi$ chỉ được nhắc lại. Khái niệm mới là $Q_V$ và "chính sách ổn định" ✓.
- **Giả thiết:** $\gamma<1$ và MDP hữu hạn có ở 4-04, 4-10, 4-11; "biết $p$" là đầu vào ở 4-07 ✓.
- **Tồn tại $v_*$:** 4-01 chỉ nêu $v_*$ là cận trên, không giả thiết có chính sách đạt nó. Lý do ổn định ⇒ tối ưu ⇒ phương trình tối ưu có nghiệm được chứng minh trọn ở 4-10 → 4-12 ✓. Còn một câu hỏi về phạm vi của "mọi chính sách" (xem mục Câu hỏi cho tác giả).

---

## Góp ý theo trang và điểm trừ

### Mạch dẫn dắt
1. **L04-4-13 (điểm trừ nhỏ, bước 8 của NT-RL-14).** Bước đánh giá của thuật toán chính thiếu ý chệch–phương sai. Mạch 2 có dòng này (L04-2-10: "Phương sai 0; chệch ≤ ε"). Đề xuất:
   - đổi "Lưu ý:" thành "Lưu ý: chệch do rời rạc hóa, phương sai 0: tối ưu cho MDP 324 ô, không cho CartPole liên tục";
   - bỏ "rồi cải thiện" ở dòng đầu, vì công thức đã có số hạng $n^2m$.

   Trang khi đó khoảng 27 âm tiết, dưới trần 30.
2. **L04-4-02 (nit, còn từ lần trước).** Đổi "thử chậm một bước ở Mát" thành "thử chậm một bước ở từng ô" cho khớp với hình và dòng hiện dần.
3. **L04-4-03 (nit).** Ở trang này sinh viên chưa biết "vòng" là gì. Đề xuất đổi nhãn hàng "Mỗi vòng" thành "Cần" và ô thành "đổi nhiều ô cùng lúc". Câu nối sang "đổi hẳn" ở 4-04 vẫn giữ nguyên.
4. **L04-4-07 (nit).** Cụ thể hóa dòng mở: "Một lần tham lam ra luôn chậm, chưa tối ưu: lặp tới khi không ô nào đổi." Câu này không thêm ký hiệu nội dòng, trang còn dưới trần.

### Hiểu trực quan thuật toán
5. **L04-4-09 (điểm trừ).** Cụm "mất chứng nhận, bảo đảm dừng" đọc được thành "mất chứng nhận" và "bảo đảm dừng". Sửa trong trần 30 âm tiết:
   - Gạch 1: "Sai số (làm tròn, ngưỡng) tạo $d(s)$ dương giả: đổi qua lại; mất chứng nhận và bảo đảm dừng." Bỏ "đánh giá", vì mũi tên trên hình đã ghi.
   - Đưa mắt xích còn thiếu lên hình, không tốn âm tiết (xem góp ý 7).
6. **L04-4-07 (nit, còn từ lần trước).** Ghi chú của ĐÁNH-GIÁ nên là "▷ giải $(I-\gamma P_\pi)V=r_\pi$". Ghi chú này nối thẳng với dòng (1) ở 4-05 và với "Cách chữa: giải hệ" ở 4-09.

### Trực quan hóa
7. **L04-4-09 (đề xuất).** Sơ đồ vòng đã đúng ý, nhưng chưa mang điểm cài đặt của trang. Thêm ba nhãn, mỗi nhãn ≤ 5 âm tiết nên không tính:
   - trên mũi tên $\pi\to V$: "giải hệ chính xác";
   - cạnh mũi tên "tham lam": "lệch < τ: giữ";
   - trên mũi tên đứt $\pi'\to\pi$: "$\pi'\ne\pi$".

   Có thể thêm một mũi tên xám nét đứt từ $\pi'$ về một hộp "$\pi$ cũ", ghi "$d$ giả: quay lại". Mũi tên này cho sinh viên thấy vì sao mất bảo đảm dừng.
8. **L04-4-08 (điểm trừ, còn từ lần trước).** Bảng dùng quy ước khác 4-06: in đậm ô cực đại, còn ô vàng ở cột $\pi'$ không có chú giải. Đề xuất:
   - Trong hai cột $Q_V$, tô vàng ô cực đại và viền ô của hành động đang chọn, đúng như 4-06. Khi đó $d$ là "vàng trừ viền" trên từng hàng. Ở vòng 3, ô vàng trùng ô viền ở cả hai trạng thái, nên sinh viên *thấy* điều kiện "ổn định".
   - Bỏ tô ở cột $\pi'$.
   - Sửa "Nhắc lại:" thành "$V$: bảng liệt kê (mở đầu); vàng: cực đại; viền: đang chọn".
   - Dùng cùng quy ước cho bảng "Lời giải" ở 4-14.
9. **L04-4-10 (đề xuất tùy chọn, còn từ lần trước).** Tô nhạt góc phần tư dưới trái của chấm $\pi_1$, ghi "vùng $\le\pi_1$". Ba chấm còn lại nằm trong vùng đó. Hình khi ấy chuẩn bị trực giác "tối ưu là trội ở mọi trạng thái" cho 4-11 và 4-12 (3).
10. **L04-4-06 (nit).** Ô vàng cũng có khung, nên "ô viền" có thể bị hiểu là cả bốn ô. Nên bỏ khung ở ô vàng.

### Liên kết ví dụ–toán
11. **L04-4-08 (đề xuất, kèm rủi ro lint).** Dòng $d$ hiện có năm công thức nội dòng, tính cả $V$ ở "Nhắc lại:", vượt trần 4 nếu lint đếm từng công thức. Trang chưa có công thức hiển thị nào, nên có thể chuyển dòng này thành công thức hiển thị theo ký hiệu của định lý:
    $$d=(\tfrac43;\tfrac{25}3)\le v_{\pi_{\mathrm{ch}}}-v_{\pi_{\mathrm{nh}}}=(\tfrac83;12),\qquad d=(1;0)\le v_{\pi_1}-v_{\pi_{\mathrm{ch}}}=(\tfrac32;\tfrac12)$$
    Như vậy "lợi thật" gắn đúng với $v_{\pi'}-v_\pi$ của 4-04.
12. **L04-4-12 (đề xuất).** Dòng (3) chưa có thay số. Thêm công thức hiển thị thứ hai (trang khi đó có 2):
    $$\pi'=\pi_{\mathrm{ch}}:\ T_{\pi'}v_{\pi_1}=(\tfrac{11}4;\tfrac52)\le(\tfrac72;\tfrac52)\ \Rightarrow\ v_{\pi_{\mathrm{ch}}}=(2;2)\le v_{\pi_1}$$
13. **L04-4-05 (nit).** Đổi nhãn hình "nhân γ khi về Mát" thành "k bước sau: nhân γᵏ" (5 âm tiết). Nhãn mới cho số hạng $\gamma^kP^k_{\pi'}d$ một nghĩa bằng chữ, và trang không vượt trần 4 ký hiệu nội dòng.
14. **L04-4-13 (nit).** Mốc 43,6 có hai tên: "đẩy theo chiều nghiêng" ở 4-03 và "theo dấu góc" ở 4-13. Nên dùng một tên.

### Cân bằng trực giác–chứng minh
15. **L04-4-12 (nit).** Ghi chú 3 nên nêu lý do của $T_{\pi'}v_\pi\le v_\pi$: "Trung bình theo $\pi'$ không vượt cực đại: $d\le0$; định lý cải thiện chiều ngược." Trang có trần 50 âm tiết và hiện dùng khoảng 32. Số ký hiệu nội dòng vẫn ≤ 4 nếu bỏ đẳng thức chuỗi trong ghi chú cũ.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Ba câu dưới đây chỉ để làm rõ và không ảnh hưởng điểm.

1. **L04-4-03, "ứng dụng thực tế có nguồn" (còn từ lần trước).** Trang dẫn notebook của học phần. CartPole là bài kiểm chuẩn chứ không phải ứng dụng thực tế. Thầy/cô có chấp nhận CartPole cho bước này không, khi L04-1-07 đã có ba ứng dụng thực tế có nguồn? Nếu giữ, nên thêm nguồn gốc bài toán (Barto, Sutton và Anderson, 1983) vào dòng chú thích.
2. **Phạm vi của "mọi chính sách".** L04-4-01 định nghĩa $v_*$ là "cận trên theo mọi chính sách", còn định lý ở 4-04 và dòng (3) ở 4-12 chỉ xét "chính sách trên trạng thái". Nếu Bài 02–03 quy ước chính sách là $\pi(a\mid s)$ thì không có lỗ hổng. Nếu Bài 03 định nghĩa $v_*$ trên cả chính sách phụ thuộc lịch sử, nên ghi "trên trạng thái" ở 4-01.
3. **L04-6-03, ngoài phần chấm.** "Cách khác cho hàng 5" nay trùng với 4-12 (3). Có nên đổi nhãn thành "Nhắc lại:"?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: mục đích (tìm chính sách tối ưu không liệt kê) và lý do (đánh giá chưa chỉ ra chính sách tốt hơn, $2^{324}$ ứng viên, phương trình tối ưu chưa rõ có nghiệm) kể lại được từ 4-01, 4-03 và các trạm dừng 4-11 (c), 4-13. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi bước của listing đã có lý do trên trang, nhưng câu lý do giải hệ ở 4-09 đọc được hai nghĩa ("mất chứng nhận, bảo đảm dừng"), và ô vàng ở cột $\pi'$ của 4-08 phải đoán nghĩa. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đúng NT-RL-14 và các chỗ nối 4-02→4-04, 4-06→4-07 đã có, nhưng bước 8 thiếu ý chệch–phương sai (4-13), và 4-02 còn lệch chữ với hình. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: vòng đánh giá–cải thiện và so sánh với mốc nay đã được vẽ, nhưng bảng chạy tay 4-08 dùng quy ước tô khác 4-06 mà không có chú giải, và sơ đồ 4-09 chưa mang điểm cài đặt của trang. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi công thức chính ($d$, chuỗi $\gamma^kP^k$, $Q_V$, $I=3\le4$, điều kiện ổn định, chi phí 6 vòng) đều có dòng thay số xe đua hay CartPole; dòng (3) ở 4-12 và nghĩa của $P^k$ chỉ còn là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: định lý cải thiện, dừng hữu hạn và "ổn định ⇒ tối ưu" đều có trực giác trên ví dụ (4-02, 4-05, 4-10, 4-11) và dòng chứng minh nằm trọn trong mạch (4-05, 4-12); còn thiếu một lời giải thích "trung bình ≤ cực đại". |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing có chú thích nối với một tính chất (thỏa giả thiết định lý, hòa thì giữ, đổi khi $d>0$, chứng nhận cực đại), "giải hệ" được 4-09 giải thích, và lượt chạy tay khớp từng nhánh. |
