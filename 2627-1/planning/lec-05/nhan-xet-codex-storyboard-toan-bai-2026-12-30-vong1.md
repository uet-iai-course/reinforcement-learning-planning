# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 62 trang (L05-1-10, L05-5-05, L05-1-03, L05-2-01, L05-2-06, L05-2-10, L05-2-07, L05-2-09, L05-2-11, L05-2-14, L05-2-20, L05-3-02, L05-3-10, L05-3-16, L05-2-15, L05-2-19, L05-3-01, L05-3-11, L05-3-15, L05-1-08, L05-4-01, L05-4-13, L05-2-04, L05-2-12, L05-2-13, L05-3-08, L05-3-09, L05-4-04, L05-4-10, L05-4-11, L05-1-02, L05-1-05, L05-1-04, L05-5-01, L05-5-02, L05-5-04, L05-1-06, L05-1-07, L05-1-09, L05-2-08, L05-3-03, L05-3-06, L05-4-02, L05-3-07, L05-4-03, L05-4-09, L05-2-18, L05-3-14, L05-4-05, L05-2-16, L05-4-06, L05-4-08, L05-2-02, L05-3-04, L05-3-13, L05-3-12, L05-1-01, L05-2-00, L05-3-00, L05-4-00, L05-5-00, L05-5-03).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 05, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 05 — Dự đoán phi mô hình

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến trong `storyboard-cac-mach.md`. Tôi chưa dùng lời dẫn của người viết, ghi chú diễn giả hay ghi chú bài giảng để bổ sung những điều sinh viên phải tự suy ra.*

### 1.1. Ý đồ của cả bài

Ở Bài 04, em tính được giá trị của một chính sách vì biết xác suất chuyển của môi trường. Bây giờ các xác suất ấy bị che, em chỉ có những lượt xe đã chạy và muốn biết mỗi trạng thái đáng giá bao nhiêu nếu tiếp tục chọn hành động theo chính sách cũ.

Em sẽ học cách lấy trung bình kết quả của các lượt, cách sửa dự đoán ngay sau mỗi chuyển và cách tận dụng lại một tập lượt cố định. Cuối bài, em cần biết chọn cách nào tùy dữ liệu đang có và những điều kiện nào cho phép tin vào kết quả.

Tuy nhiên, vì sao quy hoạch động cần biết hàm động lực **ở mọi trạng thái** và vì sao không thể tiếp tục lượt quét cũ khi thiếu thông tin ấy thì **không rút ra được từ trang chiếu** một cách đầy đủ (`L05-1-02`, `L05-1-05`).

### 1.2. Em hiểu từng phương pháp như thế nào?

#### Đếm tần suất rồi giải hệ — `L05-1-07`–`L05-1-08`

**Ý tưởng.** Em dùng những gì đã quan sát để dựng lại một mô hình gần đúng của xe đua, rồi dùng cách đánh giá chính sách đã học.

Em làm lần lượt như sau.

1. Gom những chuyển xuất phát từ cùng một trạng thái.
2. Đếm xem xe đi tới từng trạng thái bao nhiêu lần.
3. Dùng tần suất quan sát được thay cho xác suất chưa biết.
4. Giải hệ để tìm giá trị của Mát và Nóng.

Cách này cho phép em dùng lại công cụ cũ. Nhưng trong bốn lần rời Mát, có tới ba lần xe sang Nóng, trong khi xác suất thật chỉ là một phần tư. Vì thế giá trị tính được ở Mát sai tới 2,18.

Cách tính phần thưởng trung bình của từng trạng thái và cách đưa cả phần thưởng lẫn tần suất vào hệ phương trình của **hai lượt ban đầu** thì **không rút ra được từ trang chiếu** (`L05-1-08`). Em chỉ thấy nghiệm được đem ra so sánh.

#### Monte Carlo lần ghé đầu tiên — `L05-2-01`–`L05-2-18`

**Ý tưởng.** Mỗi lần xe tới một trạng thái, phần còn lại của lượt cho em một kết quả thực tế để ước lượng giá trị của trạng thái đó.

Em thực hiện như sau.

1. Khởi tạo bảng giá trị và bảng đếm bằng không.
2. Cho xe chạy theo chính sách đến khi lượt kết thúc.
3. Đi ngược từ cuối lượt, gom các phần thưởng có chiết khấu để biết lợi tức tại từng thời điểm.
4. Đi xuôi từ đầu lượt, đánh dấu những trạng thái đã gặp.
5. Khi gặp một trạng thái lần đầu, tăng bộ đếm của nó và sửa giá trị theo lợi tức vừa tính.
6. Bỏ qua những lần quay lại cùng trạng thái trong lượt đó.
7. Sang lượt mới, giữ bảng giá trị và bảng đếm, xóa dấu đã ghé.

Cách này có cơ sở vì từ lúc xe quay lại Mát, tương lai của xe giống như bắt đầu một lượt mới ở Mát. Lợi tức sau lần ghé có kỳ vọng bằng giá trị em cần tìm. Lấy trung bình nhiều mẫu như vậy sẽ giúp em ước lượng giá trị mà không phải dựng mô hình.

Sau hai lượt, em thu được giá trị Mát bằng 0,625 và Nóng bằng −5,25. Mỗi trạng thái đã đóng góp hai mẫu.

Điều em còn thiếu là lý do **chọn đúng một mẫu mỗi trạng thái trong mỗi lượt** giúp có bảo đảm thống kê mạnh hơn việc lấy tất cả các mẫu. Mối nối từ sự độc lập của các lượt tới sự độc lập của các mẫu **không rút ra được từ trang chiếu** (`L05-2-04`, `L05-2-15`, `L05-2-17`).

#### Monte Carlo mọi lần ghé — `L05-2-04`, `L05-2-17`, `L05-4-07`

**Ý tưởng.** Em tận dụng cả những lần xe quay lại một trạng thái trong cùng lượt.

Em vẫn tính lợi tức từ cuối lượt về đầu, nhưng khi duyệt xuôi thì cập nhật ở mọi lần ghé. Vì thế Mát cho bốn mẫu và Nóng cho ba mẫu sau hai lượt.

Các mẫu trong cùng lượt dùng chung một phần tương lai. Em biết chúng có liên quan với nhau và phương pháp vẫn có thể hội tụ.

Vì sao từng mẫu có kỳ vọng đúng mà trung bình mọi lần ghé lại **có thể chệch khi chỉ có hữu hạn lượt** thì **không rút ra được từ trang chiếu** (`L05-2-17`, `L05-2-19`).

#### Cập nhật với bước học hằng — `L05-2-08`, `L05-2-09`, `L05-2-17`

**Ý tưởng.** Mỗi khi có mục tiêu mới, em đi một phần cố định của khoảng cách từ dự đoán cũ đến mục tiêu đó.

Em đọc giá trị hiện tại, tìm độ lệch với kết quả vừa quan sát, lấy một phần độ lệch rồi cộng vào giá trị cũ. Em lặp lại thao tác này với từng mẫu.

Khác với cách lấy trung bình thông thường, mẫu mới vẫn có ảnh hưởng lớn dù trước đó em đã có nhiều mẫu. Bảng vì thế tiếp tục dao động.

Em đọc được kết quả phương sai tiến tới 1,29 ở Mát, nhưng cách tính con số này **không rút ra được từ trang chiếu** (`L05-2-17`).

#### Sai phân thời gian TD(0) — `L05-3-01`–`L05-3-15`

**Ý tưởng.** Em có thể dùng dự đoán hiện tại tại nơi xe vừa tới để thay cho phần tương lai chưa quan sát được.

Em làm như sau.

