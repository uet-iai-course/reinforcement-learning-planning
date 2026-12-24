# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 13 trang (L03-3-00, L03-3-01, L03-3-09, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-08, L03-3-07, L03-2-10, L03-1-05, L03-4-01).
- Điểm: Ý đồ của mạch 7,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-3-09). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo storyboard mạch 3 "Dạng ma trận và nghiệm duy nhất" (Bài 03)

Tôi đã đọc `storyboard-mach.md` (mạch 3, `L03-3-00` … `L03-3-09`), `storyboard-chung.md` và §1, §3, §4.1 cùng các Bài tập 03.2–03.3 của `ghi-chu.md`. Mạch 1 và mạch 4 chỉ có trong bảng ánh xạ của `storyboard-chung.md`, không có mục từng trang. Vì vậy các bước NT-RL-14 nằm ngoài mạch 3 tôi chỉ kiểm theo bảng đó.

---

## Kể lại như sinh viên

*(Tôi chỉ dựa vào mục "Mặt trang" và hình dự kiến, không dùng ghi chú diễn giả.)*

### 1. Ý đồ của mạch

"Ở mạch trước, mỗi trạng thái có một phương trình Bellman. Mạch này gom hai phương trình (Mát, Nóng) thành một hệ, viết hệ bằng ma trận $P_\pi$ và vector $r_\pi$. Sau đó nó chứng minh hệ có đúng một nghiệm khi $\gamma<1$, cho một phản ví dụ khi $\gamma=1$, và giải tay hệ $2\times2$ ra $(3{,}5;2{,}5)$."

Những gì tôi **không rút ra được từ trang chiếu**:
- **`L03-3-01`.** Hai phương trình là của chính sách nào, với $\gamma$ bằng bao nhiêu? Số $\tfrac14$ đến từ đâu? Mặt trang không ghi $\pi_1$, cũng không ghi $\gamma=\tfrac12$.
- **`L03-3-01`.** Vì sao cần "đúng một nghiệm"? Trang chỉ nói "còn thiếu… điều kiện có đúng một nghiệm". Trang không nói rằng nếu hệ có nhiều nghiệm thì giải hệ chưa chắc ra $v_\pi$.
- **`L03-3-01`, `L03-3-08`.** Mạch này liên quan gì đến giới hạn Bài 02 để lại (chọn đều còn "?")? Cả mạch chỉ giải $\pi_1$, mà giá trị $(3{,}5;2{,}5)$ đã biết từ Bài 02. Sinh viên sẽ hỏi: giải lại một đáp số đã biết để làm gì? Trên mặt trang không có chỗ nào nói phương pháp này dùng được cho chọn đều.

### 2. Các phương pháp xuất hiện

**(a) Lập hệ dạng ma trận (`L03-3-02` → `L03-3-04`)**
- Ý tưởng: chính sách đã cố định thì lấy trung bình theo hành động trước, còn lại một ma trận chuyển và một vector thưởng.
- Bằng lời: mỗi cạnh của đồ thị $\pi_1$ thành một ô của ma trận. Thưởng một bước thành một ô của vector. Hàng $i$ của $v=r+\gamma Pv$ chính là phương trình tại $s_i$.
- Vì sao giải được bài toán: $n$ phương trình gộp thành một phương trình vector, nên dùng được công cụ của đại số tuyến tính.
- Khác Bài 02: Bài 02 dùng mẹo riêng cho từng chính sách; cách này dùng chung cho mọi chính sách. Nhưng **không rút ra được từ trang chiếu (`L03-3-02`, `L03-3-03`)**, vì:
  - Ví dụ duy nhất là $\pi_1$, một chính sách tất định, nên phép "trung bình theo chính sách" (nhãn (1)) không thấy trên số nào.
  - Định nghĩa đứng trước hình, nên lúc đọc định nghĩa sinh viên chưa có trực giác.
  - Dòng "Luôn nhanh: hàng Nóng toàn 0" (`L03-3-03`) nói về một ma trận không có trên trang.

