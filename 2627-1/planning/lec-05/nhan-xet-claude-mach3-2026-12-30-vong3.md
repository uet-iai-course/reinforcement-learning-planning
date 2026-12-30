# Nhận xét của Claude CLI (thay Codex): mạch 3 "Sai phân thời gian TD(0)", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `32be39c`; 17 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-06, L05-3-11, L05-3-12, L05-3-15, L05-3-13, L05-3-14, L05-3-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach3-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
Ảnh đính kèm là 17 trang của phần này, đúng thứ tự trình chiếu (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-06, L05-3-11, L05-3-12, L05-3-15, L05-3-13, L05-3-14, L05-3-16), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét mạch 3 "Sai phân thời gian TD(0)", Bài 05, vòng sau chỉnh sửa

Tôi đã đọc 17 ảnh trang theo thứ tự trình chiếu, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi không truy cập trang web và không đọc ghi chú diễn giả. Các phép tính trong báo cáo được tính lại bằng phân số.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở mạch 2, em học Monte Carlo lần ghé đầu. Cách này phải chờ hết lượt mới ghi bảng. L05-3-01 cho thấy hai mức của hạn chế đó:
- Trên lượt 1, Monte Carlo đi bốn chuyển rồi mới ghi hai ô.
- Dưới chính sách $\pi_1$ (nhanh ở Mát, chậm ở Nóng), xe không bao giờ Quá nhiệt. Lượt không kết thúc nên Monte Carlo không ghi lần nào, dù giá trị cần học vẫn tồn tại.

Mạch này dạy TD(0). Sau mỗi chuyển, TD(0) ghép phần thưởng vừa nhận với giá trị ước lượng ở trạng thái kế tiếp để sửa ô vừa rời. Mạch đi từ ý tưởng tới thuật toán và hai lượt chạy tay. Sau đó mạch nêu cách cài đặt, quan hệ với sai số Monte Carlo, độ chệch, phương sai, điều kiện hội tụ, bảng so sánh với Monte Carlo và một bài tập.

### 1.2. Các phương pháp và thuật toán

**Cập nhật kỳ vọng (khung trái của L05-3-02, phương pháp của Bài 04)**
- **Ý tưởng:** xét mọi nhánh một bước và lấy trung bình theo xác suất chọn hành động và xác suất chuyển.
- **Cách làm:**
  1. Đứng ở Mát, tách hai hành động chậm và nhanh.
  2. Tách mỗi hành động theo nơi xe có thể tới.
  3. Ở mỗi lá, cộng phần thưởng với giá trị đã chiết khấu ở lá.
  4. Lấy trung bình có trọng số và được $3/2$.
- **Vai trò:** cách này cần $p$ nên ở đây chỉ dùng làm mốc. Trang không nói rõ vì sao vẫn vẽ cây này khi $p$ bị che. Quan hệ "mục tiêu 2 của một mẫu so với trung bình $3/2$" **không rút ra được từ trang chiếu L05-3-02**. Em chỉ nối được hai số này khi tới L05-3-11.

**Monte Carlo lần ghé đầu (mạch 2, nhắc lại ở L05-3-01)**
- **Ý tưởng:** dùng lợi tức thật từ lần ghé đầu tới hết lượt làm mục tiêu.
- **Cách làm:** chạy hết lượt, tính lợi tức ngược, rồi sửa các ô ở lần ghé đầu.
- **Giới hạn:** phải chờ hết lượt. Lượt bị cắt thì bị bỏ.

**TD(0)**
- **Ý tưởng trong một câu:** sau mỗi chuyển, thay phần lợi tức chưa biết bằng giá trị bảng đang có ở trạng thái vừa tới, rồi kéo dự báo ở trạng thái vừa rời về phía mục tiêu đó.
- **Các bước, kể bằng lời** (L05-3-07, khớp L05-3-08–09):
  1. Đặt bảng giá trị và bảng đếm bằng 0.
  2. Mỗi lượt bắt đầu bằng việc quan sát trạng thái đầu.
  3. Chọn hành động theo chính sách, rồi quan sát phần thưởng và trạng thái kế.
  4. Tạo mục tiêu: phần thưởng cộng giá trị ở trạng thái kế đã chiết khấu. Nếu trạng thái kế là trạng thái kết thúc thì phần sau lấy bằng 0.
  5. Lấy mục tiêu trừ dự báo cũ để được sai số TD.
  6. Tăng bộ đếm của ô, chọn bước học, rồi dịch dự báo một phần sai số.
  7. Dừng lượt khi gặp trạng thái kết thúc hoặc chạm giới hạn $L$. Nếu chưa dừng thì đi tiếp từ trạng thái vừa tới.
- **Vì sao giải được bài toán:** L05-3-01 và L05-3-10 cho thấy TD(0) không cần chờ hết lượt. Lượt bị cắt vẫn dùng được vì tại điểm cắt mục tiêu đọc $V(S_L)$. L05-3-11 cho thấy khi bảng giữ nguyên, trung bình sai số TD bằng $(T_\pi V)(s)-V(s)$. L05-3-13 cho kết luận hội tụ về $v_\pi$. Em ghép được ba ý này thành một lý do. Tuy vậy, "vì sao đích chung của các cập nhật là $v_\pi$" chỉ nằm ở hai dòng "$T_\pi$ co về $v_\pi$" và "(1): đi đủ xa; (2): nhiễu tắt dần" (L05-3-13). Lý do này chỉ đọc được từ công thức.
- **Khác Monte Carlo ở đâu:**
  - Mục tiêu đọc bảng (bootstrap).
  - Bảng được ghi sau mỗi chuyển, nên giá trị vừa ghi được đọc ngay ở chuyển sau (L05-3-08, $t=2$).
  - Lượt bị cắt vẫn dùng được.
