# Nhận xét của Claude CLI (thay Codex): mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `a192161`; 16 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-08, L05-4-09, L05-4-10, L05-4-11, L05-4-12, L05-4-13, L05-4-14, L05-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach4-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,21).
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

Căn cứ: 16 ảnh trong `trang/`, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Mọi số trên mặt trang đều được tính lại bằng phân số: TD trực tuyến theo hai thứ tự, hai lượt quét TD và hai lượt quét Monte Carlo, ba nghiệm theo lô, phép thế ra −9/64, hệ số 13/16, các điểm của đồ thị α = ½ và toàn bộ lời giải ba lượt. **Không tìm thấy lỗi số nào.**

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em chỉ có hai lượt xe đua. Nếu chạy TD(0) trực tuyến trên hai lượt này, chỉ cần đảo thứ tự hai lượt là giá trị Nóng đã lệch 1,36 (L05-4-01). Dữ liệu không đổi mà kết quả lại đổi theo một lựa chọn tùy ý, nên cần một cách dùng lại dữ liệu cố định mà không phụ thuộc thứ tự. Mạch đi từ ý tưởng "giữ bảng cố định trong một lượt quét" (L05-4-02) tới thuật toán và hai lượt chạy tay (L05-4-04 đến 06). Sau đó mạch tìm xem quét mãi thì bảng dừng ở đâu: trung bình mẫu với mục tiêu Monte Carlo, nghiệm mô hình đếm với mục tiêu TD (L05-4-07, 08). Cuối cùng mạch so hai đích này với v_π (L05-4-09, 10) và nêu bước học nào thì việc quét hội tụ (L05-4-11, 12).

Chỗ thiếu: **vì sao phải quét nhiều lần** thì không rút ra được từ trang chiếu L05-4-02 đến 04. L05-4-02 cho Mát = 7/8 sau một lần ghi, nhưng không nói vì sao chưa dừng ở đó. Phải tới L05-4-07 em mới thấy một lượt quét chỉ đi được 1/4 quãng đường.

### 1.2. Các phương pháp

**TD(0) trực tuyến (L05-4-01, nhắc lại từ mạch 3).**
- Ý tưởng: sửa ô ngay sau mỗi chuyển.
- Các bước: đọc một chuyển, lấy thưởng cộng nửa giá trị ô kế tiếp, so với dự báo, sửa ngay, rồi sang chuyển sau với bảng vừa sửa.
- Giới hạn: mẫu sau đọc ô mà mẫu trước vừa sửa, nên thứ tự thay đổi kết quả.
- Em kể lại được.

**Cập nhật theo lô (L05-4-02 đến 04).**
- Ý tưởng: trong một lượt quét, mọi mẫu so mục tiêu với cùng một bảng. Sai lệch được cộng dồn theo trạng thái, hết lượt quét mới ghi bảng một lần.
- Các bước:
  1. Xóa các tổng.
  2. Đọc từng mẫu, tính mục tiêu bằng bảng đầu lượt quét, cộng hiệu (mục tiêu trừ dự báo) vào tổng của trạng thái.
  3. Hết dữ liệu thì nhân mỗi tổng với bước học rồi cộng vào ô.
  4. Dừng khi thay đổi lớn nhất nhỏ hơn ngưỡng hoặc đã quét đủ số lượt tối đa.
- Vì sao giải được vấn đề: mọi mẫu đọc cùng một bảng, nên đổi thứ tự chỉ đổi thứ tự của các phép cộng.
- Khác TD(0) ở chỗ: thời điểm ghi bảng.
- Chỗ phải đoán:
  - L05-4-02 đổi đồng thời hai thứ: thời điểm ghi và bước học (½ thành 1/8). **Không rút ra được từ trang chiếu L05-4-02** vì sao bước học phải nhỏ đi.
  - Hình chỉ có một tổng 2 + 2 + 1 + 2. Câu "không phụ thuộc thứ tự" được khẳng định chứ chưa được cho thấy.

