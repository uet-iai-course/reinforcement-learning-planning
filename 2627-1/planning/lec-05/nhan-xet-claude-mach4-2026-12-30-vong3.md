# Nhận xét của Claude CLI (thay Codex): mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `32be39c`; 16 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-08, L05-4-09, L05-4-10, L05-4-11, L05-4-12, L05-4-13, L05-4-14, L05-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét bản chỉnh sửa lần này: mạch 4 "Cập nhật theo lô" (Bài 05)

Tôi đọc 16 ảnh trong `trang/`, tệp `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tính lại bằng phân số mọi số trên mặt trang:
- TD trực tuyến theo hai thứ tự;
- hai lượt quét TD và hai lượt quét Monte Carlo;
- ba nghiệm theo lô và các sai số;
- phép thế ra −9/64;
- hệ số c = 13/16;
- các điểm của đồ thị α = ½, gồm 3,5 và −6,25;
- toàn bộ lời giải bài ba lượt: 13/12, −29/6, 11/6, −28/5, −13/43, −269/43, 0,33, 0,11, 1,71, 1,31.

**Không có lỗi số nào.**

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em chỉ có hai lượt xe đua. Chạy TD(0) trực tuyến hai lần trên cùng hai lượt, chỉ đổi thứ tự, thì giá trị Nóng lệch nhau 1,36 (L05-4-01). Dữ liệu như nhau mà kết quả lại tùy vào một lựa chọn ngẫu nhiên. Vì vậy em cần một cách dùng đi dùng lại một tập dữ liệu cố định sao cho kết quả không phụ thuộc thứ tự.

Mạch đi qua các chặng sau:
1. Ý tưởng "giữ bảng cố định trong một lượt quét" (L05-4-02, 03).
2. Thuật toán và hai lượt quét chạy tay (L05-4-04 đến 06).
3. Bảng dừng ở đâu khi quét mãi: trung bình mẫu với mục tiêu Monte Carlo, nghiệm mô hình đếm với mục tiêu TD (L05-4-07, 08).
4. Hai đích đó so với v_π (L05-4-09, 10).
5. Bước học bao nhiêu thì quét hội tụ (L05-4-11, 12).

Chỗ còn thiếu:
- **Vì sao phải quét nhiều lần, và vì sao bước học là 1/8**: không rút ra được từ trang chiếu L05-4-02 đến L05-4-04. Phải tới L05-4-07 em mới thấy một lượt quét chỉ đi được một phần quãng đường.
- Em không được báo rằng nghiệm TD theo lô **chính là mốc mô hình đếm** đã giải ở mạch mở đầu (L05-1-08, sai 2,18 ở Mát). Em phải tự nhận ra con số −10/13 đã gặp. Điều này không rút ra được từ trang chiếu L05-4-08.

### 1.2. Các phương pháp

**TD(0) trực tuyến (L05-4-01, nhắc lại từ mạch 3).**
- Ý tưởng: sửa bảng ngay sau mỗi chuyển.
- Các bước: đọc một chuyển, lấy thưởng cộng nửa giá trị ô kế tiếp, so với dự báo rồi sửa ngay. Chuyển sau đọc bảng vừa sửa.
- Giới hạn: thứ tự làm đổi kết quả.
- Em kể lại được.

**Cập nhật theo lô (L05-4-02 đến 04).**
- Ý tưởng: trong một lượt quét, mọi mẫu so mục tiêu với cùng một bảng. Các sai lệch được cộng dồn theo trạng thái, hết lượt quét mới ghi bảng một lần.
- Các bước:
  1. Xóa các tổng.
  2. Với từng mẫu: tính mục tiêu bằng bảng đầu lượt quét, lấy mục tiêu trừ dự báo, cộng hiệu vào tổng của trạng thái.
  3. Hết dữ liệu: nhân mỗi tổng với bước học rồi cộng vào ô, mọi ô cùng lúc.
  4. Dừng khi thay đổi lớn nhất không vượt ngưỡng, hoặc khi đã quét đủ số lượt quét tối đa.
- Vì sao giải được vấn đề: mọi mẫu đọc cùng một bảng, nên đổi thứ tự chỉ đổi thứ tự các phép cộng.
- Khác TD(0) ở chỗ: thời điểm ghi bảng.
- Chỗ phải đoán:
  - L05-4-02 đổi cùng lúc hai thứ: thời điểm ghi và bước học (½ thành 1/8). **Không rút ra được từ trang chiếu L05-4-02** vì sao bước học phải nhỏ đi.
  - Hình chỉ có một tổng 2 + 2 + 1 + 2. Câu "không phụ thuộc thứ tự" được khẳng định chứ chưa được cho thấy.
  - Câu cuối "mục tiêu đọc ô Nóng vừa sửa" nói về một ô mà hình không vẽ. Em phải nhớ hàng t = 2 ở bảng chạy tay của mạch 3 (L05-3-08).
  - Chữ "gia số" (hình L05-4-02, thủ tục CỘNG-GIA-SỐ) và "tổng sai lệch" (định nghĩa, L05-4-03) là một thứ hay hai thứ? Em phải đoán.
  - "Lượt quét" ở Bài 04 là một vòng quét qua mọi trạng thái (L05-1-05). Ở đây nó là một lần đọc hết dữ liệu, và rất dễ nhầm với "lượt" (một lượt xe chạy). Nghĩa mới này không được nêu.

**Theo lô với mục tiêu TD (L05-4-05, 08).**
- Ý tưởng: mỗi chuyển góp một sai số TD, tính bằng bảng đầu lượt quét.
- Các bước: gom bảy chuyển theo nơi rời. Lượt quét 1 đọc bảng 0, được tổng 7 ở Mát và −19 ở Nóng. Lượt quét 2 đọc bảng (7/8; −19/8), nên mục tiêu đổi theo.
- Vì sao bảng dừng ở mô hình đếm (L05-4-08): tổng sai lệch ở Mát viết được thành 4 × [thưởng trung bình + ½ × (¼ dự báo Mát + ¾ dự báo Nóng) − dự báo Mát]. Tổng bằng 0 đúng khi bảng thỏa phương trình của mô hình đếm.
- Chỗ phải đoán:
  - Bước đi từ bốn sai số TD trên các thẻ tới dạng "4[…]" không có trên trang (L05-4-08).
  - n(s) của TD là số chuyển rời s, tức 4 và 3. Điều này chỉ hiện gián tiếp ở bảng L05-4-11 ("n = (4; 3)"). Ở L05-4-08, n(s) chưa có nghĩa.
  - Hai số 61/16 và −61/8 ở cột Nóng không có dòng thay số (L05-4-05).

**Theo lô với mục tiêu Monte Carlo lần ghé đầu (L05-4-06, 07).**
- Ý tưởng: bốn lợi tức lần ghé đầu là mục tiêu đứng yên, và dự báo được kéo về trung bình của chúng.
- Các bước: tính lợi tức, giữ lần ghé đầu, so với dự báo đầu lượt quét, cộng dồn rồi ghi.
- Vì sao dừng ở trung bình mẫu: tổng sai lệch bằng số mẫu nhân hiệu (trung bình − dự báo). Với α = 1/8 và hai mẫu, mỗi lượt quét còn lại 3/4 khoảng cách.
- Khác mục tiêu TD ở chỗ: mục tiêu không đọc bảng.
- Kể lại được.

**So sánh với v_π (L05-4-09, 10).**
- Trên xe đua, Monte Carlo lần ghé đầu gần v_π nhất, vì tần suất Mát sang Nóng đếm được là 3/4 trong khi thật là 1/4. Ở ví dụ A–B (γ = 1, nay đã ghi trong câu) thì ngược lại: TD dùng cả tám lần ghé B cho A.
- Chỗ phải đoán:
  - **Không rút ra được từ trang chiếu L05-4-09** vì sao cùng một tần suất lệch lại làm TD sai nhiều hơn Monte Carlo, trong khi Monte Carlo cũng học từ chính các chuyển ấy.
  - Hai số −1,188 và −6,833 của Monte Carlo mọi lần ghé không có đường tính trên trang. Em phải nhớ bảng lợi tức ở L05-2-03.
  - Ở L05-4-06 em thấy TD (0,92) đang gần v_π (1,412) hơn Monte Carlo (0,27). Ở L05-4-09 thứ tự lại đảo. Câu "bảng còn đổi" chỉ báo rằng chưa xong, không cho thấy sự đảo chiều này.

**Chọn bước học (L05-4-11, 12).**
- Với TD và αn(s) ≤ 1, ô mới là trung bình có trọng số giữa ô cũ và dự báo của mô hình đếm. Bảng điều kiện cho Monte Carlo (αn < 2) và TD (αn ≤ 1) đọc được.
- **Không rút ra được từ trang chiếu L05-4-11:**
  - vì sao hệ số là 1 − αn(1 − γ);
  - "khoảng cách" được đo bằng gì;
  - số 4/8 và 3/8 trong c đến từ α = 1/8 nào, vì trang không ghi α.

### 1.3. Các công thức chính

| Công thức (trang) | Kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| V_{k+1} = V_k + αΔ_k, Δ_k = Σ[Y_i − V_k] (L05-4-03) | Δ cộng các hiệu (mục tiêu của mẫu − dự báo đầu lượt quét) của cùng trạng thái; α là phần của tổng được ghi. Ở Mát: 3·2 + 1 = 7, nhân 1/8. | Y_i của TD đổi theo k nhưng ký hiệu không cho thấy. Một lượt quét đi được bao xa so với mục tiêu thì trang không nói (L05-4-03). |
| Điều kiện dừng max α\|Δ\| ≤ η hoặc k = K (L05-4-04) | Dừng khi thay đổi lớn nhất nhỏ, hoặc khi hết số lượt quét. | Dừng vì k = K nghĩa là chưa hội tụ, trang không nói (L05-4-04). |
| 2 + ½(−19/8) − 7/8 = −1/16; 1 + ½·7/8 − 7/8 = 9/16 (L05-4-05) | Thưởng + γ × ô kế tiếp đầu lượt quét − ô Mát đầu lượt quét. | 61/16 và −61/8 ở cột Nóng; hộp "bảng đầu lượt quét" để trống (L05-4-05). |
| V_{k+1} − ḡ = [1 − αn](V_k − ḡ) (L05-4-07) | Mỗi lượt quét nhân khoảng cách tới trung bình mẫu với 1 − αn: 1 − 2/8 = 3/4, khớp hình 0 → 5/32 → 5/8. | Không còn. |
| Δ(M) = 4[7/4 + ½(¼V(M) + ¾V(N)) − V(M)]; T̂V = r̂ + γp̂V (L05-4-08) | r̂ là thưởng trung bình 7/4, p̂ là tần suất ¼ và ¾, γ = ½. | Dòng nối với bốn thẻ; nghĩa của n(s) (L05-4-08). |
| 7/4 + ½(¼·5/8 + ¾·(−21/4)) = −9/64 ≠ 5/8 (L05-4-09) | Nghiệm Monte Carlo không thỏa phương trình của mô hình đếm. | Không còn. |
| V_{k+1} = [1 − αn]V_k + αn(T̂V_k), c = 13/16 (L05-4-11) | Ô mới trộn ô cũ với dự báo của mô hình đếm; c là hệ số của trạng thái giảm chậm nhất. | Không có dòng thay số cho công thức trộn; nguồn gốc của (1 − γ); chuẩn đo; giá trị α (L05-4-11). |
| Hệ ba lượt (L05-4-15) | 1/6 = ½ × 2/6 ứng với hai trong sáu chuyển rời Mát mà ở lại Mát. | Hai lợi tức mới 2 và −4 của lượt 3; các tổng 7 + 4 và −19 − 9 sinh ra r̂ (L05-4-14). |

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Câu kết "bảng còn đổi" | L05-4-06 | **Làm tối thiểu** | Đã thêm "bảng còn đổi". Câu vẫn mời so sánh 0,92 với 0,27 mà không báo rằng thứ tự sẽ đảo. |
| Câu dẫn "Với α đủ nhỏ… không tới v_π" | L05-4-09 | **Đã làm** | Đúng như đề xuất. Câu này làm mềm chỗ nhảy sang hội tụ. Tiêu đề mới "So sánh ba nghiệm theo lô với v_π" rõ hơn. |
| Ghi γ = 1 trong câu (A–B) | L05-4-10 | **Đã làm** (cách 1) | Lỗi suy luận đã hết. Câu thứ hai "được kỳ vọng sai ít hơn trên dữ liệu mới" vẫn chưa kèm điều kiện ngay trong câu. |
| Chi phí của một lượt quét | L05-4-04 | **Làm một phần** | Đã có "tốn O(\|𝒟\|)". Chưa có bộ nhớ (phải lưu 𝒟) và số lượt quét cần. Vì vậy giới hạn "lưu dữ liệu" ở L05-5-01 và L05-5-03 vẫn chưa có trang gốc. |
| Khoảng cách tới V̂; ý tưởng chứng minh c | L05-4-11 | **Làm một phần** | Đã có bảng điều kiện Monte Carlo và TD với cột "Trên hai lượt". Đây là cải tiến tốt. Vẫn chưa có ý tưởng chứng minh, chưa nêu chuẩn đo, chưa có dòng thay số cho công thức trộn. |
| Giấu đồ thị tới lượt bấm lời giải; trục 0–6 | L05-4-12 | **Chưa** | Đồ thị (chính là đáp án) vẫn hiện cùng câu hỏi. |
| Phi ví dụ cùng α; hai tổng cho hai thứ tự | L05-4-02 | **Chưa** | |
| Thống nhất "gia số" và "tổng sai lệch"; định nghĩa "lượt quét" | L05-4-02, 03, 04, 08 | **Chưa** | |
| Số trong hộp bảng đầu lượt quét; dòng tính cột Nóng | L05-4-05 | **Chưa** | |
| Lần dịch chuyển thứ hai; trường hợp α = ½ | L05-4-07 | **Chưa** | |
| Dòng nối từ các thẻ; định nghĩa n(s); bỏ hình trùng | L05-4-08 | **Chưa** | |
| Đồ thị quỹ đạo tới hai nghiệm | L05-4-09 | **Chưa** | Vẫn là đề xuất trực quan quan trọng nhất. |
| Tham số chọn loại mục tiêu thay chữ "hoặc" | L05-4-04 | **Chưa** | |
| Nhắc lại v_π ở đề; dải lượt 3; số trong câu kết | L05-4-13, 14, 15 | **Chưa** | |

Tóm lại, vòng này sửa đúng hai lỗi về nội dung (γ = 1 ở L05-4-10, câu dẫn ở L05-4-09) và thêm bảng điều kiện ở L05-4-11. Các đề xuất về hình, về dòng thay số và về hiện dần hầu như chưa được làm.

---

## 3. Kiểm tra trình tự NT-RL-14

**Cả bài (mười bước).** Trình tự đúng, căn cứ vào `cac-mach-khac.md`:

| Bước | Trang |
|---|---|
| Bài toán, nêu giới hạn của Bài 04 | L05-1-05 |
| Ví dụ: xe đua, chính sách chọn đều, γ = ½ | L05-1-06, 07 |
| Mốc mô hình đếm | L05-1-08 |
| Ứng dụng có nguồn | L05-1-09; nguồn ở L05-5-07 |
| Tính chất | L05-2-01 đến 05 |
| Ý tưởng kèm cập nhật tính tay | L05-2-06, 07, 09; α_n = 1/n là trường hợp riêng ở L05-2-08 |
| Listing | L05-2-10 |
| Chạy tay hiện dần | L05-2-11, 12 |
| Cài đặt | L05-2-13 |
| Đánh giá | L05-2-14 đến 18 |
| Cải tiến | mạch 3 và mạch 4 |
| Bài tập | L05-2-20, L05-3-16 và bài tập tổng hợp |

**Vòng rút gọn của mạch 4:**
- Giới hạn bằng một con số: L05-4-01, lệch 1,36.
- Ý tưởng kèm tính tay: L05-4-02 và 03, Mát = 7/8.
- Chỗ đổi được tô: L05-4-04.
- Kết quả: L05-4-05 đến 11.
- "Câu hỏi:": L05-4-12.
- Bài tập tổng hợp có "Lời giải:", đặt ở cuối mạch nội dung cuối: L05-4-13 đến 15.

**Điểm trừ của tiêu chí "Mạch dẫn dắt":**
1. **L05-4-12, lỗi hiện dần.** Đồ thị hiện cùng câu hỏi, nên câu hỏi không còn kiểm tra gì.
2. **L05-4-10 → L05-4-11.** Điều kiện hội tụ của TD đến sau phần so sánh và sau ví dụ A–B (γ = 1). Trong khi đó điều kiện của Monte Carlo đã nằm ngay ở L05-4-07, nên hai mục tiêu được xử lý không đối xứng. Câu "Với α đủ nhỏ" ở L05-4-09 làm nhẹ chỗ nhảy nhưng chưa xóa được nó.
3. **L05-4-02 → L05-4-05.** Không trang nào nói vì sao phải quét lại và vì sao α = 1/8, trước khi chạy hai lượt quét.
4. **Đánh giá thiếu một phần chi phí.** Chưa có bộ nhớ cho 𝒟, chưa có số lượt quét cần (mục 4.4).

---

## 4. Những chỗ cần sửa trước hết

### 4.1. L05-4-03: một câu trực quan nối mọi trang sau (Hiểu trực quan thuật toán; Ý đồ của mạch)

Cả mạch xoay quanh một nhận xét chưa được viết ra: **một lượt quét là một bước dài αn(s) về trung bình các mục tiêu tại s**. Trên xe đua:
- mục tiêu TD trung bình ở Mát với bảng 0 là 7/4, αn = ⅛·4 = ½, nên V₁(M) = 7/8;
- mục tiêu Monte Carlo trung bình là 5/8, αn = ⅛·2 = ¼, nên V₁(M) = 5/32.

Nhận xét này giải thích cùng lúc bốn điều:
- vì sao phải quét lại: chỉ đi được một nửa quãng, và với TD thì đích còn di chuyển;
- vì sao α phải nhỏ: αn > 1 thì bước vượt qua đích;
- hai nghiệm: đích đứng yên ḡ với Monte Carlo, đích T̂V với TD;
- công thức trộn ở L05-4-11.

Đề xuất cụ thể (không tăng số âm tiết):
- Thay dòng Trực quan bằng: **"Trực quan. Bốn mẫu ở Mát: bảng đi ⅛·4 = ½ quãng tới trung bình mục tiêu 7/4."**
- Nối dài công thức hiển thị thứ hai thành V₁(M) = 0 + ⅛·7 = ½·0 + ½·(7/4) = 7/8.
- Gộp "V₀ = 0, α = ⅛" thành một công thức nội dòng, để trang giữ ≤ 4 ký hiệu nội dòng.

### 4.2. L05-4-09: cho thấy việc quét đưa bảng tới đâu (Trực quan hóa; Mạch dẫn dắt)

Đề xuất lần trước vẫn đúng và vẫn quan trọng nhất. Thêm một đồ thị đường bên trái bảng; bảng chỉ còn giữ các cột V(N) và sai số.
- **Trục:** trục ngang là lượt quét 0–6, rồi một khoảng gãy tới ∞. Trục đứng là giá trị Mát, từ −1 đến 1,6.
- **Đường TD (α = 1/8):** 0; 0,875; 0,922; 0,680; 0,377; 0,100; −0,127, rồi tới nhãn đích −0,769. Ba điểm đầu khớp L05-4-05, điểm 0,680 tôi đã tính lại.
- **Đường Monte Carlo:** 5/8·(1 − (3/4)^k), tức 0; 0,156; 0,273; 0,361; 0,425; 0,473; 0,510, rồi tới đích 0,625.
- **Mốc phụ:** đường ngang nét đứt ở v_π = 1,412; vạch dọc ở lượt quét 2 ghi "hai lượt quét đã chạy tay".
- **Hiện dần:**
  1. Hai lượt quét đầu: TD đang gần v_π hơn.
  2. Kéo dài tới hai đích: thứ tự đảo lại.
  3. Bảng sai số.

Đồng thời đổi câu kết ở L05-4-06 thành: "Sau hai lượt quét, Mát là 0,92 với TD và 0,27 với Monte Carlo; hai bảng còn đổi, và thứ tự gần v_π sẽ đảo."

Lý do TD sai hơn ở đây nên có một câu, gộp với câu thứ hai hiện có:
> Ở đây Monte Carlo lần ghé đầu gần v_π nhất: mô hình đếm dùng tần suất Mát sang Nóng 3/4 (thật 1/4) ở mọi lần quay lại Mát về sau; Monte Carlo chỉ lấy trung bình hai lợi tức đã xảy ra.

Hàng Monte Carlo mọi lần ghé cần thêm ghi chú nguồn: "trung bình 4 lợi tức Mát, 3 lợi tức Nóng (bảng mọi lần ghé)". L05-4-09 là trang "So sánh …" nên có trần 80; cần chạy lại `deck_lint.py`.

### 4.3. L05-4-08: dòng nối thẻ với phương trình; nối với mốc của mạch mở đầu (Liên kết ví dụ–toán; Ý đồ của mạch)

- Thêm dòng đầu vào khối aligned. Khối vẫn là một công thức hiển thị:
  Δ(M) = 3[2 + ½V(N) − V(M)] + [1 + ½V(M) − V(M)] = 4[7/4 + ½(¼V(M) + ¾V(N)) − V(M)].
- Thêm một dòng định nghĩa: **"n(s): số mẫu bắt đầu ở s; mục tiêu TD: Mát 4, Nóng 3."** Định nghĩa này bao luôn n = 2 của Monte Carlo ở L05-4-07, nên là đúng một khái niệm tổng quát với hai trường hợp riêng.
- Thay hình phụ "Giá trị hai trạng thái" (trùng L05-4-09) bằng một dòng: **"Nhắc lại: đây đúng là mốc mô hình đếm ở mạch mở đầu, sai 2,18 ở Mát."** Dòng này khép vòng của cả bài: mạch 2 rời bỏ mô hình đếm vì nó sai (L05-2-01), và TD theo lô quay về đúng nghiệm ấy.
- Chuyển tên "Ước lượng tương đương chắc chắn (certainty-equivalence estimate)" sang hàng TD của bảng L05-4-09. Trang L05-4-08 hiện có tới ba phần tử mới (Mệnh đề, T̂, tên ước lượng), vượt trần một phần tử mới mỗi trang, và đã sát 40 âm tiết. Việc chuyển này giải phóng chỗ cho hai dòng trên.
- Dòng "T̂: T_π với (p̂, r̂) thay mô hình thật" nên mang nhãn "Ký hiệu:" để thành câu đủ nghĩa.

### 4.4. L05-4-11: dòng thay số, ý tưởng chứng minh, chi phí (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)

- **Thay số vào công thức trộn**, trong cùng khối hiển thị: V₁(M) = ½·0 + ½·(7/4) = 7/8. Đây là đúng con số của L05-4-02, vì (T̂V₀)(M) = r̂ = 7/4. Với Nóng: 3/8·(−19/3) = −19/8.
- **Ghi α trong c:** viết c = max{1 − (⅛·4)·½, 1 − (⅛·3)·½} = 13/16.
- **Ý tưởng chứng minh**, thay câu đầu "Lượt quét chỉ hội tụ về hai nghiệm khi bước học đủ nhỏ". Câu đó còn có chữ "chỉ … khi" (điều kiện cần) đứng cạnh cột "Điều kiện đủ", dễ gây nhầm:
  > Ý tưởng chứng minh. Ô cũ giữ nguyên sai lệch; T̂ co sai lệch theo γ; cộng hai phần được 1 − αn + αnγ.
- **Bảo đảm:** "mỗi lượt quét nhân sai lệch lớn nhất trên các ô tới V̂ với nhiều nhất c". Câu này nêu luôn chuẩn đo.
- **Chi phí:** thêm vào công thức thứ hai (13/16)²³ < 0,01. Như vậy 23 lượt quét, mỗi lượt O(|𝒟|), giảm sai lệch 100 lần. Ở L05-4-04, đổi câu "Thuật toán." thành "Mỗi lượt quét đọc hết 𝒟 đã lưu, tốn O(|𝒟|), rồi ghi bảng." Hai sửa này tạo trang gốc cho giới hạn "lưu dữ liệu" của Tổng kết.
- **Quan hệ tổng quát–riêng** (yêu cầu của tác giả). Nếu chỗ không đủ thì đặt ở ghi chú bài giảng, nhưng nên có trên trang:
  - αn(s) = 1 với Monte Carlo là bước 1/n của mạch 2: một lượt quét ra đúng (5/8; −21/4).
  - αn(s) = 1 với TD, tức bước riêng cho từng ô α(s) = 1/n(s), biến mỗi lượt quét thành V ← T̂V, tức đánh giá chính sách lặp (chỉ nhắc lại) trên mô hình đếm.

Trang đang ở khoảng 50/50 âm tiết. Các thay đổi trên gần như hòa số âm tiết; cần chạy lại `deck_lint.py`.

### 4.5. L05-4-12: giấu đáp án; nối với mạch Monte Carlo (Mạch dẫn dắt; Cân bằng trực giác–chứng minh)

- Cho đồ thị vào cùng lượt bấm với "Lời giải:".
- Nên đổi trục gãy thành lượt quét 0–6 trên cùng một thang: 0; 3,50; −6,25; 5,28; −7,30; 6,27; −8,34. Số −188,4 ở lượt quét 50 chỉ còn là chú thích.
- Lời giải đề xuất:
  > Lời giải: c. Bốn mẫu ở Mát cho bước αn = 2: lượt quét đầu đưa Mát từ 0 tới 7/2, gấp đôi mục tiêu 7/4, đúng như bước học 2 ở trang trung bình mẫu.

  Con số 7/2 trùng đúng với L05-2-08 ("đưa Mát từ 0 tới 7/2, vượt mục tiêu 7/4"). Đây là sợi nối có sẵn mà mạch chưa dùng.
- Nếu muốn kiểm thêm phân biệt "đủ, không cần": với α = 0,3 thì αn(M) = 1,2 vượt điều kiện đủ, nhưng bảng vẫn hội tụ. Ma trận lặp có trị riêng 0,30 và −0,25; ngưỡng thật khoảng α ≈ 0,48. Một dòng này kiểm đúng giả thiết của trang hội tụ.

### 4.6. L05-4-02: ví dụ và phi ví dụ chỉ khác một thuộc tính (Hiểu trực quan thuật toán)

- Nền hiện chép lại nguyên L05-4-01, với α = ½. Đề xuất: nền là TD trực tuyến với **cùng α = 1/8**. Hai thứ tự cho Nóng = −2,24 và −2,07, lệch 0,17 (tôi đã tính lại).
- Hàng theo lô vẽ **hai tổng**: 2 + 2 + 1 + 2 = 7 cho lượt 1 rồi lượt 2, và 1 + 2 + 2 + 2 = 7 cho lượt 2 rồi lượt 1.
- Câu cuối viết thành câu đủ bối cảnh: "TD(0) trực tuyến không là cập nhật theo lô: ở lượt 1, mục tiêu tại t = 2 đọc ô Nóng vừa sửa thành 9/64."
- Định nghĩa thêm cụm "lượt quét: một lần đọc hết tập mẫu 𝒟".
- Thống nhất một tên: **tổng sai lệch** và thủ tục CỘNG-SAI-LỆCH, ở L05-4-02, 04 và 08.
- **Liên hệ thực tế** đang thiếu trong khung khái niệm. Nối với ứng dụng đã dạy ở L05-1-09: "Mạng giá trị AlphaGo học trên một tập cố định 30 triệu thế cờ, mục tiêu là kết quả cuối ván: Monte Carlo theo lô có hàm xấp xỉ." Notebook Lunar Lander (2 000 lượt của một bộ điều khiển cố định) cũng là một tập dữ liệu cố định.

---

## 5. Góp ý theo trang

- **L05-4-00.** Đạt: bốn cụm, mỗi cụm là kiến thức thu được sau mạch.
- **L05-4-01.** Đạt. Nửa dưới trang còn trống. Có thể phóng to hình và thêm mũi tên mảnh từ ô Nóng của lượt trước tới mục tiêu đọc nó.
- **L05-4-04 (Từ lý thuyết đến thuật toán).**
  - Thay "hoặc Y ← g" và bộ (s, r, s′, g) bằng một tham số loại mục tiêu: "nếu TD: (s, r, s′) ← mẫu; Y ← r + γ·V(s′)" và "nếu Monte Carlo: (s, g) ← mẫu; Y ← g". Cột phải vẫn dưới 14 dòng.
  - Thêm chú thích "▷ TD: αn(s) ≤ 1" ở chữ ký thủ tục. Như vậy bước học gắn với tính chất ở L05-4-11.
  - Rút gọn dòng "Đầu vào:" để có chỗ cho câu chi phí (mục 4.4).
- **L05-4-05 (Liên kết ví dụ–toán).**
  - Ghi số vào hộp "bảng đầu lượt quét": (0; 0) ở lượt bấm 1, (7/8; −19/8) ở lượt bấm 2.
  - Thêm hai dòng vào khối aligned: 1 + ½·7/8 + 19/8 = 61/16 và −10 + 19/8 = −61/8.
  - Ghi "n = (4; 3)" ở câu dẫn.
- **L05-4-06.** Thay nhãn "trừ dự báo" bằng hai mũi tên từ ô Mát của hộp tới hai thẻ lợi tức Mát. Hai mũi tên này giải thích chữ "2·" trong 5/4 − 2·5/32.
- **L05-4-07.**
  - Thêm lần dịch chuyển thứ hai 5/32 → 35/128 lên trục số.
  - Thêm định nghĩa chung: "Nghiệm theo lô: bảng có Δ(s) = 0 ở mọi s." Chữ "nghiệm" được dùng từ trang tiêu đề mạch mà chưa có định nghĩa.
- **L05-4-10.** Đổi câu thứ hai thành câu có điều kiện, nối về xe đua:
  > Nếu quá trình Markov, TD dùng tám lần ghé B cho A, Monte Carlo chỉ một; ở xe đua, tần suất 3/4 lệch nên lợi thế này mất.
- **L05-4-13.** Thêm "Nhắc lại: v_π = (24/17; −84/17); thật: Mát sang Nóng 1/4, Nóng vào Quá nhiệt 1/2". Câu (c) cần các số này.
- **L05-4-14.**
  - Thêm "Nhắc lại: lượt 3 là lượt của bài tập Monte Carlo; (G₀, G₁, G₂, G₃) = (2, 0, −4, −10)". Đặt ở công thức hiển thị thứ hai, nên trang vẫn ≤ 2 công thức hiển thị.
  - Cột r̂ ghi phần tăng được tô như các cột khác: (7 + 4)/6 và (−19 − 9)/5.
- **L05-4-15.** Câu kết ghi số: "Mát sang Nóng 4/6 (thật 1/4), Nóng vào Quá nhiệt 3/5 (thật 1/2), nên TD đánh giá thấp cả hai trạng thái." Tiêu đề bảng đổi thành "Sai số tuyệt đối với v_π".

---

## 6. Ranh giới, giả thiết, khung khái niệm

- **Ranh giới với Bài 02–04.** Mạch chỉ nhắc lại T_π và mô hình đếm, không định nghĩa lại. Đạt.
- **"TD tốt hơn MC".** Không có câu nào khẳng định vô điều kiện:
  - L05-4-09 có chữ "Ở đây";
  - L05-4-10 nay ghi γ = 1 và Markov;
  - xe đua là trường hợp TD xa v_π hơn, A–B là trường hợp ngược lại. Đúng như ghi chú.

  Còn hai chỗ yếu: câu kết L05-4-06 (mục 4.2) và câu thứ hai của L05-4-10.
- **Giả thiết.** Lượt kết thúc cho Monte Carlo (L05-4-04), trạng thái có mẫu (L05-4-08), điều kiện bước học và γ < 1 (L05-4-11) đều có. Nên thêm "không kết thúc" vào L05-4-08.
- **Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế:**
  - Cập nhật theo lô: phi ví dụ khác ví dụ ở hai thuộc tính; chưa có liên hệ thực tế (mục 4.6).
  - Ước lượng tương đương chắc chắn: đủ khung, vì phi ví dụ −9/64 ≠ 5/8 nằm ở trang kế.
  - Nghiệm theo lô: chưa có định nghĩa.
- **Quan hệ tổng quát–riêng.** Chưa nêu:
  - n(s) chung cho hai loại mục tiêu;
  - αn = 1 ứng với trung bình mẫu và với đánh giá chính sách lặp trên mô hình đếm (mục 4.4).
- **Ngoài phạm vi chấm.** L05-1-09 mô tả mạng giá trị AlphaGo với 30 triệu thế cờ. Đó là bài báo AlphaGo năm 2016 (Nature 529), trong khi L05-5-07 dẫn AlphaGo Zero (Nature 550, 2017). Nên kiểm lại nguồn.

---

## Câu hỏi cho tác giả

1. **L05-4-13 đến 15 và L05-5-06.** Mạch 4 không có trang "Bài tập: …" lấy từ tệp bài tập (lời giải không trên mặt trang), và cột "Bài trong tệp bài tập" của mạch 4 ở L05-5-06 vẫn trống. Bài tập tổng hợp có lời giải có được tính thay cho trang bài tập của mạch cuối không? Deck đang ở trần 72 trang, nên muốn thêm trang thì phải gộp, ví dụ L05-4-10 vào L05-4-09. Điểm này chưa tính vào điểm.
2. **Thứ tự L05-4-07 → 08 → 11 → 12 → 09 → 10.** Đổi chỗ như vậy không thêm trang. Hội tụ của TD sẽ đứng cạnh nghiệm TD, câu hỏi về α = ½ đứng ngay sau trang hội tụ, và phần so sánh dẫn thẳng vào câu (c) của bài tập tổng hợp. Có ràng buộc nào buộc "Câu hỏi:" phải đứng ngay trước bài tập không? Nếu không có, đề xuất này nằm trong luật. Tôi đã tính nó vào điểm trừ "Mạch dẫn dắt".

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: L05-4-01 và L05-4-09 cho thấy vấn đề và đích đến; nhưng lý do quét nhiều lần cùng lý do chọn α = 1/8 chưa có ở L05-4-02 đến 04, và việc TD theo lô quay về mốc mô hình đếm của mạch mở đầu không được nói ra. |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước và lý do không phụ thuộc thứ tự; nhưng bước gom sai số TD thành phương trình mô hình đếm (L05-4-08) chỉ có công thức, và nhận xét "một lượt quét là một bước dài αn(s)" vẫn chưa có trên trang. |
| Mạch dẫn dắt | 7,5 | 7: vòng rút gọn đúng thứ tự và câu dẫn L05-4-09 đã sửa; nhưng L05-4-12 vẫn lộ đáp án, hội tụ của TD đến sau phần so sánh, và chi phí bộ nhớ chưa có. |
| Trực quan hóa | 8 | 8: hình ở L05-4-02, 05, 06, 07, 08 mang ý chính; quá trình từ hai lượt quét tới hai nghiệm (L05-4-09) và cơ chế trộn ở L05-4-11 vẫn chỉ có chữ và bảng. |
| Liên kết ví dụ–toán | 8 | 8: hầu hết số hạng có số từ xe đua; còn n(s) của TD, dòng thay số cho công thức trộn ở L05-4-11, cột Nóng ở L05-4-05 và lợi tức lượt 3 ở L05-4-14 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: lỗi γ = 1 đã sửa và bảng điều kiện Monte Carlo/TD rõ ràng; còn hệ số c ở L05-4-11 là kết quả chính thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | 8: tính chất "giữ bảng cố định" sinh ra đúng các dòng được tô, và chi phí O(\|𝒟\|) đã gắn vào listing; nhưng lựa chọn loại mục tiêu vẫn là chữ "hoặc" và ràng buộc αn(s) ≤ 1 chưa gắn vào listing. |
