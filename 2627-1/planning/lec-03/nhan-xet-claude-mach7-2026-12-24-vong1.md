# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 8 trang (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/7

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý mạch 7 "Tổng kết", Bài 03: Phương trình Bellman

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên tám trang L03-7-00 đến L03-7-07.)*

### 1. Ý đồ của phần này

Phần này gom cả bài quanh một câu hỏi: khi đã biết hàm động lực $p$, phương trình nào xác định giá trị của một chính sách. Câu hỏi cần trả lời vì cách tính của Bài 02 (cộng chuỗi) chưa tính được chính sách chọn đều (L03-7-04, hàng 1). Mạch đi theo sơ đồ bốn khối (L03-7-01): bài toán "$v_\pi=?$", rồi phương trình Bellman kỳ vọng, rồi giải hệ tuyến tính $n$ ẩn, rồi phương trình Bellman tối ưu. Điểm cuối là một giới hạn còn mở: kiểm được ứng viên nhưng chưa tìm được ứng viên.

- Lý do Bài 02 không đủ thì **không rút ra được từ trang chiếu** (L03-7-04). Hai cụm "chuỗi; đếm số bước" và "đúng, cấu trúc riêng" không cho biết cấu trúc riêng là gì.
- Khối 4 được gắn thẻ "cải tiến", nhưng nó cải tiến điều gì so với giải hệ thì **không rút ra được từ trang chiếu** (L03-7-01). Mặt trang chỉ ghi "chưa tìm được ứng viên", nên có vẻ khối này còn yếu hơn khối 3.

### 2. Các phương pháp

**a) Cách tính của Bài 02**
- **Ý tưởng:** cộng thẳng chuỗi phần thưởng chiết khấu theo từng bước.
- **Các bước:** **không rút ra được từ trang chiếu** (L03-7-04). Không rõ "đếm số bước" là đếm gì.
- **Vì sao chưa đủ:** chỉ đúng với "cấu trúc riêng", nên chọn đều chưa tính được. Cấu trúc nào thì **không rút ra được** (L03-7-04).

**b) Giải hệ Bellman (thuật toán chính)**
- **Ý tưởng:** viết cho mỗi trạng thái một phương trình (giá trị = thưởng một bước + chiết khấu × giá trị trạng thái kế), gom $n$ phương trình thành hệ tuyến tính rồi giải một lần.
- **Các bước, kể bằng lời:** lập ma trận chuyển và vector thưởng một bước dưới chính sách (L03-7-03, dòng Ký hiệu); đưa về hệ "ma trận đơn vị trừ chiết khấu nhân ma trận chuyển, nhân ẩn, bằng thưởng"; giải hệ.
  - Lập hai đối tượng này từ $p$ và $\pi$ thế nào, giải bằng gì (khử Gauss), có bước kiểm phần dư và bước tính $q$ hay không: **không rút ra được từ trang chiếu** (L03-7-01, L03-7-04). Mặt trang không nhắc tên ĐÁNH-GIÁ-GIẢI-HỆ hay bốn hàm con.
- **Vì sao giải được:** MDP hữu hạn và $\gamma<1$ thì hệ có đúng một nghiệm, và nghiệm đó là $v_\pi$ (L03-7-02, L03-7-03). Vì sao $\gamma<1$ cho đúng một nghiệm thì **không rút ra được từ trang chiếu** (L03-7-01: mũi tên 2→3 không nêu lý do).
- **Khác Bài 02:** dùng được cho mọi chính sách, kể cả chọn đều. Cái giá là bậc $n^3$ phép tính mỗi lần, cần biết $p$, và mỗi lần chỉ đánh giá một chính sách.