**Theo lô với mục tiêu TD (L05-4-05, 08).**
- Ý tưởng: mỗi chuyển góp một sai số TD, tính bằng bảng đầu lượt quét.
- Các bước: gom bảy chuyển theo nơi rời. Lượt quét 1 đọc bảng 0, được tổng 7 và −19. Lượt quét 2 đọc bảng (7/8; −19/8), nên mục tiêu đổi.
- Vì sao bảng dừng ở mô hình đếm (L05-4-08): tổng sai lệch ở Mát viết được thành 4 lần [thưởng trung bình + ½ × trung bình có trọng số ¼, ¾ của các dự báo kế tiếp − dự báo Mát]. Tổng bằng 0 khi và chỉ khi bảng thỏa phương trình của mô hình đếm.
- Chỗ phải đoán: bước gom từ bốn sai số TD riêng lẻ trên các thẻ thành dạng "4[…]" không có trên trang. Em phải tự làm đại số, nhân hệ số ra rồi gom 3·½V(N) và ½V(M).

**Theo lô với mục tiêu Monte Carlo lần ghé đầu (L05-4-06, 07).**
- Ý tưởng: dùng bốn lợi tức lần ghé đầu làm mục tiêu đứng yên và kéo dự báo về trung bình của chúng.
- Các bước: tính lợi tức, giữ lần ghé đầu, so với dự báo đầu lượt quét, cộng rồi ghi.
- Vì sao dừng ở trung bình mẫu: tổng sai lệch bằng số mẫu nhân hiệu (trung bình − dự báo). Mỗi lượt quét còn lại 3/4 khoảng cách.
- Khác mục tiêu TD ở chỗ: mục tiêu không đọc bảng.
- Kể lại được.

**Monte Carlo mọi lần ghé (chỉ là một hàng ở L05-4-09).** Hai số −1,188 và −6,833 **không rút ra được từ trang chiếu L05-4-09**. Em phải nhớ bảng lợi tức ở L05-2-03 và tự lấy trung bình 4 lợi tức Mát, 3 lợi tức Nóng.

**Ước lượng tương đương chắc chắn và so sánh (L05-4-08 đến 10).**
- Ý tưởng: coi tần suất đếm được là mô hình đúng rồi giải hệ Bellman của mô hình ấy.
- Kết luận trên xe đua: Monte Carlo lần ghé đầu gần v_π hơn, vì tần suất Mát sang Nóng là 3/4 trong khi xác suất thật là 1/4. Ở ví dụ A–B thì ngược lại: TD dùng cả tám lần ghé B cho A.
- Chỗ phải đoán:
  - **Không rút ra được từ trang chiếu L05-4-09** vì sao cùng một dữ liệu lệch lại làm TD sai nhiều hơn Monte Carlo.
  - Câu "v(A) = v(B)" ở L05-4-10 chỉ đúng khi γ = 1. Điều kiện này nằm trong một nhãn nhỏ của hình, không có trong câu. Em đã học γ = ½ suốt bài nên dễ hiểu sai.

**Chọn bước học (L05-4-11, 12).**
- Với TD và tích bước học × số mẫu ≤ 1, ô mới là trung bình có trọng số giữa ô cũ và dự báo của mô hình đếm.
- **Không rút ra được từ trang chiếu L05-4-11** vì sao hệ số co lại là 1 − αn(1 − γ).

### 1.3. Các công thức chính

