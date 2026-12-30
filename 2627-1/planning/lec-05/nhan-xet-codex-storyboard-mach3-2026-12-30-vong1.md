# Nhận xét của Codex: storyboard mạch 3 "Sai phân thời gian TD", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-14, L05-3-15, L05-3-16, L05-3-12, L05-3-13, L05-1-02).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Sai phân thời gian TD", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 3 — Sai phân thời gian TD(0)

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến của `storyboard-mach.md`. Em chưa dùng ghi chú bài giảng để bổ sung những điều trang chiếu chưa nói.*

### 1.1. Ý đồ của mạch

Monte Carlo phải chờ hết lượt mới sửa được bảng giá trị. Nếu xe cứ chạy mãi thì phương pháp này không cập nhật được lần nào, dù chính sách vẫn có giá trị xác định. Mạch này tìm cách học ngay sau mỗi chuyển, rồi xem việc dùng một giá trị đang học để sửa một giá trị khác ảnh hưởng thế nào đến độ chính xác và khả năng hội tụ.

Em hiểu được ý đồ này từ `L05-3-01`, `L05-3-02` và `L05-3-14`. Tuy nhiên, chỉ đọc trang mở mạch `L05-3-00`, em biết những kết quả sắp học nhưng chưa nhận ra khả năng cập nhật ngay là lợi ích quan trọng nhất.

### 1.2. Các phương pháp và cách chúng chạy

#### Đánh giá chính sách tại chỗ của Bài 04 — `L05-3-02`

**Ý tưởng.** Xét tất cả những gì có thể xảy ra sau một hành động để sửa dự báo ở trạng thái hiện tại.

Em nhìn các nhánh đi ra từ Mát, xem phần thưởng và giá trị của từng nơi xe có thể tới, rồi dùng xác suất của các nhánh để tính một dự báo chung.

Phương pháp này cần biết xác suất của các nhánh. TD chỉ cần biết nhánh vừa thực sự xảy ra.

Cách tổ chức các lượt quét của thuật toán cũ **không rút ra được từ trang chiếu** `L05-3-02`. Đây là kiến thức được nhắc lại từ bài trước.

#### Monte Carlo lần ghé đầu tiên — `L05-3-01`, `L05-3-04`, `L05-3-14`

**Ý tưởng.** Chờ xem phần còn lại của lượt đem về bao nhiêu phần thưởng rồi dùng kết quả đó để sửa dự báo.

Em hiểu cách làm như sau.

1. Cho xe chạy theo chính sách đang xét.
2. Chờ đến khi lượt kết thúc.
3. Lấy lợi tức sau lần ghé đầu tiên của mỗi trạng thái.
4. Dùng lợi tức ấy làm mục tiêu để sửa bảng giá trị.

Lợi tức không cần đọc bảng đang học. Trang so sánh cho biết mục tiêu này không chệch, nên lấy nhiều mẫu giúp ước lượng giá trị thật.

So với phương pháp của Bài 04, Monte Carlo dùng những gì xe thực sự trải qua. Đổi lại, phải đợi tới cuối lượt.

Cách tính ngược lợi tức và cách nhận ra lần ghé đầu tiên **không rút ra được từ trang chiếu** của riêng mạch 3. Đây là phần em cần nhớ từ mạch 2.

#### TD(0) — `L05-3-02`–`L05-3-10`

**Ý tưởng.** Sau một chuyển, dùng phần thưởng vừa nhận và dự báo ở nơi vừa tới để sửa ngay dự báo ở nơi vừa rời đi.

Em có thể kể lại thuật toán như sau.

1. Đặt các giá trị dự báo và số lần cập nhật ban đầu bằng không.
2. Quan sát trạng thái hiện tại của xe.
3. Chọn hành động theo chính sách, quan sát phần thưởng và trạng thái kế tiếp.
4. Đọc dự báo hiện có ở trạng thái kế tiếp. Nếu xe đã Quá nhiệt thì phần này bằng không.
5. Cộng phần thưởng vừa nhận với phần giá trị tương lai đã được chiết khấu.
6. So kết quả đó với dự báo cũ tại trạng thái vừa rời đi.
7. Tăng bộ đếm của trạng thái vừa rời đi, rồi sửa dự báo một phần theo mức sai lệch.
8. Tiếp tục chạy cho đến khi lượt kết thúc hoặc đạt giới hạn số bước. Giữ nguyên bảng đã học khi bắt đầu lượt mới.

Điều em thấy rõ nhất là ở lượt 1. Xe vừa đi từ Nóng về Mát thì dự báo ở Nóng được sửa thành \(3/4\). Ngay ở chuyển kế tiếp, xe từ Mát sang Nóng và dùng chính \(3/4\) ấy để sửa dự báo ở Mát.

TD khác Monte Carlo ở hai điểm. Nó sửa bảng ngay sau mỗi chuyển và dùng dự báo ở nơi tới để thay phần tương lai chưa quan sát được.

Em hiểu sơ bộ vì sao cách này có thể tìm đúng giá trị. Khi lấy trung bình nhiều mục tiêu một bước, ta thu được kết quả liên quan đến phép đánh giá Bellman. Phép đánh giá đó có giá trị thật của chính sách làm điểm bất động.

Những chỗ em vẫn chưa tự giải thích được:

- `L05-3-02` — Vì sao mục tiêu bằng 2 mà giá trị mới của Mát chỉ bằng 1, ngay tại thời điểm hình này xuất hiện, **không rút ra được từ trang chiếu**. Phải chờ tới `L05-3-08` mới thấy rõ bước học và bảng ban đầu.
- `L05-3-07` — Vì sao thuật toán bỏ việc kiểm tra lần ghé đầu tiên và có thể dùng mọi chuyển để học **không rút ra được từ trang chiếu**.
- `L05-3-11`–`L05-3-13` — Vì sao các mục tiêu đang chệch vẫn có thể dẫn tới bảng đúng khi lặp lại cập nhật có nhiễu **không rút ra được từ trang chiếu** một cách đầy đủ.

#### Bootstrap — `L05-3-04`, `L05-3-05`

**Ý tưởng.** Dùng một dự báo đang học để tạo mục tiêu sửa một dự báo khác.