**c) Chứng nhận tối ưu (phương trình Bellman tối ưu)**
- **Ý tưởng:** có sẵn một hàm giá trị ứng viên thì kiểm nó có thỏa phương trình "cực đại theo hành động" hay không. Nếu thỏa, chính sách tham lam theo nó không kém mọi chính sách.
- **Các bước:** ở mỗi trạng thái, với từng hành động, tính giá trị một bước (trung bình theo môi trường của thưởng cộng chiết khấu × giá trị ứng viên ở trạng thái kế); lấy cực đại; so với giá trị ứng viên. Khớp ở mọi trạng thái thì ứng viên là $v_*$; chọn hành động đạt cực đại.
  - "Tham lam" nghĩa là chọn hành động đạt cực đại: chỉ đoán được qua chữ "cực đại theo a" ở L03-7-01. Mặt trang L03-7-03 và L03-7-04 **không ghi**.
- **Vì sao giải được:** mũi tên 3→4 ghi "trung bình ≤ cực đại" và "nghịch đảo không âm". Hai ý này ghép thành lập luận thế nào thì **không rút ra được từ trang chiếu** (L03-7-01).
- **Khác giải hệ:** không cần giải hệ cho từng chính sách, nên so được với vô số chính sách. Đổi lại, phương trình phi tuyến và cần có sẵn ứng viên.

**d) "Giải hệ mọi chính sách tất định rồi so"**
- Cách này chỉ xuất hiện trong câu hỏi 2 ở L03-7-05, không có hàng trong bảng L03-7-04. Ý tưởng, các bước và giới hạn của nó **không rút ra được từ trang chiếu**.

### 3. Các công thức chính

**$v_\pi=r_\pi+\gamma P_\pi v_\pi$ (L03-7-03, hàng 1)**
- $v_\pi$: vector giá trị của chính sách.
- $r_\pi$: thưởng một bước dưới $\pi$ (dòng Ký hiệu).
- $P_\pi$: xác suất chuyển một bước dưới $\pi$.
- $\gamma$: chiết khấu.
- $P_\pi v_\pi$: giá trị trung bình của trạng thái kế.
- Đọc chung: giá trị bằng thưởng bước này cộng giá trị bước sau đã chiết khấu. Kể lại được.

**$(I-\gamma P_\pi)^{-1}r_\pi=\sum_k\gamma^kP_\pi^kr_\pi$ (L03-7-03, hàng 2)**
- Vế trái là nghiệm của hệ. Kể lại được.
- Ở vế phải, $P_\pi^k$ là chuyển $k$ bước và mỗi số hạng là thưởng kỳ vọng ở bước $k$ đã chiết khấu: **không rút ra được từ trang chiếu**. Mặt trang không ghi nhãn, cũng không ghi tên chuỗi Neumann.

**$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ (L03-7-03, hàng 3)**
- Đọc được: giá trị tối ưu là giá trị lớn nhất có thể đạt ở trạng thái $s$.
- $\Pi$ gồm cả chính sách ngẫu nhiên, và $\sup$ lấy riêng ở từng trạng thái (nên hai cực đại có thể thuộc hai chính sách khác nhau): **không rút ra được từ trang chiếu**.

