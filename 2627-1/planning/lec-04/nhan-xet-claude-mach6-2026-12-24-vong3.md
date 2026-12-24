# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e`; 9 trang (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/6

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
# Nhận xét lần 3: Bài 04, mạch 6 "Tổng kết" (L04-6-00 … L04-6-08)

Tôi đã đọc 9 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Báo cáo đọc theo ảnh. Có một chỗ ảnh và `mach.md` lệch nhau. `mach.md` ghi mũi tên cong "đánh giá chính xác" ở L04-6-01 đi ra từ mũi tên 1 → 2. Trên ảnh, điểm xuất phát lại dính vào góc trên trái của khối 2, nên sinh viên vẫn có thể đọc là mũi tên đi ra từ khối 2.

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên L04-6-00 … L04-6-08, cùng những gì đã học ở các mạch trước.)*

### 1. Ý đồ của phần này

Bài này hỏi: khi biết hàm động lực $p$, phép lặp nào tính được $v_\pi$ và tìm được $\pi_*$, thay cho hai cách đắt là giải hệ và liệt kê chính sách. Lý do cần câu hỏi này: mỗi lần giải hệ tốn $\tfrac23n^3$, trong khi một lượt lặp chỉ tốn $O(n^2m)$ (L04-6-04). Ngoài ra phương trình tối ưu có $\max$, trước bài này chưa rõ nó có nghiệm. Trang L04-6-02 khép ý này bằng câu "phương trình tối ưu có nghiệm".

Mạch đi theo thứ tự sau:
- đặt lại câu hỏi cạnh sơ đồ năm khối "bài toán → thuật toán → cải tiến", mỗi mũi tên mang giới hạn đã mở bước kế tiếp (L04-6-01);
- trả lời theo hai vế, có giả thiết (L04-6-02);
- gom sáu kết quả toán học (L04-6-03);
- xếp sáu phương pháp vào bảng gồm quy tắc, dữ liệu, bảo đảm và giới hạn (L04-6-04, L04-6-05);
- kết bằng câu hỏi tự kiểm tra, bài tập và giới hạn chung "cần $p$".

Phần này kể lại được trọn từ mặt trang. So với lần trước, chi phí $n^3$ so với $O(n^2m)$ đã quay lại trang.

### 2. Từng phương pháp

**Đánh giá chính sách lặp (khối 2)**
- **Ý tưởng:** thay giải hệ bằng việc áp lặp lại toán tử đánh giá $T_\pi$ lên một bảng.
- **Cách chạy:** bắt đầu từ một bảng. Mỗi lượt tính bảng mới hoàn toàn từ bảng cũ, rồi đo phần dư. Phần dư dưới ngưỡng $\eta$ thì dừng.
- **Vì sao giải được:** $T_\pi$ co (L04-6-03, hàng 1), nên bảng tiến về $v_\pi$. Phần dư chặn được sai số (hàng 2), nên biết lúc nào dừng. Một lượt rẻ hơn một lần giải hệ (L04-6-04).
- **Khác cách trước:** không giải hệ.
- **Chỗ hụt:** một lượt $T_\pi$ làm gì với một ô thì *không rút ra được từ trang chiếu* (L04-6-04). Hàng lặp giá trị có lời "cực đại nhìn trước" cho $T_*$, còn hàng này chỉ có ký hiệu $V\leftarrow T_\pi V$.

**Cập nhật tại chỗ (khối 3)**
- **Ý tưởng:** dùng một bảng, ghi đè từng ô theo thứ tự quét.
- **Cách chạy:** đi qua các trạng thái theo thứ tự. Ô vừa tính được ghi ngay, nên ô sau đọc được giá trị mới.
- **Vì sao giải được:** "cùng $v_\pi$, cùng hệ số co" (L04-6-04).
- **Khác cách trước:** bỏ giới hạn "đọc bảng cũ".
- **Chỗ hụt:** đổi như vậy *được lợi gì* thì *không rút ra được từ trang chiếu* (L04-6-04). Bảo đảm giữ nguyên, còn cái được (ít lượt hơn khi thứ tự tốt, như quét ngược ở dãy năm ô) không có trên trang. Sinh viên sẽ hỏi: đã "cùng" mọi thứ thì cải tiến ở đâu.

