# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `a192161`; 8 trang (L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach5-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét mạch 5 "Tổng kết", Bài 05: bản đã sửa theo nhận xét lần trước

**Căn cứ.** Tôi đọc tám ảnh trong `trang/`, đọc công thức và các lượt bấm trong `mach.md`, và dùng `cac-mach-khac.md` để biết sinh viên đã học những gì. Không có ảnh của bản cũ. Vì vậy tôi xác định "đã sửa hay chưa" bằng cách so mặt trang hiện tại với những câu chữ mà `nhan-xet-truoc.md` trích lại nguyên văn. Tôi không truy cập mạng và không đọc ghi chú diễn giả.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của một chính sách cố định khi không biết hàm động lực, chỉ có các lượt do chính sách ấy sinh ra. Phần tổng kết xếp lại ba cách làm thành một chuỗi: Monte Carlo lần ghé đầu, rồi TD(0), rồi cập nhật theo lô. Mỗi cách sinh ra để gỡ giới hạn của cách trước (chờ hết lượt, phụ thuộc thứ tự). Phần này cũng nêu điều kiện để tin vào kết quả của từng cách (L05-5-01 đến L05-5-04) và kết thúc bằng câu hỏi tự kiểm tra và bài tập.

Ở mũi tên đầu tiên trên L05-5-01, em không hiểu vì sao bài toán lại có giới hạn "tần suất có thể sai". Khối bài toán chỉ có hai lượt và một bảng V trống, không có tần suất nào. **Không rút ra được từ trang chiếu L05-5-01.** Phải nhớ lại L05-1-08 mới biết đó là giới hạn của mô hình đếm.

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu** (L05-5-01, L05-5-02, L05-5-03)

- **Ý tưởng.** Lấy trung bình các lợi tức thật, tính từ lần đầu xe ghé một trạng thái tới hết lượt.
- **Cách làm.** Chờ lượt kết thúc. Với mỗi trạng thái, lấy lợi tức từ lần ghé đầu tiên làm mục tiêu. Kéo ô của trạng thái ấy về phía mục tiêu với bước học bằng nghịch đảo số mẫu, tức là lấy trung bình mẫu.
- **Vì sao giải được bài toán.** Lợi tức sau lần ghé có kỳ vọng đúng bằng giá trị cần tìm, và không cần biết hàm động lực.
- **Vì sao chỉ lấy lần ghé đầu.** Bảng có giả thiết "lượt độc lập, cùng phân phối", nhưng không nói rằng chỉ lấy lần ghé đầu thì mỗi lượt góp đúng một mẫu, nên các mẫu độc lập. **Không rút ra được từ trang chiếu L05-5-02.** Em phải nhớ L05-2-06.
- **Giới hạn.** Phải chờ hết lượt.

**TD(0)** (L05-5-01, L05-5-03, L05-5-04)

- **Ý tưởng.** Sau mỗi chuyển, dùng phần thưởng vừa nhận cộng với giá trị đã chiết khấu của ô kế tiếp để thay cho phần tương lai chưa biết.
- **Cách làm.** Quan sát phần thưởng và trạng thái kế. Đọc ô của trạng thái kế, chiết khấu, cộng phần thưởng để có mục tiêu. Sửa ô hiện tại theo độ chênh với mục tiêu. Làm ngay, không chờ hết lượt.
- **Vì sao giải được bài toán.** Khi giữ bảng cố định, kỳ vọng của mục tiêu là $(T_\pi V)(s)$ (L05-5-02). Nhưng cách đi từ đó đến kết luận "hội tụ về $v_\pi$" (vì $T_\pi$ co) không có trên trang. **Không rút ra được từ trang chiếu L05-5-02.**
- **Khác Monte Carlo.** Ghi bảng sau từng chuyển và dùng được cả lượt bị cắt.
- **Điều kiện hội tụ.** Trang ghi "ghé vô hạn lần". Em đặt thử tình huống: mọi lượt bị cắt ngay khi tới Nóng. Nóng vẫn được "tới" vô hạn lần nhưng chưa từng được cập nhật. Theo chữ trên trang, em sẽ kết luận sai là TD vẫn hội tụ. Điều kiện đúng phải là mỗi ô được cập nhật vô hạn lần. **Không rút ra được từ trang chiếu L05-5-02 và L05-5-04.**
- **Giới hạn "thứ tự; bước hằng".** Thứ tự của cái gì làm đổi cái gì? Vì sao bước hằng chỉ là giới hạn của TD, trong khi Monte Carlo cũng có thể dùng bước hằng? **Không rút ra được từ trang chiếu L05-5-03.**

