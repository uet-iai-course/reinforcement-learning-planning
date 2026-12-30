# Nhận xét của Codex: mạch 3 "Sai phân thời gian TD(0)", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `a192161`; 17 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-12, L05-3-13, L05-3-14, L05-3-15, L05-3-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach3-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Sai phân thời gian TD(0)" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/3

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
# Nhận xét mạch 3 — Sai phân thời gian TD(0), Bài 05

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở mạch trước, em đã biết dùng Monte Carlo để ước lượng giá trị của một chính sách khi không biết hàm động lực. Nhưng em phải chờ hết lượt mới cập nhật được, thậm chí có chính sách khiến xe chạy mãi mà em không cập nhật được lần nào.

Phần này dạy em cách học ngay sau mỗi lần chuyển trạng thái bằng cách sử dụng dự báo hiện có cho phần đường chưa quan sát, rồi xem cách làm ấy ảnh hưởng thế nào đến độ chệch, phương sai và khả năng hội tụ.

### 1.2. Các phương pháp và thuật toán

#### Đánh giá chính sách lặp — phương pháp đã học ở Bài 04

**Ý tưởng.** Xét mọi khả năng có thể xảy ra sau một bước rồi lấy trung bình theo xác suất của chúng.

Từ cây bên trái ở L05-3-02, em thực hiện như sau.

1. Đứng ở Mát, xét hai hành động chậm và nhanh.
2. Xét những trạng thái mà mỗi hành động có thể đưa xe đến.
3. Với mỗi nhánh, cộng phần thưởng vừa nhận với dự báo đã chiết khấu ở trạng thái kế tiếp.
4. Lấy trung bình theo xác suất chọn hành động và xác suất chuyển trạng thái.
5. Lặp lại việc đánh giá để bảng dự báo tiến về giá trị của chính sách.

Khi bảng ban đầu bằng không, em tính được giá trị cập nhật ở Mát là một phẩy năm.

Phương pháp này cho em một mốc đối chiếu. Tuy nhiên, bài toán hiện tại không cho xác suất chuyển nên em không thể thực hiện trực tiếp phép lấy trung bình trên cây.

#### Monte Carlo lần ghé đầu tiên

**Ý tưởng.** Dùng kết quả thực sự thu được từ lần ghé đầu tiên đến hết lượt để sửa dự báo.

Em đã học cách làm ở mạch 2.

1. Cho xe chạy theo chính sách đang đánh giá.
2. Chờ xe kết thúc lượt.
3. Tính ngược lợi tức từ cuối lượt.
4. Duyệt xuôi để tìm lần ghé đầu tiên của mỗi trạng thái.
5. Tăng số mẫu và sửa dự báo theo lợi tức tương ứng.
6. Giữ bảng dự báo và bảng đếm cho lượt tiếp theo.

Cách này có cơ sở vì lợi tức sau lần ghé đầu tiên có kỳ vọng bằng giá trị em cần tìm.

So với đánh giá chính sách lặp, em chỉ cần dữ liệu quan sát. Đổi lại, em phải đợi phần đường còn lại của lượt.

L05-3-01 cho em thấy hai mức độ của khó khăn này. Trong lượt 1, em đợi bốn lần chuyển mới sửa hai ô. Dưới chính sách luôn đi nhanh ở Mát và đi chậm ở Nóng, em không bao giờ thu được một lượt kết thúc.

Em còn gặp một điều khó hiểu ở đây. Hình ghi “không có lợi tức nào”, trong khi bên cạnh lại cho hai giá trị hữu hạn của chính sách. Sự khác biệt giữa lợi tức tồn tại về mặt toán học và lợi tức hoàn chỉnh mà thuật toán quan sát được **không rút ra được từ trang chiếu L05-3-01**.

#### TD(0)

**Ý tưởng.** Sau một lần chuyển, dùng phần thưởng vừa nhận và dự báo tại nơi vừa đến để sửa dự báo tại nơi vừa rời.

Em thực hiện như sau.

1. Khởi tạo bảng dự báo và bảng đếm bằng không.
2. Quan sát trạng thái đầu lượt.
3. Chọn hành động theo chính sách đang đánh giá.
4. Quan sát phần thưởng và trạng thái kế tiếp.
5. Đọc dự báo hiện có ở trạng thái kế tiếp. Nếu đã vào trạng thái kết thúc thì dùng giá trị không.
6. Ghép phần thưởng với dự báo đã chiết khấu để tạo mục tiêu.
7. Lấy mục tiêu trừ dự báo cũ tại trạng thái vừa rời.
8. Tăng bộ đếm của trạng thái vừa rời.
9. Chọn bước học và sửa một phần sai lệch vừa tính.
10. Nếu đã kết thúc hoặc hết số bước cho phép thì dừng lượt. Nếu chưa thì tiếp tục từ trạng thái vừa đến.
11. Sang lượt mới, giữ lại các dự báo và bộ đếm đã học.

Chẳng hạn, lần đầu xe đi nhanh từ Mát sang Nóng, em nhận hai điểm. Dự báo ở Nóng đang bằng không nên mục tiêu là hai. Với bước học một nửa, em sửa dự báo ở Mát từ không lên một.

Ngay sau đó, xe từ Nóng trở về Mát. Em dùng được chính con số một vừa học để sửa dự báo ở Nóng.

Đây là chỗ em thấy TD khác Monte Carlo rõ nhất. **Một dự báo vừa được sửa có thể tham gia ngay vào lần cập nhật tiếp theo.**

Em cũng hiểu tại sao cách này có thể giải bài toán. Trung bình của những mục tiêu một bước, khi giữ nguyên bảng hiện tại, cho kết quả của phép cập nhật Bellman. Phép cập nhật ấy có điểm bất động là giá trị mà em cần tìm. Mạch này cho biết thêm điều kiện để các cập nhật từ mẫu tiến về điểm đó.

Tuy nhiên, em còn phải tự nối một số ý.

- **L05-3-02, L05-3-11, L05-3-13.** Vì sao một nhánh được lấy mẫu có thể thay cho phép tính trên cả cây, và cách khai thác điều đó để tìm điểm bất động, **không rút ra được từ trang chiếu** một cách liền mạch.
- **L05-3-07.** Thứ tự thực hiện dòng dừng lượt và dòng tăng thời gian **không rút ra được từ trang chiếu** một cách chắc chắn nếu em chuyển nguyên mã giả sang chương trình.
- **L05-3-08–09.** Em có thể tự đếm số lần cập nhật từ các hàng, nhưng diễn biến của bảng đếm và vai trò của nó khi đang dùng bước hằng **không rút ra được từ trang chiếu** nếu chỉ đọc bảng chạy tay.
- **L05-3-00–03.** Ý nghĩa riêng của số 0 trong tên TD(0) **không rút ra được từ trang chiếu**.

#### Hai cách chọn bước học

**Ý tưởng.** Bước học quyết định mỗi lần sửa thì dự báo đi bao xa về phía mục tiêu.

Với bước hằng một nửa, em luôn đi nửa khoảng cách tới mục tiêu, bất kể đã gặp trạng thái đó bao nhiêu lần.

Với bước học theo bộ đếm, lần đầu em nhận toàn bộ mục tiêu, lần tiếp theo nhận một nửa, rồi một phần ba, một phần tư và cứ thế giảm dần.

Mạch 2 đã chỉ cho em thấy cách thứ hai tạo ra trung bình mẫu của các lợi tức Monte Carlo. Sang TD, mục tiêu lại phụ thuộc vào bảng đang thay đổi.

Vì sao cùng một cách chọn bước học mà lập luận hội tụ của Monte Carlo không thể áp dụng trực tiếp cho TD **không rút ra được từ trang chiếu L05-3-07, L05-3-13–14** một cách đầy đủ.

#### Liên hệ với TD-Gammon

Từ L05-1-09 và L05-3-05, em hiểu một chương trình chơi cờ có thể dùng dự báo ở thế cờ kế tiếp để sửa dự báo ở thế cờ hiện tại, ngay cả khi chưa biết kết quả cuối ván.

Mạch mở đầu đã cho biết TD-Gammon thay đổi chính sách trong khi học. Vì thế, em hiểu đây là ứng dụng của ý tưởng sử dụng dự báo kế tiếp. Em chưa có căn cứ để áp dụng nguyên vẹn định lý hội tụ của bài cho chương trình này.

### 1.3. Các công thức chính

#### L05-3-01 — Giá trị của chính sách có lượt không kết thúc

\[
v_{\pi_1}=\left(\frac72;\frac52\right).
\]

Em hiểu hai số lần lượt là giá trị đúng ở Mát và Nóng khi xe tuân theo chính sách được mô tả.

Chúng cho thấy một chính sách vẫn có giá trị cần học dù xe không bao giờ Quá nhiệt.

Cách thu được hai con số này từ chính sách và động lực của xe **không rút ra được từ trang chiếu L05-3-01** nếu chỉ sử dụng dữ liệu đang hiện. Em có thể dùng chúng làm mốc so sánh được cho trước.

#### L05-3-02 — Từ lợi tức đến mục tiêu một bước

\[
G_t=R_{t+1}+\gamma G_{t+1}.
\]

- \(G_t\) là lợi tức tính từ trạng thái hiện tại.
- \(R_{t+1}\) là phần thưởng em vừa quan sát.
- \(G_{t+1}\) là lợi tức của phần đường tiếp theo.
- \(\gamma\) làm giảm trọng lượng của phần đường tiếp theo.

