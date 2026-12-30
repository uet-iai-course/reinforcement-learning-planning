# Nhận xét của Codex: mạch 3 "Sai phân thời gian TD(0)", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `3e20451` cộng thay đổi chưa commit; 17 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-12, L05-3-13, L05-3-14, L05-3-15, L05-3-16).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sai phân thời gian TD(0)" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/3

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
Ảnh đính kèm là 17 trang của phần này, đúng thứ tự trình chiếu (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-12, L05-3-13, L05-3-14, L05-3-15, L05-3-16), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 3 — Sai phân thời gian TD(0)

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở mạch trước, em đã biết cách ước lượng giá trị của một chính sách bằng cách lấy trung bình lợi tức, nhưng phải chờ xe chạy hết lượt mới cập nhật được. Nếu xe cứ chạy mãi thì Monte Carlo không cập nhật lần nào, dù mỗi trạng thái vẫn có giá trị xác định.

Phần này dạy em cách sửa dự báo ngay sau mỗi lần xe chuyển trạng thái, sau đó xem việc dùng chính dự báo đang học làm mục tiêu ảnh hưởng thế nào đến độ chính xác và khả năng hội tụ.

### 1.2. Các phương pháp và thuật toán

#### Đánh giá chính sách lặp — phương pháp đã học ở Bài 04

**Ý tưởng.** Tính dự báo mới bằng cách xét tất cả những gì có thể xảy ra sau một bước và lấy trung bình theo xác suất của chúng.

Em đọc khung trái của L05-3-02 như sau.

1. Đứng ở Mát, xét cả hai hành động chậm và nhanh.
2. Với từng hành động, xét những trạng thái xe có thể đến.
3. Ghép phần thưởng của từng khả năng với dự báo tại trạng thái xe đến.
4. Lấy trung bình theo xác suất chọn hành động và xác suất chuyển trạng thái.

Khi bảng ban đầu bằng không, em thu được một phẩy năm ở Mát.

Cách này cho em một mốc để hiểu TD. Tuy nhiên, ở bài này em không biết xác suất chuyển nên không tự thực hiện được phép lấy trung bình đó.

#### Monte Carlo lần ghé đầu tiên — phương pháp của mạch 2

**Ý tưởng.** Dùng kết quả thực sự xảy ra từ lần đầu ghé một trạng thái đến hết lượt làm mẫu để sửa dự báo.

Em thực hiện như sau.

1. Cho xe chạy theo chính sách cố định tới khi kết thúc lượt.
2. Tính ngược tổng phần thưởng có chiết khấu.
3. Duyệt xuôi để tìm lần ghé đầu tiên của mỗi trạng thái.
4. Tăng số mẫu và sửa dự báo của trạng thái đó theo lợi tức vừa tính.
5. Giữ bảng lại cho lượt sau.

Em làm được như vậy vì mạch 2 đã chứng minh lợi tức sau lần ghé đầu có kỳ vọng bằng giá trị cần tìm.

So với cách đánh giá chính sách lặp, em chỉ cần những lượt đã quan sát. Đổi lại, em phải chờ có đủ phần thưởng của phần còn lại trong lượt.

L05-3-01 cho thấy rất rõ giới hạn này. Trong lượt đầu, em đợi qua bốn lần chuyển mới sửa hai ô. Với chính sách không bao giờ đưa xe vào Quá nhiệt, em không sửa được ô nào bằng thuật toán Monte Carlo vừa học.

#### TD(0) — phương pháp mới

**Ý tưởng.** Sau một lần chuyển, dùng phần thưởng vừa nhận cộng với dự báo đã chiết khấu ở nơi xe vừa đến để sửa dự báo ở nơi xe vừa rời đi.

Em thực hiện như sau.

1. Lập bảng dự báo và bảng đếm, ban đầu đều bằng không.
2. Quan sát trạng thái hiện tại của xe.
3. Chọn hành động theo chính sách đang đánh giá.
4. Quan sát phần thưởng và trạng thái tiếp theo.
5. Đọc dự báo hiện có của trạng thái tiếp theo. Nếu xe đã Quá nhiệt thì dùng không.
6. Ghép phần thưởng với phần dự báo này để tạo mục tiêu.
7. So sánh mục tiêu với dự báo cũ ở trạng thái vừa rời.
8. Tăng số lần cập nhật của trạng thái vừa rời và dịch dự báo của nó một phần về phía mục tiêu.
9. Tiếp tục từ trạng thái xe vừa đến, kể cả khi trạng thái đó đã xuất hiện trước đây.
10. Dừng lượt khi xe Quá nhiệt hoặc đạt giới hạn quan sát. Giữ các bảng cho lượt tiếp theo.

Ví dụ, lần đầu xe đi nhanh từ Mát sang Nóng, em nhận hai điểm. Em chưa biết điều gì sẽ xảy ra tiếp theo, nên tạm dùng dự báo ở Nóng là không. Mục tiêu là hai. Với bước học một nửa, em sửa dự báo ở Mát từ không lên một.

Ngay sau đó, xe từ Nóng trở về Mát. Lúc này em dùng được con số một vừa học để sửa dự báo ở Nóng.

Đó là điểm khác biệt em thấy rõ nhất so với Monte Carlo. **Một dự báo vừa được sửa có thể tham gia ngay vào lần sửa dự báo tiếp theo.**

Về lý do thuật toán giải được bài toán, em hiểu rằng nếu lấy trung bình nhiều mục tiêu một bước thì thu được phép cập nhật Bellman của bảng hiện tại. Phép cập nhật này đã được học ở bài trước và có điểm bất động là giá trị cần tìm. Khi từng trạng thái được cập nhật đủ nhiều và bước học phù hợp, các dự báo sẽ hội tụ.

Tuy nhiên, còn những chỗ em chưa thể tự giải thích trọn vẹn.

- **L05-3-02, L05-3-11, L05-3-13:** Vì sao một mẫu chuyển có thể thay cho phép lấy kỳ vọng trên toàn bộ cây mà vẫn dẫn đến cùng điểm bất động, ngay tại lúc xuất hiện ý tưởng, **không rút ra được từ trang chiếu**. Em phải đọc đến phần đánh giá mới ghép được các ý.
- **L05-3-07:** Việc chuyển trạng thái tiếp theo thành trạng thái hiện tại trong vòng lặp được ngầm hiểu qua chỉ số thời gian. Thứ tự thực hiện khi gặp điều kiện dừng **không rút ra được từ trang chiếu** một cách chắc chắn nếu em chuyển trực tiếp mã giả thành chương trình.
- **L05-3-07–09:** Các giá trị của bảng đếm sau từng lần cập nhật và tác dụng của bảng đếm trong hai lượt chạy với bước hằng **không rút ra được từ trang chiếu** nếu chỉ nhìn bảng chạy tay.
- **L05-3-00–03:** Ý nghĩa riêng của số 0 trong tên TD(0) **không rút ra được từ trang chiếu**.

#### Hai cách chọn bước học

Em hiểu bước học cho biết mỗi lần sửa thì dự báo đi bao xa về phía mục tiêu.

- Với bước hằng một nửa, em luôn đi nửa khoảng cách, kể cả khi đã gặp trạng thái đó nhiều lần.
- Với bước học bằng nghịch đảo số lần cập nhật, lần đầu em nhận toàn bộ mục tiêu, lần thứ hai nhận một nửa, lần thứ ba nhận một phần ba.

Mạch 2 đã giải thích vì sao cách thứ hai cho trung bình mẫu đối với Monte Carlo. Sang TD, em biết mục tiêu có thể thay đổi theo bảng trong quá trình học.

**L05-3-07, L05-3-13–14:** Vì sao cùng dùng bước học nghịch đảo số lần cập nhật mà TD vẫn cần một lập luận hội tụ khác Monte Carlo, **không rút ra được từ trang chiếu** một cách đầy đủ.

#### Liên hệ với TD-Gammon

