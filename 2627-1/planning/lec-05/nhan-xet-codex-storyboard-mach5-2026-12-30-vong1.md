# Nhận xét của Codex: storyboard mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 10 trang (L05-4-13, L05-4-15, L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-5-00). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo góp ý storyboard Bài 05 — Mạch 5. Tổng kết

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến của `L05-5-00`–`L05-5-07`. Những điều phải tra lại ghi chú bài giảng được để sang phần phân tích.*

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của một chính sách khi chỉ có các lượt do chính sách ấy sinh ra và không biết hàm động lực của môi trường. Em đã học ba cách sửa bảng giá trị, nhưng mỗi cách dùng dữ liệu khác nhau và có những giới hạn riêng. Phần tổng kết giúp em nối ba cách đó vào một quy tắc chung, rồi chọn cách phù hợp với dữ liệu đang có.

### 1.2. Các phương pháp

#### Monte Carlo lần ghé đầu tiên — `L05-5-01`–`L05-5-04`

**Ý tưởng.** Dùng lợi tức thực sự quan sát được sau lần đầu tiên ghé một trạng thái để ước lượng giá trị của trạng thái đó.

Em hiểu cách làm như sau.

1. Thu thập các lượt độc lập do chính sách cần đánh giá sinh ra.
2. Chờ mỗi lượt kết thúc.
3. Với mỗi trạng thái, lấy lợi tức sau lần đầu tiên ghé trạng thái ấy trong lượt.
4. Lấy trung bình các mẫu thu được để sửa bảng giá trị.
5. Dừng khi đã dùng hết số lượt cho trước.

Cách này có cơ sở vì lợi tức sau lần ghé có kỳ vọng bằng giá trị cần tìm khi trạng thái có tính Markov và chính sách cố định. Khi có thêm mẫu độc lập, phương sai của trung bình giảm.

So với cách dùng hàm động lực, phương pháp này lấy thông tin trực tiếp từ các lượt quan sát được.

**Chưa kể lại được.** Vì sao việc chọn lần ghé đầu giúp có các mẫu độc lập và vì sao lựa chọn bước học trên bảng cho đúng trung bình mẫu — **không rút ra được từ trang chiếu** `L05-5-01`, `L05-5-02`.

#### Sai phân thời gian TD(0) — `L05-5-01`–`L05-5-04`

**Ý tưởng.** Sau mỗi chuyển, dùng thông tin vừa nhận được và giá trị đang ước lượng ở trạng thái kế tiếp để sửa giá trị ở trạng thái vừa rời.

Em hiểu cách làm như sau.

1. Quan sát một chuyển của môi trường.
2. Lập mục tiêu từ phần thưởng và giá trị của trạng thái kế tiếp.
3. So sánh mục tiêu với giá trị đang ghi ở trạng thái vừa rời.
4. Sửa một phần sai lệch đó.
5. Tiếp tục ngay với chuyển tiếp theo.

Monte Carlo phải chờ hết lượt. TD(0) sửa bảng ngay sau mỗi chuyển nên có thể học sớm hơn.

Em đọc được rằng TD(0) hội tụ khi dùng bước học Robbins–Monro và cập nhật vô hạn lần. Tuy nhiên, em chưa giải thích được vì sao lấy một giá trị đang ước lượng, vốn có thể sai, để sửa một giá trị khác cuối cùng lại giúp tìm được giá trị đúng.

**Chưa kể lại được.**

- Vì sao cập nhật TD có hướng trung bình tiến về giá trị cần tìm — **không rút ra được từ trang chiếu** `L05-5-02`.
- Khi lượt bị cắt, phải xử lý giá trị ở trạng thái cuối quan sát được thế nào — **không rút ra được từ trang chiếu** `L05-5-03`–`L05-5-05`.
- Khi nào phương sai của mục tiêu TD không lớn hơn phương sai của lợi tức — **không rút ra được từ trang chiếu** `L05-5-00`–`L05-5-04`.

#### Cập nhật theo lô — `L05-5-01`–`L05-5-04`

**Ý tưởng.** Khi chỉ có một tập lượt cố định, có thể quét lại dữ liệu nhiều lần và cộng dồn thông tin để cập nhật bảng.

Em hiểu được các việc sau.

1. Chọn tập lượt đã thu thập.
2. Chọn mục tiêu Monte Carlo hoặc mục tiêu TD.
3. Quét các mẫu và cộng dồn.
4. Sửa bảng, kiểm tra mức thay đổi rồi quét lại nếu cần.
5. Với mục tiêu Monte Carlo, kết quả là trung bình mẫu. Với mục tiêu TD, kết quả liên quan đến mô hình đếm.

Cách này giúp dùng lại dữ liệu sẵn có và được giới thiệu sau hạn chế phụ thuộc thứ tự của TD(0).

**Chưa kể lại được.**

- Cộng dồn mục tiêu hay cộng dồn sai lệch, dùng bảng nào khi tính từng mục tiêu, lúc nào mới ghi bảng — **không rút ra được từ trang chiếu** `L05-5-03`.
- Vì sao cách làm ấy loại bỏ sự phụ thuộc thứ tự mẫu — **không rút ra được từ trang chiếu** `L05-5-01`, `L05-5-03`.
- Vì sao hai loại mục tiêu cho hai nghiệm khác nhau và nghiệm nào đáng tin hơn — **không rút ra được từ trang chiếu** `L05-5-02`–`L05-5-04`.

Điều làm em băn khoăn nhất là cập nhật theo lô được trình bày thành phương pháp thứ ba, nhưng lại sử dụng được cả hai mục tiêu của hai phương pháp trước.

