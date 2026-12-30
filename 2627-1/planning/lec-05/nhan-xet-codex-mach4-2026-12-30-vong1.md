# Nhận xét của Codex: mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `3e20451` cộng thay đổi chưa commit; 16 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-08, L05-4-09, L05-4-10, L05-4-11, L05-4-12, L05-4-13, L05-4-14, L05-4-15).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 6,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Cập nhật theo lô" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/4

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-08, L05-4-09, L05-4-10, L05-4-11, L05-4-12, L05-4-13, L05-4-14, L05-4-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 4 — Cập nhật theo lô

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em chỉ có hai lượt xe đua để học giá trị của chính sách chọn đều. Với TD(0), đảo thứ tự hai lượt làm giá trị Nóng thay đổi tới 1,36, dù dữ liệu vẫn như cũ.

Phần này dạy em cách quét lại dữ liệu mà kết quả không phụ thuộc thứ tự đọc mẫu, rồi tìm hiểu bảng giá trị sẽ tiến tới đâu với từng loại mục tiêu và phải chọn bước học thế nào.

### 1.2. Các phương pháp và thuật toán

#### TD(0) trực tuyến — L05-4-01

**Ý tưởng.** Sau mỗi chuyển, dùng phần thưởng vừa nhận và dự báo ở trạng thái kế tiếp để sửa ngay dự báo hiện tại.

Em thực hiện như sau.

1. Khởi tạo hai ô Mát và Nóng bằng không.
2. Đọc một chuyển của xe đua.
3. Tính mục tiêu từ phần thưởng và giá trị đã chiết khấu của trạng thái kế tiếp.
4. So sánh mục tiêu với dự báo hiện tại rồi sửa ngay ô tương ứng.
5. Dùng bảng vừa sửa để xử lý chuyển tiếp theo.

Cách này cho phép em học ngay khi quan sát một chuyển. Tuy nhiên, một mẫu đến sau có thể đọc kết quả của mẫu trước. Vì thế, cùng hai lượt nhưng đọc theo hai thứ tự có thể cho hai bảng khác nhau.

Em đã thấy từng phép cập nhật của thứ tự thuận ở L05-3-08–09. Trang L05-4-01 cho em thấy hệ quả khi đảo thứ tự.

#### Cập nhật theo lô — L05-4-02–04

**Ý tưởng.** Giữ nguyên bảng dự báo trong lúc đọc tất cả các mẫu, cộng riêng các sai lệch của từng trạng thái, rồi mới sửa bảng.

Em thực hiện như sau.

1. Chọn loại mục tiêu và chuẩn bị tập mẫu cố định.
2. Khởi tạo bảng giá trị bằng không.
3. Đầu mỗi lượt quét, xóa các tổng sai lệch của lượt quét trước.
4. Đọc lần lượt từng mẫu. Dùng bảng đầu lượt quét để tính sai lệch, rồi cộng vào tổng của trạng thái tương ứng.
5. Khi đọc hết dữ liệu, nhân từng tổng với bước học và cộng vào ô giá trị tương ứng.
6. Kiểm tra mức thay đổi lớn nhất của bảng. Nếu còn lớn và chưa hết số lượt quét cho phép thì tiếp tục.

Vì tất cả các mẫu đều đọc cùng một bảng, đổi thứ tự chỉ làm thay đổi thứ tự cộng các số. Do đó kết quả của lượt quét được giữ nguyên.

So với TD(0) trực tuyến, thay đổi quan trọng nằm ở thời điểm ghi bảng.

Tuy nhiên, vì sao phải **quét lại nhiều lần** sau khi đã loại bỏ sự phụ thuộc thứ tự, thay vì dừng ngay sau lần ghi đầu tiên, **không rút ra được từ trang chiếu L05-4-02–04**. Em chỉ dần hiểu điều này khi tới phần nghiệm ở L05-4-07–08.

#### Cập nhật theo lô với mục tiêu TD — L05-4-05, L05-4-08

**Ý tưởng.** Mỗi chuyển quan sát được đóng góp một sai lệch TD, tính bằng bảng đầu lượt quét.

Em gom bảy chuyển thành hai nhóm theo trạng thái xuất phát. Có bốn chuyển rời Mát và ba chuyển rời Nóng.

Trong lượt quét đầu, bảng còn bằng không nên mỗi sai lệch bằng phần thưởng. Em cộng được 7 ở Mát và âm 19 ở Nóng, rồi dùng bước học một phần tám để sửa cả hai ô.

Trong lượt quét sau, em vẫn dùng bảy chuyển ấy. Lần này, mục tiêu thay đổi vì bảng dự báo đã thay đổi.

Khi tổng sai lệch của từng trạng thái bằng không, bảng thỏa phương trình của mô hình đếm từ dữ liệu. Em đã gặp mô hình này ở L05-1-08.

Em hiểu được kết quả, nhưng vì sao việc **cộng từng sai lệch TD lại tương đương với dựng mô hình đếm rồi giải hệ**, em phải tự nối phép biến đổi giữa L05-4-05 và L05-4-08. Bước trung gian ấy **không rút ra được trực tiếp từ trang chiếu L05-4-08** nếu chỉ quan sát hình.

#### Cập nhật theo lô với mục tiêu Monte Carlo lần ghé đầu — L05-4-06–07

**Ý tưởng.** Dùng các lợi tức đã quan sát trọn vẹn làm mục tiêu cố định và đưa dự báo dần về trung bình của chúng.

Em thực hiện như sau.

1. Với từng lượt đã kết thúc, tính lợi tức từ cuối lượt trở về trước.
2. Giữ lại lợi tức của lần ghé đầu tiên vào mỗi trạng thái.
3. So sánh từng lợi tức với dự báo đầu lượt quét.
4. Cộng các sai lệch theo trạng thái rồi sửa bảng một lần.
5. Quét lại cùng các lợi tức cho tới khi bảng thay đổi đủ ít.

Khác với TD, mục tiêu Monte Carlo không thay đổi khi bảng thay đổi. Khi dự báo bằng trung bình các lợi tức, những sai lệch dương và âm bù nhau.

Với hai lượt đang xét, mỗi trạng thái có hai mục tiêu. Sau mỗi lượt quét, khoảng cách tới trung bình mẫu chỉ còn ba phần tư khoảng cách trước đó.

Nghiệm cuối cùng trùng với kết quả Monte Carlo lần ghé đầu dùng trung bình mẫu mà em đã tính ở L05-2-12.

#### Monte Carlo mọi lần ghé — L05-4-09

**Ý tưởng.** Giữ cả lợi tức của những lần ghé sau trong cùng lượt.

Em đã học cách lấy mẫu này ở L05-2-03. Nếu áp dụng theo lô, em dùng cả bốn lợi tức của Mát và ba lợi tức của Nóng, rồi thực hiện cùng cách cộng sai lệch như trên.

Trang so sánh cho thấy nghiệm này xa giá trị thật hơn hai phương pháp còn lại trên dữ liệu xe đua đang xét.

Tuy nhiên, sự chuyển từ bốn mục tiêu lần ghé đầu ở L05-4-06 sang bảy mục tiêu mọi lần ghé ở L05-4-09, cũng như cách đưa lựa chọn đó vào thuật toán L05-4-04, **không rút ra được từ riêng các trang chiếu này**. Em phải nhớ lại mạch 2.

#### Ước lượng tương đương chắc chắn — L05-4-08–10

**Ý tưởng.** Tạm coi các tần suất chuyển và phần thưởng trung bình đo được từ dữ liệu là mô hình đúng, rồi tính giá trị theo mô hình ấy.

