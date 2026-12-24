# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 13 trang (L03-4-01, L03-4-00, L03-4-10, L03-4-02, L03-4-03, L03-4-04, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-3-08, L03-4-05, L03-1-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 7,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Báo cáo rà soát storyboard mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03), bản sau chỉnh sửa

Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và các mục 1, 3, 4 của `ghi-chu.md`. Tôi đã tính lại mọi số trên mặt trang bằng phân số, và tất cả đều đúng:

- trang ý tưởng: $\det=\tfrac12$, nghịch đảo $\begin{pmatrix}\tfrac32&\tfrac12\\\tfrac12&\tfrac32\end{pmatrix}$, $v_{\pi_1}=(3{,}5;2{,}5)$, kiểm hàng Mát ra $2$;
- chạy tay: $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$, phần dư $0$, bốn giá trị $q$, cột $q-v$ là $\tfrac43,0,\tfrac{25}3,0$;
- câu hỏi: hàng Nóng của chọn đều là $(\tfrac14;\tfrac14)$, $r_{\mathrm N}=-4{,}5$;
- cài đặt: $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}41;-4{,}94)$;
- bài tập: $0{,}9\cdot\tfrac14(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}675\approx0{,}7$.

Lưu ý về mã trang: bản trước nhận xét trang ý tưởng dưới mã `L03-3-08` (khi đó nằm ở mạch 3). Trang này nay chuyển vào mạch 4 thành `L03-4-01`, nên mọi trang còn lại dời lên một số: `L03-4-01` cũ là `L03-4-02` mới, …, `L03-4-09` cũ là `L03-4-10` mới. Báo cáo dưới đây dùng mã mới.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của `L03-4-00` … `L03-4-10`.)*

### 1. Ý đồ của mạch

Mạch trước cho biết giá trị của một chính sách là nghiệm của một hệ tuyến tính. Mạch này biến việc tìm nghiệm thành một thủ tục: lập ma trận chuyển và vector phần thưởng từ hàm động lực, giải hệ một lần thay vì cộng chuỗi, thay nghiệm vào hệ để đo phần dư, rồi suy ra giá trị hành động. Mạch đi từ phép nghịch đảo tay hệ $2\times2$ của $\pi_1$ (`L03-4-01`), qua listing (`L03-4-02`, `L03-4-03`) và lượt chạy tay trên luôn nhanh (`L03-4-04` … `L03-4-06`), tới giá trị của chọn đều điền vào ô "?" (`L03-4-07`). Mạch kết thúc ở chi phí bậc ba và giới hạn "mỗi lần một chính sách" (`L03-4-08`, `L03-4-10`).

- Lý do "giải một lần, không cộng chuỗi" đọc được ở `L03-4-01`: chuỗi thì vô hạn, còn phép giải dừng sau hữu hạn phép tính.
- **Không rút ra được từ trang chiếu (`L03-4-01`):** mạch cần thủ tục để làm gì cụ thể. Đích của mạch (chọn đều còn ô "?", hệ có thể có $n$ ẩn) chỉ hiện ở dòng hiện dần cuối `L03-4-07`. Ở đầu mạch, sinh viên chỉ thấy lại $\pi_1$, một chính sách đã có giá trị.

### 2. Thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ`

**Ý tưởng trong một câu.** Từ hàm động lực và chính sách, lập hệ tuyến tính của chính sách đó, giải hệ một lần bằng khử Gauss, kiểm nghiệm bằng phần dư, rồi tính giá trị hành động từ giá trị trạng thái.

