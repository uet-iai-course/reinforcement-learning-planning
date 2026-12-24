# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 16 trang (L03-4-01, L03-4-00, L03-4-10, L03-4-02, L03-4-03, L03-4-04, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-3-08, L03-3-04, L03-3-05, L03-3-02, L03-4-05, L03-1-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Rà soát storyboard mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03), vòng 3

Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và mục 3.2, mục 4 của `ghi-chu.md`. Tôi đã tính lại mọi số trên mặt trang bằng phân số, và tất cả đều đúng:

- **`L03-4-01`:**
  - hệ số khử là $\tfrac13=\tfrac14:\tfrac34$;
  - hệ số mới của $v(\mathrm N)$ là $\tfrac34-\tfrac1{12}=\tfrac23$, vế phải là $\tfrac53$;
  - nghiệm $v=(3{,}5;2{,}5)$.
- **`L03-4-04`, `L03-4-05`:**
  - $A=\begin{pmatrix}\tfrac34&-\tfrac14\\0&1\end{pmatrix}$, nghiệm $v=(-\tfrac23;-10)$;
  - phần dư của cả hai hàng bằng 0.
- **`L03-4-06`:** bốn giá trị $q$ là $\tfrac23,-\tfrac23,-\tfrac53,-10$; cột $q-v$ là $\tfrac43,0,\tfrac{25}3,0$.
- **`L03-4-09`:**
  - hàng Nóng là $(\tfrac14;\tfrac14)$, $r_{\mathrm N}=-4{,}5$;
  - $A$ của chọn đều là $\begin{pmatrix}\tfrac58&-\tfrac18\\-\tfrac18&\tfrac78\end{pmatrix}$, nghiệm $v=(\tfrac{24}{17};-\tfrac{84}{17})$.
- **`L03-4-10`:** $0{,}9\cdot\tfrac14(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}675\approx0{,}7$.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của `L03-4-00` … `L03-4-10`.)*

### 1. Ý đồ của mạch

Mạch trước cho biết giá trị của một chính sách là nghiệm duy nhất của một hệ tuyến tính. Mạch này biến việc tìm nghiệm thành thủ tục `ĐÁNH-GIÁ-GIẢI-HỆ` cho mọi MDP hữu hạn, theo bốn việc:
- lập ma trận chuyển và vector phần thưởng từ hàm động lực và chính sách;
- khử từng ẩn (khử Gauss);
- thay nghiệm vào hệ để đo phần dư;
- suy ra giá trị hành động.

Mạch đi từ bảng vết khử ẩn trên hệ của $\pi_1$ (`L03-4-01`), qua listing, lượt chạy tay trên luôn nhanh, cài đặt và chi phí, tới việc điền ô "?" của chọn đều (`L03-4-09`). Mạch kết thúc ở giới hạn "mỗi lần một chính sách, chưa biết chính sách nào tốt hơn".

- **Không rút ra được từ trang chiếu (`L03-4-01`):** vì sao cần một cách giải mới, khi mạch 3 đã có chuỗi Neumann. Bản trước có ý "giải một lần, không cộng chuỗi" ở trang này; bản mới bỏ ý đó để giữ trần. Lý do "hữu hạn phép tính" giờ chỉ đọc được ở hàng "Dừng" của `L03-4-08`, gần cuối mạch.
- **Không rút ra được từ trang chiếu (`L03-4-01`):** đích "hệ $n$ ẩn của MDP bất kỳ". Ở đầu mạch, sinh viên chỉ thấy giải lại hệ của $\pi_1$, một hệ đã có nghiệm. Ý "khớp chuỗi Neumann" chỉ có ở ghi chú diễn giả.

### 2. Thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ`

**Ý tưởng trong một câu.** Lập hệ tuyến tính của chính sách từ hàm động lực, khử từng ẩn để giải sau hữu hạn phép tính, kiểm nghiệm bằng phần dư, rồi lấy giá trị hành động từ giá trị trạng thái.

**Các bước kể bằng lời** (khớp listing `L03-4-02`, `L03-4-03` và vết `L03-4-04` … `L03-4-06`):

