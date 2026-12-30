# Nhận xét của Codex: mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `3e20451` cộng thay đổi chưa commit; 8 trang (L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-05-du-doan-phi-mo-hinh.html#/5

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Đánh giá mạch 5 — Tổng kết, Bài 05

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của một chính sách cố định khi không biết hàm động lực của môi trường, chỉ quan sát được các lượt do chính sách ấy sinh ra. Em có thể học từ lợi tức hoặc từ phần thưởng và dự báo kế tiếp, rồi chọn thời điểm cập nhật bảng. Phần tổng kết giúp em so sánh các lựa chọn này, nhận biết điều kiện để tin vào kết quả và hiểu vì sao cùng một bộ dữ liệu có thể cho những đáp án khác nhau.

### 1.2. Các phương pháp và cách chúng hoạt động

**Mô hình đếm — mốc so sánh** (L05-1-08, L05-5-01, L05-5-04)

- **Ý tưởng.** Dùng những chuyển trạng thái đã quan sát để dựng một mô hình gần đúng của môi trường.
- **Cách làm.** Đếm xem từ mỗi trạng thái xe thường đi đâu, tính phần thưởng trung bình, rồi giải hệ phương trình đánh giá chính sách trên mô hình vừa dựng.
- **Vì sao làm được.** Mô hình đếm cung cấp những đại lượng còn thiếu để thực hiện phép đánh giá chính sách đã học ở Bài 04.
- **Giới hạn.** Khi ít dữ liệu, tần suất quan sát có thể khác xa xác suất thật.

Em nhớ cách làm từ mạch mở đầu. Riêng trên sơ đồ tổng kết, vì sao lại có nhãn “tần suất có thể sai” trước Monte Carlo thì **không rút ra được từ trang chiếu L05-5-01**. Hình không cho thấy công đoạn đếm nào.

**Monte Carlo lần ghé đầu tiên** (L05-5-01 đến L05-5-04)

- **Ý tưởng.** Dùng trung bình những gì thực sự xảy ra sau lần đầu ghé một trạng thái để dự đoán giá trị trạng thái ấy.
- **Cách làm.** Chờ lượt kết thúc, tính lợi tức ngược từ cuối lượt, duyệt xuôi để nhận ra lần ghé đầu tiên của từng trạng thái. Mỗi lần lấy được một mẫu hợp lệ, tăng bộ đếm của trạng thái ấy và cập nhật trung bình. Sang lượt mới, giữ bảng giá trị và bộ đếm.
- **Vì sao làm được.** Khi trạng thái có tính Markov và chính sách cố định, phần tương lai sau lần ghé có đúng phân phối cần dự đoán. Các lượt độc lập cho phép lấy trung bình những mẫu độc lập.
- **Khác cách trước.** Em lấy trung bình lợi tức trực tiếp, bỏ qua công đoạn dựng mô hình đếm.

Em kể được nhờ L05-2-04 đến L05-2-14. Mạch tổng kết nhắc kết quả không chệch nhưng không nhắc rõ vì sao lấy **lần ghé đầu** lại giúp có các mẫu độc lập giữa các lượt.

**Sai phân thời gian TD(0)** (L05-5-01 đến L05-5-04)

- **Ý tưởng.** Sau một chuyển, dùng dự báo ở trạng thái kế tiếp để thay cho phần tương lai chưa quan sát được.
- **Cách làm.** Quan sát phần thưởng và trạng thái kế tiếp. Đọc giá trị hiện có của trạng thái kế tiếp, chiết khấu rồi cộng với phần thưởng. So kết quả với dự báo cũ của trạng thái vừa rời và sửa dự báo theo độ chênh. Lặp lại sau mỗi chuyển.
- **Vì sao làm được.** Trung bình của mục tiêu này tương ứng với một lần cập nhật Bellman. Nếu các trạng thái được cập nhật đủ thường xuyên và bước học thích hợp, bảng tiến về giá trị cần tìm.
- **Khác Monte Carlo.** Em có thể cập nhật ngay. Đổi lại, sai số của ô kế tiếp có thể truyền vào mục tiêu hiện tại.

Em nhớ từ L05-3-10 rằng khi lượt bị cắt vẫn phải đọc giá trị ở điểm cắt. Nhưng liệu chỉ cần tính Markov và bước học Robbins–Monro là bảo đảm hội tụ khi mọi lượt đều bị cắt thì **không rút ra được từ trang chiếu L05-5-04**. Trang này thiếu điều kiện về số lần cập nhật từng ô.

**Cập nhật theo lô** (L05-5-01, L05-5-03, L05-5-04)

- **Ý tưởng.** Để việc đọc mẫu trước hay sau không làm thay đổi kết quả của một lượt quét, mọi mẫu cùng đọc một bảng dự báo.
- **Cách làm.** Giữ nguyên tập dữ liệu, chọn mục tiêu Monte Carlo hoặc TD, giữ nguyên bảng trong khi quét, cộng các sai lệch riêng cho từng trạng thái. Quét xong mới ghi đồng thời các ô, sau đó quét tiếp cho tới khi bảng thay đổi đủ ít hoặc hết số lượt quét cho phép.
- **Vì sao làm được.** Khi tổng sai lệch triệt tiêu, mục tiêu Monte Carlo cho trung bình mẫu, còn mục tiêu TD cho nghiệm đánh giá chính sách trên mô hình đếm.
- **Khác TD trực tuyến.** Mẫu sau không đọc ô vừa được mẫu trước sửa. Cả Monte Carlo và TD đều có thể cập nhật theo lô.