Em đếm các chuyển rời từng trạng thái, tính tỉ lệ đi tới từng nơi và tính thưởng trung bình. Sau đó em tìm bảng giá trị thỏa phương trình Bellman của mô hình vừa đếm.

Đây cũng là nghiệm mà TD theo lô tìm được khi hội tụ.

Trên hai lượt xe đua, tần suất Mát sang Nóng cao hơn xác suất thật, khiến nghiệm TD thấp hơn giá trị thật. Trong ví dụ A–B, TD lại tận dụng được cả tám lần ghé B để ước lượng A, trong khi Monte Carlo chỉ có một lượt đi qua A.

Em hiểu vì sao TD **có thể** tận dụng dữ liệu tốt hơn khi trạng thái có tính Markov. Nhưng giá trị thật của A và sai số thực tế của hai phương pháp trong ví dụ này **không rút ra được từ trang chiếu L05-4-10**. Trang chỉ cho phép nói về lợi thế kỳ vọng.

### 1.3. Các công thức chính

#### Công thức cập nhật theo lô — L05-4-03–04

\[
V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s),
\qquad
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)].
\]

- \(\mathcal D\) là tập mẫu được giữ lại để quét nhiều lần.
- \(k\) đếm số lượt quét đã hoàn thành.
- \(V_k(s)\) là dự báo ở trạng thái đang xét trước khi quét.
- \(Y_i\) là giá trị mà mẫu thứ \(i\) đề nghị cho trạng thái ấy.
- Hiệu trong ngoặc cho biết dự báo đang thấp hơn hay cao hơn mục tiêu, và bao nhiêu.
- \(\Delta_k(s)\) cộng tất cả những sai lệch thuộc cùng trạng thái.
- \(\alpha\) quyết định lấy bao nhiêu phần của tổng sai lệch để sửa bảng.

Ở Mát, ba mẫu góp 2 và một mẫu góp 1. Tổng là 7, nên bảng mới nhận giá trị \(7/8\).

Với mục tiêu TD, em lấy phần thưởng cộng giá trị kế tiếp đã chiết khấu. Với Monte Carlo, em lấy lợi tức đã tính sẵn. Mục tiêu TD vì vậy còn phụ thuộc vào lượt quét, dù ký hiệu \(Y_i\) chưa thể hiện điều này.

#### Điều kiện dừng — L05-4-04

\[
\max_s\alpha|\Delta(s)|\leq\eta
\quad\text{hoặc}\quad k=K.
\]

Em tìm ô thay đổi nhiều nhất sau một lượt quét. Nếu ngay cả ô đó cũng thay đổi không quá ngưỡng cho phép thì dừng. Giới hạn số lượt quét giúp thuật toán kết thúc ngay cả khi chưa đạt ngưỡng.

Ngưỡng này bảo đảm sai số so với nghiệm theo lô hoặc so với giá trị thật nhỏ tới mức nào thì **không rút ra được từ trang chiếu L05-4-04**.

#### Lượt quét TD thứ hai — L05-4-05

\[
2+\tfrac12(-\tfrac{19}{8})-\tfrac78=-\tfrac1{16},
\qquad
1+\tfrac12\cdot\tfrac78-\tfrac78=\tfrac9{16}.
\]

Ở chuyển Mát sang Nóng, em nhận 2 rồi dùng dự báo Nóng đã chiết khấu. Mục tiêu thấp hơn dự báo Mát một phần mười sáu.

Ở tự chuyển Mát sang Mát, em nhận 1 rồi dùng chính dự báo Mát cũ. Mục tiêu cao hơn dự báo cũ chín phần mười sáu.

Có ba chuyển loại đầu và một chuyển loại sau nên em cộng được \(3/8\). Sau khi nhân với bước học và cộng vào bảng cũ, Mát thành \(59/64\).

Ở cột Nóng, em có thể tính lại hai số \(61/16\) và \(-61/8\) bằng quy tắc đã học. Tuy nhiên, đường nối từ hai loại chuyển sang hai số này **không rút ra được trực tiếp từ hình và các dòng thay số ở L05-4-05**.

#### Nghiệm Monte Carlo — L05-4-06–07

\[
\Delta_k(s)=n(s)[\bar g(s)-V_k(s)].
\]

Em lấy trung bình các lợi tức của trạng thái, trừ dự báo hiện tại, rồi nhân với số mẫu. Kết quả bằng tổng sai lệch đã dùng trong thuật toán.

\[
V_{k+1}(s)-\bar g(s)
=[1-\alpha n(s)][V_k(s)-\bar g(s)].
\]

Vế phải bắt đầu từ độ lệch của dự báo cũ so với trung bình mẫu. Sau một lượt quét, độ lệch ấy được nhân với một hệ số phụ thuộc bước học và số mẫu.

Nếu độ lớn của hệ số nhỏ hơn một, khoảng cách sẽ giảm dần. Trong ví dụ, mỗi trạng thái có hai mẫu, bước học bằng một phần tám nên hệ số bằng ba phần tư.

Em có thể theo hình từ 0 tới \(5/32\), rồi thấy đích của Mát là \(5/8\). Đích của Nóng là \(-21/4\).

#### Nghiệm TD và mô hình đếm — L05-4-08–09

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)],
\qquad
\hat TV=\hat r+\gamma\hat pV.
\]

- \(n(s)\) là số chuyển rời trạng thái đang xét.
- \(\hat r\) là thưởng trung bình quan sát được.
- \(\hat p\) chứa các tần suất chuyển đã đếm.
- \(\hat pV\) lấy trung bình các dự báo kế tiếp theo những tần suất ấy.
- \(\gamma\) chiết khấu phần giá trị tương lai.
- \(\hat TV\) là dự báo mà mô hình đếm đưa ra khi đọc bảng hiện tại.

Tại Mát có bốn chuyển, thưởng trung bình \(7/4\). Một chuyển ở lại Mát và ba chuyển sang Nóng. Vì vậy giá trị kế tiếp được lấy trung bình với trọng số một phần tư và ba phần tư.

Nếu trạng thái có mẫu, tổng sai lệch bằng không đúng khi dự báo hiện tại bằng dự báo của mô hình đếm.

Ở L05-4-09, đưa nghiệm Monte Carlo lần ghé đầu vào phương trình của Mát cho ra \(-9/64\), khác \(5/8\). Em hiểu rằng hai phương pháp đang tìm hai bảng thỏa hai yêu cầu khác nhau.

#### Điều kiện hội tụ — L05-4-11

\[
V_{k+1}(s)=[1-\alpha n(s)]V_k(s)
+\alpha n(s)(\hat TV_k)(s).
\]

Em trộn dự báo cũ với dự báo của mô hình đếm. Trọng số dành cho dự báo mới phụ thuộc cả bước học và số mẫu của trạng thái.

Với bốn mẫu Mát và ba mẫu Nóng, bước học một phần tám làm hai trọng số dành cho dự báo mới lần lượt bằng một nửa và ba phần tám.

\[
c=\max_s[1-\alpha n(s)(1-\gamma)]
=\tfrac{13}{16}.
\]

Em hiểu \(c\) là hệ số chặn mức co sau mỗi lượt quét. Em lấy trường hợp giảm chậm nhất trong các trạng thái.

Nhưng vì sao xuất hiện \(1-\gamma\), khoảng cách được đo giữa hai bảng nào và bằng cách nào, **không rút ra được từ trang chiếu L05-4-11**.

#### Bước học lớn — L05-4-12

Em thấy giá trị Mát đi từ 0 lên 3,5, xuống \(-6,25\), rồi ở lượt quét thứ 50 xuống khoảng \(-188,4\).

