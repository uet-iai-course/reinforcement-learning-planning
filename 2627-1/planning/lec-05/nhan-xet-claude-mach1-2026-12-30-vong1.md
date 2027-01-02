# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 05", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `3e20451` cộng thay đổi chưa commit; 10 trang (L05-1-01, L05-1-02, L05-1-03, L05-1-04, L05-1-05, L05-1-06, L05-1-07, L05-1-08, L05-1-09, L05-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 05" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/1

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
# Báo cáo góp ý: Bài 05 · Mạch 1 (Mở đầu: dự đoán phi mô hình)

Phạm vi: 10 trang, từ L05-1-01 đến L05-1-10. Tôi đọc từng ảnh trong `trang/`, đối chiếu công thức với `mach.md`, và dùng `cac-mach-khac.md` để biết vai trò của mạch này trong cả bài.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 04, mỗi lần quét của đánh giá chính sách cần biết hàm động lực $p$ ở mọi trạng thái. Trên thực tế, tác tử thường chỉ có các lượt chơi, như ván tự chơi của AlphaGo hay TD-Gammon. Vì vậy phần này đặt bài toán: chỉ từ hữu hạn lượt sinh theo một chính sách $\pi$ cố định, dựng bảng $V\approx v_\pi$. Mạch đi từ giới hạn của Bài 04 (L05-1-05), qua xe đua bị che xác suất chuyển (L05-1-06) và hai lượt quan sát được (L05-1-07), tới một mốc so sánh là mô hình đếm, sai 2,18 ở Mát (L05-1-08). Sau đó là ứng dụng (L05-1-09) và câu hỏi trung tâm (L05-1-10).

Chỗ tôi không kể lại được:
- Dấu "≈" ở L05-1-05 có nghĩa gì: gần đến mức nào thì coi là giải xong, khi số lượt tăng thì sao? **Không rút ra được từ trang chiếu (L05-1-05).**
- Mô hình đếm ở L05-1-08 cũng chỉ dùng lượt. Nó có phải là một lời giải của bài toán "phi mô hình" không? Nếu thêm nhiều lượt thì nó có tự hết sai không? Nếu có, vì sao cần thuật toán khác? **Không rút ra được từ trang chiếu (L05-1-08, L05-1-10).**

### 2. Các phương pháp xuất hiện

**a) Đánh giá chính sách của Bài 04 (nhắc lại, L05-1-02 và L05-1-05).**
- Ý tưởng: lặp phương trình Bellman, lấy kỳ vọng theo $p$.
- Trang chỉ nói nó "cần $p$ ở mọi trạng thái". Tôi kể được vì sao nó không dùng được ở đây. Tên "đánh giá chính sách lặp" không có trên trang. Trang dùng "lượt quét" (sweep) ngay cạnh "lượt sinh theo $\pi$" (episode), nên tôi dễ lẫn hai chữ "lượt".

**b) Mô hình đếm (L05-1-08).**
- Ý tưởng: coi tần suất quan sát được là xác suất thật, rồi giải phương trình Bellman.
- Các bước bằng lời:
  1. Gom mọi chuyển theo trạng thái rời đi (bốn chuyển rời Mát, ba chuyển rời Nóng).
  2. Đếm tỉ lệ sang từng trạng thái kế và lấy trung bình phần thưởng.
  3. Viết phương trình Bellman với các số đếm đó.
  4. Giải ra một bảng giá trị.
- Vì sao giải được bài toán: chỉ cần các lượt, không cần $p$.
- Khác Bài 04 ở chỗ thay $p$ bằng $\hat p$.
- **Không rút ra được từ trang chiếu (L05-1-08):**
  - Trang chỉ có phương trình của Mát, không có phương trình của Nóng. Vì vậy tôi không tự giải ra $-\tfrac{10}{13}$ được.
  - "Xác suất thật 1/4" và "1/2" không có đường tính. L05-1-06 vừa che mọi xác suất chuyển.
  - Trang không cho biết cách này có giới hạn gì ngoài "hai lượt cho tần suất quá cao".