1. Khởi tạo bảng giá trị và bảng đếm.
2. Chọn hành động theo chính sách, quan sát phần thưởng và trạng thái kế tiếp.
3. Cộng phần thưởng vừa nhận với giá trị đã chiết khấu của trạng thái kế tiếp.
4. So kết quả đó với giá trị đang ghi cho trạng thái vừa rời.
5. Sửa giá trị của trạng thái vừa rời theo một phần sai lệch.
6. Dùng ngay bảng vừa sửa cho chuyển tiếp theo.
7. Nếu xe vào trạng thái kết thúc, phần giá trị tiếp nối bằng không. Nếu chỉ bị cắt lượt, em vẫn đọc dự đoán tại điểm cắt.

TD(0) có thể cập nhật sau mỗi chuyển, trong khi Monte Carlo phải chờ hết lượt. Em nhìn thấy rất rõ điều này khi xe quay lại Mát rồi lại sang Nóng.

Em biết kỳ vọng của mục tiêu TD liên quan đến phép đánh giá Bellman. Nhưng vì sao liên tục dùng một bảng còn sai để sửa chính bảng đó mà cuối cùng vẫn tìm được giá trị đúng thì **không rút ra được từ trang chiếu** (`L05-3-11`–`L05-3-13`).

#### Cập nhật theo lô — `L05-4-01`–`L05-4-10`

**Ý tưởng.** Em giữ nguyên bảng trong khi đọc toàn bộ dữ liệu, cộng các sai lệch rồi mới sửa bảng một lần.

Em thực hiện như sau.

1. Giữ lại tập lượt đã quan sát.
2. Chọn loại mục tiêu muốn dùng.
3. Đặt các gia số về không.
4. Đọc từng mẫu, tính mục tiêu bằng bảng ở đầu lượt quét nếu cần.
5. Cộng sai lệch vào đúng ô gia số.
6. Khi đã đọc hết mẫu, sửa đồng thời các ô giá trị.
7. Quét lại cho đến khi bảng thay đổi đủ ít hoặc hết số lượt quét cho phép.

Em hiểu lý do cách này loại được ảnh hưởng của thứ tự. Tất cả các mẫu cùng nhìn thấy một bảng ban đầu.

Với mục tiêu Monte Carlo, bảng tiến về trung bình lợi tức. Với mục tiêu TD, bảng tiến về đúng nghiệm của mô hình đếm mà em gặp ở đầu bài.

Nhưng vẫn có ba chỗ em chưa tự giải thích được.

- Vì sao cùng hai lượt mà một cách dùng bảy mẫu, cách kia chỉ dùng bốn mẫu — **không rút ra được từ trang chiếu** tại `L05-4-03`–`L05-4-04`.
- Vì sao cộng các sai số TD lại tương đương với giải mô hình đếm — **không rút ra được từ trang chiếu** tại `L05-4-06`.
- Vì sao trong ví dụ A–B em có cơ sở kỳ vọng TD dự đoán tốt hơn — **không rút ra được từ trang chiếu** tại `L05-4-08`.

### 1.3. Em đọc các công thức chính như thế nào?

#### Giá trị, lợi tức và Bellman — `L05-1-02`, `L05-2-01`

- \(v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]\). Em cần lợi tức trung bình khi xuất phát từ trạng thái đang xét và tiếp tục theo chính sách đã cho.
- \(G_t=R_{t+1}+\gamma G_{t+1}\). Em lấy phần thưởng ngay sau bước hiện tại, cộng phần lợi tức còn lại đã giảm theo hệ số chiết khấu. Ở cuối lượt, không còn phần thưởng tương lai.
- \(v_\pi=T_\pi v_\pi\). Giá trị đúng nhất quán với phần thưởng một bước và giá trị tiếp nối lấy trung bình trên các khả năng chuyển.

Ở lượt 1, em lần ngược được dãy \(-10,-3,-\tfrac12,\tfrac74\). Hình giúp em hiểu vì sao phải tính ngược.

#### Lợi tức sau lần ghé — `L05-2-05`, `L05-2-06`

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

\(N_e(s)\) đếm số lần ghé trong một lượt. \(t_k\) là thời điểm ghé thứ \(k\). Em chỉ xét những lượt có đủ số lần ghé đó, rồi lấy kỳ vọng của lợi tức từ lần ghé đang xét.

Công thức cho phép em lấy mẫu tại thời điểm xe thực sự tới một trạng thái, dù thời điểm ấy thay đổi giữa các lượt.

Ý nghĩa của việc nhân với biến chỉ báo trong dòng chứng minh và cách chuyển từ dòng đó sang kỳ vọng có điều kiện **không rút ra được từ trang chiếu** một cách trọn vẹn (`L05-2-06`).

#### Quy tắc cập nhật và trung bình mẫu — `L05-2-07`–`L05-2-09`

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

- Giá trị cũ là dự đoán em đang có.
- Mục tiêu là con số em muốn dùng để sửa dự đoán.
- Hiệu giữa hai số cho biết phải sửa theo hướng nào và bao xa.
- Bước học quyết định em đi bao nhiêu phần của khoảng cách đó.

Khi lấy trung bình mẫu, bước học là nghịch đảo số mẫu. Sau lượt 2, Mát đi từ \(\tfrac74\) về phía \(-\tfrac12\), dừng đúng giữa hai số tại \(\tfrac58\).

Ở công thức có \(g_n(s)\), em phải đoán đây là mẫu lợi tức thứ \(n\) của riêng trạng thái đang xét. Quy ước này **không rút ra được từ trang chiếu** ngay ở lần dùng đầu (`L05-2-09`).

#### Hội tụ và phương sai Monte Carlo — `L05-2-15`–`L05-2-17`

\[
\mathbb E[V_n(s)]=v_\pi(s),\qquad
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}n.
\]

Em hiểu rằng nếu làm lại thí nghiệm nhiều lần, trung bình các ước lượng sẽ bằng giá trị đúng. Phương sai của một mẫu cho biết kết quả từng lượt phân tán đến đâu. Chia phương sai đó cho số mẫu cho biết độ phân tán của trung bình.

Vì độ lệch chuẩn giảm theo căn bậc hai của số mẫu nên muốn giảm nó một nửa, em cần gấp bốn số mẫu. Ở Mát, trang tính được 389 lượt để đạt độ lệch chuẩn 0,1.

Với bước học hằng, công thức khai triển cho thấy giá trị khởi tạo và các mẫu cũ có trọng số giảm dần, mẫu mới có trọng số lớn hơn.

Nguồn của mômen bậc hai \(9688/1649\), lý do phương sai của trung bình giảm đúng theo \(1/n\) và ý nghĩa xác suất của “hội tụ hầu chắc chắn” **không rút ra được từ trang chiếu** (`L05-2-15`–`L05-2-17`).

#### Mục tiêu và sai số TD — `L05-3-02`–`L05-3-06`

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\delta_t=Y_t-V(S_t).
\]

Phần thưởng là điều vừa xảy ra. Giá trị chiết khấu của nơi tới là phần tương lai em đang dự đoán. Tổng hai phần ấy là mục tiêu. Trừ dự đoán cũ cho biết mức bất ngờ sau một bước.

Ở chuyển Nóng về Mát, em nhận 1, đọc giá trị Mát vừa học là 1, nên mục tiêu bằng \(1,5\). Dự đoán Nóng đang bằng 0, đi nửa đường thì được \(0,75\).

Khi bảng giữ nguyên trong cả lượt,

