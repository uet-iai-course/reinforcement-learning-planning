# Nhận xét của Codex: mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `a192161`; 21 trang (L05-2-00, L05-2-01, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-06, L05-2-07, L05-2-08, L05-2-09, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-15, L05-2-16, L05-2-17, L05-2-18, L05-2-19, L05-2-20).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Dự đoán bằng Monte Carlo lần ghé đầu tiên" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/2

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
# Nhận xét sau chỉnh sửa — Mạch 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên

**Phạm vi đánh giá** gồm 21 trang từ L05-2-00 đến L05-2-20. Tôi dùng ảnh làm căn cứ chính, đối chiếu công thức và thứ tự hiện dần trong `mach.md`, kiến thức đã học trong `cac-mach-khac.md` và 16 đề xuất trong `nhan-xet-truoc.md`. Trang web không truy cập được trong phiên kiểm tra này. Báo cáo dựa trên bản chụp hiện tại do tác giả cung cấp, không sử dụng ghi chú diễn giả.

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở Bài 04, muốn đánh giá một chính sách thì phải biết hàm động lực. Bây giờ em chỉ có hai lượt xe chạy, mà nếu dùng chúng để ước lượng xác suất chuyển rồi giải hệ thì giá trị ở Mát sai tới 2,18.

Phần này dạy em cách ước lượng trực tiếp giá trị từng trạng thái bằng trung bình lợi tức sau lần ghé đầu tiên, giải thích vì sao cách đó đúng, rồi tính xem cần bao nhiêu lượt và phải chờ bao lâu mới cập nhật được.

### 1.2. Các phương pháp và thuật toán

#### Mô hình đếm — phương pháp làm mốc so sánh

*L05-1-08, L05-2-01, L05-2-12.*

**Ý tưởng.** Dùng các lượt quan sát được để dựng một mô hình gần đúng, rồi giải bài toán đánh giá chính sách trên mô hình ấy.

Em đếm xem từ mỗi trạng thái, xe đi tới từng trạng thái khác bao nhiêu lần. Em tính phần thưởng trung bình, lập hệ phương trình và giải lấy giá trị.

Cách này cho phép tận dụng kiến thức của Bài 04 ngay cả khi chưa biết mô hình thật. Tuy nhiên, chỉ có bốn chuyển xuất phát từ Mát, trong đó ba chuyển sang Nóng. Tần suất quan sát cao hơn nhiều so với xác suất thật nên kết quả bị lệch.

#### Monte Carlo lần ghé đầu tiên

*L05-2-01 đến L05-2-14.*

**Ý tưởng.** Mỗi lượt có ghé một trạng thái góp một mẫu lợi tức cho trạng thái đó. Lấy trung bình các mẫu để ước lượng giá trị.

Em thực hiện như sau.

1. Tạo một bảng giá trị và một bảng đếm, ban đầu đều bằng không.
2. Cho xe chạy theo chính sách đã chọn đến khi lượt kết thúc.
3. Đi ngược từ cuối lượt để tính lợi tức tại từng bước. Mỗi lần đi lùi, em lấy phần thưởng vừa xét cộng với phần lợi tức còn lại đã chiết khấu.
4. Quay lại đầu lượt, tạo một tập rỗng để ghi những trạng thái đã gặp.
5. Đi xuôi từng bước. Nếu đây là lần đầu gặp trạng thái đó trong lượt, em đánh dấu, tăng số mẫu và cập nhật giá trị bằng lợi tức đã tính.
6. Nếu gặp lại trạng thái ấy, em bỏ qua.
7. Sang lượt tiếp theo, em xóa tập đánh dấu nhưng giữ hai bảng đã học.

Ở lượt đầu, Mát và Nóng đều được cập nhật một lần. Hai lần gặp lại không làm thay đổi bảng. Sang lượt thứ hai, xe vẫn ở Mát sau chuyển đầu tiên nhưng em chỉ lấy mẫu từ lần xuất hiện đầu tiên.

Sau hai lượt, giá trị ở Mát là \(5/8\), ở Nóng là \(-21/4\).

Em hiểu vì sao cách này giải được bài toán. Khi xe đã tới một trạng thái, phần tương lai có cùng phân phối dù trước đó xe đi theo đường nào. Vì vậy, lợi tức lấy từ lần ghé đầu có kỳ vọng đúng. Các lượt độc lập cho các mẫu độc lập, nên trung bình của nhiều mẫu sẽ tiến về giá trị cần tìm.

Khác với mô hình đếm, em không phải dựng xác suất chuyển và giải hệ.

Có ba chỗ em vẫn phải đoán.

- **L05-2-01, L05-2-04:** Vì sao cần chứng minh riêng cho lần ghé thứ \(k\) khi đã biết giá trị là kỳ vọng của lợi tức? Điểm khác nhau giữa một bước định trước và thời điểm ghé ngẫu nhiên **không rút ra được từ trang chiếu** một cách rõ ràng.
- **L05-2-10, L05-2-13:** Một lượt bị cắt vì điều kiện nào, giới hạn ở đâu, có tiếp tục sinh lượt thay thế hay không — **không rút ra được từ trang chiếu**.
- **L05-2-10, L05-2-14:** Nếu bỏ lượt bị cắt thì kết luận không chệch còn đúng hay không — **không rút ra được từ trang chiếu**.

#### Monte Carlo mọi lần ghé

*L05-2-03, L05-2-16.*

**Ý tưởng.** Một lượt có thể góp nhiều mẫu cho cùng trạng thái, vì mỗi lần ghé đều cho một lợi tức.

Em vẫn tính lợi tức từ cuối lượt. Khi đi xuôi, em cập nhật ở mọi lần gặp trạng thái, kể cả khi đã gặp trước đó.

So với lần ghé đầu tiên, em sử dụng được thêm các lợi tức từ những lần quay lại Mát hoặc Nóng. Nhưng các lợi tức trong cùng lượt có chung một phần tương lai nên phụ thuộc nhau.

Em biết phương pháp này vẫn hội tụ nếu số lần ghé có kỳ vọng hữu hạn.

Điều em chưa giải thích lại được là vì sao các mẫu phụ thuộc vẫn cho kết quả đúng, phải lấy trung bình theo lượt hay theo lần ghé, và giả thiết hữu hạn được dùng ở đâu. Những điều này **không rút ra được từ trang chiếu — L05-2-16**.

#### Cập nhật với bước học hằng

*L05-2-07, L05-2-08, L05-2-17, L05-2-19.*

**Ý tưởng.** Mỗi khi có mẫu mới, em dịch dự báo cũ về phía mẫu một phần cố định của khoảng cách.

Em vẫn lấy mẫu như Monte Carlo lần ghé đầu. Thay vì giảm dần phần điều chỉnh khi số mẫu tăng, em luôn đi cùng một tỉ lệ của sai lệch.

Nếu luôn đi nửa đường, sau mỗi lần cập nhật, ảnh hưởng của các mẫu cũ giảm đi một nửa. Mẫu mới nhất có trọng số lớn nhất. Bảng phản ứng mạnh với mẫu mới nên tiếp tục dao động.

Em chưa biết tình huống nào khiến mình muốn chọn cách này, vì sao nó có phương sai giới hạn như trên trang và liệu độ chệch do khởi tạo có mất đi hay không. **Không rút ra được từ trang chiếu — L05-2-17.**

### 1.3. Các công thức chính

#### L05-2-01 — Lợi tức và giá trị

\[
G_t=R_{t+1}+\gamma G_{t+1},
\qquad
\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s).
\]

- \(R_{t+1}\) là phần thưởng ngay sau khi rời trạng thái đang xét.
- \(G_{t+1}\) là toàn bộ lợi tức còn lại sau chuyển đó.
- \(\gamma\) làm giảm ảnh hưởng của những phần thưởng xa hơn.
- \(G_t\) là kết quả của một lần quan sát.
- \(v_\pi(s)\) là trung bình lý thuyết của những kết quả ấy khi xe ở \(s\) và làm theo chính sách đã chọn.

Ở lượt 1, em bắt đầu từ lợi tức bằng không tại Quá nhiệt, rồi tính ngược lần lượt được \(-10,-3,-1/2,7/4\).

Hình cho phép em tự tính lại toàn bộ quá trình.

#### L05-2-02, L05-2-03 — Chọn những lợi tức nào