Điểm cuối rất quan trọng nhưng dễ bị quên. Nếu chỉ nhìn chuỗi bốn khối ở L05-5-01, em dễ tưởng cập nhật theo lô là một loại mục tiêu thứ ba.

Vì sao hai mục tiêu cho hai nghiệm khác nhau thì **không rút ra được từ trang chiếu L05-5-01, L05-5-03 và L05-5-04** nếu không quay lại L05-4-07 và L05-4-08.

### 1.3. Em hiểu các công thức chính như thế nào?

**Giá trị cần dự đoán và kỳ vọng của lợi tức** — L05-5-02, L05-5-05

- \(s\) là trạng thái đang xét, chẳng hạn Mát hoặc Nóng.
- \(\pi\) là chính sách cố định sinh ra dữ liệu.
- \(v_\pi(s)\) là giá trị thật cần ước lượng tại trạng thái đó.
- \(G_t\) là lợi tức tính từ thời điểm đang xét. Khi lấy đúng mẫu sau lần ghé, trung bình theo phân phối của những mẫu ấy bằng giá trị cần tìm.
- \(\gamma<1\) nhắc lại giả thiết chiết khấu của bài.

Em biết kết quả này nhờ mạch 2. Cụm “mẫu sau lần ghé” ở L05-5-05 chưa chỉ rõ em đang nói đến lợi tức hay một mẫu chuyển.

**Quy tắc cập nhật từng mẫu** — L05-5-03

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em đọc giá trị dự báo cũ trong ô của trạng thái đang xét. Mục tiêu \(Y\) cho biết mẫu vừa quan sát gợi ý giá trị nào. Lấy mục tiêu trừ dự báo cũ để biết cần sửa theo hướng nào và bao nhiêu. Bước học \(\alpha\) quyết định phần sai lệch được đưa vào bảng. Kết quả ghi đè lên ô cũ.

Đây là công thức dễ kể lại nhất của mạch, đặc biệt nhờ cách tô màu giá trị và mục tiêu đã dùng từ L05-2-07.

**Mục tiêu Monte Carlo và bước học** — L05-5-01 đến L05-5-03

\[
Y=G_t,\qquad \alpha_n=\frac1n,\qquad
\operatorname{Var}=\frac{\sigma^2}{n}.
\]

- Mục tiêu là lợi tức thực sự quan sát được từ lần ghé đầu tiên.
- \(n\) đếm số mẫu hợp lệ đã lấy tại trạng thái đang xét. Chọn bước học bằng nghịch đảo số mẫu là trường hợp riêng giúp quy tắc cập nhật trở thành phép tính trung bình mẫu.
- \(\sigma^2\) đo mức phân tán của một mẫu lợi tức tại trạng thái đó. Chia cho số mẫu độc lập cho phương sai của trung bình mẫu.

Riêng ký hiệu \(\operatorname{Var}\) đang chỉ phương sai của đại lượng nào thì **không rút ra được từ trang chiếu L05-5-02** một cách chắc chắn. Em phải nhớ công thức đầy đủ ở L05-2-15.

**Mục tiêu TD và kỳ vọng của nó** — L05-5-02, L05-5-03

