# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 10 trang (L05-1-01, L05-1-02, L05-1-10, L05-1-05, L05-1-03, L05-1-04, L05-1-08, L05-1-06, L05-1-07, L05-1-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,62).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét storyboard Bài 05 — Mạch 1. Mở đầu, sau chỉnh sửa

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và mô tả hình dự kiến của `L05-1-01`–`L05-1-10`. Những kiến thức chỉ có trong ghi chú bài giảng, phần giải thích quyết định thiết kế hoặc các mạch sau chưa được dùng để bổ sung vào lời kể.

### 1.1. Ý đồ của phần này

Ở Bài 04, muốn tính giá trị của một chính sách bằng các lượt quét thì cần biết xác suất chuyển ở mọi trạng thái. Bây giờ em chỉ có một số lượt chạy theo chính sách cố định, nên cần tìm cách ước lượng giá trị từ những gì đã quan sát.

Trên ví dụ xe đua, em thử đếm tần suất chuyển rồi giải hệ phương trình, nhưng hai lượt cho kết quả cách khá xa giá trị đúng. Bài này sẽ giới thiệu cách lấy trung bình lợi tức, cách cập nhật sau mỗi chuyển và cách sử dụng lại dữ liệu đã thu thập.

**Điều em còn băn khoăn:** Cách đếm tần suất cũng chỉ dùng những lượt đã quan sát. Vậy tại sao nó chưa phải là phương pháp dự đoán phi mô hình mà bài này muốn dạy? Sự phân biệt này **không rút ra được từ trang chiếu** một cách chắc chắn ở `L05-1-05`, `L05-1-08` và `L05-1-10`.

### 1.2. Các phương pháp và thuật toán xuất hiện

#### Đánh giá chính sách bằng quy hoạch động — `L05-1-02`, `L05-1-05`

**Ý tưởng.** Tính giá trị của một trạng thái bằng cách lấy trung bình phần thưởng trước mắt và giá trị tiếp theo đã chiết khấu, dựa trên những khả năng mà môi trường có thể xảy ra.

Em nhớ lại cách làm như sau.

1. Chọn một trạng thái cần tính giá trị.
2. Xét những phần thưởng và trạng thái tiếp theo có thể xảy ra khi làm theo chính sách.
3. Cộng phần thưởng với giá trị tiếp theo đã chiết khấu.
4. Lấy trung bình theo xác suất và thực hiện việc đó cho các trạng thái.

Phương pháp này giải được bài toán khi biết xác suất của môi trường. Khi các xác suất bị che, em không còn đủ thông tin để tính chính xác phép lấy trung bình ấy.

Cách khởi tạo, lặp các lượt quét và quyết định dừng **không rút ra được từ trang chiếu** `L05-1-02`, `L05-1-05`. Đây là kiến thức tiên quyết mà em phải nhớ từ Bài 04.

#### Đếm tần suất rồi giải hệ — `L05-1-06`–`L05-1-08`

**Ý tưởng.** Dùng những chuyển đã quan sát để ước lượng xác suất chuyển và phần thưởng trung bình, rồi tính giá trị bằng phương trình Bellman của mô hình vừa dựng.

Em có thể kể lại cách làm khá đầy đủ.

1. Đọc hai lượt xe đua và gom các chuyển theo trạng thái bắt đầu.
2. Từ Mát có bốn chuyển, trong đó ba chuyển sang Nóng và một chuyển trở lại Mát.
3. Chia số lần đến từng nơi cho tổng số chuyển bắt đầu ở Mát.
4. Lấy trung bình bốn phần thưởng nhận được từ Mát.
5. Làm tương tự cho Nóng.
6. Dùng các tần suất và phần thưởng trung bình vừa tính để lập hệ phương trình cho hai giá trị chưa biết.
7. Giải hệ rồi so sánh với hai giá trị đúng đã cho.

Cách này làm được vì phương trình Bellman cần thông tin về phần thưởng và khả năng đi tới từng trạng thái. Em có thể ước lượng cả hai từ dữ liệu.

Điểm khác với cách làm của Bài 04 là em phải tự ước lượng những thông tin trước đây được cung cấp sẵn.

Hai lượt làm cho xe có vẻ dễ sang Nóng hơn thực tế. Vì Nóng có giá trị thấp, em hiểu tại sao giá trị ước lượng của Mát bị kéo xuống.

Tuy nhiên, câu cuối `L05-1-08` khiến em chưa chắc \(2{,}18\) là **giá trị sau khi giảm** hay **mức giảm so với giá trị đúng**. Nếu chỉ đọc câu này, ý nghĩa chính xác của con số **không rút ra được từ trang chiếu** nếu chưa tự đối chiếu hai nghiệm trên hình.

#### Monte Carlo lần ghé đầu tiên — `L05-1-03`, `L05-1-04`

**Ý tưởng.** Dùng trung bình các lợi tức quan sát được để ước lượng giá trị.

Từ tên phương pháp và sơ đồ, em hình dung rằng mình phải đợi một lượt kết thúc, tìm lần đầu xe ghé trạng thái cần đánh giá, tính lợi tức từ đó và lấy trung bình qua nhiều lượt.

Em hiểu hướng giải vì trang tiên quyết nói rằng giá trị là kỳ vọng của lợi tức, còn lợi tức có thể tính từ lượt đã ghi.

So với mô hình đếm, phương pháp này có vẻ dùng trực tiếp lợi tức của các lượt.

Những việc sau **không rút ra được từ trang chiếu** `L05-1-03`, `L05-1-04`.

- Khi xe ghé Mát nhiều lần trong một lượt, chính xác những lần nào được sử dụng?
- Vì sao chọn lần ghé đầu tiên vẫn cho đúng kỳ vọng cần tìm?
- Khi đã có một bảng giá trị, phải sửa bảng thế nào khi nhận thêm một lượt?

#### Sai phân thời gian TD(0) — `L05-1-03`, `L05-1-04`, `L05-1-09`

**Ý tưởng.** Có thể cập nhật giá trị ngay sau mỗi chuyển, thay vì phải chờ lượt kết thúc.

Em hình dung rằng sau khi xe chuyển trạng thái, mình đọc phần thưởng vừa nhận và dùng thông tin về trạng thái tiếp theo để sửa dự đoán hiện tại. Ví dụ TD-Gammon cho thấy một hệ thống có thể dùng giá trị của thế cờ kế tiếp.

Điểm khác với Monte Carlo là thời điểm cập nhật sớm hơn.

Cách ghép phần thưởng với giá trị kế tiếp, ý nghĩa của sai phân, ý nghĩa của số \(0\) trong tên TD(0), và lý do cập nhật như vậy vẫn có thể tìm được giá trị đúng **không rút ra được từ trang chiếu** `L05-1-03`, `L05-1-04`, `L05-1-09`.

Em cũng chưa thể kết luận TD-Gammon sử dụng đúng TD(0) đang được giới thiệu.

#### Cập nhật theo lô — `L05-1-03`, `L05-1-04`

**Ý tưởng.** Giữ lại dữ liệu đã thu thập và quét qua dữ liệu đó nhiều lần.

Em hiểu rằng cách cập nhật trước có thể phụ thuộc vào thứ tự các lượt. Phương pháp mới sẽ sử dụng lại cùng một tập dữ liệu để tìm một kết quả ổn định hơn.

