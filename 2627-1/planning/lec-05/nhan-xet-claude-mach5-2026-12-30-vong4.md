# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `e6fddd7`; 8 trang (L05-5-00, L05-5-01, L05-5-03, L05-5-02, L05-5-04, L05-5-05, L05-5-06, L05-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-30-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/5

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L05-5-00, L05-5-01, L05-5-03, L05-5-02, L05-5-04, L05-5-05, L05-5-06, L05-5-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Nhận xét mạch 5 "Tổng kết", Bài 05: bản sau chỉnh sửa

Tôi đọc tám ảnh trong `trang/` theo thứ tự trình chiếu. Công thức và các lượt bấm đọc trong `mach.md`. Những gì sinh viên đã học trước mạch này đọc trong `cac-mach-khac.md`. Để biết đề xuất nào đã làm, tôi so mặt trang hiện tại với `nhan-xet-truoc.md`. Tôi không đọc ghi chú diễn giả và không truy cập mạng.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của một chính sách cố định. Em không biết $p$, chỉ có các lượt do chính sách đó sinh ra (hộp trên L05-5-04; khối "động lực bị che" trên L05-5-01). Phần tổng kết xếp ba cách làm thành một chuỗi: Monte Carlo lần ghé đầu, rồi TD(0), rồi cập nhật theo lô. Cách sau gỡ giới hạn của cách trước: "chờ hết lượt" dẫn sang TD(0), "phụ thuộc thứ tự" dẫn sang cập nhật theo lô. Sau đó phần này ghi giả thiết của từng kết quả (L05-5-02) và trả lời câu hỏi trung tâm theo từng loại dữ liệu (L05-5-04). Cuối cùng là câu hỏi tự kiểm tra, bài tập và tài liệu.

Có hai chỗ em không kể lại được:
- **Vì sao không có $p$ thì phải đổi cách làm.** Mạch này không trang nào nhắc rằng quy hoạch động của Bài 04 cần $p$. Em phải nhớ L05-1-05. Chỗ này nhẹ, vì đây là trang tổng kết.
- **Nhãn "tần suất có thể sai" trên mũi tên đầu.** Khối bài toán chỉ có hai lượt và một bảng V trống, không có tần suất nào. Câu kết mới có cụm "tần suất đếm", nên em đoán nhãn nói về mô hình đếm. Nhưng vì sao đó là giới hạn dẫn tới Monte Carlo thì **không rút ra được từ trang chiếu L05-5-01**.

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu** (L05-5-01, L05-5-03, L05-5-02)
- **Ý tưởng.** Lấy trung bình các lợi tức thật, mỗi lợi tức tính từ lần đầu ghé một trạng thái tới hết lượt.
- **Cách làm.** Chờ lượt kết thúc. Với mỗi trạng thái, lấy lợi tức từ lần ghé đầu làm mục tiêu. Kéo ô của trạng thái đó về phía mục tiêu, bước học bằng một chia số mẫu, tức là lấy trung bình.
- **Vì sao giải được bài toán.** Lợi tức sau lần ghé có kỳ vọng bằng giá trị cần tìm (L05-5-02, hàng 1), và cách làm không dùng $p$.
- **Vì sao chỉ lấy lần ghé đầu.** Trang ghi giả thiết "độc lập, cùng phân phối" nhưng không nói rằng lấy lần ghé đầu thì mỗi lượt góp đúng một mẫu. **Không rút ra được từ trang chiếu L05-5-02, L05-5-03.**
- **Giới hạn.** Phải chờ hết lượt. Giới hạn này mở sang TD(0).

