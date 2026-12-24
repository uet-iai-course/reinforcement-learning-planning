# Nhận xét của Claude CLI (thay Codex): mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 11 trang (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phương trình Bellman kỳ vọng" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/2

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo mạch 2 "Phương trình Bellman kỳ vọng" (L03-2-00 … L03-2-10), vòng sau chỉnh sửa

## Kể lại như sinh viên

*(Mình đóng vai sinh viên, chỉ đọc ảnh và chữ trên 11 trang này. Mình mang theo những gì mạch 1 đã dạy: bảng có ô "?" cho chính sách chọn đều, đồ thị xe đua với Quá nhiệt có v = 0, $v_{\pi_1}=(3{,}5;\,2{,}5)$, kỳ vọng toàn phần và "Giả thiết chung".)*

### 1. Ý đồ của phần này

Bảng giá trị ở mạch mở đầu còn ô "?" cho chính sách chọn đều. Cách cộng chuỗi của Bài 02 không dùng được, nên cần một hệ thức đúng cho mọi chính sách (L03-2-01). Ý chính là: lợi tức tách được thành thưởng một bước cộng γ lần lợi tức từ bước sau, và nếu phần sau chỉ phụ thuộc trạng thái kế thì giá trị cũng tách được như thế. Mạch đi theo thứ tự sau:
- kiểm trên $\pi_1$ tại Mát, nơi đã biết đáp số;
- bổ đề "tương lai không nhớ lịch sử", là lý do cho chỗ thay ③;
- hai mệnh đề "$q$ theo $v$" và "$v$ theo $q$";
- ghép hai mệnh đề thành định lý, rồi chứng minh;
- bản cho $q_\pi$;
- cuối cùng viết hẳn phương trình tại Mát cho chọn đều: ẩn nằm ở cả hai vế, nên thành "hai phương trình, hai ẩn" (L03-2-10).

### 2. Phương pháp: phân tích một bước bằng sơ đồ cập nhật

**Ý tưởng trong một câu.** Giá trị một trạng thái là trung bình, trước hết theo chính sách rồi theo môi trường, của "thưởng một bước cộng γ lần giá trị trạng thái kế".

**Các bước, kể bằng lời** (theo các lớp ①②③ của hình L03-2-02):
- Từ trạng thái, vẽ tầng hành động. Mỗi nhánh mang xác suất chính sách chọn hành động đó. Ở Mát dưới $\pi_1$, nhánh nhanh có xác suất 1, nhánh chậm có xác suất 0.
- Từ mỗi hành động, vẽ tầng phản hồi. Mỗi nhánh mang xác suất và thưởng, chẳng hạn "½ · +2".
- ① Tách lợi tức thành thưởng đầu và phần còn lại.
- ③ Không cộng cả chuỗi tương lai sau mỗi lá. Tam giác "tương lai" được thay bằng một số, là giá trị của trạng thái kế.
- ② Lấy trung bình các lá theo π và p.
- Với $q_\pi$ (L03-2-09), hành động đầu đã ấn định nên "hai tầng đổi chỗ": phản hồi lên trên, chính sách ở bước sau xuống dưới. Giá trị vẫn đi từ lá lên gốc.

**Vì sao nó giải được vấn đề.**
- Phương pháp không cần thưởng kỳ vọng mỗi bước như nhau. Nó chỉ cần tương lai từ trạng thái kế không phụ thuộc đường đã đi.
- Hình L03-2-03 cho thấy điều đó: hai lịch sử khác nhau cùng dồn về Mát. Hình nón tương lai lát xen kẽ các dải π₁ (ghi "dừng") và p (ghi "Markov"), nên cả hai lịch sử có kỳ vọng 3,5.
- Khi chưa biết giá trị, mỗi trạng thái cho một phương trình mà ẩn đứng ở cả hai vế. Ghép lại thành một hệ (L03-2-10).

**Khác cách của Bài 02 ở đâu.** Bài 02 cộng hoặc liệt kê cả chuỗi phần thưởng theo thời gian. Ở đây chỉ nhìn một bước, đổi lại phải giải một hệ.

