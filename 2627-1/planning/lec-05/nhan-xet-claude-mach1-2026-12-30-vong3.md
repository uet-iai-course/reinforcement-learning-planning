# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 05", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `122b273`; 10 trang (L05-1-01, L05-1-02, L05-1-03, L05-1-04, L05-1-05, L05-1-06, L05-1-07, L05-1-08, L05-1-09, L05-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach1-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét bản chỉnh sửa: Bài 05, mạch 1 (L05-1-01 đến L05-1-10)

Tôi đã đọc 10 ảnh trang, `mach.md` (để đọc đúng công thức), `nhan-xet-truoc.md` và `cac-mach-khac.md`. Tôi tự tính lại mọi con số trong mạch: $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$, nghiệm mô hình đếm $(-\tfrac{10}{13};-\tfrac{84}{13})$, sai số $\tfrac{482}{221}\approx2{,}18$. Cả ba đều đúng.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 04, muốn tính giá trị của một chính sách thì mỗi lượt quét phải đọc hàm động lực $p$ ở mọi trạng thái. Bây giờ $p$ bị che. Em chỉ có vài lượt xe chạy theo chính sách chọn đều, và vẫn phải ước lượng bảng $V\approx v_\pi$ cho Mát và Nóng. Mạch đi theo thứ tự sau:
- nhắc lại lợi tức và phương trình Bellman;
- phát biểu bài toán;
- che xác suất chuyển của xe đua và cho hai lượt;
- thử cách dễ nghĩ ra nhất: đếm tần suất để dựng lại mô hình rồi giải hệ Bellman, được nghiệm sai 2,18 ở Mát;
- xem ba ứng dụng;
- dừng ở câu hỏi "ước lượng giá trị thế nào".

Có hai chỗ em không tự trả lời được:
- Mô hình đếm chỉ dùng hai lượt và không cần ai cho $p$. Vậy nó đã giải xong bài toán ở L05-1-05 chưa? Nó có phải phương pháp "phi mô hình" không? **Không rút ra được từ trang chiếu (L05-1-05, L05-1-08).**
- Nhãn "tần suất có thể sai" trên L05-1-04 dẫn thẳng sang Monte Carlo. Nhưng Monte Carlo cũng chỉ dùng đúng hai lượt ấy, vậy vì sao nó khắc phục được? **Không rút ra được từ trang chiếu (L05-1-04).** Ngoài ra, lúc đọc L05-1-04 em chưa biết "tần suất" là tần suất của cái gì.

### 2. Các phương pháp xuất hiện

**Đánh giá chính sách lặp, nhắc lại (L05-1-02, L05-1-05)**
- *Ý tưởng:* lặp lại phép thay giá trị bằng "thưởng trước mắt cộng giá trị kế tiếp đã chiết khấu", lấy trung bình theo xác suất.
- *Các bước:* với mỗi trạng thái, xét các hành động mà chính sách chọn và các nơi xe có thể đến, cộng thưởng với nửa giá trị nơi đến, lấy trung bình theo xác suất, rồi quét lại.
- *Vì sao không dùng được nữa:* phép lấy trung bình cần $p$, mà $p$ đã bị che.
- *Chỗ thiếu:* trang chỉ ghi "Mỗi lượt quét của Bài 04". Tên thuật toán không có. Chữ "lượt quét" (một lần quét bảng) lại trùng chữ "lượt" (một lần xe chạy) ở dòng ngay dưới. Muốn phân biệt hai nghĩa, em phải nhớ lại Bài 04: **không rút ra được từ trang chiếu (L05-1-05).**