\[
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Em hiểu sai số cuối cùng bằng các bất ngờ một bước cộng lại, những bất ngờ ở xa được chiết khấu nhiều hơn. Lượt 1 cho tổng bằng \(\tfrac34\).

Vì sao các giá trị trung gian triệt tiêu và vì sao bắt buộc giữ bảng cố định **không rút ra được từ trang chiếu** (`L05-3-06`).

#### Độ chệch, phương sai và hội tụ TD — `L05-3-11`–`L05-3-15`

Kỳ vọng mục tiêu TD bằng kết quả áp dụng phép đánh giá Bellman lên bảng hiện tại. Độ chệch phụ thuộc vào sai số của các trạng thái kế tiếp, được lấy trung bình theo khả năng chuyển tới chúng và nhân hệ số chiết khấu.

Với bảng ban đầu bằng không, ở Mát em thấy mục tiêu trung bình là \(1,5\), cao hơn giá trị đúng một lượng \(\tfrac3{34}\).

Công thức phương sai cho biết nếu em biết đúng giá trị tiếp nối, em loại được phần biến động của tương lai sau bước đầu. Hình cho thấy ở Mát phương sai giảm từ 3,88 xuống 1,35. Khi bảng đang học sai nhiều, phương sai thực tế có thể lên tới 16,5.

Hai điều kiện Robbins–Monro yêu cầu tổng các bước học vô hạn nhưng tổng bình phương của chúng hữu hạn. Em nhận ra lịch nghịch đảo số lần cập nhật thỏa cả hai.

Vai trò riêng của từng điều kiện, cũng như cơ chế đưa bảng về điểm bất động, **không rút ra được từ trang chiếu** (`L05-3-13`).

#### Gia số và nghiệm theo lô — `L05-4-02`–`L05-4-09`

\[
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)],
\qquad V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s).
\]

Em gom mọi mẫu xuất phát từ cùng trạng thái, lấy từng mục tiêu trừ cùng một dự đoán cũ, cộng các sai lệch, rồi lấy một phần tổng đó để sửa bảng.

Ở Mát, ba chuyển cho phần thưởng 2 và một chuyển cho phần thưởng 1. Khi bảng còn bằng không, tổng sai lệch bằng 7. Bước học một phần tám đưa Mát tới \(\tfrac78\).

Với Monte Carlo, khoảng cách tới trung bình mẫu được nhân với \(1-\alpha n(s)\) sau mỗi lượt quét. Nếu độ lớn của hệ số này nhỏ hơn một thì khoảng cách giảm dần.

Với TD, em đọc được

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)].
\]

Em hiểu rằng khi không còn gia số, bảng phải thỏa phương trình của mô hình đếm. Tuy nhiên, cách tạo \(\hat r,\hat p\), ý nghĩa cụ thể của \(\beta_s\), nguồn gốc hệ số co và cách tính các sai lệch ở lượt quét thứ hai **không rút ra được từ trang chiếu** một cách độc lập (`L05-4-04`, `L05-4-06`).

Điều kiện dừng trong listing cho em biết ngừng khi mọi ô thay đổi đủ ít hoặc hết ngân sách quét. Em chưa thấy sự phân biệt giữa **bảng đã gần ngừng thay đổi** và **bảng đã gần giá trị thật** (`L05-4-03`, `L05-5-03`).

---

## 2. Nhận xét chung về mạch truyện

**Nên giữ nguyên thứ tự năm mạch.** Đây là một cấu trúc tốt cho bài dự đoán phi mô hình. Điểm có giá trị nhất là mô hình đếm xuất hiện ở đầu bài rồi trở lại dưới dạng nghiệm TD theo lô. Nếu dựng tốt, sinh viên sẽ nhận ra hai cách làm tưởng như rất khác nhau lại dẫn tới cùng một nghiệm.

Bản hiện tại mạnh ở việc cho sinh viên **làm theo thuật toán**, yếu hơn ở việc giúp sinh viên **giải thích vì sao thuật toán hoạt động và khi nào nên dùng**.

Tôi ưu tiên sửa ba chỗ trước khi dựng deck.

1. **Nối tính chất với thuật toán.** Làm rõ vì sao chọn lần ghé đầu, vì sao TD có thể dùng dự đoán chưa đúng, vì sao TD theo lô cho nghiệm mô hình đếm.
2. **Phân biệt các loại mẫu và các loại bảo đảm.** Số lượt, số lần ghé, số lần cập nhật và số lượt quét đang dễ bị đọc thành cùng một đại lượng.
3. **Đưa các giả thiết quyết định lên mặt trang.** Đặc biệt là tính Markov, sự độc lập giữa các lượt, điều kiện bước học và giới hạn của so sánh TD với Monte Carlo.

Tôi đã tính lại lợi tức của ba lượt xe đua, hai thứ tự chạy TD(0), hai lượt quét TD theo lô và kiểm tra các nghiệm được sử dụng. Các kết quả số chính khớp với `ghi-chu.md`.

## 3. Câu hỏi trung tâm, đầu ra và liên kết giữa các mạch

### 3.1. Mạch 1 — Từ biết mô hình đến chỉ có dữ liệu

**Câu hỏi cần hình thành.** Khi không còn xác suất chuyển, em còn có thể dùng thông tin nào để đánh giá chính sách cũ?

**Đầu ra hiện có.** Bài toán, hai lượt xe đua, một mô hình đếm sai đáng kể và hai cách tạo mục tiêu trong ứng dụng thực tế.

**Điểm tốt.** `L05-1-05`–`L05-1-10` đi từ nhu cầu đến ví dụ rồi mới đặt câu hỏi trung tâm. Câu hỏi đếm chuyển ở `L05-1-07` khiến sinh viên thực sự đọc dữ liệu trước khi nhìn thấy kết quả.

**Điểm trừ — Ý đồ của mạch, Mạch dẫn dắt (`L05-1-02`, `L05-1-05`).** Câu “Bài 04 đọc \(p\)” quá ngắn để gợi lại giới hạn của quy hoạch động. Sinh viên biết đầu vào đã thay đổi nhưng chưa chắc hiểu phép tính nào bị mất.

Nên thay câu nối bằng:

> Mỗi lượt quét quy hoạch động cần biết hàm động lực ở mọi trạng thái.

Rút phần còn lại của trang thành đầu vào, đầu ra và giả thiết ngắn gọn. Chỉ nhắc lại Bellman và đánh giá lặp theo Bài 04.

**Điểm trừ — Liên kết ví dụ–toán (`L05-1-08`).** Hình đi từ đếm chuyển tới nghiệm quá nhanh. Đây lại chính là nghiệm sẽ quay lại ở mạch 4.

Nên sửa hình thành ba vùng từ trái qua phải:

- Bốn chuyển rời Mát và ba chuyển rời Nóng, giữ màu phần thưởng.
- Hai hàng tần suất và phần thưởng trung bình, trong đó Mát có \(\hat r=\tfrac74\), Nóng có \(\hat r=-\tfrac{19}3\).
- Nghiệm mô hình đếm cạnh giá trị thật, tô khoảng sai 2,18 ở Mát.

Gắn nhãn ngắn “mô hình dựng từ dữ liệu” để phân biệt mốc có mô hình với thuật toán phi mô hình sắp học.

**Điểm trừ — Ý đồ của mạch (`L05-1-09`, `L05-5-08`).** Có nguồn ở tài liệu tham khảo, nhưng mặt trang ứng dụng chưa cho biết hệ thống nào thực sự đánh giá một chính sách cố định. Ghi chú §1.3 phân biệt khá rõ việc này.

Nên đặt trọng tâm vào AlphaGo, ghi ngay cạnh hình “Silver và cộng sự (2016)”. Giữ TD-Gammon để minh họa loại mục tiêu, và nhận diện Lunar Lander là bài thực hành. Không để sinh viên hiểu cả ba hệ thống đều thỏa nguyên vẹn giả thiết của bài.

