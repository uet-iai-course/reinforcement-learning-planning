# Nhận xét của Claude CLI (thay Codex): mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 9 trang (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-3-08).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Dạng ma trận và nghiệm duy nhất" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/3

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-3-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo mạch 3 — "Dạng ma trận và nghiệm duy nhất" (Bài 03)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 9 trang L03-3-00…L03-3-08, cộng những gì các mạch trước đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 2, mỗi trạng thái cho một phương trình Bellman. Với π₁ đó là hai phương trình hai ẩn v(M), v(N). Chính sách chọn đều cũng cho một hệ cùng dạng, nhưng cách cộng chuỗi hình học của Bài 02 không áp dụng được, vì thưởng kỳ vọng thay đổi theo bước (L03-1-09). Phần này viết mọi hệ như thế thành một phương trình ma trận (I − γP_π)v_π = r_π và chỉ ra điều kiện γ < 1 để hệ có đúng một nghiệm. Trình tự: hệ hai ẩn của π₁ → đọc ma trận P và vector r từ đồ thị → định nghĩa tổng quát → dạng ma trận → định lý nghiệm duy nhất kèm chuỗi Neumann → ý tưởng chứng minh bằng chuẩn cực đại → phản ví dụ γ = 1 → câu hỏi về dấu → "chưa có thủ tục cho hệ n ẩn".

- Vì sao cần nghiệm **duy nhất**? Có nhiều nghiệm thì giải hệ chưa chắc ra v_π; vô nghiệm thì không giải được. **Không rút ra được từ trang chiếu (L03-3-01).** Trang chỉ ghi "Cần … điều kiện có đúng một nghiệm" mà không cho thấy điều xấu nào xảy ra nếu thiếu điều kiện đó. Phải sang L03-3-07 sinh viên mới gặp trường hợp vô nghiệm.
- Mạch mở đầu bằng chọn đều nhưng không quay lại chọn đều. Sinh viên không biết ô "?" có chắc là một số xác định hay không. **Không rút ra được từ trang chiếu (L03-3-08):** trang chỉ có "Chưa có thủ tục cho hệ n ẩn".

### 2. Các phương pháp xuất hiện

Mạch này không có thuật toán. Có ba "phương pháp" cần kể lại.

**(a) Lập P_π và r_π từ đồ thị chuyển (L03-3-02, L03-3-03)**
- **Ý tưởng:** mỗi cạnh của đồ thị là một ô của ma trận.
- **Từng bước:** xếp các trạng thái theo một thứ tự (M; N). Với mỗi trạng thái hàng, lấy từng hành động theo xác suất chính sách chọn, rồi từng trạng thái kế theo xác suất môi trường. Ghi xác suất gộp vào ô (hàng, cột trạng thái kế). Phần thưởng thì lấy trung bình có trọng số rồi ghi vào ô của vector r. Cạnh đi vào trạng thái kết thúc không có ô, nên tổng hàng nhỏ hơn 1.
- **Vì sao giải được vấn đề:** cả hệ phương trình gói vào một ma trận và một vector, viết được cho chính sách bất kỳ, kể cả chính sách ngẫu nhiên.
- **Khác cách trước:** Bài 02 đi theo từng quỹ đạo. Cách này chỉ nhìn một bước.
- **Chỗ phải đoán:**
  - Ô r = 2 tính ra thế nào (½·2 + ½·2) thì hình không ghi.
  - Vì sao Q không có hàng, không có cột thì phải đoán từ dòng "xe chắc chắn sang Q". Định nghĩa ở L03-3-03 viết 𝒮 = {s₁,…,sₙ}, không nói đó là các trạng thái *không kết thúc*. **Không rút ra được từ trang chiếu (L03-3-03).**