Khi xe từ Nóng về Mát, em đọc giá trị của Mát vừa học được. Khi xe từ Nóng vào Quá nhiệt, giá trị ở Quá nhiệt luôn bằng không nên không có dự báo nào đang học được dùng vào mục tiêu.

Em hiểu bootstrap là cách tạo mục tiêu bên trong TD, chứ không phải một thuật toán riêng phải chạy sau TD.

Trường hợp hệ số chiết khấu bằng không thì TD và Monte Carlo có quan hệ gì **không rút ra được từ trang chiếu** `L05-3-04`–`L05-3-05` bằng một kết luận tường minh.

### 1.3. Các công thức chính

#### Tách lợi tức thành phần đã biết và phần chưa biết — `L05-3-02`

\[
G_t=R_{t+1}+\gamma G_{t+1}.
\]

- \(G_t\) là lợi tức tính từ lúc xe đang ở trạng thái hiện tại.
- \(R_{t+1}\) là phần thưởng nhận được ngay sau chuyển.
- \(G_{t+1}\) là lợi tức của phần đường còn lại.
- \(\gamma\) giảm trọng số của phần thưởng ở tương lai.

Sau một chuyển, em biết phần thưởng đầu tiên nhưng chưa biết phần đường còn lại sẽ đem về bao nhiêu. TD dùng giá trị đang lưu ở nơi xe vừa tới để thay phần chưa biết ấy.

Đây là công thức giúp em hiểu trực tiếp vì sao có thể học trước khi lượt kết thúc.

#### Mục tiêu, sai số và cập nhật TD — `L05-3-03`, `L05-3-08`

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\delta_t=Y_t-V(S_t).
\]

\[
V(S_t)\leftarrow V(S_t)+\alpha\delta_t.
\]

- \(Y_t\) là dự báo mới tạo từ một chuyển.
- \(V(S_{t+1})\) là dự báo sẵn có ở nơi vừa tới.
- \(V(S_t)\) là dự báo cũ cần sửa.
- \(\delta_t\) cho biết mục tiêu cao hơn hay thấp hơn dự báo cũ bao nhiêu.
- \(\alpha\) quyết định lấy bao nhiêu phần của chênh lệch để sửa dự báo.

Ở chuyển Nóng về Mát, xe nhận 1, dự báo tại Mát là 1. Sau chiết khấu, mục tiêu bằng \(3/2\). Dự báo cũ ở Nóng bằng 0 nên sai số bằng \(3/2\). Bước học một nửa làm giá trị Nóng tăng lên \(3/4\).

Em chỉ hiểu rõ hai số \(1/2\) làm hai việc khác nhau sau khi ghép `L05-3-03` với `L05-3-08`. Riêng hình đầu tiên chưa thể hiện điều đó.

#### Quan hệ giữa sai số Monte Carlo và sai số TD — `L05-3-06`