Từ L05-1-09 và L05-3-05, em hiểu chương trình chơi cờ có thể dùng dự báo ở thế cờ tiếp theo để sửa dự báo ở thế cờ hiện tại mà chưa cần đợi hết ván.

Em cũng đã được báo trước rằng TD-Gammon thay đổi chính sách trong khi học. Vì vậy, em hiểu đây là ứng dụng của ý tưởng dùng dự báo tiếp theo, chưa đủ căn cứ để áp dụng nguyên vẹn định lý hội tụ của bài cho chương trình này.

### 1.3. Các công thức chính

#### L05-3-02 — Tách lợi tức thành phần đã thấy và phần chưa thấy

\[
G_t=R_{t+1}+\gamma G_{t+1}.
\]

- \(G_t\) là toàn bộ lợi tức em muốn biết khi đang ở trạng thái hiện tại.
- \(R_{t+1}\) là phần thưởng em đã quan sát được sau một lần chuyển.
- \(G_{t+1}\) là lợi tức của phần đường còn lại.
- \(\gamma\) làm giảm trọng lượng của phần đường còn lại.

Monte Carlo chờ để biết phần đường còn lại thực sự đem về bao nhiêu. TD dùng dự báo hiện có ở trạng thái kế tiếp để thay phần chưa biết đó.

Ở cây bên trái, trung bình theo mọi khả năng bằng \(3/2\). Ở cây bên phải, mẫu thực sự quan sát cho mục tiêu bằng \(2\).

Việc hai số này khác nhau có ý nghĩa gì đối với sai số lấy mẫu **không rút ra được từ trang chiếu** ngay tại L05-3-02.

#### L05-3-03 — Mục tiêu, sai số và cập nhật TD

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\delta_t=Y_t-V(S_t).
\]

Em lấy phần thưởng vừa nhận, cộng phần dự báo tương lai đã chiết khấu. Kết quả là mục tiêu mới cho trạng thái vừa rời.

Sau đó em lấy mục tiêu trừ dự báo cũ. Hiệu này cho biết dự báo cần tăng hay giảm và khoảng cách tới mục tiêu.

\[
V(S_t)\leftarrow V(S_t)+\alpha\delta_t.
\]

Em chỉ sửa một phần của khoảng cách đó. Bước học quyết định phần được sửa.

Ở lần chuyển thứ hai của lượt đầu, em nhận một điểm, đọc dự báo ở Mát là một, nên mục tiêu bằng một phẩy năm. Dự báo cũ ở Nóng bằng không, vì vậy em sửa nó lên ba phần tư.

Em chưa thấy ngay sự khác biệt giữa **sai số TD** và **sai số so với giá trị đúng**. Phải đến L05-3-11 em mới có đủ dữ kiện để phân biệt.

#### L05-3-04–05 — Khi nào mục tiêu dùng chính dự báo đang học?

Nếu xe chưa kết thúc lượt và phần tương lai còn trọng lượng, mục tiêu TD phụ thuộc vào một giá trị đang được học. Đó là bootstrap.

Khi xe Quá nhiệt, phần tương lai có giá trị cố định bằng không. Mục tiêu chỉ còn khoản phạt vừa nhận, bằng âm mười.

Em cũng hiểu rằng khi hệ số chiết khấu bằng không, cả hai phương pháp đều chỉ quan tâm phần thưởng trước mắt.

#### L05-3-06 — Quan hệ giữa sai số Monte Carlo và sai số TD

