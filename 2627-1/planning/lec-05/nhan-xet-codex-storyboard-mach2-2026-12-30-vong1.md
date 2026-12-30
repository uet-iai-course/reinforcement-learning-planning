# Nhận xét của Codex: storyboard mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 24 trang (L05-2-00, L05-2-01, L05-2-06, L05-2-07, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-15, L05-2-18, L05-2-19, L05-2-20, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-08, L05-2-09, L05-2-17, L05-1-02, L05-2-16, L05-1-07, L05-4-13).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-2-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo đọc storyboard Bài 05 — Mạch 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến của L05-2-00–L05-2-20. Em chưa đọc lời giải thích của người viết storyboard hay ghi chú bài giảng.*

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của các trạng thái khi giữ nguyên chính sách. Mô hình đếm vừa cho kết quả sai, trong khi mỗi lượt xe chạy đã cung cấp những lợi tức có thể dùng để ước lượng trực tiếp.

Phần này đi từ việc chọn lợi tức nào trong mỗi lượt, giải thích vì sao có thể lấy trung bình chúng, đến cách cập nhật bảng giá trị, chạy thử trên hai lượt xe và đánh giá độ chính xác, chi phí của cách làm đó.

Có hai điều em chưa tự kể lại được.

- **L05-2-00–01:** Vì sao bài toán ban đầu không thể giải trực tiếp bằng quy hoạch động, mô hình đếm sai ở trạng thái nào và con số \(2{,}18\) được tính thế nào — **không rút ra được từ trang chiếu** của riêng mạch này.
- **L05-2-01–20:** Chính sách cụ thể đang được đánh giá và hệ số chiết khấu dùng xuyên suốt ví dụ — **không rút ra được từ trang chiếu** một cách trực tiếp. Em có thể suy ngược hệ số chiết khấu từ một số phép tính.

### 1.2. Các phương pháp và thuật toán em hiểu được

#### Monte Carlo lần ghé đầu tiên — L05-2-01–15

**Ý tưởng.** Mỗi lượt đi qua một trạng thái cung cấp một lần quan sát về giá trị của trạng thái đó. Lấy trung bình các quan sát từ nhiều lượt để ước lượng giá trị.

Em sẽ thực hiện như sau.

1. Chuẩn bị một bảng giá trị và một bảng đếm, ban đầu các ô đều bằng không.
2. Cho xe chạy theo chính sách cần đánh giá và ghi lại diễn biến của lượt.
3. Chờ lượt kết thúc. Nếu lượt bị cắt trước khi kết thúc thì bỏ lượt đó.
4. Đi ngược từ cuối lượt, lần lượt cộng phần thưởng vừa nhận với phần lợi tức còn lại đã chiết khấu. Nhờ vậy em biết lợi tức tại từng thời điểm.
5. Chuẩn bị một tập rỗng để nhớ những trạng thái đã gặp trong lượt này.
6. Đi xuôi từ đầu lượt. Khi gặp một trạng thái lần đầu, em đánh dấu nó, tăng bộ đếm của trạng thái đó và dùng lợi tức tại thời điểm ấy để sửa giá trị.
7. Nếu gặp lại trạng thái đã đánh dấu, em giữ nguyên cả giá trị lẫn bộ đếm.
8. Sang lượt mới, em giữ hai bảng và bắt đầu lại việc đánh dấu. Cuối cùng em trả về hai bảng.

**Vì sao làm được?** Khi xe trở lại Mát, phần tương lai có thể xem như bắt đầu lại từ Mát. Lợi tức sau lần ghé đầu tiên có kỳ vọng bằng giá trị cần tìm. Mỗi lượt độc lập đóng góp một mẫu độc lập, nên trung bình nhiều mẫu sẽ tiến tới giá trị đó.

**Khác phương pháp trước.** Em dùng những phần thưởng thực sự quan sát được thay cho việc lấy kỳ vọng theo mô hình môi trường.

Em hiểu được thao tác bỏ qua lần ghé sau. Tuy nhiên, vì sao phải tính lợi tức theo chiều ngược rồi mới chọn mẫu theo chiều xuôi, nếu chỉ nhìn hình mà chưa đọc listing — **không rút ra được từ trang chiếu L05-2-01, L05-2-07**.

#### Monte Carlo mọi lần ghé — L05-2-04, L05-2-17

**Ý tưởng.** Dùng tất cả các lợi tức quan sát được sau những lần đi qua cùng một trạng thái.

Em vẫn ghi lại lượt và tính lợi tức từ cuối lượt. Khi đi xuôi, em cập nhật mỗi lần gặp trạng thái đó, kể cả khi đã gặp trước đó trong cùng lượt. Em tăng bộ đếm sau mỗi lần lấy mẫu.

Cách này có cơ sở vì lợi tức sau lần ghé thứ hai hay thứ ba cũng có kỳ vọng bằng giá trị của trạng thái. So với lần ghé đầu tiên, nó tận dụng được nhiều lợi tức hơn. Nhưng những lợi tức lấy trong cùng một lượt dùng chung phần cuối của lượt nên có liên hệ với nhau.

Em chưa giải thích được vì sao từng loại mẫu đều có kỳ vọng đúng mà trung bình mọi lần ghé vẫn có thể chệch khi số lượt hữu hạn — **không rút ra được từ trang chiếu L05-2-05, L05-2-17, L05-2-19**.

#### Cập nhật với bước học hằng — L05-2-08–09, L05-2-17

**Ý tưởng.** Mỗi mẫu mới kéo giá trị hiện có về phía nó một phần cố định của khoảng cách.

Em chọn một bước học, nhận mẫu mới, tìm khoảng cách từ giá trị cũ tới mẫu, rồi dịch chuyển giá trị cũ một phần của khoảng cách ấy. Em lặp lại với cùng bước học.

So với lấy trung bình mẫu, em không giảm mức ảnh hưởng của mẫu mới theo số mẫu đã nhận. Những mẫu gần đây ảnh hưởng nhiều hơn, và giá trị khởi tạo vẫn còn ảnh hưởng sau một số lần cập nhật.

Em biết bảng có thể tiếp tục dao động. Tuy nhiên, thanh ba đoạn trên L05-2-17 ứng với ba đại lượng nào, và kết quả phương sai \(1{,}29\) áp dụng cho quy tắc chọn mẫu nào — **không rút ra được từ trang chiếu L05-2-17**.

#### Hai cách làm được nhắc lại — L05-2-01, L05-2-07

- Với mô hình đếm, em biết cách làm này vừa cho một ước lượng có sai số \(2{,}18\).
- Với đánh giá chính sách lặp, em biết cách làm cũ lấy kỳ vọng theo hàm động lực.

Các bước cụ thể của hai phương pháp này **không rút ra được từ trang chiếu L05-2-01, L05-2-07**. Em hiểu đây là kiến thức được dùng làm mốc so sánh.

### 1.3. Các công thức chính em đọc được

#### Giá trị và lợi tức — L05-2-01

\[
\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s).
\]

Ở một thời điểm đã chọn, em chỉ xét những trường hợp xe đang ở trạng thái cần tìm. Em lấy trung bình theo phân phối của các lợi tức từ thời điểm đó khi xe tiếp tục chạy theo chính sách. Kết quả là giá trị thật của trạng thái.

Một lượt cung cấp một giá trị quan sát được của lợi tức. Chẳng hạn, ở lượt 1, hai lần xe ở Mát cho hai số khác nhau là \(7/4\) và \(-3\).