**Lặp chính sách (khối 4)**
- **Ý tưởng:** đánh giá chính xác chính sách hiện có, đổi sang hành động tham lam theo $Q_V$, lặp lại tới khi chính sách không đổi.
- **Cách chạy:** giải hệ để có $V=v_\pi$. Ở mỗi ô chọn hành động tốt nhất theo giá trị nhìn trước, hòa thì giữ hành động cũ. Chính sách không đổi thì dừng với nhãn "ổn định".
- **Vì sao giải được:**
  - lợi một bước không âm kéo theo lợi thật không âm (hàng 3);
  - số vòng không vượt số chính sách (hàng 4);
  - ổn định thì tối ưu (hàng 5), nên phương trình tối ưu có nghiệm (L04-6-02).
- **Khác cách trước:** cách trước "chỉ đánh giá"; cách này tìm được $\pi_*$.
- **Chỗ hụt:**
  - *Vì sao* số vòng hữu hạn thì *không rút ra được từ trang chiếu* (L04-6-03, hàng 4). Lý do là giữ khi hòa thì giá trị tăng chặt, nên không gặp lại chính sách cũ. Trang chỉ có điều kiện "giữ khi hòa" và một bất đẳng thức.
  - Giới hạn của khối này mang hai tên khác nhau: "đánh giá tới hội tụ" (L04-6-01) và "giải hệ mỗi vòng" (L04-6-04). Sinh viên phải đoán đó là một giới hạn hay hai.

**Lặp giá trị (khối 5)**
- **Ý tưởng:** mỗi lượt lấy cực đại nhìn trước ngay, không đánh giá tới cùng.
- **Cách chạy:** áp $T_*$ cho cả bảng, đo phần dư, dừng khi phần dư $\le\eta$. Chính sách trả về "chưa chứng nhận".
- **Vì sao giải được:** $T_*$ co (hàng 1), nên bảng hội tụ. Phần dư $\le\eta$ thì sai số $\le\eta/(1-\gamma)$ (L04-6-05).
- **Khác cách trước:** bỏ giới hạn đánh giá trọn mỗi vòng.
- **Chỗ hụt:**
  - Bảo đảm theo phần dư của $T_*$ không có hàng nào ở L04-6-03 làm căn cứ. Hàng 2 chỉ viết cho $T_\pi$.
  - Bảo đảm cho *chính sách* trả về chỉ có chữ "chưa chứng nhận" ở L04-6-02, không có ở bảng.

**Lặp chính sách tổng quát**
- **Ý tưởng:** mỗi vòng cải thiện tham lam rồi chạy $\ell$ lượt $T_\pi$.
- **Cách chạy:** đọc được từ "tham lam, rồi $T_\pi^\ell$".
- **Vì sao giải được:** hai đầu thừa hưởng bảo đảm đã có: $\ell=1$ là lặp giá trị, $\ell\to\infty$ là lặp chính sách.
- **Khác cách trước:** giới hạn ghi là "lượng đánh giá cố định".
- **Chỗ hụt:** vì sao chen $\ell$ lượt $T_\pi$ lại *có lợi* hơn lặp giá trị thì *không rút ra được từ trang chiếu* (L04-6-05). Chữ "cố định" không phân biệt được, vì chính $\ell$ cũng cố định. Ý thật nằm ở L04-5-08: một lượt $T_\pi$ rẻ hơn $T_*$ $m$ lần. Ý này không có ở Tổng kết.

**Quy hoạch động bất đồng bộ**
- **Ý tưởng:** mỗi bước chỉ cập nhật một ô $\sigma_t$ do lịch chọn.
- **Cách chạy:** lịch chọn một ô, áp $T$ cho riêng ô đó, các ô khác giữ nguyên.
- **Vì sao giải được:** mỗi trạng thái được chọn vô hạn lần thì hội tụ (L04-6-02, hàng 6). Vì sao như vậy thì *không rút ra được từ trang chiếu* (L04-6-03, hàng 6 không có dòng lý do).
- **Khác cách trước:** bỏ giới hạn "quét mọi trạng thái".

