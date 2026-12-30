# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 10 trang (L05-1-01, L05-1-02, L05-1-10, L05-1-05, L05-1-03, L05-1-04, L05-1-08, L05-1-06, L05-1-07, L05-1-09).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với một bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 04 để lại: quy hoạch động cần biết hàm động lực $p$ ở mọi trạng thái;
- bài toán: ước lượng $v_\pi$ của một chính sách cố định chỉ từ các lượt sinh theo chính sách đó (dự đoán phi mô hình);
- ví dụ chung là xe đua dưới chính sách chọn đều, $\gamma=\tfrac12$;
- ứng dụng thực tế có nguồn.

Phần lõi:
- **Thuật toán chính:** Monte Carlo lần ghé đầu tiên, đi vòng đủ các bước 4–8: tính chất → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → hội tụ, phương sai và chi phí.
- **Các cải tiến:** TD(0) và cập nhật theo lô, đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → kết quả. TD(0) có thêm chạy tay trên cùng lượt và phần đánh giá riêng (độ chệch, phương sai, hội tụ).

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, ví dụ $\alpha_n=1/n$ là một trường hợp riêng của bước học;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới với Bài 02–04:
- Chỉ nhắc lại $v_\pi$, phương trình Bellman, $T_\pi$, tính co và đánh giá chính sách lặp; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: lượt kết thúc, tính Markov, điều kiện bước học.
- Không khẳng định "TD tốt hơn MC" khi không kèm điều kiện. Trên hai lượt của xe đua, cập nhật theo lô với mục tiêu TD xa $v_\pi$ hơn MC; ví dụ A–B là trường hợp ngược lại.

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
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20–30, trần 40 (NT-RL-20, tác giả nới trần 2026-12-27); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 80 (NT-RL-20, theo `deck_lint.py`); trung vị deck ≤ 35; số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 80 khi có hình (NT-RL-20); nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-1-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 05 — Mạch 1. Mở đầu

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến của mạch 1. Tôi chưa dùng lời giải thích của người viết hay nội dung ghi chú bài giảng để bổ sung cho lời kể.*

### 1.1. Ý đồ của phần này

Ở Bài 04, em tính được giá trị của một chính sách vì biết xác suất chuyển của môi trường ở mọi trạng thái. Bây giờ, khi các xác suất ấy bị che, em chỉ còn những lượt tương tác đã quan sát được và phải dùng chúng để ước lượng giá trị của chính sách đã sinh ra dữ liệu.

Trên ví dụ xe đua, em thử đếm tần suất chuyển rồi giải hệ phương trình, thấy kết quả sai khá xa và được giới thiệu những phương pháp sẽ học để giải bài toán này.

### 1.2. Các phương pháp và thuật toán xuất hiện

#### Đánh giá chính sách bằng quy hoạch động — L05-1-02, L05-1-05

**Ý tưởng.** Giá trị tại một trạng thái phụ thuộc vào phần thưởng nhận ngay và giá trị của trạng thái tiếp theo.

Em hiểu cách làm như sau.

1. Xét từng trạng thái.
2. Xét phần thưởng và các trạng thái có thể đến sau đó.
3. Tính trung bình theo các xác suất của môi trường và chính sách.
4. Dùng kết quả để đánh giá trạng thái đang xét.

Cách này giải được bài toán vì nó tính giá trị trung bình của những gì tác tử có thể nhận được trong tương lai. Khi mất thông tin về xác suất chuyển, em không thực hiện được phép tính trung bình như trước.

Cách bảng giá trị được sửa qua từng lượt quét và vì sao lặp lại sẽ tiến tới giá trị đúng **không rút ra được từ trang chiếu** (L05-1-02, L05-1-05). Em phải nhớ lại Bài 04.

#### Đếm tần suất rồi giải hệ — L05-1-07, L05-1-08

**Ý tưởng.** Dùng tần suất quan sát được thay cho xác suất chưa biết, rồi tính giá trị như khi có mô hình.

Em có thể kể lại các bước sau.

1. Đọc hai lượt xe đua và tìm những lần xe xuất phát từ Mát.
2. Đếm được bốn lần, gồm ba lần sang Nóng và một lần ở lại Mát.
3. Làm tương tự với Nóng, được một lần về Mát và hai lần vào Quá nhiệt.
4. Từ các lần chuyển đó, tính tần suất đến từng trạng thái và phần thưởng trung bình.
5. Đưa các số vừa tính vào hệ phương trình để tìm giá trị của Mát và Nóng.
6. So sánh với giá trị đúng đã biết từ bài trước.

Cách này có thể thực hiện vì dữ liệu cung cấp những con số thay thế cho thông tin môi trường bị che. Nó khác cách trước ở chỗ xác suất được ước lượng từ dữ liệu.

Tuy nhiên, tại sao phương pháp vừa làm vẫn thuộc loại **có mô hình**, trong khi đầu vào không có mô hình, **không rút ra được từ trang chiếu** (L05-1-05, L05-1-08).

Em cũng chưa thấy rõ vì sao phải tìm một cách khác, ngoài việc kết quả của lần thử này sai khá xa.

#### Monte Carlo lần ghé đầu tiên — L05-1-03, L05-1-04, L05-1-09

**Ý tưởng em đoán được.** Có thể dùng kết quả cuối một lượt để đánh giá những trạng thái đã đi qua, giống như cách AlphaGo dùng kết quả cuối ván.

Em biết phương pháp này phải chờ hết lượt. Em chưa biết phải chọn lần ghé nào khi xe trở lại Mát, tính đại lượng gì sau lần ghé đó và cập nhật bảng như thế nào.

Các bước thực hiện, lý do ước lượng được giá trị chính sách và sự khác biệt cụ thể với mô hình đếm **không rút ra được từ trang chiếu** (L05-1-03, L05-1-04, L05-1-09).

#### Sai phân thời gian TD(0) — L05-1-03, L05-1-04, L05-1-09

**Ý tưởng em đoán được.** Có thể sử dụng giá trị của trạng thái kế tiếp để học mà không cần chờ đến cuối lượt.

Em biết TD xuất hiện sau Monte Carlo và có liên quan đến giới hạn phải chờ hết lượt. Ví dụ TD-Gammon cho thấy người ta có thể đọc giá trị của thế cờ tiếp theo.

Cách kết hợp phần thưởng với giá trị kế tiếp, cách sửa bảng và lý do phép sửa đó có ích **không rút ra được từ trang chiếu** (L05-1-03, L05-1-04, L05-1-09).

#### Cập nhật theo lô — L05-1-03, L05-1-04

**Ý tưởng em đoán được.** Phương pháp này có liên quan đến việc xử lý sự phụ thuộc vào thứ tự các lượt.

Ý nghĩa của một lô dữ liệu, cách cập nhật bảng và lý do có hai nghiệm khác nhau **không rút ra được từ trang chiếu** (L05-1-03, L05-1-04).