**(b) Định lý nghiệm duy nhất và chuỗi Neumann (`L03-3-05`)**
- Ý tưởng: $I-\gamma P_\pi$ khả nghịch. Nghiệm duy nhất là $v_\pi$, và bằng tổng thưởng kỳ vọng đã chiết khấu của từng bước.
- Vì sao cần: nó bảo đảm giải hệ thì ra đúng $v_\pi$.
- **Không rút ra được từ trang chiếu (`L03-3-05`):**
  - Vì sao $\gamma^kP_\pi^kr_\pi$ là "thưởng kỳ vọng ở bước $k$". Trang không nói hàng $i$ của $P_\pi^k$ là phân phối trạng thái sau $k$ bước.
  - Số $1{,}5$ trong dòng "Ý nghĩa" đến từ đâu.
  - Giả thiết $\gamma<1$ chỉ nằm trong cụm "giả thiết chung" của mạch 1, trong khi đó là giả thiết then chốt của cả mạch.

**(c) Ý tưởng chứng minh (`L03-3-06`)**
- Bằng lời: nhân với $P_\pi$ không làm tăng "chuẩn cực đại". Nếu $x=\gamma P_\pi x$ thì chuẩn của $x$ không quá $\gamma$ lần chính nó, nên $x=0$. Vậy hệ chỉ có một nghiệm.
- **Không rút ra được từ trang chiếu (`L03-3-06`):**
  - Chuẩn cực đại là gì: trang có ký hiệu $\lVert\cdot\rVert_\infty$ nhưng không có định nghĩa $\max_i\lvert x_i\rvert$.
  - Vì sao nhân với $P_\pi$ không tăng chuẩn: cần "phần tử không âm, tổng hàng không quá 1", mà ý này chỉ nằm ở ghi chú diễn giả của `L03-3-02`.
  - Vì sao "hệ thuần nhất chỉ có nghiệm 0" kéo theo "nghiệm duy nhất": thiếu chữ "khả nghịch".
  - Phần (c), chuỗi Neumann, không có ý tưởng chứng minh.

**(d) Phản ví dụ $\gamma=1$ (`L03-3-07`)**
- Bằng lời: với luôn chậm, hàng Mát cho $v=1+v$, hệ vô nghiệm, và xe không bao giờ dừng.
- **Không rút ra được từ trang chiếu (`L03-3-07`):**
  - Trang có $I-P_{\pi_{\mathrm{ch}}}$ nhưng không có $P_{\pi_{\mathrm{ch}}}$.
  - Ký hiệu $\mathbf 1$ chưa được giải thích.
  - Đẳng thức $(I-P)\mathbf 1=\mathbf 0$ có nghĩa gì (một vector khác 0 bị đưa về 0, nên ma trận không khả nghịch).
  - Số $(-6;-10)$ không có đường tính.

**(e) Giải hệ một lần (`L03-3-08`, ý tưởng của thuật toán chính)**
- Ý tưởng: hệ có nghiệm duy nhất, nên lập ma trận rồi giải một lần.
- Bằng lời: lập $I-\tfrac12P$, tính định thức, nghịch đảo bằng công thức $2\times2$, nhân với $r$, được $(3{,}5;2{,}5)$.
- Vì sao đúng: theo định lý ở `L03-3-05`.
- Khác Bài 02: dùng được cho mọi chính sách.
- **Không rút ra được từ trang chiếu (`L03-3-08`):**
  - "Không lặp" là so với cái gì. Sinh viên chưa biết phương pháp lặp nào. Cái đối lập đang có trên deck là chuỗi Neumann vô hạn số hạng, nhưng trang không nhắc tới.
  - Bước "kiểm nghiệm" không có. "Kết luận: đúng $v_{\pi_1}$ của Bài 02" là so với đáp số đã biết; với chính sách mới thì không làm thế được. Trong khi đó mạch 4 mở bằng "Ba việc của mạch trước", mà mặt trang mạch 3 chỉ cho thấy hai việc.

### 3. Các công thức chính