- **Chỗ không kể lại được:**
  - **Bước học nào dùng được.** Listing mặc định $\alpha=1/N(s)$, chạy tay dùng $\alpha=\tfrac12$, còn định lý đòi hai tổng. Bước nào thỏa và bước nào không thỏa định lý **không rút ra được từ trang chiếu L05-3-07, L05-3-13, L05-3-14**. Ở bản trước, câu này có ở cuối L05-3-14, nay đã mất.
  - **Vai trò của bảng đếm $N$ trong chạy tay bước hằng.** Listing tăng $N$ nhưng bảng chạy tay không ghi $N$. Phần này **không rút ra được từ trang chiếu L05-3-08–09**.
  - **Ý nghĩa của "(0)" trong tên TD(0):** **không rút ra được từ trang chiếu L05-3-00–07**.
  - **Lý do có trang "Sai số Monte Carlo khi bảng cố định".** Mệnh đề này dùng vào việc gì cho thuật toán **không rút ra được từ trang chiếu L05-3-06**. Trang chỉ nói vì sao đẳng thức đúng.

### 1.3. Các công thức chính

| Trang | Công thức | Em kể lại được | Chỗ không rút ra được |
|---|---|---|---|
| L05-3-01 | $v_{\pi_1}=(\tfrac72;\tfrac52)$ | Đây là giá trị đúng của $\pi_1$, tức vẫn có thứ để học dù lượt không kết thúc. | Đây là số "chỉ để so sánh", tính từ mô hình, nhưng trang không ghi vậy. Cụm "không có lợi tức nào" làm em tưởng lợi tức không tồn tại, trong khi bên phải lại có giá trị hữu hạn. Sự phân biệt giữa "lợi tức có" và "lợi tức quan sát được" **không rút ra được từ trang chiếu L05-3-01**. |
| L05-3-02 | $G_t=R_{t+1}+\gamma G_{t+1}$, thay $G_{t+1}$ bằng $V(S_{t+1})$ | Phần thưởng vừa nhận cộng phần đuôi chiết khấu. TD thay phần đuôi chưa biết bằng giá trị bảng. Với $\alpha=\tfrac12$, dự báo đi nửa đường từ 0 tới mục tiêu 2. | Số $3/2$ ở khung trái so với mục tiêu 2 ở khung phải (xem 1.2). |
| L05-3-03 | $V(S_t)\leftarrow V(S_t)+\alpha\delta_t$, $\delta_t=(1)+(2)-(3)$ | (1) là thưởng vừa nhận. (2) là giá trị kế đã chiết khấu. (3) là dự báo cũ. $\alpha$ quyết định phần sai số được dùng để sửa. | Phần thưởng "1" trong $Y_1$ đến từ chuyển nào (Nóng → Mát, chậm, +1) thì trang không ghi, em phải lật L05-1-07. Trong ví dụ, $Y_1=\delta_1=\tfrac32$ vì dự báo cũ bằng 0, nên trang không cho thấy mục tiêu khác sai số. Em chỉ thấy điều đó ở L05-3-08, $t=2$. |
| L05-3-05 | $Y_t=R_{t+1}+\tfrac12V(S_{t+1})$ | Ở $t=1$, mục tiêu đọc ô Mát vừa học, nên là mục tiêu bootstrap. Ở $t=3$, ô Quá nhiệt cố định bằng 0 nên mục tiêu không bootstrap và trùng $G_3$. | — |
| L05-3-08–09 | Bảy hàng của CẬP-NHẬT-TD | Em theo được từng cột mục tiêu, sai số và giá trị mới. Các ô đóng khung cho biết giá trị nào được đọc lại. | Câu "Phần thưởng −10 tới Mát qua giá trị Nóng ở $t=1$" chưa nói khoản phạt nằm ở cuối **lượt 1**. Bảng sai số so TD với bước $\tfrac12$ và Monte Carlo với bước $\tfrac1n$. Phần chênh nào do mục tiêu, phần nào do bước học **không rút ra được từ trang chiếu L05-3-09**. |
| L05-3-06 | $G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k$ | Vế trái là sai số Monte Carlo. Vế phải là tổng chiết khấu các sai số TD. Các dự báo ở giữa triệt tiêu từng cặp, và hình kiểm được $3/4=7/4-1$. | Bảng $(1;-5)$ là bảng chọn để kiểm, không phải kết quả chạy. Câu hỏi "khi bảng đổi như ở L05-3-09 thì sao" **không rút ra được từ trang chiếu L05-3-06**. |
| L05-3-11 | $\mathbb E[\delta_t\mid s]=(T_\pi V)(s)-V(s)$ và công thức độ chệch | Dòng 1: sai số trung bình là khoảng cách từ dự báo tới cập nhật Bellman. Dòng 2: độ chệch của mục tiêu là sai số bảng ở các trạng thái kế, lấy trung bình theo xác suất chuyển. | Trọng số $\tfrac34$ và $\tfrac14$ ($\tfrac34=\tfrac12+\tfrac12\cdot\tfrac12$ về Mát) **không rút ra được từ trang chiếu L05-3-11** nếu không lật về cây ở L05-3-02. Đường từ dòng 1 sang dòng 2 (trừ $v_\pi=T_\pi v_\pi$) cũng không có trên trang. |
| L05-3-12 | $\mathrm{Var}(Y^*)=\mathrm{Var}(G_t)-\gamma^2\mathbb E[\mathrm{Var}(G_{t+1}\mid S_{t+1})]$ | Phương sai lợi tức gồm phần của bước đầu và phần tương lai. Mục tiêu lý tưởng bỏ phần tương lai. Số liệu: Mát $3{,}88=1{,}35+2{,}53$. | Số $28{,}902$ ở Nóng đến từ đâu, và tính Markov đóng vai trò gì trong việc thay tương lai bằng $v_\pi(S_{t+1})$, **không rút ra được từ trang chiếu L05-3-12**. |
| L05-3-15 | $\mathrm{Var}(Y\mid M)=17{,}5-1=16{,}5$ | Ba mục tiêu $1, 2, -8$ cho phương sai $16{,}5$, lớn hơn $3{,}88$ của lợi tức. Vậy định lý chỉ đúng cho mục tiêu lý tưởng. | — |
| L05-3-13 | $\sum\alpha_n=\infty$, $\sum\alpha_n^2<\infty$ | (1) bảo đảm còn sức sửa xa. (2) làm nhiễu tắt dần. | $n$ là lần ghi thứ $n$ vào ô $s$, tức $N(s)$: **không rút ra được**. $1/n$ thỏa, $\tfrac12$ vi phạm (2): **không rút ra được**. Tên Robbins–Monro không có trên trang này. |
| L05-3-14 | Hàng "Bước hằng α" | — | "Kỳ vọng về $v_\pi$" và "trực tuyến có thể lệch" đều **không rút ra được từ trang chiếu L05-3-14**. |