**Các bước kể bằng lời** (từ `L03-4-02`, `L03-4-03` và vết `L03-4-04` … `L03-4-06`):
- **Lập hệ.** Bắt đầu với ma trận và vector toàn số 0. Ở mỗi trạng thái, với mỗi hành động chính sách có thể chọn và mỗi phản hồi có thể xảy ra, lấy trọng số bằng xác suất chọn nhân xác suất phản hồi ("trung bình theo π"). Cộng trọng số nhân phần thưởng vào phần thưởng của trạng thái đó. Nếu trạng thái kế không phải trạng thái kết thúc, cộng trọng số vào ô (trạng thái này, trạng thái kế). Hàng nào có tổng vượt 1 thì báo lỗi. Trên luôn nhanh, hàng Nóng toàn 0 vì xe chắc chắn vào Quá nhiệt.
- **Giải.** Lấy ma trận đơn vị trừ $\gamma$ lần ma trận chuyển, rồi giải hệ bằng khử Gauss. Trên luôn nhanh: hàng Nóng cho ngay $v(\mathrm N)=-10$, thế vào hàng Mát, chuyển vế, chia, được $v(\mathrm M)=-\tfrac23$.
- **Kiểm phần dư.** Thay nghiệm vào phương trình, lấy độ lệch lớn nhất (chuẩn cực đại). Độ lệch lớn thì báo sai số làm tròn. Trên luôn nhanh, cả hai hàng ra 0.
- **Tính q.** Với mỗi cặp trạng thái–hành động, lấy trung bình theo các phản hồi của phần thưởng cộng $\gamma$ lần giá trị trạng thái kế. Trạng thái kết thúc có giá trị 0. Cột $q-v$ cho thấy lái chậm một bước rồi theo luôn nhanh được nhiều hơn luôn nhanh.

**Vì sao thuật toán giải được bài toán.** Chú thích "// nghiệm duy nhất" (`L03-4-02`), dòng "Bảo đảm: dưới giả thiết chung, nghiệm là $v_\pi$ trừ sai số làm tròn" (`L03-4-08`), và việc kết quả khớp phép liệt kê của Bài 02 (`L03-4-05`). Các chỗ sau **không rút ra được từ trang chiếu**:
- `L03-4-02`, `L03-4-08`: giả thiết nào làm nghiệm duy nhất. Mạch 4 không còn chỗ nào ghi $\gamma<1$. Đầu vào chỉ ghi "hệ số chiết khấu", còn "Bảo đảm" chỉ ghi "giả thiết chung".
- `L03-4-01` so với `L03-4-03`, `L03-4-07`: vì sao listing và trang cài đặt không lập nghịch đảo, trong khi trang ý tưởng ngay trước làm đúng phép nghịch đảo.
- `L03-4-05`: khử Gauss làm gì khi chưa có sẵn hàng một ẩn. Ma trận $A$ của luôn nhanh đã có dạng tam giác, nên phép "khử" không hiện ra trong vết.
- `L03-4-02`: chữ "dung sai" ở Đầu vào ứng với $\eta$ trong listing. Sinh viên phải đoán từ vị trí đối số.
- `L03-4-03`: vì sao dung sai nhân với $\max(1,\lVert r\rVert_\infty)$.
- `L03-4-02`: kiểm "tổng hàng > 1 + η" bắt lỗi gì. Chú thích "// tổng hàng ≤ 1" chỉ nhắc lại điều kiện, không nói vì sao cần.

**Khác phương pháp trước ở đâu.** Bài 02 dùng mẹo riêng cho từng chính sách. Mạch 3 viết nghiệm thành chuỗi Neumann. Thủ tục này lập hệ từ hàm động lực cho mọi MDP hữu hạn ("Đầu vào" ở `L03-4-02`) và giải một lần, không cộng chuỗi (`L03-4-01`). Khác biệt so với phép nghịch đảo tay vẫn chưa có lý do (xem ở trên).

### 3. Các công thức chính