\[
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Vế trái cho biết kết quả thực tế của phần còn lại trong lượt khác dự báo ban đầu bao nhiêu.

Vế phải cộng những chênh lệch dự báo ở từng bước. Sai số càng về sau càng được giảm trọng lượng. Các dự báo trung gian xuất hiện một lần với dấu cộng và một lần với dấu trừ nên triệt tiêu.

Trên lượt đầu, khi giữ nguyên bảng \((1;-5)\), em cộng được

\[
-\frac32+\frac{13}4-\frac38-\frac58
=\frac34
=\frac74-1.
\]

Em hiểu vì sao bảng phải được giữ cố định trong phép chứng minh. Tuy nhiên, vì sao trang này chuyển sang bảng \((1;-5)\), và có được cộng trực tiếp các sai số trong bảng chạy tay TD hay không, **không rút ra được từ trang chiếu** tại L05-3-06 và L05-3-08–09.

#### L05-3-07–10 — Đọc và ghi bảng trong thuật toán

Em hiểu \(N(s)\) đếm số lần trạng thái được cập nhật. Nếu không chọn bước hằng thì lấy nghịch đảo số lần này làm bước học.

Qua hai lượt, em theo được các bảng giá trị

\[
(0;0)\longrightarrow
\left(\frac{27}{16};-\frac{37}{8}\right)
\longrightarrow
\left(\frac{93}{128};-\frac{117}{16}\right).
\]

Em đặc biệt hiểu hai tình huống.

- Khi xe tự chuyển về Mát, em phải đọc giá trị cũ của Mát trước khi viết giá trị mới.
- Khi hết ngân sách quan sát nhưng xe chưa Quá nhiệt, em vẫn dùng dự báo ở trạng thái cuối cùng đã quan sát.

Ở L05-3-09, em thấy TD gần giá trị đúng hơn tại Mát và xa hơn tại Nóng. Tuy nhiên, phần chênh lệch nào do cách lập mục tiêu, phần nào do hai cách chọn bước học, **không rút ra được từ trang chiếu**.

#### L05-3-11 — Sai số trung bình và độ chệch

\[
\mathbb E_\pi[\delta_t\mid S_t=s]
=(T_\pi V)(s)-V(s).
\]

Nếu em giữ bảng hiện tại và quan sát nhiều lần chuyển từ cùng một trạng thái, sai số trung bình bằng khoảng cách giữa kết quả cập nhật Bellman và dự báo đang có.

\[
\mathbb E_\pi[Y_t\mid s]-v_\pi(s)
=\gamma\sum_{s'}P_\pi(s'\mid s)
        [V(s')-v_\pi(s')].
\]

Em hiểu sai số dự báo ở những nơi xe có thể đến sẽ truyền ngược về mục tiêu hiện tại. Nơi nào dễ đến hơn thì sai số ở đó có trọng lượng lớn hơn.

Tại Mát, từ bảng bằng không, hình cho em phân biệt được hai khoảng cách.

- Từ dự báo hiện tại đến mục tiêu trung bình là \(3/2\).
- Từ giá trị đúng đến mục tiêu trung bình chỉ là \(3/34\).

Đây là lần đầu em nhìn thấy rõ hai đại lượng đó khác nhau.

Nguồn gốc trực tiếp của hai trọng số \(3/4\) và \(1/4\) trong dòng thay số **không rút ra được từ trang chiếu** L05-3-11 nếu không quay về cây chuyển ở L05-3-02.

#### L05-3-12 — Phương sai của mục tiêu một bước lý tưởng

\[
Y_t^*=R_{t+1}+\gamma v_\pi(S_{t+1}).
\]

Em tưởng tượng bảng dự báo đã đúng hoàn toàn. Khi đó em vẫn chưa biết xe sẽ đi theo nhánh nào ở bước đầu, nhưng sau khi biết nhánh đó thì có thể dùng giá trị đúng của trạng thái kế tiếp.

\[
\operatorname{Var}_\pi(Y_t^*\mid s)
=
\operatorname{Var}_\pi(G_t\mid s)
-\gamma^2\mathbb E_\pi[
\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\mid s].
\]

Phương sai của lợi tức gồm phần bất định của bước đầu và phần bất định còn lại sau bước đầu. Mục tiêu lý tưởng loại bỏ phần bất định thứ hai.

Tại Mát, em thấy phương sai giảm từ \(3{,}88\) xuống \(1{,}35\), tức giảm khoảng \(2{,}53\).

Tại Nóng, em thấy phần giảm nhỏ hơn nhiều so với toàn bộ phương sai.

Tuy nhiên, cách tính con số \(28{,}902\) tại Nóng và lý do phần tương lai được nhân với bình phương hệ số chiết khấu **không rút ra được từ trang chiếu** L05-3-12 một cách trực tiếp.

#### L05-3-13–14 — Điều kiện hội tụ

\[
\sum_{n\ge1}\alpha_n(s)=\infty,\qquad
\sum_{n\ge1}\alpha_n(s)^2<\infty.
\]

Em hiểu điều kiện đầu giữ cho thuật toán còn khả năng sửa những dự báo sai. Điều kiện sau giúp ảnh hưởng tích lũy của nhiễu được kiểm soát.

Bước học nghịch đảo số lần cập nhật thỏa cả hai điều kiện. Bước hằng không thỏa điều kiện thứ hai.

Khi các trạng thái được cập nhật vô hạn lần và những giả thiết cần thiết được bảo đảm, bảng tiến về giá trị thật của chính sách với xác suất một.

Mối liên hệ cụ thể giữa chỉ số \(n\), bộ đếm của từng trạng thái và hai tổng trên **không rút ra được từ trang chiếu** L05-3-13 nếu không tự nối với mã giả.

Em cũng chưa tự giải thích được vì sao bảng so sánh ghi rằng với bước hằng, TD trực tuyến có thể lệch còn kỳ vọng của Monte Carlo tiến về giá trị đúng.

#### L05-3-15 — Phản ví dụ về phương sai

Với bảng dự báo ở Mát bằng không, ở Nóng bằng âm hai mươi, ba kết quả của mục tiêu TD là \(1,2,-8\).

Em tính trung bình có trọng số, rồi tính trung bình bình phương và trừ bình phương trung bình.

\[
\mathbb E[Y\mid\mathrm M]=-1,\qquad
\operatorname{Var}(Y\mid\mathrm M)=17{,}5-1=16{,}5.
\]

Con số này lớn hơn phương sai lợi tức ở Mát. Như vậy, em hiểu kết luận ở trang trước chỉ được bảo đảm khi dùng bảng đúng.

#### L05-3-16 — Vận dụng vào dự báo thời gian về nhà

Em hiểu phần thưởng một chặng là thời gian mới đi thêm. Sai số Monte Carlo so thời gian còn lại thực tế với thời gian dự báo. Sai số TD so thời gian vừa đi cộng dự báo mới với dự báo trước đó.

Tuy nhiên, vì sao bài tập được phép dùng hệ số chiết khấu bằng một trong khi quy ước đầu bài là nhỏ hơn một, **không rút ra được từ trang chiếu** L05-3-16 nếu em chưa tự phân biệt một lượt hữu hạn với giả thiết của định lý hội tụ.

---

## 2. Nhận định chung

**Mạch này đã dạy khá tốt cách tính TD(0). Phần cần cải thiện nhất là giúp sinh viên hiểu vì sao có thể tin vào một mục tiêu được tạo từ một dự báo chưa đúng.**

Ba điểm mạnh nên giữ nguyên là:

- **L05-3-02:** Hai cây chuyển cạnh nhau và chuyển động trên trục số cho thấy một cập nhật thực sự diễn ra như thế nào.
- **L05-3-08–10:** Hai lượt chạy tay liên tục, có tự chuyển, trạng thái kết thúc và lượt bị cắt. Đây là phần có giá trị thực hành cao nhất.
- **L05-3-11–12, L05-3-15:** Phân biệt độ chệch, phương sai lý tưởng và phản ví dụ khi bảng sai. Chuỗi kết quả này đủ sức ngăn sinh viên học thuộc kết luận sai rằng TD luôn tốt hơn Monte Carlo.

Có ba khoảng cách trong lời kể của sinh viên cần xử lý trước.

1. Từ **một nhánh quan sát được** đến **phép cập nhật Bellman theo kỳ vọng**.
2. Từ **bảng giữ cố định để phân tích** đến **bảng được sửa sau mỗi chuyển khi chạy thuật toán**.
3. Từ **hai điều kiện bước học** đến **những gì thực sự xảy ra trong mã giả và hai lượt chạy tay**.

Tôi đã đối chiếu 17 ảnh, các fragment trong `mach.md` và nội dung các mạch liên quan trong `cac-mach-khac.md`. Trang web được dẫn không truy cập được trong lần kiểm tra này. Vì vậy, nhận xét dựa trên bản hiện tại bạn cung cấp, không dựa vào ghi chú diễn giả hay suy đoán về nội dung ẩn.

## 3. Kiểm tra trình tự NT-RL-14

Bộ tài liệu hiện có **72 trang**, gồm 10 trang mở đầu, 21 trang Monte Carlo, 17 trang TD, 16 trang cập nhật theo lô và 8 trang Tổng kết. Bài đã chạm trần. Các đề xuất dưới đây giữ nguyên số trang.

### 3.1. Kiểm theo mười bước của một bài toán

1. **Bài toán — L05-1-05.** Đã xác định được giới hạn của Bài 04, chính sách cố định, không biết hàm động lực và đầu ra cần ước lượng. Mạch 3 kế thừa đúng bài toán này.

2. **Ví dụ — L05-1-06–07.** Xe đua, chính sách chọn đều, hệ số chiết khấu bằng một nửa và hai lượt chung đã được thiết lập. Mạch 3 sử dụng lại đúng dữ liệu.

3. **Ứng dụng — L05-1-09, L05-5-07.** Đã có TD-Gammon và nguồn Tesauro. L05-3-05 có liên hệ trở lại ứng dụng này.

4. **Tính chất — L05-2-01–05.** Mạch chính đã xây dựng tính chất của lợi tức sau lần ghé. Mạch 3 không cần lặp lại phần này.

5. **Ý tưởng và một cập nhật tính tay — L05-2-06–09.** Mạch chính đã hoàn thành. Vòng cải tiến TD cũng có cập nhật tính tay rõ ở L05-3-02.

6. **Thuật toán — L05-2-10, L05-3-07.** Có listing và hàm con đặt tên. Phần TD có tô dòng thay đổi, đúng vai trò của thuật toán cải tiến.

7. **Chạy tay hiện dần rồi cài đặt — L05-3-08–10.** Đúng thứ tự. Các hàng của lượt 1 và lượt 2 thực sự có fragment. Không có đoạn mã trên trang cài đặt.

8. **Đánh giá — L05-3-11–14.** Có độ chệch, phương sai, hội tụ và chi phí. Còn thiếu đường nối trực quan từ kỳ vọng mục tiêu đến điểm bất động và từ điều kiện bước học đến listing.

9. **Cải tiến — L05-3-01 và L05-4-01.** Cả hai đều xuất phát từ giới hạn có số liệu. Monte Carlo không cập nhật lần nào dưới chính sách không kết thúc. Đảo hai lượt làm giá trị Nóng của TD trực tuyến lệch \(1{,}36\). Đây là cấu trúc tốt.

10. **Câu hỏi và bài tập — L05-3-15–16, L05-4-13–15.** Mạch 3 có câu hỏi nhanh và bài tập không kèm lời giải. Bài tập tổng hợp và lời giải đặt cuối mạch nội dung cuối, đúng yêu cầu.

### 3.2. Những chỗ lệch trình tự cần trừ điểm

**L05-3-02 → L05-3-07 — Mạch dẫn dắt.**

Sau khi sinh viên vừa hiểu cách cập nhật một bước, phải đi qua định nghĩa sai số, hai trang bootstrap và một mệnh đề tổng chiết khấu trước khi thấy thuật toán.

Trong đó, L05-3-06 là một kết quả toán học đáng giữ, nhưng nó đổi chế độ làm việc của bảng đúng lúc sinh viên đang cố hiểu cách cập nhật trực tuyến.

Đề xuất chuyển L05-3-06 xuống sau L05-3-10. Khi ấy sinh viên đã biết bảng thay đổi ra sao và có đủ dữ kiện để hiểu ý nghĩa của giả thiết giữ bảng cố định.

**L05-3-12 → L05-3-15 — Mạch dẫn dắt.**

Phản ví dụ phương sai nằm cách định lý phương sai hai trang. Sinh viên phải giữ trong trí nhớ điều kiện quan trọng nhất của định lý trong lúc chuyển sang hội tụ và bảng so sánh.

Đưa L05-3-15 ngay sau L05-3-12. Khi đó câu hỏi nhanh trở thành phép kiểm tra trực tiếp phạm vi của định lý.

**L05-3-13–14 — Mạch dẫn dắt.**

Hai điều kiện Robbins–Monro xuất hiện ở trang hội tụ, còn trường hợp cụ thể thỏa điều kiện lại nằm ở cuối trang so sánh.

Chuyển câu về \(1/n\) và bước hằng sang chính L05-3-13. Trang so sánh chỉ cần nhắc kết quả.

### 3.3. Thứ tự đề xuất, giữ nguyên 17 trang

- **Động cơ và ý tưởng:** L05-3-00 → 01 → 02 → 03.
- **Bootstrap và ứng dụng:** L05-3-04 → 05.
- **Thuật toán và thực hành:** L05-3-07 → 08 → 09 → 10.
- **Quan hệ với Monte Carlo:** L05-3-06.
- **Đánh giá:** L05-3-11 → 12 → 15 → 13 → 14.
- **Bài tập:** L05-3-16.

Thứ tự này tạo một diễn tiến dễ kể lại hơn. Sinh viên học cách làm, nhìn thấy kết quả, sau đó mới phân tích vì sao cách làm ấy có thể đúng và khi nào cần thận trọng.

---

## 4. Góp ý theo từng nhóm trang

### 4.1. L05-3-00 — Trang tiêu đề mạch đang làm quá nhiều việc

**Tiêu chí bị trừ: Ý đồ của mạch, Trực quan hóa.**

Năm dòng hiện tại đúng về nội dung nhưng dài, chứa cả giả thiết, kết luận định lý và tên điều kiện hội tụ. Riêng phần chữ bên dưới tiêu đề có khoảng 87 đơn vị theo cách đếm sơ bộ, vượt xa mật độ của một trang từ khóa.

Dòng cuối còn có nguy cơ khiến sinh viên hiểu rằng chỉ cần bước học giảm đủ chậm là đủ. Hai điều kiện Robbins–Monro cùng kiểm soát cả việc giảm quá nhanh lẫn giảm quá chậm.

**Đề xuất thay bằng bốn dòng khóa:**

- TD(0) cập nhật sau mỗi chuyển.
- Mục tiêu bootstrap dùng dự báo kế tiếp.
- Sai số TD liên hệ với sai số Monte Carlo.
- Độ chệch, phương sai và điều kiện hội tụ.

Giữ nguyên số và tên mạch. Không thêm câu dẫn hay câu luận điểm.

### 4.2. L05-3-01 — Làm nổi bật con số dẫn đến cải tiến

**Tiêu chí bị trừ: Ý đồ của mạch, Trực quan hóa.**

Hình đã có đủ dữ kiện, nhưng sinh viên phải tự đếm số lần cập nhật. Trong khi đó, phần chữ bên phải dành nhiều diện tích cho giá trị của chính sách phụ.

Cụm “không có lợi tức nào” trong hình dưới dễ làm em hiểu lầm rằng quá trình tiếp diễn không có lợi tức xác định. Với chiết khấu nhỏ hơn một và thưởng bị chặn, lợi tức vô hạn vẫn có nghĩa.

**Hình đề xuất**

Giữ hai dải thời gian và đặt số lần ghi bảng ở cuối mỗi hàng.

- Lượt 1, Monte Carlo ghi **2 ô sau 4 chuyển**.
- Lượt 1, TD ghi **4 lần trong 4 chuyển**.
- Dưới \(\pi_1\), Monte Carlo ghi **0 lần**.
- Đến giới hạn quan sát, TD ghi **\(L\) lần** nếu đã quan sát đủ \(L\) chuyển.

Ở hàng Monte Carlo phía dưới, thay nhãn bằng “Chưa quan sát đủ lợi tức”.

Giữ \(\pi_1\) như trường hợp giới hạn của chính xe đua. Không cần tính tay giá trị của chính sách này lần nữa.

**Câu đề xuất trên trang**

> Dưới \(\pi_1\), xe không bao giờ Quá nhiệt. Monte Carlo chờ hết lượt nên không cập nhật lần nào.

Nếu giữ cặp giá trị \(7/2,5/2\), nên chú thích đây là giá trị đúng dùng để đối chiếu. Mục đích chính của hình vẫn là thời điểm cập nhật.

### 4.3. L05-3-02 — Trang quan trọng nhất của cả mạch

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán.**

Trang này có nền tảng trực quan tốt nhất nhưng còn bỏ phí sự khác nhau giữa \(3/2\) và \(2\).

Sinh viên lần đầu nhìn hình dễ nghĩ rằng hai cách tính đang cố cho cùng một kết quả số và một bên đã tính sai.

Cần giúp sinh viên phân biệt ba đối tượng.

- \(3/2\) là trung bình của tất cả mục tiêu có thể nhận từ bảng hiện tại.
- \(2\) là một mục tiêu lấy mẫu.
- \(1\) là dự báo mới sau khi cập nhật với bước học một nửa.

**Hình đề xuất**

Giữ hai cây, nhưng sửa phần dưới thành một trục số chung từ 0 đến 2.

- Chấm xanh lục tại 0 biểu diễn dự báo cũ.
- Chấm vàng tại 1 biểu diễn dự báo sau cập nhật.
- Vạch đứng nét đứt tại \(3/2\) biểu diễn trung bình của các mục tiêu.
- Chấm tím tại 2 biểu diễn mục tiêu vừa quan sát.
- Mũi tên từ 0 đến 1 cho thấy chỉ đi nửa đường tới 2.

Trên cây trái, ghi **“Biết mô hình, xét mọi nhánh”**. Trên cây phải, ghi **“Quan sát một nhánh”**.

Điều này cũng giải quyết một mâu thuẫn bề ngoài với L05-1-06. Hàm động lực bị che đối với tác tử, còn cây đầy đủ chỉ dành cho người học đối chiếu.

**Trình tự bấm đề xuất**

1. Làm nổi bật nhánh Mát → Nóng, thưởng \(+2\).
2. Đọc ô Nóng bằng 0 và tạo mục tiêu 2.
3. Đặt mục tiêu 2 và trung bình \(3/2\) trên cùng trục.
4. Dịch dự báo từ 0 đến 1 và ghi ô Mát.

**Câu nên ưu tiên giữ trên mặt trang**

> Một chuyển cho một mẫu của cập nhật Bellman. TD dùng dự báo kế tiếp thay phần lợi tức chưa quan sát.

Câu này nối trực tiếp tính chất đã học với thuật toán sắp trình bày.

### 4.4. L05-3-03 — Tách rõ mục tiêu, sai số và lượng thực sự sửa

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Cách đánh số ba số hạng giúp sinh viên đọc công thức, nhưng công thức cập nhật nằm bên trái trong khi định nghĩa đại lượng phải tính trước lại nằm bên phải.

Ngoài ra, ví dụ chọn dự báo cũ bằng không nên mục tiêu và sai số đều bằng \(3/2\). Hai khái niệm mới có cùng giá trị số ngay ở ví dụ định nghĩa.

**Đề xuất**

Giữ lượt chuyển Nóng → Mát nhưng trình bày theo chiều đọc.

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),
\qquad
\delta_t=Y_t-V(S_t).
\]

