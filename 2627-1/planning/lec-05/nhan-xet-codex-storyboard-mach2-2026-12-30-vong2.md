# Nhận xét của Codex: storyboard mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 24 trang (L05-2-00, L05-2-01, L05-2-05, L05-2-06, L05-2-09, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-18, L05-2-19, L05-2-20, L05-2-02, L05-2-03, L05-2-04, L05-2-07, L05-2-08, L05-2-16, L05-2-17, L05-1-02, L05-2-15, L05-1-07, L05-4-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-2-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 05 — Mạch 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung «Mặt trang» và mô tả hình dự kiến trong `storyboard-mach.md`. Những thông tin được biết thêm khi đọc ghi chú và storyboard chung sẽ được phân biệt ở các mục sau.*

### 1.1. Ý đồ của phần này

Mô hình dựng bằng cách đếm trên hai lượt xe đua cho kết quả sai khá nhiều ở Mát, trong khi mỗi lượt đã có sẵn những lợi tức có thể dùng để ước lượng trực tiếp giá trị của chính sách. Em học cách chọn một lợi tức cho mỗi trạng thái trong mỗi lượt, đưa các lợi tức ấy vào bảng bằng phép tính trung bình, rồi xem ước lượng chính xác đến đâu khi có thêm dữ liệu. Cuối cùng, em thấy cách này phải chờ hết lượt mới học được và có thể cần rất nhiều bước tương tác.

Em hiểu mục đích và lý do của mạch từ L05-2-01, L05-2-06 và L05-2-18. Việc chính sách được giữ cố định trong toàn bộ quá trình học và tác tử không biết hàm động lực được ngầm dùng, nhưng nếu chỉ đọc riêng mạch này thì **không rút ra được từ trang chiếu** một cách đầy đủ ở L05-2-01, L05-2-10.

### 1.2. Các phương pháp và thuật toán

#### Monte Carlo lần ghé đầu tiên — L05-2-01–15

**Ý tưởng.** Mỗi lượt có ghé một trạng thái cung cấp một mẫu lợi tức từ lần ghé sớm nhất, và trung bình của những mẫu này dùng để ước lượng giá trị của trạng thái.

Em có thể kể lại cách chạy như sau.

1. Tạo hai bảng ban đầu bằng không. Một bảng ghi giá trị đang ước lượng, một bảng ghi số mẫu đã dùng ở từng trạng thái.
2. Cho xe chạy theo chính sách cần đánh giá và ghi lại lượt. Nếu lượt bị cắt khi chưa kết thúc thì bỏ lượt đó.
3. Khi lượt kết thúc, đi ngược từ cuối lượt. Ở mỗi vị trí, lấy phần thưởng ngay sau vị trí ấy cộng với lợi tức đã chiết khấu của phần còn lại.
4. Sau khi có mọi lợi tức, tạo một tập rỗng và đọc lại lượt từ đầu.
5. Nếu gặp một trạng thái chưa có trong tập, đánh dấu trạng thái đó, tăng số mẫu của nó và sửa giá trị đang lưu bằng mẫu vừa nhận.
6. Nếu đã gặp trạng thái ấy trong lượt, giữ nguyên cả số mẫu lẫn giá trị.
7. Sang lượt mới, xóa tập đánh dấu và giữ hai bảng.
8. Sau khi xử lý hết các lượt, trả về bảng giá trị và bảng đếm.

Ở lượt 1, em cập nhật Mát và Nóng khi gặp hai trạng thái ấy lần đầu. Hai lần gặp lại không làm thay đổi bảng. Ở lượt 2, dù xe ở Mát hai bước liên tiếp, em vẫn chỉ cập nhật Mát một lần.

**Vì sao làm như vậy được?** Khi xe tới cùng một trạng thái, phần tương lai có cùng phân phối dù xe đã đi qua những lịch sử khác nhau. Vì thế lợi tức từ lần ghé đầu có kỳ vọng đúng. Lấy một mẫu từ mỗi lượt độc lập cho các mẫu độc lập, nên có thể dùng trung bình để ước lượng giá trị.

**Khác cách làm trước.** Em dùng lợi tức quan sát được để sửa bảng. Cách đánh giá lặp của Bài 04 cần tính kỳ vọng theo mô hình.

Em hiểu được hai chiều duyệt. Tuy nhiên, hậu quả cụ thể của việc đánh dấu trạng thái ngay trong lúc duyệt ngược **không rút ra được từ trang chiếu** một cách trực tiếp ở L05-2-10–13. Em phải tự thử chạy sai mới phát hiện mình đã chọn lần ghé cuối.

#### Monte Carlo mọi lần ghé — L05-2-03, L05-2-16, L05-2-19

**Ý tưởng.** Dùng tất cả các lợi tức bắt đầu tại trạng thái đang xét để tận dụng thêm mẫu trong mỗi lượt.

Em vẫn sinh lượt và tính ngược các lợi tức. Khi đọc lại lượt, em dùng cả những lần gặp lại trạng thái, tăng số mẫu và sửa bảng ở mỗi lần gặp.

Sau hai lượt, Mát có bốn mẫu thay vì hai, Nóng có ba mẫu thay vì hai. Các mẫu trong cùng lượt có thể dùng chung một đoạn phần thưởng tương lai, nên em không còn coi tất cả chúng là độc lập.

Em biết phương pháp vẫn hội tụ khi có thêm điều kiện về số lần ghé. Tuy nhiên, những điều sau **không rút ra được từ trang chiếu** ở L05-2-16, L05-2-19.

- Cụ thể phải bỏ dòng nào trong thuật toán trước.
- Ước lượng đang xét là tổng mọi lợi tức được chọn chia cho tổng số mẫu, với mỗi mẫu có trọng số bằng nhau.
- Vì sao phép chia cho một số mẫu ngẫu nhiên có thể làm mất tính không chệch ở hữu hạn lượt.

#### Cập nhật với bước học hằng — L05-2-07–08, L05-2-17

**Ý tưởng.** Mỗi khi có mẫu mới, đưa giá trị cũ về phía mẫu đó một phần cố định của khoảng cách giữa hai số.

Em chọn mẫu như trước, tính khoảng cách có dấu giữa mẫu mới và giá trị cũ, lấy một phần cố định của khoảng cách ấy rồi cộng vào giá trị cũ. Với bước học bằng một nửa, mỗi lần cập nhật đưa giá trị tới trung điểm.

Khác với trung bình mẫu, mẫu mới luôn có trọng số lớn, còn ảnh hưởng của các mẫu cũ và giá trị khởi tạo giảm dần. Vì mẫu mới có thể khác xa mẫu trước nên bảng tiếp tục dao động.

Em hiểu được cách tính giá trị sau hai lượt. Cách suy ra phương sai giới hạn bằng \(1{,}29\) và điều kiện để kết luận tiếp tục dao động **không rút ra được từ trang chiếu** ở L05-2-17.

#### Hai cách làm được nhắc lại — L05-2-01, L05-2-06

Em biết mô hình đếm cho kết quả sai \(2{,}18\) ở Mát và đánh giá lặp dùng kỳ vọng theo hàm động lực.

Cách dựng mô hình đếm, giải hệ và tính sai số trên **không rút ra được từ trang chiếu** nếu chỉ đọc L05-2-01 và L05-2-06. Đây là phần em cần nhớ từ mạch mở đầu.

### 1.3. Các công thức chính

#### Giá trị và lợi tức — L05-2-01, L05-2-10–13

Với

\[
\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s),
\]

em hiểu \(S_t\) là trạng thái xe đang ở tại thời điểm đang xét, \(G_t\) là lợi tức từ đó tới cuối lượt. Nếu xét nhiều khả năng diễn ra dưới cùng chính sách, lấy trung bình lợi tức khi xe ở trạng thái ấy thì được giá trị thật cần ước lượng.

Trong phép tính ngược

\[
G_t=R_{t+1}+\gamma G_{t+1},
\]