Nhưng cách thực hiện một lượt quét, thời điểm ghi bảng, lý do giảm sự phụ thuộc thứ tự và nguyên nhân xuất hiện hai nghiệm **không rút ra được từ trang chiếu** `L05-1-03`, `L05-1-04`.

Đặc biệt, em chưa biết hai nghiệm là nghiệm của hai cách chọn mục tiêu cập nhật hay hai nghiệm của cùng một hệ phương trình.

#### Các ứng dụng — `L05-1-09`

Em phân biệt được ba trường hợp.

- **AlphaGo** dùng kết quả cuối ván để học cách đánh giá một thế cờ dưới chính sách cố định.
- **TD-Gammon** dùng giá trị thế cờ kế tiếp và thay đổi chính sách trong quá trình học.
- **Lunar Lander** gom các quan sát thành ô để học một bảng giá trị, nhưng các ô này mất tính Markov.

Vì sao gộp các quan sát làm mất tính Markov và điều đó ảnh hưởng tới bảo đảm nào của phương pháp **không rút ra được từ trang chiếu** `L05-1-09`.

### 1.3. Các công thức chính

#### Lợi tức và giá trị — `L05-1-02`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s],
\qquad
G_t=R_{t+1}+\gamma G_{t+1},
\qquad G_T=0.
\]

Em hiểu từng thành phần như sau.

- \(S_t=s\) cho biết ở thời điểm đang xét, xe ở trạng thái nào.
- \(R_{t+1}\) là phần thưởng nhận được ngay sau chuyển tiếp.
- \(G_{t+1}\) là phần lợi tức còn lại kể từ trạng thái tiếp theo.
- \(\gamma\) làm giảm trọng số của phần lợi tức ở tương lai.
- \(G_T=0\) cho biết sau khi kết thúc thì không còn phần thưởng tương lai.
- \(G_t\) là kết quả cộng phần thưởng vừa nhận với phần tương lai đã chiết khấu.
- \(v_\pi(s)\) là giá trị trung bình theo xác suất của các lợi tức khi đang ở trạng thái ấy và làm theo chính sách.

Em có thể bắt đầu từ cuối một lượt đã ghi và tính ngược lợi tức. Việc này không cần xác suất chuyển.

Chẳng hạn, từ hai mũi tên cuối lượt 1 ở `L05-1-07`, em có thể tự tính lợi tức tại lần ghé Mát thứ hai.

\[
2+\tfrac12(-10)=-3.
\]

Đây là phép tính em tự suy ra từ các trang, chưa được trình bày thành một bước minh họa trong mạch mở đầu.

#### Phương trình Bellman — `L05-1-02`

\[
v_\pi(s)=
\mathbb E_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]
=(T_\pi v_\pi)(s).
\]

Thành phần đầu vẫn là phần thưởng vừa nhận. Thành phần sau dùng giá trị của trạng thái tiếp theo, được chiết khấu.

Điểm khác với công thức lợi tức là phần tương lai được thay bằng giá trị kỳ vọng tại nơi xe sẽ đến. Phép lấy kỳ vọng bên ngoài phải xét các khả năng chuyển của môi trường dưới chính sách đang dùng.

Em nhớ \(T_\pi\) là phép đánh giá Bellman. Khi đưa bảng giá trị đúng vào phép đánh giá này, kết quả vẫn là bảng giá trị đúng.

Vị trí cụ thể mà xác suất \(p\) tham gia phép tính **không rút ra được từ trang chiếu** `L05-1-02` nếu em không nhớ cách khai triển kỳ vọng đã học.

#### Bảng cần tìm và các tham số xe đua — `L05-1-05`, `L05-1-06`

\[
V\approx v_\pi,\qquad
\gamma=\tfrac12,\qquad
\bigl(v_\pi(\mathrm M);v_\pi(\mathrm N)\bigr)
=\left(\tfrac{24}{17};-\tfrac{84}{17}\right).
\]

Em cần tìm một bảng có hai ô giá trị cho Mát và Nóng. Giá trị ở Quá nhiệt bằng không vì lượt kết thúc tại đó.

Em phân biệt được hai ý nghĩa của một nửa.

- Khi chọn hành động, xe có cơ hội như nhau để chạy chậm hoặc nhanh.
- Khi tính lợi tức, phần tương lai chỉ được tính với một nửa trọng số.

Hai phân số trong cặp giá trị đúng được cung cấp để kiểm tra kết quả. Em không được dùng chúng làm dữ liệu học.

Cách tính ra hai giá trị đúng **không rút ra được từ trang chiếu** `L05-1-06`. Đây là kết quả kế thừa từ bài trước.

#### Mô hình đếm — `L05-1-07`, `L05-1-08`

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

Em hiểu \(\hat r\) là bảng phần thưởng trung bình, \(\hat p\) là bảng tần suất chuyển và \(\hat V\) là bảng giá trị cần giải ra từ hai bảng đó.

Dòng thay số giúp em đọc được công thức tại Mát.

\[
\hat V(\mathrm M)=
\tfrac74+\tfrac12\left[
\tfrac14\hat V(\mathrm M)+
\tfrac34\hat V(\mathrm N)
\right].
\]

- \(\tfrac74\) là trung bình bốn phần thưởng \(2,2,1,2\).
- \(\tfrac12\) là hệ số chiết khấu.
- \(\tfrac14\) là tần suất trở lại Mát.
- \(\tfrac34\) là tần suất sang Nóng.
- Hai giá trị trong ngoặc là giá trị ước lượng của hai nơi xe có thể đến.

Em phải lấy trung bình giá trị nơi đến theo tần suất, chiết khấu kết quả rồi cộng với thưởng trung bình.

Từ ba chuyển bắt đầu ở Nóng, em cũng có thể tự lập hàng thứ hai.

\[
\hat V(\mathrm N)
=-\tfrac{19}{3}+\tfrac12\cdot\tfrac13\hat V(\mathrm M).
\]

Hai chuyển vào Quá nhiệt có giá trị tiếp theo bằng không. Giải hai phương trình cho kết quả

\[
\hat V=\left(-\tfrac{10}{13};-\tfrac{84}{13}\right).
\]

Tuy nhiên, em vẫn phải tự nối các số trên hình với hàng Nóng và tự nhận ra khoảng cách giữa hai giá trị Mát chính là \(2{,}18\). Cách chứng minh rằng xác suất thật Mát sang Nóng bằng \(\tfrac14\) cũng **không rút ra được từ trang chiếu** `L05-1-06`–`L05-1-08` vì xác suất môi trường đã bị che.

---

## 2. Nhận định chung sau khi đối chiếu

**Bản chỉnh sửa tiến bộ rõ rệt. Hai vấn đề quan trọng nhất của lần nhận xét trước đã được xử lý đúng hướng ở `L05-1-02` và `L05-1-08`.**

Sinh viên hiện có thể thấy rằng lợi tức vẫn tính được khi thiếu mô hình và có thể đọc một hàng phương trình Bellman trực tiếp từ số liệu xe đua. Đây là hai cải thiện có giá trị nhất về mặt giảng dạy.