Bên dưới là trục số nối dự báo cũ, dự báo mới và mục tiêu với ba nhãn tương ứng.

Đến L05-3-08, khi xuất hiện hàng \(t=2\), làm nổi bật đồng thời bốn đại lượng:

- Dự báo cũ bằng \(1\).
- Mục tiêu bằng \(19/8\).
- Sai số bằng \(11/8\).
- Lượng tăng thực tế bằng \(11/16\).

Đây là hàng đầu tiên trong ví dụ phân biệt rõ cả bốn đại lượng.

**Phi ví dụ nên dùng ngay trên hàng đó**

Nếu lấy \(19/8\) làm sai số thì đã quên trừ dự báo cũ. Phi ví dụ này chỉ vi phạm một thuộc tính của định nghĩa sai số.

Có thể thay câu “Dự báo dịch theo dấu của sai số” bằng:

> Sai số đo khoảng cách có dấu tới mục tiêu. Bước học quyết định phần được sửa.

### 4.5. L05-3-04–05 — Bootstrap đã có cặp ví dụ tốt, cần khai thác thêm

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Trực quan hóa.**

L05-3-04 còn nhiều khoảng trắng. L05-3-05 lại có hình minh họa tốt nhưng lặp lại bằng chữ phần lớn điều hình đã giải thích.