phần thưởng ngay sau bước hiện tại được giữ nguyên. Phần lợi tức từ bước kế tiếp được nhân với hệ số chiết khấu. Khi lượt đã kết thúc, phần còn lại bằng không.

Ở lượt 1, em đi ngược qua các giá trị \(-10,-3,-1/2,7/4\). Chẳng hạn \(-3\) xuất hiện vì xe nhận \(2\), rồi chịu một nửa ảnh hưởng của phần thưởng \(-10\).

#### Kỳ vọng sau lần ghé thứ \(k\) — L05-2-03–05

\(N_e(s)\) đếm số lần ghé trạng thái trong một lượt. \(k\) là số thứ tự lần ghé, còn \(t_k\) là thời điểm diễn ra lần ghé đó.

Công thức ở L05-2-04 nói rằng nếu có khả năng xuất hiện lần ghé thứ \(k\), thì khi chỉ xét những lượt có lần ghé ấy, lợi tức từ đó vẫn có kỳ vọng bằng giá trị của trạng thái.

Trong chứng minh, hàm chỉ báo giúp giữ lại những trường hợp lần ghé đang xét diễn ra đúng tại một thời điểm nhất định. Tính Markov cho phép thay kỳ vọng phần tương lai bằng giá trị của trạng thái. Cộng các trường hợp rồi chia cho xác suất có lần ghé ấy sẽ được kết quả cần chứng minh.

Em thấy hai lịch sử tới Mát được đặt cạnh nhau. Tuy nhiên, sự khác biệt giữa **cùng phân phối của tương lai** và **cùng giá trị lợi tức đã quan sát** chưa được làm nổi bật bằng số trên hình L05-2-04.

#### Quy tắc cập nhật — L05-2-07

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em đọc được cả bốn thành phần.

- \(V(s)\) là giá trị đang lưu.
- \(Y\) là mục tiêu được tính từ dữ liệu.
- \(Y-V(s)\) cho biết cần đi về phía nào và cách mục tiêu bao xa.
- \(\alpha\) xác định phần khoảng cách sẽ đi trong lần cập nhật này.

Ở Mát sau lượt 2, giá trị cũ là \(7/4\), mục tiêu là \(-1/2\), sai lệch là \(-9/4\). Đi một nửa khoảng cách, tức thay đổi \(-9/8\), em được \(5/8\).

Trục số giúp em hiểu phép tính này mà không cần nhớ máy móc công thức.

#### Trung bình mẫu cập nhật dần — L05-2-08

\[
V_n(s)=
\frac{(n-1)V_{n-1}(s)+g_n(s)}{n}
=
V_{n-1}(s)+\frac1n[g_n(s)-V_{n-1}(s)].
\]

Trung bình cũ nhân với số mẫu cũ cho tổng các mẫu đã có. Cộng mẫu mới rồi chia cho số mẫu mới cho trung bình mới. Biến đổi công thức cho thấy có thể thực hiện việc đó chỉ với giá trị đang lưu, số mẫu và mẫu vừa nhận.

Em hiểu vì sao bước học bằng nghịch đảo số mẫu là một trường hợp riêng của quy tắc cập nhật.

Nhưng việc bảng so sánh trên trang này dùng lần ghé đầu tiên và khởi tạo bằng không **không rút ra được từ trang chiếu** L05-2-08 nếu chưa đọc các trang chạy tay phía sau.

#### Mục tiêu Monte Carlo — L05-2-09

Mục tiêu là toàn bộ lợi tức từ lần ghé đang xét tới cuối lượt. Khi tính mục tiêu, em không dùng giá trị dự đoán đang có trong bảng.

Ở lượt 1, lợi tức từ lần ghé Mát đầu tiên bằng \(7/4\). Chỉ dùng phần thưởng \(2\) của chuyển đầu tiên sẽ bỏ mất những phần thưởng còn lại.

Vì sao kỳ vọng riêng của phần thưởng đầu bằng \(3/2\) **không rút ra được từ trang chiếu** L05-2-09.

#### Không chệch, phương sai và hội tụ — L05-2-14–16

Em hiểu ba kết luận trên L05-2-14 như sau.

- \(\mathbb E[V_n(s)]=v_\pi(s)\) nghĩa là nếu lặp lại việc lấy cùng số mẫu nhiều lần, trung bình của các ước lượng sẽ bằng giá trị thật.
- \(\operatorname{Var}(V_n(s))=\sigma^2(s)/n\) nghĩa là phương sai của một mẫu được chia cho số mẫu khi lấy trung bình các mẫu độc lập.
- Xác suất giới hạn bằng giá trị thật bằng một nghĩa là khi tiếp tục có thêm lượt, bảng sẽ hội tụ hầu chắc chắn.

Ở Mát, dùng phương sai một mẫu khoảng \(3{,}882\), em tính được cần ít nhất 389 mẫu để độ lệch chuẩn của ước lượng không vượt \(0{,}1\). Muốn giảm độ lệch chuẩn một nửa thì cần gấp bốn số mẫu.

Những mắt xích sau **không rút ra được từ trang chiếu** một cách đầy đủ.

- **L05-2-14:** vì sao xác suất ghé dương bảo đảm số mẫu của trạng thái tăng vô hạn khi số lượt tăng.
- **L05-2-14–15:** vì sao ở Mát có thể chuyển từ 389 mẫu sang 389 lượt.
- **L05-2-15:** cách tính mômen bậc hai \(9688/1649\).
- **L05-2-16:** vì sao luật mạnh số lớn áp dụng được khi các mẫu trong một lượt phụ thuộc nhau và giới hạn cụ thể của ước lượng là gì.

#### Trọng số khi bước học hằng — L05-2-17

\[
V_n=(1-\alpha)^nV_0+
\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i.
\]

Giá trị đầu còn lại một phần sau mỗi lần cập nhật. Mỗi mẫu mới được đưa vào với trọng số bằng bước học, rồi trọng số của nó tiếp tục giảm sau những lần cập nhật tiếp theo.

Với bước học bằng một nửa và hai mẫu, giá trị đầu chiếm một phần tư, mẫu thứ nhất chiếm một phần tư, mẫu thứ hai chiếm một nửa. Em cộng ba phần có trọng số để được \(3/16\).

Cách tính ra \(1{,}29\) **không rút ra được từ trang chiếu** L05-2-17.

#### Chi phí và câu hỏi kiểm tra — L05-2-18–19

Mỗi lượt dài \(T\) bước cần số phép tính tỉ lệ với \(T\). Hai bảng cần bộ nhớ tỉ lệ với số trạng thái, còn việc lưu lượt cần bộ nhớ tỉ lệ với chiều dài lượt.

Vạch trung bình tám bước trên hình giải thích vì sao 389 lượt cần khoảng 3 100 bước tương tác.

Ở câu hỏi kiểm tra, em hiểu cách bước học hằng còn giữ một phần tư trọng số của giá trị khởi tạo sau hai lần cập nhật, khiến kỳ vọng chỉ bằng \(18/17\).

Riêng kết luận về phương án C **không rút ra được từ trang chiếu** L05-2-19. Em biết mẫu số ngẫu nhiên, nhưng chưa biết vì sao điều đó đủ để loại phương án này.

---

## 2. Nhận định sau khi đối chiếu bản trước và ghi chú

**Bản sửa đã tiến bộ rõ nhất ở phần giải thích cơ sở của thuật toán và phần chạy tay.** Sinh viên hiện có thể tự lần theo quá trình chọn mẫu, hiểu phép cập nhật trên trục số và giải thích được vì sao bước học \(1/n\) cho trung bình mẫu.

Quyết định có giá trị nhất là gộp trang định nghĩa với ví dụ và phi ví dụ, dùng vị trí được giải phóng để tách hội tụ mọi lần ghé khỏi bước học hằng. Cách bố trí này xử lý đúng vấn đề lớn nhất của bản trước mà vẫn giữ 21 trang.

