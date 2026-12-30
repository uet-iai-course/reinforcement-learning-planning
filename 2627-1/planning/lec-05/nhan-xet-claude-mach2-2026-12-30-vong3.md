# Nhận xét của Claude CLI (thay Codex): mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `122b273`; 21 trang (L05-2-00, L05-2-01, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-06, L05-2-07, L05-2-09, L05-2-08, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-16, L05-2-15, L05-2-17, L05-2-18, L05-2-19, L05-2-20).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach2-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
Ảnh đính kèm là 21 trang của phần này, đúng thứ tự trình chiếu (L05-2-00, L05-2-01, L05-2-02, L05-2-03, L05-2-04, L05-2-05, L05-2-06, L05-2-07, L05-2-09, L05-2-08, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-16, L05-2-15, L05-2-17, L05-2-18, L05-2-19, L05-2-20), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên" (bản sau chỉnh sửa)

**Căn cứ:** 21 ảnh trong `trang/`, đọc theo thứ tự trình chiếu (09 đứng trước 08, 16 đứng trước 15). Công thức đọc chính xác từ `mach.md`. Kiến thức đã học lấy từ `cac-mach-khac.md`; đề xuất lần trước lấy từ `nhan-xet-truoc.md`. Tôi không truy cập trang web và không đọc ghi chú diễn giả.

Tôi đã tính lại các số chính trên trang và thấy đúng: $v_\pi=(24/17;-84/17)$; các lợi tức $7/4,-1/2,-3,-10$; các kết quả $5/8$, $-21/4$, $3/16$, $-41/8$ và $18/17$; độ dài lượt trung bình 8 từ Mát, với $\Pr(T=2)=\Pr(T=3)=1/8$; phương sai giới hạn $\alpha\sigma^2/(2-\alpha)$, tại $\alpha=\tfrac12$ bằng $\sigma^2/3\approx1{,}29$.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Bài 04 đánh giá chính sách bằng kỳ vọng theo hàm động lực $p$. Ở đây $p$ bị che, em chỉ có hai lượt xe chạy, và mô hình đếm dựng từ hai lượt đó sai tới 2,18 ở Mát (L05-2-01). Phần này dùng thẳng định nghĩa "giá trị là kỳ vọng của lợi tức": lấy lợi tức sau lần ghé đầu tiên ở mỗi lượt rồi tính trung bình. Mạch chứng minh mẫu đó có kỳ vọng đúng, viết phép trung bình thành quy tắc cập nhật, chạy tay ra $(5/8;-21/4)$ (sai 0,79, tốt hơn 2,18). Cuối mạch đo cái giá phải trả: cần khoảng 389 lượt để độ lệch chuẩn ≤ 0,1, và mỗi cập nhật phải chờ hết lượt (L05-2-18).

### 1.2. Các phương pháp

**Mô hình đếm (mốc so sánh, đã học ở mạch 1).**
- Ý tưởng: đếm chuyển để ước lượng $p$, rồi giải hệ Bellman.
- Ở mạch này nó chỉ xuất hiện như một con số, sai 2,18 ở Mát (L05-2-01, L05-2-12).

**Monte Carlo lần ghé đầu tiên.**
- *Ý tưởng:* mỗi lượt có ghé trạng thái $s$ góp đúng một mẫu, là lợi tức từ lần ghé đầu; giá trị ước lượng là trung bình các mẫu.
- *Từng bước:*
  1. Lập bảng giá trị và bảng đếm, ban đầu đều bằng 0.
  2. Cho xe chạy theo chính sách tới khi lượt kết thúc.
  3. Đi ngược từ cuối lượt: lợi tức ở mỗi bước bằng phần thưởng vừa nhận cộng một nửa lợi tức của bước sau.
  4. Đi xuôi với một tập "đã ghé" rỗng. Gặp một trạng thái lần đầu thì đưa nó vào tập, tăng số đếm, rồi kéo giá trị về phía lợi tức một phần bằng 1 chia số đếm. Gặp lại thì bỏ qua.
  5. Sang lượt mới thì xóa tập đã ghé nhưng giữ hai bảng.
- *Vì sao giải được bài toán:* tới Mát rồi thì phần còn lại của lượt có cùng phân phối, dù trước đó xe đi đường nào (hình L05-2-04). Vì vậy mỗi mẫu có kỳ vọng $v_\pi$. Các lượt độc lập nên trung bình hội tụ, và không cần $p$ (L05-2-06).
- *Khác mô hình đếm:* không dựng xác suất chuyển, không giải hệ.
- **Không rút ra được từ trang chiếu:**
  - L05-2-10, L05-2-13: "lượt bị cắt" là gì, cắt theo giới hạn nào. Nếu bỏ các lượt đó mà ước lượng "nghiêng về lượt ngắn", em không hiểu vì sao trang ngay sau (L05-2-14) vẫn khẳng định không chệch.
  - L05-2-04: vì sao phải chứng minh riêng cho "lần ghé thứ $k$" khi L05-2-01 đã cho kỳ vọng tại bước cố định. Hình có nhãn "quá khứ khác nhau", nhưng không câu nào nói thời điểm ghé là ngẫu nhiên và chỉ được chọn dựa trên lịch sử.

