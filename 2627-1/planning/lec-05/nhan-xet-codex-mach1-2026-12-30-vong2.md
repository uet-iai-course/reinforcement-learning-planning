# Nhận xét của Codex: mạch 1 "Học tăng cường và lập kế hoạch · Bài 05", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `a192161`; 10 trang (L05-1-01, L05-1-02, L05-1-03, L05-1-04, L05-1-05, L05-1-06, L05-1-07, L05-1-08, L05-1-09, L05-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,25).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 05" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L05-1-01, L05-1-02, L05-1-03, L05-1-04, L05-1-05, L05-1-06, L05-1-07, L05-1-08, L05-1-09, L05-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét Bài 05 – Dự đoán phi mô hình, mạch 1

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 04, muốn tính giá trị của một chính sách, em phải biết hàm động lực ở mọi trạng thái. Bây giờ em chỉ có một số lượt chạy theo chính sách đó, nên phải tìm cách ước lượng giá trị từ những gì đã quan sát. Bài mở đầu bằng việc che xác suất chuyển của xe đua, thử đếm từ hai lượt để có một mốc so sánh, rồi đặt câu hỏi làm thế nào học được giá trị của chính sách.

Em còn hai thắc mắc sau khi đọc hết mạch.

- Mô hình đếm cũng chỉ dùng hai lượt quan sát. Vậy nó có phải là một phương pháp dự đoán phi mô hình không? **Không rút ra được từ trang chiếu (L05-1-05, L05-1-08).**
- Tần suất đếm được có thể sai, nhưng Monte Carlo cũng dùng chính hai lượt ấy. Vì sao chuyển sang Monte Carlo? **Không rút ra được từ trang chiếu (L05-1-04, L05-1-08).**

### 2. Các phương pháp xuất hiện

#### Đánh giá chính sách bằng quy hoạch động — L05-1-02, L05-1-05

**Ý tưởng.** Tính giá trị của một trạng thái bằng cách lấy trung bình các kết quả có thể xảy ra sau một bước.

Em hiểu cách làm như sau.

1. Xét một trạng thái và những hành động mà chính sách có thể chọn.
2. Xét những kết quả có thể xảy ra sau mỗi hành động.
3. Cộng phần thưởng trước mắt với giá trị đã chiết khấu của trạng thái kế tiếp.
4. Lấy trung bình theo các xác suất rồi lặp lại việc tính giá trị cho các trạng thái.

Cách này dùng được khi biết xác suất của các kết quả. Khi xác suất bị che, em không thực hiện được phép lấy trung bình như trước.

Em kể được nhờ kiến thức Bài 04. Tên của phép đánh giá lặp và ý nghĩa của thao tác quét chưa được nhắc rõ trên mặt trang. **Không rút ra được từ trang chiếu (L05-1-02, L05-1-05)** nếu chỉ dựa vào hai trang này để phân biệt một lượt quét với một lượt xe chạy.

#### Mô hình đếm — L05-1-07, L05-1-08

**Ý tưởng.** Dùng những gì đã quan sát để ước lượng quy luật chuyển trạng thái và phần thưởng, rồi tính giá trị như khi đã biết quy luật đó.

Em có thể tự làm theo các bước sau.

1. Đọc cả hai lượt, gom các chuyển theo trạng thái xuất phát.
2. Trong bốn lần rời Mát, có ba lần sang Nóng và một lần về Mát. Em lấy tỉ lệ tương ứng và tính phần thưởng trung bình.
3. Trong ba lần rời Nóng, có một lần về Mát và hai lần vào Quá nhiệt. Em làm tương tự.
4. Với mỗi trạng thái, em cộng phần thưởng trung bình với giá trị trung bình đã chiết khấu của nơi xe sẽ đến.
5. Hai giá trị Mát và Nóng phụ thuộc lẫn nhau, nên em giải đồng thời hai phương trình.
6. So kết quả với giá trị đúng đã cho để xem sai bao nhiêu.

Cách này giải được bài toán ước lượng vì các số cần thiết để lập hệ đều tính được từ hai lượt. So với Bài 04, em phải tự ước lượng các xác suất và phần thưởng trung bình.

**Đây là phần bản mới giúp em hiểu rõ hơn hẳn.** Em đã có đủ hai phương trình để tự giải.

Tuy nhiên, vì sao tần suất của chính hai lượt này lại khác nhiều đến thế so với xác suất thật, và sai khác đó tác động thế nào đến giá trị cuối cùng, em mới hiểu một phần. **Không rút ra được từ trang chiếu (L05-1-06, L05-1-08)** đường tính các xác suất thật và đầy đủ các nguồn gây sai số.

#### Monte Carlo lần ghé đầu tiên — L05-1-03, L05-1-04, L05-1-09

**Ý tưởng.** Dùng trung bình lợi tức quan sát được để ước lượng giá trị trạng thái.

Từ tên phương pháp và sơ đồ, em đoán cách làm là chờ lượt kết thúc, tìm lần đầu xe đến mỗi trạng thái, tính lợi tức từ đó rồi lấy trung bình qua các lượt.

Cách này có vẻ cho phép học trực tiếp từ kết quả của các lượt, không cần lập bảng xác suất chuyển như mô hình đếm. Ví dụ AlphaGo cho thấy kết quả cuối ván có thể dùng để học giá trị một thế cờ.

Em chưa biết vì sao lấy lần ghé đầu, vì sao lợi tức ấy có kỳ vọng đúng bằng giá trị cần học, và vì sao phương pháp này được giới thiệu ngay sau giới hạn về tần suất. **Không rút ra được từ trang chiếu (L05-1-03, L05-1-04).**

#### Sai phân thời gian TD(0) — L05-1-03, L05-1-04, L05-1-09

**Ý tưởng.** Học ngay sau mỗi chuyển bằng cách sử dụng giá trị dự báo của trạng thái kế tiếp.

Em hiểu trình tự sơ bộ là quan sát một chuyển, đọc giá trị của trạng thái vừa đến, rồi sửa dự báo ở trạng thái vừa rời. So với Monte Carlo, em không phải chờ hết lượt.

Cách kết hợp phần thưởng vừa nhận với dự báo kế tiếp, cách quyết định mức sửa và lý do cách làm này hướng tới đúng giá trị cần học **không rút ra được từ trang chiếu (L05-1-04, L05-1-09)**.

Em cũng chưa phân biệt được TD(0) trong mục tiêu học tập với TD(λ) trên bảng ứng dụng.

#### Cập nhật theo lô — L05-1-03, L05-1-04

**Ý tưởng.** Dùng lại một tập dữ liệu cố định để cập nhật bảng giá trị nhiều lần.

Em hiểu rằng cập nhật sau từng chuyển có thể khiến kết quả phụ thuộc thứ tự các lượt. Cập nhật theo lô được đưa ra để xử lý hạn chế ấy.