### 3. Từng công thức chính

- **$\lVert TU-TV\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ (hàng 1).** Một lượt thu độ lệch lớn nhất giữa hai bảng lại ít nhất $\gamma$ lần. Ở đây $T$ là $T_\pi$ hoặc $T_*$, đọc được từ cột Kết quả. Ký hiệu $\lVert\cdot\rVert_\infty$ phải nhớ từ L04-2-02; đây là chỗ đoán nhỏ.
- **$\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$ (hàng 2).** Vế trái là sai số thật, không đo được. Tử số là phần dư, đo được trên bảng. $1/(1-\gamma)$ là hệ số phóng đại. Kể lại được.
- **$v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$ (hàng 3).** Kể lại được nhờ nhãn "lợi một bước ≤ lợi thật".
- **$I\le\prod_s|\mathcal A(s)|$ (hàng 4).** Nay kể lại được: "Số vòng $I$ ≤ số chính sách".
- **$v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$ (hàng 5).** Một lượt cực đại không đổi bảng thì chính sách tối ưu. Kể lại được.
- **$V_t\to v,\ v=Tv$ (hàng 6).** $v$ là điểm bất động của $T$. Kể lại được, nhưng $T$ là toán tử nào phải ghép với chữ "(cả hai)" ở L04-6-02.
- **Khối "Cách khác".**
  - Dòng 1 kể lại được: lợi một bước được cộng dồn dọc đường đi theo $\pi'$, có chiết khấu. Thực chất đây là chứng minh của hàng 3.
  - Dòng 2 còn hai bước ngầm: "$T_*$ là cực đại nên $T_{\pi'}v_\pi\le T_*v_\pi$" và "$P^k_{\pi'}\ge0$".
  - "Khác" so với cách nào thì *không rút ra được từ trang chiếu* (L04-6-03). Chuỗi này trùng với L04-4-12 (3).
- **L04-6-04, L04-6-05.**
  - $O(n^2m)$ và $\tfrac23n^3$ là chi phí, nhưng $n$, $m$ không được nhắc là "số trạng thái, số hành động". Chỗ đoán nhỏ.
  - $T_\pi^\ell$ ("$\ell$ lượt") và $\sigma_t$ ("ô do lịch chọn") kể lại được.

