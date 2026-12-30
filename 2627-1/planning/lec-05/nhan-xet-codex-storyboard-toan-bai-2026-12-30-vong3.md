# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 65 trang (L05-1-10, L05-5-04, L05-1-03, L05-2-01, L05-2-05, L05-2-09, L05-2-06, L05-2-08, L05-2-10, L05-2-13, L05-2-20, L05-3-02, L05-3-10, L05-2-14, L05-2-19, L05-3-01, L05-3-11, L05-3-16, L05-1-08, L05-4-01, L05-4-15, L05-2-04, L05-2-11, L05-2-12, L05-3-08, L05-3-09, L05-3-15, L05-4-05, L05-4-06, L05-4-12, L05-4-13, L05-1-02, L05-1-04, L05-5-01, L05-5-02, L05-5-03, L05-1-05, L05-1-06, L05-1-07, L05-1-09, L05-2-07, L05-3-03, L05-3-06, L05-4-02, L05-4-03, L05-3-07, L05-4-04, L05-4-11, L05-2-18, L05-3-14, L05-4-07, L05-2-15, L05-4-08, L05-4-10, L05-2-02, L05-2-03, L05-3-04, L05-3-13, L05-3-12, L05-1-01, L05-2-00, L05-3-00, L05-4-00, L05-5-00, L05-4-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 05, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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
# Nhận xét storyboard Bài 05 — Dự đoán phi mô hình, vòng 3

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung mục “Mặt trang” và hình dự kiến trong `storyboard-cac-mach.md`. Em chưa sử dụng ghi chú bài giảng, lời giải thích dành cho người viết hay nhận xét vòng trước.*

### 1.1. Ý đồ của cả bài

Ở Bài 04, muốn đánh giá một chính sách, em phải biết xác suất chuyển của môi trường ở mọi trạng thái. Bây giờ em chỉ có những lượt đã quan sát được, nên phải tìm cách học giá trị của chính sách từ chính các lượt ấy.

Bài này đi từ việc lấy trung bình kết quả của các lượt hoàn chỉnh, sang học ngay sau mỗi chuyển, rồi tìm cách tận dụng một tập dữ liệu cố định bằng cách quét lại nhiều lần. Cuối cùng, em cần biết mỗi cách ước lượng đại lượng nào, khi nào có thể tin vào kết quả và phải trả chi phí gì.

### 1.2. Em hiểu từng phương pháp như thế nào?

#### Đánh giá chính sách lặp của Bài 04 — `L05-1-02`, `L05-1-05`, `L05-3-02`

**Ý tưởng.** Dùng mô hình môi trường để tính trước trung bình của các khả năng xảy ra sau mỗi trạng thái.

Em lấy một bảng dự báo, xét từng trạng thái, tính phần thưởng và giá trị tiếp nối trên mọi nhánh có thể xảy ra, rồi lấy trung bình theo xác suất của các nhánh. Em quét lại bảng cho tới khi các dự báo ổn định.

Ở bài này, em không làm được như vậy vì các xác suất trên cây chuyển đã bị che.

#### Đếm tần suất rồi giải hệ — `L05-1-06`–`L05-1-08`

**Ý tưởng.** Dùng những gì đã xảy ra trong dữ liệu để dựng lại một mô hình gần đúng.

Em làm lần lượt như sau.

1. Gom các chuyển theo trạng thái xuất phát, kể cả những chuyển quay về chính trạng thái đó.
2. Đếm xem xe đi tới mỗi nơi bao nhiêu lần.
3. Lấy trung bình phần thưởng của các chuyển cùng nơi xuất phát.
4. Dùng các tần suất và phần thưởng trung bình ấy để giải hệ phương trình đánh giá chính sách.

Cách này giúp em tiếp tục sử dụng công cụ đã học khi thiếu xác suất thật.

Nhưng trong bốn chuyển bắt đầu ở Mát, có tới ba chuyển sang Nóng. Tần suất này cao hơn nhiều so với xác suất thật. Vì Nóng có giá trị thấp, mô hình dựng từ hai lượt đánh giá Mát quá thấp.

Em hiểu vì sao cần tìm một cách khai thác trực tiếp dữ liệu.

#### Monte Carlo lần ghé đầu tiên — `L05-2-01`–`L05-2-18`

**Ý tưởng.** Mỗi lượt đi qua một trạng thái cung cấp một kết quả quan sát được của việc xuất phát từ trạng thái ấy. Lấy trung bình các kết quả đó để ước lượng giá trị.

Em chạy thuật toán như sau.

1. Khởi tạo bảng giá trị và bảng đếm bằng không.
2. Cho xe chạy theo chính sách đang được đánh giá tới khi lượt kết thúc.
3. Đi ngược từ cuối lượt, tính xem từ mỗi thời điểm trở đi xe thực sự nhận được bao nhiêu phần thưởng sau chiết khấu.
4. Quay lại đầu lượt, duyệt xuôi để nhận ra lần đầu xe tới từng trạng thái.
5. Mỗi khi gặp một trạng thái lần đầu, tăng bộ đếm riêng của nó và đưa lợi tức vừa tìm được vào trung bình.
6. Bỏ qua những lần ghé tiếp theo của cùng trạng thái trong lượt này.
7. Sang lượt mới, xóa tập trạng thái đã ghé và giữ lại hai bảng đã học.

Ở lượt thứ nhất, hai lần tới Mát cho kết quả rất khác nhau. Em chỉ giữ kết quả của lần đầu. Sang lượt thứ hai, em lại lấy kết quả của lần đầu tới Mát rồi tính trung bình với mẫu trước.

**Vì sao làm như thế được?** Hai lịch sử khác nhau có thể cùng đưa xe tới Mát. Khi đã biết xe đang ở Mát và chính sách giữ nguyên, phân phối của phần đường tiếp theo giống nhau. Vì thế, lợi tức sau lần ghé là một mẫu có kỳ vọng đúng bằng giá trị cần tìm.

Chọn một mẫu cho mỗi trạng thái trong mỗi lượt còn giúp em có những mẫu độc lập khi các lượt độc lập.

So với cách đếm tần suất, em không cần dựng mô hình chuyển hay giải hệ. Đổi lại, em phải chờ hết lượt và có thể cần rất nhiều lượt.

#### Monte Carlo mọi lần ghé — `L05-2-03`, `L05-2-16`, `L05-4-09`

**Ý tưởng.** Dùng cả những lợi tức của các lần xe quay lại cùng một trạng thái.

Em vẫn tính lợi tức ngược từ cuối lượt. Khi duyệt các trạng thái, em lấy tất cả những lần ghé hợp lệ, cộng lợi tức của chúng và chia cho tổng số mẫu.

Cách này tận dụng được nhiều mẫu hơn. Tuy nhiên, hai lợi tức trong cùng một lượt có thể chứa chung nhiều phần thưởng nên chúng phụ thuộc nhau.

Em hiểu rằng phương pháp vẫn hội tụ khi có thêm điều kiện về số lần ghé trung bình trong một lượt.

**Vì sao chia cho số mẫu ngẫu nhiên lại có thể gây chệch ở số lượt hữu hạn?** Em thấy lời giải ở `L05-2-19` nói tới mẫu số ngẫu nhiên, nhưng đường suy luận từ đó tới độ chệch **không rút ra được từ trang chiếu** (`L05-2-16`, `L05-2-19`).

#### Cập nhật với bước học hằng — `L05-2-07`, `L05-2-08`, `L05-2-17`

**Ý tưởng.** Mỗi lần nhận mẫu mới, dịch dự báo hiện tại về phía mẫu đó một phần cố định của khoảng cách.

Em lấy mục tiêu mới, so với dự báo cũ, rồi sửa một phần của sai lệch. Nếu luôn sửa một nửa, mẫu mới nhất giữ một nửa trọng số, còn các mẫu cũ ngày càng ít ảnh hưởng.

Đây là một lựa chọn khác về cách đặt trọng số cho mẫu. Em vẫn có thể lấy mẫu theo quy tắc lần ghé đầu tiên.

Em hiểu vì sao bảng tiếp tục dao động khi các lợi tức quan sát được thay đổi. Cách tính ra phương sai giới hạn bằng \(1{,}29\) **không rút ra được từ trang chiếu** (`L05-2-17`).

#### Sai phân thời gian TD(0) — `L05-3-01`–`L05-3-15`

**Ý tưởng.** Sau một chuyển, dùng dự báo hiện có ở nơi vừa tới để thay phần lợi tức tương lai chưa quan sát được.

Em chạy như sau.

1. Khởi tạo bảng giá trị và bảng đếm.
2. Cho xe chọn hành động theo chính sách đang đánh giá.
3. Quan sát phần thưởng và trạng thái tiếp theo.
4. Lấy phần thưởng vừa nhận cộng với giá trị đã chiết khấu của trạng thái tiếp theo để lập mục tiêu.
5. So mục tiêu với dự báo cũ ở nơi xuất phát.
6. Sửa dự báo theo bước học đã chọn và tăng bộ đếm.
7. Tiếp tục chạy, kể cả khi gặp lại trạng thái đã ghé.

Nếu tới Quá nhiệt, phần tiếp nối bằng không. Nếu xe quay lại chính trạng thái cũ, em phải đọc giá trị trước khi ghi. Nếu lượt chỉ bị cắt vì hết thời gian cho phép, em vẫn dùng dự báo ở điểm cắt.

Ở chuyển đầu tiên, xe từ Mát sang Nóng và nhận hai đơn vị thưởng. Dự báo ở Nóng còn bằng không, nên mục tiêu là hai. Sửa một nửa khoảng cách đưa dự báo ở Mát từ không lên một.

Ở chuyển tiếp theo, xe về Mát. Lúc này thuật toán đã có thể dùng giá trị Mát vừa học để sửa Nóng.

**Vì sao làm như thế được?** Trung bình của những mục tiêu một bước thực hiện phép đánh giá Bellman trên bảng hiện tại. Phép đánh giá ấy có tính co. Nếu mọi trạng thái tiếp tục được cập nhật và bước học phù hợp, bảng tiến về giá trị thật.