**Mô hình đếm (L05-1-07, L05-1-08)**
- *Ý tưởng:* đếm trong các lượt xem từ mỗi trạng thái xe đi đâu và nhận bao nhiêu thưởng, coi tỉ lệ đếm được là xác suất thật, rồi giải Bellman như ở Bài 04.
- *Các bước:*
  1. Gom bảy chuyển theo trạng thái xuất phát: bốn chuyển rời Mát, ba chuyển rời Nóng.
  2. Rời Mát có ba lần sang Nóng, một lần về Mát. Thưởng là 2, 2, 1, 2, trung bình 7/4.
  3. Rời Nóng có một lần về Mát, hai lần vào Quá nhiệt. Thưởng trung bình là −19/3.
  4. Viết cho mỗi trạng thái: giá trị bằng thưởng trung bình cộng nửa giá trị trung bình của nơi đến. Quá nhiệt góp 0 vì đó là trạng thái kết thúc.
  5. Hai giá trị phụ thuộc nhau, nên giải đồng thời hai phương trình.
  6. So nghiệm với giá trị đúng.
- *Vì sao giải được bài toán:* mọi số cần để lập hệ đều đếm được từ hai lượt.
- *Khác Bài 04 ở đâu:* xác suất và thưởng trung bình là số ước lượng, không phải số được cho.
- *Chỗ thiếu:*
  - Hình ghi "xác suất thật: 1/4" ngay sau khi L05-1-06 đã che xác suất này. Em không biết 1/4 lấy từ đâu: **không rút ra được từ trang chiếu (L05-1-06, L05-1-08).**
  - Câu "sai 2,18 vì tần suất 3/4 quá cao" là một khẳng định nhân quả, nhưng trang không cho cách kiểm. Thưởng trung bình 7/4 cũng có thể lệch. **Không rút ra được từ trang chiếu (L05-1-08).**

**Monte Carlo lần ghé đầu tiên, TD(0), cập nhật theo lô (xem trước ở L05-1-03, L05-1-04, L05-1-09)**
- *Monte Carlo:* ô sơ đồ ghi "trung bình lợi tức", L05-1-09 ghi "mục tiêu là kết quả cuối ván". Em đoán được là chờ hết lượt rồi lấy trung bình lợi tức. Em không biết "lần ghé" là gì, và cũng không biết vì sao chỉ lấy lần đầu: **không rút ra được từ trang chiếu (L05-1-03, L05-1-04).**
- *TD(0):* ô sơ đồ ghi "cập nhật mỗi chuyển", L05-1-09 ghi "mục tiêu đọc giá trị thế cờ kế tiếp". Em hình dung được TD dùng dự báo của bước sau. Ô TD-Gammon lại ghi "TD(λ)" mà không giải thích: **không rút ra được từ trang chiếu (L05-1-09).**
- *Cập nhật theo lô:* sơ đồ chỉ ghi "quét lại dữ liệu" và "phụ thuộc thứ tự lượt". Em không đoán được thao tác nào thay đổi, cũng không biết "hai nghiệm" ở mục tiêu 5 là gì: **không rút ra được từ trang chiếu (L05-1-03, L05-1-04).** Với mạch mở đầu thì mức này chấp nhận được.

### 3. Các công thức chính

**Lợi tức và giá trị (L05-1-02).** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$.
- $R_{t+1}$ là thưởng vừa nhận.
- $\gamma G_{t+1}$ là phần còn lại của lượt, nhân hệ số giảm $\gamma$.
- $G_T=0$ cho phép tính ngược từ cuối lượt.
- $v_\pi(s)$ là trung bình lợi tức khi xuất phát ở $s$ và đi theo $\pi$.

Mạch 1 không có dòng thay số. Em tự tính được trên lượt 1 ở L05-1-07: $G_3=-10$, rồi $G_2=2+\tfrac12(-10)=-3$. Vì trang này chỉ nhắc lại nên thiếu dòng thay số là chấp nhận được.

**Phương trình Bellman (L05-1-02).** $v_\pi(s)=\mathbb E_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]=(T_\pi v_\pi)(s)$. Em hiểu đây là phép thay phần đuôi của lợi tức bằng giá trị trung bình của trạng thái kế. Có hai điểm trang không nói:
- Kỳ vọng lấy theo cả $\pi$ (chọn hành động) lẫn $p$ (chuyển trạng thái); trang chỉ ghi "theo $p$".
- $T_\pi$ tên là gì, làm gì: **không rút ra được từ trang chiếu (L05-1-02).**