Nhưng khi quét lại, bảng được giữ nguyên hay sửa ngay, vì sao cách mới loại bỏ ảnh hưởng của thứ tự và hai nghiệm được nói đến là nghiệm nào thì **không rút ra được từ trang chiếu (L05-1-03, L05-1-04)**.

Ba phương pháp cuối mới được giới thiệu trong sơ đồ toàn bài. Em không mong được học đầy đủ thuật toán ở mạch này, nhưng muốn biết mỗi phương pháp sẽ làm gì khác với dữ liệu đang có.

### 3. Các công thức chính

#### Giá trị và lợi tức — L05-1-02

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s],
\qquad
G_t=R_{t+1}+\gamma G_{t+1},
\qquad G_T=0.
\]

- \(S_t=s\) nghĩa là tại thời điểm đang xét, tác tử ở trạng thái \(s\).
- \(R_{t+1}\) là phần thưởng vừa nhận sau khi thực hiện hành động.
- \(G_{t+1}\) là lợi tức của phần còn lại, tính từ thời điểm kế tiếp.
- \(\gamma\) cho biết mức giảm trọng số của phần tương lai.
- \(G_T=0\) cho phép bắt đầu từ cuối lượt và tính ngược.
- \(v_\pi(s)\) là trung bình theo phân phối của các lợi tức khi tác tử ở \(s\) và tiếp tục theo chính sách đang xét.

Em liên hệ được với lượt 1 ở L05-1-07. Chuyển cuối nhận thưởng \(-10\), nên lợi tức ngay trước khi kết thúc là \(-10\). Ở bước trước đó, em nhận \(2\) cộng với một nửa của \(-10\), được \(-3\).

Đây là phép tính em có thể tự thực hiện từ các trang đã cho.

#### Phương trình Bellman — L05-1-02

\[
v_\pi(s)=
\mathbb E_\pi\!\left[
R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s
\right]=(T_\pi v_\pi)(s).
\]

Em hiểu rằng thay vì lấy cả phần lợi tức tương lai của một lượt cụ thể, phương trình dùng giá trị trung bình của trạng thái kế tiếp. Kết quả được lấy trung bình trên các khả năng xảy ra sau một bước.

Dòng dẫn đã cho em biết phép lấy kỳ vọng cần \(p\). Tuy nhiên, phần nào của kỳ vọng do chính sách quyết định, phần nào do môi trường quyết định và tên của \(T_\pi\) **không rút ra được từ trang chiếu (L05-1-02)** nếu không nhớ lại Bài 04.

#### Đầu ra của bài toán — L05-1-05

\[
V\approx v_\pi.
\]

Em hiểu \(V\) là bảng do tác tử tính, còn \(v_\pi\) là giá trị thật cần ước lượng. Mỗi trạng thái chưa kết thúc có một ô dự báo.

Với một số lượt hữu hạn, em chưa biết dựa vào đâu để đánh giá bảng dự báo tốt đến mức nào, đặc biệt nếu có trạng thái chưa từng xuất hiện. **Không rút ra được từ trang chiếu (L05-1-05).**

#### Chính sách và giá trị đúng của xe đua — L05-1-06

\[
\bigl(v_\pi(\mathrm M),v_\pi(\mathrm N)\bigr)
=\left(\frac{24}{17},-\frac{84}{17}\right).
\]

Em hiểu xe chọn chậm hoặc nhanh với xác suất bằng nhau. Hệ số chiết khấu cũng bằng một nửa, nhưng có vai trò khác với xác suất chọn hành động.

Hai phân số là giá trị thật khi bắt đầu ở Mát và Nóng. Em được phép dùng chúng để kiểm tra kết quả.

Cách tính hai phân số này và những xác suất chuyển thật đã được dùng để tính chúng **không rút ra được từ trang chiếu (L05-1-06)**.

#### Phương trình của mô hình đếm — L05-1-08

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

Em hiểu:

- \(\hat r\) là phần thưởng trung bình quan sát được khi rời mỗi trạng thái.
- \(\hat p\) là tỉ lệ đi đến từng trạng thái kế tiếp, tính trên các chuyển có cùng trạng thái xuất phát.
- \(\hat p\hat V\) là giá trị trung bình của trạng thái kế tiếp theo những tỉ lệ vừa đếm.
- \(\hat V\) là bảng giá trị tự nhất quán với mô hình vừa dựng.

Từ hình và hai lượt, em tự nối được từng số hạng.

\[
\hat V(\mathrm M)=
\frac74+\frac12
\left[\frac14\hat V(\mathrm M)+\frac34\hat V(\mathrm N)\right].
\]

Bốn phần thưởng khi rời Mát là \(2,2,1,2\), trung bình bằng \(7/4\). Một trong bốn chuyển về Mát, ba chuyển sang Nóng.

\[
\hat V(\mathrm N)=
-\frac{19}{3}+\frac12\cdot\frac13\hat V(\mathrm M).
\]

Ba phần thưởng khi rời Nóng là \(1,-10,-10\), trung bình bằng \(-19/3\). Một chuyển về Mát, hai chuyển vào Quá nhiệt. Hai chuyển cuối không đóng góp giá trị tương lai vì giá trị tại Quá nhiệt bằng không.

Giải hệ, em được

\[
\hat V=
\left(-\frac{10}{13},-\frac{84}{13}\right).
\]

Em cũng tự kiểm tra được sai số ở Mát.

\[
\left|-\frac{10}{13}-\frac{24}{17}\right|
=\frac{482}{221}\approx2{,}18.
\]

Điều em chưa giải thích được là tại sao trên hình có xác suất thật \(1/4\) và \(1/2\) trong khi trang trước đã che chúng. Em cũng chưa biết phần thưởng trung bình đếm được sai bao nhiêu so với phần thưởng kỳ vọng thật. **Không rút ra được từ trang chiếu (L05-1-06, L05-1-08).**

---

## Nhận định chung về bản chỉnh sửa

**Bản mới đã khắc phục được thiếu sót toán học quan trọng nhất của lần trước, nhưng chưa khắc phục được chỗ yếu nhất về dẫn dắt.**

L05-1-08 hiện đã cho phép sinh viên tự đi từ bảy chuyển quan sát được đến một hệ phương trình đầy đủ, tự giải và kiểm tra sai số. Đây là một cải thiện thực chất.

Tuy nhiên, sau khi giải được hệ, sinh viên vẫn có lý do chính đáng để hỏi *“Em đã có một cách ước lượng giá trị rồi, vậy vì sao cần học Monte Carlo?”* Sơ đồ ở L05-1-04 chưa trả lời đúng câu hỏi này.

Tôi đối chiếu bản hiện tại theo 10 ảnh và `mach.md`, dùng `nhan-xet-truoc.md` để xác định thay đổi, dùng `cac-mach-khac.md` để kiểm trình tự. Trang web bài giảng không truy cập được qua công cụ duyệt, nên tôi lấy bộ ảnh được cung cấp làm căn cứ chấm. Tôi cũng đã kiểm tra lại các phép tính và nguồn của hai ứng dụng nghiên cứu.