So với Monte Carlo, TD học được trước khi lượt kết thúc, nhưng một dự báo sai ở nơi tới có thể truyền sai số ngược về nơi xuất phát.

Em cũng hiểu rằng mục tiêu một bước dùng giá trị thật có phương sai không lớn hơn lợi tức. Khi dùng bảng đang học, điều này không còn được bảo đảm.

#### Cập nhật theo lô — `L05-4-01`–`L05-4-12`

**Ý tưởng.** Giữ nguyên bảng trong khi đọc toàn bộ tập dữ liệu, cộng các sai lệch theo từng trạng thái rồi mới ghi bảng.

Em thấy cùng hai lượt, nếu đổi thứ tự cho TD học trực tuyến thì dự báo cuối ở Nóng thay đổi khá nhiều. Nguyên nhân là mẫu đọc sau nhìn thấy bảng đã bị các mẫu trước sửa.

Để tránh điều đó, em làm như sau.

1. Chọn loại mục tiêu và chuẩn bị tập mẫu cố định.
2. Khởi tạo bảng giá trị.
3. Khi bắt đầu một lượt quét, đặt tổng sai lệch của tất cả trạng thái về không.
4. Đọc từng mẫu, lập mục tiêu rồi trừ dự báo của đầu lượt quét.
5. Cộng sai lệch vào đúng ô của trạng thái xuất phát.
6. Sau khi đọc đủ mẫu, sửa đồng thời tất cả các ô.
7. Quét tiếp cho tới khi bảng thay đổi đủ ít hoặc hết số lượt quét cho phép.

Có hai cách chuẩn bị mục tiêu.

- **Monte Carlo theo lô.** Em lấy lợi tức lần ghé đầu của mỗi trạng thái. Những lợi tức này giữ nguyên qua các lượt quét. Khi ổn định, bảng bằng trung bình các lợi tức.
- **TD theo lô.** Em lấy mọi mẫu chuyển. Mỗi lượt quét lại lập mục tiêu bằng bảng của đầu lượt quét ấy. Khi ổn định, bảng thỏa phương trình của mô hình đếm đã gặp ở đầu bài.

Như vậy, em có thể tìm được nghiệm của mô hình đếm bằng cách quét các mẫu mà không cần dựng và lưu riêng ma trận xác suất.

Nếu bước học quá lớn, tổng của nhiều sai lệch có thể làm bảng vượt quá nghiệm và dao động ngày càng mạnh.

Tuy vậy, ở câu hỏi cuối mạch, **loại mục tiêu đang được hỏi không rút ra được từ trang chiếu** (`L05-4-12`). Em vừa học hai loại cập nhật theo lô mà đề chỉ nói “theo lô”.

#### Khi nào chọn cách nào? — `L05-4-09`, `L05-4-10`, `L05-5-01`–`L05-5-05`

Trên hai lượt của xe đua, mô hình đếm có tần suất chuyển sai nhiều, nên Monte Carlo lần ghé đầu tiên cho nghiệm gần giá trị thật hơn TD theo lô ở cả hai trạng thái.

Ở ví dụ A–B, nếu từ A luôn đi tới B với thưởng bằng không và quá trình có tính Markov, TD có thể tận dụng cả tám lần quan sát ở B để đánh giá A. Monte Carlo chỉ có một lượt bắt đầu ở A. Em hiểu vì sao có thể kỳ vọng TD có sai số nhỏ hơn trong trường hợp này.

Em sẽ chọn cách học dựa trên việc lượt có kết thúc hay không, có cần sửa bảng ngay hay không và có phải dùng lại dữ liệu cố định hay không.

Nếu chỉ đọc câu trả lời cuối bài, **điều kiện đầy đủ để tin vào từng bảo đảm không rút ra được từ trang chiếu** (`L05-5-04`). Em phải quay lại các định lý của từng mạch.

### 1.3. Em đọc các công thức chính như thế nào?

#### Giá trị, lợi tức và phương trình Bellman — `L05-1-02`, `L05-2-01`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s],
\qquad
G_t=R_{t+1}+\gamma G_{t+1}.
\]

- \(S_t=s\) cho biết trạng thái mà em đang đánh giá.
- \(R_{t+1}\) là phần thưởng vừa nhận sau khi rời trạng thái đó.
- \(G_{t+1}\) gom các phần thưởng còn lại tính từ bước tiếp theo.
- \(\gamma\) làm giảm ảnh hưởng của phần thưởng ở xa.
- \(G_t\) là kết quả thực tế của phần lượt còn lại, còn \(v_\pi(s)\) là trung bình theo chính sách.

Trên lượt thứ nhất, em đi từ phần thưởng cuối \(-10\) ngược về đầu và lần lượt được \(-10,-3,-1/2,7/4\).

Trong phương trình Bellman, phần tiếp nối được thay bằng giá trị của trạng thái kế tiếp rồi lấy kỳ vọng. Bài trước tính kỳ vọng ấy bằng mô hình. Bài này tìm cách dùng mẫu quan sát được.

#### Mô hình đếm — `L05-1-08`, `L05-4-08`

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

- \(\hat r\) là phần thưởng trung bình theo nơi xuất phát.
- \(\hat p\) cho biết tỉ lệ chuyển tới từng nơi.
- \(\hat p\hat V\) lấy trung bình giá trị của những nơi có thể tới theo tần suất đếm được.
- \(\hat V\) là bảng cần tìm khi coi các tần suất ấy là đúng.

Tại Mát, em dùng thưởng trung bình \(7/4\), xác suất đếm được \(1/4\) về Mát và \(3/4\) sang Nóng, rồi chiết khấu phần tiếp nối một nửa.

#### Kỳ vọng sau lần ghé — `L05-2-03`–`L05-2-05`

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

\(t_k\) là thời điểm ghé trạng thái lần thứ \(k\). \(N_e(s)\) đếm số lần ghé trong một lượt. Điều kiện bên phải dấu gạch đứng giúp em chỉ xét những lượt thực sự có lần ghé đó.

Trong chứng minh, hàm chỉ báo chọn những lịch sử có lần ghé đúng tại thời điểm đang xét. Tính Markov cho phép thay kỳ vọng của phần tương lai bằng giá trị tại trạng thái hiện tại. Cộng theo thời điểm rồi chia cho xác suất có lần ghé cho kết quả cần chứng minh.

Lần ghé đầu tiên là trường hợp \(k=1\).

#### Quy tắc cập nhật và trung bình mẫu — `L05-2-07`, `L05-2-08`

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

\(V(s)\) là dự báo cũ, \(Y\) là mục tiêu lấy từ dữ liệu. Hiệu trong ngoặc cho biết cần sửa theo hướng nào và xa bao nhiêu. Bước học \(\alpha\) quyết định phần khoảng cách thực sự đi.

Ở Mát, dự báo cũ \(7/4\), mục tiêu \(-1/2\), sai lệch \(-9/4\). Đi nửa khoảng cách đưa em tới \(5/8\).

\[
V_n(s)=V_{n-1}(s)+\frac1n[g_n(s)-V_{n-1}(s)].
\]

Đây là trường hợp riêng của quy tắc trên. \(g_n(s)\) là mẫu mới thứ \(n\) của trạng thái đang xét. Chọn bước học bằng nghịch đảo số mẫu giúp kết quả mới đúng bằng trung bình của tất cả các mẫu đã lấy.

#### Phương sai và hội tụ Monte Carlo — `L05-2-14`–`L05-2-18`

\[
\mathbb E[V_n(s)]=v_\pi(s),\qquad
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}n.
\]

Đẳng thức đầu nói rằng nếu lặp lại việc lấy cùng số mẫu nhiều lần, trung bình của các kết quả ước lượng bằng giá trị cần tìm.

Đẳng thức sau nói phương sai của một mẫu được chia cho số mẫu độc lập. Do đó, độ lệch chuẩn giảm theo căn bậc hai của số mẫu.

Tại Mát, phương sai một mẫu xấp xỉ \(3{,}882\). Muốn độ lệch chuẩn không vượt \(0{,}1\), em cần ít nhất 389 mẫu. Với độ dài trung bình tám bước, chi phí tương ứng khoảng 3.100 bước.

Em biết số \(9688/1649\) là mômen bậc hai lấy từ mô hình thật. Cách tính ra phân số này **không rút ra được từ trang chiếu** (`L05-2-15`).

Với bước học hằng,

\[
V_n=(1-\alpha)^nV_0+
\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i.
\]

Số hạng đầu là ảnh hưởng còn lại của bảng khởi tạo. Mỗi mẫu cũ bị giảm trọng số thêm một lần khi nhận mẫu mới. Với hai mẫu và bước học một nửa, ba trọng số lần lượt là \(1/4,1/4,1/2\), nên kết quả tại Mát là \(3/16\).

#### Mục tiêu, sai số và cập nhật TD — `L05-3-02`–`L05-3-06`

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\delta_t=Y_t-V(S_t).
\]

Thưởng vừa nhận và dự báo tiếp nối đã chiết khấu tạo thành mục tiêu. Lấy mục tiêu trừ dự báo cũ cho sai số TD. Nhân sai số với bước học cho lượng sửa bảng.

Ở chuyển thứ hai của lượt thứ nhất, em lấy thưởng \(1\), cộng một nửa dự báo Mát vừa học là \(1\), được mục tiêu \(3/2\). Dự báo Nóng đang bằng không nên sai số cũng là \(3/2\). Sửa một nửa được \(3/4\).