| Công thức (trang) | Thành phần, kể bằng lời | Chỗ thiếu |
|---|---|---|
| Nghịch đảo $2\times2$ (`L03-4-01`, "Nhắc lại:") | Đổi chỗ hai số trên đường chéo, đổi dấu hai số còn lại, chia cho định thức. | Đọc được. |
| Bốn dòng `aligned` (`L03-4-01`) | Dòng 1: ma trận của hệ cho $\pi_1$, với $\tfrac12$ là $\gamma$; định thức $\tfrac12\ne0$. Dòng 2: nghịch đảo. Dòng 3: nhân với phần thưởng $(2;1)$, được $(3{,}5;2{,}5)$. Dòng 4: thay vào hàng Mát, lại được $2$ (phần dư 0). | Vì sao ma trận của hệ là $I-\gamma P$: hệ $(I-\gamma P_\pi)v=r_\pi$ không có trên mặt trang mạch 4, sinh viên phải nhớ mạch 3. Gần như **không rút ra được từ trang chiếu** (`L03-4-01`). |
| $w\leftarrow\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$ (`L03-4-02`) | Xác suất vừa chọn $a$ vừa nhận phản hồi $(s',\rho)$; chú thích "trung bình theo π". | Vết luôn nhanh có $\pi=1$. Câu hỏi `L03-4-09` cho các số $\tfrac14,\tfrac14,\tfrac12$ nhưng không tách thành $\tfrac12\cdot\tfrac12$, $\tfrac12\cdot1$, nên vai trò của thừa số $\pi$ vẫn phải đoán. |
| $r_i\mathrel{+}=w\rho$, $P_{ij}\mathrel{+}=w$ (`L03-4-02`, `L03-4-04`) | Phần thưởng kỳ vọng một bước; xác suất sang $s_j$. Trạng thái kết thúc không có cột. | Đọc được trên bảng vết. |
| $A=I-\gamma P$, giải $Av=r$ (`L03-4-03`, `L03-4-05`) | Ma trận của hệ, có số thay vào. | Vì sao $A$ khả nghịch: thiếu $\gamma<1$ (xem trên). |
| $e=\lVert v-r-\gamma Pv\rVert_\infty$ (`L03-4-03`, `L03-4-05`) | Độ lệch lớn nhất giữa hai vế của phương trình; trên ví dụ bằng 0. | Hạng tử $\eta\max(1,\lVert r\rVert_\infty)$: **không rút ra được từ trang chiếu** (`L03-4-03`). |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ (`L03-4-03`, `L03-4-06`) | Ấn định hành động đầu, lấy trung bình của phần thưởng cộng giá trị kế đã chiết khấu. Cột $q-v$ đo lợi khi đổi hành động đầu. | Đọc được. |
| $\tfrac23n^3$ phép tính, $n^2$ số (`L03-4-08`) | Thời gian và bộ nhớ của khử Gauss. | Không có đường tính. Chấp nhận được với bài khái niệm. |

---

## Các đề xuất lần trước đã được thực hiện ra sao

| Đề xuất lần trước (mã mới) | Trạng thái | Đánh giá |
|---|---|---|
| Bước 5: trang ý tưởng nằm ngoài mạch thuật toán | **Làm.** Trang chuyển về `L03-4-01`, thêm ba việc lập, giải, kiểm và dòng kiểm hàng Mát | Tốt, đây là sửa lớn nhất. Nhưng mâu thuẫn "nghịch đảo ở đây, cấm nghịch đảo ở listing" vẫn còn. |
| 1. Giả thiết "MDP hữu hạn" lên mặt trang; Đầu vào ≤ 4 ký hiệu (`L03-4-02`) | **Làm một phần.** Đầu vào viết bằng chữ, có "MDP hữu hạn", còn 2 ký hiệu | Đúng luật. **Lùi một bước:** $\gamma<1$ (bản trước có $\gamma\in[0,1)$) biến khỏi mặt trang mạch 4. |
| 2. Câu nối `L03-4-03`; lý do khử Gauss thay nghịch đảo | **Làm một phần.** Có câu nối mới; "phần dư" đặt tên ở `L03-4-01` | Lý do "rẻ gấp ba lần" không lên trang, đúng chỗ chuyển cần nó. |
| 3. Chú thích cuối dòng trong listing; tách "trả (P, r)" | **Làm một phần.** Có 6 chú thích; "trả (P, r)" thành dòng riêng | Thiếu các chú thích quan trọng nhất: $\gamma<1$ ở dòng giải, mục đích của kiểm tổng hàng, dung sai theo cỡ $r$, dòng $A$ đến từ $v=r+\gamma Pv$. |
| 4. Hình đồ thị → ma trận cho `LẬP-HỆ` (`L03-4-04`) | **Không làm** | Mạch vẫn không có hình nào ngoài hình bài tập. |
| 5. Vết giải: thêm bước thế, viết đủ $Pv$, gộp ô bằng `rowspan` (`L03-4-05`) | **Làm đủ** | Tốt. Mỗi hàng một phép tính. |
| 6. Vết `TÍNH-Q`: viết đủ ngoặc, thêm cột $q-v$, diễn giải $q=v$ (`L03-4-06`) | **Làm đủ** | Tốt. So sánh $q>v$ không còn chỉ dựa vào màu. |
| 7. Chệch–phương sai; "Bảo đảm" có giả thiết (`L03-4-08`) | **Làm.** Hàng "Sai số: chỉ làm tròn, nếu đúng $p$"; "Bảo đảm: dưới giả thiết chung…" | Đạt ý chệch–phương sai, nhưng gián tiếp. Cụm "giả thiết chung" che mất $\gamma<1$. |
| 8. Câu hỏi kiểm $w=\pi\cdot p$ trên chọn đều; số $n=1000$ xuống ghi chú (`L03-4-09`) | **Làm, chọn hàng Nóng thay hàng Mát** | Chọn tốt hơn đề xuất, vì có thêm khối lượng kết thúc ($\tfrac12$). Nhưng **tiêu đề trang không đổi** ("chi phí với một nghìn trạng thái"), và thừa số $\tfrac12\cdot\tfrac12$ không hiện ra. Ý chuyển dòng "điền ô ?" xuống trang này không làm; xem điểm 9. |
| 9. Bài tập: Gợi ý, bỏ nhãn "Câu hỏi:", hình ghi đủ phần thưởng (`L03-4-10`) | **Làm** (Gợi ý chỉ còn vế ô giữa) | Tốt. Bài tập đã nối với `LẬP-HỆ`. |
| 10. Bài tổng hợp về cuối mạch nội dung cuối | **Làm.** 03.14 ở `L03-6-12`, `L03-6-13` | Đạt luật. |

---

## Kiểm trình tự NT-RL-14 (mười bước) và ranh giới

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | `L03-1-05` (bảng cách tính, ô "?" của chọn đều) | Đạt theo `storyboard-chung.md`. Ô "?" được đóng ở `L03-4-07`. |
| 2. Ví dụ chung | `L03-1-06` (xe đua, năm chính sách) | Đạt. Một ví dụ, một tham số $\gamma=\tfrac12$. Mạch 4 dùng $\pi_1$, luôn nhanh và chọn đều, đều trên ví dụ chung (TB25). |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; Tesauro, AlphaZero, Bertsekas 2020) | Đạt. |
| 4. Tính chất | mạch 2, 3 | Đạt. Bảng TB27 trong `storyboard-chung.md` vẫn ghi tiêu đề cột "định nghĩa → kết quả → ví dụ", trong khi các trang thật đặt ví dụ có số trước. Nên sửa tiêu đề cột cho khớp yêu cầu "ví dụ có số → phát biểu". Không trừ ở mạch 4. |
| 5. Ý tưởng, một cập nhật tính tay | `L03-4-01` | **Đạt, mới sửa.** Còn lệch nội dung với bước 6 (nghịch đảo và khử Gauss). |
| 6. Listing chia hàm con; chạy tay hiện dần ngay sau | `L03-4-02`, `L03-4-03`; `L03-4-04` … `L03-4-06` | Đạt. Bốn hàm con có tên; mỗi hàng của vết là một fragment. |
| 7. Cài đặt, không mã | `L03-4-07` | Đạt. Một điểm lưu ý thiếu lý do (nghịch đảo). |
| 8. Đánh giá, gộp vào "Hội tụ: …" | `L03-4-08` | Có điểm dừng, chi phí, sai số. Thiếu điều kiện hội tụ tường minh ($\gamma<1$ để $A$ khả nghịch). |
| 9. Cải tiến | mạch 5, 6 | Bài khái niệm không đòi vòng đầy đủ. |
| 10. Câu hỏi, bài tập | `L03-4-09`, `L03-4-10`; bài tổng hợp `L03-6-12`, `L03-6-13` | Đạt. Lời giải bài 03.11 không lên mặt trang; bài tổng hợp có lời giải ở cuối mạch 6. |