---

## 2. Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Đưa L05-3-06 xuống sau L05-3-10 | **Đã làm** | Tốt. Sinh viên sửa bảng qua bảy chuyển trước khi gặp giả thiết "bảng cố định". Chuỗi L05-3-06 → L05-3-11 nay nối nhau bằng chính giả thiết "bảng cố định". Tuy vậy, nội dung trang chưa đổi: chưa có "Ý nghĩa", chưa có đối chứng với tự chuyển ở lượt 2, chưa hiện dần các cặp triệt tiêu. |
| Đặt L05-3-15 ngay sau L05-3-12 | **Đã làm** | Tốt. Phản ví dụ nay đứng sát định lý phương sai. Phần lời giải vẫn hiện trong một lượt bấm và chưa dùng phương án b ($1{,}35$) để nối lại với định lý. |
| Câu nối cuối L05-3-14 | **Làm một phần, lệch hướng** | Câu mới "mỗi chuyển dùng một lần … còn cách $v_\pi$ 2,37 ở Nóng" nêu một giới hạn khác với giới hạn mà sơ đồ neo (L05-1-04, L05-5-01) và L05-4-01 dùng ("phụ thuộc thứ tự lượt"). Câu này còn dễ gợi ý rằng dùng lại mẫu sẽ gần $v_\pi$ hơn, trong khi L05-4-09 cho TD theo lô sai $2{,}18$ ở Mát, xa hơn TD trực tuyến ($0{,}69$). |
| Chuyển ví dụ và phi ví dụ bước học từ L05-3-14 sang L05-3-13 | **Thoái lùi** | Câu đã bị xóa khỏi L05-3-14 nhưng không được thêm vào L05-3-13. Mạch nay không còn chỗ nào nói $\alpha_n=1/n$ thỏa Robbins–Monro còn bước hằng vi phạm (2). Quan hệ tổng quát–riêng mà tác giả yêu cầu bị mất. |
| L05-3-00: sửa "giảm đủ chậm" | Chưa làm | "Giảm đủ chậm" chỉ nói điều kiện (1). Điều kiện (2) đòi bước học giảm đủ **nhanh**. |
| L05-3-01: nhãn "không có lợi tức nào", số lần ghi | Chưa làm | — |
| L05-3-02: đặt $3/2$ lên trục chung | Chưa làm | Đây vẫn là thay đổi có tác động lớn nhất (mục 5). |
| L05-3-03: xếp $Y\to\delta\to$ cập nhật | Chưa làm | — |
| L05-3-04: ô đang học bằng 0 vẫn bootstrap | Chưa làm | — |
| L05-3-07: phạm vi tô, tách dòng 6 | Chưa làm | Mức nhẹ, có thể giữ (xem 5.6). |
| L05-3-08–09: bộ đếm, câu khoản phạt, tiêu đề bảng sai số | Chưa làm | — |
| L05-3-11: trọng số, dòng trừ hai phương trình Bellman | Chưa làm | — |
| L05-3-12: nguồn $28{,}902$, vai trò Markov | Chưa làm | — |
| L05-3-13: tên Robbins–Monro, $n\leftrightarrow N(s)$, điểm bất động | Chưa làm | — |
| L05-3-14: bốn hàng so sánh | Chưa làm | — |
| L05-3-16: thay số hiệu mệnh đề, phạm vi $\gamma=1$ | Chưa làm | — |

**Nhận định:** vòng này đã sửa đúng trình tự, là điểm trừ lớn nhất của "Mạch dẫn dắt". Nội dung các trang gần như giữ nguyên. Có một thoái lùi ở phần bước học (L05-3-13/14).

---