`L05-1-10` đạt yêu cầu NT11. Giữ một hộp câu hỏi, không bổ sung câu trả lời tại đây.

### 3.2. Mạch 2 — Từ lợi tức quan sát được đến Monte Carlo

**Câu hỏi cần hình thành.** Khi một lượt ghé cùng trạng thái nhiều lần, em lấy lợi tức nào và vì sao có thể tin trung bình của chúng?

**Đầu ra hiện có.** Một thuật toán hoàn chỉnh, bảng giá trị sau hai lượt, bảo đảm thống kê, số lượt cần thiết và chi phí chờ.

Đây là **mạch hoàn chỉnh nhất của storyboard**. Chuỗi `L05-2-01`–`L05-2-13` có tính liên tục tốt. Trục thời gian, trục số, listing và bảng chạy tay đều dùng cùng dữ liệu.

**Điểm trừ — Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán (`L05-2-04`–`L05-2-07`, `L05-2-15`).** Mệnh đề chứng minh lợi tức sau lần ghé thứ \(k\) có kỳ vọng đúng. Sau đó thuật toán chọn lần ghé đầu. Sinh viên hoàn toàn có thể hỏi tại sao lại bỏ các mẫu còn lại.

Đây là câu hỏi quan trọng nhất của mạch Monte Carlo.

Nên sửa hình `L05-2-07` thành hai hàng:

- Hàng trên là hai lượt độc lập. Mỗi lượt khoanh đúng một lần ghé Mát, nối đến hai mẫu \(\tfrac74\) và \(-\tfrac12\).
- Hàng dưới là trục số hiện có, hai mẫu cùng đi vào điểm trung bình \(\tfrac58\).

Thay câu so sánh dài với Bài 04 bằng:

> Mỗi lượt có ghé Mát góp một mẫu. Các lượt độc lập cho các mẫu độc lập.

Như vậy việc đánh dấu trạng thái trong listing có lý do thống kê rõ ràng.

**Điểm trừ — Liên kết ví dụ–toán (`L05-2-08`, `L05-2-09`).** Quan hệ tổng quát–riêng đã có, nhưng quy ước \(g_n(s)\), \(n\) chưa được giới thiệu khi xuất hiện.

Nên đặt ngay trên `L05-2-09`:

> \(g_n(s)\) là lợi tức thứ \(n\) được chọn tại \(s\).

Trong bảng, giữ hai cột lịch bước học, bổ sung thông tin mẫu đang dùng bằng cách rút các dòng giải thích trùng với trang trước.

**Điểm trừ — Cân bằng trực giác–chứng minh (`L05-2-15`–`L05-2-17`).** Phần đánh giá đang dồn nhiều kết luận vào ba trang. Sinh viên được cho phương sai và kết quả hội tụ nhưng thiếu đường suy luận.

Nên dành `L05-2-15` cho ba mắt xích:

- Mỗi lượt có ghé trạng thái đang xét đóng góp một mẫu độc lập.
- Phương sai của trung bình giảm theo số mẫu.
- Luật mạnh số lớn đưa trung bình về kỳ vọng.

Ở `L05-2-16`, ghi rõ phương sai 3,882 là giá trị tính từ mô hình thật để phân tích xe đua. Việc này tránh hiểu nhầm rằng tác tử phi mô hình phải biết mômen bậc hai trước khi học.

Ở `L05-2-17`, ưu tiên hình trọng số của các mẫu với bước hằng. Có thể dùng ba phần có độ rộng tương ứng \(\tfrac14,\tfrac14,\tfrac12\) cho giá trị khởi tạo và hai mẫu. Hình này giải thích trực tiếp vì sao bảng vẫn dao động, đồng thời nối tới đáp án `L05-2-19`.

**Liên kết sang mạch 3.** `L05-2-18` và `L05-3-01` là cặp chuyển mạch tốt. Vạch trung bình tám bước và thời điểm cập nhật đầu tiên sau bước thứ tư cho sinh viên thấy hai loại chi phí khác nhau. Nên giữ cả hai.

### 3.3. Mạch 3 — Từ chờ hết lượt đến sửa dự đoán sau mỗi chuyển

**Câu hỏi cần hình thành.** Có thể cập nhật trước khi biết toàn bộ tương lai không, và cái giá của việc dùng dự đoán thay cho tương lai là gì?

**Đầu ra hiện có.** TD(0), hai lượt chạy tay, phân biệt bootstrap, độ chệch, phương sai, điều kiện hội tụ và chi phí bộ nhớ.

**Điểm tốt.** `L05-3-01`–`L05-3-05` tạo được nhu cầu cụ thể. Cặp Nóng → Mát và Nóng → Quá nhiệt là một ví dụ–phi ví dụ bootstrap rất tốt. Hai trường hợp cùng công thức, khác đúng ở việc có đọc giá trị đang học hay không.

**Điểm trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán (`L05-3-02`, `L05-3-07`–`L05-3-09`).** Ở Monte Carlo, sinh viên vừa quen bước học nghịch đảo số mẫu. Hình TD đầu tiên lập tức cho giá trị mới bằng 1, nhưng chưa ghi bước học. Listing lại đặt bước giảm dần làm lựa chọn mặc định, còn chạy tay dùng bước hằng.

Nên chú thích ngay trên hình `L05-3-02`:

- Bảng ban đầu bằng không.
- Bước học bằng một nửa.
- Phần thưởng 2 đưa dự đoán từ 0 tới 1.

Giữ cùng chú thích bước học ở bảng chạy tay. Khi so sai số ở `L05-3-09`, nêu rõ hai cấu hình đã dùng bước học khác nhau. Không suy diễn chênh lệch sai số hoàn toàn do loại mục tiêu.

**Điểm trừ — Mạch dẫn dắt (`L05-3-06`–`L05-3-08`).** Đẳng thức tổng sai số TD xen giữa ý tưởng cập nhật và thuật toán. Trang này đổi sang bảng cố định \((1;-5)\), trong khi ngay sau đó sinh viên phải chạy với bảng khởi tạo bằng không và thay đổi liên tục.

Đề nghị chuyển `L05-3-06` đến sau `L05-3-10`, trước phần đánh giá. Khi ấy sinh viên đã thấy TD chạy và có thể hiểu vì sao cần xét riêng trường hợp bảng cố định. Listing vẫn đứng ngay trước chạy tay.

**Điểm trừ — Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán (`L05-3-11`–`L05-3-13`).** Thiếu mắt xích quan trọng nhất của TD:

\[
\mathbb E_\pi[\delta_t\mid S_t=s]
=(T_\pi V)(s)-V(s).
\]

Nên thay một phần công thức độ chệch dài ở `L05-3-11` bằng đẳng thức trên và một hình ba điểm:

- Điểm đầu là dự đoán hiện tại \(V(s)\).
- Điểm đích là kết quả đánh giá Bellman \((T_\pi V)(s)\).
- Một số mũi tên mảnh là các cập nhật mẫu, mũi tên đậm là hướng sửa trung bình.

Với Mát và bảng bằng không, dùng điểm đích \(1,5\), một mục tiêu quan sát được bằng 2.

Ở `L05-3-13`, giải thích hai điều kiện bước học bằng hai ý ngắn:

- Tổng bước học vô hạn giúp bảng còn khả năng đi tới giá trị đúng.
- Tổng bình phương hữu hạn giúp kiểm soát nhiễu tích lũy.

Chỉ cần nhắc tính co của \(T_\pi\) từ Bài 04. Không cần chứng minh định lý hội tụ đầy đủ.

