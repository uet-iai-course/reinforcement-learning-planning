# Nhận xét của Claude CLI (thay Codex): mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `3e20451` cộng thay đổi chưa commit; 21 trang (L05-2-00, L05-2-01, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-06, L05-2-07, L05-2-08, L05-2-09, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-15, L05-2-16, L05-2-17, L05-2-18, L05-2-19, L05-2-20).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Dự đoán bằng Monte Carlo lần ghé đầu tiên" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/2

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 21 trang của phần này, đúng thứ tự trình chiếu (L05-2-00, L05-2-01, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-06, L05-2-07, L05-2-08, L05-2-09, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-15, L05-2-16, L05-2-17, L05-2-18, L05-2-19, L05-2-20), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo góp ý: Mạch 2, Dự đoán bằng Monte Carlo lần ghé đầu tiên (L05-2-00 → L05-2-20)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên trang, cùng những gì mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 1, mô hình đếm dựng tần suất từ hai lượt rồi giải hệ phương trình. Tần suất Mát sang Nóng đếm được là 3/4, trong khi xác suất thật là 1/4, nên nghiệm ở Mát lệch 2,18. Phần này không dựng tần suất nữa. Giá trị là kỳ vọng của lợi tức, nên chỉ cần lấy trung bình các lợi tức đo được sau những lần xe ghé một trạng thái (L05-2-01). Phần này đi theo thứ tự: định nghĩa lần ghé và lần ghé đầu tiên; chứng minh lợi tức sau lần ghé có kỳ vọng $v_\pi$; ý tưởng lấy trung bình và quy tắc cập nhật; listing; chạy tay hai lượt, ra $V=(5/8;-21/4)$; cuối cùng là đánh giá: không chệch, hội tụ, cần 389 lượt để độ lệch chuẩn không vượt 0,1, và phải chờ hết lượt mới cập nhật được.

Hai chỗ tôi phải tự đoán:
- **Vì sao cần Mệnh đề ở L05-2-04**, khi L05-2-01 đã có $\mathbb E[G_t\mid S_t=s]=v_\pi(s)$. Gợi ý duy nhất là chữ "bước cố định" ở L05-2-01. Không trang nào nói thẳng rằng thời điểm ghé là ngẫu nhiên. Điều này **không rút ra được từ trang chiếu (L05-2-01, L05-2-04)**.
- **Vì sao chọn lần ghé đầu thay vì mọi lần ghé.** L05-2-03 kết luận hai mẫu "không độc lập", nhưng không nói điều đó làm hỏng gì. Phải sang L05-2-06 ("lượt độc lập cho mẫu độc lập") và L05-2-14 mới ghép được lý do.

### 2. Các phương pháp

**a) Monte Carlo lần ghé đầu tiên (L05-2-06 → L05-2-12)**
- *Ý tưởng:* mỗi lượt góp đúng một mẫu cho trạng thái $s$, là lợi tức tính từ lần đầu xe ghé $s$. Trung bình các mẫu đó ước lượng $v_\pi(s)$.
- *Các bước bằng lời:*
  1. Khởi tạo bảng giá trị và bảng đếm bằng 0.
  2. Mỗi vòng sinh một lượt đầy đủ theo chính sách, bỏ "lượt bị cắt".
  3. Tính lợi tức từ cuối lượt ngược về đầu. Phải đi ngược vì lợi tức ở một bước cần lợi tức của bước sau (hình L05-2-01).
  4. Đi xuôi lượt và giữ một tập các trạng thái đã gặp. Gặp một trạng thái lần đầu thì tăng đếm, rồi kéo giá trị về lợi tức một đoạn bằng 1/(số đếm). Gặp lại thì bỏ qua.
  5. Sang lượt mới thì xóa tập đã gặp, giữ nguyên hai bảng.