\[
Y=R+\gamma V(s'),\qquad (T_\pi V)(s).
\]

\(R\) là phần thưởng của chuyển vừa quan sát, \(s'\) là trạng thái kế tiếp. Em lấy dự báo ở đó, chiết khấu rồi cộng với phần thưởng để có mục tiêu cập nhật ô hiện tại.

Khi giữ bảng cố định, trung bình của mục tiêu là kết quả áp dụng toán tử Bellman của chính sách vào bảng hiện có. Khi bảng đúng, kỳ vọng ấy bằng giá trị thật.

Từ bảng tổng kết, vì sao **bảng cố định** chưa đủ để kết luận mục tiêu không chệch và vì sao **bảng đúng** làm giảm phương sai thì **không rút ra được từ trang chiếu L05-5-02**. Hai kết quả được đặt cạnh nhau nhưng chưa có câu nối.

**Cập nhật theo lô** — L05-5-03

\[
V(s)\leftarrow V(s)+\alpha\Delta(s),\qquad
\Delta(s)=\sum_{i:s_i=s}[Y_i-V(s)].
\]

Em chọn các mẫu có trạng thái xuất phát là \(s\). Với mỗi mẫu \(i\), lấy mục tiêu tương ứng trừ dự báo của cùng trạng thái ở đầu lượt quét. Cộng tất cả sai lệch, nhân với bước học rồi ghi kết quả vào bảng.

Em hiểu \(n(s)\) là số mẫu được dùng cho trạng thái ấy. Khi nhiều mẫu cùng đóng góp vào một lần ghi, cùng một bước học có thể làm bảng thay đổi mạnh hơn.

Tuy nhiên, những điều sau **không rút ra được từ trang chiếu L05-5-03** nếu không nhớ lại mạch 4.

- Mọi lần xuất hiện của \(V\) ở vế phải đều phải đọc bảng đầu lượt quét.
- Số mẫu \(n(s)\) phụ thuộc cách chọn mục tiêu.
- “Cần \(\alpha n(s)\) nhỏ” nghĩa là nhỏ đến mức nào và đây là điều kiện đủ hay điều kiện cần.

**Điều kiện Robbins–Monro** — L05-5-01 đến L05-5-04

Em nhớ từ L05-3-13 rằng các bước học phải cho phép bảng tiếp tục dịch chuyển đủ xa nhưng đồng thời phải làm ảnh hưởng của nhiễu giảm dần. Bước học lấy nghịch đảo số lần cập nhật là một lựa chọn thỏa hai điều kiện.

Ý nghĩa đó **không rút ra được từ trang chiếu L05-5-01 đến L05-5-04** nếu chỉ đọc tên Robbins–Monro.

---

## 2. Nhận định chung

**Mạch đã có đủ thành phần của một phần tổng kết tốt, nhưng sinh viên vẫn phải tự nối ba việc quan trọng: chọn mục tiêu, chọn thời điểm ghi bảng và kiểm tra điều kiện bảo đảm.**

Điểm mạnh nhất là bài đã chuẩn bị được một ví dụ xuyên suốt đủ giàu để giải thích cả ba việc. Đáng tiếc, đến mạch 5, ví dụ ấy gần như chỉ còn hai tên trạng thái trong sơ đồ.

Điểm cần sửa trước tiên là điều kiện hội tụ ở L05-5-04. Tiếp theo là cách biểu diễn quan hệ giữa Monte Carlo, TD và cập nhật theo lô ở L05-5-01, L05-5-03.

**Phạm vi kiểm tra.** Tôi dùng tám ảnh làm căn cứ đánh giá hình thức, `mach.md` để đọc công thức và lượt bấm, `cac-mach-khac.md` để xác định kiến thức đã học. Đường dẫn trực tuyến không truy cập được qua công cụ duyệt web, nhưng đã đối chiếu được bản HTML, `lecture-note.md`, `exercises.md` và công cụ `deck_lint.py` trong kho học phần cục bộ. Không dùng ghi chú diễn giả để bổ sung lời kể của sinh viên. Chỉ chấm mạch 5.

## 3. Kiểm tra trình tự NT-RL-14

Bài có **một bài toán, một thuật toán chính và hai cải tiến**. Mô hình đếm là mốc so sánh. Cấu trúc năm mạch phù hợp với cách tổ chức này.

### Mười bước của bài

1. **Bài toán — đạt.** L05-1-01 không có câu luận điểm. L05-1-05 nêu đúng giới hạn của Bài 04, đầu vào thiếu \(p\) và đầu ra là bảng xấp xỉ \(v_\pi\). L05-1-10 đặt câu hỏi trung tâm đúng vị trí.
2. **Ví dụ — đạt.** L05-1-06 đến L05-1-08 dùng xe đua, chính sách chọn đều, \(\gamma=\tfrac12\), hai lượt quan sát và sai số của mô hình đếm.
3. **Ứng dụng — đạt.** L05-1-09 phân biệt vai trò của Monte Carlo trong AlphaGo với TD trong TD-Gammon. L05-5-07 có nguồn tương ứng. Ghi chú bài giảng §1.3 cũng xác nhận phạm vi ứng dụng.
4. **Tính chất — đạt.** L05-2-01 đến L05-2-05 đi từ kỳ vọng lợi tức đến lần ghé thứ \(k\), có trực quan Markov và ý tưởng chứng minh.
5. **Ý tưởng — đạt.** L05-2-06 đến L05-2-09 có cập nhật tính tay, hình dịch chuyển dự báo và quan hệ giữa quy tắc tổng quát với trường hợp \(\alpha_n=1/n\).
6. **Thuật toán và chạy tay — đạt.** L05-2-10 có thủ tục chính và hàm con. L05-2-11, L05-2-12 ngay sau đó cho hiện dần các bước, kể cả các lần ghé bị bỏ qua.
7. **Cài đặt — đạt.** L05-2-13 nêu các điểm dễ sai bằng lời, gồm lượt bị cắt, thứ tự duyệt và dữ liệu phải giữ.
8. **Đánh giá — đạt.** L05-2-14 đến L05-2-18 có không chệch, hội tụ, phương sai, ảnh hưởng của bước hằng và chi phí.
9. **Cải tiến — đạt về trình tự.** L05-3-01 nêu trường hợp Monte Carlo không cập nhật được lần nào. L05-3-02 đến L05-3-14 có ý tưởng, phần đổi, chạy cùng lượt và đánh giá riêng. L05-4-01 mở bằng độ lệch \(1{,}36\) khi đảo thứ tự, sau đó có cập nhật tính tay, thuật toán, hai nghiệm và điều kiện hội tụ.
10. **Bài tập — đạt phần chính, có một điểm cần phân biệt.** L05-2-19, L05-3-15, L05-4-12 đều có câu hỏi nhanh. L05-2-20 và L05-3-16 có đề bài. L05-4-13 đến L05-4-15 đặt bài tổng hợp và lời giải đúng cuối mạch nội dung cuối. Riêng mạch 4 không có bài riêng từ `exercises.md`, do chính tệp này xác nhận không có bài phù hợp. Tôi tách vấn đề đó sang mục Câu hỏi cho tác giả.

### Điểm trừ về trình tự thuộc mạch 5

**L05-5-01 → L05-5-02 → L05-5-03 — Mạch dẫn dắt.**

Sau khi nhận diện các phương pháp trên sơ đồ, sinh viên gặp ngay bảng định lý và điều kiện hội tụ. Đến trang sau mới được nhìn lại công thức cập nhật và dữ liệu từng phương pháp sử dụng.

Như vậy, phần ôn tập đang yêu cầu nhớ bảo đảm của một phép cập nhật trước khi khôi phục được cách phép cập nhật ấy hoạt động. Đây là chỗ chuyển thiếu lý do rõ nhất của mạch.

**Đề xuất đổi thứ tự hai trang hiện có**, giữ nguyên các trang còn lại.

- L05-5-00 — kiến thức cần nắm.
- L05-5-01 — phương pháp nào ra đời để giải quyết giới hạn nào.
- **L05-5-03 — mỗi phương pháp đọc gì và ghi khi nào.**
- **L05-5-02 — điều kiện nào cho phép tin vào kết quả.**
- L05-5-04 — trả lời câu hỏi trung tâm.
- L05-5-05 — tự kiểm tra.
- L05-5-06, L05-5-07 — bài tập và nguồn.

Không cần lặp lại vòng thuật toán đầy đủ trong Tổng kết.

## 4. Góp ý chi tiết từng trang

### L05-5-00 — Tổng kết

**Tiêu chí: Ý đồ của mạch.**

Ba dòng khóa hiện có bao quát đúng nội dung và đúng quy định trang tiêu đề mạch. Không thiếu câu dẫn.

Dòng đầu đang gộp hai phân biệt quan trọng vào một dòng khá dài. Sinh viên có thể đọc lướt qua mà không nhận ra đây là hai lựa chọn có thể kết hợp với nhau.

Đề xuất chia thành bốn cụm kiến thức:

- mục tiêu Monte Carlo và mục tiêu TD
- ghi sau từng mẫu và ghi sau mỗi lượt quét
- điều kiện không chệch và hội tụ
- hai nghiệm khi học trên dữ liệu cố định

Cách này chuẩn bị trực tiếp cho hình và bảng tiếp theo, vẫn dưới năm cụm, không thêm câu luận điểm.

### L05-5-01 — Bốn khối, bảo đảm và giới hạn

**Tiêu chí: Ý đồ của mạch, Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là trang có nhiều tiềm năng cải thiện nhất về trực quan.

**Vấn đề thứ nhất — hình quá nhỏ so với nhiệm vụ của nó.**

Trong ảnh 1600 × 900, bốn khối chính chỉ chiếm khoảng một nửa chiều rộng trang. Các nhãn bảo đảm và giới hạn nhỏ hơn nhiều so với hai câu văn phía trên và phía dưới. Khi trình chiếu ở lớp, sinh viên ngồi xa dễ đọc được kết luận nhưng không đọc được đường dẫn tới kết luận.

**Vấn đề thứ hai — mũi tên đầu thiếu đối tượng.**

“Tần suất có thể sai” là giới hạn của mô hình đếm ở L05-1-08. Khối đầu chỉ có lượt quan sát và bảng trống, nên sinh viên phải tự nhớ đã từng dựng mô hình đếm.

**Vấn đề thứ ba — hình tuyến tính che mất hai lựa chọn độc lập.**

Chuỗi Monte Carlo → TD(0) → cập nhật theo lô đúng với lịch sử dẫn dắt của bài. Tuy nhiên, nó dễ tạo cảm giác cập nhật theo lô thay thế TD theo cùng cách TD thay thế việc chờ lợi tức.

**Hình đề xuất**

Giữ chuỗi bốn khối theo TB32, mở rộng hình gần hết chiều ngang hữu dụng.

- **Khối bài toán.** Giữ hai dải lượt xe đua, hai ô Mát và Nóng. Thêm một nhánh nhỏ biểu diễn mô hình đếm bằng các mũi tên chuyển trạng thái. Đặt nét đứt “Tần suất có thể sai” sát nhánh này.
- **Khối Monte Carlo.** Vẽ một dải Mát → Nóng → Mát → Nóng → Quá nhiệt. Tô lần ghé Mát đầu tiên và dùng ngoặc ôm phần còn lại của lượt. Mũi tên từ cuối lượt quay về ô Mát.
- **Khối TD(0).** Dùng lại chính dải đó, chỉ làm nổi chuyển đầu và đường đọc từ ô Nóng sang mục tiêu cập nhật Mát. Làm mờ phần tương lai còn lại.
- **Khối theo lô.** Hai dải lượt cùng đọc bảng đầu lượt quét, mỗi dải đóng góp vào tổng sai lệch, rồi một mũi tên duy nhất đi sang bảng mới. Phía dưới tách hai đầu ra theo mục tiêu Monte Carlo và TD.

Giữ màu xanh lục cho giá trị bảng, tím cho mục tiêu, cam cho phần thưởng. Viền nét đứt tiếp tục chỉ giới hạn. Không đưa số liệu của ví dụ vào hình.

**Cách hiện dần.** Tận dụng bốn lượt bấm hiện có. Mỗi lần hiện một cách đọc dữ liệu và giới hạn tương ứng. Lượt cuối hiện hai nghiệm và câu kết về sự phụ thuộc vào dữ liệu.

Có thể thay tiêu đề mô tả cấu trúc “Bốn khối, bảo đảm và giới hạn” bằng **“Tổng kết: Từ lượt quan sát đến bảng giá trị”**.

### L05-5-02 — Kết quả chính và điều kiện hội tụ

**Tiêu chí: Trả lời câu hỏi trung tâm, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Bảng hiện tại có ưu điểm lớn là đặt giả thiết cạnh kết luận. Cần giữ cách tổ chức đó.

Có bốn chỗ cần sửa.

**a. Phân biệt mẫu với ước lượng**

Dòng “Lần ghé đầu, \(\alpha_n=1/n\), lượt kết thúc” chưa gọi tên đại lượng đang được đánh giá. Cột kết luận chỉ ghi \(\operatorname{Var}=\sigma^2/n\).

Đề xuất dùng tên hàng **“Trung bình lợi tức lần ghé đầu”** và viết rõ

\[
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}{n}.
\]

Nhờ vậy, sinh viên thấy phương sai giảm theo số mẫu là phương sai của trung bình, trong khi lợi tức riêng lẻ vẫn có thể rất phân tán.

**b. Khôi phục đúng điều kiện Monte Carlo**

Theo Định lý 05.12 của ghi chú và L05-2-14, cần phân biệt:

- Có xác suất dương ghé trạng thái đang xét.
- Các lượt độc lập, cùng phân phối và kết thúc hầu chắc chắn.
- Dùng trung bình các mẫu lần ghé đầu.

Bảng hiện tại chia các giả thiết này giữa hai hàng mà không biểu thị rõ hàng sau kế thừa hàng trước. Nên nhóm hai hàng Monte Carlo bằng một vùng nền chung hoặc một ô giả thiết dùng chung.

Kết luận cũng nên nhắc **hội tụ hầu chắc chắn**, vì đây là một trong những kết quả chính của mạch 2.

**c. Phân biệt ba trạng thái của bảng TD**

Đây là điểm dễ gây nhầm nhất về lý thuyết.

- **Bảng cố định** cho phép tính kỳ vọng của mục tiêu bằng \((T_\pi V)(s)\).
- **Bảng đúng** là điều kiện đủ để mục tiêu không chệch và có phương sai không lớn hơn lợi tức.
- **Bảng đang học** có thể sai, nên chưa bảo đảm hai tính chất trên.

Nên đặt ba ý này gần nhau. Dòng phương sai hiện tại có điều kiện đúng nhưng thiếu câu giải thích vì sao phải có điều kiện ấy.

**d. Sửa điều kiện hội tụ của TD**

Thay “được ghé vô hạn lần” bằng **“Mỗi ô được cập nhật vô hạn lần”**. Đây là cách phát biểu sát Định lý 05.23 và đặc biệt cần khi xét lượt bị cắt.

Trong giả thiết chung, nên giữ nội dung thưởng bị chặn đã nêu ở L05-1-02. Có thể rút gọn tiêu đề cột “Giả thiết không được bỏ” thành “Điều kiện” để dành chỗ.

**Trực quan đề xuất.** Dùng khoảng trắng phía dưới bảng để đặt một hình nhỏ gồm hai phần trên cùng dải lượt xe đua. Phần trên giữ toàn bộ đuôi lợi tức ngẫu nhiên. Phần dưới thay đuôi ấy bằng một ô giá trị đúng. Chú thích ngắn “Phần tương lai đã được lấy kỳ vọng”.

Hình này nhắc lại trực giác phương sai toàn phần của L05-3-12 mà không cần đưa thêm một chứng minh dài lên trang.

### L05-5-03 — Ba phương pháp

**Tiêu chí: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán, Mạch dẫn dắt.**

Đây là trang nên được đặt ngay sau sơ đồ neo.

Bảng đã đủ năm cột theo yêu cầu. Hai công thức cập nhật cũng cho thấy được cấu trúc chung của các phương pháp. Tuy nhiên, một số ô ngắn tới mức mất quan hệ nhân quả.

**Cột quy tắc cập nhật**

- Giữ công thức cập nhật từng mẫu.
- Với cập nhật theo lô, khôi phục chỉ số lượt quét đã dùng ở L05-4-03.

\[
V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s),\qquad
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)].
\]