**Monte Carlo mọi lần ghé (L05-2-03, L05-2-16).**
- Ý tưởng: lấy lợi tức ở mọi lần ghé, nên một lượt có thể góp nhiều mẫu.
- Các bước giống trên nhưng không cần tập đã ghé.
- Khác lần ghé đầu: các mẫu trong cùng lượt có chung phần thưởng về sau nên không độc lập. Phương pháp vẫn hội tụ nếu số lần ghé có kỳ vọng hữu hạn.
- **Không rút ra được từ trang chiếu (L05-2-16):** ước lượng là tỉ số của hai tổng nào, giả thiết "kỳ vọng hữu hạn" được dùng ở đâu, và trên xe đua nó cho số bao nhiêu.

**Bước học hằng (L05-2-07, L05-2-08, L05-2-17).**
- Ý tưởng: luôn đi một phần cố định $\alpha$ của sai lệch.
- Mẫu mới nhất luôn giữ phần trọng số lớn nhất. Ảnh hưởng của giá trị khởi tạo giảm theo cấp số nhân, nên ước lượng dao động mãi.
- **Không rút ra được từ trang chiếu:**
  - L05-2-17: công thức phương sai giới hạn $\alpha\sigma^2/(2-\alpha)$ từ đâu ra.
  - L05-2-07 so với L05-2-08: cùng "$\alpha=\tfrac12$" mà trang trước ra $5/8$, trang sau ra $3/16$.

### 1.3. Các công thức chính

- **L05-2-01:** $G_t=R_{t+1}+\gamma G_{t+1}$ (trong hình) và $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$.
  - $R_{t+1}$ là phần thưởng vừa nhận. $\gamma G_{t+1}$ là phần còn lại của lượt, đã nhân một nửa.
  - Tính ngược từ $G_4=0$ được $-10,-3,-1/2,7/4$.
  - $v_\pi(s)$ là trung bình lý thuyết của $G_t$ khi xe ở $s$.
  - Kể lại được đầy đủ.
- **L05-2-03:** $7/4=2+\tfrac12\cdot1+\tfrac14G_2$. Lợi tức từ $t=0$ chứa lợi tức từ $t=2$, nên hai mẫu của Mát trong lượt 1 phụ thuộc nhau. Kể lại được.
- **L05-2-04, mệnh đề:**
  - $N_e(s)$ là số lần ghé trong lượt; chữ $e$ không được giải thích.
  - Vế trái đòi lần ghé thứ $k$ có thể xảy ra.
  - Điều kiện trong kỳ vọng giới hạn phép lấy trung bình vào các lượt có lần ghé đó.
  - Kết luận: lợi tức sau lần ghé ấy vẫn có trung bình $v_\pi(s)$.
  - Kể lại được, nhưng không có dòng thay số.
- **L05-2-05, chứng minh:**
  - Hàm chỉ báo giữ lại các lượt mà lần ghé thứ $k$ rơi đúng vào bước $t$.
  - Biến cố đó chỉ dựa vào lịch sử, nên tính Markov cho kỳ vọng $v_\pi(s)$.
  - Cộng theo $t$ rồi chia cho xác suất.
  - Em theo được từng dòng. Nhưng em không biết điều gì sẽ hỏng nếu biến cố phụ thuộc tương lai: trang không có phi ví dụ, và L05-2-05 không có hình.
- **L05-2-07:** $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$.
  - Có (1) giá trị cũ, (2) bước học, (3) mục tiêu, (4) sai lệch.
  - Thay số: $-1/2-7/4=-9/4$, đi nửa đường thì được $5/8$. Trục số rất rõ.
- **L05-2-09:** $Y=G_t$, lợi tức tới hết lượt. Phi ví dụ $R_1=2$ có kỳ vọng $3/2\ne24/17$. Kể lại được.
- **L05-2-08:**
  - $V_n=V_{n-1}+\tfrac1n[g_n-V_{n-1}]$: trung bình mẫu là trường hợp riêng của quy tắc chung với $\alpha_n=1/n$.
  - Phi ví dụ bước học bằng 2 vượt quá mục tiêu.
  - Kể lại được, trừ chỗ hai số "$\alpha=\tfrac12$" vênh nhau đã nêu ở 1.2.