**TD(0)** (L05-5-01, L05-5-03, L05-5-02, L05-5-04)
- **Ý tưởng.** Sau mỗi chuyển, lấy phần thưởng vừa nhận cộng giá trị đã chiết khấu của ô kế tiếp, thay cho phần tương lai chưa biết.
- **Cách làm.** Quan sát phần thưởng và trạng thái kế. Đọc ô của trạng thái kế, chiết khấu, cộng phần thưởng để được mục tiêu. Sửa ô hiện tại theo sai lệch, ngay lúc đó, không chờ hết lượt.
- **Vì sao giải được bài toán.** L05-5-02 nay ghi "hội tụ về $v_\pi$, vì $T_\pi$ co", ngay dưới hàng "kỳ vọng mục tiêu TD là $(T_\pi V)(s)$". Em ghép được: trung bình thì mỗi cập nhật là một bước của $T_\pi$, mà $T_\pi$ co nên bảng về $v_\pi$. Kể lại được.
- **Điều kiện hội tụ không thống nhất giữa các trang.** L05-5-02 và L05-5-04 ghi "mọi ô cập nhật vô hạn lần". Ô bảo đảm trên sơ đồ L05-5-01 lại chỉ ghi "với bước học Robbins–Monro: hội tụ về $v_\pi$", còn L05-5-03 ghi "hội tụ, Robbins–Monro". Nếu chỉ nhớ hình, em sẽ tưởng chỉ cần bước Robbins–Monro là đủ.
- **"Robbins–Monro" nghĩa là gì.** Trang chỉ có tên. **Không rút ra được từ trang chiếu L05-5-01 đến L05-5-04.** Em phải nhớ L05-3-13.
- **Khác Monte Carlo.** TD ghi bảng sau từng chuyển nên dùng được lượt bị cắt (L05-5-04, gạch 2). Bảng L05-5-03 chỉ ghi "từng chuyển", không nói "cả lượt bị cắt".

**Cập nhật theo lô** (L05-5-01, L05-5-03, L05-5-04)
- **Ý tưởng.** Giữ một tập lượt cố định và quét lại nhiều lần. Trong một lượt quét, mọi mẫu đọc cùng bảng $V_k$. Cộng hết sai lệch rồi mới ghi bảng.
- **Vì sao gỡ được giới hạn của TD.** Câu dẫn L05-5-03 "mọi mẫu đọc cùng bảng $V_k$" cho thấy thứ tự mẫu không còn ảnh hưởng. Ô bảo đảm ghi "không phụ thuộc thứ tự". Kể lại được.
- **Hai nghiệm.** Monte Carlo cho trung bình mẫu, TD cho nghiệm mô hình đếm. Vì sao TD theo lô ra đúng mô hình đếm (điểm dừng là chỗ tổng sai lệch bằng 0, tức nghiệm của phương trình Bellman trên tần suất đếm) thì **không rút ra được từ trang chiếu L05-5-01, L05-5-03, L05-5-04**.
- **Nghiệm nào gần $v_\pi$ hơn.** Câu kết mới của L05-5-01 ("TD tin tần suất đếm, Monte Carlo không") cho em đoán được rằng tần suất lệch thì TD bị kéo lệch. Nhưng chiều ngược lại, khi nào TD gần hơn, em phải tự suy. **Chỉ rút ra được một nửa từ L05-5-01.**
- **Điều kiện bước học.** L05-5-03 nay ghi "bước đủ nhỏ so với số mẫu mỗi ô". Kể lại được. L05-5-04 vẫn chỉ ghi "bước nhỏ".

### 1.3. Các công thức chính