Phần đánh giá thống kê vẫn là nơi cần chỉnh nhiều nhất. Một số nội dung được ghi là đã sửa trong mục «Quyết định» hoặc «Số đếm», nhưng chưa thực sự xuất hiện trong «Mặt trang». Đây là nguyên nhân chính khiến một số tiêu chí chưa đạt mốc 9.

Tôi đã đối chiếu với `ghi-chu.md` và tính lại độc lập các kết quả sau.

- **L05-2-08, L05-2-11–12:** hai lượt cho \(V=(5/8,-21/4)\), sai số tương ứng khoảng \(0{,}79\) và \(0{,}31\). Với bước hằng \(1/2\), kết quả là \((3/16,-41/8)\).
- **L05-2-15:** phương sai một mẫu bằng khoảng \(3{,}881996\). Với 388 mẫu, độ lệch chuẩn còn khoảng \(0{,}100026\). Với 389 mẫu, độ lệch chuẩn giảm xuống khoảng \(0{,}099897\).
- **L05-2-16–17:** mọi lần ghé với trung bình mẫu cho \((-19/16,-41/6)\). Bước hằng \(1/2\) với mẫu lần ghé đầu độc lập có phương sai giới hạn khoảng \(1{,}294\) tại Mát.
- **L05-2-18:** số bước trung bình của 389 lượt là 3 112. Xác suất lượt dài hơn 20 bước xấp xỉ \(0{,}05086\).
- **L05-2-20:** chạy lượt 3 rồi lượt 1 cho \((15/8,-9/4)\), đúng kết quả dự kiến. Không đưa kết quả này lên mặt trang bài tập.

Không phát hiện sai số tính toán trong các bảng chạy tay và ví dụ số của mạch 2.

## 3. Mức độ thực hiện các đề xuất lần trước

Các mã trang dưới đây là mã của **bản mới**. Số mục trong ngoặc là mục tương ứng của `nhan-xet-truoc.md`.

### 3.1. Những đề xuất đã thực hiện tốt

- **L05-2-01 — Làm rõ thứ đang được ước lượng (§4.1).** Câu nối mới đã nêu cả sai số của mô hình đếm và khả năng dùng trực tiếp lợi tức. Câu dưới công thức có điều kiện xe ở trạng thái đang xét. Khóa cuối L05-2-00 đã dùng đúng quan hệ tỉ lệ nghịch.
- **L05-2-02–03 — Phân biệt các lần ghé (§4.2).** Đã gộp định nghĩa với hình hai khung, giữ phi ví dụ chỉ vi phạm tính sớm nhất. Bảng tách Nóng theo từng lượt, giải quyết được sự nhập nhằng của hai số \(-10\).
- **L05-2-04–05 — Trực quan hóa tính Markov (§4.3).** Hai lịch sử tới Mát và hai cây tương lai giống nhau là cải tiến tốt. Chứng minh đã có ba ý bằng lời, chú giải hàm chỉ báo và dòng kết quả sau khi cộng.
- **L05-2-07 — Trục số cho quy tắc cập nhật (§4.5).** Đã có giá trị cũ, mục tiêu, giá trị thật, mũi tên sai lệch và mũi tên điều chỉnh. Đây là trang có sự kết hợp giữa hình và công thức tốt nhất mạch.
- **L05-2-08 — Trung bình gia tăng (§4.6).** Phép biến đổi hai dòng đã được đưa lên mặt trang. Sinh viên có thể tự giải thích nguồn gốc của bước học \(1/n\).
- **L05-2-10–13 — Listing và cài đặt (§4.8).** Đã bỏ lựa chọn bước hằng khỏi thủ tục cập nhật trung bình, nói rõ hai chiều duyệt và những gì cần giữ khi chuyển lượt. Trang cài đặt tập trung vào lỗi có thể làm sai kết quả.
- **L05-2-16–17 — Tách hai lựa chọn (§4.10).** Đã thực hiện đúng đề xuất bố trí lại. Kết quả \(1{,}29\) được gắn với mẫu lần ghé đầu độc lập. Thanh trọng số và phép thay số \(3/16\) khớp nhau.
- **L05-2-18 — Nối phương sai với chi phí (§4.11).** Đã đưa 389 lượt và khoảng 3 100 bước vào cùng câu. Giới hạn chờ hết lượt trở thành lý do cụ thể để chuyển sang TD.
- **L05-2-20 — Đề bài tự đủ dữ kiện (§4.13).** Đã bổ sung hệ số chiết khấu, giữ cả hai lượt, có điều kiện khởi tạo và không in lời giải.

### 3.2. Những đề xuất mới thực hiện một phần

- **L05-2-00, L05-2-06 — Ý đồ của mạch (§4.1, §4.4).** Thao tác mỗi lượt góp một mẫu đã hiện rõ ở L05-2-06, nhưng chưa trở thành một khóa kiến thức ở trang tiêu đề. Liên hệ với ứng dụng lấy mẫu từ các ván riêng chưa được đưa trở lại.
- **L05-2-03, L05-2-16 — Lý do chọn lần ghé đầu (§4.4).** Nhận xét về phần thưởng dùng chung đã được chuyển lên sớm. Hình hai ngoặc vẫn chỉ xuất hiện ở L05-2-16. Câu kết ở L05-2-03 còn khẳng định sự phụ thuộc quá mạnh so với lý do được đưa ra.
- **L05-2-08–09 — Mục tiêu Monte Carlo (§4.6–4.7).** Đã nói rõ mục tiêu không đọc bảng và phải gom phần thưởng tới hết lượt. Bối cảnh của bảng so sánh vẫn nằm trong ghi chú diễn giả. Con số \(3/2\) vẫn xuất hiện mà chưa có đường tính trên trang.
- **L05-2-11–12 — Hai chiều duyệt (§4.8).** Đã diễn đạt bằng lời và tách dãy lợi tức thành công thức hiển thị. Hình hai mũi tên đề xuất lần trước chưa được thực hiện.
- **L05-2-14–15 — Ba kết quả thống kê (§4.9).** Đã bổ sung điều kiện cùng phân phối, chú giải phương sai một mẫu và tên các kết luận. Quan hệ giữa số lượt và số mẫu, lý do của từng kết luận và hình biểu diễn mức giảm độ lệch chuẩn vẫn thiếu.
- **L05-2-19 — Phạm vi câu hỏi (§4.12).** Đã giới hạn trạng thái ở Mát và có phép tính loại B. Lời giải C mới nêu hiện tượng mẫu số ngẫu nhiên, chưa giải thích đúng mức bảo đảm.

### 3.3. Đề xuất về trình tự chưa được thực hiện

**L05-2-07–09 — Mạch dẫn dắt.** Bản trước đề nghị giải thích mục tiêu Monte Carlo ngay sau quy tắc cập nhật chung, rồi mới suy ra trường hợp riêng của bước học. Bản mới vẫn giữ thứ tự cũ.

Đây là điểm còn đáng sửa vì sinh viên phải theo dõi hai lựa chọn đồng thời trong khi mới hiểu đầy đủ một lựa chọn.

---

## 4. Kiểm trình tự NT-RL-14 theo mười bước

`storyboard-chung.md` xác nhận toàn bài có **một bài toán, một thuật toán chính, hai mạch cải tiến, 5 mạch và 72 trang trong 120 phút**. Mạch 2 có 21 trang, 34 phút.

Tệp chung được cung cấp kết thúc tại đầu mục 3. Vì vậy, có thể kiểm trực tiếp mặt trang của mạch 2 và kiểm kế hoạch của các mạch còn lại qua bản đồ, mục tiêu, bảng công thức, câu hỏi cùng phần đối chiếu ghi chú. Tôi không trừ điểm mạch 2 cho những chi tiết mặt trang khác chưa được cung cấp.

### 4.1. Bài toán — L05-1-05