**Điểm trừ — Cân bằng trực giác–chứng minh (`L05-3-14`).** Dòng “độ chệch bằng 0 chỉ khi \(V=v_\pi\)” mạnh hơn Mệnh đề 05.20 trong ghi chú và sai trong trường hợp tổng quát.

Tại một trạng thái, sai số của các trạng thái kế tiếp có thể triệt tiêu sau khi lấy trung bình. Khi \(\gamma=0\), mục tiêu cũng không phụ thuộc bảng.

Nên sửa thành:

> Mục tiêu TD không chệch khi \(V=v_\pi\).

Ở dòng phương sai, cần ghi rõ kết quả so sánh được bảo đảm đối với mục tiêu **lý tưởng**. `L05-3-15` là câu hỏi phản chứng tốt, nên giữ.

**Liên kết sang mạch 4.** Con số lệch 1,36 ở Nóng rất thuyết phục. Nên giải thích ngay nguyên nhân bằng một câu ngắn rằng mỗi cập nhật đọc bảng đã bị những mẫu trước sửa.

### 3.4. Mạch 4 — Từ dữ liệu hữu hạn đến hai nghiệm theo lô

**Câu hỏi cần hình thành.** Nếu không thu thêm lượt được, em dùng lại dữ liệu thế nào để thứ tự không chi phối kết quả? Khi ấy bảng sẽ tiến về đâu?

**Đầu ra hiện có.** Thuật toán theo lô, hai nghiệm ứng với hai loại mục tiêu, sự phụ thuộc vào dữ liệu, điều kiện bước học, bài tổng hợp.

Mạch này có vai trò kết nối toàn bài nhưng cũng là nơi sinh viên phải tự nối nhiều nhất.

**Điểm trừ — Mạch dẫn dắt (`L05-4-01`–`L05-4-02`).** Hình giới hạn đã cho sẵn kết quả cập nhật theo lô trước khi giải thích nguyên tắc giữ bảng cố định.

Nên để `L05-4-01` chỉ có hai hàng thứ tự TD. Chuyển hàng thứ ba sang `L05-4-02`, hiện cùng lúc với phép tính gia số bằng 7. Như vậy chính sự khác nhau giữa hai bảng gây ra nhu cầu tìm cách cập nhật mới.

**Điểm trừ — Hiểu trực quan thuật toán, Trực quan hóa (`L05-4-02`–`L05-4-04`).** Listing có cả hai loại mục tiêu, nhưng chưa cho thấy cách chuẩn bị dữ liệu tương ứng. Bảng chạy tay gọi chung là Monte Carlo dù đang dùng lần ghé đầu tiên.

Đây là hình cần ưu tiên bổ sung nhất của bài. Có thể thay phần chữ và phép tính lặp ở `L05-4-04` bằng một hình hiện dần gồm ba vùng.

- **Vùng dữ liệu.** Hai hàng lượt xe đua như `L05-1-07`. Bốn lần ghé đầu được tô nền, ba lần ghé sau giữ viền mảnh.
- **Vùng gom mẫu.** Nhánh TD nhận bốn chuyển rời Mát và ba chuyển rời Nóng. Nhánh Monte Carlo lần ghé đầu nhận hai lợi tức của Mát và hai lợi tức của Nóng.
- **Vùng ghi bảng.** Hai nhánh cùng đọc bảng đầu lượt quét. Gia số TD là \((7;-19)\), gia số Monte Carlo là \((\tfrac54;-\tfrac{21}2)\). Chỉ sau khi gom đủ mới xuất hiện mũi tên ghi bảng.

Trong listing `L05-4-03`, ghi rõ loại mục tiêu ở đầu vào. Mẫu Monte Carlo phải được chọn theo quy tắc lần ghé tương ứng. Mục tiêu TD chỉ cần mẫu chuyển.

**Điểm trừ — Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán (`L05-4-06`).** Đây là kết quả đáng nhớ nhất của mạch, nhưng hiện tại phần gom mẫu, toán tử đếm, bước học hiệu dụng, tính co và tên nghiệm cùng xuất hiện trên một trang.

Nên dùng lại hàng Mát của hình mô hình đếm ở `L05-1-08`, rồi cho thấy:

\[
\Delta(\mathrm M)
=7+\tfrac12[V(\mathrm M)+3V(\mathrm N)]-4V(\mathrm M).
\]

Khi gia số bằng không, chia cho bốn được:

\[
V(\mathrm M)=\tfrac74+
\tfrac12\left[\tfrac14V(\mathrm M)+\tfrac34V(\mathrm N)\right].
\]

Sinh viên sẽ nhìn thấy trực tiếp phần thưởng trung bình và tần suất chuyển xuất hiện trở lại. Chuyển hệ số co và điều kiện bước học sang `L05-4-09`.

Đây cũng là lúc giải thích tên “ước lượng tương đương chắc chắn” bằng ý nghĩa của nó: nghiệm thu được khi coi mô hình đếm là mô hình đúng.

**Điểm trừ — Ý đồ của mạch, Cân bằng trực giác–chứng minh (`L05-4-07`, `L05-4-08`).** Trên hai lượt xe đua, Monte Carlo lần ghé đầu gần giá trị thật hơn TD ở cả Mát lẫn Nóng. Bảng đã thể hiện đúng điều này.

Ví dụ A–B cần thêm điều kiện vào chính câu kết luận. Việc A xuất hiện một lần chưa đủ để biết quá trình thật luôn chuyển từ A sang B.

Có thể viết:

> Nếu từ A luôn sang B với thưởng bằng không và B có tính Markov, TD tận dụng cả tám lượt để ước lượng A.

Giữ hình kết quả \(0\) và \(\tfrac34\). Không mở rộng thành một ví dụ tính tay thứ hai. Nêu TD **được kỳ vọng** có sai số nhỏ hơn trong điều kiện ấy, tránh kết luận đã biết chắc giá trị thật của A.

**Điểm trừ — Cân bằng trực giác–chứng minh (`L05-4-09`, `L05-4-10`).** Điều kiện \(\alpha n(s)\le1\) là điều kiện đủ, không phải điều kiện cần. Hai bảng đầu của đáp án hiện tại chưa chứng tỏ được biên độ tiếp tục tăng.

Nên dùng kết quả lượt quét thứ 50 trong Nhận xét 05.28, xấp xỉ \((-188,4;75,0)\), thay một trong hai bảng đầu ở phần lời giải hiện dần. Sinh viên sẽ thấy rõ hiện tượng phân kỳ trên chính dữ liệu đang xét.

**Bài tổng hợp `L05-4-11`–`L05-4-13` đặt đúng chỗ.** Việc tái sử dụng lượt 3 của `L05-2-20` rất hợp lý. Nên giữ cả hai trang “Lời giải:”. Ở phần giải thích cuối, nhắc cả tần suất Nóng → Quá nhiệt để sinh viên hiểu độ lệch xuất hiện ở cả hai trạng thái.

### 3.5. Mạch 5 — Từ các kết quả riêng đến quyết định chọn phương pháp

**Câu hỏi cần trả lời.** Với dữ liệu và mục đích hiện tại, em nên dùng phương pháp nào, dựa trên bảo đảm nào?

**Điểm tốt.** `L05-5-01` đưa sơ đồ neo trở lại, `L05-5-05` nhắc đúng câu hỏi trung tâm và trả lời định tính. Tổng kết không lặp số liệu xe đua.

**Điểm trừ — Mạch dẫn dắt, Ý đồ của mạch (`L05-4-13`–`L05-5-03`).** Liên kết cuối mạch 4 sang tổng kết đang nằm chủ yếu trong phần dành cho người viết. Sau khi giải hệ với ba lượt, sinh viên chuyển ngay sang ba bảng tổng kết liên tiếp.