Ký hiệu $V$ xuất hiện ở dòng "Ký hiệu" ($V=0$ khi kết thúc) trước khi được giới thiệu là bảng ước lượng ở L05-1-05.

**Đầu ra (L05-1-05).** $V\approx v_\pi$: bảng do tác tử tính, xấp xỉ giá trị thật ở các trạng thái không kết thúc. Đọc được.

**Giá trị đúng (L05-1-06).** $(\tfrac{24}{17};-\tfrac{84}{17})$. Em biết đây là mốc chỉ dùng để so sánh. Em không biết nó được tính bằng gì, khi $p$ đã bị che: **không rút ra được từ trang chiếu (L05-1-06).**

**Mô hình đếm (L05-1-08).** $\hat V=\hat r+\gamma\hat p\hat V$.
- $\hat r$ là thưởng trung bình khi rời mỗi trạng thái.
- $\hat p$ là tỉ lệ đi đến từng nơi.
- $\hat p\hat V$ là giá trị trung bình của nơi đến tính theo tỉ lệ đó.

Dòng thay số đầy đủ: $\hat V(\mathrm M)=\tfrac74+\tfrac12[\tfrac14\hat V(\mathrm M)+\tfrac34\hat V(\mathrm N)]$. Em nối được từng hệ số với bốn ô "từ Mát" trên hình, giải ra $-\tfrac{10}{13}$ và tự kiểm được $|-\tfrac{10}{13}-\tfrac{24}{17}|\approx2{,}18$. Nhờ màu (cam cho thưởng, xanh lam cho $\gamma$, xanh lục cho giá trị) em thấy công thức này có dạng Bellman ở L05-1-02. Câu "đây là Bellman với $p$ thay bằng $\hat p$" thì không có trên trang.

---

## 1. Đối chiếu với nhận xét trước

Tôi so mặt trang hiện tại với mô tả trong `nhan-xet-truoc.md`. Thay đổi thấy được rất ít: tiêu đề L05-1-08 nay ghi rõ vai trò mốc và hai thao tác "dựng mô hình đếm rồi giải hệ". Gần như mọi mục ưu tiên khác vẫn giữ nguyên.

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| 2.1 Đổi nhãn "tần suất có thể sai", đổi nhãn khối Monte Carlo và khối lô | L05-1-04 | **Chưa làm** | Vẫn là chỗ chuyển thiếu lý do lớn nhất. |
| 2.1 Đưa vai trò mốc lên đầu L05-1-08 | L05-1-08 | **Làm một phần** | Tiêu đề đã nói "Mốc so sánh". Câu kết vẫn ở lượt bấm cuối và vẫn gán sai số cho riêng tần suất 3/4. |
| 2.2 Hình đối chiếu Bài 04 với Bài 05, rút gọn tiêu đề | L05-1-05 | **Chưa làm** | Trang vẫn chỉ có ba dòng chữ. Tiêu đề vẫn chiếm hai dòng. |
| 2.3 Phân biệt bài toán không được cho mô hình với phương pháp không dựng mô hình | L05-1-05, L05-1-08 | **Làm một phần** | Tiêu đề L05-1-08 có chữ "dựng mô hình đếm". Chưa có câu nào nói phương pháp phi mô hình thì *không* dựng $\hat p$. |
| 2.4a Nguồn của "xác suất thật" | L05-1-08 | **Chưa làm** | |
| 2.4b Thưởng trung bình cũng lệch | L05-1-08 | **Chưa làm** | |
| 2.4c Thứ tự lượt bấm (hình đếm → hệ → nghiệm) | L05-1-08 | **Chưa làm** | Trục giá trị, gồm cả nghiệm $-\tfrac{10}{13}$, hiện ngay từ đầu, trước khi hệ phương trình xuất hiện. |
| 2.5 Gọi tên $T_\pi$, nêu kỳ vọng theo cả $\pi$ và $p$, phạm vi giả thiết | L05-1-02 | **Chưa làm** | |
| 2.6 Gọi tên đối tượng trong mục tiêu | L05-1-03 | **Chưa làm** | |
| 2.7 Ghi ½ một lần cho mỗi hành động, bỏ câu trùng tiêu đề, $\gamma$ trên một dòng, nguồn giá trị đúng | L05-1-06 | **Chưa làm** | Ảnh vẫn tách "$\gamma=$" và "½" ra hai dòng. |
| 2.7 Lượt bấm tô bốn chuyển rời Mát | L05-1-07 | **Chưa làm** | Ưu tiên thấp, vì L05-1-08 đã trả lời bằng hình. |
| 2.8 Nguồn AlphaGo, bỏ TD(λ), sửa "ô gộp, mất Markov", nói rõ tên ứng dụng | L05-1-09 | **Chưa làm** | Hai câu dưới bảng đã nêu đúng phân biệt *chính sách cố định / đổi chính sách khi học*. Nên giữ ý này. |

