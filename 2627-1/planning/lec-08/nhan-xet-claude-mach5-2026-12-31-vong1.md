# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 9 trang (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tiền xử lý quan sát Atari" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/5

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 07 để lại: hàm tuyến tính trên đặc trưng do người thiết kế chọn trước không đủ khi quan sát lớn (ảnh, nhiều biến); với hàm phi tuyến, bộ ba bất ổn (xấp xỉ hàm, bootstrap, dữ liệu khác chính sách) vẫn còn;
- bài toán: điều khiển từ quan sát lớn, học giá trị hành động bằng một mạng nơ-ron $Q_\theta(o,a)$;
- ví dụ chung là xe đua (Mát, Nóng, Quá nhiệt; chậm, nhanh), $\gamma=\tfrac12$, $\alpha=\tfrac14$, quan sát là mức nóng, chạy tay bằng mạng không tầng ẩn (trùng Q-learning bán gradient tuyến tính của Bài 07);
- ứng dụng thực tế có nguồn (Atari, Mnih và cộng sự 2015).

Phần lõi:
- **Cách làm thô:** Q-learning trực tuyến với mạng đi vòng rút gọn, rồi hai tính chất được đo bằng số trên ví dụ: các mẫu liền nhau tương quan, và mục tiêu di động khi cùng một tham số vừa dự đoán vừa tạo mục tiêu.
- **Thuật toán chính:** DQN (bộ nhớ phát lại, lô rút đều, mạng mục tiêu đồng bộ mỗi $C$ bước) đi vòng đầy đủ các bước 5–8: ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá. Phần đánh giá gồm phép thử loại bỏ thành phần, và giới hạn: mạng mục tiêu không cứu phản ví dụ hai trạng thái.
- **Hai cải tiến** đi vòng rút gọn: bộ tối ưu thích nghi (RMSProp, Adam) và tiền xử lý quan sát ảnh (chồng khung). Mỗi cải tiến nêu giới hạn bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng dữ liệu → kết quả.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": Q-learning bán gradient tuyến tính là trường hợp riêng của mạng Q không tầng ẩn; DQN với bộ nhớ dung lượng 1, lô một mẫu, $C=1$ trở về Q-learning trực tuyến;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới:
- Với Bài 06–07: chỉ nhắc lại Q-learning, bán gradient, đặc trưng cặp, bộ ba bất ổn; không định nghĩa lại.
- Với Bài 09: DQN kép, dueling, phát lại ưu tiên thuộc Bài 09; Bài 08 chỉ nêu chệch dương của phép cực đại như một giới hạn mở.
- Giả thiết phải đúng như ghi chú: DQN không có bảo đảm hội tụ tổng quát; bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối; mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ; số liệu Atari là điểm kiểm định cao nhất theo đúng điều kiện của Mnih và cộng sự (2015).

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong 9 ảnh, `mach.md` và `cac-mach-khac.md`, và đã kiểm lại các phép tính. Báo cáo đầy đủ ở dưới.

---

# Báo cáo: Mạch 5, "Tiền xử lý quan sát Atari" (L08-5-00 … L08-5-08)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở các mạch trước, DQN (mạng Q sâu) nhận một quan sát. Trên Atari, một khung ảnh không cho biết quả bóng đang bay lên hay bay xuống. Hai tình huống cần hai cách xử lý khác nhau lại cho cùng một đầu vào, nên mạng không thể đúng cho cả hai. Mạch này đưa vào chồng bốn khung gần nhất để mạng thấy được chuyển động, rồi đặt mọi bước tiền xử lý của Mnih và cộng sự vào listing DQN. Mạch còn giới thiệu việc cắt phần thưởng về ±1 và chỉ ra trên xe đua rằng việc cắt này đổi bài toán được học. Đường đi của mạch: một khung thiếu hướng bay (L08-5-01) → chồng khung (L08-5-02) → listing (L08-5-03) → chạy tay (L08-5-04) → hại của việc cắt phần thưởng (L08-5-05) → câu hỏi và bài tập tổng hợp.