**$v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]\Rightarrow v=v_*$ (L03-7-03, hàng 4)**
- $\max_a$: chọn hành động tốt nhất.
- $p(\cdot)$: trung bình theo phản hồi của môi trường.
- $r+\gamma v(s')$: thưởng cộng giá trị kế đã chiết khấu.
- Mũi tên $\Rightarrow$: thỏa đúng thì ứng viên là $v_*$.
- Kể lại được. Riêng cụm "thỏa đúng" bị đặt ở cột Giả thiết, tách khỏi phương trình.

**$q_*(s,\cdot)$ (L03-7-05, câu 1)**
- $q_*$ là gì và quan hệ $v_*(s)=\max_a q_*(s,a)$: **không rút ra được từ trang chiếu**. Mạch này không nhắc lại $q_*$.

**Tóm lại, những chỗ cần sửa trước hết:**
- L03-7-04, hàng 1: cách tính của Bài 02 và "cấu trúc riêng".
- L03-7-01: lý do $\gamma<1$; cách ghép "trung bình ≤ cực đại" với "nghịch đảo không âm"; thẻ "cải tiến".
- L03-7-03: $P_\pi^k$, $\Pi$, nghĩa của "tham lam".
- L03-7-05: $q_*$.

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Trang | Đạt | Ghi chú |
|---|---|---|---|
| 1. Bài toán | L03-1-05 | ✓ | Đánh giá chính sách; bảng "Ở Bài 02" có ô "?" của chọn đều: nêu đúng giới hạn Bài 02 để lại. |
| 2. Ví dụ | L03-1-06 | ✓ | Xe đua, năm chính sách, có nguồn CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓, lệch nhẹ | Tồn kho (Szepesvári), backgammon (Bertsekas). Trang "Vấn đề trung tâm" (L03-1-07) chen giữa ví dụ và ứng dụng. |
| 4. Tính chất | Mạch 2, 3 | ✓ | Bellman kỳ vọng, dạng ma trận, nghiệm duy nhất. |
| 5. Ý tưởng + một bước tính tay | L03-4-01 | ✓ | Khử Gauss cho $\pi_1$. |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ | ĐÁNH-GIÁ-GIẢI-HỆ, LẬP-HỆ, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, TÍNH-Q. |
| 7. Chạy tay hiện dần | L03-4-04 đến L03-4-06 | ✓ | Đặt ngay sau listing. |
| 8. Cài đặt (không mã) | L03-4-07 | ✓ | |
| 9. Hội tụ / đánh giá | L03-4-08 | ✓ | Dừng, chi phí, bộ nhớ, sai số. |
| 10. Cải tiến → bài tập | L03-4-10; L03-6-11 đến L03-6-13 | ✓ (bài khái niệm, không đòi cải tiến) | Bài tập tổng hợp 03.14 có "Lời giải:" ở cuối mạch 6, là mạch nội dung cuối. |

**Các yêu cầu riêng**
- **Mạch mở đầu:** có giới hạn Bài 02 (L03-1-05, L03-1-09), ví dụ xe đua (L03-1-06), ứng dụng có nguồn (L03-1-08). ✓
- **Trình tự trong các mạch khái niệm** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra): mạch 2 đúng (L03-2-01 → L03-2-02 → L03-2-03…L03-2-07 → L03-2-08, L03-2-10). Mạch 3, 5, 6 đặt trực giác cùng trang với phát biểu (L03-3-05, L03-5-04, L03-6-02). Chấp nhận được, vì mỗi trang đó đã có ví dụ số đi trước hoặc đi kèm.
- **Mỗi mạch nội dung có "Câu hỏi:":** L03-1-09, L03-2-08, L03-2-10, L03-3-06, L03-3-08, L03-4-09, L03-5-06, L03-6-10. ✓
- **Ranh giới với Bài 02:** L03-1-02 chỉ "Nhắc lại:" lợi tức, $v_\pi$, $q_\pi$, không định nghĩa lại. Giả thiết ghi đúng "MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$". Sự tồn tại nghiệm chỉ dẫn nguồn (L03-6-05, L03-7-03). ✓

**Các chỗ lệch trình tự (trừ ở "Mạch dẫn dắt")**
1. **Bài toán thứ hai không được giới thiệu ở mạch 1 (L03-1-05, L03-1-08).** Bài toán "chính sách nào tốt nhất" xuất hiện lần đầu ở L03-5-01, không có trang ứng dụng có nguồn. Bảng ứng dụng L03-1-08 chỉ nói chính sách cố định. Vì vậy khi đến Tổng kết, khối 4 bị gắn nhầm thẻ "cải tiến" và gạch đầu dòng 4 ở L03-7-02 trả lời một câu mà mở đầu chưa hỏi.
   - **Sửa trong luật, không thêm trang:** thêm một hàng "Tối ưu" vào bảng L03-1-08: tồn kho "chọn quy tắc đặt hàng tốt nhất"; backgammon "chọn nước tham lam theo giá trị thế kế" (Bertsekas, 2020, §5.1.2).