### 1.3. Các công thức chính

#### Quy tắc cập nhật chung — `L05-5-03`

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em hiểu rằng bảng mới bằng bảng cũ cộng thêm một phần khoảng cách từ ước lượng cũ tới mục tiêu.

- \(V(s)\) là giá trị đang được sửa tại trạng thái đang xét.
- \(Y\) là mục tiêu mà phương pháp muốn đưa ước lượng tới gần.
- \(Y-V(s)\) cho biết cần sửa theo hướng nào và chênh bao nhiêu.
- \(\alpha\) quyết định sửa bao nhiêu trong phần chênh lệch ấy.

Em đọc được phép biến đổi từ công thức. Mối liên hệ giữa phép sửa từng mẫu này và phép ghi bảng sau cả lượt quét — **không rút ra được từ trang chiếu** `L05-5-03`.

#### Kỳ vọng của lợi tức sau lần ghé — `L05-5-02`

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

Em hiểu ý chính là xét những lượt có lần ghé thứ đang quan tâm, rồi lấy kỳ vọng lợi tức sau lần ghé ấy thì được giá trị của chính sách.

Ý nghĩa chính xác của \(t_k\), \(N_e(s)\), và sự khác nhau giữa thời điểm ghé với số lần ghé — **không rút ra được từ trang chiếu** `L05-5-02`.

#### Bước học và phương sai Monte Carlo — `L05-5-01`, `L05-5-02`

\[
\alpha_n=\frac1n,\qquad
\operatorname{Var}(V_n)=\frac{\sigma^2}{n}.
\]

Em hiểu rằng càng có nhiều mẫu thì bước sửa càng nhỏ và phương sai của ước lượng càng giảm.

\(n\) đếm số lượt, số lần ghé hay số mẫu được chọn riêng cho một trạng thái, và \(\sigma^2\) là phương sai của đại lượng nào — **không rút ra được từ trang chiếu** `L05-5-01`, `L05-5-02`.

#### Mục tiêu TD và kỳ vọng của nó — `L05-5-02`, `L05-5-03`

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\mathbb E_\pi[Y_t\mid s]=(T_\pi V)(s).
\]

Em đọc được mục tiêu gồm phần thưởng của chuyển vừa xảy ra và một phần giá trị đang ước lượng ở nơi đến. Kỳ vọng của mục tiêu được viết bằng toán tử đánh giá chính sách.

Vai trò chiết khấu của \(\gamma\), lý do phải giữ bảng cố định khi xét kỳ vọng và quan hệ giữa \(T_\pi V\) với \(v_\pi\) — **không rút ra được từ trang chiếu** `L05-5-02`, `L05-5-03`.

#### Hai miền bước học theo lô — `L05-5-02`

\[
0<\alpha n(s)\le1,\qquad 0<\alpha n(s)<2.
\]

Em biết điều kiện đầu dành cho TD theo lô, điều kiện sau dành cho Monte Carlo theo lô.

Vì sao cùng dữ liệu mà hai cách có thể có số mẫu khác nhau, và vì sao bước học phải xét cùng số mẫu — **không rút ra được từ trang chiếu** `L05-5-02`.

#### Nghiệm TD theo lô — `L05-5-02`

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

Em nhận ra đây là phương trình mà nghiệm của TD theo lô phải thỏa.

Ý nghĩa riêng của \(\hat r,\hat p,\hat V\), cách chúng được lấy từ dữ liệu và vì sao nghiệm này có thể khác giá trị thật — **không rút ra được từ trang chiếu** `L05-5-02`.

#### Điều kiện dừng theo lô — `L05-5-03`

\[
\max_s\alpha|\Delta(s)|\le\eta.
\]

Em đoán rằng khi mức thay đổi lớn nhất đủ nhỏ thì có thể dừng.

Đại lượng được cộng vào \(\Delta(s)\), ý nghĩa của \(\eta\) và việc điều kiện này có bảo đảm bảng đã gần giá trị thật hay chưa — **không rút ra được từ trang chiếu** `L05-5-03`.

---

## 2. Nhận định chung

**Mạch đã có đủ các thành phần của một phần tổng kết, nhưng hai bảng trung tâm hiện phù hợp để tra cứu hơn là để sinh viên tự dựng lại cách giải bài toán.**

Điểm mạnh là `L05-5-00`, `L05-5-01` và `L05-5-04` cùng hướng tới một ý thống nhất. Sinh viên phải nhận ra điểm chung của các phương pháp, hiểu sự khác nhau và lựa chọn theo điều kiện dữ liệu.

Điểm cần sửa trước hết là làm rõ hai quyết định độc lập khi thiết kế cập nhật.

- **Lấy gì làm mục tiêu?** Lợi tức quan sát được hoặc mục tiêu TD.
- **Ghi bảng lúc nào?** Sau từng mẫu được chọn hoặc sau khi quét toàn bộ tập dữ liệu.

Nếu thể hiện được hai quyết định này bằng hình, sinh viên sẽ hiểu vì sao cập nhật theo lô có thể cho hai nghiệm, đồng thời hiểu được quan hệ giữa ba mạch thuật toán.

Bài đã ở trần **72 trang, 120 phút**. Tất cả đề xuất dưới đây giữ nguyên tám trang và 13 phút của mạch 5.

## 3. Góp ý từng trang

### 3.1. `L05-5-00` — Làm rõ kiến thức thu được sau mạch

**Tiêu chí: Ý đồ của mạch.**

Trang tiêu đề tuân thủ NT-RL-18. Ba dòng khóa đều là kiến thức, không có câu dẫn và không vượt số cụm cho phép.