\(t_k\) chỉ thời điểm xe ghé trạng thái đang xét lần thứ \(k\) trong lượt. Quy tắc lần ghé đầu lấy lợi tức ứng với thời điểm sớm nhất. Quy tắc mọi lần ghé lấy tất cả.

\[
G_0=2+\frac12\cdot1+\frac14G_2.
\]

Hai phần thưởng đầu được cộng vào lợi tức từ bước thứ hai đã chiết khấu hai lần. Em thấy ngay mẫu \(7/4\) chứa một phần của mẫu \(-3\), nên chúng có chung dữ liệu tương lai.

#### L05-2-04, L05-2-05 — Kỳ vọng tại lần ghé thứ \(k\)

\[
\Pr_\pi(N_e(s)\ge k)>0
\Longrightarrow
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

- \(N_e(s)\) đếm số lần ghé trạng thái trong một lượt.
- Điều kiện bên trái yêu cầu có khả năng xuất hiện lần ghé đang xét.
- Điều kiện trong kỳ vọng giới hạn việc lấy trung bình vào những lượt thực sự có lần ghé ấy.
- Kết quả cho biết trung bình lợi tức từ lần ghé đó vẫn bằng giá trị của trạng thái.

Trong chứng minh,

\[
\mathbb E_\pi[G_t\mathbf1\{t_k=t\}]
=v_\pi(s)\Pr_\pi(t_k=t)
\]

dùng hàm chỉ báo để giữ lại những lượt mà lần ghé xảy ra đúng tại bước đang xét. Cộng theo mọi bước sẽ bao phủ những lượt có lần ghé thứ \(k\). Chia cho xác suất có lần ghé đó thì thu được kỳ vọng có điều kiện.

Em hiểu vai trò của từng phép toán. Tuy nhiên, việc vì sao có thể dùng tính Markov sau khi đã biết lịch sử dẫn đến lần ghé ấy **không rút ra được từ trang chiếu — L05-2-05** nếu chỉ nhìn ba dòng chứng minh mà không tự nối lại hình trước.

#### L05-2-06 — Trung bình mẫu

\[
V(\mathrm M)=\frac{7/4-1/2}{2}=\frac58.
\]

Mỗi số ở tử là lợi tức từ lần ghé Mát đầu tiên của một lượt. Mẫu số là số lượt đã đóng góp mẫu cho Mát. Kết quả được ghi vào bảng giá trị.

Vạch \(24/17\) cho biết giá trị thật dùng để kiểm tra. Em không cần biết nó để cập nhật.

#### L05-2-07 — Quy tắc cập nhật tổng quát

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

- \(V(s)\) bên phải là dự báo đang có.
- \(Y\) là mục tiêu muốn dịch dự báo tới.
- Hiệu giữa mục tiêu và dự báo cho biết phải đi theo hướng nào và khoảng cách bao xa.
- \(\alpha\) quyết định đi bao nhiêu phần của khoảng cách ấy.
- \(V(s)\) bên trái là kết quả ghi trở lại bảng.

Từ \(7/4\), mục tiêu mới là \(-1/2\). Khoảng dịch toàn phần bằng \(-9/4\). Đi nửa đường được \(5/8\).

Đây là công thức em dễ kể lại nhất nhờ hình trục số.

#### L05-2-08 — Trung bình mẫu dưới dạng cập nhật

\[
V_n(s)=V_{n-1}(s)+
\frac1n[g_n(s)-V_{n-1}(s)].
\]

\(g_n(s)\) là mẫu mới thứ \(n\). Trung bình cũ đại diện cho \(n-1\) mẫu trước. Khi thêm một mẫu, em điều chỉnh trung bình cũ bằng một phần \(1/n\) của sai lệch.

Em hiểu vì sao không cần lưu mọi mẫu cũ.

Tuy nhiên, ở trang trước, bước học bằng một nửa cho kết quả \(5/8\), còn cột bước học bằng một nửa trên trang này cho \(3/16\). Lý do hai kết quả khác nhau **không rút ra được từ trang chiếu — L05-2-07, L05-2-08** nếu không tự lần ngược về lần cập nhật đầu tiên.

#### L05-2-09 — Mục tiêu Monte Carlo

Lợi tức là tổng các phần thưởng đã chiết khấu từ lần ghé tới hết lượt. Mục tiêu này được tính trực tiếp từ dữ liệu.

Chỉ dùng phần thưởng đầu tiên sẽ bỏ mất các phần thưởng còn lại. Ở Mát, kỳ vọng của phần thưởng đầu là \(3/2\), khác giá trị thật \(24/17\).

Em tự tính được \(3/2\) vì hai hành động cho thưởng 1 và 2, được chọn với xác suất bằng nhau.

#### L05-2-10 đến L05-2-13 — Các đại lượng trong thuật toán

- \(V\) lưu giá trị đang học.
- \(N\) lưu số lần từng trạng thái đã được cập nhật.
- \(\mathcal V\) lưu những trạng thái đã gặp trong lượt hiện tại.
- \(g\) là biến giữ lợi tức trong quá trình tính ngược.
- \(G_t\) là lợi tức đã lưu để dùng khi duyệt xuôi.

Ở lượt 2, Mát xuất hiện hai lần liên tiếp. Lần đầu làm số mẫu tăng từ một lên hai. Lần sau bị bỏ qua, nên số mẫu vẫn bằng hai.

Em phải tự suy ra nội dung của tập \(\mathcal V\) từ cột “Lần ghé đầu?” vì bảng không hiện tập này.

#### L05-2-14 — Không chệch và hội tụ

\[
\mathbb E[V_n(s)]=v_\pi(s),
\qquad
\Pr\left(\lim_{n\to\infty}V_n(s)=v_\pi(s)\right)=1.
\]

Công thức đầu nói rằng nếu lặp lại việc lấy cùng một số mẫu nhiều lần, trung bình các kết quả ước lượng bằng giá trị thật.

Công thức sau nói rằng khi tiếp tục lấy mẫu mãi, ước lượng sẽ tiến về giá trị thật với xác suất một.

Em chưa thấy trên trang vì sao kết luận đầu suy ra trực tiếp từ mệnh đề trước, và “luật mạnh số lớn” là kết quả cụ thể nào. **Không rút ra được từ trang chiếu — L05-2-14** nếu chưa biết trước tên định luật.

#### L05-2-15 — Phương sai và số lượt cần thiết

\[
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}n.
\]

Em hiểu \(\sigma^2(s)\) đo độ phân tán của một mẫu lợi tức, còn vế trái đo độ phân tán của trung bình nhiều mẫu.

Ở Mát, lấy kỳ vọng của bình phương lợi tức trừ đi bình phương giá trị thật thì được khoảng \(3{,}882\). Muốn độ lệch chuẩn của ước lượng không quá \(0{,}1\), cần ít nhất 389 lượt.

Hai điều **không rút ra được từ trang chiếu — L05-2-15** là vì sao phương sai giảm đúng theo \(1/n\), và phân số \(9688/1649\) được tính bằng cách nào.

#### L05-2-16 — Hội tụ của mọi lần ghé

Trang nói có thể áp dụng luật mạnh số lớn cho tổng lợi tức và tổng số lần ghé.

Em chưa nhìn thấy biểu thức của ước lượng, hai tổng được chia cho nhau thế nào và vì sao kết quả cuối bằng giá trị thật. **Không rút ra được từ trang chiếu — L05-2-16.**

#### L05-2-17 — Trọng số khi bước học hằng

\[
V_n=(1-\alpha)^nV_0+
\sum_{i=1}^n\alpha(1-\alpha)^{n-i}g_i.
\]

- Số hạng đầu là phần ảnh hưởng còn lại của giá trị khởi tạo.
- Mỗi mẫu được đưa vào với trọng số ban đầu bằng bước học.
- Sau mỗi mẫu tiếp theo, trọng số cũ bị nhân với phần còn lại.
- \(n-i\) là số lần mẫu thứ \(i\) đã bị giảm trọng số.

Sau hai mẫu với bước học một nửa, khởi tạo và mẫu thứ nhất cùng giữ một phần tư, mẫu thứ hai giữ một nửa. Cộng theo các trọng số ấy được \(3/16\).

Riêng công thức phương sai giới hạn \(\alpha\sigma^2/(2-\alpha)\) **không rút ra được từ trang chiếu — L05-2-17**.

#### L05-2-18 — Chi phí

\(T\) là số chuyển trong một lượt. Thuật toán phải xem từng chuyển để tính lợi tức và tìm lần ghé đầu nên thời gian tăng tuyến tính theo độ dài lượt.