| Công thức (trang) | Thành phần, kể bằng lời | Chỗ không rút ra được |
|---|---|---|
| $(P_\pi)_{ij}=\sum_a\pi(a\mid s_i)p(s_j\mid s_i,a)$, $(r_\pi)_i=\dots$ (`L03-3-02`) | $\pi(a\mid s_i)$ là trọng số của hành động; $p$, $r$ đã có từ Bài 02 | **Không rút ra được từ trang chiếu (`L03-3-02`):** ô $(i,j)$ đo gì (xác suất sang $s_j$ sau một bước theo $\pi$); tổng hàng không quá 1 |
| $v_\pi=r_\pi+\gamma P_\pi v_\pi\Leftrightarrow(I-\gamma P_\pi)v_\pi=r_\pi$ (`L03-3-04`) | (1) thưởng một bước; (2) giá trị bước sau, chiết khấu $\gamma$, trung bình theo $P_\pi$; có dòng thay số và dòng "Trực quan." | Đủ. Đây là trang tốt nhất của mạch |
| $v_\pi=\sum_k\gamma^kP_\pi^kr_\pi$ (`L03-3-05`) | Số hạng $k$ là thưởng kỳ vọng ở bước $k$, đã chiết khấu; cộng lại ra giá trị | **Không rút ra được từ trang chiếu (`L03-3-05`):** vai trò của $P_\pi^k$; nguồn của số $1{,}5$ |
| $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$; $x=\gamma P_\pi x\Rightarrow x=0$ (`L03-3-06`) | Vế hai đọc được: chuẩn của $x$ không quá $\gamma$ lần chuẩn của chính nó, nên bằng 0 | **Không rút ra được từ trang chiếu (`L03-3-06`):** định nghĩa $\lVert\cdot\rVert_\infty$; lý do của vế một |
| $I-P_{\pi_{\mathrm{ch}}}$, $(I-P_{\pi_{\mathrm{ch}}})\mathbf 1=\mathbf 0$ (`L03-3-07`) | Hàng Mát toàn 0 | **Không rút ra được từ trang chiếu (`L03-3-07`):** $P_{\pi_{\mathrm{ch}}}$; $\mathbf 1$; ý nghĩa "suy biến" |
| Nghịch đảo $2\times2$ và ba dòng tính (`L03-3-08`) | Có "Nhắc lại:", từng dòng tính có số | Đủ (riêng thiếu bước kiểm, xem (e)) |

---

## Kiểm trình tự NT-RL-14 (mười bước) cho Bài 03

| Bước | Nơi trên deck | Kết quả kiểm |
|---|---|---|
| 1. Bài toán | `L03-1-05` (đánh giá chính sách; bảng Bài 02, chọn đều "?") | Đạt: nêu đúng giới hạn "chính sách tổng quát chưa tính tay được" |
| 2. Ví dụ chung | `L03-1-06` (xe đua, năm chính sách, CS188) | Đạt |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon, AlphaZero, Bertsekas 2020) | Đạt. `L03-1-07` (vấn đề trung tâm) chen giữa 2 và 3, nhưng thuộc khung mở đầu nên không tính là lệch |
| 4. Tính chất | mạch 2; mạch 3 (`L03-3-02` … `L03-3-07`) | **Lệch trong mạch 3:** định nghĩa `L03-3-02` đứng trước trực giác và ví dụ có số `L03-3-03`, trái thứ tự vấn đề → trực giác → ví dụ có số → phát biểu |
| 5. Ý tưởng và một bước tính tay | `L03-3-08` | Có, nhưng bước tính tay chỉ ra một đáp số đã biết, và thiếu việc thứ ba (kiểm) mà listing mạch 4 dùng |
| 6. Listing, chạy tay hiện dần | `L03-4-01`, `L03-4-02`; `L03-4-03` … `L03-4-05` | Đạt theo bảng ánh xạ |
| 7. Cài đặt (không mã) | `L03-4-06` | Đạt theo bảng ánh xạ |
| 8. Hội tụ | `L03-4-07` "Hội tụ: phép giải trực tiếp" | Đạt (trang gộp theo quyết định đã chốt) |
| 9. Cải tiến | mạch 5, 6 | Bài khái niệm không đòi cải tiến đầy đủ, không trừ |
| 10. Câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch nội dung (mạch 3: `L03-3-06`, `L03-3-09`); "Bài tập: …" `L03-4-09`, `L03-6-11` | **Lệch cấp bài:** bài tổng hợp có "Lời giải:" (03.14) đặt ở mạch 7 Tổng kết (`L03-7-05`, `L03-7-06`), không ở cuối mạch nội dung cuối. Storyboard tự ghi nhận đây là "lệch 1". Sửa: dời nguyên hai trang sang ngay sau `L03-6-11` |