**c) Monte Carlo lần ghé đầu, TD(0), cập nhật theo lô (chỉ có tên trên L05-1-03 và L05-1-04).**
- Từ sơ đồ neo tôi kể được:
  - Monte Carlo lấy trung bình lợi tức.
  - TD(0) cập nhật sau mỗi chuyển, vì Monte Carlo phải "chờ hết lượt".
  - Cập nhật theo lô quét lại dữ liệu, vì TD(0) "phụ thuộc thứ tự lượt".
- **Không rút ra được từ trang chiếu (L05-1-04):** vì sao giới hạn "tần suất có thể sai" lại dẫn sang Monte Carlo. Lợi tức Monte Carlo lấy từ đúng hai lượt đó, cũng chứa ba chuyển Mát sang Nóng.
- Các chữ "lần ghé" (L05-1-03) và "chuyển" (L05-1-04) chưa được giải thích ở lần dùng đầu.

### 3. Các công thức chính

- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$ (L05-1-02).**
  - Giá trị là lợi tức trung bình khi xuất phát từ $s$.
  - Lợi tức tại $t$ bằng phần thưởng ngay sau bước $t$ cộng với $\gamma$ lần lợi tức từ bước sau. Tại bước cuối, lợi tức bằng 0.
  - Kể lại được từ trang.
- **$v_\pi(s)=\mathbb E_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]=(T_\pi v_\pi)(s)$ (L05-1-02).**
  - Kể được vế trái: giá trị bằng phần thưởng một bước cộng giá trị kế, có chiết khấu.
  - **Không rút ra được từ trang chiếu (L05-1-02):**
    - $p$ nằm ở đâu trong công thức. Dòng dẫn nói "Bellman cần $p$", nhưng công thức chỉ ghi $\mathbb E_\pi$.
    - $T_\pi$ là gì. Trang không gọi tên nó.
- **$\hat V=\hat r+\gamma\hat p\hat V$ (L05-1-08).**
  - $\hat r$ là thưởng trung bình đếm được ở mỗi trạng thái.
  - $\hat p$ là tần suất sang trạng thái kế.
  - $\hat V$ là nghiệm khi coi các số đếm là thật.
  - Dòng thay số của Mát cho thấy $\hat p\hat V$ là trung bình có trọng số của giá trị kế: $\tfrac14\hat V(\mathrm M)+\tfrac34\hat V(\mathrm N)$.
  - **Không rút ra được từ trang chiếu (L05-1-08):** phương trình của Nóng ($\hat V(\mathrm N)=-\tfrac{19}{3}+\tfrac12\cdot\tfrac13\hat V(\mathrm M)$) và bước giải hệ.
- **$(v_\pi(\mathrm M);v_\pi(\mathrm N))=(\tfrac{24}{17};-\tfrac{84}{17})$ (L05-1-06).**
  - Đây là giá trị đúng, "chỉ để so sánh".
  - Trang không nói nó tính bằng cách nào, với $p$ nào. Tôi phải nhớ lại Bài 04.

---

## Phân tích theo trang và đề xuất

**Ngân sách trang:** 10 + 21 + 17 + 16 + 8 = 72 trang, đúng trần. Mọi đề xuất dưới đây sửa trong trang, không thêm trang.

### L05-1-01: Bìa
Đạt. Bìa một dòng ("Dự đoán phi mô hình", 6 âm tiết) và không có câu luận điểm.

### L05-1-02: Tiên quyết và quy ước
- **Cụm cụt** (yêu cầu chung, tiêu chí Liên kết ví dụ–toán). "Bellman cần $p$" và "lợi tức tính từ lượt" là cụm cụt. Công thức chỉ có $\mathbb E_\pi$, nên sinh viên không thấy $p$ nằm ở đâu.
  - Đề xuất: "Nhắc lại: lợi tức tính ngược từ cuối lượt (episode); phương trình Bellman lấy kỳ vọng theo $\pi$ và $p$."
- **$T_\pi$ chưa có tên** (tên phải được giải thích ở lần dùng đầu). Mạch 3 dùng lại $T_\pi$ ở L05-3-11 và L05-3-13.
  - Đề xuất: trong dòng Ký hiệu, thay "$V=0$ khi kết thúc" bằng "$T_\pi$: toán tử Bellman của $\pi$ (Bài 04)". Ý "$V=0$ khi kết thúc" đã có trên hình L05-1-06 (ô Quá nhiệt ghi "V = 0"). Số ký hiệu nội dòng vẫn là 4.