- **L05-2-14:** (1) $\mathbb E[V_n]=v_\pi$ là không chệch; (2) hội tụ hầu chắc chắn.
  - Trang chỉ cho lý do của (2), qua "luật mạnh số lớn", một tên chưa được giải thích.
  - Lý do của (1), tức mỗi mẫu có kỳ vọng đúng theo mệnh đề L05-2-04, em phải tự nối.
- **L05-2-15:** $\operatorname{Var}(V_n)=\sigma^2/n$.
  - $\sigma^2$ là độ phân tán của một mẫu, vế trái là độ phân tán của trung bình.
  - Thay số được $3{,}882$, rồi $n\ge389$.
  - **Không rút ra được:** vì sao chia đúng cho $n$, và phân số $9688/1649$ tính ra sao.
- **L05-2-17:** $V_n=(1-\alpha)^nV_0+\sum_i\alpha(1-\alpha)^{n-i}g_i$.
  - Khởi tạo còn trọng số $(1-\alpha)^n$; mẫu $i$ bị nhân thêm $(1-\alpha)$ sau mỗi mẫu mới.
  - Thay số: $\tfrac14\cdot0+\tfrac14\cdot\tfrac74+\tfrac12\cdot(-\tfrac12)=\tfrac3{16}$.
  - **Không rút ra được:** $\alpha\sigma^2/(2-\alpha)$ và con số 1,29.
- **L05-2-18:**
  - $O(T)$ thời gian mỗi lượt; bộ nhớ $O(|\mathcal S|)$ cho hai bảng và $O(T)$ cho lượt đang giữ.
  - Phép nhân $389\cdot8$ kể lại được.
  - **Không rút ra được:** số 8 và biểu đồ độ dài lượt tính từ mô hình thật. Trang không ghi "chỉ để đánh giá" như L05-2-15.
- **L05-2-19:** $\mathbb E[V_2]=(1-\tfrac14)\tfrac{24}{17}$, vì khởi tạo 0 còn giữ một phần tư trọng số. Kể lại được.
  - **Không rút ra được:** vì sao "tương quan" lại làm phương án c chệch, và $n$ đếm lượt hay đếm mẫu. Mục 5.1 cho thấy lời giải này sai theo chính cách dùng $n$ của mạch.

---

## 2. Đối chiếu đề xuất lần trước

| Đề xuất (nhận xét trước) | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Đổi thứ tự L05-2-09 → L05-2-08 | 07–10 | **Đã làm, tốt** | Bây giờ đi theo trình tự quy tắc chung → mục tiêu $Y=G_t$ → trường hợp riêng $\alpha_n=1/n$ → listing. Câu đầu L05-2-08 ("mục tiêu Monte Carlo $g_n(s)$") nối được với trang trước. |
| Đổi thứ tự L05-2-16 → L05-2-15 | 14–17 | **Đã làm, tốt** | Hai kết quả hội tụ đứng liền nhau, rồi tới hai trang phương sai. |
| Nối $Y$ với $G_t$ ở L05-2-09 | 09 | **Làm một phần** | Có "$Y=G_t$". Chưa có nhãn "Định nghĩa.", chưa có liên hệ AlphaGo. |
| Sửa lời giải phương án c | 19 | **Chưa làm** | Câu chữ giữ nguyên. Đây là lỗi nặng nhất (mục 5.1). |
| Lượt bị cắt: định nghĩa, tách khỏi bảo đảm | 10, 13, 14 | **Chưa làm** | Vẫn còn mâu thuẫn giữa 13 và 14. |
| Hình tỉ số hai tổng cho mọi lần ghé | 16 | **Chưa làm** | Hình vẫn vẽ "phần chung", trùng ý với L05-2-03. |
| Thời điểm ghé ngẫu nhiên, hình lịch sử và tương lai | 04, 05 | **Chưa làm** | Cây xác suất vẫn chưa được chú là mô hình thật. |
| Hai dãy bước học ($1,\tfrac12$ và $\tfrac12,\tfrac12$) | 07, 08 | **Chưa làm** | Nhãn vẫn là "α = ½" ở cả hai trang. |
| Cột tập đã ghé trong bảng chạy tay | 11, 12 | **Chưa làm** | |
| Điểm bất động ở trang hội tụ | 14 | **Chưa làm** | |
| Đồ thị độ lệch chuẩn theo $n$; dòng $n(1/n)^2\sigma^2$ | 15 | **Chưa làm** | |
| "Với $\alpha=\tfrac12$…", tổng bình phương trọng số | 17 | **Chưa làm** | |
| Nối phần đuôi $T>20$ với việc cắt lượt; ghi "trung bình" | 18 | **Chưa làm** | |
| "Thêm một mẫu có thể làm sai số tăng" | 06 | **Chưa làm** | Tinh chỉnh. |
| "Trên hai lượt này" | 12 | **Chưa làm** | |
| Chữ: $t_k$ là "thời điểm", tiêu đề xuống dòng, "Ký hiệu:", "Với bước học bằng 2", câu ở 13 | 03, 04, 08, 13 | **Chưa làm** | |