**Ranh giới với Bài 02 và giả thiết:**
- Mạch 4 không định nghĩa lại $v_\pi$, $q_\pi$, MDP hay lợi tức. `TÍNH-Q` dùng hệ thức $q$ theo $v$ của mạch 2. Đạt.
- Giả thiết "MDP hữu hạn" có ở `L03-4-02`. **$\gamma<1$ không có ở chỗ nào trên mặt trang mạch 4**, trong khi ghi chú (Thuật toán 03.11, Đầu vào "$0\le\gamma<1$"; mã `giai_tuyen_tinh` kiểm `0 <= gamma < 1`) đặt nó thành điều kiện của thuật toán. Cần sửa (điểm 2).
- Sự tồn tại nghiệm của phương trình tối ưu không xuất hiện trong mạch 4. Đạt.

---

## Điểm trừ và đề xuất theo trang

Thứ tự ưu tiên: trước hết là các chỗ "không rút ra được".

### A. Mâu thuẫn nghịch đảo và khử Gauss: chỗ chuyển lớn nhất còn thiếu lý do

**1. `L03-4-01` → `L03-4-03`, `L03-4-07` — Mạch dẫn dắt, Hiểu trực quan thuật toán.** Trang ý tưởng lập nghịch đảo, hai trang sau ghi "không tính $A^{-1}$" và "không lập nghịch đảo" mà không có lý do. Sinh viên sẽ hỏi trang nào sai.
- `L03-4-03`: thay "Giải bằng **khử Gauss** (Gaussian elimination)." bằng "Hệ lớn giải bằng **khử Gauss** (Gaussian elimination); nghịch đảo tay chỉ cho hệ $2\times2$." Trang lên khoảng 22 âm tiết, 2 ký hiệu.
- `L03-4-07`: thay "Gọi `np.linalg.solve`, không lập nghịch đảo." bằng "Gọi `np.linalg.solve`; lập nghịch đảo tốn gấp ba." (theo ghi chú §4.3: khoảng $2n^3$ so với $\tfrac23n^3$). Số âm tiết gần như không đổi.