Điểm còn thiếu lớn nhất nằm ở sự phân biệt giữa **bài toán không được cung cấp mô hình** và **phương pháp học trực tiếp mà không dựng mô hình**. Chính `ghi-chu.md` §1.2 đã nói rất rõ rằng cách đếm tần suất là phương pháp có mô hình. Mặt trang vẫn chưa chuyển tải được sự phân biệt này đủ chắc chắn.

Tôi đánh giá mạch 1 theo nhiệm vụ mở đầu. Những chi tiết thuật toán được chủ ý dành cho mạch 2–4 không bị tính là thiếu một vòng thuật toán ở mạch 1. Tuy nhiên, phần kể lại ở trên cho thấy một số chỗ mà ngay cả ý tưởng định hướng cũng chưa thể tự giải thích đầy đủ.

Phạm vi kiểm tra gồm bốn tệp được cung cấp. Các nhận xét về hình dựa trên mô tả SVG dự kiến. Chưa có hình dựng thực tế để kiểm tra khả năng đọc, độ tương phản hoặc việc vừa khung. Các mạch 2–5 được kiểm ở mức thiết kế trong `storyboard-chung.md`, vì tệp chi tiết chỉ có mạch 1.

## 3. Đối chiếu từng đề xuất của lần nhận xét trước

### 3.1. `L05-1-02` — Phân biệt lợi tức quan sát được với kỳ vọng Bellman

**Mức thực hiện: tốt, đã xử lý phần cốt lõi.**

Bản cũ gây hiểu nhầm rằng cả lợi tức lẫn giá trị đều phải tính bằng \(p\). Bản mới đã sửa thành

> **Nhắc lại:** lợi tức tính từ lượt; Bellman cần \(p\).

Đã bổ sung động lực không đổi, giữ điều kiện quan sát đủ trạng thái và cho dòng công thức thứ hai hiện sau dòng đầu. Những thay đổi này phù hợp với Định nghĩa 05.1 và phần kiến thức tiên quyết của ghi chú.

**Điểm trừ còn lại — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Trực quan hóa.** Cụm “Bellman cần \(p\)” vẫn có thể khiến sinh viên nghĩ rằng không biết \(p\) thì phương trình Bellman không còn dùng được. Điều này sẽ gây khó khăn khi sang TD và mô hình đếm.

Nên thay dòng nhắc lại bằng

> **Nhắc lại:** Lợi tức tính từ lượt đã kết thúc. Phép quét Bellman cần \(p\).

Khi dựng `L05-1-02`, nên căn hai phần thưởng và hai hệ số chiết khấu theo cùng trục dọc. Đánh dấu phần khác nhau giữa hai dòng bằng khung mảnh quanh \(G_{t+1}\) và \(v_\pi(S_{t+1})\).

Hình thức này cho phép mắt người học nhận ra hai cách diễn tả phần tương lai. Không cần định nghĩa lại Bellman, \(T_\pi\) hoặc tính co.

### 3.2. `L05-1-03` — Mục tiêu học tập

**Mức thực hiện: tốt.**

Hai sửa đổi chính đều hữu ích.

- “Cập nhật bảng bằng Monte Carlo lần ghé đầu tiên” đã nói rõ đối tượng được cập nhật và dùng tên đầy đủ.
- “Giải thích hai nghiệm khi quét lại dữ liệu cố định” dễ tiếp cận hơn thuật ngữ “theo lô” đứng một mình.

Tên đầy đủ của sai phân thời gian đã có tiếng Anh trong ngoặc. Năm mục tiêu đều có động từ đánh giá được và phù hợp giới hạn số dòng.

**Điểm trừ nhỏ — Hiểu trực quan thuật toán.** Dòng đầu vẫn để sinh viên tự đoán “ghé” đối tượng nào. Dòng cuối chưa làm rõ hai nghiệm xuất phát từ hai cách học.

Có thể cân nhắc hai thay thế tại `L05-1-03`.

- “Chứng minh kỳ vọng lợi tức sau khi ghé \(s\) bằng \(v_\pi(s)\).”
- “Giải thích hai nghiệm ứng với hai mục tiêu cập nhật.”

Nếu chưa muốn đưa thuật ngữ mục tiêu cập nhật vào trang mục tiêu, giữ nguyên dòng cuối hiện tại và giải thích bằng hình ở `L05-1-04`.

### 3.3. `L05-1-04` — Sơ đồ neo diễn tả hành động học

**Mức thực hiện: khá tốt, cần hoàn thiện chỉ dẫn dựng hình.**

Ba khối phương pháp hiện có hành động cụ thể. Việc đổi “mô hình đếm lệch” thành “tần suất có thể sai” cũng giúp tránh ngộ nhận về độ chệch thống kê của phương pháp.

**Điểm trừ — Trực quan hóa, Mạch dẫn dắt, Hiểu trực quan thuật toán.** Các nhãn “trung bình lợi tức”, “cập nhật mỗi chuyển”, “quét lại dữ liệu” còn khá cô đọng. Trong đó, nhãn thứ ba chưa nói được thao tác đặc trưng của cập nhật theo lô.

Nên sửa trực tiếp ba khối của `anchor-chain-deck.svg` tại `L05-1-04`.

- Khối Monte Carlo ghi “Lấy trung bình lợi tức”.
- Khối TD(0) ghi “Cập nhật sau mỗi chuyển”.
- Khối theo lô ghi “Quét xong mới ghi bảng”.

Với khối theo lô, có thể vẽ một bảng nhỏ đứng yên, nhiều mũi tên đi từ dữ liệu tới một vùng cộng dồn, rồi một mũi tên duy nhất quay lại bảng. Sinh viên sẽ hiểu tại sao cùng dữ liệu có thể được xử lý theo một cách khác.

Nên hiện lần lượt các khối cùng với mục tương ứng trong danh sách. Giữ nhãn mạch theo quyết định đã duyệt.

Ngoài ra, `storyboard-chung.md` §1.11 vẫn chép nhãn cũ “mô hình đếm lệch” trước khi dẫn tới thay đổi H8. Nên ghi luôn phiên bản cuối tại đây để người dựng không lấy nhầm nội dung.

### 3.4. `L05-1-05` — Phân biệt bài toán và cách giải

**Mức thực hiện: một phần, đây là đề xuất quan trọng còn tồn đọng nhất.**

Trang hiện tại đã đặc tả đúng bài toán theo Định nghĩa 05.1.

- Chính sách cố định.
- Dữ liệu được sinh theo chính sách đó.
- Không được cung cấp hàm động lực.
- Cần bảng xấp xỉ giá trị ở các trạng thái không kết thúc.

Việc bỏ yêu cầu đưa tên tiếng Anh của dữ liệu theo chính sách lên mặt trang là hợp lý do mật độ. Bản chung §1.8 cũng đã ghi rõ quyết định này.

Tuy nhiên, đề xuất thể hiện sự khác nhau giữa việc thiếu mô hình đầu vào và học trực tiếp từ dữ liệu chưa được thực hiện. Phi ví dụ cũng chưa xuất hiện.

**Điểm trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Ngay sau khi đọc `L05-1-05`, sinh viên gặp một cách giải hoàn toàn sử dụng các lượt ở `L05-1-08`. Nếu không có dấu hiệu phân loại, sinh viên có thể kết luận rằng mô hình đếm là một thuật toán phi mô hình.

#### Đề xuất tại `L05-1-05`

Giữ phần chữ chính, chuyển cấu trúc thành sơ đồ ngang.