**Những chỗ cần sửa trước:**
- L04-6-04: $T_\pi$ bằng lời; cái được của tại chỗ.
- L04-6-05: vì sao tổng quát có lợi.
- L04-6-03: lý do cho hàng 4 và hàng 6; nhãn "Cách khác".
- L04-6-01 và L04-6-04: một tên duy nhất cho giới hạn của lặp chính sách.

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-6-01 | Thẻ giới hạn khối 5 đặt trên mũi tên giữa hai thẻ | Đã làm | Tốt. "ℓ cố định" nay nằm giữa lặp giá trị và tổng quát; "quét mọi ô" nằm giữa tổng quát và bất đồng bộ. Khớp với cột Giới hạn. |
| L04-6-01 | Mũi tên cong không đi ra từ khối 2; nhãn cho nét đứt | Làm một phần | Đường đứt từ "giải hệ đắt" nay đi lên chạm gốc mũi tên cong, nên ý "lặp chính sách giải hệ" đọc được. Nhưng gốc mũi tên vẫn dính góc khối 2, và nét đứt không có nhãn "mỗi vòng". |
| L04-6-01 | "hội tụ về $v_*$" không hứa cho $\ell$ ở giữa | Đã làm, khó thấy | Hộp bảo đảm chỉ nối bằng chấm nhỏ tới "lặp giá trị" và "bất đồng bộ". Không có chú giải, nên mắt khó nhận ra "tổng quát" bị loại. |
| L04-6-01 | Thêm "MDP hữu hạn" ở khối 1 | Chưa làm | |
| L04-6-02 | "không giải hệ"; dời bất đồng bộ ra dưới cả hai vế | Đã làm | Tốt. |
| L04-6-02 | Tô nền hai vế theo màu ngoặc bài toán 1 và 2 | Chưa làm | |
| L04-6-03 | Hàng $v_*$ duy nhất, hàng bất đồng bộ | Đã làm | Có hàng. Nhưng "$v_*$ duy nhất" gộp vào hàng 1 chỉ với giả thiết $\gamma<1$, nên sinh ra lỗi trình tự nhỏ (xem dưới). |
| L04-6-03 | Lời cho $I$ và $\prod$ | Đã làm | Tốt: "Số vòng $I$ ≤ số chính sách". |
| L04-6-03 | Cột "Vì sao", trang "Ý tưởng chứng minh" dạng dây chuyền | Chưa làm | Đây là chỗ hụt lớn nhất còn lại. |
| L04-6-03 | Nhãn "Cách khác:" đúng dạng | Chưa làm | Vẫn là "Cách khác cho hàng 5;". |
| L04-6-04, L04-6-05 | Chi phí $O(n^2m)$, $\tfrac23n^3$ | Đã làm | Tốt. Mục tiêu 6 "so sánh chi phí" (L04-1-03) nay có chỗ trên trang. |
| L04-6-04 | "tham lam theo $Q_V$", "giải hệ mỗi vòng" | Đã làm | Tốt. Nhưng "giải hệ mỗi vòng" nay lệch nhãn "đánh giá tới hội tụ" ở L04-6-01. |
| L04-6-05 | $\sigma_t$ có lời | Đã làm | "ô $\sigma_t$ do lịch chọn". Tốt. |
| L04-6-04 | Cái được của tại chỗ | Chưa làm | |
| L04-6-04, L04-6-05 | Viền đứt cho ô Giới hạn, mũi tên nối sang hàng dưới, nối hai trang | Chưa làm | |
| L04-6-06 | Câu 3 gọi đúng tên; thêm câu về $p$ | Đã làm | Tốt. "Không biết $p$ thì sao?" còn mở quá, chưa nói rõ cần trả lời gì. |
| L04-6-07 | Hàng bài tập tổng hợp | Chưa làm | Ô "Tệp bài tập" của hàng 3 để trống. |
| L04-6-08 | Năm cho CS188; "và cộng sự" | Chưa làm | |

## Kiểm trình tự NT-RL-14 của cả bài

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Giới hạn Bài 03 | L04-1-02 (có $\max$, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm); L04-1-05 ($\tfrac23n^3$) ✓ | như cột trái ✓ |
| Bài toán → ví dụ → ứng dụng | L04-1-05, L04-1-06 (xe đua), L04-1-07 (Golabi, Rust, Simão) ✓ | L04-4-01, L04-4-02 ✓. L04-4-03 là notebook CartPole, chưa phải ứng dụng thực tế; L04-1-07 bù được ⚠ |
| Tính chất | L04-2-01 → L04-2-04 ✓ | L04-4-04, L04-4-05 ✓ |
| Ý tưởng + một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| "Thuật toán." có hàm con | L04-2-06 ✓ | L04-4-07 ✓ |
| Chạy tay hiện dần | L04-2-07 ✓ | L04-4-08 ✓ |
| Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ |
| Hội tụ, chi phí | L04-2-09, L04-2-10 ✓ | L04-4-10 → L04-4-13 ✓ |
| Cải tiến (vòng rút gọn) | Mạch 3: giới hạn có số ("9 lượt"), ý tưởng, listing, chạy tay ✓ | Lặp giá trị ✓ ("9 lượt", L04-5-01); bất đồng bộ ✓ ("736 lượt × 324 ô"). Tổng quát (L04-5-08): không có giới hạn nêu bằng số trước ý tưởng, không có một bước tính tay ⚠ |
| Câu hỏi, bài tập | L04-2-11, L04-2-12, L04-3-06, L04-3-07 ✓ | L04-4-14, L04-4-15, L04-5-11, L04-5-12; bài tổng hợp có "Lời giải:" ở cuối mạch 5 (L04-5-13, L04-5-14) ✓ |