Những chỗ đã tốt và nên giữ:
- Bìa một dòng, không có luận điểm.
- L05-1-10 đúng NT11.
- Câu hỏi đếm ở L05-1-07 khớp với hình đếm ở L05-1-08.
- Mốc 2,18 được dùng lại đúng chỗ ở L05-2-12 (Monte Carlo sai 0,79) và L05-4-09 (TD theo lô sai 2,181). Như vậy mốc ở mạch 1 chính là nghiệm TD theo lô của mạch 4. Đây là một vòng khép rất đẹp.

---

## 2. Điểm cần sửa, theo thứ tự ưu tiên

### 2.1 Biến mô hình đếm thành phi ví dụ của "phương pháp phi mô hình"

**Trang:** L05-1-05, L05-1-08, L05-1-04.
**Tiêu chí:** Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

Hiện mạch có ba chỗ chưa khớp:
- Bài toán ở L05-1-05 chỉ đòi "không có $p$". Mô hình đếm thỏa đúng điều đó, nên sinh viên có lý do để nghĩ bài toán đã được giải xong.
- Khung khái niệm "định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế" đang thiếu phi ví dụ.
- L05-1-08 là một trang mang dáng phương pháp, nằm giữa ví dụ và ứng dụng, nên lệch trình tự.

Cả ba sửa được bằng một cách, không thêm trang:

- **L05-1-05.** Thêm một câu định nghĩa: "Phương pháp phi mô hình cập nhật $V$ thẳng từ các lượt, không dựng lại $p$." Đây là định nghĩa có hai thuộc tính: dùng lượt, và không dựng mô hình.
- **L05-1-08.** Đổi tiêu đề thành "Phi ví dụ: dựng mô hình đếm rồi giải hệ". Mạch 2 đã dùng kiểu tiêu đề "…: ví dụ và phi ví dụ", nên cách đặt này nhất quán. Mô hình đếm dùng cùng dữ liệu, cho cùng đầu ra, nhưng vi phạm đúng một thuộc tính là dựng $\hat p$. Khi đó trang thuộc nhóm "ví dụ" của khung, và trình tự bài toán → ví dụ (L05-1-06 đến L05-1-08) → ứng dụng (L05-1-09) trở lại đúng NT-RL-14. Vai trò "mốc" giữ ở câu kết.
- **L05-1-04.** Thay nhãn nét đứt dưới mũi tên đầu tiên "tần suất có thể sai" bằng "phải dựng $\hat p$ rồi giải hệ". Có ba lý do:
  - Lúc đọc L05-1-04, sinh viên chưa gặp "tần suất".
  - Nhãn mới nêu một khác biệt cấu trúc mà Monte Carlo bỏ đi, không phải một khẳng định về chất lượng.
  - Nhãn cũ ngầm nói "Monte Carlo sửa được lỗi tần suất". Vì mô hình đếm chính là nghiệm TD theo lô (L05-4-08), điều đó tương đương khẳng định "Monte Carlo hơn TD" mà không kèm điều kiện, ngược với ví dụ A–B ở L05-4-10.

  Nên bỏ thêm nhãn "mạch 1"… "mạch 5" dưới các khối, vì danh sách bên dưới đã đánh số và các nhãn này gần với huy hiệu số.