\[
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Vế trái so dự báo với kết quả của cả phần lượt còn lại. Vế phải cộng các sai số từng chuyển, giảm trọng số của các sai số ở xa.

Nếu giữ nguyên bảng, những dự báo trung gian xuất hiện hai lần với dấu trái nhau nên triệt tiêu. Trên hình, bốn đóng góp cộng thành \(3/4\).

#### Độ chệch, phương sai và hội tụ TD — `L05-3-11`–`L05-3-15`

\[
\mathbb E_\pi[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s).
\]

Đây là hướng sửa trung bình của dự báo. Khi bảng bằng không, hai mục tiêu ở Mát là \(1\) và \(2\), mỗi mục tiêu có xác suất một nửa. Vì vậy đích trung bình là \(3/2\).

Độ chệch so với giá trị thật được tính bằng

\[
\gamma\sum_{s'}P_\pi(s'\mid s)
[V(s')-v_\pi(s')].
\]

Em lấy sai số của từng trạng thái kế tiếp, cân theo xác suất đi tới đó rồi chiết khấu. Trên hình, đích trung bình lớn hơn giá trị thật một lượng \(3/34\).

Công thức phương sai trên `L05-3-12` cho em biết phương sai của lợi tức gồm hai phần. Một phần còn lại khi đã thay tương lai bằng giá trị thật, phần kia do tương lai vẫn còn ngẫu nhiên. Tại Mát, hai phần ấy lần lượt xấp xỉ \(1{,}35\) và \(2{,}53\).

Nếu bảng sai, em có thể nhận ba mục tiêu \(1,2,-8\), dẫn đến phương sai \(16{,}5\), lớn hơn phương sai của lợi tức.

Hai điều kiện bước học

\[
\sum_n\alpha_n(s)=\infty,\qquad
\sum_n\alpha_n(s)^2<\infty
\]

lần lượt yêu cầu tổng khả năng di chuyển của bảng đủ lớn và ảnh hưởng tích lũy của nhiễu được kiểm soát. Bước giảm theo số lần cập nhật thỏa cả hai, bước hằng vi phạm điều kiện thứ hai.

#### Gia số và hai loại nghiệm theo lô — `L05-4-03`–`L05-4-11`

\[
V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s),\qquad
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)].
\]

\(k\) đếm lượt quét, \(i\) đếm mẫu. Em gom những mẫu có cùng trạng thái xuất phát, lấy từng mục tiêu trừ cùng một dự báo rồi cộng lại. Bước học nhân với tổng này cho lượng sửa ô.

Từ bảng bằng không, bốn chuyển bắt đầu ở Mát đóng góp \(2,2,1,2\). Tổng bằng \(7\), bước học \(1/8\) đưa dự báo lên \(7/8\).

Với Monte Carlo,

\[
V_{k+1}(s)-\bar g(s)
=[1-\alpha n(s)][V_k(s)-\bar g(s)].
\]

Em hiểu \(\bar g(s)\) là trung bình các lợi tức được chọn. Mỗi lượt quét chỉ giữ lại một phần khoảng cách tới trung bình ấy. Trong ví dụ, khoảng cách còn ba phần tư.

Tại lần xuất hiện đầu của công thức, **ý nghĩa chính xác của \(n(s)\) theo loại mục tiêu không rút ra được từ trang chiếu** (`L05-4-07`). Trang kế tiếp mới gọi nó là số mẫu rời trạng thái, trong khi Monte Carlo và TD đếm các mẫu khác nhau.

Với TD,

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)].
\]

Em gom các phần thưởng và các dự báo tiếp nối theo tần suất đã đếm. Khi tổng sai lệch bằng không ở mọi trạng thái có mẫu, dự báo thỏa phương trình của mô hình đếm.

Công thức tại `L05-4-11` cho thấy một lượt quét TD trộn dự báo cũ với kết quả đánh giá theo mô hình đếm. Số mẫu càng lớn thì cùng một bước học càng gây ra thay đổi lớn.

Em xem được phép thay số cho \(13/16\), nhưng **vì sao phải lấy giá trị lớn nhất của hai hệ số đó để bảo đảm co cho cả bảng không rút ra được từ trang chiếu** (`L05-4-11`).

---

## 2. Nhận xét chung sau chỉnh sửa

**Nên giữ nguyên thứ tự năm mạch và cấu trúc một bài toán, một thuật toán chính, hai cải tiến.** Bản hiện tại đã giải quyết phần lớn những vấn đề trực quan quan trọng của vòng trước.

Ba cải thiện đáng giá nhất là:

- `L05-2-04`, `L05-2-06`, `L05-2-07` nối được tính Markov, cách chọn mẫu và phép sửa bảng bằng ba hình có nhiệm vụ khác nhau.
- `L05-3-02`, `L05-3-08`, `L05-3-11` giúp sinh viên theo dõi được cả một cập nhật cụ thể lẫn hướng sửa trung bình của TD.
- `L05-4-03`, `L05-4-06`, `L05-4-08` phân biệt được mục tiêu với sai lệch, đồng thời giải thích vì sao TD theo lô trở về đúng nghiệm của mô hình đếm ở đầu bài.

**Kết quả đáng nhớ nhất của bài là sự trở lại của mô hình đếm.** Tác tử có thể học trực tiếp từ từng chuyển, nhưng khi quét lại tập chuyển cố định với mục tiêu TD, điểm bất động lại là giá trị của mô hình dựng từ chính những chuyển ấy. Cấu trúc này tạo được một câu chuyện toán học có mở đầu và kết thúc rõ ràng.

Tôi đã tính lại các lợi tức, hai thứ tự chạy TD, hai lượt quét đầu của hai loại mục tiêu, lượt quét thứ 50 với bước học lớn, ba nghiệm trên hai lượt và hai nghiệm của bài tổng hợp ba lượt. **Các kết quả số chính đều đúng.**

Ba việc cần ưu tiên trước khi dựng trang là:

1. Sửa câu hỏi `L05-4-12` vì hiện có hai cách hiểu dẫn tới hai đáp án khác nhau.
2. Khôi phục điều kiện của các bảo đảm ở `L05-5-02`–`L05-5-04`.
3. Làm rõ sự khác nhau giữa số lượt, số mẫu của một trạng thái, số chuyển và số lượt quét.

Tất cả các sửa đổi đề nghị dưới đây đều thực hiện được trong 72 trang hiện có.

## 3. Đối chiếu với nhận xét lần trước

Tôi đối chiếu theo nội dung của trang, có tính đến việc đánh lại mã mạch 2 sau khi gộp trang định nghĩa và tách trang đánh giá.

### 3.1. Những đề xuất đã thực hiện tốt

- **Hình trọng số — `L05-2-17`, H2.** Đã sửa đúng ba thành phần khởi tạo, mẫu thứ nhất và mẫu thứ hai. Thanh trọng số, công thức tổng quát và dòng thay số hiện khớp nhau.
- **Lý do chuyển sang Monte Carlo — `L05-2-01`.** Câu nối đã nói rõ mỗi lượt cung cấp sẵn lợi tức để ước lượng trực tiếp. Đây là lý do có giá trị tổng quát.
- **Giả thiết — `L05-1-02`, `L05-2-14`, `L05-2-16`, `L05-3-13`, `L05-4-08`.** Đã bổ sung động lực không đổi, các lượt cùng phân phối, điều kiện bổ sung của mọi lần ghé, cập nhật vô hạn lần với xác suất một và điều kiện mỗi trạng thái có mẫu.
- **Cập nhật TD đầu tiên — `L05-3-02`, H13.** Đã có bảng đầu, phần thưởng, bước học, hệ số chiết khấu và trục số. Sinh viên có thể phân biệt hai số \(1/2\) giữ hai vai trò khác nhau.
- **Tách phương sai — `L05-3-12`, H17.** Hình thanh phân đoạn mới giải thích trực tiếp số hạng bị trừ trong công thức. Đây là thay đổi rất tốt.
- **Điều kiện Robbins–Monro — `L05-3-13`, `L05-3-14`.** Đã nối hai điều kiện với hai lịch bước học trong thuật toán.
- **So sánh hai cấu hình — `L05-3-09`.** Hai hàng sai số ghi rõ bước hằng của TD và bước giảm dần của Monte Carlo.
- **Mục tiêu và sai lệch theo lô — `L05-4-02`, `L05-4-03`, `L05-4-06`, H21.** Đã sửa đúng lỗi của vòng trước. Mục tiêu Monte Carlo không đọc bảng, còn phép trừ dự báo vẫn đọc bảng đầu lượt quét.
- **Nghiệm theo lô — `L05-4-07`, `L05-4-08`, `L05-4-11`.** Đã bổ sung phép gom mẫu, truy hồi khoảng cách, điều kiện có mẫu, dạng trộn và phép tính hệ số co.
- **Ví dụ A–B — `L05-4-10`, H23.** Đã có giả thiết Markov, thưởng bằng không, giới hạn độ dài lượt và kết luận về sai số kỳ vọng. Cách phát biểu hiện phù hợp với Ví dụ 05.16.
- **Bài tổng hợp — `L05-4-13`–`L05-4-15`.** Đã khôi phục yêu cầu giải thích độ lệch. Số \(1{,}31\) ở Nóng đúng khi làm tròn trực tiếp từ phân số chính xác.
- **Bảng phương pháp — `L05-5-03`.** Đã phục hồi cột bảo đảm và tách công thức một sai lệch khỏi công thức tổng sai lệch.
- **Câu tự kiểm tra — `L05-5-05`.** Đã chuyển câu hỏi về độ chệch sang yêu cầu một điều kiện đủ.
- **Thời lượng — mục 6.** Đã chuyển một phút sang chạy tay mạch 4 và giữ năm phút cho bài tổng hợp.

### 3.2. Những đề xuất đã thực hiện một phần

- `L05-1-08` đã có hàng Mát thay số và dùng chung hình với `L05-4-08`. Vẫn nên làm rõ đây là một phương pháp có mô hình.
- `L05-2-14` đã có luật mạnh số lớn và ba kết luận được đánh dấu. Quan hệ giữa số lượt tăng và số mẫu tại một trạng thái tăng vẫn còn thiếu.
- `L05-2-19` đã xác định rõ trạng thái Mát và bảng đầu, nhưng lời giải cho lựa chọn C vẫn chưa giải thích đủ.
- `L05-4-04` đã giải nghĩa ngưỡng và ngân sách quét. Chữ ký hàm con vẫn có thể làm sinh viên nghĩ mẫu TD phải kèm lợi tức.
- `L05-4-09` đã có hàng giá trị thật và phép kiểm phương trình. Quan hệ giữa hai loại nghiệm và ba hàng nghiệm chưa được giải thích bằng lời.
- `L05-4-12` đã có hình dao động, nhưng đề thiếu loại mục tiêu.
- `L05-5-02`–`L05-5-04` đã cải thiện cấu trúc bảng và câu trả lời. Các giả thiết quyết định vẫn bị mất khi rút gọn.
- `storyboard-chung.md`, mục 1.5, 1.7, 1.8 và 2 đã được đồng bộ một phần. Một số mô tả vẫn khác nội dung thực sự sẽ lên trang.