Chỉ số \(k\) giúp sinh viên nhìn trực tiếp thấy mọi mẫu cùng đọc một phiên bản của bảng. Cần bảo đảm mục tiêu TD cũng đọc giá trị kế tiếp từ phiên bản đó.

Có thể thay câu dẫn bằng:

> Từng mẫu sửa bảng ngay. Theo lô, mọi mẫu cùng đọc bảng đầu lượt quét.

Ở đây “từng mẫu” của Monte Carlo là lợi tức hợp lệ đã tính xong sau khi lượt kết thúc.

**Cột dữ liệu và điều kiện dừng**

“Đủ lượt” là một cụm chưa rõ nghĩa. Sinh viên có thể hiểu rằng đạt một số lượt nào đó sẽ bảo đảm hội tụ.

Nên phân biệt số lượt được giao cho thuật toán với điều kiện hội tụ khi số mẫu tăng vô hạn.

- Monte Carlo dùng lượt hoàn chỉnh và dừng theo số lượt đã chọn.
- TD(0) dùng từng chuyển, kể cả chuyển cuối trước điểm cắt.
- Theo lô dùng tập cố định và dừng theo ngưỡng thay đổi hoặc giới hạn số lượt quét.

**Cột bảo đảm và giới hạn**

Đề xuất chỉnh nội dung từng hàng như sau, thay thế chữ hiện có để giữ mật độ.