**Đạt theo bản đồ.** Đúng bài toán dự đoán phi mô hình cho chính sách cố định, dữ liệu sinh theo chính sách đó, không biết \(p\).

L05-1-05 cần giữ đúng giới hạn thừa hưởng từ Bài 04. Đánh giá chính sách bằng quy hoạch động cần hàm động lực để tính kỳ vọng tại từng trạng thái.

Bìa L05-1-01 không có luận điểm. L05-1-10 đặt câu hỏi trung tâm đúng vai trò của NT11.

### 4.2. Ví dụ — L05-1-06–08

**Đạt.** Xe đua, chính sách chọn đều và hệ số chiết khấu \(1/2\) được giữ xuyên suốt ví dụ chính.

Mốc đếm tần suất rồi giải hệ ở L05-1-08 tạo được lý do chuyển sang Monte Carlo. Đặc biệt, tần suất Mát sang Nóng bằng \(3/4\), trong khi xác suất thật bằng \(1/4\), giúp giải thích sai số \(2{,}18\).

### 4.3. Ứng dụng thực tế có nguồn — L05-1-09

**Đạt về vị trí và có nguồn trong ghi chú.** Ghi chú §1.3 dẫn Sutton và Barto (2018), §16.6, tr. 445–446 cho mạng giá trị của AlphaGo.

Ứng dụng này phù hợp nhất để nối lại ở L05-2-06 vì việc lấy một thế cờ từ mỗi ván riêng minh họa trực tiếp lý do quan tâm tới sự phụ thuộc giữa các mẫu.

Cần giữ đúng phạm vi của ví dụ. Mạng giá trị AlphaGo được dùng để minh họa đánh giá chính sách cố định. Các ứng dụng khác trong ghi chú có thể thay đổi chính sách trong quá trình học.

### 4.4. Tính chất — L05-2-01–05

**Đạt tốt.** Trình tự đi từ thời điểm cố định tới lần ghé, quy tắc chọn mẫu, kỳ vọng sau lần ghé ngẫu nhiên và ý tưởng chứng minh.

L05-2-03 đã giới thiệu \(t_k\) trước khi dùng trong mệnh đề. Điểm chuyển đột ngột được nêu lần trước về cơ bản đã được khắc phục.

### 4.5. Ý tưởng và một cập nhật tính tay — L05-2-06–09

**Đủ thành phần.** L05-2-06 cho thấy hai mẫu và kết quả trung bình. L05-2-07 có đầy đủ phép thay số, trước listing.

**Điểm trừ — Mạch dẫn dắt, L05-2-07–09.** Sau khi mở ra hai thành phần là mục tiêu và bước học, mạch đi sâu vào bước học rồi quay lại giải thích mục tiêu.

Đề nghị đổi thứ tự trình bày, giữ nội dung trên các trang hiện có.

**L05-2-06 → L05-2-07 → L05-2-09 → L05-2-08 → L05-2-10.**

Sinh viên lần lượt biết cần lấy trung bình, có quy tắc chung nào để cập nhật, đưa đại lượng nào vào vị trí mục tiêu, rồi chọn bước học nào để duy trì trung bình.

### 4.6. Listing và chạy tay hiện dần — L05-2-10–12

**Đạt tốt.** Listing có tên đầy đủ, đầu vào, đầu ra, khởi tạo, thủ tục chính và hai hàm con. Hai cột nằm trong giới hạn dòng.

Hai trang ngay sau listing là chạy tay hiện dần. Các hàng giữ nguyên bảng cũng được hiển thị, giúp kiểm tra trực tiếp quy tắc lần ghé đầu tiên.

### 4.7. Cài đặt — L05-2-13

**Đạt tốt.** Đúng vị trí, không có đoạn mã. Bốn lưu ý tương ứng với những lỗi cài đặt quan trọng.

Việc nêu hệ quả của bỏ lượt bị cắt là cải tiến đáng giữ.

### 4.8. Đánh giá — L05-2-14–18

**Đủ các nội dung chính.** Có đích hội tụ, điều kiện hội tụ, không chệch, phương sai, bước học hằng, thời gian, bộ nhớ và độ trễ cập nhật.

**Điểm trừ — Mạch dẫn dắt, L05-2-14–17.** Việc tách trang đã giải quyết sự lẫn lộn giữa hai trục lựa chọn ở bố cục. Tuy nhiên, khi chuyển từ L05-2-15 sang L05-2-16 rồi L05-2-17, người đọc chưa được báo rõ đại lượng nào đang được giữ nguyên và đại lượng nào đang thay đổi.

Cần chỉ rõ phạm vi của từng kết quả.

- L05-2-14 xét lần ghé đầu với trung bình mẫu.
- L05-2-16 giữ trung bình mẫu và thay quy tắc chọn lần ghé.
- L05-2-17 trở lại mẫu lần ghé đầu và thay bước học.

Ở L05-2-14, đích \(v_\pi\) đã xuất hiện trong công thức hội tụ. Có thể làm rõ điều kiện cân bằng bằng một dòng diễn giải ngắn rằng sai lệch trung bình bằng không khi giá trị đang lưu bằng kỳ vọng của mục tiêu. Không cần định nghĩa lại toán tử Bellman.

### 4.9. Hai cải tiến — L05-3-01–14 và L05-4-01–11

**Đạt vòng rút gọn theo bản đồ.**

**TD(0), L05-3-01–14.** Giới hạn có số là Monte Carlo phải chờ bốn chuyển của lượt 1 và không cập nhật lần nào dưới chính sách \(\pi_1\). Ý tưởng có cập nhật đầu tại Mát bằng \(1\), tiếp theo là listing tô dòng đổi, chạy tay trên cùng hai lượt, cài đặt và đánh giá riêng.

Ở L05-3-11–14 cần giữ các phân biệt của ghi chú §3.3–3.4.

- Mục tiêu TD dùng bảng đang học có thể chệch.
- So sánh phương sai có bảo đảm phải phân biệt mục tiêu lý tưởng dùng giá trị thật với mục tiêu thực tế dùng bảng đang học.
- Hội tụ dạng bảng cần trạng thái Markov, dữ liệu theo chính sách, mỗi trạng thái được cập nhật vô hạn lần và hai điều kiện Robbins–Monro theo từng trạng thái.

\[
\sum_n\alpha_n(s)=\infty,\qquad
\sum_n\alpha_n(s)^2<\infty.
\]

**Cập nhật theo lô, L05-4-01–11.** Đổi thứ tự hai lượt làm giá trị Nóng của TD(0) lệch \(1{,}36\). Ý tưởng giữ bảng cố định trong lượt quét có cập nhật đầu \(7/8\) tại Mát. Listing, chạy tay và phần giải thích hai nghiệm đều có vị trí tương ứng.

L05-4-07–11 cần giữ đúng điều kiện của ghi chú. Monte Carlo theo lô dùng \(0<\alpha n(s)<2\). Với TD theo lô, \(0<\alpha n(s)\leq1\) là điều kiện đủ trong phạm vi mệnh đề.

**L05-4-09–10 — Kiểm ranh giới so sánh.** Trên hai lượt xe đua, sai số nghiệm Monte Carlo lần ghé đầu ở Mát và Nóng là \(0{,}79\) và \(0{,}31\), nhỏ hơn \(2{,}18\) và \(1{,}52\) của nghiệm TD theo lô. Với A–B, chỉ cần dòng kết quả tại A bằng \(0\) và \(3/4\), kèm giải thích rằng với quá trình Markov, TD được kỳ vọng tận dụng tốt hơn thông tin tại B.

Đúng chủ trương giữ một ví dụ chung có tính tay và tránh kết luận TD tốt hơn MC một cách vô điều kiện.

### 4.10. Câu hỏi và bài tập — L05-1-07, L05-2-19–20, L05-3-15–16, L05-4-12–15

**Đạt về bố trí.** Mỗi mạch nội dung có câu hỏi nhanh. Mạch 2 và mạch 3 có bài tập riêng. Bài tập tổng hợp kèm lời giải nằm cuối mạch 4.