| Công thức (trang) | Em kể lại được | Chỗ không rút ra được |
|---|---|---|
| V_{k+1} = V_k + αΔ_k, Δ_k = Σ[Y_i − V_k] (L05-4-03) | Δ cộng các hiệu (mục tiêu của mẫu − dự báo đầu lượt quét) của cùng trạng thái. α là phần của tổng được ghi. Ví dụ ở Mát: 3·2 + 1 = 7, rồi ×1/8. | Y_i của TD còn phụ thuộc k, nhưng ký hiệu không cho thấy điều đó. |
| Điều kiện dừng max α\|Δ\| ≤ η hoặc k = K (L05-4-04) | So thay đổi lớn nhất với ngưỡng; K là chặn số lượt quét. | Dừng vì k = K thì có nghĩa là chưa hội tụ, trang không nói. |
| 2 + ½(−19/8) − 7/8 = −1/16, 1 + ½·7/8 − 7/8 = 9/16 (L05-4-05) | Lấy thưởng + γ × ô kế tiếp đầu lượt quét − ô Mát đầu lượt quét. | Hai số 61/16 và −61/8 ở cột Nóng không có dòng thay số (L05-4-05). |
| V_{k+1} − ḡ = [1 − αn](V_k − ḡ) (L05-4-07) | Mỗi lượt quét nhân khoảng cách tới trung bình mẫu với 1 − αn. Với n = 2 và α = 1/8 thì còn 3/4, đúng như hình 0 → 5/32 → 5/8. | Không còn. |
| Δ(s) = n(s)[(T̂V)(s) − V(s)], T̂V = r̂ + γp̂V (L05-4-08) | r̂ là thưởng trung bình (7/4), p̂ là tần suất (¼, ¾), γ = ½. | n(s) của TD (số chuyển rời s: 4 và 3) không được định nghĩa trên trang. L05-4-07 dùng cùng ký hiệu cho số lợi tức. |
| Phép thế ra −9/64 ≠ 5/8 (L05-4-09) | Đưa nghiệm Monte Carlo vào phương trình của mô hình đếm thì không thỏa. | Không còn. |
| V_{k+1} = [1 − αn]V_k + αn(T̂V_k), c = 13/16 (L05-4-11) | Trộn ô cũ với dự báo của mô hình đếm. Lấy trạng thái giảm chậm nhất. | Nguồn gốc của (1 − γ), và khoảng cách được đo bằng chuẩn nào (L05-4-11). |
| Hệ ba lượt (L05-4-15) | Hệ số 1/6 = ½ × 2/6, ứng với hai trong sáu chuyển rời Mát mà ở lại Mát. | Hai lợi tức mới 2 và −4 của lượt 3 không có đường tính (L05-4-14). |

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Sửa lời giải dùng điều kiện đủ như điều kiện cần | L05-4-12 | **Đã làm** | Bỏ chữ "vì". Giờ lời giải nêu hai sự kiện riêng: hình cho thấy phân kỳ, và điều kiện đủ không thỏa. Lỗi logic chính đã hết. Nhưng đồ thị (lời đáp) vẫn hiện ngay từ đầu, trước lượt bấm: câu hỏi tự trả lời. Trục gãy chỉ có 3 điểm, chưa làm theo đề xuất 0–6 lượt quét. |
| Dòng khóa chặt về điều kiện | L05-4-00 | **Đã làm** | Dùng dạng "nghiệm … là …" và "điều kiện đủ …". Đúng nội dung. Các dòng còn dài, nhưng nằm trong luật (≤ 5 cụm). |
| Giải thích đầu vào Monte Carlo; chú thích η và K | L05-4-04 | **Làm một phần** | Đã có dòng "Đầu vào:", chú thích "η: ngưỡng; K: số lượt quét tối đa" và "chọn trước khi quét". Chưa có tham số chọn loại mục tiêu. Chữ "hoặc" vẫn để người đọc tự rẽ nhánh. |
| Dựng phương trình mô hình đếm từ các thẻ chuyển | L05-4-08 | **Làm một phần** | Đã thêm dòng Δ(M) = 4[7/4 + ½(¼V(M) + ¾V(N)) − V(M)], tô màu khớp r̂ và γ. Còn thiếu dòng nối với bốn sai số riêng: 3[2 + ½V(N) − V(M)] + [1 + ½V(M) − V(M)]. Hình phụ "Giá trị hai trạng thái" (trùng với L05-4-09) vẫn còn. |
| Nói rõ khoảng cách đo tới đâu | L05-4-11 | **Làm một phần** | Đã có "khoảng cách tới V̂". Chưa có ý tưởng chứng minh cho c, chưa nêu chuẩn đo. |
| Hai hàng đóng góp theo lô cho hai thứ tự; phi ví dụ chỉ đổi thời điểm ghi | L05-4-02 | **Làm một phần** | Hai thứ tự cùng đi vào "đọc bảng 0", nhưng chỉ có một tổng. Phi ví dụ vẫn khác ví dụ ở cả bước học (½ so với 1/8), nên chưa vi phạm đúng một thuộc tính. Nền vẫn chép lại nguyên L05-4-01. |
| Câu "Hai bảng vẫn còn thay đổi" | L05-4-06 | **Chưa** | Câu kết "Mát là 0,92 với TD và 0,27 với Monte Carlo" vẫn đứng một mình. Sinh viên dễ kết luận TD tốt hơn (0,92 gần 1,412 hơn), trái với L05-4-09. |
| Đồ thị quỹ đạo tới hai nghiệm | L05-4-09 | **Chưa** | Đây là đề xuất trực quan quan trọng nhất của lần trước. |
| Đặt số vào hộp "bảng đầu lượt quét"; thêm hai dòng cho Nóng | L05-4-05 | **Chưa** | Hộp vẫn trống. Cột Nóng vẫn không có đường tính. |
| Thêm lần dịch chuyển thứ hai trên trục số | L05-4-07 | **Chưa** | |
| Ghi γ = 1 trong câu; thu gọn ví dụ A–B | L05-4-10 | **Chưa** | |
| Làm rõ 𝒟, k với i, và việc mục tiêu TD đổi theo lượt quét | L05-4-03 | **Chưa** | |
| Đặt hội tụ ngay sau nghiệm TD | thứ tự 08→11 | **Chưa** | |
| Dòng nhắc v_π ở đề bài | L05-4-13 | **Chưa** | |
| Dải lượt 3 với các lợi tức; đường tính r̂ | L05-4-14 | **Chưa** | |
| Ghi số tần suất; tiêu đề "Sai số tuyệt đối" | L05-4-15 | **Chưa** | |