**Cập nhật theo lô** (L05-5-01, L05-5-03, L05-5-04)

- **Ý tưởng.** Giữ tập lượt cố định, quét lại nhiều lần. Trong một lượt quét, cộng hết các sai lệch rồi mới ghi bảng một lần.
- **Cách làm.** Với mỗi mẫu, lấy mục tiêu (Monte Carlo hoặc TD) trừ ô hiện tại. Cộng các sai lệch theo từng trạng thái. Nhân tổng với bước học rồi ghi. Lặp đến khi bảng đổi ít.
- **Vì sao gỡ được giới hạn của TD.** Trang không nói rằng mọi mẫu trong một lượt quét, kể cả $V(s')$ trong mục tiêu TD, đều đọc cùng một bảng đầu lượt quét. Thiếu điều này thì em không thấy vì sao thứ tự hết quan trọng. **Không rút ra được từ trang chiếu L05-5-03**, vì công thức (2) không có chỉ số lượt quét.
- **Hai nghiệm.** Em biết Monte Carlo cho trung bình mẫu, TD cho giá trị của mô hình đếm. Vì sao lại ra hai nghiệm khác nhau thì **không rút ra được từ trang chiếu L05-5-01, L05-5-03, L05-5-04**.
- **Nghiệm nào gần $v_\pi$ hơn.** Trang chỉ nói "còn phụ thuộc dữ liệu", không nói phụ thuộc vào điều gì. **Không rút ra được từ trang chiếu L05-5-01.**
- **Khác TD trực tuyến.** Bảng không đổi giữa các mẫu trong một lượt quét. Trên L05-5-01, khối kết quả theo lô ghi cả "Monte Carlo:" lẫn "TD:", nên em hiểu đây là cách ghi bảng, không phải mục tiêu thứ ba. Điểm này đọc được.

### 1.3. Các công thức chính

- **(1) $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (L05-5-03). $V(s)$ màu xanh là dự báo cũ trong ô. $Y$ màu tím là mục tiêu mà mẫu gợi ý. Hiệu $Y-V(s)$ là sai lệch, cho biết phải sửa theo hướng nào và bao nhiêu. $\alpha$ là phần sai lệch được đưa vào ô. Kết quả ghi đè lên ô cũ. Kể lại được đầy đủ.
- **$Y=G_t$, $\alpha_n=\tfrac1n$.** Mục tiêu là lợi tức đã quan sát. Bước học nghịch đảo số mẫu là trường hợp riêng của (1), cho ra trung bình mẫu. Kể lại được. Quan hệ tổng quát–riêng thấy rõ.
- **$Y=R+\gamma V(s')$.** Phần thưởng (cam) cộng giá trị kế tiếp (xanh) đã chiết khấu ($\gamma$ xanh dương). Kể lại được.
- **(2) $V(s)\leftarrow V(s)+\alpha\Delta(s)$, $\Delta(s)=\sum_{i:s_i=s}[Y_i-V(s)]$.** Tổng các sai lệch của mọi mẫu xuất phát từ $s$, ghi một lần. Có hai chỗ không rõ. Một: $V(s)$ ở vế phải và $V(s')$ bên trong $Y_i$ đọc bảng nào. Hai: chỉ số $i$ chạy trên mẫu gì (mẫu chuyển hay lợi tức lần ghé đầu). **Không rút ra được từ trang chiếu L05-5-03.**
- **$\operatorname{Var}=\sigma^2/n$** (L05-5-01, L05-5-02). Phương sai của đại lượng nào? $\sigma^2$ đo gì? **Không rút ra được từ trang chiếu L05-5-02.**
- **$(T_\pi V)(s)$.** Toán tử Bellman của chính sách, nhắc lại từ Bài 04, áp vào bảng đang giữ cố định. Kể lại được.
- **"Robbins–Monro".** Chỉ có tên, không nhắc nội dung (tổng bước học vô hạn, tổng bình phương hữu hạn). Ý nghĩa **không rút ra được từ trang chiếu L05-5-01 đến L05-5-04**.
- **"cần $\alpha n(s)$ nhỏ"** (L05-5-03). $n(s)$ không được giải thích. "Nhỏ" là nhỏ đến đâu cũng không rõ. **Không rút ra được từ trang chiếu L05-5-03.**

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Hai câu hỏi tự kiểm tra: "điều kiện đủ để mục tiêu TD không chệch"; "lượt bị cắt tại Nóng: TD đọc ô nào" | L05-5-05 | **Đã làm** | Tốt. Câu 2 kiểm đúng phân biệt điều kiện đủ và điều kiện cần. Câu 3 khớp bản đề xuất. Tôi đếm khoảng 37 âm tiết, dưới trần 40. Phương án vận dụng sâu hơn (mọi lượt bị cắt ở Nóng thì TD có hội tụ không) chưa được dùng. |
| TD hội tụ khi **mỗi ô được cập nhật vô hạn lần** | L05-5-02, L05-5-04 | Chưa | Vẫn ghi "được ghé vô hạn lần". Đây là lỗi nội dung quan trọng nhất còn lại. |
| Hộp câu hỏi ghi lại "không biết hàm động lực" | L05-5-04 | Chưa | Câu hỏi chưa khớp nguyên văn L05-1-10. |
| Kết luận theo lô kèm điều kiện bước học, "khi hội tụ" | L05-5-04 | Chưa | |
| Viết $\operatorname{Var}(V_n(s))=\sigma^2(s)/n$; thêm "hội tụ hầu chắc chắn"; nhóm hai hàng Monte Carlo; thêm "thưởng bị chặn" | L05-5-02 | Chưa | Đường kẻ bảng hiện còn tạo một nhóm sai (mục 4). |
| Đổi thứ tự L05-5-02 và L05-5-03 | Mạch | Chưa | Vẫn là điểm trừ của "Mạch dẫn dắt". |
| Thêm chỉ số $k$ vào (2); bỏ "đủ lượt"; sửa bảo đảm theo lô; thay "cần $\alpha n(s)$ nhỏ" | L05-5-03 | Chưa | |
| Hình rộng hơn; nhánh mô hình đếm; dải lượt trong từng khối | L05-5-01 | Chưa | Hình vẫn chiếm khoảng 51% chiều ngang. Chữ trong hình nhỏ khoảng một nửa chữ thân trang. |
| Chia dòng khóa thành bốn cụm | L05-5-00 | Chưa | Chỉ là tinh chỉnh. |
| Điền ô trống ở hàng "Cập nhật theo lô" | L05-5-06 | Chưa | Chỉ là tinh chỉnh. |
| Gắn chủ đề cho từng nguồn | L05-5-07 | Chưa | Phát hiện mới: nguồn AlphaGo không khớp ứng dụng (mục 4). |

**Kết luận.** Trong khoảng mười một nhóm đề xuất, chỉ nhóm L05-5-05 được thực hiện, và thực hiện tốt. Mọi đề xuất ưu tiên 1–3 của lần trước (điều kiện hội tụ, bảng phương pháp, thứ tự trang) vẫn còn nguyên.

---

## 3. Kiểm trình tự NT-RL-14

Bài có một bài toán, một thuật toán chính và hai cải tiến. Các mạch trước đi đúng mười bước:

1. Bài toán nêu giới hạn $p$ của Bài 04 (L05-1-05).
2. Ví dụ xe đua dưới chính sách chọn đều, $\gamma=\tfrac12$ (L05-1-06, L05-1-07).
3. Ứng dụng (L05-1-09).
4. Tính chất (L05-2-01 đến L05-2-05).
5. Ý tưởng kèm một cập nhật tính tay (L05-2-06 đến L05-2-09).
6. Listing (L05-2-10), ngay sau là chạy tay hiện dần (L05-2-11, L05-2-12).
7. Cài đặt (L05-2-13).
8. Đánh giá (L05-2-14 đến L05-2-18).
9. Cải tiến TD(0) mở bằng một con số ($\pi_1$: Monte Carlo không cập nhật lần nào, L05-3-01), có chạy tay trên cùng lượt và đánh giá riêng. Cải tiến theo lô mở bằng độ lệch $1{,}36$ (L05-4-01).
10. Mỗi mạch có "Câu hỏi:". Bài tổng hợp có lời giải ở cuối mạch 4 (L05-4-13 đến L05-4-15).

Ranh giới với Bài 02–04 được giữ. Không trang nào nói TD tốt hơn Monte Carlo mà không kèm điều kiện.

**Lệch trình tự trong mạch 5 (điểm trừ "Mạch dẫn dắt").** L05-5-02 nêu bảo đảm của "mục tiêu TD", "bảng cố định", $(T_\pi V)(s)$ trước khi L05-5-03 nhắc lại mục tiêu TD là gì. Chuỗi hợp lý theo TB32 là: sơ đồ neo (L05-5-01) → bảng phương pháp (L05-5-03) → bảng kết quả và điều kiện (L05-5-02) → trả lời câu hỏi trung tâm (L05-5-04). Đổi thứ tự hai trang có sẵn, không thêm trang.

---

## 4. Góp ý từng trang

### L05-5-00: trang tiêu đề mạch
**Tiêu chí: Ý đồ của mạch.** Dòng khóa đúng quy định, không có dòng dẫn. Dòng đầu gộp hai phân biệt độc lập. Có thể tách thành: "mục tiêu Monte Carlo và mục tiêu TD" · "ghi sau từng mẫu hay sau lượt quét" · "điều kiện không chệch và hội tụ" · "hai nghiệm trên dữ liệu cố định". Vẫn dưới 5 cụm. Đây chỉ là tinh chỉnh.

### L05-5-01: sơ đồ neo
**Tiêu chí: Ý đồ của mạch, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.** Trang có tiêu đề "Tổng kết: …" nên trần 80. Lần trước công cụ đếm được 24 âm tiết, nên còn nhiều chỗ.

1. **Nhãn "tần suất có thể sai" không có đối tượng.** Sửa tối thiểu: đổi nhãn thành "mô hình đếm: tần suất có thể sai". Sửa tốt hơn: trong khối bài toán thêm một hộp con nét đứt "mô hình đếm" (hai mũi tên Mát→Nóng, Nóng→Quá nhiệt, không ghi số) và treo nhãn giới hạn vào hộp ấy.
2. **Ô bảo đảm của TD thiếu điều kiện.** "Với bước học Robbins–Monro: hội tụ về $v_\pi$" đang nói quá. Đổi thành "mọi ô cập nhật vô hạn lần, bước Robbins–Monro: hội tụ về $v_\pi$".
3. **Đưa lý do vào các ô bảo đảm** để bù tiêu chí trực giác–chứng minh. Mỗi ô một mệnh đề "vì", không dùng số của ví dụ:
   - Monte Carlo: "không chệch, hội tụ: mỗi lượt một mẫu độc lập".
   - TD(0): "kỳ vọng mục tiêu là $T_\pi V$; $T_\pi$ co".
   - Theo lô: "điểm dừng: tổng sai lệch bằng 0". Thêm một ô giới hạn nét đứt: "nghiệm của dữ liệu, chưa phải $v_\pi$".
4. **Câu cuối cần có điều kiện định tính.** Thay "Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu." bằng: "TD theo lô tin vào tần suất đếm; Monte Carlo chỉ dùng lợi tức của chính trạng thái; nghiệm nào gần $v_\pi$ hơn tùy dữ liệu." Câu này giữ đúng ranh giới: không xếp hạng vô điều kiện, và giải thích được cả xe đua lẫn A–B mà không dùng số.
5. **Trực quan hóa.** Mở hình ra khoảng 85% chiều ngang, phóng to chữ trong hình. Trong mỗi khối có một dải lượt viết tắt M → N → M → N → Q, không ghi số:
   - Khối Monte Carlo: ngoặc ôm từ lần ghé đầu tới hết lượt, mũi tên quay về ô Mát. Hình này tự nói "chờ hết lượt".
   - Khối TD: chỉ tô chuyển đầu, mũi tên đọc từ ô Nóng sang mục tiêu của Mát, phần còn lại của dải làm mờ.
   - Khối theo lô: hai dải cùng chĩa vào một hộp "bảng đầu lượt quét" → Σ → bảng mới.

   Giữ bốn lượt bấm hiện có, giữ quy ước màu (xanh lục cho bảng, tím cho mục tiêu, cam cho phần thưởng). Nhãn dài hơn 5 âm tiết vẫn tính vào số đếm, nhưng tổng vẫn dưới 80.
6. Có thể đổi tiêu đề thành "Tổng kết: từ lượt quan sát đến bảng giá trị", vì tiêu đề hiện tại tả hình chứ không tả nội dung. Tùy tác giả.

### L05-5-02: kết quả chính và điều kiện hội tụ
**Tiêu chí: Trả lời câu hỏi trung tâm, Liên kết ví dụ–toán.**

1. **Điều kiện hội tụ TD sai trọng tâm.** "Được ghé vô hạn lần" → "**mọi ô không kết thúc được cập nhật vô hạn lần**", đúng như L05-3-13. Đây là ưu tiên số 1.
2. **Hàng Monte Carlo.**
   - Cột "Kết quả" đang chứa cả điều kiện. Đổi thành "Trung bình lợi tức lần ghé đầu".
   - Chuyển "lượt kết thúc" sang cột giả thiết: "lượt kết thúc, độc lập, cùng phân phối".
   - Kết luận: "không chệch, hội tụ hầu chắc chắn, $\operatorname{Var}(V_n(s))=\sigma^2(s)/n$".
   - Bỏ $\alpha_n=1/n$, vì đã có ở bảng phương pháp. Việc này bớt một ký hiệu nội dòng và vài âm tiết để bù chỗ thêm.
3. **Đường kẻ bảng tạo nhóm sai.** Trong ảnh có kẻ ngang giữa hàng 1 và hàng 2, nhưng không có kẻ giữa hàng 2 (Monte Carlo) và hàng 3 (kỳ vọng mục tiêu TD). Mắt đọc sẽ ghép kết quả Monte Carlo với kết quả TD. Sửa: hai dải nền theo phương pháp, hàng 1–2 cho Monte Carlo, hàng 3–5 cho TD. Đường ranh giữa hai dải trùng với lượt bấm 2.
4. **Giả thiết chung:** thêm "thưởng bị chặn" cho khớp L05-1-02.
5. **$\sigma^2$ cần có nghĩa trên trang.** Nếu trang có chỗ, thêm cuối trang một dòng "Ký hiệu: $\sigma^2(s)$: phương sai một lợi tức tại $s$". Nếu không, đưa định nghĩa này vào ô bảo đảm Monte Carlo ở L05-5-01. Trang đang ở khoảng 76/80 âm tiết, nên sau khi sửa phải chạy lại `deck_lint.py`.

### L05-5-03: ba phương pháp
**Tiêu chí: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.**

1. **Công thức (2) cần chỉ số lượt quét**, như L05-4-03: $V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s)$, $\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)]$. Câu dẫn đổi thành: "Từng mẫu: sửa bảng ngay. Theo lô: mọi mẫu, kể cả $Y_i$, đọc cùng bảng $V_k$."
2. **Sửa các ô của bảng.** Tên cột đổi "Dữ liệu, điều kiện dừng" thành "Dữ liệu". Cụm "đủ lượt" không có nghĩa xác định.

   | Phương pháp | Dữ liệu | Bảo đảm | Giới hạn |
   |---|---|---|---|
   | Monte Carlo lần ghé đầu | lượt kết thúc | không chệch, hội tụ | chờ hết lượt, bỏ lượt bị cắt |
   | TD(0) | từng chuyển, cả lượt bị cắt | hội tụ về $v_\pi$ | kết quả đổi theo thứ tự mẫu |
   | Cập nhật theo lô | tập lượt cố định, quét lại | không phụ thuộc thứ tự; bước đủ nhỏ thì hội tụ | nghiệm của dữ liệu, chưa phải $v_\pi$; phải lưu dữ liệu |

   Hàng TD mở thẳng sang cập nhật theo lô. Hàng theo lô nêu giới hạn còn lại của bài mà không nhắc tên bài sau.