**Ranh giới với Bài 02–03:**
- Khái niệm cũ chỉ được nhắc lại (L04-1-02, L04-4-01) ✓.
- Giả thiết đúng như ghi chú ✓.
- Tồn tại $v_*$ được chứng minh qua chính sách ổn định (L04-4-11c, L04-4-12, L04-5-06a) ✓.
- Cả bài 70 trang, 6 mạch ✓.

**Chỗ lệch trình tự trong mạch 6 (điểm trừ "Mạch dẫn dắt"):**
1. **L04-6-03, hàng 1.** "$T_\pi,T_*$ co; $v_*$ duy nhất" chỉ ghi giả thiết $\gamma<1$. Tính co chỉ cho "$T_*$ có *nhiều nhất* một điểm bất động". Để nói điểm đó là $v_*$ phải có hàng 4–5: lặp chính sách dừng ở một chính sách ổn định, và $v_\pi=T_*v_\pi$ (đúng như L04-5-06a). Đặt "$v_*$ duy nhất" ở hàng đầu khiến bảng trông như $v_*$ đã có trước, trái với yêu cầu tồn tại được chứng minh qua lặp chính sách.
2. **L04-6-01 và L04-6-04.** Giới hạn của lặp chính sách mang hai tên: "đánh giá tới hội tụ" và "giải hệ mỗi vòng".
3. **L04-6-04 → L04-6-05.** Chuỗi "giới hạn → cải tiến kế" bị ngắt giữa hai trang mà không có dấu nối.
4. **L04-6-03, "Cách khác".** Chuỗi suy luận này chính là ý tưởng chứng minh ở L04-4-12 (3), không phải một cách khác. Nhãn làm sinh viên đi tìm "cách thứ nhất" mà không thấy.
5. **L04-5-08** (ngoài mạch 6, không tính điểm): vòng rút gọn của tổng quát vẫn thiếu giới hạn nêu bằng số và một bước tính tay.

## Nhận xét từng trang và đề xuất

**L04-6-00.** Đúng NT-RL-18. Không góp ý.

**L04-6-01. Sơ đồ neo.** Hai lỗi lớn của lần trước đã hết, nên hình nay đọc đúng chuỗi bài toán → thuật toán chính → cải tiến. Còn bốn tinh chỉnh, đều là nhãn hình ≤ 5 âm tiết nên không tốn số đếm:
- **Gốc mũi tên cong.** Tách gốc ra khỏi góc khối 2, cho mọc từ đỉnh đường đứt "giải hệ đắt" (cao hơn mép khối một khoảng). Đổi nhãn thành "đánh giá: giải hệ" (4 âm tiết) để khớp listing L04-4-07.
- **Nhãn mũi tên 4 → 5.** Dùng một tên chung với bảng. Đề xuất "đánh giá trọn mỗi vòng" cho cả L04-6-01 lẫn ô Giới hạn ở L04-6-04. Cụm này đúng với cả giải hệ (L04-4-07) lẫn "quét 9 lượt" (L04-5-01). Nếu sửa, nên sửa luôn L04-1-04 cho đồng bộ.
- **Thẻ "ℓ cố định".** Đổi thành "ℓ = 1" (xem phần bảng dưới).
- **Hộp bảo đảm khối 5.** Ngoài hai chấm nối, đặt cạnh thẻ "tổng quát" một thẻ xám nhỏ "ℓ giữa: đọc thêm" (4 âm tiết). Như vậy sinh viên thấy ngay vì sao thẻ này không nối tới "hội tụ về $v_*$".
- **Khối 1.** Ghi "MDP hữu hạn, biết p, γ < 1" để khớp giả thiết của L04-6-02.