Hai chỗ tôi **không rút ra được từ trang chiếu**:
- Vì sao điểm của các trò "khác thang" lại là vấn đề cần cắt phần thưởng (L08-5-03). Trang không nối câu này với "cùng một bộ siêu tham số cho 49 trò" (L08-1-09) hay với bước học $\alpha$ chung. Trên trang cũng không có con số nào cho thấy cái hại.
- Vì sao "kỳ vọng mục tiêu sau $x$ có thể tùy hành vi đã ghi mẫu" (L08-5-01). Câu này đúng và quan trọng, vì nó làm hỏng Mệnh đề về mẫu cũ ở L08-3-06. Nhưng trang không có con số hay hình nào cho thấy tỉ lệ bóng lên và bóng xuống trong bộ nhớ phụ thuộc vào cách tác tử đã chơi.

### 2. Các phương pháp

**a) Chồng khung hình (L08-5-02)**
- *Ý tưởng:* đưa vào mạng $L$ khung gần nhất, giữ đúng thứ tự, thay cho một khung.
- *Cách làm:* giữ một hàng gồm $L$ khung đã xử lý. Mỗi bước, khung mới vào cuối hàng, khung cũ nhất bị bỏ. Cả hàng làm đầu vào của mạng Q.
- *Vì sao giải được vấn đề:* bóng bay xuống và bóng bay lên chỉ khác nhau ở thứ tự các vị trí. Chồng khung giữ thứ tự nên hai tình huống thành hai đầu vào khác nhau. Ảnh trung bình mất thứ tự nên không phân biệt được (hình có dấu ≠ và dấu =).
- *Khác phương pháp trước:* DQN ở mạch 3 nhận đúng một quan sát. Ở đây đầu vào là một dãy, lớn gấp $L$ lần.
- *Chỗ phải đoán:* mạng "đỡ" đúng hơn bao nhiêu sau khi chồng khung? Trang chạy tay không quay lại hai trạng thái của L08-5-01 để cho thấy hai đầu vào đã khác nhau. Chỗ này **không rút ra được từ trang chiếu** (L08-5-04). Câu "chưa bảo đảm Markov" cũng không có ví dụ nào cho thấy bốn khung vẫn chưa đủ (L08-5-02).

**b) DQN với tiền xử lý Atari (listing L08-5-03)**
- *Ý tưởng:* giữ nguyên DQN, chỉ thay quan sát bằng chồng khung đã xử lý và lưu phần thưởng đã cắt.
- *Các bước kể bằng lời:* đầu lượt, xử lý khung đầu và lập chồng khung. Mỗi bước: chọn hành động ε-tham lam theo chồng khung. Giữ hành động đó trong 4 khung thô và nhận phần thưởng cùng hai cờ. Lấy cực đại từng điểm ảnh của hai khung thô cuối, đổi sang độ sáng, thu về 84×84. Đẩy khung mới vào chồng. Lưu mẫu với phần thưởng đã cắt. Sang lượt mới thì lập lại chồng khung.
- Những chỗ **không rút ra được từ trang chiếu**:
  - "Chồng khung của lượt mới" được lập thế nào khi mới có một khung (L08-5-03, dòng 1 và 2.3).
  - $R$ là tổng thưởng của 4 khung thô hay thưởng của khung cuối (L08-5-03).
  - "Kênh độ sáng Y" là gì (L08-5-03).
  - Vì sao coi "mất một lượt chơi" là kết thúc, và "lượt chơi" khác "lượt" (episode) ở đâu (L08-5-03, L08-5-05).
  - Phần tối ưu (dòng 2.4 của DQN) có đổi không. Listing bỏ hẳn các dòng này, không ghi "…" (L08-5-03).
  - Cực đại hai khung thô làm gì. Hình ở L08-5-04 vẽ khung thô là ô trống, không cho thấy một vật chỉ hiện ở một trong hai khung.