Có một chi tiết cần kiểm khi dựng **L05-4-12**, theo câu hỏi ghi tại mục 1.9 của storyboard chung. Câu hỏi hiện dùng cụm “giá trị Mát theo lô” nhưng đáp án phân kỳ phụ thuộc vào việc dùng mục tiêu TD. Cần gọi rõ “giá trị Mát theo lô với mục tiêu TD” để tránh hai cách hiểu.

**Kết luận về NT-RL-14.** Không thiếu hay đảo một bước lớn nào trong kế hoạch. Hai điểm trừ về trình tự của mạch 2 nằm trong cách triển khai bước 5 và bước 8, chủ yếu ở L05-2-07–09 và L05-2-14–17.

---

## 5. Những chỗ cần sửa tiếp theo góc nhìn sinh viên

### 5.1. Sửa lập luận về sự phụ thuộc của hai lợi tức

**L05-2-03, L05-2-16 — Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán**

Câu hiện tại ở L05-2-03 là:

> Hai mẫu \(7/4\) và \(-3\) của Mát ở lượt 1 chung phần thưởng cuối lượt, nên phụ thuộc nhau.

Có hai vấn đề.

Thứ nhất, \(7/4\) và \(-3\) là hai giá trị đã quan sát. Tính độc lập hay phụ thuộc là thuộc tính của các biến ngẫu nhiên sinh ra các giá trị đó.

Thứ hai, cùng chứa phần thưởng cuối chưa đủ để chứng minh sự phụ thuộc. Trong chính xe đua này, phần thưởng khi kết thúc luôn bằng \(-10\). Điều quan trọng là hai lợi tức cùng dùng phần tương lai ngẫu nhiên của lượt.

Đề nghị thay bằng:

> Hai lợi tức từ Mát dùng chung phần cuối của lượt, nên có thể phụ thuộc nhau.

**Hình đề xuất cho L05-2-03.** Giữ bảng bốn cột. Trong ô Mát của lượt 1, đặt một dải nhỏ gồm bốn phần thưởng \(2,1,2,-10\). Vẽ ngoặc trên phủ cả bốn phần thưởng, ngoặc dưới phủ hai phần thưởng cuối. Tô nền vàng vùng chung, ghi “phần dùng chung”.

L05-2-16 có thể dùng lại hai ngoặc, nhưng chuyển trọng tâm sang cách gộp dữ liệu theo lượt.

Cách sửa này làm rõ lý do chọn lần ghé đầu ngay trước khi sinh viên gặp thuật toán.

### 5.2. Làm nổi bật thao tác mỗi lượt góp một mẫu

**L05-2-00, L05-2-06 — Ý đồ của mạch, Từ lý thuyết đến thuật toán**

Bốn khóa hiện nay đều là kiến thức thu được, phù hợp NT-RL-18. Tuy vậy, khóa đầu đang nêu kết quả kỳ vọng tổng quát, chưa cho thấy thao tác sinh viên sẽ thực hiện.

Đề nghị thay khóa đầu L05-2-00 bằng:

> Mỗi lượt có ghé trạng thái góp một lợi tức từ lần ghé đầu tiên.

Giữ ba khóa sau. Mệnh đề về lần ghé thứ \(k\) vẫn có hai trang L05-2-04–05 để trình bày.

Ở L05-2-06, hình hai hàng đã tốt. Nên cho các mũi tên từ hai lượt cùng đi vào đúng một phép tính trung bình.

\[
\frac{\frac74+(-\frac12)}2=\frac58.
\]

Dùng phép tính này làm nhãn toán trên hình, thay cho việc chỉ đặt điểm kết quả \(5/8\) trên trục số.

Sinh viên sẽ nhìn thấy ngay một chuỗi thao tác hoàn chỉnh, từ chọn vị trí trên lượt, lấy lợi tức đến tạo ra giá trị mới.

### 5.3. Phân biệt thời điểm ghé, số lần ghé và số mẫu đã dùng

**L05-2-03–05, L05-2-08, L05-2-10–14 — Liên kết ví dụ–toán**

Đây là nhóm ký hiệu dễ gây nhầm nhất khi học lần đầu.

- \(k\) đếm thứ tự lần ghé trong một lượt.
- \(t_k\) ghi thời điểm của lần ghé ấy.
- \(N_e(s)\) đếm số lần ghé trong một lượt.
- \(N(s)\) đếm số lần cập nhật tích lũy của trạng thái.
- \(n\) chỉ số mẫu đã dùng của trạng thái đang xét.
- \(M\) đếm số lượt.

L05-2-03 hiện viết “Gọi \(t_k\) là lần ghé thứ \(k\) của \(s\) trong lượt”. Nên dùng đúng nghĩa thời điểm:

> \(t_k\) là thời điểm xe ghé trạng thái đang xét lần thứ \(k\).

**Hình đề xuất cho L05-2-04.** Trên hai nút Mát đang được căn thẳng hàng, ghi lần lượt \(t_2=2\) và \(t_2=1\). Sau hai nút, giữ hai cây tương lai giống nhau và một nhãn chung \(v_\pi(\mathrm M)=24/17\).

Hai ký hiệu này giúp sinh viên thấy ngay cùng là lần ghé thứ hai nhưng có thể xảy ra ở hai thời điểm khác nhau.

Ở L05-2-10, nên đổi chú thích của bảng đếm thành “số mẫu đã dùng”. Ở L05-2-12, giữ nguyên các số đếm bằng 2 khi gặp tự chuyển. Đó là bằng chứng trực quan tốt nhất cho sự khác nhau giữa số lần ghé và số lần cập nhật.

### 5.4. Hoàn chỉnh quan hệ giữa mục tiêu và bước học

**L05-2-07–09 — Mạch dẫn dắt, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán**

Bản hiện tại đã có đủ vật liệu, chỉ cần sắp xếp và gọi tên chính xác hơn.

**L05-2-07.** Chú giải đang ghi “mục tiêu (update target), từ lượt”. Nên thay bằng “mục tiêu cập nhật (update target), tính từ dữ liệu”. Thành phần này có vai trò độc lập với bước học.

**L05-2-09.** Sau khi chuyển lên ngay sau L05-2-07, có thể dùng câu:

> Trong Monte Carlo, mục tiêu \(Y\) là lợi tức tới hết lượt, tính trực tiếp từ các phần thưởng.

Giữ ý không đọc bảng bằng nhãn ngắn trên khung đúng, chẳng hạn “không dùng bảng \(V\)”.

Hình phi ví dụ chỉ cần giữ một phần thưởng đầu \(2\), làm nhạt ba phần thưởng sau và ghi lý do bỏ thiếu phần thưởng tương lai. Đề nghị bỏ số kỳ vọng \(3/2\) khỏi hình nếu chưa có phép tính nguồn ở mặt trang trước đó. Con số này không cần thiết để phân biệt thuộc tính định nghĩa.

**L05-2-08.** Gắn bối cảnh vào chính tiêu đề bảng hoặc tiêu đề trang, chẳng hạn “So sánh hai bước học từ bảng 0, dùng lần ghé đầu tiên”. Như vậy sinh viên có thể kiểm được ngay vì sao cột bước hằng cho \(7/8\) sau lượt đầu.

Duy trì phi ví dụ bước học bằng 2. Nó vi phạm đúng miền đã quy ước và cho thấy giá trị cập nhật vượt qua mục tiêu.

### 5.5. Vẽ hai chiều duyệt ngay trên bảng chạy tay

**L05-2-10–13 — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán**

Hai chiều duyệt đã được nói bằng lời. Đây là chỗ đáng chuyển thành hình nhất trong phần thuật toán.

**Hình đề xuất cho L05-2-11.** Thay dãy lợi tức hiển thị bằng một dải ngang nhỏ nằm trên bảng chạy tay.