## 1. Những đề xuất lần trước đã được thực hiện đến đâu?

### Đã thực hiện tốt

- **L05-1-08 — Bổ sung phương trình của Nóng.** Đã thực hiện đầy đủ. Hệ hai phương trình đúng, nghiệm đúng, sai số \(2{,}18\) đúng. Việc dùng chung một khối công thức hai dòng giữ được giới hạn hai công thức hiển thị.
- **L05-1-08 — Bỏ lời giải đếm bị lặp.** Đã thực hiện. Bốn ô rời Mát, trong đó ba ô vàng, đủ để sinh viên kiểm tra câu trả lời của L05-1-07.
- **L05-1-02 — Gọi đúng giả thiết Markov.** Đã thực hiện. Cách viết hiện tại tạo được liên hệ với phần đánh giá lý thuyết và ví dụ Lunar Lander.
- **L05-1-01, L05-1-10 — Giữ những trang đã đạt.** Bìa gọn, không có luận điểm. Trang cuối giữ đúng một hộp câu hỏi theo NT11.

### Đã thực hiện một phần

- **L05-1-02 — Làm rõ vai trò của \(p\).** Câu “Bellman lấy kỳ vọng theo \(p\)” tốt hơn câu “Bellman cần \(p\)” của bản cũ. Vẫn thiếu vai trò của \(\pi\), tên \(T_\pi\) và điều kiện lượt kết thúc đối với Monte Carlo.
- **L05-1-08 — Nêu vai trò của mốc so sánh.** Câu “Mốc cho các phương pháp sau” đã trả lời được so với cái gì. Tuy nhiên, câu này chỉ xuất hiện ở lần bấm thứ hai, sau khi sinh viên đã phải đọc và giải một phương pháp mới.
- **L05-1-08 — Thể hiện sai số trực quan.** Hai chấm trên trục số cho thấy chiều và độ lớn của sai lệch. Số \(2{,}18\) vẫn nằm ở dòng chữ cuối, chưa gắn trực tiếp với đoạn cách giữa hai chấm.
- **L05-1-08 — Chia nội dung thành các lần bấm.** Đã tách hệ phương trình và kết luận. Phần hình đếm, xác suất thật và nghiệm cuối vẫn xuất hiện đồng thời ngay từ đầu.

### Chưa thực hiện hoặc chưa thấy thay đổi trên mặt trang

- **L05-1-03.** Chưa làm rõ đối tượng so sánh, nghĩa của “lần ghé” và “hai nghiệm”.
- **L05-1-04.** Vẫn giữ nhãn “tần suất có thể sai” trên mũi tên dẫn sang Monte Carlo.
- **L05-1-05.** Chưa có hình đối chiếu đầu vào, đầu ra, phi ví dụ và quan hệ với đánh giá chính sách lặp.
- **L05-1-06.** Chưa phân biệt phần thưởng tác tử quan sát được với thông tin đầy đủ của bài toán xe đua. Chưa nêu nguồn tính giá trị đúng.
- **L05-1-07.** Chưa có lần bấm làm nổi bật bốn chuyển rời Mát.
- **L05-1-08.** Chưa có đường tính xác suất thật, chưa phân tích sai lệch phần thưởng trung bình.
- **L05-1-09.** Vẫn còn TD(λ), các tên ứng dụng chưa giải thích, cụm “ô gộp, mất Markov” và hai câu dài dưới bảng.

Có hai đề xuất cũ nên điều chỉnh trước khi triển khai tiếp. Không nên viết rằng bảng \(V\) cứ có thêm lượt là chắc chắn tiến tới \(v_\pi\) nếu chưa kèm điều kiện của phương pháp. Cũng không nên khẳng định việc gộp trạng thái luôn làm mất tính Markov. Cả hai kết luận đều cần điều kiện cụ thể.

---

## 2. Những điểm cần sửa, theo thứ tự ưu tiên

### 2.1. Sửa lý do chuyển từ bài toán sang Monte Carlo

**L05-1-04, L05-1-08 — Mạch dẫn dắt, Ý đồ của mạch, Từ lý thuyết đến thuật toán**

Đây là điểm cần sửa trước tiên.

Sơ đồ hiện tại tạo ra chuỗi suy luận

> Chỉ có các lượt → Tần suất có thể sai → Monte Carlo.

Sinh viên dễ hiểu rằng Monte Carlo khắc phục được sai số do mẫu ít. Nhưng Monte Carlo sử dụng cùng dữ liệu và cũng chịu ảnh hưởng của việc hai lượt này không đại diện tốt cho phân phối thật.

Có thể kiểm chứng ngay bằng dữ liệu của bài.

- Mô hình đếm ước lượng Mát bằng \(-10/13\), thấp hơn giá trị thật khoảng \(2{,}18\).
- Monte Carlo lần ghé đầu ước lượng Mát bằng \(5/8\), thấp hơn giá trị thật khoảng \(0{,}79\).

Monte Carlo gần hơn trong trường hợp này. Hai con số chưa chứng minh được một ưu thế tổng quát.

**Đề xuất sửa L05-1-04**

Giữ cấu trúc năm khối, thay ba nhãn giới hạn dưới mũi tên bằng những nội dung sau.

- Từ bài toán sang Monte Carlo — **Thiếu \(p\) để tính kỳ vọng.**
- Từ Monte Carlo sang TD(0) — **Phải chờ lượt kết thúc.**
- Từ TD(0) sang cập nhật theo lô — **Kết quả có thể phụ thuộc thứ tự.**

Trong khối Monte Carlo, thay “lần ghé đầu / trung bình lợi tức” bằng “Lấy trung bình lợi tức từ lần ghé đầu”.

Trong khối cập nhật theo lô, thay “quét lại dữ liệu” bằng “Giữ bảng cố định khi quét”.

Như vậy, mỗi khối đều trả lời được hai điều sinh viên cần biết ngay từ đầu. Phương pháp sử dụng thông tin gì và nó thay đổi thao tác nào.

**Đề xuất sửa L05-1-08**

Đưa vai trò của mốc so sánh lên đầu trang. Dùng câu cuối để mở đường sang Monte Carlo.

> Mô hình đếm ước lượng xác suất và phần thưởng từ hai lượt.
>
> Kết luận: Giá trị Mát sai \(2{,}18\). Có thể ước lượng trực tiếp từ lợi tức của từng lượt.

Câu chuyển này dẫn được đến tính chất ở L05-2-01 mà không ngầm hứa Monte Carlo luôn chính xác hơn.

Nên đồng bộ ý tương ứng ở sơ đồ L05-5-01 khi biên tập toàn bài. Tôi chỉ tính điểm trừ tại mạch 1.