**c) Cắt phần thưởng (câu dẫn L08-5-03, L08-5-04, L08-5-05)**
- *Ý tưởng:* chỉ giữ dấu của phần thưởng.
- *Cách làm:* phần thưởng dương thành 1, âm thành −1, và lưu bản đã cắt vào bộ nhớ. Mục tiêu vẫn cộng thêm phần bootstrap như cũ (L08-5-04).
- *Vì sao cần:* **không rút ra được từ trang chiếu** (L08-5-03), xem mục 1.
- *Cái giá:* trên xe đua, sau khi cắt, ở Mát chậm và nhanh hòa nhau. Chính sách luôn chậm cũng thành tối ưu, nhưng theo thưởng gốc thì nó mất $\tfrac32$ (L08-5-05).
- *Chỗ phải đoán:* $\pi_*$ có còn tối ưu sau khi cắt không. Trang chỉ nói "$\pi_{\mathrm{ch}}$ *cũng* tối ưu", sinh viên phải tự nhìn ra hai ô vàng bằng nhau là một phép hòa. Phần thưởng 0 được giữ nguyên hay không cũng không nói.

### 3. Các công thức chính

- **$\varphi_t=(x_{t-L+1},\dots,x_t)$ (L08-5-02):** $x_{t-L+1}$ là khung cũ nhất, $x_t$ là khung hiện tại, $L$ là số khung. Thứ tự trong dãy mang hướng bay. Kể lại được.
- **$84\cdot84\cdot4=28\,224$ (L08-5-02):** số điểm ảnh của một khung đã thu nhỏ nhân với số khung, tức số đầu vào của mạng. Kể lại được. Nhưng kích thước khung thô không có trên trang, nên ghi chú "giảm số đầu vào" ở L08-5-03 không có con số đối chiếu.
- **$q(\cdot,\mathrm{ch})=1+\tfrac12\cdot2$ (L08-5-05):** 1 là thưởng đã cắt, $\tfrac12$ là $\gamma$, 2 là giá trị của trạng thái kế. Dấu "·" nghĩa là đúng cho cả Mát lẫn Nóng. Sinh viên phải tự nhớ rằng từ Nóng, đi chậm có thể sang Mát hoặc Nóng, mà cả hai đều có giá trị 2.
- **$q(\mathrm M,\mathrm{nh})=1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot2)$ (L08-5-05):** hai số $\tfrac12$ bên trong ngoặc là xác suất sang Mát và sang Nóng. Ở L08-1-07 các xác suất này bị che bằng dấu hỏi, và trên trang này chúng lại trông giống hệt $\gamma=\tfrac12$ (chỉ khác màu). Nghĩa của chúng **không rút ra được từ trang chiếu** (L08-5-05).
- **$v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)=\tfrac72-\frac{1}{1-\frac12}$ (L08-5-05):** $\tfrac72$ là $v_*(\mathrm M)$ gốc, lấy từ bảng. $\frac1{1-\frac12}$ là tổng chiết khấu của +1 mỗi bước khi xe ở mãi Mát. Trang không ghi "luôn chậm thì xe ở mãi Mát", nên phải đoán một bước.
- **Lời giải L08-5-08:**
  - (a) $y = $ thưởng đã cắt $+\,\gamma\max$ của mạng mục tiêu tại Nóng. $\max(\tfrac54;\tfrac{33}{16})$ là $2\theta^-$, trang không ghi ra.
  - (b) $\alpha/\lvert B\rvert$ được chú thích bằng ngoặc dưới. $1\cdot1$ và $\tfrac{49}{16}\cdot2$ là $\delta_i\,o_i$.
  - (c) Số $-\tfrac{41}{64}$ (bước khi đã cắt) không xuất hiện ở dòng (b), sinh viên phải tự trừ $\tfrac{25}{64}-\tfrac{33}{32}$.
  - (d) $\kappa_2$ dùng lại L08-3-18. Kể lại được.