Điểm cần điều chỉnh là cụm “điều kiện hội tụ của từng mục tiêu”. Đối tượng hội tụ ở đây là dãy bảng ước lượng. Mục tiêu TD còn thay đổi theo bảng đang học.

Đề xuất ba dòng khóa:

- hai loại mục tiêu và hai thời điểm ghi bảng
- độ chệch, phương sai và điều kiện hội tụ của các phương pháp
- trung bình mẫu và giá trị của mô hình đếm khi cập nhật theo lô

Cách viết này chuẩn bị trực tiếp cho sơ đồ ở trang kế tiếp, đồng thời phân biệt được tính chất của mục tiêu với tính chất của thuật toán.

### 3.2. `L05-5-01` — Để hình giải thích vì sao có cải tiến

**Tiêu chí: Mạch dẫn dắt; Ý đồ của mạch; Cân bằng trực giác–chứng minh.**

Sơ đồ bốn khối và cách hiện dần là lựa chọn phù hợp nhất của mạch. Nên giữ cấu trúc ấy.

Có ba điểm cần sửa.

**Thứ nhất, khối bài toán cần được nhìn thấy rõ.** Mô tả hình hiện cho biết nền có bốn khối, nhưng chỉ đặc tả nội dung ba lớp phương pháp. Sinh viên cần nhìn thấy ngay đầu vào và điều cần tìm.

**Thứ hai, giới hạn nên nằm trên đường dẫn tới cải tiến.** Hiện các bảo đảm và giới hạn dễ được đọc thành những thuộc tính rời rạc của từng phương pháp.

**Thứ ba, hai bảo đảm đang được viết quá rộng.**

- “Monte Carlo không chệch” cần gắn với trung bình mẫu lần ghé đầu tiên và các giả thiết của Định lý 05.12. Bước học hằng không có cùng bảo đảm ấy.
- “TD cho mô hình đếm” dễ khiến sinh viên nghĩ TD dựng một mô hình. Theo Mệnh đề 05.27, TD theo lô hội tụ về **giá trị của mô hình đếm** mà không cần dựng mô hình đó trong thuật toán.

#### Hình đề xuất

Giữ chiều rộng 820 px, bốn khối và ba lần hiện dần. Mỗi khối có tên ở giữa, bảo đảm ở phía trên với viền liền, giới hạn ở phía dưới với viền đứt.

- **Khối dự đoán phi mô hình.** Vẽ các lượt quan sát đi vào một bảng giá trị còn trống. Phần hàm động lực bị che như hình mở bài.
- **Khối Monte Carlo lần ghé đầu.** Vẽ một lượt có điểm kết thúc, tô vị trí ghé đầu và đánh dấu phần đuôi tạo lợi tức. Mũi tên sang TD mang dòng “Phải chờ hết lượt”.
- **Khối TD(0).** Vẽ một chuyển, phần thưởng vừa nhận và ô giá trị nơi đến. Mũi tên sang cập nhật theo lô mang dòng “Thứ tự cập nhật ảnh hưởng kết quả”.
- **Khối cập nhật theo lô.** Vẽ một bảng giữ nguyên trong khi nhiều mẫu đi vào bảng gia số. Sau lượt quét mới có mũi tên ghi bảng. Bên dưới tách hai đầu ra “Trung bình mẫu” và “Giá trị của mô hình đếm”.

Không đưa số liệu xe đua vào hình. Mỗi lần hiện dần phải cho thấy giới hạn vừa xuất hiện được phương pháp tiếp theo xử lý như thế nào.

Câu nối hiện tại dài khoảng 20 âm tiết, vượt quy ước câu nối 12 chữ của storyboard chung. Có thể rút thành:

> Các phương pháp khác nhau ở mục tiêu và lúc ghi bảng.

Điểm chung về chính sách sinh dữ liệu được đặt trong khối bài toán.

### 3.3. `L05-5-02` — Chuyển bảng kết quả thành bảng giúp suy luận

**Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Trả lời câu hỏi trung tâm.**

Đây là trang cần sửa nhiều nhất. Bảy hàng hiện gom kết quả về kỳ vọng, phương sai, hội tụ và điểm bất động. Sinh viên có thể tìm đúng công thức nhưng khó giải thích vì sao các kết quả đi cùng nhau.

#### Các giả thiết cần làm rõ

- **Mẫu sau lần ghé thứ \(k\).** Mệnh đề 05.4 cần biến cố có lần ghé ấy có xác suất dương. Cụm “tính Markov, chính sách cố định” chưa thể hiện điều kiện này.
- **Monte Carlo lần ghé đầu.** Định lý 05.12 cần các lượt độc lập, cùng phân phối trạng thái đầu, kết thúc hầu chắc chắn và trạng thái xét có xác suất được ghé dương. Cần phân biệt số mẫu tại trạng thái với tổng số lượt.
- **Kỳ vọng mục tiêu TD.** Mệnh đề 05.20 xét bảng cố định, bằng không tại trạng thái kết thúc, trên dữ liệu theo chính sách trong môi trường Markov.
- **TD(0) với bước Robbins–Monro.** “Cập nhật vô hạn lần” cần chỉ rõ từng trạng thái. Một trạng thái bị bỏ quên có thể làm sai cả mục tiêu của trạng thái trước nó.
- **TD(0) với bước hằng.** Nên viết “Kỳ vọng có thể lệch, bảng dao động” để tránh biến hiện tượng chung thành khẳng định tuyệt đối cho mọi môi trường.
- **Hai phương pháp theo lô.** Cần cho biết \(n(s)\) đếm mẫu được sử dụng cho mục tiêu đang xét. Miền bước học của TD ở đây là điều kiện đủ theo Mệnh đề 05.27 và Nhận xét 05.28.