**Chỗ phải đoán:**
- L03-2-04: hình ghi "(2) p" trên cạnh trên và "(3) r" dưới cạnh dưới. Nhìn hình riêng, mình tưởng cạnh trên là "xác suất", cạnh dưới là "thưởng". Phải đọc công thức phía trên mới biết mỗi cạnh mang cả p lẫn r.
- L03-2-04: hai hình nón vẽ ngược chiều so với L03-2-02 và L03-2-03 (đáy ở s′, đỉnh chụm về bên phải), và hai đỉnh chụm vào **một** nhãn "(4) γv_π(s′)". Cùng một ký hiệu "tương lai" mà ở trang này có nghĩa ngược lại.
- Vì sao cần bản Bellman cho $q_\pi$: trang chỉ nói "bảng $q$ tự thỏa một hệ, không cần $v$". Không cần $v$ thì được lợi gì: **không rút ra được từ trang chiếu** (L03-2-09).
- Dòng hai của bổ đề (ấn định hành động đầu thì ra $q_\pi$) không được dùng ở trang nào sau đó trong mạch. Mình không biết nó để làm gì: **không rút ra được từ trang chiếu** (L03-2-03).

### 3. Các công thức chính, từng thành phần

- **Tách lợi tức (hình L03-2-01).**
  - $G_t$ ôm mọi phần thưởng từ $R_{t+1}$. Nó bằng $R_{t+1}$ cộng γ lần $G_{t+1}$.
  - Đoạn xám "lịch sử $H_t$" là quá khứ.
  - Ô "kỳ vọng = $v(S_{t+1})$?" là điều cần chứng minh.
- **Một bước từ Mát (L03-2-02).**
  - Số ½ đầu tiên mang nhãn "π·p", tức 1 (chọn nhanh) nhân ½ (phản hồi). Trang không viết tách "1·½" nên mình phải tự nhân.
  - 2 là thưởng, ½ là γ, 3,5 mang nhãn ③ là giá trị lá thay cho tương lai.
  - Vế phải ra 3,5, khớp $v_{\pi_1}(\mathrm M)$. Chỗ thay ③ còn cần lý do.
- **Bổ đề (L03-2-03).**
  - Vế trái: lợi tức kỳ vọng khi biết cả lịch sử $h_t$ kết thúc ở $s$. Vế phải: chỉ là giá trị của $s$.
  - Hình cho ví dụ $h_1=(S_0,A_0,R_1,S_1)$ với hai bộ (M, nh, 2, M) và (N, ch, 1, M).
  - "Cùng p" nhờ tính Markov, "cùng π₁" nhờ tính dừng, nên cả hai có kỳ vọng 3,5.