- Bên trái là một xấp các lượt đã ghi, kèm chính sách cố định và biểu tượng bảng xác suất bị che.
- Bên phải là bảng giá trị với các ô chưa biết.
- Một mũi tên nối hai khối biểu diễn việc ước lượng.

Câu đầu có thể viết rõ tên của \(p\).

> Mỗi lượt quét Bài 04 cần hàm động lực \(p\) ở mọi trạng thái.

Đến `L05-1-08`, dùng chính hai đầu của sơ đồ này và chèn thêm khối mô hình đếm ở giữa. Đến `L05-2-01`, trở lại đường đi trực tiếp từ lượt tới lợi tức.

Ba trang sẽ hình thành một đối chiếu dễ nhớ.

#### Phi ví dụ tại `L05-1-06`–`L05-1-07`

Dùng hai lượt hiện có. Cho hiện một cặp nhãn ngắn bên cạnh nhau.

- Dữ liệu do chính sách chọn đều sinh ra, đánh giá chính sách chọn đều.
- Vẫn dữ liệu ấy, đổi chính sách cần đánh giá thành luôn chạy nhanh.

Trường hợp sau chỉ vi phạm yêu cầu chính sách sinh dữ liệu trùng với chính sách được đánh giá. Có thể dùng hai biểu tượng chính sách và dấu nối bị gạch để thay phần chữ trùng lặp.

Không cần thêm lượt, trang hoặc bài toán.

### 3.5. `L05-1-06` — Phân biệt xác suất chọn hành động, xác suất chuyển và giá trị đúng

**Mức thực hiện: rất tốt về thiết kế.**

Bản mới đã quy định rõ vị trí xác suất chọn hành động, giữ dấu hỏi tại xác suất môi trường, phân biệt chậm và nhanh bằng kiểu nét, đồng thời ghi thứ tự của hai giá trị đúng.

Đây là một trong những trang sửa tốt nhất.

**Điểm trừ nhỏ — Trực quan hóa, Liên kết ví dụ–toán.** Mô tả chưa xác nhận rằng xác suất chọn hành động chỉ xuất hiện một lần cho mỗi lựa chọn hành động. Nếu số \(\tfrac12\) được lặp lại trên từng cạnh đi tới một trạng thái kế tiếp, sinh viên vẫn có thể đọc nó thành xác suất chuyển.

Khi dựng `L05-1-06`, nên có hai tầng trong mỗi nhóm cạnh.

- Tầng đầu biểu diễn lựa chọn chậm hoặc nhanh, mỗi lựa chọn có xác suất một nửa.
- Tầng sau biểu diễn các kết quả môi trường khi đã chọn hành động, với dấu hỏi tại xác suất.

Đặt \(\gamma=\tfrac12\) ngoài đồ thị, cạnh chú thích “Hệ số chiết khấu”. Giữ cặp giá trị đúng trong một vùng riêng có nhãn “Chỉ để so sánh”.

### 3.6. `L05-1-07` — Câu hỏi đếm chuyển và tự chuyển

**Mức thực hiện: tốt về lời hỏi, một phần về hình.**

Đổi “rời Mát” thành “bắt đầu ở Mát” đã loại bỏ một nguyên nhân gây nhầm mẫu số. Việc đưa lời giải sang trang kế cũng hợp lý.

**Điểm trừ — Trực quan hóa, Liên kết ví dụ–toán.** Chưa thấy chỉ dẫn hiện dần các vị trí cần đếm trên hai quỹ đạo. Đây là phần trực quan được đề xuất ở lần trước nhưng vẫn còn thiếu.

Nên thực hiện ba lần hiện tại `L05-1-07` và `L05-1-08`.

1. Hai lượt xuất hiện nguyên vẹn cùng câu hỏi, chưa có dấu hiệu chỉ đáp án.
2. Bốn chữ M đứng đầu các mũi tên được đóng khung. Trong lượt 2, cả hai chữ M liên tiếp đều được đóng khung.
3. Ba mũi tên đến Nóng được nhấn mạnh. Mũi tên Mát về Mát vẫn giữ khung ở điểm xuất phát.

Đến `L05-1-08`, giữ kiểu đánh dấu ấy trên hình đếm. Sinh viên nhìn thấy trực tiếp tử số ba và mẫu số bốn.

Nên bổ sung phi ví dụ bằng một biểu diễn rất nhỏ ở `L05-1-08`: gạch kết quả \(3/3\) cạnh chuyển Mát về Mát bị bỏ sót. Sai ở đây chỉ là không đếm đủ các chuyển bắt đầu tại Mát.

### 3.7. `L05-1-08` — Mốc so sánh và phương trình Bellman của mô hình đếm

**Mức thực hiện: tốt nhất trong các sửa đổi về nội dung toán học, nhưng vẫn là trang cần ưu tiên hoàn thiện.**

Ba thay đổi đã giải quyết trực tiếp những nhận xét quan trọng của bản trước.

- Mô hình đếm được giải thích theo trạng thái, tránh đồng nhất \(\hat p(s'\mid s)\) với hàm động lực \(p(s',r\mid s,a)\).
- Đã có dòng thay số tại Mát, nối phần thưởng trung bình và tần suất với phương trình.
- Đã đưa vào trực giác giải thích chiều của sai số.

Tuy nhiên, câu cuối mới tạo ra một vấn đề diễn đạt.

> Tần suất \(\tfrac34\) quá cao kéo nghiệm Mát xuống \(2{,}18\).

**Điểm trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.** Giá trị sau khi giải hệ là \(-\tfrac{10}{13}\), xấp xỉ \(-0{,}769\). Số \(2{,}18\) là khoảng cách tới giá trị đúng. Cách viết hiện tại dễ bị hiểu thành nghiệm Mát bằng \(2{,}18\).

Hơn nữa, mô hình còn ước lượng sai phần thưởng trung bình và các chuyển từ Nóng. Không nên khiến sinh viên hiểu rằng riêng sai lệch tần suất Mát sang Nóng giải thích chính xác toàn bộ \(2{,}18\).

#### Phần chữ đề xuất cho `L05-1-08`

Có thể thay tiêu đề bằng **Mốc so sánh có mô hình: đếm tần suất rồi giải hệ**.

Phần chữ dưới hình có thể rút thành

> **Lời giải:** Bốn chuyển bắt đầu ở Mát, ba chuyển đến Nóng.
>
> Mô hình đếm (count-based model) dùng tần suất \(\hat p\) và thưởng trung bình \(\hat r\) theo trạng thái.

Giữ nguyên hai dòng phương trình đã sửa. Câu kết có thể dùng

> Sang Nóng quá thường xuyên làm giảm giá trị Mát ước lượng.

Nếu cần rút để vừa trần âm tiết, chuyển phần giải thích thưởng và tần suất sang nhãn hàng trên hình, bỏ phần chữ lặp lại.

#### Hình đề xuất cho `L05-1-08`

Nên tổ chức thành ba phần hiện dần.

**Phần đếm.** Hàng Mát có bốn chuyển, thưởng \(2,2,1,2\). Hàng Nóng có ba chuyển, thưởng \(1,-10,-10\). Mỗi nhóm chuyển có dấu ngoặc gom phần thưởng và chỉ rõ mẫu số.