Các giả thiết chung của toàn bài không cần lặp nguyên văn ở từng hàng. Có thể dùng một dòng “Giả thiết:” chung, dành phần còn lại cho điều kiện riêng của từng kết quả.

#### Thiếu một đối chiếu quan trọng

`L05-5-00` hứa tổng kết độ chệch và phương sai của từng mục tiêu. `L05-5-02` chỉ có phương sai Monte Carlo.

Nên đưa trở lại kết quả của Định lý 05.21 bằng lời:

> Khi bảng đã đúng, mục tiêu TD có phương sai không lớn hơn lợi tức.

Điều kiện “khi bảng đã đúng” rất quan trọng. Chính `L05-3-15` đã kiểm tra hiểu nhầm rằng mục tiêu TD luôn có phương sai thấp hơn.

#### Cách bố trí lại

Giữ một bảng kết quả đã gộp theo quyết định của điều phối viên. Chia bằng khoảng trắng và đường phân cách thành ba nhóm, hiện dần từng nhóm.

1. **Monte Carlo.** Từ kỳ vọng của mẫu đến trung bình mẫu không chệch và hội tụ.
2. **TD(0).** Từ kỳ vọng của mục tiêu đến hướng cập nhật trung bình, điều kiện hội tụ và giới hạn khi bước hằng.
3. **Theo lô.** Hai miền bước học và hai nghiệm tương ứng.

Để giảm mật độ, nên chuyển hai kết luận về nghiệm theo lô sang cột bảo đảm của `L05-5-03`, giữ điều kiện bước học ở `L05-5-02`. Viết bằng lời các kết quả chỉ cần nhắc lại, dành công thức cho những quan hệ cần đọc từng thành phần.

Hai công thức đáng giữ nhất trên trang này là phương sai của trung bình mẫu và kỳ vọng của mục tiêu TD. Chú giải ngay cạnh chúng:

- “Phương sai một mẫu giảm theo số mẫu khi lấy trung bình.”
- “Trung bình các mục tiêu TD cho một cập nhật Bellman.”

Dòng thứ hai giúp sinh viên nhớ lại Bài 04 mà không cần định nghĩa lại toán tử Bellman hoặc chứng minh lại tính co.

### 3.4. `L05-5-03` — Phân biệt mục tiêu cập nhật với cách ghi bảng

**Tiêu chí: Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Ý đồ của mạch.**

Đây là điểm sửa có tác động lớn nhất đến khả năng tự kể lại thuật toán.

#### Vấn đề thứ nhất — Thiếu cột bảo đảm

Bảng hiện có phương pháp, mục tiêu, dữ liệu, điều kiện dừng và giới hạn. Bảo đảm được chuyển sang trang trước.

Tuy nhiên, sinh viên đang cần so sánh đồng thời một phương pháp dùng gì, làm gì, đạt được gì và gặp giới hạn nào. Việc phải nhớ lại bảy hàng ở trang trước khiến bảng phương pháp chưa tự đứng được theo TB32.

**Đề xuất:** giữ bảng phương pháp, đưa bảo đảm trở lại từng hàng. Có thể gộp dữ liệu và thời điểm dừng vào cùng một cột, dành chỗ cho bảo đảm mà không tăng số cột.

Nội dung cần có của từng hàng:

- **Monte Carlo lần ghé đầu.** Lấy lợi tức đầu tiên của mỗi trạng thái trong lượt kết thúc. Trung bình mẫu không chệch và hội tụ dưới giả thiết đã nêu. Giới hạn là phải chờ hết lượt.
- **TD(0).** Dùng phần thưởng và ước lượng nơi đến, ghi sau mỗi chuyển. Hội tụ về giá trị chính sách dưới điều kiện bước học và cập nhật đủ. Giới hạn là kết quả hữu hạn phụ thuộc thứ tự cập nhật.
- **Cập nhật theo lô.** Giữ bảng cố định khi quét, cộng sai lệch rồi ghi đồng thời. Hội tụ về trung bình mẫu hoặc giá trị của mô hình đếm tùy mục tiêu và bước học. Giới hạn là phải lưu dữ liệu và chịu sai số của tập mẫu.

Đây là nội dung cần truyền đạt để biên tập thành ô bảng ngắn, không phải đoạn văn đưa nguyên lên trang.

#### Vấn đề thứ hai — Quy tắc chung chưa diễn tả đúng cách cập nhật theo lô

Câu nối hiện viết cả ba phương pháp dùng cùng một quy tắc sửa bảng. Trong khi đó, ô mục tiêu theo lô ghi “\(G_t\) hoặc mục tiêu TD, cộng dồn”.

Sinh viên có thể hiểu rằng cần cộng các mục tiêu rồi trừ giá trị cũ một lần. Thuật toán 05.25 thực hiện phép trừ cho **từng mẫu**, sau đó mới cộng các sai lệch.

Đề xuất dùng hai công thức hiển thị, đúng trần của một trang:

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)]
\]

\[
V(s)\leftarrow V(s)+\alpha\Delta(s).
\]

Dưới công thức đầu ghi “Mỗi mẫu cho một sai lệch”. Dưới công thức sau ghi “Cộng sai lệch trên cùng bảng rồi ghi đồng thời”.

Dùng màu nhất quán với các mạch trước. Tô mục tiêu màu tím, giá trị màu xanh lục. Nối phần sai lệch của công thức đầu tới bảng gia số của công thức sau bằng hình nhiều mũi tên cùng đi vào một ô.