Một điểm dễ gây nhầm là sinh viên có thể hiểu bootstrap nghĩa là mục tiêu có cộng một số khác không.

**Đề xuất cho L05-3-04**

Giữ định nghĩa, đồng thời vẽ hai đường tạo mục tiêu trên cùng lần chuyển đầu tiên của lượt 1.

- Nhánh Monte Carlo tiếp tục đi qua các phần thưởng còn lại và kết thúc ở \(7/4\).
- Nhánh TD dừng sau \(+2\), đọc ô Nóng đang học bằng 0, kết thúc ở mục tiêu \(2\).

Khoanh riêng ô Nóng bằng 0 và đặt chú thích “Ô đang học”.

Điểm sinh viên cần hiểu là **đọc một dự báo hiện bằng 0 vẫn là bootstrap**.

**Đề xuất cho L05-3-05**

Giữ cặp ví dụ đang có.

- \(t=1\) đọc ô Mát vừa học.
- \(t=3\) dùng giá trị kết thúc cố định.

Cặp này có tác dụng kiểm tra đúng một thuộc tính quan trọng của định nghĩa. Bên phải không còn phụ thuộc vào một ô đang học.

Để liên hệ thực tế có ngữ cảnh, thay câu cuối bằng:

> Trong backgammon, TD-Gammon dùng dự báo ở thế cờ kế tiếp để sửa dự báo hiện tại.

Nguồn Tesauro đã có ở L05-5-07. Không cần trình bày thêm một thuật toán chơi cờ.

### 4.6. L05-3-06 — Hình triệt tiêu chính xác nhưng cần chỉ rõ phạm vi sử dụng

**Tiêu chí bị trừ: Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Đây là một hình chứng minh tốt. Ba cặp số trái dấu và các cung nối khiến sinh viên nhìn được bản chất của phép rút gọn.

Vấn đề là bảng \((1;-5)\) xuất hiện đột ngột sau các cập nhật từ bảng 0. Lúc này sinh viên dễ tưởng rằng đây là kết quả của một lượt TD vừa được bỏ qua.

**Đề xuất đổi tiêu đề**

> Khi giữ nguyên bảng, các dự báo trung gian triệt tiêu

**Đề xuất sửa hình**

- Đặt bảng \((1;-5)\) ở góc trên với chú thích “Bảng chọn để kiểm tra”.
- Giữ nguyên các màu phần thưởng và dự báo.
- Cho hiện lần lượt bốn ô, rồi mới hiện các cung triệt tiêu.
- Khi một cặp được triệt tiêu, làm mờ hai số tương ứng.
- Cuối cùng chỉ để nổi phần thưởng chiết khấu, dự báo ban đầu và giá trị kết thúc.

**Điểm nên bổ sung sau khi chuyển trang này xuống sau L05-3-10**

Dùng chính tự chuyển đầu lượt 2 làm phi ví dụ cho điều kiện giữ cùng bảng.

Ở lượt 2, mục tiêu của lần chuyển đầu đọc \(27/16\). Sang lần chuyển kế tiếp, dự báo Mát đem trừ đã là \(113/64\). Hai số này không bằng nhau.

Do đó cặp số hạng tương ứng còn dư

\[
\frac12\left(\frac{27}{16}-\frac{113}{64}\right)
=-\frac5{128}.
\]

Đây là một minh họa đặc biệt hiệu quả vì dùng đúng dữ liệu sinh viên vừa tính. Chỉ cần khoanh hai ô và nối chúng bằng nét đứt có dấu khác nhau. Không cần đưa thêm cả phép tính tổng lên trang.

Tôi đã kiểm lại rằng tổng sai số TD chiết khấu trực tuyến của lượt 2 bằng \(-285/128\), còn sai số Monte Carlo so với bảng đầu lượt bằng \(-280/128\). Chênh lệch đúng bằng phần dư trên.

### 4.7. L05-3-07 — Listing cần chỉ rõ vòng lặp và phần thay đổi

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Có ba điểm cần chỉnh.

- Dòng 6 đặt điều kiện dừng và tăng thời gian trên cùng một dòng, gây khó đọc khi chuyển thành chương trình.
- Bước học hằng được nêu như đầu vào tùy chọn nhưng chưa thể hiện trong chữ ký thủ tục.
- Chú thích “dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH” chưa thật sát listing L05-2-10. Thủ tục cũ không tách riêng dòng tính sai số và không có nhánh chọn bước hằng.

**Đề xuất mã giả cho cột trái**

```text
TD(0)(π, γ, M, L, α tùy chọn)
  V(s) ← 0, N(s) ← 0 với mọi s
  lặp M lần
    quan sát s
    lặp tối đa L lần
      chọn a theo π tại s
      quan sát r, s′
      CẬP-NHẬT-TD(s, r, s′)
      nếu s′ kết thúc thì thoát vòng trong
      s ← s′
  trả (V, N)
```

**Cột phải**

```text
CẬP-NHẬT-TD(s, r, s′)
  nếu s′ kết thúc thì Y ← r
  nếu không thì Y ← r + γ·V(s′)
  δ ← Y − V(s)
  N(s) ← N(s) + 1
  nếu có α hằng thì β ← α
  nếu không thì β ← 1/N(s)
  V(s) ← V(s) + β·δ
```

Có thể dùng cùng tên \(\alpha\) cho bước học hiện tại và phân biệt tham số hằng bằng tên `α_hằng` để tránh phát sinh ký hiệu toán học mới.

Hai cột vẫn dưới giới hạn dòng.

**Cách tô đề xuất**

Chỉ tô những thao tác thể hiện bản chất cải tiến:

- Quan sát một chuyển rồi cập nhật ngay.
- Tạo mục tiêu từ phần thưởng và dự báo kế tiếp.
- Tiếp tục từ trạng thái vừa đến.

Những dòng tăng bộ đếm và sửa dự báo để nền thông thường. Sinh viên cần nhận ra phần nào được kế thừa từ Monte Carlo.

### 4.8. L05-3-08–09 — Chạy tay đúng, cần làm hiện quá trình truyền thông tin

**Tiêu chí bị trừ: Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Tôi đã kiểm lại cả bảy lần chuyển. Các mục tiêu, sai số, giá trị cập nhật và sai số tuyệt đối cuối hai lượt đều đúng.

Các fragment cũng đúng thứ tự. Điểm yếu nằm ở việc sinh viên đang phải đọc diễn biến qua nhiều phân số tương đối nhỏ.

#### L05-3-08 — Cho thấy giá trị vừa ghi được đọc lại

Giữ bảng chạy tay, thêm một dải nhỏ biểu diễn hai ô giá trị ở phía trên bảng hoặc thay phần câu dẫn.

Mỗi lần bấm chỉ đổi ô vừa được ghi.

\[
(0;0)
\to(1;0)
\to(1;3/4)
\to(27/16;3/4)
\to(27/16;-37/8).
\]