### 2.2 L05-1-08: lượt bấm, quan hệ với Bellman, và kiểm được câu "vì tần suất ¾"

**Tiêu chí:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Trực quan hóa.

- **Dòng chữ bên phải.** Thay bằng: "Mô hình đếm thay $p$ bằng tần suất $\hat p$, phần thưởng bằng trung bình $\hat r$ trong phương trình Bellman, rồi giải:". Câu này nói rõ quan hệ tổng quát–riêng: hệ của mô hình đếm là phương trình Bellman ở L05-1-02 với mô hình ước lượng.
- **Thứ tự lượt bấm.**
  - Ban đầu chỉ hiện hai dải "từ Mát", "từ Nóng" kèm tần suất và thưởng trung bình.
  - Bấm 1: hiện hệ phương trình.
  - Bấm 2: hiện trục "Giá trị hai trạng thái" cùng các nhãn "xác suất thật", tô xám, có chú thích "từ mô hình thật, chỉ để đối chiếu: chọn nhanh ½, rồi sang Nóng ½".
  - Bấm 3: hiện câu kết.

  Như vậy nghiệm không hiện trước hệ, và nguồn của 1/4 có trên trang.
- **Câu kết.** Viết thành: "Trên hai lượt này, nghiệm Mát sai 2,18; chỉ thay ¾ bằng ¼ thật thì còn sai 0,17." Tôi đã tính: giữ nguyên các ước lượng khác, thay $\hat p(\mathrm M\to\mathrm N)=\tfrac14$ thì $\hat V(\mathrm M)=\tfrac{46}{29}\approx1{,}59$, cách $\tfrac{24}{17}$ khoảng 0,17. Dòng này biến chữ "vì" thành một điều sinh viên kiểm được, và cho trực giác: xe bị ước lượng là vào Nóng quá thường, mà Nóng có giá trị âm lớn, nên Mát bị kéo xuống dù thưởng trung bình 7/4 *cao hơn* 3/2 thật. Cụm "trên hai lượt này" giữ mốc ở mức một kết quả của dữ liệu, không thành kết luận chung.
- **Hình.** Thêm một ngoặc nhỏ giữa hai chấm Mát trên trục, ghi "2,18", để con số gắn với khoảng cách nhìn thấy.
- **Mật độ.** Ước đếm sau sửa khoảng 36–38 âm tiết. Tôi bỏ cụm "Mốc cho các phương pháp sau" vì tiêu đề và L05-2-01 đã gánh ý này.

### 2.3 L05-1-05: vẽ quan hệ Bài 04 với Bài 05

**Tiêu chí:** Trực quan hóa, Ý đồ của mạch.

Hình đề xuất gồm hai hàng cùng cấu trúc, đều kết thúc ở một bảng hai ô Mát, Nóng:
- **Hàng trên, nền xám**, nhãn "Đánh giá chính sách lặp (Bài 04)": ô "$\pi$" và ô "$p$ ở mọi trạng thái" → hộp "quét: kỳ vọng theo $\pi$ và $p$" → bảng $v_\pi$.
- **Hàng dưới, nền xanh nhạt**, nhãn "Dự đoán phi mô hình": ô "$\pi$" và hai dải lượt thu nhỏ, ô $p$ gạch chéo ghi "bị che" → hộp "?" → bảng $V$ với hai ô trống.
- Một ngoặc nối hai bảng, ghi "cùng chính sách, cùng đích $v_\pi$".

Chữ còn lại: câu định nghĩa ở mục 2.1, dòng "Đầu vào", dòng "Đầu ra". Thay "Mỗi lượt quét của Bài 04" bằng tên "đánh giá chính sách lặp" để tách nghĩa "lượt quét" khỏi "lượt" của xe. Rút tiêu đề còn "Dự đoán phi mô hình (model-free prediction)" cho vừa một dòng.

### 2.4 L05-1-06: nguồn giá trị đúng, phần thưởng đang lộ, và bố cục