- *Vì sao giải được bài toán:* mỗi mẫu có kỳ vọng đúng (L05-2-04). Các lượt độc lập nên các mẫu độc lập (L05-2-06). Trung bình của chúng không chệch và hội tụ (L05-2-14). Không cần $p$ ở bước nào.
- *Khác mô hình đếm ở đâu:* không đếm tần suất, không giải hệ. Mỗi trạng thái được ước lượng riêng từ lợi tức của chính nó.
- **Không rút ra được từ trang chiếu:**
  - "Lượt bị cắt" nghĩa là gì: cắt vì đâu, theo giới hạn nào. Đầu vào của listing không có tham số giới hạn bước (L05-2-10, L05-2-13).
  - Vì sao bỏ lượt bị cắt thì ước lượng "nghiêng về lượt ngắn", và nghiêng thì làm giá trị cao lên hay thấp đi (L05-2-13).
  - Monte Carlo khác quy hoạch động ở chỗ nào. L05-2-06 viết "Tương tự đánh giá lặp của Bài 04", nên tôi hiểu rằng Monte Carlo là bản lấy mẫu của phép lặp Bellman. Hiểu như vậy là sai, và sẽ làm rối khi gặp TD(0) ở mạch sau.

**b) Monte Carlo mọi lần ghé (L05-2-03, L05-2-16)**
- *Ý tưởng:* lấy lợi tức sau *mỗi* lần ghé, nên một lượt có thể góp nhiều mẫu.
- *Kết quả trên trang:* vẫn hội tụ nếu số lần ghé có kỳ vọng hữu hạn.
- **Không rút ra được từ trang chiếu (L05-2-16):** vì sao các mẫu không độc lập mà vẫn hội tụ về đúng $v_\pi$, và giả thiết "kỳ vọng hữu hạn" dùng vào chỗ nào. Câu "luật mạnh số lớn áp cho tổng lợi tức và tổng số lần ghé" không cho biết tỉ số của hai tổng tiến về đâu.

**c) Bước học hằng (L05-2-17)**
- *Ý tưởng:* mỗi mẫu kéo giá trị đi một phần cố định α, nên mẫu mới luôn nặng nhất.
- *Kết quả trên trang:* ước lượng dao động mãi, phương sai không về 0. Ở L05-2-19, kỳ vọng sau hai lượt chỉ bằng 18/17, tức là chệch.
- **Không rút ra được từ trang chiếu (L05-2-17):**
  - Vì sao cần xét bước hằng: trang không nêu lý do dùng nó.
  - Biểu thức $\alpha\sigma^2/(2-\alpha)$ lấy từ đâu.
  - Độ chệch có giảm dần hay không.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Rút ra được? |