- **(1) $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (L05-5-03). $V(s)$ là dự báo cũ, $Y$ là mục tiêu do mẫu gợi ý, $Y-V(s)$ là sai lệch, $\alpha$ là phần sai lệch được đưa vào ô. Kể lại được nhờ nhớ L05-2-07. Trên trang, $\alpha$ chỉ có nghĩa qua cụm $\alpha_n=1/n$.
- **$Y=G_t$, $\alpha_n=\tfrac1n$.** Mục tiêu là lợi tức thật. Bước $1/n$ là một trường hợp riêng của bước học và cho trung bình mẫu. Kể lại được, và thấy rõ quan hệ tổng quát–riêng.
- **$Y=R+\gamma V(s')$.** Phần thưởng cộng giá trị kế tiếp đã chiết khấu. Kể lại được.
- **(2) $V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s)$, $\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)]$.** $V_k$ là bảng đầu lượt quét. $\Delta_k(s)$ cộng sai lệch của mọi mẫu xuất phát từ $s$. Ô quy tắc của hàng theo lô nay ghi "mục tiêu Monte Carlo hay TD", nên em biết $Y_i$ là một trong hai mục tiêu trên. Kể lại được, đây là chỗ đã sửa tốt.
- **$\operatorname{Var}=\sigma^2/n$** (L05-5-01, L05-5-02). Phương sai của đại lượng nào, $\sigma^2$ đo gì, $n$ đếm gì thì trang không nói. **Không rút ra được từ trang chiếu L05-5-01, L05-5-02.**
- **$(T_\pi V)(s)$ và "$T_\pi$ co".** Toán tử Bellman của chính sách (nhắc lại từ Bài 04), áp lên một bảng giữ cố định; tính co cho hội tụ. Kể lại được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Thêm "mọi ô cập nhật vô hạn lần" vào bảo đảm của TD | L05-5-01, L05-5-03 | **Chưa** | Đây là ưu tiên số 1 lần trước. Hai trang này vẫn mâu thuẫn với L05-5-02 và L05-5-04. |
| Đổi tên cột thành "Dữ liệu dùng", bỏ "đủ lượt" | L05-5-03 | **Đã làm, tốt** | Ba ô "lượt kết thúc / từng chuyển / tập cố định" nay có nghĩa xác định. |
| Ô quy tắc theo lô ghi "mục tiêu Monte Carlo hay TD" | L05-5-03 | **Đã làm, tốt** | $Y_i$ trong (2) nay có nghĩa trên trang. |
| Bảo đảm theo lô ghi "bước đủ nhỏ so với số mẫu mỗi ô" | L05-5-03 | **Đã làm, tốt** | Chưa chép sang L05-5-04. |
| Câu kết có điều kiện, không dùng số | L05-5-01 | **Đã làm một phần** | Câu "Nghiệm gần $v_\pi$ hơn tùy dữ liệu: TD tin tần suất đếm, Monte Carlo không." đã có điều kiện và không xếp hạng vô điều kiện. Còn ba điểm: chủ ngữ "Nghiệm" thiếu "theo lô"; cụm "Monte Carlo không" bị cụt; chưa nói chiều (tần suất sát thật thì TD có lợi). |
| Hộp "mốc: mô hình đếm", mũi tên vòng về hộp đó, hộp giới hạn "nghiệm của dữ liệu" | L05-5-01 | **Chưa** | |
| Đổi $\sigma^2/n$ thành chữ | L05-5-01, L05-5-02 | **Chưa** | |
| Phóng to hình | L05-5-01 | **Chưa** | Hình vẫn chiếm khoảng một nửa chiều ngang. Chữ trong hình khoảng 16 px, chữ thân trang khoảng 38 px. |
| Thêm mệnh đề "vì" vào cột kết luận | L05-5-02 | **Đã làm một phần** | Có "vì $T_\pi$ co" ở hàng TD, gỡ được một chỗ "không rút ra được" của lần trước. Hàng Monte Carlo và hàng theo lô chưa có. |
| Dải nhóm hàng theo phương pháp; thêm hàng theo lô | L05-5-02 | **Chưa** | Đường kẻ vẫn ghép hàng "Lần ghé đầu" với hàng "Kỳ vọng mục tiêu TD". |
| Thêm "thưởng bị chặn" và "hầu chắc chắn" | L05-5-02 | **Chưa** | |
| Gạch 1 thêm "hội tụ"; gạch 3 ghi "bước đủ nhỏ so với số mẫu mỗi ô" | L05-5-04 | **Chưa** | |
| Thêm câu hỏi về cập nhật theo lô | L05-5-05 | **Đã làm** | Câu 3 "Chép đôi mỗi lượt: nghiệm theo lô có đổi?" kiểm được phân biệt giữa nghiệm và điều kiện bước học. Câu về lượt bị cắt ở Nóng (kiểm giả thiết "mọi ô cập nhật vô hạn lần") chưa được đưa vào. |
| Ghi rõ ô trống | L05-5-06 | **Đã làm** | |
| Sửa nguồn AlphaGo | L05-5-07 | **Chưa** | |
| Tách dòng khóa | L05-5-00 | **Chưa** | Chỉ là tinh chỉnh. |

**Kết luận.** L05-5-03 nay gần đạt: cột, mục tiêu của (2) và điều kiện bước học đều đúng. Câu hỏi tự kiểm tra đã có câu về cập nhật theo lô. Tuy vậy, lỗi ưu tiên số 1 vẫn còn: hai trang mà sinh viên dễ nhớ nhất (sơ đồ neo và bảng phương pháp) nêu điều kiện hội tụ của TD thiếu giả thiết "mọi ô cập nhật vô hạn lần". Hai trang này mâu thuẫn với L05-5-02 và L05-5-04 của cùng mạch.

---