2. **L03-1-07 đứng giữa ví dụ và ứng dụng.** Đổi chỗ L03-1-07 với L03-1-08 để giữ thứ tự bài toán → ví dụ → ứng dụng, rồi mới đến vấn đề trung tâm.
3. **L03-7-07 ghi "Bài 04: giải MDP bằng quy hoạch động."** Dòng này trái quyết định đã chốt: không được nêu tên hay số hiệu bài sau. Xem mục góp ý cho L03-7-07.

---

## Góp ý từng trang

### L03-7-00: Trang tiêu đề mạch
- Bốn cụm từ khóa đúng luật NT-RL-18.
- **Gợi ý tinh chỉnh:** đổi "Bellman tối ưu" thành "chứng nhận tối ưu". Thứ sinh viên nắm được sau mạch 6 là phép kiểm, không phải cách giải.

### L03-7-01: Sơ đồ của bài
**Điểm tốt**
- Sơ đồ neo đúng chuỗi bài toán → tính chất → thuật toán chính → cải tiến.
- Ô nét đứt "chưa tìm được ứng viên" nêu giới hạn đúng tinh thần luật.

**Vấn đề**
- **(a) Nhãn trên mũi tên không cùng một nghĩa.** Trên 1→2 là công cụ ("tách bước đầu"). Trên 2→3 là bối cảnh ("n trạng thái"). Trên 3→4 là mục tiêu ("so mọi chính sách"). Sinh viên không biết nên đọc dòng trên như thế nào.
- **(b) Thiếu điều kiện $\gamma<1$.** Mũi tên 2→3 không có điều kiện này, trong khi đây là giả thiết then chốt của cả bài (mục tiêu 2).
- **(c) Thiếu tính dừng.** Mũi tên 1→2 chỉ ghi "tính Markov", còn L03-7-02 ghi "tính Markov và tính dừng".
- **(d) Dùng ký hiệu trước khi nhắc.** Khối 3 dùng $P_\pi$, $r_\pi$, nhưng phải sang L03-7-03 mới có dòng Ký hiệu.
- **(e) Mất nhãn số mạch.** Sơ đồ ở L03-1-04 có dòng "mạch 1 / mạch 2 / mạch 3–4 / mạch 5–6" dưới các khối; ở đây bị bỏ, nên khó đối chiếu với bảng bài tập ở L03-7-06.

**Hình đề xuất (giữ bốn khối, không thêm trang)**
- **Quy ước nhãn mũi tên:** dòng trên ghi câu hỏi hay giới hạn mở ra khối sau; dòng dưới ghi công cụ dùng để đi tiếp.
  - 1→2: trên "chọn đều: ?"; dưới "tách bước đầu · Markov, dừng".
  - 2→3: trên "n trạng thái, n phương trình"; dưới "$\gamma<1$: đúng một nghiệm".
  - 3→4: trên "vô số chính sách"; dưới "trung bình ≤ cực đại · Neumann không âm".
  - 4 → ô nét đứt: "phi tuyến: chưa tìm được ứng viên".
- Đặt nhãn xám "mạch 1", "mạch 2", "mạch 3–4", "mạch 5–6" dưới từng khối.
- Dòng phụ của khối 3: "$(I-\gamma P_\pi)v=r_\pi$, $P_\pi$: chuyển một bước".
- Dòng phụ của khối 4: "cực đại theo a · tham lam".
- Với quy ước này, nhãn "vô số chính sách" trên mũi tên 3→4 nói rõ khối 4 cải tiến điều gì: so với mọi chính sách mà không phải giải từng hệ. Thẻ "cải tiến" nhờ đó có nghĩa mà không trái TB32.
- Về số âm tiết: các nhãn mới dài tương đương nhãn cũ, vẫn trong trần 60 của trang "Tổng kết: …" có hình.