**Kết luận đối chiếu:** vòng này làm đúng và gọn hai lần hoán đổi trang, thêm $Y=G_t$. Mọi đề xuất ưu tiên rất cao của lần trước (lời giải ở 19, lượt bị cắt, hình ở 16, thời điểm ghé ở 04–05) đều còn nguyên.

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang | Đánh giá |
|---|---|---|
| 1. Bài toán | L05-1-05, L05-1-10 | Đạt: nêu đúng giới hạn của Bài 04 ("mỗi lượt quét cần $p$ ở mọi trạng thái"); đầu vào và đầu ra rõ. |
| 2. Ví dụ | L05-1-06 đến L05-1-08 | Đạt: xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, hai lượt, mô hình đếm làm mốc. |
| 3. Ứng dụng có nguồn | L05-1-09 | Đạt ở mạch 1. Mạch 2 không nhắc lại lần nào (xem mục 4, khung khái niệm). |
| 4. Tính chất | L05-2-01 đến L05-2-05 | Đủ thành phần. **Điểm trừ Mạch dẫn dắt (01→04):** thiếu lý do chuyển từ bước cố định sang lần ghé thứ $k$. |
| 5. Ý tưởng và một cập nhật tính tay | L05-2-06, 07, 09, 08 | Đạt: có $5/8$ tính tay trước listing; quan hệ tổng quát–riêng nói rõ ở tiêu đề 08. |
| 6. Listing | L05-2-10 | Đạt cấu trúc: nhãn "Thuật toán.", hai hàm con có tên, hai cột trong giới hạn dòng. **Điểm trừ:** "▷ bỏ lượt bị cắt" chưa có nền; chữ ký thủ tục thiếu $\alpha$ dù "Đầu vào:" có nêu. |
| 7. Chạy tay hiện dần | L05-2-11, 12 | Đạt tốt: đứng ngay sau listing, mỗi hàng một lượt bấm, ô cập nhật tô vàng. |
| 8. Cài đặt | L05-2-13 | Đúng vị trí, không có mã. **Điểm trừ Mạch dẫn dắt:** ý lượt bị cắt xuất hiện đột ngột và mâu thuẫn với L05-2-14. |
| 9. Đánh giá | 14, 16, 15, 17, 18 | Có không chệch, hội tụ, phương sai, bước hằng, chi phí. **Điểm trừ Mạch dẫn dắt (14):** thiếu điểm bất động mà NT-RL-14 đòi ("điểm bất động và điều kiện hội tụ"). |
| 10. Cải tiến | mạch 3, mạch 4 | Đúng vai trò. L05-2-18 "chờ hết lượt" dẫn tới L05-3-01 với "0 cập nhật". TD(0) có chạy tay trên cùng hai lượt và đánh giá riêng (3-11 đến 3-13). Theo lô có con số 1,36, ý tưởng, công thức và kết quả. L05-4-09 (theo lô với TD xa $v_\pi$ hơn MC) và L05-4-10 (ví dụ A–B ngược lại) giữ đúng tính có điều kiện; không có câu "TD tốt hơn MC" vô điều kiện. |
| Câu hỏi và bài tập | 19, 20; 4-13 đến 4-15 | Có "Câu hỏi:" ở 19 nhưng lời giải sai (mục 5.1). Bài tập 20 không hiện lời giải. Bài tập tổng hợp có lời giải nằm đúng ở cuối mạch 4. |

Ranh giới với Bài 02–04 được giữ: L05-2-01 chỉ dùng lại $\mathbb E[G_t\mid S_t]=v_\pi$, không định nghĩa lại Bellman hay $T_\pi$. Giả thiết tính Markov được dùng ở L05-2-05. Giả thiết "lượt kết thúc" có ở L05-2-14 nhưng **bị listing phá** (mục 5.2).

---

## 4. Kiểm các yêu cầu riêng của tác giả