## 3. Kiểm trình tự NT-RL-14 (cả bài, một bài toán)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán, kèm giới hạn của Bài 04 | L05-1-05 | "Mỗi lượt quét của Bài 04 cần $p$ ở mọi trạng thái." |
| 2. Ví dụ chung | L05-1-06 đến L05-1-08 | Xe đua, chính sách chọn đều, $\gamma=\tfrac12$, hai lượt, mốc mô hình đếm. |
| 3. Ứng dụng có nguồn | L05-1-09 | Nguồn AlphaGo ở L05-5-07 lệch với ứng dụng được mô tả (mục 4). |
| 4. Tính chất | L05-2-01 đến L05-2-05 | |
| 5. Ý tưởng, kèm một cập nhật tính tay | L05-2-06, L05-2-07, L05-2-09, L05-2-08 | $\alpha_n=1/n$ được nêu là trường hợp riêng của bước học. |
| 6. Listing | L05-2-10 | |
| 7. Chạy tay hiện dần | L05-2-11, L05-2-12 | |
| 8. Cài đặt | L05-2-13 | |
| 9. Đánh giá | L05-2-14 đến L05-2-18 | Hội tụ, phương sai, bước hằng, chi phí. |
| 10. Cải tiến | Mạch 3, mạch 4 | TD(0) mở bằng một con số (dưới $\pi_1$, Monte Carlo không cập nhật lần nào, L05-3-01), có chạy tay trên cùng hai lượt và đánh giá riêng. Cập nhật theo lô mở bằng độ lệch 1,36 (L05-4-01). Bài tập tổng hợp có lời giải ở cuối mạch 4 (L05-4-13 đến L05-4-15). |

**Ranh giới với Bài 02–04 được giữ.** Mạch 5 chỉ nhắc lại $v_\pi$ và $T_\pi$. Không trang nào nói TD tốt hơn Monte Carlo mà không kèm điều kiện. Mạch 5 không dùng số của ví dụ, đúng TB32.

**Trong mạch 5.** Thứ tự trang đi đúng TB32: sơ đồ neo (L05-5-01) → bảng phương pháp (L05-5-03) → kết quả và giả thiết (L05-5-02) → trả lời câu hỏi trung tâm (L05-5-04) → tự kiểm tra (L05-5-05) → bài tập (L05-5-06) → tài liệu (L05-5-07). Sơ đồ neo lặp đúng bố cục và các nhãn giới hạn của sơ đồ mở đầu L05-1-04, rồi thêm một lớp bảo đảm. Cách khép vòng này tốt.

**Chỗ lệch (điểm trừ "Mạch dẫn dắt").**
- L05-5-02 có tiêu đề "kết quả chính và điều kiện hội tụ" nhưng không có hàng nào cho cập nhật theo lô. Vì vậy hai nghiệm theo lô xuất hiện ở trang kết luận L05-5-04 mà không có hàng kết quả nào làm cơ sở.
- Điều kiện hội tụ của TD lớn dần khi đi qua các trang: L05-5-01 và L05-5-03 chỉ có Robbins–Monro, L05-5-02 và L05-5-04 thêm "mọi ô cập nhật vô hạn lần". Sinh viên không biết trang nào là đủ.

Ngoài phạm vi chấm: ở mạch 3, câu hỏi L05-3-15 xen giữa trang phương sai và trang hội tụ, làm phần đánh giá bị ngắt đôi.

---

## 4. Góp ý từng trang

### L05-5-01: sơ đồ neo
**Tiêu chí: Trả lời câu hỏi trung tâm, Ý đồ của mạch, Liên kết ví dụ–toán.** Trang có tiêu đề "Tổng kết: …" nên trần 80 âm tiết. Thứ tự ưu tiên:

1. **Ô bảo đảm của TD (sửa nội dung).** Đổi thành "mọi ô cập nhật vô hạn lần, bước giảm đủ chậm: hội tụ về $v_\pi$". Cụm "bước giảm đủ chậm" lấy đúng từ dòng khóa L05-3-00, nên cũng giải thích luôn tên Robbins–Monro.
2. **Neo nhãn "tần suất có thể sai".** Trong khối bài toán, dưới bảng V, thêm một hộp con nét đứt "mốc: mô hình đếm". Nối nhãn "tần suất có thể sai" vào hộp đó, không để nhãn treo trên mũi tên.
3. **Mũi tên khép vòng.** Vẽ một mũi tên cong nét đứt từ dòng "TD: giá trị mô hình đếm" ở khối theo lô quay về hộp "mô hình đếm". Nhìn hình, sinh viên thấy TD theo lô quay về đúng cái mốc mà bài đã nghi ngờ từ đầu. Câu kết khi đó có hình đỡ.
4. **Ô Monte Carlo.** Thay "phương sai $\sigma^2/n$" bằng "phương sai giảm theo $1/n$, $n$: số lượt có ghé".
5. **Hộp giới hạn cuối.** Cạnh "lưu dữ liệu", thêm hộp nét đứt "nghiệm của dữ liệu" cho khớp với L05-5-03.
6. **Câu kết.** Đề xuất: "Nghiệm theo lô nào gần $v_\pi$ hơn tùy dữ liệu: tần suất đếm sát thật thì TD có lợi, lệch xa thì Monte Carlo có thể gần hơn." Câu này đúng cả với xe đua lẫn ví dụ A–B và không còn cụm cụt.
7. **Kích thước.** Mở hình tới khoảng 85% chiều ngang và phóng chữ trong hình lên gần cỡ chữ thân trang. Hiện chữ trong hình chỉ khoảng 40% cỡ chữ thân trang, khó đọc khi chiếu.

Nếu muốn hình trực quan hơn, có thể làm rõ cụm "lúc ghi bảng" của câu dẫn. Dưới tên mỗi khối thuật toán, thay dòng chữ bằng một dải bốn ô chuyển có dấu ▲ ở chỗ ghi bảng:
- Monte Carlo: một dấu ▲ ở cuối dải;
- TD(0): một dấu ▲ sau mỗi ô;
- theo lô: hai dải chồng lên nhau và một dấu ▲ sau cả hai, ghi "đọc $V_k$".

Hình không dùng số và nhắc lại hình L05-3-01 mà sinh viên đã thấy. Sau khi sửa, chạy lại `deck_lint.py`, vì nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.

### L05-5-03: ba phương pháp
**Tiêu chí: Bảng phương pháp và giới hạn.**
- **Hàng TD, ô bảo đảm.** "mọi ô cập nhật vô hạn lần, bước giảm đủ chậm: hội tụ". Đây là chỗ sửa bắt buộc.
- **Hàng TD, ô dữ liệu dùng.** "từng chuyển, cả lượt bị cắt". Bổ sung này cho thấy trực tiếp TD gỡ giới hạn "chờ hết lượt" của hàng trên như thế nào.
- **Câu dẫn.** Viết lại thành "(1) ghi bảng sau từng mẫu; (2) ghi sau cả lượt quét, mọi mẫu đọc cùng bảng $V_k$." Câu dẫn hiện nhắc (2) trước khi (1) xuất hiện. Câu mới nối với "lúc ghi bảng" ở L05-5-01 và với dòng khóa L05-5-00.
- **Hàng Monte Carlo, ô dữ liệu dùng (tùy chọn).** "lượt kết thúc, mỗi lượt một mẫu". Cụm này gỡ chỗ "vì sao lần ghé đầu" ở mục 1.2.

Số ký hiệu nội dòng vẫn giữ ở mức hiện tại, vì các đề xuất trên chỉ thêm chữ.

### L05-5-02: kết quả chính và điều kiện hội tụ
**Tiêu chí: Cân bằng trực giác–chứng minh, Mạch dẫn dắt, Liên kết ví dụ–toán.** Đề xuất xếp lại bảng thành ba dải nền theo phương pháp, cùng màu với khối tương ứng trên sơ đồ neo:

| Kết quả | Giả thiết cần | Kết luận |
|---|---|---|
| *Monte Carlo* | | |
| Lợi tức sau lần ghé | xác suất ghé dương | kỳ vọng $v_\pi(s)$, vì Markov |
| Trung bình lần ghé đầu | lượt kết thúc, độc lập, cùng phân phối | không chệch, hội tụ hầu chắc chắn; phương sai giảm theo $1/n$ |
| *TD(0)* | | |
| Kỳ vọng mục tiêu TD | bảng cố định | $(T_\pi V)(s)$ |
| Phương sai mục tiêu TD | bảng đúng | không lớn hơn lợi tức |
| TD(0), bước giảm đủ chậm | mọi ô cập nhật vô hạn lần | hội tụ về $v_\pi$, vì $T_\pi$ co |
| *Theo lô* | | |
| Quét lại, bước đủ nhỏ so với số mẫu | mỗi ô có mẫu | Monte Carlo: trung bình mẫu; TD: nghiệm mô hình đếm, vì tổng sai lệch bằng 0 |