- **Monte Carlo lần ghé đầu.** Bảo đảm trung bình mẫu không chệch dưới các giả thiết đã nêu. Giới hạn “Phải chờ lượt kết thúc” mở đúng sang TD.
- **TD(0).** Bảo đảm hội tụ khi mỗi ô được cập nhật vô hạn lần với bước học thích hợp. Giới hạn “Đảo thứ tự có thể đổi kết quả” mở trực tiếp sang cập nhật theo lô.
- **Cập nhật theo lô.** Bảo đảm mỗi lượt quét không phụ thuộc thứ tự mẫu khi giữ cùng bảng đầu lượt quét. Giới hạn “Phải lưu và quét lại dữ liệu”.

Ô “hai nghiệm, theo mục tiêu” hiện nay quá cô đọng. Nên ghi rõ hai nghiệm ở L05-5-01 và L05-5-04, còn hàng theo lô của bảng này dành cho cơ chế khắc phục sự phụ thuộc thứ tự.

**Điểm toán học cần sửa riêng.** Cụm “cần \(\alpha n(s)\) nhỏ” dễ khiến sinh viên hiểu đây là điều kiện cần chung cho cả hai mục tiêu. L05-4-07, L05-4-11 và các Mệnh đề 05.26–05.27 cho hai điều kiện đủ khác nhau:

- Monte Carlo theo lô có \(0<\alpha n(s)<2\).
- TD theo lô có \(0<\alpha n(s)\leq1\), với \(\gamma<1\).

Không cần chép cả hai bất đẳng thức vào Tổng kết. Có thể thay bằng **“Bước học phụ thuộc số mẫu mỗi ô”** và giữ điều kiện đủ chi tiết ở mạch 4.

### L05-5-04 — Vấn đề trung tâm

**Tiêu chí: Trả lời câu hỏi trung tâm, Ý đồ của mạch.**

Đây là trang ưu tiên sửa cao nhất.

Trang đã quay lại câu hỏi của L05-1-10 và trả lời theo ba tình huống. Cách tổ chức này đúng. Tuy nhiên, câu trả lời TD có nguy cơ khiến sinh viên vận dụng sai.

**Phản ví dụ ngay trên xe đua.** Giả sử mọi lượt bắt đầu ở Mát và nhật ký luôn ngừng ghi ngay khi xe tới Nóng. TD vẫn có thể cập nhật Mát bằng cách đọc ô Nóng, nhưng chưa từng quan sát chuyển nào rời Nóng để học giá trị ô ấy. Tính Markov và bước học Robbins–Monro chưa đủ để bảo đảm hội tụ toàn bảng.

Đó chính là lý do điều kiện bị lược bỏ ở trang kết luận không thể xem là chi tiết phụ.

Ngoài ra:

- Hộp câu hỏi nên khôi phục điều kiện **không biết hàm động lực**.
- Kết quả theo lô nên nói rõ đây là nghiệm khi hội tụ trên tập dữ liệu cố định.
- Điều kiện chung nên được đặt ở trang kết quả ngay trước đó để tránh lặp nguyên định lý.

**Bản chữ đề xuất cho trang này**, trong giới hạn 80 âm tiết theo cách đếm của học phần:

> **Câu hỏi:** Không biết \(p\), từ các lượt theo \(\pi\) cố định, ước lượng \(v_\pi\) thế nào?
>
> - Với lượt độc lập, cùng phân phối, kết thúc hầu chắc chắn, trung bình lợi tức lần ghé đầu không chệch.
> - TD(0) dùng cả lượt bị cắt và hội tụ nếu mỗi ô được cập nhật vô hạn lần với bước Robbins–Monro.
> - Khi hội tụ, MC theo lô cho trung bình mẫu, TD theo lô cho giá trị mô hình đếm.

Bản này dùng các giả thiết chung của trang liền trước, gồm tính Markov, thưởng bị chặn, chính sách cố định và hệ số chiết khấu phù hợp. Điều kiện xác suất ghé dương và điều kiện bước học theo lô cần được giữ rõ ở các trang tương ứng.

**Về trực quan**, giữ hộp câu hỏi và ba lượt bấm. Thay ba dấu đầu dòng bằng ba hình nhỏ có cùng phong cách với sơ đồ neo:

- Dải lượt đi tới Quá nhiệt.
- Dải lượt bị cắt ở Nóng, có đường đọc ô Nóng.
- Hai dải lượt đi vào cùng bảng đầu lượt quét.

Sinh viên có thể nhận diện tình huống từ dữ liệu trước khi đọc tên phương pháp.

### L05-5-05 — Câu hỏi tự kiểm tra

**Tiêu chí: Câu hỏi tự kiểm tra, Cân bằng trực giác–chứng minh.**

Ba câu hiện tại có cấu trúc tốt. Hai câu kiểm tra kiến thức và một câu yêu cầu chọn phương pháp.

Tuy nhiên, câu cuối gần như lặp lại đúng tình huống vừa được trả lời ở L05-5-04. Sinh viên có thể trả lời “TD(0), Markov, Robbins–Monro” bằng cách nhớ nguyên dòng trước, đồng thời bỏ sót điều kiện quan trọng nhất.

**Bản đề xuất đã kiểm tra mật độ, đúng 35 âm tiết:**

> **Câu hỏi:** trả lời và nêu kết quả đã dùng.
>
> 1. Vì sao lợi tức lần ghé đầu không chệch?
> 2. Khi nào mục tiêu TD không chệch?
> 3. Lượt bị cắt tại Nóng. TD đọc ô nào?

Ba câu lần lượt kiểm tra:

- Tính Markov và kỳ vọng của lợi tức tại lần ghé đầu.
- Sự phân biệt giữa bảng cố định và bảng đúng. \(V=v_\pi\) là một điều kiện đủ, không nên đòi sinh viên khẳng định đó là điều kiện cần.
- Sự phân biệt giữa điểm cắt và trạng thái kết thúc. Phải đọc \(V(\mathrm N)\), dù chưa quan sát phần còn lại của lượt.

Nếu muốn kiểm tra sâu hơn về hội tụ, có thể dùng một phiên bản khác của câu cuối, thay thế câu hiện tại và rút chữ ở hai câu trước:

> Mọi lượt từ Mát đều bị cắt khi tới Nóng. Bảng TD có bảo đảm hội tụ không?

Đây là tình huống vận dụng tốt hơn vì buộc sinh viên kiểm tra dữ liệu có cho phép cập nhật từng trạng thái hay không.

Không cần thêm trang lời giải cho phần tự kiểm tra.

### L05-5-06 — Bài tập về nhà

**Tiêu chí: Mạch dẫn dắt.**