Em biết bước học này nằm ngoài điều kiện đủ vừa học. Tuy nhiên, vì sao nằm ngoài điều kiện đủ lại bắt buộc dẫn đến dao động với biên độ tăng thì **không rút ra được từ trang chiếu L05-4-12**.

#### Bài tập ba lượt — L05-4-13–15

Với Monte Carlo, em thêm lợi tức lần ghé đầu của lượt thứ ba vào hai lợi tức đã có rồi chia cho ba. Hai giá trị mới là \(13/12\) và \(-29/6\).

Với TD, em đếm được sáu chuyển rời Mát và năm chuyển rời Nóng. Từ số lần đi tới từng trạng thái, em tính tần suất, nhân với hệ số chiết khấu rồi đưa vào hệ phương trình.

Chẳng hạn, hệ số \(1/6\) trước giá trị Mát trong phương trình đầu đến từ hai trong sáu chuyển ở lại Mát, sau khi chiết khấu một nửa.

Giải hệ cho nghiệm \((-13/43;-269/43)\). Em so từng ô với giá trị đúng đã biết ở L05-1-06 để tính sai số tuyệt đối.

Các kết quả có thể tính lại từ dữ liệu. Tuy nhiên, **độ lớn của hai tần suất sai lệch sau khi thêm lượt thứ ba không rút ra được ngay từ trang chiếu L05-4-15**. Em phải quay lại trang đếm và nhớ các xác suất thật.

---

## 2. Nhận định chung

**Mạch có một câu chuyện tốt và một ví dụ đủ sức dẫn toàn bộ phần giảng.** Điểm mạnh nhất là dùng chính hai lượt xe đua để lần lượt phát hiện sự phụ thuộc thứ tự, xây dựng thuật toán, tìm hai nghiệm và kiểm tra xem nghiệm nào gần giá trị thật hơn.

Điểm yếu lớn nhất nằm ở đoạn chuyển từ **chạy được thuật toán** sang **hiểu thuật toán đang giải phương trình nào**. Sinh viên nhìn thấy nhiều phân số chính xác nhưng chưa có một hình xuyên suốt cho thấy các dự báo thay đổi qua từng lượt quét và tiến tới những đích khác nhau.

Ba ưu tiên sửa là:

1. **L05-4-12:** sửa suy luận sai về điều kiện đủ.
2. **L05-4-05–09:** cho thấy hai quá trình học từ bảng ban đầu đến hai nghiệm.
3. **L05-4-04, L05-4-08, L05-4-11:** nối rõ dữ liệu, tổng sai lệch, mô hình đếm và điều kiện hội tụ.

Tôi đã đối chiếu 16 ảnh với `mach.md`, đọc `cac-mach-khac.md` và tính lại các ví dụ bằng phân số. Đường dẫn bài giảng trực tuyến không truy cập được trong lần kiểm tra này. Báo cáo lấy bản ảnh và hai tệp được cung cấp làm căn cứ, đúng thứ tự ưu tiên của tác giả. Tôi không sử dụng ghi chú diễn giả để bổ sung ý còn thiếu trên mặt trang.

## 3. Kiểm tra trình tự NT-RL-14

### 3.1. Vị trí của mạch 4 trong mười bước

Bài có một bài toán dự đoán phi mô hình, một thuật toán chính và hai cải tiến. Trình tự tổng thể có thể xác nhận như sau.

1. **Bài toán — L05-1-05.** Nêu giới hạn của quy hoạch động, đầu vào là các lượt sinh theo chính sách cố định, đầu ra là bảng ước lượng giá trị.
2. **Ví dụ — L05-1-06–08.** Xe đua, chính sách chọn đều, hệ số chiết khấu một nửa, hai lượt quan sát, mô hình đếm làm mốc so sánh.
3. **Ứng dụng thực tế — L05-1-09.** Có AlphaGo, TD-Gammon và Lunar Lander. Tài liệu của Silver và cộng sự, Tesauro xuất hiện ở L05-5-07.
4. **Tính chất — L05-2-01–05.** Nối giá trị với kỳ vọng lợi tức sau lần ghé.
5. **Ý tưởng và cập nhật tính tay — L05-2-06–09.** Đi từ trung bình mẫu đến quy tắc cập nhật tổng quát, rồi nhận ra \(1/n\) là trường hợp riêng.
6. **Thuật toán và chạy tay — L05-2-10–12.** Listing có hàm con, ngay sau đó là chạy tay hiện dần trên hai lượt.
7. **Cài đặt — L05-2-13.** Có các lưu ý về lượt bị cắt, chiều duyệt và tập đã ghé.
8. **Đánh giá — L05-2-14–18.** Có hội tụ, phương sai, bước học hằng và chi phí.
9. **Cải tiến — L05-3-01–16 và L05-4-01–12.** TD(0) giải quyết việc chờ hết lượt. Cập nhật theo lô tiếp tục giải quyết sự phụ thuộc thứ tự khi chỉ có một tập dữ liệu cố định.
10. **Bài tập — L05-4-13–15.** Bài tập tổng hợp thêm lượt thứ ba, có lời giải và nằm cuối mạch nội dung cuối.

Bìa L05-1-01 không có câu luận điểm. Mạch trước đã giới thiệu các ký hiệu, điều kiện chung và quy tắc Monte Carlo mọi lần ghé. Vì vậy, mạch 4 có thể dùng lại chúng mà không cần định nghĩa từ đầu.

Tôi chỉ dùng những trang ngoài mạch 4 để xác định kiến thức đầu vào và kiểm tra trình tự, không chấm các trang ấy.

### 3.2. Vòng cải tiến của riêng mạch 4

**L05-4-01–07 — Mạch dẫn dắt.** Phần đầu đi đúng trình tự rút gọn và khá tốt.

- Giới hạn có số đo cụ thể ở L05-4-01.
- Ý tưởng có một cập nhật tính tay ở L05-4-02.
- Công thức khái quát hóa ở L05-4-03.
- Listing tô đúng các thao tác thay đổi ở L05-4-04.
- Chạy tay hiện dần ngay sau listing ở L05-4-05–06.
- Kết quả và đánh giá bắt đầu ở L05-4-07.

Không cần thêm một vòng đầy đủ về tính chất, cài đặt, phương sai và chi phí như với thuật toán chính.

Có ba điểm trừ về trình tự.

**L05-4-06 → L05-4-07 — Mạch dẫn dắt.** Sinh viên vừa nhìn thấy hai dự báo sau hai lượt quét thì bài chuyển sang công thức nghiệm. Chưa có câu nối phân biệt kết quả tạm thời với kết quả sau khi quét đủ lâu.

Đề nghị thay câu cuối L05-4-06 bằng:

> Sau hai lượt quét, Mát đạt 0,92 với TD và 0,27 với Monte Carlo. Hai bảng vẫn còn thay đổi.

**L05-4-08 → L05-4-11 — Mạch dẫn dắt.** Điều kiện hội tụ TD cách phần tìm nghiệm TD hai trang, giữa chúng lại có ví dụ A–B với \(\gamma=1\). Sinh viên dễ áp dụng nhầm điều kiện từ ví dụ này sang ví dụ kia.

Đề nghị đặt L05-4-11 ngay sau L05-4-08. Khi đó thứ tự là tìm nghiệm Monte Carlo, tìm nghiệm TD, kiểm tra điều kiện để tiến tới nghiệm, rồi so sánh hai nghiệm.

**L05-4-12–15 — Mạch dẫn dắt.** Có câu hỏi nhanh và bài tập tổng hợp có lời giải. Chưa thấy bài tập tự làm riêng của mạch theo yêu cầu NT-RL-14. Dòng mạch 4 trong bảng L05-5-06 cũng để trống cột bài trong tệp bài tập.