#### Kỳ vọng sau lần ghé thứ \(k\) — L05-2-05–06

\[
\Pr_\pi(N_e(s)\ge k)>0
\Longrightarrow
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

- \(N_e(s)\) đếm số lần xe ghé trạng thái đang xét trong một lượt.
- \(k\) cho biết em quan tâm tới lần ghé thứ mấy.
- \(t_k\) cho biết lần ghé ấy xảy ra ở thời điểm nào.
- Điều kiện bên trái bảo đảm có khả năng xảy ra lần ghé em muốn xét.
- Vế phải nói rằng nếu chỉ lấy những lượt có lần ghé ấy, lợi tức xuất phát từ đó vẫn có kỳ vọng đúng.

Em hiểu ý chính của chứng minh. Khi đã đi tới một thời điểm, em có thể biết đây có phải lần ghé đang tìm hay không mà chưa cần nhìn phần tương lai. Tính Markov cho phép dùng giá trị của trạng thái đang đứng.

Trong công thức

\[
\mathbb E_\pi[G_t\mathbf1\{t_k=t\}]
=v_\pi(s)\Pr_\pi(t_k=t),
\]

em đoán ký hiệu \(\mathbf1\) dùng để giữ lại những trường hợp đúng thời điểm. Cách ký hiệu này hoạt động và bước cuối từ đẳng thức trên trở về kỳ vọng có điều kiện — **không rút ra được đầy đủ từ trang chiếu L05-2-06**.

#### Quy tắc cập nhật — L05-2-07–08

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em lấy mục tiêu mới trừ giá trị cũ để biết cần sửa bao nhiêu và sửa theo hướng nào. Bước học cho biết em thực hiện bao nhiêu phần của sự điều chỉnh đó. Em cộng phần điều chỉnh vào ô cũ.

Ở Mát sau lượt 2,

\[
\frac58=\frac74+\frac12\left(-\frac12-\frac74\right).
\]

Giá trị cũ là \(7/4\), mục tiêu mới là \(-1/2\). Khoảng cách có dấu là \(-9/4\). Em đi một nửa khoảng cách về bên trái và đến \(5/8\).

Đây là công thức em dễ kể lại nhất trong mạch.

#### Trung bình mẫu cập nhật dần — L05-2-09

\[
V_n(s)=V_{n-1}(s)+\frac1n[g_n(s)-V_{n-1}(s)].
\]

\(g_n(s)\) là mẫu mới nhận được, còn \(V_{n-1}(s)\) là trung bình trước khi nhận mẫu đó. Em lấy một phần của sai lệch, với mẫu thứ hai là một nửa và mẫu thứ ba là một phần ba.

Em thấy đây là trường hợp riêng của quy tắc cập nhật tổng quát. Nhưng vì sao cách tính này cho đúng trung bình của tất cả các mẫu, và \(n\) phải đếm riêng cho từng trạng thái như thế nào khi có lượt không ghé trạng thái ấy — **không rút ra được đầy đủ từ trang chiếu L05-2-09**.

#### Lợi tức và bộ đếm trong thuật toán — L05-2-11–13

Trong hàm tính lợi tức, số đang giữ ban đầu bằng không. Mỗi lần lùi một bước, em lấy phần thưởng ngay sau bước đang xét cộng với phần lợi tức phía sau đã chiết khấu.

Trong hàm cập nhật, em tăng số mẫu đã nhận của đúng trạng thái cần sửa. Em dùng số đếm mới để xác định bước học.

Bảng chạy tay cho em kiểm tra được kết quả.

- Lượt 1 giữ \(7/4\) cho Mát và \(-1/2\) cho Nóng.
- Lượt 2 bổ sung \(-1/2\) cho Mát và \(-10\) cho Nóng.
- Bảng cuối là \((5/8;-21/4)\).

Em tính được sai số \(0{,}79\) ở Mát bằng cách quay lại trục số L05-2-07. Giá trị thật của Nóng dùng để tính sai số \(0{,}31\) — **không rút ra được từ trang chiếu L05-2-13** của riêng mạch này.

#### Không chệch, phương sai và hội tụ — L05-2-15–16

\[
\mathbb E[V_n(s)]=v_\pi(s),\qquad
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}n.
\]

Nếu em làm lại thí nghiệm nhiều lần, trung bình các bảng ước lượng sau cùng một số mẫu sẽ đúng bằng giá trị cần tìm. Độ phân tán của các ước lượng bằng độ phân tán của một mẫu chia cho số mẫu.

\[
\Pr\left(\lim_{M\to\infty}V^{(M)}(s)=v_\pi(s)\right)=1.
\]

Khi tiếp tục thu thập lượt, bảng giá trị sẽ tiến tới giá trị thật với xác suất một.

Em phân biệt được hai phát biểu trên nhờ ví dụ chỉ giữ mẫu đầu tiên. Tuy nhiên, lý do các mẫu độc lập dẫn đến phương sai giảm như trên, và vì sao xác suất ghé dương đủ để có vô hạn mẫu — **không rút ra được từ trang chiếu L05-2-15**.

Ở Mát, em đọc được cách tính

\[
\sigma^2(\mathrm M)
=\mathbb E[G_0^2]-v_\pi(\mathrm M)^2
\approx3{,}882.
\]

Số hạng đầu là trung bình bình phương lợi tức, số hạng sau là bình phương giá trị thật. Hiệu của chúng đo độ phân tán của một mẫu.

Nguồn của \(9688/1649\) — **không rút ra được từ trang chiếu L05-2-16**.

Từ phương sai một mẫu, em biết muốn độ lệch chuẩn không vượt quá \(0{,}1\) thì cần ít nhất 389 lượt bắt đầu ở Mát. Muốn giảm độ lệch chuẩn một nửa thì cần gấp bốn số lượt.

#### Trọng số của bước học hằng — L05-2-17

\[
V_n=(1-\alpha)^nV_0+
\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i.
\]

Số hạng đầu cho biết phần giá trị khởi tạo còn lại. Tổng phía sau cộng đóng góp của các mẫu đã nhận. Mẫu nào càng cũ thì càng trải qua nhiều lần giảm trọng số.

Em có thể suy ra với bước học một nửa và hai mẫu, giá trị ban đầu, mẫu thứ nhất và mẫu thứ hai lần lượt có trọng số \(1/4,1/4,1/2\).

Cách đi từ công thức trọng số tới phương sai giới hạn \(1{,}29\) — **không rút ra được từ trang chiếu L05-2-17**.

#### Chi phí và câu hỏi kiểm tra — L05-2-18–19

Em hiểu \(O(T)\) là lượng công việc tăng theo độ dài lượt. Hai bảng lưu thông tin theo trạng thái nên cần bộ nhớ theo số trạng thái, còn lượt đang xử lý cần bộ nhớ theo độ dài của nó.

Biểu đồ cho biết em thường phải chờ khoảng tám bước, đôi khi hơn hai mươi bước.

Ở câu hỏi cuối, em có thể dùng các trọng số vừa học để suy ra vì sao kỳ vọng với bước học hằng sau hai mẫu bằng \(18/17\). Em chưa biết câu hỏi đang xét riêng Mát hay mọi trạng thái, và chưa tự bác bỏ được phương án C bằng lập luận trên trang.

---

## 2. Nhận định sau khi đối chiếu nguồn

**Mạch đã có bộ khung thuật toán tốt, đặc biệt ở L05-2-07–13. Điểm yếu lớn nhất là sinh viên có thể chạy đúng thuật toán nhưng chưa đủ căn cứ để tự giải thích phạm vi của các bảo đảm thống kê.**

