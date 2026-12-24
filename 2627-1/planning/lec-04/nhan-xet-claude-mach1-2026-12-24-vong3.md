# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 04", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 9 trang (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,25).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 04" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/1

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
# Rà soát bản sau chỉnh sửa: Học tăng cường · Bài 04, mạch 1 (Mở đầu), L04-1-01 → L04-1-09

**Tóm tắt.** Trang L04-1-06 đã được sửa gần đủ theo nhận xét trước:
- cạnh của $\pi_1$ được tô tím, ô vàng đã bỏ;
- số $3$ đã có đường tính;
- đầu bảng ghi "liệt kê $2^2$ hệ";
- khung có chỉ số "nh: $\pi_1$", "ch: $\pi_1$";
- kết luận nêu được kết quả đã dùng.

L04-1-02, L04-1-04 và lời giải ở L04-1-08 cũng đã sửa đúng đề xuất. Còn bốn việc chính:
- **L04-1-07** gần như giữ nguyên: bài toán đánh giá vẫn không có ứng dụng, ô của Rust vẫn không nối với nghiệm Bellman, hàng "quy mô" trộn ba đơn vị.
- **L04-1-03** vẫn có 6 mục tiêu, vượt khung 3–5 dòng.
- **L04-1-08** vẫn chỉ viết độ lớn bằng chữ.
- **L04-1-06** bỏ câu "vào $v_{\pi_1}$, ra $v_{\pi_1}$" nên mất cầu nối với "thế vào vế phải, lặp" ở L04-1-05. Bước "so bảng" cũng chưa được đánh dấu trên bảng.

---

## Kể lại như sinh viên

*(Chỉ dựa vào 9 ảnh và chữ trên trang. Sinh viên đã học Bài 01–03.)*

### 1. Ý đồ của phần này

Bài 03 để lại hai phương trình Bellman (L04-1-02).
- Phương trình kỳ vọng tuyến tính, mỗi trạng thái một ẩn. Giải nó như một hệ thì tốn $\tfrac23n^3$ phép tính: số trạng thái gấp 10 thì công gấp 1000 (L04-1-05).
- Phương trình tối ưu có $\max$ nên phi tuyến. Với nó chỉ kiểm được một bảng cho sẵn, và chưa rõ phương trình có nghiệm.

Phần này đặt hai bài toán, với giả thiết biết $p$, MDP hữu hạn, $\gamma<1$: đánh giá một chính sách cho sẵn (tính $v_\pi$) và điều khiển (tìm $\pi_*$). Cách cũ cho điều khiển là liệt kê $m^n$ chính sách: 4 hệ ở xe đua (L04-1-06), $2^{324}$ hệ ở CartPole (L04-1-08). Ba bài toán thật cũng cần nghiệm Bellman (L04-1-07). Mạch dừng ở câu hỏi "phép lặp nào tính $v_\pi$ và tìm $\pi_*$" (L04-1-09). Gợi ý trả lời đã có ở dòng "thế vào vế phải, lặp" (L04-1-05) và ở bìa (L04-1-01). Sơ đồ L04-1-04 cho thấy cả lộ trình: mỗi mũi tên ghi giới hạn đẩy sang khối sau ("giải hệ đắt", "đọc bảng cũ", "chỉ đánh giá", "đánh giá tới hội tụ").

- **Không rút ra được từ trang chiếu (L04-1-07):** vì sao "tham số chi phí" của Rust lại cần nghiệm phương trình Bellman, và cột nào là bài toán đánh giá. Cả ba cột đều là bài toán tìm cách làm.

### 2. Các phương pháp xuất hiện trên trang

**a) Giải hệ để đánh giá (L04-1-02, L04-1-05)**
- Ý tưởng: phương trình của $v_\pi$ tuyến tính, nên viết mỗi trạng thái một phương trình rồi giải cả hệ.
- Các bước bằng lời: ở mỗi trạng thái, giá trị bằng trung bình (theo chính sách, rồi theo xác suất chuyển) của "thưởng cộng chiết khấu nhân giá trị kế". Gom $n$ phương trình rồi khử.
- Vì sao giải được: không có $\max$.
- Giới hạn: bậc ba.
- Kể lại được.