**(b) Biểu diễn nghiệm bằng chuỗi Neumann (L03-3-05)**
- **Ý tưởng:** thế phương trình vào chính nó nhiều lần. Mỗi lần thế thêm một thừa số γP, phần còn lại co dần về 0.
- **Kể lại:** giá trị bằng thưởng một bước, cộng γ lần thưởng sau một bước chuyển, cộng γ² lần thưởng sau hai bước chuyển, và cứ thế.
- **Vì sao giải được vấn đề:** chuỗi này hội tụ khi γ < 1 và cho đúng nghiệm.
- **Khác Bài 02:** chuỗi hình học là trường hợp riêng khi P^k r không đổi theo k. Với π₁, P^k r = (1,5; 1,5) với mọi k ≥ 1, nên còn lại ½ + ¼ + ⋯. Điều này sinh viên chỉ đoán được qua ví dụ.
- **Không rút ra được từ trang chiếu (L03-3-05):** P^k r là *thưởng kỳ vọng ở bước k+1* tính từ mỗi trạng thái. Đây chính là các con số dưới thanh 2; 1,5; 1,5 của hình ở L03-1-09. Trang chỉ ghi "(2) chuyển k bước". Thiếu ý này thì sinh viên không thấy công thức chỉ là "giá trị = tổng thưởng kỳ vọng từng bước, có chiết khấu".

**(c) Chứng minh duy nhất bằng chuẩn cực đại (L03-3-06)**
- **Ý tưởng:** nhân với P không làm tăng thành phần lớn nhất. Nhân thêm γ < 1 thì vector co lại thật sự.
- **Từng bước:**
  - Mỗi hàng của P có phần tử không âm, tổng không quá 1, nên mỗi thành phần của Px là một trung bình có trọng số và không vượt max|x_i|.
  - Hiệu hai nghiệm x thỏa x = γPx, nên max|x_i| ≤ γ·max|x_i|. Vì γ < 1, x = 0.
  - v_π thỏa hệ, nên nó là nghiệm duy nhất.
- **Chỗ hở:** từ "hệ thuần nhất chỉ có nghiệm 0" suy ra "I − γP khả nghịch" (vì ma trận vuông) thì trang không nói. Lời giải "dòng (2)" không kèm lý do (γ = 1 thì bất đẳng thức chỉ còn ‖x‖ ≤ ‖x‖, không ép x = 0).

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ trang không đủ |
|---|---|---|
| (P_π)_ij = Σ_a π(a\|s_i) p(s_j\|s_i,a) (L03-3-03) | Xác suất chính sách chọn a nhân xác suất môi trường đưa sang s_j, cộng theo a: xác suất đi từ s_i sang s_j trong một bước | s_j chỉ gồm trạng thái không kết thúc. Điều này không ghi trên trang. |
| (r_π)_i = Σ_a π(a\|s_i) r(s_i,a) (L03-3-03) | Thưởng một bước trung bình theo chính sách. Ví dụ chọn đều ở Mát: ½·1 + ½·2 = 1,5 | Đủ |
| v_π = r_π + γP_π v_π (L03-3-04) | (1) thưởng một bước. (2) γ nhân trung bình giá trị trạng thái kế. Hàng i chính là phương trình Bellman tại s_i | P v = (3; 3) không được ghi, nên số hạng (2) chưa có số riêng. Không nối hàng M với phương trình v(M) ở L03-3-01. |
| (I − γP_π)v_π = r_π (L03-3-04) | Chuyển vế để được một hệ tuyến tính | Ký hiệu I (ma trận đơn vị) không được nhắc |
| v_π = Σ_k γ^k P_π^k r_π (L03-3-05) | (1) trọng số chiết khấu của bước k. (2) chuyển k bước | **Không rút ra được từ trang chiếu (L03-3-05):** P^k r là thưởng kỳ vọng ở bước k+1. Vì sao P^k là "chuyển k bước" cũng không được nói. |
| ‖P x‖∞ ≤ ‖x‖∞ (L03-3-06) | Trung bình có trọng số (tổng trọng số ≤ 1) không vượt thành phần lớn nhất | Đủ, nhưng chỉ có chữ, không có hình |
| (I − P_πch)𝟏 = 𝟎 (L03-3-07) | Có một vector khác 0 bị ma trận đưa về 0, nên ma trận không khả nghịch | "Suy biến" chưa được định nghĩa. Vì sao chọn 𝟏 (mọi tổng hàng bằng 1 khi không có kết thúc) thì phải tự nối với L03-3-02. Không nói rằng lợi tức 1 + 1 + ⋯ không hữu hạn. |
| v_πnh = (−6; −10) (L03-3-07) | Luôn nhanh, γ = 1: mọi lượt đều kết thúc nên hệ vẫn có nghiệm | **Dễ nhầm:** dòng không ghi γ = 1. Sinh viên vừa thấy luôn nhanh có (−⅔; −10) với γ = ½ ở L03-1-05. |

