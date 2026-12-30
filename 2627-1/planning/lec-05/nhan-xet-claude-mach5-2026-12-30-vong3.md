# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-05-du-doan-phi-mo-hinh.html` tại `32be39c`; 8 trang (L05-5-00, L05-5-01, L05-5-03, L05-5-02, L05-5-04, L05-5-05, L05-5-06, L05-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét mạch 5 "Tổng kết", Bài 05: bản sửa lần này

**Căn cứ.** Tôi đã đọc tám ảnh trong `trang/` theo thứ tự trình chiếu (L05-5-00, 01, 03, 02, 04, 05, 06, 07). Công thức và các lượt bấm tôi đọc trong `mach.md`. Tệp `cac-mach-khac.md` cho biết sinh viên đã học những gì trước mạch này. Để xác định đề xuất nào đã làm, tôi so mặt trang hiện tại với `nhan-xet-truoc.md`. Tôi không đọc ghi chú diễn giả và không truy cập mạng.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em cần ước lượng giá trị của một chính sách cố định khi không biết $p$, chỉ có các lượt do chính sách ấy sinh ra (L05-5-04). Phần tổng kết xếp ba cách làm thành một chuỗi: Monte Carlo lần ghé đầu, TD(0), rồi cập nhật theo lô. Mỗi cách ra đời để gỡ giới hạn của cách trước: Monte Carlo phải chờ hết lượt, TD(0) phụ thuộc thứ tự (L05-5-01, L05-5-03). Sau đó phần này nêu điều kiện để tin từng kết quả (L05-5-02), trả lời câu hỏi trung tâm theo từng tình huống dữ liệu (L05-5-04), rồi đến câu hỏi tự kiểm tra và bài tập.

Có một chỗ em chưa hiểu. Trên L05-5-01, mũi tên từ khối bài toán sang Monte Carlo ghi "tần suất có thể sai", nhưng khối bài toán chỉ có hai lượt và một bảng V trống, không có tần suất nào. Phải nhớ lại L05-1-08 mới biết đó là giới hạn của mô hình đếm. **Không rút ra được từ trang chiếu L05-5-01.**

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu** (L05-5-01, L05-5-03, L05-5-02)
- **Ý tưởng.** Lấy trung bình các lợi tức thật, tính từ lần đầu ghé một trạng thái tới hết lượt.
- **Cách làm.** Chờ lượt kết thúc. Với mỗi trạng thái, lấy lợi tức từ lần ghé đầu làm mục tiêu. Kéo ô của trạng thái về phía mục tiêu, bước học bằng một chia số mẫu, tức là lấy trung bình mẫu.
- **Vì sao giải được bài toán.** Lợi tức sau lần ghé có kỳ vọng đúng bằng giá trị cần tìm (L05-5-02, hàng 1), và cách này không cần $p$.
- **Vì sao chỉ lấy lần ghé đầu.** Trang có giả thiết "độc lập, cùng phân phối" nhưng không nói rằng lấy lần ghé đầu thì mỗi lượt góp đúng một mẫu. **Không rút ra được từ trang chiếu L05-5-02.**
- **Giới hạn.** Phải chờ hết lượt. Điều này dẫn sang TD(0).

**TD(0)** (L05-5-01, L05-5-03, L05-5-02, L05-5-04)
- **Ý tưởng.** Sau mỗi chuyển, lấy phần thưởng vừa nhận cộng giá trị đã chiết khấu của ô kế tiếp để thay cho phần tương lai chưa biết.
- **Cách làm.** Quan sát phần thưởng và trạng thái kế. Đọc ô của trạng thái kế, chiết khấu, cộng phần thưởng để được mục tiêu. Sửa ô hiện tại theo sai lệch. Làm ngay, không chờ hết lượt.
- **Vì sao giải được bài toán.** L05-5-02 ghi hai kết quả ở hai hàng liền nhau: kỳ vọng mục tiêu là $(T_\pi V)(s)$, và TD hội tụ về $v_\pi$ khi mọi ô được cập nhật vô hạn lần. Em ghép được hai hàng đó. Nhưng mắt xích "$T_\pi$ co, nên lặp lại sẽ về $v_\pi$" không có trên trang. **Không rút ra được từ trang chiếu L05-5-02.**
- **Điều kiện hội tụ không thống nhất giữa các trang.** L05-5-02 và L05-5-04 nay ghi đúng "mọi ô cập nhật vô hạn lần". Nhưng ô bảo đảm trên sơ đồ L05-5-01 vẫn ghi "với bước học Robbins–Monro: hội tụ về $v_\pi$", còn L05-5-03 ghi "hội tụ, Robbins–Monro". Nếu chỉ nhớ sơ đồ, em sẽ kết luận rằng bước Robbins–Monro là đủ.
- **"Robbins–Monro" nghĩa là gì.** Trang chỉ có tên, không có nội dung. **Không rút ra được từ trang chiếu L05-5-01 đến L05-5-04.** Em phải nhớ L05-3-13.
- **Khác Monte Carlo.** TD ghi bảng sau từng chuyển và dùng được cả lượt bị cắt.