---

## Kiểm tra trình tự NT-RL-14 (vòng rút gọn của một cải tiến, kèm bài tập tổng hợp)

| # | Bước | Trang | Tình trạng |
|---|---|---|---|
| 1 | Bài toán, giới hạn của cách trước | L08-5-01 | Có hình tốt. **Thiếu con số**: các yêu cầu đòi "giới hạn bằng một con số", như mạch 4 đã làm với "lệch mười lần". |
| 2 | Ví dụ | L08-5-01, 5-02, 5-04 | Dùng ví dụ phụ quả bóng (được phép như hình). Không có câu nói vì sao xe đua không dùng được ở đây (mức nóng đã Markov nên $L=1$ là đủ). |
| 3 | Ứng dụng thực tế có nguồn | L08-5-02, 5-03 | Có $84\cdot84\cdot4$. Các chi tiết lấy từ Mnih và cộng sự (2015) (giữ hành động 4 khung, cực đại hai khung, kênh Y, mất lượt chơi coi là kết thúc) không ghi nguồn trong mạch. |
| 4 | Tính chất | L08-5-02 | Có "chưa bảo đảm Markov", nhưng không có ví dụ. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-5-02 | Đạt với chồng khung. **Cắt phần thưởng không có bước ý tưởng**: nó xuất hiện lần đầu ở câu dẫn của trang "Thuật toán". |
| 6 | Listing, dòng đổi được tô | L08-5-03 | Có, nhưng 8/10 dòng được tô. Gộp sáu thay đổi, chỉ một thay đổi có ý tưởng đi trước. Thiếu dòng "2.4 … như DQN". |
| 7 | Chạy tay hiện dần | L08-5-04 | Có ba lượt hiện. Thiếu bước "kết quả" quay lại L08-5-01. Khung thô vẽ trống. |
| 8 | Cài đặt | — | Không bắt buộc với cải tiến. |
| 9 | Đánh giá | L08-5-05 | Tốt cho cắt phần thưởng. Chồng khung chỉ có một dòng "chưa Markov", không nói chi phí (đầu vào gấp 4). |
| 10 | Câu hỏi, bài tập, lời giải | L08-5-06, 07, 08 | Đủ ba trang. Câu hỏi lặp đáp án đã có ở L08-5-02. Bài tập tổng hợp không chạm tới chồng khung hay bộ tối ưu Adam. |

**Lệch trình tự (điểm trừ "Mạch dẫn dắt"):**
1. Cắt phần thưởng là một cải tiến thứ hai nhưng không đi vòng giới hạn → ý tưởng. Định nghĩa nằm trong câu dẫn của L08-5-03, phần đánh giá đến sau chạy tay (L08-5-05).
2. L08-5-03 đưa vào bốn chi tiết chưa có ý tưởng hay định nghĩa: giữ hành động 4 khung thô, cực đại hai khung, kênh Y, và Z = 1 khi mất lượt chơi. Như vậy trang có nhiều hơn một phần tử mới.
3. L08-5-01 không có con số; L08-5-04 không có bước "kết quả".
4. Dòng "Khi huấn luyện, Z = 1 cả lúc mất một lượt chơi…" ở L08-5-05 lạc chủ đề trên một trang so sánh về xe đua.

## Kiểm tra theo các yêu cầu khác của tác giả

- **Khung khái niệm:**
  - *Chồng khung:* có định nghĩa, ví dụ (hàng bay xuống), phi ví dụ (ảnh trung bình vi phạm đúng thuộc tính "theo thứ tự"), tính chất và liên hệ thực tế. Tuy vậy phi ví dụ không được gọi tên trên hình, và tính chất thiếu ví dụ.
  - *Cắt phần thưởng:* có định nghĩa, ví dụ, tính chất. **Thiếu phi ví dụ.** Một phi ví dụ tự nhiên: "chia mọi thưởng cho 10". Phép này vi phạm đúng thuộc tính "chỉ giữ dấu": $q_*$ chia cho 10 và $\pi_*$ giữ nguyên.
  - *Bốn chi tiết ở L08-5-03:* không đi theo khung khái niệm nào.
