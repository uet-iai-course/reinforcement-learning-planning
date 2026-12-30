# Nhận xét của Codex: storyboard mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-11, L05-4-12, L05-4-13, L05-4-15, L05-1-08, L05-4-08, L05-4-09, L05-4-10, L05-1-07, L05-4-14).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Cập nhật theo lô", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 05 — Mạch 4. Cập nhật theo lô

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến của 16 trang trong `storyboard-mach.md`. Tôi chưa dùng lời giải thích của người viết storyboard hay ghi chú bài giảng để lấp những chỗ thiếu.*

### 1.1. Ý đồ của phần này

Em có hai lượt xe đua đã ghi lại. Khi học bằng TD(0), chỉ cần đổi thứ tự hai lượt thì giá trị ước lượng tại Nóng đã lệch nhau 1,36, dù dữ liệu vẫn như cũ.

Phần này dạy em cách dùng lại cùng một tập dữ liệu mà kết quả không phụ thuộc thứ tự xử lý, rồi tìm hiểu vì sao mục tiêu Monte Carlo và mục tiêu TD dẫn tới những nghiệm khác nhau, cũng như phải chọn bước học thế nào để bảng hội tụ.

**Điều em còn thiếu:** Vì sao cần quét lại nhiều lần khi chỉ có ít dữ liệu, và việc quét lại có cung cấp thêm thông tin về giá trị thật hay không, **không rút ra được từ trang chiếu** L05-4-00–L05-4-02.

### 1.2. Các phương pháp và thuật toán

#### TD(0) trực tuyến — L05-4-01–L05-4-02

**Ý tưởng.** Sau mỗi chuyển, sửa ngay giá trị của trạng thái vừa rời.

Em hiểu cách chạy như sau:

1. Đọc một chuyển của lượt xe đua.
2. Lấy phần thưởng và giá trị đang có của trạng thái kế tiếp để lập mục tiêu.
3. So mục tiêu với dự báo hiện tại rồi sửa bảng.
4. Dùng bảng vừa sửa để xử lý chuyển tiếp theo.

Cách này cho phép học ngay khi có một chuyển. Tuy nhiên, những mẫu xử lý trước có thể thay đổi mục tiêu của những mẫu xử lý sau.

Em thấy rõ hậu quả qua hai hàng của hình ở L05-4-01. Nhưng bước học và bảng khởi tạo dùng để tạo ra hai hàng đó **không rút ra được từ trang chiếu** L05-4-01.

#### Cập nhật theo lô — L05-4-02–L05-4-04

**Ý tưởng.** Giữ nguyên bảng trong suốt một lần đọc toàn bộ dữ liệu, cộng dồn các sai lệch rồi mới sửa bảng một lần.

Em sẽ làm như sau:

1. Khởi tạo bảng giá trị bằng không.
2. Chuẩn bị một bảng riêng để cộng dồn sai lệch của từng trạng thái.
3. Đọc từng mẫu, tính mục tiêu và lấy phần chênh lệch so với dự báo đầu lượt quét.
4. Cộng phần chênh lệch vào ô của trạng thái vừa rời.
5. Sau khi đọc hết dữ liệu, nhân các tổng với bước học và sửa đồng thời mọi ô giá trị.
6. Kiểm tra mức thay đổi lớn nhất. Nếu còn lớn và chưa hết số lượt quét cho phép thì làm lại từ đầu với bảng mới.

Em hiểu vì sao cách này bỏ được sự phụ thuộc thứ tự. Mỗi mẫu đóng góp một số cố định trong lượt quét. Đổi thứ tự cộng các số ấy vẫn cho cùng một tổng.

Em chưa hiểu đầy đủ vì sao lặp việc này sẽ tiến tới một nghiệm và vì sao phải giảm bước học khi số mẫu tăng. Phần giải thích bằng lời **không rút ra được từ trang chiếu** L05-4-03–L05-4-04.

#### Cập nhật theo lô với mục tiêu TD — L05-4-04–L05-4-05, L05-4-08

**Ý tưởng.** Mỗi chuyển đóng góp một dự báo gồm phần thưởng vừa nhận và giá trị chiết khấu của nơi xe đi tới.

Em gom bốn chuyển rời Mát và ba chuyển rời Nóng. Em tính sai lệch của từng chuyển bằng bảng đầu lượt quét, cộng riêng cho mỗi trạng thái rồi sửa hai ô cùng lúc.

Ở lượt quét tiếp theo, em vẫn dùng bảy chuyển cũ nhưng tính lại các mục tiêu bằng bảng mới. Vì vậy, mục tiêu có thể thay đổi dù dữ liệu không đổi.

Khi các sai lệch ở mỗi trạng thái cộng lại bằng không, bảng giá trị thỏa phương trình của mô hình đếm.

Tuy nhiên:

- Cách đi từ một chuyển cụ thể đến các phân số trong hàng thứ hai **không rút ra được từ trang chiếu** L05-4-05 nếu chỉ đọc bảng chạy tay.
- Vì sao có thể gọi nghiệm đó là “ước lượng tương đương chắc chắn” và nó tương đương với cách tính nào trước đây **không rút ra được từ trang chiếu** L05-4-08 một cách đầy đủ.

#### Cập nhật theo lô với mục tiêu Monte Carlo lần ghé đầu — L05-4-04, L05-4-06–L05-4-07

**Ý tưởng.** Dùng lợi tức đã quan sát sau lần ghé đầu của mỗi trạng thái trong từng lượt làm mục tiêu cố định.

Em thực hiện như sau:

1. Trong mỗi lượt, đánh dấu lần đầu xe ở Mát và lần đầu xe ở Nóng.
2. Lấy lợi tức từ các lần ghé ấy. Hai lượt cho tổng cộng bốn mẫu.
3. So từng lợi tức với dự báo hiện tại của trạng thái tương ứng.
4. Cộng sai lệch, sửa bảng rồi quét lại bốn mẫu đó.

Khác với mục tiêu TD, các lợi tức đã có sẵn và giữ nguyên qua các lượt quét. Em thấy bảng cuối cùng tiến tới trung bình mẫu.

Nhưng L05-4-03 nói mọi mục tiêu đều đọc cùng một bảng, trong khi L05-4-07 nói mục tiêu Monte Carlo không đọc bảng. **Không rút ra được từ trang chiếu** L05-4-03 và L05-4-07 một cách nhất quán rằng phần nào của phép cập nhật thực sự cần đọc bảng.

#### Monte Carlo mọi lần ghé — L05-4-09

**Ý tưởng.** Em đoán rằng phương pháp này lấy lợi tức ở cả những lần ghé lặp lại trong cùng một lượt.

Em có thể hình dung việc giữ lại cả ba vị trí viền mảnh trong hình L05-4-06 rồi tính trung bình riêng cho Mát và Nóng.

Tuy nhiên, lợi tức của ba vị trí ấy và đường tính đến hai giá trị −1,188 và −6,833 **không rút ra được từ trang chiếu** L05-4-06 và L05-4-09.

#### Dựng mô hình đếm rồi giải hệ — L05-4-08, L05-4-14–L05-4-15

**Ý tưởng.** Dùng tần suất quan sát được và thưởng trung bình để lập một mô hình rồi tính giá trị của mô hình ấy.

Em đếm số lần rời mỗi trạng thái, đếm các nơi xe đi tới, tính thưởng trung bình rồi lập hai phương trình liên hệ giá trị Mát và Nóng. Giải hai phương trình cho em nghiệm TD theo lô.