Tóm lại: bản sửa đã khắc phục lỗi nặng nhất (L05-4-12) và bổ sung vài chú thích. Các đề xuất về hình và mạch dẫn dắt (L05-4-05, 06, 07, 09, 10) hầu như chưa được làm.

---

## 3. Kiểm tra trình tự NT-RL-14

**Cả bài.** Trình tự mười bước vẫn đúng:
1. Bài toán: L05-1-05.
2. Ví dụ: L05-1-06 đến 08.
3. Ứng dụng có nguồn: L05-1-09, nguồn ở L05-5-07.
4. Tính chất: L05-2-01 đến 05.
5. Ý tưởng và cập nhật tính tay: L05-2-06 đến 09, trong đó α_n = 1/n được nêu là trường hợp riêng ở L05-2-08.
6. Listing: L05-2-10.
7. Chạy tay: L05-2-11, 12.
8. Cài đặt: L05-2-13.
9. Đánh giá: L05-2-14 đến 18.
10. Cải tiến (mạch 3 và 4), rồi bài tập.

**Vòng rút gọn của mạch 4:**
- Giới hạn có con số: L05-4-01, lệch 1,36.
- Ý tưởng có tính tay: L05-4-02, Mát = 7/8.
- Chỗ đổi được tô: L05-4-04.
- Chạy tay: L05-4-05, 06.
- Kết quả và đánh giá: L05-4-07 đến 11.
- Câu hỏi: L05-4-12.
- Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối: L05-4-13 đến 15.