Những phần chưa kể được của ba phương pháp trên là hợp lý ở mức giới thiệu. Em mong sơ đồ nội dung giúp em biết trước mỗi phương pháp sẽ làm gì với hai lượt xe đua.

### 1.3. Các công thức chính

#### Lợi tức và giá trị — L05-1-02

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s],
\qquad
G_t=R_{t+1}+\gamma G_{t+1},
\qquad G_T=0.
\]

Em đọc được như sau.

- \(S_t=s\) nghĩa là đang xét những trường hợp tác tử ở trạng thái \(s\) tại thời điểm \(t\).
- \(R_{t+1}\) là phần thưởng nhận được sau hành động hiện tại.
- \(G_{t+1}\) là lợi tức còn lại kể từ thời điểm tiếp theo.
- \(\gamma\) làm giảm phần đóng góp của lợi tức tương lai.
- \(G_T=0\) cho biết khi lượt kết thúc thì không còn phần thưởng tương lai.
- \(G_t\) cộng phần thưởng vừa nhận với phần tương lai đã chiết khấu.
- \(v_\pi(s)\) là trung bình theo chính sách của những lợi tức bắt đầu từ trạng thái đang xét.

Nhìn lượt 1 ở L05-1-07, em có thể tính ngược từ phần thưởng cuối cùng là \(-10\). Tuy nhiên, câu “giá trị, lợi tức và phương trình Bellman tính bằng \(p\)” khiến em phân vân liệu khi mất \(p\), em còn được phép tính lợi tức đó hay không.

Sự phân biệt giữa đại lượng tính được ngay từ một lượt và đại lượng cần lấy kỳ vọng **không rút ra được từ trang chiếu** (L05-1-02).

#### Phương trình Bellman — L05-1-02

\[
v_\pi(s)=
\mathbb E_\pi[
R_{t+1}+\gamma v_\pi(S_{t+1})
\mid S_t=s]
=(T_\pi v_\pi)(s).
\]

Phần thưởng là điều em nhận ngay. Giá trị của trạng thái tiếp theo cho biết phần tương lai được kỳ vọng sẽ nhận. Em chiết khấu phần này, cộng với phần thưởng rồi lấy trung bình.

Em nhận ra hai công thức cùng nói về giá trị của một trạng thái, một công thức dùng lợi tức của phần lượt còn lại, công thức kia dùng giá trị của nơi vừa đến.

Vị trí mà \(p\) tham gia phép tính và cách dùng \(T_\pi\) để sửa một bảng giá trị đang ước lượng **không rút ra được từ trang chiếu** (L05-1-02, L05-1-05).

#### Bài toán và tham số xe đua — L05-1-05, L05-1-06

\[
V\approx v_\pi,
\qquad
\bigl(v_\pi(\mathrm M);v_\pi(\mathrm N)\bigr)
=\left(\frac{24}{17};-\frac{84}{17}\right).
\]

Em cần tìm một bảng giá trị gần với giá trị đúng của chính sách. Mỗi ô ứng với một trạng thái chưa kết thúc. Hai phân số lần lượt là giá trị đúng ở Mát và Nóng, chỉ dùng để kiểm tra kết quả.

Em phân biệt được hai số \(\tfrac12\) trên trang. Một số là xác suất chọn từng hành động, số kia là hệ số chiết khấu phần thưởng tương lai.

#### Mô hình đếm — L05-1-08

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

- \(\hat r\) là phần thưởng trung bình quan sát được.
- \(\hat p\) là tần suất chuyển quan sát được.
- \(\hat V\) là bảng giá trị cần tìm khi sử dụng những số vừa đếm.
- \(\gamma\) chiết khấu phần tương lai.

Ở Mát, em đếm được ba trong bốn lần chuyển sang Nóng. Em cũng có thể thu các phần thưởng \(2,2,1,2\) từ bảng hai lượt để tính trung bình.

Tuy nhiên, cách các tần suất nhân với từng ô giá trị, cách ghép chúng thành phương trình tại Mát và cách đi từ phương trình tới nghiệm **không rút ra được từ trang chiếu** (L05-1-08).

Em biết nghiệm sai \(2{,}18\) ở Mát. Em chưa nhìn thấy ngay trên công thức vì sao việc xe sang Nóng quá thường xuyên trong dữ liệu lại kéo giá trị Mát xuống thấp đến vậy.

---

## 2. Nhận định chung sau khi đối chiếu nguồn

**Mạch mở đầu đã chọn đúng bài toán, đúng ví dụ và đúng thứ tự lớn. Điểm cần sửa nhất là làm rõ những gì vẫn tính được khi mất \(p\).**

Đây là chỗ sinh viên cần hiểu trước khi bước vào Monte Carlo. Nếu hiểu được, sinh viên có thể tự phát hiện hướng giải từ những kiến thức đã học.

Ba câu mà sinh viên nên kể lại được khi kết thúc mạch 1 là:

> Bài 04 cần xác suất chuyển để tính kỳ vọng.
> Khi chỉ còn các lượt, từng lợi tức vẫn tính được từ phần thưởng đã ghi.
> Có thể thử dựng lại mô hình, nhưng cũng có thể tìm cách học giá trị trực tiếp từ những lợi tức ấy.

Storyboard hiện truyền đạt tốt câu thứ nhất, truyền đạt một phần câu thứ ba và chưa làm nổi bật câu thứ hai.

**Thứ tự ưu tiên sửa** là L05-1-02, L05-1-08, L05-1-05, L05-1-04, sau đó đến L05-1-07 và L05-1-09.

Báo cáo dưới đây giữ nguyên quy mô 10 trang, 12 phút của mạch mở đầu và 72 trang, 120 phút của toàn bài. Các nhận xét về hình dựa trên mô tả SVG trong storyboard và ghi chú. Chưa có tệp SVG thực tế để kiểm tra kích thước chữ, độ tương phản hay khả năng vừa khung.

## 3. Những điểm cần sửa theo từng trang

### 3.1. L05-1-02 — Phân biệt phép tính trên một lượt với phép lấy kỳ vọng

**Tiêu chí bị trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Câu hiện tại là:

> Nhắc lại: giá trị, lợi tức và phương trình Bellman tính bằng \(p\).

Câu này dễ dẫn tới một ngộ nhận quan trọng. Lợi tức của một lượt đã quan sát được tính từ phần thưởng và hệ số chiết khấu. Tác tử không cần biết \(p\) để tính đại lượng đó.

Theo `ghi-chu.md`, mục Kiến thức tiên quyết và §1, phần không tính trực tiếp được khi thiếu \(p\) là kỳ vọng trong phép đánh giá Bellman của Bài 04.

Đây là điểm đáng trừ nhất của mạch vì nó che mất chính lý do Monte Carlo có thể hoạt động.