---

## Kiểm trình tự NT-RL-14 cho Bài 03 (mười bước, vòng rút gọn của bài khái niệm)

| Bước | Trang | Tình trạng |
|---|---|---|
| 1. Bài toán và giới hạn Bài 02 để lại | L03-1-05 (ô chọn đều "?", "chưa tính được") | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08 (Szepesvári 2010; Bertsekas 2020) | Đạt. Trang Vấn đề trung tâm L03-1-07 xen giữa bước 2 và 3, thuộc khung mở đầu nên chấp nhận được. |
| 4. Tính chất của bài toán | Mạch 2 (phương trình Bellman), **mạch 3** (tuyến tính, nghiệm duy nhất khi γ < 1) | Đạt. Mạch 3 đúng vai "tính chất" sinh ra thuật toán. |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Trang cài đặt (không mã) | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Bài tập | L03-4-10; bài tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối | Đạt |

Các yêu cầu riêng, xét trên mạch 3:
- **Trình tự trong mạch khái niệm** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra). Phần định nghĩa đi đúng: L03-3-01 nêu vấn đề, L03-3-02 cho trực giác và ví dụ có số, L03-3-03 phát biểu. Hai chỗ lệch:
  - **Định lý ở L03-3-05** phát biểu trước, trực giác và ví dụ đến sau. Không có ví dụ có số nào cho thấy "đúng một nghiệm" là vấn đề trước khi định lý xuất hiện; phản ví dụ chỉ đến ở L03-3-07.
  - **Bước "vận dụng"** chỉ làm trên π₁ và luôn nhanh, hai trường hợp đã biết đáp số. Trường hợp mở mạch (chọn đều) không được đưa vào dạng ma trận và không được kết luận "có đúng một nghiệm".
- **Câu hỏi:** có ở L03-3-06 và L03-3-08. Đạt.
- **Ranh giới với Bài 02:** không định nghĩa lại MDP, lợi tức, v_π, q_π. Đạt. Riêng **Lưu ý ở L03-3-07** ("mọi lượt chắc chắn kết thúc thì hệ vẫn có một nghiệm") là một khẳng định tổng quát nằm ngoài giả thiết chung γ < 1, không có chứng minh, không dẫn nguồn.

---

## Điểm mạnh

- L03-3-02 là trang tốt nhất của mạch. Hình "mỗi cạnh một ô" đặt đồ thị cạnh lưới P và có cột tổng hàng, nên sinh viên tự dựng được ma trận. Ý "trạng thái kết thúc làm tổng hàng nhỏ hơn 1" có ngay ví dụ (hàng Nóng (0; 0) của luôn nhanh).
- Số liệu nhất quán với các mạch trước: (¾; ¼) và 1,5 ở L03-3-03 khớp phân phối S₁ của chọn đều ở L03-1-09; (3,5; 2,5) khớp mạch 2.
- Câu hỏi ở L03-3-06 ("γ = 1, dòng nào hỏng?") nối ngay sang phản ví dụ L03-3-07. Đây là cách kiểm giả thiết đúng tinh thần học phần.
- L03-3-08 (chuỗi Neumann không âm) chuẩn bị đúng cho dòng (4) và Lưu ý của L03-6-06. Max norm ở L03-3-06 là thứ KIỂM-PHẦN-DƯ dùng lại. Tổng hàng ≤ 1 là phép kiểm trong LẬP-HỆ.

---

## Điểm trừ

| # | Trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|---|
| 1 | L03-3-01 | Ý đồ của mạch; Mạch dẫn dắt | "Cần … điều kiện có đúng một nghiệm" không có lý do. Sinh viên chưa thấy hệ có thể vô nghiệm hay nhiều nghiệm, và chưa thấy vì sao điều đó làm hỏng việc tính v_π. | Thay dòng bấm 2 bằng: "Hệ vô nghiệm hay nhiều nghiệm thì giải hệ không cho v_π: cần dạng chung và điều kiện có đúng một nghiệm." (~20 âm tiết; trang vẫn dưới trần 40) |
| 2 | L03-3-05 | Liên kết ví dụ–toán; Hiểu trực quan; Trực quan hóa | P^k r không được gọi là thưởng kỳ vọng ở bước k+1. Chuỗi Neumann chỉ có công thức, không có hình, nên không nối được với hình phân phối theo bước ở L03-1-09. | Đổi chú giải thành "(2)·r: thưởng kỳ vọng sau k bước". Thay khối "Ý nghĩa:" bằng hình (mô tả ở đề xuất A). |
| 3 | L03-3-05 | Mạch dẫn dắt (lệch trình tự NT-RL-14) | Định lý phát biểu trước, trực giác và ví dụ đến sau. | Đặt hình chuỗi thưởng theo bước (đề xuất A) và dòng trực quan **trên** hộp Định lý, theo thứ tự hiện: hình → trực quan → định lý. |
| 4 | L03-3-08 (và cả mạch) | Mạch dẫn dắt (thiếu bước "vận dụng") | Mở mạch bằng chọn đều nhưng không kết luận gì về chọn đều. Vận dụng chỉ làm trên chính sách đã biết đáp số. | Thay dòng bấm 2 bằng: "Chọn đều: tổng hàng ≤ 1, γ = ½ nên ô "?" có đúng một giá trị; chưa có thủ tục giải hệ n ẩn." Không giải hệ ở đây, vì L03-4-09 đã giải. |
| 5 | L03-3-03 | Liên kết ví dụ–toán | 𝒮 = {s₁,…,sₙ} không nói là các trạng thái không kết thúc, trong khi L03-3-02 đã bỏ Q khỏi ma trận. | "Với 𝒮 = {s₁,…,sₙ} các trạng thái không kết thúc …" |
| 6 | L03-3-04 | Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán | "Chứng minh. Đổi thứ tự hai tổng." quá cô đọng: không biết hai tổng nào, cũng không thấy vì sao cột Q biến mất. Số hạng γPv không có số riêng. Hàng M chưa được nối với phương trình của L03-3-01. | Thêm ngoặc dưới P v ghi "(3; 3): trung bình giá trị kế". Viết lại chứng minh bằng lời (đề xuất C). |
| 7 | L03-3-07 | Liên kết ví dụ–toán; Mạch dẫn dắt | (a) v_πnh = (−6; −10) không ghi γ = 1, dễ lẫn với (−⅔; −10). (b) Tiêu đề "hệ suy biến khi γ = 1" nói quá: chính Lưu ý trên trang cho thấy luôn nhanh không suy biến. (c) Thứ tự hiện ngược với bố cục: Lưu ý và ma trận hiện ở bấm 1, dòng "vô nghiệm" nằm phía trên lại hiện ở bấm 2. | (a) Ghi "(γ = 1)" cạnh v_πnh. (b) Đổi tiêu đề: "Ví dụ: γ = 1, luôn chậm suy biến". (c) Cho "vô nghiệm" hiện ở bấm 1, Lưu ý và ma trận ở bấm 2. |
| 8 | L03-3-07 | Trực quan hóa | Sự khác nhau giữa luôn chậm (vòng kín, không tới Q, lợi tức không hữu hạn) và luôn nhanh (mọi đường tới Q) chỉ đọc được qua ma trận. | Thêm hình so sánh hai đồ thị (đề xuất D) |
| 9 | L03-3-06 | Trực quan hóa; Cân bằng trực giác–chứng minh | Quá trình "co" chỉ có chữ. Bước "hệ thuần nhất chỉ có nghiệm 0 ⇒ khả nghịch" bị bỏ qua. Lời giải "dòng (2)" không có lý do. | Thêm hình (đề xuất B). Thêm "Lời giải: dòng (2): γ = 1 chỉ còn ‖x‖ ≤ ‖x‖." |
| 10 | L03-3-02 | Trực quan hóa | Cạnh không có tên hành động. Ô r không có đường tính. Q không có ghi chú "không hàng, không cột". Dòng cuối chạm chân trang. | Xem đề xuất E |