Ba chỗ cần sửa trước khi dựng trang chiếu là:

1. **L05-2-15–19:** Phân biệt số lượt, số mẫu và điều kiện của từng kết quả hội tụ.
2. **L05-2-05–07:** Làm nhìn thấy được lý do chọn lần ghé đầu tiên và vai trò của tính Markov.
3. **L05-2-08–13:** Nối liền hình chọn mẫu, công thức cập nhật và hai chiều duyệt của thuật toán.

Tôi đã đối chiếu với `ghi-chu.md`, nhất là §2.1–2.4, và tính lại các kết quả trên xe đua. Các lợi tức, hai bảng chạy tay, phương sai một mẫu, ngưỡng 389 lượt, phương sai giới hạn \(1{,}29\) và kết quả bài tập đều khớp ghi chú.

Một số chỗ thiếu bối cảnh khi đọc riêng mạch 2 đã được `storyboard-chung.md` bố trí ở mạch mở đầu. Tôi không tính lại những chỗ đó thành lỗi thiếu kiến thức tiên quyết.

## 3. Kiểm trình tự NT-RL-14 theo mười bước

`storyboard-chung.md` cho thấy toàn bài có một bài toán, một thuật toán chính và hai mạch cải tiến. Toàn bộ phần giảng đã sử dụng **72 trang, 120 phút, 5 mạch**. Mạch 2 chiếm 21 trang, 34 phút.

Tệp chung được cung cấp dừng ở đầu mục 3. Vì vậy, với mạch 1, 3, 4 và 5, có thể kiểm tra trình tự và nội dung dự kiến theo bản đồ, chưa thể xác nhận toàn bộ chữ thực sự lên mặt trang.

### 3.1. Bài toán — L05-1-05

**Đúng theo bản đồ.** Bài toán yêu cầu đánh giá chính sách cố định từ các lượt sinh theo chính sách đó khi không biết \(p\).

Giới hạn của Bài 04 được xác định đúng trong khung chung. Khi dựng L05-1-05 cần giữ rõ ý quy hoạch động phải đọc hàm động lực tại các trạng thái để tính kỳ vọng.

Bìa L05-1-01 không có câu luận điểm. L05-1-10 chỉ có câu hỏi trung tâm, đúng ngoại lệ NT11.

### 3.2. Ví dụ — L05-1-06–08

**Đúng.** Xe đua dùng chính sách chọn đều, \(\gamma=1/2\), hai lượt quan sát và một mốc so sánh bằng mô hình đếm.

Mốc sai số \(2{,}18\) ở Mát có giá trị dẫn dắt tốt. Nó cho thấy một cách xử lý dữ liệu đã biết và tạo nhu cầu tìm cách khác.

### 3.3. Ứng dụng thực tế có nguồn — L05-1-09

**Đúng vị trí theo bản đồ.** Ghi chú §1.3 có nguồn cụ thể cho AlphaGo, AlphaGo Zero và TD-Gammon.

Ứng dụng phù hợp nhất để nối sang L05-2-07 là mạng giá trị của AlphaGo, với các thế cờ lấy từ những ván tự chơi riêng, theo Sutton và Barto (2018), §16.6, tr. 445–446.

Chưa đủ mặt trang để xác nhận nguồn và phạm vi chính sách cố định được trình bày chính xác ở L05-1-09. Không tính điểm trừ cho phần chưa thể kiểm này.

### 3.4. Tính chất — L05-2-01–06

**Đúng trình tự.** Mạch bắt đầu bằng kiến thức đã học về kỳ vọng của lợi tức, đặt ra vấn đề nhiều lần ghé, rồi mở rộng từ thời điểm cố định sang thời điểm ghé ngẫu nhiên.

Điểm cần sửa về **Mạch dẫn dắt** ở L05-2-04–05 là ký hiệu \(t_k\) được dùng trước khi giải thích. Ngoài ra, bảng so sánh chưa làm nổi bật câu hỏi quan trọng nhất dẫn đến việc chọn lần ghé đầu tiên.

### 3.5. Ý tưởng và một cập nhật tính tay — L05-2-07–10

**Đủ thành phần.** L05-2-07 cho kết quả trung bình trên hình, L05-2-08 có phép thay số đầy đủ.

**Điểm trừ — Mạch dẫn dắt, L05-2-08–10.** Sau khi giới thiệu mục tiêu và bước học, mạch đi sâu vào bước học rồi mới quay lại giải thích mục tiêu Monte Carlo. Sinh viên phải giữ một khái niệm chưa hoàn chỉnh qua trang trung gian.

Đề nghị đổi thứ tự thành **L05-2-07 → L05-2-08 → L05-2-10 → L05-2-09 → L05-2-11**. Khi đó sinh viên lần lượt biết quy tắc chung, số nào được đưa vào quy tắc và chọn bước học nào để có trung bình mẫu.

### 3.6. Listing và chạy tay hiện dần — L05-2-11–13

**Đạt tốt.** Listing có thủ tục chính và hai hàm con, đầu vào, đầu ra, khởi tạo, hai pha duyệt và phép cập nhật.

Ngay sau listing là hai trang chạy tay, mỗi hàng được hiện dần. Các hàng giữ nguyên giá trị cũng được trình bày. Đây là quyết định tốt vì chính những hàng ấy kiểm tra sinh viên đã hiểu quy tắc chọn mẫu hay chưa.

### 3.7. Cài đặt — L05-2-14

**Đúng vị trí, đúng hình thức.** Trang không chứa đoạn mã.

Cần điều chỉnh nội dung để ưu tiên những lỗi cài đặt sinh viên dễ mắc, đặc biệt là thời điểm xóa tập đã ghé và cách phân biệt lượt bị cắt với lượt kết thúc thật.

### 3.8. Đánh giá — L05-2-15–18

**Đủ các chủ đề, còn thiếu một số cầu nối lập luận.**

- L05-2-15 có không chệch, phương sai và hội tụ về \(v_\pi\).
- L05-2-16 có số lượt cần thiết.
- L05-2-17 có hai biến thể.
- L05-2-18 có thời gian, bộ nhớ và độ trễ cập nhật.

**Điểm trừ — Mạch dẫn dắt, L05-2-15–17.** Định lý về trung bình mẫu chuyển sang bước học hằng mà chưa tách rõ hai lựa chọn độc lập. Việc thay quy tắc chọn mẫu và việc thay bước học có hệ quả khác nhau.

Với Monte Carlo, có thể giải thích đích của cập nhật bằng điều kiện sai lệch trung bình bằng không. Không cần đưa thêm một chứng minh tính co của toán tử Bellman vào mạch này.

### 3.9. Cải tiến — L05-3-01–16 và L05-4-01–12

**Đúng vòng rút gọn theo bản đồ.**

- **TD(0), L05-3-01–14.** Giới hạn có số là Monte Carlo phải chờ tới chuyển thứ tư của lượt 1, và không có cập nhật dưới chính sách không kết thúc \(\pi_1\). Tiếp theo là ý tưởng một bước, dòng đổi trong listing, chạy tay trên cùng hai lượt, cài đặt và đánh giá riêng.
- **Cập nhật theo lô, L05-4-01–11.** Đảo thứ tự hai lượt làm giá trị TD tại Nóng khác nhau \(1{,}36\). Ý tưởng giữ nguyên bảng trong một lượt quét cho cập nhật đầu tại Mát bằng \(7/8\), tiếp theo là listing và chạy tay với hai loại mục tiêu.