## 3. Kiểm trình tự NT-RL-14 theo mười bước

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L05-1-05, L05-1-10 | Đạt: giới hạn của Bài 04 ("cần $p$ ở mọi trạng thái"), đầu vào và đầu ra đều rõ. |
| 2. Ví dụ | L05-1-06–08 | Đạt: xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, hai lượt. |
| 3. Ứng dụng có nguồn | L05-1-09, L05-5-07 | Đạt; TD-Gammon được nhắc lại ở L05-3-05. *Ngoài phạm vi chấm:* bảng ở L05-1-09 mô tả mạng giá trị AlphaGo với "30 triệu thế cờ", nhưng tài liệu tham khảo ghi Silver và cộng sự 2017 (AlphaGo Zero). Nên đối chiếu nguồn. |
| 4. Tính chất | L05-2-01–05 | Đạt. |
| 5. Ý tưởng kèm một cập nhật tính tay | L05-2-06–07; TD: L05-3-02 | Đạt. |
| 6. Listing có hàm con | L05-2-10; TD: L05-3-07, dòng đổi được tô | Đạt. |
| 7. Chạy tay hiện dần, cài đặt | L05-3-08–09 (fragment từng hàng), L05-3-10 | Đạt. |
| 8. Đánh giá | L05-3-06, 11, 12, 15, 13, 14 | Đủ ba mảng: chệch–phương sai, hội tụ, chi phí. "Điểm bất động" chưa được nêu thành một dòng. |
| 9. Cải tiến | Mạch 3, mạch 4 | Vòng rút gọn của TD đủ thành phần: giới hạn bằng con số ("0 lần" ở L05-3-01) → ý tưởng → dòng tô → kết quả (bảng sai số L05-3-09) → chạy tay cùng lượt → đánh giá riêng. |
| 10. Câu hỏi, bài tập | L05-3-15, L05-3-16; bài tổng hợp ở L05-4-13–15 | Đạt. Bài tập riêng không có lời giải trên mặt trang. Bài tổng hợp có lời giải ở cuối mạch nội dung cuối. |

**Điểm trừ "Mạch dẫn dắt" còn lại**
1. **L05-3-10 → L05-3-06.** Trang mệnh đề không nói nó phục vụ gì. Dòng "Ở TD(0), bảng đổi sau mỗi chuyển" chỉ nêu sự khác biệt, không nêu hệ quả. Sinh viên không biết vì sao giữa phần cài đặt và phần độ chệch lại có trang này.
2. **L05-3-14 → L05-4-01.** Câu cuối nêu giới hạn "mỗi chuyển dùng một lần, còn cách 2,37". Sơ đồ neo và trang mở mạch 4 lại dùng giới hạn "phụ thuộc thứ tự lượt" (con số 1,36). Hai trang liền nhau nêu hai lý do khác nhau cho cùng một cải tiến.
3. **Khung khái niệm "mục tiêu bootstrap" (L05-3-04–05) đi theo thứ tự định nghĩa → tính chất → ví dụ → phi ví dụ → liên hệ.** Khung yêu cầu tính chất đứng sau phi ví dụ. Có thể sửa mà không thêm trang (5.4).
4. **L05-3-13.** Phần đánh giá thiếu một dòng "điểm bất động" để nối "kỳ vọng mục tiêu $=T_\pi V$" với "$V\to v_\pi$".

---

## 4. Kiểm yêu cầu chung và ranh giới

**Khung khái niệm**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Mục tiêu TD, sai số TD | L05-3-03 | L05-3-03 | **thiếu**: ví dụ có $Y=\delta$ nên không phân biệt được hai đại lượng | L05-3-11 | TD-Gammon |
| Mục tiêu bootstrap | L05-3-04 | L05-3-05 trái | L05-3-05 phải: vi phạm đúng "đọc ô đang học" ✓ | L05-3-04, đặt sai chỗ | TD-Gammon ✓ |
| Mục tiêu lý tưởng $Y^*$ | L05-3-12 | thanh phương sai | L05-3-15 (bảng sai) ✓ | định lý | **thiếu** (nhẹ) |
| Điều kiện bước học Robbins–Monro | L05-3-13 | **thiếu** ($1/n$) | **thiếu** ($\tfrac12$) | ý tưởng chứng minh | — |

**Quan hệ tổng quát–riêng.** Mạch 3 không còn câu nào nói $\alpha_n=1/n$ là một trường hợp riêng thỏa Robbins–Monro. Bước hằng $\tfrac12$ của chạy tay cũng không được nói là vi phạm (2). Đây là điểm trừ cho "Từ lý thuyết đến thuật toán" và "Cân bằng trực giác–chứng minh".

**Tên ở lần dùng đầu**
- "TD(0)": số 0 chưa được giải thích.
- "Robbins–Monro": chỉ xuất hiện trên trang tiêu đề mạch, không có trên trang định lý.
- "Luật phương sai toàn phần" (L05-3-12): được gọi tên nhưng không nhắc dạng. Một dòng "Nhắc lại:" là đủ.
- "dạng bảng" (L05-3-00, L05-3-13): chưa giải thích.

**Thuật ngữ dùng không thống nhất**
- L05-3-11 ghi "dự đoán V(Mát)", các trang khác ghi "dự báo".
- Chữ "sai số" mang bốn nghĩa trong cùng một mạch:
  - $\delta$ ("sai số TD");
  - $G-V$ ("sai số Monte Carlo");
  - $|V-v_\pi|$ (bảng ở L05-3-09);
  - $\mathbb E\delta$ ("sai số trung bình" trong hình L05-3-11).

**Ranh giới với Bài 02–04.** $T_\pi$ và tính co chỉ được dùng, không được định nghĩa lại. Đạt.