**Điểm trừ, tiêu chí "Mạch dẫn dắt":**
1. **L05-4-06 → L05-4-07.** Không có câu nào báo rằng hai bảng sau hai lượt quét chỉ là kết quả tạm. Trang sau nhảy thẳng sang "nghiệm". Câu kết L05-4-06 còn gợi so sánh sai chiều (xem mục 2).
2. **L05-4-10 → L05-4-11.** Mạch đang trả lời "nghiệm nào gần v_π" thì quay lại câu hỏi "quét có tới được nghiệm không". Câu dẫn L05-4-09 "Quét lại đưa bảng tới nghiệm…" đã khẳng định hội tụ hai trang trước khi nêu điều kiện. Ví dụ A–B dùng γ = 1 lại nằm ngay trước dòng "TD, γ < 1".
3. **Thiếu chi phí trong phần đánh giá.** Không trang nào của mạch nêu chi phí một lượt quét hay bộ nhớ để giữ 𝒟. Thế mà L05-5-01 và L05-5-03 lại ghi giới hạn "lưu dữ liệu" của phương pháp này. Giới hạn đó không có trang gốc trong mạch.
4. **L05-4-12.** Đồ thị hiện cùng câu hỏi, nên câu hỏi không còn kiểm tra gì. Đây là lỗi trình tự hiện dần.

---

## 4. Những chỗ cần sửa trước hết

### 4.1. L05-4-06 và L05-4-09: cho thấy việc quét đưa bảng tới đâu (Trực quan hóa; Mạch dẫn dắt; Hiểu trực quan thuật toán)

**L05-4-06.** Thay câu kết bằng:
> Sau hai lượt quét, Mát là 0,92 với TD và 0,27 với Monte Carlo; cả hai bảng còn đổi ở các lượt quét sau.

**L05-4-09.** Thêm một đồ thị đường bên trái bảng; bảng thu còn các cột V(N) và sai số.
- Trục ngang: lượt quét 0–6, rồi một khoảng gãy tới ∞. Trục đứng: giá trị Mát, từ −1 đến 1,6.
- **Đường TD (α = 1/8):** 0; 0,875; 0,922; 0,680; 0,377; 0,100; −0,127, rồi tới nhãn đích −0,769. Các giá trị này đã được tính lại.
- **Đường Monte Carlo:** 0; 0,156; 0,273; 0,361; 0,425; 0,473; 0,510, rồi tới đích 0,625 (theo công thức 5/8·(1 − (3/4)^k)).
- Đường ngang nét đứt ở v_π = 1,412. Một vạch dọc ở lượt quét 2, ghi "hai trang chạy tay".
- Hiện dần ba lượt bấm: (1) hai lượt quét đầu, lúc này TD gần v_π hơn; (2) kéo dài tới hai đích, thứ tự đảo lại; (3) bảng sai số.

**Chỗ lấy không gian.** Bỏ hình phụ "Giá trị hai trạng thái" ở L05-4-08 (trùng bảng L05-4-09). Đưa phép thế −9/64 ≠ 5/8 sang lượt bấm cuối của L05-4-08, làm **phi ví dụ** cho mệnh đề ở đó: cùng dữ liệu, cùng dạng bảng, nhưng không thỏa V = T̂V. Như vậy L05-4-08 đủ khung định nghĩa → ví dụ → phi ví dụ.

### 4.2. L05-4-10: phát biểu sai nếu đọc với γ = ½ (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)

L05-1-02 ghi giả thiết γ ∈ [0, 1), và cả bài dùng γ = ½. Câu "Nếu A luôn sang B, thưởng 0, và quá trình Markov thì v(A) = v(B)" chỉ đúng khi γ = 1. Có hai cách sửa, đều trong luật:
- **Cách 1:** viết "Với γ = 1 và lượt kết thúc sau ≤ 2 bước, nếu A luôn sang B…".
- **Cách 2 (khuyên dùng, giữ một cách tham số hóa như TB25):** đổi sang γ = ½. Khi đó v(A) = ½·v(B); TD theo lô cho V(A) = ½·¾ = 3/8, Monte Carlo cho V(A) = 0. Kết luận không đổi, và không cần ngoại lệ về γ.

Câu "nên được kỳ vọng sai số nhỏ hơn" nên đổi thành câu có điều kiện:
> Khi các lượt độc lập và trạng thái Markov, ước lượng của A dùng tám mẫu của B thay vì một mẫu.

### 4.3. L05-4-12: giấu đồ thị tới sau lượt trả lời; nối với Monte Carlo (Mạch dẫn dắt; Trực quan hóa)

