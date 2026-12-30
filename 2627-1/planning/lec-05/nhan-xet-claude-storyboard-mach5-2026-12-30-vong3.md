# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 13 trang (L05-4-13, L05-4-15, L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07, L05-3-14, L05-4-03, L05-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Tôi đã đọc xong storyboard mạch 5, nhận xét vòng trước, phần chung và các mục liên quan của ghi chú. Báo cáo đầy đủ ở dưới.

# Nhận xét storyboard mạch 5 "Tổng kết", Bài 05, bản sửa vòng 3

## 1. Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến của `L05-5-00` đến `L05-5-07`.*

### 1.1. Ý đồ của phần này

Ở bài này hàm động lực bị che (khối bài toán của hình `L05-5-01`). Tác tử chỉ có các lượt sinh theo một chính sách cố định, và phải ước lượng giá trị của chính sách đó (hộp ở `L05-5-04`). Bài cho ba cách, cả ba đều kéo giá trị trong bảng về một mục tiêu theo cùng một quy tắc. Chúng khác nhau ở hai chỗ: mục tiêu là lợi tức hay mục tiêu TD, và bảng được ghi sau từng mẫu hay sau cả lượt quét (`L05-5-00`, câu nối `L05-5-01`, hai dòng (1), (2) ở `L05-5-03`). Mạch tổng kết đi từ sơ đồ bốn khối, qua hai bảng, tới câu trả lời: chọn cách nào tùy dữ liệu đang có (`L05-5-04`).

Em kể được ý đồ và lý do. Chỗ yếu nằm ở *cách* từng phương pháp chạy, không nằm ở ý đồ.

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu tiên**
- *Ý tưởng:* lấy trung bình các lợi tức tính từ lần ghé đầu tiên của mỗi trạng thái.
- *Cách làm:*
  - chờ lượt kết thúc;
  - với mỗi trạng thái, lấy lợi tức tính từ lần ghé đầu;
  - kéo giá trị đang ghi về lợi tức đó với bước $1/n$;
  - lặp lại qua các lượt.
- *Vì sao giải được bài toán:* lợi tức sau một lần ghé có kỳ vọng bằng giá trị của trạng thái, khi lần ghé có xác suất dương (`L05-5-02` hàng 1). Khi các lượt độc lập và cùng phân phối, trung bình các mẫu không chệch, và phương sai giảm khi số mẫu tăng (`L05-5-02` hàng 2).
- *Khác cách trước:* không đọc hàm động lực, chỉ dùng lợi tức quan sát được.
- **Không rút ra được từ trang chiếu:**
  - $\sigma^2$ là phương sai của đại lượng nào, $n$ đếm gì (`L05-5-01` lớp 1, `L05-5-02` hàng 2).
  - Vì sao (1) với bước $1/n$ cho đúng trung bình mẫu. `L05-5-03` chỉ đặt "$\alpha_n=\tfrac1n$" cạnh "không chệch". Em chỉ đoán ra được nhờ ô "trung bình mẫu" ở hàng theo lô.
  - Câu 1 của `L05-5-04` viết "lần ghé đầu không chệch" mà không nhắc bước học, trong khi hai bảng gắn "không chệch" với bước $1/n$. Em không biết bước học có quan trọng hay không (`L05-5-04`).
  - Monte Carlo có hội tụ không. Tiêu đề `L05-5-02` nói "điều kiện hội tụ", nhưng hàng Monte Carlo chỉ có "không chệch" và phương sai. Em chỉ suy ra được từ việc phương sai giảm về 0.