**L04-6-02. Trả lời câu hỏi.** Câu trả lời đã định tính, chia đúng hai vế, có giả thiết chung, có điều kiện riêng cho lặp chính sách, và khép được giới hạn của Bài 03. Tinh chỉnh:
- **Hai vế cho song song.** Vế "Tính $v_\pi$" ghi "hội tụ", là bảo đảm tiệm cận. Vế lặp giá trị lại ghi "sai số $\le\varepsilon$", là bảo đảm dừng được. Đề xuất: "Tính $v_\pi$ không giải hệ: đánh giá lặp, tại chỗ: sai số $\le\varepsilon$." Chỉ thêm khoảng một âm tiết, trang đang sát trần 60.
- **Trực quan, không tốn chữ.** Bố trí thành hai cột nền màu theo hai ngoặc "bài toán 1" và "bài toán 2" của L04-6-01: xanh lục như $v_\pi$, tím như $\pi_*$. Giả thiết đặt thành dải ngang phía trên. Dòng bất đồng bộ là dải ngang dưới, trải qua cả hai cột, nên bỏ được "(cả hai)". Trước mỗi tên phương pháp gắn số tròn ②③④⑤ như trên sơ đồ neo, để mắt nối câu trả lời với hình.
- **Kiểm lint.** Trang có năm ký hiệu nội dòng ($\gamma<1$, $p$, $v_\pi$, $\pi_*$, $\varepsilon$), có thể vượt trần 4. Nếu lint báo, viết "biết hàm động lực" thay cho $p$ ở dòng giả thiết.

**L04-6-03. Kết quả chính.** Đã đủ sáu kết quả. Bảng vẫn chỉ có "cái gì", gần như không có "vì sao": chỉ hàng 5 có lý do.

Đề xuất trong trần trang (deck lên 71/72):
- **Sửa trình tự hàng 1.**
  - Hàng 1: "$T_\pi,T_*$ co: nhiều nhất một điểm bất động".
  - Chuyển "$v_*$ duy nhất" sang hàng 5: "Ổn định thì tối ưu; $v_*=T_*v_*$, duy nhất". Giả thiết ghi thêm "hàng 4".
  - Hàng 2 viết chung cho $T$: $\lVert V-v\rVert_\infty\le\lVert TV-V\rVert_\infty/(1-\gamma)$ với $v=Tv$. Như vậy bảo đảm của lặp giá trị ở L04-6-05 có căn cứ.