|---|---|---|
| $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ (L05-2-01) | Đứng ở $s$ tại một bước định trước, trung bình lợi tức từ đó về sau là giá trị của $s$. Hình tính ngược ra $G_0=7/4$. | Có |
| Mệnh đề: $\Pr(N_e\ge k)>0\Rightarrow\mathbb E[G_{t_k}\mid N_e\ge k]=v_\pi(s)$ (L05-2-04) | $N_e(s)$ đếm số lần ghé $s$ trong lượt. Nếu có khả năng ghé ít nhất $k$ lần, thì lợi tức tính từ lần ghé thứ $k$ trung bình bằng $v_\pi(s)$. Hình cho thấy quá khứ khác nhau nhưng tương lai cùng phân phối. | Có, nhưng không biết vì sao điều này không hiển nhiên từ công thức trên (L05-2-04) |
| $\mathbb E[G_t\mathbf 1\{t_k=t\}]=v_\pi\Pr(t_k=t)$, rồi cộng theo $t$ (L05-2-05) | Chỉ giữ lợi tức ở đúng bước xảy ra lần ghé thứ $k$; tính Markov cho trung bình $v_\pi$; cộng mọi bước rồi chia xác suất. | Đọc được ba câu. Không có ví dụ số nào. Việc "$t_k=t$ kéo theo $S_t=s$" phải tự đoán. |
| $V\leftarrow V+\alpha[Y-V]$ (L05-2-07) | (1) giá trị cũ; (2) α là phần của sai lệch được đi; (3) $Y$ là mục tiêu lấy từ lượt; (4) sai lệch. Thay số: từ 7/4 tới −1/2, đi một nửa, ra 5/8. | Có. Nhưng α=½ ở đây cho 5/8, còn cột "α=½" ở L05-2-08 lại cho 3/16, nên dễ nhầm. |
| $V_n=V_{n-1}+\frac1n[g_n-V_{n-1}]$ (L05-2-08) | Trung bình $n$ mẫu chính là quy tắc trên với α=1/n. | Có |
| $\mathbb E[V_n]=v_\pi$; $\Pr(\lim V_n=v_\pi)=1$ (L05-2-14) | Trung bình không chệch, và hội tụ với xác suất 1. | (2) có lý do ("luật mạnh số lớn", tên này không được giải thích). (1) không có dòng lý do trên trang. |
| $\mathrm{Var}(V_n)=\sigma^2/n$, $\sigma^2(\mathrm M)\approx3{,}882$, $n\ge389$ (L05-2-15) | Độ phân tán của trung bình giảm theo số mẫu. Muốn độ lệch chuẩn ≤ 0,1 thì cần 389 lượt. | Vì sao chia $n$: không có trên trang. Số $\mathbb E[G_0^2]=9688/1649$ **không rút ra được từ trang chiếu (L05-2-15)**. |
| $V_n=(1-\alpha)^nV_0+\sum\alpha(1-\alpha)^{n-i}g_i$ (L05-2-17) | Giá trị khởi tạo mất dần trọng số; mẫu càng mới càng nặng. Thay số ra 3/16. | Có. Riêng $\alpha\sigma^2/(2-\alpha)$ **không rút ra được (L05-2-17)**. |
| $\mathbb E[V_2(\mathrm M)]=(1-\frac14)\frac{24}{17}$ (L05-2-19) | Khởi tạo 0 chiếm 1/4 trọng số, nên kỳ vọng hụt 1/4. | Được, nếu tự nối với thanh trọng số ở L05-2-17 |

---

## Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang trong bài | Nhận xét |
|---|---|---|
| 1. Bài toán | L05-1-05 | Đủ: giới hạn của Bài 04 (cần $p$), đầu vào và đầu ra. |
| 2. Ví dụ | L05-1-06, L05-1-07, mốc so sánh L05-1-08 | Xe đua, chính sách chọn đều, γ=½. Có giá trị đúng để so sánh. |
| 3. Ứng dụng có nguồn | L05-1-09; nguồn ở L05-5-07 | AlphaGo và TD-Gammon có nguồn. Notebook Lunar Lander chưa có dòng nguồn (ngoài phạm vi chấm). |
| 4. Tính chất | L05-2-01 → L05-2-05 | Có Mệnh đề và ý tưởng chứng minh. Trang so sánh L05-2-03 chen vào trước khi sinh viên biết mẫu dùng để làm gì. |
| 5. Ý tưởng kèm một cập nhật tính tay | L05-2-06, cùng các trang khái niệm L05-2-07 → L05-2-09 | Có phép tính tay 5/8. Trang mục tiêu Monte Carlo (L05-2-09) đứng *sau* trang α=1/n (L05-2-08), nên đảo thứ tự tổng quát–riêng. |
| 6. Trang "Thuật toán." | L05-2-10 | Chia hàm con có tên. Thiếu tham số giới hạn bước, dù chú thích nói "bỏ lượt bị cắt". |
| 7. Chạy tay hiện dần | L05-2-11, L05-2-12 | Đúng, khớp listing. Thiếu cột tập đã ghé $\mathcal V$. |
| 8. Cài đặt | L05-2-13 | Có, không có mã. Hai điểm nêu mà không có lý do. |
| 9. Đánh giá | L05-2-14 → L05-2-18 | Đủ hội tụ, phương sai, chi phí. Thiếu dòng điểm bất động. Thứ tự xen kẽ hội tụ, phương sai, hội tụ, phương sai. |
| 10. Cải tiến (vòng rút gọn) | TD(0): L05-3-01 (giới hạn nêu bằng số: 0 cập nhật dưới $\pi_1$) → L05-3-02 → L05-3-07 (dòng tô) → chạy tay L05-3-08, L05-3-09 → đánh giá L05-3-11 → L05-3-13. Theo lô: L05-4-01 (lệch 1,36) → L05-4-02 → L05-4-04 → L05-4-09 | Đúng khung. Điều kiện so sánh được giữ: L05-4-09 (TD theo lô xa $v_\pi$ hơn), L05-4-10 (A–B ngược lại), L05-5-01. |
| Bài tập | L05-2-20, L05-3-16; bài tập tổng hợp và lời giải ở L05-4-13 → L05-4-15 | Đúng vị trí. |