Monte Carlo chờ để biết phần còn lại thực sự đem về bao nhiêu. TD thay phần chưa biết bằng dự báo hiện có ở trạng thái kế tiếp.

Ở cây bên trái, kết quả trung bình là \(3/2\). Ở cây bên phải, nhánh em quan sát được cho mục tiêu \(2\). Sau khi sửa một nửa sai lệch, dự báo mới là \(1\).

Em đọc được cả ba số, nhưng quan hệ giữa chúng với phép lấy mẫu của cập nhật Bellman **không rút ra được từ trang chiếu L05-3-02** nếu chưa đọc các trang đánh giá phía sau.

#### L05-3-03 — Mục tiêu, sai số và lượng cập nhật

Em có thể viết lại công thức trên trang thành ba thao tác.

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),\qquad
\delta_t=Y_t-V(S_t).
\]

\[
V(S_t)\leftarrow V(S_t)+\alpha\delta_t.
\]

Mục tiêu là dự báo mới hình thành từ thông tin vừa nhận. Sai số TD đo khoảng cách có dấu từ dự báo cũ tới mục tiêu. Bước học quyết định phần sai số được dùng để sửa bảng.

Ở lần chuyển thứ hai của lượt 1, em nhận một điểm, đọc giá trị Mát bằng một nên mục tiêu bằng \(3/2\). Dự báo Nóng đang bằng không nên sai số cũng bằng \(3/2\). Em tăng dự báo Nóng lên \(3/4\).

Đến hàng \(t=2\) ở L05-3-08, em mới thấy rõ các đại lượng khác nhau.

- Dự báo cũ là \(1\).
- Mục tiêu là \(19/8\).
- Sai số là \(11/8\).
- Lượng tăng thực tế là \(11/16\).

#### L05-3-04–05 — Mục tiêu bootstrap

Em hiểu một mục tiêu bootstrap phụ thuộc vào một giá trị mà thuật toán vẫn đang học.

Ở chuyển Nóng sang Mát, mục tiêu đọc giá trị Mát vừa được sửa.

\[
Y_1=1+\frac12\cdot1=\frac32.
\]

Ở chuyển Nóng sang Quá nhiệt, giá trị tiếp nối được cố định bằng không.

\[
Y_3=-10+\frac12\cdot0=-10=G_3.
\]

Cùng một công thức TD có thể tạo ra mục tiêu bootstrap hoặc mục tiêu không bootstrap. Nếu hệ số chiết khấu bằng không, cả Monte Carlo và TD đều chỉ sử dụng phần thưởng đầu tiên.

#### L05-3-06 — Quan hệ giữa sai số Monte Carlo và sai số TD