**Tiêu chí:** Liên kết ví dụ–toán, Trực quan hóa.

- **Nguồn giá trị đúng.** Thay câu bằng: "Giá trị đúng, tính bằng đánh giá chính sách lặp với $p$ thật, chỉ để so sánh: …". Bỏ câu "Xe đua của Bài 02–04, nay xác suất chuyển bị che", vì câu này trùng tiêu đề. Ước đếm hiện tại khoảng 41–46 âm tiết nếu tính các chú giải dài của hình, nên bỏ câu này cũng giúp xuống dưới trần 40.
- **Phần thưởng đang lộ.** Hình vẫn ghi +1, +2, −10 trên từng cạnh, trong khi L05-1-08 phải *ước lượng* thưởng trung bình $\hat r(\mathrm M)=\tfrac74$. Một sinh viên cẩn thận sẽ hỏi: nếu đã biết thưởng của từng hành động và $\pi$ chọn đều, sao không tính thẳng $\tfrac32$? Cách sửa: tô xám các phần thưởng và thêm chú giải "tác tử chỉ thấy phần thưởng trong các lượt", hoặc thay chúng bằng "?" như xác suất.
- **Xác suất chọn ½.** Ghi ½ một lần cho mỗi hành động, đặt trước một chấm phân nhánh. Hiện cạnh "nhanh" rời Mát mang ½ ở cả hai nhánh kết quả, dễ khiến người mới cộng thành 1.
- **Bố cục.** Đặt "$\gamma=\tfrac12$" trên một dòng riêng.

### 2.5 L05-1-09: nguồn, tên gọi, mật độ

**Tiêu chí:** Mạch dẫn dắt (bước "ứng dụng có nguồn"), Trực quan hóa.

- **Nguồn.** Ô "AlphaGo (2016), 30 triệu thế cờ, mỗi ván một thế" là số liệu của Silver và cộng sự (2016). Trang tài liệu tham khảo L05-5-07 lại dẫn Silver và cộng sự (2017), AlphaGo Zero. Ghi nguồn đầy đủ ngay trong ô, ví dụ "Silver và cộng sự, 2016", và đồng bộ trang tài liệu tham khảo.
- **Tên ứng dụng.** Viết "AlphaGo (cờ vây)", "TD-Gammon (backgammon)", "Lunar Lander (mô phỏng tàu đáp, bài thực hành)".
- **Ký hiệu và cụm cụt.**
  - Bỏ "TD(λ)", chỉ giữ "mục tiêu TD".
  - "mỗi ván một thế" → "mỗi ván lấy một thế".
  - "ô gộp, mất Markov" → "ô gộp có thể mất Markov".
- **Hình thay cho cột chữ "Mục tiêu".** Thay cột chữ bằng hai hình nhỏ:
  - AlphaGo: một dải thế cờ, mũi tên cong từ ô "thắng/thua cuối ván" về thế được khoanh.
  - TD-Gammon: hai thế liền nhau, mũi tên ngắn từ "dự báo thế kế" về thế hiện tại.
  - Lunar Lander: cả hai mũi tên.

  Hai hình này báo trước đúng hình dạng của L05-3-01 (Monte Carlo chờ hết lượt, TD cập nhật mỗi chuyển).
- **Mật độ.** Khi đó gộp hai câu dưới bảng thành một: "AlphaGo đánh giá một chính sách cố định; TD-Gammon đổi chính sách khi học." Ước đếm hiện tại khoảng 65–70 âm tiết, vì nhãn trong hình dài hơn 5 âm tiết đều tính. Trang này không thuộc nhóm được trần 80, nên cần rút mạnh.

### 2.6 L05-1-02 và L05-1-03: gọi đúng tên

**Tiêu chí:** Liên kết ví dụ–toán, Ý đồ của mạch.