- Bỏ $\alpha_n=1/n$ và $\sigma^2/n$. Nhờ vậy số ký hiệu nội dòng giảm, phần chữ trống cũng đủ cho hàng theo lô.
- Dòng giả thiết thêm "thưởng bị chặn" cho khớp với L05-1-02.
- Kiểm lại bằng `deck_lint.py`: trang này đã gần trần 80.

### L05-5-04: trả lời câu hỏi trung tâm
**Tiêu chí: Trả lời câu hỏi trung tâm.** Trang trả lời định tính, có điều kiện, khớp L05-1-10. Còn ba chỗ:
- **Gạch 1.** "… không chệch, hội tụ".
- **Gạch 3.** "bước nhỏ" → "bước đủ nhỏ so với số mẫu mỗi ô", cho đồng bộ với L05-5-03.
- **Điều kiện để chọn giữa hai nghiệm.** Đây là trang kết luận của "Tổng kết" (NT11), nên điều kiện chọn nghiệm nên có mặt ở đây. Thêm vào cuối gạch 3: "; nghiệm nào gần hơn tùy tần suất đếm có sát thật không". Nếu `deck_lint.py` báo vượt trần, giữ điều kiện ở câu kết L05-5-01.

Cách làm trực quan hơn (thay các gạch đầu dòng, không thêm trang): một cây ba nhánh. Gốc là "Dữ liệu". Ba cạnh mang điều kiện: "lượt kết thúc", "lượt bị cắt, cần ghi ngay", "tập lượt cố định". Ba lá là ba khối cùng màu với sơ đồ neo, mỗi lá ghi một bảo đảm. Lá theo lô tách tiếp thành hai lá con, "trung bình mẫu" và "nghiệm mô hình đếm", với nhãn nét đứt "gần $v_\pi$ khi tần suất sát thật" treo ở lá TD. Sơ đồ neo sắp theo chuỗi giới hạn → cải tiến; cây này sắp theo tình huống dữ liệu, đúng với cách câu hỏi trung tâm được đặt.

### L05-5-05: câu hỏi tự kiểm tra
**Tiêu chí: Câu hỏi tự kiểm tra.** Câu 3 mới tốt. Hai câu đầu còn thiên về nhắc lại. Câu 1 dễ gây hiểu nhầm rằng chỉ lợi tức lần ghé đầu mới không chệch, trong khi Mệnh đề 05.4 đúng cho lần ghé thứ $k$ bất kỳ.

Trang có tiêu đề "Câu hỏi tự kiểm tra" nên trần chỉ là 40, và bản hiện tại đã gần chạm trần. Đề xuất đổi tiêu đề thành "Tổng kết: câu hỏi tự kiểm tra". Như vậy trang được trần 80, đồng bộ với các trang khác của mạch, và có chỗ cho bốn câu:

> **Câu hỏi:** trả lời và nêu kết quả đã dùng.
> 1. Vì sao trung bình lần ghé đầu không chệch, còn mọi lần ghé thì không bảo đảm điều đó?
> 2. Mục tiêu TD không chệch khi nào?
> 3. Mọi lượt bị cắt ngay khi tới Nóng: TD(0) có hội tụ về $v_\pi$?
> 4. Mỗi lượt chép thành hai bản: nghiệm theo lô có đổi, bước học có phải đổi?

Mỗi câu kiểm một điều:
- **Câu 1** kiểm phân biệt mẫu độc lập với mẫu tương quan (L05-2-04, L05-2-19).
- **Câu 2** kiểm giả thiết "bảng đúng" (L05-3-11).
- **Câu 3** là câu vận dụng, kiểm giả thiết "mọi ô cập nhật vô hạn lần" (L05-3-13). Ô Nóng chỉ được đọc, không bao giờ được ghi, nên Mát lệch theo giá trị khởi tạo của Nóng.
- **Câu 4** là câu vận dụng, kiểm phân biệt giữa nghiệm và điều kiện bước học (L05-4-07, L05-4-08, L05-4-11). Nghiệm không đổi, nhưng $n(s)$ gấp đôi nên $\alpha$ phải giảm một nửa.