**Chỗ lệch trình tự trong mạch 2** (tính vào "Mạch dẫn dắt"):
- (a) L05-2-08 và L05-2-09 đảo chỗ cho nhau.
- (b) Phần đánh giá xen kẽ: L05-2-14 hội tụ, L05-2-15 phương sai, L05-2-16 hội tụ, L05-2-17 phương sai.
- (c) Thiếu dòng điểm bất động ở bước 9.

---

## Kiểm các yêu cầu riêng của tác giả

**Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế)**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ (vi phạm đúng một thuộc tính) | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Lần ghé đầu tiên | L05-2-02 | L05-2-02 | L05-2-02: $t=2$ của lượt 1, vi phạm "sớm nhất" ✓ | L05-2-03, L05-2-04 | **Thiếu.** Có sẵn ở mạch 1: AlphaGo lấy "mỗi ván một thế" để tránh mẫu phụ thuộc. |
| Quy tắc cập nhật | L05-2-07 | L05-2-07 | L05-2-08: bước học 2, vi phạm α∈(0,1] ✓ | L05-2-08, L05-2-17 | **Thiếu** |
| Mục tiêu Monte Carlo | L05-2-09 | L05-2-09 | L05-2-09: $R_1$, vi phạm "tới hết lượt" ✓ | Kỳ vọng $v_\pi$ (L05-2-04), nhưng trang không nhắc lại | **Thiếu.** AlphaGo: kết quả cuối ván. |
| Không chệch | L05-2-14, nhãn (1) | L05-2-19, phương án A | L05-2-19, phương án B ✓ | L05-2-15 | Thiếu (có thể bỏ qua) |

**Quan hệ tổng quát–riêng.** Cặp α → 1/n được nêu rõ (tiêu đề L05-2-08). Cặp $Y$ → $G_{t_1}$ thì không: L05-2-09 không viết "$Y=G_t$", và listing không ghi CẬP-NHẬT-TRUNG-BÌNH là quy tắc cập nhật với α=1/n.

**Câu cụt hoặc thiếu bối cảnh:**
- L05-2-01: "Mô hình đếm sai 2,18 ở Mát", thiếu "so với $v_\pi$" và thiếu lý do.
- L05-2-07: "(3) mục tiêu (update target), từ lượt".
- L05-2-04 và L05-2-05: hai dòng chú ký hiệu không có nhãn "Ký hiệu:".
- L05-2-19: tiêu đề "…, từ bảng 0" và câu hỏi "Cấu hình nào bảo đảm không chệch?" không nói không chệch cho đại lượng nào.

**Tên chưa giải thích ở lần dùng đầu:**
- "lượt bị cắt" (L05-2-10)
- "luật mạnh số lớn" (L05-2-14)
- "tự chuyển" (L05-2-02). Dễ hiểu, nhưng nên chú một lần.

**Giả thiết:**
- L05-2-04 viết "Với các giả thiết chung của bài". Danh sách ở L05-1-02 không có chữ "Markov", trong khi L05-2-05 dùng tính Markov.
- L05-2-14 có "kết thúc hầu chắc chắn" nhưng không nêu Markov.
- L05-2-16 nêu đúng giả thiết thêm, nhưng không thấy giả thiết đó dùng vào đâu.