**L05-1-02**
- "Nhắc lại: lợi tức tính ngược; Bellman lấy kỳ vọng theo $\pi$ và $p$; $T_\pi$: toán tử Bellman."
- "Ký hiệu: … bảng ước lượng $V$, bằng 0 ở trạng thái kết thúc."
- Giả thiết: giữ như hiện có, thêm "$\gamma=1$ chỉ khi lượt kết thúc chắc chắn". Lý do: bài tập L05-3-16 và ví dụ A–B ở L05-4-10 dùng $\gamma=1$, trái với "$\gamma\in[0,1)$" đang ghi.
- Không đưa "lượt kết thúc" thành giả thiết chung, vì L05-3-01 cố ý dùng chính sách $\pi_1$ có lượt không kết thúc. Điều kiện này để ở trang hội tụ của Monte Carlo (L05-2-14), như hiện nay.

**L05-1-03**
- Mục 4: "… của Monte Carlo và TD(0)".
- Mục 5: "Giải thích hai nghiệm theo lô của Monte Carlo và TD".
- Mục 1: thêm "(visit)" sau "lần ghé".

---

## 3. Kiểm trình tự NT-RL-14 theo mười bước

Bài có một bài toán, năm mạch, 72 trang (10 + 21 + 17 + 16 + 8), đã chạm trần. Mọi đề xuất ở trên chỉ sửa trong các trang hiện có.

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán (giới hạn Bài 04, đầu vào/đầu ra) | L05-1-05 | Đạt nội dung. Thiếu tên "đánh giá chính sách lặp" và định nghĩa phương pháp phi mô hình (mục 2.1, 2.3). |
| 2. Ví dụ chung (xe đua, chọn đều, $\gamma=\tfrac12$) | L05-1-06, L05-1-07 | Đạt. Hai lượt có tự chuyển và ghé lại, được dùng xuyên bài. |
| 2′. Trang mốc mô hình đếm | L05-1-08 | **Lệch trình tự (trừ Mạch dẫn dắt):** một trang dáng phương pháp chen giữa ví dụ và ứng dụng. Sửa bằng mục 2.1. |
| 3. Ứng dụng có nguồn | L05-1-09 | Đạt một phần: nguồn AlphaGo không khớp tài liệu tham khảo, tên ứng dụng chưa giải thích. |
| 4. Tính chất | L05-2-01 đến L05-2-05 | Đạt. Có Mệnh đề 05.4, trực quan và ý tưởng chứng minh. |
| 5. Ý tưởng và một cập nhật tính tay | L05-2-06 đến L05-2-09 | Đạt. $\alpha_n=1/n$ được nêu là trường hợp riêng ở L05-2-08. |
| 6. Listing có hàm con | L05-2-10 | Đạt. |
| 7. Chạy tay hiện dần | L05-2-11, L05-2-12 | Đạt. |
| 8. Cài đặt | L05-2-13 | Đạt, không có mã. |
| 9. Đánh giá | L05-2-14 đến L05-2-18 | Đạt: không chệch, hội tụ, phương sai (389 lượt), bước hằng, chi phí. |
| 10. Cải tiến và bài tập | L05-3-01 đến L05-4-15 | TD(0): giới hạn có số (0 cập nhật dưới $\pi_1$), ý tưởng, dòng đổi tô màu, chạy tay, độ chệch, phương sai, hội tụ. Theo lô: lệch 1,36, có listing, chạy tay, hai nghiệm, điều kiện bước học, ví dụ xe đua (TD theo lô xa $v_\pi$ hơn) và A–B (chiều ngược lại). Câu hỏi có ở cả bốn mạch nội dung. Bài tập tổng hợp có lời giải ở L05-4-13 đến L05-4-15. |

Điểm trừ trình tự trong phần được chấm nằm ở L05-1-08 (vị trí) và L05-1-04 (lý do chuyển sang Monte Carlo).

---

## 4. Kiểm yêu cầu chung

- **Khung khái niệm.** Hiện có định nghĩa (L05-1-05), ví dụ (L05-1-06, L05-1-07) và liên hệ thực tế (L05-1-09), còn thiếu phi ví dụ. Mục 2.1 lấp chỗ này bằng chính mô hình đếm, vi phạm đúng một thuộc tính. Tính chất nằm ở L05-2-01, đúng NT-RL-14.
- **Quan hệ tổng quát–riêng.** Có hai quan hệ cần nói bằng lời:
  - dự đoán phi mô hình vẫn là đánh giá chính sách, chỉ khác thông tin được dùng (mục 2.3);
  - hệ của mô hình đếm là Bellman với $(\hat p,\hat r)$ (mục 2.2).