- **Trang tiêu đề mạch (L05-2-00):** bốn cụm, đều là kiến thức thu được, không có dòng dẫn; đạt. Tinh chỉnh: chưa có cụm nào về giới hạn "chờ hết lượt", mà đây chính là cầu nối sang mạch 3.
- **Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế:**
  - *Lần ghé đầu tiên* (02 → 04): có định nghĩa, ví dụ, phi ví dụ ($t=2$ của lượt 1 chỉ vi phạm "sớm nhất", rất tốt) và tính chất. Thiếu liên hệ thực tế.
  - *Quy tắc cập nhật và bước học* (07, 08, 17): có định nghĩa, ví dụ, phi ví dụ ($\alpha=2$) và tính chất. Thiếu liên hệ thực tế.
  - *Mục tiêu Monte Carlo* (09): có ví dụ và phi ví dụ ($R_1$ vẫn không đọc bảng, chỉ vi phạm "tới hết lượt"; tốt). Thiếu nhãn "Định nghĩa." và liên hệ thực tế, dù L05-1-09 đã có sẵn: *"AlphaGo: mục tiêu Monte Carlo, kết quả cuối ván"*.
  - *Không chệch* (14, 19): phi ví dụ $\alpha=\tfrac12$ tốt, nhưng lời giải phương án c sai.
- **Quan hệ tổng quát–riêng:** đạt rõ ở tiêu đề L05-2-08. L05-2-07 nên ghi đây là $\alpha_2=1/2$ của dãy $1/n$ (mục 5.3).
- **Tên được giải thích ở lần dùng đầu:** chưa đạt ở "lượt bị cắt" (10), "tự chuyển" (02, chỉ có hình), "luật mạnh số lớn" (14), chữ $e$ trong $N_e$ (04), "$\sigma^2$" (15 nói nó tính từ đâu nhưng không nói nó là gì).
- **Câu đủ nghĩa:**
  - L05-2-13 "Lượt bị cắt bị bỏ, nên…" khó đọc vì hai bị động chồng nhau.
  - L05-2-04, dòng "$N_e(s)$: số lần ghé trong lượt · …" thiếu nhãn "Ký hiệu:".
  - L05-2-01 "dùng thẳng" nên đổi thành "dùng trực tiếp".
- **Mã nội bộ, huy hiệu số:** không thấy. Riêng "Mệnh đề 05.4" để ở mục câu hỏi cho tác giả.

---

## 5. Những chỗ cần sửa, theo thứ tự ưu tiên

Bài đang ở trần 72 trang (10 + 21 + 17 + 16 + 8), nên mọi đề xuất dưới đây sửa ngay trên trang hiện có.

### 5.1. L05-2-19: lời giải phương án c sai theo chính ký hiệu của mạch
**Tiêu chí:** Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán. Lỗi này làm sinh viên hiểu sai.

**Vì sao sai:**
- Trong listing (L05-2-10), $N(s)$ đếm số *mẫu đã cập nhật*, và $\alpha_n=1/n$ theo số mẫu. Với mọi lần ghé, $n$ vì thế đếm lần ghé.
- Mẫu thứ $n$ là lần ghé thứ $k$ của lượt $j$ trên một biến cố chỉ phụ thuộc các lượt trước và lịch sử lượt $j$ tới $t_k$. Đó đúng là lập luận của L05-2-05, nên **mỗi mẫu của mọi lần ghé cũng có kỳ vọng $v_\pi$**, và $\mathbb E[V_n]=v_\pi$ với mọi $n$.
- Vậy theo ký hiệu của mạch, cả a lẫn c đều không chệch, trong khi không phương án nào ghi "a và c".
- Nếu $n$ đếm *lượt* thì c chệch thật, nhưng lý do là ước lượng chia cho số lần ghé ngẫu nhiên (kỳ vọng của tỉ số khác tỉ số các kỳ vọng). Tương quan riêng nó không làm một trung bình bị chệch.
- Lời giải hiện tại dạy sinh viên một quy tắc sai: "mẫu tương quan thì chệch".

**Đề xuất (khuyên dùng):** thay phương án c bằng **"lần ghé cuối, $\alpha_n=1/n$"**.
- Lời giải: *"c: chọn lần ghé cuối phải biết tương lai (xe không quay lại Mát), nên chỉ còn nhánh sang Nóng: kỳ vọng $-\tfrac{15}7\ne v_\pi(\mathrm M)$."*
- Đường tính $-15/7$:
  - Từ Mát, muốn không quay lại thì phải đi "nhanh" sang Nóng, thưởng +2.
  - Từ Nóng, xác suất không bao giờ về Mát là $q=\tfrac12+\tfrac14q$, nên $q=\tfrac23$.
  - Với điều kiện không về Mát, từ Nóng vào Quá nhiệt với xác suất $\tfrac34$ (thưởng −10) và ở lại Nóng với xác suất $\tfrac14$ (thưởng +1). Lợi tức kỳ vọng từ Nóng là $W=-\tfrac{58}7$.
  - Từ Mát: $2+\tfrac12W=-\tfrac{15}7$.