**Giả thiết.** L05-3-13 không nhắc tính Markov hay "giả thiết chung của bài". L05-2-04 có dòng "Với các giả thiết chung của bài", và L05-5-04 ghi "TD(0) hội tụ khi Markov…". Cần thêm vào L05-3-13. Về "lượt kết thúc", xem mục Câu hỏi cho tác giả.

**Không khẳng định TD tốt hơn Monte Carlo.** Đạt: L05-3-09 cho TD tốt hơn ở Mát nhưng kém hơn ở Nóng, và L05-3-14 ghi "không lớn hơn khi lý tưởng". Tuy vậy, bảng ở L05-3-09 trộn hai yếu tố, mục tiêu và bước học (đề xuất ở 5.7).

**Mã nội bộ.** Không có. "Mệnh đề 05.17" là số hiệu theo ghi chú (xem Câu hỏi cho tác giả). L05-3-11 ghi "Mệnh đề." không số, không thống nhất với L05-3-06.

---

## 5. Góp ý theo trang (theo thứ tự trình chiếu)

### 5.1. L05-3-00: dòng khóa
**Tiêu chí:** Ý đồ của mạch.

Sửa cụm thứ năm thành: "mọi ô cập nhật vô hạn lần, bước học Robbins–Monro (tổng vô hạn, tổng bình phương hữu hạn): TD(0) dạng bảng hội tụ về $v_\pi$". Cụm "giảm đủ chậm" hiện chỉ đúng một nửa.

### 5.2. L05-3-01: tách "lợi tức có" khỏi "lợi tức quan sát được"
**Tiêu chí:** Ý đồ của mạch, Liên kết ví dụ–toán.

- Đổi nhãn "không có lợi tức nào" thành "chưa quan sát trọn lợi tức".
- Ở cuối mỗi hàng, đặt một nhãn chữ ngắn (không dùng huy hiệu số): "ghi 2 ô" / "ghi 4 lần" / "ghi 0 lần" / "ghi L lần". Con số giới hạn khi đó đọc được ngay trên hình.
- Câu phải: "…không cập nhật lần nào, dù giá trị cần học vẫn có: $v_{\pi_1}=(\tfrac72;\tfrac52)$, tính từ mô hình, chỉ để so sánh." Câu này dùng lại đúng cách nói của L05-1-06.

### 5.3. L05-3-02: nối mẫu với kỳ vọng (ưu tiên số 1)
**Tiêu chí:** Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.

**Hình đề xuất:**
- Giữ hai cây. Kéo trục số ở khung phải ra hết chiều ngang dưới cả hai khung.
- Các mốc trên trục:
  - chấm xanh ở 0, ghi "dự báo cũ";
  - vạch đứt ở $3/2$, ghi "trung bình các mục tiêu", có mũi tên mảnh từ ô "$(T_\pi V)(\text{Mát})=3/2$" của khung trái xuống;
  - chấm tím ở 2, ghi "mục tiêu của chuyển quan sát";
  - chấm vàng ở 1, ghi "dự báo mới".
- Lượt bấm 3 hiện đồng thời vạch $3/2$ và chấm 2.
- Đổi tên khung: "Biết $p$: trung bình mọi nhánh" và "Không biết $p$: một nhánh quan sát".

**Chữ:** bỏ "Dưới chính sách chọn đều, từ hệ thức" và thêm "Mục tiêu 2 là một mẫu; trung bình các mẫu là 3/2 bên trái." Số âm tiết gần như không đổi.

Sau sửa này, sinh viên kể được lý do TD hoạt động ngay từ trang ý tưởng: mỗi chuyển cho một mẫu của cập nhật Bellman. L05-3-11 và L05-3-13 khi đó chỉ còn việc chứng minh điều đã thấy.

### 5.4. L05-3-03 đến L05-3-05: thứ tự trong khung khái niệm
**Tiêu chí:** Liên kết ví dụ–toán, Mạch dẫn dắt.

**L05-3-03**
- Đổi hai vế của khối hiển thị thành $\delta_t=\underbrace{R_{t+1}}_{(1)}+\underbrace{\gamma V(S_{t+1})}_{(2)}-\underbrace{V(S_t)}_{(3)},\quad V(S_t)\leftarrow V(S_t)+\alpha\delta_t$. Đây đúng là thứ tự thực hiện của CẬP-NHẬT-TD.
- Thêm nhãn nguồn cho ví dụ: "lượt 1, $t=1$: Nóng $\xrightarrow{\text{chậm},+1}$ Mát".

**L05-3-04 và L05-3-05:** dàn lại, giữ đủ hai trang.
- **L05-3-04:** định nghĩa và ví dụ. Chuyển khung "bootstrap, $t=1$" từ L05-3-05 sang đây. Thêm khung nhỏ "$t=0$: đọc $V(\text{Nóng})=0$ đang học, vẫn là bootstrap" để chặn hiểu lầm "bằng 0 thì không bootstrap". Trang này hiện còn nhiều khoảng trắng.
- **L05-3-05:** phi ví dụ (khung Quá nhiệt), rồi hai gạch tính chất đang nằm ở L05-3-04 ($\gamma=0$; trạng thái kết thúc), rồi dòng TD-Gammon.

**Phi ví dụ cho sai số TD.** Ghi ở chân L05-3-08: "Ở $t=2$, mục tiêu $19/8$ đọc giá trị Nóng vừa ghi; sai số $11/8$ đã trừ dự báo cũ 1." Dòng này cho thấy mục tiêu và sai số khác nhau khi dự báo cũ khác 0.