- Cho đồ thị vào cùng lượt bấm với "Lời giải:".
- Thay trục gãy bằng lượt quét 0–6 trên cùng một thang: 0; 3,50; −6,25; 5,28; −7,30; 6,27; −8,34, với đường nét đứt ở −10/13. Giá trị ở lượt quét 50 (≈ −188,4) chỉ còn là một chú thích chữ.
- Lời giải đề xuất:
> Lời giải: c. Điều kiện đủ không thỏa (αn(M) = 2), nên trang hội tụ không bảo đảm gì; hình cho thấy dao động lớn dần. Cùng α = ½, Monte Carlo có n = 2 nên tới trung bình mẫu sau một lượt quét.

Vế cuối cho sinh viên thấy trực tiếp ý của dòng khóa thứ tư: **cùng một bước học, hai mục tiêu có số mẫu khác nhau nên cho hai kết quả trái ngược.**

### 4.4. L05-4-07 và L05-4-11: quan hệ tổng quát–riêng và ý tưởng chứng minh cho c (Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán)

Tác giả yêu cầu nêu rõ quan hệ tổng quát–riêng. Mạch này có hai trường hợp riêng rất đắt mà chưa dùng.

**L05-4-07.** Thêm dòng chữ trước dòng số:
> Với n = 2 mỗi trạng thái: α = ½ cho αn = 1, một lượt quét ra đúng (5/8; −21/4) của mạch 2; α = 1/8 còn 3/4 khoảng cách.

Như vậy α_n = 1/n ở mạch 2 là trường hợp αn(s) = 1 của cập nhật theo lô. Có thể nói thêm: với Monte Carlo, 0 < αn < 2 là điều kiện **cần và đủ**, vì mỗi ô là một dãy truy hồi riêng. Điều này đối lập với TD, nơi điều kiện chỉ là **đủ**.

**L05-4-11.** Nêu trường hợp riêng αn(s) = 1, tức bước học riêng cho từng ô α(s) = 1/n(s). Khi đó lượt quét đúng là V ← T̂V, tức đánh giá chính sách lặp của Bài 04 trên mô hình đếm. Đây là phần được nhắc lại, không định nghĩa lại. Từ đó suy ra ý tưởng chứng minh:
> Ý tưởng chứng minh. Phần ô cũ giữ nguyên sai số; phần T̂ co sai số theo hệ số γ; cộng lại được 1 − αn + αnγ.

Trang hiện vào khoảng 47/50 âm tiết. Để có chỗ, rút câu đầu thành "Với TD và αn(s) ≤ 1, ô mới trộn ô cũ với (T̂V_k)(s):". Bỏ vế "Monte Carlo có hệ số |1 − αn(s)|", vì vế này đã có ở L05-4-07. Thêm "(khoảng cách: sai lệch lớn nhất trên các ô)". Nên chạy lại `deck_lint.py` để đếm.

### 4.5. L05-4-02: phi ví dụ chỉ vi phạm một thuộc tính (Hiểu trực quan thuật toán)

Bỏ phần nền chép lại L05-4-01. Thay bằng phi ví dụ có **cùng α = 1/8**, chỉ khác ở chỗ ghi sau mỗi mẫu. Kết quả đã tính lại:
- Lượt 1 rồi lượt 2: Nóng = −2,24.
- Lượt 2 rồi lượt 1: Nóng = −2,07.
- Lệch 0,17.

Hàng theo lô vẽ hai tổng: 2 + 2 + 1 + 2 = 7 và 1 + 2 + 2 + 2 = 7. Gắn một nhãn cạnh "× 1/8": "bốn mẫu cùng cộng vào Mát nên bước học nhỏ". Nhãn này cũng chuẩn bị sẵn cho điều kiện αn(s) ≤ 1 ở L05-4-11.

---

## 5. Góp ý theo trang