Có thể dành chỗ bằng cách thu gọn L05-4-10 vào L05-4-09, rồi dùng trang được giải phóng cho bài tập tự làm trước bài tổng hợp. Việc xác định bài nào trong tệp bài tập cần tác giả xác nhận ở mục cuối.

## 4. Những chỗ cần sửa trước hết

### 4.1. L05-4-12 — Điều kiện đủ đang bị dùng như điều kiện cần

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Đây là lỗi quan trọng nhất của mạch.

Lời giải hiện tại viết:

> Lời giải: d, vì \(\alpha n(\mathrm M)=2\) nằm ngoài điều kiện đủ.

Kết quả chọn d đúng với ví dụ này. Lý do đưa ra chưa đúng về logic.

Điều kiện đủ cho biết khi nào định lý bảo đảm hội tụ. Vi phạm điều kiện ấy chỉ khiến bảo đảm không còn áp dụng được. Quá trình cụ thể vẫn có thể hội tụ.

Có thể kiểm tra ngay trên chính ví dụ xe đua. Với \(\alpha=1/3\), ta vẫn có \(\alpha n(\mathrm M)=4/3>1\), nhưng phép lặp này hội tụ về nghiệm mô hình đếm.

Với \(\alpha=1/2\), tôi tính lại giá trị Mát qua các lượt quét đầu:

\[
0\ \longrightarrow\ 3{,}50\ \longrightarrow\
-6{,}25\ \longrightarrow\ 5{,}28\ \longrightarrow\
-7{,}30\ \longrightarrow\ 6{,}27\ \longrightarrow\
-8{,}34.
\]

Lượt quét thứ 50 cho \(-188{,}3997\), khớp hình hiện tại.

**Cách sửa trực quan, không thêm trang.**

Giữ câu hỏi trắc nghiệm, đổi thành câu hỏi về kết quả quan sát được sau một số lượt quét.

Hình đề xuất gồm:

- Trục ngang từ lượt quét 0 đến 6, khoảng cách đều.
- Trục đứng dùng chung một thang từ \(-9\) đến \(7\).
- Đường ngang nét đứt tại nghiệm \(-10/13\).
- Các điểm vừa tính ở trên, nối theo thứ tự.
- Hai đoạn thẳng đứng từ các điểm liên tiếp tới đường nghiệm, giúp nhìn thấy biên độ tăng.
- Một chú thích nhỏ về giá trị ở lượt quét 50, không cần trục gãy.

Câu hỏi nên hiện trước. Đồ thị và lời giải hiện sau khi sinh viên đã chọn.

Lời giải đề xuất:

> Lời giải: d. Các dự báo đổi phía quanh nghiệm với biên độ tăng. Điều kiện đủ không còn bảo đảm hội tụ.

Câu này tách được kết quả thực nghiệm khỏi phạm vi áp dụng của định lý.

**Nếu tác giả muốn kiểm tra bằng toán**, ma trận truyền sai số của ví dụ với bước học một nửa có hai trị riêng

\[
\lambda_{1,2}=\frac{-5\pm\sqrt{13}}8.
\]

Một trị riêng nhỏ hơn \(-1\), và sai số khởi tạo có thành phần theo hướng đó. Đây là nguyên nhân của dao động phân kỳ. Không cần đưa phép kiểm tra trị riêng lên mặt trang, vì sẽ mở thêm một nội dung toán không cần thiết cho vòng cải tiến.

### 4.2. L05-4-05–09 — Thiếu hình cho thấy quét lại đưa bảng tới đâu

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Trực quan hóa; Mạch dẫn dắt.**

Hai trang chạy tay cho thấy sau hai lượt quét:

- TD cho Mát khoảng \(0{,}92\).
- Monte Carlo cho Mát khoảng \(0{,}27\).

Giá trị thật là \(1{,}412\). Sinh viên rất dễ hình thành ấn tượng TD đang tốt hơn.

Đến L05-4-09, nghiệm TD lại bằng \(-0{,}769\), còn nghiệm Monte Carlo bằng \(0{,}625\). Thứ tự về độ chính xác đảo ngược.

Đây là một phát hiện sư phạm rất đáng khai thác. Bản hiện tại để sinh viên tự phát hiện bằng cách so những con số cách nhau vài trang.

**Hình đề xuất cho L05-4-09.**

Một đồ thị đường dùng chung hệ trục:

- Trục ngang là số lượt quét.
- Trục đứng là giá trị Mát.
- Đường TD đi qua \(0;\ 0{,}875;\ 0{,}922;\ 0{,}680;\ 0{,}377;\ 0{,}100;\ -0{,}127\), rồi tiến tới \(-0{,}769\).
- Đường Monte Carlo lần ghé đầu đi qua \(0;\ 0{,}156;\ 0{,}273\), rồi tăng dần tới \(0{,}625\).
- Một đường ngang nét đứt đánh dấu giá trị thật \(1{,}412\).
- Hai đích hội tụ được ghi trực tiếp ở đầu cuối mỗi đường.
- Một vạch dọc tại lượt quét thứ hai nối lại hai trang chạy tay.

Hiện hình theo ba lượt bấm. Đầu tiên chỉ hiện hai lượt quét đầu. Sau đó kéo dài hai đường tới nghiệm. Cuối cùng hiện đường giá trị thật cùng sai số.

Câu kết đề xuất:

> Quét thêm giúp bảng tiến tới nghiệm của dữ liệu. Sai số so với giá trị thật vẫn có thể tăng.

Đây cũng là cách trực quan nhất để giải thích tại sao quét thêm dữ liệu cũ không tương đương với thu thập thêm lượt mới.

### 4.3. L05-4-08 — Cần nhìn thấy mô hình đếm xuất hiện từ tổng sai lệch

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.**

Trang hiện tại đồng thời có hình đếm chuyển, hình so sánh giá trị, mệnh đề điểm bất động, tên ước lượng và công thức tổng quát. Mỗi thành phần đều có ích, nhưng quan hệ giữa chúng còn phải đọc chéo.

Điều quan trọng nhất ở đây là sinh viên tự trả lời được:

> Thuật toán chỉ cộng sai lệch từ mẫu. Vì sao cuối cùng lại thu được chính nghiệm của mô hình đếm?

Nên dùng hình gom bốn chuyển rời Mát ở L05-4-05 và biến đổi trực tiếp trên hình ấy.

**Hình đề xuất.**

Bên trái giữ bốn thẻ chuyển:

- Ba thẻ Mát sang Nóng, thưởng \(+2\).
- Một thẻ Mát về Mát, thưởng \(+1\).

Ở giữa, tách mỗi thẻ thành ba thành phần cùng màu với công thức:

- Phần thưởng, màu cam.
- Giá trị kế tiếp, màu xanh.
- Dự báo Mát bị trừ, màu xanh lục.

Bên phải, gom theo cột:

- Tổng thưởng bằng 7.
- Có một dự báo Mát và ba dự báo Nóng trong phần tiếp nối.
- Dự báo Mát hiện tại bị trừ bốn lần.

Dưới hình chỉ cần hai khối công thức.

\[
\begin{aligned}
\Delta(\mathrm M)
&=7+\tfrac12[V(\mathrm M)+3V(\mathrm N)]
-4V(\mathrm M)\\
&=4\left[\tfrac74+\tfrac12
\left(\tfrac14V(\mathrm M)+\tfrac34V(\mathrm N)\right)
-V(\mathrm M)\right].
\end{aligned}
\]

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)].
\]

Câu kết:

> Khi mỗi trạng thái có mẫu, tổng sai lệch bằng 0 đúng khi bảng thỏa phương trình của mô hình đếm.