### L05-5-07, L05-5-00 (tinh chỉnh)
- **L05-5-07.** L05-1-09 mô tả mạng giá trị học từ 30 triệu thế cờ để đánh giá một chính sách cố định. Đó là AlphaGo của Silver và cộng sự (2016), *Nature* 529. Nguồn đang dẫn là AlphaGo Zero (2017), *Nature* 550. Nên thay nguồn, hoặc ghi cả hai.
- **L05-5-00.** Dòng khóa nên thêm một cụm nói đúng kiến thức chính của mạch này: "chọn phương pháp theo dữ liệu: lượt kết thúc, lượt bị cắt, tập cố định". Tổng số cụm vẫn ≤ 5.

---

## 5. Thứ tự ưu tiên sửa

1. **L05-5-01, L05-5-03.** Thêm "mọi ô cập nhật vô hạn lần, bước giảm đủ chậm" vào bảo đảm của TD.
2. **L05-5-02.** Dải nhóm theo phương pháp, hàng theo lô kèm "vì tổng sai lệch bằng 0", "vì Markov", và phương sai viết bằng chữ.
3. **L05-5-01.** Hộp mô hình đếm, mũi tên khép vòng, câu kết có chiều, phóng to hình.
4. **L05-5-04.** Thêm "hội tụ" ở gạch 1, "bước đủ nhỏ so với số mẫu mỗi ô" ở gạch 3, điều kiện chọn nghiệm; có thể đổi các gạch thành cây ba nhánh.
5. **L05-5-05.** Đổi tiêu đề và dùng bộ bốn câu.
6. **L05-5-03, L05-5-07, L05-5-00.** "cả lượt bị cắt" ở hàng TD, nguồn AlphaGo, dòng khóa.

---

## 6. Câu hỏi cho tác giả

1. **Ký hiệu nội dòng trong ô bảng (L05-5-02).** Luật "≤ 4 ký hiệu nội dòng" có tính công thức trong ô bảng không? Nếu có, bản hiện tại có khoảng 7 ký hiệu, bản đề xuất ở mục 4 khoảng 5. Tôi không trừ điểm cho chỗ này.
2. **Bài tập của mạch 4 (L05-5-06).** Tệp bài tập không có bài về cập nhật theo lô, nên mạch 4 dùng bài 05.5 và 05.6 của ghi chú, và không có trang "Bài tập: …" riêng ngoài bài tập tổng hợp. Có coi đây là ngoại lệ hợp lệ không? Tôi không trừ điểm cho chỗ này.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: chuỗi phương pháp và lý do kể lại được từ L05-5-01, L05-5-03, L05-5-04, và "vì $T_\pi$ co" gỡ được một chỗ, nhưng còn bốn chỗ "không rút ra được" (tần suất của mô hình đếm, $\sigma^2$, Robbins–Monro, vì sao TD theo lô ra nghiệm mô hình đếm). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: L05-5-04 trả lời định tính, có điều kiện, khớp L05-1-10, và câu kết L05-5-01 đã có điều kiện, nhưng sơ đồ neo vẫn nêu TD hội tụ chỉ với bước Robbins–Monro và điều kiện chọn nghiệm chưa có chiều. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự trang đúng TB32 và sơ đồ neo khép vòng với L05-1-04, nhưng L05-5-02 thiếu hàng theo lô nên L05-5-04 nhảy bước, và điều kiện TD thay đổi qua các trang. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: L05-5-03 nay đủ cột, mỗi giới hạn mở đúng cải tiến kế tiếp và (2) có mục tiêu rõ, còn ô bảo đảm của TD thiếu giả thiết "mọi ô cập nhật vô hạn lần". |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: (1), (2), hai mục tiêu và $Y_i$ đều có nghĩa trên trang, còn $\sigma^2/n$ ở L05-5-01 và L05-5-02 chưa có nghĩa. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: đã có lý do cho bảo đảm của TD ("$T_\pi$ co") và của cách theo lô ("đọc cùng bảng $V_k$"), còn hai nghiệm theo lô thiếu lý do và kết quả Monte Carlo chưa gắn với tính Markov. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và một câu vận dụng tốt về cập nhật theo lô, nhưng câu 1 dễ hiểu nhầm và chưa câu nào kiểm giả thiết "mọi ô cập nhật vô hạn lần". |