- Trên hai lượt có sẵn, lần ghé Mát cuối đều cho $-3$ (lượt 1 ở $t=2$, lượt 2 ở $t=1$), nên sinh viên tự thấy ngay mẫu bị kéo xuống.
- Câu hỏi khi đó kiểm đúng hai giả thiết của mạch: biến cố chọn mẫu chỉ được dựa vào lịch sử (L05-2-05), và bước học phải là $1/n$ (phương án b).
- Trang vẫn ≤ 2 công thức hiển thị: dòng b giữ nguyên, thêm một dòng cho c.

**Nếu muốn giữ "mọi lần ghé":** sửa đề thành "sau $n$ lượt" và lời giải c thành "chia cho số lần ghé ngẫu nhiên; kỳ vọng của tỉ số khác $v_\pi$". Bỏ chữ "tương quan".

### 5.2. L05-2-10, L05-2-13, L05-2-14, L05-2-18: lượt bị cắt
**Tiêu chí:** Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán, Mạch dẫn dắt.

Listing bỏ lượt bị cắt, L05-2-13 nói việc đó làm ước lượng nghiêng về lượt ngắn, rồi L05-2-14 vẫn kết luận không chệch. Sinh viên sẽ nghĩ thuật toán có bảo đảm cả khi đã lọc mẫu.

**Sửa:**
- **10:** bỏ chú thích "▷ bỏ lượt bị cắt", vì thuật toán chính chạy trên các lượt kết thúc. Thêm $\alpha$ vào chữ ký: MC-LẦN-GHÉ-ĐẦU(π, γ, M, α tùy chọn). Có thể đổi tên CẬP-NHẬT-TRUNG-BÌNH thành CẬP-NHẬT-GIÁ-TRỊ.
- **13:** viết lại hai dòng:
  - *"Lượt bị cắt dừng ở giới hạn L trước khi tới Quá nhiệt; nó không cho lợi tức."*
  - *"Bỏ lượt bị cắt chỉ giữ lượt ngắn: mẫu bị chệch."*
- **13, hình nhỏ đề xuất:**
  - Dải lượt 1 có mũi tên cong hướng trái ghi "tính lợi tức" và mũi tên hướng phải ghi "tìm lần ghé đầu".
  - Bên dưới, một dải bị cắt bằng vạch đứt ở $L$, phần sau vạch mờ (cùng ngôn ngữ hình với L05-3-01).
  - Giữ trong trần 40 bằng cách gộp dòng "Lợi tức tính ngược…" và dòng "Lần ghé đầu nhận ra…" vào hình.
- **14:** giả thiết ghi "lượt *kết thúc*, độc lập, cùng phân phối".
- **18:** đổi nhãn cột vàng thành *"cắt ở 20 bước: bỏ ≈ 5% lượt, đều là lượt dài"*. Như vậy trang chi phí có một con số cho cái giá của việc cắt lượt.

### 5.3. L05-2-07 và L05-2-08: hai kết quả của "α = ½"
**Tiêu chí:** Hiểu trực quan thuật toán, Liên kết ví dụ–toán.
- L05-2-07: đổi nhãn mũi tên thành $\alpha_2=\tfrac12$ và thêm nhãn "giá trị cũ 7/4 (sau $\alpha_1=1$)".
- L05-2-08: đổi tiêu đề hai cột thành "$\alpha$: 1, ½ (trung bình mẫu)" và "$\alpha$: ½, ½ (bước hằng)".
- Hai số $5/8$ và $3/16$ khi đó tự giải thích.

### 5.4. L05-2-16: vẽ cái mới của trang, không vẽ lại L05-2-03
**Tiêu chí:** Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

**Hình đề xuất, dùng Nóng:**
- Hai hàng, mỗi hàng một lượt.
- Lượt 1: hai ô lợi tức $-\tfrac12$ và $-10$, gom vào ô "tổng $-\tfrac{21}2$" và ô "đếm 2".
- Lượt 2: ô $-10$, gom vào ô "tổng $-10$" và ô "đếm 1".
- Hai cột phải cộng dọc, dưới cùng là phép chia $\frac{-21/2-10}{2+1}=-\tfrac{41}6$. Số này khớp L05-4-09.
- Ghi bên cạnh: lần ghé đầu cho $-\tfrac{21}4$.

**Chữ:** *"Ý tưởng chứng minh. Cộng mệnh đề theo $k$: tổng lợi tức một lượt có kỳ vọng $v_\pi(s)\,\mathbb E[N_e(s)]$, hữu hạn nhờ giả thiết; luật mạnh số lớn cho tử và mẫu."*
- Công thức hiển thị: $\mathbb E\bigl[\sum_kG_{t_k}\bigr]=v_\pi(s)\,\mathbb E[N_e(s)]$.
- Hình mới thay hẳn hình "phần chung", nên trang vẫn trong trần 40.