Sau đó mới gắn tên **ước lượng tương đương chắc chắn** vào kết quả.

Hình so sánh nghiệm với giá trị thật có thể bỏ khỏi trang này vì L05-4-09 đã làm nhiệm vụ so sánh.

### 4.4. L05-4-11 — Hệ số co xuất hiện quá nhanh

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Công thức trên trang đúng. Tuy nhiên, từ công thức trung bình có trọng số sang \(c=13/16\) còn thiếu một ý tưởng chứng minh.

Sinh viên đã biết tính co ở Bài 04. Chỉ cần nhắc lại đúng chỗ nó được sử dụng.

**Hình đề xuất.** Hai thanh ngang có cùng độ dài ban đầu, mỗi thanh chia thành phần giữ dự báo cũ và phần dùng dự báo của mô hình đếm.

- Mát giữ \(1/2\) sai số cũ, phần \(1/2\) còn lại qua phép co với hệ số \(1/2\). Chặn thu được là \(3/4\).
- Nóng giữ \(5/8\) sai số cũ, phần \(3/8\) còn lại qua phép co với hệ số \(1/2\). Chặn thu được là \(13/16\).

Phần bị giảm của mỗi thanh được làm mờ. Đánh dấu thanh Nóng dài hơn để giải thích phép lấy cực đại.

Có thể thay dòng tính \(c\) hiện tại bằng:

\[
\begin{aligned}
\|V_{k+1}-\hat V\|_\infty
&\le c\|V_k-\hat V\|_\infty,\\
c&=\max_s[1-\alpha n(s)(1-\gamma)]
=\tfrac{13}{16}.
\end{aligned}
\]

Câu giải thích:

> Ý tưởng chứng minh. Phần giữ nguyên bảo toàn sai số. Phần qua mô hình đếm co với hệ số \(\gamma\).

Cần ghi rõ khoảng cách là sai số lớn nhất trên các ô so với **nghiệm mô hình đếm**. Nếu sinh viên hiểu đây là sai số so với \(v_\pi\), họ sẽ thấy mâu thuẫn với L05-4-09.

---

## 5. Góp ý chi tiết theo trang

### L05-4-00 — Trang tiêu đề mạch

**Tiêu chí bị trừ: Ý đồ của mạch.**

Bốn dòng hiện tại đã đúng vai trò kiến thức thu được. Không cần thêm câu dẫn.

Tuy nhiên, các dòng tương đối dài, đặc biệt dòng đầu và dòng cuối. Bản trích có khoảng 55 đơn vị cách trắng trong bốn dòng khóa. Có thể rút thành những cụm kiến thức rõ hơn.

Đề xuất giữ tên mạch và bốn dòng:

- Mọi mẫu cùng đọc bảng đầu lượt quét.
- Monte Carlo hội tụ về trung bình mẫu.
- TD tìm giá trị của mô hình đếm.
- Bước học phụ thuộc số mẫu mỗi trạng thái.

Nếu muốn tuyệt đối chặt chẽ về điều kiện, có thể dùng hai cụm danh từ ở giữa:

- Nghiệm Monte Carlo là trung bình mẫu.
- Nghiệm TD là giá trị của mô hình đếm.

Cách này cũng tránh tạo cảm giác hội tụ vô điều kiện.

### L05-4-01 — Hai lượt, hai thứ tự, hai bảng

**Điểm mạnh.** Mở đầu bằng một giới hạn đo được. Hai phép tính trực tuyến đều chính xác:

\[
\left|\!-\tfrac{117}{16}+\tfrac{381}{64}\right|
=\tfrac{87}{64}\approx1{,}36.
\]

**Tiêu chí bị trừ: Trực quan hóa.**

Hình chỉ chiếm khoảng hơn nửa chiều ngang, trong khi bên phải và khoảng giữa hình với kết luận còn rất nhiều chỗ trống. Các phân số và nhãn nhỏ hơn đáng kể so với chữ dưới hình.

Nên phóng lớn riêng hình, bỏ khung bao ngoài, đặt hai thứ tự thành hai hàng thẳng cột. Cho hai ô Nóng xuất hiện sau cùng và dùng ngoặc nối trực tiếp tới số \(1{,}36\).

Có thể dùng thêm một dấu mũi tên nhỏ từ mẫu trước tới ô mà mẫu sau đọc. Khi đó sinh viên nhìn thấy nguyên nhân của chênh lệch ngay trên hình.

### L05-4-02 — Ý tưởng giữ bảng cố định

**Điểm mạnh.** Các lớp hiện dần từ đóng góp thứ nhất đến tổng 7 rồi nhân \(1/8\) rất phù hợp với mục tiêu học. Đây là một trong những trang nên giữ cấu trúc hiện dần.

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Trực quan hóa.**

Có ba bất cập.

- Hình lặp lại gần như toàn bộ L05-4-01, khiến phần mới chỉ còn một dải nhỏ bên dưới.
- Hai phương pháp dùng hai bước học khác nhau. Sinh viên có thể tưởng chính việc giảm bước học làm mất sự phụ thuộc thứ tự.
- Phi ví dụ cuối trang nêu đúng đặc điểm TD trực tuyến, nhưng chưa cô lập được thuộc tính bị vi phạm.

Đề xuất dùng hai hàng đóng góp của **cùng cập nhật theo lô**:

- Thứ tự lượt 1 rồi lượt 2 cho \(2+2+1+2=7\).
- Thứ tự lượt 2 rồi lượt 1 cho \(1+2+2+2=7\).

Cả hai hàng đều đọc bảng \((0;0)\), dùng cùng bước \(1/8\), đi tới cùng giá trị Mát \(7/8\).

Phần phi ví dụ chỉ đổi một thao tác. Giữa hai mẫu, cho ghi ngay một ô vào bảng, sau đó mũi tên của mẫu tiếp theo đọc ô vừa ghi. Các yếu tố còn lại giữ nguyên.

Câu đề xuất:

> Ghi bảng giữa lượt quét làm mẫu sau đọc dự báo vừa sửa, vi phạm quy tắc giữ nguyên bảng.

Cách này giữ đúng khung định nghĩa, ví dụ, phi ví dụ và tính chất.

### L05-4-03 — Công thức tổng quát

**Điểm mạnh.** Các dấu ngoặc dưới công thức và dòng thay số ngay sau công thức giúp sinh viên nối được ký hiệu với phép tính.

**Tiêu chí bị trừ: Liên kết ví dụ–toán.**

Nên làm rõ ba quan hệ.

- \(\mathcal D\) là tập **mẫu**, có thể chứa nhiều mẫu giống nhau. Không được làm mất các chuyển lặp lại.
- \(k\) là chỉ số lượt quét, còn \(i\) là chỉ số mẫu.
- Mục tiêu TD thay đổi sau mỗi lượt quét. Mục tiêu Monte Carlo giữ nguyên.

Có thể dùng một dòng chú thích ngắn thay câu trực quan hiện tại:

> Mỗi mẫu dùng bảng đầu lượt quét. Mục tiêu TD được tính lại sau mỗi lượt quét.

Nếu muốn ký hiệu thể hiện đúng phụ thuộc, dùng \(Y_{i,k}\) và giải thích một lần trong chú thích dưới công thức.

### L05-4-04 — Listing

**Điểm mạnh.** Tách hàm `CỘNG-GIA-SỐ`, tô đúng thao tác xóa tổng, cộng sai lệch và ghi bảng đồng thời. Hai cột nằm trong giới hạn số dòng.

**Tiêu chí bị trừ: Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán.**