### 2.2. Cho sinh viên nhìn thấy bài toán trước khi nhìn thấy lời giải

**L05-1-05 — Ý đồ của mạch, Trực quan hóa, Từ lý thuyết đến thuật toán**

Trang hiện tại có đủ đầu vào và đầu ra. Tuy nhiên, ba dòng chữ chưa giúp sinh viên nhận ra quan hệ tổng quát–riêng giữa Bài 04 và Bài 05.

Điều quan trọng nhất cần nhìn thấy là **vẫn đánh giá cùng một chính sách, vẫn tìm cùng một hàm giá trị, nhưng thông tin được cung cấp đã thay đổi**.

#### Hình đề xuất

Vẽ hai hàng theo cùng một cấu trúc, cùng kết thúc bằng hai ô giá trị Mát và Nóng.

- **Hàng trên, nền xám nhạt.** Đánh giá chính sách lặp của Bài 04. Bên trái là chính sách và bảng động lực \(p\), ở giữa là thao tác lấy kỳ vọng, bên phải là bảng giá trị.
- **Hàng dưới, nền xanh nhạt.** Dự đoán từ dữ liệu. Bên trái là hai dải lượt quan sát được, ở giữa là một hộp chưa điền phương pháp, bên phải là bảng \(V\) gồm hai ô Mát, Nóng còn trống.
- Nối hai bảng đầu ra bằng một ngoặc chung ghi “Cùng cần ước lượng \(v_\pi\)”.
- Ở hàng dưới, biểu diễn bảng động lực bằng một ô bị che. Không cần vẽ thêm một ví dụ mới.

Hàng trên đồng thời là phi ví dụ của việc chỉ sử dụng các lượt quan sát. Chính sách và đại lượng cần tìm được giữ nguyên, chỉ thay đổi điều kiện được phép đọc \(p\).

#### Chữ đề xuất

> Đánh giá chính sách lặp ở Bài 04 cần biết \(p\) tại mọi trạng thái.
>
> Đầu vào: Các lượt sinh theo chính sách cố định \(\pi\).
>
> Đầu ra: Bảng \(V\) ước lượng \(v_\pi\).

Nên thu gọn tiêu đề thành **Dự đoán phi mô hình (model-free prediction)**. Ảnh hiện tại cho thấy phần tiếng Anh xuống dòng riêng, trong khi nội dung bên dưới còn nhiều khoảng trắng.

Không cần đặt sẵn một ngưỡng sai số hoặc một bảo đảm hội tụ chung. Ở phần mở đầu, chỉ cần cho biết giá trị đúng dùng để đánh giá độ chính xác trên ví dụ.

### 2.3. Phân biệt bài toán không được cho mô hình với phương pháp không dựng mô hình

**L05-1-05, L05-1-08 — Hiểu trực quan thuật toán, Ý đồ của mạch**

Đây là một chỗ dễ gây hiểu nhầm về bản chất khái niệm.

Mô hình đếm nhận cùng đầu vào với Monte Carlo và TD. Tuy nhiên, nó dựng một mô hình thực nghiệm rồi giải phương trình của mô hình đó.

Sinh viên cần phân biệt hai câu hỏi.

- Tác tử có được cung cấp mô hình thật hay không?
- Phương pháp có dựng và sử dụng một mô hình trung gian để tính giá trị hay không?

Có thể giải quyết ngay ở L05-1-08 bằng cách đổi tiêu đề thành **Mốc so sánh: dựng mô hình từ hai lượt** và dùng một sơ đồ nhỏ.

> Hai lượt → Mô hình đếm → Giải hệ → Bảng giá trị.

Ở lần bấm cuối, cho xuất hiện bên dưới một đường đi ngắn hơn.

> Hai lượt → Lợi tức quan sát được → Bảng giá trị.

Hai đường dùng cùng dữ liệu, cùng đầu ra. Sinh viên sẽ nhìn ra ngay ý nghĩa của việc học trực tiếp.

Đường thứ nhất cũng là phi ví dụ phù hợp của phương pháp học trực tiếp giá trị. Nó chỉ vi phạm thuộc tính không dựng mô hình trung gian.

### 2.4. Hoàn thiện trang mốc so sánh đã được chỉnh sửa

**L05-1-06, L05-1-07, L05-1-08 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Trực quan hóa**

Tôi đề nghị giữ cả hai phương trình vừa được bổ sung. Phần cần thay đổi tiếp theo là thứ tự xuất hiện và cách sử dụng hình.

#### a. Giải thích xác suất thật bằng một cây phân nhánh nhỏ

Ở L05-1-06, sinh viên được thông báo xác suất chuyển bị che. Sang L05-1-08, xác suất thật lại xuất hiện ngay cạnh tần suất đếm mà chưa phân biệt nguồn thông tin.

**Hình đề xuất cho L05-1-08**

Sau khi đã tính xong nghiệm từ dữ liệu, cho hiện một phần đối chiếu có nền xám, ghi rõ đây là thông tin của mô hình thật dùng để kiểm tra.

- Từ Mát, chọn nhanh với xác suất \(1/2\).
- Khi đã chọn nhanh, xe sang Nóng với xác suất \(1/2\).
- Hai nhánh liên tiếp cho xác suất \(1/2\times1/2=1/4\).
- Từ Nóng, chọn nhanh với xác suất \(1/2\), khi đó xe chắc chắn vào Quá nhiệt.

Chỉ cần vẽ nhánh dẫn đến kết quả đang so sánh. Không cần lặp toàn bộ đồ thị xe đua và cũng không đưa thông tin này vào phần dữ liệu dùng để ước lượng.

#### b. Cho thấy cả hai đại lượng ước lượng đều có thể sai

Câu kết L05-1-08 hiện tập trung vào tần suất \(3/4\). Đây là một nguyên nhân quan trọng, nhưng chưa phải toàn bộ câu chuyện.

Ở Mát, phần thưởng trung bình quan sát được là \(7/4\), trong khi phần thưởng kỳ vọng thật là

\[
\frac12\cdot1+\frac12\cdot2=\frac32.
\]

Ở Nóng, phần thưởng trung bình quan sát được là \(-19/3\), còn phần thưởng kỳ vọng thật là

\[
\frac12\cdot1+\frac12\cdot(-10)=-\frac92.
\]

Trên hình đếm hiện có, chỉ cần đặt giá trị thật cạnh giá trị quan sát như đã làm với xác suất.

- Hàng Mát ghi thưởng trung bình \(7/4\), kỳ vọng thật \(3/2\).
- Hàng Nóng ghi thưởng trung bình \(-19/3\), kỳ vọng thật \(-9/2\).

Câu kết có thể viết:

> Hai lượt cho cả tần suất và thưởng trung bình lệch khỏi giá trị thật.