**Ranh giới với Bài 02 (mạch 3):**
- Mạch 3 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$: đạt.
- Giả thiết: trên `L03-3-04` và `L03-3-05` chỉ có "Giả thiết chung". Hai giả thiết $\gamma<1$ và MDP hữu hạn không hiện trên trang định lý, dù đó là giả thiết của chính mạch này. Nên ghi rõ (xem đề xuất ở `L03-3-05`).
- Dòng "Lưu ý" ở `L03-3-07` ghi "định lý còn đúng" khi $\gamma=1$ và lượt chắc chắn kết thúc. Ghi chú chỉ khẳng định (a), (b), nên mặt trang nói rộng hơn nguồn. Sửa thành "vẫn có nghiệm duy nhất".
- Sự tồn tại nghiệm của phương trình tối ưu không thuộc mạch 3.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
1. `L03-3-01`: không ghi $\pi_1$ và $\gamma=\tfrac12$ trên mặt trang, nên sinh viên không biết hai phương trình từ đâu ra.
2. `L03-3-01`: không nêu lý do cần nghiệm duy nhất (để nghiệm của hệ đúng là $v_\pi$).
3. `L03-3-01`, `L03-3-08`: mạch không quay lại giới hạn Bài 02 (chọn đều "?"). Cả mạch chỉ giải lại một đáp số đã biết.

**Hiểu trực quan thuật toán**
4. `L03-3-08`: "không lặp" không có vế so sánh. Bước kiểm nghiệm vắng mặt, nên "ba việc" mà mạch 4 nhắc tới chỉ thấy được hai.
5. `L03-3-02`, `L03-3-03`: việc lập hệ cho chính sách ngẫu nhiên (lấy trung bình theo hành động) chỉ có công thức, không có số.

**Mạch dẫn dắt**
6. `L03-3-02` → `L03-3-03`: phát biểu đứng trước trực giác và ví dụ có số (lệch trình tự).
7. `L03-3-04`, `L03-3-05`, `L03-3-08`: $(3{,}5;2{,}5)$ xuất hiện ba lần mà mỗi lần không đẩy câu hỏi đi thêm bước nào.
8. Cấp bài: bài tổng hợp có lời giải ở mạch 7 thay vì cuối mạch 6 (lệch NT-RL-14 bước 10). Lỗi này nằm ngoài mạch 3 nên tôi ghi nhận ở đây nhưng chỉ cân nhẹ khi chấm mạch 3.

**Trực quan hóa**
9. Mạch chỉ có một hình (`L03-3-03`). Ba quá trình chỉ viết bằng chữ: chuỗi Neumann theo bước (`L03-3-05`), phép co theo chuẩn cực đại (`L03-3-06`), xe không bao giờ kết thúc dưới luôn chậm (`L03-3-07`).
10. `L03-3-03`: dòng "Luôn nhanh: hàng Nóng toàn 0" cần một ma trận không có trên trang hay trong hình.

**Liên kết ví dụ–toán**
11. `L03-3-02`: ô của $P_\pi$ và $r_\pi$ đo gì không ghi trên trang.
12. `L03-3-05`: số $1{,}5$ không có đường tính; $P_\pi^k$ chưa có nghĩa.
13. `L03-3-06`: $\lVert\cdot\rVert_\infty$ chưa được định nghĩa.
14. `L03-3-07`: thiếu $P_{\pi_{\mathrm{ch}}}$ và nghĩa của $\mathbf 1$.