**b) Liệt kê để điều khiển (L04-1-05, L04-1-06, L04-1-08)**
- Ý tưởng: thử mọi cách gán một hành động cho mỗi trạng thái, đánh giá từng cách, rồi so các bảng.
- Các bước theo chuỗi hộp ở L04-1-05: "1 hành động/ô" → "$m^n$ hệ" → "so bảng" → "$\pi_*$ ?".
- Trên xe đua: bảng "liệt kê $2^2$ hệ" có bốn hàng; $\pi_1$ lớn nhất ở cả hai cột.
- Vì sao giải được: cố định hành động thì bỏ được $\max$, mỗi lựa chọn chỉ còn một hệ tuyến tính.
- Khác (a): giải $m^n$ hệ thay vì một.
- Chỗ phải đoán:
  - Hộp "$m^n$ hệ" không nối với hộp "giải" bên trái, nên sinh viên phải tự hiểu là mỗi hệ được giải bằng cách (a).
  - Mũi tên từ $p$ đi vào hộp "1 hành động/ô", trong khi $p$ chỉ cần khi giải từng hệ (L04-1-05).
  - Trên bảng L04-1-06, bước "so bảng" không được đánh dấu: sinh viên phải tự dò thấy $\tfrac72$, $\tfrac52$ là lớn nhất.

**c) Kiểm một ứng viên bằng phép nhìn trước một bước (L04-1-06)**
- Ý tưởng: thế bảng của ứng viên vào vế phải có $\max$. Nếu nhận lại đúng bảng đó thì ứng viên tối ưu.
- Các bước bằng lời:
  - Ở Mát, với từng hành động, tính thưởng cộng một nửa giá trị kế. Giá trị kế lấy từ bảng của $\pi_1$, trung bình theo xác suất chuyển trên đồ thị (đó là số $3$).
  - Lấy giá trị lớn hơn, so với $\tfrac72$.
  - Làm tương tự ở Nóng.
  - Cả hai trạng thái đều khớp, nên $v_{\pi_1}$ là nghiệm phương trình tối ưu và $\pi_1$ tối ưu (Bài 03).
- Vì sao giải được: chỉ cần một phép thế. Nhưng phải có ứng viên trước, đúng với "chỉ kiểm bảng cho sẵn" ở L04-1-02.
- Khác (b): rẻ hơn rất nhiều, nhưng không tự tìm ra ứng viên.
- Chỗ phải đoán (L04-1-06):
  - Trang không ghi hai dòng kiểm chính là "vế phải" của phương trình dưới ở L04-1-02. Sinh viên phải ghép nhờ màu.
  - Trang không đặt hai cách cạnh nhau: liệt kê tốn 4 hệ để ra ứng viên, kiểm tốn một phép thế. Vì thế lý do có cả bảng lẫn dòng kiểm trên cùng một trang phải tự suy ra.

**d) Gợi ý "thế vào vế phải, lặp" (L04-1-05, L04-1-01, L04-1-04, L04-1-09)**
- Ý tưởng: không giải hệ, không liệt kê. Lấy một bảng, thế vào vế phải, được bảng mới, rồi lặp.
- L04-1-04 cho biết sẽ có hai kiểu vế phải: "lặp vế phải" (không có max) và "vế phải có max".
- Bắt đầu từ bảng nào, dừng khi nào: để dành cho mạch 2, hợp lý.

### 3. Các công thức chính