Em hiểu rằng đây là một con đường khác để tìm nghiệm. Tuy nhiên, vì sao thuật toán quét mẫu có thể cho cùng kết quả mà không cần dựng và lưu mô hình **không rút ra được từ trang chiếu** L05-4-04 và L05-4-08 bằng một lời giải thích trực quan.

### 1.3. Các công thức chính

#### Quy tắc cập nhật theo lô — L05-4-03

\[
V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s),\qquad
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)].
\]

Em hiểu:

- \(V_k(s)\) là dự báo đầu lượt quét cho trạng thái đang xét.
- \(Y_i\) là kết quả mà mẫu thứ \(i\) đề nghị dùng làm mục tiêu.
- \(Y_i-V_k(s)\) cho biết mẫu đó muốn tăng hay giảm dự báo, và bao nhiêu.
- \(\Delta_k(s)\) gom tất cả các đề nghị của những mẫu cùng rời trạng thái ấy.
- \(\alpha\) quyết định giữ lại bao nhiêu phần của tổng sai lệch để sửa bảng.
- \(V_{k+1}(s)\) là dự báo dùng cho lượt quét tiếp theo.

Ở Mát, bốn mẫu đóng góp tổng cộng 7. Từ bảng không, lấy một phần tám của tổng đó thì được \(7/8\).

Đây là công thức em kể lại được rõ nhất.

#### Mục tiêu và điều kiện dừng — L05-4-04

\[
Y=r+\gamma V(s')\quad\text{hoặc}\quad Y=g.
\]

Với TD, em dùng thưởng vừa nhận cộng phần giá trị còn lại ở nơi đến, đã giảm theo hệ số chiết khấu. Nếu nơi đến là trạng thái kết thúc thì phần còn lại bằng không. Với Monte Carlo, em dùng lợi tức đã ghi.

\[
\max_s\alpha|\Delta(s)|\leq\eta
\quad\text{hoặc}\quad k=K.
\]

Em đoán rằng thuật toán dừng khi ô thay đổi nhiều nhất cũng đã thay đổi đủ ít, hoặc khi đã quét đủ số lần được phép.

Tên, vai trò và các giá trị hợp lệ của \(\eta,K\) **không rút ra được từ trang chiếu** L05-4-04 ngoài việc suy đoán từ dòng kiểm dừng.

#### Bảng chạy tay — L05-4-05–L05-4-06

Em theo được lượt quét đầu của TD. Bốn mẫu Mát cho tổng 7, ba mẫu Nóng cho tổng −19. Nhân với bước học rồi cộng vào bảng không cho bảng mới.

Đến lượt quét thứ hai, em biết phải đọc bảng vừa thu được. Nhưng tại sao ba chuyển cùng cho sai lệch \(-1/16\), còn chuyển kia cho \(9/16\), **không rút ra được từ trang chiếu** L05-4-05 nếu không tự làm lại phép tính trung gian.

Với Monte Carlo, em thấy hai lợi tức ở mỗi trạng thái giữ nguyên, nên ở lượt quét thứ hai phải trừ hai lần giá trị đang có. Bước học và bảng khởi tạo của lần chạy này phải nhớ từ trang trước.

#### Nghiệm Monte Carlo — L05-4-07

\[
V_k(s)-\bar g(s)
=(1-\alpha n(s))^k\bigl(V_0(s)-\bar g(s)\bigr).
\]

Em hiểu vế trái là khoảng lệch giữa dự báo hiện tại và trung bình mẫu. Vế phải lấy khoảng lệch ban đầu rồi nhân nhiều lần với cùng một hệ số.

Có hai mẫu ở mỗi trạng thái, nên với bước học một phần tám, sau mỗi lượt quét em còn lại ba phần tư khoảng lệch cũ.

Vì sao tổng sai lệch trong thuật toán lại tạo ra đúng hệ số \(1-\alpha n(s)\) **không rút ra được từ trang chiếu** L05-4-07.

#### Nghiệm TD — L05-4-08

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)],
\qquad
\hat TV=\hat r+\gamma\hat pV.
\]

Em nhận ra ở Mát:

- 7 là tổng thưởng của bốn chuyển.
- \(7/4\) là thưởng trung bình.
- Một phần tư và ba phần tư là tần suất ở lại Mát và sang Nóng.
- Giá trị các nơi đến được lấy trung bình theo những tần suất ấy rồi chiết khấu.
- Trừ dự báo hiện tại cho biết mô hình đếm muốn sửa dự báo bao nhiêu.
- Nhân với số mẫu thì thu được tổng sai lệch của thuật toán.

Khi tổng sai lệch bằng không, dự báo bằng mục tiêu trung bình của mô hình đếm.

Ý nghĩa đầy đủ của \(\hat T\), điều kiện để suy ra phương trình ở mọi trạng thái và phương trình tại Nóng dẫn tới nghiệm được công bố **không rút ra được từ trang chiếu** L05-4-08.

#### Sai số và hai cách so sánh — L05-4-09–L05-4-10

Em đọc được rằng trên hai lượt xe đua, Monte Carlo lần ghé đầu có sai số nhỏ nhất ở cả hai trạng thái.

Ở ví dụ A–B, Monte Carlo chỉ dùng một lượt có A, còn TD tận dụng cả tám lần quan sát B để ước lượng A.

Nhưng giá trị chuẩn dùng để tính bốn cột số của L05-4-09 và lý do có thể kỳ vọng TD chính xác hơn tại A **không rút ra được từ trang chiếu** L05-4-09–L05-4-10 một cách đầy đủ.

#### Điều kiện hội tụ — L05-4-11–L05-4-12

Em thấy phải xét tích của bước học và số mẫu ở từng trạng thái.

- Với Monte Carlo, tích này nằm giữa 0 và 2.
- Với TD và hệ số chiết khấu nhỏ hơn 1, trang đưa ra điều kiện đủ là tích dương và không vượt quá 1.

\[
c=\max_s[1-\alpha n(s)(1-\gamma)].
\]

Em đoán rằng \(c\) cho biết khoảng cách giữa hai bảng có thể còn lại nhiều nhất bao nhiêu sau một lượt quét.

Vì sao lấy giá trị lớn nhất, vì sao được \(13/16\), và tại sao hai kết quả ở lượt quét 1 và 50 đủ cho thấy dao động đổi dấu **không rút ra được từ trang chiếu** L05-4-11–L05-4-12.

#### Hệ phương trình của bài tập — L05-4-13–L05-4-15

Em hiểu rằng ở Mát, sáu chuyển cho thưởng trung bình \(11/6\). Hai chuyển ở lại Mát và bốn chuyển sang Nóng, nên sau khi chiết khấu, các hệ số tương ứng là \(1/6\) và \(1/3\).

Ở Nóng, năm chuyển cho thưởng trung bình \(-28/5\). Một chuyển về Mát, một chuyển ở lại Nóng, còn ba chuyển kết thúc. Vì thế chỉ có hai giá trị tiếp nối với hệ số \(1/10\).

Em có thể giải hệ rồi đối chiếu với bảng Monte Carlo. Tuy nhiên, mốc giá trị thật để tự kiểm tra sai số và yêu cầu giải thích chiều sai lệch của mô hình đếm **không rút ra được từ trang chiếu** L05-4-13–L05-4-15.

---

## 2. Nhận định chung sau khi đối chiếu nguồn

**Mạch có một ý tưởng sư phạm tốt nhưng chưa khai thác hết sức mạnh của chính ví dụ xe đua.** Đoạn mở từ hai thứ tự đến một lượt quét chung rất thuyết phục. Đoạn từ chạy tay đến nghiệm và hội tụ còn đòi hỏi sinh viên tự dựng lại nhiều phép tính.