Hai bảng cần bộ nhớ tỉ lệ với số trạng thái. Lượt đang xử lý cần bộ nhớ tỉ lệ với số bước.

Mỗi lượt trung bình dài tám bước, nên 389 lượt tương ứng khoảng 3.100 bước. Em hiểu phép nhân này. Cách tính phân phối độ dài lượt và con số tám **không rút ra được từ trang chiếu — L05-2-18**.

#### L05-2-19 — Kiểm tra tính không chệch

Với bước học hằng một nửa, sau hai mẫu, khởi tạo bằng không vẫn chiếm một phần tư trọng số. Vì vậy kỳ vọng chỉ còn ba phần tư giá trị thật, tức \(18/17\).

Em hiểu vì sao phương án b sai.

Nhưng tại sao mẫu tương quan thì trung bình phải chệch, và \(n\) trong phương án c đếm lượt hay đếm mẫu, **không rút ra được từ trang chiếu — L05-2-19**.

---

## 2. Nhận định chung về bản sau chỉnh sửa

**Bản này đã tiến bộ rõ ở cách giới thiệu ý tưởng Monte Carlo và một số câu chuyển giữa các trang. Phần chạy tay vẫn là phần mạnh nhất. Phần đánh giá lý thuyết chưa được chỉnh sửa tương xứng.**

Nếu là sinh viên, sau mạch này tôi có thể tự chạy Monte Carlo lần ghé đầu tiên trên một lượt mới. Tôi cũng giải thích được vì sao phải tính lợi tức ngược và tìm lần ghé đầu theo chiều xuôi.

Tuy nhiên, khi được hỏi ba câu sau, tôi vẫn cần người giảng hỗ trợ.

- Vì sao có thể lấy lợi tức ở một thời điểm ghé ngẫu nhiên?
- Vì sao mọi lần ghé vẫn hội tụ dù các mẫu cùng lượt phụ thuộc nhau?
- Vì sao bỏ lượt bị cắt có thể phá vỡ bảo đảm không chệch?

Đáng chú ý nhất là câu hỏi cuối mạch đã được viết cụ thể hơn nhưng vẫn còn vấn đề toán học trong lời giải.

### 2.1. Đối chiếu 16 đề xuất lần trước

Tôi giữ nguyên số thứ tự đề xuất của báo cáo cũ để tác giả dễ kiểm tra.

#### Đã thực hiện tốt

**Đề xuất 1 — L05-2-06. Phân biệt với Bài 04.**

Câu mới “Bài 04 lấy kỳ vọng theo \(p\); ở đây lấy trung bình lợi tức, không cần \(p\)” giải quyết đúng vấn đề trước đây. Sinh viên ít có khả năng hiểu nhầm Monte Carlo là phép lặp Bellman được lấy mẫu.

**Đề xuất 15 — L05-2-18. Giải thích con số 3.100 bước.**

Đã có phép nhân \(389\cdot8\) ngay trên trang, đi cùng biểu đồ độ dài lượt. Đây là một chỉnh sửa nhỏ nhưng hiệu quả.

#### Đã thực hiện một phần

**Đề xuất 4 — L05-2-04. Lý do cần mệnh đề về lần ghé.**

Hình hai lịch sử đi tới Mát ở những thời điểm khác nhau rất tốt. Ngoài ra, L05-1-02 hiện đã ghi rõ giả thiết Markov, khắc phục nhận xét cũ về giả thiết chung.

Vẫn thiếu lời nối trực tiếp giữa thời điểm cố định và thời điểm ghé ngẫu nhiên.

**Đề xuất 5 — L05-2-15, L05-2-17. Phương sai.**

Đã ghi \(\sigma^2\) được tính từ mô hình thật. Sinh viên biết đây là dữ liệu dùng để đánh giá. Chưa có nguyên lý tổng bình phương trọng số, hình độ lệch chuẩn theo số mẫu hoặc lời giải thích phương sai giới hạn.

**Đề xuất 6 — L05-2-14. Định lý hội tụ.**

Trang hiện tập trung vào hai kết luận không chệch và hội tụ, với phương sai nằm ở trang sau. Bố cục này hợp lý. Chưa có lý do riêng cho kết luận không chệch và diễn giải luật mạnh số lớn.

**Đề xuất 9 — L05-2-01, L05-2-12. Mở và khép vòng ví dụ.**

Đã nêu nguyên nhân sai lệch của mô hình đếm và đưa \(0{,}79\) về so sánh với \(2{,}18\).

Đây là cải thiện quan trọng về ý đồ. Nên giới hạn rõ kết luận trong hai lượt đang xét.

**Đề xuất 10 — L05-2-07, L05-2-08. Hai vai trò của bước học một nửa.**

Đã bỏ cụm “từ lượt” ở chú thích mục tiêu. Sự khác nhau giữa một nửa tại lần cập nhật thứ hai và một nửa cố định từ đầu vẫn chưa được làm rõ.

**Đề xuất 14 — L05-2-19. Câu hỏi không chệch.**

Đã nêu chính xác đại lượng cần xét, điều kiện khởi tạo và yêu cầu đúng với mọi \(n\). Phương án b được giải bằng số.

Phần loại phương án c vẫn thiếu căn cứ. Đây là chỗ cần sửa trước khi sử dụng trên lớp.

#### Chưa thấy thực hiện

- **Đề xuất 2 — L05-2-16.** Hình vẫn minh họa hai lợi tức có phần chung. Chưa có hình tỉ số hai tổng.
- **Đề xuất 3 — L05-2-10, L05-2-13.** Chưa định nghĩa lượt bị cắt, chưa mô tả giới hạn và hai chiều duyệt bằng hình.
- **Đề xuất 7 — L05-2-08, L05-2-09, L05-2-15, L05-2-16.** Thứ tự các trang vẫn như cũ.
- **Đề xuất 8 — L05-2-14.** Chưa có dòng về điểm bất động của cập nhật kỳ vọng.
- **Đề xuất 11 — L05-2-03, L05-2-09.** Chưa nối lại ứng dụng AlphaGo đã giới thiệu ở mạch 1.
- **Đề xuất 12 — L05-2-11, L05-2-12.** Bảng chạy tay chưa hiện tập trạng thái đã ghé.
- **Đề xuất 13 — L05-2-05.** Chứng minh chưa có hình phân tách lịch sử và tương lai.
- **Đề xuất 16 — L05-2-02, L05-2-03, L05-2-08.** Mật độ ký hiệu nội dòng vẫn cần kiểm tra.

Tóm lại, trong 16 đề xuất, có **2 đề xuất đã thực hiện tốt, 6 đề xuất thực hiện một phần và 8 đề xuất chưa thấy thực hiện**. Đây là phân loại theo những gì quan sát được trên mặt trang, không suy đoán các thay đổi trong mã nguồn.

---

## 3. Kiểm trình tự NT-RL-14 theo mười bước

Toàn bài có \(10+21+17+16+8=72\) trang thuộc năm mạch. Bài đã ở trần. Các đề xuất dưới đây giữ nguyên tổng số trang.

### 3.1. Ba bước mở đầu

**1. Bài toán — L05-1-01 đến L05-1-05, L05-1-10. Đạt.**

Bìa không có câu luận điểm. Giới hạn của Bài 04 được nêu đúng. Đầu vào là lượt của chính sách cố định, đầu ra là bảng giá trị, không biết hàm động lực.

Trang vấn đề trung tâm giữ đúng ngoại lệ NT11.

**2. Ví dụ — L05-1-06 đến L05-1-08. Đạt.**

Xe đua, chính sách chọn đều, hệ số chiết khấu một nửa và hai lượt mẫu tạo thành ví dụ xuyên suốt. Mô hình đếm cung cấp mốc so sánh hữu ích cho cả Monte Carlo và cập nhật theo lô.

**3. Ứng dụng có nguồn — L05-1-09, L05-5-07. Có ứng dụng, cần lưu ý nguồn khi dùng lại.**

AlphaGo và TD-Gammon đã được giới thiệu trước mạch 2.