**Cân bằng trực giác–chứng minh**
15. `L03-3-05`(c): chuỗi Neumann không có ý tưởng chứng minh.
16. `L03-3-06`: bước 1 không có lý do (không âm, tổng hàng không quá 1).

**Từ lý thuyết đến thuật toán**
17. `KIỂM-PHẦN-DƯ` của listing mạch 4 không gắn với tính chất hay mục tiêu con nào đã nêu trên mặt trang mạch 3. `LẬP-HỆ` gắn với định nghĩa `L03-3-02`, `GIẢI-TUYẾN-TÍNH` gắn với định lý `L03-3-05`: hai hàm này đạt.

---

## Đề xuất sửa theo trang

Mạch vẫn giữ 10 trang và không thêm trang. Thứ tự mới:

`3-00` → `3-01` → **`3-03` (lên trước)** → **`3-02`** → `3-04` → `3-05` → `3-06` → `3-07` → `3-08` → `3-09`

Số âm tiết dưới đây là ước lượng; người viết deck đo lại bằng `deck_lint.py`.

**`L03-3-00`.** Đổi cụm từ khóa "$\gamma=1$" thành "hệ suy biến khi $\gamma=1$". Từ khóa nên là kiến thức nắm được sau mạch, không chỉ là một ký hiệu.

**`L03-3-01` Bài toán.**
- Câu nối: "Dưới $\tC{\pi_1}$, $\tB\gamma=\tfrac12$: mỗi trạng thái một phương trình."
- Viết phương trình để lộ cấu trúc $\gamma\cdot p$: $\tD v(\mathrm M)=\tA2+\tB{\tfrac12}\bigl(\tfrac12\tD v(\mathrm M)+\tfrac12\tD v(\mathrm N)\bigr)$, tương tự cho Nóng. Như vậy hàng của `L03-3-04` khớp từng số hạng với dòng này.
- Hiện dần: "Ẩn ở cả hai vế; chọn đều cũng cho một hệ như vậy."
- Hiện dần: "Cần dạng chung của hệ và điều kiện để nghiệm duy nhất là $\tD{v_\pi}$."
- Ước lượng ≈ 36/40; 3 ký hiệu nội dòng.

**`L03-3-03` Ví dụ: ma trận của $\pi_1$ (đặt trước định nghĩa), hình F1.**
- Câu nối: "Mỗi cạnh của đồ thị thành một ô của ma trận."
- Hình F1, rồi hai ma trận (hiện dần).
- "Tổng hàng bằng 1 trừ xác suất kết thúc; luôn nhanh có hàng Nóng $(0;0)$."
- Ước lượng ≈ 27/30.
- **Hình F1** (sửa `matrix-graph-pi1.svg`):
  - Trái: đồ thị dưới $\pi_1$. Nút Mát, Nóng; bốn cạnh, mỗi cạnh ghi ½. Nút Q màu xám, không có cạnh nào đi vào.
  - Phải: lưới $2\times2$ toàn ½, cột $r$ ghi 2 và 1. Mỗi cạnh nối bằng mũi tên cùng màu sang ô của nó.
  - Cạnh phải lưới: cột "tổng hàng" ghi 1, 1.
  - Hiện dần: một lưới nhỏ của luôn nhanh, hàng Nóng ghi 0 0, nhãn "sang Q chắc chắn".

**`L03-3-02` Định nghĩa (đặt sau ví dụ).**
- Câu nối: "Lấy trung bình theo hành động trước."
- Giữ dòng "Định nghĩa." và công thức hiển thị.
- Chú giải: "mỗi ô: xác suất sang một trạng thái sau một bước".
- Thêm: "**Ví dụ.** Chọn đều ở Mát: $\tfrac12(1;0)+\tfrac12(\tfrac12;\tfrac12)=(\tfrac34;\tfrac14)$, thưởng 1,5." Đây là dòng kết quả trên chính ví dụ chung; nó cho nhãn "trung bình theo chính sách" một con số.
- Ước lượng ≈ 37/40; 3 ký hiệu nội dòng.