- **Trường hợp riêng:** mạch không dùng chữ này. Có hai quan hệ tự nhiên nên nêu: "$L=1$: $\varphi_t=x_t$, DQN của mạch 3 là trường hợp riêng", và "khi mọi thưởng thuộc $\{-1;0;1\}$, cắt không đổi gì". Mô tả hình trong `mach.md` có ghi "L = 1: một khung", nhưng ảnh không có nhãn này.
- **Câu đủ nghĩa:**
  - "Vợt chỉ đỡ bóng bay xuống" (L08-5-01) nhắc tới cái vợt mà hình không vẽ.
  - "Phần bootstrap của mục tiêu không bị cắt" (L08-5-04) đúng, nhưng không có con số đi kèm.
  - Hai cụm "1 …;" và "2.1b" ở listing là cụm cụt.
- **Tên ở lần dùng đầu:**
  - "vợt" và tên trò chơi chưa được nêu.
  - "khung thô" chưa giải thích.
  - "kênh độ sáng Y" chưa giải thích.
  - "lượt chơi" trùng nghĩa với "lượt" (episode) của học phần.
  - `stack_frames`, `clip_reward` viết kiểu mã, khác lệ CHỮ-HOA của listing.
- **Ranh giới, giả thiết:** không đụng Bài 09, không nêu tên bài sau. Lời giải (d) khớp ý "mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ". Đạt.
- **Mật độ:**
  - L08-5-04 có 8 công thức nội dòng ($2,1,2,-10,1,1,1,-1$), vượt trần 4. Gộp thành một công thức $(2,1,2,-10)\mapsto(1,1,1,-1)$.
  - L08-5-05 có khoảng 7 ký hiệu nội dòng, vượt trần 4.
  - L08-5-02 khoảng 36 âm tiết, trên mức nhắm 20–30 của trang có hình.
- **Trần deck:** mạch 1 đến 6 cộng lại đúng 72 trang, đã ở trần. Mọi đề xuất dưới đây giữ nguyên 9 trang.

---

## Góp ý theo trang

**L08-5-00 (trang tiêu đề mạch).** Dòng khóa đạt: 4 cụm, đều là kiến thức thu được sau mạch. Nên sửa cụm cuối cho đúng hơn: "cắt phần thưởng giữ dấu, có thể thêm chính sách tối ưu sai theo thưởng gốc". Theo L08-5-05, $\pi_*$ vẫn tối ưu, chỉ là có thêm chính sách hòa với nó.

**L08-5-01 (giới hạn).**
- Đặt bối cảnh bằng một cụm ngắn: "Trong trò đỡ bóng bằng vợt (Breakout)…". Tên trò chơi là tên riêng nên được phép.
- *Hình đề xuất:* giữ hai hàng hiện có. Thêm một vợt ở đáy mỗi khung kế. Dưới khung kế hàng trên ghi "đỡ: thưởng 0", hàng dưới ghi "đỡ: thưởng 1". Bên phải ô "cùng $q_\theta(x)$" thêm một cột nhỏ: "mẫu trong bộ nhớ ½ bay xuống → $q(x,\text{đỡ})=\tfrac12$; ¾ bay xuống → $\tfrac34$".
- Thay ba gạch đầu dòng bằng hai câu:
  - "Hàm mất mát bình phương cho trung bình mục tiêu: sai $\tfrac12$ ở cả hai trạng thái."
  - "Tỉ lệ bóng lên, xuống trong bộ nhớ do hành vi cũ quyết định, nên Mệnh đề mẫu cũ (cần Markov) không áp được."

  Như vậy giới hạn có con số, và câu "tùy hành vi" có lý do ngay trên trang.