#### Đề xuất sửa

Giữ hai công thức nhắc lại, thay phần chữ bằng:

> **Nhắc lại:** Lợi tức tính từ lượt. Phép quét Bellman cần \(p\).
>
> **Ký hiệu:** Lượt \(S_0,A_0,R_1,\ldots,S_T\) kết thúc với \(V(S_T)=0\).
>
> **Giả thiết:** MDP hữu hạn, động lực cố định, quan sát đủ trạng thái, thưởng bị chặn, \(\gamma\in[0,1)\).

Có thể rút tiếp phần ký hiệu khi dựng để bảo đảm trần 40 âm tiết.

#### Hình thức trình bày

Giữ hai dòng công thức ở vị trí tương ứng theo chiều dọc.

- Dòng trên làm nổi bật \(R_{t+1}+\gamma G_{t+1}\), với chú thích ngắn “Tính từ lượt”.
- Dòng dưới làm nổi bật phép lấy kỳ vọng trong Bellman, với chú thích “Cần mô hình”.
- Căn thẳng hai phần thưởng và hai hệ số chiết khấu để mắt nhìn thấy phần chung.
- Hiện dòng thứ hai sau dòng thứ nhất.

Không cần định nghĩa lại \(v_\pi\), Bellman hay \(T_\pi\). Cũng không cần đưa chứng minh tính co vào mạch này.

**Kết quả mong muốn:** sinh viên nhìn thấy ngay phần dữ liệu còn sử dụng được sau khi \(p\) bị che.

### 3.2. L05-1-03 — Mục tiêu học tập có vài tên gọi đi trước ý nghĩa

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt.**

Năm mục tiêu phù hợp với cấu trúc bài, có động từ đánh giá được và đúng số dòng. Việc viết đầy đủ “sai phân thời gian (temporal difference)” ở lần đầu là tốt.

Có ba điểm nên chỉnh.

- “Lợi tức sau lần ghé” chưa cho biết đang xét lần ghé một trạng thái.
- “Monte Carlo lần ghé đầu dạng tăng dần” chưa cho người mới học hình dung thứ được cập nhật dần.
- “Hai nghiệm theo lô” xuất hiện trước khi sinh viên biết một lô là một tập dữ liệu được giữ cố định.

Đặc biệt, `storyboard-chung.md` §1.8 ghi “Monte Carlo lần ghé đầu tiên” ở lần dùng đầu, trong khi mặt trang thực tế thiếu chữ “tiên”.

#### Đề xuất sửa

Giữ năm dòng, ưu tiên các dòng sau:

1. Chứng minh lợi tức sau lần ghé có kỳ vọng \(v_\pi\).
2. Cập nhật bảng bằng Monte Carlo lần ghé đầu tiên.
3. Thực hiện cập nhật sai phân thời gian (temporal difference) TD(0).
4. So sánh độ chệch, phương sai và điều kiện hội tụ.
5. Giải thích hai nghiệm trên cùng một lô dữ liệu.

Dòng 5 cần được nối với ý nghĩa của lô tại L05-1-04. Không đưa công thức bước học hay quy trình thuật toán lên trang mục tiêu.

### 3.3. L05-1-04 — Sơ đồ neo nên mô tả hành động học

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Mạch dẫn dắt.**

Theo `storyboard-chung.md` §1.11, sơ đồ hiện có năm khối và ba giới hạn:

> Mô hình đếm lệch → chờ hết lượt → phụ thuộc thứ tự lượt.

Đây là cấu trúc tốt để dẫn dắt. Tuy nhiên, khi mới đọc, sinh viên biết tên phương pháp và nhược điểm trước khi biết phương pháp ấy làm gì.

Cụm “mô hình đếm lệch” cũng có thể bị hiểu là một kết luận về độ chệch thống kê của phương pháp. Hai lượt đang xét chỉ cho thấy sai số trên bộ dữ liệu cụ thể.

#### Đề xuất hình

Giữ năm khối, thẻ vai trò, nhãn mạch và các liên kết đã được duyệt. Trong ba khối phương pháp, thêm một dòng ngắn diễn tả hành động.

- **Monte Carlo lần ghé đầu tiên** — Lấy trung bình lợi tức.
- **TD(0)** — Cập nhật sau mỗi chuyển.
- **Cập nhật theo lô** — Quét lại dữ liệu cố định.

Dưới các mũi tên, giữ giới hạn theo thứ tự:

- Tần suất có thể sai.
- Phải chờ hết lượt.
- Kết quả phụ thuộc thứ tự.

Mỗi dòng làm rõ một vai trò. Phần giới thiệu này chỉ giúp định hướng, chưa trình bày thao tác chi tiết của thuật toán.

Cho hiện lần lượt các khối theo cùng thứ tự với danh sách nội dung để sinh viên biết mình sắp học ba cách xử lý dữ liệu của **một bài toán**.

Giữ nguyên nhãn mạch 1–5 theo quyết định đã chốt của điều phối viên.

### 3.4. L05-1-05 — Tách bài toán không có \(p\) khỏi cách giải phi mô hình

**Tiêu chí bị trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Trang đã có đủ giới hạn của Bài 04, dữ liệu đầu vào và đầu ra. Điểm yếu nằm ở sự phân biệt giữa hai câu sau.

- Tác tử không được cung cấp mô hình.
- Phương pháp học trực tiếp từ dữ liệu mà không dựng mô hình.

Ngay sau đó, L05-1-08 lại dựng mô hình từ dữ liệu. Nếu không làm rõ, sinh viên có thể xếp phương pháp đếm tần suất vào nhóm phi mô hình.

Ngoài ra, `storyboard-chung.md` §1.8 ghi rằng thuật ngữ “dữ liệu theo chính sách (on-policy data)” được giới thiệu ở L05-1-05. Mặt trang thực tế mới mô tả bằng lời, chưa có tên thuật ngữ.

#### Đề xuất sửa

Dùng bố cục đầu vào → đầu ra theo chiều ngang.

- Phía trên là câu “Mỗi lượt quét của Bài 04 cần \(p\) ở mọi trạng thái.”
- Bên trái là chính sách cố định và các lượt sinh theo chính sách ấy.
- Bên phải là bảng \(V\approx v_\pi\), với các ô chưa biết.
- Trên đường nối ghi “Học trực tiếp từ lượt”.
- Đặt \(p\) bị che bên cạnh đầu vào, kèm chữ “Không được cung cấp”.

Có thể đặt tên “Dữ liệu theo chính sách (on-policy data)” ngay trong khối đầu vào, thay cho phần chữ trùng nghĩa.

Bố cục này tái sử dụng các đối tượng đã có trên trang, không tạo thêm thuật toán hay công thức.

#### Phi ví dụ nên dùng

Nếu cần hoàn thành khung khái niệm của Định nghĩa 05.1, sử dụng chính hai lượt xe đua ở L05-1-07.