**TD(0)**
- *Ý tưởng:* không chờ hết lượt. Sau mỗi chuyển, lấy phần thưởng vừa nhận cộng giá trị chiết khấu của trạng thái kế làm mục tiêu.
- *Cách làm:*
  - quan sát một chuyển;
  - lập mục tiêu $R+\gamma V(s')$;
  - kéo $V(s)$ về mục tiêu đó theo (1);
  - sang chuyển kế tiếp (`L05-5-03`, hàng TD(0)). Vòng này em đã kể được bước này.
- *Vì sao giải được bài toán:* khi giữ bảng cố định, kỳ vọng của mục tiêu bằng $(T_\pi V)(s)$, tức một lần áp phép cập nhật Bellman của Bài 04 (`L05-5-02` hàng 3). Bảng hội tụ về $v_\pi$ khi trạng thái có tính Markov, mọi ô được cập nhật vô hạn lần và bước học thỏa điều kiện Robbins–Monro (`L05-5-02`).
- *Khác Monte Carlo:* ghi bảng sau mỗi chuyển, và mục tiêu đọc chính bảng đang học.
- **Không rút ra được từ trang chiếu:**
  - Mục tiêu TD chệch khi bảng còn sai. Không trang nào nói điều này, dù khóa hai ở `L05-5-00` hứa "độ chệch … của các phương pháp". Em phải tự so $(T_\pi V)(s)$ với $v_\pi(s)$ (`L05-5-02`).
  - Vì sao mục tiêu chệch mà bảng vẫn hội tụ. Thiếu mắt xích "bước trung bình là một bước của phép Bellman co, nên kéo bảng về $v_\pi$" (`L05-5-01` lớp 2, `L05-5-02`).
  - "Bước hằng" ở cột giới hạn hạn chế điều gì (`L05-5-03`).
  - TD dùng được cả khi lượt bị cắt. Câu 3 ở `L05-5-05` hỏi đúng điều này, nhưng các trang `L05-5-01` đến `L05-5-04` không nhắc.

**Cập nhật theo lô**
- *Ý tưởng:* trên một tập lượt cố định, cộng mọi sai lệch của từng trạng thái rồi mới ghi bảng một lần, và quét lại nhiều lần.
- *Cách làm:*
  - với mỗi trạng thái, cộng các hiệu "mục tiêu của mẫu trừ giá trị đang ghi" trên các mẫu rời trạng thái đó, theo (2);
  - ghi bảng một lần với bước $\alpha$;
  - quét lại cho tới khi bảng đổi ít.
- *Vì sao giải được bài toán:* sửa giới hạn "phụ thuộc thứ tự" của TD(0) (mũi tên ở `L05-5-01`). Dùng lợi tức thì được trung bình mẫu, dùng mục tiêu TD thì được giá trị của mô hình đếm (`L05-5-04` câu 3; `L05-5-00` khóa 3).
- *Khác TD(0):* mục tiêu giữ nguyên, chỉ đổi lúc ghi bảng.
- **Không rút ra được từ trang chiếu:**
  - Vì sao cộng dồn thì hết phụ thuộc thứ tự. Không trang nào nói bảng được giữ nguyên suốt lượt quét, để mọi mục tiêu đọc cùng một bảng. Câu nối ở `L05-5-03` chỉ nói "tổng sai lệch", còn lớp 3 của hình `L05-5-01` chỉ vẽ hai đầu ra.
  - "Mô hình đếm" là gì: mạch 5 không nhắc lại. `L05-5-00` và `L05-5-01` viết "giá trị (của) mô hình đếm", còn `L05-5-04` viết "mục tiêu TD cho mô hình đếm". Em không biết theo lô với mục tiêu TD trả ra một mô hình hay một bảng giá trị.
  - Đầu ra nào ứng với mục tiêu nào, trên hình `L05-5-01` lớp 3 và ở ô bảo đảm của `L05-5-03`. Chỉ `L05-5-04` câu 3 ghép cặp.
  - "Cần $\alpha n(s)$ nhỏ": $n(s)$ chưa có nghĩa, và em không hiểu vì sao một điều kiện lại nằm ở cột giới hạn (`L05-5-03`).
  - Vì sao nghiệm nào gần giá trị thật hơn lại "phụ thuộc dữ liệu" (`L05-5-01`).

### 1.3. Các công thức chính

- **(1) $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (`L05-5-03`)
  - $V(s)$ là giá trị đang ghi, $Y$ là mục tiêu, $Y-V(s)$ là sai lệch, $\alpha$ là phần sai lệch được sửa.
  - Với Monte Carlo, $Y=G_t$ là lợi tức từ lần ghé.
  - Với TD, $Y=R+\gamma V(s')$: $R$ là phần thưởng vừa nhận, $\gamma$ là chiết khấu, $V(s')$ là giá trị đang ghi ở trạng thái kế. Kể được.
  - Chỉ số $n$ trong $\alpha_n=1/n$ đếm gì: **không rút ra được từ trang chiếu** `L05-5-03`.
- **(2) $\Delta(s)=\sum_{i:\,s_i=s}[Y_i-V(s)]$, $V(s)\leftarrow V(s)+\alpha\Delta(s)$** (`L05-5-03`)
  - Tổng chạy trên các mẫu $i$ có trạng thái $s_i=s$. $\Delta(s)$ là tổng sai lệch và được ghi một lần.
  - $V(s)$ giống nhau ở mọi số hạng, nên em đoán bảng đứng yên trong lúc cộng.
  - Với mục tiêu TD, $Y_i$ đọc $V(s'_i)$ của bảng ở thời điểm nào: **không rút ra được từ trang chiếu** `L05-5-03`.
- **$\operatorname{Var}=\sigma^2/n$** (`L05-5-01`, `L05-5-02`): em hiểu là "phương sai giảm theo số mẫu". Nghĩa của $\sigma^2$ và $n$: **không rút ra được từ trang chiếu**.
- **$(T_\pi V)(s)$** (`L05-5-02`): một lần áp phép cập nhật Bellman lên bảng giữ cố định. Em kể được nhờ Bài 04. Hệ quả "chệch khi $V\ne v_\pi$" không có trên trang.
- **$\alpha n(s)$** (`L05-5-03`): **không rút ra được từ trang chiếu**.

---

## 2. Đề xuất vòng trước đã thực hiện tới đâu

| Đề xuất vòng trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Khóa một viết "ghi sau từng mẫu hay sau cả lượt quét" | `L05-5-00` | Đã làm | Tốt, khớp hai dòng (1), (2). |
| Vẽ nội dung trong từng khối: lượt có đuôi lợi tức, một chuyển $s\to s'$, bảng khóa và ô $\Delta$; ghép cặp mục tiêu với đầu ra; mũi tên ra "chỉ đánh giá một chính sách cố định" | `L05-5-01` | **Chưa làm** | Trang vẫn đo 24/80 và không có ghi "Vòng 3". Đây là đề xuất lớn nhất của vòng trước, và nó không được làm cũng không được bác kèm lý do. |
| Nghĩa của $\sigma^2$ trên hình | `L05-5-01` | Chưa làm | |
| Câu "chệch khi bảng sai, vẫn hội tụ" | `L05-5-01` | Chưa làm | |
| Hàng 1: "Lợi tức sau lần ghé \| xác suất ghé dương" | `L05-5-02` | Đã làm | Tốt. Bớt được hai ký hiệu $k$, điều kiện của Mệnh đề 05.4 trở lại mặt trang. |
| Hàng 2 thêm "cùng phân phối" | `L05-5-02` | Đã làm | Tốt. Tuy vậy "lượt kết thúc" vẫn nằm ở cột *Kết quả*, chưa sang cột *Giả thiết* (mục 3.3). |
| Thêm theo lô vào bảng kết quả, hoặc ghi điều kiện bước học của theo lô ở chỗ khác | `L05-5-02` | Chưa làm | Mục "Số đếm" vẫn ghi "hai miền bước học theo lô ở hai hàng riêng", mục "Quyết định" vẫn ghi "ba nhóm hiện dần". |
| Giảm ký hiệu nội dòng xuống ≤ 4 | `L05-5-02` | **Lùi** | Ô "một cập nhật Bellman" đã thành "$(T_\pi V)(s)$". Trang nay có 6 ký hiệu: $\gamma<1$, $v_\pi(s)$, $\alpha_n=1/n$, $\sigma^2/n$, $(T_\pi V)(s)$, $v_\pi$. |
| Hàng TD(0) có mục tiêu $Y$ | `L05-5-03` | Đã làm | Tốt. Đây là chỗ cải thiện rõ nhất ở mục 1. |
| Hàng Monte Carlo ghi $\alpha_n=1/n$ | `L05-5-03` | Đã làm | Tốt, đúng quan hệ tổng quát–riêng. |
| "$M$ lượt", "đổi ít, $K$" | `L05-5-03` | Đã làm | "đủ lượt" và "bảng đổi ít" hết cụt. Ngân sách lượt quét bị bỏ hẳn, không thành chữ như mục "Quyết định" ghi. |
| "thứ tự; bước hằng" thành "kết quả phụ thuộc thứ tự lượt" | `L05-5-03` | Chưa làm | |
| "mô hình đếm" thành "giá trị mô hình đếm" | `L05-5-03` | Chưa làm | Lỗi này còn lan sang `L05-5-04` câu 3. |
| Giới hạn hàng cuối thành "chỉ đánh giá một chính sách cố định" | `L05-5-03` | Chưa làm | `storyboard-chung.md`, liên kết 4 → 5, vẫn ghi rằng ý này có ở `L05-5-01` và `L05-5-03`. |
| Câu nối "giữ bảng suốt lượt quét" | `L05-5-03` | Chưa làm | |
| Nêu tính Markov và lượt bị cắt ở câu TD | `L05-5-04` | Chưa làm | |
| Ghép mục tiêu với nghiệm theo lô | `L05-5-04` | Làm một phần | Đã ghép cặp, nhưng viết "mục tiêu TD cho mô hình đếm", tức lại dùng cách nói đã sửa ở `L05-5-01` vòng 2. |
| Câu 3 bớt cụt | `L05-5-05` | Chưa làm | |

**Tóm lại:** vòng 3 sửa tốt các ô chữ của hai bảng (hàng 1 và 2 của `L05-5-02`; mục tiêu và bước học ở `L05-5-03`). Phần làm cho thấy được cách chạy, tức hình `L05-5-01`, chưa được đụng tới. Trang kết luận `L05-5-04` còn có thêm lỗi.

---

## 3. Góp ý từng trang

### 3.1. `L05-5-00`: đạt, chỉ còn tinh chỉnh
*Tiêu chí: Ý đồ của mạch.*

Khóa một đang gói hai ý trong một cụm. Có thể tách thành hai khóa, nâng tổng lên bốn khóa (vẫn ≤ 5): "hai loại mục tiêu: lợi tức và mục tiêu TD" và "ghi bảng sau từng mẫu hay sau cả lượt quét". Không bắt buộc.

### 3.2. `L05-5-01`: dùng chỗ trống để vẽ cách chạy, không chỉ vẽ kết luận
*Tiêu chí: Ý đồ của mạch; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt.*

Hình hiện chỉ ghi bảo đảm và giới hạn, trùng với hai cột cuối của `L05-5-03`. Đây là trang duy nhất của mạch còn chỗ: 24/80, trong khi `L05-5-02` đến `L05-5-04` ở mức 76–79. Phần lớn các chỗ "không rút ra được" ở mục 1 nên sửa ở đây. Hình đề xuất giữ `figure.trace-stack` rộng 820 px, nền và ba lớp, không dùng số của xe đua:

- **Nền.**
  - Giữ khối bài toán như H25.
  - Thêm trên mũi tên từ khối bài toán sang Monte Carlo nhãn nét đứt "mô hình đếm lệch", đúng như sơ đồ mở bài `L05-1-04`. Hiện mạch 5 không nhắc lại mốc này.
- **Lớp 1, Monte Carlo.**
  - Một lượt nhỏ: bốn ô tròn rồi một ô vuông kết thúc. Ô ghé đầu tô nền #FFE9A8, có ngoặc trên phần đuôi ghi "lợi tức $G_t$", và một mũi tên vào ô bảng ghi "trung bình, bước $1/n$".
  - Viền liền: "không chệch", "phương sai $\sigma^2/n$", kèm chú thích nhỏ "$\sigma^2$: phương sai một mẫu".
  - Mũi tên nét đứt sang TD giữ "chờ hết lượt".
- **Lớp 2, TD(0).**
  - Một chuyển $s\to s'$, cạnh ghi $R$, ô $V(s')$ tô, nhãn tím "$Y=R+\gamma V(s')$".
  - Viền liền: "chệch khi bảng sai" và "vẫn hội tụ về $v_\pi$", dòng nhỏ "Markov, Robbins–Monro". Hai nhãn này nối độ chệch của *mục tiêu* với sự hội tụ của *bảng*.
  - Mũi tên nét đứt sang theo lô: "phụ thuộc thứ tự lượt".
- **Lớp 3, theo lô.**
  - Bảng $V$ có biểu tượng khóa ghi "giữ bảng suốt lượt quét". Nhiều mũi tên nhỏ từ các mẫu đổ vào ô $\Delta$, rồi một mũi tên "ghi một lần" sang bảng mới.
  - Hai làn đầu ra có nhãn: "lợi tức → trung bình mẫu" và "mục tiêu TD → giá trị mô hình đếm".
  - Một đường mảnh từ làn thứ hai quay về nhãn "mô hình đếm lệch" ở nền, ghi "trở lại mốc mở bài". Đường này cho lý do định tính của câu "phụ thuộc dữ liệu": theo lô với mục tiêu TD thừa hưởng mô hình đếm, nên mô hình đếm lệch thì nghiệm lệch theo.
  - Viền liền: "bước đủ nhỏ". Nét đứt: "lưu dữ liệu".
  - Một mũi tên nét đứt ra mép phải, không có khối đích, ghi "chỉ đánh giá chính sách cố định". Luật cho phép nêu giới hạn này vì không có tên hay số của bài sau.
- **Câu hiện dần cuối:** "Nghiệm nào gần $v_\pi$ hơn còn phụ thuộc dữ liệu." Thay "giá trị thật" bằng $v_\pi$, vì đây là thuật ngữ đã định nghĩa.

Phần lớn nhãn ≤ 5 âm tiết nên không tính. Ba nhãn dài ("giữ bảng suốt lượt quét", "mục tiêu TD → giá trị mô hình đếm", "chỉ đánh giá chính sách cố định") cộng khoảng 20, tổng khoảng 45/80. Trang không có phần tử mới.

### 3.3. `L05-5-02`: bảng kết quả
*Tiêu chí: Liên kết ví dụ–toán; Mạch dẫn dắt.*

- **(a) Cột lẫn vai.** "lượt kết thúc" là giả thiết không được bỏ quan trọng nhất của Monte Carlo, nhưng đang nằm ở cột *Kết quả*. Sửa hàng 2 thành "Trung bình lần ghé đầu \| lượt kết thúc, độc lập, cùng phân phối \| không chệch, $\operatorname{Var}=\sigma^2/n$".
  - Số âm tiết không đổi.
  - Bớt ký hiệu $\alpha_n$, vì nó đã có ở `L05-5-03`.
  - Chữ "trung bình" nói luôn rằng bước $1/n$ cho trung bình mẫu.
- **(b) Cụm cụt và khẩu ngữ.**
  - "mọi ô vô hạn lần" thiếu động từ, và "ô" không phải thuật ngữ. Viết "mỗi trạng thái được ghé vô hạn lần".
  - "không lớn hơn lợi tức" đang so phương sai với chính lợi tức. Viết "không lớn hơn của lợi tức".
- **(c) Ký hiệu nội dòng.** Sau (a) còn 5 ký hiệu. Viết "$\gamma<1$" thành "chiết khấu dưới 1" thì còn 4. Thay ký hiệu bằng chữ không trái luật. Chiều ngược lại thì bị cấm: nếu ô "một cập nhật Bellman" đổi thành $(T_\pi V)(s)$ là để vừa trần, thì đó là thay chữ bằng ký hiệu.
- **Bù âm tiết.** (a)–(c) cộng khoảng 4–6 âm tiết, vượt trần 80. Bù bằng cách bỏ "thưởng bị chặn" ở dòng Giả thiết: đây là giả thiết kỹ thuật, đã có ở trang tiên quyết `L05-1-02` và không phân biệt phương pháp nào. Bỏ thêm chữ "bằng" ở ô $(T_\pi V)(s)$. Cần đo lại.
- **(d) Theo lô.** Không cần thêm hàng (trang không còn chỗ). Đưa điều kiện "bước đủ nhỏ" lên ô bảo đảm của `L05-5-03` và lên hình `L05-5-01`. Sửa mục "Số đếm" và "Quyết định" ghi rõ rằng theo lô cố ý không có ở bảng này.

### 3.4. `L05-5-03`: bảng phương pháp
*Tiêu chí: Bảng phương pháp và giới hạn; Liên kết ví dụ–toán.*

TB32 chỉ đòi bốn trục: quy tắc, dữ liệu, bảo đảm, giới hạn. Cột "điều kiện dừng" không bắt buộc, và đang tốn khoảng 10 âm tiết cho những cụm mơ hồ như "đủ lượt". Đề xuất:

- Câu nối: "(1) ghi sau từng mẫu; (2) giữ bảng suốt lượt quét:". Câu này nói đúng cơ chế làm mất sự phụ thuộc thứ tự, và trả lời câu "$Y_i$ đọc bảng nào".
- Bảng:

  | Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
  |---|---|---|---|---|
  | Monte Carlo lần ghé đầu | (1), $Y=G_t$, $\alpha_n=\tfrac1n$ | lượt kết thúc | không chệch | chờ hết lượt |
  | TD(0) | (1), $Y=R+\gamma V(s')$ | từng chuyển, cả lượt bị cắt | hội tụ, Robbins–Monro | kết quả phụ thuộc thứ tự lượt |
  | Cập nhật theo lô | (2), ghi một lần | tập lượt cố định, lưu lại | bước nhỏ: trung bình mẫu hoặc giá trị mô hình đếm | chỉ đánh giá chính sách đã sinh dữ liệu |

- Lý do từng thay đổi:
  - "bước hằng" không dẫn tới cải tiến kế tiếp, vì theo lô cũng dùng bước hằng. Ý này đã có ở `L05-3-14`.
  - "cần $\alpha n(s)$ nhỏ" là điều kiện, không phải giới hạn, nên chuyển sang cột bảo đảm dưới dạng chữ, bớt được một ký hiệu.
  - Giới hạn hàng cuối giờ mở ra bước tiếp theo, và làm khớp liên kết 4 → 5 của `storyboard-chung.md`.
- Ký hiệu nội dòng còn 3. Số âm tiết ước khoảng 80, cần đo lại. Nếu vượt, rút "tập lượt cố định, lưu lại" thành "tập lượt cố định".

### 3.5. `L05-5-04`: trả lời câu hỏi trung tâm
*Tiêu chí: Trả lời câu hỏi trung tâm.*

Trang có ba lỗi nội dung:

1. **Câu 1 thiếu bước học.** "lần ghé đầu không chệch" trùng với phương án sai B của câu hỏi `L05-2-19` ("Monte Carlo không chệch bất kể bước học"). Định lý 05.12 nói về trung bình, tức bước $1/n$.
2. **Câu 2 thiếu điều kiện phân biệt TD với Monte Carlo.** Đó là tính Markov và tình huống lượt bị cắt. Câu 3 của `L05-5-05` lại kiểm đúng tình huống này.
3. **Câu 3 viết "mục tiêu TD cho mô hình đếm".** TD theo lô không dựng mô hình. Nó cho giá trị của mô hình đếm. Ngoài ra "theo lô" đứng sau dấu hai chấm là một cụm cụt.

Mục "Số đếm" ghi rằng các câu "không dạng 'nhãn: cụm'", nhưng mặt trang lại viết dạng "điều kiện: …". Vế sau phải là một câu đủ nghĩa.

Đề xuất, khoảng 80 âm tiết, hộp giữ nguyên:
- "Lượt kết thúc, độc lập, cùng phân phối: trung bình lợi tức lần ghé đầu không chệch."
- "Lượt bị cắt hay cần ghi ngay: TD(0) hội tụ khi trạng thái Markov, bước Robbins–Monro."
- "Tập lượt cố định: quét theo lô; lợi tức cho trung bình mẫu, mục tiêu TD cho giá trị mô hình đếm."

Để vừa trần, câu 2 bỏ "mọi trạng thái được cập nhật vô hạn lần". Điều kiện này vẫn nằm ở `L05-5-02`, cột giả thiết không được bỏ. Lý do giữ Markov thay cho nó trên trang kết luận: Markov là giả thiết tách TD khỏi Monte Carlo, còn "được ghé đủ nhiều" thì phương pháp nào cũng cần. Cách làm này ngược với ưu tiên 1.2 vòng 3 của Codex, nên xem mục 6.

### 3.6. `L05-5-05`: câu hỏi tự kiểm tra
*Tiêu chí: Câu hỏi tự kiểm tra.*

Ba câu chia việc tốt: tính Markov, điều kiện đủ để không chệch, và vận dụng cho lượt bị cắt. Đề xuất ba tinh chỉnh:

- Đổi tiêu đề thành "Tổng kết: câu hỏi tự kiểm tra". Theo NT-RL-20, tiêu đề "Tổng kết …" được trần 80, nên trang hết bó ở 40/40.
- Câu 3: "Mọi lượt đều bị cắt. Chọn cách nào, cần giả thiết gì?". Câu 1: thay "mẫu" bằng "lợi tức", cho khớp hàng 1 của `L05-5-02`.
- Thêm câu 4, là câu ôn 2 của ghi chú: "Nghiệm TD theo lô luôn gần $v_\pi$ hơn nghiệm Monte Carlo theo lô: đúng hay sai, vì sao?". Câu này kiểm mục tiêu 5 và đúng ranh giới "không khẳng định TD tốt hơn MC". Nó cộng khoảng 18 âm tiết, tổng khoảng 60/80, và vẫn ≤ 4 mục.

### 3.7. `L05-5-06`, `L05-5-07`

Đạt yêu cầu.

---

## 4. Trình tự NT-RL-14 và ranh giới

**Mười bước của bài.** Theo `storyboard-chung.md` mục 1.5, thứ tự đúng ở cả ba vòng.

| Bước | Monte Carlo (vòng đủ) | TD(0) | Theo lô |
|---|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | `L05-1-05`; `L05-1-06`–`08`; `L05-1-09` | — | — |
| 4 tính chất | `L05-2-01`–`05` | — | — |
| 9 giới hạn có số | — | `L05-3-01` (bước thứ tư; dưới $\pi_1$ không cập nhật lần nào) | `L05-4-01` ($1{,}36$) |
| 5 ý tưởng có tính tay | `L05-2-06` | `L05-3-02` | `L05-4-02`, `03` |
| 6 listing, chạy tay | `L05-2-10`; `11`, `12` | `L05-3-07`; `08`, `09` | `L05-4-04`; `05`, `06` |
| 7 cài đặt | `L05-2-13` | `L05-3-10` | không bắt buộc với cải tiến |
| 8 đánh giá | `L05-2-14`–`18` | `L05-3-11`–`14` (độ chệch, phương sai, hội tụ) | `L05-4-07`–`11` |
| 10 câu hỏi, bài tập | `L05-2-19`, `20` | `L05-3-15`, `16` | `L05-4-12`; bài tổng hợp có lời giải `L05-4-13`–`15`, cuối mạch nội dung cuối |

Mạch 5 đi đúng khuôn TB32. Trang không có số của ví dụ, không có mã nội bộ, không có "Bước k".

**Điểm trừ "Mạch dẫn dắt" trong mạch 5:**
- **`L05-5-02` đứng trước `L05-5-03`.** Bảng kết quả dùng "mục tiêu TD" và $(T_\pi V)(s)$ trước khi công thức của mục tiêu TD xuất hiện ở `L05-5-03`. Nên đổi chỗ: sơ đồ → bảng phương pháp (làm gì) → bảng kết quả (vì sao, khi nào) → trả lời. Không tốn trang. Sau khi đổi, cần sửa các dòng "Liên kết".
- **`L05-5-02` → `L05-5-03`.** Theo lô vắng ở bảng kết quả, rồi xuất hiện ở bảng phương pháp với một điều kiện đặt ở cột giới hạn.
- **`L05-5-01` trùng `L05-5-03`.** Cùng nói bảo đảm và giới hạn. Mục 3.2 làm hai trang bổ sung cho nhau.
- **Ghi chép lệch mặt trang.**
  - `L05-5-02`: "hai hàng theo lô", "ba nhóm".
  - `L05-5-03`: "ngân sách $K$", "$K$ thành chữ".
  - `L05-5-04`: "không dạng nhãn: cụm".
  - `storyboard-chung.md`, liên kết 4 → 5: ý "chỉ đánh giá một chính sách cố định" chưa có trên mặt trang.
  - `L05-5-01`: không có quyết định vòng 3 cho đề xuất hình.

**Ranh giới với Bài 02–04 và giả thiết:**
- Mạch không định nghĩa lại $T_\pi$ hay phương trình Bellman.
- Không có câu "TD tốt hơn MC". Câu "phụ thuộc dữ liệu" có ở `L05-5-01`.
- Điều kiện bước học chưa đúng như ghi chú ở trang kết luận: `L05-5-04` câu 1 thiếu $1/n$, và theo lô chỉ có "cần $\alpha n(s)$ nhỏ" ở cột giới hạn.
- Tính Markov chỉ có ở dòng Giả thiết của `L05-5-02`.

---

## 5. Thứ tự sửa đề xuất

1. `L05-5-04`: ba lỗi nội dung ở mục 3.5. Đây là những lỗi làm sinh viên hiểu sai.
2. `L05-5-01`: hình theo mục 3.2. Gỡ phần lớn các chỗ "không rút ra được".
3. `L05-5-03`: bảng theo mục 3.4, rồi đổi chỗ với `L05-5-02`.
4. `L05-5-02`: (a)–(d) ở mục 3.3.
5. `L05-5-05`: các tinh chỉnh ở mục 3.6. Dọn mục "Số đếm" và "Quyết định" của các trang cho khớp mặt trang.

---

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất giữ nguyên tám trang và 13 phút. Có hai câu hỏi không tính điểm:

1. `L05-5-04` không đủ chỗ cho cả "tính Markov, lượt bị cắt" lẫn "mọi trạng thái được cập nhật vô hạn lần" (ưu tiên 1.2 vòng 3 của Codex). Tác giả chọn giữ điều kiện nào trên trang kết luận? Điều kiện còn lại nằm ở `L05-5-02`.
2. Tệp bài tập chưa có bài nào cho cập nhật theo lô (ô trống ở `L05-5-06`). Có thêm một bài vào `exercises.md` không? Việc này không cần thêm trang.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: `L05-5-00`, `L05-5-01` cho thấy mục đích và hai trục khác nhau, nhưng kể lại cách theo lô bỏ phụ thuộc thứ tự, và nghĩa của $\sigma^2$, $n(s)$, còn phải dựa vào kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: `L05-5-04` định tính và khớp hộp mở bài, nhưng câu 1 thiếu bước $1/n$ (trùng hiểu nhầm ở `L05-2-19`), câu 2 thiếu Markov và lượt bị cắt, câu 3 viết "cho mô hình đếm". |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: trình tự mười bước của bài đúng, nhưng `L05-5-02` dùng mục tiêu TD trước khi `L05-5-03` nêu công thức, theo lô xuất hiện đột ngột, `L05-5-01` trùng `L05-5-03`, và ghi chép lệch mặt trang ở bốn chỗ. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: `L05-5-03` đủ bốn trục và ba phương pháp, hàng TD đã có mục tiêu, nhưng giới hạn của hàng cuối ("cần $\alpha n(s)$ nhỏ") là điều kiện, không mở bước kế tiếp. |
| Liên kết ví dụ–toán | 8 | Mốc 8: các số hạng của (1) đã có nghĩa với cả hai mục tiêu, còn $\sigma^2$, $n(s)$ và bảng mà $Y_i$ đọc trong (2) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Monte Carlo và TD có chuỗi lý do qua các hàng của `L05-5-02`, còn hai nghiệm theo lô và câu "phụ thuộc dữ liệu" chỉ có kết luận, không có lý do. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: `L05-5-05` có câu khái niệm (Markov, điều kiện đủ để không chệch) và câu vận dụng (lượt bị cắt), mỗi câu kiểm một giả thiết; còn lại là tinh chỉnh câu 3 và một câu tùy chọn về hai nghiệm theo lô. |