Đặc biệt, **phần thưởng trung bình ở Mát cao hơn thực tế nhưng giá trị Mát lại thấp hơn thực tế**. Đây là một trực giác rất đáng khai thác. Xe bị ước lượng là đi vào Nóng quá thường xuyên, trong khi Nóng có giá trị âm lớn. Ảnh hưởng của phần tương lai kéo giá trị Mát xuống.

Một mũi tên từ ô tần suất \(3/4\) đến số hạng chứa \(\hat V(\mathrm N)\) sẽ giúp sinh viên tự giải thích hiện tượng này.

#### c. Thay đổi các lần bấm để sinh viên có cơ hội dự đoán

Theo `mach.md`, hình hiện tại đã cho thấy nghiệm trước khi hệ phương trình xuất hiện.

Trình tự tốt hơn cho L05-1-08 là:

1. Hiện bốn chuyển rời Mát, nối trực tiếp với câu hỏi trang trước.
2. Hiện ba chuyển rời Nóng và các phần thưởng trung bình.
3. Hiện hai phương trình. Tô đồng thời nhóm chuyển và hệ số tương ứng.
4. Hiện nghiệm và hai trục giá trị.
5. Hiện thông tin đối chiếu từ mô hình thật, ngoặc sai số \(2{,}18\) và câu kết.

Giữ tối đa hai khối công thức hiển thị. Có thể chuyển công thức tổng quát sang một dòng chú thích trong giai đoạn giải thích hình, hoặc tận dụng cách thay lớp hình để tránh dồn toàn bộ thông tin lên một trạng thái trình chiếu.

#### d. Làm rõ một sự trùng số dễ gây nhầm

**L05-1-08 — Liên kết ví dụ–toán**

Ở trang này, \(7/4\) là **thưởng trung bình của bốn chuyển rời Mát**. Sang L05-2-01, \(7/4\) lại là **lợi tức từ đầu lượt 1**.

Hai số bằng nhau một cách tình cờ. Chúng đo hai đại lượng khác nhau.

Nên giữ nhãn “thưởng trung bình” sát số \(7/4\) và kết nối nó bằng màu cam với bốn phần thưởng tương ứng. Khi sang mạch Monte Carlo, dùng cách biểu diễn bằng ngoặc bao cả phần còn lại của lượt cho lợi tức. Đây là một tinh chỉnh nhỏ nhưng có giá trị sư phạm cao.

### 2.5. Chỉnh trang tiên quyết theo đúng phạm vi của từng giả thiết

**L05-1-02 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh**

Bản mới đã dùng đúng từ “Markov”. Hai khối công thức cũng phù hợp vai trò nhắc lại, không cần định nghĩa lại kiến thức Bài 02–04.

Còn ba điểm nên sửa.

- Nêu đủ hai nguồn ngẫu nhiên của kỳ vọng, gồm chính sách \(\pi\) và động lực \(p\).
- Gọi tên toán tử Bellman \(T_\pi\).
- Phân biệt giả thiết chung với điều kiện riêng để tính lợi tức từ một lượt hoàn chỉnh.

Một phương án chữ gọn là:

> Nhắc lại: Phương trình Bellman lấy kỳ vọng theo \(\pi\) và \(p\).
>
> Ký hiệu: \(T_\pi\) là toán tử Bellman.
>
> Giả thiết: MDP hữu hạn, trạng thái Markov, thưởng bị chặn, \(\gamma<1\).
>
> Monte Carlo cần lượt kết thúc.

Có thể giữ quy ước \(G_T=0\) trong công thức và biểu diễn \(V=0\) trên nút Quá nhiệt ở L05-1-06. Chuỗi trạng thái, hành động và thưởng có thể gắn trực tiếp với dải lượt L05-1-07.

Không nên áp điều kiện lượt kết thúc cho mọi phương pháp. Chính khả năng cập nhật khi chưa kết thúc là một lý do quan trọng để học TD.

Về \(\gamma=1\) trong bài tập L05-3-16 và ví dụ A–B ở L05-4-10, nên ghi phạm vi rõ hơn ở L05-1-02, chẳng hạn “Các kết quả chung xét \(0\leq\gamma<1\)”. Hai trường hợp riêng có thể xét lượt hữu hạn mà không suy rộng định lý co sang \(\gamma=1\).

Điều kiện bước học đã có vị trí phù hợp trong các mạch sau. Tôi không đề nghị đưa các tổng Robbins–Monro lên trang mở đầu.

### 2.6. Làm rõ các mục tiêu học tập

**L05-1-03 — Ý đồ của mạch, Hiểu trực quan thuật toán**

Năm mục hiện tại đều có động từ hành động, đúng NT-RL-13. Điểm yếu là một số đối tượng chưa được gọi tên.

Đề xuất viết lại năm dòng, vẫn giữ cách hiện từng mục.

1. Chứng minh lợi tức sau lần ghé một trạng thái có kỳ vọng bằng giá trị trạng thái đó.
2. Ước lượng giá trị bằng Monte Carlo lần ghé đầu tiên.
3. Cập nhật giá trị sau mỗi chuyển bằng sai phân thời gian (temporal difference) TD(0).
4. So sánh độ chệch, phương sai và điều kiện hội tụ của hai phương pháp.
5. Giải thích vì sao hai mục tiêu cho hai nghiệm theo lô khác nhau.

Mục cuối nên hiểu là hai nghiệm *có thể* khác nhau. Nếu đủ chiều ngang, thêm từ “có thể” để tránh biến hiện tượng của ví dụ thành kết luận tất định.

Tên “lần ghé” có thể được giới thiệu ngay trong mục đầu bằng cụm “lần ghé (visit) một trạng thái”. Định nghĩa hình thức và phân biệt lần ghé đầu với mọi lần ghé vẫn để ở L05-2-02.

### 2.7. Chỉnh đồ thị xe đua và câu hỏi đếm

**L05-1-06, L05-1-07 — Trực quan hóa, Liên kết ví dụ–toán**

Đồ thị hiện tại đã làm tốt ba việc. Nó giữ được ví dụ xuyên suốt, biểu diễn được sự khác biệt giữa xác suất chọn hành động và xác suất chuyển, đồng thời xác định rõ trạng thái kết thúc.

Tuy nhiên, có thể cải thiện thêm.

**L05-1-06**

- Đặt xác suất chọn \(1/2\) một lần cho mỗi hành động xuất phát từ một trạng thái. Hiện tại, việc lặp \(1/2\) trên cả hai cạnh nhanh rời Mát dễ khiến người mới cộng các xác suất trên cạnh và nhận kết quả lớn hơn 1.
- Có thể dùng một điểm phân nhánh nhỏ sau hành động nhanh ở Mát và hành động chậm ở Nóng. Trước điểm phân nhánh là xác suất chọn hành động, sau điểm đó là các dấu hỏi về kết quả.
- Tô xám những phần thưởng của đồ thị đầy đủ và giải thích tác tử nhận biết thưởng qua các chuyển quan sát được.
- Thay câu giới thiệu giá trị đúng bằng “Giá trị tính từ mô hình thật ở Bài 04, chỉ dùng để đối chiếu”.
- Bỏ câu đầu bên phải vì tiêu đề và hình đã nói rõ xác suất bị che. Đặt \(\gamma=1/2\) thành một dòng gọn, tránh tình trạng phân số bị tách xuống dòng như trong ảnh.