- Dải giữa gồm Mát, Nóng, Mát, Nóng, Quá nhiệt.
- Hàng trên có mũi tên hướng từ phải sang trái, lần lượt hiện \(-10,-3,-1/2,7/4\), với nhãn “Tính lợi tức”.
- Hàng dưới có mũi tên hướng từ trái sang phải, khoanh nền vàng hai vị trí đầu và để viền đứt hai vị trí sau, với nhãn “Chọn lần ghé đầu”.
- Khi hiện từng hàng của bảng, làm nổi vị trí tương ứng trên dải.

L05-2-12 dùng lại khuôn với Mát, Mát, Nóng, Quá nhiệt. Hai nút Mát liên tiếp là trường hợp kiểm tra rất tốt.

Đề nghị thay một câu trên L05-2-13 bằng:

> Đánh dấu khi duyệt ngược sẽ chọn lần ghé cuối.

Câu này vừa giải thích lý do của pha duyệt xuôi, vừa nối lại chứng minh ở L05-2-05. Muốn biết một lần ghé có phải lần cuối, phải nhìn vào tương lai của lượt. Lập luận dùng lịch sử tới thời điểm hiện tại không còn áp dụng trực tiếp.

Ngoài ra, ở L05-2-10, việc bỏ lượt bị cắt hiện chỉ là chú thích cuối dòng sinh lượt. Nên biến thành một nhánh rõ trong listing:

```text
lượt ← SINH-LƯỢT(π)
nếu lượt bị cắt
    tiếp tục với lượt kế
```

Cột chính vẫn nằm trong giới hạn 14 dòng. Nhánh này giúp người đọc biết chắc thuật toán bỏ qua cả phần tính lợi tức và cập nhật.

### 5.6. Làm rõ ba bảo đảm của Monte Carlo lần ghé đầu

**L05-2-14 — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán**

Đây là trang cần ưu tiên sửa nhất trước khi dựng.

Ba kết quả hiện đều đúng theo Định lý 05.12, dưới các giả thiết chung của bài. Điểm yếu nằm ở việc một dòng “Các mẫu độc lập; luật mạnh số lớn cho (3)” phải giải thích quá nhiều.

Sinh viên cần nối được ba cặp nguyên nhân và kết quả.

- Mỗi mẫu có kỳ vọng đúng và kỳ vọng có tính tuyến tính, nên trung bình không chệch.
- Các mẫu độc lập, nên phương sai của trung bình bằng phương sai một mẫu chia cho số mẫu.
- Xác suất ghé dương giúp thu được vô hạn mẫu. Luật mạnh số lớn cho trung bình hội tụ.

Đề nghị chuyển phạm vi vào tiêu đề **“Hội tụ: trung bình mẫu lần ghé đầu tiên”**.

Giữ một khối công thức hai dòng, nhưng có thể thay phần phương sai bằng phép biến đổi ngắn:

\[
\begin{aligned}
\mathbb E[V_n(s)]&=v_\pi(s),\\
\operatorname{Var}(V_n(s))
&=\frac{n\sigma^2(s)}{n^2}
=\frac{\sigma^2(s)}n.
\end{aligned}
\]

Khối công thức thứ hai giữ kết luận hội tụ theo số lượt \(M\) như hiện tại.

Phần chữ nên được phân bổ cho giả thiết và ý nối quan trọng nhất:

> Các lượt độc lập, cùng phân phối khởi đầu và kết thúc hầu chắc chắn. Xác suất ghé trạng thái đang xét dương.
>
> Số mẫu tăng vô hạn. Luật mạnh số lớn cho trung bình hội tụ.

Dùng chú giải tại công thức cho các thuật ngữ “không chệch”, “phương sai một mẫu”, “hội tụ hầu chắc chắn”, giữ tổng chữ trong trần 50.

Sau khi sửa, sinh viên cần phân biệt được việc trung bình có kỳ vọng đúng với việc một lần chạy cụ thể tiến gần giá trị thật.

**L05-2-06–07** có sẵn phản ví dụ trực quan cho sự nhầm lẫn này. Sau lượt 1, sai số tại Mát khoảng \(0{,}34\). Sau lượt 2, sai số tăng thành \(0{,}79\). Có thể ghi hai khoảng cách bằng ngoặc nhỏ trên trục số hiện có, không cần thêm một trang hay định lý.

### 5.7. Biến ngưỡng 389 lượt thành kết quả sinh viên tự kiểm được

**L05-2-15, L05-2-18 — Trực quan hóa, Liên kết ví dụ–toán**

L05-2-15 đã nói rõ phương sai được phân tích bằng mô hình thật. Điều này cần giữ vì tác tử của bài toán phi mô hình không có dữ liệu để tự giải hệ mômen.

Tuy vậy, phân số \(9688/1649\) vẫn đòi hỏi một hệ phương trình trong Ví dụ 05.7. Trang hiện tại giới thiệu phép tính khó kiểm nhất rồi bỏ qua phép liên hệ dễ hiểu nhất, tức mỗi lượt bắt đầu ở Mát cho đúng một mẫu lần ghé đầu.

Đề nghị dùng hai dòng hiển thị:

\[
\operatorname{Var}(V_n(\mathrm M))
\approx\frac{3{,}882}{n},
\qquad
\frac{3{,}882}{389}\approx0{,}00998.
\]

\[
\frac{\sigma(\mathrm M)}{\sqrt n}\leq0{,}1
\quad\Longleftrightarrow\quad n\geq389
\quad(n\text{ nguyên}).
\]

Giữ phương sai một mẫu \(3{,}882\) như dữ kiện phân tích từ mô hình thật. Phần giải hệ đã có trong ghi chú.

**Hình đề xuất cho L05-2-15.** Dùng ba thanh ngang cùng thang đo độ lệch chuẩn.

- 25 mẫu cho độ lệch chuẩn khoảng \(0{,}394\).
- 100 mẫu cho độ lệch chuẩn khoảng \(0{,}197\).
- 400 mẫu cho độ lệch chuẩn khoảng \(0{,}0985\).

Đặt vạch đứng ở \(0{,}1\). Mỗi lần số mẫu tăng gấp bốn, chiều dài thanh giảm một nửa. Nhãn số và đơn vị trên hình đủ để sinh viên đọc quan hệ này.

Phần chữ có thể thay bằng:

> Mô hình thật cho phương sai một mẫu tại Mát là \(3{,}882\). Mỗi lượt bắt đầu ở Mát góp một mẫu. Cần ít nhất 389 lượt.

Tiêu đề hình cần ghi rõ đại lượng đang giảm là độ lệch chuẩn của ước lượng.

**L05-2-18.** Sửa “389 lượt từ Mát dài khoảng 3 100 bước” thành:

> 389 lượt từ Mát cần trung bình khoảng 3 100 bước tương tác.

Từ “trung bình” là cần thiết vì chính hình bên dưới cho thấy độ dài lượt thay đổi đáng kể. Có thể đặt phép nhân \(389\times8=3\,112\) cạnh vạch trung bình.

### 5.8. Hoàn chỉnh định lý mọi lần ghé và lý do hội tụ

**L05-2-16 — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán**

Đây là điểm còn thiếu quan trọng nhất sau khi tách hai trang đánh giá.

Câu “Khi đó ước lượng mọi lần ghé hội tụ hầu chắc chắn” chưa ghi đích hội tụ. Trang cũng chưa nói rõ đang dùng trung bình mẫu, trong khi sinh viên vừa học hai lựa chọn bước học ở L05-2-08.

Đề nghị đổi tiêu đề thành **“Hội tụ: trung bình mẫu mọi lần ghé”**.

Thay phần chữ bằng:

> **Định lý.** Giữ các giả thiết trước và thêm điều kiện số lần ghé có kỳ vọng hữu hạn.
>
> Ước lượng hội tụ hầu chắc chắn về \(v_\pi(s)\).

