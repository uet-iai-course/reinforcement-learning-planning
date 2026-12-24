# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 9 trang (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/6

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo góp ý: Bài 04, mạch 6 "Tổng kết"

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên chín trang L04-6-00 … L04-6-08, cùng những gì đã học ở các mạch trước.)*

### 1. Ý đồ của phần này

Bài này hỏi một câu: khi biết hàm động lực $p$, có phép lặp nào thay được việc giải hệ $n^3$ để tính $v_\pi$, và tìm được chính sách tối ưu mà không phải liệt kê mọi chính sách. Phần tổng kết đặt lại câu hỏi ở mở đầu bài cạnh sơ đồ năm khối (L04-6-01). Sau đó nó trả lời theo từng phương pháp, kèm điều kiện (L04-6-02), gom năm kết quả toán học (L04-6-03), xếp sáu phương pháp vào một bảng gồm quy tắc, dữ liệu, bảo đảm và giới hạn (L04-6-04, L04-6-05), rồi kết bằng câu hỏi tự kiểm tra, bài tập và tài liệu. Mạch đi từ câu hỏi, qua chuỗi phương pháp mà mỗi giới hạn mở ra phương pháp kế tiếp, tới giới hạn chung: mọi phương pháp đều phải đọc $p$.

### 2. Từng phương pháp

**Đánh giá chính sách lặp**
- **Ý tưởng:** thay vì giải hệ, lấy một bảng bất kỳ rồi lặp lại "lượt đánh giá" cho tới khi bảng gần như đứng yên.
- **Cách chạy:** bắt đầu từ một bảng. Mỗi lượt tính một bảng mới từ bảng cũ, giữ hai bảng riêng. Đo phần dư, tức hai bảng lệch nhau nhiều nhất bao nhiêu. Phần dư dưới ngưỡng thì dừng.
- **Vì sao giải được:** mỗi lượt kéo hai bảng bất kỳ lại gần nhau theo hệ số $\gamma$ (L04-6-03, hàng 1). Phần dư đo được lại chặn được sai số tới $v_\pi$ (hàng 2).
- **Khác cách trước:** không giải hệ $n^3$. Sơ đồ L04-6-01 đặt giới hạn "giải hệ $n^3$" trên mũi tên 1 → 2.
- **Chỗ thiếu:** một lượt tốn bao nhiêu thì *không rút ra được từ trang chiếu* (L04-6-01, L04-6-04). Vì vậy không so được "rẻ hơn giải hệ" ở mức nào. Cũng không rút ra được lượt đánh giá làm gì với một ô (thưởng một bước cộng $\gamma$ lần trung bình giá trị kế): sinh viên phải nhớ lại $T_\pi$ từ mạch 2.

**Cập nhật tại chỗ**
- **Ý tưởng:** dùng một bảng duy nhất và ghi đè từng ô theo một thứ tự quét.
- **Cách chạy:** đi qua các trạng thái theo thứ tự. Mỗi ô được tính lại từ bảng hiện thời, kể cả những ô vừa ghi trong cùng lượt.
- **Vì sao giải được:** trang ghi "cùng $v_\pi$, cùng hệ số co" (L04-6-04).
- **Khác cách trước:** cách trước bị giới hạn "đọc giá trị cũ".
- **Chỗ thiếu:** đổi như vậy được lợi gì (đỡ một bảng, có thể ít lượt hơn tùy thứ tự quét) thì *không rút ra được từ trang chiếu* (L04-6-04). Trang chỉ nói bảo đảm giữ nguyên, không nói được gì thêm.