**L05-1-07**

Câu hỏi đếm là một trong những hoạt động học tập tốt nhất của mạch này. Nên khai thác nó thêm bằng một lần bấm.

- Ban đầu giữ nguyên hai dải lượt.
- Sau khi sinh viên trả lời, tô viền bốn mũi tên xuất phát từ Mát.
- Trong bốn mũi tên ấy, tô nền vàng cho ba mũi tên đến Nóng. Mũi tên tự chuyển giữ nền trắng.
- Dùng đúng hai màu ấy cho bốn ô tương ứng ở L05-1-08.

Cách này giúp sinh viên nhìn thấy ngay vì sao mẫu số là bốn và tử số là ba. Nó cũng chuẩn bị cho việc phân biệt đếm chuyển với đếm lần ghé đầu ở mạch Monte Carlo.

### 2.8. Sửa nguồn và giảm tải trang ứng dụng

**L05-1-09 — Mạch dẫn dắt, Trực quan hóa, Ý đồ của mạch**

Đây là trang còn nhiều vấn đề nhất sau L05-1-08.

#### Nguồn AlphaGo chưa khớp

Nhận xét trước đánh giá trang này đã có nguồn tương ứng ở cuối bài. Đối chiếu kỹ hơn cho thấy nhận định đó chưa chính xác.

