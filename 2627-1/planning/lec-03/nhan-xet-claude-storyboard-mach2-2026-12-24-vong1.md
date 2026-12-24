# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 14 trang (L03-2-00, L03-2-01, L03-2-10, L03-2-02, L03-2-03, L03-2-04, L03-2-06, L03-2-07, L03-2-09, L03-2-05, L03-2-08, L03-1-09, L03-6-02, L03-3-01).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Phương trình Bellman kỳ vọng", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-2-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
**Kể lại như sinh viên**

*Tôi đóng vai sinh viên lần đầu học phần, chỉ đọc mục "Mặt trang" và mô tả hình dự kiến của `L03-2-00` … `L03-2-10`.*

**1. Ý đồ của mạch**

Mạch này tìm cách viết giá trị của một trạng thái qua giá trị của các trạng thái kế. Trên xe đua với $\pi_1$, giá trị $3{,}5$ ở Mát được kiểm lại chỉ bằng một bước, "không cần chuỗi hình học" (`L03-2-01`). Sau đó mạch phát biểu hai hệ thức $q_\pi$ theo $v_\pi$ và $v_\pi$ theo $q_\pi$, ghép chúng thành phương trình Bellman kỳ vọng, chứng minh nó, rồi viết bản cho $q_\pi$ kèm sơ đồ cập nhật.

Có ba chỗ tôi không tự kể được.
- **Vì sao cần phương trình này.** Không rút ra được từ trang chiếu (`L03-2-01`). Trong cả mạch không có trang nào nhắc chính sách chọn đều, cũng không nhắc ô "?" của mạch 1. Tôi chỉ thấy mạch kiểm lại một số đã biết. Câu nối "Lợi tức đã tách được; cần tách giá trị theo cùng cách" không nói việc tách giá trị dùng để làm gì.
- **Mạch đi tới đâu.** Không rút ra được từ trang chiếu (`L03-2-09`, `L03-2-10`). Không trang nào nói rằng mỗi trạng thái có một phương trình và các ẩn nằm ở cả hai vế. Câu nối sang mạch 3 chỉ có ở `L03-3-01` và trong ghi chú diễn giả.
- **Phương trình giúp gì cho chính sách chưa biết giá trị.** Không rút ra được từ trang chiếu (`L03-2-07`, `L03-2-10`). Mọi dòng thay số đều dùng $\pi_1$, chính sách đã biết giá trị.

**2. Phương pháp: nhìn trước một bước, rồi dựng phương trình Bellman**

- **Ý tưởng.** Giá trị ở gốc bằng trung bình có trọng số của "thưởng bước đầu cộng nửa giá trị trạng thái kế" ở các lá của cây một bước.
- **Các bước, kể bằng lời** (theo `L03-2-02`):
  - tách lợi tức thành phần thưởng đầu cộng phần còn lại có chiết khấu;
  - lấy trung bình theo lựa chọn của chính sách, rồi theo phản hồi của môi trường;
  - thay kỳ vọng của phần còn lại bằng giá trị của trạng thái kế.
- **Vì sao bước 3 đúng.** `L03-2-03` có một câu trực quan: "từ $s$, quá trình bắt đầu lại với cùng $p$ và cùng chính sách". Còn lịch sử $H_t$ gồm những gì thì không rút ra được từ trang chiếu (`L03-2-03`), vì ký hiệu này chưa được định nghĩa ở đâu.
- **Vì sao phương pháp giải được bài toán.** Phương trình không cần cộng cả chuỗi. Nhưng các giá trị của trạng thái kế lấy từ đâu khi chưa biết chúng thì không rút ra được từ trang chiếu (cuối mạch).
- **Khác Bài 02 ở đâu.** Bài 02 cộng một chuỗi theo cấu trúc riêng của từng chính sách (`L03-2-05`, "Bài 02 cộng cả một chuỗi"). Ở đây chỉ cần một bước, đúng cho mọi $\pi$ thỏa giả thiết chung.
- **Sơ đồ cập nhật** (`L03-2-09`). Tôi đọc được hai cây: trạng thái → hành động → trạng thái kế, và chiều ngược lại. Vì sao gọi là "cập nhật" (giá trị đi từ lá lên gốc) thì không rút ra được từ trang chiếu (`L03-2-09`).