**Phần thay số.** Nối trực tiếp ba nhóm số của hàng Mát vào phương trình.

- Bốn phần thưởng nối tới \(\tfrac74\).
- Một chuyển về Mát nối tới trọng số \(\tfrac14\).
- Ba chuyển sang Nóng nối tới trọng số \(\tfrac34\).

**Phần đối chiếu.** Hiện tần suất bên cạnh xác suất thật, sau đó hiện hai giá trị Mát trên cùng một trục số.

\[
-\tfrac{10}{13}\approx-0{,}769
\qquad\longleftrightarrow\qquad
\tfrac{24}{17}\approx1{,}412.
\]

Đoạn nối hai điểm ghi “Sai số \(2{,}18\)”. Đây là cách rõ nhất để phân biệt giá trị với sai số mà không phải thêm một công thức hiển thị trên trang.

**Điểm trừ — Ý đồ của mạch, Từ lý thuyết đến thuật toán.** Cần làm rõ đây là cách giải có mô hình. Việc sửa ngay tiêu đề như trên giải quyết phần lớn vấn đề mà không tăng mật độ phần thân.

**Điểm cần giữ khi sang `L05-2-06`–`L05-2-07`.** Số \(\tfrac74\) xuất hiện lần nữa với ý nghĩa khác. Tại `L05-1-08`, đó là thưởng trung bình của bốn chuyển từ Mát. Tại mạch 2, đó là lợi tức sau lần ghé Mát đầu tiên của lượt 1. Cần dùng nhãn và màu đúng vai trò để sinh viên không đánh đồng hai đại lượng.

### 3.8. `L05-1-09` — Ứng dụng và phạm vi giả thiết

**Mức thực hiện: tốt.**

Đã bổ sung hai chi tiết quan trọng trên hình.

- AlphaGo lấy một thế từ mỗi ván.
- Lunar Lander gộp quan sát thành ô và mất tính Markov.

Hai câu dưới hình phân biệt được chính sách cố định của mạng giá trị AlphaGo với chính sách thay đổi của TD-Gammon. Nội dung khớp `ghi-chu.md` §1.3 và Tình huống 05.1.

Nguồn dự kiến phù hợp với nội dung.

- AlphaGo sử dụng Sutton và Barto (2018), §16.6, tr. 445–446.
- TD-Gammon sử dụng Sutton và Barto (2018), §16.1, tr. 421–424.
- Lunar Lander sử dụng Tình huống 05.1 và notebook thực hành của bài.

Không cần đưa nguồn lên cạnh hình. Khi dựng, cần dùng đúng nguồn AlphaGo cho hàng AlphaGo, tránh lấy bài về AlphaGo Zero thay thế.

**Điểm trừ — Trực quan hóa, Cân bằng trực giác–chứng minh.** Nhãn “ô gộp, mất Markov” nêu kết luận nhưng chưa cho người mới học thấy nguyên nhân.

Nên thêm một hình nhỏ ngay trong hàng Lunar Lander của `L05-1-09`. Hai tàu đổ bộ nằm trong cùng một ô vị trí, một tàu đang hạ chậm, một tàu đang rơi nhanh. Hai mũi tên tương lai đi tới hai kết quả khác nhau.

Có thể chú thích bằng nhãn “Cùng ô, khác tương lai”. Hình này giải thích trực tiếp nguy cơ mất thông tin khi gộp quan sát.

Đồng thời, hàng TD-Gammon nên giữ mô tả “dùng giá trị thế kế tiếp”, tránh gắn nhãn TD(0) cho hệ thống thực tế dùng TD(\(\lambda\)).

### 3.9. `L05-1-10` — Câu hỏi trung tâm

**Mức thực hiện: tốt, phần không tiếp thu có lý do hợp lý.**

Trang đã bổ sung điều kiện chính sách cố định. Một hộp câu hỏi duy nhất đúng NT11.

Đề xuất lần trước về việc thêm chữ “trực tiếp” không được thực hiện. Sau khi đối chiếu `storyboard-chung.md` §1.1 và mạch theo lô, tôi đồng ý với quyết định giữ nguyên phạm vi câu hỏi. Mốc mô hình đếm sẽ còn được dùng lại khi giải thích nghiệm TD theo lô.

**Không cần sửa câu hỏi tại `L05-1-10`.**

Điểm còn thiếu về hướng học trực tiếp nên được xử lý ở `L05-1-08` và câu nối `L05-2-01`. Không thêm câu trả lời hay kết luận vào hộp câu hỏi trung tâm.

---

## 4. Kiểm tra trình tự NT-RL-14 theo mười bước

Bản chung hiện phân bổ 72 trang, 120 phút, năm mạch. Mạch mở đầu giữ 10 trang, 12 phút. Các khoảng thời gian cộng đúng.

Tôi sử dụng mã trang của bản mới. Đặc biệt, một số trang mạch 2 đã dịch lên một vị trí so với báo cáo lần trước.

### Bước 1 — Bài toán

**`L05-1-05`: đạt về trình tự.**

Giới hạn của quy hoạch động, dữ liệu đầu vào và bảng cần tìm đều có mặt. Chính sách cố định đã được xác nhận lại ở `L05-1-10`.

Điểm cần sửa là sự phân biệt giữa đặc tả bài toán và loại phương pháp giải, đã nêu tại mục 3.4.

### Bước 2 — Ví dụ chung

**`L05-1-06`–`L05-1-08`: đạt.**

Xe đua, chính sách chọn đều và \(\gamma=\tfrac12\) được giữ xuyên suốt ví dụ chính. Hai lượt đủ để minh họa tự chuyển, ghé lặp, chuyển vào trạng thái kết thúc và sai số do dữ liệu ít.

Mô hình đếm là mốc so sánh trong ví dụ. Không cần tổ chức thêm một vòng thuật toán độc lập cho nó.

**Điểm trừ Mạch dẫn dắt — `L05-1-08`.** Nếu không ghi rõ loại phương pháp, sinh viên dễ tưởng rằng thuật toán chính đã được dạy trước ứng dụng và tính chất. Sửa tiêu đề như mục 3.7 sẽ làm rõ vai trò của trang này.

### Bước 3 — Ứng dụng thực tế có nguồn

**`L05-1-09`: đạt theo thiết kế.**

Nguồn có trong ghi chú, phạm vi áp dụng đã được phân biệt tốt hơn. Chưa có bản ghi chú diễn giả thực tế và trang tài liệu tham khảo để xác nhận cách dẫn sau khi dựng.

`L05-1-10` đứng sau ứng dụng là hợp lý trong khung mở đầu.

### Bước 4 — Tính chất của bài toán

**`L05-2-01`–`L05-2-05`: đạt ở mức thiết kế.**

Trình tự từ lợi tức tính ngược, lần ghé, hai cách chọn mẫu tới kỳ vọng của lợi tức sau lần ghé là hợp lý.

Cần giữ điều kiện của Mệnh đề 05.4 khi trình bày tại `L05-2-04`–`L05-2-05`.

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s),
\qquad
\Pr_\pi(N_e(s)\ge k)>0.
\]

Không được suy từ kết quả này ra tính độc lập của nhiều lợi tức trong cùng một lượt.

Câu nối dự kiến tại `L05-2-01` đã tiếp thu tốt nhận xét lần trước. Nên giữ việc quay lại sai số \(2{,}18\) và chỉ ngay vào chuỗi phần thưởng vẫn quan sát được.