\[
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Vế trái so kết quả của cả phần lượt còn lại với dự báo hiện tại. Vế phải cộng những lần dự báo sai sau từng chuyển, trong đó sai số càng xa thì trọng số càng nhỏ.

Với bảng cố định \((1;-5)\), sai số đầu tiên là \(-3/2\), nhưng tổng sau chiết khấu lại là \(3/4\). Như vậy, một bước có thể cho tín hiệu giảm dự báo trong khi cả lượt lại cho tín hiệu tăng.

Vì sao những giá trị dự báo ở giữa biến mất khi cộng, và vì sao phải giữ bảng cố định, **không rút ra được từ trang chiếu** `L05-3-06`.

#### Kỳ vọng và độ chệch của mục tiêu TD — `L05-3-11`

\[
\mathbb E_\pi[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s).
\]

Em hiểu vế phải là khoảng cách giữa kết quả đánh giá Bellman và dự báo hiện tại. Nó cho biết nếu quan sát nhiều lần từ cùng trạng thái thì dự báo trung bình cần được sửa theo hướng nào.

\[
\mathbb E_\pi[Y_t\mid s]-v_\pi(s)
=\gamma\sum_{s'}P_\pi(s'\mid s)
[V(s')-v_\pi(s')].
\]

Vế trái đo mục tiêu trung bình lệch khỏi giá trị thật bao nhiêu. Vế phải cho thấy sai số dự báo ở những nơi xe có thể tới ảnh hưởng ngược về nơi xe đang đứng.

Trên hình, hai mục tiêu có thể nhận là 1 và 2. Mục tiêu trung bình bằng \(3/2\), lớn hơn giá trị thật \(24/17\) một lượng \(3/34\).

Tuy nhiên, những xác suất cụ thể dùng để cân các sai số ở Mát và Nóng, cũng như cách chúng tạo ra \(3/34\), **không rút ra được từ trang chiếu** `L05-3-11`.

#### Phương sai của mục tiêu một bước lý tưởng — `L05-3-12`

\[
Y_t^*=R_{t+1}+\gamma v_\pi(S_{t+1}).
\]

Em nhận thấy mục tiêu này dùng giá trị thật ở trạng thái kế tiếp. Trong thuật toán vừa chạy, em chỉ có bảng dự báo đang học.

\[
\operatorname{Var}_\pi(Y_t^*\mid s)
=\operatorname{Var}_\pi(G_t\mid s)
-\gamma^2\mathbb E_\pi[
\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\mid s].
\]

Em hiểu phương sai của lợi tức bao gồm sự ngẫu nhiên của phần đường phía sau. Khi thay phần đó bằng giá trị thật, một phần phương sai được loại bỏ.

Ở Mát, phương sai giảm từ \(3{,}88\) xuống \(1{,}35\). Ở Nóng, phương sai giảm từ \(28{,}90\) xuống \(26{,}85\).

Vì sao có bình phương của hệ số chiết khấu, cách tính phần phương sai bị loại bỏ và vì sao mức giảm tương đối khác nhau nhiều giữa hai trạng thái **không rút ra được từ trang chiếu** `L05-3-12`.

#### Điều kiện bước học và hội tụ — `L05-3-07`, `L05-3-13`, `L05-3-14`

\[
\sum_{n\ge1}\alpha_n(s)=\infty,\qquad
\sum_{n\ge1}\alpha_n(s)^2<\infty.
\]

Em hiểu điều kiện đầu giúp bảng tiếp tục đi đủ xa để sửa sai. Điều kiện sau làm ảnh hưởng của nhiễu giảm dần. Mỗi trạng thái cần được cập nhật nhiều lần, dữ liệu phải sinh theo chính sách cần đánh giá.

Trong listing có hai cách chọn bước học, một cách dựa vào số lần cập nhật và một cách giữ nguyên bước học.

Cách chọn nào thỏa cả hai điều kiện, và tại sao bảng chạy tay dùng bước hằng lại chưa minh họa cho định lý hội tụ, **không rút ra được từ trang chiếu** `L05-3-13` một cách trực tiếp.

#### Phương sai khi bảng đang sai — `L05-3-15`

Sau khi hiện lời giải, em biết mục tiêu có thể nhận ba giá trị \(1,2,-8\) với các xác suất tương ứng và phương sai bằng \(16{,}5\).

Trước khi hiện lời giải, cách suy ra ba khả năng cùng xác suất của chúng từ dữ kiện trên trang **không rút ra được từ trang chiếu** `L05-3-15`. Em phải nhớ lại mô hình xe đua ở trang khác.

**Điều em nhớ được sau mạch:** TD cho phép học ngay vì dùng dự báo hiện có để thay phần tương lai chưa quan sát. Cái giá phải trả là dự báo sai có thể đi vào mục tiêu mới. Em đã chạy được thuật toán, nhưng vẫn cần người giảng giải thích vì sao quá trình đó cuối cùng có thể sửa đúng chính những dự báo đang sai.

---

## 2. Nhận xét tổng quát sau khi đối chiếu ghi chú

Mạch có một nền tảng tốt để dựng trang chiếu. Đặc biệt, việc dùng lại hai lượt xe đua, giữ cùng khuôn bảng và đặt chạy tay ngay sau listing giúp sinh viên theo được từng phép tính.

**Điểm yếu lớn nhất nằm ở khoảng cách giữa việc chạy được TD và việc hiểu vì sao TD hoạt động.** Phần đầu có hình và ví dụ cụ thể. Đến phần đánh giá, sinh viên phải tự nối ba kết quả toán học khá xa nhau.

1. Mục tiêu một bước có thể chệch.
2. Mục tiêu lý tưởng có phương sai không lớn hơn lợi tức.
3. Bảng đang học vẫn có thể hội tụ về giá trị thật.

Ba kết quả đều có căn cứ trong `ghi-chu.md`, §3.3–§3.4. Storyboard chưa đưa đủ những mắt xích giải thích lên mặt trang.

Tôi đã kiểm lại bằng phân số chính xác cả bảy cập nhật của hai lượt, các sai số so với \(v_\pi\), kết quả đảo thứ tự lượt và phương sai trong câu hỏi cuối. **Không phát hiện sai số tính toán trong các kết quả này.**

Các đề xuất dưới đây giữ nguyên 17 trang, 34 phút của mạch 3 và tổng 72 trang, 120 phút của bài.

## 3. Kiểm tra trình tự NT-RL-14 theo mười bước

Mạch 3 được kiểm trực tiếp từ storyboard chi tiết. Các mạch còn lại được kiểm theo bản đồ và danh sách ánh xạ trong `storyboard-chung.md`, §1.5–§1.10 và §2. Tệp chung kết thúc tại đầu mục 3, nên chưa thể xác nhận nguyên văn từng mặt trang của các mạch khác.

1. **Bài toán — `L05-1-05`. Đúng vị trí.** Khung chung xác định một chính sách cố định, dữ liệu theo chính sách, không biết \(p\), cần ước lượng \(v_\pi\). Giới hạn của Bài 04 được ghi trong bản đồ mạch 1. Khi dựng cần bảo đảm câu về việc đọc \(p\) ở mọi trạng thái xuất hiện trên mặt trang.
2. **Ví dụ — `L05-1-06`–`L05-1-08`. Đúng.** Xe đua, chính sách chọn đều, \(\gamma=1/2\), hai lượt và mốc mô hình đếm tạo thành một ví dụ xuyên suốt.
3. **Ứng dụng — `L05-1-09`. Đúng vị trí.** Ghi chú §1.3 có nguồn cho AlphaGo và TD-Gammon. Storyboard chung xác nhận nguồn và năm ở ghi chú diễn giả. Chưa đủ dữ liệu để kiểm cách dẫn nguồn trên mặt trang.
4. **Tính chất — `L05-2-01`–`L05-2-06`. Đúng.** Tính chất kỳ vọng của lợi tức sau lần ghé đứng trước thuật toán Monte Carlo.
5. **Ý tưởng và cập nhật tính tay — `L05-2-07`–`L05-2-10`. Đúng.** Quan hệ giữa quy tắc cập nhật tổng quát và trường hợp riêng \(1/n\) đã được bố trí. Trong vòng TD, `L05-3-02` đưa ra kết quả cập nhật nhưng thiếu một phần đường tính ngay tại chỗ.
6. **Listing và chạy tay — `L05-2-11`–`L05-2-13`. Đúng.** Cả hai cải tiến cũng có listing nối ngay tới chạy tay tại `L05-3-07`–`L05-3-09` và `L05-4-04`–`L05-4-06`. Không có trang lý thuyết chen giữa.
7. **Cài đặt — `L05-2-14`, `L05-3-10`. Đúng.** Mạch TD nêu đủ ba tình huống quan trọng. Không yêu cầu cập nhật theo lô phải có thêm trang cài đặt riêng.
8. **Đánh giá — `L05-2-15`–`L05-2-18`, `L05-3-11`–`L05-3-14`. Đúng vị trí.** Mạch TD còn thiếu chi phí thời gian mỗi chuyển trên mặt trang và thiếu liên hệ trực tiếp giữa điều kiện hội tụ với lựa chọn bước học trong listing.
9. **Cải tiến — `L05-3-01`, `L05-4-01`. Đúng.** Giới hạn có số đủ cụ thể. Monte Carlo chờ bốn chuyển, còn TD trực tuyến cho hai kết quả lệch nhau \(1{,}36\) ở Nóng khi đảo thứ tự lượt. Cả hai cải tiến đều quay lại ý tưởng rồi mới tới listing và kết quả.
10. **Câu hỏi và bài tập — `L05-2-19`–`L05-2-20`, `L05-3-15`–`L05-3-16`, `L05-4-12`–`L05-4-15`. Đúng vị trí.** Mạch mở đầu có câu hỏi tại `L05-1-07`. Bài tổng hợp được đặt cuối mạch nội dung cuối và có lời giải theo bản đồ chung. Bài tập riêng của mạch 3 không có lời giải trên mặt trang, đúng quy định.

### Điểm trừ về Mạch dẫn dắt

- **`L05-3-02` → `L05-3-08` — Mạch dẫn dắt.** Cập nhật tính tay thuộc phần ý tưởng được trình bày đủ dữ kiện ở phần chạy tay muộn hơn sáu trang. Cần hoàn tất phép tính đầu tiên ngay ở `L05-3-02`.
- **`L05-3-06` → `L05-3-07` — Mạch dẫn dắt.** Vừa yêu cầu giữ nguyên bảng để cộng sai số, trang sau đã sửa bảng sau từng chuyển. Cần một câu phân biệt mục đích của hai thao tác.
- **`L05-3-11` → `L05-3-12` → `L05-3-13` — Mạch dẫn dắt.** Đối tượng chuyển từ bảng đang học sang bảng đúng, rồi trở lại bảng đang học mà thiếu câu báo hiệu.

Không có lỗi đảo thứ tự lớn theo NT-RL-14. Các điểm trừ trên thuộc trình tự tiếp nhận kiến thức của sinh viên. Không cần chuyển vị trí `L05-3-06` hoặc thêm vòng thuật toán đầy đủ cho TD.

## 4. Những chỗ nên sửa trước khi dựng trang chiếu

### 4.1. Cho sinh viên nhìn thấy một lần học thực sự diễn ra

**`L05-3-02`, `L05-3-03` — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Trực quan hóa.**

Hình hiện tại có đủ thông tin để nhận ra sự khác nhau giữa một nhánh quan sát và toàn bộ cây xác suất. Phần minh họa cập nhật lại nhảy từ mục tiêu 2 sang giá trị mới 1.

Đây là nơi đáng đầu tư nhất của mạch.

**Đề xuất hình cho `L05-3-02`.** Giữ hai khung hiện có.

- Khung trái vẽ cây chuyển từ Mát của Bài 04, với các nhánh và xác suất.
- Khung phải chỉ giữ mũi tên Mát sang Nóng, ghi phần thưởng 2. Bên dưới đặt hai ô của bảng trước chuyển, đều bằng 0.
- Mũi tên từ ô Nóng dẫn tới phép tính mục tiêu \(2+\tfrac12\cdot0=2\).
- Dưới cùng vẽ trục số có ba vạch 0, 1, 2. Vạch 0 là dự báo cũ, vạch 2 là mục tiêu, mũi tên cập nhật dừng ở 1. Trên mũi tên ghi \(\alpha=1/2\).

Hiện dần theo thứ tự quan sát chuyển, đọc ô Nóng, tạo mục tiêu, sửa ô Mát.

Câu kết có thể dùng:

> Bước học bằng một nửa kéo dự báo ở Mát đi nửa đường tới mục tiêu.

Dùng câu này thay câu so sánh dài hiện tại nếu hình trái đã thể hiện rõ sự khác nhau với Bài 04.

Ở `L05-3-03`, sửa chú giải thành:

> (1) thưởng vừa nhận · (2) giá trị kế tiếp đã chiết khấu · (3) dự báo cũ

Dòng trực quan nên làm rõ dấu của sai số:

> **Trực quan.** Sai số dương làm dự báo tăng, sai số âm làm dự báo giảm.

Cách diễn đạt này cho sinh viên biết phải làm gì với kết quả vừa tính. Chữ “bất ngờ” hiện tại chưa nói rõ hướng cập nhật.

### 4.2. Làm rõ TD học được gì khi Monte Carlo phải chờ

**`L05-3-00`, `L05-3-01`, `L05-3-10` — Ý đồ của mạch, Hiểu trực quan thuật toán.**

`L05-3-00` tuân thủ hình thức trang tiêu đề mạch với năm cụm kiến thức. Tuy nhiên, năm cụm hiện khá dài và thiếu kết quả thực hành dễ nhớ nhất.

Đề nghị thay bằng năm cụm ngắn hơn:

- cập nhật sau mỗi chuyển;
- mục tiêu bootstrap và sai số TD;
- tổng sai số TD khi bảng cố định;
- độ chệch và phương sai của mục tiêu;
- điều kiện hội tụ của TD(0).

Giữ nguyên cấu trúc tiêu đề, không thêm dòng dẫn.

Tại `L05-3-01`, câu “Monte Carlo không có lợi tức nào” dễ tạo ra cách hiểu rằng lợi tức chiết khấu không tồn tại khi lượt kéo dài vô hạn. Với phần thưởng bị chặn và \(\gamma<1\), lợi tức vẫn xác định.

Nên thay bằng:

> Dưới \(\pi_1\), Monte Carlo không cập nhật lần nào, dù \(v_{\pi_1}=(\tfrac72;\tfrac52)\).

Hàng dưới của hình nên thể hiện đồng thời:

- hàng Monte Carlo không có dấu cập nhật;
- hàng TD có dấu cập nhật ở từng chuyển;
- một vạch cắt tại giới hạn \(L\), sau đó đường chạy tiếp tục bằng nét đứt.

Tại `L05-3-10`, dùng lại đúng vạch cắt này. Sinh viên sẽ thấy giới hạn số bước trong listing giải quyết tình huống được đặt ra từ đầu mạch.

### 4.3. Phân biệt giữ nguyên bảng để phân tích và sửa bảng để học

**`L05-3-06`, `L05-3-07` — Mạch dẫn dắt, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

`L05-3-06` có một kết quả rất đáng giữ. Cùng một chuyển đầu tiên, sai số TD âm nhưng sai số Monte Carlo dương. Đây là cơ hội giải thích vì sao hai phương pháp có thể sửa dự báo theo hai hướng khác nhau.

Hiện tại trang dành phần lớn diện tích cho tổng bốn phân số. Sinh viên có thể kiểm phép cộng nhưng chưa nhìn thấy cơ chế của đẳng thức.

**Đề xuất hình thay cho phần liệt kê dài các sai số.**

Vẽ bốn chuyển của lượt 1 trên một hàng. Phía trên ghi bảng cố định \((1;-5)\). Dưới mỗi chuyển đặt phần đóng góp sau chiết khấu:

\[
-\frac32,\qquad \frac{13}4,\qquad-\frac38,\qquad-\frac58.
\]

Ở hai chuyển đầu, hiện thêm cặp số hạng \(-5/2\) và \(+5/2\) cùng một nét nối để chỉ chúng triệt tiêu. Những cặp tiếp theo có thể thể hiện bằng màu và nét gạch tương tự.

Cuối hàng giữ kết quả \(3/4=7/4-1\).

Có thể thay câu giải thích cuối bằng:

> Các dự báo ở giữa triệt tiêu vì hai chuyển liên tiếp đọc cùng một bảng.

Cần giữ điều kiện giá trị tại trạng thái kết thúc bằng 0 trong hình hoặc dòng giả thiết. Tiêu đề cũng nên ghi rõ **tổng chiết khấu**.

Ở `L05-3-07`, thay phần dẫn bằng:

> **Thuật toán.** TD(0) sửa bảng sau mỗi chuyển, kể cả khi trạng thái đã được ghé trong lượt.

Câu này vừa chuyển từ phân tích sang học trực tuyến, vừa giải thích sự biến mất của phép kiểm tra lần ghé đầu tiên.

### 4.4. Để người học phân biệt ba khoảng cách trên cùng một trục số

**`L05-3-11` — Liên kết ví dụ–toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Đây là trang quan trọng nhất của phần đánh giá. Có ba đại lượng dễ bị sinh viên đồng nhất:

- sai số TD của một mẫu;
- sai số TD trung bình với bảng hiện tại;
- độ chệch của mục tiêu so với giá trị thật.

Hình hiện có các điểm cần thiết nhưng chưa làm rõ các khoảng cách.

**Đề xuất sửa hình.**

Trên trục số tại Mát, với bảng ban đầu bằng 0:

- Đặt hai mục tiêu mẫu 1 và 2, mỗi điểm ghi xác suất \(1/2\).
- Đánh dấu mục tiêu trung bình \(3/2\).
- Đánh dấu giá trị thật \(24/17\).
- Vẽ mũi tên từ 0 đến \(3/2\), ghi “sai số trung bình”.
- Vẽ ngoặc ngắn từ \(24/17\) đến \(3/2\), ghi “độ chệch \(3/34\)”.

Khoảng \(3/34\) rất nhỏ trên trục từ 0 tới 2. Nên đặt một ô phóng đại riêng cho hai điểm gần nhau, giữ nguyên tỷ lệ trên trục chính.

Phép thay số ở dòng hiển thị thứ hai có thể dùng trực tiếp từ Ví dụ 05.11:

\[
\frac12\left[
\frac34\left(0-\frac{24}{17}\right)
+\frac14\left(0+\frac{84}{17}\right)
\right]=\frac3{34}.
\]

Giữ hai đẳng thức tổng quát trong khối hiển thị thứ nhất như storyboard hiện tại.

Nhờ đó, sinh viên có thể giải thích cả xác suất chuyển trạng thái lẫn hiện tượng hai sai số trái dấu bù trừ nhau.

Một câu cần giữ trên mặt trang:

> Sai số ở trạng thái kế tiếp có thể làm mục tiêu hiện tại bị chệch.

Từ “có thể” quan trọng. Bảng sai chưa đủ để kết luận mục tiêu tại mọi trạng thái đều chệch.

### 4.5. Vẽ phần phương sai được loại bỏ

**`L05-3-12`, `L05-3-15` — Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hai cặp thanh hiện tại cho phép so sánh độ dài. Chúng chưa giúp sinh viên đọc được số hạng cuối của công thức phương sai.

**Đề xuất thay hai cặp thanh bằng hai thanh phân đoạn.**

- Thanh Mát có tổng độ dài \(3{,}88\), gồm đoạn đậm \(1{,}35\) và đoạn gạch chéo khoảng \(2{,}53\).
- Thanh Nóng có tổng độ dài \(28{,}90\), gồm đoạn đậm \(26{,}85\) và đoạn gạch chéo khoảng \(2{,}05\).
- Cả hai dùng chung thang từ 0 đến 30.
- Đoạn đậm ghi “phương sai một bước lý tưởng”.
- Đoạn gạch chéo ghi “phương sai phần tương lai”.

Nối số hạng bị trừ trong công thức với phần gạch chéo bằng cùng một kiểu nét.

Dòng thay số có thể đặt bên dưới hình:

\[
\frac14\left(\frac34\cdot3{,}882+
\frac14\cdot28{,}902\right)\approx2{,}534.
\]

Thay câu “Đổi lại độ chệch…” bằng câu nêu rõ đối tượng của định lý:

> Khi biết giá trị thật, mục tiêu một bước thay phần tương lai bằng kỳ vọng của nó.

Dòng này cũng là ý tưởng chứng minh bằng luật phương sai toàn phần. Ghi chú §3.3 đã có đầy đủ lập luận.

Nên kết thúc bằng câu ngắn:

> Bảo đảm này áp dụng cho mục tiêu lý tưởng.

Câu hỏi `L05-3-15` sau đó kiểm tra việc chuyển kết luận sang bảng đang sai. Vẫn giữ nguyên đáp án cho đến khi sinh viên trả lời.

### 4.6. Nối định lý hội tụ với lựa chọn bước học thực sự

**`L05-3-07`, `L05-3-13`, `L05-3-14` — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Trang `L05-3-13` đã có hai điều kiện Robbins–Monro và nhắc lại tính co. Còn thiếu một câu giải thích cấu trúc của cập nhật TD có nhiễu.

Ghi chú §3.4 cung cấp đúng mắt xích cần thiết. Có thể dùng một khối hiển thị để tách cập nhật thành hai phần:

\[
\Delta V(s)=
\alpha_n(s)\big[(T_\pi V)(s)-V(s)\big]
+\alpha_n(s)\xi_n,
\qquad \mathbb E[\xi_n\mid\text{dữ liệu trước}]=0.
\]

Tuy nhiên, ký hiệu nhiễu mới sẽ làm trang đang gần trần trở nên nặng. Tôi ưu tiên phương án diễn đạt bằng lời:

> Trung bình, mỗi cập nhật đi về phía kết quả đánh giá Bellman. Bước học giảm dần giúp hạn chế nhiễu.

Giữ công thức Robbins–Monro. Rút gọn các câu còn lại để trang không vượt trần 50 âm tiết. Chẳng hạn:

> **Nhắc lại:** \(T_\pi\) co về \(v_\pi\).
> **Giả thiết:** Dữ liệu theo chính sách trên MDP hữu hạn. Mỗi trạng thái được cập nhật vô hạn lần. Bước học thỏa Robbins–Monro.
> **Kết luận:** Bảng hội tụ hầu chắc chắn về \(v_\pi\).

Các giả thiết chung về phần thưởng bị chặn, chính sách cố định và \(\gamma<1\) phải hiện rõ ở trang quy ước đầu bài. `storyboard-chung.md` và `storyboard-mach.md` hiện dẫn khác nhau giữa `L05-1-02` và `L05-1-05`. Cần thống nhất vị trí này trước khi dựng.

Để đủ chỗ, đưa liên hệ giữa định lý và lịch bước học sang `L05-3-14`, trang có trần 80 âm tiết:

- \(1/n\) thỏa cả hai điều kiện.
- Bước hằng vi phạm điều kiện tổng bình phương hữu hạn.

Có thể ghi gọn thành một câu dưới bảng:

> Bước \(1/n\) thỏa hai điều kiện Robbins–Monro. Bước hằng không thỏa điều kiện thứ hai.

Đây cũng là cặp ví dụ và phi ví dụ tốt. Bước hằng dương thỏa điều kiện thứ nhất và chỉ vi phạm điều kiện thứ hai.

Giữ phân biệt của Nhận xét 05.24 về kỳ vọng của TD trực tuyến với bước hằng. Không suy rộng kết quả này sang cách cộng dồn sai lệch tới cuối lượt.

## 5. Góp ý theo từng nhóm trang còn lại

### 5.1. Khung khái niệm mới

**`L05-3-03`–`L05-3-06` — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Cặp ví dụ và phi ví dụ bootstrap tại `L05-3-05` là một trong những phần tốt nhất của storyboard. Hai chuyển cùng dùng công thức TD, nhưng trường hợp vào Quá nhiệt không đọc một ô đang học.

Nên giữ cặp này và phân biệt rõ hơn ba đối tượng:

- Mục tiêu TD là con số dùng để sửa dự báo.
- Sai số TD là chênh lệch giữa mục tiêu và dự báo cũ.
- Bootstrap là thuộc tính của cách tạo mục tiêu.

`L05-3-04` hiện có thể khiến sinh viên hiểu mọi mục tiêu TD đều bootstrap. Bổ sung trường hợp riêng của Ví dụ 05.9 bằng cách thay mục cuối:

> Khi \(\gamma=0\), cả hai mục tiêu chỉ còn phần thưởng vừa nhận.

Quan hệ mục tiêu Monte Carlo không đọc bảng có thể giữ ở hình hoặc câu định nghĩa rút gọn.

`L05-3-05` nên ghi liên hệ thực tế một cách có nghĩa. Cụm “như TD-Gammon” quá ngắn để sinh viên hiểu điểm giống nhau.

Có thể dùng:

> TD-Gammon cũng dùng dự báo ở thế cờ kế tiếp.

Theo ghi chú §1.3, TD-Gammon dùng TD(\(\lambda\)) và chính sách thay đổi trong quá trình học. Chỉ liên hệ ở cơ chế bootstrap, tránh đồng nhất toàn bộ hệ thống với TD(0) dạng bảng.

Đối với mục tiêu TD và sai số TD, có thể dùng chính chuyển đã xuất hiện làm phi ví dụ. Với chuyển đầu tiên và bảng cố định ở `L05-3-06`, lợi tức \(7/4\) và sai số Monte Carlo \(3/4\) sử dụng cả phần tương lai thực tế, nên không phải mục tiêu một bước và sai số TD tương ứng.

### 5.2. Listing và chạy tay

**`L05-3-07`–`L05-3-09` — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Listing đã đủ ngắn, có hàm con mang tên và nằm ngay trước bảng chạy tay. Giữ bố cục này.

Ba chỉnh sửa nhỏ có giá trị cao:

- `L05-3-07` — Ghi rõ bước học hằng là đầu vào tùy chọn. Nếu không cung cấp thì dùng nghịch đảo số lần cập nhật. Điều này khớp Thuật toán 05.18.
- `L05-3-08` — Khi hiện hàng mới, tô viền ô vừa đọc ở hàng trước và tô nền ô vừa ghi ở hàng hiện tại. Hai cách tô giúp phân biệt đọc với ghi mà không phụ thuộc duy nhất vào màu.
- `L05-3-09` — Tại tự chuyển đầu lượt 2, nối hai lần xuất hiện của \(27/16\) bằng một nét cong. Mục tiêu và dự báo cũ cùng đọc một phiên bản của ô Mát.

Điểm nên làm nổi bật thêm ở `L05-3-09` là **đường đi của phần thưởng \(-10\)**.

Ở cuối lượt 1, phần thưởng này làm giá trị Nóng giảm xuống \(-37/8\). Đến chuyển Mát sang Nóng ở lượt 2, nó mới tác động tới dự báo Mát thông qua mục tiêu \(-5/16\).

Có thể thể hiện bằng một mũi tên nối ô \(-37/8\) ở bảng đầu lượt 2 với ô mục tiêu \(-5/16\). Đây là hình ảnh trực quan của việc thông tin truyền qua bảng giá trị.

### 5.3. Cài đặt và chi phí

**`L05-3-10`, `L05-3-14` — Trực quan hóa, Từ lý thuyết đến thuật toán.**

`L05-3-10` đã có ba lưu ý đúng. Nên biến ba câu chữ thành ba hàng hình nhỏ với cùng khuôn:

- Mũi tên đi vào Quá nhiệt, ô đọc bằng 0.
- Vòng tự chuyển tại Mát, ô đọc mang giá trị cũ \(27/16\).
- Mũi tên đi tới điểm cắt, đường xe còn tiếp tục, ô đọc mang giá trị \(V(S_L)\).

Mỗi hàng giữ một câu giải thích hoàn chỉnh. Không đưa đoạn mã lên trang.

`L05-3-14` đang so bộ nhớ nhưng chưa nêu thời gian mỗi chuyển, dù mục tiêu 4 của ghi chú yêu cầu chi phí mỗi cập nhật.

Thêm một hàng về thời gian với nội dung Monte Carlo trung bình \(O(1)\) mỗi bước và TD \(O(1)\) mỗi chuyển. Giữ hàng bộ nhớ để sinh viên thấy TD tiết kiệm phần lưu lượt.

Ngoài ra, nên sửa:

- Ô mục tiêu TD thành “bootstrap khi còn đọc ước lượng”.
- Ô phương sai TD thành “một bước, phụ thuộc bảng”.
- Ô bước hằng TD thành “trực tuyến có thể lệch”.

Những cách viết này giữ đúng phạm vi của các kết quả trước đó và tránh tạo ra một thứ hạng chung cho hai thuật toán.

### 5.4. Câu hỏi nhanh cần đủ dữ kiện trước khi chọn

**`L05-3-15` — Liên kết ví dụ–toán, Hiểu trực quan thuật toán.**

Câu hỏi hiện tại kiểm đúng một hiểu nhầm đáng kiểm tra. Hạn chế nằm ở dữ kiện được cung cấp sau khi sinh viên đã phải chọn đáp án.

Nên vẽ ba nhánh từ Mát ngay trên đề:

- Chậm, ở lại Mát, thưởng 1, xác suất \(1/2\).
- Nhanh, ở lại Mát, thưởng 2, xác suất \(1/4\).
- Nhanh, sang Nóng, thưởng 2, xác suất \(1/4\).

Dùng bảng \(V=(0;-20)\) như hiện tại. Để trống các mục tiêu ở đầu nhánh cho sinh viên tự tính.

Ba lựa chọn nên tách biệt hoàn toàn. Chẳng hạn:

- A. \(0{,}25\).
- B. \(1{,}35\).
- C. \(16{,}5\).

Lựa chọn A lấy từ trường hợp bảng bằng 0 trong Nhận xét 05.22. Lựa chọn B giữ hiểu nhầm giữa mục tiêu thực và mục tiêu lý tưởng.

Khi hiện lời giải, dùng hai dòng:

\[
\mathbb E[Y\mid\mathrm M]=-1,\qquad
\mathbb E[Y^2\mid\mathrm M]=17{,}5.
\]

\[
\operatorname{Var}(Y\mid\mathrm M)=17{,}5-(-1)^2=16{,}5.
\]

> **Lời giải:** C. Bảng sai có thể làm phương sai của mục tiêu TD lớn hơn phương sai của lợi tức.

Hình ba nhánh có thể thay phần diễn đạt dài trong các phương án hiện tại. Câu hỏi vẫn chưa tiết lộ đáp án trước khi bấm.

### 5.5. Bài tập cuối mạch

**`L05-3-16` — Liên kết ví dụ–toán, Mạch dẫn dắt.**

Bài lái xe về nhà phù hợp để kiểm tra khả năng chuyển kiến thức sang tình huống mới. Đây là đề bài tập đã được chọn, không cần phát triển thành ví dụ giảng giải thứ hai.

Hai chỗ cần rõ hơn:

- Cột “Đã đi” là thời gian tích lũy, còn phần thưởng là thời gian của từng chặng.
- Cột dự đoán là số phút còn lại tới nhà. Bảng dự đoán được giữ cố định khi kiểm Mệnh đề 05.17.

Đề nghị đổi tên cột thành “Phút đã đi” và “Phút còn lại dự báo”. Câu mở đầu có thể dùng:

> Chuyến đi kết thúc khi về nhà. Mỗi chặng cho phần thưởng bằng số phút vừa đi, với \(\gamma=1\).

Câu cuối:

> Giữ nguyên bảng dự báo và kiểm Mệnh đề 05.17 tại \(t=0\).

Việc dùng \(\gamma=1\) ở bài tập này hợp lý vì chuyến đi đã kết thúc sau hữu hạn chặng. Không dùng bài tập để minh họa trực tiếp định lý hội tụ có giả thiết \(\gamma<1\).

Giữ đề bài không có lời giải trên mặt trang.

## 6. Kiểm tra các ranh giới và quy định chung

### Những điểm đã làm đúng

- **Bìa và tiêu đề mạch — `L05-1-01`, `L05-3-00`.** Bìa theo mô tả chung không có luận điểm. Trang tiêu đề mạch có đúng năm cụm kiến thức, không có dòng dẫn.
- **Kiến thức cũ — `L05-3-02`, `L05-3-11`, `L05-3-13`.** Các kết quả Bellman, tính co và đánh giá tại chỗ được dùng lại đúng vai trò. Không cần định nghĩa lại.
- **Tên và ký hiệu — `L05-1-03`, `L05-1-06`, `L05-3-01`, `L05-3-03`, `L05-3-04`.** Bản đồ chung đã bố trí lần giới thiệu các tên và chữ viết tắt quan trọng.
- **Ví dụ xuyên suốt — `L05-3-01`–`L05-3-15`.** Xe đua được giữ làm ví dụ chính. Chính sách \(\pi_1\) chỉ dùng để chỉ ra giới hạn khi không kết thúc, không phát triển thành một lượt chạy tay thứ hai.
- **Mã nội bộ.** Không thấy mã trang hoặc mã dàn ý được đưa vào nội dung dự kiến cho sinh viên. Số hiệu Mệnh đề 05.17 phục vụ tham chiếu học thuật và bài tập.

### Những điểm cần kiểm soát khi dựng

**`L05-3-04`, `L05-3-06`, `L05-3-08`, `L05-3-09`, `L05-3-11`, `L05-3-15` — Trực quan hóa.**

Có rủi ro vượt trần bốn công thức hoặc ký hiệu nội dòng. Đếm sơ bộ riêng các đoạn văn được trích trong storyboard, chưa tính công thức trong bảng và hình, lần lượt thấy 5, 6, 5, 7, 5 và 6 khối toán nội dòng.

Đây là cảnh báo trước khi dựng, chưa phải kết quả chạy `deck_lint.py`.

Có thể giảm bằng cách:

- `L05-3-04` — Viết “trạng thái chưa kết thúc” thay cho lần lặp ký hiệu \(s'\).
- `L05-3-06` — Đưa điều kiện và bảng số vào cùng khối hiển thị hiện có.
- `L05-3-08` — Dùng “hàng trước”, “hàng này” khi mũi tên trên bảng đã chỉ đúng hai hàng.
- `L05-3-09` — Đặt sai số của hai phương pháp trong các ô số của bảng thay vì liệt kê trong câu.
- `L05-3-11` — Đặt \(3/34\) trong chú thích khoảng cách trên hình.
- `L05-3-15` — Đưa phân phối xác suất vào hình cây và phép tính vào khối hiển thị.

Các trang `L05-3-03`, `L05-3-10`, `L05-3-13`, `L05-3-15` đã gần trần chữ. Những nội dung đề xuất ở trên cần **thay thế** phần tương ứng, tránh cộng dồn vào nguyên văn hiện có.

### Phạm vi kết luận giữa mạch 3 và mạch 4

**`L05-3-09`, `L05-3-14`, `L05-4-07`–`L05-4-10` — Liên kết ví dụ–toán, Ý đồ của mạch.**

Cần duy trì hai phép so sánh riêng biệt.

- **TD trực tuyến sau hai lượt.** Với bước hằng \(1/2\), sai số ở Mát và Nóng là \(0{,}69\) và \(2{,}37\). Monte Carlo lần ghé đầu với bước \(1/n\) cho \(0{,}79\) và \(0{,}31\). TD gần hơn ở Mát, xa hơn ở Nóng. Hai cấu hình còn khác lịch bước học.
- **Nghiệm theo lô trên cùng dữ liệu.** Theo Ví dụ 05.15, TD theo lô sai \(2{,}18\) và \(1{,}52\), trong khi Monte Carlo lần ghé đầu sai \(0{,}79\) và \(0{,}31\). TD theo lô xa giá trị thật hơn ở cả hai trạng thái.

Ví dụ A–B của `L05-4-10` nên giữ đúng một hình kết quả. Khi quá trình sinh dữ liệu là Markov, TD tận dụng các mẫu ở B để ước lượng A và được kỳ vọng có sai số nhỏ hơn. Không biến tám lượt quan sát thành bằng chứng rằng TD luôn chính xác hơn.

Giới hạn dẫn sang mạch 4 đã đủ mạnh với con số \(1{,}36\) khi đảo thứ tự hai lượt. Không cần tạo thêm một tuyên bố về ưu thế toàn diện của TD.

## 7. Thứ tự ưu tiên chỉnh sửa

Nếu cần chốt storyboard trước khi bắt đầu dựng, tôi đề nghị xử lý theo thứ tự sau.

1. **`L05-3-02`–`L05-3-03`** — Hoàn thành đường tính từ phần thưởng 2 tới dự báo mới 1. Phân biệt vai trò của bước học và hệ số chiết khấu.
2. **`L05-3-11`–`L05-3-13`** — Nối kỳ vọng của cập nhật, độ chệch, phương sai lý tưởng và hội tụ bằng các hình cùng lời giải thích ngắn.
3. **`L05-3-06`–`L05-3-07`** — Cho thấy sự triệt tiêu khi bảng cố định và sự khác nhau khi bảng được cập nhật trực tuyến.
4. **`L05-3-15`** — Cung cấp đủ dữ kiện trước khi hỏi và hiện đường tính phương sai trong lời giải.
5. **`L05-3-08`–`L05-3-10`, `L05-3-14`** — Làm rõ đường truyền thông tin giữa các ô, trường hợp cắt lượt và chi phí mỗi chuyển.

Sau các chỉnh sửa này, một sinh viên nên có thể tự kể được câu chuyện sau:

> Monte Carlo chờ phần tương lai xảy ra. TD thay phần tương lai bằng dự báo hiện có nên học được ngay. Dự báo sai có thể làm mục tiêu chệch, nhưng hướng cập nhật trung bình vẫn liên hệ với phép đánh giá Bellman. Trong điều kiện thích hợp, việc cập nhật đủ nhiều lần với bước học phù hợp đưa bảng về giá trị thật.

Đây là lời kể mà toàn bộ mạch nên giúp sinh viên tự hình thành.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo đòi hỏi phải phá luật cố định của học phần. Các đề xuất đều có thể thực hiện bằng việc thay hình, thay câu hoặc bố trí lại nội dung trong các trang hiện có.

Không trừ điểm vì trang tiêu đề mạch thiếu dòng dẫn, vì thuật toán cải tiến dùng vòng rút gọn, vì không trình bày chứng minh hội tụ đầy đủ hoặc vì bài tập riêng của mạch không có lời giải trên mặt trang.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8 — Thấy rõ nhu cầu cập nhật sớm ở L05-3-01, nhưng khóa mở mạch và phần kết chưa giúp kể trọn lý do TD có thể học đúng. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 — Tự chạy được TD từ L05-3-07–09, còn phải đoán đường tính đầu tiên và lý do bỏ kiểm tra lần ghé đầu. |
| Mạch dẫn dắt | 8 | Mốc 8 — Đúng vòng cải tiến NT-RL-14, còn thiếu cầu nối giữa bảng cố định, bảng đang học và bảng lý tưởng. |
| Trực quan hóa | 8 | Mốc 8 — Hình và bảng chạy tay mang ý chính, nhưng sự triệt tiêu tại L05-3-06 và phần phương sai bị loại bỏ tại L05-3-12 chưa được vẽ. |
| Liên kết ví dụ–toán | 8 | Mốc 8 — Công thức cập nhật có thay số tốt, còn thiếu đường tính các trọng số độ chệch, phương sai và dữ kiện câu hỏi L05-3-15. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7 — Các kết quả đúng và có ví dụ, nhưng sinh viên còn cần người giảng nối lập luận tại L05-3-06, L05-3-12 và L05-3-13. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 — Hệ thức lợi tức dẫn tới cập nhật một bước rõ ràng, còn thiếu liên hệ giữa điều kiện hội tụ, lịch bước học và các lựa chọn trong listing. |