- **L05-4-00.** Đạt yêu cầu. Không cần sửa.
- **L05-4-01 (Trực quan hóa).** Hình chỉ chiếm khoảng 55% chiều ngang, còn lại là một vùng trống lớn phía dưới. Nên phóng to, bỏ khung, thêm một mũi tên mảnh từ ô Nóng vừa sửa ở lượt trước tới mục tiêu đọc nó ở lượt sau.
- **L05-4-02, L05-4-03, L05-4-04, L05-4-08 (Liên kết ví dụ–toán; tên gọi).** Cùng một đại lượng Δ có hai tên: "tổng sai lệch" (L05-4-03) và "gia số" (hình L05-4-02, thủ tục CỘNG-GIA-SỐ, mệnh đề L05-4-08). Nên thống nhất một tên, ví dụ "tổng sai lệch" và thủ tục CỘNG-SAI-LỆCH. Thêm vào định nghĩa ở L05-4-02 cụm "lượt quét: một lần đọc hết tập mẫu", vì đây là lần đầu từ này mang nghĩa mới.
- **L05-4-03 (Liên kết ví dụ–toán).** Chú thích (2) nên là "mục tiêu của mẫu; mục tiêu TD đọc V_k". Như vậy sinh viên thấy Y_i đổi theo lượt quét.
- **L05-4-04 (Từ lý thuyết đến thuật toán).**
  - Thay "hoặc" bằng tham số loại mục tiêu và rẽ nhánh "nếu TD / nếu Monte Carlo". Hai cột vẫn dưới 14 dòng.
  - Thêm vào "Đầu vào:" cụm "α với αn(s) ≤ 1".
  - Thay câu "Thuật toán." bằng: "Mỗi lượt quét đọc hết 𝒟 một lần, tốn O(|𝒟|); 𝒟 phải được lưu." Câu này bù phần chi phí còn thiếu (mục 3, điểm 3).
- **L05-4-05 (Liên kết ví dụ–toán).** Ghi số vào hộp "bảng đầu lượt quét": (0; 0) ở lượt bấm 1, (7/8; −19/8) ở lượt bấm 2. Mở rộng khối aligned thành bốn dòng, thêm 1 + ½·7/8 + 19/8 = 61/16 và −10 + 19/8 = −61/8. Đây vẫn là một công thức hiển thị.
- **L05-4-06 (Trực quan hóa).** Thay nhãn "trừ dự báo" bằng hai mũi tên đi từ mỗi ô của hộp tới hai thẻ lợi tức cùng trạng thái. Hai mũi tên đó giải thích chữ "2·" trong 5/4 − 2·5/32.
- **L05-4-07.** Thêm lần dịch chuyển thứ hai 5/32 → 35/128 vào hình. Dòng số đứng một mình nên có chữ dẫn (xem mục 4.4).
- **L05-4-08 (Liên kết ví dụ–toán).**
  - Thêm "n(s): số chuyển rời s (Mát 4, Nóng 3)".
  - Thêm dòng nối với các thẻ: 3[2 + ½V(N) − V(M)] + [1 + ½V(M) − V(M)].
  - Sửa "mỗi trạng thái" thành "mỗi trạng thái không kết thúc".
  - Dòng "T̂: T_π với (p̂, r̂) thay mô hình thật" nên mang nhãn "Ký hiệu:" cho thành câu đủ nghĩa.
- **L05-4-09.**
  - Hàng Monte Carlo mọi lần ghé nên ghi "trung bình 4 lợi tức Mát, 3 lợi tức Nóng".
  - Câu dẫn đổi thành "Với α đủ nhỏ, quét lại đưa bảng tới nghiệm của hai lượt, không tới v_π".
  - Nếu muốn có một lý do: "Mô hình đếm dùng tần suất 3/4 cho mọi lần quay lại Mát về sau; Monte Carlo chỉ lấy trung bình hai lợi tức thật."