**Ranh giới với Bài 02–04:** không định nghĩa lại khái niệm nào. Riêng câu so sánh với đánh giá lặp ở L05-2-06 dễ gây hiểu sai (xem phần đề xuất). Mạch này không có khẳng định nào về TD.

**Mã nội bộ:** "Mệnh đề 05.4" là số đánh duy nhất trong mạch và không được dẫn lại ở đâu (xem mục Câu hỏi cho tác giả).

---

## Đề xuất theo trang

Bài đang ở trần: 10 + 21 + 17 + 16 + 8 = 72 trang. Vì vậy mọi đề xuất dưới đây **không thêm trang**: chỉ đổi thứ tự, thay hình hoặc viết lại trong trần âm tiết.

### Ưu tiên 1: các chỗ "không rút ra được từ trang chiếu"

1. **L05-2-06: sửa câu so sánh với Bài 04.** Thay "Tương tự đánh giá lặp của Bài 04, nhưng lấy trung bình trên lượt thay kỳ vọng theo $p$" bằng: *"Bài 04 lấy kỳ vọng theo $p$ qua phương trình Bellman; ở đây lấy trung bình lợi tức, không cần $p$."* Câu mới khoảng 22 âm tiết, cả trang khoảng 37. Câu cũ gợi ý Monte Carlo là phép lặp $T_\pi$ lấy mẫu, mà đó lại là vai của TD(0) ở L05-3-11.

2. **L05-2-16: thay hình.** Hình hiện tại ("phần chung", "không độc lập") lặp lại ý của L05-2-03. Thay bằng hình *tỉ số hai tổng*:
   - Hai thanh cho mỗi lượt. Lượt 1: tổng lợi tức sau các lần ghé Mát là $7/4+(-3)=-5/4$, ghé 2 lần. Lượt 2: $-1/2+(-3)=-7/2$, ghé 2 lần.
   - Ô kết quả: $(-5/4-7/2)/4=-19/16\approx-1{,}19$, khớp hàng "mọi lần ghé" ở L05-4-09.
   - Thay câu cuối bằng ý: *"Cộng Mệnh đề theo $k$: trung bình tổng lợi tức một lượt bằng $v_\pi(s)$ nhân trung bình số lần ghé; số lần ghé có kỳ vọng hữu hạn thì tỉ số hai tổng tiến về $v_\pi(s)$."*
   - Như vậy giả thiết thêm có chỗ dùng, và trang có ý tưởng chứng minh (trần 50 âm tiết).

3. **L05-2-13: viết lại trong 40 âm tiết và thêm một hình quá trình.**
   - Hình: dải lượt 1, mũi tên trên chạy ngược ghi "lợi tức", mũi tên dưới chạy xuôi ghi "lần ghé đầu", một vạch cắt ghi "giới hạn L".
   - Nối với hình L05-2-18: nếu giới hạn L = 20 thì khoảng 5,1 % số lượt bị bỏ (ô $\Pr(T>20)\approx0{,}051$).
   - Bốn dòng gợi ý: "Lượt dài hơn $L$ bước bị bỏ, nên mẫu nghiêng về lượt ngắn." · "Lợi tức tính ngược từ $G_T=0$, mỗi bước một phép cộng." · "Lần ghé đầu nhận ra khi duyệt xuôi." · "Sang lượt mới, xóa tập đã ghé."
   - L05-2-10: thêm $L$ vào đầu vào của MC-LẦN-GHÉ-ĐẦU (như TD(0) ở L05-3-07) và sửa chú thích thành "▷ bỏ lượt dài hơn L".

4. **L05-2-04: nêu vì sao cần Mệnh đề.**
   - Thêm nhãn hình (không quá 5 âm tiết) trên cột vàng: "bước khác nhau" (Mát ở $t=2$ và $t=1$).
   - Đổi "Với các giả thiết chung của bài:" thành "Giả thiết: tính Markov, chính sách cố định."
   - Đặt nhãn "Ký hiệu:" trước dòng chú $N_e(s)$.
   - Sinh viên sẽ thấy: L05-2-01 nói về bước cố định, còn lần ghé rơi vào bước ngẫu nhiên.