**Lưu ý nhỏ (không trừ điểm):**
- L03-3-08: các đáp án ghi a., b., c. nhưng lời giải ghi "(B)". Nên thống nhất, và thêm lý do: "mỗi số hạng γ^k P^k r ≥ 0".
- L03-3-05: "Ý nghĩa:" nằm lệch bên trái của khối công thức. Nếu giữ khối này thì nên đổi nhãn thành "Ví dụ.".
- L03-3-03: Trực quan (bấm 2) nằm trên Ví dụ (bấm 1). Nên đảo vị trí cho khớp thứ tự hiện.

---

## Đề xuất trình bày (theo thứ tự ưu tiên; không thêm trang, deck giữ 69/72)

**A. L03-3-05: hình "chuỗi Neumann = tổng thưởng kỳ vọng từng bước"**
- **Nguồn hình:** dùng lại dải phân phối trạng thái theo bước của L03-1-09, hàng π₁, xuất phát ở Mát.
- **Các cột k = 0, 1, 2, 3, …:**
  - Hàng trên: thanh phân phối (M 1), (M ½, N ½), (M ½, N ½), …
  - Hàng giữa: thưởng kỳ vọng 2; 1,5; 1,5; 1,5, ghi nhãn "P^k r".
  - Hàng dưới: nhân trọng số γ^k = 1; ½; ¼; ⅛ được các khối 2; 0,75; 0,375; 0,1875, xếp chồng thành một cột cao 3,5 có nhãn "v_π₁(M) = 3,5".
- **Hàng phụ mờ cho chọn đều:** thưởng kỳ vọng 1,5; 0; −3/16; …, tổng ghi "?", nhãn "thưởng đổi theo bước: không còn chuỗi hình học".
- **Chữ trên trang:** dòng trực quan đổi thành "Giá trị = thưởng kỳ vọng từng bước, nhân γ^k" và đặt trước Định lý. Câu "Thế phương trình vào chính nó…" chuyển sang L03-3-06, làm dòng giải thích cho đẳng thức chuỗi. Bỏ khối "Ý nghĩa:" để trang giữ dưới trần 30 của trang có hình.
- **Tác dụng:** sinh viên tự kể được "giá trị = tổng thưởng kỳ vọng có chiết khấu", thấy chuỗi hình học của Bài 02 là trường hợp riêng, và thấy vì sao chọn đều cần giải hệ.

**B. L03-3-06: hình "nhân P không vượt max, nhân γ thì co"**
- **Thành phần:** ba nhóm thanh.
  - |x_M|, |x_N| với vạch đứt ngang "max".
  - |(Px)_i|, có chú thích "trung bình, trọng số ≥ 0, tổng ≤ 1", luôn nằm dưới vạch max.
  - |(γPx)_i| nằm dưới vạch thứ hai "γ·max", có mũi tên "co γ".
- **Chữ đi kèm:** câu chốt "x = γPx mà x ≤ γ·max ⇒ max = 0". Thêm dòng "Ma trận vuông, hệ thuần nhất chỉ có nghiệm 0: khả nghịch".
- **Giữ trần 40:** dòng giải thích (1) rút còn "Hàng: trung bình, trọng số tổng ≤ 1", vì hình đã mang ý này.

**C. L03-3-04: nối dạng ma trận với hệ ban đầu**
- Trong khối thay số, khoanh hàng Mát và ghi nhãn "= phương trình tại Mát của hệ ban đầu". Ngoặc dưới ½P v ghi "½·(3; 3)".
- Thay câu chứng minh: "Chứng minh. Gom các số hạng theo trạng thái kế: hệ số của v(s_j) là (P_π)_ij; Q có v = 0 nên không có cột." (≤ 4 ký hiệu nội dòng)