- **Giả thiết lệch với ghi chú** (ranh giới với Bài 02–04).
  - Thiếu "lượt kết thúc". Định lý L05-2-14 cần giả thiết này.
  - "Thấy đủ trạng thái" không được gọi là "Markov". Trong khi đó L05-1-09 viết "mất Markov" và L05-5-04 viết "khi trạng thái Markov", nên sinh viên không nối được hai chỗ đó về một giả thiết.
  - $\gamma\in[0,1)$ mâu thuẫn với ví dụ A–B (L05-4-10) và bài tập L05-3-16, cả hai dùng $\gamma=1$.
  - Đề xuất: "Giả thiết: MDP hữu hạn, trạng thái Markov, thưởng bị chặn, $\gamma\in[0,1)$; Monte Carlo cần thêm lượt kết thúc." Bỏ "động lực không đổi" vì định nghĩa MDP đã bao hàm. Phần $\gamma=1$: xem mục Câu hỏi cho tác giả.

### L05-1-03: Mục tiêu học tập
Có 5 dòng, đúng quy định. Một số cụm còn thiếu bối cảnh:
- Mục 1: "lần ghé" chưa được giải thích. Đề xuất: "…lợi tức sau lần ghé (visit) một trạng thái có kỳ vọng $v_\pi$".
- Mục 4: so sánh giữa những gì? Đề xuất: "So sánh độ chệch, phương sai và điều kiện hội tụ của Monte Carlo và TD(0)."
- Mục 5: "hai nghiệm" là nghiệm nào? Đề xuất: "…hai nghiệm (trung bình mẫu, mô hình đếm) khi quét lại dữ liệu cố định."

### L05-1-04: Nội dung (sơ đồ neo)
- Sơ đồ đúng chuỗi bài toán → thuật toán chính → cải tiến, và giới hạn được vẽ bằng nét đứt. Điểm tốt.
- **Nhãn giới hạn đầu tiên đặt sai chỗ** (Từ lý thuyết đến thuật toán; Mạch dẫn dắt). Nhãn "tần suất có thể sai" nằm dưới khối "bài toán".
  - Đây là giới hạn của mô hình đếm, không phải của bài toán.
  - Monte Carlo cũng không sửa được nó: lợi tức trên hai lượt cũng phản ánh tần suất ¾. Ước lượng Monte Carlo $\tfrac58$ cũng thấp hơn $\tfrac{24}{17}$, cùng chiều với mô hình đếm.
  - Ví dụ A–B (L05-4-10) còn cho thấy trường hợp mô hình đếm tốt hơn.
  - Đề xuất: đổi nhãn thành "không có $p$ để quét". Đây là giới hạn của Bài 04, và chính nó sinh ra bài này. Sửa cùng nhãn đó ở L05-5-01 cho nhất quán.

### L05-1-05: Bài toán dự đoán phi mô hình
- **Cấu trúc bài toán chỉ viết bằng chữ** (Trực quan hóa).
- **Khái niệm mới chưa đi đủ khung** định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ. Trang thiếu phi ví dụ và thiếu tiêu chí đầu ra: "≈" là thế nào?
- **Hai nghĩa của chữ "lượt" trên cùng một trang** gây nhầm: "lượt quét" và "lượt sinh theo $\pi$".
- Đề xuất hình (trang có hình, nhắm 20–30 âm tiết). Hai khung đặt cạnh nhau:
  - **Khung trái, nền xám, tiêu đề "Bài 04: đánh giá chính sách lặp".** Hai đầu vào là $\pi$ và $p$ (bảng xác suất chuyển). Mũi tên "quét mọi trạng thái" dẫn tới $v_\pi$. Góc khung có nhãn "phi ví dụ: đọc $p$". Khung này vi phạm đúng một thuộc tính: "không có $p$".
  - **Khung phải, tiêu đề "Dự đoán phi mô hình".** Đầu vào là $\pi$ và hai dải lượt (M→N→M→N→Q và M→M→N→Q). Ô $p$ bị gạch chéo. Mũi tên vào hộp "?", rồi ra bảng $V$ hai ô Mát, Nóng.
  - Ngoặc chung dưới hai khung ghi "cùng đầu ra $v_\pi$, khác đầu vào". Ngoặc này nêu rõ quan hệ: bài toán mới vẫn là đánh giá chính sách, chỉ đổi đầu vào.