> Hai lượt do chính sách chọn đều sinh ra không phải dữ liệu theo chính sách luôn chọn chậm.

Trường hợp này chỉ thay đổi quan hệ giữa chính sách sinh dữ liệu và chính sách cần đánh giá. Môi trường, các lượt quan sát và đại lượng cần tìm vẫn giữ nguyên.

Có thể trình bày phi ví dụ bằng một lần hiện hình so sánh hai chính sách, thay một phần chữ giải thích hiện có. Không cần thêm bài toán hay ví dụ tính tay.

### 3.5. L05-1-06 — Hình xe đua cần phân biệt ba loại thông tin

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán.**

Đây là một trang tốt. Ba trạng thái có tên rõ, xác suất bị che bằng dấu hỏi, chính sách và hệ số chiết khấu được giữ nhất quán với Bài 02–04. Cặp giá trị đúng cũng ghi rõ thứ tự.

Nguy cơ nằm ở việc ba loại thông tin xuất hiện cạnh nhau:

1. Xác suất chọn hành động mà tác tử biết.
2. Xác suất chuyển của môi trường mà tác tử không biết.
3. Giá trị đúng mà người học có để kiểm tra.

Sinh viên có thể nhầm xác suất chọn nhanh bằng một nửa với xác suất chuyển từ Mát sang Nóng bằng một nửa.

#### Đề xuất hình

Giữ đồ thị ba nút Mát, Nóng, Quá nhiệt.

- Dưới hai hành động chậm và nhanh, thể hiện xác suất chọn mỗi hành động là \(\tfrac12\).
- Trên các cạnh chuyển môi trường, giữ dấu hỏi ở vị trí xác suất.
- Dùng nét liền cho chậm, nét đứt cho nhanh và luôn ghi tên hành động.
- Tách cặp giá trị đúng sang một khung nhỏ ghi “Chỉ để đối chiếu”.
- Đặt \(\gamma=\tfrac12\) ngoài đồ thị chuyển, cạnh chú thích về chiết khấu.

Không cần bổ sung xác suất thật lên đồ thị này. Việc mở chúng tại L05-1-08 sẽ tạo được một thời điểm đối chiếu có ý nghĩa.

### 3.6. L05-1-07 — Câu hỏi có thể khiến sinh viên bỏ sót tự chuyển

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**

Câu hỏi hiện tại là:

> Hai lượt có mấy chuyển rời Mát, mấy chuyển trong đó sang Nóng?

Trong ngôn ngữ thông thường, “rời Mát” dễ được hiểu là xe đã ra khỏi Mát. Sinh viên có thể bỏ chuyển \(\mathrm M\to\mathrm M\) của lượt 2 và trả lời ba trên ba.

Đây là một lỗi hiểu có hậu quả trực tiếp tới mẫu số của tần suất chuyển.

#### Đề xuất sửa câu hỏi

> **Câu hỏi:** Có bao nhiêu chuyển bắt đầu ở Mát? Bao nhiêu chuyển trong số đó đến Nóng?

Có thể rút câu dẫn thành “Cả hai lượt đều bắt đầu ở Mát.” để cân bằng mật độ.

#### Đề xuất hình hiện dần

Giữ hai hàng quỹ đạo như hiện tại.

- Ban đầu chỉ hiện hai lượt và câu hỏi.
- Sau thời gian suy nghĩ, đánh dấu bốn chữ M đứng ở đầu mũi tên.
- Khi chuyển sang L05-1-08, giữ đúng vị trí bốn dấu đánh dấu này. Ba mũi tên đến Nóng được tô nổi, mũi tên tự chuyển vẫn nhìn rõ.

Sinh viên sẽ tự nhìn thấy mẫu số là bốn, tử số là ba.

Giữ lời giải chính thức ở L05-1-08 để không làm lộ đáp án trước khi sinh viên suy nghĩ.

### 3.7. L05-1-08 — Cho sinh viên nhìn thấy một hàng của hệ phương trình

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Đây là trang cần đầu tư nhiều nhất.

Trong hai phút, sinh viên phải nối được chuỗi sau:

Hai lượt → bảy chuyển → tần suất và thưởng trung bình → hệ Bellman → nghiệm → sai số.

Hình dự kiến đã có số đếm, tần suất, phần thưởng trung bình và nghiệm. Tuy nhiên, công thức tổng quát nằm giữa những nhóm số ấy chưa có dòng thay số để sinh viên nhìn ra phép tính.

#### Vấn đề về độ chính xác của diễn đạt

Câu “Mô hình đếm thay \(p\) bằng tần suất” chưa đủ chính xác theo Định nghĩa 05.2 của ghi chú.