Các điều kiện cần giữ khi dựng những trang này:

- **L05-3-11–14:** Phân biệt mục tiêu TD dùng bảng đang học với mục tiêu lý tưởng dùng giá trị thật. Điều kiện hội tụ gồm tính Markov, dữ liệu theo chính sách, cập nhật vô hạn lần ở từng trạng thái và hai điều kiện Robbins–Monro theo từng trạng thái.
- **L05-4-07–11:** Với Monte Carlo theo lô, điều kiện trong ghi chú là \(0<\alpha n(s)<2\). Với TD theo lô, \(0<\alpha n(s)\leq1\) là điều kiện đủ.
- **L05-4-09–10:** Trên hai lượt xe đua, sai số của Monte Carlo lần ghé đầu là \(0{,}79\) và \(0{,}31\), của TD theo lô là \(2{,}18\) và \(1{,}52\). Với A–B, chỉ cần một dòng kết quả \(V_{\mathrm{MC}}(\mathrm A)=0\), \(V_{\mathrm{TD}}(\mathrm A)=3/4\), kèm điều kiện Markov để giải thích vì sao TD được kỳ vọng tốt hơn trên dữ liệu mới.

Không có căn cứ kết luận TD luôn tốt hơn Monte Carlo.

### 3.10. Câu hỏi và bài tập — L05-2-19–20, L05-3-15–16, L05-4-12–15

**Đúng bố trí.** Mạch 2 có câu hỏi nhanh và bài tập riêng không in lời giải. Mạch 3 có cấu trúc tương ứng. Bài tổng hợp và lời giải đặt ở cuối mạch 4.

L05-2-20 sử dụng lại xe đua, đưa thêm lượt 3 có hai tự chuyển. Tôi tính lại được kết quả cuối là \((15/8;-9/4)\). Kết quả này dùng để kiểm storyboard, không cần đưa lên mặt trang bài tập.

**Kết luận về NT-RL-14.** Không có bước lớn nào bị đảo hoặc thiếu trong bản đồ bài. Điểm trừ của **Mạch dẫn dắt** tập trung ở thứ tự giải thích khái niệm bên trong các bước 4, 5 và 8.

---

## 4. Góp ý chi tiết theo góc nhìn sinh viên

### 4.1. Làm rõ ngay thứ đang được ước lượng

**L05-2-00–01 — Ý đồ của mạch, Mạch dẫn dắt**

Bốn khóa hiện tại đều là kiến thức thu được, đúng NT-RL-18. Tuy nhiên, chúng nghiêng về các kết quả thống kê. Sinh viên chưa nhìn thấy rõ thao tác cốt lõi là chọn một lợi tức từ mỗi lượt có ghé trạng thái cần đánh giá.

Khóa cuối “giảm theo căn bậc hai số mẫu” cũng có thể bị đọc thiếu ý tỉ lệ nghịch.

Đề nghị bốn khóa sau cho **L05-2-00**:

- Mỗi lượt có ghé trạng thái góp một mẫu đầu tiên.
- Trung bình các mẫu đầu tiên ước lượng không chệch giá trị.
- Bước học \(1/n\) cho trung bình mẫu.
- Độ lệch chuẩn tỉ lệ nghịch với căn bậc hai số mẫu.

Giữ nguyên cấu trúc tiêu đề và dòng khóa, không thêm câu dẫn.

Ở **L05-2-01**, thay câu nối hiện tại bằng:

> Mô hình đếm sai \(2{,}18\) ở Mát. Mỗi lượt đã cung cấp lợi tức để ước lượng trực tiếp giá trị.

Câu dưới công thức nên ghi rõ điều kiện đang ở trạng thái nào.

> Khi xe ở \(s\) tại bước cố định \(t\), lợi tức có kỳ vọng \(v_\pi(s)\).

Như vậy cũng tránh cách đọc kỳ vọng vô điều kiện bằng một đại lượng còn phụ thuộc trạng thái ngẫu nhiên.

### 4.2. Dùng cùng một hình để phân biệt lần ghé, lần ghé đầu và mọi lần ghé

**L05-2-02–04 — Trực quan hóa, Hiểu trực quan thuật toán**

L05-2-03 có phi ví dụ đúng yêu cầu. Mát tại \(t=2\) vẫn là một lần ghé hợp lệ, chỉ vi phạm thuộc tính sớm nhất. Nên giữ nguyên lựa chọn này.

Điểm chưa tốt nằm ở L05-2-04. Bảng đang tách Mát thành hai cột theo lượt nhưng gộp Nóng của hai lượt vào một cột. Hai giá trị \(-10\) đứng cạnh nhau khiến sinh viên khó xác định chúng thuộc cùng lượt hay khác lượt.

**Hình đề xuất cho L05-2-04**

Vẽ hai dải ngang cùng tỷ lệ thời gian.

- Dải lượt 1 gồm Mát, Nóng, Mát, Nóng, Quá nhiệt. Ghi các lợi tức tương ứng \(7/4,-1/2,-3,-10\).
- Dải lượt 2 gồm Mát, Mát, Nóng, Quá nhiệt. Ghi các lợi tức \(-1/2,-3,-10\).
- Khoanh nền vàng các lần ghé đầu tiên. Dùng viền đứt cho những lần vẫn đóng góp mẫu nếu chọn mọi lần ghé.
- Dưới hình, ghi tổng số mẫu theo từng quy tắc. Mát có hai hoặc bốn mẫu, Nóng có hai hoặc ba mẫu.

Nếu giữ bảng, nên tách Nóng thành hai cột tương ứng hai lượt.

Thay câu giới thiệu hai quy tắc bằng:

> Mỗi lượt có ghé trạng thái góp một lợi tức đầu tiên hoặc tất cả lợi tức tại trạng thái đó.

Giới thiệu \(t_k\) ngay khi dùng lần đầu ở L05-2-04, hoặc chuyển ký hiệu này sang L05-2-05.

### 4.3. Làm nhìn thấy được tính Markov trong chứng minh

**L05-2-05–06 — Cân bằng trực giác–chứng minh, Trực quan hóa, Liên kết ví dụ–toán**

Đây là chỗ đáng đầu tư nhất của nửa đầu mạch.

Sinh viên vừa thấy hai lợi tức rất khác nhau của Mát, \(7/4\) và \(-3\). Ngay sau đó, mệnh đề khẳng định cả hai loại lợi tức có cùng kỳ vọng. Nếu chỉ có công thức, sinh viên dễ hiểu nhầm rằng hai lợi tức quan sát được phải xấp xỉ nhau.

**Hình đề xuất cho L05-2-05**

Dùng chính hai lượt đang có, tập trung vào lần ghé Mát thứ hai.

- Lượt 1 có quá khứ Mát → Nóng → Mát, đến Mát tại \(t=2\).
- Lượt 2 có quá khứ Mát → Mát, đến Mát tại \(t=1\).
- Căn hai nút Mát này thẳng hàng theo chiều dọc.
- Làm nhạt phần quá khứ. Sau mỗi nút Mát, vẽ cùng một sơ đồ phân nhánh tương lai, ghi “cùng phân phối”.
- Giữ riêng con số đã quan sát và giá trị kỳ vọng \(24/17\).

Câu trực quan có thể viết:

> Hai lịch sử khác nhau cùng kết thúc ở Mát. Với chính sách cố định, phần tương lai có cùng phân phối.