### L03-7-02: Vấn đề trung tâm
**Điểm tốt**
- Lặp đúng câu hỏi ở L03-1-07.
- Trả lời định tính, không dùng số của ví dụ (TB32).
- Có điều kiện: hữu hạn, $\gamma<1$, Markov, dừng.

**Vấn đề**
- **(a) Gạch đầu dòng 4 thiếu điều kiện.** "Kiểm được ứng viên" không nói kiểm cái gì và được kết luận gì.
- **(b) Không khép vòng với ô "?" của chọn đều.** Trang không nói rằng chính sách ngẫu nhiên như chọn đều cũng cho cùng một hệ. Đây là giới hạn của Bài 02 mà bài này đã gỡ.
- **(c) Bốn gạch đầu dòng không nối với bốn khối của sơ đồ.**

**Đề xuất**
- Đặt huy hiệu ①–④ (cùng màu với khối ở L03-7-01) trước từng gạch đầu dòng. Đây là số, không tính âm tiết.
- Gạch đầu dòng 1: "Phương trình Bellman kỳ vọng, mọi chính sách dừng, kể cả ngẫu nhiên; nhờ tính Markov và tính dừng."
- Gạch đầu dòng 4: "Tối ưu: phi tuyến; ứng viên thỏa đúng thì chính sách tham lam theo nó tối ưu; chưa có cách tìm ứng viên."
- Để giữ trần 60, rút gạch đầu dòng 3 thành "Giải hệ: bậc $n^3$, cần $p$." (ý chi phí đã có ở L03-7-04).

### L03-7-03: Bảng kết quả
**Vấn đề**
- **(a) Hàng 3 là định nghĩa, không phải kết quả.** Hàng "Giá trị tối ưu" đi kèm giả thiết "hữu hạn, $\gamma<1$", vốn vô nghĩa với một định nghĩa. Kết quả thật của mạch 5 bị mất: thứ tự giữa các chính sách là thứ tự bộ phận, và $\sup$ lấy riêng ở từng trạng thái.
- **(b) Hàng 4 trộn giả thiết với công thức.** Cụm "$v$ thỏa đúng" nằm ở cột Giả thiết, còn phép suy ra và câu "tham lam theo $v$ tối ưu" nằm ở cột Công thức. Hàng này cũng thiếu dạng theo $q_*$ ($\arg\max_a q_*$, không cần $p$), trong khi mục tiêu 5 (đọc chính sách từ giá trị hành động) và câu 1 ở L03-7-05 cần đến nó.
- **(c) Hai ký hiệu chưa có nghĩa trên trang.** $P_\pi^k$ trong chuỗi và $\Pi$ trong $\sup$.
- **(d) Hàng 1 thiếu "hữu hạn".** Cột Công thức viết dạng ma trận, mà dạng ma trận cần MDP hữu hạn. Đây chỉ là tinh chỉnh.

**Đề xuất**
- **Hàng 3** đổi thành "Thứ tự, giá trị tối ưu":
  - Giả thiết: "định nghĩa".
  - Công thức: $\pi\ge\pi'\Leftrightarrow v_\pi(s)\ge v_{\pi'}(s)\ \forall s$; $v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$, với nhãn underbrace dưới $\Pi$ ghi "kể cả ngẫu nhiên".
- **Hàng 4:**
  - Giả thiết: "hữu hạn, $\gamma<1$, $v$ thỏa đúng phương trình".
  - Công thức: phương trình tối ưu $\Rightarrow v=v_*$; dòng thứ hai: "tham lam theo $v$, hay $\arg\max_a q_*$: tối ưu".