\[
G_t-V(S_t)=
\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Vế trái đo chênh lệch giữa lợi tức thực tế và dự báo ban đầu.

Vế phải cộng các sai số TD từ thời điểm đang xét đến cuối lượt. Sai số ở càng xa thì trọng lượng càng nhỏ. Mỗi dự báo trung gian xuất hiện một lần với dấu cộng và một lần với dấu trừ nên các cặp này triệt tiêu.

Trên lượt 1, với bảng cố định \((1;-5)\), em kiểm tra được

\[
-\frac32+\frac{13}4-\frac38-\frac58
=\frac34
=\frac74-1.
\]

Em hiểu lý do phải dùng cùng một bảng trong phép rút gọn.

Tuy nhiên, nguồn gốc của bảng \((1;-5)\) và điều gì xảy ra nếu em cộng luôn các sai số của bảng chạy tay trực tuyến **không rút ra được từ trang chiếu L05-3-06, L05-3-08–09**.

#### L05-3-07–10 — Bộ đếm, bước học và hai lượt chạy

\[
N(s)\leftarrow N(s)+1,\qquad
\alpha=\frac1{N(s)}
\]

khi không chọn bước hằng.

Em hiểu mỗi trạng thái có một bộ đếm riêng. Càng sửa một ô nhiều lần thì bước học mặc định của ô đó càng nhỏ.

Trong hai lượt chạy tay, bài chọn bước hằng \(1/2\). Em theo được các bảng giá trị

\[
(0;0)
\longrightarrow
\left(\frac{27}{16};-\frac{37}{8}\right)
\longrightarrow
\left(\frac{93}{128};-\frac{117}{16}\right).
\]

Ở tự chuyển đầu lượt 2, cùng một ô Mát xuất hiện hai lần trong phép tính sai số. Cả hai lần đều phải đọc giá trị trước khi cập nhật.

Ở điểm cắt quan sát, mục tiêu vẫn là

\[
Y=R_L+\frac12 V(S_L).
\]

Xe còn có thể chạy tiếp nên em vẫn dùng dự báo ở nơi vừa tới.

Cuối lượt 2, em thấy TD có sai số nhỏ hơn Monte Carlo ở Mát nhưng lớn hơn ở Nóng. Hai phương pháp đang dùng hai cách chọn bước học khác nhau. Phần chênh lệch nào do mục tiêu, phần nào do bước học **không rút ra được từ trang chiếu L05-3-09**.

#### L05-3-11 — Sai số TD trung bình và độ chệch của mục tiêu

\[
\mathbb E_\pi[\delta_t\mid S_t=s]
=(T_\pi V)(s)-V(s).
\]

Nếu giữ nguyên bảng và quan sát nhiều chuyển bắt đầu từ cùng một trạng thái, sai số TD trung bình bằng chênh lệch giữa kết quả cập nhật Bellman và dự báo đang có.

\[
\mathbb E_\pi[Y_t\mid s]-v_\pi(s)
=\gamma\sum_{s'}P_\pi(s'\mid s)
[V(s')-v_\pi(s')].
\]

Em hiểu sai số ở các trạng thái kế tiếp truyền về mục tiêu hiện tại. Trạng thái càng dễ được chuyển đến thì sai số ở đó càng có trọng lượng lớn.

Ở Mát, khi bảng bằng không, em phân biệt được hai khoảng cách.

- Từ dự báo hiện tại đến mục tiêu trung bình là \(3/2\).
- Từ giá trị đúng đến mục tiêu trung bình là \(3/34\).

Hai trọng số \(3/4\) và \(1/4\) có thể tính lại từ cây ở L05-3-02. Nhưng cách ghép các nhánh hành động thành hai xác suất trạng thái **không rút ra được từ trang chiếu L05-3-11** nếu không quay lại cây đó.

#### L05-3-12 — Phương sai của mục tiêu lý tưởng

\[
Y_t^*=R_{t+1}+\gamma v_\pi(S_{t+1}).
\]

Em hình dung bảng dự báo đã đúng hoàn toàn. Em vẫn chưa biết xe sẽ đi theo nhánh nào ở bước đầu. Sau khi biết bước đầu, em dùng giá trị đúng của nơi vừa tới để đại diện cho tương lai.

\[
\begin{aligned}
\operatorname{Var}_\pi(Y_t^*\mid s)
={}&\operatorname{Var}_\pi(G_t\mid s)\\
&-\gamma^2\mathbb E_\pi[
\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\mid s].
\end{aligned}
\]

Phương sai của lợi tức gồm phần bất định của bước đầu và phần bất định còn lại sau bước đầu. Mục tiêu lý tưởng loại bỏ phần bất định thứ hai.

Ở Mát, phương sai giảm từ \(3{,}88\) xuống \(1{,}35\). Ở Nóng, phương sai giảm từ \(28{,}90\) xuống \(26{,}85\).

Cách thu được \(28{,}902\) tại Nóng, vai trò cụ thể của tính Markov và lý do phần tương lai được nhân với bình phương hệ số chiết khấu **không rút ra được từ trang chiếu L05-3-12** một cách trực tiếp.

#### L05-3-13–14 — Điều kiện hội tụ

\[
\sum_{n\ge1}\alpha_n(s)=\infty,\qquad
\sum_{n\ge1}\alpha_n(s)^2<\infty.
\]

Em hiểu điều kiện thứ nhất giúp thuật toán còn khả năng sửa những dự báo sai. Điều kiện thứ hai giúp kiểm soát ảnh hưởng tích lũy của nhiễu.

Bước học \(1/n\) thỏa cả hai điều kiện. Bước hằng không thỏa điều kiện thứ hai.

Nếu mỗi trạng thái chưa kết thúc được cập nhật vô hạn lần, những điều kiện cần thiết được bảo đảm thì bảng tiến về giá trị đúng với xác suất một.

Quan hệ cụ thể giữa \(n\), bộ đếm của từng ô và điểm bất động của phép cập nhật trung bình **không rút ra được từ trang chiếu L05-3-13** nếu em chưa tự ghép với listing và kiến thức Bài 04.

Em cũng chưa thể giải thích đầy đủ vì sao bảng so sánh ở L05-3-14 ghi rằng với bước hằng, kỳ vọng của Monte Carlo tiến về giá trị đúng còn TD trực tuyến có thể lệch.

#### L05-3-15 — Phương sai khi bảng sai

Với bảng dự báo Mát bằng không và Nóng bằng âm hai mươi, ba nhánh tạo ra ba mục tiêu \(1,2,-8\).

Em lấy trung bình có trọng số của các mục tiêu, lấy trung bình bình phương rồi trừ bình phương trung bình.

\[
\mathbb E[Y\mid\mathrm M]=-1,\qquad
\mathbb E[Y^2\mid\mathrm M]=17{,}5.
\]

\[
\operatorname{Var}(Y\mid\mathrm M)
=17{,}5-(-1)^2=16{,}5.
\]

Con số này lớn hơn phương sai lợi tức tại Mát. Em hiểu tại sao trang định lý phải giới hạn kết luận cho mục tiêu lý tưởng.

#### L05-3-16 — Vận dụng vào dự báo thời gian về nhà

Em hiểu phần thưởng là số phút đi thêm giữa hai mốc liên tiếp. Sai số Monte Carlo so sánh thời gian còn lại thực tế với dự báo. Sai số TD so sánh thời gian vừa đi cộng dự báo mới với dự báo trước đó.

Em cần giữ nguyên bảng dự báo để kiểm tra quan hệ giữa hai loại sai số.

Lý do bài tập này có thể dùng hệ số chiết khấu bằng một trong khi giả thiết chung đầu bài yêu cầu nhỏ hơn một **không rút ra được từ trang chiếu L05-3-16** nếu em chưa tự phân biệt phép tính trên một lượt hữu hạn với định lý hội tụ.

---

## 2. Nhận định chung về bản sau chỉnh sửa

**Bản hiện tại đã cải thiện một số chi tiết về độ chính xác của phát biểu và mã giả. Ba vấn đề lớn nhất của lần nhận xét trước vẫn còn gần như nguyên vẹn.**

1. Sinh viên chưa nhìn thấy trọn vẹn đường đi từ một chuyển quan sát được đến kỳ vọng Bellman và điểm bất động.
2. Sinh viên chưa có đối chứng trực tiếp giữa bảng cố định trong chứng minh và bảng thay đổi khi chạy TD.
3. Bộ đếm, lựa chọn bước học và định lý hội tụ vẫn nằm ở những trang tách rời.

Phần tốt nhất vẫn là L05-3-02, L05-3-05, L05-3-08–12 và L05-3-15. Bản thân các hình và số liệu ở những trang này đủ tốt để xây dựng một mạch giảng đạt mức 9 nếu tổ chức lại quan hệ giữa chúng.

Tôi đã đối chiếu 17 ảnh, văn bản và các lượt bấm trong `mach.md`, bối cảnh ở `cac-mach-khac.md` và các đề xuất trong `nhan-xet-truoc.md`. Trang web của Bài 05 không truy cập được trong lần kiểm tra này. Tôi lấy bản đính kèm làm căn cứ chấm, không sử dụng ghi chú diễn giả.

Tệp nhận xét trước không chứa toàn bộ ảnh và mã nguồn phiên bản cũ. Vì vậy, dưới đây tôi phân biệt những thay đổi xác nhận được, những đề xuất đã được đáp ứng trong bản hiện tại và những điểm mạnh vốn đã có từ trước.

## 3. Đối chiếu các đề xuất của lần trước

### 3.1. Những thay đổi đã thực hiện tốt

**L05-3-07 — Sửa phạm vi chú thích trong hàm cập nhật.**

Lần trước ghi nhận chú thích “dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH”. Bản hiện tại đã đổi thành “dòng 3–5”.

Đây là thay đổi đúng. Phần tăng bộ đếm, chọn bước học và sửa dự báo thực sự kế thừa quy tắc của Monte Carlo tại L05-2-10. Dòng tính sai số được tách riêng.

**Mức đáp ứng: tốt.**

**L05-3-13 — Loại trạng thái kết thúc khỏi giả thiết cập nhật vô hạn lần.**

Bản hiện tại ghi rõ “mọi ô không kết thúc cập nhật vô hạn lần”. Điều này giải quyết được mâu thuẫn trước đây giữa định lý hội tụ và quy ước giữ giá trị Quá nhiệt bằng không.

Việc ghi thêm “xác suất 1” cũng làm rõ tính chất của giả thiết về độ phủ.

**Mức đáp ứng: tốt đối với đề xuất cụ thể này.**

**L05-3-16 — Giữ bài lái xe về nhà đúng vai trò bài tập.**

Trang vẫn chỉ chứa đề bài, có điều kiện kết thúc, cách xác định phần thưởng, hệ số chiết khấu và yêu cầu giữ nguyên bảng.

Đây là lựa chọn phù hợp với giới hạn một ví dụ tính tay xuyên suốt bài. Không cần chuyển bài tập thành một ví dụ giảng giải thứ hai.

**Mức đáp ứng: tốt về vai trò và phạm vi.**

### 3.2. Những đề xuất mới được thực hiện một phần

**L05-3-09 — Xác định vị trí của khoản phạt.**

Câu cũ được nhận xét là “ở hàng 2”, bản hiện tại đã dùng “ở \(t=1\)”. Chỉ số thời gian chính xác hơn, nhưng vẫn thiếu thông tin quan trọng nhất là khoản phạt đó thuộc **cuối lượt 1**.

**Mức đáp ứng: một phần nhỏ.**

**L05-3-11 — Phân biệt sai số trung bình và độ chệch.**

Hình hiện có đủ ba mốc, mũi tên thể hiện sai số trung bình và ô phóng đại độ chệch. Đây là một hình tốt, đáp ứng phần lớn mục đích trực quan của góp ý trước.

Phần còn thiếu là nguồn gốc các trọng số và phép trừ hai phương trình Bellman để giải thích công thức độ chệch.

**Mức đáp ứng: khá tốt về hình, một phần về lập luận.**

**L05-3-13–14 — Ví dụ và phi ví dụ về bước học.**

Đã có đủ hai tổng, phép đối chiếu \(1/n\) và bước hằng. Tuy nhiên, ví dụ vẫn đặt ở trang sau, chưa gắn với bộ đếm của chính hai lượt vừa chạy.

**Mức đáp ứng: đủ thành phần, chưa giải quyết được sự phân tán.**

**L05-3-16 — Làm rõ điều kiện của bài tập.**

Câu mở đầu đã đủ dữ liệu để tính. Đề bài vẫn yêu cầu nhớ số hiệu Mệnh đề 05.17 và chưa giải thích phạm vi riêng của \(\gamma=1\).

**Mức đáp ứng: một phần.**

### 3.3. Những đề xuất quan trọng chưa được thực hiện

- **L05-3-00:** Chưa rút năm câu dài thành các cụm kiến thức sau mạch.
- **L05-3-01:** Chưa sửa nhãn “không có lợi tức nào”, chưa làm nổi số lần ghi bảng.
- **L05-3-02:** Chưa đặt \(3/2\), \(2\) và \(1\) trên cùng một trục. Chưa phân biệt rõ mô hình dùng để đối chiếu với thông tin tác tử được sử dụng.
- **L05-3-03:** Chưa sắp xếp công thức theo thứ tự tạo mục tiêu, tính sai số, sửa dự báo.
- **L05-3-04–05:** Chưa có minh họa ô đang học tình cờ bằng không vẫn tạo mục tiêu bootstrap.
- **L05-3-06:** Chưa đổi vị trí, chưa cho hiện dần các cặp triệt tiêu, chưa có đối chứng với tự chuyển ở lượt 2.
- **L05-3-07:** Chưa tách thao tác dừng và tăng thời gian, chưa đưa bước hằng tùy chọn vào chữ ký thủ tục.
- **L05-3-08–09:** Chưa có bảng giá trị và bộ đếm thay đổi theo từng lần bấm.
- **L05-3-10:** Chưa tận dụng ba hàng hình để thay phần diễn giải trùng lặp.
- **L05-3-12:** Chưa minh họa phần ngẫu nhiên được loại bỏ và nguồn số liệu phương sai tại Nóng.
- **L05-3-14:** Chưa sửa bốn hàng so sánh được chỉ ra lần trước.
- **L05-3-15:** Chưa đưa phản ví dụ sát định lý. Ba mục tiêu, phép tính và lời giải vẫn hiện cùng một lần bấm.

Nhìn chung, các thay đổi xác nhận được chủ yếu nằm ở mức câu chữ và điều kiện phát biểu. Việc tổ chức lại trải nghiệm học của sinh viên vẫn là công việc chính của vòng biên tập tiếp theo.

---

## 4. Kiểm tra trình tự NT-RL-14 theo mười bước

Bài hiện có **72 trang, 5 mạch**, gồm 10 trang mở đầu, 21 trang Monte Carlo, 17 trang TD(0), 16 trang cập nhật theo lô và 8 trang Tổng kết. Bài đã đạt trần số trang.

Tôi chỉ chấm mạch 3. Những trang thuộc mạch khác dưới đây được dùng để kiểm tra sự liên tục của bài toán.

### 4.1. Trình tự toàn bài

1. **Bài toán — L05-1-01–05, L05-1-10.** Đạt. Bìa không có câu luận điểm. Giới hạn của Bài 04, chính sách cố định, dữ liệu đầu vào và giá trị cần ước lượng đều đã được xác lập.

2. **Ví dụ — L05-1-06–08.** Đạt. Xe đua, chính sách chọn đều, hai lượt chung và hệ số chiết khấu bằng một nửa được xác lập rõ. Mô hình đếm tạo ra một mốc để so sánh.

3. **Ứng dụng thực tế — L05-1-09, L05-5-07.** Đạt đối với TD-Gammon. Có ứng dụng và nguồn Tesauro. L05-3-05 quay lại ứng dụng đúng chỗ.

4. **Tính chất của bài toán — L05-2-01–05.** Đạt. Mạch chính đã xây dựng tính chất kỳ vọng của lợi tức sau lần ghé, có trực giác và ý tưởng chứng minh.

5. **Ý tưởng và cập nhật tính tay — L05-2-06–09, L05-3-02.** Đạt. Monte Carlo có cập nhật trên trung bình mẫu. TD có một cập nhật đầy đủ từ Mát sang Nóng.

6. **Listing và hàm con — L05-2-10, L05-3-07.** Đạt về cấu trúc. TD có tô phần thay đổi và sử dụng hàm con đặt tên. Một số thao tác cần viết rõ hơn.

7. **Chạy tay hiện dần và cài đặt — L05-2-11–13, L05-3-08–10.** Đạt. Listing TD được theo ngay bởi hai lượt chạy tay có fragment, sau đó là trang cài đặt không có đoạn mã.

8. **Đánh giá — L05-2-14–18, L05-3-11–14.** Đủ nội dung chính. Riêng TD còn thiếu sự nối kết giữa điểm bất động, bộ đếm và lịch bước học.

9. **Cải tiến — L05-3-01–14, L05-4-01–11.** Đúng cấu trúc lớn. TD xuất phát từ giới hạn Monte Carlo cập nhật 0 lần khi lượt không kết thúc. Cập nhật theo lô xuất phát từ độ lệch \(1{,}36\) khi đảo hai lượt. Cả hai đều quay lại cùng bài toán dự đoán.

10. **Câu hỏi và bài tập — L05-2-19–20, L05-3-15–16, L05-4-12–15.** Đạt. Mỗi mạch nội dung có câu hỏi nhanh. Bài tập riêng của TD không có lời giải trên mặt trang. Bài tổng hợp có lời giải ở cuối mạch nội dung cuối.

Không cần bổ sung một vòng thuật toán đầy đủ khác cho TD(0).

### 4.2. Những chỗ lệch trình tự cần trừ điểm

**L05-3-02 → L05-3-07 — Mạch dẫn dắt.**

Sau khi xem một cập nhật mẫu, sinh viên phải đi qua bốn trang trước khi thấy listing.

Các trang định nghĩa mục tiêu và bootstrap vẫn trực tiếp phục vụ việc hiểu thuật toán. Riêng L05-3-06 đưa vào một chế độ sử dụng bảng khác ngay khi sinh viên đang học cách sửa bảng trực tuyến.

Đây là chỗ chuyển đột ngột đáng kể nhất.

**L05-3-12 → L05-3-15 — Mạch dẫn dắt.**

Định lý phương sai và phản ví dụ kiểm tra điều kiện của định lý bị ngăn cách bởi hội tụ và bảng so sánh.

Sinh viên phải ghi nhớ điều kiện “lý tưởng” trong khi chuyển sang một vấn đề khác. Phản ví dụ mất bớt tác dụng giải thích.

**L05-3-13 → L05-3-14 — Mạch dẫn dắt.**

Điều kiện Robbins–Monro xuất hiện trước, ví dụ và phi ví dụ của điều kiện lại nằm dưới bảng so sánh. Đây là một lần ngắt mạch có thể sửa ngay bằng cách di chuyển nội dung.

**L05-3-14 → L05-4-01 — Mạch dẫn dắt.**

Trang so sánh chưa kết thúc bằng giới hạn hữu hạn mẫu của TD trực tuyến. Sinh viên chỉ thấy lý do phải cải tiến tiếp khi sang mạch 4.

Nên chuẩn bị câu nối ở L05-3-14, giữ con số \(1{,}36\) tại L05-4-01.

### 4.3. Thứ tự đề xuất cho 17 trang hiện có

Giữ mã trang hiện tại để tiện đối chiếu.

- **Động cơ và ý tưởng:** L05-3-00 → 01 → 02 → 03.
- **Bootstrap và ứng dụng:** L05-3-04 → 05.
- **Thuật toán và thực hành:** L05-3-07 → 08 → 09 → 10.
- **Quan hệ với Monte Carlo:** L05-3-06.
- **Đánh giá:** L05-3-11 → 12 → 15 → 13 → 14.
- **Bài tập:** L05-3-16.

Với thứ tự này, sinh viên đã thực sự sửa bảng qua bảy chuyển trước khi được yêu cầu phân biệt bảng thay đổi với bảng cố định. Phản ví dụ phương sai cũng trở thành một phép kiểm tra trực tiếp của định lý vừa học.

---

## 5. Góp ý cụ thể theo trang

### 5.1. L05-3-00 — Rút dòng khóa về đúng vai trò

**Tiêu chí bị trừ — Ý đồ của mạch, Trực quan hóa.**

Trang hiện có năm cụm kiến thức đúng hướng, nhưng phần chữ dưới tiêu đề vẫn khoảng 87 đơn vị theo cách đếm sơ bộ. Sinh viên phải đọc cả giả thiết và kết luận hội tụ trước khi nhìn thấy một cập nhật.

Cụm “bước học giảm đủ chậm” cũng chỉ diễn đạt được một phía của điều kiện Robbins–Monro. Lịch giảm quá chậm vẫn có thể vi phạm điều kiện tổng bình phương.

Đề xuất thay bằng bốn cụm khóa.

> - TD(0) cập nhật sau mỗi chuyển
> - Mục tiêu bootstrap dùng dự báo kế tiếp
> - Quan hệ giữa sai số TD và Monte Carlo
> - Độ chệch, phương sai và điều kiện hội tụ

Giữ số và tên mạch. Không thêm câu dẫn.

### 5.2. L05-3-01 — Làm rõ tại sao cần TD

**Tiêu chí bị trừ — Ý đồ của mạch, Trực quan hóa, Liên kết ví dụ–toán.**

Trang này đã chọn đúng tình huống. Hai dải thời gian giúp sinh viên thấy Monte Carlo phải chờ, còn TD có thể học ngay.

Có hai chỗ cần sửa.

**Thứ nhất, phân biệt lợi tức và khả năng quan sát lợi tức.**

Nhãn “không có lợi tức nào” dễ khiến sinh viên hiểu rằng một quá trình tiếp diễn không thể có lợi tức hữu hạn.

Với thưởng bị chặn và \(\gamma=1/2\), lợi tức vô hạn vẫn xác định. Thuật toán Monte Carlo đã học thiếu một lượt hoàn chỉnh để thực hiện cập nhật.

Đổi nhãn thành:

> Chưa quan sát đủ lợi tức

**Thứ hai, biến số lần cập nhật thành thông tin chính của hình.**

Ở cuối mỗi hàng, đặt số lần ghi bảng.

- Lượt 1, Monte Carlo ghi 2 ô sau 4 chuyển.
- Lượt 1, TD ghi 4 lần.
- Dưới \(\pi_1\), Monte Carlo ghi 0 lần.
- Sau \(L\) chuyển dưới \(\pi_1\), TD ghi \(L\) lần.

Nên vẽ rõ trạng thái \(S_L\) ngay trước vạch cắt để nối với L05-3-10.

Cặp giá trị \(7/2,5/2\) có thể giữ làm kết quả đối chiếu của chính sách phụ, hoặc bỏ để dành diện tích cho số lần cập nhật. Không cần thêm phép tính tay cho chính sách này.

### 5.3. L05-3-02 — Nối một nhánh quan sát với cập nhật Bellman

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Đây vẫn là trang quan trọng nhất của mạch.

Bốn lượt bấm hiện tại đã làm tốt việc lần lượt chọn nhánh, đọc ô Nóng, tạo mục tiêu và sửa ô Mát. Nên giữ cách hiện này.

Điều cần bổ sung là quan hệ giữa ba con số nằm ở hai phần khác nhau của hình.

- \(3/2\) là trung bình các mục tiêu có thể nhận từ bảng hiện tại.
- \(2\) là mục tiêu của mẫu vừa quan sát.
- \(1\) là dự báo mới sau khi đi nửa đường tới mục tiêu đó.

**Hình đề xuất**

Giữ hai cây, nhưng cho chúng dùng chung một trục số ở phía dưới.

- Tại \(0\), chấm xanh biểu diễn dự báo cũ.
- Tại \(1\), chấm vàng biểu diễn dự báo mới.
- Tại \(3/2\), vạch đứt biểu diễn trung bình mục tiêu.
- Tại \(2\), chấm tím biểu diễn mục tiêu của chuyển quan sát được.

Khi bấm lần thứ ba, hiện đồng thời vạch \(3/2\) và chấm \(2\). Khi bấm lần thứ tư, mũi tên dịch từ \(0\) tới \(1\).

Đổi tên hai khung thành “Biết mô hình, xét mọi nhánh” và “Quan sát một nhánh”.

Cách này còn giải quyết một thắc mắc tự nhiên từ L05-1-06. Nếu xác suất chuyển đã bị che, tại sao bây giờ sinh viên lại thấy các xác suất trên cây? Cây đầy đủ là công cụ đối chiếu của người học.

**Câu đề xuất thay phần diễn giải hiện tại**

> Mỗi chuyển cho một mẫu của cập nhật Bellman. TD dùng dự báo kế tiếp thay phần lợi tức chưa quan sát.

Có thể giữ hệ thức phân rã lợi tức đang có và để trục số đảm nhiệm việc giải thích bước học.

Đây là thay đổi có tác động lớn nhất tới khả năng sinh viên tự trả lời câu hỏi vì sao TD hoạt động.

### 5.4. L05-3-03 — Tách mục tiêu, sai số và lượng sửa

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Hiện tại, công thức cập nhật nằm bên trái, còn định nghĩa sai số nằm bên phải. Theo chiều đọc, sinh viên gặp thao tác sử dụng sai số trước khi biết cách tính nó.

Nên trình bày theo chiều thực hiện của hàm `CẬP-NHẬT-TD`.

\[
Y_t=R_{t+1}+\gamma V(S_{t+1}),
\qquad
\delta_t=Y_t-V(S_t).
\]

Sau đó dùng khối công thức thứ hai cho hàng tính tay, có cả cập nhật giá trị.

Phần chú thích nên ưu tiên ý nghĩa của hai đại lượng.

> Sai số TD đo khoảng cách có dấu tới mục tiêu. Bước học quyết định phần được sửa.

Ví dụ hiện tại có nhược điểm nhỏ là dự báo cũ bằng không, dẫn đến mục tiêu và sai số cùng bằng \(3/2\).

Có thể giữ ví dụ này để bảo đảm liên tục với L05-3-02 và dùng hàng \(t=2\) của L05-3-08 làm đối chứng.

**Phi ví dụ đề xuất tại L05-3-08**

Khoanh \(19/8\) trong cột mục tiêu rồi cho hiện \(11/8\) trong cột sai số.

> Lấy \(19/8\) làm sai số sẽ bỏ qua dự báo cũ bằng 1.

Phi ví dụ này vi phạm đúng một thuộc tính của định nghĩa sai số TD và sử dụng lại dữ liệu sẵn có.

### 5.5. L05-3-04–05 — Khai thác trường hợp dự báo bằng không

**Tiêu chí bị trừ nhẹ — Hiểu trực quan thuật toán, Trực quan hóa.**

Cặp Nóng → Mát và Nóng → Quá nhiệt ở L05-3-05 đã thể hiện tốt sự khác biệt giữa ô đang học và ô kết thúc cố định.

Đây là phần đáp ứng tốt nhất khung giới thiệu khái niệm mới.

Tuy nhiên, một sinh viên có thể hình thành quy tắc sai rằng mục tiêu bootstrap phải cộng thêm một số khác không.

L05-3-04 còn đủ khoảng trắng để giải quyết ngay sự nhầm lẫn này.

**Hình đề xuất tại L05-3-04**

Dùng chuyển đầu tiên của lượt 1, Mát → Nóng, thưởng \(+2\).

Từ đây tách thành hai đường.

- Đường Monte Carlo đi tiếp qua ba phần thưởng còn lại và kết thúc ở \(G_0=7/4\).
- Đường TD đọc ô Nóng đang bằng \(0\), tạo mục tiêu \(Y_0=2\).

Cho hiện ô Nóng với viền xanh và nhãn “Ô đang học”.

Điểm cần làm nổi bật là

> Dự báo đang bằng 0 vẫn có thể được dùng để bootstrap.

Sang L05-3-05, ô Quá nhiệt cũng bằng 0 nhưng được vẽ viền đứt và ghi “Cố định khi kết thúc”. Hai trang khi đó tạo thành một đối chứng rất dễ nhớ.

Câu liên hệ cuối L05-3-05 có thể cụ thể hơn.

> Trong backgammon, TD-Gammon dùng dự báo ở thế cờ kế tiếp để sửa dự báo hiện tại.

Nguồn Tesauro đã có tại L05-5-07.

### 5.6. L05-3-06 — Dùng chính hai lượt chạy để giải thích giả thiết giữ bảng cố định

**Tiêu chí bị trừ — Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hình triệt tiêu là một điểm mạnh nên giữ. Các cung nối giúp sinh viên nhìn thấy lý do toán học của mệnh đề.

Ba vấn đề còn lại là vị trí của trang, nguồn gốc bảng \((1;-5)\) và việc thiếu đối chứng với cập nhật trực tuyến.

Đề xuất chuyển trang xuống sau L05-3-10, đổi tiêu đề thành:

> Khi giữ nguyên bảng, các dự báo trung gian triệt tiêu

Ghi rõ bảng \((1;-5)\) là “Bảng chọn để kiểm tra”. Cách gọi này tránh làm sinh viên tưởng đó là kết quả của một lượt TD đã bị bỏ qua.

**Trình tự hiện hình đề xuất**

1. Hiện lượt 1 và bảng cố định.
2. Hiện bốn nhóm số hạng.
3. Hiện các cung nối rồi làm mờ những cặp triệt tiêu.
4. Giữ nổi phần thưởng chiết khấu, dự báo ban đầu và tổng cuối.

Ở bản hiện tại, `mach.md` chưa ghi nhận lượt bấm nào cho quá trình này.

**Một phát hiện đáng khai thác từ chính hai lượt chạy**

Tôi đã kiểm lại tổng các sai số TD khi dùng đúng bảng thay đổi của L05-3-08–09.

Ở lượt 1, dù bảng thay đổi, vẫn tình cờ có

\[
2+\frac12\frac32+
\frac14\frac{11}8+
\frac18\left(-\frac{43}4\right)
=\frac74.
\]

Con số này đúng bằng sai số Monte Carlo so với bảng đầu lượt.

Nếu sinh viên tự kiểm tra chỉ trên lượt 1, em rất dễ kết luận nhầm rằng điều kiện giữ nguyên bảng là thừa.

Lượt 2 mới cho thấy điều kiện đó quan trọng thế nào. Ở tự chuyển đầu tiên, mục tiêu đọc giá trị Mát bằng \(27/16\), còn hàng tiếp theo đem trừ giá trị Mát đã sửa thành \(113/64\).

Hai số hạng trung gian để lại phần dư

\[
\frac12\left(\frac{27}{16}-\frac{113}{64}\right)
=-\frac5{128}.
\]

Tổng sai số TD trực tuyến là \(-285/128\), trong khi sai số Monte Carlo so với bảng đầu lượt là \(-280/128\).

Đây là một phi ví dụ rất tốt vì chỉ thay đổi thuộc tính giữ bảng cố định.

Trên mặt trang, chỉ cần khoanh hai số \(27/16\), \(113/64\) rồi nối bằng một cung ghi “Không triệt tiêu”. Không cần đưa cả hai phép tính tổng lên trang.

### 5.7. L05-3-07 — Làm cho listing có thể chuyển thẳng thành chương trình

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Chú thích dòng 3–5 đã được sửa đúng. Phần còn lại cần điều chỉnh ở ba điểm.

- Bước hằng tùy chọn chưa xuất hiện trong chữ ký.
- Điều kiện dừng và tăng thời gian đang cùng dòng.
- Vùng tô vàng ở cột trái quá rộng, khó nhận ra thao tác quan trọng nhất.

Có thể thay listing bằng hai thủ tục dưới đây. Mỗi cột vẫn dưới giới hạn 14 dòng.

**Cột trái**

```text
TD(0)(π, γ, M, L, α_hằng tùy chọn)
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
  nếu có α_hằng thì α ← α_hằng
  nếu không thì α ← 1/N(s)
  V(s) ← V(s) + α·δ
```

Nên tô ba thao tác tương ứng với phần cải tiến.

- Quan sát một chuyển rồi cập nhật ngay.
- Tạo mục tiêu một bước.
- Tiếp tục từ trạng thái vừa đến.

Để nền thường ở các dòng tăng bộ đếm và dịch dự báo. Sinh viên sẽ nhận ra ngay quy tắc cập nhật tổng quát đã học ở L05-2-07 vẫn được sử dụng.

### 5.8. L05-3-08–09 — Cho thấy bảng đang học thay đổi như thế nào

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Cả bảy hàng chạy tay đều đúng. Các ô đóng khung chỉ ra giá trị được đọc lại rất hữu ích.

Điều còn thiếu là một hình biểu diễn trạng thái hiện tại của thuật toán sau mỗi lần gọi hàm.

#### L05-3-08 — Hai ô giá trị và hai bộ đếm

Thay một phần câu dẫn bằng một bảng nhỏ có hai cột Mát và Nóng, hai hàng dự báo và số lần cập nhật.

Mỗi lần bấm chỉ thay đổi ô vừa được ghi. Chuỗi trạng thái mà hình cần thể hiện là

\[
(0;0)\to(1;0)\to(1;3/4)
\to(27/16;3/4)\to(27/16;-37/8).
\]

Không đặt cả chuỗi trên trang. Dùng một bảng duy nhất thay đổi theo từng fragment.

Bộ đếm lần lượt là

\[
(0;0)\to(1;0)\to(1;1)\to(2;1)\to(2;2).
\]

Ở lần bấm thứ ba, làm nổi ô Nóng vừa được đọc và ô Mát vừa được ghi.

Có thể dùng màu nền vàng cho ô vừa ghi, viền xanh cho ô được đọc. Cách này trực quan hơn việc tô toàn bộ cột giá trị mới bằng cùng một màu trong suốt lượt.

#### L05-3-09 — Khoản phạt thuộc lượt nào?

Câu hiện tại vẫn có thể khiến sinh viên hiểu rằng khoản phạt cuối lượt 2 đã tác động đến hàng trước đó.

Nên thay bằng:

> Khoản phạt cuối lượt 1 làm giảm dự báo Nóng. Ở lượt 2, dự báo ấy kéo giá trị Mát xuống.

Khi bấm hiện hàng \(t=1\), nối ô Nóng mang giá trị \(-37/8\) từ bảng đầu lượt tới số tương ứng trong mục tiêu.

Đây là chỗ sinh viên có thể nhìn thấy thông tin về một hậu quả xảy ra muộn được truyền dần về trạng thái trước đó thông qua bootstrap.

Sau lượt 2, hai bộ đếm là \(4\) và \(3\). Chúng cũng chính là số mẫu chuyển từ Mát và Nóng mà mạch cập nhật theo lô sẽ sử dụng.

#### Bảng sai số cuối L05-3-09

Nên đổi tiêu đề thành:

> Sai số tuyệt đối sau hai lượt với hai cách chọn bước học

Hai cấu hình đang được so sánh khác nhau ở mục tiêu, số lần cập nhật và bước học.

Các số liệu rất hữu ích để cho thấy một phương pháp có thể gần giá trị đúng hơn ở trạng thái này nhưng xa hơn ở trạng thái khác. Chúng chưa đủ để tách riêng tác dụng của việc dùng mục tiêu TD.

### 5.9. L05-3-10 — Giữ ba trường hợp, giảm phần chữ trùng hình

**Tiêu chí bị trừ nhẹ — Trực quan hóa.**

Ba tình huống được lựa chọn tốt và bám sát những lỗi cài đặt thực sự.

- Vào trạng thái kết thúc.
- Tự chuyển.
- Hết giới hạn quan sát.

Tuy nhiên, hình bên trái và ba gạch đầu dòng bên phải gần như lặp lại nhau. Trong ảnh, phần chữ bên phải phải xuống dòng nhiều lần, trong khi mỗi hàng của hình còn khá nhiều diện tích trống.

Đề xuất dùng ba hàng trải hết chiều ngang.

Mỗi hàng gồm hình chuyển trạng thái, ô được đọc, mục tiêu và một chú thích ngắn.

- Quá nhiệt — giá trị cố định bằng 0.
- Mát tự chuyển — đọc \(27/16\) trước khi ghi.
- Chạm giới hạn \(L\) — vẫn đọc dự báo ở \(S_L\) nếu chưa kết thúc.

Cuối trang chỉ giữ một câu.

> Chỉ trạng thái kết thúc có giá trị tiếp nối cố định bằng 0.

Cách trình bày này tiếp tục sử dụng hình ảnh ô đang học và ô cố định đã thiết lập từ L05-3-04–05.

### 5.10. L05-3-11 — Bổ sung một bước suy luận cho công thức độ chệch

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Ô phóng đại độ chệch \(3/34\) rất tốt. Hình giúp sinh viên phân biệt hai khái niệm thường bị nhầm.

- Sai số TD trung bình so với dự báo hiện tại.
- Độ chệch của mục tiêu so với giá trị đúng.

Nên giữ hình này và chuẩn hóa nhãn của ba mốc.

- \(0\) — dự báo hiện tại.
- \(24/17\) — giá trị đúng.
- \(3/2\) — mục tiêu trung bình.

Đặt tên đầy đủ “Sai số TD trung bình” cho mũi tên dài và “Độ chệch mục tiêu” cho đoạn phóng to.

**Phần suy luận còn thiếu**

Mối quan hệ quan trọng nhất có thể thể hiện bằng một phép trừ.

\[
\mathbb E_\pi[Y_t\mid s]-v_\pi(s)
=(T_\pi V)(s)-(T_\pi v_\pi)(s).
\]

Hai vế cập nhật Bellman sử dụng cùng phần thưởng kỳ vọng. Khi trừ nhau, phần thưởng triệt tiêu, chỉ còn sai số của các dự báo kế tiếp.

Nên đưa dòng này vào cùng khối công thức hiện có, trước dòng tổng theo \(s'\).

**Phần thay số**

Đưa hai nhãn nhỏ vào hình để sinh viên không phải quay lại L05-3-02.

- Về Mát với xác suất \(1/2+1/4=3/4\).
- Sang Nóng với xác suất \(1/4\).

Có một ý trực giác rất đáng khai thác ngay trên ví dụ này. Bảng bằng không dự báo quá thấp ở Mát nhưng quá cao ở Nóng. Hai sai số truyền ngược có dấu trái nhau, nên mục tiêu trung bình chỉ chệch \(3/34\).

Điều này còn giúp sinh viên hiểu \(V=v_\pi\) là điều kiện đủ để mục tiêu không chệch. Sai số ở các trạng thái kế tiếp cũng có thể triệt tiêu theo trọng số tại một trạng thái cụ thể.

### 5.11. L05-3-12 — Làm rõ phần phương sai nào đã được loại bỏ

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hai thanh chồng hiện tại truyền tải kết quả định lượng tốt. Đặc biệt, sinh viên có thể thấy mức giảm tương đối ở Mát lớn hơn nhiều so với ở Nóng.

Điều khó là hình biểu diễn kết quả của phép tách phương sai, trong khi sinh viên chưa nhìn thấy lý do phép tách đó đúng.

**Hình đề xuất**

Tận dụng chính cây ba nhánh ở L05-3-15 và dùng lại tại L05-3-12.

- Chậm về Mát, xác suất \(1/2\), thưởng \(+1\).
- Nhanh về Mát, xác suất \(1/4\), thưởng \(+2\).
- Nhanh sang Nóng, xác suất \(1/4\), thưởng \(+2\).

Ở cuối mỗi nhánh, ban đầu vẽ nhiều đường tương lai mờ. Khi bấm, thay các đường tương lai bằng một chấm biểu diễn giá trị đúng ở trạng thái tương ứng.

Ba mục tiêu lý tưởng tại Mát khi đó lần lượt là

\[
\frac{29}{17},\qquad
\frac{46}{17},\qquad
-\frac8{17}.
\]

Những giá trị này cho phương sai xấp xỉ \(1{,}35\).

Sau đó mới hiện hai thanh phương sai đang có. Có thể dùng cùng vị trí hình qua hai lần bấm để giữ kích thước chữ và mật độ.

**Câu trực giác đề xuất**

> Khi biết phần thưởng và trạng thái kế tiếp, tính Markov cho phép thay phần tương lai bằng kỳ vọng của nó.

Trong công thức, đặt ngoặc dưới số hạng có \(\gamma^2\) với chú thích “Phương sai còn lại sau bước đầu”.

Làm rõ rằng khi lợi tức tương lai được nhân với \(\gamma\), phương sai của nó được nhân với \(\gamma^2\).

Con số \(28{,}902\) nên được chú thích là phương sai lợi tức tại Nóng tính từ mô hình thật để đối chiếu, tương tự cách \(3{,}882\) tại Mát được giới thiệu ở L05-2-15.

Không cần đưa thêm phép giải hệ mômen lên trang này.

### 5.12. L05-3-15 — Dùng phản ví dụ để kiểm tra ngay phạm vi định lý

**Tiêu chí bị trừ — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Câu hỏi rất phù hợp. Ba phương án đều có ý nghĩa trên cùng ví dụ xe đua.

- \(0{,}25\) là phương sai mục tiêu khi cả hai ô bằng không.
- \(1{,}35\) là phương sai mục tiêu lý tưởng.
- \(16{,}5\) là phương sai với bảng sai đang cho.

Đặc biệt, có thể dùng lại đúng ba nhánh của hình đề xuất tại L05-3-12. Khi thay bảng đúng bằng bảng \((0;-20)\), sinh viên nhìn thấy mục tiêu của nhánh thứ ba chuyển từ \(-8/17\) thành \(-8\).

Đây là lý do trực quan khiến phương sai tăng mạnh.

Bản hiện tại cho hiện cả ba mục tiêu, hai mômen, phương sai và lời giải trong cùng lượt bấm. Nên chia thành ba lượt.

1. Hiện ba mục tiêu \(1,2,-8\).
2. Hiện kỳ vọng và mômen bậc hai.
3. Hiện phương sai và lời giải.

Câu kết có thể viết:

> Lời giải: c. Dự báo Nóng quá thấp làm mục tiêu phân tán mạnh hơn lợi tức.

Sau trang này chuyển sang hội tụ. Sinh viên vừa thấy hậu quả của bảng sai và có động cơ tìm hiểu điều kiện để bảng được sửa đúng dần.

### 5.13. L05-3-13 — Từ sai số trung bình đến hội tụ

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Đây vẫn là trang cần sửa nhiều nhất về lập luận.

Phát biểu đã tốt hơn nhờ giới hạn ở các ô chưa kết thúc. Tuy nhiên, ba dòng ý tưởng chứng minh hiện nay đòi hỏi sinh viên tự nối khá nhiều kiến thức.

- Kỳ vọng mục tiêu là cập nhật Bellman.
- Toán tử Bellman có tính co.
- Hai điều kiện bước học kiểm soát quá trình sửa bảng có nhiễu.

Cần làm rõ vì sao ba điều này cùng dẫn đến kết luận.

**Đề xuất phát biểu**

> **Giả thiết:** Giữ giả thiết chung. Theo chính sách cố định, mỗi trạng thái chưa kết thúc được cập nhật vô hạn lần với xác suất 1.

Đặt tên Robbins–Monro ngay tại hai tổng. Xác định \(n\) là lần cập nhật thứ \(n\) của riêng trạng thái \(s\).

\[
\underbrace{\sum_n\alpha_n(s)=\infty}_{\text{còn khả năng sửa sai}},
\qquad
\underbrace{\sum_n\alpha_n(s)^2<\infty}_{\text{kiểm soát nhiễu}}.
\]

Dùng khối công thức thứ hai cho quan hệ với điểm bất động.

\[
\begin{aligned}
\mathbb E_\pi[\delta_t\mid S_t=s]=0\quad\forall s
&\iff T_\pi V=V\\
&\iff V=v_\pi.
\end{aligned}
\]

Nên giữ kết luận hội tụ hầu chắc chắn và một câu nhắc vai trò của tính co. Phép xác định điểm bất động giải thích đích đến của thuật toán, còn điều kiện bước học và độ phủ giúp giải thích vì sao các cập nhật có nhiễu tiến đến đó.

**Đưa ví dụ và phi ví dụ về bước học từ L05-3-14 về đây.**

Có thể thay những chú thích “đi đủ xa”, “nhiễu tắt dần” bằng hai dòng đối chiếu ngắn dưới hai tổng.

- Bước \(1/n\) thỏa cả hai điều kiện.
- Bước \(1/2\) vi phạm điều kiện thứ hai.

Dùng chính hai lựa chọn đã có trong listing và lượt chạy tay. Không cần bổ sung một lịch bước học mới.

Một điểm cần nói chính xác là bản thân nhiễu của mẫu có thể vẫn tồn tại khi bảng đã đúng. Điều kiện tổng bình phương giúp kiểm soát ảnh hưởng tích lũy của nhiễu sau khi nhân với bước học.

Để giữ trần 50 âm tiết, cần thay phần diễn giải hiện tại và sử dụng hai khối công thức, tránh cộng dồn tất cả câu đề xuất.

### 5.14. L05-3-14 — Sửa bảng mà sinh viên sẽ dùng để ôn tập

**Tiêu chí bị trừ — Ý đồ của mạch, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Đây là trang có ảnh hưởng lớn tới kết luận mà sinh viên mang khỏi mạch. Bốn hàng đã được nêu ở lần trước vẫn cần sửa.

**Hàng mục tiêu**

Ô TD ghi “bootstrap” không có điều kiện, trong khi L05-3-05 vừa chỉ ra một mục tiêu TD không bootstrap.

Đổi thành “bootstrap khi dùng ô đang học”, hoặc thể hiện điều kiện này trong chú thích chung của bảng.

**Hàng phương sai**

Hai cụm “cả phần còn lại” và “không lớn hơn khi lý tưởng” chưa xác định rõ hai đại lượng đang so sánh.

Nên ghi:

- Monte Carlo dùng phương sai của lợi tức.
- TD có phương sai không lớn hơn phương sai lợi tức khi bảng đúng.

Như vậy sinh viên cũng phân biệt được phương sai của mục tiêu với phương sai của ước lượng sau nhiều lần học.

**Hàng chi phí**

Chi phí sửa một ô là \(O(1)\) ở cả hai phương pháp. Tuy nhiên, Monte Carlo còn phải chuẩn bị lợi tức từ lượt đã lưu.

Nên thay hàng hiện tại bằng hai hàng ngắn.

- Xử lý một lượt dài \(T\) tốn \(O(T)\) ở cả hai phương pháp.
- Bộ nhớ ngoài bảng \(V,N\) là \(O(T)\) với listing Monte Carlo đang dùng và \(O(1)\) với TD trực tuyến.

**Hàng bước hằng**

“Kỳ vọng về \(v_\pi\)” và “trực tuyến có thể lệch” quá ngắn để sinh viên hiểu phạm vi kết luận.

Mạch 2 đã có công thức trọng số của Monte Carlo với bước hằng. Có thể ghi rõ kỳ vọng tiến về giá trị đúng dưới các giả thiết lấy mẫu đã nêu, dù phương sai có thể không về không.

Ở cột TD, nên ưu tiên kết luận đã được chứng minh trên mặt trang.

> Bước hằng không thỏa bảo đảm hội tụ vừa nêu.

Nếu giữ kết luận TD trực tuyến có thể chệch với bước hằng, cần cung cấp căn cứ phân biệt độ chệch dài hạn với sai số sau hữu hạn mẫu.

**Câu kết của mạch**

Sau khi chuyển câu về Robbins–Monro sang L05-3-13, dùng phần diện tích còn lại cho câu nối.

> TD cập nhật ngay sau mỗi chuyển. Vì mục tiêu đọc bảng đang thay đổi, kết quả hữu hạn có thể phụ thuộc thứ tự dữ liệu.

Câu này giúp L05-4-01 trở thành phần tiếp nối tự nhiên của mạch TD.

### 5.15. L05-3-16 — Giữ bài vận dụng và gọi đúng tính chất cần kiểm

**Tiêu chí bị trừ nhẹ — Mạch dẫn dắt, Liên kết ví dụ–toán.**

Bài lái xe về nhà phù hợp vì sinh viên phải diễn giải sai số theo thời gian thực tế, thay vì chỉ thay số trong bài xe đua.

Đề xuất sửa câu mở đầu.

> Lượt này kết thúc sau năm chặng. Mỗi phần thưởng là số phút đi thêm. Trong bài tập này, \(\gamma=1\).

Đổi hai tiêu đề cột thành “Thời gian đã đi” và “Dự báo thời gian còn lại”, ghi đơn vị phút ở phần dẫn chung.

Câu cuối nên gọi trực tiếp nội dung của mệnh đề.

> Giữ nguyên bảng dự báo. Kiểm tra tổng năm sai số TD có bằng sai số Monte Carlo lúc rời văn phòng hay không.

Sinh viên có thể làm bài dù không nhớ số hiệu mệnh đề.

Không đưa lời giải lên trang này. Bài tổng hợp có lời giải đã được đặt đúng vị trí ở L05-4-13–15.

---

## 6. Kiểm tra khung giới thiệu khái niệm và quy định trình bày

### 6.1. Mục tiêu TD và sai số TD — L05-3-02–03, L05-3-08

**Mức đáp ứng: khá.**

Đã có định nghĩa, ví dụ, tính chất và liên hệ với ứng dụng. Mạch 2 đã giới thiệu mục tiêu cập nhật và bước học tổng quát, do đó có thể kế thừa trực tiếp.

**Điểm trừ — Hiểu trực quan thuật toán.** Chưa có phi ví dụ phân biệt mục tiêu với sai số khi dự báo cũ khác không. Dùng hàng \(t=2\) của lượt 1 như đề xuất ở mục 5.4.

### 6.2. Mục tiêu bootstrap — L05-3-04–05

**Mức đáp ứng: tốt.**

Định nghĩa, ví dụ, phi ví dụ, trường hợp biên và liên hệ TD-Gammon đều đã có. Phi ví dụ ở trạng thái kết thúc làm mất đúng thuộc tính phụ thuộc vào một dự báo đang học.

**Điểm trừ nhẹ — Trực quan hóa.** Cần làm rõ ô đang học bằng không và ô kết thúc bằng không có vai trò khác nhau.

### 6.3. Mục tiêu lý tưởng — L05-3-12, L05-3-15

**Mức đáp ứng: khá.**

Đã có định nghĩa, định lý, giá trị số và phản ví dụ trên cùng xe đua.

**Điểm trừ — Mạch dẫn dắt.** Phản ví dụ còn cách xa định lý. Nên dùng chung cây ba nhánh và đặt hai trang liền nhau.

### 6.4. Điều kiện Robbins–Monro — L05-3-13–14

**Mức đáp ứng: một phần.**

Đã có điều kiện toán học và hai lựa chọn bước học để đối chiếu.

**Điểm trừ — Từ lý thuyết đến thuật toán.** Chưa xác định rõ chỉ số cập nhật theo từng trạng thái. Cần gắn \(n\) với \(N(s)\), đưa ví dụ và phi ví dụ đến cạnh hai tổng.

### 6.5. Tên gọi và quan hệ tổng quát–riêng — L05-3-00–14

**Điểm trừ — Hiểu trực quan thuật toán.**

Tên tiếng Anh của sai phân thời gian đã được giới thiệu ở L05-1-03. Mục tiêu cập nhật và bước học đã được giới thiệu ở L05-2-07. Không cần định nghĩa lại những thuật ngữ này.

Hai tên còn cần được giải thích ngay tại nơi sử dụng có ý nghĩa.

- L05-3-02 nên gọi rõ TD(0) là phương pháp TD một bước, trong mỗi cập nhật chỉ sửa trạng thái vừa rời. Nếu cần giải thích nguồn gốc số 0, có thể ghi ngắn rằng đây là trường hợp tham số vết bằng 0, không triển khai thêm cả họ thuật toán.
- L05-3-13 nên gắn tên Robbins–Monro trực tiếp với hai điều kiện.

Quan hệ giữa bước học tổng quát và trường hợp riêng \(1/n\) đã được trình bày tốt ở L05-2-08. Mạch 3 cần nhắc lại tại chỗ sử dụng bộ đếm.

### 6.6. Mật độ và hình thức

**Điểm trừ — Trực quan hóa, Mạch dẫn dắt.**

- **L05-3-00:** Mật độ chữ cao nhất trong những trang cần đọc nhanh. Nên rút thành bốn cụm khóa.
- **L05-3-03:** Phần chữ đã ở gần trần 40. Nên thay chú thích có sẵn bằng diễn giải tốt hơn.
- **L05-3-07:** Hai cột mã giả nằm trong giới hạn số dòng. Có thể cải thiện thụt dòng và phạm vi tô mà không giảm cỡ chữ.
- **L05-3-10:** Phần chữ lặp lại hình, có thể giảm đáng kể.
- **L05-3-13:** Theo cách đếm sơ bộ, phần chữ đã sát trần 50. Các bổ sung cần thay thế nội dung cũ.
- **L05-3-14:** Bảng và câu cuối có nguy cơ sát hoặc vượt trần 80. Di chuyển câu về bước học sang L05-3-13 giúp giải phóng diện tích.

Các mã trang chỉ được sử dụng trong báo cáo này để định vị. Tôi không coi số trang điều hướng ở chân ảnh hoặc số thứ tự dòng mã giả là huy hiệu nội dung.

Các nhận định mật độ trên là kiểm tra sơ bộ từ văn bản và ảnh. Không có kết quả chạy `deck_lint.py` trong bộ tài liệu được cung cấp, nên chưa thể xác nhận chính xác trung vị toàn bài và mọi nhãn hình theo quy tắc đếm của học phần.

---

## 7. Kiểm tra tính đúng và ranh giới kết luận

### 7.1. Các phép tính đã kiểm lại

Tôi đã tính lại bằng phân số các cập nhật, sai số và phương sai chính.

- **L05-3-02–03.** Mục tiêu đầu tiên bằng \(2\), dự báo Mát mới bằng \(1\), dự báo Nóng tiếp theo bằng \(3/4\).
- **L05-3-06.** Bốn số hạng chiết khấu cộng thành \(3/4\).
- **L05-3-08.** Bảng cuối lượt 1 đúng bằng \((27/16;-37/8)\).
- **L05-3-09.** Bảng cuối lượt 2 đúng bằng \((93/128;-117/16)\). Hai sai số tuyệt đối của TD xấp xỉ \(0{,}6852\) và \(2{,}3713\). Hai sai số của Monte Carlo xấp xỉ \(0{,}7868\) và \(0{,}3088\).
- **L05-3-11.** Độ chệch mục tiêu tại Mát từ bảng bằng không đúng bằng \(3/34\).
- **L05-3-12.** Phương sai mục tiêu lý tưởng ở Mát và Nóng xấp xỉ \(1{,}3478\) và \(26{,}8529\). Phương sai lợi tức tương ứng xấp xỉ \(3{,}8820\) và \(28{,}9019\). Các phần bị loại bỏ là \(2{,}5342\) và \(2{,}0490\).
- **L05-3-15.** Kỳ vọng bằng \(-1\), mômen bậc hai bằng \(17{,}5\), phương sai bằng \(16{,}5\).

**Không phát hiện lỗi số học trong các kết quả chính của mạch.**

### 7.2. Điều kiện của các kết quả

**L05-3-01, L05-3-06, L05-3-10 — Liên kết ví dụ–toán.**

Cần phân biệt ba tình huống.

- Một lượt kết thúc tự nhiên cho lợi tức hoàn chỉnh.
- Một quá trình tiếp diễn có thể có lợi tức hữu hạn nhờ chiết khấu.
- Một điểm cắt quan sát chưa chắc là trạng thái kết thúc.

L05-3-10 đã xử lý đúng tình huống thứ ba. Cần sửa nhãn ở L05-3-01 để ba trang nhất quán.

**L05-3-11–13 — Cân bằng trực giác–chứng minh.**

Các kết quả cần kế thừa giả thiết chung tại L05-1-02 về MDP hữu hạn, tính Markov, thưởng bị chặn và hệ số chiết khấu nhỏ hơn một.

Giữ chính sách cố định, yêu cầu cập nhật vô hạn lần đối với từng trạng thái cần học và điều kiện bước học theo trạng thái.

Không yêu cầu mọi lượt TD phải kết thúc tự nhiên. Chính khả năng cập nhật trước khi lượt kết thúc là lợi ích mà L05-3-01 đang giới thiệu.

**L05-3-16 — Liên kết ví dụ–toán.**

Đẳng thức triệt tiêu trên một lượt hữu hạn còn đúng với \(\gamma=1\). Có thể vận dụng vào bài đi về nhà mà không mở rộng định lý hội tụ cho quá trình tiếp diễn không chiết khấu.

### 7.3. Không suy rộng thành TD luôn tốt hơn Monte Carlo

**L05-3-09, L05-3-12, L05-3-14–15 — Ý đồ của mạch.**

Bản hiện tại không mắc lỗi khẳng định trực tiếp TD luôn tốt hơn Monte Carlo. Đây là điểm cần bảo toàn.

Sinh viên cần phân biệt ba loại kết luận.

1. **Sau hai lượt trực tuyến**, TD gần giá trị đúng hơn ở Mát và xa hơn ở Nóng, với hai cấu hình bước học đang sử dụng.
2. **Về phương sai mục tiêu**, kết quả không lớn hơn phương sai lợi tức được bảo đảm cho mục tiêu lý tưởng. Bảng sai có thể đảo ngược kết quả.
3. **Về nghiệm theo lô**, kết quả phụ thuộc dữ liệu. L05-4-09 cho thấy Monte Carlo lần ghé đầu gần giá trị đúng hơn trên hai lượt xe đua. L05-4-10 cho thấy TD có thể tận dụng nhiều mẫu hơn trong ví dụ A–B với cấu trúc Markov phù hợp.

Hai kết quả theo lô đang nằm đúng vị trí tại mạch 4. Không cần chuyển chúng sang mạch 3.

---

## 8. Thứ tự ưu tiên chỉnh sửa tiếp theo

Nếu chỉ thực hiện một vòng biên tập nữa, tôi đề xuất ưu tiên theo thứ tự sau.

**1. L05-3-02, L05-3-11, L05-3-13 — Hoàn thành lập luận vì sao TD hoạt động.**

Cho sinh viên nhìn thấy quan hệ giữa một mục tiêu lấy mẫu, trung bình Bellman, sai số trung bình bằng không và điểm bất động.

**2. L05-3-06, L05-3-08–09 — Phân biệt hai chế độ sử dụng bảng.**

Chuyển trang triệt tiêu xuống sau cài đặt. Dùng tự chuyển đầu lượt 2 làm đối chứng. Đây là thay đổi có giá trị sư phạm cao vì lượt 1 tình cờ che giấu sự khác biệt.

**3. L05-3-07–09 — Hiển thị trạng thái thực của thuật toán.**

Làm rõ vòng lặp, cho hai ô giá trị và bộ đếm thay đổi sau mỗi lần bấm, xác định khoản phạt đến từ lượt 1.

**4. L05-3-12–15 — Đặt điều kiện và phản ví dụ cạnh nhau.**

Đưa câu hỏi bảng sai sát định lý phương sai. Đưa hai lịch bước học sát định lý hội tụ.

**5. L05-3-00, L05-3-01, L05-3-14 — Sửa ba trang sinh viên dùng để định hướng và ôn tập.**

Rút dòng khóa, sửa nhãn lợi tức, làm nổi số lần cập nhật và hoàn chỉnh bảng so sánh.

Toàn bộ phương án giữ nguyên 17 trang của mạch và 72 trang của bài. Không cần thêm một ví dụ tính tay đầy đủ, thu nhỏ chữ hoặc đưa nội dung cốt lõi vào ghi chú diễn giả.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ có thể sửa bằng cách vi phạm luật cố định của học phần.

Hai nội dung dưới đây cần đối chiếu thêm với tài liệu nguồn và không được tính thành điểm trừ.

- **L05-3-13.** Ghi chú chính thức có quy định cụ thể bước học phải được chọn trước khi quan sát phần thưởng và trạng thái kế tiếp của mẫu hiện tại hay không? Cần xác nhận để phát biểu định lý trên trang khớp với phiên bản trong ghi chú.
- **L05-3-16.** Bài lái xe về nhà tương ứng với bài nào trong tệp bài tập 05.11–05.15? Nếu đây là bài đã giao, nên tiếp tục giữ nguyên vai trò bài vận dụng không có lời giải trên mặt trang.

## 10. Bảng điểm

So với lần trước, bản hiện tại đã chính xác hơn ở một số chi tiết, đặc biệt tại L05-3-07 và L05-3-13. Những thay đổi này chưa đủ để chuyển các tiêu chí sang mốc tiếp theo. Tôi giữ nguyên điểm của lần trước sau khi đối chiếu lại theo từng mốc.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8. L05-3-01 cho thấy rõ vì sao cần TD, nhưng L05-3-14 chưa chốt được giới hạn của việc cập nhật từ bảng đang thay đổi. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên kể được các thao tác và hai lượt chạy, còn phải tự nối mẫu chuyển với kỳ vọng Bellman và điểm bất động ở L05-3-02, L05-3-11–13. |
| Mạch dẫn dắt | 7,5 | Mốc 7. Vòng cải tiến có đủ thành phần nhưng L05-3-06 vẫn ngắt quá trình học thuật toán, còn L05-3-15 cách xa định lý phương sai. |
| Trực quan hóa | 8,5 | Mốc 8. Các cây chuyển, trục số, cung triệt tiêu và thanh phương sai mang ý chính, nhưng diễn biến hai bảng ở L05-3-08–09 và quá trình hội tụ còn thiếu hình hỗ trợ. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép tính chính đều đúng, còn thiếu đường nối trực tiếp cho trọng số ở L05-3-11, phương sai tại Nóng ở L05-3-12 và bộ đếm tại L05-3-13. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. L05-3-06 có trực giác chứng minh tốt, nhưng L05-3-12–13 còn thiếu bước giải thích vai trò của tính Markov và quan hệ giữa sai số trung bình với hội tụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. L05-3-07 đã sửa đúng chú thích phần kế thừa từ Monte Carlo, nhưng lựa chọn bước học và điều kiện hội tụ chưa gắn xuyên suốt với listing và lượt chạy tay. |