Điểm quan trọng nhất mà sinh viên nên mang theo sau mạch là phân biệt được ba việc:

1. **Thứ tự xử lý mẫu** quyết định kết quả của TD trực tuyến trên tập dữ liệu hữu hạn.
2. **Loại mục tiêu** quyết định nghiệm của cập nhật theo lô.
3. **Bước học** quyết định việc lặp có tiến tới nghiệm ấy hay không.

Còn một phân biệt quan trọng xuyên suốt cả ba việc: quét lại nhiều lần giúp giải bài toán trên dữ liệu đã có, nhưng không làm các tần suất quan sát được trở thành xác suất thật.

Hiện L05-4-01–L05-4-06 làm tốt việc thứ nhất. L05-4-07–L05-4-10 mới trình bày được phần lớn việc thứ hai. L05-4-11–L05-4-12 cho kết quả của việc thứ ba nhưng thiếu cơ chế trực quan.

### Những điểm nên giữ

- **L05-4-00:** Bốn cụm khóa đều hướng tới kiến thức thu được. Đúng vai trò trang tiêu đề mạch, không cần dòng dẫn.
- **L05-4-01:** Con số 1,36 tạo nhu cầu cải tiến rất tự nhiên.
- **L05-4-02–L05-4-03:** Cùng phép tính \(7\to7/8\) xuất hiện trên hình và trong công thức tổng quát.
- **L05-4-05–L05-4-06:** Dùng chung nền hai lượt, thay lớp chọn mẫu và giữ cùng khuôn bảng là một quyết định trực quan tốt.
- **L05-4-09:** So sánh cả ba nghiệm, tránh đánh đồng Monte Carlo lần ghé đầu với Monte Carlo mọi lần ghé.
- **L05-4-13–L05-4-15:** Bài tập tổng hợp dùng lại chính xe đua và có lời giải hiện dần, đúng vị trí cuối mạch nội dung cuối.

---

## 3. Kiểm trình tự NT-RL-14 cho toàn Bài 05

Tôi đối chiếu `storyboard-chung.md`, đặc biệt các mục 1.3–1.10 và bản đồ mạch, với `ghi-chu.md`. Các mạch khác chỉ có thông tin ở mức bản đồ và mô tả chung trong bộ tệp được cung cấp, nên phần kiểm dưới đây phân biệt giữa trình tự đã được thiết kế và nội dung mặt trang đã được xác minh.

### Bước 1. Bài toán — đạt về bố cục

**L05-1-01–L05-1-05, L05-1-10.**

Bìa không có câu luận điểm. Có tiên quyết, năm mục tiêu, nội dung và bài toán dự đoán phi mô hình với một chính sách cố định.

Bản đồ mạch đã nối từ việc đánh giá chính sách ở Bài 04 cần đọc \(p\) sang việc chỉ có các lượt quan sát được.

Khi dựng L05-1-05, cần bảo đảm giới hạn ấy thực sự xuất hiện trên mặt trang bằng một câu đủ nghĩa, chẳng hạn:

> Đánh giá chính sách bằng quy hoạch động cần biết hàm động lực tại mọi trạng thái. Dữ liệu hiện có chỉ gồm các lượt sinh theo chính sách cố định.

L05-1-10 chỉ có hộp “Câu hỏi:” là đúng ngoại lệ NT11.

### Bước 2. Ví dụ chung — đạt

**L05-1-06–L05-1-08.**

Xe đua, chính sách chọn đều, hai lượt và mốc mô hình đếm tạo được một ví dụ xuyên suốt. Ghi chú §1.1 xác nhận \(\gamma=1/2\).

Mốc mô hình đếm xuất hiện sớm có ích cho L05-4-08. Sinh viên có cơ hội nhận ra nghiệm TD theo lô chính là nghiệm từng gặp khi giải hệ.

### Bước 3. Ứng dụng thực tế có nguồn — đạt về vị trí

**L05-1-09.**

Ghi chú §1.3 có nguồn phù hợp. Đặc biệt, mạng giá trị AlphaGo minh họa trực tiếp việc đánh giá một chính sách cố định từ kết quả cuối ván, theo Sutton và Barto (2018), §16.6, tr. 445–446.

Cần giữ phân biệt trong nguồn giữa chính sách cố định của ví dụ này và chính sách thay đổi khi học ở TD-Gammon hoặc AlphaGo Zero. Chưa đủ dữ liệu mặt trang để kết luận cách diễn đạt cuối cùng đã đạt.

### Bước 4. Tính chất của bài toán — đạt

**L05-2-01–L05-2-06.**

Đặt tính chất lợi tức sau lần ghé có kỳ vọng bằng giá trị trạng thái trước thuật toán Monte Carlo là đúng trình tự. Các khái niệm đã học về \(v_\pi\) và Bellman chỉ cần nhắc lại.

### Bước 5. Ý tưởng và một cập nhật tính tay — đạt, có một điểm cần chỉnh

**L05-2-07–L05-2-10, L05-3-02–L05-3-06, L05-4-02–L05-4-03.**

Cả ba phương pháp đều có phép cập nhật cụ thể. Quan hệ tổng quát–riêng giữa bước học và \(\alpha_n=1/n\) đã được dự kiến ở L05-2-08–L05-2-09.

**Điểm trừ — Mạch dẫn dắt, L05-4-02–L05-4-03.** Ví dụ và phi ví dụ của cập nhật theo lô xuất hiện trước định nghĩa được đặt tên chính thức. Có thể giữ nguyên thứ tự hai trang bằng cách đưa định nghĩa bằng lời lên đầu L05-4-02, rồi dùng L05-4-03 để chính xác hóa bằng công thức.

### Bước 6. Listing và chạy tay ngay sau đó — đạt

**L05-2-11–L05-2-13, L05-3-07–L05-3-09, L05-4-04–L05-4-06.**

Ba listing đều có trang chạy tay ngay sau. Thuật toán chính có hàm con mang tên. Hai cải tiến có dòng thay đổi được tô và dùng cùng các lượt xe đua.

Riêng phần tô dòng và mức chi tiết chạy tay của mạch 4 cần chỉnh ở mục 4 dưới đây.

### Bước 7. Cài đặt — đạt yêu cầu vòng đủ

**L05-2-14, L05-3-10, L05-4-04.**

Monte Carlo có trang cài đặt riêng. TD(0) cũng có. Cập nhật theo lô là cải tiến vòng rút gọn nên tôi không trừ điểm vì thiếu trang cài đặt riêng.

Ở L05-4-04 vẫn cần làm rõ cách bảo toàn bảng đầu lượt quét bằng chính listing.

### Bước 8. Đánh giá — đạt về vị trí, chưa đủ về cách giải thích

**L05-2-15–L05-2-18, L05-3-11–L05-3-14, L05-4-07–L05-4-11.**

Monte Carlo có hội tụ, phương sai và chi phí. TD có phần riêng về độ chệch, phương sai, hội tụ và so sánh. Cấu trúc này đúng yêu cầu.

**Điểm trừ — Mạch dẫn dắt, L05-4-08–L05-4-11.** Mạch chuyển từ phương trình nghiệm sang so sánh, sang ví dụ có \(\gamma=1\), rồi trở lại định lý co đòi \(\gamma<1\), nhưng chưa báo rõ sự thay đổi phạm vi áp dụng.

Nên giữ thứ tự hiện tại và dùng câu mở L05-4-11 để đưa sinh viên trở lại xe đua cùng điều kiện chiết khấu.