### Bước 5 — Ý tưởng và một cập nhật tính tay

**`L05-2-06`–`L05-2-09`: đạt ở mức thiết kế.**

Ví dụ cập nhật tại Mát cho phép sinh viên nhìn thấy một ước lượng thay đổi ngay khi có thêm một mẫu.

\[
\tfrac74+\tfrac12\left(-\tfrac12-\tfrac74\right)
=\tfrac58.
\]

Bản chung đã nêu rõ quy tắc cập nhật tổng quát tại `L05-2-07` và trường hợp riêng \(\alpha_n=1/n\) tại `L05-2-08`.

Cần giữ hai quyết định độc lập trong lời giảng và hình dự kiến.

- Quy tắc lần ghé quyết định mẫu nào được chọn.
- Bước học quyết định mẫu ấy làm bảng thay đổi bao nhiêu.

### Bước 6 — Listing rồi chạy tay hiện dần

**`L05-2-10` → `L05-2-11` → `L05-2-12`: đạt ở mức thiết kế.**

Listing được chia thành ba thủ tục có tên. Hai trang chạy tay đứng ngay sau listing và đã có quy ước fragment ứng với lời gọi hàm con.

Khi dựng `L05-2-11`–`L05-2-12`, cần thể hiện hai chiều duyệt bằng mũi tên khác nhau.

- Duyệt ngược để tính lợi tức.
- Duyệt xuôi để chọn lần ghé đầu tiên.

Lượt 2 đặc biệt hữu ích vì có hai lần ghé Mát liên tiếp. Nếu sinh viên chọn lần đầu theo chiều duyệt ngược, họ sẽ cập nhật sai mẫu.

### Bước 7 — Cài đặt

**`L05-2-13`: đạt ở mức thiết kế.**

Vị trí đúng sau chạy tay. Bản chung yêu cầu trang cài đặt không có đoạn mã.

Cần giữ sự phân biệt giữa kết thúc thật và cắt lượt. Thuật toán Monte Carlo đang học cần phần đuôi đầy đủ của lượt để tính lợi tức. Với TD tại `L05-3-10`, điểm cắt chưa phải trạng thái kết thúc nên không được tự động đặt giá trị tiếp nối bằng không.

### Bước 8 — Đánh giá thuật toán chính

**`L05-2-14`–`L05-2-18`: đạt ở mức thiết kế, đã cải thiện liên kết ví dụ–toán.**

Bản mới đã lên kế hoạch giải thích phương sai một mẫu và thay số cho phương sai trung bình mẫu.

\[
\frac{3{,}882}{389}\approx0{,}00998\le0{,}01.
\]

Cần giữ đủ phạm vi của Định lý 05.12 tại `L05-2-14`–`L05-2-15`.

- Các lượt độc lập, cùng phân phối trạng thái đầu.
- Mỗi lượt kết thúc với xác suất một.
- Trạng thái đang xét có xác suất được ghé dương.
- Môi trường Markov, chính sách cố định, thưởng bị chặn và \(\gamma<1\).

Không chệch và phương sai \(\sigma^2(s)/n\) được bảo đảm cho trung bình của \(n\) mẫu lần ghé đầu tiên. Không áp dụng nguyên kết luận đó cho bước học hằng hoặc cho mọi lần ghé.

Phần chi phí cần ghi rõ \(O(T)\) phép tính cho một lượt, cùng bộ nhớ giữ lượt và bảng. Điểm đích là \(v_\pi\), được xác định bởi kỳ vọng lợi tức và cũng là điểm bất động Bellman đã học.

### Bước 9 — Hai cải tiến

#### TD(0) — `L05-3-01`–`L05-3-16`

**Đạt về trình tự vòng rút gọn.**

- `L05-3-01` nêu giới hạn có số. Monte Carlo phải chờ bốn chuyển của lượt đầu và không cập nhật lần nào dưới \(\pi_1\).
- `L05-3-02` có bước cập nhật đầu tiên, từ bảng không đến giá trị Mát bằng một.
- `L05-3-03`–`L05-3-06` giải thích mục tiêu, sai số và bootstrap.
- `L05-3-07` tô dòng thay đổi.
- `L05-3-08`–`L05-3-09` chạy trên hai lượt chung.
- `L05-3-10` nêu lưu ý cài đặt.
- `L05-3-11`–`L05-3-14` đánh giá riêng.
- `L05-3-15`–`L05-3-16` đặt câu hỏi và bài tập cuối mạch.

Cụm “không cập nhật lần nào” tại `L05-3-01` đã xử lý đúng nhận xét lần trước. Không nên để hình dựng lại thành “không có lợi tức nào”, vì lợi tức chiết khấu có thể tồn tại dù quá trình không kết thúc.

Tại `L05-3-11`, dòng thay số độ chệch ở Mát đã được bổ sung. Kết quả \(\tfrac3{34}\) đúng với bảng ban đầu bằng không.

Tại `L05-3-12`–`L05-3-15`, phải giữ sự phân biệt giữa mục tiêu TD lý tưởng dùng \(v_\pi\) và mục tiêu đang học dùng \(V\). Phương sai \(16{,}5\) trong câu hỏi phản ví dụ là phù hợp.

Tại `L05-3-13`, điều kiện Robbins–Monro phải được phát biểu theo từng trạng thái.

\[
\sum_n\alpha_n(s)=\infty,\qquad
\sum_n\alpha_n(s)^2<\infty.
\]

Cần kèm điều kiện mọi trạng thái được cập nhật vô hạn lần với xác suất một. Bước học hằng trong ví dụ chạy tay không phải lịch bước học được Định lý 05.23 bảo đảm hội tụ hầu chắc chắn.

#### Cập nhật theo lô — `L05-4-01`–`L05-4-15`

**Đạt về trình tự vòng rút gọn.**

- `L05-4-01` có giới hạn định lượng \(1{,}36\) khi đổi thứ tự hai lượt.
- `L05-4-02`–`L05-4-03` có ý tưởng và cập nhật tính tay.
- `L05-4-04` tô dòng thay đổi.
- `L05-4-05`–`L05-4-06` chạy tay với hai mục tiêu.
- `L05-4-07`–`L05-4-11` đánh giá hai nghiệm, giả thiết và chi phí.

Đặc biệt, `L05-4-08` đã dự kiến dùng lại hình mô hình đếm của `L05-1-08`. Đây là một cải thiện quan trọng về mạch dẫn dắt. Sinh viên sẽ hiểu vì sao mốc đếm được giới thiệu ngay từ đầu.

Cần giữ đúng hai điều kiện bước học khác nhau.

- Monte Carlo theo lô có \(0<\alpha n(s)<2\).
- TD theo lô có điều kiện đủ \(0<\alpha n(s)\le1\) trong kết quả dùng tính co.

Không cần thêm trang cài đặt riêng cho vòng rút gọn này.

### Bước 10 — Câu hỏi và bài tập

**Vị trí các câu hỏi và bài tập đúng theo bản đồ hiện tại.**

- `L05-1-07` có câu hỏi đếm chuyển, `L05-1-08` có lời giải.
- `L05-2-19` có câu hỏi, `L05-2-20` có bài tập.
- `L05-3-15` có câu hỏi, `L05-3-16` có bài tập.
- `L05-4-12` có câu hỏi, `L05-4-13`–`L05-4-15` có bài tập tổng hợp và lời giải.