- **Hàng 2:** thêm nhãn underbrace bên trong KaTeX dưới $\gamma^k$ ("chiết khấu") và $P_\pi^k$ ("chuyển $k$ bước"), như L03-3-05 đã làm. Nhãn trong công thức không tính âm tiết.
- **Thêm cột hẹp đầu bảng** chứa huy hiệu ②③⑤⑥ (số mạch), để mỗi hàng chỉ về khối tương ứng ở L03-7-01.
- **Mật độ:** đếm tay, trang này đã gần hoặc vượt trần 60. Nên kiểm bằng `deck_lint.py` trước khi thêm chữ. Bù lại bằng cách gộp dòng "Tồn tại nghiệm: Szepesvári (2010)" vào ô Giả thiết của hàng 4, viết là "(tồn tại: Szepesvári, 2010)".

### L03-7-04: Phương pháp và giới hạn
**Điểm tốt**
- Đủ năm cột theo TB32.
- Giới hạn của hàng trên dẫn tới phương pháp hàng dưới: "chọn đều chưa tính" → giải hệ; "vô số chính sách" → chứng nhận. Giới hạn cuối "cần sẵn ứng viên; phi tuyến" mở ra bước kế mà không nêu tên bài sau. Đúng luật.

**Vấn đề**
- **(a) Hàng 1 phải đoán.** "Chuỗi; đếm số bước" và "đúng, cấu trúc riêng" không cho biết gì cụ thể. L03-1-09 đã có kết luận chính xác hơn: chuỗi hình học cần thưởng kỳ vọng không đổi theo bước.
- **(b) Hàng "Giải hệ" thiếu điều kiện $\gamma<1$ ở cột Bảo đảm.**
- **(c) Cột Dữ liệu dùng của hàng "Chứng nhận" chưa đủ.** Nếu đọc chính sách theo $q$ thì không cần $p$ (L03-6-04). Đây là phân biệt mà mục tiêu 5 đòi hỏi.
- **(d) Bảng không cho thấy giới hạn nào mở hàng nào.** Mối nối chỉ ngầm hiểu.

**Đề xuất**
- **Hình "bậc thang":** vẽ mũi tên cong từ ô Giới hạn của hàng $k$ tới ô Phương pháp của hàng $k+1$. Mũi tên cuối đi từ "cần sẵn ứng viên" tới một ô nét đứt ngoài bảng, ghi "chưa có: cách tìm ứng viên", cùng kiểu với ô nét đứt ở L03-7-01.
- **Hàng 1:**
  - Quy tắc: "cộng chuỗi thưởng theo bước".
  - Bảo đảm: "đúng khi thưởng kỳ vọng không đổi".
  - Giới hạn: giữ "chọn đều chưa tính".
- **Hàng 2:** Bảo đảm "đúng $v_\pi$ mọi $\pi$, khi $\gamma<1$".
- **Hàng 3:** Dữ liệu dùng "$p,\gamma,v$; hay $q$, không cần $p$".
- **Mật độ:** đếm tay, trang đã ở khoảng trần 60. Các sửa ở trên thêm khoảng 8 âm tiết, nên phải kiểm bằng `deck_lint.py`. Nếu vượt, xem câu hỏi 2 ở mục "Câu hỏi cho tác giả".

### L03-7-05: Câu hỏi tự kiểm tra
**Đánh giá từng câu**
- **Câu 1** ($q_*$ có hai giá trị bằng nhau): vận dụng tốt. Câu này kiểm phân biệt "nhiều chính sách tham lam nhưng cùng giá trị", với số mới, không lấy số của ví dụ.
- **Câu 2** gần như hỏi lại L03-6-01 ("liệt kê chỉ chạm bốn góc") và có hai đáp án đều bảo vệ được. "Không" là đúng nếu chỉ liệt kê. "Có" là đúng nếu dùng thêm định lý chứng nhận và kết quả tồn tại. Sinh viên khó biết người hỏi chờ đáp án nào.
- **Câu 3** kiểm đúng giả thiết "thỏa đúng". Nhưng cụm "giá trị học được" đưa vào chuyện học, thứ bài này chưa dạy.