Bảng rõ, dễ đọc, ánh xạ đúng các nhóm bài tập với từng mạch. Tôi đã đối chiếu các số bài với ghi chú và `exercises.md`.

Ô cuối bên phải để trống là có căn cứ. Tuy nhiên, sinh viên có thể nghĩ người soạn quên điền.

Đề xuất thay ô trống bằng **“Xem bài trong ghi chú”** hoặc dấu gạch ngang. Ưu tiên cách thứ nhất vì cho biết ngay nơi tìm bài.

Đây là tinh chỉnh nhỏ, không phải thiếu bài tập của phần Tổng kết.

### L05-5-07 — Tài liệu tham khảo

**Tiêu chí: Mạch dẫn dắt.**

Trang có đủ nguồn cho các ứng dụng và ghi công ví dụ xe đua. Tên liên kết “Bài tiếp theo” không nêu tên hay số hiệu bài sau, phù hợp quy định.

Có thể giúp sinh viên tra cứu nhanh hơn bằng cách gắn chủ đề với nguồn:

- Sutton và Barto — Monte Carlo, TD và ứng dụng.
- Szepesvári — điều kiện hội tụ.
- Silver và cộng sự — AlphaGo, AlphaGo Zero.
- Tesauro — TD-Gammon.

Giữ thông tin thư mục và số mục hiện có trong phạm vi mật độ cho phép. Không cần bổ sung tài liệu mới.

## 5. Ba liên hệ nên làm nổi bật hơn

### 5.1. Hai loại mục tiêu và hai thời điểm ghi bảng

**L05-5-01, L05-5-03 — Ý đồ của mạch, Bảng phương pháp và giới hạn.**

Đây nên là kiến thức tổ chức toàn bộ phần Tổng kết.

Có hai câu hỏi độc lập mà sinh viên cần tự trả lời được:

- Mục tiêu lấy từ lợi tức đã quan sát hay từ phần thưởng và dự báo kế tiếp?
- Bảng thay đổi ngay sau mỗi mẫu hay sau khi quét xong toàn bộ dữ liệu?

Có thể dùng một hình nhỏ bốn ô ở phần dưới sơ đồ L05-5-01, thay cho các hộp bảo đảm đang lặp lại bảng trang sau.

Hai cột là **mục tiêu Monte Carlo** và **mục tiêu TD**. Hai hàng là **ghi sau từng mẫu** và **ghi sau lượt quét**. Hàng trên đặt hai thuật toán đã học. Hàng dưới đặt hai nghiệm theo lô.

Màu của mục tiêu giữ nguyên khi chuyển từ hàng trên xuống hàng dưới. Biểu tượng bảng thay đổi theo hàng.

Hình này giải thích được vì sao học phần gọi tên ba phương pháp nhưng có hai loại mục tiêu.

### 5.2. Ba kết quả và ba lý do ngắn

**L05-5-02 — Cân bằng trực giác–chứng minh.**

Mạch 2–4 đã có chứng minh, nên Tổng kết chỉ cần khôi phục ý chính.

- **Monte Carlo.** Sau khi tới Mát, quá khứ trước đó không làm thay đổi phân phối tương lai. Vì vậy mỗi lượt độc lập có thể góp một mẫu thích hợp.
- **TD.** Khi bảng đúng, giá trị kế tiếp đã lấy kỳ vọng phần tương lai. Vì vậy mục tiêu một bước loại được một phần biến động của lợi tức.
- **Theo lô.** Khi tổng sai lệch bằng không, bảng khớp trung bình các mục tiêu. Mục tiêu Monte Carlo cố định cho trung bình mẫu. Mục tiêu TD phụ thuộc bảng cho phương trình của mô hình đếm.

Nên phân bổ ba trực giác này lần lượt vào hình L05-5-01, bảng L05-5-02 và công thức L05-5-03, tránh dồn thêm một trang chứng minh.

### 5.3. Vì sao không thể xếp hạng MC và TD vô điều kiện

**L05-5-01, L05-5-04 — Liên kết ví dụ–toán, Trả lời câu hỏi trung tâm.**

Câu “Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu” hiện tại hoàn toàn đúng. Nhưng đây là một kết luận sinh viên dễ thuộc mà chưa giải thích được.

Nên thay bằng một đối chiếu định tính trực quan ở lượt bấm cuối L05-5-01.

- **Xe đua.** Vẽ mũi tên Mát → Nóng đậm quá mức trong mô hình đếm. Chú thích rằng tần suất chuyển bị ước lượng quá cao kéo giá trị xuống. Monte Carlo lần ghé đầu gần giá trị thật hơn trên dữ liệu này.
- **A–B.** Vẽ một mũi tên A → B và nhiều dải dữ liệu cùng đi qua B. Chú thích rằng TD tận dụng thêm mẫu ở B để ước lượng A khi giả thiết Markov phù hợp.

Chỉ dùng lại hình kết quả của L05-4-09 và L05-4-10, không tính tay, không dùng số của ví dụ trong Tổng kết.

Cần giữ đúng mức độ khẳng định. Trên hai lượt xe đua, Monte Carlo lần ghé đầu thực sự có sai số nhỏ hơn TD theo lô ở cả hai trạng thái. Trong A–B, TD **được kỳ vọng** có sai số nhỏ hơn nhờ sử dụng được nhiều mẫu liên quan hơn.

## 6. Kiểm tra luật trình bày và phương án sửa trong tám trang

Tôi đã chạy công cụ kiểm tra mật độ của học phần trên bản HTML cục bộ có cùng nội dung với tám trang được gửi.