**Lặp chính sách**
- **Ý tưởng:** đánh giá chính sách hiện có, đổi sang hành động tham lam, lặp lại tới khi chính sách không đổi nữa.
- **Cách chạy:** đánh giá chính xác chính sách hiện có. Ở mỗi trạng thái chọn hành động tốt nhất theo bảng vừa tính, hòa thì giữ hành động cũ. Chính sách không đổi ("ổn định") thì dừng.
- **Vì sao giải được:** lợi một bước không vượt lợi thật, nên mỗi lần đổi chính sách chỉ làm giá trị tăng (hàng 3). Chính sách ổn định thì tối ưu (hàng 4).
- **Khác cách trước:** tìm được $\pi$ mà không liệt kê.
- **Chỗ thiếu:**
  - "Tham lam" xét theo đại lượng nào thì *không rút ra được từ trang chiếu* (L04-6-04 chỉ ghi "đánh giá, rồi tham lam").
  - Vì sao "hữu hạn vòng" (L04-6-02) thì *không rút ra được từ trang chiếu*: L04-6-03 không có hàng nào cho kết quả dừng hữu hạn.
  - Đánh giá chính xác nghĩa là mỗi vòng vẫn giải hệ $n^3$. Điều này *không rút ra được* từ L04-6-01. Mũi tên cong "bước đánh giá" đi từ khối đánh giá **lặp** sang khối 4, nên dễ đọc thành "lặp chính sách dùng đánh giá lặp".

**Lặp giá trị**
- **Ý tưởng:** mỗi lượt lấy cực đại của giá trị nhìn trước thay cho kỳ vọng theo $\pi$.
- **Cách chạy:** với mỗi ô, tính giá trị nhìn trước của từng hành động theo bảng hiện thời rồi lấy cực đại. Đo phần dư, dưới ngưỡng thì dừng.
- **Vì sao giải được:** lượt cực đại cũng co hai bảng (hàng 5). Điểm bất động là $v_*$, lấy từ hàng 4 và dòng (5).
- **Khác cách trước:** không đánh giá tới hội tụ.
- **Chỗ thiếu:** giới hạn ghi "một lượt đánh giá" (L04-6-05) không cho thấy vì sao điều đó là một *giới hạn*. Câu "chính sách trích chưa chứng nhận" (L04-6-02) dùng chữ "trích", mạch 5 chưa dùng chữ này. Phải đoán nó là chính sách tham lam theo bảng.

**Lặp chính sách tổng quát**
- **Ý tưởng:** sau mỗi lần cải thiện tham lam, chạy $\ell$ lượt đánh giá.
- **Cách chạy:** cải thiện tham lam, chạy $\ell$ lượt $T_\pi$, lặp lại.
- **Vì sao giải được:** "$\ell=1$, $\ell\to\infty$: đã chứng minh".
- **Chỗ thiếu:** việc $\ell=1$ chính là lặp giá trị và $\ell\to\infty$ chính là lặp chính sách thì *không rút ra được từ trang chiếu* (L04-6-05), sinh viên phải tự suy ra. Trường hợp $\ell$ ở giữa có được bảo đảm hay không thì trang không nói.

**Quy hoạch động bất đồng bộ**
- **Ý tưởng:** mỗi bước chỉ cập nhật một trạng thái do lịch chọn.
- **Cách chạy:** lịch chọn một trạng thái, áp lượt cho riêng ô đó, các ô khác giữ nguyên.
- **Vì sao giải được:** "vô hạn lần: hội tụ".
- **Khác cách trước:** bỏ giới hạn "quét mọi trạng thái" của lặp chính sách tổng quát.
- **Chỗ thiếu:** vì sao chỉ cần "vô hạn lần" thì *không rút ra được từ trang chiếu*: L04-6-03 không có hàng nào cho kết quả này.

### 3. Từng công thức chính

**$\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ (L04-6-03, hàng 1)**
- $U$, $V$ là hai bảng bất kỳ ("hai bảng").
- $\lVert\cdot\rVert_\infty$ là chỗ lệch lớn nhất (tiêu đề cột ghi rõ).
- $T_\pi$ là "lượt đánh giá".
- Ý nghĩa: sau một lượt, độ lệch lớn nhất giữa hai bảng nhỏ đi ít nhất $\gamma$ lần.
- Kể lại được. Riêng lý do co (trung bình có trọng số không làm lệch tăng) *không rút ra được từ trang chiếu*.

**$\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$ (hàng 2)**
- Vế trái là sai số thật, không đo được.
- Tử số là phần dư: một lượt làm bảng đổi bao nhiêu, đo được.
- $1/(1-\gamma)$ là hệ số phóng đại.
- Kết luận: phần dư nhỏ thì bảng gần nghiệm. Kể lại được.