5. **L05-2-15 và L05-2-17: nối phương sai bằng một nguyên lý.** Phương sai của trung bình có trọng số bằng $\sigma^2$ nhân tổng bình phương các trọng số.
   - Với α=1/n: tổng bằng $1/n$, ra $\sigma^2/n$.
   - Với α=½: các trọng số trên thanh ở L05-2-17 có bình phương cộng dần tới 1/3, ra $3{,}882/3\approx1{,}29$.
   - L05-2-17 thêm dòng độ chệch: kỳ vọng bằng $(1-(1-\alpha)^n)v_\pi$, độ chệch giảm về 0 nhưng phương sai thì không. Đó chính là cặp chệch–phương sai của bước 9.
   - L05-2-15: đổi khối ba dòng công thức thành một hình $\sigma(\mathrm M)/\sqrt n$ theo $n$ (trục log), có vạch ngang 0,1 và vạch đứng $n=389$. Thêm điểm $n=2$: độ lệch chuẩn 1,39, so với sai số thật 0,79 của L05-2-12. Như vậy lượt chạy tay được nối với kết quả phương sai.
   - Ghi $\sigma^2(\mathrm M)\approx3{,}882$ "tính từ mô hình thật, chỉ để so sánh", như cách L05-1-06 ghi cho $v_\pi$.

6. **L05-2-14: cho (1) một dòng lý do và giải thích tên.** Ý tưởng chứng minh: "(1): mỗi mẫu có kỳ vọng $v_\pi(s)$ (Mệnh đề, $k=1$), nên trung bình cũng vậy; (2): luật mạnh số lớn, tức trung bình của mẫu độc lập cùng phân phối hội tụ về kỳ vọng với xác suất 1." Trang đang ở trần 50, nên chuyển phần "Var = σ²/n" sang L05-2-15 như ở mục 5.

### Ưu tiên 2: mạch dẫn dắt

7. **Đổi thứ tự** (vẫn 21 trang): …L05-2-07 → **L05-2-09 → L05-2-08** → L05-2-10…; …L05-2-14 → **L05-2-16 → L05-2-15** → L05-2-17 → L05-2-18…
   - Đi trước là mục tiêu tổng quát $Y$ rồi trường hợp riêng $G_t$, sau đó bước học tổng quát α rồi trường hợp riêng 1/n. Trang α=1/n đứng ngay trước listing nên giải thích luôn dòng `α ← 1/N(s)`.
   - Phần đánh giá thành: hội tụ (lần ghé đầu, mọi lần ghé), rồi chệch–phương sai (1/n, bước hằng), rồi chi phí.

8. **Thêm dòng điểm bất động** (bước 9), đặt ở L05-2-14 sau khi đã chuyển phần phương sai: "Kỳ vọng của sai lệch là $v_\pi(s)-V(s)$, bằng 0 đúng khi $V(s)=v_\pi(s)$." Dòng này cũng chuẩn bị cho dạng $(T_\pi V)(s)-V(s)$ ở L05-3-11.

9. **L05-2-01: viết rõ mối nối với mạch 1.** "Nghiệm mô hình đếm lệch $v_\pi$(Mát) 2,18 vì tần suất sai; lợi tức của lượt không cần tần suất." Đặt nhãn "Nhắc lại:" cho công thức.
   **L05-2-12: khép vòng.** "…cách $v_\pi$ 0,79 ở Mát; trên hai lượt này mô hình đếm lệch 2,18." Giữ chữ "trên hai lượt này" để không thành khẳng định chung.

10. **L05-2-07 so với L05-2-08: tách hai nghĩa của α=½.** Trong hình L05-2-07 ghi nhãn "α = ½ = 1/n, n = 2". Đổi tiêu đề cột ở L05-2-08 thành "$V$ với α = ½ hằng". Bỏ "từ lượt" ở chú thích (3).

### Ưu tiên 3: khung khái niệm, trực quan, câu chữ