### Bước 9. Cải tiến — đạt

**L05-3-01, L05-4-01.**

Hai cải tiến đều có giới hạn định lượng của phương pháp trước:

- Monte Carlo phải chờ hết bốn chuyển của lượt đầu.
- TD(0) cho hai giá trị tại Nóng lệch nhau 1,36 khi đảo thứ tự lượt.

L05-3-01 cần dùng cách nói chính xác theo ghi chú §2.3 đối với chính sách \(\pi_1\): Monte Carlo không thu được mẫu lợi tức hoàn chỉnh từ lượt kết thúc. Tránh khiến sinh viên hiểu rằng lợi tức chiết khấu của quá trình vô hạn không tồn tại.

### Bước 10. Câu hỏi và bài tập — đạt

**L05-1-07, L05-2-19–L05-2-20, L05-3-15–L05-3-16, L05-4-12–L05-4-15.**

Mỗi mạch nội dung có câu hỏi. Mạch 4 có bài tập tổng hợp và hai trang “Lời giải:” ở cuối, đúng vị trí.

**Điểm trừ — Mạch dẫn dắt, L05-4-13–L05-4-15.** Đề bài trên mặt trang đã bỏ yêu cầu giải thích độ lệch của bài tập 05.6(c), trong khi lời giải lại đưa ra các tần suất để trả lời chính yêu cầu ấy. Cần khôi phục động từ “giải thích” ở đề.

### Kết luận kiểm trình tự

Bài được tổ chức đúng theo một bài toán, một thuật toán chính và hai vòng cải tiến. Không có căn cứ để yêu cầu TD(0) hay cập nhật theo lô đi lại toàn bộ vòng của Monte Carlo.

Bản đồ ghi **72 trang, 120 phút, 5 mạch**. Mạch 4 có 16 trang và tổng thời lượng các phần cộng đúng 27 phút. Mọi đề xuất dưới đây giữ nguyên số trang.

---

## 4. Những sửa đổi ưu tiên cho mạch 4

### 4.1. Làm rõ vì sao cần quét lại dữ liệu

**L05-4-00–L05-4-02 — Ý đồ của mạch, Hiểu trực quan thuật toán**

L05-4-01 cho thấy rất rõ vấn đề thứ tự. Nhưng nhu cầu dùng lại tập lượt nhỏ mới xuất hiện trong phần giải thích dành cho người viết storyboard.

Sinh viên có thể hiểu rằng cập nhật theo lô chỉ nhằm tránh việc đảo hai lượt cho kết quả khác nhau.

**Đề xuất sửa L05-4-01.** Thay phần chữ hiện tại bằng ba câu ngắn, giữ hình hai hàng.

> Chỉ có hai lượt xe đua để học.
> TD(0) sửa bảng sau mỗi chuyển.
> Đảo thứ tự hai lượt làm giá trị Nóng lệch 1,36.

Trong hình, ghi rõ hai ô Mát, Nóng thay cho việc chỉ đặt một cặp số. Dùng khung chung ghi \(\alpha=1/2\), \(V_0=(0,0)\). Nối hai ô Nóng bằng một dấu ngoặc đứng mang nhãn `1,36`.

**Đề xuất sửa L05-4-00.** Giữ bốn cụm khóa, rút gọn và làm chính xác cụm cuối:

- Mọi mẫu dùng chung bảng đầu lượt quét.
- Nghiệm Monte Carlo là trung bình mẫu.
- Nghiệm TD là giá trị của mô hình đếm.
- Điều kiện đủ phụ thuộc số mẫu từng trạng thái.

Cụm cuối hiện dùng từ “phải”, dễ khiến sinh viên hiểu miền bước học đủ của TD là miền cần thiết.

### 4.2. Biến hình hai thứ tự thành một minh họa thực sự về cơ chế

**L05-4-02 — Mạch dẫn dắt, Trực quan hóa, Hiểu trực quan thuật toán**

Hình hiện tại thêm một hàng theo lô vào hai hàng trực tuyến. Sinh viên nhìn thấy kết quả, nhưng vẫn phải tự tưởng tượng bảng nào đang được đọc và bảng nào đang được ghi.

Ngoài ra, hai hàng trực tuyến dùng bước học \(1/2\), còn hàng theo lô dùng \(1/8\). Nếu không ghi rõ, sinh viên có thể quy việc mất phụ thuộc thứ tự cho sự thay đổi bước học.

**Đề xuất đặt định nghĩa trước hình:**

> **Định nghĩa.** Cập nhật theo lô (batch updating) giữ nguyên bảng khi quét tập mẫu cố định, rồi ghi mọi ô cùng lúc.

**Hình đề xuất, hiện dần trên nền hai hàng cũ:**

- Bên trái là một bảng hai ô Mát và Nóng đều bằng 0, ghi “Bảng đầu lượt quét”.
- Ở giữa là hai dải lượt xe đua. Bốn mũi tên rời Mát cùng dẫn đến một ô cộng dồn riêng.
- Ô cộng dồn hiện lần lượt `2`, `2`, `1`, `2`, sau đó hiện tổng `7`.
- Bên phải là bảng mới. Chỉ sau khi đủ bốn đóng góp mới hiện phép nhân với \(1/8\) và giá trị \(7/8\).
- Hai thứ tự đọc mẫu được biểu diễn bằng hai đường đi cùng dẫn tới ô tổng 7.

Phi ví dụ đặt ngay dưới hình:

> TD trực tuyến đọc ô Nóng vừa được sửa trong cùng lượt.

Giữ điều kiện dữ liệu cố định, chỉ làm nổi bật thuộc tính bị vi phạm là đọc bảng đã thay đổi trong lượt quét.

Đây cũng là cách đáp ứng trình tự định nghĩa → ví dụ → phi ví dụ mà không cần thêm trang.

### 4.3. Sửa mâu thuẫn quan trọng nhất về mục tiêu

**L05-4-03, L05-4-07 — Hiểu trực quan thuật toán, Liên kết ví dụ–toán**

L05-4-03 hiện ghi:

> Mọi mục tiêu trong lượt quét đọc cùng một bảng.

Câu này sai với mục tiêu Monte Carlo. Mục tiêu Monte Carlo là lợi tức đã quan sát. Thành phần luôn cần bảng đầu lượt quét là dự báo bị trừ đi khi tính sai lệch.

Đây là lỗi đáng sửa trước tiên vì nó làm mờ chính sự khác biệt giữa hai nghiệm.

**Đề xuất giữ nguyên hai công thức hiển thị**, sửa chú giải thành:

> (1) Tổng sai lệch · (2) Mục tiêu của mẫu · (3) Dự báo đầu lượt quét

Thay câu trực quan bằng:

> **Trực quan.** Mỗi mẫu so mục tiêu với cùng một bảng dự báo.

Ở L05-4-07, dùng câu nối:

> Lợi tức Monte Carlo giữ nguyên qua mọi lượt quét.

Như vậy sinh viên có thể tự phát biểu điểm chung và điểm khác nhau của hai phương pháp.

### 4.4. Tô đúng phần thay đổi trong thuật toán

**L05-4-04 — Từ lý thuyết đến thuật toán**

Storyboard dự kiến tô dòng 2–3 và toàn bộ `CỘNG-GIA-SỐ`. Trong khi đó, dòng 4 mới thể hiện quyết định quan trọng nhất của phương pháp: ghi đồng thời sau khi đã xử lý toàn bộ mẫu.