**`L03-3-04`.** Giữ nguyên.

**`L03-3-05` Định lý, hình F4.**
- Bỏ câu nối; dòng cuối của `L03-3-01` đã nêu điều kiện cần tìm.
- "**Định lý.** Giả thiết: MDP hữu hạn, $\tB\gamma<1$."
- (a) "$I-\tB\gamma P_\pi$ khả nghịch;"
- (b) "$\tD{v_\pi}$ là nghiệm duy nhất;"
- (c) "nghiệm là tổng thưởng kỳ vọng chiết khấu theo từng bước (chuỗi Neumann):"
- Một công thức hiển thị: $\tD{v_\pi}=(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}=\sum_k\tB{\gamma^k}P_\pi^k\tA{r_\pi}$.
- Hình F4 thay cho dòng "Ý nghĩa".
- Ước lượng ≈ 27/30; 4 ký hiệu nội dòng.
- **Hình F4** (`neumann-pi1.svg`):
  - Trục ngang: bước $k=0..4$, xuất phát ở Mát dưới $\pi_1$.
  - Cột nhạt (màu thưởng): thưởng kỳ vọng 2; 1,5; 1,5; 1,5; 1,5. Cột $k=1$ có nhãn "Mát ½, Nóng ½" và $\tfrac12\cdot2+\tfrac12\cdot1$. Nhãn này cho đường tính của số 1,5.
  - Cột đậm: đã chiết khấu 2; 0,75; 0,375; 0,19; 0,09.
  - Chấm nối (màu giá trị): tổng dồn 2; 2,75; 3,13; 3,31; 3,41, tiến tới đường đứt "v(M) = 3,5".

**`L03-3-06` Ý tưởng chứng minh (không hình, trần 50).**
- Bỏ câu nối.
- Mục 1: "Hàng của $P_\pi$ không âm, tổng không quá 1, nên không tăng **chuẩn cực đại** (max norm)."
- Mục 2: "Hệ thuần nhất chỉ có nghiệm 0: ma trận của hệ khả nghịch."
- Mục 3: giữ nguyên.
- Công thức hiển thị thứ nhất thêm $\lVert x\rVert_\infty=\max_i\lvert x_i\rvert$.
- Giữ "Câu hỏi:" và "Lời giải:".
- Ước lượng ≈ 46/50; 3 ký hiệu nội dòng (hiện là 5).
- *Tùy chọn F2*:
  - Nội dung: ba nhóm cột $x=(3;-1)$ → $P_{\pi_1}x=(1;1)$ → $\tfrac12P_{\pi_1}x=(\tfrac12;\tfrac12)$, kèm dải đứt ±3 ghi "chuẩn cực đại".
  - Điều kiện: có hình thì trần là 40, nên phải dời "Lời giải:" thành câu nối của `L03-3-07`.

**`L03-3-07` Phản ví dụ, hình F3.**
- Câu nối: "Luôn chậm, $\tB\gamma=1$: xe không bao giờ kết thúc."
- Công thức hiển thị: $P_{\pi_{\mathrm{ch}}}$, $I-P_{\pi_{\mathrm{ch}}}$, $(I-P_{\pi_{\mathrm{ch}}})\mathbf 1=\mathbf 0$ với $\mathbf 1=(1;1)$.
- "Hàng Mát: $\tD v(\mathrm M)=\tA1+\tD v(\mathrm M)$, vô nghiệm."
- "**Lưu ý:** $\tB\gamma=1$ vẫn cho nghiệm duy nhất khi lượt chắc chắn kết thúc." Bỏ số $(-6;-10)$, vì nó không có đường tính; số này đã có trong Bài tập 03.2.
- Ước lượng ≈ 30/30; 3 ký hiệu nội dòng.
- **Hình F3:** đồ thị luôn chậm theo cùng khuôn F1. Mát có vòng tự thân "1, thưởng 1". Nóng có hai cạnh ½ về Mát và ở lại Nóng. Q tách riêng, nhãn "không cạnh vào Q". Cạnh lưới là $P_{\pi_{\mathrm{ch}}}$, tổng hàng 1, 1.

