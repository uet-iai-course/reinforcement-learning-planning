# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 13 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-07, L03-1-08, L03-1-09, L03-2-08, L03-4-01, L03-7-07, L03-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,62).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 1 "Mở đầu", Bài 03 (bản sửa theo nhận xét lần trước)

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L03-1-01` … `L03-1-09`.*

### 1. Ý đồ của phần này

"Ở Bài 02, trên xe đua, giá trị của $\pi_1$ và của luôn nhanh được tính mỗi cái bằng một cách riêng: chuỗi hình học cho $\pi_1$, liệt kê cho luôn nhanh. Chính sách chọn đều thì ô còn dấu '?'. Bài này đặt bài toán *đánh giá chính sách*: biết $p$ và $\pi$, tính $v_\pi$ ở mọi trạng thái. Câu hỏi của bài là phương trình nào xác định giá trị đó. Mạch đi từ bảng còn ô trống, qua đồ thị xe đua với năm chính sách và hai ứng dụng (tồn kho, backgammon), tới một phép tính: dưới chọn đều, phần thưởng kỳ vọng là $1{,}5$ ở bước đầu và $0$ ở bước hai, vì phân phối trạng thái đổi theo bước."

Những chỗ tôi chưa kể được:
- **$\gamma$ của bảng giá trị:** không rút ra được từ trang chiếu (`L03-1-05`). Số đếm ghi 3 ký hiệu nội dòng ($p$, $\pi$, $v_\pi$), nên "$\gamma=\tfrac12$" trong ngoặc của mục bảng là mô tả cho người dựng, không lên trang. Giá trị $3{,}5$ phụ thuộc $\gamma$, nên sinh viên không biết các số này ứng với $\gamma$ nào.
- **Vì sao "phân phối đổi theo bước" làm chuỗi hình học không dùng được:** không rút ra được từ trang chiếu (`L03-1-09`). Trang dừng ở "$0\ne1{,}5$". Ý "cách tính của $\pi_1$ cần phần thưởng kỳ vọng như nhau ở mọi bước" chỉ có ở mục Câu chuyện, không có trên mặt trang.
- **Vì sao cách liệt kê không dùng được cho chọn đều:** không rút ra được từ trang chiếu (`L03-1-05`, `L03-1-06`, `L03-1-09`).
- **Vì sao câu trả lời phải là một *phương trình*:** tôi chỉ đoán được nhờ luận điểm ở bìa, vì không trang nào của mạch nối "cách cũ hỏng" với "cần một phương trình".

### 2. Phương pháp xuất hiện trong mạch

**(a) Đặc tả bài toán đánh giá chính sách (`L03-1-05`).**
- Ý tưởng: một bài toán chung cho mọi chính sách, thay cho mỗi chính sách một cách tính.
- Kể được: đầu vào là hàm động lực và chính sách, đầu ra là giá trị ở mọi trạng thái. Cột $v(\mathrm N)$ mới thêm khớp được với chữ "mọi trạng thái".
- Khác cách cũ: cột "Ở Bài 02" cho thấy mỗi hàng dùng một cách riêng.
- Còn phải đoán: $\gamma$ có phải đầu vào không. Định nghĩa không nhắc, và bảng cũng không có $\gamma$ trên trang.

**(b) Chuỗi hình học và liệt kê (Bài 02).**
- Chỉ có tên trong cột "Ở Bài 02".
- Mỗi cách cần cấu trúc gì của chính sách thì không rút ra được từ trang chiếu (`L03-1-05`). Với chuỗi hình học, tôi đoán ngược được một phần từ `L03-1-09` nếu còn nhớ Bài 02.

**(c) Tính phần thưởng kỳ vọng bước hai qua phân phối trạng thái (`L03-1-09`).**
- Ý tưởng: lấy trung bình phần thưởng kỳ vọng ở từng trạng thái, trọng số là xác suất xe đang ở trạng thái đó sau một bước.
- Bước 1: từ Mát, chọn đều cho xe ở lại Mát với xác suất $\tfrac34$ và sang Nóng với xác suất $\tfrac14$. Trang chỉ cho kết quả. Đường tính ($\tfrac12$ lái chậm ở lại, cộng $\tfrac12\cdot\tfrac12$ lái nhanh ở lại) phải lật lại hình ở `L03-1-06`.
- Bước 2: phần thưởng kỳ vọng một bước là $1{,}5$ ở Mát và $-4{,}5$ ở Nóng. Không có đường tính trên `L03-1-09`.
- Bước 3: cộng có trọng số được $0$, khác $1{,}5$ của bước đầu.
- Vì sao điều này trả lời "vì sao cách của Bài 02 không đủ": không rút ra được từ trang chiếu (`L03-1-09`), xem ý 1.

**(d) Nhìn trước một bước (`L03-1-08`).**
- Kể được: với tồn kho, giá trị của một mức tồn dưới một quy tắc đặt hàng cố định gồm lãi hôm nay cộng giá trị ngày mai. Backgammon chọn nước theo mạng và nhìn giá trị thế cờ kế.
- Còn phải đoán:
  - Ở backgammon, phần thưởng một bước nằm đâu trong "nhìn trước". Ô chỉ ghi "giá trị thế cờ kế", không khớp khuôn hai phần của cột tồn kho.
  - Hành động là gì: bảng không có hàng hành động, dù mục Lý do ghi "trạng thái–hành động–thưởng".

**(e) Giải hệ Bellman (thuật toán chính).**
- Mạch 1 chỉ nêu tên, ở mục tiêu 3 và ở khối "Giải hệ tuyến tính" của sơ đồ neo.
- Vì sao lại là một *hệ*: không rút ra được từ trang chiếu (`L03-1-04`). Ở mạch mở đầu thì chấp nhận được, nhưng một nhãn trên mũi tên sẽ lấp chỗ này.

### 3. Công thức xuất hiện trong mạch

| Công thức (trang) | Kể lại | Chỗ thiếu |
|---|---|---|
| $G_t=R_{t+1}+\gamma G_{t+1}$ (`L03-1-02`) | Lợi tức bằng thưởng bước kế cộng $\gamma$ nhân lợi tức từ bước sau. Tôi kể được nhờ nhớ Bài 02. | Ba đại lượng chỉ phân biệt bằng màu, không có nhãn chữ, trái NT25 mà chính storyboard-chung đặt ra. Không có dòng thay số. |
| $v_\pi(s)$, $q_\pi(s,a)$ (`L03-1-02`) | Kỳ vọng lợi tức khi xuất phát ở $s$ (và hành động đầu là $a$), đi theo $\pi$. | $\mathbb E_\pi$ lấy theo những gì (chính sách chọn, $p$ phản hồi): không rút ra được từ trang chiếu (`L03-1-02`). Ở trang nhắc lại thì chấp nhận được. |
| $\mathbb E[X]=\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$ (`L03-1-02`) | Kể được nghĩa toán học. | Tên "kỳ vọng toàn phần", và $X$, $Y$ là gì trong bài này: không rút ra được từ trang chiếu (`L03-1-02`). Thật ra `L03-1-09` dùng đúng công thức này với $X=R_2$, $Y=S_1$, nhưng không trang nào nói ra. |
| $v(\mathrm Q)=0$; thứ tự $(\mathrm M;\mathrm N)$ (`L03-1-02`) | — | $\mathrm Q$ chưa có nghĩa tại trang này, phải đến hình ở `L03-1-06`. Vector chưa xuất hiện trong mạch 1. |
| $\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0\ne1{,}5=\mathbb E[R_1]$ (`L03-1-09`) | $\tfrac34$, $\tfrac14$ là xác suất ở Mát, ở Nóng sau một bước. Tổng là phần thưởng kỳ vọng ở bước hai. | Số $1{,}5$ xuất hiện hai lần với hai vai: thưởng kỳ vọng ở Mát và $\mathbb E[R_1]$. Thật ra là cùng một đại lượng, nhưng trang không nói. $-4{,}5$ không có đường tính. Không thành phần nào có nhãn. |
| Luận điểm bìa (`L03-1-01`) | "Giá trị bằng kỳ vọng của thưởng một bước cộng giá trị chiết khấu của trạng thái kế." | Đủ cho mạch mở đầu. |

### Những chỗ cần sửa trước hết
1. Kết luận rút ra từ phép tính ở `L03-1-09` ("chuỗi hình học cần thưởng kỳ vọng như nhau mỗi bước") và đường tính của $\tfrac34$, $1{,}5$, $-4{,}5$.
2. Đưa $\gamma=\tfrac12$ lên mặt trang `L03-1-05`.
3. Nối công thức kỳ vọng toàn phần ở `L03-1-02` với chỗ dùng nó ở `L03-1-09`; thêm nhãn chữ cho màu ở `L03-1-02`.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Đã làm | Đánh giá |
|---|---|---|---|
| Câu hỏi cuối mạch đổi sang chọn đều, theo câu tự kiểm tra 1 của ghi chú | `L03-1-09` | Có | Sửa đúng chỗ yếu nhất: câu hỏi nhắm vào ô "?" thật, số đúng với ghi chú ($\tfrac34$, $\tfrac14$, $-4{,}5$, $0$). Nhưng trang dừng trước kết luận: chưa nói vì sao "$0\ne1{,}5$" làm chuỗi hình học hỏng. Hình A (thanh phân phối theo bước) không dùng. |
| Thêm $q_\pi$ vào trang nhắc lại | `L03-1-02` | Có | Tốt: ranh giới với Bài 02 nay đủ ($G_t$, $v_\pi$, $q_\pi$ chỉ nhắc lại). |
| Nhãn `\underbrace` và dòng thay số $3{,}5=2+\tfrac12\cdot3$ | `L03-1-02` | Không | Màu vẫn không kèm nhãn (NT25). |
| Chuyển kỳ vọng toàn phần sang `L03-2-08`; đưa $v(\mathrm Q)=0$ lên hình; đưa thứ tự vector về `L03-3-02` | `L03-1-02` | Không | Storyboard giữ và ghi "dùng ở `L03-2-08`". Giữ cũng được nếu nối nó với `L03-1-09` (xem góp ý). $\mathrm Q$ vẫn chưa có nghĩa tại chỗ. |
| "… nghiệm duy nhất khi $\gamma<1$" | `L03-1-03` | Không | Chỉ là chỗ tinh chỉnh. |
| Số mạch dưới mỗi khối, nhãn mũi tên "mỗi trạng thái một phương trình" | `L03-1-04` | Không | Bốn khối và bảy mạch vẫn phải tự ghép. |
| Cột $v(\mathrm N)$; "chưa tính được"; bỏ "mẹo" và câu nối | `L03-1-05` | Có | Tốt. |
| Nhãn "Nhắc lại", đưa $\gamma$ vào đặc tả | `L03-1-05` | Không | Hệ quả là $\gamma$ biến mất khỏi mặt trang của cả mạch. |
| Ghép tên bằng chữ với ký hiệu chính sách; ô "½ mỗi bên"; bỏ câu nối | `L03-1-06` | Có | Tốt. "½ mỗi bên" hơi khẩu ngữ, ghi chú viết "mỗi hành động ½". |
| Lớp hiện dần trên `racing-mdp.svg`, nhãn "v = 0" ở Quá nhiệt | `L03-1-06` | Không | Không có trang nào cho thấy vì sao liệt kê hỏng với chọn đều. |
| Nguồn của ứng dụng trên mặt trang | `L03-1-08` | Có | Nguồn đặt ở đầu cột: đáp ứng bước 3 của NT-RL-14. |
| Hàng nêu chính sách cố định | `L03-1-08` | Có | Tốt; tách được đánh giá chính sách khỏi điều khiển. |
| Thay bảng chữ bằng hình một bước | `L03-1-08` | Không | Trang vẫn 39/40, toàn chữ. |
| Đặt `L03-1-07` cuối mạch | `L03-1-07` | Không | Tác giả viện dẫn TB19, TB20. Xem "Kiểm trình tự". |
| Dời bài tổng hợp 03.14 về cuối mạch 6 | storyboard-chung | Có | `L03-6-12`, `L03-6-13`: đúng bước 10. |
| Mạch 3: ví dụ có số trước định nghĩa | storyboard-chung | Có | `L03-3-02` (hệ của $\pi_1$) trước `L03-3-03`. |

Tóm lại, lần sửa này đã xử lý được các lỗi về nội dung và trình tự: câu hỏi nhắm sai chính sách, nguồn, chính sách cố định, bài tổng hợp, thứ tự mạch 3. Hầu hết đề xuất về nhãn và hình thì chưa làm, nên phần trực quan gần như không đổi.

---

## Góp ý theo trang

### `L03-1-01` Bìa
Đạt: luận điểm một câu, 22 âm tiết, không nêu bài sau. Không có đề xuất.

### `L03-1-02` Tiên quyết và quy ước
- **Liên kết ví dụ–toán (NT25).** Thêm một dòng khóa màu, mỗi từ tô đúng màu: "thưởng · chiết khấu · chính sách · giá trị" (7 âm tiết). Dòng này dùng cho cả deck.
- **Kỳ vọng toàn phần chưa có tên và chỗ dùng.** Đặt "kỳ vọng toàn phần:" trước hiển thị 2 (5 âm tiết). Ở `L03-1-09`, ghi nhãn cho chính phép tính đó (xem dưới) để sinh viên thấy công thức được dùng ngay trong mạch 1.
- **$\mathrm Q$ chưa có nghĩa tại chỗ.** Bỏ dòng "Ký hiệu:" (khoảng 8 âm tiết):
  - đưa "$v = 0$" thành nhãn ở nút Quá nhiệt của `racing-mdp.svg` (≤ 5 âm tiết, không tính);
  - đưa thứ tự $(\mathrm M;\mathrm N)$ về `L03-3-02`, nơi vector xuất hiện lần đầu.
- Số đếm sau khi sửa: 28 − 8 + 7 + 5 ≈ 32, trần 40.
- Khi dựng, kiểm bề rộng của hiển thị 1 (ba đẳng thức trên một dòng). Nếu tràn, tách $G_t$ thành một hiển thị riêng; số hiển thị vẫn ≤ 2 nhờ ý dưới.
- Phương án khác cho kỳ vọng toàn phần: đưa xuống làm nhãn ở `L03-1-09` và nhắc lại ở `L03-2-08`, như đã làm với nghịch đảo $2\times2$.

### `L03-1-03` Mục tiêu
Nit: dòng 2 viết "Giải thích nghiệm duy nhất khi $\gamma<1$ và khi nào hệ suy biến." (60/60). Giả thiết không được bỏ hiện ngay trên mục tiêu.

### `L03-1-04` Nội dung (Trực quan hóa, Từ lý thuyết đến thuật toán)
Trên `chapter-structure.svg`:
- ghi số mạch dưới mỗi khối: "1", "2", "3–4", "5–6" (nhãn ngắn, không tính);
- ghi nhãn trên mũi tên từ khối 2 sang khối 3: "mỗi trạng thái một phương trình" (8 âm tiết, tính vào số đếm; 39 + 8 = 47, trần 60).

Nhãn này cho sinh viên lý do của khối "Giải hệ tuyến tính" ngay ở mở đầu, theo câu 79 của ghi chú ("hệ tuyến tính gom các phương trình của khối 2").

### `L03-1-05` Bài toán (Hiểu trực quan thuật toán, Liên kết ví dụ–toán)
- Dòng 1 thành: "**Đánh giá chính sách** (policy evaluation): biết $p,\pi,\gamma$, tính $v_\pi$ ở mọi trạng thái." Ba đầu vào gộp trong một công thức nội dòng, đúng đặc tả của ghi chú §1.
- Thêm dòng chú bảng: "**Nhắc lại:** xe đua, $\gamma=\tfrac12$." (khoảng 5 âm tiết). Dòng này vừa đưa $\gamma$ lên mặt trang, vừa báo $\pi_1$, Mát, luôn nhanh là đối tượng cũ, xuất hiện trước khi hình ở `L03-1-06` dựng lại chúng.
- Số đếm ≈ 30 − 2 + 5 = 33; 3 ký hiệu nội dòng.

### `L03-1-06` Ví dụ (Trực quan hóa)
- Thêm nhãn "v = 0" ở Quá nhiệt (thay dòng "Ký hiệu:" của `L03-1-02`).
- Thêm một lớp hiện dần (chỉ thêm, không ẩn): tô cạnh chậm từ Nóng về Mát, nhãn "quay lại Mát". Sinh viên thấy dưới chọn đều xe có thể quay vòng Mát → Nóng → Mát. Các quỹ đạo vì thế không chỉ khác nhau ở số bước ở Mát, nên cách liệt kê hỏng. Đây là nửa lý do còn thiếu ở ý 1.
- Nhãn không tính; số đếm giữ 27/30.
- Đổi "½ mỗi bên" thành "mỗi hành động ½" (đúng chữ của ghi chú; ô ≤ 6 chữ).

### `L03-1-07` Vấn đề trung tâm
Nội dung đạt NT11. Về vị trí, xem "Kiểm trình tự".

### `L03-1-08` Ứng dụng (Trực quan hóa, Liên kết ví dụ–toán)
- Trang đã đúng về nội dung (nguồn, chính sách cố định) nhưng toàn chữ và sát trần (39/40), trong khi mức nhắm là 30.
- **Đề xuất chính:** thay bảng bằng Hình B. Mặt trang còn:
  - tiêu đề cột hình có nguồn: "Tồn kho (Szepesvári, 2010)", "Backgammon (Bertsekas, 2020)" (nhãn dài, tính đủ);
  - "**Diễn giải:** cả ba cùng tính thưởng một bước cộng giá trị trạng thái kế." (khoảng 15 âm tiết).
  - Tổng ≈ 25/30.
- **Nếu giữ bảng:** sửa ô "Nhìn trước" của backgammon thành "thắng thua, giá trị thế kế" để khớp khuôn hai phần của cột tồn kho. Ghi chú viết "phần thưởng một bước cộng giá trị của thế cờ kế". Số đếm lên 40/40.
- Sửa mục "Lý do": bảng không có hàng hành động, nên câu "mỗi ứng dụng một dòng trạng thái–hành động–thưởng" không đúng với mặt trang.

### `L03-1-09` Câu hỏi (Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán)
**Phương án tối thiểu (không hình, trần 40):**
- Thay "Phân phối trạng thái đổi theo bước." bằng "**Kết luận:** chuỗi hình học cần thưởng kỳ vọng như nhau mỗi bước." (14 âm tiết).
- Ghi nhãn cho hiển thị (công thức hiển thị không tính):
  $$\mathbb E[R_2]=\underbrace{\tfrac34}_{\Pr(S_1=\mathrm M)}\cdot\underbrace{1{,}5}_{\mathbb E[R_2\mid S_1=\mathrm M]}+\underbrace{\tfrac14}_{\Pr(S_1=\mathrm N)}\cdot\underbrace{(-4{,}5)}_{\mathbb E[R_2\mid S_1=\mathrm N]}=0$$
  Nhãn cho thấy đây là kỳ vọng toàn phần của `L03-1-02` với $Y=S_1$. Vế "$\ne1{,}5=\mathbb E[R_1]$" chuyển vào dòng "Lời giải:".
- Số đếm ≈ 29 − 8 + 14 = 35.

**Phương án tốt hơn (Hình A, trần 30):**
- Dòng "sau một bước, Mát $\tfrac34$, Nóng $\tfrac14$" chuyển thành nhãn hình.
- Mặt trang còn: hộp câu hỏi (13), "**Lời giải:**" và hiển thị có nhãn (2), dòng "Kết luận:" (14). Tổng ≈ 29/30.

---

## Hình đề xuất

**Hình A: `L03-1-09`, "phần thưởng kỳ vọng theo bước".**
- Bố cục: hai hàng × ba cột (thời điểm $t=0,1,2$). Mỗi ô là một thanh ngang xếp chồng, các phần Mát, Nóng, Quá nhiệt khác màu và ghi xác suất. Dưới mỗi thanh ghi phần thưởng kỳ vọng của bước kế.
- Hàng $\pi_1$:
  - thanh: (M 1) → (M ½, N ½) → (M ½, N ½);
  - thưởng: $2$, $1{,}5$, $1{,}5$;
  - nhãn hàng "như nhau từ bước 1" (5 âm tiết).
- Hàng chọn đều (hiện dần cùng "Lời giải:"):
  - thanh: (M 1) → (M ¾, N ¼) → (M ⅝, N ¼, Q ⅛);
  - thưởng: $1{,}5$, $0$, $-0{,}19$;
  - nhãn hàng "đổi theo bước".
- Giữa cột 0 và cột 1 của hàng chọn đều: hai mũi tên nhỏ "chậm ½ → M" và "nhanh ½ → M ½, N ½", cho đường tính của ¾ và ¼.
- Chú thích góc: "Mát: 1,5", "Nóng: −4,5". Có thể thêm một dòng nhỏ "½·1+½·(−10)" dưới "Nóng".
- Mọi số đã kiểm từ bảng hàm động lực: $\tfrac58\cdot1{,}5+\tfrac14\cdot(-4{,}5)=-\tfrac3{16}$.
- Tác dụng: sinh viên tự thấy vì sao chuỗi hình học dùng được cho $\pi_1$ mà không dùng được cho chọn đều.

**Hình B: `L03-1-08`, "một bước trong ba hệ thống"** (cùng khuôn với cây một bước ở `L03-2-01`). Ba cột, mỗi cột: nút trạng thái → cạnh "chính sách chọn" → nút ngẫu nhiên → trạng thái kế, nhãn thưởng trên cạnh, ô "giá trị kế" tô màu `\tD`.
- **Xe đua:** "Mát" → "$\pi_1$: nhanh" → "Mát ½ / Nóng ½", thưởng "+2".
- **Tồn kho:** "kho tối nay" → "quy tắc cố định" → "nhu cầu" → "kho tối mai", thưởng "lãi trong ngày".
- **Backgammon:** "thế cờ" → "nước theo mạng" → "xúc xắc, đối thủ" → "thế cờ kế", thưởng "thắng, thua".
- Tác dụng: ứng dụng nối thẳng vào ví dụ chung, cho thấy cả ba dùng cùng khuôn "thưởng một bước + giá trị kế" mà không cần tên "phương trình Bellman".

**Hình C: `L03-1-06`.** Nhãn "v = 0" ở Quá nhiệt; lớp hiện dần tô cạnh chậm Nóng → Mát, nhãn "quay lại Mát".

**Hình D: `L03-1-04`.** Số mạch dưới mỗi khối và nhãn mũi tên khối 2 → khối 3.

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước | Nơi trên deck | Kết luận |
|---|---|---|
| Khung mở đầu (bìa ≤ 22, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | `L03-1-01` … `L03-1-04`, `L03-1-07` | Đạt |
| 1 Bài toán, giới hạn của Bài 02 | `L03-1-05` | Đạt (ô "?" của chọn đều, "chưa tính được"). Thiếu $\gamma$ trên mặt trang. |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt, có nguồn CS188 |
| 3 Ứng dụng có nguồn | `L03-1-08` | Nguồn đạt. **Lệch nhẹ:** `L03-1-07` chen giữa bước 2 và bước 3 (điểm trừ Mạch dẫn dắt). |
| 4 Tính chất, mạch khái niệm theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 5, 6 | Mạch 2, 3, 5 đúng thứ tự (mạch 3 đã sửa). Mạch 6: phương trình tối ưu phát biểu ở `L03-6-02`, dòng số tại Nóng nằm cùng trang ngay dưới, bảng đủ ở `L03-6-03`. Cần kiểm khi rà mạch 6: dòng "$\max\{1+\tfrac12\cdot3,\,-10\}$" nên hiện trước công thức. Tiêu đề bảng TB27 ở storyboard-chung vẫn ghi "định nghĩa → kết quả → ví dụ", khác thứ tự yêu cầu, nên đổi nhãn cột cho khớp. Không trừ điểm ở mạch 1. |
| 5 Ý tưởng kèm một bước tính tay | `L03-4-01` | Đạt |
| 6 Listing, chạy tay hiện dần ngay sau | `L03-4-02`, `-03`; `L03-4-04` … `-06` | Đạt |
| 7 Cài đặt, không mã | `L03-4-07` | Đạt |
| 8 Hội tụ | `L03-4-08` | Đạt |
| 9 Cải tiến | mạch 5, 6 | Đạt (bài khái niệm) |
| 10 Câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch; "Bài tập: …" `L03-4-10`, `L03-6-11`; tổng hợp có lời giải `L03-6-12`, `-13` | Đạt (đã sửa) |
| Ranh giới với Bài 02 | `L03-1-02` | Đạt: $G_t$, $v_\pi$, $q_\pi$ chỉ nhắc lại |
| Giả thiết | `L03-1-02`; tồn tại nghiệm phương trình tối ưu dẫn Szepesvári 2010 | Đạt ($\gamma\in[0,1)$, MDP hữu hạn) |
| Nhất quán | storyboard-chung, dòng bước 3 | Vẫn ghi "nguồn ở dòng nguồn", trong khi mục `L03-1-08` đặt nguồn ở đầu cột. Sửa một trong hai. |

**Về `L03-1-07`.** Thứ tự tương đối bài toán → ví dụ → ứng dụng vẫn giữ, nhưng ba bước không liền nhau. Thêm nữa, `L03-1-09` hiện đóng mạch bằng "$0\ne1{,}5$" mà không nối ra câu hỏi. Đề xuất (vẫn 9 trang, 13 phút): `-05` → `-06` → `-08` → `-09` → `-07`. Khi đó, phép tính ở `L03-1-09` cho lý do của câu hỏi "phương trình nào…", và hộp câu hỏi mở thẳng sang mạch 2.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một chỗ cần tác giả xác nhận:
- **TB20 và tính liền mạch của NT-RL-14 bước 1–3 (`L03-1-07`).** Storyboard giữ vấn đề trung tâm ngay sau ví dụ theo TB20. Dời nó ra cuối mạch giữ được bước 1–3 liền nhau, và vẫn trong luật cố định. Tác giả có coi "ngay sau ví dụ mở bài" của TB20 là bắt buộc không? Nếu có, điểm trừ ở Mạch dẫn dắt chỉ còn chỗ chuyển ra ở `L03-1-09`.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ô "?" và phép tính $\mathbb E[R_2]$ cho thấy vì sao cần bài toán, nhưng kết luận "chuỗi hình học cần thưởng như nhau mỗi bước" và lý do liệt kê hỏng vẫn phải dựa vào Bài 02 (`L03-1-09`, `L03-1-06`). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đặc tả bài toán và phép tính phân phối kể được bằng lời, nhưng $\gamma$ không có trên `L03-1-05`, và $\tfrac34$, $1{,}5$, $-4{,}5$ ở `L03-1-09` không có đường tính tại chỗ. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước và bước 10 đã đúng, còn `L03-1-07` chen giữa ví dụ và ứng dụng, và `L03-1-09` đóng mạch không nối ra câu hỏi. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình xe đua và sơ đồ neo mang cấu trúc, nhưng quá trình chính của mạch (phân phối đổi theo bước) và ứng dụng (`L03-1-08`, 39/40) vẫn chỉ bằng chữ và bảng. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: `L03-1-09` có dòng thay số đủ, nhưng các số hạng không có nhãn, các công thức ở `L03-1-02` chỉ phân biệt bằng màu, không nối với ví dụ, và kỳ vọng toàn phần chưa có chỗ dùng trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: kết quả "cách cũ không đủ" nay có một phép tính làm chứng cho chuỗi hình học, còn thiếu dòng kết luận và lý do cho cách liệt kê. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: luận điểm bìa và sơ đồ neo cho thấy đường từ hệ thức một bước tới giải hệ, nhưng khối "Giải hệ tuyến tính" chưa gắn với ý "mỗi trạng thái một phương trình" trên `L03-1-04`. |