### 5.5. L05-2-14: lý do cho (1) và điểm bất động
**Tiêu chí:** Cân bằng trực giác–chứng minh, Mạch dẫn dắt (bước 9 của NT-RL-14).
- Ý tưởng chứng minh nên phủ cả hai kết luận: *"(1) mỗi mẫu có kỳ vọng $v_\pi(s)$ (mệnh đề L05-2-04); (2) luật mạnh số lớn: trung bình mẫu độc lập hội tụ về kỳ vọng với xác suất 1."*
- Dòng hiển thị thứ hai: $\mathbb E_\pi[G_{t_1}-V(s)\mid N_e(s)\ge1]=v_\pi(s)-V(s)$, chú thích "sai lệch trung bình bằng 0 đúng khi $V=v_\pi$: điểm bất động". Dòng này chuẩn bị trực tiếp cho L05-3-11.
- Theo cách đếm của tôi, trang hiện đã khoảng 50 âm tiết. Bỏ cụm "Xác suất ghé dương cho vô hạn mẫu" (đã có trong giả thiết) để giữ trần 50.

### 5.6. L05-2-04 và L05-2-05: vì sao cần "lần ghé thứ $k$"
**Tiêu chí:** Ý đồ của mạch, Mạch dẫn dắt.
- L05-2-04:
  - Đặt nhãn trên cột vàng: "lần ghé Mát thứ 2, ở $t$ khác nhau".
  - Chú thích cây bên phải: "xác suất của mô hình thật, chỉ để giải thích". Mạch 1 đã che $p$, nên không chú thích thì sinh viên dễ tưởng thuật toán cần các xác suất này.
  - Rút câu Trực quan thành "Thời điểm ghé khác nhau; tương lai cùng phân phối" để giữ trần 40.
- Nếu dùng phương án 5.1, L05-2-05 không cần thêm chữ: câu hỏi ở L05-2-19 đóng vai phi ví dụ của dòng "chỉ phụ thuộc lịch sử".

### 5.7. L05-2-11 và L05-2-12: cho thấy tập đã ghé
**Tiêu chí:** Trực quan hóa, Hiểu trực quan thuật toán.
- Thay cột "Lần ghé đầu?" bằng cột "$\mathcal V$ trước bước":
  - L05-2-11: $\varnothing,\{\mathrm M\},\{\mathrm M,\mathrm N\},\{\mathrm M,\mathrm N\}$.
  - L05-2-12: $\varnothing,\{\mathrm M\},\{\mathrm M\}$.
- Giữ tô vàng cho các hàng có cập nhật.
- Sinh viên khi đó thấy tận mắt: sang lượt 2, $\mathcal V$ về rỗng nhưng $N(\mathrm M)$ vẫn là 1.

### 5.8. L05-2-15 và L05-2-17: một nguyên lý cho hai công thức phương sai
**Tiêu chí:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Trực quan hóa.

**L05-2-15:**
- Dòng chứng minh: $\operatorname{Var}(V_n)=n\cdot(\tfrac1n)^2\sigma^2=\sigma^2/n$. Ghi rõ $\sigma^2(s)$ là phương sai của một mẫu lợi tức.
- Thay chuỗi $9688/1649$ bằng đồ thị độ lệch chuẩn theo $n$:
  - Đường cong $1{,}970/\sqrt n$.
  - Các điểm $n=2$ (1,39), $n=100$ (0,197), $n=389$ (0,100).
  - Đường ngang ở 0,1.
  - Nhãn "$\sigma^2(\mathrm M)\approx3{,}882$, từ mô hình thật".

**L05-2-17:**
- Sửa câu thành "Với $\alpha=\tfrac12$, mẫu mới luôn giữ một nửa trọng số".
- Thêm dòng $\sigma^2(\tfrac14+\tfrac1{16}+\tfrac1{64}+\dots)=\sigma^2/3\approx1{,}29$, cùng nguyên lý cộng bình phương trọng số.
- Đưa phép tính $3/16$ vào trong hình thanh trọng số, để trang vẫn ≤ 2 công thức hiển thị.

### 5.9. L05-2-09 (và 03 hoặc 06): liên hệ thực tế
**Tiêu chí:** Ý đồ của mạch (khung khái niệm).
- Một dòng ở 09: *"Mạng giá trị AlphaGo học từ kết quả cuối ván: mục tiêu Monte Carlo."*
- Nếu còn chỗ ở 06: *"AlphaGo lấy mỗi ván một thế cờ, như lần ghé đầu lấy mỗi lượt một mẫu."*