- Đề xuất chữ:
  - "Đánh giá chính sách lặp của Bài 04 đọc $p$ ở mọi trạng thái."
  - "Đầu vào: hữu hạn lượt sinh theo $\pi$ cố định; không có $p$."
  - "Đầu ra: bảng $V$ tiến tới $v_\pi$ khi số lượt tăng."

### L05-1-06: Ví dụ: xe đua khi hàm động lực bị che
- Đồ thị rõ: có xác suất chọn ½, dấu "?" thay xác suất chuyển, có nút kết thúc. Điểm tốt.
- **Phần thưởng hiện trên mọi cạnh, chỉ xác suất chuyển bị che.** Sinh viên dễ hiểu "phi mô hình" là "chỉ thiếu xác suất chuyển". Thực ra $p(s',r\mid s,a)$ gồm cả phần thưởng, và L05-1-08 phải ước lượng $\hat r$ từ dữ liệu.
  - Đề xuất: tô xám các số phần thưởng và thêm vào chú giải "+1: phần thưởng, chỉ biết khi quan sát trong lượt".
- **Con số không có đường tính.** Đề xuất: "Giá trị đúng (đánh giá lặp với $p$ thật), chỉ để so sánh: …"
- Số âm tiết ước tính khoảng 40–45, sát hoặc vượt trần 40 (do nhãn hình "nhãn: hành động · ? · phần thưởng" và "?: xác suất chuyển bị che").
  - Đề xuất: thay câu "Xe đua của Bài 02–04, nay xác suất chuyển bị che" bằng "Xe đua của Bài 02–04." Tiêu đề và chú giải đã nói ý "bị che".

### L05-1-07: Ví dụ: hai lượt quan sát được
- Đạt: có bảng lượt, cột $T$ và "Câu hỏi:" nhanh.
- Đề xuất (Trực quan hóa):
  - Vẽ hai lượt thành dải ô trạng thái, giống hình ở L05-2-01, để mạch sau dùng lại cùng hình.
  - Thêm một lượt bấm tô vàng bốn chuyển rời Mát, trong đó ba chuyển sang Nóng tô đậm hơn. Sinh viên tự đếm được trước khi sang L05-1-08.

### L05-1-08: Mốc so sánh: đếm tần suất rồi giải hệ
Đây là trang cần sửa trước hết.
- **Vai trò của trang không có trên mặt trang** (Mạch dẫn dắt, Ý đồ của mạch). Tiêu đề nói "Mốc so sánh", nhưng không nói so sánh với gì. L05-1-10 cũng không nhắc lại mốc này.
  - Đề xuất câu: "Mô hình đếm chỉ dùng lượt; các thuật toán của bài được so với mốc này trên cùng hai lượt."
- **Thiếu phương trình của Nóng**, nên nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$ không có đường tính (Liên kết ví dụ–toán).
  - Đề xuất: giữ khối hiển thị thứ hai nhưng đổi nội dung thành hai dòng:
    - $\hat V(\mathrm M)=\tfrac74+\tfrac12[\tfrac14\hat V(\mathrm M)+\tfrac34\hat V(\mathrm N)]$
    - $\hat V(\mathrm N)=-\tfrac{19}3+\tfrac12\cdot\tfrac13\hat V(\mathrm M)$
  - Bỏ dòng $|\hat V(\mathrm M)-v_\pi(\mathrm M)|\approx2{,}18$ khỏi công thức. Thay bằng một ngoặc trên trục số của hình, nối chấm $-\tfrac{10}{13}$ với vòng $\tfrac{24}{17}$, ghi "sai 2,18".
- **"Xác suất thật 1/4" và "1/2" không có đường tính**, trong khi L05-1-06 vừa che xác suất.
  - Đề xuất: dưới nhãn ghi "= ½ (chọn nhanh) · ½ (nhanh sang Nóng), chỉ để so sánh".
  - Đặt hai con số tần suất và xác suất thật cạnh nhau như hiện tại, và gắn nhãn cho cặp này là phi ví dụ: dùng xác suất thật là cách của Bài 04, không còn là mô hình đếm.
- **Kết luận chỉ kể một nguồn sai** (Cân bằng trực giác–chứng minh).
  - Thưởng trung bình đếm được cũng lệch: ở Mát $\tfrac74$, thật là $\tfrac32$; ở Nóng $-\tfrac{19}3$, thật là $-\tfrac92$. Gốc của cả hai lệch là hai lượt chọn "nhanh" nhiều hơn ½ (3/4 lần ở Mát, 2/3 lần ở Nóng).
  - Đề xuất: ghi giá trị thật cạnh $\hat r$ trên hình. Viết lại câu kết: "Hai lượt chọn nhanh quá nửa số lần, nên tần suất và thưởng trung bình lệch; khi số lượt tăng, chúng tiến về giá trị thật."
  - Câu này thêm tính chất "nhất quán khi nhiều lượt". Nó cũng tránh cho sinh viên kết luận ngầm rằng phi mô hình luôn tốt hơn mô hình đếm. Kết luận ngầm đó sẽ bị chính L05-4-10 bác bỏ.
- **Mật độ.** Trang có hình hai khung, hai công thức hiển thị, ba câu, và số âm tiết ước tính khoảng 40, đúng trần.
  - Đề xuất: bỏ "Lời giải: bốn chuyển, ba đến Nóng." (hình đã cho thấy bốn ô, ba ô vàng) để lấy chỗ cho câu vai trò.
  - Chia hình thành lượt bấm: chuyển rời Mát → chuyển rời Nóng → trục giá trị.

### L05-1-09: Ứng dụng: học giá trị từ dữ liệu tương tác
- Có ba ứng dụng kèm năm, khớp với trang Tài liệu tham khảo. Đạt yêu cầu "có nguồn".
- **Tên chưa được giải thích** (yêu cầu chung).
  - "TD(λ)": chưa giải thích. Nếu TD(λ) là nội dung của bài sau thì quy ước còn cấm nêu tên. Đề xuất bỏ "(λ)", chỉ giữ "mục tiêu TD".
  - "Lunar Lander", "AlphaGo", "TD-Gammon": chưa nói là trò gì. Đề xuất: "AlphaGo (cờ vây; Silver và cộng sự, 2016)", "TD-Gammon (backgammon; Tesauro, 1995)", "Lunar Lander (mô phỏng tàu đáp, bài thực hành)".
- **Cụm cụt tô màu** không có giải thích: "mỗi ván một thế" và "ô gộp, mất Markov".
- **Hai câu dưới bảng lặp lại bảng.** Số âm tiết ước tính khoảng 55–60, vượt trần 40 (nhãn ô bảng dài hơn 5 âm tiết, cộng với hai câu).
- Đề xuất thay hai câu bằng:
  - "Cả ba học giá trị chỉ từ lượt, không dùng hàm động lực."
  - "Lunar Lander gộp trạng thái liên tục thành ô, nên giả thiết Markov không còn đúng."
- Đổi ô AlphaGo thành "mỗi ván lấy một thế để mẫu độc lập". Ô này còn là tiền đề cho lý do "mỗi lượt một mẫu" ở L05-2-06.

### L05-1-10: Vấn đề trung tâm
Đạt theo NT11: chỉ có hộp "Câu hỏi:".

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước, một bài toán)