**Phương trình Bellman kỳ vọng (L04-1-02)**
- $v_\pi(s)$ (lục): giá trị cần tính.
- $\sum_a\pi(a\mid s)$ (tím, nền vàng): trung bình theo xác suất chính sách chọn $a$.
- $p(s',r\mid s,a)$: xác suất sang $s'$ và nhận thưởng $r$, biết từ giả thiết.
- $r$ (cam): thưởng ngay.
- $\gamma\,v_\pi(s')$ (lam nhân lục): giá trị kế, đã chiết khấu.
- Kể lại được nhờ dòng chú giải màu.

**Phương trình tối ưu (L04-1-02)**
- Chỉ phần nền vàng đổi: trung bình theo $\pi$ thành $\max_a$.
- $v$ không có chỉ số, khớp với "chưa rõ có nghiệm".
- Kể lại được.

**$\tfrac23n^3$ (L04-1-05) và $\tfrac23\cdot324^3$ (L04-1-08)**
- Số phép tính để giải hệ $n$ ẩn; "n gấp 10: gấp 1000" cho thấy ý nghĩa của mũ 3.
- Có dòng thay số ở L04-1-08. Kể lại được.

**$m^n$ (L04-1-05) và $m^n=2^{324}$ (L04-1-08)**
- Số cách gán hành động, cũng là số hệ phải giải.
- "Vì mỗi ô chọn độc lập" giải thích dạng lũy thừa. Có dòng thay số $2^2$ (L04-1-06) và $2^{324}$.
- Kể lại được. Chữ "ô" ở L04-1-05 phải hiểu là "trạng thái" (tinh chỉnh).

**Hai dòng kiểm trên xe đua (L04-1-06)**
- Mỗi số hạng có dạng thưởng (cam) + $\tfrac12$ (lam, là $\gamma$ ghi trên chip của hình) × giá trị kế (lục).
- Chỉ số ch/nh cho biết hành động; khung kèm "nh: $\pi_1$", "ch: $\pi_1$" cho biết đó là hành động của $\pi_1$.
- $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$: giá trị kế trung bình theo hai cạnh ½. Dò trên đồ thị thấy "nhanh từ Mát" và "chậm từ Nóng" có cùng phân phối, nên dùng chung số $3$.
- $\tfrac72$ trong số hạng "chậm" ở Mát: chậm thì về Mát với xác suất 1.
- $0$ trong số hạng "nhanh" ở Nóng: Quá nhiệt có $v=0$.
- Kể lại được đủ. Dòng "$3=\dots$" đứng riêng dưới bảng, chưa có nhãn cho biết nó đi vào số hạng nào (tinh chỉnh).

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L04-1-06: tô tím cạnh của $\pi_1$, thẻ $\pi_1$, bỏ ô vàng | Đã làm | Tốt: hình và công thức dùng chung một mã màu |
| L04-1-06: đường tính cho số $3$ | Đã làm (dòng riêng) | Tốt. Còn thiếu nhãn nối với số hạng |
| L04-1-06: chú thích khung | Đã làm ("nh: $\pi_1$", "ch: $\pi_1$") | Tốt |
| L04-1-06: "liệt kê: $2^2$ hệ" | Đã làm | Tốt: bảng thành dòng thay số của $m^n$ |
| L04-1-06: kết luận nêu kết quả Bài 03 | Đã làm | Nêu được "nghiệm thì tối ưu". Mất cụm "vào…, ra…" nên cầu nối với "vế phải" yếu đi |
| L04-1-06: chip $\gamma=\tfrac12$ trên hình | Đã làm | Tốt |
| L04-1-06: mô tả hình lệch ảnh | Đã khớp | — |
| L04-1-06: chạy `deck_lint`, tách trang nếu vượt | Không rõ | Ước tính còn khoảng 31 âm tiết, sát trần 30 (xem dưới) |
| L04-1-07: hàng "cần tìm", hàng "đánh giá dùng để", sửa ô Rust | Chưa làm | Chỉ đổi câu dẫn thành "cả ba cần nghiệm phương trình Bellman". Câu này hết mâu thuẫn trực tiếp với Rust, nhưng bài toán 1 vẫn không có ứng dụng |
| L04-1-07: "quy mô" thành "số trạng thái"; đổi chú giải | Chưa làm | — |
| L04-1-07: bỏ dòng nguồn trùng chân thẻ | Chưa làm | — |
| L04-1-07: mô tả hình ghi "Cần tìm", ảnh ghi "bài toán" | Chưa khớp | — |
| L04-1-03: gộp còn 5 dòng | Chưa làm | Vẫn trái NT-RL-13 |
| L04-1-08: $m^n$ trong lời giải | Đã làm | Tốt |
| L04-1-08: biểu đồ cột trục log | Chưa làm | — |
| L04-1-05: bỏ chữ "ô", dùng "cố định hành động" | Chưa làm | — |
| L04-1-02: "một ẩn mỗi trạng thái" | Đã làm | Tốt: $n$ xuất hiện lần đầu ở L04-1-05 cùng định nghĩa |
| L04-1-02: ghi rõ "Bài 03 chỉ kiểm…" | Chưa làm | Tùy chọn |
| L04-1-04: "một bảng giá trị" | Đã làm | Tốt |

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L04-1-05 | L04-1-05, nêu lại ở L04-4-01 | Đúng |
| 2. Ví dụ (xe đua) | L04-1-06: bảng giá trị bốn chính sách | L04-1-06: kiểm $\pi_1$; L04-4-02 | Đúng; xe đua là ví dụ chung |
| 3. Ứng dụng có nguồn | **Không có**: cả ba cột ở L04-1-07 là bài toán tìm cách làm | L04-1-07 (Golabi, Rust, Simão); L04-4-03 (notebook) | **Lệch ở L04-1-07** |
| 4. Tính chất | L04-2-01 → L04-2-04 (điểm bất động, co, phần dư) | L04-4-04, L04-4-05 (định lý cải thiện) | Đúng |
| 5. Ý tưởng + một cập nhật tính tay | L04-2-05 | L04-4-06 | Đúng |
| 6. Listing, hàm con có tên | L04-2-06 (QUÉT-ĐỒNG-BỘ) | L04-4-07 (CẢI-THIỆN-THAM-LAM) | Đúng |
| 7. Chạy tay hiện dần | L04-2-07 | L04-4-08 | Đúng |
| 8. Cài đặt | L04-2-08 | L04-4-09 | Đúng |
| 9. Hội tụ, chệch–phương sai, chi phí | L04-2-09, L04-2-10 (có "phương sai 0; chệch ≤ ε") | L04-4-10 → L04-4-13 | Đúng. Ngoài phạm vi chấm: L04-4-13 không có dòng chệch–phương sai |
| 10. Cải tiến (vòng rút gọn, giới hạn nêu bằng số) | Mạch 3: tại chỗ ("9 lượt", L04-3-01); thứ tự quét (7 so với 9 lượt, L04-3-05) | Mạch 5: lặp giá trị ("9 lượt", L04-5-01); tổng quát (L04-5-08); bất đồng bộ ("736 lượt × 324 ô", L04-5-09) | Đúng. Ngoài phạm vi chấm: L04-5-08 không nêu giới hạn bằng một câu có số |
| Câu hỏi, bài tập | L04-1-08; L04-2-11, L04-2-12; L04-3-06, L04-3-07 | L04-4-14, L04-4-15; L04-5-11, L04-5-12; bài tập tổng hợp có lời giải ở L04-5-13, L04-5-14 | Đúng: bài tổng hợp ở cuối mạch nội dung cuối |

**Khung mở đầu.**
- Thứ tự đúng: bìa (L04-1-01), tiên quyết và quy ước màu (L04-1-02), mục tiêu (L04-1-03), nội dung (L04-1-04), bài toán → ví dụ → ứng dụng → câu hỏi, rồi vấn đề trung tâm (L04-1-09).
- Bìa một dòng, khoảng 15 âm tiết, dưới trần 22.
- 6 mạch, dưới trần 8.
- Riêng L04-1-03 có 6 dòng, vượt khung 3–5.

**Mạch mở đầu so với yêu cầu.**
- Giới hạn của Bài 03:
  - "$n^3$": "hệ n ẩn: ⅔n³" ở L04-1-05, đạt;
  - "phi tuyến": "có max: phi tuyến" ở L04-1-05, đạt;
  - "chỉ kiểm ứng viên cho sẵn": "chỉ kiểm bảng cho sẵn" ở L04-1-02, đạt.
- Hai bài toán khi biết mô hình (L04-1-05): đạt.
- Xe đua (L04-1-06): đạt.
- Ứng dụng có nguồn (L04-1-07): đạt cho bài toán 2, thiếu cho bài toán 1.

**Ranh giới với Bài 02–03.**
- L04-1-02 chỉ "Nhắc lại", không định nghĩa lại khái niệm nào.
- Giả thiết đúng như ghi chú: MDP hữu hạn, biết $p$, $\gamma<1$.
- Không bước nào giả thiết trước $v_*$ tồn tại:
  - phương trình tối ưu viết bằng $v$, không phải $v_*$;
  - "chưa rõ có nghiệm" (L04-1-02), "chưa rõ tồn tại" và hộp $\pi_*$ viền đứt có dấu "?" (L04-1-05);
  - kết luận ở L04-1-06 là chứng nhận đủ trên một ứng viên, không khẳng định tồn tại chung.
- Sự tồn tại được chứng minh ở L04-4-11 (c), L04-4-12 (3) và dùng lại ở L04-5-06 (a). Đạt.

---

## Nhận xét và đề xuất theo trang (ưu tiên giảm dần)

### L04-1-07: Ứng dụng

**Vấn đề:**
1. Bài toán 1 không có ứng dụng (lệch bước 3). Câu dẫn mới "cả ba cần nghiệm phương trình Bellman" gộp hai bài toán làm một, nên vẫn không chỉ ra cột nào là đánh giá.
2. Ô "tham số chi phí" của Rust không cho thấy vì sao việc ước lượng tham số cần nghiệm Bellman. Đây là chỗ không rút ra được.
3. Hàng "quy mô" trộn dặm, "từng động cơ" và tài xế, nên không đọc được như $n$ của $\tfrac23n^3$ ở trang trước.
4. Chú giải "viền: nghiệm Bellman" dễ hiểu sai: quy hoạch tuyến tính của Golabi cũng cho nghiệm phương trình tối ưu.
5. Thuật ngữ "điểm bất động" mới được định nghĩa ở L04-2-01.
6. Số âm tiết ước tính 33–35: câu dẫn khoảng 17, nhãn "Mặt đường Arizona" 6, dòng nguồn khoảng 12. Trang có hình nên vượt trần 30.
7. Mô tả hình ghi "Cần tìm", ảnh ghi "bài toán".

**Đề xuất (không thêm trang):**
- Bỏ dòng nguồn cuối trang, vì chân mỗi thẻ đã ghi tác giả và năm. Trang về khoảng 23 âm tiết, đủ chỗ cho hai sửa đổi dưới.
- Đổi ô Rust thành "tham số chi phí: mỗi lần thử, giải phương trình tối ưu". Hàng "cách giải" ghi theo nguồn. Theo trí nhớ của người chấm, Rust (1987) dùng phép lặp co rồi chuyển sang Newton–Kantorovich; tác giả cần kiểm lại. Nếu đúng, có thể ghi "lặp vế phải" thay "điểm bất động Bellman". Khi đó thẻ Rust nối thẳng với dòng "thế vào vế phải, lặp" ở L04-1-05 và bỏ được thuật ngữ chưa định nghĩa.
- Thêm vào đầu mỗi thẻ một chip vai trò, cùng kiểu thẻ "bài toán/thuật toán/cải tiến" ở L04-1-04: "bài toán 2", hoặc "bài toán 1 + 2" cho thẻ có bước đánh giá một chính sách cho sẵn theo nguồn. Nếu không nguồn nào có bước đó, xem mục Câu hỏi cho tác giả.
- Đổi hàng "quy mô" thành "số trạng thái", lấy số từ bài báo. Nếu bài báo không cho, bỏ hàng này.
- Đổi chú giải thành "viền: lặp vế phải; vàng: bảng quá lớn, xấp xỉ".

### L04-1-03: Mục tiêu học tập

**Vấn đề:** 6 dòng, vượt khung 3–5 dòng (NT-RL-13).

**Đề xuất (5 dòng):**
1. Giải thích tính co của toán tử Bellman.
2. Thực hiện đánh giá lặp và tại chỗ.
3. Giải thích định lý cải thiện chính sách.
4. Thực hiện lặp chính sách; chứng minh ổn định thì tối ưu.
5. Thực hiện lặp giá trị; so chi phí, hội tụ với lặp chính sách.

### L04-1-06: Ví dụ xe đua

**Đã tốt:** đồ thị và công thức dùng chung mã tím; số $3$ có đường tính; bảng nối với $m^n$.

**Vấn đề:**
1. Trang mất chữ "vế phải". Câu cũ "vào $v_{\pi_1}$, ra $v_{\pi_1}$" đã bị bỏ, nên hai dòng kiểm không còn được gọi là phép "thế vào vế phải" mà L04-1-05 và L04-1-04 hứa hẹn.
2. Bước "so bảng" (hộp thứ ba ở L04-1-05) không được đánh dấu trên bảng.
3. Dòng "$3=\dots$" đứng riêng dưới bảng, trông như một phần của bảng.
4. Số âm tiết ước tính khoảng 31: ô bảng khoảng 12, đầu bảng 4, kết luận khoảng 14, cộng một công thức nội dòng. Trần trang có hình là 30.
5. Nếu tính cả ký hiệu trong bảng ($\pi_1$, $\pi_2$, $v(\mathrm M)$, $v(\mathrm N)$, $2^2$) thì trang vượt trần 4 ký hiệu nội dòng. Cần chạy `deck_lint` để chắc.

**Đề xuất:**
- **Kết luận:** viết "Kết luận: vế phải trả lại đúng $v_{\pi_1}$, nên $\pi_1$ tối ưu (Bài 03)." Câu này khôi phục cầu nối với L04-1-05, nêu đúng kết quả đã dùng, và bớt khoảng 2 âm tiết.
- **Số 3:** bỏ dòng "$3=\dots$" riêng. Thay bằng ngoặc dưới chữ $3$ đầu tiên trong dòng M, ghi $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$. Ngoặc nằm trong công thức hiển thị sẵn có, nên bớt một công thức nội dòng và sinh viên thấy ngay số $3$ đi vào đâu. Dòng N dùng lại cùng số $3$.
- **So bảng:** tô đậm $\tfrac72$ và $\tfrac52$ ở hàng $\pi_1$. Đặt thẻ nhỏ "so bảng" (2 âm tiết, không tính) cạnh hai ô đó. Trên trang khi đó đủ cả chuỗi liệt kê: liệt kê $2^2$ hệ → so bảng → $\pi_1$ → kiểm bằng vế phải.

### L04-1-08: Câu hỏi CartPole

**Vấn đề:** độ lớn $10^{105}$ vẫn chỉ viết bằng chữ, nên sinh viên không cảm được "bùng nổ".

**Đề xuất:** thay dòng "Một hệ …" bằng biểu đồ cột ngang, trục log, tiêu đề trục "số phép tính". Mỗi nhãn ≤ 5 âm tiết để giữ trần 30 của trang có hình. Ba cột và một vạch:
- "xe đua, liệt kê": $4\times\tfrac23\cdot2^3\approx21$;
- "CartPole, 1 hệ": $2{,}3\cdot10^7$;
- "CartPole, liệt kê": $10^{105}$, tô cam;
- vạch đứt "máy $10^9$ phép/giây, một năm $\approx3\cdot10^{16}$".

### L04-1-05: Hai bài toán

**Vấn đề:**
1. "1 hành động/ô", "m hành động/ô": chữ "ô" lệch với "n trạng thái" ngay bên trái.
2. Mũi tên từ $p$ đi vào hộp "1 hành động/ô", trong khi $p$ chỉ dùng khi giải từng hệ.
3. Không thấy liệt kê là "gọi đánh giá $m^n$ lần". Đây chính là lý do bài toán 1 đứng trước bài toán 2, và lặp chính sách sau này gọi ĐÁNH-GIÁ.

**Đề xuất:**
- Đổi hộp đầu chuỗi thành "cố định hành động". Nhãn dưới hộp Điều khiển ghi "m hành động/trạng thái".
- Vẽ một mũi tên đứt từ hộp "giải" bên trái sang hộp "$m^n$ hệ", ghi "$m^n$ lần". Cho mũi tên của $p$ chỉ đi vào hộp "giải".
- Để bù âm tiết, rút "có giá trị lớn nhất ở mọi trạng thái" thành "lớn nhất ở mọi trạng thái".

### L04-1-02, L04-1-04, L04-1-01, L04-1-09 (tinh chỉnh)

- **L04-1-02:** "Trên:" và "Dưới:" dùng như nhãn nhưng không có trong danh sách nhãn được phép. Có thể viết "Phương trình trên tuyến tính…", hoặc đặt thẻ nhỏ ngay bên phải mỗi phương trình.
- **L04-1-04 và L04-1-01:** lặp chính sách ở L04-4-07 vẫn giải hệ, nên "thay cho giải hệ" (bìa) và nhãn "đánh giá tới hội tụ" (mũi tên 4 → 5) hơi lệch với listing. Nhãn mũi tên có thể đổi thành "giải hệ mỗi vòng" cho khớp L04-6-04. Không bắt buộc.
- **L04-1-09:** đạt.

---

## Điểm trừ (trang · tiêu chí · cách sửa)

1. **L04-1-07 · Mạch dẫn dắt (lệch trình tự, bước 3 của bài toán 1).** Bài toán đánh giá không có ứng dụng có nguồn. Sửa: chip "bài toán 1/2" trên từng thẻ, kèm một nguồn có bước đánh giá chính sách cho sẵn.
2. **L04-1-03 · Mạch dẫn dắt (khung mở đầu, NT-RL-13).** 6 mục tiêu. Sửa: gộp thành 5 dòng như trên.
3. **L04-1-07 · Ý đồ của mạch.** "Tham số chi phí" không nối với nghiệm Bellman; hàng "quy mô" không đọc được như $n$; chú giải "nghiệm Bellman" dễ hiểu sai. Sửa: ô Rust ghi "mỗi lần thử, giải phương trình tối ưu"; hàng "số trạng thái" (hoặc bỏ hàng); chú giải "lặp vế phải"; bỏ dòng nguồn trùng.
4. **L04-1-08 · Trực quan hóa.** Sự bùng nổ chỉ viết bằng chữ. Sửa: biểu đồ cột trục log thay dòng thứ hai.
5. **L04-1-06 · Từ lý thuyết đến thuật toán.** Hai dòng kiểm không được gọi là "vế phải", nên mất cầu nối với "thế vào vế phải, lặp". Sửa: "Kết luận: vế phải trả lại đúng $v_{\pi_1}$, nên $\pi_1$ tối ưu (Bài 03)."
6. **L04-1-05 và L04-1-06 · Hiểu trực quan thuật toán (nhỏ).** Ba chỗ: "ô" lẫn với "trạng thái"; mũi tên $p$ vào nhầm hộp; không thấy liệt kê là gọi đánh giá $m^n$ lần, và bước "so bảng" không được đánh dấu. Sửa: "cố định hành động", mũi tên "$m^n$ lần", tô đậm hàng $\pi_1$ kèm thẻ "so bảng".
7. **L04-1-06 và L04-1-07 · Trực quan hóa (mật độ).** Ước tính khoảng 31 và 33–35 âm tiết, trần 30. Sửa: ngoặc dưới số $3$ và kết luận ngắn (L04-1-06); bỏ dòng nguồn trùng (L04-1-07). Chạy `deck_lint`.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn năm điều cần tác giả xác nhận:
- **L04-1-07, ứng dụng cho bài toán 1.** Trong Golabi (1982), Rust (1987), Simão (2009), nguồn nào có bước đánh giá một chính sách cho sẵn (vd. so chi phí chính sách cũ và mới; hay vòng đánh giá xấp xỉ của Simão)? Nếu không nguồn nào có, tác giả muốn thay một thẻ bằng ứng dụng đánh giá có nguồn khác (không thêm trang), hay ghi rõ trên trang rằng đánh giá là bước con của cách giải?
- **L04-1-07, Rust.** Cách giải trong bài báo có đúng là phép lặp co rồi Newton–Kantorovich không? Mỗi mô hình có bao nhiêu trạng thái?
- **L04-1-06 và L04-4-11, L04-4-12.** Kết luận ở L04-1-06 dẫn "(Bài 03)" cho kết quả "nghiệm phương trình tối ưu thì tối ưu". L04-4-11 (b) và L04-4-12 (3) lại chứng minh kết quả này như một định lý mới.
  - Nếu Bài 03 đã có kết quả này, nên ghi "Nhắc lại" ở L04-4-11.
  - Nếu chưa có, L04-1-06 đang dùng một kết quả chưa được chứng minh.
- **L04-1-08 và L04-4-03.** CartPole 324 ô có trong Bài 03, hay chỉ có trong notebook Bài 04? Hai trang đang ghi khác nhau.
- **L04-1-07, mô tả hình.** Mô tả ghi "Cần tìm", ảnh ghi "bài toán". Bản nào là ý định cuối?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (giữa 8 và 9): giới hạn của Bài 03, hai bài toán, cái giá của liệt kê và câu hỏi trung tâm đều kể lại được từ trang, nhưng ở L04-1-07 không rút ra được vì sao bài toán của Rust cần nghiệm Bellman và đâu là ứng dụng của bài toán đánh giá. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (giữa 8 và 9): giải hệ, liệt kê và phép kiểm bằng nhìn trước đều kể được từng bước, nhưng ở L04-1-05 không thấy liệt kê là gọi đánh giá $m^n$ lần, và ở L04-1-06 bước "so bảng" phải tự dò. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự khung mở đầu đúng và mỗi trang đẩy câu hỏi thêm một bước, nhưng còn lệch trình tự (L04-1-07 thiếu ứng dụng cho bài toán 1) và L04-1-03 có 6 mục tiêu. |
| Trực quan hóa | 8,5 | Mốc 8 (giữa 8 và 9): sơ đồ L04-1-04, chuỗi hộp L04-1-05 và đồ thị tô tím L04-1-06 mang ý chính, nhưng sự bùng nổ ở L04-1-08 vẫn chỉ viết bằng chữ và hai trang hình sát hoặc vượt trần âm tiết. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng của hai phương trình, của $\tfrac23n^3$, $m^n$ và của hai dòng kiểm đều kể lại được kèm dòng thay số ($2^2$, $2^{324}$, $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$); chỉ còn tinh chỉnh chữ "ô" và vị trí dòng $3$. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: chi phí bậc ba có trực giác "gấp 10 thì gấp 1000", $m^n$ có lý do "chọn độc lập", "$\pi_1$ tối ưu" có dòng kiểm trên ví dụ và nêu kết quả đã dùng; chỉ còn câu hỏi về chỗ đặt kết quả của Bài 03. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (giữa 8 và 9): "thế vào vế phải, lặp" ở L04-1-05 và "lặp vế phải" ở L04-1-04 đã nêu hướng, nhưng L04-1-06 không còn gọi hai dòng kiểm là phép thế vào vế phải, nên sinh viên phải tự ghép. |