- Toàn bài có **72 trang, 5 mạch**, đã chạm trần số trang.
- L05-5-01 có số đếm 24.
- L05-5-02, L05-5-03, L05-5-04 lần lượt có số đếm **76, 77, 78**, đều sát trần 80.
- L05-5-05 có số đếm **40**, đúng trần.
- L05-5-06 và L05-5-07 lần lượt có số đếm 31 và 54.
- Trung vị toàn bài hiện là **37**, vượt trần 35.

Tôi đã thử thay riêng ba câu hỏi của L05-5-05 bằng bản 35 âm tiết ở trên trong bộ nhớ và chạy lại công cụ. **Trung vị toàn bài giảm từ 37 xuống 35.** Không cần thêm trang hay thu nhỏ chữ. Khi áp dụng các đề xuất khác vẫn cần kiểm tra lại mật độ toàn bài.

Về công thức, L05-5-02 có sáu biểu thức nội dòng nếu đếm cả các ô bảng trong `mach.md`. Công cụ hiện hành tách công thức trong bảng khỏi phép đếm nội dòng. Để đồng thời đáp ứng cách hiểu chặt của yêu cầu tác giả, có thể bỏ \(\alpha_n=1/n\) khỏi hàng kết quả MC vì đã có ở bảng phương pháp, và dùng chữ “giá trị thật” ở hàng hội tụ TD. Khi đó còn bốn biểu thức.

Các quy định khác được đáp ứng hoặc cần giữ nguyên:

- L05-5-00 có dòng khóa đúng chức năng, không thêm dòng dẫn.
- Mạch 5 không giới thiệu khái niệm toán học mới cần triển khai lại toàn bộ chu trình định nghĩa, ví dụ, phi ví dụ, tính chất và ứng dụng.
- Không định nghĩa lại Bellman, toán tử \(T_\pi\), tính co hoặc đánh giá chính sách lặp.
- Các số thứ tự trong công thức và câu hỏi đang có chức năng tham chiếu. Không cần biến chúng thành huy hiệu.
- Không cần thêm số liệu thay vào công thức của Tổng kết theo TB32.
- Không dùng ghi chú diễn giả để bù điều kiện còn thiếu trên mặt trang.

### Thứ tự ưu tiên sửa

1. **L05-5-04, L05-5-02 — Trả lời câu hỏi trung tâm.** Bổ sung đúng điều kiện hội tụ TD và điều kiện Monte Carlo.
2. **L05-5-01, L05-5-03 — Ý đồ của mạch, Bảng phương pháp và giới hạn.** Làm rõ hai mục tiêu và hai thời điểm ghi, nối giới hạn với cải tiến.
3. **L05-5-02, L05-5-03 — Mạch dẫn dắt.** Đưa bảng phương pháp lên trước bảng kết quả.
4. **L05-5-05 — Câu hỏi tự kiểm tra.** Chuyển câu cuối thành tình huống vận dụng cụ thể và đưa trung vị toàn bài về trần.
5. **L05-5-01, L05-5-02 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.** Dùng lại dải lượt xe đua, các ô giá trị và phần tương lai được lấy kỳ vọng.

## 7. Câu hỏi cho tác giả

**L05-4-12 đến L05-4-15, L05-5-06 — quy định bài tập cuối mạch theo NT-RL-14.**

`exercises.md` ghi rõ không có bài phù hợp về cập nhật theo lô trong nguồn giáo trình được phép, nên sử dụng bài 05.5 và 05.6 của ghi chú. Bài tổng hợp 05.6 đã có lời giải ở cuối mạch 4.

Trong trường hợp này, học phần có coi bài lấy từ ghi chú là ngoại lệ hợp lệ cho yêu cầu mỗi mạch thuật toán phải kết bằng một đề từ `exercises.md` không?

Tôi không tính điểm trừ cho vấn đề này, không đề xuất tự thêm bài ngoài nguồn đã duyệt và không chuyển bài tổng hợp sang mạch 5.

## 8. Bảng điểm

Điểm chấm bản hiện tại trước khi áp dụng các đề xuất.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — L05-5-00 và L05-5-04 cho thấy mục đích, nhưng L05-5-01 chưa giúp tự kể rõ quan hệ giữa mục tiêu và thời điểm ghi. |
| Trả lời câu hỏi trung tâm | 7,5 | Mốc 7–8 — L05-5-04 trả lời đúng ba tình huống nhưng thiếu điều kiện cập nhật vô hạn lần của TD và điều kiện đạt nghiệm theo lô. |
| Mạch dẫn dắt | 8 | Mốc 8 — Chuỗi phương pháp hợp lý, nhưng L05-5-02 đưa bảo đảm lên trước khi L05-5-03 khôi phục quy tắc cần đánh giá. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8 — L05-5-03 đủ hàng và cột, nhưng “thứ tự”, “đủ lượt” và “cần \(\alpha n(s)\) nhỏ” chưa diễn đạt đủ quan hệ và điều kiện. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8 — L05-5-01 đến L05-5-03 còn thiếu đường nối từ lượt xe đua tới mục tiêu, phương sai của ước lượng và bảng đầu lượt quét. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7 — L05-5-02 và L05-5-04 có các kết quả chính nhưng thiếu trực giác giải thích phương sai TD và nguồn gốc hai nghiệm theo lô. |
| Câu hỏi tự kiểm tra | 8,5 | Mốc 8–9 — L05-5-05 có cả câu khái niệm và vận dụng, nhưng câu cuối lặp tình huống vừa được trả lời và chưa kiểm tra được điều kiện dễ bỏ sót nhất. |