| Bước | Yêu cầu | Trang | Nhận xét |
|---|---|---|---|
| 1 | Bài toán (kèm giới hạn của Bài 04) | L05-1-05 | Đạt; thiếu phi ví dụ và tiêu chí "≈" |
| 2 | Ví dụ chung, $\gamma=\tfrac12$, $\pi_{\mathrm{deu}}$ | L05-1-06, L05-1-07 | Đạt |
| — | (chèn thêm) Mốc so sánh: mô hình đếm | L05-1-08 | **Lệch:** một phương pháp giải được đưa ra trước bước tính chất, chưa nêu vai trò; giới hạn "tần suất có thể sai" không dẫn tới bước sau |
| 3 | Ứng dụng có nguồn | L05-1-09 | Đạt về thứ tự; về mạch thì chen giữa mốc so sánh và câu hỏi trung tâm, làm đứt sợi "mốc → câu hỏi" |
| 4 | Tính chất | L05-2-01 đến L05-2-05 | Đạt (Mệnh đề lần ghé thứ $k$, kèm ý tưởng chứng minh) |
| 5 | Ý tưởng + một cập nhật tính tay | L05-2-06 đến L05-2-09 | Đạt; $\alpha_n=1/n$ được nêu là trường hợp riêng (L05-2-08) |
| 6 | Listing có hàm con | L05-2-10 | Đạt |
| 7 | Chạy tay hiện dần, ngay sau listing | L05-2-11, L05-2-12 | Đạt |
| 8 | Cài đặt (không mã) | L05-2-13 | Đạt |
| 9 | Đánh giá: hội tụ, phương sai, chi phí | L05-2-14 đến L05-2-18; câu hỏi L05-2-19; bài tập L05-2-20 | Đạt |
| 10a | Cải tiến TD(0): giới hạn có số → ý tưởng → dòng đổi → chạy tay → chệch/phương sai/hội tụ | L05-3-01 (0 cập nhật dưới $\pi_1$), L05-3-02, L05-3-07 (dòng tô), L05-3-08/09 (cùng hai lượt), L05-3-11/12/13 | Đạt, đầy hơn vòng rút gọn (có thêm Cài đặt, khái niệm bootstrap) |
| 10b | Cải tiến cập nhật theo lô | L05-4-01 (lệch 1,36), L05-4-02/03/04, L05-4-05/06, L05-4-09 (TD theo lô xa $v_\pi$ hơn MC), L05-4-10 (A–B ngược lại), L05-4-11 | Đạt; điều kiện "ở đây" và trường hợp ngược được nêu rõ |
| — | Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | L05-4-13 đến L05-4-15 | Đạt |