Nên thay câu dẫn `L05-5-01` bằng:

> Cả ba cách đều đánh giá chính sách đã sinh dữ liệu. Chúng khác nhau ở mục tiêu và thời điểm ghi bảng.

Giữ bốn khối của sơ đồ neo. Hai khối cuối cần thể hiện rõ cập nhật theo lô dùng được cả hai loại mục tiêu.

**Điểm trừ — Từ lý thuyết đến thuật toán (`L05-5-03`).** Bảng phương pháp hiện có cột “Điều kiện dừng” nhưng thiếu cột “Bảo đảm”. Ngoài ra, công thức cập nhật một mẫu đặt ở đầu trang chưa diễn tả đúng phép cộng dồn của phương pháp theo lô.

Nên tổ chức lại bảng với bốn nội dung chính ngoài tên phương pháp:

- Quy tắc cập nhật, phân biệt một sai lệch với tổng sai lệch.
- Dữ liệu dùng.
- Bảo đảm.
- Giới hạn.

Có thể gộp thông tin của `L05-5-02` và `L05-5-04` thành một bảng điều kiện hội tụ, giảm lặp và dành chỗ cho các giả thiết thật sự cần nhớ.

**Điểm trừ — Ý đồ của mạch (`L05-5-05`, `L05-5-06`).** Câu trả lời trung tâm thiếu một số điều kiện quyết định. Câu tự kiểm tra cuối còn quá rộng, sinh viên có thể trả lời chung chung rằng kết quả phụ thuộc dữ liệu.

Đề nghị giữ câu hỏi trung tâm và rút ba dòng trả lời thành:

- Các lượt độc lập và kết thúc cho phép lấy trung bình lợi tức sau lần ghé đầu.
- TD(0) cập nhật từng chuyển, cần đủ lần ghé và bước học thích hợp để hội tụ.
- Với dữ liệu cố định, quét theo lô cho nghiệm phụ thuộc loại mục tiêu.

Điều kiện chi tiết đã nằm ở bảng hội tụ ngay trước đó. Khi dựng cần đếm lại toàn trang theo trần 60.

Thay câu tự kiểm tra thứ ba ở `L05-5-06` bằng một tình huống vận dụng từ phần ôn cuối chương:

> Dữ liệu chỉ gồm các lượt bị cắt. Chọn phương pháp nào và cần kiểm tra giả thiết gì?

Câu này kiểm tra được khả năng phân biệt lượt kết thúc với lượt bị cắt, đồng thời buộc sinh viên nhớ điều kiện hội tụ.

## 4. Kiểm trình tự NT-RL-14 theo mười bước

Đây là **một bài toán**, với Monte Carlo lần ghé đầu tiên là thuật toán chính và hai mạch cải tiến. Không cần lập lại một vòng đầy đủ cho TD(0) và cập nhật theo lô.

1. **Bài toán — Đạt một phần.** `L05-1-05` có đầu vào, đầu ra, chính sách cố định. Cần làm rõ giới hạn của phép quét quy hoạch động và dữ liệu theo chính sách. Trừ ở **Mạch dẫn dắt** cho phần động cơ chưa đủ.

2. **Ví dụ — Đạt.** `L05-1-06`–`L05-1-08` dùng đúng xe đua, chính sách chọn đều và \(\gamma=\tfrac12\). Hai lượt được tái sử dụng xuyên suốt.

3. **Ứng dụng thực tế có nguồn — Đạt một phần.** `L05-1-09`, `L05-5-08` có ứng dụng và tài liệu, nhưng nên gắn trực tiếp nguồn với trường hợp đánh giá chính sách cố định. Thứ tự đúng.

4. **Tính chất bài toán — Đạt.** `L05-2-01`–`L05-2-06` đi từ lợi tức ở thời điểm cố định tới lợi tức sau lần ghé ngẫu nhiên. Đây là tính chất cần thiết cho Monte Carlo.

5. **Ý tưởng và một cập nhật tính tay — Đạt.** `L05-2-07`–`L05-2-10` cho thấy rõ trung bình mẫu và dạng tăng dần. Cần bổ sung vai trò của sự độc lập khi chọn lần ghé đầu.

6. **Thuật toán và chạy tay hiện dần — Đạt.** `L05-2-11` → `L05-2-12`–`L05-2-13` đúng thứ tự, có các thủ tục con có tên. Hai cải tiến cũng có listing ngay trước chạy tay tại `L05-3-07` → `L05-3-08` và `L05-4-03` → `L05-4-04`.

7. **Cài đặt — Đạt.** `L05-2-14` nêu các lưu ý cần thiết, không có đoạn mã. `L05-3-10` xử lý tốt kết thúc, tự chuyển và điểm cắt. Không đòi thêm một trang cài đặt riêng cho cập nhật theo lô.

8. **Đánh giá — Đạt một phần.** `L05-2-15`–`L05-2-18` có hội tụ, phương sai và chi phí. `L05-3-11`–`L05-3-14` có đánh giá riêng theo yêu cầu. Cần nối rõ điểm bất động, giả thiết và lý do hội tụ với phép cập nhật.

9. **Cải tiến — Đúng cấu trúc, còn hai điểm trừ về Mạch dẫn dắt.** `L05-3-01` và `L05-4-01` đều có giới hạn bằng số. Tuy nhiên `L05-3-06` ngắt quá trình đi từ ý tưởng tới thuật toán, còn `L05-4-01` cho kết quả cải tiến trước khi nêu ý tưởng.

10. **Câu hỏi và bài tập — Đạt phần lớn.** `L05-2-19`, `L05-3-15`, `L05-4-10` đều có câu hỏi nhanh và đáp án. `L05-2-20`, `L05-3-16` có đề bài riêng. Bài tổng hợp `L05-4-11`–`L05-4-13` có lời giải, đặt đúng cuối mạch nội dung cuối. Riêng mạch 4 chưa có đề bài không lời giải tách khỏi bài tổng hợp. Trừ ở **Mạch dẫn dắt** nếu áp dụng đồng thời hai yêu cầu bài tập của NT-RL-14. Có thể lấy chỗ từ việc gộp `L05-5-02` với `L05-5-04` và dùng một đề đã được duyệt phù hợp với mạch theo lô.

Nhìn chung, **không cần đảo thứ tự các mạch hay dựng lại toàn bộ kế hoạch**. Những điều chỉnh cần thiết chủ yếu nằm bên trong vòng cải tiến và các đoạn chuyển từ định lý sang thao tác.

## 5. Kiểm giả thiết, khái niệm và ranh giới kiến thức

### 5.1. Các giả thiết cần sửa trên mặt trang

**Điểm trừ — Cân bằng trực giác–chứng minh.**

- **`L05-1-05`, `L05-2-05`.** Ghi chú Định nghĩa 05.1 và Mệnh đề 05.4 cần môi trường không đổi, quan sát đủ trạng thái Markov, chính sách cố định, phần thưởng bị chặn và chiết khấu nhỏ hơn một trong phạm vi chính. Nên phân bố các giả thiết chung giữa trang tiên quyết và trang bài toán. Không để chúng chỉ nằm ở §1.4 của kế hoạch.

- **`L05-2-15`.** “Như Mệnh đề 05.4” chưa đủ để sinh viên tự đọc. Định lý 05.12 còn cần các lượt độc lập, cùng phân phối trạng thái đầu, kết thúc hầu chắc chắn và trạng thái đang xét có xác suất được ghé dương. Phải phân biệt số lượt đã sinh với số mẫu thực sự nhận được tại trạng thái đó.