**$v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$ (hàng 3)**
- $T_{\pi'}v_\pi-v_\pi$ là lợi khi đi theo $\pi'$ một bước rồi theo $\pi$ ("lợi một bước").
- $v_{\pi'}-v_\pi$ là "lợi thật".
- Kể lại được nhờ nhãn hàng.

**$v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$ (hàng 4)**
- $T_*$ là "lượt cực đại".
- Đẳng thức có nghĩa là lượt cực đại không đổi bảng, tức chính sách "ổn định".
- Kể lại được.

**Dòng (3) của ý tưởng chứng minh**
- $v_{\pi'}-v_\pi=\sum_k\gamma^kP_{\pi'}^k(T_{\pi'}v_\pi-v_\pi)$.
- $P_{\pi'}^k$ và tổng theo $k$ đo gì (lợi một bước cộng dồn dọc đường đi theo $\pi'$, chiết khấu) thì *không rút ra được từ trang chiếu* (L04-6-03). Ký hiệu $P_{\pi'}$ không được nhắc lại trên trang.

**Dòng (4)**
- Chính sách ổn định làm mọi lợi một bước $\le0$, nên qua (3) mọi $\pi'$ có $v_{\pi'}\le v_\pi$.
- Kể lại được nếu nhớ ma trận chuyển không âm. Điều này *không có trên trang*.
- Lập luận này khác đường chứng minh ở L04-4-12, vốn dùng định lý chứng nhận của Bài 03. Sinh viên sẽ hỏi hai đường có phải một không.

**Dòng (5): $U=T_*U\Rightarrow U=v_*$**
- Vì sao suy ra được (hai điểm bất động của một phép co thì trùng nhau) *không rút ra được từ trang chiếu* (L04-6-03).

**Ngưỡng $(1-\gamma)\varepsilon$ (L04-6-02) và chặn $\eta/(1-\gamma)$ (L04-6-04, L04-6-05)**
- Đây là cùng một kết quả viết theo hai cách tham số hóa.
- Sinh viên phải tự đổi qua lại giữa hai cách. Kể lại được nhưng mất công.

**Tóm tắt những chỗ cần sửa trước:**
- L04-6-03: thiếu kết quả dừng hữu hạn; thiếu lời cho $P_{\pi'}^k$; thiếu lý do của (5); thứ tự (3)(5)(4) gây hiểu nhầm.
- L04-6-04: lợi ích của cập nhật tại chỗ; "tham lam" theo đại lượng nào.
- L04-6-05: $\ell=1$ là lặp giá trị, $\ell\to\infty$ là lặp chính sách; vì sao "một lượt đánh giá" là giới hạn.
- L04-6-01: mũi tên "bước đánh giá" gây hiểu nhầm.

## Kiểm trình tự NT-RL-14 của cả bài (hai bài toán)

| Bước | Bài toán 1: đánh giá chính sách | Bài toán 2: tìm chính sách tối ưu |
|---|---|---|
| Giới hạn Bài 03 | L04-1-02: giải hệ $\tfrac23n^3$; phương trình tối ưu có max, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm ✓ | như cột trái ✓ |
| 1. Bài toán | L04-1-05 ✓ | L04-1-05, L04-4-01 ✓ |
| 2. Ví dụ (xe đua) | L04-1-06 ✓ | L04-1-06, L04-4-02 ✓ |
| 3. Ứng dụng có nguồn | L04-1-07 (Golabi 1982, Rust 1987, Simão 2009) ✓ | L04-4-03: nguồn là notebook của học phần, không phải ứng dụng thực tế; L04-1-07 bù được ✓ |
| 4. Tính chất | L04-2-01 → L04-2-04 (điểm bất động, co, phần dư) ✓ | L04-4-04, L04-4-05 (định lý cải thiện) ✓ |
| 5. Ý tưởng + một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| 6. "Thuật toán." có hàm con | L04-2-06 (QUÉT-ĐỒNG-BỘ) ✓ | L04-4-07 (CẢI-THIỆN-THAM-LAM) ✓ |
| 7. Chạy tay hiện dần | L04-2-07 ✓ | L04-4-08 ✓ |
| 8. Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ |
| 9. Hội tụ, chi phí | L04-2-09, L04-2-10 ✓ | L04-4-10 → L04-4-13 ✓; tồn tại $v_*$ chứng minh qua chính sách ổn định (L04-4-11c), không giả thiết trước ✓ |
| 10. Cải tiến (vòng rút gọn) | Mạch 3, tại chỗ và thứ tự quét: giới hạn có số (L04-3-01), listing, chạy tay, kết quả ✓ | Mạch 5: lặp giá trị (giới hạn "9 lượt" ở L04-5-01) ✓; bất đồng bộ (giới hạn "736 lượt × 324 ô" ở L04-5-09) ✓; **lặp chính sách tổng quát (L04-5-08): giới hạn của thuật toán trước không nêu thành câu có số, không có dòng đổi được tô** ⚠ |
| Câu hỏi / bài tập | L04-2-11, L04-2-12; L04-3-06, L04-3-07 ✓ | L04-4-14, L04-4-15; L04-5-11, L04-5-12; bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối (L04-5-13, L04-5-14) ✓ |

Cả bài có 70 trang (9 + 13 + 8 + 16 + 15 + 9), còn dưới trần 72. Có 6 mạch.

**Chỗ lệch trình tự, tính là điểm trừ của "Mạch dẫn dắt":**
1. **L04-6-03, tồn tại $v_*$ không giả thiết trước.** Ý tưởng chứng minh xếp dòng (5) "$U=T_*U\Rightarrow U=v_*$" ở hàng đầu, trước dòng (4) là dòng dựng ra điểm bất động từ chính sách ổn định. Đọc từ trên xuống, sinh viên gặp "$v_*$ là điểm bất động" trước khi điểm bất động ấy được chứng minh tồn tại. Thứ tự này trái với ranh giới đã đặt.
2. **L04-6-01 so với L04-1-04.** Sơ đồ neo ở tổng kết bỏ thẻ vai trò "bài toán / thuật toán chính / cải tiến" mà sơ đồ mở đầu có. Nhãn giới hạn cũng đổi chữ ("giải hệ đắt" thành "giải hệ $n^3$", "đọc bảng cũ" thành "đọc giá trị cũ", "chỉ đánh giá" thành "tìm $\pi$: liệt kê"). Chuỗi bài toán → thuật toán chính → cải tiến (TB32) vì thế không còn đọc được trực tiếp từ hình.
3. **L04-6-01, mũi tên cong "bước đánh giá".** Mũi tên đi từ khối 2 (đánh giá *lặp*) sang khối 4. Trong khi đó listing L04-4-07 ghi "giải hệ: $V=v_\pi$", và L04-4-09 ghi "đánh giá có ngưỡng: mất chứng nhận và bảo đảm dừng".
4. **L04-6-08, "Bài 05 ước lượng $v_\pi$…".** Dòng này nêu số hiệu bài sau, trái quyết định đã chốt. Chỉ được nêu giới hạn của công cụ vừa học.
5. **L04-5-08** (ngoài mạch 6, ghi để tác giả biết, không tính vào điểm mạch 6). Vòng rút gọn của lặp chính sách tổng quát thiếu câu giới hạn có số và thiếu dòng đổi.

## Nhận xét từng trang và đề xuất

**L04-6-00. Trang tiêu đề.** Đúng NT-RL-18, có năm cụm từ khóa. Không góp ý.

**L04-6-01. Vấn đề trung tâm và sơ đồ neo.** Đây là trang mạnh nhất của mạch: một hình gom bảo đảm (viền liền) và giới hạn (nét đứt) theo đúng chuỗi.

Đề xuất sửa hình, không thêm chữ:
- Thêm lại hàng thẻ vai trò trên các khối, như L04-1-04: khối 1 "bài toán", khối 2 và 4 "thuật toán chính", khối 3 và 5 "cải tiến". Hai thuật toán chính tô viền đậm, hai cải tiến viền mảnh.
- Đổi nhãn mũi tên cong thành "đánh giá chính xác". Nối thêm một nét đứt mảnh từ hộp giới hạn "giải hệ $n^3$" sang khối 4, để thấy lặp chính sách vẫn trả chi phí này mỗi vòng.
- Thống nhất chữ của bốn nhãn giới hạn với L04-1-04 và với cột "Giới hạn" ở L04-6-04 và L04-6-05 (cùng một chữ "đọc bảng cũ" ở cả ba nơi).
- Trong khối 5, nối ba thẻ nhỏ bằng hai mũi tên dọc: lặp giá trị → tổng quát → bất đồng bộ. Mỗi mũi tên mang một thẻ nét đứt cực ngắn ("$\ell$ cố định", "quét mọi ô"), để chuỗi giới hạn bên trong khối 5 cũng đọc được từ hình.

**L04-6-02. Trả lời câu hỏi trung tâm.** Câu trả lời định tính, có giả thiết chung, có điều kiện riêng cho lặp chính sách (đánh giá chính xác, giữ khi hòa), cho lặp giá trị (ngưỡng) và cho bất đồng bộ (vô hạn lần). Không dùng số của ví dụ. Còn ba thiếu sót:
- Câu hỏi có hai vế (tính giá trị; tìm chính sách tối ưu), nhưng bốn dòng không cho biết dòng nào trả lời vế nào.
- Không khép lại hai giới hạn Bài 03 nêu ở mở đầu. Trang không nói "đánh giá lặp, lặp giá trị không giải hệ", cũng không nói "phương trình tối ưu có nghiệm, vì lặp chính sách dựng được một chính sách ổn định". Câu sau là kết luận quan trọng nhất của bài về sự tồn tại của $v_*$, nhưng chỉ xuất hiện gián tiếp ở L04-6-03.
- Chữ "chính sách trích" chưa được định nghĩa.

Đề xuất trình bày trực quan: chuyển trang thành hai cột màu giống khối 2–3 và khối 4–5 của sơ đồ neo.
- Cột trái "đánh giá": dòng 1 hiện nay.
- Cột phải "điều khiển": dòng 2, 3, 4.
- Một dải dưới hai cột: "không giải hệ: đánh giá lặp, lặp giá trị · lặp chính sách: chính sách ổn định, nên phương trình tối ưu có nghiệm".
- Thay "chính sách trích" bằng "chính sách tham lam".

Để giữ trần 60, bỏ lặp "hội tụ" ở dòng 4, vì cột "Bảo đảm" đã có.

**L04-6-03. Kết quả chính.**
- Bảng ba cột rõ, nhãn hàng bằng lời tốt ("Lợi một bước ≤ lợi thật").
- Thiếu kết quả **dừng hữu hạn vòng** ($I\le\prod_s|\mathcal A(s)|$), trong khi L04-6-02 khẳng định "hữu hạn vòng". Cũng thiếu kết quả hội tụ của **bất đồng bộ**.
- Phần ý tưởng chứng minh chỉ phục vụ hàng 4. Thứ tự (3), (5), (4) gây lỗi trình tự đã nêu ở trên. Dòng (5) không có lý do. $P_{\pi'}^k$ không có lời.
- Đường chứng minh của (4) khác L04-4-12 mà trang không báo.

Đề xuất:
- Gộp hàng 1 và hàng 5 thành một hàng "Lượt đánh giá, lượt cực đại co" với công thức $\lVert TU-TV\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$, $T\in\{T_\pi,T_*\}$. Chỗ trống dùng cho hàng mới "Dừng hữu hạn vòng | đánh giá chính xác, giữ khi hòa | $I\le\prod_s|\mathcal A(s)|$".
- Chuyển ý tưởng chứng minh sang một trang mới **"Ý tưởng chứng minh: tồn tại $v_*$"** (trần 40 vì có hình). Deck lên 71 trang, vẫn dưới trần 72. Nội dung là một sơ đồ dây chuyền bốn nút, mỗi mũi tên mang một lý do ngắn:
  1. "lặp chính sách dừng hữu hạn vòng" → (mũi tên ghi "giữ khi hòa, giá trị tăng chặt")
  2. "chính sách ổn định: $v_\pi=T_*v_\pi$" → (mũi tên ghi "(3): mọi lợi một bước $\le0$")
  3. "$v_\pi\ge v_{\pi'}$ mọi $\pi'$: $v_\pi=v_*$" → (mũi tên ghi "co: hai điểm bất động trùng nhau")
  4. "$v_*$ là điểm bất động duy nhất của $T_*$".
- Đánh dấu dòng (3) bằng nhãn "Cách khác:" (nhãn được phép) để báo đây là đường khác với L04-4-12.
- Thêm một dòng chữ nhỏ dưới công thức (3): "$P_{\pi'}^k$: chuyển $k$ bước theo $\pi'$; lợi một bước cộng dồn dọc đường đi".

**L04-6-04, L04-6-05. Bảng phương pháp.**
- Đủ sáu hàng, đủ năm cột. Mỗi giới hạn đều chỉ sang phương pháp kế tiếp, trừ hai chỗ:
  - Lặp giá trị, "một lượt đánh giá": chữ này mô tả cách làm chứ không nêu giới hạn. Nên đổi thành "lượng đánh giá cố định".
  - Lặp chính sách, "đánh giá tới hội tụ": nên ghi rõ "giải hệ mỗi vòng".
- Cột "Quy tắc cập nhật" không nhất quán: hàng đầu là công thức $V\leftarrow T_\pi V$, các hàng sau là chữ. Nên dùng toán tử cho mọi hàng: tại chỗ "$G_\pi$, một bảng"; lặp chính sách "$V=v_\pi$, rồi tham lam theo $Q_V$"; lặp giá trị "$V\leftarrow T_*V$"; tổng quát "tham lam, rồi $T_\pi^{\ell}$"; bất đồng bộ "$V(\sigma_t)\leftarrow(TV)(\sigma_t)$". Viết như vậy đồng thời trả lời câu "tham lam theo gì".
- Cột "Bảo đảm":
  - Lặp chính sách nên thêm "hữu hạn vòng".
  - Tổng quát nên ghi "$\ell=1$: lặp giá trị; $\ell\to\infty$: lặp chính sách". Cụm "$\ell$ giữa" để ở ghi chú, không lên mặt trang.
  - Tại chỗ nên thêm "lợi: một bảng, có thể ít lượt hơn".
- Trực quan:
  - Kẻ viền nét đứt cho ô "Giới hạn", đúng chú giải của L04-6-01, và vẽ một mũi tên nhỏ không chữ từ ô đó xuống tên phương pháp ở hàng dưới. Ở cuối L04-6-04 mũi tên chạy ra mép dưới, rồi vào lại ở đầu L04-6-05.
  - Tô cùng một màu chữ $p$ ở cột "Dữ liệu dùng" của cả sáu hàng, để mắt thấy ngay giới hạn chung (xem L04-6-08).

**L04-6-06. Câu hỏi tự kiểm tra.**
- Câu 1 kiểm phân biệt "ổn định" với "đạt ngưỡng" kèm giả thiết. Tốt.
- Câu 2 là vận dụng với số mới, không phải số của ví dụ. Tốt.
- Câu 3 ("lượt luôn kết thúc, $\gamma=1$: hàng kết quả nào còn dùng?") có hai cách hiểu. Theo những gì đã học thì không hàng nào dùng được, vì mọi hàng cần $\gamma<1$. Nhưng trên thực tế, khi mọi lượt kết thúc, nhiều kết quả vẫn đúng với một chuẩn khác, mà điều này bài chưa dạy. Sinh viên không biết đáp án mong đợi là cách nào.
- Chưa có câu nào kiểm việc chọn giữa lặp chính sách và lặp giá trị, hoặc điều kiện của lịch bất đồng bộ.

Đề xuất, giữ trần 60:
- Rút câu 2 thành "$\gamma=0{,}99$, $\varepsilon=0{,}01$: chọn $\eta$ nào? $\eta=0{,}01$ cho chặn nào?"
- Viết lại câu 3: "$\gamma=1$: hàng 1 và hàng 2 hỏng ở đâu? Phần dư nhỏ còn chặn sai số?"
- Thêm câu 4: "Cần chính sách có chứng nhận, $n$ rất lớn: chọn phương pháp nào, trả giá gì?"

**L04-6-07. Bài tập về nhà.** Gọn. Hai hệ đánh số ("04.7" và "ghi chú 04.1") nằm chung một cột, phải đoán "04.7" thuộc tệp nào. Nên tách thành hai cột "Tệp bài tập" và "Ghi chú bài giảng".

**L04-6-08. Tài liệu tham khảo.**
- Dòng "Bài 05 ước lượng $v_\pi$…" trái quyết định đã chốt. Nên thay bằng "Giới hạn chung: mọi phương pháp trên cần $p$; khi chỉ có các lượt quan sát, không có $p$."
- Ba nguồn ứng dụng nêu ở L04-1-07 (Golabi và cộng sự 1982; Rust 1987; Simão và cộng sự 2009) chưa có trong danh sách. CS188 thiếu năm.

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L04-6-03 | Mạch dẫn dắt; Cân bằng trực giác–chứng minh | Dòng (5) đứng trước (4): đọc như thể đã giả thiết $v_*$ là điểm bất động; (5) không có lý do | Trang "Ý tưởng chứng minh: tồn tại $v_*$" với sơ đồ dây chuyền theo thứ tự |
| L04-6-08 | Mạch dẫn dắt | Nêu số hiệu bài sau | Thay bằng câu giới hạn chung "cần $p$" |
| L04-6-01 | Mạch dẫn dắt | Mất thẻ vai trò, nhãn lệch so với L04-1-04; mũi tên "bước đánh giá" gây hiểu nhầm | Thẻ vai trò, nhãn thống nhất, "đánh giá chính xác" |
| L04-6-02 | Trả lời câu hỏi trung tâm | Không chia theo hai vế của câu hỏi; không khép giới hạn Bài 03 (không giải hệ; phương trình tối ưu có nghiệm); "chính sách trích" | Hai cột cộng dải kết luận |
| L04-6-03 | Cân bằng trực giác–chứng minh | Thiếu kết quả dừng hữu hạn và kết quả bất đồng bộ; hàng 1, 2, 5 không có dòng lý do | Gộp hàng 1 và 5, thêm hàng dừng hữu hạn; trang ý tưởng chứng minh mới |
| L04-6-03 | Liên kết ví dụ–toán | $P_{\pi'}^k$ và $\sum_k$ chưa có nghĩa trên trang | Dòng chú thích bằng lời |
| L04-6-05 | Bảng phương pháp và giới hạn | "Một lượt đánh giá" không phải giới hạn; quan hệ $\ell=1$ và $\ell\to\infty$ phải đoán | Đổi chữ trong ô; ghi rõ hai đầu |
| L04-6-04 | Bảng phương pháp và giới hạn | Quy tắc lẫn công thức với chữ; lặp chính sách thiếu "hữu hạn vòng" và "giải hệ mỗi vòng" | Toán tử cho mọi hàng; sửa ô bảo đảm và ô giới hạn |
| L04-6-06 | Câu hỏi tự kiểm tra | Câu 3 có hai cách hiểu; thiếu câu chọn phương pháp | Viết lại câu 3, thêm câu 4 |

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên nằm trong trần (deck lên tối đa 71/72 trang). Còn một câu hỏi làm rõ, không trừ điểm: với câu 3 ở L04-6-06, đáp án mong đợi là "không hàng nào, vì mọi hàng cần $\gamma<1$", hay "một số hàng vẫn đúng khi mọi lượt kết thúc"? Cách hiểu sau cần kiến thức bài chưa dạy.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: mục đích và lý do đọc được từ L04-6-01, nhưng lời kể lại còn dựa vào kiến thức ngoài trang ($T_\pi$, $Q_V$, $P_{\pi'}$; vì sao dừng hữu hạn; $\ell=1$ là lặp giá trị). |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: định tính và có điều kiện, nhưng không chia theo hai vế của câu hỏi, không khép giới hạn Bài 03, và dùng chữ "chính sách trích" chưa định nghĩa (L04-6-02). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: trình tự cả bài đúng NT-RL-14, nhưng ở mạch này (5) đứng trước (4) (L04-6-03), nêu "Bài 05" (L04-6-08), sơ đồ neo lệch L04-1-04 và mũi tên "bước đánh giá" gây hiểu nhầm (L04-6-01). |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ sáu hàng và năm cột, nhưng giới hạn "một lượt đánh giá" của lặp giá trị không dẫn được tới lặp chính sách tổng quát (L04-6-05). |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết ký hiệu có nghĩa nhờ nhãn hàng, còn $P_{\pi'}^k$, $\sum_k$ và lý do của (5) chưa có nghĩa trên trang (L04-6-03). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: chỉ hàng 4 có ý tưởng chứng minh; dừng hữu hạn và bất đồng bộ vắng khỏi bảng kết quả; hàng 1, 2, 5 không có dòng lý do (L04-6-03). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm (phân biệt hai nhãn dừng) và câu vận dụng với số mới, nhưng câu 3 có hai cách hiểu và chưa có câu chọn phương pháp (L04-6-06). |