### 3.3. Những đề xuất cũ không tiếp tục tính điểm trừ

Tôi giữ nguyên các quyết định đã chốt về vị trí `L05-3-06`, nhãn mạch trên sơ đồ neo, nguồn ứng dụng ở tài liệu tham khảo, hàng bước học hằng, việc gộp trang tổng kết và việc dùng bài tổng hợp làm bài tập cuối mạch 4.

Không yêu cầu thêm hình dùng các số chưa có trong ghi chú, thêm trang trình bày Lunar Lander hay đưa câu trả lời lên `L05-1-10`.

## 4. Câu hỏi, đầu ra và liên kết từng mạch

### 4.1. Mạch 1 — Từ biết mô hình đến chỉ có dữ liệu

**Câu hỏi dẫn dắt.** Khi không còn hàm động lực, có thể đánh giá chính sách bằng những dữ liệu nào?

**Đầu ra.** Sinh viên biết bài toán cần giải, dữ liệu được phép sử dụng, giá trị thật dùng làm chuẩn đối chiếu, hai lượt xe đua và sai số của một cách giải ban đầu.

Trình tự `L05-1-05` → `L05-1-06` → `L05-1-07` → `L05-1-08` → `L05-1-09` → `L05-1-10` rất hợp lý. Việc đặt câu hỏi trung tâm sau khi đã nhìn thấy một kết quả sai đáng kể tạo được nhu cầu học phương pháp mới.

H26 ở `L05-1-06` đặc biệt hữu ích vì phân biệt xác suất lựa chọn hành động với xác suất chuyển của môi trường.

#### Điểm trừ — Ý đồ của mạch, Mạch dẫn dắt (`L05-1-08`, `L05-2-01`)

Sinh viên có thể hiểu cách đếm tần suất cũng là dự đoán phi mô hình vì đầu vào của nó chỉ gồm các lượt.

Theo ghi chú §1.2, đây là cách có mô hình vì tác tử dựng lại mô hình trước khi tính giá trị.

Nên đổi tiêu đề `L05-1-08` thành:

> Mốc có mô hình: đếm tần suất rồi giải hệ

Tiêu đề này giúp sinh viên nhận ra ngay vai trò của trang mà không tăng số âm tiết phần thân.

Câu cuối hiện viết “kéo nghiệm Mát xuống \(2{,}18\)” cũng dễ bị đọc thành giá trị sau cùng bằng \(2{,}18\). Nên thay bằng:

> Mô hình đánh giá Mát thấp hơn giá trị đúng \(2{,}18\).

Giữ nguyên câu nối mới ở `L05-2-01`.

#### Điểm trừ — Trực quan hóa, Liên kết ví dụ–toán (`L05-1-08`, `L05-4-08`)

Hình đếm đã có đủ dữ liệu theo mô tả, nhưng bốn chuyển ở Mát cần được đọc thành một phép tính có cấu trúc.

Nên dùng hai hàng cố định trong cả hai lần xuất hiện của hình.

- Hàng Mát gồm các thưởng \(2,2,1,2\), một ngoặc gom tới \(7/4\), rồi hai ô tần suất \(1/4,3/4\).
- Hàng Nóng gồm \(1,-10,-10\), một ngoặc gom tới \(-19/3\), rồi hai ô tần suất \(1/3,2/3\).
- Ở `L05-4-08`, làm nổi hàng Mát khi hiện dòng gia số tương ứng.

Không cần thêm phương trình. Hình chỉ cần cho thấy nguồn gốc của các hệ số đã có.

**Liên kết sang mạch 2:** tốt. Phép đếm cho thấy vấn đề của dữ liệu ít, còn lợi tức của từng lượt mở ra một cách ước lượng khác.

### 4.2. Mạch 2 — Từ lợi tức quan sát được đến Monte Carlo

**Câu hỏi dẫn dắt.** Khi một trạng thái được ghé nhiều lần, lấy mẫu nào để ước lượng giá trị, cập nhật thế nào và cần bao nhiêu dữ liệu?

**Đầu ra.** Sinh viên tự chạy được Monte Carlo lần ghé đầu, thu được bảng \((5/8;-21/4)\), giải thích tính không chệch, phương sai, điều kiện hội tụ và chi phí chờ hết lượt.

Mạch này được cải thiện rõ nhất ở nửa đầu. Chuỗi H9 → H1 → H10 lần lượt trả lời ba câu khác nhau.

- Vì sao lợi tức sau lần ghé có kỳ vọng đúng?
- Mẫu nào được đưa vào trung bình?
- Giá trị của bảng thay đổi thế nào khi nhận mẫu mới?

Việc gộp định nghĩa với ví dụ và phi ví dụ ở `L05-2-02`, rồi dùng trang giải phóng được để tách `L05-2-16` và `L05-2-17`, là một quyết định hợp lý.

#### Điểm trừ — Mạch dẫn dắt, Hiểu trực quan thuật toán (`L05-2-06`–`L05-2-09`)

`L05-2-07` vẫn đưa mục tiêu, sai lệch, bước học và quy tắc cập nhật vào cùng một lần giới thiệu. H10 giúp giảm khó khăn đáng kể, nhưng sinh viên phải học nhiều tên mới trước khi được xem định nghĩa riêng của mục tiêu Monte Carlo.

Nên phân phối lại việc gọi tên trên những hình đã có.

- Ở H1, `L05-2-06`, đổi nhãn “mẫu \(7/4\)” và “mẫu \(-1/2\)” thành “mục tiêu \(7/4\)” và “mục tiêu \(-1/2\)”.
- Ở H10, `L05-2-07`, giữ mũi tên sai lệch và mũi tên bước học. Phần mới cần chú ý là khoảng cách thực sự được đi.
- Ở `L05-2-09`, tiếp tục dùng cặp lợi tức đầy đủ và phần thưởng đầu tiên để kiểm tra thuộc tính của mục tiêu Monte Carlo.

Như vậy, đến công thức tổng quát, sinh viên đã nhìn thấy đối tượng được ký hiệu bằng \(Y\).

#### Điểm trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh (`L05-2-14`, `L05-2-15`, `L05-2-19`)

Định lý 05.12 trong ghi chú có hai lần áp dụng luật mạnh số lớn. Một lần cho số lượt có ghé trạng thái, một lần cho trung bình các mẫu lấy được.

Mặt trang mới chỉ nói “Các mẫu độc lập; luật mạnh số lớn cho (3)”.

Điều sinh viên cần hiểu là có nhiều lượt chưa chắc đã có nhiều mẫu tại mọi trạng thái.

Nên thay dòng kết của `L05-2-14` bằng một câu ngắn:

> Xác suất ghé dương cho vô hạn mẫu. Luật mạnh số lớn cho hội tụ.

Rút phần nhãn lặp quanh ba kết luận để giữ trần 50.

Ở `L05-2-15`, nên đổi câu mở đầu thành:

> Mọi lượt bắt đầu ở Mát. Phương sai lấy từ mô hình thật.

Công thức ngay dưới đã thể hiện mômen bậc hai. Việc nhắc mọi lượt bắt đầu ở Mát có ích hơn cho lập luận từ 389 mẫu sang 389 lượt.

Có thể dùng tiêu đề để giữ nguồn của phân số:

> Phương sai và số lượt trên xe đua — Ví dụ 05.7

Không cần đưa hệ mômen bậc hai đầy đủ lên trang.

#### Điểm trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh (`L05-2-16`, `L05-2-19`)

Lời giải hiện tại cho phương án C là:

> C chia cho số mẫu ngẫu nhiên.

Một tỉ số có mẫu số ngẫu nhiên vẫn có thể không chệch. Câu này chưa đủ để sinh viên giải thích kết luận.

Mặt khác, ghi chú Nhận xét 05.14 chứng minh rằng ước lượng mọi lần ghé **có thể chệch** ở số lượt hữu hạn bằng một quá trình khác. Chứng minh đó không trực tiếp tính độ chệch trên xe đua.

Nên đặt câu hỏi theo phạm vi bảo đảm:

> Tại Mát, cấu hình nào được bảo đảm không chệch sau mỗi lượt từ bảng 0?

Lời giải có thể viết:

> A. Với C, lượt ghé nhiều lần được tính trọng số lớn hơn.

Giữ dòng tính bác bỏ B. Rút chữ trong các phương án bằng cách dùng cùng một khuôn tên đã học ở `L05-2-03`.

#### Điểm trừ — Liên kết ví dụ–toán (`L05-2-17`)

H2 đã đúng. Phần còn thiếu là liên hệ giữa bước học hằng và phương sai giới hạn \(1{,}29\).

Nên dùng công thức hiển thị thứ hai theo dạng hai dòng, giữ nguyên phép tính giá trị hiện tại và bổ sung kết quả có sẵn trong Nhận xét 05.14:

\[
\begin{aligned}
V_2&=\tfrac14\cdot0+\tfrac14\cdot\tfrac74
      +\tfrac12\cdot(-\tfrac12)=\tfrac3{16},\\
\lim_n\operatorname{Var}(V_n)
&=\frac{0{,}5\cdot3{,}882}{1{,}5}\approx1{,}29.
\end{aligned}
\]

Nếu xét thấy trang đã quá nhiều nội dung toán, có thể bỏ con số \(1{,}29\) và giữ kết luận định tính về phương sai giới hạn dương. Ý chính của trang vẫn được bảo toàn.

**Liên kết sang mạch 3:** rất tốt. `L05-2-18` biến chi phí thống kê thành chi phí tương tác, còn `L05-3-01` cho thấy một trường hợp Monte Carlo hoàn toàn không cập nhật được.

### 4.3. Mạch 3 — Từ chờ hết lượt đến học sau mỗi chuyển

**Câu hỏi dẫn dắt.** Có thể cập nhật ngay khi quan sát được một chuyển không, và phải đánh đổi điều gì khi sử dụng dự báo đang học?