**Cập nhật theo lô** (L05-5-01, L05-5-03, L05-5-04)
- **Ý tưởng.** Giữ tập lượt cố định và quét lại nhiều lần. Trong một lượt quét, mọi mẫu đọc cùng bảng $V_k$. Cộng hết sai lệch rồi mới ghi bảng một lần.
- **Vì sao gỡ được giới hạn của TD.** Câu dẫn của L05-5-03, "mọi mẫu đọc cùng bảng $V_k$", cho em thấy vì sao thứ tự mẫu không còn quan trọng. Kể lại được.
- **Hai nghiệm.** Monte Carlo cho trung bình mẫu, TD cho giá trị của mô hình đếm. Vì sao TD theo lô lại ra đúng mô hình đếm (điểm dừng là chỗ tổng sai lệch bằng 0, tức nghiệm của phương trình Bellman trên tần suất đếm) thì **không rút ra được từ trang chiếu L05-5-01, L05-5-04.**
- **Nghiệm nào gần $v_\pi$ hơn.** Trang chỉ ghi "còn phụ thuộc dữ liệu", không nói phụ thuộc vào đặc điểm nào của dữ liệu. **Không rút ra được từ trang chiếu L05-5-01.**
- **"Bước nhỏ".** Nhỏ so với cái gì thì trang không nói. **Không rút ra được từ trang chiếu L05-5-03, L05-5-04.**

### 1.3. Các công thức chính

- **(1) $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (L05-5-03). $V(s)$ là dự báo cũ, $Y$ là mục tiêu do mẫu gợi ý. $Y-V(s)$ là sai lệch, cho biết sửa theo hướng nào và bao nhiêu. $\alpha$ là phần sai lệch được đưa vào ô. Kể lại được.
- **$Y=G_t$, $\alpha_n=\tfrac1n$.** Mục tiêu là lợi tức quan sát được. Bước $1/n$ là trường hợp riêng của (1) và cho ra trung bình mẫu. Kể lại được, và thấy rõ quan hệ tổng quát–riêng.
- **$Y=R+\gamma V(s')$.** Phần thưởng cộng giá trị kế tiếp đã chiết khấu. Kể lại được.
- **(2) $V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s)$, $\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)]$.** $V_k$ là bảng đầu lượt quét $k$. $\Delta_k(s)$ cộng sai lệch của mọi mẫu xuất phát từ $s$, và tổng đó được ghi một lần. Kể lại được, trừ một chỗ: mẫu $i$ là gì (chuyển cho mục tiêu TD hay lợi tức lần ghé đầu cho Monte Carlo) và $Y_i$ lấy theo mục tiêu nào. **Không rút ra được từ trang chiếu L05-5-03.**
- **$\operatorname{Var}=\sigma^2/n$** (L05-5-01, L05-5-02). Phương sai của đại lượng nào, $\sigma^2$ đo gì, $n$ đếm cái gì? **Không rút ra được từ trang chiếu L05-5-02.**
- **$(T_\pi V)(s)$.** Toán tử Bellman của chính sách, nhắc lại từ Bài 04, áp vào bảng đang giữ cố định. Kể lại được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| TD hội tụ khi "mọi ô cập nhật vô hạn lần" | L05-5-02, L05-5-04 | **Đã làm** | Đúng nguyên văn L05-3-13. Đây là sửa quan trọng nhất. |
| Như trên | L05-5-01, L05-5-03 | Chưa | Hai trang này vẫn chỉ ghi Robbins–Monro, nên các trang nay mâu thuẫn nhau (mục 4). |
| Hộp câu hỏi ghi "không biết $p$" | L05-5-04 | **Đã làm** | Khớp ý L05-1-10. |
| Kết luận theo lô kèm điều kiện bước học | L05-5-04 | **Đã làm một phần** | Có "bước nhỏ", nhưng chưa nói nhỏ so với số mẫu của mỗi ô. |
| Thêm chỉ số $k$ vào (2), câu dẫn "đọc cùng bảng" | L05-5-03 | **Đã làm, tốt** | Câu dẫn mang đúng lý do vì sao cách theo lô không phụ thuộc thứ tự. |
| Bỏ "bước hằng" khỏi hàng TD; thay "cần $\alpha n(s)$ nhỏ" | L05-5-03 | **Đã làm** | |
| Sửa ô bảo đảm và giới hạn của hàng theo lô | L05-5-03 | **Đã làm phần lớn** | Bảo đảm "không phụ thuộc thứ tự", giới hạn "nghiệm của dữ liệu": đúng hướng. |
| Bỏ "đủ lượt", đổi tên cột "Dữ liệu, điều kiện dừng" | L05-5-03 | Chưa | |
| Đổi thứ tự L05-5-02 và L05-5-03 | Mạch | **Đã làm** | Thứ tự nay đúng: sơ đồ neo, bảng phương pháp, kết quả, câu trả lời. |
| $\operatorname{Var}(V_n(s))=\sigma^2(s)/n$, "hội tụ hầu chắc chắn", nhóm hàng, "thưởng bị chặn" | L05-5-02 | Chưa | Đường kẻ vẫn ghép hàng Monte Carlo với hàng "Kỳ vọng mục tiêu TD". |
| Nhãn "mô hình đếm", lý do một dòng trong ô bảo đảm, câu kết có điều kiện, phóng to hình | L05-5-01 | Chưa | Trang này chưa đổi gì. |
| Bộ câu hỏi mới, có câu về cập nhật theo lô | L05-5-05 | Chưa | |
| Tách dòng khóa | L05-5-00 | Chưa | Chỉ là tinh chỉnh. |
| Điền ô trống | L05-5-06 | Chưa | Chỉ là tinh chỉnh. |
| Nguồn AlphaGo | L05-5-07 | Chưa | Vẫn dẫn *AlphaGo Zero* (2017) cho chi tiết của AlphaGo (2016). |