Tô cả hàm con cũng khiến hai công thức mục tiêu đã học trông giống kiến thức mới.

**Đề xuất:**

- Tô dòng khởi tạo lại \(\Delta\) ở đầu mỗi lượt quét.
- Tô dòng cộng dồn sai lệch trong hàm con.
- Tô dòng 4 ghi đồng thời sau vòng duyệt mẫu.
- Giữ hai dòng tính mục tiêu TD và Monte Carlo ở màu thông thường.

Trong chữ ký hoặc chú thích của listing, bổ sung ý nghĩa tham số:

- \(\eta\) là ngưỡng thay đổi cho phép.
- \(K\) là số lượt quét tối đa.
- Loại mục tiêu được chọn trước khi bắt đầu quét.

Cần chỉ rõ mẫu Monte Carlo đã được lọc theo lần ghé đầu và chỉ lấy từ lượt kết thúc thật. Có thể thực hiện ngay trong phần đầu vào.

Một điểm trực quan đáng tận dụng là đặt hai cột listing cạnh nhau theo luồng dữ liệu. Cột cộng dồn chỉ đi vào \(\Delta\). Cột chính mới có quyền ghi \(V\).

### 4.5. Cho sinh viên nhìn thấy một sai lệch được tạo ra

**L05-4-05–L05-4-06 — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán**

Đây là chỗ có lợi ích sư phạm lớn nhất nếu sửa hình.

Hàng thứ hai của L05-4-05 bắt đầu bằng một loạt phân số khó nhận ra nguồn gốc. Trong khi đó, ghi chú Ví dụ 05.14 đã có đủ phép tính trung gian.

**Hình đề xuất cho L05-4-05:**

Giữ nguyên hai dải lượt và bảng kết quả. Khi chuyển sang lượt quét thứ hai, hiện một lớp chú giải trên đúng chuyển Mát sang Nóng, thưởng 2.

- Ô Nóng đầu lượt quét mang giá trị \(-19/8\).
- Mũi tên từ ô Nóng tới mục tiêu cho thấy phần tiếp nối đã chiết khấu.
- Ô Mát đầu lượt quét mang giá trị \(7/8\).
- Hiện phép tính dưới hai ô:

\[
\underbrace{2+\tfrac12(-\tfrac{19}{8})}_{13/16}
-\tfrac78=-\tfrac1{16}.
\]

Sau đó mới tô ba chuyển cùng loại và hiện thừa số 3 trong bảng.

Có thể dùng cùng lớp hình cho chuyển Mát về Mát:

\[
1+\tfrac12\cdot\tfrac78-\tfrac78=\tfrac9{16}.
\]

Sinh viên lúc này đã có đường tính toàn bộ ô \(\Delta(\mathrm M)\). Hai công thức thay cho phần diễn giải dài và vẫn nằm trong trần hai công thức hiển thị.

**L05-4-06:** Giữ đúng vị trí của bảy chuyển trên nền hình. Bốn lần ghé đầu có lợi tức được tô nền. Ba lần ghé sau giữ viền mảnh và ghi nhỏ các lợi tức \(-3,-10,-3\) ngay cạnh vị trí tương ứng.

Lợi ích là sinh viên có thể quay lại hình để hiểu hàng Monte Carlo mọi lần ghé ở L05-4-09.

Cần nhắc ngay trên L05-4-06 rằng bảng khởi tạo và bước học giống lần chạy TD. Có thể thay câu mở bằng:

> Từ cùng bảng không và bước học \(1/8\), Monte Carlo dùng bốn lợi tức lần ghé đầu.

### 4.6. Cho thấy bảng đang tiến tới đâu

**L05-4-06–L05-4-08 — Mạch dẫn dắt, Trực quan hóa, Cân bằng trực giác–chứng minh**

L05-4-06 kết ở hai số 0,92 và 0,27. Đến L05-4-08, nghiệm TD tại Mát lại âm. Đây là một diễn biến rất đáng khai thác.

Sinh viên dễ tưởng rằng sau hai lượt quét, TD đã đi đúng hướng hơn vì giá trị Mát lớn hơn.

**Đề xuất hình trên L05-4-06 hoặc L05-4-08**, thay cho câu chỉ so sánh hai giá trị sau hai lượt quét:

- Trục ngang là số lượt quét, đánh dấu 0, 1, 2, 5 và 10.
- Trục đứng là giá trị Mát.
- Đường TD đi qua \(0\), \(0{,}875\), \(0{,}922\), \(0{,}100\), \(-0{,}597\), tiến về \(-0{,}769\).
- Đường Monte Carlo đi từ 0 qua \(0{,}156\), \(0{,}273\) rồi tiến về \(0{,}625\).
- Hai đường ngang nét đứt ghi rõ hai nghiệm tương ứng.
- Đánh dấu hai lượt quét đầu bằng chính màu ô trong bảng chạy tay.

Các số được tính lại bằng quy tắc của Thuật toán 05.25, với cùng hai lượt và \(\alpha=1/8\).

Hình cho thấy ngay rằng giá trị sau hai lượt quét chưa đủ để đánh giá nghiệm. Nó tạo nhu cầu tự nhiên cho hai trang tiếp theo.

### 4.7. Bổ sung một dòng sinh ra nghiệm Monte Carlo

**L05-4-07 — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán**

Trang hiện chuyển thẳng từ “mục tiêu không đọc bảng” sang công thức lũy thừa.

Dòng trung gian quan trọng nhất trong chứng minh Mệnh đề 05.26 nên được đưa lên trang:

\[
\Delta_k(s)=n(s)\bigl[\bar g(s)-V_k(s)\bigr].
\]

Công thức thứ hai có thể giữ dạng truy hồi một lượt quét:

\[
V_{k+1}(s)-\bar g(s)
=[1-\alpha n(s)][V_k(s)-\bar g(s)].
\]

Phần chữ:

> **Mệnh đề.** Nếu \(0<\alpha n(s)<2\), khoảng cách tới trung bình mẫu giảm sau mỗi lượt quét.
> Với hai mẫu và \(\alpha=1/8\), khoảng cách còn \(3/4\).

Dùng một đoạn thẳng với ba điểm là dự báo cũ, dự báo mới và trung bình mẫu để biểu diễn trực quan phần khoảng cách bị xóa.

Giữ nghiệm số trong một nhãn kết quả của hình hoặc đưa vào biểu thức hiển thị hiện có.

Sửa đổi này còn giải quyết vấn đề mật độ. Mặt trang hiện có sáu biểu thức KaTeX nội dòng trong phần chữ, vượt giới hạn bốn, dù dòng “Số đếm” ghi ba.

### 4.8. Nối nghiệm TD với mốc mô hình đếm ở đầu bài

**L05-4-08 — Ý đồ của mạch, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán**

Đây là trang có giá trị lý thuyết lớn nhất của mạch. Sinh viên nên nhận ra một kết quả thú vị: chỉ cần quét dữ liệu, thuật toán TD theo lô vẫn có thể tìm được nghiệm từng thu được khi dựng mô hình và giải hệ.

Hiện trang có phép biến đổi đúng nhưng thiếu lời giải thích cho tên mới và thiếu giả thiết về số mẫu.

**Đề xuất thay phần chữ bằng:**

> **Giả thiết:** Mỗi trạng thái có ít nhất một mẫu rời nó.
> **Mệnh đề.** Khi mọi gia số bằng 0, bảng thỏa phương trình của mô hình đếm.

Giữ phép biến đổi gia số tại Mát. Trong phần công thức tổng quát, gắn chú giải trực tiếp vào từng thành phần:

- \(n(s)\) là số chuyển rời trạng thái đang xét.
- \(\hat r\) là thưởng trung bình.
- \(\hat p\) là tần suất chuyển.
- \(\hat T\) thực hiện phép cập nhật Bellman bằng mô hình đếm.

Nên dùng một dòng định nghĩa ngắn ở phần kết:

> Ước lượng tương đương chắc chắn (certainty-equivalence estimate) coi mô hình đếm là đúng.

Đặt nghiệm số cạnh mô hình đếm đã xuất hiện ở L05-1-08 bằng cách tái sử dụng hình thu gọn của mốc ấy. Hình chỉ cần hai hàng:

- Mát có bốn chuyển, thưởng trung bình \(7/4\), tần suất \(1/4\) và \(3/4\).
- Nóng có ba chuyển, thưởng trung bình \(-19/3\), tần suất về Mát \(1/3\) và kết thúc \(2/3\).

Nếu cần giảm mật độ, chuyển phần nhắc số mẫu và tên \(\hat T\) vào chú giải của hình, đồng thời rút dòng biến đổi đầu tiên. Không cần thêm một trang giải hệ.

### 4.9. Biến bảng so sánh thành lời giải thích về sai số

**L05-4-09 — Liên kết ví dụ–toán, Ý đồ của mạch**

Bảng hiện có hai cột sai số nhưng thiếu giá trị chuẩn tại chỗ.

**Đề xuất thêm một hàng mốc** vào chính bảng hiện có, đặt trên ba hàng nghiệm:

> Giá trị đúng của chính sách chọn đều — Mát \(1{,}412\), Nóng \(-4{,}941\).

Đổi tên hai cột cuối thành “Sai số tuyệt đối tại Mát” và “Sai số tuyệt đối tại Nóng” nếu bố cục cho phép. Có thể dùng một tiêu đề chung “Sai số tuyệt đối” trên hai cột con.

Tô ô sai số nhỏ nhất của từng cột. Giữ cả ba hàng nghiệm.

Thay câu mở và câu kết chung chung bằng hai câu:

> Trên hai lượt này, Monte Carlo lần ghé đầu gần \(v_\pi\) nhất ở cả hai trạng thái.
> Mô hình đếm cho tần suất Mát sang Nóng là \(3/4\), trong khi xác suất thật là \(1/4\).

Giữ phi ví dụ về ước lượng tương đương chắc chắn. Nên hiện phép thế đầy đủ thay cho con số \(-9/64\) đứng riêng:

\[
\tfrac74+\tfrac12
\left(\tfrac14\cdot\tfrac58-\tfrac34\cdot\tfrac{21}4\right)
=-\tfrac9{64}\ne\tfrac58.
\]

Trang “So sánh …” có trần 80 âm tiết, nên có thể bố trí lại trong cùng một trang.

### 4.10. Làm rõ điều gì đảo chiều trong ví dụ A–B

**L05-4-10 — Ý đồ của mạch, Cân bằng trực giác–chứng minh**

Tên trang “Trường hợp ngược lại” có thể khiến người đọc hiểu rằng ví dụ đã chứng minh sai số thực tế của TD nhỏ hơn Monte Carlo. Dữ liệu chỉ cho hai ước lượng và một lập luận có điều kiện về khả năng dùng chung thông tin.

Cần nêu thêm quan hệ quyết định:

\[
v(\mathrm A)=v(\mathrm B).
\]

Quan hệ này cần A luôn sang B với thưởng 0, quá trình Markov và \(\gamma=1\).

**Hình đề xuất:**

- Bên trái là tám dải lượt như storyboard hiện có. Dải đầu ghi rõ cả hai phần thưởng bằng 0.
- Một ngoặc gom tám lần ghé B, trong đó sáu lần thưởng 1.
- Chỉ lần ghé A duy nhất dẫn tới kết quả Monte Carlo bằng 0.
- Một mũi tên từ cụm tám lần ghé B trở về A dẫn tới kết quả TD bằng \(3/4\).

Câu kết:

> Nếu quá trình là Markov và A luôn sang B với thưởng 0, TD tận dụng tám mẫu ở B để ước lượng A.

Có thể đổi tiêu đề thành **“Khi TD tận dụng được nhiều mẫu hơn”**.

Đây vẫn là một hình kết quả của ví dụ phụ theo TB25. Không cần bổ sung chạy tay hay thêm bảng tính cho A–B.

### 4.11. Giải thích nguồn gốc điều kiện bước học

**L05-4-11 — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán**

Hai điều kiện trong bảng là đúng theo Mệnh đề 05.26 và 05.27. Tuy nhiên, trang mới cho sinh viên biết phải chọn bước học bao nhiêu.

Cần cho thấy vì sao số mẫu lại tham gia vào điều kiện.

Thay câu nối bằng:

> Trở lại xe đua, mỗi mẫu cùng rời một trạng thái đều góp phần sửa ô đó.

Bên dưới bảng, dùng công thức:

\[
V_{k+1}(s)=
[1-\alpha n(s)]V_k(s)
+\alpha n(s)(\hat TV_k)(s).
\]

Sinh viên có thể nhận ra khi \(0<\alpha n(s)\le1\), ô mới là trung bình có trọng số của dự báo cũ và kết quả cập nhật Bellman trên mô hình đếm.

Công thức thứ hai nên cho đường tính hệ số co:

\[
c=\max\left\{
1-\tfrac48\cdot\tfrac12,\
1-\tfrac38\cdot\tfrac12
\right\}=\tfrac{13}{16}.
\]

Có thể giữ biểu thức tổng quát cùng dòng với công thức trên bằng `aligned`, nếu kiểm tra chiều rộng cho phép.

Dùng câu kết:

> **Bảo đảm:** Lượt quét TD co khi các điều kiện trên cùng đúng.

Cần giữ rõ chữ **điều kiện đủ**. Với hai lượt này, \(\alpha>1/4\) chỉ có nghĩa là bảo đảm đang dùng không còn áp dụng. Kết luận phân kỳ cần thêm bằng chứng.

### 4.12. Vẽ hiện tượng dao động trong chính lời giải trắc nghiệm

**L05-4-12 — Trực quan hóa, Cân bằng trực giác–chứng minh**

Từ hai bảng tại lượt quét 1 và 50, sinh viên thấy hai giá trị rất xa nhau. Hai điểm ấy chưa cho thấy quá trình đổi dấu liên tiếp quanh nghiệm.

**Đề xuất thay công thức lời giải bằng đồ thị hiện dần.**

Trục ngang là lượt quét. Trục đứng là giá trị Mát. Đường ngang nét đứt đặt tại nghiệm \(-10/13\).

Năm điểm đầu của đường với \(\alpha=1/2\) lần lượt là:

\[
3{,}50;\quad -6{,}25;\quad
5{,}28;\quad -7{,}30;\quad 6{,}27.
\]

Đặt một chú thích cuối hình cho biết sau 50 lượt quét, giá trị Mát đã xuống khoảng \(-188{,}4\). Không cần dùng chung một thang đứng cho điểm thứ 50 và năm điểm đầu.

Sau khi sinh viên chọn đáp án, hiện đồ thị và dòng:

> **Lời giải:** D. Giá trị Mát đổi phía quanh nghiệm với biên độ tăng.

Trong câu hỏi, thêm bối cảnh “trên hai lượt xe đua” và “từ bảng không”. Khi đó lời giải chỉ kết luận về trường hợp đang xét.