**Phát hiện cần sửa tại `L05-4-12` — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Theo `storyboard-chung.md` §1.9, câu hỏi hiện dự kiến là

> Trên hai lượt, từ bảng 0, với \(\alpha=\tfrac12\), giá trị Mát theo lô làm gì?

Câu hỏi chưa xác định mục tiêu cập nhật. Vì vậy, cả phương án C và D đều có thể đúng tùy cách hiểu.

- Với Monte Carlo lần ghé đầu theo lô, Mát có hai mẫu. Khi \(\alpha=\tfrac12\), ta có \(\alpha n(\mathrm M)=1\), bảng đạt trung bình mẫu ngay sau lượt quét đầu. Phương án C đúng.
- Với TD theo lô, Mát có bốn mẫu chuyển. Với cùng bước học, dãy giá trị dao động với biên độ tăng như Nhận xét 05.28. Phương án D đúng.

Nên sửa thành

> **Câu hỏi:** Trên hai lượt, từ bảng 0, với \(\alpha=\tfrac12\), giá trị Mát của TD theo lô thay đổi thế nào?

Đây là lỗi ở thiết kế câu hỏi mạch 4, không tính vào điểm nội dung riêng của mạch 1.

Đối với `L05-4-13`–`L05-4-15`, bản chung đã xác nhận có lời giải trên mặt trang. Khi dựng cần kiểm tra nhãn “Bài tập:” ở trang đề và “Lời giải:” ở các trang giải. Bài tập 05.6 trong ghi chú phù hợp với việc thêm lượt thứ ba và so sánh hai nghiệm.

### Kết luận về trình tự

**Không phát hiện đảo thứ tự lớn trong NT-RL-14.** Một bài toán, một thuật toán chính và hai cải tiến được duy trì nhất quán.

Điểm trừ về **Mạch dẫn dắt** của mạch 1 nằm ở `L05-1-05`–`L05-1-08`, nơi vai trò mốc so sánh có mô hình chưa đủ rõ. Điểm nối trở lại mốc này ở `L05-4-08` đã được cải thiện đáng kể.

---

## 5. Kiểm tra số liệu và các ranh giới kiến thức

### 5.1. Mô hình đếm — `L05-1-07`, `L05-1-08`

Tôi tính lại độc lập từ hai quỹ đạo.

Từ Mát có bốn chuyển với phần thưởng \(2,2,1,2\).

\[
\hat p(\mathrm N\mid\mathrm M)=\tfrac34,\qquad
\hat r(\mathrm M)=\tfrac74.
\]

Từ Nóng có ba chuyển với phần thưởng \(1,-10,-10\).

\[
\hat p(\mathrm M\mid\mathrm N)=\tfrac13,\qquad
\hat r(\mathrm N)=-\tfrac{19}{3}.
\]

Nghiệm của hệ đúng là

\[
\hat V=\left(-\tfrac{10}{13};-\tfrac{84}{13}\right).
\]

Sai số tuyệt đối tại Mát và Nóng lần lượt bằng

\[
\frac{482}{221}\approx2{,}181,\qquad
\frac{336}{221}\approx1{,}520.
\]

**Số liệu của bản sửa đúng.** Vấn đề ở `L05-1-08` là cách diễn đạt và biểu diễn sai số.

### 5.2. Monte Carlo và TD(0) trên cùng hai lượt

**`L05-2-06`–`L05-2-12`, `L05-3-08`–`L05-3-09`, `L05-4-01`.**

Tính ngược hai lượt cho các dãy lợi tức

\[
\left(\tfrac74;-\tfrac12;-3;-10\right),
\qquad
\left(-\tfrac12;-3;-10\right).
\]

Monte Carlo lần ghé đầu tiên với trung bình mẫu cho

\[
V_{\mathrm{MC}}=\left(\tfrac58;-\tfrac{21}4\right).
\]

TD(0) từ bảng không, với \(\alpha=\gamma=\tfrac12\), cho hai kết quả tùy thứ tự lượt.

\[
V_{1,2}=\left(\tfrac{93}{128};-\tfrac{117}{16}\right),
\qquad
V_{2,1}=\left(\tfrac{91}{128};-\tfrac{381}{64}\right).
\]

Khoảng cách tại Nóng bằng \(\tfrac{87}{64}\approx1{,}36\). Con số mở đầu mạch 4 đúng.

### 5.3. Không kết luận TD luôn tốt hơn Monte Carlo

**`L05-3-14`, `L05-4-08`–`L05-4-10`, `L05-5-03`–`L05-5-04`.**

Bản chung đã thể hiện đúng định hướng rằng nghiệm nào gần giá trị thật hơn phụ thuộc dữ liệu. Khi dựng cần giữ ba kết luận riêng.

- Trên hai lượt xe đua, TD(0) trực tuyến với bước học đang xét gần giá trị đúng hơn Monte Carlo lần ghé đầu tại Mát, xa hơn tại Nóng.
- Với cập nhật theo lô, sai số của TD tại Mát và Nóng là \(2{,}181\) và \(1{,}520\). Sai số của Monte Carlo lần ghé đầu theo lô là \(0{,}787\) và \(0{,}309\). Monte Carlo gần hơn tại cả hai trạng thái trên dữ liệu này.
- Trong ví dụ A–B, dưới giả thiết Markov, TD theo lô sử dụng thêm thông tin từ các lượt bắt đầu tại B nên được kỳ vọng có sai số nhỏ hơn khi đánh giá A trên dữ liệu mới.

Tại `L05-4-10`, chỉ nên dùng một hình kết quả cho A–B với hai giá trị \(0\) và \(\tfrac34\). Ví dụ này có \(\gamma=1\) và kết thúc sau nhiều nhất hai chuyển. Cần ghi rõ phạm vi riêng này để không áp dụng trực tiếp kết quả co với \(\gamma<1\).

### 5.4. Ranh giới với Bài 02–04

**`L05-1-02`, `L05-1-05`, `L05-1-08`.**

Mức nhắc lại hiện tại phù hợp. Không cần thêm định nghĩa hoặc chứng minh lại \(v_\pi\), Bellman, \(T_\pi\), tính co hay đánh giá chính sách lặp.

Việc chưa giải thích đầy đủ cách quét lặp của Bài 04 và cách tìm cặp giá trị đúng của xe đua trong phần kể lại không phải điểm trừ riêng. Hai kết quả này thuộc kiến thức tiên quyết.

---

## 6. Kiểm tra các yêu cầu trình bày chung

### 6.1. Những yêu cầu đã đáp ứng

- **`L05-1-01`** có bìa ngắn, không có câu luận điểm.
- **`L05-1-02`** đã bổ sung động lực không đổi và giữ điều kiện quan sát đủ trạng thái.
- **`L05-1-03`** có năm mục tiêu với động từ đánh giá được.
- **`L05-1-04`** có một dòng mỗi mạch, sơ đồ neo và tên hành động học.
- **`L05-1-06`–`L05-1-08`** dùng thống nhất xe đua, chính sách và hệ số chiết khấu.
- **`L05-1-07`–`L05-1-08`** có câu hỏi cụ thể và lời giải ngay trang tiếp theo.
- **`L05-1-10`** đúng ngoại lệ NT11.
- **Toàn mạch 1** không thấy mã nội bộ, mã trang hoặc huy hiệu số trái quy định trong phần chữ dự kiến lên mặt trang.