- **Tên chưa giải thích ở lần dùng đầu:**
  - $T_\pi$ và $V$ ở L05-1-02;
  - "lần ghé" ở L05-1-03;
  - "tần suất" ở L05-1-04;
  - TD(λ), AlphaGo, TD-Gammon, Lunar Lander ở L05-1-09.
- **Cụm cụt:** "mỗi ván một thế", "ô gộp, mất Markov" ở L05-1-09; câu đầu L05-1-06.
- **Ranh giới Bài 02–04.** L05-1-02 chỉ nhắc lại, không định nghĩa lại, nên đạt. Nhãn ở L05-1-04 ngầm so sánh chất lượng không kèm điều kiện (mục 2.1).
- **Mật độ (ước đếm, cần chạy `deck_lint.py` để xác nhận):**
  - L05-1-06: khoảng 41–46 âm tiết, có thể vượt trần;
  - L05-1-09: khoảng 65–70, nhiều khả năng vượt trần 40;
  - L05-1-08: khoảng 35;
  - các trang khác dưới 35.
- **Giới hạn công thức và ký hiệu.** Mọi trang có tối đa 2 công thức hiển thị và 4 ký hiệu nội dòng.

---

## Câu hỏi cho tác giả

1. **L05-1-08.** Nếu coi mô hình đếm là *khái niệm mới* của mạch 1, khung năm bước đầy đủ cần thêm trang, mà bài đã ở trần 72. Tác giả có đồng ý coi nó là phi ví dụ thuộc nhóm "ví dụ" như đề xuất 2.1, để không đòi khung riêng không? Định nghĩa đầy đủ đã có ở L05-4-08 ("ước lượng tương đương chắc chắn").
2. **L05-1-01 đến L05-1-10.** Bộ đếm trang "1 . k" ở góc dưới phải là thành phần điều hướng của trình chiếu hay thuộc diện "huy hiệu số"? Câu hỏi này đã nêu ở vòng trước và chưa có trả lời. Tôi không tính vào điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: L05-1-05 và L05-1-10 cho thấy vấn đề và lý do cần giải. Còn phải đoán mô hình đếm có giải xong bài toán không, và vì sao rời nó (L05-1-04, L05-1-08). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: sinh viên tự kể và tự giải được mô hình đếm. Bước chuyển then chốt sang Monte Carlo chỉ dựa vào nhãn "tần suất có thể sai", không rút ra được từ trang (L05-1-04). |
| Mạch dẫn dắt | 7,5 | Mốc 7–8: L05-1-04 chuyển sang Monte Carlo không có lý do đúng, L05-1-08 dáng phương pháp chen trước ứng dụng, lệch NT-RL-14. |
| Trực quan hóa | 8 | Mốc 8: đồ thị xe đua, hình đếm và trục giá trị mang được ý chính. L05-1-05 vẫn chỉ có chữ, L05-1-08 hiện nghiệm trước hệ, L05-1-09 là bảng chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: hệ mô hình đếm truy được về từng chuyển, có dòng thay số. "Xác suất thật" (L05-1-08) và giá trị đúng (L05-1-06) chưa có nguồn trên trang, $T_\pi$ chưa có tên. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: có hệ đầy đủ và hình so sánh. Câu nhân quả "sai vì tần suất ¾" chưa có dòng kiểm (thay ¼ thì sai 0,17), phần thưởng lộ trên L05-1-06 mâu thuẫn ngầm với việc ước lượng $\hat r$. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: qua màu và dạng hệ, sinh viên thấy Bellman ở L05-1-02 sinh ra mô hình đếm. Câu "thay $p$ bằng $\hat p$" chưa có, nhãn L05-1-04 không gắn với tính chất nào dẫn tới Monte Carlo. |