**Đầu ra.** Sinh viên nhận ra mục tiêu TD, tự chạy hai lượt, xử lý tự chuyển và điểm cắt, giải thích độ chệch, phương sai mục tiêu lý tưởng và điều kiện hội tụ của TD dạng bảng.

Cách đi từ hình thời điểm cập nhật tới hình một chuyển rồi tới công thức TD rất tốt. Hai trang chạy tay cũng cho thấy được cơ chế truyền thông tin giữa các ô.

#### Điểm trừ — Mạch dẫn dắt, Liên kết ví dụ–toán (`L05-3-01`, `L05-3-02`)

Ở `L05-3-01`, sinh viên vừa chuyển sang chính sách \(\pi_1\), dưới đó xe không bao giờ vào Quá nhiệt. Sang `L05-3-02`, bài quay lại lượt thứ nhất của chính sách chọn đều.

Hai chuyển đầu của lượt thứ nhất đều phù hợp với cả hai chính sách, nên sinh viên khó nhận ra thời điểm đổi lại chính sách.

Nên đổi tiêu đề `L05-3-02` thành:

> Ý tưởng: cập nhật ngay trên lượt 1 của chính sách chọn đều

Phần hình H13 đã diễn tả đủ việc dùng giá trị kế tiếp. Tiêu đề có thể đảm nhiệm việc nhắc lại bối cảnh.

Đây cũng là cách giữ rõ nguyên tắc một ví dụ chung với một cách tham số hóa chính. Chính sách \(\pi_1\) chỉ đóng vai trò phản chứng cho khả năng cập nhật của Monte Carlo.

#### Điểm trừ — Mạch dẫn dắt (`L05-3-06`, `L05-3-07`)

H14 đã cho thấy các cặp giá trị triệt tiêu. Điều kiện bảng cố định hiện có ở cả tiêu đề lẫn mệnh đề.

Tuy nhiên, ngay sau đó thuật toán đổi sang chế độ ghi bảng sau từng chuyển. Câu mở đầu `L05-3-07` vẫn dành một phần dung lượng cho việc giải nghĩa dòng tô.

Nên thay bằng:

> TD(0) ghi sau mỗi chuyển. Chuyển tiếp theo đọc bảng vừa sửa.

Quy ước dòng tô có thể giữ bằng chú thích ngay trong listing.

Không cần chuyển vị trí `L05-3-06`.

#### Điểm trừ — Cân bằng trực giác–chứng minh (`L05-3-11`–`L05-3-13`)

H16 và H17 đã giải quyết phần lớn vấn đề của vòng trước. Còn một liên hệ quan trọng giữa hai kết quả.

Tại `L05-3-11`, đích trung bình của TD phụ thuộc bảng đang học. Tại `L05-3-12`, kết quả phương sai lại áp dụng cho bảng đúng.

Nên thay câu nối `L05-3-12` bằng phát biểu gần với ý tưởng chứng minh Định lý 05.21 hơn:

> Biết chuyển đầu tiên, kỳ vọng của lợi tức là mục tiêu một bước lý tưởng.

Câu này giúp sinh viên hiểu tại sao phần phương sai của tương lai bị loại đi. Giữ nguyên hình hai thanh phân đoạn và kết luận giới hạn của bảo đảm.

Ở `L05-3-13`, có thể đặt tên cho hai điều kiện ngay tại tiêu đề:

> Hội tụ: TD(0) dạng bảng với bước học Robbins–Monro

Tên này đã xuất hiện ở khóa mạch `L05-3-00`, nhưng trên mặt trang định lý chưa được gắn trực tiếp với hai tổng.

#### Điểm trừ — Hiểu trực quan thuật toán (`L05-3-04`, `L05-3-05`, `L05-3-14`)

`L05-3-04` và `L05-3-05` phân biệt chính xác trường hợp TD không bootstrap. Đến bảng so sánh `L05-3-14`, ô mục tiêu TD lại ghi đơn giản “bootstrap”.

Để tránh xóa mất phân biệt vừa học, nên thay bằng “có thể bootstrap” hoặc bỏ chữ “bootstrap” khỏi ô này và để công thức tự diễn tả mục tiêu.

Có thể rút “Chi phí mỗi cập nhật” thành “Mỗi cập nhật” để bù mật độ.

**Liên kết sang mạch 4:** rất tốt. H19 cho một phép so sánh có kiểm soát với cùng bước học, cùng bảng đầu, cùng bảy chuyển. Độ lệch \(1{,}36\) có nguyên nhân rõ ràng và dẫn trực tiếp tới cách giữ bảng cố định.

### 4.4. Mạch 4 — Từ dữ liệu cố định đến hai loại nghiệm

**Câu hỏi dẫn dắt.** Nếu chỉ có một tập lượt đã ghi, làm thế nào để dùng lại chúng mà kết quả không phụ thuộc thứ tự, và quét mãi sẽ đưa bảng tới đâu?

**Đầu ra.** Sinh viên hiểu cơ chế cộng dồn, hai loại mục tiêu, hai loại điểm bất động, vai trò của số mẫu trong điều kiện bước học và giới hạn của mỗi nghiệm.

Đây là mạch có đóng góp lớn nhất cho việc khép lại câu hỏi của cả bài.

#### Điểm trừ ưu tiên cao — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L05-4-12`, `storyboard-chung.md` mục 1.9)

Câu hỏi hiện tại:

> Trên hai lượt, từ bảng 0, với \(\alpha=\tfrac12\), giá trị Mát theo lô làm gì?

Có hai đáp án tùy theo mục tiêu.

- Với Monte Carlo lần ghé đầu, \(n(\mathrm M)=2\), nên \(\alpha n(\mathrm M)=1\). Ngay lượt quét đầu tiên, giá trị Mát bằng \(5/8\) và giữ nguyên sau đó. **Đáp án C đúng.**
- Với TD, \(n(\mathrm M)=4\). Giá trị Mát lần lượt là \(0,\ 3{,}5,\ -6{,}25\), sau 50 lượt quét xấp xỉ \(-188{,}4\). **Đáp án D đúng.**

Điều này mâu thuẫn trực tiếp với cam kết mỗi câu hỏi có đúng một đáp án ở mục 1.9.

Nên sửa cả mặt trang và bảng câu hỏi chung thành:

> Với TD theo lô trên hai lượt, từ bảng 0 và \(\alpha=\tfrac12\), giá trị Mát biến đổi thế nào?

Rút phương án D thành “đổi phía, biên độ tăng” nếu cần giữ trần 40.

Giữ nguyên H24. Khi hiện lời giải, nên làm nổi sự khác nhau giữa hai dòng điều kiện của trang trước. Không suy ra phân kỳ chỉ từ việc vi phạm một điều kiện đủ.

#### Điểm trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L05-4-04`–`L05-4-06`)

Phần chữ đã phân biệt mẫu chuyển của TD và lợi tức của Monte Carlo. Tuy vậy, hàm con vẫn có chữ ký:

```text
CỘNG-GIA-SỐ(Δ, (s, r, s′, g))
```

Một sinh viên đang chuẩn bị cài đặt có thể hỏi liệu TD cũng cần tính trước \(g\) hay không.

Nên đổi thành:

```text
CỘNG-GIA-SỐ(Δ, mẫu)
1  nếu dùng TD: đọc (s, r, s′)
2  → Y ← r + γ·V(s′)
3  nếu dùng Monte Carlo: đọc (s, g)
4  → Y ← g
5  Δ(s) ← Δ(s) + [Y − V(s)]
```

Giữ chú thích về trạng thái kết thúc và dòng cộng dồn được tô. Thủ tục này vẫn nằm trong trần số dòng.

Ở `L05-4-05` và `L05-4-06`, có thể đổi tiêu đề thành “Chạy tay hai lượt quét đầu…” để cho biết đây là hai lượt quét minh họa. Thuật toán thực tế còn điều kiện dừng.

#### Điểm trừ — Liên kết ví dụ–toán, Mạch dẫn dắt (`L05-4-05`–`L05-4-08`)

Ký hiệu \(n(s)\) xuất hiện tại `L05-4-07` trước khi được giải nghĩa ở `L05-4-08`. Đặc biệt, số mẫu phụ thuộc vào mục tiêu đang sử dụng.

Nên sửa trực tiếp H6 đang dùng chung cho hai trang chạy tay.

- Lớp TD ghi ngay dưới hai nhóm mẫu \(n(\mathrm M)=4\), \(n(\mathrm N)=3\).
- Lớp Monte Carlo ghi \(n(\mathrm M)=2\), \(n(\mathrm N)=2\).
- Hai lớp giữ nguyên vị trí hộp bảng đầu lượt quét và hai ô tổng sai lệch.

Khi sang `L05-4-07`, sinh viên sẽ nhận ra ngay ý nghĩa của phép nhân với số mẫu. Đồng thời họ hiểu vì sao cùng bước học \(1/8\) làm hai phương pháp tiến về đích với tốc độ khác nhau.

#### Điểm trừ — Ý đồ của mạch, Trực quan hóa (`L05-4-06`, `L05-4-07`, `L05-4-09`)

Đây là cơ hội kể chuyện còn chưa được khai thác hết.

Sau hai lượt quét, tại Mát:

- TD đạt khoảng \(0{,}92\).
- Monte Carlo đạt khoảng \(0{,}27\).
- Giá trị thật khoảng \(1{,}41\).

Tại thời điểm này, TD gần giá trị thật hơn. Nhưng sau khi hội tụ, TD đi tới \(-0{,}769\), còn Monte Carlo lần ghé đầu đi tới \(0{,}625\). Thứ tự gần đúng đảo lại.

Sinh viên rất dễ nghĩ rằng quét thêm sẽ làm kết quả gần giá trị thật hơn. Chính ví dụ của bài cho một phản chứng trực quan mạnh.

**Đề xuất hình tại `L05-4-09`.** Giữ bảng hiện tại, thay câu nối và phần nhắc lại ba nghiệm bằng một trục số nhỏ dành cho Mát nếu bố cục cho phép.

- Vạch đứng giá trị thật \(1{,}412\).
- Hàng Monte Carlo có hai điểm \(0{,}27\) và \(0{,}625\), nối bằng mũi tên.
- Hàng TD có hai điểm \(0{,}92\) và \(-0{,}769\), nối bằng mũi tên.
- Chú giải chung “sau hai lượt quét” và “khi hội tụ”.

