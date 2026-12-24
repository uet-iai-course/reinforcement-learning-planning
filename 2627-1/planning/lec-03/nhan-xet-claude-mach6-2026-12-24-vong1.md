# Nhận xét của Claude CLI (thay Codex): mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 14 trang (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phương trình Bellman tối ưu" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/6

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 6 "Phương trình Bellman tối ưu" (L03-6-00 … L03-6-13)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 5 cho thấy trong bốn chính sách tất định, $\pi_1$ lớn nhất ở cả hai trạng thái. Nhưng "tối ưu" nghĩa là không kém vô số chính sách, kể cả các chính sách ngẫu nhiên trong hình vuông, còn giải hệ cho từng chính sách chỉ chạm được bốn góc (L03-6-01). Phần này thay "trung bình theo $\pi$" bằng "cực đại theo hành động" để được phương trình Bellman tối ưu (L03-6-02). Sau đó nó kiểm rằng giá trị của $\pi_1$ thỏa phương trình (L03-6-03) và phát biểu định lý: giá trị nào thỏa phương trình thì chính sách tham lam theo giá trị đó là tối ưu (L03-6-05). Nhờ vậy $\pi_1$ được chứng nhận trên mọi chính sách (L03-6-08). Mạch dừng ở giới hạn: có cực đại nên không giải được bằng GIẢI-TUYẾN-TÍNH, chỉ kiểm được một ứng viên có sẵn (L03-6-09, L03-6-13).

**Không rút ra được từ trang chiếu (L03-6-01 → L03-6-02):** kế hoạch "đoán một ứng viên rồi kiểm". Chữ "ứng viên" xuất hiện ở 6-02 mà chưa trang nào nói vì sao lại đem $v_{\pi_1}$ thế vào phương trình của $v_*$.

### 2. Phương pháp xuất hiện

**(a) Chứng nhận tối ưu (kiểm phương trình tối ưu), L03-6-03, 6-05, 6-06, 6-08**
- *Ý tưởng:* không so với từng chính sách, chỉ kiểm xem một giá trị đề xuất có "tự khớp khi luôn chọn hành động tốt nhất" hay không.
- *Các bước bằng lời:*
  - Có sẵn một giá trị đề xuất cho mỗi trạng thái.
  - Với mỗi cặp trạng thái–hành động, lấy thưởng một bước cộng giá trị đề xuất của trạng thái kế (đã chiết khấu), rồi lấy trung bình theo phản hồi của môi trường. Đây là TÍNH-Q của mạch 4.
  - Ở mỗi trạng thái, lấy số lớn nhất và so với giá trị đề xuất.
  - Nếu bằng nhau ở mọi trạng thái, chính sách chọn hành động lớn nhất là tối ưu.
- *Vì sao giải được vấn đề:*
  - Chính sách tham lam nhận đúng giá trị đề xuất làm giá trị của nó.
  - Chính sách nào khác cũng chỉ trộn các giá trị hành động ở mỗi bước, mà trung bình thì không vượt cực đại.
  - Cộng phần thua qua mọi bước thì vẫn không vượt. **Không rút ra được từ trang chiếu (L03-6-06):** ý "cộng qua mọi bước" chỉ có ở công thức dòng (4) và nhãn "Neumann". Trang không nói $u$ là phần thua ở mỗi bước, bị chiết khấu và cộng dồn.
  - **Không rút ra được (L03-6-06):** dòng (1) suy ra "$v=v_\pi$" nhờ nghiệm duy nhất của mạch 3, nhưng nhãn chỉ ghi "tham lam".
  - **Không rút ra được (L03-6-06):** đẳng thức thứ hai ở dòng (3) cần phương trình Bellman của $\pi'$, mà trang không nhắc.
- *Khác phương pháp trước:* ĐÁNH-GIÁ-GIẢI-HỆ giải một hệ cho một chính sách. Phép kiểm này chỉ cần một lần TÍNH-Q và một phép lấy cực đại, phủ được cả chính sách ngẫu nhiên, nhưng phải có sẵn ứng viên.

**(b) Đọc chính sách từ $q_*$, L03-6-04, 6-07, 6-08**
- Ở mỗi trạng thái, chọn ô lớn nhất trong hàng của bảng $q_*$. Không cần hàm động lực, vì $q_*$ đã gói phần trung bình theo môi trường. Điểm khác với đọc từ $v_*$: không phải tính lại tổng theo $p$. Phần này kể lại được.