3. **Bỏ "bước hằng" khỏi hàng TD.** Đó là đặc điểm chung của cả Monte Carlo và TD (L05-2-17, L05-3-14) và không dẫn sang cải tiến kế tiếp.
4. **Bỏ "cần $\alpha n(s)$ nhỏ".** $n(s)$ chưa được giải thích trên trang, và hai mục tiêu có hai điều kiện đủ khác nhau ($<2$ và $\le1$). Cụm "bước đủ nhỏ" ở cột bảo đảm là đủ cho Tổng kết.

### L05-5-04: trả lời câu hỏi trung tâm
**Tiêu chí: Trả lời câu hỏi trung tâm.** Bản chữ đề xuất. Tôi ước lượng khoảng 78–80 âm tiết theo cách đếm của học phần; cần chạy lại `deck_lint.py`.

> Không biết $p$, tác tử chỉ có các lượt theo một chính sách cố định.
> **Câu hỏi:** ước lượng giá trị của chính sách thế nào?
> - Lượt kết thúc, độc lập, cùng phân phối: trung bình lợi tức lần ghé đầu không chệch, hội tụ.
> - Lượt bị cắt, cần ghi ngay: TD(0) hội tụ khi Markov, mọi ô cập nhật vô hạn lần, bước Robbins–Monro.
> - Tập lượt cố định, bước đủ nhỏ: theo lô, Monte Carlo cho trung bình mẫu, TD cho nghiệm mô hình đếm.