Nếu không đủ chiều cao cho hình, chỉ cần thay câu nối bằng:

> Hai quy tắc lấy mẫu Monte Carlo và mục tiêu TD cho ba nghiệm.

Sau đó thay câu mô tả kết quả ở `L05-4-06` bằng:

> Sau hai lượt quét, TD gần giá trị thật ở Mát hơn.

Các con số \(0{,}92\) và \(0{,}27\) có thể giữ ngay trong hai ô kết quả của bảng.

Đây là điểm nên nhấn mạnh nhất khi giảng mạch 4. **Hội tụ về nghiệm của dữ liệu và tiến gần giá trị thật là hai câu hỏi khác nhau.**

#### Điểm trừ — Cân bằng trực giác–chứng minh (`L05-4-11`)

Dạng trộn mới giải thích tốt vai trò của \(\alpha n(s)\). Tuy nhiên, từ dạng trộn tới phép lấy giá trị lớn nhất cho hệ số co vẫn còn một bước nhảy.

Nên đổi công thức hiển thị thứ hai thành:

\[
\begin{aligned}
c&=\max_s[1-\alpha n(s)(1-\gamma)]\\
&=\max\{1-\tfrac48\cdot\tfrac12,\,
1-\tfrac38\cdot\tfrac12\}=\tfrac{13}{16}.
\end{aligned}
\]

Thay dòng dẫn hiện tại bằng:

> Sai số lớn nhất của bảng giảm theo ô co chậm nhất.

Giữ điều kiện đủ trên từng trạng thái và kết luận về nghiệm mô hình đếm. Không cần thêm chứng minh dài.

#### Điểm trừ — Từ lý thuyết đến thuật toán (`L05-4-04`, `storyboard-chung.md` mục 1.5 và 2)

Kế hoạch chung nói chi phí mỗi lượt quét nằm ở `L05-4-04`. Trong phần “Mặt trang”, nội dung này chưa xuất hiện.

Có thể thay câu dẫn bằng:

> Mỗi lượt quét đọc hết tập mẫu một lần rồi ghi bảng.

Nếu muốn ghi rõ độ phức tạp, đưa chú thích `▷ O(|𝒟|) mỗi lượt quét` vào listing, khớp Thuật toán 05.25.

Không cần bổ sung trang cài đặt riêng cho cải tiến này.

**Liên kết sang mạch 5:** tốt về ý nghĩa. Hai nghiệm phụ thuộc cùng một tập dữ liệu, nhưng sử dụng thông tin theo hai cách khác nhau. Câu “Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu” ở `L05-5-01` là kết luận phù hợp sau bài tổng hợp.

### 4.5. Mạch 5 — Từ kết quả riêng đến điều kiện lựa chọn

**Câu hỏi dẫn dắt.** Với dữ liệu và yêu cầu hiện có, chọn mục tiêu nào, ghi bảng khi nào và có thể kỳ vọng bảo đảm gì?

**Đầu ra.** Sinh viên trả lời được câu hỏi trung tâm, phân biệt các phương pháp bằng mục tiêu và thời điểm cập nhật, biết giới hạn của từng kết quả.

Sơ đồ H25 và bảng `L05-5-03` hiện đã có chức năng khác nhau rõ rệt. Sơ đồ nhắc lại câu chuyện, bảng dùng để tra cứu. Nên giữ cả hai.

#### Điểm trừ ưu tiên cao — Ý đồ của mạch, Cân bằng trực giác–chứng minh (`L05-5-01`, `L05-5-02`, `L05-5-04`)

Đây là đề xuất quan trọng của vòng trước vẫn chưa được thực hiện đầy đủ trên mặt trang.

`L05-5-04` hiện viết:

> Nếu cần cập nhật sau mỗi chuyển, TD(0) hội tụ với bước Robbins–Monro.

Nhu cầu cập nhật sớm là lý do chọn thuật toán. Muốn kết luận hội tụ còn cần mọi trạng thái được cập nhật vô hạn lần với xác suất một. Chính `L05-3-13` đã nêu đúng điều này.

Tương tự, câu trả lời theo lô thiếu điều kiện có mẫu và bước học phù hợp, đồng thời chưa chỉ ra mục tiêu nào dẫn tới nghiệm nào.

Nên phân bổ trách nhiệm giữa ba trang như sau.

**`L05-5-02` — Giữ đủ điều kiện của định lý.**

- Hàng lợi tức sau lần ghé thứ \(k\) dùng “xác suất ghé lần \(k\) dương”.
- Hàng lần ghé đầu dùng “lượt độc lập, cùng phân phối, kết thúc, ghé được”.
- Hàng TD giữ điều kiện mọi trạng thái được cập nhật vô hạn lần.

Có thể rút các ô kết luận lặp lại chữ có sẵn ở tên hàng để bù mật độ.

**`L05-5-03` — Giữ đúng quan hệ giữa mục tiêu và bảo đảm.**

- Hàng Monte Carlo ghi rõ bước \(1/n\) ở ô quy tắc.
- Hàng TD ghi mục tiêu một bước hoặc “thưởng và dự báo kế”.
- Hàng theo lô phân biệt “MC → trung bình mẫu” với “TD → mô hình đếm”.

**`L05-5-04` — Giữ hộp câu hỏi, thay ba dòng trả lời bằng những câu ngắn.**

> - Với lượt độc lập, cùng phân phối và kết thúc, trung bình lợi tức lần ghé đầu không chệch.
> - TD(0) hội tụ với bước Robbins–Monro khi mỗi ô được cập nhật vô hạn lần.
> - Theo lô, bước phù hợp cho trung bình mẫu với Monte Carlo, giá trị mô hình đếm với TD.

Các giả thiết chung và điều kiện có mẫu đặt ở hai trang ngay trước. Cần đo lại phần chữ khi dựng, nhất là khi giữ nguyên toàn bộ hộp câu hỏi.

#### Điểm trừ — Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán (`L05-5-03`)

Công thức tổng sai lệch hiện viết:

\[
\Delta(s)=\sum[Y_i-V(s)].
\]

Chỉ số tổng cần giữ đúng đối tượng được gom. Nếu đọc trang này độc lập, sinh viên có thể cộng cả những mẫu thuộc trạng thái khác.

Nên khôi phục công thức ở `L05-4-03`:

\[
\Delta(s)=\sum_{i:s_i=s}[Y_i-V(s)].
\]

Phép sửa này nằm trong công thức hiển thị hiện có và không làm tăng mật độ phần chữ.

Cụm “ghi một lần” ở hàng theo lô nên đổi thành “ghi cuối lượt quét”. Cách viết hiện tại có thể khiến sinh viên nghĩ bảng chỉ được ghi một lần trong toàn bộ thuật toán.

#### Câu hỏi tự kiểm tra — `L05-5-05`

Trang này đạt tốt mục tiêu tổng kết.

- Câu thứ nhất kiểm tra lý do Markov.
- Câu thứ hai kiểm tra điều kiện đủ để mục tiêu TD không chệch.
- Câu thứ ba buộc sinh viên chuyển kiến thức sang tình huống mọi lượt đều bị cắt.

Không cần thêm câu hỏi.

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Tôi kiểm theo một bài toán dự đoán phi mô hình. Monte Carlo lần ghé đầu đi vòng đầy đủ, TD(0) và cập nhật theo lô đi vòng rút gọn.

### Bước 1. Bài toán — Đạt

`L05-1-02`, `L05-1-05` nêu đúng giới hạn của Bài 04, chính sách cố định, dữ liệu đã quan sát, việc thiếu hàm động lực và bảng giá trị cần tìm.

### Bước 2. Ví dụ — Đạt

`L05-1-06`–`L05-1-08` dùng xe đua, chính sách chọn đều, \(\gamma=1/2\), hai lượt thống nhất.

Giá trị thật được ghi rõ chỉ dùng để so sánh. Mốc mô hình đếm nằm trong cùng ví dụ.

### Bước 3. Ứng dụng thực tế có nguồn — Đạt

`L05-1-09`, `L05-5-07` và ghi chú §1.3 có nguồn cho AlphaGo và TD-Gammon.

H7 đã phân biệt được mục tiêu cuối ván, mục tiêu đọc dự báo kế tiếp và hạn chế Markov của Lunar Lander. Không cần ghi thêm nguồn ngay dưới hình.

### Bước 4. Tính chất của bài toán — Đạt tốt

`L05-2-01`–`L05-2-05` đi từ kỳ vọng ở một thời điểm cố định đến lần ghé ngẫu nhiên, quy tắc chọn mẫu, mệnh đề và ý tưởng chứng minh.

Đây là phần lý thuyết thực sự dẫn tới thuật toán chính.

### Bước 5. Ý tưởng kèm một cập nhật tính tay — Đạt

- Monte Carlo tại `L05-2-06`, `L05-2-07` cho thấy hai mẫu, trung bình và một phép sửa bảng.
- TD tại `L05-3-02` có đủ bảng đầu, phần thưởng, chiết khấu và bước học.
- Theo lô tại `L05-4-02`, `L05-4-03` có bốn đóng góp, tổng sai lệch và giá trị mới.

Điểm trừ của **Mạch dẫn dắt** ở `L05-2-07` là nhiều thành phần được gọi tên cùng lúc. Cách phân bố lại nhãn đã nêu ở mục 4.2.

### Bước 6. Listing và chạy tay hiện dần — Đạt

Ba cặp trang đều đúng thứ tự bắt buộc.

- `L05-2-10` → `L05-2-11`, `L05-2-12`.
- `L05-3-07` → `L05-3-08`, `L05-3-09`.
- `L05-4-04` → `L05-4-05`, `L05-4-06`.

Listing có thủ tục con đặt tên, các dòng thay đổi được tô, chạy tay có hàng hiện dần và ô đọc, ô ghi phân biệt được.

Không có trang lý thuyết chen giữa listing và chạy tay.

### Bước 7. Cài đặt — Đạt

`L05-2-13` nêu đúng hai chiều duyệt, xử lý lượt bị cắt và việc giữ hay xóa dữ liệu.