**3. Các công thức chính**

- **`L03-2-01`, phép tính ở Mát.** Mỗi ngoặc là "thưởng $2$ cộng $\tfrac12$ giá trị nơi đến"; trọng số $\tfrac12$ ngoài ngoặc là xác suất phản hồi. Kể được nhờ có cây.
- **`L03-2-03`, bổ đề.** Kỳ vọng lợi tức khi biết toàn bộ quá khứ bằng giá trị của trạng thái hiện tại. Đẳng thức thứ hai cố định $A_t=a$, mâu thuẫn với điều kiện "từ đó tác tử theo $\pi$". Cách hiểu đúng ("theo $\pi$ từ bước sau") không rút ra được từ trang chiếu (`L03-2-03`).
- **`L03-2-04`, $q_\pi$ theo $v_\pi$.** (1) thưởng một bước, (2) chiết khấu, (3) giá trị kế. Tổng $\sum_{s'}p(s'\mid s,a)$ không có nhãn, nhưng tôi đoán được đó là phép lấy trung bình theo trạng thái kế. Trang không nói chính sách chỉ có mặt qua $v_\pi(s')$; câu nối "ấn định hành động đầu" giúp được một phần.
- **`L03-2-06`, $v_\pi$ theo $q_\pi$.** (1) là xác suất chọn $a$. Trong dòng $0\cdot2{,}75+1\cdot3{,}5$, số $3{,}5$ là $v(\mathrm M)$ hay $q(\mathrm M,\mathrm{nh})$? Nhìn thì giống $v=v$. Không rút ra được từ trang chiếu (`L03-2-06`).
- **`L03-2-07`, phương trình Bellman kỳ vọng.** (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế. Hai chỗ không rút ra được từ trang chiếu (`L03-2-07`):
  - nhãn (4) bỏ mất chữ "chiết khấu";
  - dòng "Tại Nóng … $1+\tfrac12\cdot3=2{,}5$" không có đường tính ra số $3$, và không đi qua tầng (1) lẫn tầng (2). Nhánh nhanh có trọng số $0$ và $v(\mathrm Q)=0$ cũng không hiện ra.

  Ngoài ra, cùng một số hạng mang nhãn (1) ở `L03-2-04` nhưng mang nhãn (3) ở đây, nên tôi bị lẫn.
- **`L03-2-04` → `L03-2-07`, bước ghép.** "Thế hệ thức thứ nhất vào hệ thức thứ hai" cho ra $\sum_a\pi[r(s,a)+\gamma\sum p(s'\mid s,a)v]$, không phải dạng $\sum_{s',r}p(s',r\mid s,a)[r+\gamma v]$ trên trang. Bước này cần biết $r(s,a)=\sum r\,p(s',r\mid s,a)$, và không rút ra được từ trang chiếu.
- **`L03-2-08`, chứng minh.** Kể được bốn dòng. Lời giải "dòng (4)" không có lý do. Chú giải còn làm tôi hiểu rằng tính Markov chỉ dùng ở dòng (4), trong khi ghi chú (Nhận xét 03.7) nói dòng tầng phản hồi đã dùng tính Markov một bước.
- **`L03-2-09`, phương trình cho $q_\pi$.** Tổng trong ngoặc chính là $v_\pi(s')$ của trang trước, nhưng trang không nói ra. Thứ tự hai tầng bị đảo, cũng không ghi. Tôi phải tự nhận ra (`L03-2-09`).

---

## Kiểm trình tự NT-RL-14 của Bài 03 (mười bước)

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn Bài 02 | `L03-1-05` (bảng cách tính, chọn đều "?"), câu hỏi `L03-1-09` | Đạt |
| 2. Ví dụ chung | `L03-1-06` xe đua, năm chính sách | Đạt |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon, AlphaZero, Bertsekas 2020) | Đạt về nội dung. Trang vấn đề trung tâm `L03-1-07` chen giữa ví dụ và ứng dụng, làm đứt chuỗi bài toán → ví dụ → ứng dụng. Lệch nhẹ: nên đổi chỗ `L03-1-07` với `L03-1-08`. |
| 4. Tính chất | mạch 2, mạch 3 | Đạt |
| 5. Ý tưởng kèm một bước tính tay | `L03-3-08` (nghịch đảo $2\times2$ cho $\pi_1$) | Đạt |
| 6. Listing, rồi chạy tay hiện dần | `L03-4-01`, `L03-4-02` (bốn hàm con có tên); `L03-4-03` … `L03-4-05` | Đạt, chạy tay đặt ngay sau listing |
| 7. Cài đặt | `L03-4-06` | Đạt. Nên thêm một dòng kết quả lấp ô "?": $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ (ghi chú §4.3). Nếu không, câu hỏi của `L03-1-05` không bao giờ được trả lời trên mặt trang. |
| 8. Đánh giá | `L03-4-07` "Hội tụ: phép giải trực tiếp" | Đạt |
| 9. Cải tiến | mạch 5, mạch 6 | Chấp nhận được với bài khái niệm |
| 10. Câu hỏi, bài tập | "Câu hỏi:" ở cả bảy mạch; "Bài tập: …" ở `L03-4-09`, `L03-6-11` | **Lệch.** Bài tổng hợp có lời giải (`L03-7-05`, `L03-7-06`) nằm trong "Tổng kết", không ở cuối mạch nội dung cuối (mạch 6). Storyboard đã tự ghi đây là "lệch 1". Sửa: dời nguyên hai trang ra sau `L03-6-11`. Số trang deck không đổi; cập nhật liên kết "Trùng trang chiếu" của 03.14. |

**Các yêu cầu riêng của đề**
- **Ranh giới với Bài 02.** Đạt. Mạch 2 chỉ "Nhắc lại:" $v_{\pi_1}$ và $\gamma$, không định nghĩa lại $v_\pi$, $q_\pi$.
- **Giả thiết.** "Giả thiết chung" (`L03-1-02`) khớp ghi chú: hữu hạn, dừng, phần thưởng bị chặn, $\gamma<1$. Mạch 2 không đụng tới sự tồn tại nghiệm của phương trình tối ưu.
- **Giới hạn ở mặt trang.** Quy ước $v(\mathrm Q)=0$, cần cho nhánh nhanh ở Nóng, chưa có ở trang nào của mạch 2.

**Trình tự bên trong mạch 2.** Đề yêu cầu: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. Hiện tại mạch đi: ví dụ có số (`2-01`) → trực giác (`2-02`) → phát biểu xen ví dụ (`2-03` … `2-09`) → kiểm tra (`2-08`, `2-10`). Có ba chỗ lệch:
- **(a) Thiếu vấn đề.** Không có trang nào đặt vấn đề cho chọn đều.
- **(b) Ví dụ đứng trước trực giác.** Câu "lợi tức đã tách được" ở `2-01` có trước hình tách lợi tức ở `2-02`.
- **(c) Thiếu bước vận dụng.** Phương trình chưa được dùng cho một chính sách chưa biết giá trị.

Thêm nữa, câu hỏi kiểm tra `2-10` đã bị dòng "Lưu ý:" ở `2-06` trả lời trước. Chu trình TB27 mà storyboard tự khai (định nghĩa → kết quả → ví dụ, không có vận dụng) cũng không khớp trình tự đề yêu cầu.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

1. **`L03-2-01` và `L03-2-02`: đặt vấn đề, đổi chỗ trực giác với ví dụ.**
   - **`2-01` mới, "Vấn đề: giá trị theo một bước".** Câu nối "Chọn đều chưa có giá trị; chuỗi hình học không dùng được." (12 chữ). Dùng hình `return-split.svg` mở rộng:
     - một dòng thời gian, ngoặc trái ghi "lịch sử $H_t$", ngoặc phải ghi "$G_t$";
     - ngoặc ngắn "$\gamma G_{t+1}$", có mũi tên xuống ô "kỳ vọng $=v(S_{t+1})$?".

     Thêm dòng "**Trực quan.** Nếu kỳ vọng của $G_{t+1}$ chỉ theo $S_{t+1}$, giá trị cũng tách được." Cỡ 27 âm tiết, dưới trần 30. Ký hiệu $H_t$ có nhãn ngay trên hình, gỡ được lỗi thiếu định nghĩa ở `2-03`.
   - **`2-02` mới, "Ví dụ: một bước từ Mát dưới $\pi_1$".** Giữ cây và ba dòng tính. Thay danh sách "ba việc" bằng ba chú thích đánh số ngay trên hình:
     - ① trên đường từ gốc tới lá: "$2+\tfrac12 G_1$";
     - ② ở tầng hành động "$\pi_1$: nhanh 1, chậm 0", ở tầng phản hồi "$p$: $\tfrac12$, $\tfrac12$";
     - ③ dưới mỗi lá một tam giác xám "tương lai từ M" thu lại thành số $3{,}5$ (và $2{,}5$ ở lá N).

     Như vậy quá trình ba việc được vẽ, không còn viết bằng chữ. Số trang không đổi.
2. **`L03-2-07`: dòng thay số đi qua đủ bốn nhãn.**
   - Dùng chỗ hiển thị thứ hai (luật cho phép 2):
     $$v_{\pi_1}(\mathrm N)=\underbrace{1}_{(1)}\Bigl(\underbrace{\tfrac12}_{(2)}\bigl[\underbrace{1}_{(3)}+\underbrace{\tfrac12\cdot3{,}5}_{(4)}\bigr]+\tfrac12\bigl[1+\tfrac12\cdot2{,}5\bigr]\Bigr)+0\cdot\bigl(-10+\tfrac12\cdot0\bigr)=2{,}5$$
   - Dòng này hiện ra tầng chọn, nhánh có trọng số $0$ và $v(\mathrm Q)=0$; số "$3$" không còn bị nhảy. Thay câu "Tại Nóng, … = 2,5" bằng chữ "Tại Nóng:".
   - Sửa chú giải (4) thành "giá trị kế, chiết khấu". Hiện ý "chiết khấu" chỉ có trong ghi chú diễn giả, trái luật "ghi chú diễn giả không chứa ý mà mặt trang thiếu".
   - Nếu còn chỗ (đo lại): thay câu "Trực quan." bằng một hình cây tại Nóng mang đúng các nhãn màu (1)–(4). Khi đó trần là 30.
3. **Thêm trang "Vận dụng: chọn đều ở Mát"** sau `L03-2-09`, trước câu hỏi. Deck lên 70, vẫn dưới 72.
   - Hình: sơ đồ cập nhật của `2-09` dựng cho $\pi_{\mathrm{deu}}$.
     - Gốc M có hai cạnh hành động, mỗi cạnh $\tfrac12$.
     - Nhánh chậm đi tới (M, $r=1$) với xác suất 1. Nhánh nhanh đi tới (M, 2) và (N, 2), mỗi nhánh $\tfrac12$.
     - Các lá ghi $v(\mathrm M)=?$, $v(\mathrm N)=?$, tô nổi.
   - Hiển thị: $v(\mathrm M)=\tfrac12[1+\tfrac12v(\mathrm M)]+\tfrac12\bigl(\tfrac12[2+\tfrac12v(\mathrm M)]+\tfrac12[2+\tfrac12v(\mathrm N)]\bigr)=1{,}5+\tfrac38v(\mathrm M)+\tfrac18v(\mathrm N)$. Số khớp với $r_{\pi_{\mathrm{deu}}}$ và $\gamma P_{\pi_{\mathrm{deu}}}$ của ghi chú.
   - "**Kết luận:** ẩn ở cả hai vế; mỗi trạng thái một phương trình, giải chung."
   - Trang này lấp bước vận dụng, trả lời "phương trình giúp gì cho ô ?" và đưa câu nối sang mạch 3 lên mặt trang. Cỡ 25 âm tiết. Thời gian lấy lại ở `2-03` (2,5 → 2 phút), `2-08` (2,5 → 2 phút) và `2-10` (1,5 → 1 phút).
4. **`L03-2-06`: gỡ chỗ mơ hồ của số $3{,}5$.**
   - Thêm hình cây nhỏ: gốc M, hai cạnh hành động có trọng số $0$ (mờ) và $1$, đi tới hai chấm ghi $q=2{,}75$ ("từ trang trước") và $q=3{,}5$ ("cây ở Mát").
   - Hoặc viết thẳng $0\cdot\underbrace{2{,}75}_{q(\mathrm M,\mathrm{ch})}+1\cdot\underbrace{3{,}5}_{q(\mathrm M,\mathrm{nh})}$.
   - Chuyển dòng "Lưu ý: trung bình, không cực đại" sang lời giải của `2-10`, để câu hỏi kiểm tra thật.
5. **`L03-2-04`: đồng bộ nhãn và dạng công thức.**
   - Hiển thị chính đổi thành $q_\pi(s,a)=\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}[\underbrace{r}_{(3)}+\underbrace{\gamma v_\pi(s')}_{(4)}]$.
   - Dạng $r(s,a)+\gamma\sum p(s'\mid s,a)v_\pi(s')$ (mạch 3 cần) đặt ở dòng "Dạng khác:".
   - Dùng một bộ số nhãn cho cả mạch: (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế chiết khấu. Áp cho `2-04` (2–4), `2-06` (1), `2-07` (1–4), `2-09` và màu các hình cây. Khi đó "thế thứ nhất vào thứ hai" ở `2-07` đúng là phép thế theo chữ.
6. **`L03-2-03`: điều kiện của bổ đề và hình.**
   - Sửa điều kiện: "Nếu từ $t$ theo $\pi$: … ; nếu ấn định $A_t=a$ rồi theo $\pi$: …". Hiện điều kiện này chỉ có trong ghi chú diễn giả.
   - Thêm hình gắn bổ đề vào ví dụ:
     - hai lịch sử $(\mathrm M,\mathrm{nh},2,\mathrm M)$ và $(\mathrm N,\mathrm{ch},1,\mathrm M)$ cùng dồn về nút M;
     - từ M đi ra một cây tương lai dùng chung, nhãn "cùng $p$, cùng $\pi_1$";
     - kết quả ghi "kỳ vọng $=3{,}5$ cho cả hai".

     Hình thay cho câu "Trực quan.", nên trần còn 30.
7. **`L03-2-08`: lý do và độ chính xác.**
   - Câu nối nói lý do có một chứng minh thứ hai: "Viết thẳng từ lợi tức, thấy chỗ dùng tính Markov."
   - Chú giải sửa theo Nhận xét 03.7: "(3) tầng $p$, Markov một bước · (4) Markov mọi bước sau, tính dừng".
   - Lời giải: "dòng (4); từ M không còn một giá trị chung."
   - Đo lại, giữ dưới trần 50.
8. **`L03-2-09`: chỗ nối với các trang trước.**
   - Đặt $\underbrace{\sum_{a'}\pi(a'\mid s')q_\pi(s',a')}_{=\,v_\pi(s')}$ dưới tổng trong ngoặc.
   - Câu nối: "Thế $v_\pi(s')$ theo $q_\pi$ vào hệ thức thứ nhất."
   - Trong `backup-diagrams.svg`: chú giải "○ trạng thái, ● cặp $(s,a)$"; cạnh tô màu theo (1), (2); lá ghi "(3)+(4)"; mũi tên nhạt đi từ lá lên gốc, nhãn "cập nhật". Mũi tên này cho thấy vì sao gọi là "cập nhật".
   - Nếu lint đếm phương trình cho $q_\pi$ và "sơ đồ cập nhật" là hai phần tử mới, có hai cách gỡ:
     - tách thành hai trang, cộng thêm một trang thì deck lên 71;
     - hoặc dùng sơ đồ đã đặt tên ở trang vận dụng.
9. **`L03-2-00`.** Cụm "nhìn trước một bước" không xuất hiện ở trang nào trong mạch. Đổi thành "tính Markov của phần tương lai", ý then chốt của mục tiêu 1.
10. **Tinh chỉnh.**
    - `2-01`: ghi $v_{\pi_1}(\mathrm M)=3{,}5$, $v_{\pi_1}(\mathrm N)=2{,}5$ thay cho vector không ghi thứ tự.
    - `2-05`: thêm dòng "Nhanh ở Nóng: $-10+\tfrac12\cdot0=-10$" để đặt sẵn $v(\mathrm Q)=0$. Tổng âm tiết lên khoảng 30, chạm trần.

**Mạch sau khi sửa (12 trang):** `2-00` tiêu đề → `2-01` vấn đề + trực giác → `2-02` ví dụ có số (cây ba việc) → `2-03` bổ đề (hình hai lịch sử) → `2-04` $q$ theo $v$ → `2-05` ví dụ chậm → `2-06` $v$ theo $q$ (hình) → `2-07` định lý + thay số đủ bốn nhãn → `2-08` ý tưởng chứng minh → `2-09` hệ quả + sơ đồ cập nhật → `2-10` vận dụng: chọn đều → `2-11` câu hỏi.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch.**
  - `L03-2-01`: không nêu vấn đề chọn đều nên không thấy vì sao cần phương trình.
  - Cuối mạch (`2-09`, `2-10`): không có kết luận "một phương trình mỗi trạng thái, ẩn ở hai vế".
- **Hiểu trực quan thuật toán.**
  - `L03-2-02`: bước then chốt (thay bằng $v(s')$) chỉ là chữ và công thức ở `2-03`.
  - Tầng chính sách luôn mang trọng số 0 hoặc 1, nên không thấy được phép "trung bình theo $\pi$".
- **Mạch dẫn dắt.**
  - Trong mạch: thiếu vấn đề, ví dụ đứng trước trực giác (`2-01`/`2-02`), thiếu vận dụng.
  - `2-07` → `2-08`: hai cách dẫn ra cùng một kết quả mà không nêu lý do.
  - `2-10`: đã bị `2-06` trả lời trước.
  - Toàn bài: bài tổng hợp nằm ở mạch 7, lệch bước 10; `L03-1-07` chen giữa ví dụ và ứng dụng.
- **Trực quan hóa.** `2-03`, `2-06`, `2-07` là các trang về cấu trúc nhưng không có hình. Dòng "Trực quan." ở `2-07` trỏ tới hình nằm cách đó năm trang. Danh sách ba việc ở `2-02` là một quá trình viết bằng chữ.
- **Liên kết ví dụ–toán.**
  - `2-07`: dòng thay số bỏ qua (1), (2); số $3$ không có đường tính; nhãn (4) thiếu chiết khấu.
  - `2-06`: số $3{,}5$ mơ hồ.
  - `2-04`: số nhãn lệch với `2-07`.
- **Cân bằng trực giác–chứng minh.**
  - `2-03`: bổ đề có trực quan nhưng chưa gắn vào ví dụ và không có ý tưởng chứng minh.
  - `2-08`: chú giải gán tính Markov chỉ cho dòng (4), lệch Nhận xét 03.7.
- **Từ lý thuyết đến thuật toán.** Mặt trang của mạch 2 không nêu tính chất sinh ra thuật toán giải hệ ($n$ phương trình, $n$ ẩn, ẩn ở hai vế). Ý này chỉ có ở mạch 3.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một chỗ cần tác giả chọn (không tính điểm): trang vận dụng đề xuất ở mục 3 trùng một nửa Bài tập 03.1(a), là bài viết phương trình của $\pi_{\mathrm{deu}}$ tại Mát và Nóng. Nên giữ Mát trên deck và để phương trình tại Nóng làm bài tập, hay sửa đề 03.1(a)?

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy việc của mạch và chỉ có gợi ý "không cần chuỗi hình học"; lý do (chọn đều) và đích (hệ phương trình) không có trên mặt trang `2-01`, `2-10`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: ba việc kể được bằng lời và khớp cây, nhưng bước then chốt ở `2-03` chỉ có công thức và một câu, tầng chính sách luôn tầm thường. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng nhưng lệch trình tự (thiếu vấn đề và vận dụng, ví dụ trước trực giác), `2-07` → `2-08` chuyển thiếu lý do, bài tổng hợp lệch bước 10. |
| Trực quan hóa | 8 | Mốc 8: cây một bước và sơ đồ cập nhật mang ý chính; `2-03`, `2-06`, `2-07` và ba việc ở `2-02` còn viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: `2-04`↔`2-05` nối tốt, nhưng `2-07` có hơn một số hạng chưa có nghĩa trên ví dụ, `2-06` mơ hồ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có cả trực quan lẫn ý tưởng chứng minh; bổ đề thiếu ý tưởng chứng minh và chưa gắn vào ví dụ. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: phương trình sinh ra thuật toán giải hệ, nhưng mặt trang mạch 2 không nói "mỗi trạng thái một phương trình, giải chung". |