Thủ tục chính chưa có tham số chọn loại mục tiêu. Thủ tục con nhận một bộ \((s,r,s',g)\), mặc dù TD có thể dùng mẫu chuyển chưa có lợi tức và Monte Carlo chỉ cần trạng thái cùng lợi tức.

Lệnh “hoặc” trong listing buộc người đọc tự quyết định chỗ rẽ nhánh.

Đề xuất chỉnh ngay trong hai cột hiện có:

```text
CẬP-NHẬT-THEO-LÔ(𝒟, loại, γ, α, η, K)
    V(s) ← 0 với mọi s
    k ← 0
    lặp:
        Δ(s) ← 0 với mọi s
        với mỗi mẫu trong 𝒟:
            CỘNG-GIA-SỐ(Δ, V, mẫu, loại, γ)
        V(s) ← V(s) + α·Δ(s) với mọi s
        k ← k + 1
        dừng nếu maxₛ α|Δ(s)| ≤ η hoặc k = K
    trả (V, k)
```

```text
CỘNG-GIA-SỐ(Δ, V, mẫu, loại, γ)
    nếu loại là TD:
        (s, r, s′) ← mẫu
        Y ← r + γ·V(s′)
        ▷ Ô kết thúc luôn bằng 0.
    nếu loại là Monte Carlo:
        (s, g) ← mẫu
        Y ← g
    Δ(s) ← Δ(s) + [Y − V(s)]
```

Phần chữ phía trên chỉ cần giải thích rằng dữ liệu Monte Carlo gồm các lợi tức được chọn từ lượt kết thúc.

Ngưỡng dừng và giới hạn lượt quét nên được giải thích bằng hai chú thích ngắn trong listing. Đạt giới hạn \(K\) có thể là dừng khi chưa hội tụ.

Một lưu ý thực tế có thể thay cho một dòng văn bản hiện tại:

> Dữ liệu phải được lưu để quét lại. Mỗi lượt quét đọc mỗi mẫu một lần.

Nội dung này cũng nối được với giới hạn lưu dữ liệu ở L05-5-01.

### L05-4-05 — Chạy tay TD

**Tiêu chí bị trừ: Trực quan hóa; Liên kết ví dụ–toán.**

Trang có ba vùng cần đọc đồng thời. Dữ liệu và nhóm chuyển nằm bên trái, hai phép tính nằm bên phải, bảng kết quả nằm dưới. Mũi tên từ bảng đầu lượt quét chỉ xuống nhóm chuyển, trong khi phép thế số lại ở xa.

Hộp “bảng đầu lượt quét” hiện không chứa hai giá trị cụ thể. Đây là vị trí hữu ích nhất để đặt \((7/8;-19/8)\).

Nên tổ chức lại theo các lượt bấm:

1. Hiện bảy chuyển và gom theo trạng thái.
2. Hiện bảng đầu bằng không, hai tổng \(7,-19\) và kết quả lượt quét đầu.
3. Đưa kết quả đó vào đúng hộp bảng đầu lượt quét tiếp theo.
4. Tô lần lượt chuyển Mát sang Nóng và tự chuyển Mát, nối đến hai phép tính đang có.
5. Tô hai loại chuyển rời Nóng, hiện kết quả tương ứng.
6. Ghi đồng thời hai ô mới.

Có thể dùng một khối `aligned` cho bốn loại sai lệch, thay vì bổ sung bốn công thức hiển thị riêng.

\[
\begin{aligned}
\mathrm M\to\mathrm N &: 2+\tfrac12(-\tfrac{19}8)-\tfrac78=-\tfrac1{16},\\
\mathrm M\to\mathrm M &: 1+\tfrac12\cdot\tfrac78-\tfrac78=\tfrac9{16},\\
\mathrm N\to\mathrm M &: 1+\tfrac12\cdot\tfrac78+\tfrac{19}8=\tfrac{61}{16},\\
\mathrm N\to\mathrm Q &: -10+0+\tfrac{19}8=-\tfrac{61}8.
\end{aligned}
\]

Để giữ mật độ, hình nhóm chuyển có thể chỉ lưu một thẻ cho mỗi loại, kèm số lần xuất hiện. Không cần đồng thời giữ cả bảy thẻ riêng và cả hai dải lượt đầy đủ ở trạng thái cuối.

### L05-4-06 — Chạy tay Monte Carlo

**Điểm mạnh.** Nền vàng cho lần ghé đầu và nét đứt cho lần ghé sau là cách phân biệt trực quan tốt. Hai phương pháp được chạy trên cùng dữ liệu, cùng bảng đầu và cùng bước học.

**Tiêu chí bị trừ: Trực quan hóa; Mạch dẫn dắt.**

Hộp bảng đầu lượt quét đang đứng tách khỏi bảng tính. Mũi tên chỉ vào chữ “trừ dự báo” chưa cho thấy dự báo nào bị trừ mấy lần.

Nên đặt bốn thẻ lợi tức thành hai nhóm, mỗi nhóm có hai mũi tên đi xuống phép cộng sai lệch.

Ở lượt quét thứ hai, giữ nguyên cả bốn thẻ lợi tức, chỉ thay hai ô dự báo trong hộp. Hai mũi tên từ mỗi ô dự báo tới hai mẫu cùng trạng thái giải thích trực tiếp số 2 trong:

\[
\tfrac54-2\cdot\tfrac5{32}=\tfrac{15}{16}.
\]

Sinh viên sẽ nhìn thấy đặc điểm quyết định của Monte Carlo theo lô. Dữ liệu mục tiêu đứng yên trong khi bảng dịch chuyển.

### L05-4-07 — Nghiệm Monte Carlo

**Điểm mạnh.** Đây là trang có sự phối hợp tốt nhất giữa công thức, hình và trực giác toán học trong mạch. Đoạn thẳng biểu diễn khoảng cách còn lại \(3/4\) giải thích đúng hệ số của truy hồi.

**Tiêu chí bị trừ: Trực quan hóa; Cân bằng trực giác–chứng minh.**

Hình hiện chiếm khoảng nửa chiều ngang và chỉ vẽ lần dịch chuyển đầu tiên. Có thể tận dụng khoảng trống bên phải để thêm lần dịch chuyển thứ hai từ \(5/32\) tới \(35/128\).

Như vậy hình sẽ nối trực tiếp hai hàng ở L05-4-06 với giới hạn \(5/8\).

Một điều cần nói rõ là hệ số âm vẫn cho hội tụ nếu độ lớn nhỏ hơn một. Hình hiện tại chỉ minh họa trường hợp tiến tới đích từ một phía.

Có thể thay câu mệnh đề bằng:

> Mệnh đề. Khi \(0<\alpha n(s)<2\), độ lớn của sai lệch giảm sau mỗi lượt quét nếu dự báo chưa bằng trung bình mẫu.

Đây là điều kiện của bài toán theo lô với tập lợi tức cố định. Không cần nhắc lại định lý luật số lớn của mạch 2.

### L05-4-08–09 — Hai nghiệm và ba phương pháp

**Tiêu chí bị trừ: Liên kết ví dụ–toán; Hiểu trực quan thuật toán.**

Tại L05-4-08, cụm “mỗi trạng thái có mẫu” nên nói rõ là mỗi trạng thái **không kết thúc** đang được ước lượng. Trạng thái Quá nhiệt không có chuyển rời và giá trị được cố định bằng không.

Tại L05-4-09, bảng so sánh dùng đúng ba nghiệm và đúng sai số. Tuy nhiên, hàng Monte Carlo mọi lần ghé xuất hiện trở lại khá đột ngột.

Có thể đổi tên hàng thành:

- Monte Carlo lần ghé đầu, 4 mẫu.
- Monte Carlo mọi lần ghé, 7 mẫu.
- TD, 7 mẫu chuyển.

Như vậy người học biết ngay hai phương pháp Monte Carlo khác nhau do lựa chọn mẫu. Không cần mở một vòng thuật toán mới.

Nên giữ phép thế nghiệm Monte Carlo vào phương trình mô hình đếm. Đây là một **phi ví dụ rất tốt** cho khái niệm nghiệm của mô hình đếm: có cùng dữ liệu, cùng không gian trạng thái và cùng dạng bảng, nhưng vi phạm phương trình điểm bất động.

Có thể đưa phép thế số này về lượt bấm cuối L05-4-08 để hoàn thiện khung khái niệm của trang đó.

### L05-4-10 — Ví dụ A–B

**Tiêu chí bị trừ: Mạch dẫn dắt; Trực quan hóa; Cân bằng trực giác–chứng minh.**

Ví dụ cần giữ vì nó ngăn sinh viên tổng quát hóa sai kết quả xe đua thành kết luận Monte Carlo luôn tốt hơn.

Tuy nhiên, hiện trang dành hai khung đầy đủ để trình bày dữ liệu tám lượt, mô hình chuyển và nghiệm. Ví dụ phụ đang chiếm vai trò gần tương đương một ví dụ tính tay thứ hai.

Ngoài ra, \(\gamma=1\) chỉ xuất hiện dưới dạng nhãn nhỏ trong hình. Câu giải thích bên dưới dễ bị đọc thành một mệnh đề đúng với mọi hệ số chiết khấu.

Đề xuất thu gọn thành một hình kết quả nhỏ ở L05-4-09:

- Một lần ghé A đi tới B với thưởng 0.
- Tám lần ghé B, trong đó sáu lần nhận thưởng 1.
- Hai kết quả đặt cạnh nhau, Monte Carlo tại A bằng 0, TD tại A bằng \(3/4\).
- Ghi trên hình rằng \(\gamma=1\), các lượt kết thúc sau tối đa hai bước.

Câu diễn giải:

> Với quá trình Markov và \(\gamma=1\), A luôn sang B với thưởng 0. TD tận dụng cả tám mẫu tại B để ước lượng A.

Dòng nguồn giữ tên Sutton và Barto.

Nếu muốn nêu lợi thế sai số kỳ vọng, cần đặt trong bối cảnh các lượt độc lập và cùng phân phối chuyển tại B. Không thể kết luận từ tám quan sát rằng sai số thực tế của TD chắc chắn nhỏ hơn.

### L05-4-11–12 — Chọn bước học

Ngoài các vấn đề đã phân tích ở mục 4, còn một mối liên hệ nên làm nổi bật.

**Tiêu chí bị trừ: Từ lý thuyết đến thuật toán.**

L05-2-07 đã giới thiệu bước học. L05-2-08 đã giải thích \(1/n\) là một lựa chọn riêng tạo ra trung bình mẫu. Sang mạch 4, sinh viên cần biết vì sao cùng một bước học lại có tác động khác.

Có thể dùng một hình thanh ngắn:

- Một mẫu với bước học \(1/8\) đóng góp một phần tám sai lệch.
- Bốn mẫu tại Mát cùng được cộng trước khi ghi, tạo trọng số tổng \(4/8\).
- Ba mẫu tại Nóng tạo trọng số tổng \(3/8\).

Câu kết:

> Khi cộng sai lệch, trạng thái có nhiều mẫu nhận trọng số cập nhật lớn hơn.

Đây là lý do trực quan cho việc bước học của thuật toán theo lô phải xét số mẫu tại từng trạng thái.

Cũng nên ghi rõ \(n=2\) trong dòng Monte Carlo của bảng điều kiện là số mẫu **lần ghé đầu của mỗi trạng thái**. Monte Carlo mọi lần ghé có số mẫu khác.

### L05-4-13 — Đề bài tổng hợp

**Điểm mạnh.** Bài tập sử dụng chính lượt thứ ba đã xuất hiện ở L05-2-20. Ba yêu cầu đi từ tính lợi tức, giải hệ tới giải thích sai số. Đây là cách kết thúc phù hợp.

**Tiêu chí bị trừ: Liên kết ví dụ–toán.**

Câu (c) yêu cầu so với \(v_\pi\), nhưng giá trị đúng và xác suất thật không còn trên mặt trang. Sinh viên phải quay lại phần mở đầu hoặc trang so sánh.

Có thể bổ sung một dòng nhắc lại:

> Giá trị đúng của Mát và Nóng lần lượt là \(24/17\) và \(-84/17\).

Không cần định nghĩa lại giá trị chính sách. Dòng này chỉ cung cấp dữ kiện để làm bài.

### L05-4-14 — Lời giải Monte Carlo và mô hình đếm

**Tiêu chí bị trừ: Liên kết ví dụ–toán; Trực quan hóa.**

Hai số mới \(2\) và \(-4\) được đưa thẳng vào phép tính trung bình. Bảng đếm bên dưới đã tô rất tốt các lượng tăng do lượt ba, nhưng phần lợi tức phía trên chưa dùng cùng cách thể hiện.

Nên thêm một dải của lượt ba với lợi tức tính ngược:

\[
\mathrm M(2)\longrightarrow
\mathrm M(0)\longrightarrow
\mathrm N(-4)\longrightarrow
\mathrm N(-10)\longrightarrow
\mathrm Q.
\]

Tô vàng lần ghé đầu của Mát và Nóng. Dùng mũi tên nối hai số \(2,-4\) tới hai phép tính trung bình.

Có thể giữ đúng hai khối công thức hiển thị bằng cách đưa dải này vào hình thay vì thêm một khối toán độc lập.

Ở bảng đếm, cột thưởng trung bình cũng nên có đường tính khi bấm hiện:

- Mát có tổng thưởng cũ 7, thêm 4, chia cho 6.
- Nóng có tổng thưởng cũ \(-19\), thêm \(-9\), chia cho 5.

Như vậy mọi số trong hệ ở trang sau đều truy ngược được.

### L05-4-15 — Lời giải TD và so sánh

**Tiêu chí bị trừ: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Các hệ số, nghiệm và sai số đều đúng. Tuy nhiên, câu cuối mới nói các tần suất quá cao mà chưa cho thấy chúng cao bao nhiêu.

Nên thay câu kết bằng hai so sánh đặt cạnh hai trạng thái:

- Mát sang Nóng có tần suất \(4/6\), xác suất thật \(1/4\).
- Nóng vào Quá nhiệt có tần suất \(3/5\), xác suất thật \(1/2\).

Câu kết:

> Mô hình đếm đưa xe vào các trạng thái bất lợi quá thường xuyên, nên đánh giá thấp cả Mát và Nóng.

Có thể hiện hai so sánh bằng hai thanh ngang nhỏ, dùng vạch đứng cho xác suất thật. Không cần thêm công thức hiển thị.

Tiêu đề cột sai số nên ghi rõ **sai số tuyệt đối** để nhất quán với L05-4-09.

---

## 6. Kiểm tra tính đúng và giả thiết

### 6.1. Các kết quả số

Tôi tính lại độc lập từ ba dãy chuyển trong đề bài.

- **L05-4-01:** cả hai bảng TD trực tuyến đúng. Độ chênh Nóng bằng \(87/64\).
- **L05-4-03–05:** hai tổng sai lệch và hai bảng TD theo lô đều đúng.
- **L05-4-06:** hai bảng Monte Carlo lần ghé đầu sau mỗi lượt quét đều đúng.
- **L05-4-07:** hệ số \(3/4\) và nghiệm \((5/8;-21/4)\) đúng.
- **L05-4-08:** nghiệm TD \((-10/13;-84/13)\) đúng.
- **L05-4-09:** nghiệm Monte Carlo mọi lần ghé là \((-19/16;-41/6)\). Các sai số tuyệt đối và phép thế ra \(-9/64\) đều đúng.
- **L05-4-11:** điều kiện đủ đã ghi và hệ số chặn \(13/16\) đúng trong phạm vi giả thiết.
- **L05-4-12:** các điểm trên đồ thị đúng. Lập luận của lời giải cần sửa.
- **L05-4-14–15:** lợi tức mới, số chuyển, thưởng trung bình, hệ phương trình, nghiệm và sai số đều đúng.

### 6.2. Phân biệt những bảo đảm dễ bị lẫn

**L05-4-07–11 — Ý đồ của mạch; Cân bằng trực giác–chứng minh.**

Có ba phát biểu khác nhau mà sinh viên cần phân biệt sau mạch này.

- Đổi thứ tự đọc cùng tập mẫu không làm thay đổi kết quả của một lượt quét đồng bộ.
- Với điều kiện bước học thích hợp, quét lặp làm bảng tiến tới nghiệm xác định bởi tập mẫu.
- Nghiệm của tập mẫu có thể khác giá trị thật của chính sách.

Hai phát biểu đầu chưa đủ để bảo đảm phát biểu thứ ba có sai số nhỏ.

Câu tổng hợp nên xuất hiện trước khi sang bài tập:

> Quét lại giúp giải bài toán trên dữ liệu đã có. Độ chính xác so với \(v_\pi\) còn phụ thuộc dữ liệu quan sát.

Có thể dùng câu này thay cho một câu giải thích lặp lại tại L05-4-09.

### 6.3. Ranh giới kiến thức Bài 02–04

Mạch đang sử dụng hợp lý giá trị chính sách, Bellman, toán tử và mô hình đếm đã xuất hiện trước đó. Không cần định nghĩa lại các khái niệm này.

Những điều cần bổ sung đều là quan hệ mới của mạch 4:

- L05-4-04 giữ nguyên dự báo trong lượt quét và chỉ ghi một lần.
- L05-4-07 phân biệt lợi tức cố định với dự báo thay đổi.
- L05-4-08 chỉ xét các trạng thái không kết thúc có mẫu.
- L05-4-10 đặt rõ trường hợp Markov, lượt hữu hạn và \(\gamma=1\).
- L05-4-11 xác định chuẩn đo khoảng cách và nghiệm đích của phép co.
- L05-4-12 phân biệt bảo đảm hội tụ với hành vi quan sát được ngoài điều kiện đủ.

---

## 7. Bố cục đề xuất trong giới hạn 72 trang

Bản cung cấp có 10 trang mở đầu, 21 trang Monte Carlo, 17 trang TD(0), 16 trang cập nhật theo lô và 8 trang tổng kết. Tổng cộng đúng **72 trang, 5 mạch**.

Vì vậy, phương án dưới đây giữ nguyên số trang của mạch 4.

1. **L05-4-00:** rút gọn bốn dòng kiến thức.
2. **L05-4-01:** phóng lớn so sánh hai thứ tự TD trực tuyến.
3. **L05-4-02:** hai thứ tự cộng trên cùng bảng, một phi ví dụ chỉ vi phạm thời điểm ghi.
4. **L05-4-03:** công thức tổng sai lệch và dòng thay số.
5. **L05-4-04:** listing có lựa chọn loại mục tiêu rõ ràng.
6. **L05-4-05:** chạy tay TD, hiển thị bảng đầu mỗi lượt quét.
7. **L05-4-06:** chạy tay Monte Carlo, giữ nguyên các thẻ mục tiêu.
8. **L05-4-07:** hai lần dịch chuyển trên trục số và nghiệm Monte Carlo.
9. **L05-4-08:** gom các thành phần của sai lệch TD thành phương trình mô hình đếm.
10. **L05-4-11:** điều kiện hội tụ và hình hai thanh trọng số.
11. **L05-4-09:** đồ thị tới hai nghiệm, bảng so sánh thu gọn và một dòng kết quả A–B.
12. **L05-4-12:** câu hỏi bước học lớn, đồ thị hiện sau khi trả lời.
13. **Vị trí được giải phóng từ L05-4-10:** bài tập tự làm, không hiện lời giải.
14. **L05-4-13:** bài tập tổng hợp ba lượt.
15. **L05-4-14:** lời giải lợi tức và mô hình đếm.
16. **L05-4-15:** lời giải hệ, sai số và nguyên nhân.

Ở trang so sánh mới, nên dùng các lớp hiện thay thế từng vùng hình, tránh để đồ thị, bảng đầy đủ và ví dụ A–B cùng chiếm toàn bộ trạng thái cuối. Giữ các dòng số trong bảng, bỏ những câu trùng với thông tin đã có trên đồ thị.

Các đề xuất trên không cần thêm mạch, thu nhỏ chữ, thêm ví dụ tính tay thứ hai hoặc đưa chứng minh dài lên mặt trang. Việc kiểm tra chính xác mật độ sau chỉnh sửa vẫn cần chạy bộ lint trên nguồn trình chiếu, vì hai tệp trích văn bản không giữ đầy đủ cấu trúc HTML và KaTeX.

## 8. Câu hỏi cho tác giả

**L05-4-12–15 và L05-5-06.** Tệp bài tập có bài riêng về cập nhật theo lô chưa được đưa vào bảng phân công hay tác giả đã dành ngoại lệ cho mạch cuối chỉ có bài tập tổng hợp? Bản được cung cấp không có tệp bài tập để xác nhận. Tôi chưa tính riêng việc thiếu một đề có mã đối chiếu vào điểm.

**L05-4-10.** Nếu ví dụ A–B bắt buộc giữ nguyên hình theo tài liệu gốc, có thể giữ hình kết quả về hai nghiệm và bỏ phần dựng lại đầy đủ tám lượt hay không? Tôi đã chấm theo phương án có thể thu gọn trong giới hạn TB25, không trừ điểm chỉ vì ví dụ phụ tồn tại.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | 8 — L05-4-01 chỉ rõ vấn đề bằng số liệu, nhưng L05-4-02–06 chưa làm rõ ngay mục đích của việc quét lặp. |
| Hiểu trực quan thuật toán | 8 | 8 — Có thể kể lại thao tác giữ bảng và cộng sai lệch, còn phải tự nối cách TD hình thành nghiệm mô hình đếm ở L05-4-08. |
| Mạch dẫn dắt | 7,5 | 7 — Vòng cải tiến mở đầu đúng trình tự, nhưng L05-4-06–11 còn bước chuyển đột ngột giữa chạy tay, nghiệm, ví dụ phụ và hội tụ. |
| Trực quan hóa | 8 | 8 — Hình ở L05-4-02, 06, 07 mang ý chính, nhưng chưa vẽ quá trình từ hai lượt quét tới hai nghiệm và cơ chế co ở L05-4-11. |
| Liên kết ví dụ–toán | 8 | 8 — Phần lớn phép tính truy được về xe đua, còn thiếu đường nối cho các số hạng tại Nóng, hệ số co và tần suất trong lời giải cuối. |
| Cân bằng trực giác–chứng minh | 6 | 6 — L05-4-12 dùng việc vi phạm điều kiện đủ để kết luận phân kỳ, có thể khiến sinh viên hiểu sai logic của định lý hội tụ. |
| Từ lý thuyết đến thuật toán | 8 | 8 — Quy tắc giữ bảng sinh ra đúng các dòng tô trong listing, nhưng lựa chọn loại mẫu, ý nghĩa điều kiện dừng và lý do chọn bước học chưa được nối đầy đủ. |