### B. Giả thiết $\gamma<1$ và gắn listing với tính chất

**2. `L03-4-02`, `L03-4-08` — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.** Chỗ duy nhất nói vì sao nghiệm duy nhất là "dưới giả thiết chung", nên sinh viên không thấy điều kiện hội tụ.
- `L03-4-02`, Đầu vào: "…, hệ số chiết khấu dưới 1, dung sai $\tD\eta$." Thêm 2 âm tiết và 1 ký hiệu (tổng 3). Cách viết này còn nối chữ "dung sai" với $\eta$ trong listing.
- `L03-4-08`, Bảo đảm: "**Bảo đảm:** $\tB\gamma<1$ nên $A$ khả nghịch; nghiệm là $\tD{v_\pi}$ trừ sai số làm tròn." Đây là dòng chứng minh nối về định lý nghiệm duy nhất. Để giữ ≤ 40 (trần lint), bỏ chữ "khoảng" ở hàng Thời gian. Theo luật, trần là 50; xem Câu hỏi cho tác giả.

**3. `L03-4-02`, `L03-4-03` — Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán.** Chữ trong `<pre>` không tính âm tiết. Các chú thích sau gắn mỗi bước còn lại với tính chất của nó; mỗi cột vẫn ≤ 14 dòng:
- dòng `v ← GIẢI-TUYẾN-TÍNH`: `// nghiệm duy nhất khi γ < 1` (thay `// nghiệm duy nhất`);
- dòng `KIỂM-PHẦN-DƯ(...)` ở hàm chính: `// độ lệch khỏi v = r + γPv`;
- dòng kiểm tổng hàng: `// p hợp lệ thì tổng hàng ≤ 1` (thay `// tổng hàng ≤ 1`). Như vậy rõ đây là kiểm dữ liệu;
- dòng `A ← I − γP`: `// từ v = r + γPv`;
- dòng dung sai: `// dung sai theo cỡ của r`;
- dòng đầu của `TÍNH-Q`: `// làm a trước, sau đó theo π (qua v)`. Chú thích này cho biết `TÍNH-Q` đo gì, và vì sao nó không nhận $\pi$ làm đầu vào.