L05-1-09 ghi AlphaGo năm 2016, khoảng 30 triệu thế cờ và mỗi ván lấy một thế. Chi tiết này có trong bài báo [Silver và cộng sự, 2016, *Mastering the game of Go with deep neural networks and tree search*](https://papers.baulab.info/papers/Silver-2016.pdf#page=8).

Trong khi đó, L05-5-07 dẫn [Silver và cộng sự, 2017, *Mastering the game of Go without human knowledge*](https://www.nature.com/articles/nature24270), tức công trình AlphaGo Zero.

**Cần sửa nguồn ngay ở L05-1-09**, đồng thời bổ sung tài liệu năm 2016 vào danh mục khi biên tập toàn bài.

Nguồn TD-Gammon phù hợp với [Tesauro, 1995, *Temporal Difference Learning and TD-Gammon*](https://www.cnbc.cmu.edu/~plaut/IntroPDP/papers/Tesauro95ComACM.TDGammon.pdf).

#### Phân biệt đúng mức độ phù hợp của ba ứng dụng

- **AlphaGo.** Đây là ví dụ tốt nhất để minh họa học giá trị từ kết quả cuối ván. Bài báo năm 2016 còn giải thích việc lấy một thế từ mỗi ván nhằm tránh các mẫu quá tương quan. Tuy nhiên, đây không phải quy tắc Monte Carlo lần ghé đầu tiên. Chính sách cố định được dùng cho phần chơi tiếp từ thế đã lấy mẫu.
- **TD-Gammon.** Phù hợp để minh họa việc dùng dự báo kế tiếp. Chính sách thay đổi trong quá trình học, nên cần giữ phân biệt với bài toán đánh giá chính sách cố định.
- **Lunar Lander.** Phù hợp để nối với thực hành. Hình hiện tại chưa nói rõ đây là mô phỏng tàu đáp và dữ liệu của một bộ điều khiển cố định. Cụm “ô gộp, mất Markov” cần đổi thành “Gộp trạng thái có thể làm mất tính Markov”, trừ khi tài liệu thực hành đã chứng minh sự mất Markov cho cách gộp cụ thể.

Các số liệu \(2\,000\) lượt, \(546\,869\) chuyển và \(9\,216\) ô cần có đường dẫn tới tài liệu thực hành đã tạo dữ liệu. Tôi chưa thể kiểm chứng độc lập các số này từ nguồn được cung cấp.

#### Hình đề xuất

Giữ ba hàng ứng dụng nhưng rút còn ba cột, gồm ứng dụng, dữ liệu và thông tin dùng để học.

- **AlphaGo, cờ vây — Silver và cộng sự (2016).** Vẽ một ván có nhiều thế, chỉ một thế được khoanh. Mũi tên từ kết quả thắng/thua cuối ván quay lại thế đã chọn.
- **TD-Gammon, backgammon — Tesauro (1995).** Vẽ hai thế liên tiếp. Mũi tên từ dự báo thế kế tiếp quay về dự báo hiện tại.
- **Lunar Lander, mô phỏng tàu đáp — bài thực hành.** Vẽ một quỹ đạo đi qua các ô của bảng giá trị. Giữ số liệu nếu có liên kết tới nguồn thực hành.

Bỏ ký hiệu TD(λ) khỏi hình vì tham số \(\lambda\) chưa được dùng để giải thích điều gì ở đây. Có thể ghi “Học từ dự báo kế tiếp” mà vẫn mô tả đúng trực giác cần truyền đạt.

Thay hai đoạn văn dưới bảng bằng một câu:

> AlphaGo học từ kết quả cuối ván. TD-Gammon còn sử dụng dự báo ở thế cờ kế tiếp.

Nếu cần giữ đủ chi tiết của ba ứng dụng, có thể đổi tiêu đề thành **So sánh ba ứng dụng học giá trị** và thực sự tổ chức trang theo ba tiêu chí so sánh. Cách này phù hợp ngoại lệ mật độ của trang “So sánh …”, nhưng vẫn nên ưu tiên giảm chữ.

---

## 3. Kiểm trình tự NT-RL-14 theo mười bước

Tôi xác nhận bài có **một bài toán chính, năm mạch và 72 trang**, gồm \(10+21+17+16+8\). Bài đã chạm trần trang. Những đề xuất trên đều thực hiện được bằng chỉnh sửa hoặc thay cách hiện nội dung trong các trang đang có.

### 1. Bài toán — L05-1-05

**Đạt về nội dung.** Đã phát biểu giới hạn của Bài 04, nguồn dữ liệu và đại lượng phải ước lượng.

Điểm cần cải thiện thuộc **Mạch dẫn dắt** là chưa làm hiện rõ quan hệ giữa đánh giá chính sách lặp và bài toán mới.

### 2. Ví dụ — L05-1-06, L05-1-07

**Đạt tốt.** Dùng xe đua, chính sách chọn đều và \(\gamma=1/2\). Hai lượt đủ nhỏ để tự tính, có tự chuyển và ghé lại trạng thái. Những đặc điểm này được dùng tiếp trong cả Monte Carlo, TD và cập nhật theo lô.

### 3. Ứng dụng thực tế có nguồn — L05-1-09

**Đạt một phần.** Có ứng dụng cụ thể và có nguồn phù hợp cho TD-Gammon. Nguồn năm 2016 của AlphaGo cần sửa như đã phân tích.

**Điểm trừ Mạch dẫn dắt — L05-1-08, L05-1-09.** Một phương pháp dựng mô hình và giải hệ xuất hiện trước ứng dụng, trong khi vai trò của phương pháp này chỉ được giải thích ở cuối trang. Điều đó khiến sinh viên tạm thời tưởng đây là thuật toán chính của bài.

Đề xuất cho L05-1-08 giữ vai trò **phần kết của ví dụ xe đua**, sử dụng lại phép tính Bellman của Bài 04 với các số đếm. Phần khái quát hóa mô hình đếm thành toán tử thực nghiệm đã có vị trí thích hợp ở L05-4-08.

Cách này giữ được chuỗi câu hỏi đếm → kết quả đếm và tránh phải chèn thêm trang hoặc đảo vị trí câu hỏi.

### 4. Tính chất của bài toán — L05-2-01 đến L05-2-05

**Đạt.** Có tính chất về kỳ vọng lợi tức sau lần ghé thứ \(k\), ví dụ, trực giác Markov và ý tưởng chứng minh.

Mặt nối từ mạch 1 cần chuẩn bị rõ hơn cho việc chuyển từ xác suất chuyển sang lợi tức quan sát được. Đây là lý do tôi đề nghị sửa L05-1-04 và L05-1-08.

### 5. Ý tưởng thuật toán và một cập nhật tính tay — L05-2-06 đến L05-2-09

**Đạt.** Có trung bình lợi tức lần ghé đầu, một cập nhật từ \(7/4\) tới \(5/8\), quy tắc bước học tổng quát và phép suy ra trường hợp riêng \(\alpha_n=1/n\).

### 6. Thuật toán có listing và hàm con — L05-2-10

**Đạt.** Có thủ tục chính và hai thủ tục con có tên, tách việc tính lợi tức khỏi việc cập nhật trung bình.

### 7. Chạy tay hiện dần ngay sau listing — L05-2-11, L05-2-12

**Đạt.** Hai lượt đúng thứ tự, có các lần bấm riêng cho từng hàng, giữ bảng qua lượt và xử lý lần ghé lặp.

### 8. Cài đặt — L05-2-13

**Đạt.** Có các điểm cần lưu ý khi tính ngược, duyệt xuôi, xóa tập đã ghé và xử lý lượt bị cắt. Không có đoạn mã cài đặt trên trang.

### 9. Đánh giá — L05-2-14 đến L05-2-18

**Đạt về cấu trúc.** Có không chệch, giới hạn hội tụ, phương sai, ảnh hưởng của bước học hằng và chi phí. Đích của trung bình mẫu được xác định là \(v_\pi\).

### 10. Cải tiến và bài tập

**TD(0) — L05-3-01 đến L05-3-14.** Có đủ vòng rút gọn và phần đánh giá riêng.

- Giới hạn định lượng của Monte Carlo là không có lần cập nhật nào dưới chính sách khiến lượt không kết thúc.
- Có ý tưởng dùng dự báo kế tiếp, dòng thay đổi trong thuật toán và chạy tay trên cùng hai lượt.
- Có đánh giá riêng về độ chệch, phương sai và điều kiện hội tụ.

**Cập nhật theo lô — L05-4-01 đến L05-4-11.** Có đủ vòng rút gọn.

- Đảo thứ tự hai lượt làm giá trị Nóng lệch \(1{,}36\).
- Có ý tưởng giữ bảng cố định trong lượt quét, listing và kết quả chạy tay.
- Có phân tích hai nghiệm và điều kiện bước học.
- L05-4-09 dùng xe đua để cho thấy TD theo lô xa giá trị thật hơn Monte Carlo lần ghé đầu. L05-4-10 nêu trường hợp A–B cho thấy lợi ích theo chiều ngược lại dưới giả thiết phù hợp.

**Câu hỏi và bài tập.** Có câu hỏi nhanh tại L05-1-07, L05-2-19, L05-3-15 và L05-4-12. Hai mạch thuật toán đầu có trang bài tập tương ứng tại L05-2-20 và L05-3-16. Bài tập tổng hợp có lời giải nằm ở L05-4-13 đến L05-4-15, đúng cuối mạch nội dung cuối.

**Kết luận về trình tự.** Cấu trúc toàn bài đã đầy đủ. Điểm trừ của **Mạch dẫn dắt** ở phần được chấm tập trung vào L05-1-04 và L05-1-08. Giới hạn đầu tiên trên sơ đồ chưa dẫn đúng đến ý tưởng Monte Carlo, còn mô hình đếm đang mang dáng dấp một phương pháp chính xuất hiện sớm hơn vị trí cần thiết.

## 4. Kiểm yêu cầu chung và mật độ trình bày

### Khung hình thành khái niệm

**L05-1-05 đến L05-1-09 — Từ lý thuyết đến thuật toán**

Khái niệm dự đoán phi mô hình đã có phát biểu bài toán, ví dụ và liên hệ thực tế. Phần còn thiếu rõ nhất là phi ví dụ vi phạm đúng một thuộc tính.

Có thể hoàn thiện khung bằng các trang hiện có.

- Định nghĩa và đối chiếu với Bài 04 ở L05-1-05.
- Ví dụ chính sách chọn đều trên xe đua ở L05-1-06 và L05-1-07.
- Phi ví dụ về học trực tiếp bằng đường đi qua mô hình trung gian ở L05-1-08.
- Liên hệ thực tế ở L05-1-09.
- Tính chất toán học đầy đủ của lợi tức ở mạch Monte Carlo theo đúng NT-RL-14.

Đối với mô hình đếm, nếu vẫn giới thiệu như một khái niệm độc lập ở L05-1-08, có thể dùng một phi ví dụ rất ngắn khi hình đếm đã hiện. Chẳng hạn, thay tỉ lệ quan sát \(3/4\) bằng xác suất thật \(1/4\) trong đúng một hàng. Hệ đó không còn được dựng hoàn toàn từ các số đếm. Không cần giải thêm hệ thứ hai.

### Quan hệ tổng quát–riêng

**L05-1-02, L05-1-05, L05-1-08 — Liên kết ví dụ–toán**

Cần làm rõ hai quan hệ.

- Dự đoán phi mô hình vẫn thuộc bài toán đánh giá chính sách.
- Phương trình của mô hình đếm là phương trình Bellman trong đó kỳ vọng thật được thay bằng trung bình thực nghiệm theo trạng thái xuất phát.

Đây là hai câu giải thích có giá trị hơn việc bổ sung thêm một công thức trên mặt trang.

Quan hệ giữa bước học tổng quát và \(1/n\) đã được đặt đúng ở L05-2-07 và L05-2-08. Không cần đưa lên mạch mở đầu.

### Mật độ và khả năng đọc

**L05-1-06, L05-1-08, L05-1-09 — Trực quan hóa**

Ước đếm từ phần chữ và nhãn hình cho thấy ba trang này cần được kiểm lại kỹ bằng `deck_lint.py`.

- L05-1-06 có khoảng 34 đơn vị chữ ngoài hình. Hai chú giải dài trong hình có thể đẩy tổng vượt trần 40. Ảnh cũng cho thấy công thức \(\gamma=1/2\) bị ngắt dòng khó đọc.
- L05-1-08 có khoảng 33 đơn vị chữ ngoài hình. Các nhãn dài của hình khiến phần còn lại rất ít. Trang đồng thời có công thức tổng quát, hệ thay số, hai nhóm đếm, hai trục giá trị và kết luận.
- L05-1-09 đã có khoảng 34 đơn vị chữ chỉ tính hai câu dưới hình. Bảng ứng dụng chứa thêm nhiều nhãn dài. Khả năng vượt trần 40 là đáng kể.

Tôi chưa có kết quả chạy bộ kiểm tra chính thức, nên không xem các ước đếm này là số liệu lint đã xác nhận.

Về quy tắc một phần tử mới, L05-1-08 có nguy cơ cao nhất. Trang cùng lúc giới thiệu mô hình đếm, cách viết các đại lượng có dấu mũ và phép thay mô hình vào phương trình Bellman. Cách sửa tốt nhất là dùng màu và vị trí để nhận ra các đại lượng cũ trong phiên bản thực nghiệm, đồng thời để phần khái quát hóa đầy đủ cho L05-4-08.

### Văn phong, tên gọi và bố cục

- **L05-1-01.** Đạt yêu cầu bìa một dòng, không luận điểm.
- **L05-1-02.** Cần gọi tên \(T_\pi\). Giữ phạm vi nhắc lại, không định nghĩa lại các kết quả Bài 04.
- **L05-1-03.** Có đủ năm mục tiêu, mỗi mục một dòng. Nên sửa các đối tượng chưa rõ như đã đề xuất.
- **L05-1-04.** Năm mục nội dung thuộc ngoại lệ cho phép. Có thể bỏ chữ “mạch 1” đến “mạch 5” dưới hình vì danh sách bên dưới đã đánh số, nhường diện tích cho nội dung của các khối.
- **L05-1-06.** Nên thay cụm “Xe đua của Bài 02–04, nay xác suất chuyển bị che” bằng một câu đầy đủ hoặc bỏ vì trùng tiêu đề.
- **L05-1-09.** Cần sửa “mỗi ván một thế”, “ô gộp, mất Markov” và giải thích tên ứng dụng.
- **L05-1-10.** Đạt NT11. Có thể tinh chỉnh câu hỏi thành “Từ các lượt đó, tác tử ước lượng giá trị của từng trạng thái thế nào?” để khớp trực tiếp với bảng đầu ra L05-1-05. Không cần đưa câu trả lời lên trang.

Không phát hiện mã nội bộ dạng `L05-1-xx` được in trong nội dung. Mạch mở đầu không có trang tiêu đề mạch riêng, nên tôi không trừ điểm theo NT-RL-18 và không đề xuất thêm trang.

## 5. Thứ tự sửa đề nghị

Nếu thực hiện thêm một vòng chỉnh sửa, tôi sẽ ưu tiên theo thứ tự sau.

1. **L05-1-04, L05-1-08.** Sửa lý do chuyển sang Monte Carlo và phân biệt học trực tiếp với dựng mô hình từ dữ liệu.
2. **L05-1-05.** Vẽ hai đầu vào khác nhau dẫn tới cùng đại lượng cần ước lượng. Dùng Bài 04 làm đối chiếu.
3. **L05-1-08.** Cho hình đếm, hệ phương trình và nghiệm hiện đúng thứ tự. Giải thích nguồn xác suất thật và sai lệch phần thưởng.
4. **L05-1-09.** Sửa nguồn AlphaGo, bỏ ký hiệu chưa dùng, giảm chữ và vẽ sự khác biệt giữa kết quả cuối ván với dự báo kế tiếp.
5. **L05-1-02, L05-1-06.** Chỉnh phạm vi giả thiết, tên toán tử và cách thể hiện hai loại xác suất.
6. **L05-1-03, L05-1-07.** Làm rõ mục tiêu và bổ sung lần bấm tô các chuyển cần đếm.

Sau những sửa đổi này, sinh viên nên có thể tự kể được câu nối quan trọng nhất của mạch:

> Bài 04 tính kỳ vọng từ mô hình đã biết. Khi chỉ có các lượt quan sát, có thể dựng một mô hình gần đúng rồi giải hệ. Nhưng mỗi lượt cũng đã chứa lợi tức thực nhận. Monte Carlo khai thác trực tiếp thông tin ấy để ước lượng giá trị.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này buộc phải phá vỡ một luật cố định mới sửa được. Có một vấn đề về quy ước hiển thị cần tác giả xác nhận, tôi không tính vào điểm.

- **L05-1-01 đến L05-1-10.** Bộ đếm trang ở góc dưới bên phải do giao diện trình chiếu tạo ra có thuộc phạm vi quy định “không có huy hiệu số” hay được xem là thành phần điều hướng?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. L05-1-05 và L05-1-10 nêu rõ vấn đề và động cơ, nhưng vai trò của mô hình đếm trong dự đoán phi mô hình ở L05-1-08 vẫn cần suy đoán. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên đã tự kể và giải được mô hình đếm ở L05-1-08, nhưng chưa thấy vì sao giới hạn tại L05-1-04 dẫn đến Monte Carlo. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. L05-1-04 đặt sai lý do chuyển phương pháp, L05-1-08 đưa một cách giải vào trước ứng dụng và L05-1-09 chưa có nguồn AlphaGo tương ứng. |
| Trực quan hóa | 8 | Mốc 8. Đồ thị, hình đếm và trục giá trị mang được ý chính, nhưng L05-1-05 vẫn chỉ có chữ và L05-1-08 chưa cho thấy quá trình hình thành kết quả theo từng lần bấm. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Hai phương trình của L05-1-08 đã truy được về từng chuyển, còn xác suất thật ở L05-1-08 và nguồn giá trị đúng ở L05-1-06 chưa được giải thích trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. L05-1-08 đã có hệ đầy đủ và hình so sánh đúng, nhưng chưa giải thích ảnh hưởng đồng thời của sai lệch tần suất và thưởng trung bình lên nghiệm. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Có thể nhận ra Bellman trong mô hình đếm, nhưng L05-1-04 và L05-1-08 chưa làm rõ việc lấy trung bình lợi tức xuất phát từ tính chất kỳ vọng nào. |