**L08-5-02 (chồng khung).**
- Bỏ các vòng tròn "vị trí cũ" vẽ bên trong $x_t$. Chúng làm sinh viên tưởng khung $x_t$ tự chứa lịch sử.
- Gắn nhãn "Ví dụ." cho hai chồng khung và "Phi ví dụ: mất thứ tự" cho cột ảnh trung bình.
- Thêm nhãn ở góc hình: "$L=1$: $\varphi_t=x_t$, trường hợp riêng là DQN mạch trước."
- Thay câu "Thông tin cũ hơn có thể ẩn" bằng một ví dụ: "bóng bị che 5 khung liền thì chồng 4 khung vẫn thiếu hướng: chưa bảo đảm Markov."
- Rút gọn phần chữ cho về gần 30 âm tiết, chẳng hạn gộp "$L$ khung gần nhất, theo thứ tự" vào chú thích (1), (2).

**L08-5-03 (thuật toán).**
- Câu dẫn nêu giới hạn bằng một con số trên ví dụ chung: "Lô $\{\tau_0,\tau_3\}$: mẫu −10 cho $\lvert\delta\rvert=\tfrac{193}{16}$, gấp sáu mẫu thưởng 2. Một $\alpha$ chung cho 49 trò khác thang, nên DQN cắt phần thưởng: dương về 1, âm về −1, 0 giữ nguyên." Đây chính là bước giới hạn → ý tưởng còn thiếu, mà không cần thêm trang.
- Chỉ tô hai dòng mới thật sự là ý của mạch: dòng chồng khung và dòng `clip_reward`.
- Ba dòng giữ 4 khung, cực đại, Y/84 để nền xám, gộp một nhãn "chi tiết theo Mnih và cộng sự (2015)". Mỗi dòng giữ chú thích một vế, ví dụ "Y: độ sáng, bỏ màu".
- Thêm dòng "2.4 … tối ưu như DQN, $R$ đã cắt".
- Dòng 1 ghi rõ cách lập chồng: "chồng khung đầu: lặp $x$ bốn lần".
- Ghi "$R$: tổng thưởng trong 4 khung thô".
- Đổi "mất một lượt chơi" thành "mất một mạng chơi (life), lượt vẫn tiếp tục" hoặc một cách nói không trùng "lượt".
- Đổi tên hàm sang lệ chung: CHỒNG-KHUNG, CẮT-THƯỞNG.

**L08-5-04 (chạy tay).**
- *Hình đề xuất:* dải khung thô vẽ nội dung thật. Bóng nhấp nháy: có ở khung thô thứ 4, không có ở khung thứ 3. Mũi tên "cực đại" cho ra một khung còn bóng. Nhãn "84 × 84" dời khỏi mũi tên (hiện đang đè lên nét).
- Thêm lượt hiện thứ 4 (kết quả): hai chồng khung của L08-5-01 (bóng lên, bóng xuống) giờ khác nhau, mạng cho hai giá trị $q$ khác nhau.
- Phần cắt phần thưởng:
  - Viết một công thức $(2,1,2,-10)\mapsto(1,1,1,-1)$.
  - Thêm một mục tiêu có số để câu "bootstrap không bị cắt" có nghĩa. Với $\theta^-=(\tfrac38;\tfrac{15}{32})$ của L08-3-11: $y(\tau_0)=1+\tfrac12\cdot\tfrac{15}{16}=\tfrac{47}{32}>1$, so với $\tfrac{79}{32}$ khi không cắt.
- Thêm một dòng chi phí: đầu vào gấp 4 lần một khung, 7 056 → 28 224.