Nếu dòng quá dài cho bố cục hai cột, xuống dòng phần "không tính A⁻¹; trả v" (cột trái `L03-4-03` lên 8 dòng).

### C. Trực quan hóa: mạch thuật toán chính chưa có hình nào

**4. `L03-4-01` — Trực quan hóa, Hiểu trực quan thuật toán.** Quá trình "lập → giải → kiểm" đang là ba gạch đầu dòng, và hệ $(I-\gamma P_\pi)v=r_\pi$ không có trên mặt trang.
- **Hình đề xuất** `giai-he-ba-viec.svg`: một dải ngang ba hộp nối mũi tên.
  - Hộp "lập hệ" có mũi tên ra mang nhãn $P_\pi$, $r_\pi$.
  - Hộp "giải hệ" ghi bên trong $(I-\gamma P_\pi)v=r_\pi$, nhãn dưới "hữu hạn phép tính".
  - Hộp "kiểm phần dư" có nhãn "thay nghiệm vào hệ".
  - Một hộp thứ tư "tính q" vẽ nét đứt, nhận mũi tên từ $v$ (ra mắt ở listing).
  - Fragment hiện từng hộp, cùng lúc với các dòng `aligned` tương ứng: hộp 2 với dòng 1–3, hộp 3 với dòng 4.
- Hình thay cho `ul`. Mặt trang còn câu nối, một dòng "**Phần dư** (residual): độ lệch khi thay nghiệm vào hệ.", hình và hai công thức hiển thị: khoảng 23 âm tiết, dưới trần 30 của trang có hình.
- Câu nối mới, nêu đích của mạch: "Mọi MDP hữu hạn: giải hệ một lần." (8 chữ). Ý "không cộng chuỗi" chuyển vào nhãn hộp "giải hệ".
- Phương án chỉ dùng chữ, nếu không vẽ hình: bullet 2 thành "Giải $(I-\gamma P_\pi)v=r_\pi$ sau hữu hạn phép tính, không cộng chuỗi." Trang khoảng 34 âm tiết, 3 ký hiệu.

**5. `L03-4-04` — Trực quan hóa, Liên kết ví dụ–toán.** Nhắc lại đề xuất 4 của lần trước. Bước `LẬP-HỆ` biến đồ thị thành ma trận, nhưng trang chỉ có bảng.
- **Hình** `matrix-graph-pinh.svg`, cùng kiểu với `matrix-graph-pi1.svg` của mạch 3:
  - Bên trái: đồ thị M, N, Q. Q là ô xám có nhãn "kết thúc". Ba cạnh của luôn nhanh vẽ nét liền: M→M "½, +2", M→N "½, +2", N→Q "1, −10". Các cạnh "chậm" vẽ mờ.
  - Bên phải: lưới $P$ (hàng, cột M và N) ghi $\tfrac12,\tfrac12$ / $0,0$; cột $r$ ghi $2$ / $-10$; cột tổng hàng ghi $1$ / $0$.
  - Mũi tên nối mỗi cạnh với ô của nó. Cạnh N→Q chỉ nối tới $r_{\mathrm N}$, kèm nhãn "không cột Q".
  - Fragment của hàng M (hàng N) trong bảng tô đồng thời các cạnh và hàng lưới tương ứng.
- Trong bảng, cột phản hồi ghi $1\cdot\tfrac12$ thay cho $\tfrac12$ (số trong ô không tính). Như vậy thừa số $\pi=1$ hiện ra ngay ở vết tất định.
- Trang vẫn khoảng 25 âm tiết, dưới trần 30.

### D. Vết giải và câu hỏi