Hình này giải thích một thời điểm ghé ngẫu nhiên bằng chính dữ liệu sinh viên vừa đọc.

**L05-2-06** nên dành cho ba ý chứng minh:

1. Lịch sử tới thời điểm đang xét xác định được đây có phải lần ghé thứ \(k\).
2. Tính Markov cho kỳ vọng của phần tương lai tại trạng thái ấy.
3. Cộng theo các thời điểm có thể xảy ra rồi chia cho xác suất có lần ghé thứ \(k\).

Nếu giữ công thức có hàm chỉ báo, chú giải ngay trên trang rằng hàm chỉ báo nhận 1 khi biến cố xảy ra và 0 khi không xảy ra. Có thể thay công thức hiện tại bằng dòng kết quả sau khi cộng để sinh viên thấy rõ phép chia cuối cùng.

\[
\mathbb E_\pi[G_{t_k}\mathbf1\{N_e(s)\ge k\}]
=v_\pi(s)\Pr_\pi(N_e(s)\ge k).
\]

Không cần đưa toàn bộ chứng minh trong ghi chú lên trang.

### 4.4. Giải thích vì sao chọn lần ghé đầu tiên

**L05-2-04–07 — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán**

Mệnh đề L05-2-05 áp dụng cho mọi lần ghé thứ \(k\). Sinh viên có lý do chính đáng để thắc mắc tại sao thuật toán lại bỏ đi hai mẫu đã tính được.

L05-2-07 đã nói đến sự độc lập giữa các lượt, nhưng phải tới L05-2-17 mới nói đến sự phụ thuộc trong cùng lượt. Khoảng cách mười trang làm yếu lý do lựa chọn thuật toán.

Đề nghị chuyển trực giác về phần đuôi chung lên **L05-2-04**.

**Hình đề xuất**

Trên dải lượt 1, vẽ hai dấu ngoặc:

- Dấu ngoặc thứ nhất bắt đầu từ Mát ở \(t=0\), phủ bốn phần thưởng \(2,1,2,-10\).
- Dấu ngoặc thứ hai bắt đầu từ Mát ở \(t=2\), phủ hai phần thưởng \(2,-10\).
- Tô nhẹ vùng giao nhau, ghi “phần thưởng dùng chung”.

Câu kết:

> Hai lợi tức của Mát cùng chứa phần thưởng cuối lượt nên các mẫu trong lượt có thể phụ thuộc nhau.

Sang **L05-2-07**, giữ hình hai lượt và trục số. Thay câu so sánh với Bài 04 bằng câu gắn trực tiếp tính chất với thuật toán:

> Chọn lần ghé đầu tiên giúp mỗi lượt độc lập đóng góp đúng một mẫu cho Mát.

Liên hệ thực tế có thể đặt ở đây bằng một dòng ngắn, thay một câu đang lặp ý:

> AlphaGo cũng lấy các thế cờ huấn luyện từ những ván riêng.

Cần tránh suy diễn rằng AlphaGo sử dụng đúng thuật toán Monte Carlo lần ghé đầu tiên dạng bảng. Điểm tương đồng ở đây là cách lấy mẫu từ các lượt riêng.

### 4.5. Gắn trục số với công thức cập nhật

**L05-2-07–09 — Trực quan hóa, Liên kết ví dụ–toán**

L05-2-08 là trang có công thức tốt nhất mạch. Bốn thành phần đã có nhãn và có phép thay số. Có thể làm tốt hơn bằng cách cho sinh viên nhìn thấy phép trừ và phép nhân ngay trên trục số.

**Hình đề xuất cho L05-2-07**

Trên cùng một trục, từ trái sang phải đặt:

- Mục tiêu mới \(-1/2\), màu tím.
- Giá trị sau cập nhật \(5/8\), màu xanh giá trị.
- Giá trị thật \(24/17\), vạch đứng mảnh.
- Giá trị cũ \(7/4\), màu xanh giá trị.

Vẽ một mũi tên từ \(7/4\) tới \(-1/2\), ghi sai lệch \(-9/4\). Bên dưới, vẽ mũi tên ngắn bằng một nửa, kết thúc ở \(5/8\), ghi mức điều chỉnh \(-9/8\).

Đến L05-2-08, dùng đúng các màu và vị trí tương ứng trong phép thay số.

Hình này còn cho thấy một điều sư phạm quan trọng. Sau lượt 1, sai số ở Mát khoảng \(0{,}34\). Sau lượt 2, sai số tăng lên \(0{,}79\). Ước lượng không chệch vẫn có thể xa giá trị thật hơn sau khi nhận thêm một mẫu.

Không cần đưa thêm một định lý về hiện tượng này. Có thể cho hai khoảng cách xuất hiện dần trên hình.

**L05-2-08** còn một khác biệt giữa phần giải thích của người viết và mặt trang. Người viết dự kiến nói mục tiêu là số tính từ dữ liệu, nhưng chú giải hiện chỉ ghi tên “mục tiêu”.

Thay chú giải bằng:

> (3) mục tiêu cập nhật (update target), tính từ dữ liệu.

Đồng thời thay câu “Ô đi phần \(\alpha\) quãng đường tới mục tiêu” bằng:

> Giá trị mới dịch chuyển về mục tiêu theo bước học \(\alpha\).

### 4.6. Chứng minh ngắn vì sao bước học \(1/n\) cho trung bình mẫu

**L05-2-09 — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán**

Trang hiện tại phát biểu đúng quan hệ tổng quát–riêng. Tuy nhiên, với sinh viên mới học, công thức có thể được tiếp nhận như một quy tắc phải nhớ.

Đề nghị dùng một cụm công thức hiển thị hai dòng:

\[
\begin{aligned}
V_n(s)&=\frac{(n-1)V_{n-1}(s)+g_n(s)}n\\
&=V_{n-1}(s)+\frac1n[g_n(s)-V_{n-1}(s)].
\end{aligned}
\]

Câu dẫn:

> Tại mỗi trạng thái, trung bình cũ đại diện cho \(n-1\) mẫu. Mẫu mới là \(g_n(s)\).

Sau đó giữ phép đối chiếu hai bước học trên xe đua. Nên ghi rõ bảng bắt đầu từ giá trị không và dùng quy tắc lần ghé đầu tiên.

Phi ví dụ bước học bằng 2 rất tốt vì chỉ vi phạm miền đã quy định. Có thể thay câu dài bằng một đường số nhỏ ngay dưới bảng, đánh dấu \(0\), \(7/4\), \(7/2\), cho thấy giá trị cập nhật vượt mục tiêu.

Nếu không đủ diện tích, ưu tiên phép biến đổi hai dòng và giữ phi ví dụ bằng chữ.

### 4.7. Hoàn chỉnh khung khái niệm mục tiêu Monte Carlo

**L05-2-08–10 — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán**

Cặp ví dụ và phi ví dụ ở L05-2-10 được chọn đúng. Chỉ giữ \(R_1=2\) vi phạm việc gom phần thưởng tới hết lượt.

Có hai điều cần làm rõ hơn.

- Mục tiêu Monte Carlo là một trường hợp cụ thể của mục tiêu cập nhật \(Y\).
- Khi tính mục tiêu Monte Carlo, thuật toán không đọc bảng giá trị đang học. Đây là cơ sở để hiểu sự khác nhau với TD ở mạch kế tiếp.

Đề nghị câu định nghĩa:

> Mục tiêu Monte Carlo là lợi tức từ lần ghé đang xét tới hết lượt. Mục tiêu này không dùng bảng giá trị đang học.