- **Lập hệ.**
  - Bắt đầu với ma trận và vector toàn 0.
  - Ở mỗi trạng thái, với mỗi hành động mà chính sách có thể chọn và mỗi phản hồi có thể xảy ra, trọng số bằng xác suất chọn nhân xác suất phản hồi.
  - Cộng trọng số nhân phần thưởng vào phần thưởng của hàng.
  - Nếu trạng thái kế chưa kết thúc, cộng trọng số vào ô của trạng thái kế.
  - Tổng hàng vượt 1 thì dữ liệu sai.
  - Hình `L03-4-04` cho thấy từng cạnh của đồ thị rơi vào ô nào. Cạnh Nóng → Quá nhiệt chỉ đóng góp vào phần thưởng, vì trạng thái kết thúc không có cột.
- **Giải.**
  - Lấy ma trận đơn vị trừ hệ số chiết khấu nhân ma trận chuyển.
  - Khử một ẩn bằng cách cộng bội của một hàng vào hàng kia, giải ẩn còn lại, rồi thế ngược.
  - Trên luôn nhanh, hàng Nóng đã chỉ còn một ẩn, nên bước khử rỗng.
- **Kiểm phần dư.** Thay nghiệm vào phương trình, lấy độ lệch lớn nhất, so với dung sai theo cỡ của phần thưởng.
- **Tính q.** Với mỗi cặp trạng thái–hành động, ấn định hành động đầu, lấy trung bình của phần thưởng cộng giá trị kế đã chiết khấu. Cột $q-v$ cho thấy lái chậm ở bước đầu rồi theo luôn nhanh được nhiều hơn.

**Vì sao thuật toán giải được bài toán.** Hệ số chiết khấu dưới 1 nên ma trận khả nghịch; nghiệm duy nhất đó là $v_\pi$, chỉ sai lệch do làm tròn (chú thích ở `L03-4-02`, "Bảo đảm:" ở `L03-4-08`). Kết quả trên luôn nhanh khớp phép liệt kê của Bài 02. Các chỗ sau **không rút ra được từ trang chiếu**:

- `L03-4-01`:
  - Hệ số $\tfrac13$ của bước khử và số $\tfrac23$ không có đường tính. Ô kết quả cũng không cho thấy hệ số của $v(\mathrm M)$ đã thành 0.
  - Các hệ số $\tfrac34$, $-\tfrac14$ của hệ không có nguồn trên trang: $P_{\pi_1}$ có mọi ô bằng $\tfrac12$ chỉ được nêu ở mạch 3.
  - Hàng "kiểm" thay nghiệm vào hàng Mát, đúng hàng vừa dùng để thế ngược, nên kết quả 0 là tự động và không kiểm được gì.