### 6.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế

**Điểm trừ — Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

Hai khái niệm chính của mạch mở đầu vẫn chưa có phi ví dụ đủ rõ.

**Bài toán dự đoán phi mô hình — `L05-1-05`–`L05-1-09`.** Đã có đặc tả bài toán, ví dụ và liên hệ thực tế. Nên bổ sung tình huống thay chính sách cần đánh giá trong khi giữ nguyên hai lượt như mục 3.4.

**Mô hình đếm — `L05-1-08`.** Đã có cách dựng, ví dụ và hệ quả của tần suất sai. Nên bổ sung phi ví dụ bỏ tự chuyển Mát về Mát như mục 3.6.

Không cần thêm khối định nghĩa riêng cho các tên phương pháp chỉ mới được giới thiệu trong mục tiêu và nội dung. Khung khái niệm đầy đủ của chúng phải được kiểm tại các trang thực sự triển khai phương pháp.

### 6.3. Dòng khóa của trang tiêu đề mạch

**`L05-2-00`, `L05-3-00`, `L05-4-00`, `L05-5-00`.**

Bản chung xác nhận cấu trúc trang tiêu đề mạch nhưng chưa có nội dung cụ thể của từng dòng khóa để chấm.

Có thể kiểm theo các mẫu sau khi dựng.

- `L05-2-00` — Lợi tức sau lần ghé · Trung bình mẫu · Điều kiện hội tụ.
- `L05-3-00` — Mục tiêu một bước · Sai số TD · Độ chệch và phương sai.
- `L05-4-00` — Cập nhật đồng thời · Hai nghiệm theo lô · Điều kiện bước học.

Mạch 1 không có trang tiêu đề mạch riêng. Không trừ điểm vì bìa thiếu dòng khóa.

### 6.4. Mật độ và khả năng dựng

**`L05-1-02`, `L05-1-05`, `L05-1-07`, `L05-1-08`, `L05-1-09`.**

Các trang này đều đang ở khoảng 34–35 âm tiết theo số đếm của storyboard. Chúng còn rất ít chỗ để thêm chữ.

Mọi đề xuất trong báo cáo nên thực hiện bằng thay thế câu cũ, chuyển thông tin sang hình có chức năng giải thích hoặc bỏ phần lặp. Không cộng tất cả đề xuất vào nội dung hiện có.

Đặc biệt, `L05-1-08` hiện chứa hình rộng 820 px, lời giải, giải thích mô hình đếm, công thức hai dòng và câu kết. Khi dựng nên ưu tiên diện tích cho ánh xạ giữa số liệu và công thức. Không thu nhỏ chữ để giữ toàn bộ nội dung trùng nhau.

Chưa có kết quả chạy `deck_lint.py` trên deck dựng, nên chưa thể xác nhận trung vị âm tiết toàn bộ 72 trang và số dòng thực tế của các listing.

---

## 7. Thứ tự ưu tiên chỉnh sửa tiếp theo

Có thể giữ nguyên 10 trang và 12 phút của mạch mở đầu.

1. **`L05-1-08` — Sửa ý nghĩa con số \(2{,}18\).** Đưa sai số lên đoạn nối hai giá trị, ghi rõ mốc so sánh có mô hình.
2. **`L05-1-05` → `L05-1-08` → `L05-2-01` — Làm rõ hai cách sử dụng dữ liệu.** Dùng chung sơ đồ đầu vào và đầu ra, một đường đi qua mô hình đếm, một đường dùng trực tiếp lợi tức.
3. **`L05-1-07` → `L05-1-08` — Cho hiện dần quá trình đếm.** Giữ bốn vị trí bắt đầu tại Mát, nhấn mạnh tự chuyển và nối số đếm tới phương trình.
4. **`L05-1-06`–`L05-1-08` — Hoàn thành hai phi ví dụ.** Chỉ thay đổi một thuộc tính trong mỗi trường hợp.
5. **`L05-1-02`, `L05-1-04`, `L05-1-09` — Tinh chỉnh trực quan.** Làm rõ phép quét cần mô hình, thao tác ghi bảng theo lô và nguyên nhân ô gộp mất tính Markov.
6. **`L05-4-12` — Chỉ rõ mục tiêu TD trong câu hỏi theo lô.** Việc này cần được sửa trước khi chốt phần trắc nghiệm toàn bài.

Sau các sửa đổi trên, lời kể mong muốn của sinh viên khi kết thúc `L05-1-10` là

> Em không biết xác suất chuyển, nhưng vẫn tính được lợi tức của từng lượt đã kết thúc. Em có thể dùng dữ liệu để dựng một mô hình rồi giải hệ, song mô hình dựng từ ít lượt có thể sai đáng kể. Vì giá trị là kỳ vọng của lợi tức, em muốn tìm cách ước lượng giá trị trực tiếp từ những gì đã quan sát.

Đây là điểm xuất phát tự nhiên cho Monte Carlo ở mạch 2.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Không trừ điểm vì thiếu lời giải tại `L05-1-10`, thiếu trang tiêu đề riêng cho mạch 1, nguồn ứng dụng nằm ở ghi chú và tài liệu tham khảo, hay vì quy trình đầy đủ của các thuật toán được dành cho các mạch sau.

## 9. Bảng điểm mạch 1 sau chỉnh sửa

Bản mới tiến bộ ở cả bảy tiêu chí. Điểm tăng rõ nhất thuộc về việc nối các số liệu xe đua với phương trình và việc giải thích cơ sở để học từ lượt quan sát. Các điểm dưới đây chấm bản hiện tại, trước khi thực hiện những đề xuất mới trong báo cáo.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8 — Đã thấy rõ lý do cần học từ lượt, còn phải tự phân biệt phương pháp có mô hình và phi mô hình ở L05-1-05–08. |
| Hiểu trực quan thuật toán | 8 | Mốc 8 — Kể được cách dựng mô hình đếm và cơ sở lấy trung bình lợi tức, nhưng thao tác đặc trưng của TD và theo lô ở L05-1-04 còn phải đoán. |
| Mạch dẫn dắt | 8,5 | Mốc 8 — Đúng trình tự NT-RL-14 và có điểm nối trở lại mốc đếm, còn thiếu sự phân loại rõ cách giải ở L05-1-08. |
| Trực quan hóa | 8,5 | Mốc 8 — Hình xe đua và sơ đồ neo đã cải thiện, quá trình chuyển từ quỹ đạo sang số đếm rồi tới công thức ở L05-1-07–08 chưa được đặc tả đầy đủ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 — Dòng thay số tại Mát đã nối đúng các số hạng, nhưng ý nghĩa của sai số 2,18 tại L05-1-08 còn dễ bị đọc nhầm. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 — Đã có trực giác giải thích chiều sai số, còn cần tách rõ nguyên nhân định tính và độ lớn sai số quan sát được ở L05-1-08. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 — L05-1-02 đã làm rõ lợi tức tính được từ lượt, còn thiếu đối chiếu trực quan giữa dựng mô hình và học trực tiếp tại L05-1-05–08. |