**`L03-3-08` Ý tưởng: giải hệ một lần.**
- Thay câu "Lập… không lặp" bằng ba mục hiện dần: "lập $P_\pi$, $\tA{r_\pi}$ từ bảng động lực" · "giải hệ bằng hữu hạn phép tính" · "thay nghiệm lại vào hệ để kiểm". Ba mục này là ba việc mà mạch 4 nhắc tới.
- Thêm dòng thứ tư vào khối `aligned`: "kiểm: $\tfrac34\cdot3{,}5-\tfrac14\cdot2{,}5=2$".
- "**Kết luận:** đúng $\tD{v_{\pi_1}}$; cùng phép giải lấp hai ô '?' của chọn đều: $(\tfrac{24}{17};-\tfrac{84}{17})$." Số này đã kiểm bằng nghịch đảo; đường tính đầy đủ ở Bài tập 03.3. Nếu mạch 4 đã có dòng này thì chỉ cần trỏ sang.
- Ước lượng ≈ 40/40, rút câu nối nếu vượt; 4 ký hiệu nội dòng.

**`L03-3-09` Câu hỏi về dấu.**
- Đổi phương án (C) thành "tùy hệ số chiết khấu".
- "**Lời giải:** (B): mọi cột của hình chuỗi Neumann không âm; nghịch đảo ở trang trước dương dù có ô âm." Lời giải này nối phương án sai (A) với số $-\tfrac14$ của `L03-3-08`.
- Ước lượng ≈ 40/40, không còn 5 ký hiệu nội dòng.

**Kiểm luật mật độ.** Bản hiện tại của `L03-3-05`, `L03-3-06` và `L03-3-09` đều có 5 ký hiệu nội dòng, vượt trần 4. Các đề xuất trên đã đưa cả ba về tối đa 4.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất trên giữ 10 trang, giữ trần âm tiết, trần ký hiệu và quy tắc một ví dụ chung.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7 | Mốc 7: `L03-3-01` nêu được việc của mạch, nhưng không thấy vì sao cần nghiệm duy nhất, không ghi $\pi_1$, và không nối với chọn đều "?" của mở đầu. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: `L03-3-08` có các bước và lý do (nghiệm duy nhất), nhưng lập hệ cho chính sách ngẫu nhiên chỉ có công thức, thiếu bước kiểm, và "không lặp" không có vế so sánh. |
| Mạch dẫn dắt | 7 | Mốc 7: định nghĩa `L03-3-02` đứng trước trực giác và ví dụ `L03-3-03`, ba lần ra lại $(3{,}5;2{,}5)$ không đẩy câu hỏi đi thêm; cấp bài còn bài tổng hợp đặt ở mạch 7. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình `L03-3-03` mang ý cạnh → ô, nhưng chuỗi Neumann, phép co và phản ví dụ $\gamma=1$ chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: `L03-3-04` nối đủ từng số hạng với số, nhưng ô của $P_\pi$ (`3-02`), số 1,5 (`3-05`), $\lVert\cdot\rVert_\infty$ (`3-06`) và $\mathbf 1$ (`3-07`) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: dạng ma trận có dòng "Trực quan.", định lý có ý tưởng chứng minh và phản ví dụ, nhưng phần (c) chuỗi Neumann thiếu ý tưởng chứng minh và bước 1 thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: `LẬP-HỆ` gắn định nghĩa, `GIẢI-TUYẾN-TÍNH` gắn định lý, nhưng `KIỂM-PHẦN-DƯ` không gắn với tính chất hay mục tiêu con nào trên mặt trang mạch 3. |