Điều kiện so sánh hai nghiệm nằm ở câu cuối L05-5-01 (mục trên), nên không lặp lại ở đây.

### L05-5-05: câu hỏi tự kiểm tra
**Tiêu chí: Câu hỏi tự kiểm tra.**

Phần đã sửa tốt. Còn hai chỗ:
- Câu 3 gần như nhắc lại L05-3-10 ("ở điểm cắt đọc $V(S_L)$"), nên chưa thật sự là tình huống mới.
- Không câu nào kiểm mạch 4 (theo lô).

Bản thay thế, khoảng 40 âm tiết, không thêm trang:

> **Câu hỏi:** nêu kết quả đã dùng.
> 1. Lợi tức lần ghé đầu và mục tiêu TD: khi nào không chệch?
> 2. Mọi lượt bị cắt khi tới Nóng: TD(0) có hội tụ?
> 3. Nhân đôi tập lượt: nghiệm theo lô có đổi?

Mỗi câu kiểm một điều:
- Câu 1 đối chiếu hai mục tiêu: Markov và lần ghé đầu, so với bảng đúng là điều kiện đủ.
- Câu 2 kiểm điều kiện "mọi ô cập nhật vô hạn lần". Nóng không bao giờ được cập nhật, nên Mát bị chệch theo giá trị khởi tạo của Nóng. Câu này chỉ có nghĩa sau khi sửa L05-5-02.
- Câu 3 kiểm phân biệt giữa nghiệm và điều kiện bước học. Trung bình mẫu và tần suất đếm không đổi, nên nghiệm không đổi. Nhưng $n(s)$ gấp đôi, nên $\alpha$ phải giảm một nửa.