- **L05-4-13.** Thêm dòng "Nhắc lại: v_π = (24/17; −84/17); xác suất thật Mát sang Nóng 1/4, Nóng vào Quá nhiệt 1/2". Câu (c) cần các số này.
- **L05-4-14.** Thêm một dải lượt 3 có lợi tức tính ngược: M(2), M(0), N(−4), N(−10), Q. Tô vàng hai lần ghé đầu. Cột r̂ cũng nên có số tăng được tô như các cột khác: (7 + 4)/6 và (−19 − 9)/5.
- **L05-4-15.** Câu kết nên ghi số: "Mát sang Nóng 4/6 (thật 1/4), Nóng vào Quá nhiệt 3/5 (thật 1/2), nên TD đánh giá thấp cả hai trạng thái." Tiêu đề cột đổi thành "Sai số tuyệt đối".

---

## 6. Ranh giới và giả thiết

- Mạch chỉ nhắc lại T_π, mô hình đếm và V̂, không định nghĩa lại. Đạt.
- Không có câu "TD tốt hơn" vô điều kiện: L05-4-09 có chữ "Ở đây", L05-4-10 có "Markov". Đạt, nhưng còn hai chỗ yếu:
  - Câu kết L05-4-06 ngầm gợi TD tốt hơn (mục 4.1).
  - Câu ở L05-4-10 thiếu γ = 1 (mục 4.2).
- Giả thiết của các mệnh đề:
  - Lượt kết thúc cho Monte Carlo: có (L05-4-04).
  - Trạng thái có mẫu: có (L05-4-08), nên thêm "không kết thúc".
  - Điều kiện bước học và γ < 1: có (L05-4-11).

---

## Câu hỏi cho tác giả

1. **L05-4-13 đến 15 và L05-5-06.** Mạch 4 không có trang "Bài tập: …" lấy từ tệp bài tập (lời giải không trên mặt trang), và cột "Bài trong tệp bài tập" của mạch 4 ở L05-5-06 để trống. Bài tập tổng hợp có lời giải có được tính thay cho trang bài tập của mạch cuối không? Deck đã ở trần 72 trang. Nếu phải thêm trang thì chỉ còn cách gộp L05-4-10 vào L05-4-09. Điểm này chưa tính vào điểm.
2. **L05-4-10.** Ví dụ A–B có bắt buộc giữ γ = 1 như Sutton và Barto không, hay được đổi sang γ = ½ cho khớp giả thiết ở L05-1-02? Đề xuất ở mục 4.2 giả định là được đổi.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: L05-4-01 và L05-4-09 cho thấy vấn đề và trạm dừng, nhưng lý do phải quét nhiều lần chưa có ở L05-4-02 đến 04, và giới hạn lưu dữ liệu không có trang gốc. |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước và lý do không phụ thuộc thứ tự, nhưng bước gom các sai số TD thành phương trình mô hình đếm (L05-4-08) và lý do bước học nhỏ (L05-4-02) vẫn phải tự đoán. |
| Mạch dẫn dắt | 7,5 | 7: vòng rút gọn đúng thứ tự, nhưng còn hai chỗ chuyển thiếu lý do (L05-4-06→07, L05-4-10→11), thiếu chi phí, và câu hỏi L05-4-12 bị lộ đáp án vì đồ thị hiện sẵn. |
| Trực quan hóa | 8 | 8: hình ở L05-4-02, 06, 07, 08 mang ý chính, nhưng quá trình từ hai lượt quét tới hai nghiệm và cơ chế co ở L05-4-11 chưa được vẽ. |
| Liên kết ví dụ–toán | 8 | 8: hầu hết số hạng có số từ xe đua (đã thêm dòng Δ(M) ở L05-4-08), còn n(s) của TD, (1 − γ) trong c, cột Nóng ở L05-4-05 và lợi tức lượt 3 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | 7: L05-4-12 đã hết lỗi suy luận; L05-4-07 và 08 có cả trực giác lẫn dòng chứng minh, nhưng c ở L05-4-11 thiếu ý tưởng chứng minh và L05-4-10 phát biểu v(A) = v(B) mà không ghi γ = 1 trong câu. |
| Từ lý thuyết đến thuật toán | 8 | 8: tính chất "giữ bảng cố định" sinh ra đúng các dòng được tô trong listing, nhưng lựa chọn loại mục tiêu, ràng buộc αn(s) của bước học và chi phí chưa gắn vào listing. |