**L08-5-05 (so sánh).**
- Gắn nhãn cho các số $\tfrac12$ bên trong ngoặc: "xác suất sang Mát, sang Nóng".
- Ghi rõ phép hòa: "Ở Mát, chậm và nhanh hòa (2 = 2): $\pi_*$ vẫn tối ưu, $\pi_{\mathrm{ch}}$ cũng vậy. Phá hòa về chậm thì theo thưởng gốc mất $\tfrac32$."
- Thêm phi ví dụ một dòng: "Chia thưởng cho 10: $q_*$ chia 10, $\pi_*$ giữ nguyên."
- Ghi "luôn chậm: ở mãi Mát, +1 mỗi bước" cạnh phân số $\frac1{1-\frac12}$.
- Chuyển dòng về Z = 1 khi mất lượt chơi sang L08-5-03. Làm vậy cũng hạ số ký hiệu nội dòng xuống gần 4.
- *Hình đề xuất* thay một phần bảng: đồ thị xe đua của L08-1-07, cạnh ghi thưởng đã cắt, nút ghi $v=2$, hai cạnh rời Mát tô cùng màu, chú "hòa".

**L08-5-06 (câu hỏi).** Hiện đáp án đã nằm sẵn ở L08-5-02 ("Thứ tự cho hướng bay; trung bình thì không"). Đổi phương án d thành "hiệu hai khung cuối $x_t-x_{t-1}$" và hỏi "những đầu vào nào…". Đáp án c và d buộc sinh viên hiểu rằng điều cần là thông tin thứ tự, không phải "đúng bốn khung".

**L08-5-07, L08-5-08 (bài tập tổng hợp và lời giải).** Các phép tính tôi đã kiểm lại đều đúng ($\tfrac{65}{32}$, $-\tfrac{49}{16}$, $\tfrac{25}{64}$, $-\tfrac{177}{64}$, $\tfrac{39}{32}<\tfrac{81}{64}$).
- Để bài tập thật sự tổng hợp, đổi câu (c) thành: "So bước SGD và bước đầu của Adam, có và không cắt."
  - SGD: $-\tfrac{41}{64}$ so với $-\tfrac{177}{64}$.
  - Adam ở $k_{\mathrm{opt}}=1$: $(0;-\tfrac14)$ trong cả hai trường hợp, vì Adam không đổi khi gradient nhân hằng dương.
  - Câu này nối mạch 4 với mạch 5 mà không thêm câu thứ năm.
- Ở dòng (b) ghi thêm "bước $=-\tfrac{41}{64}$" để dòng (c) không phải tự trừ.
- Bỏ vạch cam lạc ở dòng (d).

## Phương án sắp xếp lại trong 9 trang (không thêm trang)

1. 5-00 Tiêu đề (sửa cụm 4).
2. 5-01 Giới hạn kèm con số ½ và ¾, nối với Mệnh đề mẫu cũ.
3. 5-02 Chồng khung: định nghĩa, ví dụ, phi ví dụ có nhãn, $L=1$ là trường hợp riêng, ví dụ cho "chưa Markov".
4. 5-03 Thuật toán: câu dẫn cắt phần thưởng có con số $\tfrac{193}{16}$; chỉ tô 2 dòng; chi tiết Mnih để nền xám.
5. 5-04 Chạy tay: có cực đại, chồng mới, bước kết quả, và $y=\tfrac{47}{32}$.
6. 5-05 Đánh giá cắt phần thưởng: phép hòa, phi ví dụ chia 10, hình đồ thị.
7. 5-06 Câu hỏi (phương án d mới).
8. 5-07 Bài tập (câu c mới).
9. 5-08 Lời giải.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** lý do cắt phần thưởng không có trên trang (L08-5-03). Lý do "tùy hành vi" ở L08-5-01 cũng vậy. *Sửa:* câu dẫn có con số $\tfrac{193}{16}$; hai câu ở L08-5-01.
- **Hiểu trực quan thuật toán:** bốn dòng của listing không có lý do hay định nghĩa; cách lập chồng đầu lượt và nghĩa của $R$ chưa rõ (L08-5-03). Cực đại hai khung không được vẽ (L08-5-04). *Sửa:* như góp ý ở L08-5-03 và L08-5-04.
- **Mạch dẫn dắt:** cắt phần thưởng thiếu vòng giới hạn → ý tưởng; giới hạn không có con số (L08-5-01); thiếu bước kết quả (L08-5-04); một dòng lạc chủ đề (L08-5-05); câu hỏi lặp đáp án (L08-5-06).
- **Trực quan hóa:** vòng tròn "vị trí cũ" gây hiểu sai (L08-5-02); khung thô trống (L08-5-04); phần đánh giá cắt phần thưởng chỉ có chữ và bảng (L08-5-05).
- **Liên kết ví dụ–toán:** $\tfrac12$ xác suất trùng dạng với $\gamma$ (L08-5-05); "bootstrap không bị cắt" không có số (L08-5-04); $\tfrac1{1-\frac12}$ không có lời giải thích.
- **Cân bằng trực giác–chứng minh:** "chưa bảo đảm Markov" không có ví dụ (L08-5-02); "không $q$ nào đúng cho cả hai" không có phép tính (L08-5-01). Kết quả về cắt phần thưởng có cả kiểm tra Bellman lẫn con số, đây là điểm tốt.
- **Từ lý thuyết đến thuật toán:** chỉ dòng chồng khung gắn với một tính chất đã nêu. Các dòng giữ 4 khung, cực đại, Y và Z khi mất lượt chơi không gắn với tính chất nào (L08-5-03).