### 5.10. Tinh chỉnh chữ và mật độ
- **03:**
  - Viết "Gọi $t_k$ là *thời điểm* ghé $s$ lần thứ $k$".
  - Rút tiêu đề thành "So sánh lần ghé đầu và mọi lần ghé", tránh chữ "GHÉ" rơi một mình xuống dòng.
  - Câu cuối bỏ "$t=0$", "$t=2$" để còn ≤ 4 ký hiệu nội dòng; hiện trang có khoảng 7.
- **04:** thêm nhãn "Ký hiệu:" và giải thích "$e$: lượt".
- **07:** đổi câu Trực quan thành "Dự báo dịch về phía mục tiêu một phần $\alpha$ của sai lệch."
- **08:** viết "Với bước học bằng 2, …". Hiện trang có khoảng 7 ký hiệu nội dòng; chuyển phi ví dụ thành nhãn trên một trục số nhỏ.
- **12:** "Kết luận: trên hai lượt này, sai 0,79 ở Mát, so với 2,18 của mô hình đếm."
- **18:** "dài *trung bình* khoảng $389\cdot8$".
- **01:** gắn "Nhắc lại:" cho công thức $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$, vì công thức này đã có ở L05-1-02.
- **02:** nhãn "tự chuyển" đổi thành "tự chuyển, vẫn ở Mát".
- **Ký hiệu nội dòng:** 01, 02, 05, 12, 19, 20 có khoảng 5; cần kiểm bằng `deck_lint.py`.

---

## 6. Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.
1. **L05-2-04:** "Mệnh đề 05.4" là số hiệu theo ghi chú bài giảng (mạch 3 cũng có "Mệnh đề 05.17"). Tôi coi đây là tham chiếu học thuật, không phải mã nội bộ. Xin xác nhận.
2. **Cách đếm ký hiệu nội dòng:** số trong KaTeX (0,79; 2,18; 389) có tính là ký hiệu không? Câu trả lời quyết định trang 01, 12 và 18 có vượt trần 4 hay không.
3. **L05-5-07** (ngoài mạch này): số liệu "30 triệu thế cờ, mỗi ván một thế" ở L05-1-09 thuộc bài AlphaGo của Silver và cộng sự (Nature, 2016), trong khi danh mục ghi bài AlphaGo Zero (2017). Nếu làm theo mục 5.9 thì nên trích đúng bài 2016.
4. **L05-2-20:** tôi không có tệp bài tập để đối chiếu đề "lượt 3 rồi lượt 1" với các bài 05.7–05.10.

Không có điểm trừ nào trong báo cáo chỉ sửa được bằng cách thêm trang hay trái luật cố định.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: kể lại được vấn đề, lý do (sai 2,18) và cái giá (389 lượt, chờ hết lượt) từ L05-2-01, 12, 18; chưa tới 9 vì vai trò của thời điểm ghé ngẫu nhiên ở L05-2-04 vẫn phải đoán và các khái niệm chưa nối lại với ứng dụng. |
| Hiểu trực quan thuật toán | 8,5 | 8: kể được ý tưởng, các bước và lý do, khớp listing với chạy tay; chưa tới 9 vì "lượt bị cắt" ở 10/13 không kể lại được, hai số "α = ½" vênh nhau ở 07/08, và tập $\mathcal V$ không hiện trong chạy tay. |
| Mạch dẫn dắt | 8 | 8: hai lần hoán đổi đã đưa vòng thuật toán đúng trình tự NT-RL-14; còn chỗ chuyển thiếu lý do ở 01→04, lượt bị cắt xuất hiện đột ngột ở 10/13, và thiếu điểm bất động ở 14. |
| Trực quan hóa | 8 | 8: hình ở 01, 02, 04, 06, 07, 09, 17, 18 mang ý chính; còn 13 và 15 viết quá trình bằng chữ, 11/12 giấu tập đã ghé, và hình ở 16 không vẽ điều mới của trang. |
| Liên kết ví dụ–toán | 8 | 8: hầu hết công thức có dòng thay số trên xe đua; chưa đạt ý 3 đầy đủ vì 16 không có số, 17 thiếu đường tính 1,29, 15 có $9688/1649$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | 7: mệnh đề lần ghé có cả trực giác lẫn ý tưởng chứng minh, nhưng kết luận (1) ở 14, hội tụ mọi lần ghé ở 16 và phương sai giới hạn ở 17 thiếu lý do, còn lời giải ở 19 dựa vào một lập luận sai (tương quan ⇒ chệch). |
| Từ lý thuyết đến thuật toán | 8 | 8: tính ngược, tập đã ghé và bước $1/n$ đều gắn với tính chất đã nêu; riêng dòng "bỏ lượt bị cắt" không gắn với tính chất nào, trái giả thiết ở 14, và chữ ký thủ tục thiếu $\alpha$. |