**Hình đề xuất cho L05-2-16.** Giữ hai ngoặc trên lượt 1 để chỉ phần dùng chung. Bên dưới, thêm một dòng gộp mẫu của Mát theo từng lượt:

\[
\frac{
\overbrace{(7/4-3)}^{\text{lượt 1}}+
\overbrace{(-1/2-3)}^{\text{lượt 2}}
}{2+2}
=-\frac{19}{16}.
\]

Khi dựng, để các nhãn lượt dưới dạng chữ của hình thay vì đưa chữ Việt vào KaTeX.

Hai ngoặc trên tử số cho thấy đơn vị độc lập cần xét là **lượt**. Hai số ở mẫu số cho thấy mỗi lượt đóng góp bao nhiêu lần ghé. Câu kết có thể viết:

> Luật mạnh số lớn áp dụng riêng cho hai tổng theo lượt.

Cách này đồng thời cung cấp một bước chạy tay cho biến thể mọi lần ghé, đúng với yêu cầu vòng rút gọn. Ở L05-2-10 có thể tô hoặc chú thích ngắn phép thử tập đã ghé là chỗ bỏ đi nếu chọn mọi lần ghé.

### 5.9. Giải thích được con số \(1{,}29\) của bước học hằng

**L05-2-17 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh**

Thanh trọng số và phép thay số mới rất tốt. Tuy nhiên, câu “Mẫu mới luôn giữ một nửa trọng số” hiện đứng sau công thức tổng quát theo \(\alpha\), nên cần neo rõ vào trường hợp cụ thể.

Đề nghị đổi tiêu đề thành **“Bước học hằng: trọng số khi \(\alpha=1/2\)”** nếu trọng tâm của trang là ví dụ số.

Có hai cách hợp lệ trong giới hạn hai công thức hiển thị. Tôi ưu tiên cách sau.

- Giữ thanh ba đoạn với trọng số \(1/4,1/4,1/2\), ghi ngay trên từng đoạn giá trị đầu \(0\), mẫu \(7/4\), mẫu \(-1/2\).
- Giữ dòng thay số cho \(3/16\).
- Dành công thức hiển thị còn lại cho phương sai giới hạn.

\[
\lim_{n\to\infty}\operatorname{Var}(V_n)
=\frac{\alpha\sigma^2}{2-\alpha}
=\frac{0{,}5\cdot3{,}882}{1{,}5}
\approx1{,}29.
\]

Công thức khai triển trọng số tổng quát đã có ở Mệnh đề 05.8 của ghi chú. Hình ba đoạn đủ để lý giải trọng số trên ví dụ đang xét.

Câu kết nên giới hạn ở dữ liệu của ví dụ:

> Ở Mát, mẫu mới luôn nhận nửa trọng số. Với các mẫu lần ghé đầu độc lập, phương sai không tiến về 0.

Nếu tác giả ưu tiên giữ công thức khai triển tổng quát trên trang, phương án gọn hơn là bỏ riêng số \(1{,}29\), giữ kết luận định tính có điều kiện. Không nên giữ một kết quả số mà sinh viên chưa có đường tính.

### 5.10. Sửa lời giải câu hỏi không chệch

**L05-2-19 — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán**

Bản mới đã khắc phục được vấn đề trạng thái có thể chưa được ghé. Tuy nhiên, câu “C chia cho số mẫu ngẫu nhiên” chưa đủ để kết luận phương án C chệch.

Một tỉ số có mẫu số ngẫu nhiên vẫn có thể không chệch trong một số trường hợp. Hơn nữa, phản ví dụ của Nhận xét 05.14 trong ghi chú chứng minh rằng mọi lần ghé có thể chệch nói chung, không trực tiếp tính độ chệch hữu hạn của xe đua tại Mát.

Cách sửa ít tốn diện tích nhất là hỏi về **bảo đảm của định lý**.

Đề nghị thay câu hỏi bằng:

> **Câu hỏi:** Tại Mát, từ bảng 0, cấu hình nào được bảo đảm không chệch sau mỗi lượt?

Giữ bốn lựa chọn. Giữ công thức hiện dần loại B.

Thay lời giải bằng:

> **Lời giải:** A. Mỗi lượt góp đúng một mẫu độc lập. C không có bảo đảm này.

Trong trường hợp sát trần 40 âm tiết, có thể đưa “Tại Mát, từ bảng 0” vào tiêu đề và rút ngắn các lựa chọn bằng cách dùng tên hai quy tắc đã xuất hiện ở L05-2-03.

L05-2-16 đã giải thích cách gộp các mẫu theo lượt và mẫu số thay đổi. Nhờ đó, lời giải ngắn ở L05-2-19 vẫn có căn cứ trên những trang sinh viên đã đọc.

Cũng cần sửa mục «Số đếm» của L05-2-19. Mục này nói lời giải C đã viết “có thể chệch”, trong khi mặt trang thực tế chưa có cụm đó.

---

## 6. Kiểm các yêu cầu chung của tác giả

### 6.1. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế

**L05-2-02–06 — Từ lý thuyết đến thuật toán.** Khái niệm lần ghé và lần ghé đầu đã có định nghĩa, hình ví dụ, phi ví dụ và tính chất. Liên hệ thực tế vẫn còn thiếu trong chính cụm trang này.

Có thể thay một phần câu so sánh với Bài 04 ở L05-2-06 bằng:

> AlphaGo lấy các thế cờ huấn luyện từ những ván riêng để giảm tương quan giữa các mẫu.

Nguồn đã có ở L05-1-09 và ghi chú §1.3. Chỉ liên hệ cách tổ chức lấy mẫu, tránh đồng nhất AlphaGo với thuật toán Monte Carlo lần ghé đầu dạng bảng.

**L05-2-07–09 — Hiểu trực quan thuật toán.** Bước học có miền giá trị, ví dụ, phi ví dụ và trường hợp riêng rõ. Mục tiêu Monte Carlo có phi ví dụ đúng thuộc tính. Phần còn thiếu là quan hệ tường minh giữa \(Y\) của quy tắc chung với \(G_t\) của Monte Carlo, cùng bối cảnh khởi tạo của bảng so sánh.

**L05-2-14–19 — Cân bằng trực giác–chứng minh.** Hai khái niệm không chệch và hội tụ hầu chắc chắn đã được gắn tên với công thức, nhưng chưa có một đối chiếu trực quan đủ rõ về sự khác nhau.

Có thể sử dụng chính trục số L05-2-06–07 và kết quả bước hằng L05-2-17 để củng cố hai phân biệt. Sai số của một lần chạy có thể tăng khi thêm mẫu. Kỳ vọng có thể tiến tới giá trị thật trong khi bảng vẫn dao động.

### 6.2. Giả thiết và ranh giới Bài 02–04

**L05-2-01, L05-2-04–06.** Mức nhắc lại phù hợp. Không cần thêm trang định nghĩa \(v_\pi\), phương trình Bellman, \(T_\pi\), tính co hay đánh giá chính sách lặp.

**L05-2-04–05 — Cân bằng trực giác–chứng minh.** Nên đặt cụm “với chính sách cố định” ngay trong câu trực quan của L05-2-04. Tính Markov của trạng thái và chính sách cố định trên trạng thái là cơ sở của hai cây tương lai cùng phân phối.

**L05-2-13–14 — Từ lý thuyết đến thuật toán.** Đã tách được cảnh báo về bỏ lượt bị cắt khỏi định lý. Nên thay câu đầu L05-2-13 bằng:

> Bỏ lượt bị cắt có thể làm ước lượng nghiêng về các lượt ngắn.

Giữ điều kiện lượt kết thúc hầu chắc chắn ở L05-2-14. Không suy rộng bảo đảm sang tập dữ liệu đã chủ động loại các lượt dài.

**L05-2-16–17.** Giữ điều kiện kỳ vọng hữu hạn của số lần ghé cho mọi lần ghé và điều kiện mẫu độc lập có phương sai dương khi kết luận về dao động với bước học hằng.