## Câu hỏi cho tác giả

1. Ví dụ phụ quả bóng được dùng cả cho một lượt chạy tay bằng hình (L08-5-04), trong khi quyết định đã chốt chỉ cho phép ví dụ phụ "như một hình kết quả, không tính tay". Tác giả có coi L08-5-04 là hình kết quả không? Nếu không thì cần một phản ví dụ dựng trên xe đua, mà xe đua quan sát mức nóng đã Markov nên khó dựng tự nhiên. Tôi không trừ điểm vì chỗ này.
2. Mạch có tên "Tiền xử lý quan sát Atari" nhưng gần nửa nội dung là cắt phần thưởng, vốn không phải tiền xử lý quan sát. Tác giả có muốn đổi tên mạch (ở trang tiêu đề, trang Nội dung và sơ đồ L08-1-04) thành "Tiền xử lý Atari: chồng khung và cắt phần thưởng" không?
3. Huy hiệu số trang "5 . 1" … "5 . 9" ở góc phải mọi trang là phần của giao diện trình chiếu. Nó có thuộc lệnh "không có huy hiệu số" không? Tôi không trừ điểm vì chỗ này.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa 7 và 8: thấy rõ vì sao cần chồng khung, nhưng vì sao cần cắt phần thưởng và vì sao "tùy hành vi" không rút ra được từ L08-5-01, L08-5-03. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: chồng khung kể được cả bước lẫn lý do, nhưng bốn dòng của listing L08-5-03 và bước cực đại ở L08-5-04 không có lý do trên trang. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng cắt phần thưởng xuất hiện đột ngột trong trang thuật toán, giới hạn không có con số và thiếu bước kết quả. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình L08-5-01, 5-02, 5-04 mang ý chính, nhưng khung thô trống, vòng tròn vị trí cũ gây hiểu sai, và đánh giá cắt phần thưởng chỉ bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: phần cắt phần thưởng nối với số của xe đua, còn $\tfrac12$ xác suất ở L08-5-05 và câu "bootstrap không bị cắt" chưa có nghĩa hay số trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa 7 và 8: kết quả về cắt phần thưởng có cả kiểm tra và trực giác, còn "chưa Markov" và "không $q$ nào đúng cho cả hai" chỉ có trực giác, không có số hay ví dụ. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: dòng chồng khung sinh ra từ L08-5-01, nhưng nhiều dòng của listing (giữ 4 khung, cực đại, Y, Z khi mất lượt chơi) không gắn với tính chất nào. |