### 5.5. L05-3-06: thêm ý nghĩa và đối chứng ngay trong hình
**Tiêu chí:** Mạch dẫn dắt, Cân bằng trực giác–chứng minh.

- Thay dòng đầu bằng: "Ý nghĩa: TD chia sai số Monte Carlo thành từng phần và ghi mỗi phần ngay khi biết." Câu phải đổi thành nhãn ngắn trong hình, vì các cung "triệt tiêu" đã thể hiện lý do.
- Ghi chú "bảng chọn để kiểm" cạnh $(1;-5)$.
- **Thêm một lớp bấm cuối trong hình:** một hàng nhỏ "lượt 2, bảng đổi".
  - Khoanh $27/16$ (đọc ở $t=0$) và $113/64$ (trừ ở $t=1$), nối bằng cung đỏ ghi "không triệt tiêu: $-5/128$".
  - Số liệu đã kiểm: tổng sai số TD trực tuyến $=\tfrac5{32}-\tfrac{133}{128}-\tfrac{43}{32}=-\tfrac{285}{128}$; sai số Monte Carlo so với bảng đầu lượt $=-\tfrac12-\tfrac{27}{16}=-\tfrac{280}{128}$.
  - Ở lượt 1, không có tự chuyển nên tổng trực tuyến tình cờ đúng bằng $7/4$. Lượt 2 mới cho thấy giả thiết "bảng cố định" cần thiết. Lượt 2 nối thẳng với hàng "tự chuyển" ở L05-3-10.
- Các nhãn đều ngắn (≤ 5 âm tiết), nên không làm tăng số âm tiết.

### 5.6. L05-3-07: nối listing với định lý
**Tiêu chí:** Từ lý thuyết đến thuật toán.

Khối `<pre>` không tính âm tiết, nên chú thích ở đây gần như không tốn gì:
- Dòng 4 của CẬP-NHẬT-TD: `▷ n = N(s); 1/n thỏa Robbins–Monro, α hằng thì không`.
- Dòng 6 của TD(0): `▷ cắt ở L: mục tiêu vẫn đọc V(S_L)`.

Việc thu hẹp vùng tô hay tách dòng 6 chỉ là tinh chỉnh.

### 5.7. L05-3-08–09: bộ đếm và so sánh công bằng
**Tiêu chí:** Liên kết ví dụ–toán, Hiểu trực quan thuật toán.

- **Bộ đếm.** Thêm cột hẹp "$N(S_t)$" vào cả hai bảng. Số trong ô không tính âm tiết.
  - Lượt 1: $1,1,2,2$. Lượt 2: $3,4,3$.
  - Câu dẫn L05-3-08 thêm "bước hằng: dòng 4 bỏ qua $N$".
  - Sau lượt 2 có $N=(4;3)$, đúng là số mẫu mà mạch 4 dùng ($n=(4;3)$ ở L05-4-11).
- **Câu khoản phạt (L05-3-09).** Viết lại: "Khoản phạt −10 cuối lượt 1 đã hạ $V(\text{Nóng})$; ở $t=1$, mục tiêu đọc $-\tfrac{37}8$ nên Mát giảm."
- **Bảng sai số.**
  - Đổi tiêu đề thành "Khoảng cách $|V-v_\pi|$ sau hai lượt".
  - Thêm một hàng **TD(0), bước $1/N(s)$: 0,40; 1,06**. Tôi đã tính tay: lượt 1 cho $(\tfrac52;-4)$, lượt 2 cho $(\tfrac{29}{16};-6)$.
  - Với cùng quy tắc bước học, TD gần $v_\pi$ hơn ở Mát (0,40 so với 0,79) và xa hơn ở Nóng (1,06 so với 0,31). Bước hằng $\tfrac12$ làm Nóng xa thêm (2,37).
  - Hàng này tách được tác dụng của mục tiêu khỏi tác dụng của bước học, và vẫn giữ kết luận "không có phương pháp nào tốt hơn ở mọi ô".

### 5.8. L05-3-10: cài đặt
**Tiêu chí:** Trực quan hóa (nhẹ).

Ba hàng hình đã đủ ý. Có thể bỏ ba gạch đầu dòng lặp lại hình, thay bằng một dòng "Lưu ý: chỉ trạng thái kết thúc cố định bằng 0; ô bị cắt vẫn là ô đang học". Phần diện tích còn lại dùng để phóng to hình.

### 5.9. L05-3-11: trọng số và một dòng chứng minh
**Tiêu chí:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

- Thay dòng chú thích bằng: "$P_\pi(s'\mid s)$: xác suất sang $s'$ dưới $\pi$; từ Mát: về Mát $\tfrac12+\tfrac14=\tfrac34$, sang Nóng $\tfrac14$."
- Thêm một câu: "Trừ $v_\pi(s)=(T_\pi v_\pi)(s)$: phần thưởng triệt tiêu, còn sai số bảng ở trạng thái kế."
- Đổi nhãn hình thành "dự báo $V(\text{Mát})=0$" và "sai số TD trung bình".
- Thêm một nhãn trực giác ngắn: "Mát thấp, Nóng cao: bù nhau, còn $3/34$". Bảng 0 đoán thấp ở Mát ($0<\tfrac{24}{17}$) và cao ở Nóng ($0>-\tfrac{84}{17}$). Vì vậy $V=v_\pi$ chỉ là điều kiện đủ để mục tiêu không chệch.