Các phương án nên viết thành những mệnh đề có chủ thể rõ ràng hoặc nối ngữ pháp trực tiếp với câu hỏi. Chẳng hạn:

> **Câu hỏi:** Trên hai lượt xe đua, dãy bảng TD theo lô với \(\alpha=1/2\) có tính chất nào?

### 4.13. Khép bài tập bằng một kết luận có ý nghĩa

**L05-4-13–L05-4-15 — Mạch dẫn dắt, Liên kết ví dụ–toán, Ý đồ của mạch**

Ở L05-4-13, khôi phục ý (c) của Bài tập 05.6:

> So hai nghiệm với \(v_\pi\) và giải thích độ lệch của mô hình đếm.

Có thể bỏ câu “Thêm lượt 3 vào hai lượt” vì tiêu đề và bảng đã thể hiện điều này, dành dung lượng cho yêu cầu giải thích.

Ở L05-4-14, làm nổi bật các số đếm mới do lượt 3 đóng góp. Tô hai chuyển rời Mát và hai chuyển rời Nóng của lượt 3 ngay từ trang đề, rồi dùng cùng cách đánh dấu khi hiện bảng đếm.

Ở L05-4-15, thay dòng cuối liệt kê tần suất bằng một kết luận có quan hệ nhân quả:

> Mô hình đếm cho xe sang Nóng và vào Quá nhiệt quá thường xuyên, nên đánh giá thấp cả hai trạng thái.

Các cặp tần suất quan sát và xác suất thật có thể đặt vào hình hai mũi tên nhỏ cạnh bảng sai số.

Đây là cơ hội kết thúc mạch bằng kiến thức sinh viên vừa tự kiểm chứng: thêm một lượt có thể thay đổi nghiệm mẫu, nhưng việc quét lại dữ liệu không tự sửa được tần suất quan sát lệch.

---

## 5. Kiểm tra tính đúng và các giả thiết

### 5.1. Kết quả tính lại

Tôi đã tính độc lập từ các dãy chuyển của ba lượt, dùng phân số chính xác cho các phép cập nhật và giải hệ.

Các kết quả sau khớp storyboard:

- **L05-4-01:** Hai bảng TD trực tuyến và độ lệch \(87/64\approx1{,}36\) tại Nóng.
- **L05-4-03–L05-4-05:** Cả hai gia số và cả hai bảng sau hai lượt quét TD.
- **L05-4-06–L05-4-07:** Hai lượt quét Monte Carlo, hệ số \(3/4\) và nghiệm \((5/8,-21/4)\).
- **L05-4-08–L05-4-09:** Nghiệm TD, nghiệm Monte Carlo mọi lần ghé, sáu sai số và phép thế \(-9/64\).
- **L05-4-11–L05-4-12:** Hệ số co \(13/16\) và bảng sau 50 lượt quét với bước học \(1/2\).
- **L05-4-14–L05-4-15:** Các lợi tức, số mẫu, thưởng trung bình, hệ phương trình và nghiệm của bài tập ba lượt.

**Có một sai khác về làm tròn cần sửa.**

**L05-4-15 — Liên kết ví dụ–toán.** Sai số tuyệt đối của TD tại Nóng là

\[
\left|-\frac{269}{43}+\frac{84}{17}\right|
=\frac{961}{731}
\approx1{,}31463748.
\]

Làm tròn trực tiếp đến hai chữ số thập phân được **1,31**, trong khi storyboard ghi **1,32**. Ghi chú Bài tập 05.6 ghi 1,315 ở ba chữ số thập phân. Có khả năng storyboard đã làm tròn lần thứ hai từ số trung gian ấy.

Ba sai số còn lại ở L05-4-15 đều đúng khi làm tròn đến hai chữ số.

### 5.2. Giữ đúng phạm vi của từng bảo đảm

**L05-4-04, L05-4-07–L05-4-11 — Cân bằng trực giác–chứng minh**

Cần giữ tách biệt các giả thiết sau khi dựng trang:

- **Monte Carlo trực tuyến:** Định lý 05.12 cần các lượt kết thúc với xác suất 1, độc lập và cùng phân phối trạng thái đầu, xác suất ghé trạng thái đang xét dương, cùng các giả thiết MDP hữu hạn, chính sách cố định, thưởng bị chặn và chiết khấu trong phạm vi đã nêu.
- **TD(0) trực tuyến:** Định lý 05.23 cần dữ liệu theo chính sách, quá trình Markov, mọi trạng thái được cập nhật vô hạn lần và điều kiện Robbins–Monro theo từng trạng thái. Bước học hằng sử dụng khi chạy tay không tự động thỏa bảo đảm này.
- **Monte Carlo theo lô:** Mẫu lợi tức đã được xác định trên lượt hoàn chỉnh. Với tập mẫu cố định, điều kiện \(0<\alpha n(s)<2\) cho hội tụ tới trung bình mẫu.
- **TD theo lô:** Mọi trạng thái đang giải phải có mẫu rời nó. Với \(0\le\gamma<1\), điều kiện \(0<\alpha n(s)\le1\) là điều kiện đủ để phép quét co và hội tụ tới nghiệm của mô hình đếm.
- **A–B:** Trường hợp \(\gamma=1\) có cấu trúc kết thúc sau nhiều nhất hai bước. Không dùng trực tiếp hệ số co của L05-4-11 để giải thích ví dụ này.

Không cần đưa lại toàn bộ các giả thiết của mạch 2 và 3 lên mạch 4. Chỉ cần nêu rõ điều nào đang thay đổi và điều nào là điều kiện riêng của nghiệm theo lô.

### 5.3. Chi phí và liên hệ thực tế

**L05-4-08, L05-4-11 — Từ lý thuyết đến thuật toán**

Bản đồ mạch hứa có chi phí, nhưng storyboard để nội dung này hoàn toàn ở ghi chú diễn giả. Liên hệ Lunar Lander cũng chỉ xuất hiện ở đó.

Tôi không yêu cầu một trang đánh giá đầy đủ riêng cho cải tiến. Tuy vậy, nên có ít nhất một kết quả giúp sinh viên hiểu vì sao thực tế người ta có thể chọn quét mẫu thay cho dựng mô hình.

Có thể thay một câu ít thông tin ở L05-4-04 bằng:

> Mỗi lượt quét đọc mỗi mẫu một lần và không lưu mô hình chuyển.

Nếu đưa lên L05-4-11, có thể dùng một dòng ngắn về chi phí \(O(|\mathcal D|)\) mỗi lượt quét. Ghi chú §4.3 còn cho phép đối chiếu với chi phí giải hệ trực tiếp khoảng \(O(|\mathcal S|^3)\), nhưng không bắt buộc đưa cả hai độ phức tạp vào cùng trang.

Về liên hệ thực tế, L05-4-09 có thể dành một dòng ngắn liên hệ Tình huống 05.1, nếu còn đủ mật độ sau khi sửa:

> Trong Lunar Lander, các quan sát cùng ô có thể cho những tương lai khác nhau.

Đây là liên hệ đúng với giới hạn của mô hình đếm trên trạng thái không Markov. Không cần thêm một ví dụ tính tay.

---

## 6. Kiểm tra khung khái niệm, văn phong và mật độ

### 6.1. Khung giới thiệu khái niệm

**Cập nhật theo lô — L05-4-01–L05-4-07, tiêu chí Mạch dẫn dắt.**

Đã có nhu cầu, ví dụ, phi ví dụ và tính chất. Nên đưa định nghĩa bằng lời lên đầu L05-4-02, giữ công thức ở L05-4-03, sau đó cho sinh viên thấy cùng tập mẫu dẫn tới cùng kết quả khi đổi thứ tự. Liên hệ thực tế có thể gắn với việc xử lý lại các lượt đã ghi.