**(c) Giải trực tiếp phương trình tối ưu (giới hạn), L03-6-09**
- Kể lại được: vế phải ở Mát là đường bao trên của hai đường thẳng, có chỗ gãy; nghiệm là giao điểm với $y=x$.
- **Không rút ra được (L03-6-09):**
  - Vì sao chỗ gãy làm GIẢI-TUYẾN-TÍNH không dùng được, và vì sao "mỗi nhánh một hệ" dẫn tới phải thử $|\mathcal A|^n$ hệ, mỗi hệ tốn khoảng $\tfrac23 n^3$. Bảng bên phải gồm ba hàng rời, không có câu nối.
  - Số "gãy 6,5" không có đường tính, vì phương trình hai đường không ghi trên hình.

### 3. Công thức chính

- **Phương trình Bellman tối ưu (L03-6-02):**
  - $v_*(s)$: giá trị tốt nhất xuất phát từ $s$.
  - $\max_a$ (1): chọn hành động tốt nhất, thay cho trung bình theo $\pi$.
  - $\sum p$ (2): môi trường vẫn ngẫu nhiên nên lấy trung bình theo trạng thái kế và thưởng.
  - $r$: thưởng một bước. $\gamma v_*(s')$: giá trị tốt nhất từ trạng thái kế, đã chiết khấu.
  - Thay số trên cây: lá 2,75; 3,75; 3,25 → chấm 2,75; 3,5 → gốc 3,5. Kể lại được.
  - Chỗ còn thiếu: cây trái "trung bình theo π" không có trọng số bằng số và không có giá trị ở gốc, nên không thấy trung bình thua cực đại bao nhiêu.
- **Chính sách tham lam (L03-6-04):** $\arg\max$ là tập hành động đạt cực đại; $\pi$ chỉ đặt xác suất trong tập này. Kể lại được, nhưng trang không có ví dụ; sinh viên phải tự nối với "đạt tại nhanh/chậm" ở 6-03.
- **Định lý chứng nhận (L03-6-05):** (a) giá trị của chính sách tham lam bằng ứng viên; (b) mọi chính sách khác không hơn ứng viên ở trạng thái nào; (c) ứng viên chính là $v_*$. Kể lại được.
- **Ý tưởng chứng minh (L03-6-06):**
  - $r_\pi$, $P_\pi$ đã có ở mạch 3.
  - Dòng (2) có thay số: $3{,}125\le3{,}5$.
  - **Không rút ra được:** $u$ và $\sum_k\gamma^kP_{\pi'}^ku$ đo gì trên xe đua. Trang không có $u$ bằng số, cũng không có $v-v_{\pi'}$ bằng số.
- **Phương trình cho $q_*$ (L03-6-07):** kể lại được; dòng thay số nằm ở bảng 6-08.
- **$\gamma=0{,}9\Rightarrow v_*=(15{,}5;14{,}5)$ (L03-6-08): không rút ra được.** Không có đường tính, không thấy vì sao $\pi_1$ vẫn tham lam.
- **Câu hỏi chi phí mỗi bước (L03-6-10): không rút ra được.**
  - "Trừ 13" vào thưởng hay vào giá trị?
  - Ứng viên $(-\tfrac{67}3;-23)$ lấy từ đâu?
  - "Cả ở Mát" không có phép tính.
  - Vì sao chi phí làm đổi chính sách tối ưu? Lý do là trạng thái kết thúc chặn chi phí, nhưng trang không nói.
- **Lời giải bài tập (L03-6-13):**
  - $v_{\pi_{\text{trai}}}(g)=1/(1-\gamma^2)$ kể lại được: thưởng 1, rồi 0, sau hai bước về gốc nên nhân $\gamma^2$.
  - **Không rút ra được:** dòng hiệu $q$ đóng vai trò gì. Việc hiệu không chứa $v(g)$ chính là lý do kết luận được trên mọi chính sách (nối với định lý), nhưng trang không nói.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

Phần này chỉ để đối chiếu. Điểm chỉ chấm mạch 6.

| Bước | Vị trí | Nhận xét |
|---|---|---|
| Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 | Đạt: giá trị của chính sách tổng quát chưa tính tay được |
| Ví dụ chung | L03-1-06 xe đua, năm chính sách, nguồn CS188 | Đạt |
| Ứng dụng có nguồn | L03-1-08 tồn kho (Szepesvári), backgammon (Bertsekas) | Đạt |
| Tính chất | mạch 2, mạch 3 | Đạt |
| Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| Listing, hàm con có tên | L03-4-02, 4-03 | Đạt |
| Chạy tay hiện dần | L03-4-04 → 4-06 | Đạt |
| Cài đặt (không mã) | L03-4-07 | Đạt |
| Hội tụ | L03-4-08 | Đạt |
| Cải tiến (rút gọn) | mạch 5–6 (thẻ "cải tiến" ở 7-01) | Có ý tưởng (6-02), một bước tính tay (6-03), đánh giá một dòng (6-09); không có listing hay dòng đổi (bài khái niệm không bắt buộc, xem Câu hỏi cho tác giả) |
| Bài tập | 4-10, 6-11; bài tổng hợp có lời giải ở 6-12/6-13, cuối mạch nội dung cuối | Đạt |

**Trình tự trong mạch 6** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- Vấn đề ở 6-01: đạt.
- 6-02: công thức và nhãn (1), (2) hiện ngay, còn "Trực quan." ở bấm 2. Ví dụ có số đầy đủ lại nằm ở trang sau (6-03). Đây là **lệch**.
- 6-04: định nghĩa không có ví dụ đi kèm.
- 6-05: định lý phát biểu trước trực giác. Trực giác "trung bình ≤ cực đại" chỉ xuất hiện như nhãn một dòng chứng minh ở 6-06.
- Vận dụng ở 6-08, kiểm tra ở 6-10: đạt.
- "Câu hỏi:" ở 6-10: đạt.

**Ranh giới với Bài 02:** đạt.
- Mạch 6 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- "Giả thiết chung" (MDP hữu hạn, chính sách dừng, $\gamma<1$) được nêu ở 6-05, 6-07, 6-11.
- Sự tồn tại nghiệm chỉ dẫn nguồn (Szepesvári, 2010) ở 6-05, không chứng minh.

---

## Phân tích từng trang và đề xuất

**L03-6-01.** Hình vuông chính sách tốt: nó cho thấy "vô số" là phần trong, liệt kê chỉ chạm bốn góc.
- *Thiếu:* trang chưa nêu kế hoạch của mạch.
- *Đề xuất:* thay dòng cuối bằng "Liệt kê chỉ chạm bốn góc; cần kiểm một ứng viên $v$, không giải từng hệ." Số âm tiết khoảng 29, dưới trần 30.
- *Văn phong:* "Tối ưu:" không thuộc danh sách nhãn được phép. Nên viết "Chính sách tối ưu không kém vô số chính sách."

**L03-6-02.**
- *Thứ tự hiện:* đổi lại thành cây (lượt 0) → "Trực quan. Bước sau tối ưu, bước đầu chọn cực đại." → công thức với nhãn (1), (2).
- *Hình:* cây trái dùng chọn đều, ghi trọng số ½, ½ trên hai nhánh và "= 3,125" ở gốc. Cây phải giữ "= 3,5". Giữa hai cây ghi "3,125 ≤ 3,5". Như vậy hình đã mang luôn dòng (2) của chứng minh ở 6-06.
- *Nhãn:* sửa "tại v = (3,5; 2,5)" thành "ứng viên v = v_π1".
- *Bỏ dòng "Tại Nóng…":* bảng 6-03 đã tính lại đúng hai hành động này, nên dòng này thừa. Bỏ đi cũng hạ số âm tiết, hiện khoảng 29/30.

**L03-6-03.**
- Tô vàng ô lớn nhất của mỗi trạng thái, như bảng ở 6-08, để thấy ngay hành động tham lam.
- Thay "Vậy ứng viên thỏa phương trình." bằng "Kết luận: phần dư $\max_a q(s,a)-v(s)$ bằng 0 ở cả hai trạng thái." Câu này nối với KIỂM-PHẦN-DƯ đã học.

**L03-6-04.** Thêm ở bấm 2: "Ví dụ. Tham lam theo $v_{\pi_1}$: nhanh ở Mát, chậm ở Nóng, chính là $\pi_1$." Trang đang thưa, còn chỗ.

**L03-6-05.** Thêm trước định lý: "Trực quan. Trộn hành động chỉ cho trung bình các $q$, không vượt cực đại; mỗi bước thua một phần không âm." Dòng này ngắn, trang vẫn dưới trần.

**L03-6-06.** Đây là chỗ cần sửa nhiều nhất.
- *Nhãn:* sửa "(1) tham lam" thành "(1) tham lam, nghiệm duy nhất". Sửa "(3) $u$: phần dư của $\pi'$" thành "(3) $u$: phần dư của $\pi'$, trừ hệ Bellman của $\pi'$". Không thêm ký hiệu nội dòng nào.
- *Thay dòng thay số (2):* con số 3,125 đã chuyển sang hình 6-02. Thay bằng một hình nhỏ "thua từng bước":
  - Trục ngang là các bước 0, 1, 2, …
  - Ở mỗi bước có một cột "$u\ge0$", thấp dần theo $\gamma^k$.
  - Ngoặc ôm tất cả các cột, ghi "$v-v_{\pi'}$".
- *Kèm một dòng thay số cho chọn đều:*
  $u=(0{,}375;\,6{,}25)\ge0\ \Rightarrow\ v-v_{\text{đều}}\approx(2{,}09;\,7{,}44)\ge0$.
  - Cách ra $u$: ở Mát $3{,}5-3{,}125$; ở Nóng $2{,}5-\tfrac12(2{,}5-10)$.
  - Kết quả khớp $v_{\text{đều}}\approx(1{,}41;-4{,}94)$ ở L03-4-09. Tôi đã kiểm: $(I-\tfrac12P)(2{,}09;7{,}44)\approx(0{,}375;6{,}25)$.
  - Dòng này cho mọi dòng (1)–(4) một con số trên ví dụ chung, và đóng lại ô "?" từ mạch mở đầu.

**L03-6-07.** Trang ổn.

**L03-6-08.**
- *Dòng $\gamma=0{,}9$:* hoặc thêm "$q(\mathrm M,\mathrm{ch})=14{,}95<15{,}5$; $q(\mathrm N,\mathrm{nh})=-10<14{,}5$", hoặc bỏ cả dòng. Hiện dòng này lạc mạch.
- *Hình:* ghi ở tâm "chọn đều ≈ (1,41; −4,94)" để mũi tên "≤ π1" có số cụ thể.

**L03-6-09.**
- *Mật độ:* khoảng 34 âm tiết, vượt trần 30 của trang có hình.
- *Câu dẫn:* thay bằng "Cực đại làm vế phải gãy khúc; GIẢI-TUYẾN-TÍNH không áp được."
- *Bảng:* rút còn ba hàng: "Số hệ phải thử | $|\mathcal A|^n$ (xe đua 4)", "Mỗi hệ | $\tfrac23n^3$, cần $p$", "Backgammon | $10^{20}$ trạng thái". Tổng khoảng 29 âm tiết.
- *Hình:* ghi phương trình hai đường ("chậm: 1 + x/2", "nhanh: 2,625 + x/4") để số 6,5 có đường tính.

**L03-6-10.**
- *Đề bài:* sửa thành "Mỗi thưởng trừ 13; $v$ của luôn nhanh (ĐÁNH-GIÁ-GIẢI-HỆ): $(-\tfrac{67}3;-23)$."
- *Lời giải:* thay công thức hiển thị bằng bảng $2\times2$ giá trị $q$, vì số trong ô bảng không tính âm tiết. Mát: chậm ≈ −23,17, **nhanh ≈ −22,33**. Nóng: chậm ≈ −23,33, **nhanh −23**.
- *Thêm diễn giải:* "Diễn giải: luôn chậm tốn mãi, $-12/(1-\tfrac12)=-24<-23$: kết thúc sớm đỡ tốn."

**L03-6-13.**
- Bỏ "Trạng thái khác chỉ có một hành động.", vì 6-12 đã nói.
- Rút câu mở thành "Lời giải: Bellman tại gốc, hai bước:".
- Thêm "Diễn giải: $1-2\gamma$ không chứa $v(g)$; định lý chứng nhận cả chính sách trộn." Tổng vẫn khoảng 40/40.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** L03-6-01/6-02 không nêu kế hoạch "đoán ứng viên → kiểm" (xem phần Kể lại, ý 1).
- **Hiểu trực quan thuật toán:**
  - L03-6-06: bước then chốt (thua từng bước rồi cộng dồn) chỉ có công thức.
  - L03-6-09: lý do "gãy → không giải tuyến tính → $|\mathcal A|^n$ hệ" phải tự suy.
- **Mạch dẫn dắt:**
  - L03-6-02: phát biểu hiện trước trực giác và trước ví dụ có số. **Lệch trình tự.**
  - L03-6-02/6-03: phép tính ở Nóng bị lặp.
  - L03-6-04: định nghĩa không có ví dụ.
  - L03-6-05: định lý đứng trước trực giác. **Lệch trình tự.**
  - L03-6-08: dòng $\gamma=0{,}9$ lạc mạch.
  - L03-6-10: tình huống mới không được dẫn vào.
  - L03-6-13: lời giải liệt kê hai chính sách mà không nói vì sao kết luận được trên mọi chính sách.
- **Trực quan hóa:**
  - Quá trình cộng dồn ở L03-6-06 viết bằng chữ, không có hình.
  - Cây trái ở L03-6-02 thiếu số.
  - Hình ở L03-6-09 thiếu phương trình hai đường, và trang vượt trần âm tiết.
  - L03-6-10 chỉ có chữ.
- **Liên kết ví dụ–toán:**
  - $u$ và $\sum\gamma^kP^ku$ ở L03-6-06 không có số.
  - Không có đường tính cho $(15{,}5;14{,}5)$ ở L03-6-08 và cho $(-\tfrac{67}3;-23)$ ở L03-6-10.
- **Cân bằng trực giác–chứng minh:** định lý chứng nhận (L03-6-05) có ý tưởng chứng minh, nhưng thiếu trực giác trên ví dụ cho phần cộng dồn.
- **Từ lý thuyết đến thuật toán:**
  - Phép kiểm rải ở 6-03, 6-04, 6-08, chưa gom thành một quy trình gắn với định lý.
  - Mối nối "mỗi nhánh một hệ → $|\mathcal A|^n$" ở L03-6-09 còn ngầm.

## Câu hỏi cho tác giả

1. Sơ đồ ở L03-7-01 gắn thẻ "cải tiến" cho khối Bellman tối ưu. Nếu tính như một cải tiến rút gọn, NT-RL-14 đòi listing hoặc dòng đổi được tô. Quyết định NT-RL-17 miễn điều này cho bài khái niệm, nên tôi không trừ điểm. Tác giả có muốn thêm một khối `<pre>` 5 dòng KIỂM-TỐI-ƯU không? Khối gồm: TÍNH-Q; $e\leftarrow\max_s|\max_a q-v|$ (dòng đổi từ KIỂM-PHẦN-DƯ, được tô); báo lỗi nếu $e>\eta$; đọc $\arg\max_a q$. Có thể đặt ở 6-08 thay cho dòng $\gamma=0{,}9$, nên không thêm trang (deck hiện 69/72).
2. Bài tổng hợp 6-12/6-13 dùng một MDP ba trạng thái và tính tay đầy đủ, khác ví dụ chung. Tôi coi đây là bài lấy từ tệp bài tập nên không trừ theo TB25. Tác giả có muốn bài tổng hợp đặt trên xe đua không (ví dụ: "với chi phí $c$ mỗi bước, từ $c$ nào luôn nhanh tối ưu")?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8–9: thấy rõ vì sao cần (6-01) và giới hạn (6-09, 6-13), nhưng kế hoạch "đoán ứng viên rồi kiểm" phải suy từ ngoài trang. |
| Hiểu trực quan thuật toán | 8 | 8: phép kiểm kể được bằng lời và có lý do, nhưng bước then chốt (thua từng bước, cộng dồn qua Neumann, 6-06) chỉ có công thức. |
| Mạch dẫn dắt | 7,5 | 7–8: các trang đúng, nhưng phát biểu đi trước trực giác ở 6-02 và 6-05, 6-02/6-03 lặp phép tính, 6-08 và 6-10 chuyển ý thiếu lý do. |
| Trực quan hóa | 8 | 8: hình vuông, cây và đồ thị gãy mang ý chính, nhưng quá trình cộng dồn ở 6-06 vẫn viết bằng chữ và hình 6-09 thiếu phương trình hai đường. |
| Liên kết ví dụ–toán | 8 | 8: phương trình tối ưu nối từng số hạng với cây và bảng, còn $u$ và $\sum\gamma^kP^ku$ (6-06) cùng các số ở 6-08, 6-10 không có dòng thay số. |
| Cân bằng trực giác–chứng minh | 8 | 8: có ý tưởng chứng minh và dẫn nguồn sự tồn tại nghiệm đúng luật, nhưng định lý chứng nhận thiếu trực giác trên ví dụ cho phần cộng dồn. |
| Từ lý thuyết đến thuật toán | 8 | 8: thấy định lý sinh ra phép kiểm (TÍNH-Q rồi lấy cực đại), nhưng các bước chưa được gom lại và mối nối "mỗi nhánh một hệ → $|\mathcal A|^n$" ở 6-09 còn ngầm. |