Dải này nên được thực hiện bằng **một bảng hai ô thay đổi theo fragment**, tránh đặt cả chuỗi trên mặt trang.

Mỗi lần bấm thực hiện đồng thời ba việc.

1. Làm nổi ô được đọc trong bảng cũ.
2. Hiện hàng tính toán.
3. Làm nổi ô được ghi trong bảng mới.

Bên cạnh giá trị có thể đặt bộ đếm bằng chữ số nhỏ trong cùng ô. Sau lượt 1, hai bộ đếm đều bằng 2.

#### L05-3-09 — Phải xác định rõ khoản phạt thuộc lượt nào

Câu hiện tại “Phần thưởng −10 tới Mát qua giá trị Nóng ở hàng 2” có thể khiến sinh viên nghĩ khoản phạt ở cuối lượt 2 đã tác động ngược về hàng trước đó.

Thực ra, ở hàng \(t=1\), TD đang đọc giá trị Nóng bằng \(-37/8\) được ghi từ **cuối lượt 1**.

Đề xuất thay bằng:

> Khoản phạt cuối lượt 1 làm giảm dự báo ở Nóng. Sang lượt 2, dự báo ấy kéo giá trị Mát xuống.

**Hình đề xuất**

Vẽ mũi tên cong từ ô Nóng cuối lượt 1 sang số \(-37/8\) trong mục tiêu hàng thứ hai của lượt 2. Khi bấm hiện hàng này, làm nổi hai đầu mũi tên.

Sau lượt 2, hai bộ đếm là 4 và 3. Đây là dữ kiện có ích để liên hệ với bước học theo trạng thái và mạch cập nhật theo lô.

#### Bảng so sánh cuối L05-3-09

Giữ các con số hiện tại nhưng đổi tiêu đề thành **“Sai số tuyệt đối sau hai lượt, với hai cách chọn bước học”**.

Kết quả này minh họa hai cấu hình cụ thể. Cả quy tắc tạo mục tiêu, số lần cập nhật và bước học đều khác nhau. Không thể dùng nó để tách riêng hiệu quả của mục tiêu TD.

### 4.9. L05-3-10 — Trang cài đặt nên giữ nguyên ba trường hợp

**Tiêu chí bị trừ nhẹ: Trực quan hóa.**

Ba trường hợp được chọn rất đúng. Đặc biệt, phân biệt trạng thái kết thúc thật sự với điểm cắt quan sát là một kiến thức cài đặt cần thiết.

Phần hình và phần chữ hiện lặp gần hết thông tin của nhau.

**Đề xuất**

Dùng ba hàng trải hết chiều ngang, mỗi hàng có hình chuyển trạng thái, ô được đọc và kết quả tạo mục tiêu.

- Kết thúc thật sự — ô cố định bằng 0.
- Tự chuyển — ô có giá trị trước khi ghi.
- Hết ngân sách quan sát — ô vẫn đang học.

Đưa lời giải thích vào từng hàng. Chỉ giữ một câu ở cuối:

> Chỉ trạng thái kết thúc có giá trị tiếp nối cố định bằng 0.

Không cần thêm mã cài đặt.

### 4.10. L05-3-11 — Phân biệt ba loại sai lệch

**Tiêu chí bị trừ: Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hình phóng đại độ chệch \(3/34\) rất tốt. Đây là một trong những hình nên giữ của mạch.

Tuy nhiên, hai công thức đang dùng ba mốc khác nhau mà chưa gọi tên đủ rõ.

- Dự báo hiện tại \(V(s)\).
- Mục tiêu trung bình \((T_\pi V)(s)\).
- Giá trị đúng \(v_\pi(s)\).

**Đề xuất sửa hình**

Trên chính trục hiện có, đặt ba mốc có tên thống nhất.

- \(0\) — dự báo hiện tại.
- \(24/17\) — giá trị đúng.
- \(3/2\) — trung bình mục tiêu.

Vẽ hai ngoặc có màu khác nhau.

- Ngoặc từ 0 đến \(3/2\) mang nhãn “Sai số TD trung bình”.
- Ngoặc từ \(24/17\) đến \(3/2\) mang nhãn “Độ chệch mục tiêu”.

Phần thay số ở bên phải nên có hai dòng dẫn nhỏ từ cây chuyển ở Mát.

- Về Mát có xác suất \(1/2+1/4=3/4\).
- Sang Nóng có xác suất \(1/4\).

**Ý tưởng chứng minh nên hiện bằng một phép trừ**

\[
\mathbb E_\pi[Y_t\mid s]-v_\pi(s)
=(T_\pi V)(s)-(T_\pi v_\pi)(s).
\]

Hai biểu thức có cùng phần thưởng kỳ vọng, nên phần thưởng bị triệt tiêu. Chỉ còn sai số ở các trạng thái kế tiếp.

Nên thay một phần diễn giải hiện tại bằng dòng này, kết hợp trong cùng khối công thức để giữ giới hạn hai công thức hiển thị.

### 4.11. L05-3-12 — Cho sinh viên thấy phần ngẫu nhiên nào đã được loại bỏ

**Tiêu chí bị trừ: Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Biểu đồ thanh chồng thể hiện tốt kết quả định lượng. Điểm chưa rõ là tại sao có quyền tách phương sai như vậy.

Sinh viên cần nhìn thấy điều gì còn ngẫu nhiên sau khi đã biết chuyển đầu.

**Hình đề xuất**

Thay một phần diện tích biểu đồ hiện tại bằng một cây nhỏ của Mát với ba nhánh.

- Chậm về Mát, xác suất \(1/2\), thưởng \(+1\).
- Nhanh về Mát, xác suất \(1/4\), thưởng \(+2\).
- Nhanh sang Nóng, xác suất \(1/4\), thưởng \(+2\).

Ở cuối mỗi nhánh vẽ một đám đường đi tương lai màu xám.

Khi bấm, thay mỗi đám đường đi bằng một chấm đại diện cho giá trị đúng của trạng thái vừa tới. Đó là lúc sinh viên nhìn thấy phương sai của phần tương lai đã bị loại bỏ.

Sau đó mới hiện hai thanh phương sai đang có.

**Câu trực giác đề xuất**

> Khi biết phần thưởng và trạng thái kế tiếp, tính Markov cho phép thay phần tương lai bằng kỳ vọng của nó.

Trong công thức, đặt ngoặc dưới phần có \(\gamma^2\) với chú thích “Phương sai còn lại sau bước đầu”.

Con số \(28{,}902\) nên được gọi rõ là phương sai lợi tức tại Nóng, tính từ mô hình thật để đối chiếu, tương tự cách L05-2-15 giới thiệu \(3{,}882\) ở Mát.

Không cần trình bày lại toàn bộ phép giải hệ mômen trên trang này.

### 4.12. L05-3-15 — Đưa phản ví dụ sát định lý

**Tiêu chí bị trừ: Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là một câu hỏi nhanh tốt, có đúng cấu trúc phản ví dụ trên cùng bài toán.

Ba phương án cũng có ý nghĩa sư phạm.

- \(0{,}25\) là phương sai mục tiêu khi bảng bằng không tại Mát và Nóng.
- \(1{,}35\) là phương sai mục tiêu lý tưởng.
- \(16{,}5\) là phương sai với bảng sai đã cho.

Nên tận dụng ba phương án này khi giải.

**Đề xuất fragment**

1. Hiện ba mục tiêu \(1,2,-8\).
2. Hiện kỳ vọng và mômen bậc hai.
3. Hiện phương sai và lời giải.

Bản hiện tại dùng chung một lần bấm cho cả ba điều trên. Sinh viên chưa có khoảng dừng để tự kiểm phép tính trung gian.

Có thể giữ nguyên phép tính và thay câu giải bằng:

> Lời giải: c. Dự báo Nóng quá thấp làm mục tiêu phân tán mạnh hơn lợi tức.