- \(p(s',r\mid s,a)\) mô tả động lực của môi trường theo trạng thái và hành động.
- \(\hat p(s'\mid s)\) ở ví dụ này được đếm theo trạng thái xuất phát, dưới chính sách đang xét.
- Cặp \((\hat p,\hat r)\) thay cho \((P_\pi,r_\pi)\) trong phương trình Bellman của chính sách.

Sinh viên cần biết vì sao khi đếm từ Mát, cả hành động nhanh lẫn chậm đều được tính vào cùng một hàng.

#### Đề xuất phần chữ

> **Lời giải:** Bốn chuyển bắt đầu ở Mát, ba chuyển đến Nóng.
>
> Mô hình đếm (count-based model) ước lượng xác suất chuyển và thưởng trung bình theo từng trạng thái.
>
> Cách này vẫn dựng mô hình.

Phần chữ trên có thể thay thế câu giới thiệu và chú giải hiện tại. Các chú giải về tần suất và thưởng trung bình được đặt ngay tại hàng tương ứng trên hình để tránh lặp.

#### Đề xuất hai công thức hiển thị

Giữ công thức tổng quát:

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

Bổ sung đúng một dòng thay số:

\[
\hat V(\mathrm M)=
\frac74+\frac12\left[
\frac14\hat V(\mathrm M)+
\frac34\hat V(\mathrm N)
\right].
\]

Dòng thứ hai là minh họa cùng một quan hệ ở trạng thái Mát. Không cần trình bày toàn bộ phép khử hệ.

#### Đề xuất hình gồm ba phần hiện dần

**Phần trái — Đếm chuyển.**

- Hàng Mát có bốn mũi tên, một đến Mát và ba đến Nóng.
- Hàng Nóng có ba mũi tên, một đến Mát và hai đến Quá nhiệt.
- Ghi phần thưởng trên từng mũi tên.
- Gom các phần thưởng \(2,2,1,2\) dưới một dấu ngoặc dẫn tới \(\tfrac74\).

**Phần giữa — Đưa số vào công thức.**

- Một mũi tên từ \(\tfrac74\) tới số hạng thưởng trung bình.
- Hai đường nối từ nhóm một và ba chuyển tới hai trọng số \(\tfrac14\), \(\tfrac34\).
- Giữ màu phần thưởng, chiết khấu và giá trị theo quy ước toàn bài.

**Phần phải — Đối chiếu kết quả.**

- Hiện tần suất Mát sang Nóng \(\tfrac34\) cạnh xác suất thật \(\tfrac14\).
- Hiện tần suất Nóng vào Quá nhiệt \(\tfrac23\) cạnh xác suất thật \(\tfrac12\).
- Đặt nghiệm mô hình đếm \((-\tfrac{10}{13};-\tfrac{84}{13})\) cạnh giá trị đúng.
- Dùng một đoạn nối có nhãn \(2{,}18\) giữa hai giá trị của Mát.

Ưu tiên để ba phần xuất hiện theo trình tự đọc. Khi dựng, nên dành diện tích cho phương trình tại Mát bằng cách bỏ phần chữ đã được biểu diễn trên hình.

#### Trực giác cần có trên trang

Nếu còn chỗ sau khi tích hợp chú giải, câu kết nên là:

> Tần suất sang Nóng quá cao kéo giá trị Mát xuống.

Có thể dùng câu này thay câu “Nghiệm sai \(2{,}18\) ở Mát” khi con số sai số đã được đặt trực tiếp trên hình.

Đây là lý do trực quan của kết quả, phù hợp hơn việc chỉ thông báo sai số.

#### Phi ví dụ cho mô hình đếm

Tận dụng chính lỗi dễ mắc từ L05-1-07. Khi hiện lời giải, cho thấy mẫu số sai nếu bỏ chuyển Mát về Mát.

> Bỏ tự chuyển sẽ cho tần suất \(3/3\) thay vì \(3/4\).

Phi ví dụ chỉ vi phạm một thuộc tính của định nghĩa, đó là không đếm đủ các chuyển bắt đầu tại trạng thái đang xét. Có thể biểu diễn bằng một mẫu số bị gạch trên hình, không cần thêm trang hay lượt xe đua.

### 3.8. L05-1-09 — Để ứng dụng làm rõ phạm vi của bài toán

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Trực quan hóa.**

Chọn AlphaGo, TD-Gammon và Lunar Lander là hợp lý. Trang đã phân biệt AlphaGo đánh giá chính sách cố định với TD-Gammon thay đổi chính sách trong khi học.

Tuy nhiên, với một sinh viên mới học, ba hệ thống cùng xuất hiện trong bảng rất dễ được hiểu là ba trường hợp thỏa đầy đủ giả thiết của bài toán.

Theo `ghi-chu.md` §1.3 và Tình huống 05.1:

- Mạng giá trị của AlphaGo đánh giá một chính sách cố định bằng kết quả cuối ván.
- TD-Gammon thay đổi chính sách trong khi học và dùng TD(\(\lambda\)).
- Lunar Lander đánh giá bộ điều khiển cố định, nhưng việc gộp quan sát thành 9.216 ô làm mất tính Markov.

Chi tiết thứ ba rất có giá trị sư phạm vì nó cho sinh viên thấy giới hạn khi áp dụng định lý dạng bảng.

#### Đề xuất hình

Giữ ba hàng và các cột hiện có. Dùng một chú thích ngắn tại từng hàng để nói rõ quan hệ với bài toán.

- **AlphaGo:** Chính sách cố định.
- **TD-Gammon:** Chính sách thay đổi.
- **Lunar Lander:** Ô gộp mất tính Markov.

Trong cột mục tiêu, dùng hình ảnh diễn tả nguồn thông tin:

- Một thế cờ nối đến kết quả cuối ván.
- Hai thế cờ liên tiếp nối với nhau.
- Một ô trạng thái của bộ điều khiển nối đến các mẫu quan sát.

Có thể thay hai câu dưới hình bằng:

> AlphaGo dùng kết quả cuối ván để đánh giá chính sách cố định.
>
> TD-Gammon thay đổi chính sách. Các ô của Lunar Lander mất tính Markov.

Hai câu này giải thích phạm vi sử dụng mà vẫn chừa chỗ cho hình.

#### Kiểm tra nguồn

Nguồn đã có trong ghi chú bài giảng:

- AlphaGo — Sutton và Barto (2018), §16.6, tr. 445–446.
- TD-Gammon — Sutton và Barto (2018), §16.1, tr. 421–424.
- Lunar Lander — Tình huống 05.1 và notebook thực hành của chương.

Giữ cách dẫn ở ghi chú diễn giả và trang tài liệu tham khảo theo quy định của học phần. Không trừ điểm vì thiếu nguồn ngay trên mặt trang.

Khi dựng cần bảo đảm nguồn của từng hàng khớp với hệ thống được trình bày. Nguồn AlphaGo Zero không thay thế cho nguồn AlphaGo ở hàng đầu.

### 3.9. L05-1-10 — Giữ câu hỏi trung tâm và làm rõ điều kiện

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt.**

Trang tuân thủ đúng ngoại lệ NT11. Một hộp câu hỏi là đủ.

Tuy nhiên, câu hỏi hiện chưa nói rõ chính sách được giữ cố định và chưa nhấn mạnh hướng học trực tiếp. Sau L05-1-08, sinh viên có thể nghĩ rằng câu hỏi trung tâm đã được trả lời bằng mô hình đếm.

#### Đề xuất sửa hộp duy nhất

> Tác tử không biết hàm động lực, chỉ có các lượt sinh theo một chính sách cố định.
>
> **Câu hỏi:** Làm thế nào để ước lượng trực tiếp giá trị chính sách từ các lượt ấy?

Không thêm câu trả lời, sơ đồ hay dòng kết luận.

Đồng bộ cách diễn đạt này với L05-5-04 khi nhắc lại câu hỏi trung tâm.

---

## 4. Kiểm tra trình tự NT-RL-14 của toàn bài

Phần này đối chiếu `storyboard-chung.md` §1.5, §1.7, §1.9–1.11 và bản đồ mạch với `ghi-chu.md`. Tệp storyboard chi tiết được cung cấp chỉ bao gồm mạch 1, vì vậy những nhận xét về mạch 2–5 là kiểm tra ở mức thiết kế.

### Bước 1 — Bài toán

**L05-1-05 — Đạt về thứ tự.**

Một chính sách cố định, dữ liệu sinh theo chính sách, không có \(p\), đầu ra là bảng giá trị.

Cần sửa sự phân biệt giữa đầu vào chưa có mô hình và phương pháp giải phi mô hình như đã phân tích ở mục 3.4.

### Bước 2 — Ví dụ chung

**L05-1-06–L05-1-08 — Đạt.**

Xe đua, chính sách chọn đều, \(\gamma=\tfrac12\), hai lượt quan sát được dùng xuyên suốt. Mốc đếm tần suất là một cách giải đối chiếu trên cùng ví dụ.

Việc đưa mốc đếm vào bước ví dụ phù hợp với mục đích mở bài. Không cần biến nó thành một vòng thuật toán chính độc lập.

**Điểm trừ Mạch dẫn dắt — L05-1-08.** Cần nói rõ đây là cách dựng mô hình để đối chiếu. Nếu không, người học sẽ tưởng bài đã bắt đầu dạy thuật toán chính trước phần ứng dụng và tính chất.

### Bước 3 — Ứng dụng thực tế có nguồn

**L05-1-09 — Đạt về thứ tự và nguồn dự kiến.**

Nên làm rõ điều kiện nào của bài toán được giữ và điều kiện nào bị vi phạm trong từng ứng dụng.

L05-1-10 đứng sau ứng dụng và trước mạch tính chất là hợp lý theo khung mở đầu. Không cần chuyển trang câu hỏi trung tâm lên trước ví dụ.

### Bước 4 — Tính chất của bài toán

**L05-2-01–L05-2-06 — Đạt ở mức thiết kế.**

Mạch đi từ lợi tức tính ngược trên lượt xe đua, tới lần ghé, hai quy tắc chọn mẫu và kỳ vọng của lợi tức sau lần ghé.

Câu nối dự kiến tại L05-2-01 rất quan trọng. Nên giữ việc nhắc sai số \(2{,}18\) và chuyển ngay sang các phần thưởng đã quan sát.

Kết quả cần phát biểu đúng theo Mệnh đề 05.4:

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s),
\]

với xác suất có lần ghé thứ \(k\) dương.

Không được bỏ điều kiện có lần ghé hoặc ngầm coi mọi lợi tức trong cùng một lượt là độc lập.

### Bước 5 — Ý tưởng và một cập nhật tính tay

**L05-2-07–L05-2-10 — Đạt ở mức thiết kế.**

Ví dụ cập nhật tại Mát là lựa chọn tốt:

\[
\frac74+\frac12\left(-\frac12-\frac74\right)=\frac58.
\]

Trình tự từ cập nhật cụ thể đến quy tắc tổng quát, rồi trở lại trường hợp riêng \(\alpha_n=1/n\), phù hợp với yêu cầu tổng quát–riêng.

Cần giữ rõ hai lựa chọn độc lập:

- Chọn lợi tức nào làm mẫu.
- Chọn bước học nào để cập nhật.

**Lưu ý liên kết L05-1-08 → L05-2-07.** Hai trang tình cờ cùng có số \(\tfrac74\), nhưng số này đo hai đại lượng khác nhau.

- L05-1-08 là thưởng trung bình của bốn chuyển bắt đầu ở Mát.
- L05-2-07 là lợi tức sau lần ghé Mát đầu tiên của lượt 1.

Đây là một nguy cơ nhầm rất đáng xử lý. Giữ màu phần thưởng ở trang đầu và dùng nhãn “Lợi tức lượt 1” ở trang sau. Sự bằng nhau về số không biểu thị một đẳng thức tổng quát.

### Bước 6 — Listing rồi chạy tay hiện dần

**L05-2-11 → L05-2-12 → L05-2-13 — Đạt về thiết kế.**

Listing dự kiến tách các thủ tục có tên và hai trang chạy tay nằm ngay sau nó.

Khi dựng, kiểm tra đặc biệt sự tương ứng giữa hai pha:

- Tính lợi tức theo chiều ngược.
- Duyệt trạng thái theo chiều xuôi để chọn lần ghé đầu tiên.

Nếu sinh viên duyệt ngược và đánh dấu trạng thái ngay lần đầu gặp trong chiều duyệt ngược, họ sẽ chọn lần ghé cuối theo thời gian thực.

Lượt 2 có tự chuyển là dữ liệu tốt để kiểm tra trực quan lỗi này.

### Bước 7 — Cài đặt

**L05-2-14 — Đạt về thiết kế.**

Trang cài đặt nằm đúng sau hai lượt chạy tay. Các lưu ý cần khớp Nhận xét 05.10, đặc biệt là phân biệt trạng thái kết thúc với điểm cắt lượt.

Không cần đưa mã lập trình lên mặt trang.

### Bước 8 — Đánh giá thuật toán chính

**L05-2-15–L05-2-18 — Đạt về thiết kế, cần giữ đủ phạm vi bảo đảm.**

Đối với Monte Carlo lần ghé đầu tiên dùng trung bình mẫu, Định lý 05.12 yêu cầu:

- Các lượt độc lập, cùng phân phối trạng thái đầu.
- Mỗi lượt kết thúc với xác suất \(1\).
- Trạng thái đang xét có xác suất được ghé dương.
- Chính sách cố định, trạng thái Markov, thưởng bị chặn và \(\gamma<1\).

Cần gắn kết quả không chệch và phương sai \(\sigma^2(s)/n\) với trung bình của \(n\) mẫu lần ghé đầu tiên.

Không chuyển nguyên kết quả đó sang mọi lần ghé hoặc bước học hằng.

Phần chi phí cần phân biệt thời điểm cập nhật sau khi lượt kết thúc với số phép tính để xử lý cả lượt.

### Bước 9 — Các cải tiến

#### TD(0) — L05-3-01–L05-3-16

**Đạt về trình tự vòng rút gọn.**

- L05-3-01 nêu giới hạn có số của Monte Carlo. Lượt 1 phải chờ bốn chuyển.
- L05-3-02 có cập nhật đầu tiên bằng tay.
- L05-3-03–L05-3-06 giải thích mục tiêu và sai số.
- L05-3-07 tô dòng thay đổi.
- L05-3-08–L05-3-09 chạy tay trên cùng hai lượt.
- L05-3-10 nêu lưu ý cài đặt.
- L05-3-11–L05-3-14 đánh giá riêng.
- L05-3-15–L05-3-16 có câu hỏi và bài tập.

**Điểm cần sửa về diễn đạt — L05-3-01.** Cụm “không có lợi tức nào” dưới chính sách \(\pi_1\) nên viết thành:

> Không có lượt kết thúc để lấy mẫu Monte Carlo.

Với \(\gamma<1\), lợi tức chiết khấu vô hạn vẫn có thể tồn tại. Giới hạn ở đây thuộc về cách thu mẫu của thuật toán Monte Carlo đang học.

Khi nêu hội tụ tại L05-3-13, cần giữ điều kiện mọi trạng thái được cập nhật vô hạn lần với xác suất \(1\) và điều kiện Robbins–Monro theo từng trạng thái:

\[
\sum_n\alpha_n(s)=\infty,
\qquad
\sum_n\alpha_n(s)^2<\infty.
\]

Phần đánh giá phương sai phải phân biệt mục tiêu TD lý tưởng dùng \(v_\pi\) với mục tiêu TD thực tế đọc bảng đang học.

#### Cập nhật theo lô — L05-4-01–L05-4-15

**Đạt về trình tự vòng rút gọn.**

Con số \(1{,}36\) ở L05-4-01 dẫn tới ý tưởng hợp lý về việc giữ bảng cố định trong một lượt quét.

L05-4-02 có cập nhật tính tay. L05-4-04 tô dòng đổi. L05-4-05–L05-4-06 chạy tay riêng với hai loại mục tiêu. L05-4-07–L05-4-11 đánh giá và đối chiếu nghiệm.

Không cần đòi thêm trang cài đặt độc lập cho vòng rút gọn này.

Các điều kiện bước học phải được phân biệt theo Mệnh đề 05.26 và 05.27.

- Monte Carlo theo lô có điều kiện \(0<\alpha n(s)<2\).
- TD theo lô có điều kiện đủ \(0<\alpha n(s)\le1\) trong kết quả dùng tính co với \(\gamma<1\).

**Điểm trừ Mạch dẫn dắt cần kiểm khi dựng — L05-4-08.** Trang phải quay lại đúng nghiệm và hình mô hình đếm của L05-1-08. Nếu chỉ đưa hệ phương trình mới, sinh viên sẽ bỏ lỡ lý do đã phải học mốc đếm ở mạch mở đầu.

### Bước 10 — Câu hỏi và bài tập

**Đạt về vị trí dự kiến.**

- Mạch 1 có câu hỏi L05-1-07, lời giải ở L05-1-08.
- Mạch 2 có câu hỏi L05-2-19 và bài tập L05-2-20.
- Mạch 3 có câu hỏi L05-3-15 và bài tập L05-3-16.
- Mạch 4 có câu hỏi L05-4-12 và bài tổng hợp L05-4-13–L05-4-15.

Cần xác nhận khi dựng rằng L05-4-13 là trang đề bài hoàn chỉnh, giữ nhãn “Bài tập:” và nguồn bài tập tương ứng. L05-4-14–L05-4-15 cần có nhãn “Lời giải:” trên mặt trang.

Bài tập tổng hợp được đặt đúng cuối mạch nội dung cuối, trước mạch Tổng kết. Chưa có đủ nội dung chi tiết để kiểm chứng nhãn và mật độ của ba trang này.

### Kết luận kiểm tra trình tự

**Không phát hiện đảo thứ tự lớn trong cấu trúc NT-RL-14 đã cung cấp.** Một bài toán được duy trì qua một thuật toán chính và hai cải tiến.

Điểm trừ về Mạch dẫn dắt chủ yếu xuất phát từ việc vai trò của mốc đếm chưa rõ, một vài tên xuất hiện sớm và mối nối giữa các trang chưa giúp sinh viên tự nhận ra hướng học trực tiếp từ lợi tức.

---

## 5. Kiểm tra số liệu và các ranh giới kiến thức

### 5.1. Mô hình đếm — L05-1-07, L05-1-08

Tôi tính lại từ hai quỹ đạo trong storyboard.

Ở Mát có bốn chuyển, với các phần thưởng \(2,2,1,2\):

\[
\hat p(\mathrm N\mid\mathrm M)=\frac34,
\qquad
\hat r(\mathrm M)=\frac74.
\]

Ở Nóng có ba chuyển, với các phần thưởng \(1,-10,-10\):

\[
\hat p(\mathrm M\mid\mathrm N)=\frac13,
\qquad
\hat r(\mathrm N)=-\frac{19}{3}.
\]

Giải hệ cho:

\[
\hat V=\left(-\frac{10}{13};-\frac{84}{13}\right).
\]

Sai số tuyệt đối tại Mát là:

\[
\left|-\frac{10}{13}-\frac{24}{17}\right|
=\frac{482}{221}\approx2{,}18.
\]

Sai số tại Nóng xấp xỉ \(1{,}52\).

**Các số trong storyboard khớp ghi chú.** Phép tính đầy đủ ở đây dùng để kiểm tra nội dung, không đề nghị đưa tất cả lên trang L05-1-08.

### 5.2. Monte Carlo và TD(0) trên cùng hai lượt

**L05-2-07, L05-2-12–13, L05-3-08–09, L05-4-01.**

Tính ngược lợi tức cho lượt 1 được:

\[
\left(\frac74;-\frac12;-3;-10\right).
\]

Lượt 2 cho:

\[
\left(-\frac12;-3;-10\right).
\]

Monte Carlo lần ghé đầu tiên dùng trung bình mẫu cho \((\tfrac58;-\tfrac{21}4)\).

Tôi cũng tính lại TD(0) với \(\alpha=\gamma=\tfrac12\), bảng ban đầu bằng không.

- Chạy lượt 1 rồi lượt 2 cho \((\tfrac{93}{128};-\tfrac{117}{16})\).
- Chạy lượt 2 rồi lượt 1 cho \((\tfrac{91}{128};-\tfrac{381}{64})\).

Hai giá trị tại Nóng cách nhau \(\tfrac{87}{64}\approx1{,}36\). Con số mở đầu mạch cập nhật theo lô là đúng.

### 5.3. Không khẳng định TD tốt hơn Monte Carlo

**L05-3-14, L05-4-08–L05-4-10, L05-5-03–L05-5-04.**

Cần giữ ba kết luận riêng biệt.

- Trên hai lượt xe đua, TD(0) trực tuyến với bước học đang xét gần giá trị đúng hơn Monte Carlo lần ghé đầu ở Mát, xa hơn ở Nóng.
- Trên cùng hai lượt, **nghiệm TD theo lô xa giá trị đúng hơn nghiệm Monte Carlo lần ghé đầu theo lô ở cả hai trạng thái**. Sai số lần lượt là \(2{,}18\) và \(1{,}52\), so với \(0{,}79\) và \(0{,}31\).
- Trong ví dụ A–B, dưới giả thiết Markov, TD theo lô khai thác được nhiều mẫu tại B nên được kỳ vọng có sai số nhỏ hơn khi đánh giá A.

L05-4-10 chỉ cần một hình kết quả với giá trị tại A bằng \(0\) và \(\tfrac34\), kèm điều kiện Markov. Không triển khai thêm một ví dụ tính tay đầy đủ.

Ví dụ A–B dùng \(\gamma=1\) và lượt kết thúc sau nhiều nhất hai chuyển. Cần đánh dấu phạm vi riêng này để tránh áp dụng trực tiếp kết quả tính co với \(\gamma<1\).

### 5.4. Ranh giới với Bài 02–04

**L05-1-02, L05-1-05, L05-1-08.**

Nên giữ mức nhắc lại như hiện tại đối với giá trị, lợi tức và Bellman, sau khi sửa câu dễ gây hiểu nhầm tại L05-1-02.

Tính co và đánh giá chính sách lặp chỉ cần được gợi lại ở nơi thực sự sử dụng. Chẳng hạn, khi chứng minh hội tụ TD hoặc nghiệm theo lô, dẫn lại kết quả co đã học.

Không cần dành trang mở đầu để định nghĩa hay chứng minh lại các nội dung này.

---

## 6. Kiểm tra yêu cầu trình bày chung

### Những điểm đã đáp ứng

- **L05-1-01:** Bìa không có luận điểm, tên bài ngắn và đủ nghĩa.
- **L05-1-03:** Có năm mục tiêu, mỗi mục tiêu một dòng, đúng ngoại lệ về số mục.
- **L05-1-04:** Có năm mạch và sơ đồ neo. Danh sách đánh số và nhãn mạch đã được duyệt.
- **L05-1-06–08:** Một ví dụ chung, một chính sách và một hệ số chiết khấu.
- **L05-1-07–08:** Có câu hỏi cụ thể, lời giải được đặt ngay trang kế.
- **L05-1-10:** Đúng một hộp câu hỏi trung tâm.
- **Toàn mạch:** Không thấy mã trang, mã dàn ý hay huy hiệu số nội bộ trong phần chữ dự kiến lên mặt trang.
- **Thời lượng:** Các khoảng thời gian cộng lại đúng 12 phút.

### Những điểm cần kiểm khi dựng

**L05-1-02, L05-1-05, L05-1-07 — Mật độ.** Ba trang đang gần trần 40 âm tiết theo số đếm dự kiến. Các câu đề xuất cần thay phần chữ cũ. Không cộng toàn bộ lời giải thích của báo cáo vào mặt trang.

**L05-1-04, L05-1-06, L05-1-08, L05-1-09 — Nhãn hình.** Khi bổ sung chú thích, tính đủ những nhãn dài hơn năm âm tiết. Nếu hình và chữ trùng nội dung, bỏ phần trùng trước khi thay đổi kích thước.

**L05-1-02, L05-1-05 — Giả thiết.** Làm rõ động lực cố định và quan sát đủ trạng thái. Điều kiện kết thúc lượt dành cho Monte Carlo được nêu tại mạch 2. Không biến nó thành điều kiện bắt buộc của mọi phương pháp trong bài.

**L05-1-05–08 — Khung khái niệm.** Bài toán dự đoán phi mô hình và mô hình đếm đã có định nghĩa ở mức đặc tả, ví dụ và kết quả. Phi ví dụ vi phạm đúng một thuộc tính còn chưa rõ trên mặt trang. Hai trường hợp đề xuất ở mục 3.4 và 3.7 tận dụng lại xe đua.

**L05-2-00, L05-3-00, L05-4-00, L05-5-00 — Dòng khóa.** Không có mặt trang chi tiết để chấm. Khi dựng, dòng khóa cần nói về kiến thức thu được. Chẳng hạn, với mạch 2 có thể dùng các cụm “Lợi tức sau lần ghé · Trung bình mẫu · Điều kiện hội tụ”. Không thêm câu dẫn vào tiêu đề mạch.

Mạch 1 không có trang tiêu đề mạch riêng theo thiết kế được cung cấp. Không trừ điểm vì thiếu dòng khóa ở bìa.

---

## 7. Phương án dựng lại mạch mở đầu trong 12 phút

Đề xuất giữ nguyên thứ tự và số trang. Thay đổi chủ yếu nằm ở cách sinh viên nhìn thấy dữ liệu được sử dụng.

1. **L05-1-01–L05-1-03, 2 phút.** Nhắc lại hai cách biểu diễn giá trị và làm nổi bật phần lợi tức vẫn tính được khi thiếu mô hình.
2. **L05-1-04, 1 phút.** Giới thiệu ba hành động học khác nhau trên cùng dữ liệu.
3. **L05-1-05, 1,5 phút.** Đặc tả đầu vào, đầu ra và giới hạn của phép quét cũ.
4. **L05-1-06, 1,5 phút.** Che xác suất môi trường, giữ chính sách và giá trị đối chiếu ở hai vị trí riêng.
5. **L05-1-07, 1,5 phút.** Cho sinh viên đếm các chuyển bắt đầu ở Mát, gồm cả tự chuyển.
6. **L05-1-08, 2 phút.** Gom bốn chuyển, đưa số vào một hàng Bellman, hiện nghiệm và giải thích chiều sai số.
7. **L05-1-09, 1,5 phút.** Phân biệt cách dùng kết quả cuối ván với cách dùng giá trị nơi đến và nêu phạm vi giả thiết.
8. **L05-1-10, 1 phút.** Đặt câu hỏi tìm cách ước lượng trực tiếp từ các lượt.

Điểm nối sang L05-2-01 sẽ tự nhiên hơn nếu sinh viên vừa thấy \(p\) bị che nhưng chuỗi phần thưởng vẫn còn nguyên. Khi đó, hình tính ngược lợi tức ở đầu mạch 2 là câu trả lời trực quan đầu tiên cho vấn đề trung tâm.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Tôi không trừ điểm vì thiếu lời giải ở L05-1-10, thiếu tiêu đề mạch riêng cho mạch 1, thiếu dẫn nguồn trên mặt trang L05-1-09, hay vì các thuật toán mới được giới thiệu ở mức định hướng trong phần mở đầu.

## 9. Bảng điểm mạch 1

Điểm dưới đây dành cho storyboard hiện tại, trước khi áp dụng các đề xuất. Các vòng thuật toán ở mạch sau chỉ được dùng để kiểm tra tính liên tục của thiết kế.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Sinh viên hiểu vì sao cần ước lượng khi thiếu \(p\), nhưng phải tự phân biệt học trực tiếp với dựng mô hình ở L05-1-05 và L05-1-08. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8 — Kể được cách đếm và mục đích của nó, nhưng L05-1-02 và L05-1-08 chưa giúp tự giải thích đầy đủ vì sao có thể học từ lượt. |
| Mạch dẫn dắt | 8 | Mốc 8 — Trình tự lớn đúng NT-RL-14, còn thiếu lý do rõ ràng để chuyển từ mốc đếm sang học trực tiếp ở L05-1-08–10. |
| Trực quan hóa | 8 | Mốc 8 — Hình xe đua, hai lượt và sơ đồ neo mang ý chính, nhưng quá trình đưa số đếm vào hệ Bellman ở L05-1-08 chưa được vẽ đủ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8 — Ví dụ và số liệu đúng, song L05-1-08 thiếu dòng thay số nối từng tần suất và phần thưởng với phương trình tại Mát. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8 — Mức nhắc lại lý thuyết phù hợp, còn thiếu trực giác giải thích chiều sai số của nghiệm mô hình đếm tại L05-1-08. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8 — Đã có Bellman và lợi tức làm nền, nhưng L05-1-02 chưa làm nổi bật tính chất cho phép chuyển từ kỳ vọng theo mô hình sang đại lượng tính được từ dữ liệu. |