Ước lượng tăng khoảng 10 âm tiết, vẫn dưới trần 40.

### 5.10. L05-3-12 và L05-3-15: một cây ba nhánh cho cả hai trang
**Tiêu chí:** Trực quan hóa, Cân bằng trực giác–chứng minh.

**L05-3-12**
- Ý tưởng chứng minh: "Khi biết $(R_{t+1},S_{t+1})$, tính Markov cho $\mathbb E[G_t\mid\cdot]=Y^*_t$; luật phương sai toàn phần tách hai phần."
- Ghi cạnh $28{,}902$: "phương sai lợi tức tại Nóng, tính từ mô hình như $3{,}882$".

**L05-3-15**
- Chia thành ba lượt bấm: (1) ba mục tiêu; (2) hai mômen; (3) lời giải.
- Lời giải thêm: "b, $1{,}35$, là phương sai khi bảng đúng: mục tiêu $\tfrac{29}{17},\tfrac{46}{17},-\tfrac8{17}$." Các số đã kiểm: trung bình $\tfrac{24}{17}$, phương sai $1{,}348$.
- Với cùng cây, chỉ nhánh thứ ba đổi từ $-\tfrac8{17}$ thành $-8$. Sinh viên thấy ngay nguồn của phương sai lớn, và phương án b không còn là phương án gây nhiễu vô nghĩa.

### 5.11. L05-3-13: khôi phục ví dụ và phi ví dụ của bước học (ưu tiên số 2)
**Tiêu chí:** Từ lý thuyết đến thuật toán, Cân bằng trực giác–chứng minh.

Trang có một công thức hiển thị nên còn chỗ cho công thức thứ hai. Công thức hiển thị không tính âm tiết.
- Ghi "Robbins–Monro" ở nhãn hai tổng.
- Công thức hiển thị thứ hai: $\alpha_n=\tfrac1n:\ \sum\tfrac1n=\infty,\ \sum\tfrac1{n^2}<\infty\ \text{(thỏa)};\qquad\alpha_n=\tfrac12:\ \sum\tfrac14=\infty\ \text{(vi phạm (2))}$.
- Đầu phần giả thiết thêm "Markov (giả thiết chung);".
- Ý tưởng chứng minh, mục 2: "$T_\pi$ co, điểm bất động duy nhất $v_\pi$: trung bình sai số TD bằng 0 ở mọi ô chỉ khi $V=v_\pi$."
- Ý nghĩa của $n$ để ở listing (5.6), không đặt trên trang này.

Cần kiểm lại bằng `deck_lint.py`, vì trang đang sát trần 50.

### 5.12. L05-3-14: sửa các hàng so sánh và câu nối
**Tiêu chí:** Ý đồ của mạch, Mạch dẫn dắt.

**Sửa các hàng**
- **Mục tiêu.** Ô TD đổi thành "bootstrap khi $S_{t+1}$ chưa kết thúc".
- **Phương sai.** Ô Monte Carlo đổi thành "$\mathrm{Var}(G_t\mid s)$". Ô TD đổi thành "≤ $\mathrm{Var}(G_t\mid s)$ khi $V=v_\pi$; bảng sai có thể lớn hơn".
- **Bước hằng $\alpha$.**
  - Ô Monte Carlo: "vi phạm (2): phương sai không về 0".
  - Ô TD: "vi phạm (2): không có bảo đảm hội tụ".
  - Hai ô này khớp với định lý vừa học và với L05-2-17.

**Câu cuối.** Đổi thành "Mỗi mục tiêu TD đọc bảng mà các chuyển trước vừa sửa, nên bảng cuối phụ thuộc thứ tự lượt." Câu này khớp nhãn giới hạn trên sơ đồ neo và mở thẳng sang con số 1,36 ở L05-4-01.

**Tùy chọn.** Trang "So sánh" có trần 80 kể cả khi có hình. Có thể thay hàng "Bước hằng" bằng một hình nhỏ: $V(\text{Mát})$ theo số lượt (mô phỏng trên xe đua), đường $\alpha=\tfrac12$ dao động quanh $\tfrac{24}{17}$, đường $1/N(s)$ thu hẹp dần về $\tfrac{24}{17}$. Đây là chỗ duy nhất trong mạch có thể vẽ quá trình hội tụ mà không vượt trần. Số liệu cần tác giả mô phỏng; tôi không chạy được.

### 5.13. L05-3-16: bài tập
**Tiêu chí:** Liên kết ví dụ–toán (nhẹ).

- Câu cuối đổi thành: "Giữ nguyên bảng dự báo; kiểm tổng năm sai số TD bằng sai số Monte Carlo lúc rời văn phòng." Sinh viên không cần nhớ số hiệu mệnh đề.
- Thêm vào câu đầu: "lượt hữu hạn, nên đẳng thức vẫn đúng với $\gamma=1$". Giả thiết chung ở L05-1-02 là $\gamma<1$.

---

## 6. Số liệu đã kiểm