**Ước lượng tương đương chắc chắn — L05-4-08–L05-4-10, tiêu chí Liên kết ví dụ–toán.**

Đã có nghiệm ví dụ và phi ví dụ Monte Carlo không thỏa phương trình mô hình đếm. Cần cho tên gọi một nghĩa rõ ràng ngay lần xuất hiện đầu. Ví dụ A–B sau đó minh họa lý do việc tin vào cấu trúc Markov có thể hữu ích.

**Quan hệ tổng quát–riêng — L05-4-03–L05-4-07, tiêu chí Từ lý thuyết đến thuật toán.**

Cần nhấn mạnh đây là cùng một quy tắc cộng dồn với hai lựa chọn mục tiêu. Đồng thời phân biệt \(n(s)\), số mẫu trong tập cố định, với bộ đếm số lần cập nhật đã dùng trong Monte Carlo trực tuyến.

### 6.2. Mật độ và phần tử mới

- **L05-4-04 — Trực quan hóa:** Listing nằm trong giới hạn dòng của hai cột. Có thể sửa cách tô mà không làm tăng số dòng đáng kể.
- **L05-4-07 — Liên kết ví dụ–toán:** Có sáu biểu thức nội dòng trong phần chữ. Cần đưa điều kiện, hệ số và nghiệm vào tối đa hai khối hiển thị hoặc thay bằng cách trình bày ở mục 4.7.
- **L05-4-08 — Cân bằng trực giác–chứng minh:** Phép gom mẫu, ký hiệu \(\hat T\), điều kiện điểm bất động và tên ước lượng cùng xuất hiện. Nên dùng lại mô hình đếm đã biết, giới thiệu \(\hat T\) như cách viết gọn của phép Bellman trên mô hình ấy và coi toàn trang là một mệnh đề thống nhất.
- **L05-4-11 — Trực quan hóa:** Nếu bổ sung công thức giải thích tính co, cần rút câu mở và thay biểu thức hệ số hiện có. Không cộng dồn cả hai phiên bản.
- **L05-4-13–L05-4-15 — Mạch dẫn dắt:** Giữ trần 40 theo quyết định của điều phối viên cho cụm bài tập tổng hợp có lời giải trên mặt trang.

Các nhận xét mật độ trên dựa vào storyboard. Chưa có bản HTML hoàn chỉnh và số đo của toàn deck để xác nhận trung vị không vượt 35 hay toàn bộ nhãn hình đã được tính đủ.

### 6.3. Văn phong và ranh giới bài trước

L05-4-00 tuân thủ quy định trang tiêu đề mạch. Các mã trang và mã dàn ý nằm trong phần mô tả kỹ thuật, chưa thấy yêu cầu đưa chúng lên mặt trang.

Các cụm dưới đây nên viết thành câu đủ nghĩa:

- **L05-4-02:** Thay “Tương tự TD(0), nhưng bảng chỉ được ghi…” bằng định nghĩa có chủ thể đầy đủ.
- **L05-4-07:** Thay câu dẫn kết thúc bằng dấu hai chấm rời khỏi mệnh đề bằng câu khẳng định về lợi tức cố định.
- **L05-4-13:** Thay “Với \(\gamma=1/2\)” đứng riêng bằng câu giao nhiệm vụ hoàn chỉnh.
- **L05-4-14:** Thay chuỗi “Mẫu lần ghé đầu… nghiệm…” bằng “Trung bình các lợi tức lần ghé đầu cho nghiệm…” và đặt các mẫu vào phần tính hiển thị.

Các đề xuất đều sử dụng lại phương trình Bellman, tính co và đánh giá chính sách lặp như kiến thức đã học. Không cần định nghĩa lại các nội dung của Bài 02–04.

---

## 7. Thứ tự sửa đề nghị

Nếu cần sửa storyboard trước khi chuyển sang dựng trang chiếu, tôi ưu tiên theo thứ tự sau:

1. **L05-4-03, L05-4-08, L05-4-15:** Sửa phát biểu về mục tiêu Monte Carlo, bổ sung giả thiết có mẫu và chữa sai số 1,32 thành 1,31.
2. **L05-4-02, L05-4-04, L05-4-05:** Làm rõ bảng nào được đọc, bảng nào được ghi, và cho thấy một mẫu tạo ra một sai lệch cụ thể.
3. **L05-4-07–L05-4-08:** Thêm dòng biến đổi sinh ra nghiệm Monte Carlo và nối nghiệm TD về mốc mô hình đếm.
4. **L05-4-09–L05-4-10:** Bổ sung mốc giá trị thật, giải thích nguyên nhân sai số và giới hạn kết luận trong ví dụ A–B.
5. **L05-4-11–L05-4-12:** Giải thích điều kiện bước học bằng trọng số của hai dự báo và thay hai điểm dữ liệu rời bằng hình dao động.
6. **L05-4-13–L05-4-15:** Khôi phục yêu cầu giải thích độ lệch, dùng kết quả bài tập để khép lại ý nghĩa của việc quét dữ liệu cố định.

Toàn bộ phương án giữ nguyên 16 trang của mạch 4 và 72 trang của bài.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ có thể sửa bằng cách vi phạm luật cố định.

Tôi không trừ điểm vì trang tiêu đề mạch thiếu dòng dẫn, vì cập nhật theo lô không có trang cài đặt riêng, vì ví dụ A–B không có chạy tay đầy đủ, hay vì trang “Vấn đề trung tâm” không ghi câu trả lời.

## 9. Bảng điểm

Điểm dưới đây chấm **storyboard hiện tại**, trước khi thực hiện các đề xuất sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | 8 — L05-4-01 cho thấy nhu cầu bỏ phụ thuộc thứ tự, nhưng lý do quét lại dữ liệu và giới hạn của việc đó chưa hiện rõ trên trang. |
| Hiểu trực quan thuật toán | 7,5 | 7–8 — L05-4-02–06 cho phép kể lại cách quét, nhưng phát biểu về mục tiêu ở L05-4-03 gây nhầm lẫn và lượt quét thứ hai thiếu một phép tính trung gian. |
| Mạch dẫn dắt | 8 | 8 — Vòng cải tiến đúng cấu trúc, còn chỗ đảo thứ tự giới thiệu khái niệm ở L05-4-02–03 và chuyển phạm vi hội tụ đột ngột ở L05-4-10–11. |
| Trực quan hóa | 8 | 8 — Hình hai thứ tự và hai lớp chọn mẫu mang ý chính, nhưng quá trình tiến tới nghiệm và dao động ở L05-4-07–12 chưa được vẽ. |
| Liên kết ví dụ–toán | 7,5 | 7–8 — L05-4-03 và L05-4-08 nối số với công thức khá tốt, còn thiếu đường tính ở L05-4-05, mốc so sánh ở L05-4-09 và có sai khác làm tròn ở L05-4-15. |
| Cân bằng trực giác–chứng minh | 7,5 | 7–8 — L05-4-08 có phép biến đổi thuyết phục, nhưng L05-4-07 và L05-4-11 thiếu bước giải thích sinh ra hệ số hội tụ. |
| Từ lý thuyết đến thuật toán | 8 | 8 — Có thể nối tính chất không phụ thuộc thứ tự với việc cộng dồn, nhưng L05-4-04 chưa tô đúng thao tác quyết định và L05-4-11 chưa cho thấy vì sao số mẫu chi phối bước học. |