Sau đó chuyển sang trang hội tụ. Lúc này sinh viên đã có một lý do cụ thể để quan tâm liệu bảng sai có dần được sửa đúng hay không.

### 4.13. L05-3-13 — Hội tụ cần nối với bộ đếm và điểm bất động

**Tiêu chí bị trừ: Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Đây là trang cần sửa nhiều nhất về lập luận.

Cả hai điều kiện Robbins–Monro đều đã có, nhưng cách ghi “đi đủ xa” và “nhiễu tắt dần” chưa giúp sinh viên xác định phải kiểm điều gì trong chương trình.

Ngoài ra, “mọi ô cập nhật vô hạn lần” có thể khiến sinh viên hiểu cả ô Quá nhiệt cũng cần được cập nhật, trái với cách xử lý trạng thái kết thúc ở L05-3-10.

**Đề xuất nội dung**

> **Giả thiết:** Giữ giả thiết chung. Mỗi trạng thái chưa kết thúc được cập nhật vô hạn lần theo chính sách cố định.

Đặt tên Robbins–Monro ngay trước hai tổng và xác định \(n\) là lần cập nhật thứ \(n\) của chính trạng thái \(s\).

\[
\underbrace{\sum_n\alpha_n(s)=\infty}_{\text{còn khả năng sửa sai}},
\qquad
\underbrace{\sum_n\alpha_n(s)^2<\infty}_{\text{kiểm soát nhiễu}}.
\]

Bên dưới, dùng cùng một khối công thức để nối kỳ vọng, điểm bất động và kết luận.

\[
\mathbb E_\pi[\delta_t\mid s]=0
\iff T_\pi V=V\ \text{tại mọi }s
\iff V=v_\pi.
\]

Khi biên tập công thức chính thức, lượng từ “mọi \(s\)” cần áp dụng cho cả điều kiện sai số trung bình bằng không.

**Ví dụ và phi ví dụ của điều kiện bước học**

- \(1/n\) thỏa cả hai điều kiện.
- \(1/2\) thỏa điều kiện thứ nhất nhưng vi phạm điều kiện thứ hai.

Đây là cặp ví dụ và phi ví dụ rất gọn, vi phạm đúng một thuộc tính.

Có thể trình bày chúng bằng hai hàng đối chiếu dưới hai tổng, thay cho câu hiện nằm cuối L05-3-14.

Cần giữ rõ kết luận hội tụ hầu chắc chắn và ý tưởng chứng minh dựa trên tính co cùng xấp xỉ ngẫu nhiên. Không cần định nghĩa lại tính co, cũng không nên để phép tìm điểm bất động thay thế toàn bộ lập luận hội tụ.

Nếu bước học được phép phụ thuộc dữ liệu, cần bảo đảm việc chọn bước học phù hợp với giả thiết của định lý, chẳng hạn chọn trước khi thấy phần thưởng và trạng thái kế tiếp của mẫu hiện tại.

### 4.14. L05-3-14 — Bảng so sánh cần chính xác hơn ở bốn hàng

**Tiêu chí bị trừ: Ý đồ của mạch, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Đây là trang sinh viên có khả năng chụp lại để ôn thi. Mỗi ô cần tự đủ nghĩa.

**Hàng mục tiêu**

Ô TD đang ghi “bootstrap” không điều kiện, trong khi L05-3-05 vừa có một phi ví dụ.

Đổi thành “bootstrap khi phần tiếp nối dùng ô đang học”.

**Hàng phương sai**

Cụm “cả phần còn lại” chưa nói rõ đại lượng được so sánh.

- Monte Carlo dùng phương sai của lợi tức.
- TD có phương sai không lớn hơn phương sai lợi tức khi bảng đúng.

**Hàng chi phí**

Cả hai phương pháp đều có thể ghi \(O(1)\) cho một thao tác sửa ô. Tuy nhiên, cách ghi hiện tại dễ làm sinh viên quên chi phí chuẩn bị lợi tức của Monte Carlo.

Nên phân biệt ba đại lượng bằng hai hàng ngắn.

- Chi phí xử lý một lượt dài \(T\) đều là \(O(T)\).
- Bộ nhớ ngoài bảng giá trị và bảng đếm là \(O(T)\) đối với listing Monte Carlo hiện tại và \(O(1)\) đối với TD trực tuyến.

**Hàng bước hằng**

Cụm “kỳ vọng về \(v_\pi\)” và “trực tuyến có thể lệch” quá cô đọng. Chúng cũng dễ bị đọc thành so sánh phương sai hoặc hội tụ hầu chắc chắn.

Nên viết rõ rằng với mẫu lần ghé đầu độc lập, kỳ vọng của ước lượng Monte Carlo tiến về giá trị đúng, còn TD trực tuyến với bước hằng không có bảo đảm hội tụ của định lý vừa nêu.

Nếu muốn giữ kết luận cụ thể về độ chệch của TD trực tuyến với bước hằng, cần có một lập luận hoặc kết quả minh họa phù hợp trên mặt trang.

**Câu kết đề xuất cho mạch**

> TD cập nhật ngay từ từng chuyển. Vì mục tiêu đọc bảng đang thay đổi, kết quả hữu hạn có thể phụ thuộc thứ tự dữ liệu.

Câu này đồng thời chuẩn bị cho L05-4-01. Con số \(1{,}36\) nên dành cho đầu mạch 4 như hiện tại.

### 4.15. L05-3-16 — Bài tập vận dụng tốt, cần khoanh phạm vi

**Tiêu chí bị trừ nhẹ: Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đề bài thích hợp để kiểm xem sinh viên có hiểu ý nghĩa của sai số hay chỉ quen thay số trên xe đua.

Nên giữ bài lái xe về nhà dưới dạng bài tập vận dụng. Không đưa lời giải lên trang, không biến nó thành ví dụ tính tay thứ hai của phần giảng.

**Đề xuất sửa câu mở đầu**

> Lượt này kết thúc sau năm chặng. Mỗi phần thưởng là thời gian đi thêm, tính bằng phút. Trong bài tập này, \(\gamma=1\).

Đổi tên hai cột thành “Thời gian đã đi” và “Dự báo thời gian còn lại”, ghi đơn vị phút ở tiêu đề chung.

Đề bài nên gọi lại trực tiếp tính chất cần kiểm:

> Giữ nguyên bảng dự báo. Kiểm tra tổng năm sai số TD có bằng sai số Monte Carlo lúc rời văn phòng hay không.

Sinh viên có thể làm bài dù không nhớ số hiệu mệnh đề. Số hiệu học thuật nếu cần tra cứu có thể giữ trong ghi chú.

---

## 5. Kiểm riêng khung giới thiệu khái niệm mới

### Mục tiêu TD và sai số TD — L05-3-02–03, L05-3-08

- **Định nghĩa:** Đã có, nhưng nên viết trực tiếp công thức mục tiêu trước công thức sai số.
- **Ví dụ:** Đã có hai lần chuyển đầu.
- **Phi ví dụ:** Còn thiếu trường hợp phân biệt mục tiêu với sai số khi dự báo cũ khác không.
- **Tính chất:** Có ở L05-3-06 và L05-3-11.
- **Liên hệ thực tế:** Có qua TD-Gammon tại L05-3-05.

**Điểm trừ — Hiểu trực quan thuật toán.** Bổ sung phi ví dụ ngay trên hàng \(t=2\) ở L05-3-08 bằng một lần bấm.

### Mục tiêu bootstrap — L05-3-04–05

Khung này hoàn chỉnh nhất trong mạch. Định nghĩa, ví dụ, phi ví dụ, điều kiện và liên hệ thực tế đều đã có.

**Điểm trừ nhẹ — Trực quan hóa.** Tận dụng trường hợp ô đang học bằng không để phân biệt giá trị số bằng không với ô cố định ở trạng thái kết thúc.

### Mục tiêu một bước lý tưởng — L05-3-12, L05-3-15