11. **Liên hệ thực tế:**
    - L05-2-03 (trang So sánh, trần 80): "AlphaGo cũng chỉ lấy mỗi ván một thế cờ để tránh mẫu phụ thuộc."
    - L05-2-09, viết lại trong 40 âm tiết: "Mục tiêu Monte Carlo $Y=G_t$: lợi tức tới hết lượt, không đọc bảng." · "$R_1=2$ không là mục tiêu Monte Carlo: bỏ các phần thưởng sau." · "Mạng giá trị AlphaGo học với mục tiêu là kết quả cuối ván."

12. **L05-2-11 và L05-2-12:** thêm cột "$\mathcal V$ trước bước" (∅, {M}, {M, N}, {M, N}) để nối với dòng `nếu St ∉ 𝒱` của listing. Đặt dải lượt nhỏ ở đầu trang, tô các lần ghé đầu, theo kiểu hình L05-2-06.

13. **L05-2-05:** thêm một trục thời gian nhỏ: phần trước $t$ tô xám, ghi "biến cố $t_k=t$ chỉ nhìn quá khứ"; phần sau $t$ ghi "$G_t$ chỉ nhìn tương lai". Ghi rõ "$t_k=t$ kéo theo $S_t=s$". Đặt nhãn "Ký hiệu:" trước dòng chú $\mathbf 1\{\cdot\}$.

14. **L05-2-19:**
    - Câu hỏi: "Từ bảng 0, cấu hình nào cho $\mathbb E[V_n(\mathrm M)]=v_\pi(\mathrm M)$ với mọi $n$?"
    - Lời giải nêu lý do thay vì "có định lý": A là trung bình của các mẫu độc lập, mỗi mẫu kỳ vọng $v_\pi$. B có trọng số mẫu chỉ cộng lại được 3/4 (thanh ở L05-2-17). C có mẫu trong cùng lượt phụ thuộc và số mẫu mỗi lượt ngẫu nhiên, nên chỉ có bảo đảm hội tụ.

15. **L05-2-18:** "389 lượt × trung bình 8 bước ≈ 3 100 bước", để con số 3 100 có đường tính.

16. **Mật độ:** L05-2-02, L05-2-03 và L05-2-08 có khoảng 5–7 ký hiệu nội dòng. Mỗi trang L05-2-03 và L05-2-04 mang hai phần tử mới (lần lượt là $t_k$ cùng quy tắc mọi lần ghé, và $N_e(s)$ cùng Mệnh đề). Nên kiểm lại bằng `deck_lint.py`. Có thể dời $t_k$ và $N_e(s)$ vào một dòng "Ký hiệu:" ở L05-2-03, để L05-2-04 chỉ còn Mệnh đề.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L05-2-01 và L05-2-04 không nói vì sao cần Mệnh đề (thời điểm ghé ngẫu nhiên).
  - L05-2-03 nêu "không độc lập" nhưng không nói hệ quả. → Mục 4, 9, 11.
- **Hiểu trực quan thuật toán:**
  - "Lượt bị cắt" chưa được giải thích, và listing không có $L$ (L05-2-10, L05-2-13).
  - Bảng chạy tay thiếu tập đã ghé (L05-2-11, L05-2-12).
  - L05-2-06 làm mờ chỗ khác nhau giữa Monte Carlo và quy hoạch động. → Mục 1, 3, 12.
- **Mạch dẫn dắt:**
  - Đảo thứ tự L05-2-08 và L05-2-09.
  - Phần đánh giá xen kẽ (L05-2-14 → L05-2-17).
  - Thiếu điểm bất động ở bước 9.
  - L05-2-17 không nêu vì sao xét bước hằng. → Mục 7, 8.
- **Trực quan hóa:**
  - L05-2-13 (quá trình) và L05-2-15 (phương sai theo $n$) chỉ có chữ và công thức.
  - Hình L05-2-16 lặp lại ý của L05-2-03 thay vì mang ý mới.
  - L05-2-05 không có hình. → Mục 2, 3, 5, 13.