**Kết luận.** L05-5-03, L05-5-04 và thứ tự trang đã sửa đúng và gọn. Điều kiện hội tụ trên L05-5-02 cũng đã đúng. Nhưng L05-5-01 chưa đổi gì. Vì L05-5-02 đã sửa, sơ đồ neo nay vừa nói quá vừa mâu thuẫn với L05-5-02. Sinh viên dễ nhớ hình hơn nhớ bảng, nên đây là chỗ cần sửa trước tiên.

---

## 3. Kiểm trình tự NT-RL-14

Bài có một bài toán, một thuật toán chính và hai cải tiến:

1. **Bài toán.** Giới hạn $p$ của Bài 04 (L05-1-05).
2. **Ví dụ.** Xe đua dưới chính sách chọn đều, $\gamma=\tfrac12$, hai lượt (L05-1-06, L05-1-07). Mốc mô hình đếm ở L05-1-08.
3. **Ứng dụng có nguồn.** L05-1-09.
4. **Tính chất.** L05-2-01 đến L05-2-05.
5. **Ý tưởng kèm một cập nhật tính tay.** L05-2-06 đến L05-2-08. Trường hợp $\alpha_n=1/n$ được nêu là trường hợp riêng của bước học.
6. **Listing.** L05-2-10, ngay sau là chạy tay hiện dần (L05-2-11, L05-2-12).
7. **Cài đặt.** L05-2-13.
8. **Đánh giá.** Hội tụ, phương sai, bước hằng, chi phí (L05-2-14 đến L05-2-18).
9. **Cải tiến.** TD(0) mở bằng một con số ($\pi_1$: Monte Carlo không cập nhật lần nào, L05-3-01), có chạy tay trên cùng hai lượt (L05-3-08, L05-3-09) và đánh giá riêng (L05-3-11 đến L05-3-13). Cập nhật theo lô mở bằng độ lệch 1,36 (L05-4-01).
10. **Câu hỏi và bài tập.** Mỗi mạch có "Câu hỏi:". Bài tập tổng hợp có lời giải ở cuối mạch 4 (L05-4-13 đến L05-4-15).