`L05-3-10` có ba trường hợp cài đặt thiết yếu.

Cập nhật theo lô được phép đi vòng rút gọn. Không trừ điểm vì thiếu một trang cài đặt riêng.

### Bước 8. Đánh giá — Đạt phần lớn

- `L05-2-14`–`L05-2-18` có tính không chệch, hội tụ, phương sai, số mẫu, bước học và chi phí.
- `L05-3-11`–`L05-3-14` có độ chệch, phương sai, điều kiện hội tụ và so sánh chi phí.
- `L05-4-07`–`L05-4-11` có điểm bất động, điều kiện bước học và so sánh nghiệm.

Các mắt xích chứng minh còn thiếu đã nêu ở `L05-2-14` và `L05-4-11`.

### Bước 9. Cải tiến — Đạt về cấu trúc

TD mở bằng giới hạn chờ hết lượt, có trường hợp không cập nhật lần nào tại `L05-3-01`.

Cập nhật theo lô mở bằng độ lệch \(1{,}36\) khi đổi thứ tự ở `L05-4-01`.

Cả hai đều có ý tưởng, dòng thay đổi, chạy tay và đánh giá.

**Điểm trừ — Mạch dẫn dắt (`storyboard-chung.md` mục 1.5).** Bảng ánh xạ hiện xếp hàng bước 9 giữa bước 4 và bước 5, nên người đọc phải tự tái dựng trình tự.

Nên trình bày theo thứ tự thực hiện của toàn bài:

1. Mạch mở đầu thực hiện các bước 1–3.
2. Monte Carlo thực hiện các bước 4–8.
3. Bước 9 mở hai vòng cải tiến, mỗi vòng quay lại ý tưởng rồi tới kết quả.
4. Bước 10 thể hiện bằng các câu hỏi và bài tập cuối từng mạch.

Đây là lỗi trình bày của kế hoạch chung. Danh sách trang thực tế đã đúng thứ tự.

### Bước 10. Câu hỏi và bài tập — Đạt về vị trí

- Mạch 1 có câu hỏi đếm ở `L05-1-07`, lời giải ở `L05-1-08`.
- Mạch 2 có `L05-2-19`, `L05-2-20`.
- Mạch 3 có `L05-3-15`, `L05-3-16`.
- Mạch 4 có `L05-4-12`, `L05-4-13`–`L05-4-15`.
- Mạch Tổng kết có câu tự kiểm tra ở `L05-5-05`.

Hai trang lời giải tổng hợp nằm đúng cuối mạch nội dung cuối. Hai bài tập riêng của Monte Carlo và TD không có lời giải trên mặt trang.

Câu hỏi `L05-4-12` cần sửa nội dung như đã phân tích. Không cần thay đổi vị trí hay số trang.

## 6. Kiểm khung khái niệm, giả thiết và ranh giới kiến thức

### 6.1. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

**Lần ghé đầu tiên — `L05-2-02`–`L05-2-06`.** Thực hiện tốt. Mát tại thời điểm 2 của lượt 1 vẫn là một lần ghé hợp lệ, chỉ vi phạm thuộc tính sớm nhất. H9 giải thích tính chất. H7 cung cấp liên hệ về việc lấy mẫu từ các ván độc lập. Cần tiếp tục tránh đồng nhất cách AlphaGo chọn thế cờ với quy tắc lần ghé đầu.

**Mục tiêu Monte Carlo — `L05-2-07`, `L05-2-09`.** Phi ví dụ lấy riêng thưởng đầu tiên trên lượt 1 vi phạm đúng thuộc tính gom đủ phần thưởng tới cuối lượt. Phạm vi hiện đã rõ.

**Bước học — `L05-2-07`, `L05-2-08`, `L05-2-17`.** Quan hệ tổng quát–riêng đạt yêu cầu. Bước học bằng 2 vi phạm miền vừa định nghĩa. H2 đã có trọng số đúng.

**Sai số TD và bootstrap — `L05-3-03`–`L05-3-06`.** Thực hiện tốt. Cặp chuyển vào Mát và vào Quá nhiệt cho thấy một mục tiêu đọc ô đang học, mục tiêu kia đọc giá trị cố định. Liên hệ TD-Gammon phù hợp.

**Cập nhật theo lô — `L05-4-02`–`L05-4-08`.** Đã đưa định nghĩa lên trước phi ví dụ. Việc TD trực tuyến đọc ô vừa sửa thể hiện đúng thuộc tính bị vi phạm.

**Ước lượng tương đương chắc chắn — `L05-4-08`, `L05-4-09`.** Định nghĩa và phi ví dụ tốt. Phép thế \(-9/64\ne5/8\) giúp kiểm tra trực tiếp lý do nghiệm Monte Carlo không thuộc loại nghiệm này.

#### Điểm trừ — Cân bằng trực giác–chứng minh (`L05-2-14`, `L05-2-17`, `L05-2-19`; mục 9)

Khung khái niệm hiện chưa có hàng riêng cho **không chệch và hội tụ hầu chắc chắn**, mặc dù đây là Định nghĩa 05.11 của ghi chú và là một phân biệt quan trọng của bài.

Phản ví dụ “chỉ giữ mẫu đầu tiên” ở vòng trước đã chuyển sang ghi chú diễn giả. Vì vậy sinh viên có ít cơ hội thấy trực tiếp rằng không chệch và hội tụ là hai tính chất khác nhau.

Có thể thay một phần câu giải thích ở `L05-2-17` bằng:

> Chỉ giữ mẫu đầu cho ước lượng không chệch nhưng không hội tụ.

Giữ hình trọng số và kết luận phương sai dương của bước hằng. Đồng thời bổ sung hàng khái niệm này vào mục 9 của storyboard để người dựng theo dõi.

### 6.2. Giả thiết phải giữ đúng

Các giả thiết của Định nghĩa 05.1, Mệnh đề 05.4, Định lý 05.12, 05.13, 05.23 và Mệnh đề 05.27 nhìn chung đã được phản ánh đúng ở các trang nội dung.

Ba phân biệt cần được bảo vệ đến tận tổng kết.

- **Lượt kết thúc tự nhiên và lượt bị cắt — `L05-2-13`, `L05-2-14`, `L05-3-10`.** Bỏ lượt bị cắt có thể gây thiên lệch chọn mẫu. Bảo đảm không chệch của Monte Carlo không tự động chuyển sang tập lượt đã bị chọn theo độ dài.
- **Bảng đúng và bảng đang học — `L05-3-11`, `L05-3-12`, `L05-3-15`.** So sánh phương sai được bảo đảm cho mục tiêu lý tưởng. Bảng sai có thể cho phương sai lớn hơn lợi tức.
- **Hội tụ của thuật toán và độ chính xác thống kê — `L05-4-07`–`L05-4-11`.** Điều kiện bước học bảo đảm tiến về nghiệm của tập dữ liệu. Độ gần của nghiệm đó với \(v_\pi\) còn phụ thuộc dữ liệu.

Các ví dụ có \(\gamma=1\) ở `L05-3-16` và `L05-4-10` đều nêu lượt hữu hạn. Không thấy việc áp dụng nguyên văn bảo đảm co với \(\gamma<1\) cho hai tình huống này.

### 6.3. Ranh giới với Bài 02–04

Đạt. `L05-1-02`, `L05-2-01`, `L05-3-02` và `L05-3-13` sử dụng lại giá trị, Bellman, toán tử đánh giá, tính co và đánh giá lặp để giải thích bài mới.

Không cần thêm trang định nghĩa lại các công cụ này.

#### Điểm trừ — Ý đồ của mạch (`storyboard-chung.md` mục 1.4)

Câu “TD dựa vào tính Markov và chệch khi bảng sai” mạnh hơn kết quả toán học ở `L05-3-11`. Các sai số ở trạng thái kế tiếp có thể triệt tiêu khi lấy trung bình.

Nên đồng bộ với cách viết đã đúng ở khóa mạch `L05-3-00`:

> Mục tiêu TD có thể chệch khi bảng sai.

Tương tự, ở phần “Câu chuyện” đầu mạch 3 của `storyboard-cac-mach.md`, nên giữ đúng chữ “có thể”.

## 7. Kiểm kế hoạch chung, mật độ và khả năng dựng trang

### 7.1. Số trang và thời lượng

Tôi đếm được 72 mã trang khác nhau.

- Mạch 1 có 10 trang, 12 phút.
- Mạch 2 có 21 trang, 34 phút.
- Mạch 3 có 17 trang, 34 phút.
- Mạch 4 có 16 trang, 27 phút.
- Mạch 5 có 8 trang, 13 phút.

Các khoản thời gian chi tiết cộng đúng 120 phút.

Bốn phút cho hai trang chạy tay `L05-4-05`, `L05-4-06` hợp lý hơn ba phút của vòng trước. Nên giữ phân bổ mới.

### 7.2. Mật độ và ký hiệu

Từ bảng số đo ở mục 4 của `storyboard-cac-mach.md`, tôi tính lại được 67 trang có số đếm và trung vị bằng 35. Có **35 trang** ở mức không quá 35, trong khi phần diễn giải của bảng ghi 34.

Không có trang vượt trần âm tiết theo chính bảng số đo này. Bốn trang sử dụng ngoại lệ 50 đều thuộc loại trang hợp lệ.

Ba listing có số dòng phù hợp với giới hạn hai cột. Listing Monte Carlo có 11 dòng ở thủ tục chính tính cả tên, hai thủ tục còn lại tổng cộng 10 dòng tính cả tên.

#### Điểm trừ — Trực quan hóa, Liên kết ví dụ–toán (`L05-2-03`, `L05-2-05`, `L05-2-18`, `L05-2-20`, `L05-3-13`)

Khi rà riêng các cụm toán nội dòng chứa biến trong phần chữ, không tính phân số thuần số và ô bảng, tôi vẫn thấy năm cụm ở mỗi trang dưới đây.