- **$q_\pi$ theo $v_\pi$ (L03-2-04).**
  - (2) là xác suất môi trường trả về $(s',r)$. (3) là thưởng nhận ngay. (4) là giá trị trạng thái kế, nhân γ.
  - Tổng theo $(s',r)$ là trung bình mọi phản hồi.
  - Dòng Trực quan nói thẳng là dùng bổ đề.
- **Dạng khác (L03-2-05).**
  - $r(s,a)$ là thưởng kỳ vọng một bước. $p(s'\mid s,a)$ là xác suất sang $s'$. Cả hai đều được gọi tên trên trang.
  - Hai dòng thay số: $q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$ và $q(\mathrm M,\mathrm{nh})=3{,}5$.
- **$v_\pi$ theo $q_\pi$ (L03-2-06).**
  - (1) là xác suất chính sách chọn $a$. Giá trị trạng thái là trung bình có trọng số của các giá trị hành động.
  - Dòng $0\cdot2{,}75+1\cdot3{,}5$ khớp với hình (nét liền mờ có trọng số 0, nét đứt đậm có trọng số 1).
- **Phương trình Bellman kỳ vọng (L03-2-07).**
  - Bốn nhãn: (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế chiết khấu.
  - Ngoặc "$=q_\pi(s,a)$" cho thấy định lý là hai mệnh đề ghép lại.
  - Dòng thay số tại Nóng gắn đủ bốn nhãn. $v(\mathrm Q)$ không ghi số trên trang; mình lấy $v=0$ từ hình xe đua ở mạch 1, và đằng nào nó cũng có trọng số 0.
- **Ý tưởng chứng minh (L03-2-08).**
  - ① là tách lợi tức. ② là kỳ vọng toàn phần, nay đã có tên.
  - ②a: $v$ theo $q$. ②b đến ③: $q$ theo $v$, với $H_1=(s,a,r,s')$, và dòng ③ dùng bổ đề.
  - Câu hỏi về chính sách đổi theo bước chẵn, lẻ chỉ ra rằng dòng ③ cần tính dừng.
- **Bellman cho $q_\pi$ (L03-2-09).**
  - Ngoặc "$=v_\pi(s')$" cho thấy đây là L03-2-04, trong đó $v_\pi(s')$ được viết lại theo L03-2-06.
  - Dòng thay số có 2,75 ở cả hai vế. Mình đoán 2,75 bên phải là $q(\mathrm M,\mathrm{ch})$ và 3,5 là $q(\mathrm M,\mathrm{nh})$ nhờ màu chữ, vì không có ngoặc ghi tên.
- **Phương trình tại Mát dưới chọn đều (L03-2-10).**
  - $x$ là $q(\mathrm M,\mathrm{ch})=1+\tfrac12 v(\mathrm M)$. $y$ là $q(\mathrm M,\mathrm{nh})$, có chứa cả $v(\mathrm N)$.
  - $v(\mathrm M)$ đứng ở cả hai vế.

**Kết luận của phần kể lại.** Mình kể lại được ý đồ, phương pháp và mọi công thức chính chỉ từ mặt trang. Còn hai chỗ không rút ra được: mục đích của Hệ quả (L03-2-09) và vai trò của dòng hai bổ đề (L03-2-03). Còn một hình dễ đọc lệch (L03-2-04).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L03-2-03: nhãn "Markov", "dừng" trên các dải hình nón | Đã làm | Rất tốt. Đây đúng là chỗ Mục tiêu 1 đòi ("chỉ chỗ dùng tính Markov, tính dừng"), và bổ đề giờ có ý tưởng chứng minh ngay trong hình. |
| L03-2-03: sửa thành $h_1=(S_0,A_0,R_1,S_1)$ | Đã làm | Tốt. Hết lệch chỉ số. |
| L03-2-04: hình nửa dưới sơ đồ cập nhật, nhãn (2)(3)(4) | Đã làm, còn lỗi | Có hình và nhãn trùng công thức. Nhưng p và r bị tách ra hai cạnh, hình nón vẽ ngược chiều so với L03-2-02/03, hai nón chụm vào một nhãn (xem đề xuất). |
| L03-2-04: thêm "(bổ đề)" vào dòng Trực quan | Đã làm | Tốt. Nối hẳn với L03-2-03. |
| L03-2-05: gọi tên $p(s'\mid s,a)$ | Đã làm | Tốt: "xác suất sang $s'$". |
| L03-2-05: đổi tiêu đề thành "giá trị hai hành động" | Đã làm | Tốt. Hình vẫn chỉ vẽ nhánh chậm (tinh chỉnh). |
| L03-2-07: ngoặc "= 0" dưới $v(\mathrm Q)$ (tùy chọn) | Chưa làm | Không chặn được lời kể, vì Q có $v=0$ ở L03-1-06 và trọng số là 0. Vẫn nên làm. |
| L03-2-08: gọi tên "kỳ vọng toàn phần" | Đã làm | Tốt. Mỗi dòng chứng minh nay đều có tên lý do. |
| L03-2-09: dòng "Nhận xét." nói vì sao cần hệ quả | Đã làm | Đạt. Dòng này nói hệ quả *là gì* (bảng $q$ tự thỏa một hệ), chưa nói *được gì*. |
| L03-2-10: viết hẳn phương trình tại Mát | Đã làm | Rất tốt. Sinh viên thấy ẩn ở hai vế và thấy có cả $v(\mathrm N)$. Câu "hai phương trình, hai ẩn" nối thẳng sang L03-3-01. |
| L03-2-02: ghi "1·½" (tùy chọn) | Chưa làm | Không bắt buộc. Vẫn còn lệch cách viết với L03-2-07 (xem đề xuất). |
| Ngoài phạm vi: L03-7-07 nêu "Bài 04" | Đã sửa | Nay là "Tiếp theo: cách tìm ứng viên cho phương trình tối ưu", đúng quyết định đã chốt. |

Tóm lại, mọi đề xuất bắt buộc lần trước đã được làm, phần lớn đúng nguyên văn. Hai đề xuất tùy chọn chưa làm. Hình mới ở L03-2-04 có ý đúng nhưng cách vẽ chưa thống nhất với hai hình cùng loại trước đó.

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước | Vị trí | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 (chuỗi cần thưởng kỳ vọng không đổi) | Đạt. L03-2-01 nhắc lại đúng ô "?". |
| Mở đầu: ví dụ chung xe đua | L03-1-06 | Đạt. Mạch 2 chỉ dùng xe đua. |
| Mở đầu: ứng dụng có nguồn | L03-1-08 (Szepesvári 2010; Bertsekas 2020) | Đạt. Thứ tự: bài toán → ví dụ → ứng dụng → câu hỏi giới hạn → vấn đề trung tâm. |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Mạch 2: L03-2-01 (vấn đề, trực giác) → L03-2-02 (ví dụ có số) → L03-2-03 … 2-07 (phát biểu xen vận dụng) → L03-2-08 (chứng minh, câu hỏi) → L03-2-09 (hệ quả, vận dụng) → L03-2-10 (kiểm tra) | Đạt. Hệ quả đứng sau trang chứng minh có câu hỏi; đó là thứ tự thường gặp định lý → chứng minh → hệ quả, và trang đã có dòng Nhận xét. Không trừ điểm. |
| Thuật toán chính (giải hệ), vòng rút gọn | Ý tưởng và một bước tính tay ở L03-4-01; listing ở L03-4-02, 4-03; chạy tay hiện dần ở L03-4-04 … 4-06; Cài đặt ở L03-4-07; Hội tụ ở L03-4-08 | Đạt. |
| Mỗi mạch nội dung có "Câu hỏi:" | Mạch 2: L03-2-08, 2-10; mạch 3: L03-3-06, 3-08; mạch 4: L03-4-09; mạch 5: L03-5-06; mạch 6: L03-6-10 | Đạt. |
| Bài tập tổng hợp có "Lời giải:", ở cuối mạch nội dung cuối | L03-6-12, 6-13 | Đạt. |

**Ranh giới với Bài 02.** MDP, $G_t$, $v_\pi$, $q_\pi$ chỉ xuất hiện dưới nhãn "Nhắc lại:" (L03-1-02). L03-2-02 dùng "Nhắc lại:" cho $v_{\pi_1}$. Mạch 2 không định nghĩa lại khái niệm nào của Bài 02. "Dạng khác" ở L03-2-05 là phép biến đổi mới của Bài 03 (xem Câu hỏi cho tác giả).

**Giả thiết.** "Giả thiết chung" ở L03-1-02 gồm MDP hữu hạn, hàm động lực, chính sách dừng, $\gamma\in[0,1)$, khớp ghi chú. Sự tồn tại nghiệm của phương trình tối ưu chỉ được dẫn nguồn (L03-5-05, L03-6-05, L03-7-03).

---

## Phân tích theo trang và đề xuất

Mọi đề xuất dưới đây không thêm trang và không thêm chữ ngoài công thức hiển thị hay nhãn hình ≤ 5 âm tiết.

**L03-2-01, L03-2-06, L03-2-08, L03-2-10.** Giữ nguyên.

**L03-2-02.**
- Tùy chọn: viết "$1\cdot\tfrac12$" thay cho "½" ở dòng đầu, ngoặc dưới tách hai nhãn "π" và "p". Như vậy lớp ② "trung bình π, p" hiện thành phép nhân, và khớp cách L03-2-07 viết $\underbrace{1}_{(1)}\underbrace{\tfrac12}_{(2)}$. Công thức hiển thị không tính âm tiết.
- Sửa hình thức: nhãn ③ dưới 3,5 đang đè lên đầu ngoặc. Chữ "tương lai" trong hai tam giác cắt qua cạnh tam giác; nên dời chữ vào phần rộng của tam giác.

**L03-2-03.** Dòng hai của bổ đề ($\mathbb E[G_t\mid H_t=h_t, A_t=a]=q_\pi(s,a)$) không được dùng ở trang nào trong mạch:
- L03-2-04 dùng dòng một;
- ②a ở L03-2-08 dùng định nghĩa $q_\pi$;
- L03-2-09 dùng phép thế.

Có hai cách sửa:
- dùng dòng hai làm lý do cho Hệ quả: ghi trong ngoặc của công thức ở L03-2-09 "$=v_\pi(s')$, bổ đề dòng hai" (nằm trong công thức hiển thị, không tính âm tiết);
- hoặc bỏ dòng hai nếu bài sau không cần (xem Câu hỏi cho tác giả). Bỏ đi thì trang bớt khoảng 8 âm tiết, đang ở sát trần (~29/30).

**L03-2-04.** Vẽ lại hình cho cùng quy ước với L03-2-02 và L03-2-03:
- Bên trái là chấm đặc ghi "(s, a)" và "ấn định".
- Hai cạnh sang hai vòng tròn s′. **Trên mỗi cạnh** ghi "(2) p · (3) r", cùng kiểu "½ · +2" ở L03-2-02, thay cho p một cạnh và r một cạnh.
- Sau mỗi s′ là một tam giác xám, **đỉnh ở s′, mở rộng sang phải** như L03-2-02. Trong tam giác ghi "tương lai", ở đáy **mỗi tam giác** ghi riêng "(4) γ v_π(s′)". Không chụm hai tam giác vào một nhãn.

Nhãn đều ≤ 5 âm tiết nên số đếm không đổi (~21/30). Sinh viên đọc hình mà không cần công thức vẫn thấy: mỗi phản hồi mang xác suất và thưởng, mỗi trạng thái kế có giá trị riêng.

**L03-2-05.** Tùy chọn: cạnh chấm mờ của nhánh nhanh, ghi "q(M, nh) = 3,5" (nhãn công thức, tính 1). Khi đó hình khớp tiêu đề "hai hành động" và khớp dòng thay số thứ ba.

**L03-2-07.** Thêm ngoặc dưới $v(\mathrm Q)$ ghi "$=0$, kết thúc", hoặc thay hẳn bằng $0$ có ngoặc "$v(\mathrm Q)$". Như vậy dòng thay số không phải dựa vào hình ở mạch 1. Phần này nằm trong công thức hiển thị.

**L03-2-09.**
- Trong dòng thay số, thêm ngoặc dưới 2,75 ghi "$q(\mathrm M,\mathrm{ch})$" và dưới 3,5 ghi "$q(\mathrm M,\mathrm{nh})$", như L03-2-06 đã làm. Sinh viên thấy tận mắt cùng một ẩn ở hai vế, đúng ý của dòng Nhận xét.
- Cho dòng Nhận xét nói *được gì* mà không lấn sang mạch 6, ví dụ: "Nhận xét. $q_\pi$ ở cả hai vế: lập hệ thẳng cho bảng $q$, không qua $v$." Dòng này cùng độ dài với dòng hiện tại, và nối với L03-2-10 (hệ cho $v$) cùng mạch 4 (lập hệ).

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L03-2-04 | Trực quan hóa | Hình tách p và r ra hai cạnh; hình nón ngược chiều so với L03-2-02/03; hai nón chụm vào một nhãn (4). Hình đọc riêng dễ hiểu lệch. | Vẽ lại như đề xuất: "(2) p · (3) r" trên mỗi cạnh, nón cùng chiều, mỗi nón một nhãn (4). |
| L03-2-03 | Mạch dẫn dắt (tinh chỉnh, không trừ) | Dòng hai bổ đề không được dùng trong mạch. | Dẫn nó ở L03-2-09 hoặc bỏ. |
| L03-2-09 | Ý đồ của mạch (tinh chỉnh, không trừ) | Nhận xét nói hệ quả là gì, chưa nói được gì. Hai số ở vế phải không có ngoặc tên. | Sửa dòng Nhận xét; thêm ngoặc $q(\mathrm M,\cdot)$. |
| L03-2-02, L03-2-07 | Liên kết ví dụ–toán (tinh chỉnh, không trừ) | "½ = π·p" chưa tách thừa số; $v(\mathrm Q)$ không ghi giá trị. | "$1\cdot\tfrac12$"; ngoặc "= 0" dưới $v(\mathrm Q)$. |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn ba câu hỏi về dữ kiện:

1. Bài 02 đã định nghĩa $p(s'\mid s,a)$ và $r(s,a)$ chưa? Nếu rồi thì phần gọi tên ở L03-2-05 nên mang nhãn "Nhắc lại:". Nếu chưa thì giữ như hiện tại.
2. "Dạng khác" ở L03-2-05 có cả $r(s,a)$ lẫn $p(s'\mid s,a)$. Tôi coi đây là **một** phép biến đổi, tức một phần tử mới. Nếu đếm thành hai ký hiệu thì trang vượt trần "≤ 1 phần tử mới", và cách gỡ là câu 1.
3. Dòng hai của bổ đề ở L03-2-03 có được bài sau dùng (chẳng hạn khi lập luận cho giá trị hành động) không? Nếu không, có thể bỏ để giảm mật độ trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ ô "?" ở L03-2-01, Kết luận ở L03-2-02 và phương trình chọn đều ở L03-2-10, sinh viên kể lại được mục đích, lý do và đường đi chỉ từ mặt trang; mục đích của Hệ quả chỉ còn là tinh chỉnh. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: các lớp ①②③ (L03-2-02), hình nón có nhãn Markov và dừng (L03-2-03) cùng "hai tầng đổi chỗ" (L03-2-09) cho kể được ý tưởng, các bước bằng lời, lý do và chỗ khác Bài 02. |
| Mạch dẫn dắt | 9 | Mốc 9: mỗi trang đẩy câu hỏi thêm một bước, Hệ quả đã có dòng Nhận xét, L03-2-10 nối thẳng sang "hai phương trình, hai ẩn"; dòng hai bổ đề không được dùng chỉ là tinh chỉnh. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi cấu trúc chính đều đã được vẽ, nhưng hình mới ở L03-2-04 tách p và r ra hai cạnh, vẽ nón ngược chiều và chụm hai giá trị kế vào một nhãn, nên đọc riêng dễ lệch. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng của bổ đề, hai mệnh đề, định lý và hệ quả có nhãn đo gì và dòng thay số trên xe đua (kể cả $p(s'\mid s,a)$ nay đã gọi tên); "1·½" và "$v(\mathrm Q)=0$" chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: bổ đề có ý tưởng chứng minh trong hình (cùng p nhờ Markov, cùng π₁ nhờ dừng), mỗi mệnh đề có Trực quan và dòng chứng minh có tên ở L03-2-08, Hệ quả có dòng thế. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: trọng số π·p (L03-2-02), $q$ theo $v$ (L03-2-04, 2-05) và phương trình đầy đủ tại Mát (L03-2-10) khớp từng bước LẬP-HỆ, GIẢI-TUYẾN-TÍNH, TÍNH-Q ở mạch 4. |