Cả ba câu trả lời được từ L05-2-14, L05-3-11, L05-3-13, L05-4-07, L05-4-08 và L05-4-11.

### L05-5-06: bài tập về nhà
**Tiêu chí: Mạch dẫn dắt (tinh chỉnh).** Ô "Bài trong tệp bài tập" của hàng 4 để trống, sinh viên dễ nghĩ người soạn quên. Ghi "—, dùng bài trong ghi chú".

### L05-5-07: tài liệu tham khảo
**Tiêu chí: Mạch dẫn dắt.** L05-1-09 mô tả *AlphaGo*: mạng giá trị học từ 30 triệu thế cờ tự chơi, mỗi ván một thế, đánh giá một chính sách cố định. Chi tiết này thuộc bài của Silver và cộng sự (2016), *Nature* 529. Nguồn đang dẫn là *AlphaGo Zero* (2017, *Nature* 550), hệ không có mạng giá trị riêng học theo cách ấy. Nên đổi nguồn, hoặc ghi cả hai nếu L05-1-09 thật sự dùng cả hai. Có thể gắn chủ đề ngắn cho mỗi nguồn (Monte Carlo và TD; điều kiện hội tụ; AlphaGo; TD-Gammon), nếu vẫn trong trần 80.

---

## 5. Thứ tự ưu tiên sửa