- **Bỏ khối "Cách khác" khỏi L04-6-03**, chuyển sang một trang mới **"Ý tưởng chứng minh: các kết quả nối nhau"** (trần 40, có hình). Trang mới là sơ đồ phụ thuộc sáu nút; mỗi nút là một hàng của bảng, ghi số hàng. Mỗi cạnh mang một lý do ≤ 5 âm tiết nên không tính vào số đếm:
  - hàng 1 → hàng 2: "chèn $TV$, chuyển vế";
  - hàng 3: "cộng dồn dọc đường";
  - hàng 3 → hàng 4: "giữ khi hòa: tăng chặt" và "không gặp lại";
  - hàng 4 → hàng 5: "có $\pi$ ổn định", rồi hai cạnh "$T_*$ lấy cực đại" và "$P^k\ge0$";
  - hàng 1 + hàng 5 → "lặp giá trị về $v_*$";
  - hàng 1 → hàng 6: "đoạn phủ đủ, nhân $\gamma$".

  Giữ một công thức hiển thị là dòng $v_{\pi'}-v_\pi=\sum_k\gamma^kP_{\pi'}^k(T_{\pi'}v_\pi-v_\pi)$, ghi "(hàng 3)" và "(hàng 5)" ở cuối dòng. Trang này gom đúng thành quả của bài: $v_*$ tồn tại nhờ lặp chính sách dừng, không giả thiết trước. Nó cũng là chỗ duy nhất có lý do cho hàng 4 và hàng 6. Bỏ khối "Cách khác" cũng làm L04-6-03 nhẹ đi khoảng 10 âm tiết. Theo cách đếm của tôi, trang hiện có thể đã vượt trần 60; nên kiểm bằng `deck_lint.py`.
- **Trực quan trên bảng.** Ở đầu mỗi hàng gắn các số tròn của phương pháp dùng kết quả đó:
  - hàng 1: ②③⑤;
  - hàng 2: ②⑤;
  - hàng 3–5: ④;
  - hàng 6: ⑤.

**L04-6-04, L04-6-05. Bảng phương pháp.** Đây là phần tiến bộ nhất: đủ sáu hàng và năm cột, có chi phí. Các giới hạn nối thành chuỗi khép kín. Còn bốn chỗ làm chuỗi "giới hạn → cải tiến" kém sắc:
- **Đánh giá lặp, Quy tắc.** Viết "trung bình nhìn trước theo $\pi$: $V\leftarrow T_\pi V$, $O(n^2m)$", song song với "cực đại nhìn trước" của lặp giá trị. Hai hàng đặt cạnh nhau cho thấy ngay chỗ khác: trung bình hay cực đại.
- **Tại chỗ, Bảo đảm.** Thêm cái được: "cùng $v_\pi$, cùng hệ số co; thứ tự tốt: ít lượt hơn".
- **Lặp giá trị, Giới hạn.** "Lượng đánh giá cố định" không nói lặp giá trị thiếu gì mà tổng quát có. Đề xuất "lượt nào cũng cực đại", và ở hàng tổng quát ghi Quy tắc "tham lam theo $Q_V$, rồi $\ell$ lượt $T_\pi$, mỗi lượt $O(n^2)$". Như vậy giới hạn có con số ($m$ lần đắt hơn), đúng tinh thần "giới hạn nêu bằng một con số".
- **Lặp giá trị, Bảo đảm.** Thêm "; $\pi_V$ chưa chứng nhận", để bảng trả lời cả vế "tìm $\pi_*$".
- **Ký hiệu.** Dưới bảng L04-6-04 thêm "Ký hiệu: $n$ trạng thái, $m$ hành động."
- **Trực quan, không tốn âm tiết.**
  - Viền đứt cho mọi ô Giới hạn, đúng chú giải của L04-6-01.
  - Một mũi tên mảnh cong từ ô Giới hạn xuống tên phương pháp hàng dưới.
  - Mép dưới L04-6-04 có mũi tên "↓ tiếp". Đầu L04-6-05 có một hàng xám nhắc lại "Lặp chính sách … | đánh giá trọn mỗi vòng" làm điểm nối.
  - Gắn số tròn ②–⑤ trước tên phương pháp, như ở L04-6-02.

**L04-6-06. Câu hỏi tự kiểm tra.** Bốn câu, mỗi câu kiểm một phân biệt hay một giả thiết:
- câu 1 phân biệt hai nhãn dừng;
- câu 2 vận dụng với số mới;
- câu 3 kiểm giả thiết $\gamma<1$;
- câu 4 chọn phương pháp, cộng giả thiết biết $p$.

Tinh chỉnh: "Không biết $p$ thì sao?" nên nói rõ cần trả lời gì, ví dụ "Không biết $p$: toán tử nào trong bảng không tính được?" Có thể thêm vào câu 4 "… và mỗi vòng tốn bao nhiêu?" để buộc nối với cột chi phí mới.

**L04-6-07. Bài tập về nhà.**
- Ô trống ở hàng "Cập nhật tại chỗ" nên ghi "—".
- Thêm một hàng "Tổng hợp: chi phí mỗi bước (cuối mục 5)". Chỉ dẫn bằng tên, không ghi mã trang.

**L04-6-08. Tài liệu tham khảo.**
- Bổ sung năm cho CS188.
- Ghi "Golabi và cộng sự (1982)", "Simão và cộng sự (2009)" như ở L04-1-07.
- Câu "Giới hạn chung: mọi phương pháp trên cần $p$" giữ được, vì sơ đồ neo đã có "mỗi bước đọc p".

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L04-6-03 | Mạch dẫn dắt | "$v_*$ duy nhất" đứng ở hàng 1 chỉ với $\gamma<1$, trước kết quả tồn tại | Hàng 1 ghi "nhiều nhất một điểm bất động"; chuyển "$v_*$ duy nhất" sang hàng 5 |
| L04-6-01, L04-6-04 | Mạch dẫn dắt | Giới hạn lặp chính sách mang hai tên | Dùng chung "đánh giá trọn mỗi vòng" |
| L04-6-04 → L04-6-05 | Mạch dẫn dắt | Chuỗi giới hạn bị ngắt giữa hai trang | Mũi tên "↓ tiếp" và hàng xám nhắc lại |
| L04-6-03 | Cân bằng trực giác–chứng minh | Chỉ hàng 5 có lý do; hàng 4 và 6 không có ý tưởng chứng minh; nhãn "Cách khác" sai nghĩa | Trang "Ý tưởng chứng minh: các kết quả nối nhau" với sơ đồ phụ thuộc, cạnh mang lý do ≤ 5 âm tiết |
| L04-6-04, L04-6-05 | Bảng phương pháp và giới hạn | Tại chỗ không có cái được; "lượng đánh giá cố định" không mở rõ tổng quát; thiếu bảo đảm cho $\pi_V$ | "thứ tự tốt: ít lượt hơn"; "lượt nào cũng cực đại" + "$O(n^2)$ mỗi lượt $T_\pi$"; "$\pi_V$ chưa chứng nhận" |
| L04-6-04, L04-6-03 | Liên kết ví dụ–toán | $T_\pi$ không có lời; $n$, $m$, $\lVert\cdot\rVert_\infty$ không được nhắc; hai bước ngầm trong chuỗi hàng 5 | "trung bình nhìn trước theo $\pi$"; dòng "Ký hiệu:"; hai cạnh "$T_*$ lấy cực đại", "$P^k\ge0$" |
| L04-6-02 | Trả lời câu hỏi trung tâm | Hai vế không song song ("hội tụ" / "sai số $\le\varepsilon$") | "đánh giá lặp, tại chỗ: sai số $\le\varepsilon$" |
| L04-6-06 | Câu hỏi tự kiểm tra | "Không biết $p$ thì sao?" chưa nói cần trả lời gì | "toán tử nào trong bảng không tính được?" |

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Trang "Ý tưởng chứng minh" đề xuất ở trên đưa deck lên 71/72 trang, vẫn trong trần.
- Mốc 9 của "Cân bằng trực giác–chứng minh" đòi "trực giác trên ví dụ", trong khi TB32 cấm dùng số của ví dụ ở Tổng kết. Báo cáo này vẫn hiểu rằng trực giác định tính (sơ đồ phụ thuộc, lý do ≤ 5 âm tiết) là đủ. Xin xác nhận, vì lần trước câu này chưa được trả lời.
- Giới hạn của lặp chính sách nên mang tên chính thức nào: "đánh giá tới hội tụ" (L04-1-04, L04-6-01, khớp L04-5-01) hay "giải hệ mỗi vòng" (L04-6-04, khớp L04-4-07)? Báo cáo đề xuất "đánh giá trọn mỗi vòng" cho cả hai chỗ.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích, lý do và chi phí nay kể lại được từ L04-6-01, L04-6-02 và L04-6-04; còn vài chỗ không rút ra được từ trang chiếu ($T_\pi$ bằng lời, cái được của tại chỗ, vì sao tổng quát có lợi). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: định tính, đủ giả thiết, chia đúng hai vế, khép "phương trình tối ưu có nghiệm" và "không giải hệ"; chỉ còn tinh chỉnh cho hai vế song song (L04-6-02). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: hai lỗi của sơ đồ neo đã hết; còn "$v_*$ duy nhất" đứng trước kết quả tồn tại (L04-6-03), giới hạn lặp chính sách mang hai tên, và chuỗi bị ngắt giữa L04-6-04 và L04-6-05. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ sáu hàng, năm cột, có chi phí; còn tại chỗ không thấy cái được và "lượng đánh giá cố định" chưa mở rõ tổng quát (L04-6-04, L04-6-05). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $I$, $\sigma_t$, $P^k_{\pi'}$ đã có nghĩa; còn $T_\pi$ bằng lời, $n$, $m$, $\lVert\cdot\rVert_\infty$ và hai bước ngầm của chuỗi hàng 5 (L04-6-03, L04-6-04). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: có đủ kết quả, nhưng chỉ hàng 5 có lý do; hàng 4 và 6 thiếu ý tưởng chứng minh, nhãn "Cách khác" làm lạc (L04-6-03). |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt hay một giả thiết; chỉ còn tinh chỉnh cách hỏi "Không biết $p$ thì sao?" (L04-6-06). |