**Thiếu**
- Không câu nào kiểm giả thiết $\gamma<1$ và MDP hữu hạn (mục tiêu 2: "khi nào hệ suy biến").
- Ký hiệu $q_*$ không được nhắc lại.

**Đề xuất (vẫn 3–4 mục, trần 60)**
1. Giữ câu 1, thêm vế: "… một chính sách trộn ngẫu nhiên hai hành động đầu có tối ưu không?" Vế này kiểm "tham lam" theo nghĩa tập $\arg\max$.
2. Thay câu 2 bằng: "Chính sách tất định tốt nhất sau khi liệt kê: kết quả nào cho kết luận nó không kém mọi chính sách ngẫu nhiên?" Đáp án duy nhất: định lý chứng nhận.
3. Thay câu 3 bằng: "Giải hệ bằng số, phần dư khác 0 một chút: định lý chứng nhận còn áp dụng cho ứng viên này không?" Câu này nối với KIỂM-PHẦN-DƯ ở L03-4-03 và giữ được ý kiểm giả thiết.
4. Thêm câu: "MDP không có trạng thái kết thúc, $\gamma=1$: hệ Bellman kỳ vọng còn đúng một nghiệm không, giả thiết nào hỏng?"
- Dòng "Câu hỏi:" nên thêm "$q_*$: giá trị hành động tối ưu".
- Câu 1 và câu 2 sau khi sửa ngắn hơn bản cũ, đủ bù cho câu 4 để giữ trần 60.

### L03-7-06: Bài tập về nhà
- Hai loại mã "03.7" và "ghi chú 03.1" nằm chung một ô. Sinh viên lần đầu không biết "ghi chú 03.1" là bài trong ghi chú bài giảng.
- **Đề xuất:** tách thành hai cột "Tệp bài tập" và "Ghi chú bài giảng". Đánh dấu 03.14 là "tổng hợp, đã giải ở mạch 6".

### L03-7-07: Tài liệu tham khảo
- Dòng "Bài 04: giải MDP bằng quy hoạch động." trái quyết định đã chốt (không nêu tên hay số hiệu bài sau).
- **Sửa:** xóa dòng này. Giới hạn cụ thể "chưa tìm được ứng viên" đã có ở L03-7-01, L03-7-02 và L03-7-04.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L03-7-04, hàng 1: chưa nêu được vì sao Bài 02 không đủ ("cấu trúc riêng").
- L03-7-01: thẻ "cải tiến" không cho biết khối 4 cải tiến điều gì.
- **Sửa:** viết lại hàng 1 theo kết luận của L03-1-09; áp quy ước nhãn mũi tên ở L03-7-01.

**Trả lời câu hỏi trung tâm**
- L03-7-02, gạch đầu dòng 4: thiếu điều kiện của chứng nhận.
- L03-7-02: chưa khép vòng với chọn đều và chính sách ngẫu nhiên.
- **Sửa:** viết lại hai gạch đầu dòng như đề xuất ở trên.

**Mạch dẫn dắt**
- L03-7-07: nêu tên bài sau.
- L03-7-01: nhãn mũi tên không cùng nghĩa; thiếu $\gamma<1$ và tính dừng; mất nhãn số mạch.
- Cả bài: bài toán tối ưu không được giới thiệu ở mạch 1 và không có ứng dụng (L03-1-05, L03-1-08, L03-5-01); L03-1-07 đứng giữa ví dụ và ứng dụng.
- **Sửa:** như các mục ở trên.

**Bảng phương pháp và giới hạn**
- L03-7-04: hàng 1 mơ hồ; hàng 2 thiếu $\gamma<1$; hàng 3 thiếu "theo $q$ không cần $p$"; mối nối giới hạn → phương pháp kế tiếp chưa được vẽ.

**Liên kết ví dụ–toán**
- L03-7-01: $P_\pi$, $r_\pi$ được dùng trước dòng Ký hiệu.
- L03-7-03: $P_\pi^k$ và $\Pi$ chưa có nghĩa trên trang.
- L03-7-05: $q_*$ không được nhắc lại.