1. **L05-5-02, L05-5-04, L05-5-01:** "mọi ô được cập nhật vô hạn lần". Hộp câu hỏi ghi lại "không biết $p$".
2. **L05-5-03:** thêm chỉ số $k$ vào (2), sửa các ô bảo đảm và giới hạn. Giới hạn của TD phải mở sang theo lô.
3. **Đổi thứ tự L05-5-02 ↔ L05-5-03.**
4. **L05-5-01:** treo giới hạn vào mô hình đếm, thêm mệnh đề "vì" trong các ô bảo đảm, câu kết có điều kiện, phóng to hình.
5. **L05-5-02:** sửa đường kẻ nhóm, viết rõ $\operatorname{Var}(V_n(s))$, thêm "hội tụ hầu chắc chắn".
6. **L05-5-05, L05-5-07, L05-5-06:** câu hỏi theo lô, nguồn AlphaGo, ô trống.

Sau mỗi thay đổi chạy lại `deck_lint.py`. Lần trước trung vị cả bài là 37, trên trần 35. L05-5-05 nằm sát trung vị, nên nếu nó tăng lên quá khoảng 37 âm tiết thì trung vị cả bài có thể tăng theo.

---

## 6. Câu hỏi cho tác giả

1. **Bài tập cho mạch 4 (L05-5-06, L05-4-12 đến L05-4-15).** Tệp bài tập không có bài nào về cập nhật theo lô, nên mạch này dùng bài 05.5 và 05.6 của ghi chú. Học phần có coi đây là ngoại lệ hợp lệ của quy định "trang Bài tập nêu đề một bài của tệp bài tập" không? Tôi không trừ điểm cho chỗ này.
2. **Trần ký hiệu nội dòng trong ô bảng.** L05-5-02 có khoảng 6 biểu thức nếu đếm cả ô bảng. Công cụ `deck_lint.py` hiện không đếm ô bảng. Luật "≤ 4 ký hiệu nội dòng" có tính công thức trong ô bảng không? Đề xuất ở mục 4 vẫn đưa trang về ≤ 4 theo cách hiểu chặt, nên tôi không trừ điểm.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L05-5-01 và L05-5-04 cho thấy chuỗi phương pháp và lý do của nó, nhưng phần kể lại còn bảy chỗ "không rút ra được" (tần suất của mô hình đếm, $\sigma^2$, bảng đầu lượt quét, nguồn gốc hai nghiệm…). |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: L05-5-04 có điều kiện cho cả ba tình huống, nhưng điều kiện hội tụ của TD ("ghé vô hạn lần") dễ khiến sinh viên vận dụng sai, hộp câu hỏi thiếu "không biết $p$", và kết luận theo lô thiếu điều kiện bước học. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng L05-5-02 nêu bảo đảm trước khi L05-5-03 nhắc lại quy tắc, và nguồn AlphaGo ở L05-5-07 lệch với ứng dụng. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: L05-5-03 đủ hàng và cột, nhưng "thứ tự; bước hằng" là cụm cụt, "hai nghiệm" không phải một bảo đảm, và hàng theo lô thiếu giới hạn "nghiệm của dữ liệu, chưa phải $v_\pi$". |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: công thức (1) và hai mục tiêu có nghĩa trên trang, nhưng $\sigma^2$, đối tượng của Var, $n(s)$ và bảng mà (2) đọc vẫn chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7: L05-5-02 liệt kê kết quả và giả thiết nhưng không kết quả nào kèm lý do một dòng (lượt độc lập, $T_\pi$ co, tổng sai lệch bằng 0). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: L05-5-05 đã sửa tốt, có câu khái niệm và câu vận dụng trên lượt bị cắt, nhưng câu 3 gần với việc nhắc lại L05-3-10 và chưa câu nào kiểm cập nhật theo lô. |