Hình này giải quyết trực tiếp câu hỏi sinh viên chưa kể được ở mục 1.2.

#### Vấn đề thứ ba — Điều kiện dừng chưa đầy đủ

Theo Thuật toán 05.25, cập nhật theo lô dừng khi mức thay đổi lớn nhất không vượt ngưỡng **hoặc** hết ngân sách lượt quét.

`L05-5-03` hiện chỉ ghi điều kiện thứ nhất.

Có thể thay ô công thức dài bằng câu:

> Dừng khi bảng đổi đủ ít hoặc hết số lượt quét cho phép.

Cách sửa này vừa đủ nghĩa, vừa giảm số ký hiệu nội dòng.

Cũng cần phân biệt việc dừng vì bảng ít thay đổi với bảo đảm gần giá trị thật. Trên tập dữ liệu cố định, thuật toán có thể đã hội tụ rất tốt về một nghiệm còn xa giá trị thật.

### 3.5. `L05-5-04` — Trả lời câu hỏi trung tâm bằng các điều kiện đủ rõ

**Tiêu chí: Trả lời câu hỏi trung tâm; Mạch dẫn dắt.**

Trang này đã bám sát `L05-1-10`, trả lời định tính, không dùng số của ví dụ, có ba nhánh lựa chọn và hiện dần. Đây là một trong những trang tốt nhất của mạch.

Điểm cần sửa là ba nhánh đang trộn hai loại điều kiện:

- Điều kiện để chọn cách làm, chẳng hạn cần cập nhật ngay.
- Điều kiện để tin vào bảo đảm hội tụ, chẳng hạn từng trạng thái được cập nhật vô hạn lần.

Đặc biệt, “nghiệm tùy loại mục tiêu” chưa giúp sinh viên nhớ lại nghiệm nào tương ứng với mục tiêu nào. Nếu đã phục hồi cột bảo đảm ở `L05-5-03`, trang này có thể dành chỗ cho các điều kiện lựa chọn.

**Bản mặt trang đề xuất**, khoảng 77 âm tiết theo cách đếm thủ công, dưới trần 80:

> **Câu hỏi:** Với trạng thái Markov và các lượt do chính sách cố định sinh ra, ước lượng \(v_\pi\) thế nào khi thiếu \(p\)?
>
> - Với các lượt độc lập cùng phân phối và kết thúc, lấy trung bình lợi tức lần ghé đầu.
> - TD(0) cập nhật sau mỗi chuyển và hội tụ nếu từng trạng thái được cập nhật vô hạn lần với bước Robbins–Monro.
> - Với dữ liệu cố định, quét theo lô. Nghiệm tùy mục tiêu.

Khi dựng, có thể dùng cùng biểu tượng lượt hoàn chỉnh, chuyển đơn và tập dữ liệu cố định đã xuất hiện ở `L05-5-01`. Sinh viên nhận ra ba tình huống mà không cần học thêm ký hiệu.

Các điều kiện chi tiết về xác suất ghé, bước học theo lô và giả thiết chung vẫn cần có ở `L05-5-02`.

### 3.6. `L05-5-05` — Giữ câu vận dụng, làm rõ điều cần kiểm tra

**Tiêu chí: Câu hỏi tự kiểm tra.**

Ba câu hiện tại có sự phân công tốt.

- Câu đầu kiểm tra vai trò của tính Markov.
- Câu thứ hai kiểm tra độ chệch của mục tiêu TD.
- Câu cuối yêu cầu lựa chọn phương pháp khi dữ liệu không còn lượt hoàn chỉnh.

Câu thứ hai có một điểm tinh tế. Theo Mệnh đề 05.20, bảng đúng là điều kiện đủ để mục tiêu TD không chệch. Tại một trạng thái cụ thể, các sai số ở những trạng thái kế tiếp có thể triệt tiêu nhau. Vì vậy, hỏi “Khi nào” dễ khiến sinh viên hiểu bảng đúng là điều kiện cần và đủ.

Câu thứ ba nên giữ tình huống lượt bị cắt. Đây là câu vận dụng thực sự, đồng thời kiểm tra sinh viên có phân biệt kết thúc với cắt lượt hay không.

**Bản mặt trang đề xuất**, khoảng 38 âm tiết:

> **Câu hỏi:** Hãy nêu căn cứ.
>
> 1. Vì sao lợi tức sau lần ghé có kỳ vọng \(v_\pi(s)\)?
> 2. Nêu điều kiện đủ để mục tiêu TD không chệch.
> 3. Mọi lượt bị cắt. Chọn cách nào, cần giả thiết gì?

Khi đánh giá khả năng trả lời, nên dùng các chuẩn sau:

- **Câu 1.** Sinh viên giải thích được rằng khi đã biết trạng thái hiện tại, lịch sử dẫn tới lần ghé không làm đổi kỳ vọng phần tương lai dưới chính sách cố định và tính Markov.
- **Câu 2.** Sinh viên nêu được trường hợp bảng bằng giá trị thật và liên hệ với phương trình Bellman.
- **Câu 3.** Sinh viên chọn TD(0), giữ giá trị bootstrap ở điểm cắt, nêu tính Markov, việc cập nhật vô hạn từng trạng thái và điều kiện Robbins–Monro.

Không cần đưa thêm lời giải lên trang này. Những căn cứ để trả lời phải có trên các trang kiến thức trước đó.

### 3.7. `L05-5-06` — Bảng bài tập về nhà

**Tiêu chí: Mạch dẫn dắt.**

Trang thực hiện đúng chức năng tra cứu. Cách chia bài tập theo ba mạch nội dung giúp sinh viên biết cần quay lại phần nào.