- `L03-4-02`, `L03-4-03`: hàm `TÍNH-Q` dùng để làm gì. Lý do (đổi hành động đầu) chỉ xuất hiện ở `L03-4-06`.
- `L03-4-06`: vết viết $2+\tfrac12(\tfrac12v+\tfrac12v)$, tức thưởng cộng chiết khấu của trung bình. Listing lại viết tổng theo phản hồi của $[\rho+\gamma v(s')]$. Sinh viên làm theo listing sẽ ra một đường tính khác với vết.
- `L03-4-05`: dòng thứ hai của `KIỂM-PHẦN-DƯ` (so với dung sai) không được chạy.
- `L03-4-02`, `L03-4-08`: $n$ là gì. Ký hiệu này xuất hiện ở "$n\times n$" và "$\tfrac23n^3$", nhưng mạch 4 không nhắc lại.

**Khác phương pháp trước ở đâu.**
- So với Bài 02, thủ tục không dựa vào cấu trúc riêng của từng chính sách (khớp phép liệt kê, `L03-4-05`).
- So với nghịch đảo, khử Gauss rẻ gấp ba (`L03-4-07`).
- So với chuỗi Neumann, thủ tục dừng sau hữu hạn phép tính. Ý này chỉ đọc được ở `L03-4-08`.

### 3. Các công thức chính

| Công thức (trang) | Thành phần, kể bằng lời | Chỗ thiếu |
|---|---|---|
| $(I-\gamma P_{\pi_1})v=r_{\pi_1}$ (`L03-4-01`, hàng lập hệ) | Ẩn là giá trị; vế phải là phần thưởng một bước; $\tfrac12$ là hệ số chiết khấu (tô màu). | Vì sao ra $\tfrac34$, $-\tfrac14$: **không rút ra được** (`L03-4-01`). |
| Bước khử (`L03-4-01`) | Cộng bội hàng Mát vào hàng Nóng để hàng Nóng còn một ẩn. | $\tfrac13$, $\tfrac23$ không có đường tính; hệ số 0 không hiện ra. |
| $w=\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$ (`L03-4-02`, `L03-4-04`, `L03-4-09`) | Xác suất vừa chọn $a$ vừa nhận phản hồi. Ở luôn nhanh $\pi=1$; ở chọn đều $\pi=\tfrac12$. | `L03-4-09` ghi ba trọng số rồi "⇒ $(\tfrac14;\tfrac14)$", không ghi trọng số nào đi về ô nào, và $\tfrac12$ đi về Quá nhiệt thì biến mất. |
| $r_i\mathrel{+}=w\rho$, $P_{ij}\mathrel{+}=w$ (`L03-4-04`) | Phần thưởng kỳ vọng một bước; xác suất sang $s_j$. Hình nối cạnh với ô. | Đọc được. |
| $A=I-\gamma P$, $Av=r$ (`L03-4-03`, `L03-4-05`) | Có chú thích "từ $v=r+\gamma Pv$" và $\gamma<1$. | Đọc được. |
| $e=\lVert v-r-\gamma Pv\rVert_\infty$ so với $\eta\max(1,\lVert r\rVert_\infty)$ (`L03-4-03`) | Độ lệch lớn nhất; dung sai "theo cỡ của $r$". | Trên ví dụ chỉ chạy vế $e$; phép so với dung sai không có dòng thay số. |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ (`L03-4-03`, `L03-4-06`) | Ấn định hành động đầu, trung bình thưởng cộng giá trị kế. Cột $q-v$ đo lợi khi đổi hành động đầu. | Vết dùng dạng nhóm khác listing (xem trên). |
| $\tfrac23n^3$, $n^2$ (`L03-4-08`) | Thời gian và bộ nhớ. | $n$ không được nhắc lại; không có trực giác vì sao bậc ba. |

---

## Các đề xuất lần trước đã được thực hiện ra sao

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 1. Mâu thuẫn nghịch đảo và khử Gauss (`L03-4-01`, `L03-4-03`, `L03-4-07`) | **Làm, và làm tốt hơn đề xuất.** Bỏ hẳn nghịch đảo, dựng bảng vết khử Gauss; `L03-4-07` ghi "lập nghịch đảo tốn gấp ba". | Hết mâu thuẫn. Ý tưởng và listing nay dùng cùng một cách giải. |
| 2. $\gamma<1$ lên mặt trang (`L03-4-02`, `L03-4-08`) | **Làm đủ.** Có ở Đầu vào ("dưới 1"), chú thích listing, "Bảo đảm: $\gamma<1$ nên $A$ khả nghịch…", và `L03-4-07`. | Tốt: đây là dòng chứng minh nối về định lý nghiệm duy nhất. |
| 3. Chú thích cuối dòng trong listing | **Làm đủ** (sáu chú thích). | Mỗi bước nay gắn với tính chất của nó. |
| 4. Hình "ba việc" và câu nối nêu đích ở `L03-4-01` | **Làm theo cách khác.** Bảng vết với cột "việc" hiện dần; hệ $(I-\gamma P)v=r$ đã lên trang. | Bảng vết mang quá trình tốt. Nhưng câu nối "Mọi MDP hữu hạn…" không làm, và ý "không cộng chuỗi" bị mất: **lùi một bước** về Ý đồ. |
| 5. Hình đồ thị → ma trận (`L03-4-04`) | **Làm đủ**, có fragment đồng bộ với hàng bảng, cột $\pi\cdot p$. | Đây là sửa lớn nhất về trực quan. |
| 6. Bước khử rỗng ở `L03-4-05` | **Làm.** | Tốt. |
| 7. Tiêu đề và thừa số $\pi\cdot p$ (`L03-4-09`) | **Làm một phần.** Tiêu đề và thừa số đã đúng. | Thiếu nhãn $w_{\mathrm M}$, $w_{\mathrm N}$, $w_{\mathrm Q}$, nên khối lượng $\tfrac12$ đi về Quá nhiệt (đúng chỗ của lỗi "chia lại cho tổng 1") không hiện ra. |
| 8. Diễn giải `L03-4-06` | **Làm một phần.** | Còn thiếu "hơn luôn nhanh, ở cả hai trạng thái". |
| 9. `L03-4-07`: kiểm $\gamma<1$; dòng chọn đều | **Làm, và làm tốt hơn đề xuất.** Kết quả chọn đều chuyển xuống `L03-4-09`, nơi có đường lập hệ. | Tốt, nhưng bước giải hệ ở `L03-4-09` chưa có đường tính (điểm D1). |
| 10. Ô "Sai số" ghi chệch–phương sai (`L03-4-08`) | **Không làm** (vướng trần lint 40). | Vẫn treo; xem Câu hỏi cho tác giả. |
| 11. Câu nối ra `L03-4-10` | **Làm.** "Chưa biết chính sách nào tốt hơn." | Không còn lặp hàng "Mỗi lần". |
| 12. Siêu dữ liệu | **Làm phần lớn.** | Còn hai chỗ ở `storyboard-chung.md` (mục F). |

---

## Kiểm trình tự NT-RL-14 và ranh giới với Bài 02

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | `L03-1-05` (bảng cách tính, ô "?" của chọn đều) | Đạt theo `storyboard-chung.md`. Ô "?" nay đóng ở `L03-4-09`, có đường lập hệ. |
| 2. Ví dụ chung xe đua | `L03-1-06` | Đạt. Mạch 4 dùng $\pi_1$, luôn nhanh và chọn đều, cùng $\gamma=\tfrac12$ (TB25). |
| 3. Ứng dụng có nguồn | `L03-1-08` | Đạt. |
| 4. Tính chất | mạch 2, 3 | Thứ tự trang đúng (ví dụ có số đứng trước phát biểu). Tiêu đề bảng TB27 trong `storyboard-chung.md` vẫn ghi "định nghĩa → kết quả → ví dụ" và không có cột "vận dụng" (đã nêu ở vòng trước, chưa sửa). Không trừ ở mạch 4. |
| 5. Ý tưởng và một cập nhật tính tay | `L03-4-01` | Đạt về vị trí và nội dung. Thiếu lý do chuyển từ chuỗi Neumann (A1). |
| 6. Listing chia hàm con; chạy tay hiện dần ngay sau | `L03-4-02`, `L03-4-03`; `L03-4-04` … `L03-4-06` | Đạt. Lệch nhỏ giữa listing và vết của `TÍNH-Q` (B1). |
| 7. Cài đặt, không mã | `L03-4-07` | Đạt. |
| 8. Hội tụ (điểm dừng, sai số, chi phí) | `L03-4-08` | Đạt, có điều kiện $\gamma<1$. Chi phí thiếu trực giác (E1). |
| 9. Cải tiến | mạch 5, 6 | Bài khái niệm, không đòi vòng đầy đủ. |
| 10. Câu hỏi, bài tập | `L03-4-09`, `L03-4-10`; bài tổng hợp có lời giải ở `L03-6-12`, `L03-6-13` | Đạt. Mỗi mạch nội dung có "Câu hỏi:"; bài tổng hợp nằm cuối mạch nội dung cuối. |

**Ranh giới với Bài 02:**
- Mạch 4 không định nghĩa lại MDP, lợi tức, $v_\pi$ hay $q_\pi$. `TÍNH-Q` dùng hệ thức của mạch 2.
- Có đủ hai giả thiết: "MDP hữu hạn" và "hệ số chiết khấu dưới 1".
- Sự tồn tại nghiệm của phương trình tối ưu không xuất hiện.
- Đạt cả ba yêu cầu.

---

## Điểm trừ và đề xuất theo trang

Thứ tự ưu tiên: trước hết là các chỗ "không rút ra được".

### A. `L03-4-01`: trang ý tưởng

**A1. Mạch dẫn dắt, Ý đồ của mạch: lý do chuyển từ chuỗi Neumann sang khử ẩn đã mất.** Câu nối hiện tại "Nghiệm duy nhất: khử từng ẩn." lặp lại tiêu đề, và không nói vì sao không dùng chuỗi của mạch 3.
- Đề xuất: đổi thành "Hệ $n$ ẩn: khử, không cộng chuỗi." (7 chữ). Câu này nối thẳng câu ra "hệ $n$ ẩn" của `L03-3-08`, nhắc lại $n$, và giữ ý "hữu hạn phép tính" ở đầu mạch.
- Số đếm: 30 → 31, 1 ký hiệu nội dòng.

**A2. Liên kết ví dụ–toán: các con số của hàng "lập hệ" và hàng "khử" không có đường tính.**
- Hàng lập hệ, ô phép tính: thêm "$P_{\pi_1}$: mọi ô $\tfrac12$" (+2 âm tiết). Sinh viên khi đó thấy $\tfrac34=1-\tfrac12\cdot\tfrac12$.
- Hàng khử Gauss:
  - ô phép tính: "hàng Nóng $+\tfrac13\cdot$ hàng Mát, $\tfrac13=\tfrac14:\tfrac34$";
  - ô kết quả: "$0\cdot v(\mathrm M)+(\tfrac34-\tfrac1{12})\,v(\mathrm N)=1+\tfrac23$";
  - tô ô chứa "$0\cdot v(\mathrm M)$" bằng `td.trace-cell-changed`, để hình cho thấy một ẩn biến mất.
  - Hàng "giải" giữ nguyên: $\tfrac23v(\mathrm N)=\tfrac53\Rightarrow v(\mathrm N)=2{,}5$.

**A3. Hiểu trực quan thuật toán: hàng "kiểm" là phép kiểm vòng tròn.**
- Hàng Mát vừa được dùng để thế ngược, nên luôn ra 0. Đổi sang hàng Nóng gốc: "hàng Nóng: $-\tfrac14\cdot3{,}5+\tfrac34\cdot2{,}5-\tA1$" → $0$. Phép kiểm này mới bắt được lỗi ở bước khử.
- Ô kết quả: "$0$; trùng chuỗi Neumann" (+5 âm tiết). Ý "giải lại $\pi_1$ để đối chiếu" khi đó lên mặt trang.
- Số đếm sau A1–A3: khoảng 38, dưới trần 40.

**A4. (Tinh chỉnh) Mạch dẫn dắt.** Gộp cột "việc" bằng `rowspan` thành ba nhóm khớp tên hàm con ở trang sau: "lập hệ" / "giải" (khử, chia, thế ngược) / "kiểm". Cách gộp này giống bảng `L03-4-05`. Sinh viên khi đó thấy ba việc ở trang ý tưởng ứng một–một với `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`.

### B. Vết chạy tay

**B1. `L03-4-06`, Hiểu trực quan thuật toán, Liên kết ví dụ–toán: vết của `TÍNH-Q` không theo dòng listing.** Viết ô phép tính đúng dạng "tổng theo phản hồi của $p\,[\rho+\gamma v(s')]$":
- $(\mathrm M,\mathrm{ch})$: $1\cdot[\tA1+\tB{\tfrac12}(-\tfrac23)]$;
- $(\mathrm M,\mathrm{nh})$: $\tfrac12[\tA2+\tB{\tfrac12}(-\tfrac23)]+\tfrac12[\tA2+\tB{\tfrac12}(-10)]$;
- $(\mathrm N,\mathrm{ch})$: $\tfrac12[\tA1+\tB{\tfrac12}(-\tfrac23)]+\tfrac12[\tA1+\tB{\tfrac12}(-10)]$;
- $(\mathrm N,\mathrm{nh})$: $1\cdot[\tA{-10}+\tB{\tfrac12}\cdot0]$.

Giá trị không đổi. Số trong ô bảng không tính, nên số đếm không đổi.

**B2. `L03-4-06`, Trực quan hóa (để lên 9).**
- Diễn giải: "chậm ở bước đầu, sau đó luôn nhanh: lợi tức kỳ vọng lớn hơn luôn nhanh, ở cả hai trạng thái." (khoảng 30 âm tiết).
- Hình nhỏ đề xuất `q-v-luon-nhanh.svg`:
  - một trục số ngang từ $-10$ đến $1$, hai hàng M và N;
  - mỗi hàng có chấm xanh lục "luôn nhanh" tại $v(s)$, chấm tím "chậm trước" tại $q(s,\mathrm{ch})$ (M: $-\tfrac23$ và $\tfrac23$; N: $-10$ và $-\tfrac53$);
  - mũi tên từ $v$ tới $q$ ghi $+\tfrac43$, $+\tfrac{25}3$;
  - nhãn ≤ 5 âm tiết. Trang có hình được trần 30, nên vẫn đủ chỗ.

**B3. `L03-4-05`, Liên kết ví dụ–toán: chạy nốt dòng so dung sai.**
- Thêm một hàng trong nhóm `KIỂM-PHẦN-DƯ`: "so dung sai | $e=0\le\eta\cdot\max(1;10)$ | không báo".
- Hạng tử $\max(1,\lVert r\rVert_\infty)$ khi đó có số: $\lVert r\rVert_\infty=10$ vì $r=(2;-10)$.
- Số đếm khoảng 37.

### C. Listing

**C1. `L03-4-02`, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.** Chữ trong `<pre>` không tính âm tiết, nên các chú thích sau không tốn trần:
- dòng `→q ← TÍNH-Q(p, γ, v)`: đổi chú thích thành `// q theo v: đổi hành động đầu`. Lý do có `TÍNH-Q` hiện ra trước `L03-4-06`;
- dòng `→P ← 0 (n×n)`: thêm `// n: số trạng thái không kết thúc`;
- dòng `nếu s′ = sⱼ không kết thúc`: thêm `// kết thúc: v = 0, không cột`. Chú thích này khớp nhãn "không cột Q" trên hình `L03-4-04`.

### D. Câu hỏi

**D1. `L03-4-09`, Liên kết ví dụ–toán, Hiểu trực quan thuật toán: con số $(\tfrac{24}{17};-\tfrac{84}{17})$ không có đường tính, và $A$ hiện ra không qua $I-\tfrac12P$.** Ô "?" của mở đầu được đóng bằng một bước nhảy. Giữ nguyên hai công thức hiển thị, chỉ đổi nội dung:
- **Hiển thị 1** (`aligned`, ba dòng):
  - $w_{\mathrm M}=\tC{\tfrac12}\cdot\tfrac12,\ w_{\mathrm N}=\tC{\tfrac12}\cdot\tfrac12,\ w_{\mathrm Q}=\tC{\tfrac12}\cdot1$;
  - $r_{\mathrm N}=\dots=-4{,}5$;
  - hàng Mát (mạch 3): $(\tfrac34;\tfrac14)$, $r_{\mathrm M}=1{,}5$.
- **Hiển thị 2** (`aligned`, hai dòng):
  - $\bigl(I-\tB{\tfrac12}P\bigr)v=\begin{pmatrix}\tfrac58&-\tfrac18\\-\tfrac18&\tfrac78\end{pmatrix}v=\begin{pmatrix}1{,}5\\-4{,}5\end{pmatrix}$;
  - khử: hàng Nóng $+\tfrac15$ hàng Mát, $\tfrac{17}{20}v(\mathrm N)=-4{,}2\Rightarrow v=(\tfrac{24}{17};-\tfrac{84}{17})$.
- Bỏ dòng "Thêm hàng Mát đã có:" (−5 âm tiết, trang còn khoảng 33).
- Nhãn $w_{\mathrm Q}$ cho thấy khối lượng $\tfrac12$ đi về Quá nhiệt và không có cột, đúng chỗ của hiểu nhầm "chia lại cho tổng 1".
- Hàng khử thứ hai này là lần duy nhất trong mạch sinh viên thấy khử Gauss trên một ma trận đầy ngoài hệ của $\pi_1$.

### E. Hội tụ

**E1. `L03-4-08`, Cân bằng trực giác–chứng minh: chi phí $\tfrac23n^3$ không có trực giác.** Có thể sửa trong trần lint 40, không cần chờ trần 50:
- "Bảo đảm:" bỏ vế "trừ sai số làm tròn" (−5 âm tiết), vì hàng "Sai số" đã nói ý này. Dòng còn: "**Bảo đảm:** $\gamma<1$ nên $A$ khả nghịch; nghiệm là $v_\pi$."
- Hàng Thời gian: "$\tfrac23n^3$ phép tính: khử $n$ ẩn, mỗi ẩn sửa $\le n^2$ ô" (+5 âm tiết). Cách viết này nối với hàng khử của `L03-4-01`: một ẩn, một hàng được sửa.
- Tổng vẫn 40.

**E2. (Tinh chỉnh)** Ô "Sai số" có thể ghi "không chệch, nếu đúng $p$". Số âm tiết như cũ, và ý chệch–phương sai (bước 8) hiện tường minh. Chỉ làm nếu thuật ngữ "chệch" đã có ở Bài 01–02. Nếu chưa có, giữ nguyên.

### F. Siêu dữ liệu (không lên mặt trang)

- `storyboard-chung.md`, mục "Ví dụ tính tay duy nhất mỗi mạch": "mạch 4: lượt chạy trên luôn nhanh, ba trang tiếp nối" bị ghi hai lần.
- `storyboard-chung.md`: tiêu đề bảng TB27 vẫn là "bài toán → trực quan → định nghĩa → kết quả → ví dụ", trong khi các trang thật đi "ví dụ có số → phát biểu → vận dụng". Nên đổi tiêu đề cột và thêm cột "Vận dụng".
- `L03-4-01`, mục Số đếm: sau A1–A3, ghi lại số đo và bỏ câu "ý này đọc ở ghi chú diễn giả", vì ý "trùng chuỗi Neumann" đã lên mặt trang.

---

## Câu hỏi cho tác giả

1. **`L03-4-10`** (còn mở từ vòng trước): trang "Bài tập: …" không có lời giải được trần 60 theo lint, nhưng trang có hình. Luật chốt chỉ cho trang "So sánh …", "Tổng kết: …", "Bảng …" giữ trần 60 khi có hình. Nếu áp trần 30, trang 58 âm tiết không sửa được trong luật: dù rút gọn hết, đề bài vẫn còn khoảng 43. Tôi không trừ điểm.
2. **`L03-4-08`**: luật chốt cho trang "Hội tụ: …" không hình trần 50, còn `deck_lint.py` chỉ cho 40. E1 đã có cách sửa trong 40. Ô chệch–phương sai đầy đủ ("không chệch, không phương sai; chỉ làm tròn") chỉ thêm được khi lint theo luật. Tôi không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy được mục đích (thủ tục cho MDP hữu hạn, đóng ô "?" ở `L03-4-09`), nhưng trang mở `L03-4-01` không còn nói vì sao không cộng chuỗi và không nêu đích "hệ $n$ ẩn". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước có lời và lý do ($\gamma<1$, chú thích, hình đồ thị → ma trận), nhưng hệ số $\tfrac13$, phép kiểm vòng tròn ở `L03-4-01` và vết `TÍNH-Q` lệch listing ở `L03-4-06` vẫn phải đoán. |
| Mạch dẫn dắt | 8,5 | Mốc 8: thứ tự đúng vòng rút gọn của NT-RL-14 và mâu thuẫn nghịch đảo đã hết; còn chỗ chuyển chuỗi Neumann → khử ẩn ở `L03-4-01` thiếu lý do, và `TÍNH-Q` ra mắt trước khi có lý do dùng. |
| Trực quan hóa | 8 | Mốc 8: hình đồ thị → ma trận và bảng vết hiện dần mang ý chính; còn phép so sánh $q$ với $v$ ở `L03-4-06` chỉ là bảng, và bước khử chưa cho thấy một ẩn biến mất. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mỗi hàm con có dòng thay số trên ví dụ chung; còn hạng tử dung sai chưa được chạy, $(\tfrac{24}{17};-\tfrac{84}{17})$ ở `L03-4-09` không có đường tính, và $n$ chưa được nhắc. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: tính đúng có cả trực giác (khớp Bài 02, phần dư 0) lẫn dòng chứng minh ($\gamma<1$ nên $A$ khả nghịch); kết quả chi phí $\tfrac23n^3$ thiếu trực giác. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing có chú thích gắn với tính chất (trung bình theo $\pi$, $v=r+\gamma Pv$, $\gamma<1$, tổng hàng ≤ 1, $q$ theo $v$); chỉ còn tinh chỉnh ở dòng trạng thái kết thúc và nghĩa của $n$. |