**Hình đề xuất cho L05-2-10**

Giữ cùng một dải phần thưởng ở hai khung. Khung trái dùng cả bốn phần thưởng, có dấu ngoặc từ đầu tới cuối và kết quả \(7/4\). Khung phải chỉ giữ phần thưởng đầu bằng 2, ba phần thưởng còn lại làm nhạt.

Nên bỏ con số kỳ vọng \(3/2\) khỏi hình nếu chưa trình bày cách tính nó. Hai khung đã đủ để kiểm tra thuộc tính của định nghĩa. Việc số 2 khác \(7/4\) tự nó chưa phải lý do xác định phi ví dụ.

### 4.8. Làm cho hai chiều duyệt của thuật toán trở nên hiển nhiên

**L05-2-11–14 — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán**

Điểm mạnh của listing là chia hàm đúng theo hai công việc. Tuy nhiên, chiều duyệt ngược và chiều duyệt xuôi mới được viết bằng chỉ số vòng lặp.

Có một lỗi rất dễ xảy ra khi sinh viên tự cài đặt. Nếu vừa tính lợi tức ngược vừa đánh dấu trạng thái lần đầu nhìn thấy, em sẽ chọn lần ghé cuối cùng theo thời gian.

**Hình đề xuất cho L05-2-12**

Thay dòng liệt kê bốn lợi tức bằng một dải nhỏ có hai mũi tên ngược chiều.

- Hàng trên là Mát, Nóng, Mát, Nóng, Quá nhiệt.
- Mũi tên từ phải sang trái mang các kết quả \(-10,-3,-1/2,7/4\), chú thích “Tính lợi tức”.
- Mũi tên từ trái sang phải khoanh hai vị trí đầu, chú thích “Chọn lần ghé đầu”.
- Bảng chạy tay bên dưới tiếp tục hiện từng hàng như thiết kế hiện tại.

L05-2-13 sử dụng lại khuôn đó. Lần bấm đầu tiên cho thấy tập đánh dấu đã rỗng, trong khi hai bảng vẫn giữ kết quả của lượt 1.

**L05-2-11** nên bỏ chú thích “hoặc \(\alpha\) hằng” trong hàm `CẬP-NHẬT-TRUNG-BÌNH`, hoặc ghi rõ đây là biến thể ngoài thuật toán chính. Đầu vào hiện chưa có tham số bước hằng, và dùng bước hằng nói chung không còn cho trung bình mẫu.

**L05-2-14** nên ưu tiên bốn lưu ý:

- Lượt bị cắt thiếu phần thưởng tương lai nên bị bỏ.
- Lợi tức được tính ngược từ trạng thái kết thúc.
- Việc nhận diện lần ghé đầu phải duyệt xuôi.
- Sang lượt mới, chỉ xóa tập đã ghé.

Các tên hàm cài đặt có thể giữ trong tài liệu thực hành. Trang chiếu nên dành dung lượng cho những lỗi có thể làm thuật toán tính sai.

### 4.9. Tách rõ ba kết quả thống kê

**L05-2-15–16 — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán**

L05-2-15 hiện chứa ba kết quả quan trọng và một phản ví dụ trong cùng một trang. Công thức đúng nhưng sinh viên chưa thấy kết quả nào xuất phát từ giả thiết nào.

Cần làm rõ ba quan hệ:

- **Không chệch** xuất phát từ kỳ vọng đúng của từng mẫu và tính tuyến tính của kỳ vọng.
- **Phương sai chia cho số mẫu** sử dụng tính độc lập của mẫu giữa các lượt.
- **Hội tụ hầu chắc chắn** sử dụng xác suất ghé dương để có vô hạn mẫu và luật mạnh số lớn cho trung bình mẫu.

Theo Định lý 05.12 trong ghi chú, phải bổ sung điều kiện các lượt có cùng phân phối trạng thái đầu. Nếu điều kiện này đã có ở mặt trang mở đầu thì có thể viện dẫn ngắn. Bản đồ chung hiện chưa xác nhận rõ điều đó.

Đề nghị **L05-2-15** dùng hai dòng công thức như hiện tại, kèm phần chữ cô đọng:

> **Giả thiết:** Các lượt độc lập, cùng phân phối khởi đầu, kết thúc hầu chắc chắn và có xác suất ghé \(s\) dương.
>
> Mỗi lượt có ghé góp một mẫu độc lập. Luật mạnh số lớn cho số mẫu tăng vô hạn và trung bình hội tụ.

Chú giải trực tiếp \(\sigma^2(s)\) là phương sai một mẫu, \(n\) là số mẫu tại trạng thái đang xét. Nên ghi rõ định lý áp dụng cho trung bình mẫu.

Ở **L05-2-16**, giá trị \(9688/1649\) đòi hỏi giải hệ mômen bậc hai trong Ví dụ 05.7. Việc đưa riêng phân số này lên trang khiến sinh viên phải chấp nhận một kết quả trung gian khó kiểm.

Đề nghị dùng dữ kiện đã phân tích từ mô hình thật và tập trung vào con số mà sinh viên có thể tự tính:

\[
\operatorname{Var}(V_n(\mathrm M))
=\frac{3{,}882}{n}.
\]

\[
\frac{3{,}882}{389}\approx0{,}00998<0{,}01.
\]

**Hình đề xuất cho L05-2-16**

Vẽ ba cột ngang biểu diễn độ lệch chuẩn tại Mát. Dùng các cặp số \(1\) mẫu và \(1{,}97\), \(100\) mẫu và \(0{,}197\), \(400\) mẫu và \(0{,}0985\). Kẻ một vạch ở \(0{,}1\).

Sinh viên sẽ thấy ngay vì sao giảm độ lệch chuẩn một nửa đòi hỏi số mẫu tăng gấp bốn.

Câu kết cần tránh cách hiểu 389 lượt bảo đảm sai số thực tế nhỏ hơn \(0{,}1\).

> Cần ít nhất 389 lượt để độ lệch chuẩn của ước lượng tại Mát không vượt quá \(0{,}1\).

### 4.10. Tách hai lựa chọn đang bị gộp ở trang đánh giá

**L05-2-17 — Mạch dẫn dắt, Trực quan hóa, Cân bằng trực giác–chứng minh**

Đây là trang cần sửa nhiều nhất.

Hai câu đầu nói về việc chọn mọi lần ghé. Công thức tiếp theo nói về cách gán trọng số với bước học hằng. Dòng cuối đưa ra phương sai giới hạn \(1{,}29\), vốn được suy ra cho các mẫu độc lập.

Theo thứ tự hiện tại, sinh viên có thể hiểu \(1{,}29\) là phương sai giới hạn của Monte Carlo mọi lần ghé. Ghi chú không đưa ra bảo đảm đó.

Đây cũng là trang đang giới thiệu đồng thời hai thay đổi độc lập, gây khó cho yêu cầu mỗi trang một phần tử mới.

**Phương án bố trí lại, giữ nguyên 21 trang của mạch**

Gộp **L05-2-02 và L05-2-03** thành một trang định nghĩa với hình hai khung. Hình hiện có ở L05-2-03 đã đủ để minh họa cả định nghĩa lẫn trường hợp vi phạm thuộc tính sớm nhất.

Phần chữ khả thi cho trang gộp:

> Một lần ghé (visit) là bước trước khi kết thúc mà xe ở trạng thái đang xét.
>
> Lần ghé đầu tiên (first visit) là lần sớm nhất trong lượt.