Một tinh chỉnh hữu ích là chuyển ghi chú nguồn bài tập lên tiêu đề cột. Dùng ba cột “Nội dung”, “Bài trong ghi chú”, “Bài trong tệp bài tập”, giữ nguyên số hiệu bài và hai liên kết hiện có.

Cách này tránh việc sinh viên phải suy đoán phạm vi của cụm “(ghi chú)” trong một dãy số dài. Không tính đây là lỗi nội dung.

### 3.8. `L05-5-07` — Tài liệu tham khảo

Trang có đủ nhóm tài liệu tương ứng với lý thuyết, ứng dụng và ví dụ xe đua. Liên kết “Bài tiếp theo” tuân thủ quy định không ghi tên hay số hiệu bài sau.

Nên giữ cấu trúc hiện tại. Khi dựng, cần kiểm tra để dòng nguồn xe đua tiếp tục là dòng riêng ngoài bốn mục danh sách như storyboard đã ghi.

## 4. Kiểm tra trình tự NT-RL-14 của toàn Bài 05

Phần này đối chiếu `storyboard-chung.md`, nhất là mục 1.5, 1.9, 1.10 và 2, với `ghi-chu.md`. Tệp được cung cấp chỉ có đặc tả mặt trang đầy đủ của mạch 5. Vì vậy, với mạch 1–4, có thể kiểm tra trình tự đã lập và sự phù hợp với nguồn, chưa thể xác nhận toàn bộ câu chữ hay hình thực tế trên từng trang.

### 4.1. Mười bước của một bài toán

1. **Bài toán — `L05-1-05`. Đúng vị trí.**
   Bản đồ bài xác định một bài toán dự đoán phi mô hình cho chính sách cố định. Khi dựng cần bảo đảm mặt trang nói rõ giới hạn của Bài 04 là phải đọc hàm động lực tại các trạng thái để tính cập nhật kỳ vọng. Ghi chú mục 1 đã có đúng quan hệ này.

2. **Ví dụ — `L05-1-06`–`L05-1-08`. Đúng vị trí.**
   Xe đua dưới chính sách chọn đều, hệ số chiết khấu \(\gamma=\tfrac12\), hai lượt quan sát và mốc mô hình đếm tạo thành ví dụ chung xuyên suốt bài. Mốc đếm tần suất là cách so sánh ban đầu, không mở thêm bài toán.

3. **Ứng dụng thực tế có nguồn — `L05-1-09`. Đúng vị trí.**
   Ghi chú mục 1.3 có nguồn và phân biệt rõ AlphaGo đánh giá một chính sách cố định với TD-Gammon và AlphaGo Zero có chính sách thay đổi trong khi học. Nên giữ sự phân biệt ấy trên mặt trang. Storyboard chung mới xác nhận năm và nguồn trong ghi chú diễn giả, chưa đủ để kết luận nguồn hiển thị trực tiếp ở trang ứng dụng.

4. **Tính chất — `L05-2-01`–`L05-2-06`. Đúng vị trí.**
   Kỳ vọng của lợi tức sau lần ghé và sự khác nhau giữa lần ghé đầu với mọi lần ghé cung cấp cơ sở cho thuật toán chính. Trình tự này giúp sinh viên hiểu vì sao có thể lấy mẫu từ lượt.

5. **Ý tưởng kèm cập nhật tính tay — `L05-2-07`–`L05-2-10`. Đúng vị trí.**
   Có cập nhật cụ thể tại Mát, sau đó mới tổng quát hóa quy tắc và nêu \(\alpha_n=1/n\) là trường hợp riêng của bước học. Đây là quan hệ nên được nhắc lại ngắn gọn ở `L05-5-02`.

6. **Listing và chạy tay hiện dần — `L05-2-11`–`L05-2-13`. Đúng vị trí.**
   Listing có các thủ tục mang tên. Hai trang chạy tay đứng ngay sau listing, dùng cùng hai lượt, có quy ước hiện dần và đánh dấu ô thay đổi.

7. **Cài đặt — `L05-2-14`. Đúng vị trí.**
   Trang cài đặt được đặt sau chạy tay, trước đánh giá. Storyboard chung xác nhận không đưa đoạn mã lên mặt trang.

8. **Đánh giá — `L05-2-15`–`L05-2-18`. Đúng vị trí.**
   Có hội tụ, phương sai và chi phí. Với Monte Carlo, cần giữ rõ đích của trung bình mẫu là \(v_\pi(s)\), cùng điều kiện để số mẫu tại trạng thái tăng vô hạn. Không cần dựng lại chứng minh tính co của Bài 04.

9. **Cải tiến — `L05-3-01`–`L05-4-12`. Đúng vị trí và đúng loại vòng.**
   TD(0) xử lý việc chờ hết lượt. Cập nhật theo lô xử lý sự phụ thuộc thứ tự và việc dữ liệu chỉ được dùng một lần. Hai cải tiến đều nằm trong cùng bài toán đánh giá chính sách.

10. **Câu hỏi và bài tập — `L05-2-19`, `L05-2-20`, `L05-3-15`, `L05-3-16`, `L05-4-12`–`L05-4-15`. Đúng vị trí.**
    Các mạch thuật toán có câu hỏi nhanh. Bài tập tổng hợp 05.6 và lời giải nằm cuối mạch nội dung cuối. `L05-5-06` chỉ làm nhiệm vụ giao và tra cứu bài tập về nhà.

### 4.2. Hai vòng cải tiến

#### TD(0) — `L05-3-01`–`L05-3-16`

Trình tự đã lập đáp ứng yêu cầu.