**6. `L03-4-05` — Hiểu trực quan thuật toán.** Ma trận $A$ đã có dạng tam giác, nên vết không cho thấy phép "khử" của khử Gauss. Đổi ô phép tính hàng 2 (đang lặp lại ô kết quả) thành "hàng Nóng chỉ có một ẩn" (+3 âm tiết, khoảng 33). Sinh viên khi đó hiểu vì sao bước khử ở đây là rỗng, chỉ còn thế ngược. Ghi chú diễn giả có thể nêu một bước khử trên $A$ của chọn đều.

**7. `L03-4-09` — Mạch dẫn dắt, Liên kết ví dụ–toán.**
- **Tiêu đề sai nội dung:** "Câu hỏi: chi phí với một nghìn trạng thái" trong khi hộp hỏi về `LẬP-HỆ`. Đổi thành "Câu hỏi: `LẬP-HỆ` dưới chọn đều".
- Cho thừa số $\pi\cdot p$ hiện ra (đây là mục đích của câu hỏi):
  - Lời giải: "**Lời giải:** trọng số bằng xác suất chọn nhân xác suất phản hồi:" (bỏ ba số nội dòng).
  - Hiển thị 1: $w_{\mathrm M}=\tC{\tfrac12}\cdot\tfrac12=\tfrac14,\ w_{\mathrm N}=\tC{\tfrac12}\cdot\tfrac12=\tfrac14,\ w_{\mathrm Q}=\tC{\tfrac12}\cdot1=\tfrac12$.
  - Hiển thị 2: giữ nguyên.
  - Trang còn 2 công thức hiển thị, 1 ký hiệu nội dòng, số âm tiết không đổi.

**8. `L03-4-06` — Văn phong (tinh chỉnh).** Diễn giải đang ghi "lái chậm một bước rồi luôn nhanh được nhiều hơn". Viết rõ: "lái chậm một bước rồi theo luôn nhanh: lợi tức kỳ vọng lớn hơn ở cả hai trạng thái." Trang khoảng 32 âm tiết.

### E. Cài đặt, hội tụ, bài tập

**9. `L03-4-07` — Ý đồ của mạch, Từ lý thuyết đến thuật toán.**
- Bullet 3 thành "Kiểm $\tB\gamma<1$, tổng hàng và phần dư." Đây là điểm cài đặt có thật trong mã `giai_tuyen_tinh`, và đưa thêm $\gamma<1$ lên mặt trang.
- Dòng kết quả: "Chọn đều: $\tD v\approx(1{,}41;\,-4{,}94)$, điền ô "?" của bảng mở đầu." Sinh viên khi đó thấy câu hỏi của mạch 1 được trả lời. Trang khoảng 36 âm tiết.
- Thứ tự hiện tại (kết quả chọn đều ở `L03-4-07`, rồi `L03-4-09` dựng một hàng của nó) dùng được, nếu đọc như "đây là cách máy ra con số vừa thấy". Chuyển kết quả xuống `L03-4-09` sẽ vượt trần 40 và 4 ký hiệu, nên không đề xuất.

**10. `L03-4-08` — Cân bằng trực giác–chứng minh (tinh chỉnh).** Hàng "Sai số: chỉ làm tròn, nếu đúng $p$" nói gộp không chệch và không phương sai, nhưng sinh viên phải tự suy ra. Nếu trần 50 của trang "Hội tụ: …" được lint chấp nhận, đổi ô thành "không chệch, không phương sai; chỉ làm tròn, nếu đúng $p$".

**11. `L03-4-10` — Mạch dẫn dắt (tinh chỉnh).**
- Câu nối ra "Mỗi lần giải chỉ cho một chính sách." lặp hàng "Mỗi lần" của `L03-4-08`.
- Có thể thay bằng ý mở mạch 5 mà chính mạch này vừa tạo ra: "Đổi hành động đầu được nhiều hơn: cần so sánh chính sách." Cách thay này phụ thuộc vào trần của trang (Câu hỏi 1).

### F. Siêu dữ liệu của storyboard (không lên mặt trang, nhưng gây lẫn cho người dựng)