- L05-3-08–09: bảy hàng đúng. Bảng sau lượt 1 là $(\tfrac{27}{16};-\tfrac{37}8)$, sau lượt 2 là $(\tfrac{93}{128};-\tfrac{117}{16})$. Khoảng cách tới $v_\pi$ là $0{,}685$ và $2{,}371$. Monte Carlo cho $0{,}787$ và $0{,}309$.
- L05-3-06: bốn tổng cột $-\tfrac32,\ \tfrac{13}4,\ -\tfrac38,\ -\tfrac58$; tổng $\tfrac34=\tfrac74-1$.
- L05-3-11: $\tfrac12[\tfrac34(-\tfrac{24}{17})+\tfrac14\cdot\tfrac{84}{17}]=\tfrac3{34}$.
- L05-3-12: tại Mát, $1{,}348+2{,}534=3{,}882$; tại Nóng, $26{,}853+2{,}049=28{,}902$. Hai số $3{,}882$ và $28{,}902$ thỏa hệ phân rã.
- L05-3-15: $\mathbb E Y=-1$, $\mathbb E Y^2=17{,}5$, phương sai $16{,}5$. Phương án a ($0{,}25$) là phương sai khi bảng bằng 0.
- Số mới dùng trong đề xuất:
  - TD với bước $1/N(s)$: bảng $(\tfrac{29}{16};-6)$, khoảng cách $0{,}40$ và $1{,}06$;
  - phần dư trực tuyến ở lượt 2: $-\tfrac5{128}$;
  - mục tiêu lý tưởng tại Mát: $\tfrac{29}{17},\tfrac{46}{17},-\tfrac8{17}$.

Không phát hiện lỗi số học trên mặt trang.

---

## 7. Thứ tự ưu tiên sửa

1. **L05-3-02:** đặt $3/2$ lên trục chung để sinh viên tự kể được vì sao TD hoạt động.
2. **L05-3-13, L05-3-07:** khôi phục ví dụ và phi ví dụ của bước học, thêm tên Robbins–Monro và Markov, nối $n$ với $N(s)$.
3. **L05-3-06:** thêm "Ý nghĩa" và đối chứng tự chuyển ở lượt 2 ngay trong hình.
4. **L05-3-09:** thêm hàng TD với bước $1/N(s)$, sửa câu khoản phạt, thêm cột $N$.
5. **L05-3-11, L05-3-12, L05-3-15:** thêm trọng số, dòng trừ hai phương trình Bellman, vai trò Markov, và lời giải dùng phương án b.
6. **L05-3-14, L05-3-00, L05-3-01:** sửa các hàng so sánh, câu nối, cụm "giảm đủ chậm" và nhãn lợi tức.

Mọi đề xuất giữ nguyên 17 trang và không thêm ví dụ tính tay thứ hai.

---

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba câu dưới đây là câu hỏi đối chiếu, không tính vào điểm.

1. **Giả thiết của định lý hội tụ (L05-3-13).** Đề bài liệt kê giả thiết theo ghi chú: "lượt kết thúc, tính Markov, điều kiện bước học". Nếu định lý trong ghi chú đòi lượt kết thúc, nó mâu thuẫn với điểm bán chính của mạch: L05-3-00 nói "kể cả khi lượt không kết thúc", và L05-3-01 dùng ví dụ $\pi_1$ cắt ở $L$. Với $\gamma<1$ và mọi ô được ghi vô hạn lần, TD(0) dạng bảng hội tụ mà không cần lượt kết thúc. Tác giả muốn giữ phiên bản nào, để mặt trang và ghi chú khớp nhau?
2. **"Mệnh đề 05.17" (L05-3-06, L05-3-16)** và "Mệnh đề 05.4" ở mạch 2 dùng số hiệu của ghi chú. Số hiệu này có bị coi là "huy hiệu số" không? Nếu giữ, nên đánh số cả mệnh đề ở L05-3-11 cho thống nhất.
3. **Câu nối cuối L05-3-14.** Tác giả muốn mạch 4 mở bằng giới hạn "mỗi mẫu chỉ dùng một lần" hay "phụ thuộc thứ tự lượt"? Sơ đồ neo hiện dùng cách thứ hai.

---

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: L05-3-01 cho thấy rõ vì sao cần TD, nhưng nhãn "không có lợi tức nào" gây hiểu lầm, L05-3-06 chưa nói vì sao có mặt, và câu nối ở L05-3-14 lệch với giới hạn mà mạch 4 dùng. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước khớp listing và chạy tay, nhưng lý do mẫu một bước dẫn tới $v_\pi$ chỉ có ở công thức (L05-3-11, L05-3-13); L05-3-02 chưa nối mục tiêu 2 với trung bình 3/2; vai trò của $N$ và bước học chưa rõ. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự đã đúng (L05-3-06 sau phần cài đặt, L05-3-15 sát định lý phương sai), còn chỗ chuyển L05-3-10 → L05-3-06 thiếu lý do và câu nối L05-3-14 → L05-4-01 lệch giới hạn. |
| Trực quan hóa | 8,5 | Mốc 8: các hình ở L05-3-01, 02, 05, 06, 10, 11, 12, 15 mang ý chính, còn L05-3-04 và quá trình hội tụ ở L05-3-13 chỉ có chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: các công thức chính đều có dòng thay số, còn trọng số 3/4 ở L05-3-11, số 28,902 ở L05-3-12 và nguồn phần thưởng ở L05-3-03 chưa có nghĩa trên trang; L05-3-13 không có dòng thay số nào. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: L05-3-06 và L05-3-12 có cả trực giác lẫn lý do, nhưng ví dụ và phi ví dụ bước học đã bị bỏ khỏi mạch (thoái lùi) và công thức độ chệch ở L05-3-11 thiếu dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng mục tiêu, sai số và điểm cắt gắn với L05-3-02–05 và L05-3-10, nhưng dòng chọn $\alpha$ của listing không gắn với điều kiện Robbins–Monro ở đâu trong mạch. |