- `L05-3-01` chỉ ra Monte Carlo phải đợi đến chuyển thứ tư mới sửa bảng, đồng thời có trường hợp không thu được lợi tức hoàn chỉnh.
- `L05-3-02` có một cập nhật tính tay.
- `L05-3-03`–`L05-3-06` giải thích mục tiêu TD, sai số và bootstrap.
- `L05-3-07` tô dòng thay đổi trong listing.
- `L05-3-08`, `L05-3-09` chạy tay trên cùng dữ liệu.
- `L05-3-10` nêu điểm cần lưu ý khi cài đặt.
- `L05-3-11`–`L05-3-14` có phần đánh giá riêng về độ chệch, phương sai, hội tụ và so sánh.

Điểm cần bảo toàn khi tổng kết là sự khác nhau giữa **độ chệch của mục tiêu tại một bảng cố định** và **sự hội tụ của dãy bảng khi tiếp tục học**. `L05-5-02` hiện đặt hai kết quả cạnh nhau nhưng chưa có câu nối giải thích.

#### Cập nhật theo lô — `L05-4-01`–`L05-4-15`

Trình tự cũng đáp ứng yêu cầu.

- `L05-4-01` lượng hóa ảnh hưởng của thứ tự bằng độ lệch \(1{,}36\) tại Nóng.
- `L05-4-02` có cập nhật tính tay từ cùng tập dữ liệu.
- `L05-4-03`, `L05-4-04` nêu quy tắc và phần thay đổi.
- `L05-4-05`, `L05-4-06` chạy tay cho hai loại mục tiêu.
- `L05-4-07`–`L05-4-11` đánh giá nghiệm, điều kiện bước học và chi phí.
- `L05-4-12`–`L05-4-15` kết thúc bằng câu hỏi và bài tập tổng hợp có lời giải.

Không yêu cầu thêm trang cài đặt riêng cho vòng rút gọn này.

**Kết luận về trình tự:** Không phát hiện sai thứ tự bắt buộc nào trong bản đồ NT-RL-14 được cung cấp. Điểm trừ của **Mạch dẫn dắt** nằm ở cách nối các kết quả trong `L05-5-01`–`L05-5-04`, đặc biệt là bước chuyển từ các định lý sang cách vận hành của cập nhật theo lô.

## 5. Kiểm tra ranh giới kiến thức và các khẳng định dễ gây hiểu sai

### 5.1. Quan hệ với Bài 02–04

`L05-5-02` nên nhắc lại quan hệ giữa kỳ vọng của mục tiêu TD và phép cập nhật Bellman bằng một chú giải ngắn. Không cần định nghĩa lại \(v_\pi\), \(T_\pi\), phương trình Bellman, tính co hay đánh giá chính sách lặp.

Một cách trực quan phù hợp với `L05-5-01` là đặt cạnh nhau hai hình thu nhỏ đã quen thuộc:

- Phép cập nhật kỳ vọng đọc mọi nhánh và xác suất.
- TD đọc một chuyển đã quan sát.

Hình chỉ cần cho thấy nguồn thông tin thay đổi. Không bổ sung ví dụ hoặc phép tính tay.

### 5.2. Quan hệ tổng quát và trường hợp riêng

**Tiêu chí: Liên kết ví dụ–toán.**

`L05-5-02` và `L05-5-03` hiện đặt bước học nghịch đảo số mẫu và quy tắc chung trên hai trang riêng, khiến sinh viên phải tự nối.

Nên đặt ngay cạnh hàng Monte Carlo một câu:

> Với bước học bằng nghịch đảo số mẫu, cập nhật cho đúng trung bình mẫu.

Kết quả này đã có ở Mệnh đề 05.6 và `L05-2-09`, nên không tạo thêm khái niệm mới.

### 5.3. Không suy ra TD luôn tốt hơn Monte Carlo

**Tiêu chí: Bảng phương pháp và giới hạn; Cân bằng trực giác–chứng minh.**

`L05-5-01`–`L05-5-04` không khẳng định trực tiếp TD tốt hơn Monte Carlo. Tuy nhiên, sơ đồ nối tiếp các cải tiến dễ tạo ấn tượng phương pháp cuối luôn chính xác hơn.

Cần giữ một kết luận định tính ở `L05-5-03` hoặc `L05-5-04`:

> Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu.

Căn cứ trong ghi chú rất rõ:

- **Ví dụ 05.15.** Trên hai lượt xe đua, nghiệm Monte Carlo lần ghé đầu gần giá trị thật hơn TD theo lô ở cả Mát và Nóng. Nguyên nhân là tần suất chuyển trong dữ liệu lệch so với xác suất thật.
- **Ví dụ 05.16, `L05-4-10`.** Trong trường hợp A–B có tính Markov, TD tận dụng thông tin ở B để ước lượng A nên được kỳ vọng có sai số nhỏ hơn trên dữ liệu mới.

Ví dụ A–B chỉ cần giữ hình kết quả ở mạch 4. Không đưa số liệu hay dựng lại phép tính đó trong Tổng kết.

### 5.4. Khung trình bày khái niệm mới

Mạch 5 không giới thiệu khái niệm mới. Vì vậy, không cần lặp lại chuỗi định nghĩa, ví dụ, phi ví dụ, tính chất và liên hệ thực tế trên các trang tổng kết.

Theo mục 1.8 của storyboard chung, các thuật ngữ chính đã được phân nơi giải thích lần đầu ở những mạch trước. Ghi chú bài giảng cũng có các cặp ví dụ và phi ví dụ phù hợp, chẳng hạn mục tiêu lợi tức với việc chỉ giữ phần thưởng đầu, hoặc trạng thái kết thúc với trạng thái tại điểm cắt.