Chỉ chỗ lệch trong Mạch 1 được tính vào điểm "Mạch dẫn dắt": L05-1-08 không nói vai trò, và L05-1-04 có nhãn giới hạn đầu tiên đặt sai. Câu mở L05-2-01 ("Mô hình đếm sai 2,18 ở Mát; mỗi lượt cho sẵn lợi tức…") kế thừa cùng lập luận yếu. Nên sửa cùng lúc, nhưng phần đó không chấm ở đây.

## Kiểm yêu cầu chung và ranh giới với Bài 02–04

- Bìa không có câu luận điểm: đạt.
- Trang tiêu đề mạch: Mạch 1 không có trang này, vì khung mở đầu không đòi. Xem mục Câu hỏi cho tác giả.
- Khung khái niệm:
  - "Dự đoán phi mô hình" thiếu phi ví dụ và tính chất (L05-1-05).
  - "Mô hình đếm" thiếu phi ví dụ và tính chất (L05-1-08).
  - Đã có đề xuất sửa trong trang cho cả hai.
- Quan hệ tổng quát–riêng: chưa nói bài toán mới cùng đầu ra với đánh giá chính sách, chỉ khác đầu vào (L05-1-05). Chưa nói mô hình đếm là phương trình Bellman với $\hat p$ thay $p$ (L05-1-08).
- Cụm cụt: "Bellman cần $p$" (L05-1-02); "mỗi ván một thế", "ô gộp, mất Markov" (L05-1-09).
- Không thấy mã nội bộ trên mặt trang. Tên chưa giải thích ở lần đầu: $T_\pi$, "lần ghé", TD(λ), Lunar Lander.
- Ranh giới với Bài 02–04:
  - $v_\pi$, phương trình Bellman và $T_\pi$ chỉ được nhắc lại, không định nghĩa lại: đạt.
  - Thiếu tên "đánh giá chính sách lặp".
  - Giả thiết thiếu "lượt kết thúc" và chữ "Markov".
  - Không có khẳng định "TD tốt hơn MC". Riêng nhãn "tần suất có thể sai → Monte Carlo" gợi một so sánh không điều kiện giữa mô hình đếm và Monte Carlo.