- **Liên kết ví dụ–toán:**
  - $9688/1649$ (L05-2-15) và $\alpha\sigma^2/(2-\alpha)$ (L05-2-17) không có đường tính.
  - Định lý mọi lần ghé không có dòng thay số (L05-2-16).
  → Mục 2, 5.
- **Cân bằng trực giác–chứng minh:**
  - Hội tụ mọi lần ghé thiếu ý tưởng chứng minh có thể tự kể lại (L05-2-16).
  - Phần (1) của L05-2-14 thiếu dòng lý do.
  - $\sigma^2/n$ thiếu lý do. → Mục 2, 5, 6.
- **Từ lý thuyết đến thuật toán:** dòng "bỏ lượt bị cắt" của L05-2-10 không gắn với giả thiết nào trên trang ("kết thúc hầu chắc chắn" chỉ xuất hiện về sau ở L05-2-14). → Mục 3.

---

## Câu hỏi cho tác giả

1. **Số đánh "Mệnh đề 05.4" (L05-2-04).** Đây là số đánh khớp với ghi chú, hay bị coi là "huy hiệu số"? Trong mạch chỉ mệnh đề này có số, và số không được dẫn lại. Nếu bỏ số thì không ảnh hưởng điểm. Nếu giữ thì nên đánh số cả hai định lý L05-2-14 và L05-2-16 cho thống nhất. Tôi không trừ điểm vì chỗ này.
2. **Trang bài tập L05-2-20.** Luật yêu cầu nêu đề "một bài của tệp bài tập". Có cần ghi số bài (ví dụ 05.7, như ở L05-5-06) trên mặt trang không, hay ghi như vậy là vi phạm "không mã nội bộ"?
3. **Trần ký hiệu nội dòng.** Trần ≤ 4 có áp cho ô bảng chạy tay (L05-2-11, L05-2-12) và tiêu đề cột bảng (L05-2-08) không? Kết luận ở mục 16 phụ thuộc vào cách đếm này.
4. **Bài đang ở trần 72 trang.** Nếu tác giả muốn tách phần ý tưởng chứng minh mọi lần ghé (mục 2) hay hình phương sai (mục 5) thành trang riêng, thì cần gộp một trang khác. Ứng viên tôi đề xuất là gộp L05-2-14 với L05-2-16 thành một trang "Hội tụ: …" trần 50. Tác giả có chấp nhận không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L05-2-01 cho thấy vì sao cần (mô hình đếm lệch 2,18), nhưng lý do cần Mệnh đề ở L05-2-04 và lý do chọn lần ghé đầu ở L05-2-03 phải ghép từ nhiều trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: ý tưởng, các bước và lý do kể được và khớp lượt chạy tay; nhưng "lượt bị cắt" (L05-2-10, L05-2-13) chưa giải thích và bảng chạy tay thiếu tập đã ghé. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: mỗi trang đều đẩy câu hỏi tới, nhưng có hơn một chỗ lệch trình tự (L05-2-08/L05-2-09 đảo chỗ, phần đánh giá L05-2-14 → L05-2-17 xen kẽ, thiếu điểm bất động). |
| Trực quan hóa | 8 | Mốc 8: các hình ở L05-2-02, L05-2-04, L05-2-06, L05-2-07, L05-2-18 mang ý chính; L05-2-13 và L05-2-15 vẫn chỉ là chữ và công thức, hình L05-2-16 lặp lại L05-2-03. |
| Liên kết ví dụ–toán | 8 | Mốc 8: gần như mọi công thức có dòng thay số từ xe đua; còn $9688/1649$ (L05-2-15) và $\alpha\sigma^2/(2-\alpha)$ (L05-2-17) không có đường tính. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề có cả trực quan lẫn ý tưởng chứng minh; định lý mọi lần ghé (L05-2-16) thiếu ý tưởng chứng minh có thể kể lại. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng của listing gắn với cách tính lợi tức ngược, định nghĩa lần ghé đầu và trang α=1/n; riêng dòng "bỏ lượt bị cắt" không gắn với tính chất nào đã nêu. |
