# Nhận xét của Claude CLI (thay Codex): mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `e6fddd7`; 16 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-08, L05-4-09, L05-4-10, L05-4-11, L05-4-12, L05-4-13, L05-4-14, L05-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-30-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Cập nhật theo lô" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/4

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
# Nhận xét bản chỉnh sửa: mạch 4 "Cập nhật theo lô" (Bài 05)

Tôi đã đọc 16 ảnh trong `trang/`, tệp `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tự tính lại bằng phân số mọi số trên mặt trang:
- TD trực tuyến theo hai thứ tự: 93/128 và −117/16; 91/128 và −381/64; lệch 1,36.
- Hai lượt quét với mục tiêu TD: các số −1/16, 9/16, 3/8, 61/16, −61/8, −183/16, 59/64, −487/128.
- Hai lượt quét với mục tiêu Monte Carlo: 5/4, −21/2, 5/32, −21/16, 15/16, −63/8, 35/128, −147/64.
- Ba nghiệm theo lô và các sai số của chúng; phép thế ra −9/64; hệ số c = 13/16.
- Đồ thị α = ½: 3,5; −6,25; −188,4 ở lượt quét 50. Tôi kiểm qua trị riêng trội ≈ −1,076 của ma trận lặp.
- Lời giải bài ba lượt: 13/12, −29/6, 11/6, −28/5, −13/43, −269/43, 0,33, 0,11, 1,71, 1,31.

**Không có lỗi số nào.**

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em chỉ có hai lượt xe đua. Chạy TD(0) trực tuyến trên cùng hai lượt, chỉ đổi thứ tự lượt, thì được hai bảng khác nhau: giá trị Nóng lệch 1,36 (L05-4-01). Kết quả phụ thuộc vào một lựa chọn không có trong dữ liệu. Phần này dựng cách quét lại một tập mẫu cố định, giữ bảng không đổi trong mỗi lượt quét, nên kết quả chỉ phụ thuộc dữ liệu. Sau đó phần này hỏi ba câu: quét mãi thì bảng dừng ở đâu (trung bình mẫu với mục tiêu Monte Carlo, nghiệm mô hình đếm với mục tiêu TD), đích nào gần v_π hơn, và bước học cỡ nào thì quét hội tụ.

Vòng này em kể lại được vì sao phải quét nhiều lần. Dòng "Trực quan." mới ở L05-4-03 cho thấy một lượt quét chỉ đi ½ quãng tới trung bình mục tiêu. Dòng "Nhắc lại:" ở L05-4-08 cho em biết −10/13 là mốc mô hình đếm của mạch mở đầu.

Còn hai chỗ chưa kể lại được:
- "Lượt quét" ở Bài 04 là một vòng qua mọi trạng thái (L05-1-05). Ở đây nó là một lần đọc hết tập mẫu, lại rất gần chữ "lượt" (một lượt xe chạy). **Nghĩa mới này không rút ra được từ trang chiếu L05-4-02**: em phải tự đoán từ câu định nghĩa.
- Vì sao bản theo lô phải đổi bước học từ ½ sang 1/8. **Không rút ra được từ trang chiếu L05-4-02**; phải tới L05-4-12 em mới thấy α = ½ làm bảng phân kỳ.

### 1.2. Các phương pháp

**TD(0) trực tuyến (L05-4-01, nhắc lại từ mạch 3)**
- Ý tưởng: sửa bảng ngay sau mỗi chuyển.
- Các bước: lấy thưởng cộng nửa giá trị ô kế tiếp làm mục tiêu, so với dự báo rồi sửa ngay. Chuyển sau đọc bảng vừa sửa.
- Giới hạn: thứ tự lượt làm đổi kết quả.
- Kể lại được.

**Cập nhật theo lô (L05-4-02 đến 04)**
- Ý tưởng: trong một lượt quét, mọi mẫu so mục tiêu với cùng một bảng. Hết lượt quét mới ghi bảng một lần.
- Các bước:
  1. Xóa các tổng.
  2. Với từng mẫu: tính mục tiêu bằng bảng đầu lượt quét, lấy mục tiêu trừ dự báo, cộng hiệu vào tổng của trạng thái bắt đầu.
  3. Hết tập mẫu: nhân mỗi tổng với bước học rồi cộng vào ô, mọi ô cùng lúc.
  4. Dừng khi thay đổi lớn nhất không vượt ngưỡng, hoặc khi đã quét đủ số lượt quét tối đa.
- Vì sao giải được vấn đề: mọi mẫu đọc cùng một bảng, nên đổi thứ tự chỉ đổi thứ tự các phép cộng.
- Khác TD(0) ở chỗ: thời điểm ghi bảng.
- Vì sao chọn α = 1/8: dòng Trực quan ở L05-4-03 cho thấy ⅛·4 = ½, tức cả lượt quét đi một bước ½ ở Mát. Đây là cải tiến của vòng này.
- Chỗ phải đoán:
  - L05-4-02: hàng trên (TD trực tuyến, α = ½) và hàng dưới (theo lô, α = 1/8) khác nhau ở **hai** thứ: thời điểm ghi và bước học. Phi ví dụ vì thế không cô lập đúng một thuộc tính.
  - L05-4-02: hình chỉ có một tổng 2 + 2 + 1 + 2. Câu "không phụ thuộc thứ tự" được khẳng định chứ chưa được cho thấy.
  - L05-4-02: câu cuối "mục tiêu đọc ô Nóng vừa sửa" nói về một ô mà hình không vẽ.
  - "Gia số" (hình L05-4-02, thủ tục CỘNG-GIA-SỐ) và "tổng sai lệch" (L05-4-02, 03, 07) là một hay hai thứ, em phải đoán.
  - L05-4-04: dòng "hoặc Y ← g" để em đoán cách chọn loại mục tiêu.

**Theo lô với mục tiêu TD (L05-4-05, 08)**
- Ý tưởng: mỗi chuyển góp một sai số TD, tính bằng bảng đầu lượt quét. Quét mãi thì bảng dừng ở nghiệm của mô hình đếm.
- Các bước:
  - Gom bảy chuyển theo trạng thái rời.
  - Lượt quét 1 đọc bảng 0, được tổng 7 ở Mát và −19 ở Nóng.
  - Lượt quét 2 đọc bảng (7/8; −19/8), nên mục tiêu đổi theo.
- Vì sao dừng ở mô hình đếm: tổng sai lệch ở Mát bằng 4 × [thưởng trung bình + ½ × (¼ dự báo Mát + ¾ dự báo Nóng) − dự báo Mát]. Tổng này bằng 0 đúng khi bảng thỏa phương trình của mô hình đếm.
- Chỗ phải đoán:
  - **Không rút ra được từ trang chiếu L05-4-08** bước đi từ bốn thẻ chuyển (ba thẻ "Mát sang Nóng, +2", một thẻ "Mát sang Mát, +1") tới dạng 4[…]. Số 4 là n(Mát), số chuyển rời Mát, nhưng trang không nói.
  - Tên "tương đương chắc chắn" ở tiêu đề không được giải thích (L05-4-08).
  - Hộp "bảng đầu lượt quét" ở L05-4-05 để trống. Hai số 61/16 và −61/8 ở cột Nóng không có dòng tính.

**Theo lô với mục tiêu Monte Carlo lần ghé đầu (L05-4-06, 07)**
- Ý tưởng: bốn lợi tức lần ghé đầu là mục tiêu đứng yên, và bảng bị kéo về trung bình của chúng.
- Các bước: tính lợi tức, giữ lần ghé đầu, so với dự báo đầu lượt quét, cộng dồn rồi ghi.
- Vì sao dừng ở trung bình mẫu: tổng sai lệch bằng số mẫu nhân hiệu (trung bình − dự báo). Với α = 1/8 và hai mẫu, mỗi lượt quét giữ lại 3/4 khoảng cách. Định nghĩa "nghiệm theo lô" mới thêm ở L05-4-07 nối điều này với L05-4-08.
- Khác mục tiêu TD ở chỗ: mục tiêu không đọc bảng.
- Kể lại được.

**So sánh với v_π (L05-4-09, 10)**
- Trên xe đua, Monte Carlo lần ghé đầu gần v_π nhất. Ở ví dụ A–B (γ = 1, quá trình Markov) thì ngược lại: TD dùng tám lần ghé B cho A.
- Chỗ phải đoán:
  - **Không rút ra được từ trang chiếu L05-4-09** vì sao tần suất 3/4 làm TD sai mà Monte Carlo, học từ chính các chuyển ấy, lại sai ít hơn.
  - Ở L05-4-06, TD (0,92) đang gần v_π hơn Monte Carlo (0,27). Ở L05-4-09 thứ tự lại đảo. Em không được báo trước, cũng không thấy hình nào cho sự đảo chiều.
  - Hai số −1,188 và −6,833 của Monte Carlo mọi lần ghé không có đường tính trên trang.

**Chọn bước học (L05-4-11, 12)**
- Ô mới trộn ô cũ (trọng số 1 − αn) với giá trị của mô hình đếm (trọng số αn). Phần ô cũ giữ sai lệch, phần qua T̂ co theo γ. Từ đó em tự dựng được hệ số 1 − αn(1 − γ). Đây là cải tiến rõ của vòng này.
- **Không rút ra được từ trang chiếu L05-4-11:**
  - Hai số ½ và 3/8 trong c là α·n(s) với α = 1/8, nhưng trang không ghi α.
  - "Khoảng cách tới V̂" đo bằng gì. Nếu em hiểu là khoảng cách của từng ô, như ở L05-4-07, thì mâu thuẫn với L05-4-05: ô Mát đi 0 → 0,875 → 0,922, tức **xa dần** nghiệm −0,77 (khoảng cách 0,77 → 1,64 → 1,69). Chỉ sai lệch lớn nhất trên các ô mới giảm: 6,46 → 4,09 → 2,66.
  - Vì sao TD cần αn ≤ 1 còn Monte Carlo chỉ cần αn < 2.
- L05-4-12: lời giải "αn(M) = 2 vượt điều kiện đủ" không phải là lý do phân kỳ. Vượt một điều kiện đủ không kéo theo phân kỳ, nên em không rút ra được cơ chế.

**Bài tập tổng hợp (L05-4-13 đến 15)**
- Em làm theo được.
- **Không rút ra được từ trang chiếu L05-4-14:**
  - Hai lợi tức mới của lượt 3 (2 ở Mát, −4 ở Nóng).
  - Các tổng sinh ra r̂: (7 + 2 + 2)/6 và (−19 + 1 − 10)/5.
- Câu (c) cần v_π, nhưng L05-4-13 không nhắc lại.

### 1.3. Các công thức chính

| Công thức (trang) | Kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| V_{k+1} = V_k + αΔ_k, Δ_k = Σ[Y_i − V_k] (L05-4-03) | Δ cộng các hiệu (mục tiêu của mẫu − dự báo đầu lượt quét) của cùng trạng thái; α là phần của tổng được ghi. Mát: 3·2 + 1 = 7; ⅛·7 = ½·0 + ½·7/4 = 7/8, tức đi nửa quãng tới 7/4. | Y_i của TD đổi theo k nhưng ký hiệu không cho thấy (nhỏ). |
| Dừng khi max α\|Δ\| ≤ η hoặc k = K (L05-4-04) | Dừng khi thay đổi lớn nhất nhỏ, hoặc khi hết số lượt quét. | Dừng vì k = K nghĩa là chưa hội tụ (L05-4-04). |
| 2 + ½(−19/8) − 7/8 = −1/16; 1 + ½·7/8 − 7/8 = 9/16 (L05-4-05) | Thưởng + γ × ô kế tiếp, trừ ô Mát, đều lấy ở bảng đầu lượt quét. | 61/16 và −61/8 ở cột Nóng; hộp bảng đầu lượt quét trống (L05-4-05). |
| V_{k+1} − ḡ = [1 − αn](V_k − ḡ) (L05-4-07) | Mỗi lượt quét nhân khoảng cách tới trung bình mẫu với 1 − αn = 3/4; khớp hình 0 → 5/32 → 5/8. | Không còn. |
| Δ(M) = 4[7/4 + ½(¼V(M) + ¾V(N)) − V(M)]; Δ(s) = n(s)[(T̂V)(s) − V(s)] (L05-4-08) | r̂ = 7/4, p̂ = (¼; ¾), γ = ½; tổng bằng 0 khi V = T̂V. | Dòng nối từ bốn thẻ tới 4[…]; nghĩa của n(s) với mục tiêu TD (L05-4-08). |
| 7/4 + ½(¼·5/8 + ¾·(−21/4)) = −9/64 ≠ 5/8 (L05-4-09) | Nghiệm Monte Carlo không thỏa phương trình của mô hình đếm. | Không còn. |
| V_{k+1} = [1 − αn]V_k + αn(T̂V_k); c = 13/16 (L05-4-11) | Ô mới trộn ô cũ với giá trị của mô hình đếm; V₁(M) = ½·0 + ½·7/4 = 7/8; c là hệ số của ô giảm chậm nhất. | α trong ½ và 3/8; chuẩn đo "khoảng cách"; vì sao cần αn ≤ 1 (L05-4-11). |
| Hệ ba lượt (L05-4-15) | 1/6 = ½·2/6 ứng với hai trong sáu chuyển rời Mát mà ở lại Mát. | Lợi tức 2 và −4 của lượt 3; các tổng sinh ra r̂ (L05-4-14). |

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Câu trực quan "bảng đi ⅛·4 = ½ quãng"; nối dài công thức ra ½·0 + ½·7/4 | L05-4-03 | **Đã làm, tốt** | Câu này giải thích cùng lúc vì sao phải quét lại và vì sao α = 1/8. Số 7/4 nằm trong công thức, tô màu mục tiêu; đọc được. |
| Thay số vào công thức trộn | L05-4-11 | **Đã làm, tốt** | Dòng V₁(M) = ½·0 + ½·7/4 = 7/8 khớp đúng số của L05-4-03. |
| Ý tưởng chứng minh cho c | L05-4-11 | **Đã làm, còn ngắn** | Câu "Phần ô cũ giữ sai lệch; phần qua T̂ co theo γ" đủ để dựng 1 − αn(1 − γ). Câu chưa nói vì sao cần αn ≤ 1 (trọng số không âm), và chưa nói sai lệch được đo bằng sai lệch lớn nhất. |
| Bảo đảm nêu chuẩn đo | L05-4-11 | **Làm một phần** | Đã có câu Bảo đảm, nhưng vẫn ghi "khoảng cách tới V̂" chung chung. Đọc theo từng ô thì trái với số ở L05-4-05 (mục 4.1). |
| Định nghĩa "nghiệm theo lô" | L05-4-07 | **Đã làm** | Câu đủ nghĩa; L05-4-08 dùng lại đúng chữ "tổng sai lệch bằng 0". |
| Nhắc lại mốc mô hình đếm | L05-4-08 | **Đã làm** | Khép được vòng của cả bài. Có thể thêm "sai 2,18 ở Mát" để nối với L05-2-01. |
| Ghi α trong c | L05-4-11 | **Chưa** | |
| Chi phí số lượt quét; bộ nhớ lưu 𝒟 | L05-4-04, 11 | **Chưa** | Giới hạn "lưu dữ liệu" ở L05-5-01 và 5-03 vẫn chưa có trang gốc. |
| Quan hệ tổng quát–riêng: αn(s) = 1 | L05-4-07, 11 | **Chưa** | |
| Giấu đồ thị tới lượt bấm lời giải; sửa lý do | L05-4-12 | **Chưa** | Đáp án vẫn hiện cùng câu hỏi. |
| Đồ thị quỹ đạo tới hai nghiệm; câu lý do TD sai hơn; nguồn hàng mọi lần ghé | L05-4-09, 06 | **Chưa** | Vẫn là đề xuất trực quan quan trọng nhất. |
| Dòng nối từ thẻ; nghĩa n(s); nhãn "Ký hiệu:"; tên "tương đương chắc chắn" | L05-4-08 | **Chưa** | |
| Phi ví dụ cùng α; hai tổng; định nghĩa lượt quét; thống nhất "gia số"/"tổng sai lệch"; liên hệ thực tế | L05-4-02, 04 | **Chưa** | |
| Tham số loại mục tiêu; chú thích αn ≤ 1 trong listing | L05-4-04 | **Chưa** | |
| Số trong hộp bảng đầu lượt quét; dòng tính cột Nóng | L05-4-05 | **Chưa** | |
| Mũi tên trừ dự báo; lần dịch chuyển thứ hai | L05-4-06, 07 | **Chưa** | |
| Câu có điều kiện ở A–B | L05-4-10 | **Chưa** | |
| Nhắc v_π; lợi tức lượt 3; câu kết có số | L05-4-13, 14, 15 | **Chưa** | |

Tóm lại, vòng này làm tốt phần chữ và công thức: L05-4-03, 07, 08 và 11. Đổi được nhiều nhất là L05-4-11, nay có dòng thay số và ý tưởng chứng minh. Các đề xuất về hình, về lượt bấm hiện dần và về dòng thay số còn thiếu (L05-4-02, 05, 09, 12, 14) hầu như chưa được làm.

---

## 3. Kiểm tra trình tự NT-RL-14

**Cả bài (mười bước).** Trình tự đúng, căn cứ vào `cac-mach-khac.md`.

| Bước | Trang |
|---|---|
| Bài toán, nêu giới hạn của Bài 04 ("mỗi lượt quét cần p ở mọi trạng thái") | L05-1-05 |
| Ví dụ: xe đua, π_đều, γ = ½; hai lượt; mốc mô hình đếm | L05-1-06, 07, 08 |
| Ứng dụng có nguồn | L05-1-09; nguồn ở L05-5-07 |
| Tính chất | L05-2-01 đến 05 |
| Ý tưởng kèm một cập nhật tính tay; α_n = 1/n là trường hợp riêng | L05-2-06, 07, 09, 08 |
| Listing | L05-2-10 |
| Chạy tay hiện dần | L05-2-11, 12 |
| Cài đặt | L05-2-13 |
| Đánh giá: hội tụ, phương sai, bước hằng, chi phí | L05-2-14 đến 18 |
| Cải tiến 1, TD(0): giới hạn có số (π₁, v = (7/2; 5/2)), ý tưởng, listing tô, chạy tay trên cùng lượt, đánh giá riêng | Mạch 3 |
| Cải tiến 2, theo lô | Mạch 4 |
| Câu hỏi và bài tập | L05-2-19, 20; L05-3-15, 16; L05-4-12 đến 15 |

**Vòng rút gọn của mạch 4:**
- Giới hạn bằng một con số: lệch 1,36 (L05-4-01).
- Ý tưởng kèm tính tay: Mát = 7/8 (L05-4-02, 03).
- Chỗ đổi được tô: L05-4-04.
- Chạy tay: L05-4-05, 06.
- Kết quả và đánh giá: L05-4-07 đến 11.
- "Câu hỏi:": L05-4-12.
- Bài tập tổng hợp có "Lời giải:", đặt ở cuối mạch nội dung cuối: L05-4-13 đến 15.

**Điểm trừ của tiêu chí "Mạch dẫn dắt":**
1. **L05-4-12, lỗi hiện dần.** Đồ thị (chính là đáp án c) hiện cùng câu hỏi, nên câu hỏi không còn kiểm tra gì.
2. **L05-4-07 → 08 → 09 → 10 → 11.** Điều kiện hội tụ của Monte Carlo nằm ngay ở L05-4-07, còn của TD đến sau phần so sánh và sau ví dụ A–B. Thứ tự L05-4-07 → 08 → 11 → 12 → 09 → 10 không thêm trang và không trái luật nào. Với thứ tự này, hội tụ TD đứng cạnh nghiệm TD, câu hỏi α = ½ đứng ngay sau trang hội tụ, còn phần so sánh dẫn thẳng vào câu (c) của bài tập tổng hợp.
3. **L05-4-06 → L05-4-09.** Câu "hai bảng còn đổi" không báo rằng thứ tự gần v_π sẽ đảo. Sinh viên đến L05-4-09 mà không được chuẩn bị cho sự đảo chiều.
4. **L05-4-02.** Phi ví dụ đổi cả bước học, nên chỗ chuyển từ "phụ thuộc thứ tự" sang "giữ bảng cố định" lẫn thêm một thay đổi không có lý do.

---

## 4. Những chỗ cần sửa trước hết

### 4.1. L05-4-11: nói rõ "sai lệch lớn nhất", ghi α, nối Bảo đảm với số (Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh)

Đây là chỗ dễ gây hiểu sai nhất còn lại. Ở L05-4-07, khoảng cách của **từng ô** tới ḡ giảm mỗi lượt quét. Sinh viên sẽ hiểu L05-4-11 theo cùng nghĩa. Thực tế, với mục tiêu TD thì:

| Lượt quét | Khoảng cách của ô Mát tới V̂(M) = −0,77 | Sai lệch lớn nhất trên các ô |
|---|---|---|
| 0 | 0,77 | 6,46 |
| 1 | 1,64 | 4,09 |
| 2 | 1,69 | 2,66 |

Như vậy chỉ sai lệch lớn nhất mới giảm, và giảm đúng như bảo đảm: 4,09 ≤ 13/16·6,46 ≈ 5,25.

Đề xuất (gần như hòa âm tiết; trang đang sát trần 50, cần chạy lại `deck_lint.py`):
- **Ý tưởng chứng minh.** "Khi αn(s) ≤ 1, ô mới là trung bình có trọng số: phần ô cũ giữ sai lệch, phần qua T̂ nhân sai lệch lớn nhất với γ." Câu này nói luôn vì sao TD cần αn ≤ 1, còn Monte Carlo (mục tiêu đứng yên) chỉ cần |1 − αn| < 1.
- **Bảo đảm:** "nếu αn(s) ≤ 1 và γ < 1, mỗi lượt quét nhân sai lệch lớn nhất trên các ô tới V̂ với tối đa c."
- **Công thức hiển thị thứ hai** ghi α và thêm dòng kiểm (vẫn là một khối):
  - c = max{1 − (⅛·4)·½, 1 − (⅛·3)·½} = 13/16;
  - max_s |V₁(s) − V̂(s)| = 4,09 ≤ 13/16·6,46.
- **Nếu còn chỗ, hoặc ở ghi chú bài giảng:** (13/16)²³ < 0,01. Tức 23 lượt quét, mỗi lượt O(|𝒟|), giảm sai lệch 100 lần. Đây là phần chi phí còn thiếu.

### 4.2. L05-4-12: giấu đáp án và sửa lý do (Mạch dẫn dắt; Cân bằng trực giác–chứng minh)

- Cho đồ thị vào cùng lượt bấm với "Lời giải:". Không tốn âm tiết.
- Sửa lời giải để nêu cơ chế thay cho "vượt điều kiện đủ":
  > Lời giải: c. αn(M) = 2 nên hệ số ô cũ 1 − αn(M) = −1: mỗi lượt quét lật sai lệch của Mát qua nghiệm, phần qua T̂ cộng thêm nên biên độ tăng.
- Câu này dùng đúng công thức trộn của L05-4-11. Có thể nối thêm sợi có sẵn: 3,5 = 2·7/4 đúng là con số "bước học 2 đưa Mát từ 0 tới 7/2" ở L05-2-08.
- Đồ thị nên dùng một thang chung cho lượt quét 0–6: 0; 3,50; −6,25; 5,28; −7,30; 6,27; −8,34. Số −188,4 ở lượt quét 50 chỉ cần là chú thích. Khi đó hộp "thang riêng" và trục gãy, vốn khó đọc, không còn cần.

### 4.3. L05-4-06 và 09: vẽ sự đảo chiều, nêu lý do (Trực quan hóa; Ý đồ của mạch)

**Hình.** Cột phải của L05-4-06 đang chỉ có một câu. Thay câu đó bằng một đồ thị nhỏ "giá trị Mát theo lượt quét":
- Trục ngang: lượt quét 0–6, khoảng gãy, rồi "∞". Trục đứng: từ −1 đến 1,6.
- Đường TD (α = 1/8): 0; 0,875; 0,922; 0,680; 0,377; 0,100; −0,127, rồi tới nhãn đích −0,77.
- Đường Monte Carlo: 0; 0,156; 0,273; 0,361; 0,425; 0,473; 0,510, rồi tới nhãn đích 0,63.
- Đường ngang nét đứt ở v_π = 1,41. Vạch dọc ở lượt quét 2 ghi "đã chạy tay".
- Hiện dần: hai lượt quét đầu (TD đang gần v_π hơn), rồi phần kéo dài tới hai đích (thứ tự đảo).

Đồ thị này đặt câu hỏi cho L05-4-07 và 08 ("hai đích là gì") và chuẩn bị cho L05-4-09. Nếu muốn giữ L05-4-06 gọn thì đặt hình ở L05-4-09; trang "So sánh …" được trần 80.

**Câu lý do ở L05-4-09.** Thay câu hiện có bằng:
> Ở đây Monte Carlo lần ghé đầu gần v_π nhất: TD tin tần suất đếm, Mát sang Nóng 3/4 (thật 1/4), Nóng vào Quá nhiệt 2/3 (thật 1/2), nên đánh giá thấp cả hai trạng thái; Monte Carlo chỉ lấy trung bình lợi tức đã xảy ra.

Câu này khớp với câu kết L05-4-15 và với L05-5-01 ("TD tin tần suất đếm").

**Hàng "Monte Carlo mọi lần ghé".** Hàng này không có đường tính trên trang và không phục vụ câu hỏi của mạch. Đề xuất bỏ hàng để lấy chỗ cho câu lý do và câu liên hệ thực tế (mục 4.5). Nếu giữ, ghi nguồn: "trung bình 4 lợi tức Mát, 3 lợi tức Nóng, bảng mọi lần ghé ở mạch Monte Carlo".

### 4.4. L05-4-08: dòng nối từ thẻ, giải thích tên (Hiểu trực quan thuật toán; Liên kết ví dụ–toán)

- Thêm dòng đầu vào khối aligned. Khối vẫn là một công thức hiển thị:
  > Δ(M) = 3[2 + ½V(N) − V(M)] + [1 + ½V(M) − V(M)] = 4[7/4 + ½(¼V(M) + ¾V(N)) − V(M)]

  Dòng này cho thấy 4 = 3 + 1 = n(Mát) là số chuyển rời Mát, ¾ và ¼ là tần suất, 7/4 là thưởng trung bình. Bước then chốt của mạch như thế không còn chỉ có công thức.
- Gộp chú thích dưới cùng thành một câu đủ nghĩa có nhãn:
  > Ký hiệu: T̂ là T_π khi coi (p̂, r̂) như mô hình thật; vì vậy nghiệm này gọi là tương đương chắc chắn.

  Câu này giải thích tên ở tiêu đề mà không thêm phần tử mới.
- Hình phụ "Giá trị hai trạng thái" trùng bảng ở L05-4-09, nhưng nhãn của nó ngắn nên gần như không tốn âm tiết. Giữ được nếu `deck_lint.py` cho qua.

### 4.5. L05-4-02: phi ví dụ chỉ khác một thuộc tính; một tên; liên hệ thực tế (Hiểu trực quan thuật toán; Mạch dẫn dắt)

- **Nền của hình:** TD(0) trực tuyến với **cùng α = 1/8**, thay cho bản chép lại L05-4-01. Hai thứ tự cho Nóng −2,24 và −2,07, lệch 0,17 (tôi đã tính lại). Hàng theo lô giữ nguyên. Khi đó phi ví dụ chỉ khác ở thời điểm ghi, và sinh viên thấy rằng bước nhỏ không chữa được phụ thuộc thứ tự.
- **Hàng theo lô vẽ hai tổng:** 2 + 2 + 1 + 2 = 7 (lượt 1 rồi lượt 2) và 1 + 2 + 2 + 2 = 7 (lượt 2 rồi lượt 1).
- **Câu cuối:** "TD(0) trực tuyến cùng α = 1/8 không theo lô: mục tiêu đọc ô vừa sửa."
- **Định nghĩa:** "Cập nhật theo lô (batch updating): mỗi lượt quét, tức một lần đọc hết tập mẫu, so mọi mẫu với cùng bảng, rồi ghi tổng sai lệch." Thống nhất tên **tổng sai lệch** ở hình và đổi thủ tục thành CỘNG-SAI-LỆCH (L05-4-04).
- **Liên hệ thực tế** đang thiếu trong khung khái niệm. Đặt ở L05-4-09 (trần 80), nối với ứng dụng đã dạy ở L05-1-09:
  > Nhận xét. Mạng giá trị AlphaGo ở mạch mở đầu cũng học trên một tập cố định 30 triệu thế cờ với mục tiêu Monte Carlo.

### 4.6. L05-4-04 và 05: listing gắn với tính chất; hộp bảng có số (Từ lý thuyết đến thuật toán; Liên kết ví dụ–toán)

**L05-4-04.**
- Thêm tham số `loại` vào chữ ký CẬP-NHẬT-THEO-LÔ. Trong thủ tục con:
  - "nếu loại = TD: Y ← r + γ·V(s′)";
  - "ngược lại: Y ← g".

  Cột phải vẫn dưới 14 dòng.
- Thêm chú thích "▷ TD: cần αn(s) ≤ 1" cạnh α. Như vậy bước học gắn với L05-4-11.
- Đổi câu "Thuật toán." thành "Lưu cả 𝒟; mỗi lượt quét đọc mỗi mẫu một lần, tốn O(|𝒟|), rồi ghi bảng." Câu này tạo trang gốc cho giới hạn "lưu dữ liệu" ở Tổng kết.

**L05-4-05.**
- Hộp "bảng đầu lượt quét" ghi (0; 0) ở lượt bấm 1 và (7/8; −19/8) ở lượt bấm 2.
- Thêm vào khối aligned hai dòng 1 + ½·7/8 + 19/8 = 61/16 và −10 + 19/8 = −61/8. Hai dòng này có thể thay hai dòng Mát, vì cột Mát đã có số tay ở L05-4-03 cho lượt quét 1.

---

## 5. Góp ý theo trang

- **L05-4-00.** Đạt: bốn cụm, mỗi cụm là kiến thức thu được sau mạch.
- **L05-4-01.** Đạt. Nửa dưới trang còn trống. Có thể nối với L05-3-14 ("mỗi chuyển dùng một lần, Nóng còn sai 2,37") để nêu cả hai động cơ: dùng lại dữ liệu ít ỏi và bỏ phụ thuộc thứ tự.
- **L05-4-03.** Tốt hơn hẳn. Có thể viết dòng Trực quan thành "bảng đi αn(M) = ⅛·4 = ½ quãng", để n(s) xuất hiện ngay từ đây, với nghĩa chung "số mẫu tại s".
- **L05-4-06.** Thay nhãn "trừ dự báo" bằng hai mũi tên từ ô Mát của hộp tới hai thẻ lợi tức Mát. Hai mũi tên này giải thích chữ "2·" trong 5/4 − 2·5/32.
- **L05-4-07.** Thêm lần dịch chuyển thứ hai 5/32 → 35/128 lên trục số (lại còn 3/4). Nêu quan hệ tổng quát–riêng ngay trong Mệnh đề: "αn(s) = 1: một lượt quét tới ngay ḡ(s), đúng bước 1/n của mạch Monte Carlo."
- **L05-4-10.** Viết câu thứ hai thành câu có điều kiện, nối về xe đua:
  > Nếu quá trình Markov, TD dùng tám lần ghé B cho A, Monte Carlo chỉ một; ở xe đua, tần suất đếm lệch nên lợi thế này mất.
- **L05-4-13.** Thêm "Nhắc lại: v_π = (24/17; −84/17)". Câu (c) cần số này.
- **L05-4-14.**
  - Thêm "Nhắc lại: lượt 3 có (G₀, G₁, G₂, G₃) = (2; 0; −4; −10), lấy từ bài tập Monte Carlo." Đặt trong công thức hiển thị thứ hai; trang vẫn ≤ 2 công thức hiển thị.
  - Cột r̂ ghi phần tăng được tô như các cột khác: (7 + 4)/6 và (−19 − 9)/5.
- **L05-4-15.** Câu kết ghi số: "Mát sang Nóng 4/6 (thật 1/4), Nóng vào Quá nhiệt 3/5 (thật 1/2), nên TD đánh giá thấp cả hai trạng thái." Tiêu đề bảng đổi thành "Sai số tuyệt đối với v_π".

---

## 6. Ranh giới, giả thiết, khung khái niệm

- **Ranh giới với Bài 02–04.** Đạt. Mạch chỉ nhắc lại T_π và mô hình đếm. Còn một cơ hội chưa dùng: với α(s) = 1/n(s), mỗi lượt quét TD là V ← T̂V, tức đánh giá chính sách lặp (chỉ nhắc lại) trên mô hình đếm. Nên có một dòng ở L05-4-08 hoặc L05-4-11; nếu không đủ chỗ thì đặt ở ghi chú bài giảng.
- **"TD tốt hơn MC".** Không có câu nào khẳng định vô điều kiện:
  - L05-4-09 có chữ "Ở đây";
  - L05-4-10 ghi γ = 1 và Markov;
  - xe đua là trường hợp TD xa v_π hơn, A–B là trường hợp ngược lại, đúng như ghi chú.

  Còn hai chỗ yếu: câu thứ hai của L05-4-10 và câu kết L05-4-06.
- **Giả thiết.** Đều có trên trang: lượt kết thúc cho Monte Carlo (L05-4-04), trạng thái có mẫu (L05-4-08), Markov (L05-4-10), điều kiện bước học và γ < 1 (L05-4-07, 11).
- **Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế:**
  - Cập nhật theo lô: phi ví dụ khác ví dụ ở hai thuộc tính; chưa có liên hệ thực tế (mục 4.5).
  - Nghiệm theo lô: nay đã có định nghĩa (L05-4-07), ví dụ (5/8; −21/4) và (−10/13; −84/13), phi ví dụ (−9/64 ≠ 5/8), tính chất (hội tụ). Chưa có liên hệ thực tế.
  - Tương đương chắc chắn: tên chưa được giải thích (mục 4.4).
- **Quan hệ tổng quát–riêng.** Chưa nêu trên trang: αn(s) = 1 là bước 1/n với mục tiêu Monte Carlo, và là đánh giá chính sách lặp trên mô hình đếm với mục tiêu TD.
- **Ngoài phạm vi chấm.**
  - L05-1-09 mô tả mạng giá trị AlphaGo với 30 triệu thế cờ. Đó là bài AlphaGo năm 2016 (Nature 529), trong khi L05-5-07 dẫn AlphaGo Zero (Nature 550, 2017).
  - "Mệnh đề 05.4" và "Mệnh đề 05.17" ở mạch 2 và 3 có thể bị xem là huy hiệu số.

---

## Câu hỏi cho tác giả

1. **L05-4-13 đến 15 và L05-5-06.** Mạch 4 không có trang "Bài tập: …" lấy từ tệp bài tập, và L05-5-06 ghi "dùng bài trong ghi chú" cho mạch 4. Bài tập tổng hợp có lời giải có được tính thay cho trang bài tập của mạch cuối không? Deck đang ở trần, nên muốn thêm trang thì phải gộp, ví dụ L05-4-10 vào L05-4-09. Điểm này chưa tính vào điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: L05-4-01, 03 và 08 nay cho thấy vấn đề, lý do quét lại và đích đến; còn nghĩa mới của "lượt quét" và lý do đổi α ở L05-4-02 phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | 8: kể được các bước, lý do không phụ thuộc thứ tự và nhận xét "một lượt quét đi αn quãng"; nhưng bước gom thẻ thành phương trình mô hình đếm (L05-4-08) chỉ có công thức, và listing còn chữ "hoặc". |
| Mạch dẫn dắt | 7,5 | 7: vòng rút gọn đúng thứ tự; nhưng L05-4-12 vẫn lộ đáp án, hội tụ TD đến sau phần so sánh, và sự đảo chiều 0,92/0,27 → 0,63/−0,77 đến đột ngột. |
| Trực quan hóa | 8 | 8: hình ở L05-4-02, 05, 06, 07, 08 mang ý chính; quá trình quét tới hai nghiệm và sự đảo thứ tự gần v_π (L05-4-06, 09) vẫn chỉ có bảng và chữ. |
| Liên kết ví dụ–toán | 8 | 8: công thức trộn ở L05-4-11 nay có dòng thay số; còn α trong c, chuẩn đo của Bảo đảm (ô Mát xa dần V̂), n(s) ở L05-4-08, cột Nóng ở L05-4-05 và lợi tức lượt 3 ở L05-4-14 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: c nay có ý tưởng chứng minh và dòng thay số; còn lời giải L05-4-12 lấy "vượt điều kiện đủ" làm lý do, và kết luận "Monte Carlo gần v_π hơn" ở L05-4-09 thiếu lý do đủ. |
| Từ lý thuyết đến thuật toán | 8 | 8: tính chất "giữ bảng cố định" sinh ra đúng các dòng được tô; nhưng việc chọn loại mục tiêu vẫn là chữ "hoặc", còn ràng buộc αn(s) ≤ 1 và việc lưu 𝒟 chưa gắn vào listing. |