Đã có định nghĩa, tính chất, số liệu và phản ví dụ.

**Điểm trừ — Mạch dẫn dắt.** Đặt phản ví dụ liền sau định lý. Dùng cùng cây ba nhánh của Mát để người học thấy chỉ có bảng dự báo thay đổi.

### Điều kiện Robbins–Monro — L05-3-13–14

Đã có hai tổng, kết luận và trường hợp \(1/n\). Tên điều kiện, ví dụ và phi ví dụ đang phân tán.

**Điểm trừ — Từ lý thuyết đến thuật toán.** Gom vào trang hội tụ, chỉ rõ số lần cập nhật của từng trạng thái. Liên hệ với lựa chọn bước hằng để chạy tay và bước giảm dần để có bảo đảm hội tụ.

### Tên gọi và thuật ngữ — L05-3-00–14

Mạch trước đã giới thiệu tên tiếng Anh của sai phân thời gian, bước học và mục tiêu cập nhật. Không cần lặp lại mọi tên trong mạch 3.

Hai chỗ đáng làm rõ là tên TD(0) và Robbins–Monro. Có thể giải thích TD(0) trong một dòng ngắn ở L05-3-02 rằng đây là phương pháp TD một bước, chỉ sửa ô vừa rời trong cập nhật đó. Không cần mở rộng sang cả họ thuật toán khác.

---

## 6. Kiểm tra tính đúng và ranh giới kết luận

### Các kết quả số đã kiểm lại

- **L05-3-02–03:** Mục tiêu đầu bằng \(2\), giá trị Mát mới bằng \(1\), giá trị Nóng mới bằng \(3/4\).
- **L05-3-06:** Bốn sai số chiết khấu cộng thành \(3/4\).
- **L05-3-08–09:** Cả bảy hàng chạy tay đúng. Sai số tuyệt đối của TD sau hai lượt xấp xỉ \(0{,}6852\) và \(2{,}3713\).
- **L05-3-11:** Độ chệch tại Mát từ bảng 0 bằng \(3/34\).
- **L05-3-12:** Phương sai mục tiêu lý tưởng xấp xỉ \(1{,}3478\) và \(26{,}8529\). Phương sai lợi tức xấp xỉ \(3{,}8820\) và \(28{,}9019\). Các thanh chồng và số làm tròn đúng.
- **L05-3-15:** Kỳ vọng bằng \(-1\), mômen bậc hai bằng \(17{,}5\), phương sai bằng \(16{,}5\).

Không phát hiện sai số tính toán trong các kết quả chính.

### Những điều kiện cần giữ khi biên tập

**L05-3-01, L05-3-06, L05-3-10 — Liên kết ví dụ–toán.**

Phân biệt rõ ba trường hợp. Lượt kết thúc có lợi tức hoàn chỉnh. Quá trình tiếp diễn với chiết khấu có thể có lợi tức hữu hạn dù không kết thúc. Điểm cắt quan sát không tự biến trạng thái thành trạng thái kết thúc.

**L05-3-11–13 — Cân bằng trực giác–chứng minh.**

Kế thừa giả thiết chung tại L05-1-02 về môi trường Markov hữu hạn, phần thưởng bị chặn, động lực không đổi và hệ số chiết khấu nhỏ hơn một. Phải nêu rõ chính sách cố định, độ phủ các trạng thái cần học và điều kiện bước học theo trạng thái khi phát biểu hội tụ.

Không cần đòi mọi lượt TD kết thúc tự nhiên. Điều đó sẽ làm mất chính lợi ích mà L05-3-01 đang giới thiệu.

**L05-3-09, L05-3-12, L05-3-14–15 — Ý đồ của mạch.**

Duy trì ranh giới giữa ba cách so sánh.

- Chạy trực tuyến trên hai lượt cho thấy kết quả phụ thuộc trạng thái và cấu hình cập nhật.
- Phương sai mục tiêu lý tưởng được bảo đảm không lớn hơn phương sai lợi tức.
- Nghiệm theo lô ở mạch 4 phụ thuộc tập dữ liệu. Hai lượt xe đua cho Monte Carlo lần ghé đầu gần giá trị đúng hơn TD, còn ví dụ A–B cho thấy lợi ích của việc tận dụng các mẫu chung trong điều kiện Markov.

Không nên đưa hai kết quả theo lô sang mạch 3 để chứng minh ưu thế của phương pháp nào. Chúng thuộc đúng vị trí ở mạch 4.

## 7. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ đủ thời gian cho một vòng biên tập, tôi đề xuất làm theo thứ tự sau.

1. **L05-3-02, L05-3-11, L05-3-13.** Nối một mẫu chuyển, kỳ vọng Bellman và điểm bất động. Đây là thay đổi có ảnh hưởng lớn nhất đến khả năng tự kể lại lý do TD hoạt động.
2. **L05-3-06, L05-3-08–09.** Phân biệt bảng cố định trong chứng minh với bảng thay đổi khi chạy thuật toán. Dùng tự chuyển ở lượt 2 làm đối chứng.
3. **L05-3-07–09.** Làm rõ vòng lặp, hiện hai ô giá trị và bộ đếm sau mỗi lần bấm, xác định khoản phạt đến từ lượt 1.
4. **L05-3-12–15.** Đặt phản ví dụ sát định lý phương sai và đặt hai lịch bước học sát định lý hội tụ.
5. **L05-3-00, L05-3-01, L05-3-14.** Rút gọn trang tiêu đề, làm nổi số lần ghi bảng và sửa các ô so sánh chưa đủ nghĩa.

Tất cả có thể thực hiện trong 17 trang hiện có. Các câu và hình đề xuất chủ yếu thay thế nội dung cũ. Khi dựng lại, cần chạy bộ kiểm mật độ của học phần để xác nhận chính xác số âm tiết, số công thức nội dòng và trung vị toàn bài.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo đòi hỏi phải phá luật cố định của học phần.

Hai việc sau cần xác nhận từ tài liệu nguồn, nên tôi không tính thành điểm trừ.

- **L05-3-13:** Ghi chú có quy định cụ thể tính khả đo hoặc thời điểm lựa chọn bước học trước mẫu hiện tại hay không? Cần đối chiếu để phát biểu định lý trên mặt trang khớp phiên bản chính thức.
- **L05-3-16:** Bài lái xe về nhà tương ứng với bài nào trong tệp bài tập 05.11–05.15? Nếu đúng là bài đã giao, nên giữ nguyên vai trò bài tập vận dụng và không bổ sung lời giải trên mặt trang.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8. L05-3-01 cho thấy rõ vì sao cần TD, nhưng L05-3-14 chưa chốt đủ rõ lợi ích và giới hạn của việc dùng bảng đang học. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được cách cập nhật qua L05-3-02 và L05-3-08–10, còn phải tự nối mẫu chuyển với kỳ vọng Bellman và điểm bất động. |
| Mạch dẫn dắt | 7,5 | Mốc 7. Vòng cải tiến có đủ thành phần, nhưng L05-3-06 chen giữa ý tưởng và listing, còn L05-3-15 cách xa định lý mà nó kiểm tra. |
| Trực quan hóa | 8,5 | Mốc 8. Các cây chuyển, trục số, cặp triệt tiêu và thanh phương sai mang ý chính, nhưng diễn biến của bảng trực tuyến và điều kiện hội tụ còn phải đọc qua công thức. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Phần lớn công thức có thay số đúng, còn thiếu đường tính trực tiếp cho một số trọng số, phương sai tại Nóng và quan hệ giữa bộ đếm với bước học. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Mệnh đề triệt tiêu và định lý phương sai có trực giác tốt, nhưng bước nối từ sai số trung bình đến hội tụ tại L05-3-13 còn quá ngắn. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Listing kế thừa rõ quy tắc cập nhật của Monte Carlo, còn vai trò của vòng lặp, bộ đếm và hai lựa chọn bước học chưa được thể hiện xuyên suốt lượt chạy tay. |