**Ranh giới với Bài 02–04 được giữ.** Mạch 5 chỉ nhắc lại $T_\pi$ và $v_\pi$. Không trang nào nói TD tốt hơn Monte Carlo mà không kèm điều kiện. Câu kết L05-5-01 trung tính, nhưng còn thiếu điều kiện (mục 4).

**Trong mạch 5.** Lần trước, L05-5-02 đứng trước L05-5-03 là chỗ lệch trình tự. Nay đã đổi, chuỗi đi đúng: sơ đồ neo → bảng phương pháp → kết quả và điều kiện → trả lời câu hỏi trung tâm → tự kiểm tra → bài tập → tài liệu.

**Chỗ còn lệch (điểm trừ "Mạch dẫn dắt").** L05-5-02 có tiêu đề "kết quả chính và điều kiện hội tụ" nhưng không có hàng nào cho cập nhật theo lô. Vì vậy hai nghiệm theo lô và điều kiện bước học xuất hiện ở L05-5-04 mà chưa được tổng kết ở trang kết quả.

---

## 4. Góp ý từng trang

### L05-5-01: sơ đồ neo
**Tiêu chí: Trả lời câu hỏi trung tâm, Ý đồ của mạch, Cân bằng trực giác–chứng minh.** Trang có tiêu đề "Tổng kết: …" nên trần 80 âm tiết. Sửa theo thứ tự ưu tiên:

1. **Ô bảo đảm TD (sửa nội dung).** Đổi thành "mọi ô cập nhật vô hạn lần, bước Robbins–Monro: hội tụ về $v_\pi$". Khi đó sơ đồ khớp L05-5-02 và L05-5-04.
2. **Nhãn "tần suất có thể sai".** Trong khối bài toán, thêm một hộp con nét đứt "mốc: mô hình đếm" và treo nhãn giới hạn vào hộp ấy.
3. **Nối hai đầu của sơ đồ.** Thêm một mũi tên cong nét đứt từ ô "TD: giá trị mô hình đếm" ở khối theo lô quay về hộp "mô hình đếm" ở khối bài toán. Đây là thay đổi trực quan có lợi nhất. Nhìn hình, sinh viên thấy ngay rằng TD theo lô quay lại đúng cái mốc đã nghi ngờ ở đầu bài, nên độ chính xác của nó phụ thuộc vào tần suất đếm.
4. **Giới hạn cuối.** Dưới khối theo lô, cạnh "lưu dữ liệu", thêm hộp nét đứt "nghiệm của dữ liệu, chưa phải giá trị thật" cho khớp L05-5-03.
5. **Câu kết cần điều kiện định tính, không dùng số.** Đề xuất: "Nghiệm nào gần giá trị thật hơn tùy dữ liệu: TD theo lô tin tần suất đếm, Monte Carlo không dùng tần suất." Câu này đúng với cả xe đua lẫn ví dụ A–B và không xếp hạng vô điều kiện.
6. **Ký hiệu $\sigma^2/n$ trong ô Monte Carlo.** Đổi thành "phương sai giảm theo $1/n$, $n$: số lượt có ghé", hoặc ghi nghĩa của $\sigma^2$ ngay trong ô.
7. **Kích thước hình.** Hình hiện chiếm khoảng 51% chiều ngang, chữ trong hình chỉ khoảng một nửa cỡ chữ thân trang. Nên mở hình tới khoảng 85% chiều ngang và phóng to chữ. Giữ bốn lượt bấm và quy ước viền liền là bảo đảm, nét đứt là giới hạn.

Sau khi sửa cần chạy lại `deck_lint.py`, vì các nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.

### L05-5-03: ba phương pháp
**Tiêu chí: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.** Câu dẫn và (2) đã tốt. Phần còn lại cần sửa ở các ô:

| Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| Monte Carlo lần ghé đầu | (1), $Y=G_t$, $\alpha_n=\tfrac1n$ | lượt kết thúc, mỗi lượt một mẫu | không chệch, hội tụ | chờ hết lượt, bỏ lượt bị cắt |
| TD(0) | (1), $Y=R+\gamma V(s')$ | từng chuyển, cả lượt bị cắt | hội tụ về giá trị đúng khi mọi ô cập nhật vô hạn lần | kết quả đổi theo thứ tự mẫu |
| Cập nhật theo lô | (2), mục tiêu Monte Carlo hay TD | tập lượt cố định, quét lại | không phụ thuộc thứ tự; bước đủ nhỏ so với số mẫu mỗi ô thì hội tụ | lưu dữ liệu; nghiệm của dữ liệu |

- Đổi tên cột thành "Dữ liệu dùng" và bỏ "đủ lượt". Cụm này không có nghĩa xác định, và điều kiện dừng không thuộc đặc tả của bảng phương pháp theo TB32.
- Viết "giá trị đúng" bằng chữ, không dùng $v_\pi$, để trang giữ ≤ 4 ký hiệu nội dòng.
- Thêm "mục tiêu Monte Carlo hay TD" vào ô quy tắc của hàng theo lô. Khi đó chỉ số $i$ và $Y_i$ trong (2) có nghĩa trên trang.

### L05-5-02: kết quả chính và điều kiện hội tụ
**Tiêu chí: Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Mạch dẫn dắt.**

1. **Đường kẻ nhóm hàng.** Dùng hai dải nền theo phương pháp: hàng 1–2 cho Monte Carlo, hàng 3–5 cho TD. Hiện mắt đọc ghép hàng "Lần ghé đầu" với hàng "Kỳ vọng mục tiêu TD".
2. **Thêm một dải cho cập nhật theo lô.** Ví dụ "Theo lô | bước đủ nhỏ so với số mẫu mỗi ô | Monte Carlo: trung bình mẫu; TD: nghiệm mô hình đếm". Để bù âm tiết (trang đang sát trần 80):
   - bỏ $\alpha_n=1/n$ ở cột kết quả, vì đã có ở L05-5-03;
   - viết "$\operatorname{Var}=\sigma^2/n$" thành "phương sai giảm theo $1/n$", cụm này cũng sửa luôn chỗ $\sigma^2$ chưa có nghĩa;
   - ghi gọn hàng 2 là "Trung bình lần ghé đầu".
3. **Thêm một mệnh đề "vì" ở cột kết luận** cho mỗi phương pháp, không dùng số của ví dụ:
   - Monte Carlo: "mỗi lượt một mẫu độc lập";
   - TD: "$T_\pi$ co";
   - theo lô: "điểm dừng: tổng sai lệch bằng 0".

   Ba mệnh đề này bù tiêu chí trực giác–chứng minh. Nếu không đủ chỗ, đặt chúng vào ô bảo đảm ở L05-5-01, vì trang đó còn nhiều chỗ hơn.
4. Thêm "thưởng bị chặn" vào dòng giả thiết cho khớp L05-1-02, và "hầu chắc chắn" sau "hội tụ" ở hàng Monte Carlo.

### L05-5-04: trả lời câu hỏi trung tâm
**Tiêu chí: Trả lời câu hỏi trung tâm.** Trang đã khá tốt: ba tình huống dữ liệu, mỗi tình huống một kết luận kèm điều kiện, và hộp câu hỏi khớp ý L05-1-10. Còn hai tinh chỉnh:
- Gạch 1: "… không chệch, hội tụ".
- Gạch 3: "bước nhỏ" → "bước đủ nhỏ so với số mẫu mỗi ô".

Điều kiện để chọn giữa hai nghiệm nằm ở câu kết L05-5-01 (đề xuất 5 ở trên), không cần lặp lại ở đây.

### L05-5-05: câu hỏi tự kiểm tra
**Tiêu chí: Câu hỏi tự kiểm tra.** Câu 3 gần như nhắc lại hình ở L05-3-10, và chưa câu nào kiểm cập nhật theo lô. Bản thay thế, khoảng 39–40 âm tiết, cần kiểm lại bằng `deck_lint.py`:

> **Câu hỏi:** nêu kết quả đã dùng.
> 1. Lợi tức lần ghé đầu và mục tiêu TD: khi nào không chệch?
> 2. Mọi lượt bị cắt khi tới Nóng: TD(0) có hội tụ về $v_\pi$?
> 3. Chép đôi mỗi lượt: nghiệm theo lô có đổi?

Mỗi câu kiểm một điều:
- **Câu 1** đối chiếu hai mục tiêu. Lợi tức lần ghé đầu luôn không chệch nhờ tính Markov. Mục tiêu TD có điều kiện đủ là bảng đúng.
- **Câu 2** kiểm giả thiết "mọi ô cập nhật vô hạn lần". Ô Nóng chỉ được đọc, không bao giờ được cập nhật, nên Mát chệch theo giá trị khởi tạo của Nóng.
- **Câu 3** kiểm phân biệt giữa nghiệm và điều kiện bước học. Trung bình mẫu và tần suất không đổi, nên nghiệm không đổi. Nhưng $n(s)$ gấp đôi, nên phải giảm $\alpha$ một nửa.

Cả ba câu trả lời được từ L05-2-14, L05-3-11, L05-3-13, L05-4-07, L05-4-08 và L05-4-11.

### L05-5-06, L05-5-07, L05-5-00 (tinh chỉnh)
- **L05-5-06.** Ô trống ở hàng 4 nên ghi "—, dùng bài trong ghi chú" để sinh viên khỏi nghĩ người soạn quên.
- **L05-5-07.** L05-1-09 mô tả mạng giá trị học từ 30 triệu thế cờ, tức Silver và cộng sự (2016), *Nature* 529. Nguồn đang dẫn là *AlphaGo Zero* (2017). Nên đổi nguồn, hoặc ghi cả hai.
- **L05-5-00.** Có thể tách cụm đầu thành "lợi tức và mục tiêu TD" và "ghi sau từng mẫu hay sau lượt quét". Vẫn dưới 5 cụm.

---

## 5. Thứ tự ưu tiên sửa

1. **L05-5-01 và L05-5-03.** Thêm điều kiện "mọi ô cập nhật vô hạn lần" vào bảo đảm của TD, để các trang không còn mâu thuẫn.
2. **L05-5-01.** Thêm hộp mô hình đếm, mũi tên vòng về hộp ấy, câu kết có điều kiện, và phóng to hình.
3. **L05-5-03.** Bỏ "đủ lượt", ghi rõ mục tiêu của (2), ghi "bước đủ nhỏ so với số mẫu".
4. **L05-5-02.** Dải nhóm hàng, dải cho cập nhật theo lô, nghĩa của phương sai, mệnh đề "vì".
5. **L05-5-05.** Bộ câu hỏi có câu về cập nhật theo lô.
6. **L05-5-07, L05-5-06, L05-5-00.**

---

## 6. Câu hỏi cho tác giả

1. **Ký hiệu nội dòng trong ô bảng (L05-5-02, L05-5-03).** Luật "≤ 4 ký hiệu nội dòng" có tính công thức trong ô bảng không? Đề xuất ở trên đã giữ L05-5-03 ở ≤ 4 theo cách hiểu chặt. L05-5-02 hiện có khoảng 6 ký hiệu nếu tính cả ô bảng. Tôi không trừ điểm cho chỗ này.
2. **Bài tập của mạch 4 (L05-5-06).** Tệp bài tập không có bài nào về cập nhật theo lô, nên mạch này dùng bài 05.5 và 05.6 của ghi chú. Đây có được coi là ngoại lệ hợp lệ không? Tôi không trừ điểm cho chỗ này.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: chuỗi phương pháp và lý do của nó kể lại được từ L05-5-01, L05-5-03, L05-5-04, nhưng còn bốn chỗ "không rút ra được" (tần suất của mô hình đếm, $\sigma^2$, Robbins–Monro, vì sao TD theo lô ra nghiệm mô hình đếm). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: L05-5-04 đã trả lời định tính, đủ điều kiện, khớp L05-1-10, nhưng sơ đồ L05-5-01 vẫn nêu TD hội tụ chỉ với bước Robbins–Monro, và câu so sánh hai nghiệm chưa có điều kiện. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự trang nay đúng TB32, còn L05-5-02 thiếu kết quả theo lô nên L05-5-04 nhảy bước, và nguồn AlphaGo ở L05-5-07 lệch với ứng dụng. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: mỗi giới hạn ở L05-5-03 nay mở đúng cải tiến kế tiếp, còn "đủ lượt" vô nghĩa và bảo đảm TD thiếu điều kiện cập nhật vô hạn lần. |
| Liên kết ví dụ–toán | 8 | Mốc 8: (1), (2) với $V_k$ và hai mục tiêu đều có nghĩa trên trang; còn $\sigma^2$, đối tượng của Var và mẫu $i$ trong (2) chưa có nghĩa. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: câu dẫn "đọc cùng bảng $V_k$" là lý do cho bảo đảm theo lô, nhưng kết quả Monte Carlo và TD trên L05-5-02 vẫn chưa kèm lý do một dòng ("mỗi lượt một mẫu độc lập", "$T_\pi$ co"). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: L05-5-05 có câu khái niệm và câu về lượt bị cắt, nhưng câu 3 gần nhắc lại L05-3-10 và chưa câu nào kiểm cập nhật theo lô. |