**Cân bằng trực giác–chứng minh**
- L03-7-01: kết quả nghiệm duy nhất không kèm lý do (chuẩn cực đại co lại khi $\gamma<1$).
- L03-7-01: lý do của chứng nhận chỉ là hai cụm từ khóa, chưa ghép thành lập luận.
- **Sửa:** dòng dưới mũi tên 2→3 ghi "$\gamma<1$: co chuẩn cực đại, đúng một nghiệm"; dòng dưới mũi tên 3→4 giữ hai cụm, nối bằng "⇒".

**Câu hỏi tự kiểm tra**
- L03-7-05: câu 2 gần với hỏi lại và có hai đáp án.
- L03-7-05: không câu nào kiểm $\gamma<1$ hay MDP hữu hạn.

---

## Câu hỏi cho tác giả

1. **Thẻ vai trò của khối 4 ở L03-7-01.** TB32 quy định sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến. Nhưng Bài 03 không có cải tiến của giải hệ: khối 4 thực chất là bài toán thứ hai (tối ưu), kèm một phép kiểm. Gọi đúng tên ("bài toán: tối ưu") thì lệch chuỗi TB32. Trong báo cáo này, cách sửa đã đề xuất giữ thẻ "cải tiến" và dùng nhãn "vô số chính sách" để nói rõ khối 4 cải tiến điều gì. Tác giả muốn giữ cách này, hay cho phép bài khái niệm có thẻ "bài toán mới" trong sơ đồ neo? Điểm này không tính vào điểm.
2. **Trần mật độ cho bảng ở mạch Tổng kết (L03-7-03, L03-7-04).** Bảng năm cột theo TB32 với ba hàng gần như chắc chắn vượt giới hạn 4 ký hiệu nội dòng mỗi trang, và đếm tay đã sát trần 60 âm tiết. Giới hạn 4 ký hiệu có áp cho ô bảng của trang "Tổng kết: …" không? Nếu có, mọi bổ sung cho cột Bảo đảm hay Dữ liệu dùng chỉ làm được bằng cách bỏ chữ ở chỗ khác. Điểm này không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: từ sơ đồ L03-7-01 và hàng 1 của L03-7-04 thấy được vì sao cần mạch này, nhưng muốn kể lại lý do Bài 02 không đủ và việc khối 4 "cải tiến" gì thì phải dựa vào kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: L03-7-02 trả lời định tính, có điều kiện hữu hạn, $\gamma<1$, Markov, dừng, khớp câu hỏi mở đầu; chỉ gạch đầu dòng 4 thiếu điều kiện "ứng viên thỏa đúng → tham lam tối ưu". |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự các trang hợp lý nhưng L03-7-07 nêu tên Bài 04 trái luật, nhãn mũi tên ở L03-7-01 không cùng nghĩa, và ở cấp bài, bài toán tối ưu không được giới thiệu ở mạch 1 kèm ứng dụng. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ năm cột và mỗi giới hạn mở ra hàng kế tiếp, nhưng hàng 1 phải đoán ("cấu trúc riêng") và mối nối giữa các hàng chưa được vẽ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: phần lớn ký hiệu có nghĩa trên trang, còn $P_\pi^k$, $\Pi$ (L03-7-03) và $q_*$ (L03-7-05) chưa được nhắc nghĩa. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: sơ đồ L03-7-01 có từ khóa lý do cho Bellman kỳ vọng và chứng nhận, nhưng nghiệm duy nhất khi $\gamma<1$ không có lý do và lý do của chứng nhận chưa ghép thành lập luận. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu vận dụng sang tình huống mới (câu 1, câu 3) và mỗi câu kiểm một phân biệt, nhưng câu 2 gần với hỏi lại và có hai đáp án, và không câu nào kiểm $\gamma<1$ hay MDP hữu hạn. |