- `L05-2-03` có \(t_k,k,s,G_{t_1},G_{t_k}\). Có thể viết “Gọi \(t_k\) là thời điểm ghé trạng thái đang xét lần thứ \(k\).”
- `L05-2-05` có hai lần \(k\), một lần \(t\), giá trị và hàm chỉ báo. Đổi mục cuối thành “Cộng theo mọi thời điểm rồi chia cho xác suất có lần ghé đó.”
- `L05-2-18` có ba biểu thức chi phí và hai ký hiệu bảng. Dùng câu “Mỗi lượt tốn \(O(T)\) phép tính, cần \(O(|\mathcal S|)\) bộ nhớ cho hai bảng và \(O(T)\) để giữ lượt.”
- `L05-2-20` có chính sách, chiết khấu, hai bảng và bước học. Có thể thay hai bảng khởi tạo bằng “Từ hai bảng bằng không”.
- `L05-3-13` lặp \(T_\pi\) và \(v_\pi\). Rút câu nối thành “Cập nhật trung bình đi theo phép đánh giá Bellman có tính co.”

Các đề xuất đều giảm lượng chữ hoặc ký hiệu và giữ nguyên kiến thức cần học.

#### Điểm trừ — Trực quan hóa (`L05-3-09`, `L05-4-05`, `L05-4-06`)

Số âm tiết không thể hiện đầy đủ độ phức tạp của các trang có nhiều phân số, hình và bảng.

Đặc biệt, `L05-4-05` có hình rộng 760 px, bảng hai lượt quét, hai dòng tính bổ sung và câu kết. Khi dựng, nên giữ hình gom mẫu ở một vùng cố định, sau đó hiện phần tính sai lệch ngay phía trên các ô tương ứng của lượt quét thứ hai.

Ở `L05-3-09`, bảng so sánh sai số chỉ nên xuất hiện sau khi sinh viên đọc xong hàng cuối của bảng chạy tay như storyboard đã dự kiến. Không thu nhỏ chữ để chứa đồng thời nhiều đối tượng hơn.

### 7.3. Bìa, khóa mạch, tên gọi và câu đủ nghĩa

- `L05-1-01` đạt yêu cầu bìa không có luận điểm.
- `L05-2-00`, `L05-3-00`, `L05-4-00`, `L05-5-00` có dòng khóa nêu kiến thức thu được. Số cụm không vượt năm.
- Không thấy mã trang nội bộ hay huy hiệu số trong phần chữ dự kiến. Số hiệu mệnh đề và bài tập có chức năng đối chiếu.
- Các tên trạng thái, hành động, chính sách, quy tắc lần ghé và thuật toán đã được giải thích tốt hơn.
- `L05-2-02` dùng “Bước 2 của lượt 1” để chỉ thời điểm trong lượt. Có thể viết “Ở lượt 1, Mát đã xuất hiện trước thời điểm \(t=2\)” để tránh nhầm với nhãn đánh số bước giảng.

#### Điểm trừ — Mạch dẫn dắt (`L05-2-08`, `L05-3-00`, `L05-4-07`)

Một số thông tin cần để đọc trang vẫn đang được mặc định.

- `L05-2-08` nên ghi trên đầu bảng “Lần ghé đầu, từ bảng 0”. Hai cột hiện được so sánh trong cùng cấu hình này.
- `L05-3-00` dùng tên Robbins–Monro khá sớm. Có thể đổi khóa cuối thành “điều kiện về số lần cập nhật và bước học để TD(0) hội tụ”, rồi gọi tên Robbins–Monro tại `L05-3-13`.
- `L05-4-07` cần giải thích \(n(s)\) ngay từ các hình gom mẫu như đề nghị ở mục 4.4.

### 7.4. Đồng bộ `storyboard-chung.md` với danh sách trang

#### Điểm trừ — Ý đồ của mạch, Từ lý thuyết đến thuật toán

Các chỗ sau cần sửa trong kế hoạch chung để người dựng không dựa vào một nội dung tưởng rằng đã có.

- **Mục 1.5 — `L05-4-04`.** Bảng ánh xạ nói có câu chi phí, mặt trang hiện chưa có câu đó.
- **Mục 1.7 — `L05-2-14`, `L05-2-15`.** Dòng thay số trong kế hoạch ghi \(3{,}882/389\), còn mặt trang giải bất đẳng thức tìm số mẫu. Hai cách tương đương về mục đích nhưng nên ghi đúng cách đang trình bày.
- **Mục 1.8 — `L05-4-02`, `L05-4-03`.** Thuật ngữ cập nhật theo lô đã chuyển sang `L05-4-02`. Bảng thuật ngữ vẫn dẫn `L05-4-03`.
- **Mục 1.9 — `L05-4-12`.** Cần bổ sung mục tiêu TD vào cả câu hỏi và lời mô tả đáp án.
- **Mục 1.11 — `L05-1-04`.** Nhãn giới hạn đầu tiên còn hai phiên bản “mô hình đếm lệch” và “tần suất có thể sai”. Nên thống nhất theo H8.
- **Mục 2 — mạch 5, `L05-5-04`, `L05-5-07`.** Bản đồ mạch hứa đầu ra “cần giá trị hành động để chọn hành động”. Mặt trang mới có liên kết “Bài tiếp theo”. Nếu giữ đầu ra này, có thể thay một câu ở `L05-5-01` bằng “Bảng này chỉ đánh giá chính sách, chưa cho cách chọn hành động.” Không nêu tên hay số hiệu bài sau.
- **Mục 7, lệch 17 — `L05-5-03`.** Phần giải thích nói hai miền bước học nằm ở bảng phương pháp. Mặt trang chỉ ghi “cần \(\alpha n(s)\) nhỏ”. Nên ghi chính xác rằng hai miền được trình bày ở `L05-4-11`, bảng tổng kết chỉ nhắc điều kiện định tính.
- **Mục 9 — `L05-1-09`.** Hàng khái niệm mục tiêu cập nhật ghi liên hệ AlphaGo Zero, nhưng hình và phần chữ đang dùng AlphaGo. Nên thống nhất đúng hệ thống được trình bày.

## 8. Thứ tự chỉnh sửa đề nghị

### Ưu tiên 1 — Sửa các chỗ có thể dẫn tới kết luận sai

1. `L05-4-12` và mục 1.9 — ghi rõ TD theo lô để câu hỏi có một đáp án.
2. `L05-5-02`–`L05-5-04` — khôi phục điều kiện của từng bảo đảm và ánh xạ hai mục tiêu sang hai loại nghiệm.
3. `L05-5-03` — khôi phục điều kiện lấy tổng theo trạng thái.
4. `L05-2-19` — hỏi về bảo đảm không chệch và sửa lý do loại phương án C.
5. `storyboard-chung.md` mục 1.4 — dùng “có thể chệch” khi bảng TD sai.

### Ưu tiên 2 — Giúp sinh viên tự kể lại lập luận

6. `L05-2-14`, `L05-2-15` — nối số lượt với số mẫu và giải thích vai trò xác suất ghé dương.
7. `L05-3-01`, `L05-3-02` — báo hiệu quay lại chính sách chọn đều.
8. `L05-4-04`–`L05-4-07` — tách dữ liệu đầu vào theo mục tiêu và ghi rõ số mẫu trên hình.
9. `L05-4-06`, `L05-4-09` — khai thác sự đảo thứ tự về độ chính xác giữa hai lượt quét đầu và nghiệm giới hạn.
10. `L05-4-11` — nối phép trộn với hệ số co của cả bảng.

### Ưu tiên 3 — Hoàn thiện trước khi dựng

11. `L05-1-08`, `L05-4-08` — thống nhất hình mô hình đếm và làm rõ vai trò mốc có mô hình.
12. `L05-2-03`, `L05-2-05`, `L05-2-18`, `L05-2-20`, `L05-3-13` — giảm số cụm toán nội dòng.
13. Mục 1.5, 1.7, 1.8, 1.9, 1.11 và 2 của `storyboard-chung.md` — đồng bộ với mặt trang thực tế.

**Kết luận chung:** bản sau chỉnh sửa đã có thể giữ nguyên cấu trúc để dựng. Phần việc còn lại tập trung vào những điều kiện bị mất khi rút chữ, cách phân biệt các loại mẫu và cách đọc kết quả của thuật toán. Không cần tăng số trang hoặc thay đổi thứ tự năm mạch.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này chỉ có thể sửa bằng cách vi phạm luật cố định.

Tôi không tính điểm trừ đối với những đề xuất đã được điều phối viên bác bỏ, kể cả việc không đưa kết quả 598 lượt quét của Lunar Lander lên trang và không bổ sung chuỗi điểm dao động chưa có trong ghi chú.

Phạm vi đánh giá là storyboard và mô tả hình dự kiến. Chưa thể xác nhận độ đọc được của SVG thực tế, bố cục HTML, hoạt động của các fragment hay kết quả cuối của `deck_lint.py`. Tệp bài tập riêng không có trong bộ tài liệu được cung cấp, nên việc đối chiếu mã 05.9(d) và 05.14(a) dựa trên thông tin của storyboard.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể được nhu cầu của cả ba phương pháp, nhưng `L05-5-04` chưa giữ đủ điều kiện để lựa chọn và tin vào kết quả. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Các cập nhật chính đã tự kể lại được bằng lời, còn vướng phạm vi mẫu ở `L05-4-04` và mục tiêu bị bỏ sót ở `L05-4-12`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Trình tự NT-RL-14 và bốn đoạn nối chính đều tốt, còn thiếu tín hiệu đổi lại chính sách và một số bước giới thiệu khái niệm. |
| Trực quan hóa | 8,5 | Mốc 8–9. H2, H9, H10, H13, H17 và H21 đã mang được lập luận chính, còn thiếu hình nối kết quả sau hai lượt quét với nghiệm giới hạn. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép tính chính xác và phần lớn có thể truy nguồn, còn thiếu đường tính phương sai giới hạn, nghĩa của số mẫu và cách hình thành hệ số co. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Đã có trực giác tốt cho tính Markov, bootstrap và phương sai, còn thiếu mắt xích về số mẫu tăng vô hạn và độ chệch hữu hạn của mọi lần ghé. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Các tính chất đã dẫn rõ tới listing và chạy tay, còn cần đồng bộ kiểu mẫu, điều kiện dừng và bảo đảm trong bảng phương pháp. |