- **`L05-2-17`, `L05-2-19`.** Hội tụ của Monte Carlo mọi lần ghé trong Định lý 05.13 có thêm điều kiện số lần ghé trong một lượt có kỳ vọng hữu hạn. Đổi “C chệch khi \(n\) hữu hạn” thành “C có thể chệch với hữu hạn lượt”. Cần nói rõ câu hỏi đang xét số lượt hay số mẫu.

- **`L05-3-13`.** Khôi phục phạm vi của Định lý 05.23 với phần thưởng bị chặn, \(0\le\gamma<1\), mọi trạng thái được cập nhật vô hạn lần hầu chắc chắn và điều kiện bước học theo từng trạng thái.

- **`L05-3-14`, `L05-5-04`.** Với bước hằng, ghi rõ nhận xét về độ lệch áp dụng cho TD cập nhật trực tuyến trong phạm vi đang xét. Không đánh đồng nó với trường hợp cộng dồn tới cuối lượt của Nhận xét 05.24.

- **`L05-4-06`, `L05-4-09`, `L05-5-02`, `L05-5-05`.** Điều kiện đủ của TD theo lô là \(0<\alpha n(s)\le1\) tại mọi trạng thái cần đánh giá, với mỗi trạng thái có mẫu và \(\gamma<1\). Điều kiện Monte Carlo theo lô là \(0<\alpha n(s)<2\). Không nên để sinh viên hiểu hai miền bước học trùng nhau.

- **`L05-4-08`.** Ví dụ A–B có \(\gamma=1\) và lượt dài tối đa hai bước. Giữ nó như hình kết quả riêng, nêu rõ lượt kết thúc sau nhiều nhất hai bước. Không áp dụng nguyên văn hệ số co của trang trước cho ví dụ này.

### 5.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Điểm trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt (`storyboard-cac-mach.md`, mục 9).** Bảng khung khái niệm của người viết đầy đủ hơn những gì thực sự có trên mặt trang.

- **Lần ghé — `L05-2-02`–`L05-2-06`.** Cặp ví dụ–phi ví dụ tốt. Trạng thái vẫn là Mát, chỉ vi phạm thuộc tính sớm nhất. Nên bổ sung liên hệ ngắn tới việc AlphaGo lấy một thế cờ mỗi ván để hạn chế phụ thuộc giữa các mẫu. Không đồng nhất cách chọn đó với thuật toán lần ghé đầu.

- **Mục tiêu cập nhật — `L05-2-08`, `L05-2-10`.** Cần định nghĩa bằng lời mục tiêu là một số tính từ dữ liệu. Phần thưởng đầu tiên là phi ví dụ của **mục tiêu Monte Carlo** trên lượt đang xét. Nó vẫn có thể là mục tiêu cập nhật hợp lệ trong trường hợp khác.

- **Bước học — `L05-2-08`, `L05-2-09`.** Nêu miền \((0,1]\) trước khi dùng phản ví dụ bước học bằng 2. Quan hệ \(\alpha_n=1/n\) là trường hợp riêng đã được thể hiện đúng.

- **Không chệch và hội tụ hầu chắc chắn — `L05-2-15`–`L05-2-19`.** Hai tên đang được chú thích tiếng Anh nhưng chưa được phân biệt bằng lời. Có thể dùng chính phản ví dụ ở Định nghĩa 05.11 của ghi chú. Một ước lượng luôn giữ mẫu đầu tiên có thể không chệch mà không hội tụ. Chỉ cần một dòng kết quả.

- **Bootstrap — `L05-3-04`, `L05-3-05`.** Đạt tốt. Nên giữ hình hiện tại và liên hệ lại TD-Gammon bằng một nhãn ngắn.

- **Cập nhật theo lô — `L05-4-01`–`L05-4-04`.** Phi ví dụ nên đặt cạnh định nghĩa. Trên cùng tập dữ liệu, một cách ghi ngay sau mẫu và một cách chỉ ghi cuối lượt quét. Thuộc tính phân biệt duy nhất là thời điểm ghi bảng.

- **Ước lượng tương đương chắc chắn — `L05-1-08`, `L05-4-06`, `L05-4-07`.** Tên chưa có ở `L05-1-08` dù mục 9 mô tả đã giới thiệu tại đó. Nên giới thiệu nghĩa ở `L05-4-06` rồi dùng nghiệm Monte Carlo tại `L05-4-07` làm phi ví dụ không thỏa phương trình mô hình đếm.

Liên hệ thực tế có thể lấy từ Tình huống 05.1 trong `ghi-chu.md`. Chẳng hạn ở `L05-4-09`, thay so sánh chi phí giải hệ nếu cần bằng một dòng kết quả về Lunar Lander với 598 lượt quét. Không cần thêm phép tính tay hay ví dụ xuyên suốt khác.

### 5.3. Ranh giới với Bài 02–04

`L05-1-02` đang làm đúng việc nhắc lại \(v_\pi\) và phương trình Bellman. Cần tiếp tục giữ cách này.

Nên bổ sung hai lần nhắc ngắn đúng nơi sử dụng:

- `L05-2-06` nhắc tính Markov bằng lời, thay vì chỉ dẫn số bổ đề.
- `L05-3-13` nhắc \(T_\pi\) co và có điểm bất động \(v_\pi\).

Không cần một trang định nghĩa lại toán tử Bellman, tính co hay đánh giá chính sách lặp.

## 6. Khả năng dựng trang, mật độ và thời lượng

### 6.1. Số trang và thời gian

Năm mạch có lần lượt 10, 21, 17, 14 và 9 trang. Tổng cộng **71 trang**, nằm trong trần 72 trang và 8 mạch.

**Điểm trừ — Mạch dẫn dắt (`storyboard-chung.md`, mục 2; `storyboard-cac-mach.md`, thời lượng mạch 1 và mục 6).** Tổng thời lượng của bảng kế hoạch là 120 phút, nhưng cộng từng khoản mạch 1 được 13 phút thay vì 12 phút. Toàn bài theo phân bổ chi tiết thành 121 phút.

Có thể giảm phần bìa đến mục tiêu từ ba xuống hai phút. Giữ thời gian cho chạy tay và bài tổng hợp.

### 6.2. Có 16 trang vượt trần theo luật được giao

**Điểm trừ — Trực quan hóa (`storyboard-chung.md`, quy ước số đếm; `storyboard-cac-mach.md`, mục 4–5).**

Storyboard đang dùng trần 40 cho trang có hình và 80 cho các trang đặc biệt. Tôi áp dụng trần **30 và 60** trong yêu cầu chấm lần này, sử dụng số đo mà storyboard đã báo ở mục 4.

**Chín trang có hình vượt 30 âm tiết:**

- Mở đầu — `L05-1-06` (34), `L05-1-08` (33), `L05-1-09` (35).
- Monte Carlo — `L05-2-02` (34), `L05-2-03` (40), `L05-2-07` (32), `L05-2-10` (33).
- TD — `L05-3-01` (37).
- Theo lô — `L05-4-08` (35).

**Bảy trang đặc biệt vượt 60 âm tiết:**

- `L05-1-03` (62), `L05-2-04` (64).
- `L05-3-14` (75), `L05-3-16` (75).
- `L05-4-07` (78).
- `L05-5-04` (63), `L05-5-05` (71).

Cách giảm mật độ nên ưu tiên theo từng loại trang:

