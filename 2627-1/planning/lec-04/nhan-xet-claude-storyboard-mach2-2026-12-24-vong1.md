# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-04/storyboard.md` tại `0e5bc8e` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-12, L04-2-02, L04-2-03, L04-2-04, L04-2-11, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Đánh giá chính sách lặp", Bài 04: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-2-12). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard mạch 2, phần chung và các mục 1–2 của ghi chú. Dưới đây là báo cáo.

# Báo cáo storyboard mạch 2 "Đánh giá chính sách lặp" (Bài 04)

## Kể lại như sinh viên

*Tôi chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L04-2-00` đến `L04-2-12`.*

### 1. Ý đồ của mạch

Mạch viết lại phương trình Bellman của một chính sách thành "bảng vào, bảng ra" qua toán tử $T_\pi$. Khi đó $v_\pi$ là bảng không đổi qua $T_\pi$ (`L04-2-01`). Lặp vế phải từ bảng 0 thì sai số giảm dần: $\tfrac72,\tfrac32,\tfrac34$ (`L04-2-02`). Tính co nói điều này đúng với mọi MDP hữu hạn có $\gamma<1$ (`L04-2-03`–`L04-2-05`). Phần dư cho biết khi nào dừng, với sai số không quá $\varepsilon$ (`L04-2-06`). Ghép các ý đó lại được ĐÁNH-GIÁ-LẶP, mỗi lượt tốn $O(n^2m)$ (`L04-2-07`–`L04-2-10`).

Phần **vì sao cần** thì không rút ra được từ trang chiếu:
- **Vì sao không giải hệ như Bài 03** (`L04-2-01`, `L04-2-02`): mãi tới ô "giải hệ: $\tfrac23n^3$" ở `L04-2-10` mới thấy so sánh. Trang cũng không nói lặp lợi hơn giải hệ trong điều kiện nào.
- **Vì sao cần thêm phần dư** (`L04-2-06`): trang không nói rằng chặn $\gamma^k$ chứa $v_\pi$, là chính đại lượng chưa biết.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP

- **Ý tưởng trong một câu.** Thay bảng hiện có vào vế phải của phương trình Bellman để được bảng mới, rồi lặp lại cho tới khi bảng gần như đứng yên.
- **Các bước bằng lời** (`L04-2-07`):
  1. Bắt đầu từ bảng toàn 0.
  2. Quét: tính bảng mới ở mọi trạng thái. Mỗi ô lấy trung bình, theo chính sách và theo xác suất phản hồi, của "thưởng bước đầu cộng chiết khấu nhân giá trị trạng thái kế đọc từ bảng cũ". Bảng cũ giữ nguyên suốt lượt.
  3. Đo độ thay đổi lớn nhất giữa bảng mới và bảng cũ.
  4. Nếu độ thay đổi không quá ngưỡng thì trả bảng cũ, nhãn "đạt ngưỡng". Nếu đã hết ngân sách lượt thì trả bảng cũ, nhãn "hết ngân sách".
  5. Nếu chưa dừng thì nhận bảng mới và lặp lại.
- **Vì sao giải được bài toán.** Mỗi lượt kéo khoảng cách tới $v_\pi$ lại ít nhất theo hệ số $\gamma$ (`L04-2-03`, `L04-2-05`). Độ thay đổi nhân $\tfrac1{1-\gamma}$ chặn được sai số, nên chọn ngưỡng $(1-\gamma)\varepsilon$ thì bảo đảm sai số $\le\varepsilon$ (`L04-2-06`).
- **Khác giải hệ ở đâu.** Không giải hệ. Mỗi lượt rẻ hơn ($n^2m$ so với $\tfrac23n^3$) nhưng phải chạy nhiều lượt, và chỉ được nghiệm xấp xỉ (`L04-2-10`).

Những chỗ không rút ra được từ trang chiếu:
- `L04-2-02`: "đồng bộ" nghĩa là gì. Phải đến chú thích "V giữ cố định cả lượt" của listing ở `L04-2-07` mới thấy.
- `L04-2-02`: các số $\tfrac72,\tfrac32,\tfrac34$ đo so với cái gì. Trang không có $v_{\pi_1}$; chuẩn cực đại tới `L04-2-03` mới có; $V_2(\mathrm N)=\tfrac74$ không có trên trang.
- `L04-2-08`: bảng nhảy từ $k=3$ sang $k=9$. Sinh viên phải tự đoán $\Delta$ giảm một nửa mỗi hàng, và vì sao lại dừng ở 9.
- `L04-2-09`: "So số thực: ngân sách bảo đảm dừng". Trang không nói vì sao phép so số thực có thể không bao giờ dừng. "Cột riêng" là cột của mảng nào cũng không rõ.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ không rút ra được |
|---|---|---|
| $(T_\pi V)(s)$ (`L04-2-01`) | (1) xác suất chọn $a$; (2) thưởng bước đầu; (3) giá trị trạng thái kế, chiết khấu một lần. Tổng lại là "thưởng một bước cộng phần còn lại theo bảng $V$". | Ở dòng thay số `L04-2-02`, số hạng (1) biến mất mà không có lời giải thích: $\pi_1$ chọn nhanh ở Mát, nên (1) bằng 1 cho nhanh và 0 cho chậm. Thừa số $p$ không có nhãn. |
| $v_\pi=T_\pi v_\pi$ (`L04-2-01`) | $v_\pi$ là bảng không đổi qua $T_\pi$. | Không có dòng kiểm trên xe đua. Không có dấu hiệu cho biết đây là phương trình Bellman đã học, không phải kết quả mới. |
| Mệnh đề (a), (b) (`L04-2-03`) | (b): hai bảng sau một lần áp dụng $T_\pi$ gần nhau hơn, ít nhất theo hệ số $\gamma$. | (a) không được dùng ở đâu trong mạch, nên sinh viên không biết nó để làm gì. Hình chỉ có chênh lệch 1 và 1; các bảng $T_{\pi_1}U=(3;2)$, $T_{\pi_1}V=(2;1)$ không có trên trang. |
| Dòng (1)–(3) (`L04-2-04`) | Thưởng triệt tiêu khi lấy hiệu; phần tử không âm cho tính đơn điệu; tổng hàng $\le1$ cho tính co. | $r_\pi$, $P_\pi$ và dạng $r_\pi+\gamma P_\pi V$ không được nhắc lại. Trang không nói vì sao chênh lệch mới nhỏ hơn chênh lệch cũ: nó là trung bình có trọng số của chênh lệch cũ. |
| $\lVert V_k-v_\pi\rVert\le\gamma^k\lVert V_0-v_\pi\rVert$ (`L04-2-05`) | Sai số giảm ít nhất theo $\gamma$ mỗi lượt. Hình cho thấy cột sai số thật nằm dưới đường chặn. | Không có dòng chứng minh. Tính duy nhất của điểm bất động không được nêu. |
| $\lVert V-v_\pi\rVert\le\Delta_\pi(V)/(1-\gamma)$ (`L04-2-06`) | (1) đo được từ bảng; (2) là mẫu số. Thay số: chặn 4, sai số thật $\tfrac72$. | Không biết vì sao lại là $\tfrac1{1-\gamma}$. Chú giải (2) "nhỏ khi $\gamma$ gần 1" không nói tác dụng lên kết quả (chặn phình ra). |
| Số lượt $\le\log\frac{\Delta(V_0)}{\eta}/\log\frac1\gamma\approx\frac c{1-\gamma}$ (`L04-2-10`) | Hệ số chiết khấu càng gần 1 thì càng cần nhiều lượt. | Không có bước $\Delta(V_k)\le\gamma^k\Delta(V_0)$ sinh ra công thức. $c$ không có nghĩa. Không có dòng thay số cho $\gamma=\tfrac12$ (ra 9 lượt). |

---

## Kiểm trình tự NT-RL-14 và ranh giới

### Mạch 2 trong vòng đủ (các bước 4–8 và 10)

| Bước yêu cầu | Trang hiện tại | Nhận xét |
|---|---|---|
| 4 tính chất | `2-01`, rồi `2-03`, `2-04`, `2-06` | **Lệch.** Các tính chất bị cắt đôi: `2-03`–`2-06` nằm sau trang ý tưởng `2-02`. |
| 5 ý tưởng + cập nhật tính tay | `2-02` | Đủ cập nhật tính tay ($V_1$, $V_2(\mathrm M)$). Nhưng trang đứng trước phần lớn tính chất. |
| 6 listing → chạy tay ngay sau | `2-07` → `2-08` | Đạt. Hai hàm con có tên, fragment theo hàm con. |
| 7 cài đặt (không mã) | `2-09` | Đạt. |
| 8 đánh giá: hội tụ, điều kiện, chệch–phương sai, chi phí | `2-05` (trước listing), `2-10` | **Lệch.** Kết quả hội tụ $\gamma^k$ và phản ví dụ $\gamma=1$ là đánh giá của thuật toán nhưng đứng ở vị trí bước 4. `2-10` tên "Hội tụ và chi phí" nhưng chỉ có chi phí. **Thiếu** dòng chệch–phương sai. |
| 10 câu hỏi, bài tập | `2-11`, `2-12` | Đạt. Lời giải không có trên trang bài tập. Có một lỗi nhãn ở `2-12` (xem dưới). |

### Ranh giới với Bài 02–03 và giả thiết

- Không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman: **đạt** về nội dung. Nhưng chưa đánh dấu chỗ nào là nhắc lại:
  - $v_\pi=T_\pi v_\pi$ ở `2-01` trông như một đẳng thức mới;
  - chuẩn cực đại ở câu nối `2-03` được viết như một định nghĩa;
  - $P_\pi$, $r_\pi$ ở `2-04` xuất hiện mà không nhắc lại.

  Nên đặt nhãn "Nhắc lại:" ở các chỗ này.
- Giả thiết:
  - MDP hữu hạn và $\gamma<1$ có ở `2-03` và `2-05`.
  - "Mô hình" (biết $p$) có ở Đầu vào `2-07`.
  - `2-06` không ghi $\gamma<1$, dù mẫu số $1-\gamma$ cần nó. Nên ghi.
- Về $v_*$: mạch 2 không dùng $v_*$ và không dựa vào định lý điểm bất động Banach. Sự tồn tại của $v_\pi$ đã có từ Bài 03. **Đạt.** Khi thêm dòng chứng minh cho `2-05`, nên dùng $v_\pi=T_\pi v_\pi$ cộng tính co, không dùng Banach, để giữ đúng ranh giới này.

---

## Góp ý theo trang (ưu tiên trước)

### P1. Sắp lại thứ tự cho đúng NT-RL-14 (Mạch dẫn dắt)

Thứ tự đề xuất, giữ nguyên 13 trang và 26 phút:

`2-00` → `2-01` điểm bất động → `2-03` tính co → `2-04` ý tưởng chứng minh → `2-06` phần dư chặn sai số → `2-02` ý tưởng → `2-07` listing → `2-08` chạy tay → `2-09` cài đặt → `2-05` "Hội tụ: ĐÁNH-GIÁ-LẶP" → `2-10` "Chi phí: ĐÁNH-GIÁ-LẶP" → `2-11` → `2-12`.

Vì sao thứ tự này vẫn chạy được:
- Chứng minh chặn phần dư chỉ cần tính co và $v_\pi=T_\pi v_\pi$, không cần `2-05`.
- Ví dụ ở `2-06` ($V_0=0$, $T_{\pi_1}V_0=(2;1)$) đã có sẵn trong hình `contraction-pair`, vì cặp bảng ở đó gồm $V=0$. Chỉ cần ghi nhãn $T_{\pi_1}V=(2;1)$ lên hình.
- Trang ý tưởng `2-02` lúc này tận dụng được cả hai tính chất. Câu nối gợi ý: "Không giải hệ: lặp vế phải, dừng khi phần dư $\le\eta$." Cập nhật tính tay giữ là $V_2(\mathrm M)=\tfrac{11}4$.
- Đặt `2-05` sau trang cài đặt thì hình `error-halving` dùng đúng các số sinh viên vừa thấy trong vết chạy.

Cách này mất cái mồi quy nạp "sai số giảm một nửa, vì sao?". Có thể lấy lại mồi đó ở câu nối của `2-03`: "Hai bảng cách nhau 4; qua $T_{\pi_1}$ còn cách 1:".

### P2. Nêu lý do ở các chỗ chuyển (Ý đồ, Mạch dẫn dắt)

- **`L04-2-01`:** thay dòng "Trực quan." bằng: "Nhắc lại: phương trình Bellman của Bài 03. Trực quan: vế phải dùng như phép gán, bảng vào, bảng ra; $v_\pi$ là bảng không đổi, không cần giải hệ." Đây không phải câu nối, nên không đụng tới quyết định TB30.
  - Gộp hai công thức hiển thị thành một, có thêm dòng kiểm trên xe đua: $v_{\pi_1}=T_{\pi_1}v_{\pi_1}$, tức $(\tfrac72;\tfrac52)=(2+\tfrac12\cdot3;\ 1+\tfrac12\cdot3)$, với $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$.
  - Làm vậy thì $v_{\pi_1}$ được nhắc lại ngay từ đầu mạch, và phương trình điểm bất động có dòng thay số.
- **`L04-2-06`:** thêm câu nối: "Chặn $\gamma^k$ chứa $v_\pi$, chưa biết; phần dư tính được từ bảng:".
- **`L04-2-02`:** thêm một dòng ngắn: "đồng bộ: mọi ô mới đọc cùng bảng cũ".

### P3. Thêm dòng chứng minh còn thiếu (Cân bằng trực giác–chứng minh)

- **`L04-2-05`** (khi đã thành "Hội tụ: ĐÁNH-GIÁ-LẶP"): thêm một công thức hiển thị, $V_k-v_\pi=T_\pi V_{k-1}-T_\pi v_\pi$, mỗi lượt co một lần. Ghi thêm "nghiệm duy nhất" vào hệ quả. Chuyển dòng "Bảo đảm" từ `2-10` sang đây. Trang vẫn dưới trần 40.
- **`L04-2-06`:** thay dòng "Trực quan." bằng hình chuỗi hình học (H2, mô tả ở dưới). Hình vừa là trực giác vừa là ý tưởng chứng minh: các bước nhảy về sau không vượt quá $\Delta,\gamma\Delta,\gamma^2\Delta,\dots$, và tổng của chúng là $\tfrac{\Delta}{1-\gamma}$.
  - Đưa dòng thay số "2; chặn 4; thật $\tfrac72$" vào nhãn hình. Chỗ công thức hiển thị thứ hai được giải phóng thì dùng cho dòng tam giác $\lVert V-v_\pi\rVert\le\Delta_\pi(V)+\gamma\lVert V-v_\pi\rVert$.
  - Sửa chú giải (2) thành "(2) chia cho số nhỏ: $\gamma=0{,}9$ nhân 10". Câu này nói được tác dụng của mẫu số và nối thẳng với `2-11`.
  - Trang có hình thì trần là 30, nên bỏ "Trực quan." là cần thiết.
- **`L04-2-10`:** ô "Số lượt" cần dòng sinh ra nó: $\Delta(V_k)\le\gamma^k\Delta(V_0)$. Thay $c$ bằng chữ "tăng như $\tfrac1{1-\gamma}$". Thêm thay số "$\gamma=\tfrac12$: $\log400/\log2\approx8{,}6$, đủ 9 lượt".

### P4. `L04-2-04`: trực quan của tính co trên chính ví dụ (Liên kết ví dụ–toán)

Dòng "Trực quan." hiện tại nói về Nóng dưới luôn nhanh, chỉ giải thích được vì sao tổng hàng có thể nhỏ hơn 1. Đề xuất thay bằng:

"Trực quan. Chênh lệch mới ở mỗi ô là $\gamma$ nhân trung bình chênh lệch cũ ở ô kế: $\tfrac12(\tfrac12\cdot4+\tfrac12\cdot0)=1\le2$."

Câu này dùng đúng cặp bảng của `2-03`. Thêm nữa:
- thêm "Nhắc lại: $T_\pi V=r_\pi+\gamma P_\pi V$ (Bài 03)";
- bỏ các nhãn đậm "Lộ trình.", "Đơn điệu.", "Co." vì không có trong danh sách nhãn được phép; viết các mục danh sách dạng thường.

### P5. `L04-2-03`: tính đơn điệu (a) chưa có chỗ dùng

Thêm "Lưu ý: (a) dùng khi so giá trị của hai chính sách." Câu này không nêu tên bài sau. Ghi thêm nhãn $T_{\pi_1}U=(3;2)$, $T_{\pi_1}V=(2;1)$ vào hình.

### P6. `L04-2-07`: nối từng dòng của listing với tính chất (Từ lý thuyết đến thuật toán)

- Chú thích "▷ quét": "▷ lặp $T_\pi$, bảng co về $v_\pi$".
- Chú thích "▷ kiểm dừng": "▷ $\Delta\le\eta$ thì sai số $\le\varepsilon$".
- Dòng ngân sách: "▷ bảo đảm dừng".
- Đầu vào thiếu $\gamma$ trong khi chữ ký hàm có $\gamma$; nên thêm vào.

### P7. `L04-2-08`: vết chạy còn chỗ phải đoán

- Thêm cột "chặn $2\Delta$" như ở ghi chú: 4; $\tfrac32$; $\tfrac34$; $\tfrac38$; …; $\tfrac3{512}$. Số trong ô bảng không tính vào số đếm.
- Thêm một hàng xám "$k=4$–$8$: $\Delta$ giảm một nửa mỗi hàng" giữa hàng $k=3$ và $k=9$.
- Ở hàng $k=1$, cột chặn ($\tfrac32$) bằng đúng sai số thật. Vậy là ví dụ thấy luôn chặn chặt.

### P8. `L04-2-09`: viết rõ hai điểm cài đặt

- "Mảng chuyển thêm một cột cho trạng thái kết thúc; giá trị ở đó luôn 0."
- "Ngưỡng ở cỡ sai số làm tròn: phần dư có thể không xuống dưới ngưỡng; ngân sách bảo đảm dừng."

### P9. `L04-2-10`: chi phí phải trả lời được giới hạn $n^3$ của Bài 03

- Thêm ô mô hình thưa: $O(nmd)$.
- Thêm hàng "Chệch–phương sai: không lấy mẫu nên không có phương sai; chệch chỉ do dừng sớm, $\le\varepsilon$". Hàng này đang thiếu ở bước 8.
- Thêm một dòng điều kiện, kiểu "mô hình đặc: lợi hơn giải hệ khi số lượt dưới $\tfrac{2n}{3m}$".
  - Lý do: notebook CartPole ($n=324$, $\gamma=0{,}99$) chạy 218 lượt, khoảng $4{,}6\cdot10^7$ phép tính, nhiều hơn một lần giải hệ (khoảng $2{,}3\cdot10^7$). Nếu trang không nêu điều kiện, sinh viên sẽ hiểu sai rằng lặp luôn rẻ hơn.
  - Dòng này phải thêm vào Nhận xét 04.9 của ghi chú trước, để mặt trang không vượt nguồn.

### P10. `L04-2-12`: bỏ nhãn "Câu hỏi:"

Bỏ nhãn này ở đề bài tập, chỉ để đề bài dạng thường. Như vậy mạch còn đúng một "Câu hỏi:" ở `2-11`, khớp với ghi chú của chính storyboard ở `2-04`.

---

## Hình đề xuất

- **H1, sửa `one-step-backup-deck.svg` (`L04-2-02`).** Thêm lớp thứ hai (fragment): hai cây giữ nguyên, các lá đổi thành $V_1=(2;1)$, các gốc ghi $V_2=(\tfrac{11}4;\tfrac74)$. Thêm một mũi tên "đọc bảng cũ" từ hàng $V_k$ xuống hàng $V_{k+1}$ để vẽ nghĩa của "đồng bộ".
- **H2, hình mới `residual-geometric-deck.svg` (`L04-2-06`).** Trục ngang là giá trị ở Mát, từ 0 tới 4, với hai thanh xếp chồng:
  - thanh trên, "bước nhảy thật": các đoạn $2,\tfrac34,\tfrac38,\dots$, tổng $\tfrac72$, dừng đúng ở vạch $v_{\pi_1}(\mathrm M)$;
  - thanh dưới, "chặn": các đoạn $2,1,\tfrac12,\dots$, tổng 4, nét đứt;
  - nhãn ngắn: "$\Delta=2$", "chặn $\tfrac{\Delta}{1-\gamma}=4$".
- **H3, sửa `contraction-pair-deck.svg` (`L04-2-03`).** Dưới hai nhóm cột, ghi $T_{\pi_1}U=(3;2)$ và $T_{\pi_1}V=(2;1)$. Thêm một mũi tên từ cột "4 ở Mát, 0 ở Nóng", qua chữ "trung bình $\cdot\gamma$", tới cột "1".
- **H4, giữ `error-halving` và `sweeps-vs-gamma`.** Khi đã chuyển sang vị trí sau cài đặt, các cột của `error-halving` trùng với vết chạy `2-08`.

---

## Điểm trừ theo tiêu chí

- **Mạch dẫn dắt**
  - Lệch NT-RL-14: tính chất `2-03`–`2-06` đứng sau ý tưởng `2-02`.
  - Lệch NT-RL-14: hội tụ `2-05` (thuộc bước 8) đứng trước listing.
  - Bước 8 thiếu chệch–phương sai (`2-10`).
  - Chuyển thiếu lý do ở `2-03` và `2-06`.
  - Bước nhảy từ $k=3$ sang $k=9$ ở `2-08`.
  - Cách sửa: P1, P2, P7, P9.
- **Ý đồ của mạch.** Lý do "không giải hệ" và "phần dư thay cho sai số" không có trên trang `2-01`, `2-06`. Cách sửa: P2.
- **Hiểu trực quan thuật toán.** "Đồng bộ" chưa giải thích ở `2-02`. Ở `2-06`, bước then chốt (vì sao ngưỡng $(1-\gamma)\varepsilon$ đủ) chỉ có công thức. Cách sửa: P2, P3.
- **Trực quan hóa.** Chặn phần dư không có hình (`2-06`). Hình `2-03` phải đọc kèm số ở chỗ khác. Hình `2-02` chỉ vẽ lượt 1. Cách sửa: H1–H3.
- **Liên kết ví dụ–toán.** Số hạng (1) của $T_\pi$ biến mất mà không có lời giải thích (`2-02`). Công thức số lượt không có dòng thay số (`2-10`). Phương trình điểm bất động không có dòng kiểm (`2-01`). Cách sửa: P2, P3, P4.
- **Cân bằng trực giác–chứng minh.** Kết quả $\gamma^k$ (`2-05`), chặn phần dư (`2-06`) và chặn số lượt (`2-10`) đều chưa có dòng chứng minh. Trực quan ở `2-04` không nói ý cốt lõi của tính co. Cách sửa: P3, P4.
- **Từ lý thuyết đến thuật toán.** Dòng ngân sách $K$ chỉ được giải thích sau listing. Các chú thích của listing không nhắc tới tính chất. Cách sửa: P6.
- **Văn phong** (không chấm riêng):
  - nhãn ngoài danh sách được phép ở `2-04`;
  - hai "Câu hỏi:" trong một mạch (`2-11`, `2-12`);
  - chưa đánh dấu "Nhắc lại:" ở `2-01`, `2-03`, `2-04`.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm cần tác giả xác nhận:
1. **TB30 cho trang `L04-2-01`.** Quy định không có câu nối trên trang mở mạch có cấm cả dòng "Ý nghĩa:" hay "Trực quan." nêu lý do "không cần giải hệ" không? Nếu có cấm thì lý do đó chuyển xuống câu nối của `2-02`.
2. **Nguồn cho dòng điều kiện ở `L04-2-10`.** Dòng "lặp lợi hơn giải hệ khi số lượt dưới $\tfrac{2n}{3m}$" tính ra từ số liệu của ghi chú nhưng chưa có trong ghi chú. Tác giả có đồng ý thêm một câu vào Nhận xét 04.9 không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và mốc 8: việc của mạch rõ, nhưng lý do không giải hệ chỉ lộ ra ở ô bảng `2-10`, và lý do cần phần dư không có trên trang `2-06`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước và lý do, nhưng nghĩa của "đồng bộ" (`2-02`) và lý do ngưỡng $(1-\gamma)\varepsilon$ đủ (`2-06`) chỉ có công thức hoặc tới muộn. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng nhưng lệch NT-RL-14 hai chỗ (tính chất sau ý tưởng; hội tụ trước listing), thiếu chệch–phương sai, chuyển đột ngột ở `2-03`, `2-06`, `2-08`. |
| Trực quan hóa | 8 | Mốc 8: các hình sai số và số lượt mang ý chính, nhưng chặn phần dư chưa có hình và hình `2-03` phải đọc kèm số ở chỗ khác. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $T_\pi$ và chặn phần dư có dòng thay số, nhưng số hạng $\pi(a\mid s)$ biến mất mà không có lời giải thích và công thức số lượt không có dòng thay số. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và mốc 8: tính co có đủ trực giác và chứng minh, nhưng hội tụ $\gamma^k$, chặn phần dư và chặn số lượt thiếu dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng quét, đo, kiểm dừng gắn được với tính chất, nhưng dòng ngân sách $K$ chưa gắn với mục tiêu nào trước listing. |