### 6.3. Câu đủ nghĩa, tên gọi và ký hiệu

**L05-2-02 — Mạch dẫn dắt.** Câu “Bước 2 của lượt 1 không là lần ghé đầu, vì bước 0 đã ghé Mát” có đủ nội dung toán học, nhưng có thể tránh cách viết gần với nhãn “Bước 2” bị hạn chế bằng câu:

> Ở lượt 1, xe trở lại Mát tại \(t=2\), sau lần ghé đầu tại \(t=0\).

Có thể thay phần chữ bằng nhãn trực tiếp trên hình nếu cần giữ giới hạn ký hiệu nội dòng.

**L05-2-06 — Mạch dẫn dắt.** Câu “Tương tự đánh giá lặp của Bài 04, nhưng lấy trung bình trên lượt thay kỳ vọng theo \(p\)” chưa có chủ thể rõ. Nên viết:

> Monte Carlo sửa từng ô như đánh giá lặp, dùng trung bình mẫu thay kỳ vọng theo \(p\).

**L05-2-07 — Liên kết ví dụ–toán.** Dùng đầy đủ “mục tiêu cập nhật” ở lần định nghĩa. Bốn số trong ngoặc dưới công thức có chức năng đối chiếu với chú giải tại chỗ, nên có thể giữ ở dạng chữ thông thường. Không chuyển chúng thành huy hiệu trang trí.

**L05-2-10–12.** Tên thuật toán đã được giải thích trước tên rút gọn. Tên hàm con cho biết đúng công việc của hàm. Không cần đưa trở lại tên các hàm Python trên trang cài đặt.

### 6.4. Mật độ và tính khả thi khi dựng

Phần lớn các số đếm dự kiến nằm trong trần. Chưa có deck HTML, SVG thực tế và kết quả chạy `deck_lint.py`, nên chưa thể chứng nhận trung vị toàn bài hoặc mật độ sau khi dựng.

Một số trang cần rà lại riêng.

- **L05-2-03 — Liên kết ví dụ–toán.** Phần chữ có \(t_k,k,s,G_{t_1},G_{t_k}\), vượt bốn cụm ký hiệu nội dòng nếu đếm theo từng cụm. Có thể bỏ \(s\) trong câu định nghĩa và dùng “trạng thái đang xét”.
- **L05-2-05, L05-2-14 — Trực quan hóa.** Cả hai đã được ghi ở trần 50. Các sửa đổi nên thay chữ hiện có. Nếu đưa hình vào thì phải tính lại theo trần 40.
- **L05-2-07, L05-2-13, L05-2-16, L05-2-19 — Trực quan hóa.** Các trang đã gần hoặc đúng trần. Không cộng thêm một đoạn diễn giải bên dưới hình hoặc bảng.
- **L05-2-18 — Liên kết ví dụ–toán.** Cụm chi phí có nhiều công thức nội dòng. Có thể gộp phần bộ nhớ thành \(O(|\mathcal S|+T)\), rồi giải thích bằng chữ “cho hai bảng và lượt đang giữ”.
- **L05-2-20 — Liên kết ví dụ–toán.** Ngoài bảng đang có năm cụm ký hiệu \(\pi_{\mathrm{deu}},\gamma,V,N,\alpha_n\). Viết “chính sách chọn đều” thay cho ký hiệu chính sách sẽ giữ đề tự đủ dữ kiện. Trang bài tập không có lời giải được hưởng trần 80 âm tiết theo luật, dù storyboard đang ghi trần 40.

Không có đề xuất nào cần thêm trang, thu nhỏ chữ hoặc tăng số mạch.

---

## 7. Thứ tự ưu tiên chỉnh trước khi dựng

### Ưu tiên cao nhất — bảo đảm sinh viên tự giải thích được kết quả

1. **L05-2-14–16, L05-2-19.** Phân biệt số mẫu với số lượt, ghi rõ phạm vi và đích hội tụ của từng định lý, sửa lý do loại phương án C.
2. **L05-2-03, L05-2-16.** Sửa lập luận về sự phụ thuộc. Dùng hình phần tương lai chung để giải thích lý do chọn mẫu đầu và cách gộp dữ liệu mọi lần ghé.
3. **L05-2-15, L05-2-17.** Cho sinh viên đường tính hoặc bối cảnh rõ ràng của \(3{,}882\), 389 lượt và \(1{,}29\).

### Ưu tiên tiếp theo — bảo đảm sinh viên tự chạy được thuật toán

4. **L05-2-07–09.** Đưa mục tiêu Monte Carlo lên trước trường hợp riêng của bước học, nói rõ bảng bắt đầu từ đâu.
5. **L05-2-10–13.** Vẽ hai chiều duyệt, làm rõ nhánh bỏ lượt bị cắt và hậu quả của đánh dấu khi duyệt ngược.
6. **L05-2-04, L05-2-06.** Gắn thời điểm ghé vào hình hai lịch sử và nối lại ứng dụng lấy mẫu từ các ván độc lập.

### Những phần nên giữ nguyên về cấu trúc

- **L05-2-02.** Trang định nghĩa gộp với hình ví dụ và phi ví dụ.
- **L05-2-04–05.** Một trang trực quan đi trước một trang ý tưởng chứng minh.
- **L05-2-07.** Trục số, bốn nhãn thành phần và phép thay số.
- **L05-2-08.** Phép biến đổi trung bình gia tăng hai dòng.
- **L05-2-10–12.** Listing chia hàm, chạy tay ngay sau đó, hiện từng hàng.
- **L05-2-16–17.** Hai trang riêng cho quy tắc chọn mẫu và trọng số.
- **L05-2-20.** Bài tập tự chuyển, chạy lượt 3 rồi lượt 1, không in lời giải.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Các đề xuất trên giữ 72 trang, một ví dụ tính tay xuyên suốt, đúng khuôn tiêu đề mạch và đúng phạm vi kiến thức thừa hưởng từ Bài 02–04.

## 9. Bảng điểm

Điểm đánh giá bản storyboard sau chỉnh sửa, trước khi áp dụng các đề xuất trong báo cáo này. So với lần trước, tiến bộ rõ nhất thuộc về trực quan hóa, cân bằng trực giác–chứng minh và khả năng giải thích thuật toán. Các giới hạn điểm từ mục **Kể lại như sinh viên** vẫn được áp dụng.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. L05-2-01, L05-2-06 và L05-2-18 đã nối được nhu cầu, cách giải và giới hạn, còn bối cảnh chính sách cố định phải thừa hưởng từ mạch mở đầu. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Sinh viên kể được thuật toán chính và lý do lấy trung bình, nhưng L05-2-10–13 và L05-2-16 còn phải tự suy ra hậu quả duyệt sai và cách chuyển sang mọi lần ghé. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Vòng NT-RL-14 đầy đủ, việc tách L05-2-16–17 đã cải thiện bố cục, còn thứ tự L05-2-07–09 và phạm vi chuyển tiếp giữa các định lý chưa liền mạch. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình hai lịch sử, trục cập nhật và thanh trọng số mang được ý chính, còn hai chiều duyệt ở L05-2-11–12 và mức giảm độ lệch chuẩn ở L05-2-15 chưa được vẽ. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Phần cập nhật và trung bình gia tăng gắn tốt với xe đua, nhưng L05-2-09, L05-2-14–17 vẫn có số liệu và quan hệ giữa số mẫu với số lượt phải suy đoán. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. L05-2-04–05 và L05-2-08 đã có trực giác cùng phép chứng minh, còn lý do hội tụ mọi lần ghé và lập luận loại C ở L05-2-16, L05-2-19 chưa đủ. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Tính chất lợi tức, phép lấy trung bình và listing đã nối khá chặt, còn L05-2-03, L05-2-10–13 và L05-2-16 cần làm rõ quan hệ giữa tính độc lập, phép thử lần ghé và hai chiều duyệt. |