- `L05-2-03`, `L05-2-10` bỏ phần chữ kể lại đầy đủ những gì hình đã chỉ ra. Giữ câu giải thích thuộc tính bị vi phạm.
- `L05-3-01` dùng hình để chỉ thời điểm cập nhật, giữ câu giải thích vì sao chính sách phụ không kết thúc.
- `L05-3-14` đưa hàng bước học hằng về `L05-5-04`, gộp dòng dữ liệu và thời điểm cập nhật.
- `L05-3-16` rút câu dẫn và tên các chặng nhưng vẫn giữ đủ bối cảnh. Đây là đề bài vận dụng, không triển khai lời giải ví dụ thứ hai trên deck.
- `L05-4-07` để các số sai lệch trong bảng tự thể hiện so sánh. Chuyển phi ví dụ về nghiệm mô hình đếm sang phần giải thích tại `L05-4-06` nếu còn chỗ.
- `L05-5-04`, `L05-5-05` phân chia rõ việc nhắc giả thiết và việc trả lời câu hỏi trung tâm.

Các trang `L05-2-06`, `L05-2-15`, `L05-3-13` lần lượt có 48, 50 và 50 âm tiết. Chúng thuộc ngoại lệ hợp lệ của trang chứng minh và hội tụ, không tính vượt trần.

### 6.3. Ký hiệu, phần tử mới và văn phong

**Điểm trừ — Trực quan hóa, Liên kết ví dụ–toán.**

- `L05-2-05`, `L05-2-09`, `L05-4-03`, `L05-4-05` có nhiều hơn bốn cụm toán nội dòng ngay trong phần chữ. Đặc biệt `L05-4-03` lặp nhiều tham số đã có trong listing. Nên dành phần chữ cho ý nghĩa đầu vào, đưa chi tiết tham số về đúng chữ ký thủ tục.
- `L05-2-08` giới thiệu đồng thời quy tắc, bước học, mục tiêu và sai lệch. `L05-4-06` đưa vào quá nhiều ký hiệu mới cùng lúc. Nên giới thiệu mục tiêu Monte Carlo bằng hình trước, rồi dùng nó như một đại lượng đã biết khi giới thiệu quy tắc. Với mạch 4, phân bố lại nội dung giữa trang mô hình đếm và trang hội tụ.
- `L05-1-06` cần chỉ rõ thứ tự vector là Mát rồi Nóng ngay khi giá trị đúng xuất hiện. `L05-2-11` cần giải thích chữ viết tắt MC bằng tên đầy đủ ở lần đầu xuất hiện.
- `L05-2-03`, `L05-2-09`, `L05-2-10`, `L05-3-05`, `L05-4-07` đang dùng “Phi ví dụ:” như một nhãn. Có thể chuyển thành câu hoàn chỉnh, chẳng hạn “Lần ghé ở thời điểm 2 không phải lần đầu vì xe đã tới Mát ở thời điểm 0.”
- `L05-2-14`, `L05-3-10` nên bỏ câu dẫn “Từ bảng chạy tay sang mã”. Dùng phần dung lượng đó cho điều kiện kết thúc, điểm cắt hoặc thao tác đọc trước khi ghi.

Bìa `L05-1-01` đạt yêu cầu không có luận điểm. Các trang tiêu đề `L05-2-00`, `L05-3-00`, `L05-4-00`, `L05-5-00` đúng khuôn số, tên và dòng khóa, không cần thêm câu dẫn.

Riêng `L05-3-00` nên đưa điều kiện “khi bảng cố định” vào khóa về tổng sai số TD. Các khóa ở `L05-2-00` nên dùng “số mẫu” khi phát biểu tốc độ giảm độ lệch chuẩn, vì không phải trạng thái nào cũng được ghé trong mọi lượt.

Ở `L05-1-04`, bỏ các huy hiệu số trong hình nếu đang có. Danh sách mạch đã mang số thứ tự, hình chỉ cần tên phương pháp và giới hạn.

Các nhận xét về mật độ dựa trên storyboard và số đo được cung cấp. Chưa thể xác nhận kích thước chữ, khoảng trống, bố cục thực tế hoặc kết quả chạy `deck_lint.py` trên HTML vì đây là giai đoạn trước khi dựng trang.

## 7. Thứ tự chỉnh sửa đề nghị

Có thể xử lý phần lớn vấn đề mà vẫn giữ quy mô 71 trang.

1. **Sửa tính đúng và điều kiện áp dụng** tại `L05-2-15`, `L05-2-17`, `L05-3-13`, `L05-3-14`, `L05-4-08`, `L05-4-09`.
2. **Sửa ba hình giải thích thuật toán** tại `L05-2-07`, `L05-3-11`, `L05-4-04`. Đây là ba chỗ sinh viên cần tự kể lại được lý do thuật toán hoạt động.
3. **Làm rõ vòng khép lại của mô hình đếm** bằng cặp `L05-1-08` và `L05-4-06`.
4. **Điều chỉnh trình tự** của `L05-3-06`, tách kết quả theo lô khỏi `L05-4-01`, hoàn thiện phần bài tập cuối mạch 4.
5. **Gộp các bảng tổng kết trùng thông tin**, dùng chỗ tiết kiệm được cho nội dung cần thiết và đưa 16 trang quá mật độ về đúng trần.

Sau khi sửa, câu chuyện sinh viên có thể tự kể lại sẽ là:

> Không biết hàm động lực, em vẫn quan sát được lợi tức. Mỗi lượt độc lập cho một mẫu lần ghé đầu để lấy trung bình. Nếu cần cập nhật sớm hơn, em dùng dự đoán của trạng thái kế tiếp và chấp nhận mục tiêu có thể chệch. Nếu chỉ có một tập dữ liệu cố định, em quét lại với bảng giữ nguyên. Kết quả cuối cùng phụ thuộc vào loại mục tiêu và dữ liệu đã quan sát.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo đòi hỏi phải phá luật cố định để sửa.

Có một điểm cần xác nhận về nguồn bài tập tại `L05-4-10`–`L05-4-13`. Bảng phân công `L05-5-07` chỉ liệt kê bài 05.5 và 05.6 của ghi chú cho mạch cập nhật theo lô, trong khi các bài 05.7–05.15 của tệp bài tập đều được phân cho hai mạch trước.

Tệp bài tập đã chốt có đề riêng phù hợp để đặt trước bài tổng hợp ở mạch 4 không? Tôi chưa có `exercises.md` trong bộ tệp được giao nên không xác nhận được nội dung đề này. Không trừ điểm riêng cho việc thiếu nguồn đối chiếu ấy.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Sinh viên hiểu bài toán và nhu cầu cải tiến, nhưng còn phải tự nối giới hạn của quy hoạch động và ý nghĩa của hai nghiệm theo lô. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8. Kể lại được thao tác của cả ba phương pháp, còn thiếu lý do chọn lần ghé đầu, cơ chế hội tụ TD và cách chuẩn bị mẫu theo lô. |
| Mạch dẫn dắt | 8 | Mốc 8. Thứ tự năm mạch và vòng chính hợp lý, nhưng đẳng thức sai số TD chen vào quá sớm, kết quả theo lô xuất hiện trước ý tưởng và mạch cuối thiếu đề luyện tập riêng. |
| Trực quan hóa | 7,5 | Mốc 7–8. Hình và bảng chạy tay mang nhiều ý chính, nhưng quá trình gom mẫu, hướng cập nhật trung bình và một số trang quá mật độ vẫn gây khó đọc. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép cập nhật chính có thay số nhất quán, còn thiếu đường tính mô hình đếm, phương sai và một số ký hiệu xuất hiện trước khi được giải thích. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7. Có định lý và ví dụ số, nhưng thiếu lý do hội tụ ở những kết quả chính, một số giả thiết chưa đủ và một phát biểu về độ chệch TD quá mạnh. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Thấy được tính chất dẫn tới cập nhật Monte Carlo và TD, nhưng chưa thấy trọn vẹn quan hệ giữa lựa chọn mẫu, điểm bất động và nghiệm của phép quét theo lô. |