**D. L03-3-07: hình so sánh hai chính sách khi γ = 1**
- **Trái, "luôn chậm":** Mát có vòng tự 1·+1, Nóng có ½·+1 về Mát và ½·+1 ở lại; Q xám, không có cạnh nào đi vào. Chú thích "lợi tức 1 + 1 + 1 + ⋯ không hữu hạn: vô nghiệm".
- **Phải, "luôn nhanh":** Mát có ½·+2 ở lại và ½·+2 sang Nóng; Nóng có 1·−10 sang Q. Chú thích "mọi lượt tới Q: v = (−6; −10)".
- **Tác dụng:** hình thay lời cho Lưu ý. Phần chữ chỉ còn: dòng (2) hỏng thì *lập luận* mất, còn kết luận có thể sai (trái) hoặc vẫn đúng (phải).

**E. L03-3-02: làm hình đọc được một mình**
- Ghi "nhanh" trên các cạnh từ Mát, "chậm" trên các cạnh từ Nóng.
- Ô r hàng M ghi nhỏ "½·2 + ½·2", ô hàng N ghi "½·1 + ½·1".
- Dưới ô Q ghi "kết thúc: không hàng, không cột (v = 0)".
- Bỏ khối $$P_{π₁} = …, r_{π₁} = …$$ trùng với lưới (hoặc thêm dấu ngoặc ma trận quanh lưới) để dòng cuối không chạm chân trang.

**F. L03-3-08 và L03-3-00**
- L03-3-08: sửa như điểm trừ 4 để đóng vòng chọn đều.
- L03-3-00: đổi cụm từ khóa thành "hệ có thể suy biến khi γ = 1", cho khớp với Lưu ý.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Có một câu hỏi nội dung về ranh giới. Lưu ý ở L03-3-07 ("mọi lượt chắc chắn kết thúc thì hệ vẫn có một nghiệm") nằm ngoài giả thiết chung γ < 1 của bài. Tác giả muốn:
- (a) thu hẹp thành nhận xét riêng về luôn nhanh;
- (b) giữ dạng tổng quát và thêm nguồn (chẳng hạn Bertsekas về chính sách luôn kết thúc);
- hay (c) để toàn bộ ý này trong ghi chú bài giảng?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần dạng chung (chọn đều, L03-3-01), nhưng lý do cần nghiệm *duy nhất* và kết luận cho chọn đều không rút ra được từ trang (L03-3-01, L03-3-08). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được cách lập P, r và ý chứng minh co, nhưng bước then chốt "P^k r là thưởng kỳ vọng sau k bước" của chuỗi Neumann chỉ có công thức (L03-3-05). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang nối tiếp hợp lý nhưng lệch trình tự ở L03-3-05 (phát biểu trước trực giác), thiếu bước vận dụng trên chọn đều (L03-3-08), thứ tự hiện ngược ở L03-3-07. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình L03-3-02 mang ý chính, nhưng chuỗi Neumann, phép co và so sánh luôn chậm/luôn nhanh (L03-3-05…07) chỉ có công thức và chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: hầu hết công thức có dòng thay số của xe đua, còn P^k r và γPv chưa có nghĩa hay số riêng trên trang (L03-3-05, L03-3-04), và v_πnh không ghi γ = 1 (L03-3-07). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý có trực quan, ý tưởng chứng minh và phản ví dụ, nhưng chứng minh mệnh đề dạng ma trận chỉ là một cụm từ và bước "nhân chỉ có nghiệm 0 ⇒ khả nghịch" bị bỏ (L03-3-04, L03-3-06). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: tổng hàng ≤ 1, nghiệm duy nhất khi γ < 1 và chuẩn cực đại đều được LẬP-HỆ, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ dùng lại, nhưng quy tắc "trạng thái kết thúc không có cột" chưa nằm trong định nghĩa (L03-3-03). |