Hai khung của hình ghi thời điểm và chỉ ra lần ghé hợp lệ, lần ghé sau. Cần giữ ký hiệu \(t_1\) trên hình hoặc ở trang so sánh kế tiếp.

Dùng vị trí vừa giải phóng để tách **L05-2-17** thành hai trang.

#### Trang thứ nhất — Hội tụ của Monte Carlo mọi lần ghé

Vẽ lại hai đoạn lợi tức chung phần đuôi của lượt 1. Cạnh hình ghi số mẫu Mát sau hai lượt, lần ghé đầu tiên có hai mẫu và mọi lần ghé có bốn mẫu.

Nội dung:

> Với bước học \(1/n\), mọi lần ghé vẫn hội tụ nếu thỏa giả thiết trước và số lần ghé có kỳ vọng hữu hạn.
>
> Các mẫu trong một lượt có thể phụ thuộc nhau.

Ý tưởng chứng minh có thể diễn đạt ngắn rằng tổng lợi tức và tổng số mẫu đều được cộng theo những lượt độc lập. Khi cần giữ trần 40 âm tiết của trang có hình, ưu tiên thay câu thứ hai bằng chú thích trên phần đuôi chung.

#### Trang thứ hai — Ảnh hưởng của bước học hằng

Giữ công thức trọng số. Gắn trực tiếp tên và giá trị vào từng đoạn của thanh hiện có.

- Một phần tư cho giá trị ban đầu bằng 0.
- Một phần tư cho mẫu đầu \(7/4\).
- Một nửa cho mẫu sau \(-1/2\).

Dòng thay số:

\[
\frac14\cdot0+\frac14\cdot\frac74+
\frac12\left(-\frac12\right)=\frac3{16}.
\]

Kết quả này nối thẳng với hàng thứ hai của L05-2-09.

Nếu ưu tiên giải thích phương sai giới hạn, thay công thức khai triển tổng quát bằng phép tính trọng số trên hình và dùng dòng hiển thị còn lại cho:

\[
\lim_{n\to\infty}\operatorname{Var}(V_n)
=\frac{\alpha\sigma^2}{2-\alpha}
\approx1{,}29.
\]

Phần chữ phải xác định cấu hình đang xét là lần ghé đầu tiên, các mẫu độc lập, bước học hằng \(1/2\).

Câu kết phù hợp:

> Mẫu mới luôn giữ một nửa trọng số, nên ước lượng tiếp tục dao động.

Cách chia này giữ nguyên tổng số trang, đồng thời làm rõ khác biệt giữa **chọn mẫu nào** và **mỗi mẫu được gán trọng số bao nhiêu**.

### 4.11. Biến chi phí thành lý do cần cải tiến

**L05-2-18 — Ý đồ của mạch, Trực quan hóa**

Biểu đồ phân phối độ dài lượt đã có thông tin tốt. Vạch trung bình 8 và phần đuôi khoảng \(5{,}1\%\) làm rõ sự khác biệt giữa độ dài thường gặp và thời gian chờ trung bình.

Điểm còn thiếu là liên hệ giữa 389 lượt của trang phương sai và số chuyển cần quan sát.

Đề nghị thay câu nối bằng:

> 389 lượt từ Mát cần trung bình khoảng 3 100 bước tương tác. Mỗi cập nhật phải chờ hết lượt.

Trên biểu đồ, giữ hai cột cao nhất tại \(T=2,3\), vạch trung bình 8 và vùng đuôi dài hơn 20 bước. Ghi rõ đây là phân phối phân tích từ mô hình thật.

Câu về chi phí có thể rút thành:

> Mỗi lượt cần \(O(T)\) phép tính và bộ nhớ \(O(T+|\mathcal S|)\).

Nếu cần giữ ý nghĩa từng phần bộ nhớ, bố trí hai nhãn nhỏ cạnh hình, một cho lượt đang lưu và một cho hai bảng.

L05-3-01 khi đó có thể dùng cùng lượt 1 để cho thấy vị trí cập nhật sau chuyển thứ tư so với sau từng chuyển. Mối liên hệ giữa hai mạch sẽ rất tự nhiên.

### 4.12. Sửa phạm vi của câu hỏi không chệch

**L05-2-19 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh**

Câu hỏi hiện tại là:

> Từ \(V_0=0\), cấu hình nào không chệch ở mọi số lượt?

Định lý L05-2-15 phát biểu không chệch theo số mẫu \(n\ge1\). Câu hỏi lại chuyển sang số lượt, không chỉ rõ trạng thái.

Với một trạng thái có thể chưa từng được ghé sau một số lượt hữu hạn, bảng vẫn giữ giá trị khởi tạo trên biến cố chưa có mẫu. Khi đó không thể áp dụng nguyên văn kết quả không chệch theo số mẫu để kết luận cho mọi số lượt.

Ở xe đua, Mát luôn được ghé vì là trạng thái đầu. Chính điều này làm đáp án dự kiến có căn cứ.

Đề nghị sửa câu hỏi thành:

> **Câu hỏi:** Tại Mát, từ \(V_0=0\), cấu hình nào được bảo đảm không chệch sau mỗi số lượt dương?

Giữ bốn lựa chọn.

Lời giải hiện dần nên giải thích vì sao B và C không có cùng bảo đảm với A.

> **Lời giải:** A. B còn giữ trọng số của giá trị ban đầu. Với C, số mẫu trong mỗi lượt là ngẫu nhiên.

Có thể đưa phép tính hiện tại thành một công thức hiển thị:

\[
\mathbb E[V_2(\mathrm M)]
=\left(1-\frac14\right)\frac{24}{17}
=\frac{18}{17}.
\]

Cần phân biệt hai lập luận về C. Các mẫu phụ thuộc nhau khiến chứng minh phương sai bằng \(\sigma^2/n\) không còn áp dụng trực tiếp. Khả năng chệch hữu hạn còn liên quan tới việc lấy tỉ số giữa tổng lợi tức và số mẫu ngẫu nhiên. Chỉ nói các mẫu phụ thuộc nhau chưa đủ để chứng minh có độ chệch.

### 4.13. Giữ bài tập cuối mạch và làm đề tự đủ dữ kiện

**L05-2-20 — Liên kết ví dụ–toán**

Lượt 3 có hai tự chuyển nên kiểm tra đúng lỗi sinh viên dễ mắc. Việc yêu cầu chạy lượt 3 rồi lượt 1 cũng buộc sinh viên phân biệt tập đã ghé trong lượt với bộ đếm tích lũy.

Nên ghi lại hệ số chiết khấu \(1/2\) bằng cách thay câu nối:

> Xe chạy theo chính sách chọn đều với \(\gamma=1/2\). Lượt 3 có hai tự chuyển.

Giữ nguyên yêu cầu ghi từng cập nhật và không đưa lời giải lên mặt trang.

---

## 5. Kiểm các yêu cầu chung của tác giả

### Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế

**L05-2-02–07 — Từ lý thuyết đến thuật toán.** Khái niệm lần ghé có định nghĩa, ví dụ, phi ví dụ và tính chất tốt. Phần liên hệ thực tế chưa hiện rõ. Có thể dùng lại việc AlphaGo lấy mẫu từ các ván riêng ở L05-2-07.

**L05-2-08–10 — Hiểu trực quan thuật toán.** Bước học có miền, ví dụ hợp lệ, phi ví dụ vượt miền và trường hợp riêng \(1/n\). Mục tiêu Monte Carlo có phi ví dụ tốt, nhưng cần nói rõ việc tính từ dữ liệu và không đọc bảng đang học.