**12.** Các chỗ còn sót từ bản cũ:
- `L03-4-00` Liên kết "→ listing": nay là "→ ý tưởng `L03-4-01`".
- `L03-4-01` Liên kết "← phản ví dụ; → câu hỏi" và câu "Trang chuyển từ cuối mạch 3…": nay là "← tiêu đề mạch; → listing".
- `L03-4-01` và `L03-4-04` … `L03-4-06` đều ghi "ví dụ duy nhất của mạch, phần …": mạch 4 nay có hai phép tính tay ($\pi_1$ và luôn nhanh) trên cùng ví dụ chung. Ghi lại cho đúng.
- `L03-4-02` Số đếm ghi "mỗi cột ≤ 8 dòng, toàn thuật toán 22 dòng": cột phải nay có 9 dòng, toàn thuật toán 27 dòng (vẫn trong luật).
- `L03-4-09` "Quyết định" và tiêu đề (điểm 7).

---

## Câu hỏi cho tác giả

1. **`L03-4-10`:** trang "Bài tập: …" không có lời giải được trần 60 theo lint, nhưng trang này có hình. Luật chốt chỉ nói trang "So sánh …", "Tổng kết: …", "Bảng …" giữ trần 60 khi có hình. Nếu áp trần 30, trang đang ở 59 âm tiết thì không sửa được trong luật nếu không bỏ hình hoặc tách trang. Câu hỏi này còn mở từ lần trước. Tôi không trừ điểm.
2. **`L03-4-08`:** luật cho trang "Hội tụ: …" không hình trần 50, nhưng `deck_lint.py` chỉ cho 40, và storyboard tự giữ ≤ 40. Đề xuất 10 (và phần dư âm tiết cho đề xuất 2) phụ thuộc vào việc này. Đây là chỗ công cụ lệch luật. Tôi không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: từ `L03-4-01` ("giải một lần, không cộng chuỗi"), Đầu vào "MDP hữu hạn" và `L03-4-07`, `L03-4-08` thấy được mục đích và giới hạn, nhưng đích cụ thể (ô "?" của chọn đều, hệ $n$ ẩn) chỉ hiện ở cuối mạch, không ở trang mở mạch. |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước và phần lớn lý do từ listing có chú thích và vết chạy, nhưng vì sao nghiệm duy nhất ($\gamma<1$) và vì sao khử Gauss thay nghịch đảo ở `L03-4-01` không có trên mặt trang. |
| Mạch dẫn dắt | 8 | 8: thứ tự ý tưởng → listing → chạy tay → cài đặt → hội tụ → câu hỏi → bài tập nay đúng NT-RL-14, bài tổng hợp đã về cuối mạch 6; còn chỗ chuyển nghịch đảo → khử Gauss thiếu lý do và tiêu đề `L03-4-09` sai nội dung. |
| Trực quan hóa | 7 | 7: bảng vết hiện dần rõ hơn (cột $q-v$, `rowspan`), nhưng mạch thuật toán chính không có hình nào; đồ thị → ma trận của `LẬP-HỆ` và quá trình lập–giải–kiểm chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | 8: mỗi hàm con có dòng thay số đủ bước trên luôn nhanh và chọn đều; còn hạng tử $\max(1,\lVert r\rVert_\infty)$ chưa có nghĩa và thừa số $\pi$ trong $w$ chưa tách ra ở `L03-4-09`; được thêm 0,5 vì hai chỗ còn lại là hạng tử phụ. |
| Cân bằng trực giác–chứng minh | 8 | 8: có trực giác (khớp Bài 02, phần dư 0, $q>v$) và "Bảo đảm:", nhưng "Bảo đảm" chỉ dẫn "giả thiết chung", không có dòng "$\gamma<1$ nên $A$ khả nghịch". |
| Từ lý thuyết đến thuật toán | 8 | 8: chú thích mới gắn trọng số, nghiệm, phần dư, $q$ với tính chất; còn dòng $A\leftarrow I-\gamma P$, kiểm tổng hàng và dung sai chưa gắn với tính chất nào. |