Riêng chi tiết 30 triệu thế cờ, mỗi ván lấy một thế, có nguồn trực tiếp trong [Silver và cộng sự, Nature 2016, trang 486](https://storage.googleapis.com/deepmind-media/alphago/AlphaGoNaturePaper.pdf#page=3). Danh mục L05-5-07 hiện ghi bài AlphaGo Zero năm 2017.

Tôi không trừ điểm mạch 2 vì danh mục tham khảo của mạch khác. Khi nối lại ứng dụng ở L05-2-03 hoặc L05-2-09, nên sử dụng đúng nguồn năm 2016.

### 3.2. Vòng đầy đủ của thuật toán chính

**4. Tính chất — L05-2-01 đến L05-2-05. Đủ thành phần, thiếu một câu nối.**

Trình tự từ lợi tức tại bước cố định, định nghĩa lần ghé, tính phụ thuộc tới mệnh đề và chứng minh là hợp lý.

Điểm trừ **Mạch dẫn dắt — L05-2-01, L05-2-04** nằm ở việc chưa giải thích vì sao phải chuyển từ bước cố định sang thời điểm ghé ngẫu nhiên.

**5. Ý tưởng và một cập nhật tính tay — L05-2-06 đến L05-2-09. Đạt phần tính tay.**

Phép tính \(5/8\) xuất hiện trước listing. Hình ở L05-2-06 và L05-2-07 giúp sinh viên hiểu trung bình mẫu và chuyển động về phía mục tiêu.

Điểm trừ **Mạch dẫn dắt — L05-2-08, L05-2-09** là chưa lựa chọn rõ mục tiêu Monte Carlo trước khi phân tích cách điều chỉnh bước học của mục tiêu đó.

**6. Thuật toán — L05-2-10. Đạt cấu trúc.**

Có nhãn “Thuật toán.”, đầu vào, đầu ra, thủ tục chính và hai hàm con có tên. Hai cột mã giả nằm trong giới hạn số dòng.

Điểm trừ **Mạch dẫn dắt và Từ lý thuyết đến thuật toán — L05-2-10** là listing đưa vào thao tác bỏ lượt bị cắt trong khi sinh viên chưa được giới thiệu tình huống này. Bước học hằng tùy chọn cũng chưa xuất hiện trong chữ ký thủ tục.

**7. Chạy tay hiện dần — L05-2-11, L05-2-12. Đạt tốt.**

Tôi đã kiểm tra các dấu `⟨bấm k⟩` trong `mach.md`.

- Lượt 1 có sáu lần hiện, gồm lợi tức, bốn hàng xét trạng thái và kết quả.
- Lượt 2 có năm lần hiện, gồm lợi tức, ba hàng xét trạng thái và kết quả.

Không có trang lý thuyết chen giữa listing và chạy tay. Các hàng khớp thứ tự duyệt xuôi của thuật toán.

**8. Cài đặt — L05-2-13. Đúng vị trí, đúng hình thức.**

Có bốn lưu ý, không đưa mã chương trình lên trang.

Điểm trừ **Mạch dẫn dắt — L05-2-13** là nội dung lượt bị cắt xuất hiện đột ngột và chưa gắn với giả thiết của phần hội tụ ngay sau đó.

**9. Đánh giá — L05-2-14 đến L05-2-18. Đủ phần lớn nội dung.**

Đã có không chệch, hội tụ, phương sai, bước học hằng, thời gian chờ và bộ nhớ.

Còn hai điểm trừ **Mạch dẫn dắt**.

- **L05-2-14:** Chưa nêu điểm bất động của cập nhật kỳ vọng.
- **L05-2-14 đến L05-2-17:** Hội tụ lần ghé đầu, phương sai, hội tụ mọi lần ghé, rồi phương sai bước hằng. Sinh viên phải đổi chủ đề hai lần để hoàn thành cùng một phép so sánh.

### 3.3. Cải tiến và bài tập

**10. Cải tiến — L05-3-01 đến L05-4-11. Đúng vai trò trong toàn bài.**

- L05-2-18 kết thúc bằng chi phí chờ hết lượt. L05-3-01 đưa ra trường hợp Monte Carlo có **0 cập nhật**. TD(0) tiếp nối tự nhiên.
- L05-3-02 đến L05-3-09 có ý tưởng, listing và chạy tay trên cùng hai lượt. L05-3-11 đến L05-3-13 đánh giá riêng độ chệch, phương sai và hội tụ.
- L05-4-01 nêu độ lệch **1,36** khi đảo thứ tự. L05-4-02 đến L05-4-09 trình bày thay đổi và kết quả theo lô.
- L05-4-09 và L05-4-10 giữ được hai tình huống so sánh khác nhau. Không có căn cứ để kết luận TD luôn tốt hơn MC.

Mạch 2 hoàn thành tốt vai trò chuẩn bị cho hai cải tiến này.

**Câu hỏi và bài tập.** L05-2-19 là câu hỏi nhanh có lời giải hiện sau khi bấm. L05-2-20 là bài tập cuối mạch không hiện lời giải. Các mạch tiếp theo có câu hỏi ở L05-3-15 và L05-4-12. Bài tập tổng hợp và lời giải ở L05-4-13 đến L05-4-15 nằm đúng cuối mạch nội dung cuối.

Không yêu cầu đưa lời giải bài tập L05-2-20 lên mặt trang.

### 3.4. Thứ tự đề nghị

Giữ nguyên 21 trang và hoán đổi hai cặp.

- **L05-2-06 → L05-2-07 → L05-2-09 → L05-2-08 → L05-2-10.** Từ trung bình lợi tức đến quy tắc chung, xác định mục tiêu, chọn bước học rồi đọc listing.
- **L05-2-14 → L05-2-16 → L05-2-15 → L05-2-17 → L05-2-18.** Hoàn thành hai kết quả hội tụ, so sánh hai cách phân bổ trọng số rồi tính chi phí.

Đây là cải thiện ít tốn công nhất đối với tiêu chí Mạch dẫn dắt.

---

## 4. Những chỗ cần sửa trước hết

### 4.1. L05-2-19 — Không thể dùng tương quan để kết luận có độ chệch

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.**

Đây là vấn đề quan trọng nhất của bản hiện tại.

Trang loại phương án c bằng lý do “mẫu cùng lượt tương quan”. Lý do này chưa đủ về toán học.

Nếu hai biến ngẫu nhiên đều có kỳ vọng bằng \(v\), thì

\[
\mathbb E\left[\frac{X_1+X_2}{2}\right]=v
\]

kể cả khi chúng phụ thuộc nhau.

Tương quan ảnh hưởng tới phương sai. Nó không tự động làm trung bình có độ chệch.

Đối với Monte Carlo mọi lần ghé, vấn đề ở số mẫu thu được sau một số lượt cố định là ngẫu nhiên. Tổng lợi tức và số lần ghé có thể phụ thuộc nhau. Kỳ vọng của một tỉ số không nhất thiết bằng tỉ số các kỳ vọng.

Câu hỏi hiện còn vướng cách hiểu \(n\).

- Nếu \(n\) đếm số lượt hoàn chỉnh, ước lượng mọi lần ghé có thể chệch ở số lượt hữu hạn.
- Nếu \(n\) đếm đúng số mẫu cập nhật được lấy liên tiếp, không thể loại phương án c chỉ bằng lập luận hiện có. Với quá trình sinh các lượt độc lập liên tiếp và trạng thái được ghé đủ, từng mẫu theo thứ tự ghé vẫn có thể có đúng kỳ vọng cần tìm.

Tôi đã kiểm tra riêng trường hợp xe đua. Khi lấy đúng **một lượt hoàn chỉnh** bắt đầu ở Mát, kỳ vọng của trung bình mọi lần ghé Mát khoảng \(0{,}3601\), khác \(24/17\). Kết quả này thu được bằng cách cộng xác suất các đường đi theo độ dài, số lần ghé và lợi tức tích lũy, tới 160 bước. Phần đuôi còn lại gây sai số dưới \(3\cdot10^{-10}\). Đây là kiểm chứng cho báo cáo, không cần đưa phép tính dài này lên trang.

**Đề nghị sửa câu hỏi.** Giữ ba cấu hình hiện tại, thay câu hỏi bằng một yêu cầu kiểm tra đúng bản chất của định lý.

> **Câu hỏi:** Cấu hình nào lấy đúng một mẫu ở Mát mỗi lượt và cho ước lượng không chệch sau mọi số lượt dương?

Lời giải có thể viết ngắn.

> **Lời giải:** a. Mỗi mẫu có kỳ vọng đúng. Phương án b còn ảnh hưởng khởi tạo. Phương án c có thể lấy nhiều mẫu mỗi lượt.

Giữ phép tính \(18/17\) cho phương án b.

Câu hỏi này kiểm tra được cả quy tắc chọn mẫu lẫn tác dụng của bước học mà không cần thêm một chứng minh về độ chệch của tỉ số ngẫu nhiên.

### 4.2. L05-2-10, L05-2-13, L05-2-14 — Phân biệt lượt kết thúc và lượt bị cắt

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Listing yêu cầu bỏ lượt bị cắt, trang cài đặt nói việc này làm thiên lệch mẫu về lượt ngắn, còn trang kế tiếp khẳng định không chệch.

Sinh viên có thể hiểu rằng thuật toán cứ bỏ những lượt dài nhưng vẫn được định lý bảo đảm.

Giả thiết lượt kết thúc hầu chắc chắn không đồng nghĩa với mọi lượt đều kết thúc trước một giới hạn \(L\) cố định.

Nếu chỉ giữ các lượt hoàn thành trước giới hạn, ở Mát ta đang lấy mẫu từ phân phối có điều kiện

\[
\mathbb E_\pi[G_0\mid T\le L],
\]

đại lượng này có thể khác \(v_\pi(\mathrm M)\).

**Minh họa trực tiếp bằng hai lượt đã có.** Giả sử giới hạn quan sát là ba bước. Lượt 1 chưa kết thúc, lượt 2 đã kết thúc. Nếu bỏ lượt 1, kết quả ở Mát chỉ còn \(-1/2\), thay cho \(5/8\) khi dùng cả hai lượt.

Sinh viên sẽ hiểu ngay việc cắt đã làm thay đổi tập mẫu.

**Đề xuất cho L05-2-10.**

Giữ thuật toán chính sử dụng các lượt hoàn chỉnh. Chuyển cảnh báo về dữ liệu bị cắt sang L05-2-13. Nếu listing thực sự triển khai giới hạn độ dài, phải ghi rõ giới hạn và cách xử lý lượt thiếu.

Đồng thời sửa chữ ký thành dạng có tham số bước hằng tùy chọn, khớp đầu vào đã công bố.

**Đề xuất hình cho L05-2-13.**

- Hàng trên là lượt 1, gồm bốn chuyển tới Quá nhiệt.
- Hàng dưới là lượt 2, gồm ba chuyển tới Quá nhiệt.
- Đặt vạch dọc tại bước thứ ba. Đoạn còn thiếu của lượt 1 có nét đứt.
- Dùng mũi tên hướng trái cho tính lợi tức và hướng phải cho tìm lần ghé đầu.
- Tô vàng các lần ghé đầu như L05-2-06.

Có thể thay bốn gạch đầu dòng hiện tại bằng bốn câu ngắn.

> Lượt bị cắt chưa tới trạng thái kết thúc.
> Bỏ lượt dài có thể gây chệch.
> Tính lợi tức ngược, xét lần ghé xuôi.
> Sang lượt mới, chỉ xóa tập đã ghé.

**L05-2-14** cần ghi rõ định lý áp dụng cho các lượt hoàn chỉnh, độc lập, cùng phân phối, sinh theo chính sách cố định.

### 4.3. L05-2-16 — Hình phải giải thích sự hội tụ của mọi lần ghé

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hình hiện tại đẹp và đúng, nhưng nó giải thích lại sự phụ thuộc đã biết từ L05-2-03. Điều mới cần học trên trang là vì sao vẫn có thể lấy trung bình.

Tôi đề nghị thay hình như nhận xét trước, nhưng **chọn Nóng thay cho Mát**. Ở Mát, cả hai lượt tình cờ đều có hai lần ghé nên không thể hiện rõ vai trò của mẫu số.

Ở Nóng, dữ liệu có cấu trúc tốt hơn.

- Lượt 1 có hai lợi tức \(-1/2\) và \(-10\), tổng bằng \(-21/2\).
- Lượt 2 có một lợi tức \(-10\).
- Tổng cộng có ba lần ghé.

**Hình đề nghị.** Vẽ hai hàng, mỗi hàng ứng với một lượt độc lập. Mỗi hàng có các ô lợi tức, mũi tên gom vào một ô tổng và một ô đếm. Hai cột bên phải lần lượt cộng theo chiều dọc. Dưới cùng có một phép chia.

\[
\frac{-21/2-10}{2+1}=-\frac{41}{6}\approx-6{,}83.
\]

Số này khớp kết quả mọi lần ghé tại L05-4-09.

Sự khác nhau với lần ghé đầu tiên hiện rõ vì phương pháp ấy chỉ lấy \(-1/2\) và \(-10\), cho kết quả \(-21/4\).

**Phần lý thuyết cần truyền đạt.** Gọi tổng lợi tức của một lượt là \(Z_e(s)\). Từ kết quả cho lần ghé thứ \(k\), cộng trên mọi \(k\) được

\[
\mathbb E[Z_e(s)]=v_\pi(s)\mathbb E[N_e(s)].
\]

Áp dụng luật mạnh số lớn cho hai đại lượng theo lượt. Tỉ số của hai trung bình tiến về \(v_\pi(s)\).

Có thể dành một công thức hiển thị cho quan hệ kỳ vọng, một công thức cho phép thay số. Thay đoạn mô tả hình bằng nhãn ngắn và câu kết.

> Các lượt độc lập. Trung bình tổng lợi tức và trung bình số lần ghé đều hội tụ. Tỉ số của chúng tiến về giá trị trạng thái.

Giữ giả thiết số lần ghé có kỳ vọng hữu hạn. Trang hội tụ có hình phải theo trần 40 âm tiết.

### 4.4. L05-2-01, L05-2-04, L05-2-05 — Làm rõ thời điểm ghé ngẫu nhiên

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Cân bằng trực giác–chứng minh.**

Hình L05-2-04 hiện thực sự có khả năng giải thích mệnh đề. Hai lịch sử khác nhau, cùng đến Mát, rồi dùng chung một cây tương lai.

Điều thiếu là chỉ ra chính xác hai nút vàng đang đóng vai trò gì.

**L05-2-04.** Đặt nhãn trên cột vàng.

> Lần ghé Mát thứ hai

Dưới hai nút giữ \(t=2\) và \(t=1\).

Thay câu trực quan bằng:

> **Trực quan.** Thời điểm ghé thay đổi. Khi đã tới Mát, tương lai có cùng phân phối.

Nên chú thích cây xác suất là mô hình thật dùng để giải thích. Mạch 1 đã che hàm động lực, nên nếu cây có xác suất xuất hiện mà không nói rõ vai trò, sinh viên có thể tưởng thuật toán cần các xác suất này.

**L05-2-05.** Tận dụng chính hai lịch sử ấy để minh họa chứng minh.

- Bên trái vạch thời gian tô xám, biểu thị dữ liệu dùng để nhận ra lần ghé thứ hai.
- Nút tại vạch tô vàng, ghi Mát.
- Bên phải vạch tô màu cam nhạt, biểu thị phần thưởng dùng để tính lợi tức.
- Hai đường thời gian được căn thẳng tại nút Mát.

Phần chữ có thể rút còn:

> Lịch sử tới bước hiện tại xác định đây có phải lần ghé thứ \(k\).
> Tính Markov cho kỳ vọng lợi tức bằng giá trị trạng thái.
> Cộng theo mọi thời điểm ghé.

Dùng lần bấm hiện có để chuyển từ công thức cho một thời điểm sang công thức tổng.

Sinh viên sẽ thấy trực tiếp lý do việc chọn lần ghé không cần nhìn trước tương lai. Đây cũng là cầu nối quan trọng tới thao tác đánh dấu trạng thái trong listing.

---

## 5. Làm cho thuật toán tự kể được bằng hình

### 5.1. L05-2-06 — Giữ hình hiện tại, thêm một nhận xét về sai số

**Tiêu chí — Ý đồ của mạch, Trực quan hóa.**

Đây là một trong những trang tốt nhất.

Hai dải lượt nối xuống hai mẫu, rồi đặt các mẫu lên cùng trục số với giá trị thật. Hình cho thấy đồng thời việc chọn mẫu, tính trung bình và đánh giá kết quả.

Có một cơ hội giảng dạy rất hay trên chính trục số này.

- Sau lượt 1, sai số ở Mát khoảng \(0{,}34\).
- Sau lượt 2, sai số tăng lên khoảng \(0{,}79\).

Sinh viên dễ mặc định thêm mẫu thì kết quả phải tốt hơn ngay.

Nên thay một phần chữ hoặc dùng một lần hiện cuối để ghi:

> Thêm một mẫu có thể làm sai số tăng.

Nhận xét này chuẩn bị trực giác cho sự khác nhau giữa hội tụ và giảm sai số ở từng lần cập nhật. Không cần đưa thêm một ví dụ.

### 5.2. L05-2-07, L05-2-08 — Giải quyết hai kết quả khác nhau với bước học một nửa

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Ở L05-2-07, dự báo cũ \(7/4\) đã được tạo ra với bước học bằng một. Tới mẫu thứ hai, bước học mới bằng một nửa.

Ở L05-2-08, cột bên phải lại bắt đầu bằng một nửa ngay từ mẫu đầu, do đó dự báo cũ là \(7/8\).

Đây là khác biệt đủ quan trọng để sinh viên nhìn thấy trên hình.

**Sửa nhãn trên trục số L05-2-07** thành \(\alpha_2=1/2\).

**Sửa tiêu đề hai cột L05-2-08** để ghi rõ hai dãy bước học.

- Trung bình mẫu — \(1,\ 1/2\).
- Bước học hằng — \(1/2,\ 1/2\).

Trong hai hàng dữ liệu, có thể tô nhẹ các ô Mát bằng cùng màu với trục số trang trước.

Cách này giải thích ngay vì sao một bên cho \(5/8\), bên kia cho \(3/16\).

### 5.3. L05-2-09 — Nối mục tiêu tổng quát với mục tiêu Monte Carlo

**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán.**

Trang đã làm tốt phần ví dụ và phi ví dụ.

Khung phải chỉ lấy phần thưởng đầu tiên, nên vi phạm đúng thuộc tính sử dụng toàn bộ phần thưởng tới hết lượt. Nó vẫn không đọc bảng giá trị. Đây là một phi ví dụ tốt.

Tuy nhiên, sinh viên vừa được giới thiệu \(Y\) trên L05-2-07. Trang này nên cho thấy ngay \(Y\) nhận giá trị gì.

Đề nghị viết:

> **Định nghĩa.** Mục tiêu Monte Carlo \(Y=G_t\) là lợi tức từ lần ghé tới hết lượt.

Dưới hình:

> Chỉ lấy phần thưởng đầu sẽ bỏ phần thưởng về sau.

Có thể dùng một dòng liên hệ thực tế thay cho phần giải thích lặp với hình.

> Mạng giá trị AlphaGo học từ kết quả cuối ván.

Cụm “không đọc bảng” nên được giữ bằng một nhãn ngắn trong khung trái. Nó chuẩn bị cho khái niệm bootstrap ở mạch 3.

### 5.4. L05-2-10 đến L05-2-12 — Cho thấy trạng thái bên trong của thuật toán

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Listing và hai bảng chạy tay khớp nhau. Tuy nhiên, thành phần quyết định đây là Monte Carlo lần ghé đầu tiên lại là tập \(\mathcal V\), hiện chỉ xuất hiện trong listing.

Nên sử dụng khoảng trống ngang của bảng để hiện thêm cột **Đã ghé trước bước này**.

- L05-2-11 có bốn hàng lần lượt là \(\varnothing,\{\mathrm M\},\{\mathrm M,\mathrm N\},\{\mathrm M,\mathrm N\}\).
- L05-2-12 có ba hàng lần lượt là \(\varnothing,\{\mathrm M\},\{\mathrm M\}\).

Có thể thay cột “Lần ghé đầu?” bằng cột tập đã ghé kết hợp dấu đánh dấu cập nhật, nếu cần giữ chiều rộng.

Mỗi lần bấm, hiện tập trước bước, làm nổi trạng thái đang xét rồi hiện kết quả. Hàng bỏ qua vẫn để màu trung tính.

Điểm đặc biệt cần nhấn ở lượt 2 là tập đã ghé trở về rỗng trong khi số đếm của Mát vẫn bằng một trước khi nhận mẫu mới.

**Một phân biệt ký hiệu nên thực hiện ngay tại L05-2-10.**

- \(N_e(s)\) đếm số lần ghé trong một lượt.
- \(N(s)\) đếm số mẫu đã dùng để cập nhật qua các lượt.
- \(\mathcal V\) trả lời trạng thái đã xuất hiện trong lượt hiện tại hay chưa.

Sinh viên rất dễ dùng nhầm số lần ghé để làm mẫu số của Monte Carlo lần ghé đầu tiên. Hai bảng chạy tay là vị trí phù hợp nhất để loại bỏ nhầm lẫn ấy.

Ngoài ra, tên `CẬP-NHẬT-TRUNG-BÌNH` chưa hoàn toàn phù hợp khi cho phép bước học hằng. Có thể đổi thành `CẬP-NHẬT-GIÁ-TRỊ`, rồi giữ nhánh mặc định tính trung bình mẫu.

---

## 6. Cân bằng trực giác và chứng minh trong phần đánh giá

### 6.1. L05-2-14 — Cho mỗi kết luận một lý do

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh, Mạch dẫn dắt.**

Mặt trang đã phân biệt hai kết luận bằng hai dấu ngoặc dưới công thức. Cách bố trí này nên giữ.

Tuy nhiên, dòng “Ý tưởng chứng minh” mới giải thích kết luận thứ hai.

Có thể thay phần chữ bằng:

> **Giả thiết:** Các lượt hoàn chỉnh, độc lập, cùng phân phối. Xác suất ghé trạng thái đang xét dương.
> **Ý tưởng chứng minh.** Mỗi mẫu có kỳ vọng đúng nên trung bình không chệch. Luật mạnh số lớn cho hội tụ hầu chắc chắn.

Dùng phần công thức hiển thị thứ hai để bổ sung điểm bất động của cập nhật kỳ vọng.

\[
\mathbb E_\pi[G_{t_1}-V(s)\mid N_e(s)\ge1]
=v_\pi(s)-V(s).
\]

Ở đây xét bảng \(V\) cố định trước khi lấy mẫu của lượt mới.

Chú thích ngắn dưới công thức:

> Sai lệch trung bình bằng không khi dự báo đúng.

Công thức này giúp sinh viên hiểu mục tiêu lý thuyết của phép cập nhật. Nó cũng chuẩn bị cho công thức kỳ vọng sai số TD ở L05-3-11 mà không cần định nghĩa lại toán tử Bellman.

### 6.2. L05-2-15 — Tách số liệu dùng để đánh giá khỏi dữ liệu dùng để học

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Trực quan hóa, Cân bằng trực giác–chứng minh.**

Tôi đã kiểm lại các phép tính. Kết quả hiện tại đúng.

\[
\frac{9688}{1649}-\frac{576}{289}
\approx3{,}881996.
\]

Với 388 lượt, độ lệch chuẩn xấp xỉ \(0{,}100026\). Với 389 lượt, độ lệch chuẩn xấp xỉ \(0{,}099897\). Việc làm tròn lên 389 là chính xác.

Vấn đề sư phạm là sinh viên chưa được dạy cách tính kỳ vọng bình phương lợi tức từ mô hình thật. Phân số \(9688/1649\) xuất hiện giữa một chuỗi phép tính dễ làm người học tưởng mình đã bỏ sót một bước quan trọng.

**Đề nghị thay khối công thức giữa trang bằng hình độ lệch chuẩn theo số lượt.**

- Trục ngang là số lượt \(n\).
- Trục dọc là độ lệch chuẩn của ước lượng Mát.
- Đường cong giảm theo \(1/\sqrt n\).
- Đánh dấu ba điểm \(n=2\), \(n=100\), \(n=389\), với độ lệch chuẩn tương ứng khoảng \(1{,}39\), \(0{,}197\), \(0{,}100\).
- Kẻ đường ngang tại \(0{,}1\), đường đứng tại 389.
- Chú thích \(\sigma^2(\mathrm M)\approx3{,}882\) là số liệu từ mô hình thật dùng để đánh giá.

Giữ công thức chính và cho thấy nguyên nhân chia cho \(n\).

\[
\operatorname{Var}(V_n)
=n\left(\frac1n\right)^2\sigma^2
=\frac{\sigma^2}{n}.
\]

Một câu trực quan có giá trị hơn phân số dài:

> Muốn giảm một nửa độ lệch chuẩn, cần gấp bốn lần số mẫu.

Cũng cần tránh để sinh viên hiểu 389 lượt bảo đảm sai số thực tế không vượt \(0{,}1\). Kết luận trên trang hiện viết đúng là độ lệch chuẩn. Nên giữ cách diễn đạt này.

### 6.3. L05-2-17 — Nối bước học hằng với phương sai và độ chệch

**Tiêu chí bị trừ — Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Thanh trọng số \(1/4,1/4,1/2\) rất hiệu quả. Đây là một hình nên giữ.

Tuy nhiên, câu “Mẫu mới luôn giữ một nửa trọng số” chỉ đúng trong trường hợp \(\alpha=1/2\) đang minh họa. Tiêu đề và công thức đầu trang đang xét bước học hằng tổng quát.

Đề nghị sửa:

> Với bước học \(1/2\), mẫu mới luôn chiếm nửa trọng số.

Có thể thêm một lý do ngắn cho việc xét bước hằng.

> Bước học hằng giúp dự báo phản ứng nhanh với mẫu mới.

Về phương sai, nên sử dụng cùng nguyên lý với L05-2-15. Các mẫu độc lập đóng góp phương sai theo bình phương trọng số.

Khi \(\alpha=1/2\),

\[
\left(\frac12\right)^2+
\left(\frac14\right)^2+
\left(\frac18\right)^2+\cdots
=\frac13.
\]

Do đó phương sai giới hạn ở Mát là \(3{,}882/3\approx1{,}29\).

Để không vượt trần công thức, có thể đưa phép tính trọng số \(3/16\) vào ngay trong hình hiện có, dành công thức hiển thị thứ hai cho phép cộng bình phương trọng số.

Một chỉnh sửa khác giúp nối thẳng tới L05-2-19 là làm mờ dần đoạn “khởi tạo” qua các lần bấm. Sinh viên sẽ thấy đồng thời hai hiện tượng.

- Ảnh hưởng của khởi tạo giảm dần về không.
- Mẫu mới luôn còn trọng số lớn nên phương sai không về không khi lợi tức có phương sai dương.

Không nên để câu “ước lượng dao động mãi” được hiểu là kết luận vô điều kiện cho mọi bài toán, kể cả khi mọi mẫu đều bằng nhau.

### 6.4. L05-2-18 — Giữ biểu đồ chi phí, tận dụng phần đuôi

**Tiêu chí — Trực quan hóa, Liên kết ví dụ–toán.**

Biểu đồ hiện tại đã có giá trị giảng dạy cao. Tôi kiểm lại được

\[
\mathbb E[T\mid S_0=\mathrm M]=8,\qquad
\Pr(T>20)\approx0{,}050858.
\]

Vì vậy, các số trên hình đúng.

Nên dùng phần đuôi màu vàng để nối ngược về L05-2-13.

> Giới hạn 20 bước sẽ loại khoảng 5,1% số lượt.

Có thể đặt nội dung này dưới dạng nhãn ngắn bên cột cuối, thay cho nhãn xác suất hiện tại nếu thiếu chỗ.

Câu mở nên ghi rõ số bước kỳ vọng hoặc trung bình. 389 lượt không luôn có tổng độ dài bằng 3.100 bước.

Trang đã tạo được lý do tự nhiên để sang TD(0). Không cần giới thiệu trước công thức TD tại đây.

---

## 7. Kiểm các yêu cầu riêng của tác giả

### 7.1. Trang tiêu đề mạch — L05-2-00

Bốn cụm hiện tại đều là kiến thức thu được. Không cần bổ sung câu dẫn theo NT-RL-18.

Điểm có thể cải thiện là cụm đầu và cụm thứ hai đang khá dài, trong khi chưa có cụm nào nêu giới hạn phải chờ hết lượt.

Có thể rút thành bốn cụm.

- Lợi tức sau lần ghé có kỳ vọng bằng giá trị trạng thái.
- Trung bình lần ghé đầu không chệch.
- Bước học \(1/n\) cho trung bình mẫu.
- Độ lệch chuẩn giảm theo căn bậc hai số mẫu.

Nếu muốn nhấn mạnh mối nối với mạch sau, dùng cụm thứ năm:

- Monte Carlo phải chờ hết lượt.

Đây là tinh chỉnh, không trừ điểm vì trang tiêu đề thiếu câu luận điểm.

### 7.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế

**Lần ghé và lần ghé đầu tiên — L05-2-02 đến L05-2-04.**

Định nghĩa và ví dụ rõ. Phi ví dụ Mát tại \(t=2\) của lượt 1 rất tốt vì vẫn là một lần ghé hợp lệ, chỉ vi phạm tính sớm nhất.

Tự chuyển đang được minh họa nhưng chưa được giải thích bằng lời ở lần dùng đầu. Có thể thay nhãn “tự chuyển” bằng “tự chuyển, vẫn ở Mát”.

**Quy tắc mọi lần ghé — L05-2-03, L05-2-16.**

Có bảng so sánh và kết quả hội tụ. Thiếu một lần tính kết quả theo đúng quy tắc gom mẫu. Hình đề xuất ở mục 4.3 giải quyết việc này.

**Bước học — L05-2-07, L05-2-08, L05-2-17.**

Đã có định nghĩa, trục số, phi ví dụ bước học bằng hai và trường hợp riêng \(1/n\).

Nên viết “Với bước học bằng 2…” thay cho “Bước học 2…” để tránh nhầm với lần cập nhật thứ hai.

Phi ví dụ này hợp lệ trong phạm vi định nghĩa đã chọn \(\alpha\in(0,1]\). Không nên diễn giải thành mọi thuật toán với bước học lớn hơn một đều sai.

**Mục tiêu Monte Carlo — L05-2-09.**

Có định nghĩa, ví dụ và phi ví dụ đúng một thuộc tính. Thiếu ký hiệu nối \(Y\) với \(G_t\) và liên hệ thực tế.

**Không chệch — L05-2-14, L05-2-19.**

Có biểu thức định nghĩa và phi ví dụ bước học hằng rất phù hợp. Phải sửa lời giải phương án c như mục 4.1.

**Điểm trừ Ý đồ của mạch và Từ lý thuyết đến thuật toán — L05-2-03, L05-2-09.** Các khái niệm chưa được nối lại với ứng dụng đã có ở mạch 1.

Đề nghị thêm một câu ở L05-2-03, nơi được hưởng trần 80 âm tiết.

> AlphaGo lấy mỗi ván một thế cờ để giảm phụ thuộc giữa các mẫu.

Cần diễn đạt đây là sự tương đồng về cách hạn chế phụ thuộc. AlphaGo không vì thế trở thành một ví dụ trực tiếp của thuật toán Monte Carlo lần ghé đầu tiên dạng bảng.

### 7.3. Ký hiệu, thuật ngữ và câu đủ nghĩa

**L05-2-03.** Nên viết “Gọi \(t_k\) là thời điểm ghé \(s\) lần thứ \(k\) trong lượt”. Hiện tại \(t_k\) được gọi là “lần ghé”, trong khi công thức dùng nó như chỉ số thời gian.

Tiêu đề hiện bị xuống dòng riêng chữ “GHÉ”. Có thể rút thành **So sánh lần ghé đầu và mọi lần ghé** mà vẫn giữ đúng loại trang.

**L05-2-04.** Dòng chú \(N_e(s)\) nên có nhãn “Ký hiệu:”. Nêu rõ \(e\) chỉ lượt đang xét.

**L05-2-05.** Dòng giải thích hàm chỉ báo cũng nên có nhãn “Ký hiệu:”.

**L05-2-07.** Câu “Giá trị mới đi phần \(\alpha\) của sai lệch” hơi gượng. Có thể thay bằng “Dự báo dịch về phía mục tiêu một phần \(\alpha\) của khoảng cách”.

**L05-2-10.** Chuyển “bước hằng tùy chọn” thành “bước học hằng tùy chọn” và ghi rõ \(N\) là bảng đếm mẫu.

**L05-2-12.** Câu kết nên nêu phạm vi so sánh.

> Trên hai lượt này, sai số ở Mát là \(0{,}79\), so với \(2{,}18\) của mô hình đếm.

**L05-2-13.** “Lượt bị cắt bị bỏ” là câu khó đọc. Có thể dùng “Bỏ các lượt chưa kết thúc có thể gây chệch”.

**L05-2-14.** Giải thích luật mạnh số lớn bằng kết luận trung bình mẫu hội tụ về kỳ vọng với xác suất một.

**L05-2-17.** Công thức đầu bỏ đối số trạng thái. Nên có một chú thích ngắn rằng đang xét một trạng thái cố định, rồi giữ cách viết gọn hiện tại.

### 7.4. Mật độ và bố cục

**Tiêu chí bị trừ — Trực quan hóa, Mạch dẫn dắt.**

Tôi kiểm tra sơ bộ số biểu thức nội dòng trực tiếp trong `mach.md`, bỏ công thức hiển thị, tiêu đề và ô bảng. Các trang sau có dấu hiệu vượt trần bốn biểu thức nội dòng.

- **L05-2-01:** 5.
- **L05-2-02:** 5.
- **L05-2-03:** 7.
- **L05-2-05:** 5.
- **L05-2-08:** 7.
- **L05-2-12:** 5.
- **L05-2-19:** 5.
- **L05-2-20:** 5.

Đây là số đếm theo các đoạn TeX trong tệp văn bản. Không có `deck_lint.py` trong thư mục được cung cấp nên tôi không coi đây là kết quả lint chính thức.

Có thể giảm mật độ bằng cách bỏ những biểu thức đã được hình minh họa đầy đủ.

- **L05-2-02:** Câu cuối chỉ cần “Ở lượt 1, Mát đã xuất hiện từ đầu lượt”.
- **L05-2-03:** Câu cuối chỉ cần “Hai lợi tức của Mát trong lượt đầu có chung phần thưởng về sau”.
- **L05-2-08:** Đưa phi ví dụ bước học bằng hai lên một trục số ngắn thay cho câu có nhiều phân số.
- **L05-2-12:** Dùng bảng giữ giá trị và số đếm đầu lượt thay cho việc nhắc toàn bộ bằng ký hiệu trong câu dẫn.
- **L05-2-20:** Gộp điều kiện khởi tạo lên một dòng công thức riêng nếu cần.

Về số phần tử mới, L05-2-03 vừa đưa vào \(t_k\) vừa so sánh quy tắc mọi lần ghé. L05-2-04 vừa dùng \(N_e(s)\) vừa phát biểu mệnh đề. Có thể giới thiệu thời điểm ghé thứ \(k\) ngay trong chú giải hình L05-2-02 và dùng chính bảng L05-2-03 để minh họa số lần ghé trước khi phát biểu mệnh đề.

Không đề nghị thu nhỏ chữ ở bất kỳ trang nào. Các hình vốn đã có nhãn tương đối nhỏ khi chiếu trong giảng đường, đặc biệt L05-2-01, L05-2-06 và L05-2-09.

### 7.5. Ranh giới với Bài 02–04 và các mạch sau

Mạch 2 giữ ranh giới tốt.

- L05-2-01 sử dụng lại định nghĩa giá trị đã học để suy ra cách lấy mẫu.
- L05-2-06 phân biệt đúng trung bình lợi tức với kỳ vọng theo hàm động lực.
- Không định nghĩa lại phương trình Bellman, tính co hay đánh giá chính sách lặp.
- Không áp điều kiện Robbins–Monro của TD cho mọi kết luận về Monte Carlo.
- Không kết luận phương pháp nào luôn chính xác hơn trên mọi dữ liệu.

L05-2-12 nên giữ phạm vi “trên hai lượt này” nhằm nhất quán với so sánh có điều kiện ở L05-4-09 và L05-4-10.

Tôi chưa có ghi chú bài giảng gốc để xác nhận từng giả thiết khớp nguyên văn. Việc kiểm tra trên đây dựa trên các giả thiết xuất hiện trên mặt trang và yêu cầu học phần đã cung cấp.

---

## 8. Thứ tự ưu tiên cho lần chỉnh sửa tiếp theo

### Ưu tiên rất cao

1. **L05-2-19 — Cân bằng trực giác–chứng minh.** Sửa lập luận loại phương án c và làm rõ đơn vị đếm.
2. **L05-2-10, L05-2-13, L05-2-14 — Từ lý thuyết đến thuật toán.** Tách bảo đảm cho lượt hoàn chỉnh khỏi hậu quả của việc loại lượt bị cắt.
3. **L05-2-16 — Liên kết ví dụ–toán.** Thay hình phần chung bằng hình gom tổng và đếm tại Nóng.
4. **L05-2-04, L05-2-05 — Ý đồ của mạch.** Nêu thẳng thời điểm ghé ngẫu nhiên và minh họa ranh giới giữa lịch sử với tương lai.

### Ưu tiên cao

5. **L05-2-07 đến L05-2-09 — Hiểu trực quan thuật toán.** Ghi rõ mục tiêu Monte Carlo và hai dãy bước học.
6. **L05-2-11, L05-2-12 — Trực quan hóa.** Hiện tập trạng thái đã ghé theo từng lần bấm.
7. **L05-2-14 đến L05-2-17 — Mạch dẫn dắt.** Nhóm hai kết quả hội tụ, thêm điểm bất động và nối hai công thức phương sai bằng trọng số.
8. **L05-2-15 — Liên kết ví dụ–toán.** Dùng đồ thị độ lệch chuẩn thay cho phân số kỳ vọng bình phương thiếu đường dẫn.

### Ưu tiên hoàn thiện

9. **L05-2-03, L05-2-09 — Ý đồ của mạch.** Nối lại ứng dụng AlphaGo bằng hai câu ngắn.
10. **L05-2-01 đến L05-2-20 — Trực quan hóa.** Rà mật độ biểu thức, nhãn ký hiệu và các tiêu đề xuống dòng.
11. **L05-2-06, L05-2-12 — Cân bằng trực giác–chứng minh.** Tận dụng việc mẫu thứ hai làm sai số tăng để phân biệt hội tụ với cải thiện sau từng mẫu.

Toàn bộ các thay đổi này có thể thực hiện bằng hoán đổi trang, thay hình và rút chữ trong 21 trang hiện có.

---

## 9. Câu hỏi cho tác giả

Các vấn đề dưới đây không được tính vào điểm trừ.

1. **L05-2-04.** Số “05.4” trong “Mệnh đề 05.4” có phải số tham chiếu học thuật thống nhất với ghi chú hay thuộc loại mã nội bộ không hiển thị trên mặt trang? Báo cáo không trừ điểm vì số này.
2. **L05-2-08, L05-2-11, L05-2-12.** Quy tắc đếm bốn ký hiệu nội dòng của công cụ lint có tính các tiêu đề cột và biểu thức trong ô bảng hay không? Tôi đã loại các ô bảng khỏi số đếm sơ bộ.
3. **L05-2-20.** Chưa có tệp bài tập để kiểm tra đề này trùng với bài nào trong danh sách L05-5-06. Tôi chỉ xác nhận được yêu cầu về vị trí, hình thức và việc không hiện lời giải.

Không có điểm trừ nội dung nào trong báo cáo đòi hỏi phải tăng số trang, thêm ví dụ tính tay thứ hai hoặc vi phạm luật cố định của học phần.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L05-2-01, L05-2-06 và L05-2-12 đã nối rõ vấn đề với kết quả, nhưng vai trò của thời điểm ghé ngẫu nhiên ở L05-2-04 vẫn cần tự suy ra. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Sinh viên kể lại được thuật toán chính và lý do lấy trung bình, còn phải đoán cách xử lý lượt bị cắt và phân biệt hai dãy bước học ở L05-2-07, L05-2-08, L05-2-13. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8. Vòng thuật toán đầy đủ nhưng thứ tự L05-2-08 và L05-2-09, phần đánh giá xen kẽ cùng điểm bất động còn thiếu ở L05-2-14 làm gián đoạn lập luận. |
| Trực quan hóa | 8 | Mốc 8. Các hình L05-2-01, L05-2-04, L05-2-06 và L05-2-07 mang ý chính rất tốt, trong khi L05-2-13, L05-2-15 và L05-2-16 chưa trực quan hóa điều mới cần hiểu. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Phép cập nhật và chạy tay gắn chặt với xe đua, nhưng L05-2-15 đến L05-2-17 còn số liệu và công thức thiếu đường tính hoặc phép thay số tương ứng. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8. Mệnh đề về lần ghé có trực giác tốt, nhưng lập luận hội tụ mọi lần ghé ở L05-2-16 còn thiếu mắt xích và lời giải L05-2-19 dùng tương quan để loại phương án c chưa đủ căn cứ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Phần lớn listing được chuẩn bị bằng tính chất và ví dụ, riêng việc bỏ lượt bị cắt ở L05-2-10 chưa khớp bảo đảm không chệch trên L05-2-14. |