**L05-2-15–19 — Cân bằng trực giác–chứng minh.** Hai khái niệm không chệch và hội tụ hầu chắc chắn được đặt tên cạnh công thức, nhưng còn thiếu diễn giải bằng lời. Ví dụ chỉ giữ mẫu đầu tiên nên được gắn với trường hợp lợi tức có phương sai dương, chẳng hạn chính Mát trong xe đua. Khi đó có thể nói chính xác rằng ước lượng này không hội tụ về giá trị thật.

### Ranh giới Bài 02–04 và giả thiết

**L05-2-01, L05-2-06–07:** Đúng chủ trương nhắc lại kiến thức trước. Không cần thêm trang định nghĩa \(v_\pi\), Bellman, \(T_\pi\), tính co hoặc đánh giá chính sách lặp.

**L05-2-05–06:** Cần giữ tính Markov của trạng thái và chính sách cố định trên trạng thái. Tính độc lập của các lượt chưa đủ để thay thế tính Markov trong mệnh đề về lần ghé.

**L05-2-14–15:** Phải tách thao tác bỏ lượt bị cắt khỏi giả thiết của định lý. Định lý nói về những lượt kết thúc hầu chắc chắn. Việc chủ động cắt rồi bỏ các lượt dài không mặc nhiên bảo toàn phân phối lợi tức của bài toán ban đầu.

**L05-2-17:** Điều kiện kỳ vọng hữu hạn của số lần ghé là điều kiện bổ sung cho định lý mọi lần ghé. Phải giữ các giả thiết trước và quy tắc trung bình mẫu.

### Tên gọi, câu đủ nghĩa và mật độ

**L05-2-03 — Mạch dẫn dắt.** Cụm “Kiểm định nghĩa trên hai lượt” đứng riêng chưa cho biết kết quả cần quan sát. Thay bằng câu “Hai lần ghé Mát có thể xảy ra ở hai bước liên tiếp.” hoặc để hình đảm nhiệm khi gộp trang.

**L05-2-04–06 — Liên kết ví dụ–toán.** Giải thích \(t_k\) tại lần dùng đầu, gọi tên hàm chỉ báo và phân biệt thời điểm ghé với số thứ tự lần ghé.

**L05-2-08 — Trực quan hóa.** Giữ bốn nhãn thành phần của công thức. Nếu dựng bằng các số trong ngoặc, dùng chú giải tại chỗ, tránh biến chúng thành huy hiệu số trang trí.

**L05-2-11–14 — Từ lý thuyết đến thuật toán.** Tên thuật toán được viết đầy đủ trước tên rút gọn. Tên hàm cài đặt nên được giải thích qua công việc của hàm hoặc chuyển về tài liệu thực hành.

**L05-2-06, L05-2-11, L05-2-18–19 — Liên kết ví dụ–toán.** Có nguy cơ vượt giới hạn bốn ký hiệu nội dòng. Riêng L05-2-11 đã có \(v_\pi,\pi,\gamma,M,V,N\) trong phần chữ ngoài listing. Có thể viết đầu vào, đầu ra bằng tên đại lượng tiếng Việt và giữ ký hiệu trong chữ ký thủ tục.

Các trang L05-2-08, L05-2-15 và L05-2-17 đã gần trần âm tiết theo ước lượng storyboard. Các đề xuất trên là thay chữ và bố trí lại nội dung. Cần kiểm bằng `deck_lint.py` sau khi dựng, nhất là nhãn hình dài hơn năm âm tiết. Chưa có đủ deck và tệp kiểm định để xác nhận trung vị toàn bài.

---

## 6. Thứ tự ưu tiên chỉnh storyboard

### Ưu tiên cao — sửa trước khi vẽ hình

1. **L05-2-15, L05-2-17, L05-2-19:** Chốt phạm vi từng định lý, số mẫu, số lượt và hai trục lựa chọn. Đây là nhóm có nguy cơ gây hiểu sai kiến thức.
2. **L05-2-02–04, L05-2-17:** Gộp trang định nghĩa với hình ví dụ và phi ví dụ, dành một trang tách đánh giá mọi lần ghé khỏi đánh giá bước học hằng.
3. **L05-2-05–07:** Vẽ hai lịch sử cùng đi đến Mát và phần đuôi chung của hai lợi tức. Hai hình này giải thích vì sao thuật toán có cơ sở và vì sao chọn mẫu đầu tiên.

### Ưu tiên tiếp theo — làm cho sinh viên tự chạy được thuật toán

4. **L05-2-07–09:** Dùng chung một trục số cho giá trị cũ, mục tiêu, sai lệch và giá trị mới. Thêm phép biến đổi trung bình gia tăng.
5. **L05-2-11–14:** Vẽ hai chiều duyệt, làm rõ những gì được xóa và những gì được giữ khi sang lượt mới.
6. **L05-2-16–18:** Nối phương sai một mẫu, 389 lượt và khoảng 3 100 bước tương tác thành một lập luận về chi phí.

### Những phần nên giữ

- **L05-2-00:** Khuôn trang tiêu đề mạch theo NT-RL-18.
- **L05-2-03, L05-2-10:** Lựa chọn phi ví dụ chỉ vi phạm một thuộc tính.
- **L05-2-08:** Công thức có nhãn và phép thay số trên chính ví dụ chung.
- **L05-2-11–13:** Listing chia hàm, chạy tay ngay sau listing và hiện từng hàng.
- **L05-2-20:** Bài tập có tự chuyển và không in lời giải.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Các đề xuất đều có thể thực hiện trong giới hạn 72 trang, giữ một ví dụ chung, không bổ sung định nghĩa của Bài 02–04 và không mở thêm vòng thuật toán đầy đủ cho các cải tiến.

## 8. Bảng điểm

Điểm dưới đây đánh giá storyboard hiện tại, trước khi áp dụng các đề xuất.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên thấy nhu cầu dùng lợi tức trực tiếp, nhưng L05-2-00–01 chưa tự nối đầy đủ giới hạn của mô hình đếm với bài toán cần giải. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được thuật toán và lý do lấy trung bình, nhưng hai chiều duyệt ở L05-2-11–13 cùng lý do chọn mẫu đầu ở L05-2-04–07 còn cần tự nối. |
| Mạch dẫn dắt | 8 | Mốc 8. Vòng NT-RL-14 đầy đủ, còn chuyển ý thiếu liền mạch ở L05-2-08–10 và sự lẫn hai lựa chọn ở L05-2-17. |
| Trực quan hóa | 8 | Mốc 8. Hình và bảng chạy tay mang ý chính, nhưng chứng minh L05-2-06, hai chiều duyệt L05-2-12 và cấu trúc trọng số L05-2-17 chưa tự giải thích bằng hình. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Phép cập nhật gắn tốt với xe đua, còn các số \(9688/1649\), \(1{,}29\) và phạm vi số mẫu ở L05-2-15–19 phải suy đoán hoặc tra nguồn. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. L05-2-06 có ý tưởng chứng minh tốt, nhưng L05-2-09 và L05-2-15–17 còn thiếu lý do cho trung bình gia tăng, phương sai và hội tụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Tính chất lợi tức dẫn tới cập nhật và listing khá rõ, còn thiếu liên kết trực tiếp giữa phần đuôi chung, phép thử lần ghé và hai pha duyệt ở L05-2-04–14. |