Chưa có đủ mặt trang mạch 1–4 để xác nhận từng khái niệm đã đi trọn khung năm thành phần. Không tính thiếu sót chưa kiểm chứng này vào điểm mạch 5.

## 6. Kiểm tra mật độ và tính khả thi khi dựng

**Tiêu chí liên quan: Liên kết ví dụ–toán; Bảng phương pháp và giới hạn.**

Có hai trang cần giảm mật độ toán học ngay từ storyboard.

- **`L05-5-02`.** Đếm trực tiếp trong phần mặt trang được 12 cụm KaTeX nội dòng, vượt trần 4. Đếm thủ công phần chữ và công thức cho kết quả khoảng 84–86 âm tiết tùy cách tách từ tiếng Anh và chữ số, cao hơn ước lượng 60 trong storyboard và có nguy cơ vượt trần 80.
- **`L05-5-03`.** Có 8 cụm KaTeX nội dòng, vượt trần 4. Phần chữ và công thức khoảng 67–68 âm tiết, vẫn trong trần 80 nhưng cao hơn ước lượng 52. Nếu thêm cột bảo đảm mà giữ nguyên các ô hiện có sẽ khó bảo đảm mật độ.

Việc chuyển hai công thức quan trọng thành công thức hiển thị chỉ giải quyết một phần. Cần đồng thời bỏ những biểu thức có thể diễn đạt rõ hơn bằng kiến thức đã học, giảm các kết luận lặp giữa hai bảng và phân bổ lại chú giải.

`L05-5-05` đang ở sát trần 40 âm tiết. Vì vậy, nên sửa trực tiếp câu hỏi hiện có, không thêm câu thứ tư.

Các số đếm trên được kiểm tra từ Markdown. Chưa có bản HTML và SVG hoàn chỉnh để chạy `deck_lint.py`, xác nhận trung vị toàn bài, kích thước chữ hoặc tổng âm tiết của nhãn hình.

## 7. Thứ tự ưu tiên chỉnh sửa

1. **`L05-5-03` — Bảng phương pháp và giới hạn.** Làm rõ cộng sai lệch trên bảng giữ cố định, ghi đồng thời, bổ sung bảo đảm và điều kiện dừng đầy đủ.
2. **`L05-5-02` — Liên kết ví dụ–toán.** Giảm ký hiệu, bổ sung ý nghĩa số mẫu và các giả thiết không được bỏ, phục hồi kết luận phương sai TD có điều kiện.
3. **`L05-5-01` — Mạch dẫn dắt.** Dùng hình để cho thấy giới hạn nào sinh ra cải tiến nào, đồng thời phân biệt hai mục tiêu với hai cách ghi bảng.
4. **`L05-5-04` — Trả lời câu hỏi trung tâm.** Phân biệt điều kiện chọn phương pháp và điều kiện hội tụ, tránh tạo cảm giác cải tiến sau luôn chính xác hơn.
5. **`L05-5-00`, `L05-5-05`, `L05-5-06` — Tinh chỉnh câu chữ.** Gọi đúng đối tượng hội tụ, hỏi điều kiện đủ và phân rõ nguồn bài tập.

Có thể thực hiện toàn bộ các sửa đổi trên mà không tăng số trang, không thêm ví dụ tính tay và không đưa số liệu xe đua vào Tổng kết.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách vi phạm luật cố định của học phần.

Việc không thêm trang giải thích ký hiệu, không lặp phép tính tay trong Tổng kết, không thêm bài tập riêng cuối mạch 4 và không đặt câu dẫn ở trang tiêu đề mạch đều phù hợp với các quyết định đã chốt. Các điểm này không bị trừ điểm.

## 9. Bảng điểm

Điểm dưới đây chấm storyboard hiện tại, trước khi áp dụng các đề xuất sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. `L05-5-00`, `L05-5-01`, `L05-5-04` cho thấy mục đích và lý do cần lựa chọn phương pháp, nhưng sinh viên chưa tự kể được đầy đủ cách cập nhật theo lô. |
| Trả lời câu hỏi trung tâm | 8,5 | Mốc 8–9. `L05-5-04` trả lời định tính, đúng câu hỏi mở đầu và có điều kiện, còn thiếu sự phân biệt giữa điều kiện lựa chọn và điều kiện bảo đảm hội tụ. |
| Mạch dẫn dắt | 8 | Mốc 8. Trình tự NT-RL-14 đúng theo bản đồ bài, nhưng `L05-5-01`–`L05-5-03` còn một bước chuyển thiếu lý do rõ ràng từ phụ thuộc thứ tự sang cách ghi bảng theo lô. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7. `L05-5-03` có đủ ba phương pháp và cột giới hạn, nhưng thiếu cột bảo đảm, chưa diễn tả chính xác phép cộng dồn và thiếu một điều kiện dừng. |
| Liên kết ví dụ–toán | 7 | Mốc 7. `L05-5-02`, `L05-5-03` có các công thức đúng trọng tâm nhưng nhiều số hạng và chỉ số chưa có nghĩa ngay trên trang, khiến sinh viên phải tra lại. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. `L05-5-01`, `L05-5-02` nêu được kết quả và giới hạn, nhưng chưa cho thấy rõ hướng cập nhật trung bình của TD, nguyên nhân có hai nghiệm theo lô và điều kiện so sánh phương sai. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9. `L05-5-05` có cả câu khái niệm và câu vận dụng vào dữ liệu bị cắt, mỗi câu kiểm tra một phân biệt có căn cứ trong bài. |