## Thứ tự ưu tiên sửa

1. L05-1-08: thêm phương trình Nóng, đường tính của "xác suất thật", câu vai trò "mốc", và tính chất "nhiều lượt thì tần suất đúng".
2. L05-1-04: đổi nhãn "tần suất có thể sai" thành "không có $p$ để quét" (sửa kèm ở L05-5-01).
3. L05-1-05: thêm hình hai khung (Bài 04 làm phi ví dụ, bài toán mới) và tiêu chí đầu ra "tiến tới $v_\pi$ khi số lượt tăng".
4. L05-1-02: thêm tên $T_\pi$, chữ "Markov", "lượt kết thúc"; viết đủ "phương trình Bellman lấy kỳ vọng theo $\pi$ và $p$".
5. L05-1-09: cắt chữ cho dưới trần, giải thích tên, nối "mất Markov" với giả thiết, bỏ "(λ)".
6. L05-1-06, L05-1-03, L05-1-07: tinh chỉnh như đã nêu.

---

## Câu hỏi cho tác giả

1. Yêu cầu "dòng khóa của trang tiêu đề mạch" không áp được cho Mạch 1, vì mạch này không có trang tiêu đề. Thêm trang L05-1-00 sẽ vượt trần 72 trang. Tác giả có muốn đổi một trang khác lấy trang này không, hay giữ nguyên khung mở đầu?
2. Đầy đủ khung khái niệm cho "mô hình đếm" (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ) cần thêm một trang, nhưng deck đã ở trần 72. Tác giả có coi mô hình đếm là "mốc" được miễn đủ khung không? Ở trên tôi chỉ đề xuất phần sửa được trong trang.
3. "Phi mô hình" là thuộc tính của bài toán (không được cho $p$) hay của phương pháp (không dựng $\hat p$)? L05-4-08 đồng nhất nghiệm TD theo lô với mô hình đếm. Cần chốt một nghĩa để L05-1-05 và L05-1-08 viết thống nhất.
4. Giả thiết $\gamma\in[0,1)$ ở L05-1-02 trái với $\gamma=1$ ở L05-3-16 và L05-4-10. Tác giả muốn nới giả thiết thành "$\gamma=1$ khi mọi lượt kết thúc", hay đổi hai ví dụ đó?
5. Bộ đếm trang ở góc dưới phải (ví dụ "1 . 4") do reveal.js tự sinh. Nó có tính là "huy hiệu số" không? Tôi không trừ điểm vì nó.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: từ L05-1-05, L05-1-09 và L05-1-10, sinh viên thấy vì sao cần bài toán, nhưng nghĩa của "≈" và vai trò của mô hình đếm (L05-1-08) phải đoán. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: các bước của mô hình đếm kể được, nhưng bước giải thiếu phương trình Nóng; ba thuật toán chỉ có tên kèm một cụm, và lý do "tần suất sai → Monte Carlo" (L05-1-04) không rút ra được. |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: trang mốc L05-1-08 chưa nêu vai trò và không nối được với L05-1-10; nhãn giới hạn đầu tiên ở L05-1-04 dẫn sai sang Monte Carlo; L05-1-09 chen giữa sợi mốc → câu hỏi. |
| Trực quan hóa | 8 | Mốc 8: đồ thị L05-1-06, hình đếm và trục giá trị L05-1-08, sơ đồ neo L05-1-04 mang ý chính; cấu trúc bài toán ở L05-1-05 vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: có dòng thay số cho Mát, nhưng thiếu phương trình Nóng, "xác suất thật 1/4" không có đường tính, và $T_\pi$ ở L05-1-02 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: sai số 2,18 có trực giác "tần suất ¾ quá cao", nhưng bỏ sót độ lệch của thưởng trung bình và tính chất "nhiều lượt thì tần suất đúng"; giá trị $\tfrac{24}{17}$ không có nguồn tính. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: hai giới hạn sau của sơ đồ neo dẫn đúng sang cải tiến, nhưng giới hạn đầu ("tần suất có thể sai") không phải tính chất của bài toán và không sinh ra Monte Carlo. |
