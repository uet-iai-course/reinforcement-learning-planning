# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 08", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 10 trang (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-08, L08-1-09, L08-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 08" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-08, L08-1-09, L08-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Bài 08, mạch 1 (Mở đầu), trang L08-1-01 đến L08-1-10

## Kể lại như sinh viên

Phần kể dưới đây chỉ dựa trên ảnh và chữ trên 10 trang, cộng với những gì các mạch trước (Bài 06–07) đã dạy.

### 1. Ý đồ của phần này

Bài 07 đã dạy Q-learning bán gradient với hàm tuyến tính. Phần này cho thấy khi quan sát là ảnh Atari thì không lập được bảng Q, còn đặc trưng chọn tay phải làm lại cho từng trò. Vì vậy cần một "mạng Q" tự học đặc trưng. Nhưng dùng mạng thì "bộ ba bất ổn vẫn đủ", nên câu hỏi trung tâm là học bằng mạng thế nào cho ổn định. Phần này đi qua các bước: nhắc lại cập nhật bán gradient, tính cỡ quan sát Atari, định nghĩa bài toán, ví dụ xe đua với mô hình chạy tay, ứng dụng Atari, rồi câu hỏi trung tâm.

Những chỗ không kể được:
- Vì sao dùng mạng thì học không ổn định. Trang chỉ ghi "vẫn đủ" mà không kể ba yếu tố là gì: **không rút ra được từ trang chiếu (L08-1-02)**.
- Vì sao bài chọn làm ví dụ chung một thứ mà chính trang gọi là "phi ví dụ của bài toán": **không rút ra được từ trang chiếu (L08-1-07)**.
- Câu hỏi về Δ đóng vai trò gì trong ý đồ của mạch: **không rút ra được từ trang chiếu (L08-1-08)**.

### 2. Các phương pháp xuất hiện

**Q-learning bán gradient (nhắc lại, L08-1-02)**
- *Ý tưởng:* kéo dự đoán của cặp vừa đi về phía một mục tiêu một bước.
- *Các bước:* tính dự đoán cho cặp trạng thái–hành động vừa đi. Tính mục tiêu bằng phần thưởng cộng γ nhân giá trị tốt nhất ở trạng thái kế, cũng theo w hiện tại. Lấy hiệu giữa mục tiêu và dự đoán. Dịch w theo "hướng tăng", tỉ lệ với hiệu đó.
- *Vì sao gọi là "bán":* mục tiêu cũng chứa w nhưng không được lấy đạo hàm. Ý này là gốc của "mục tiêu di động" về sau. **Không rút ra được từ trang chiếu (L08-1-02).**
- Tên của α (bước học) không có trên trang.

**Bảng Q, hàm tuyến tính, mạng Q (hình L08-1-05)**
- Kể được: bảng có một hàng cho mỗi quan sát, phần lớn các hàng chưa gặp. Hàm tuyến tính dùng đặc trưng chọn trước (có biểu tượng khóa) và chỉ học trọng số. Mạng Q học cả đặc trưng.
- Vì sao không lấy điểm ảnh làm đặc trưng tuyến tính: trang chỉ ghi "Đặc trưng chọn tay phụ thuộc từng trò". **Không rút ra được từ trang chiếu (L08-1-05).**

**Chính sách tham lam từ mạng (L08-1-09)**
- Kể được: mạng cho một giá trị cho mỗi hành động, chọn ô lớn nhất.

**Q-learning trực tuyến với mạng (sơ đồ L08-1-04)**
- Kể được: "học từng chuyển", có hai giới hạn là "mẫu liền nhau" và "mục tiêu di động".
- Nó khác Bài 07 ở đâu, và "mục tiêu di động" nghĩa là gì: **không rút ra được từ trang chiếu (L08-1-04)**.

**DQN (L08-1-03, L08-1-04)**
- Kể được: bộ nhớ phát lại cho "lô rút từ bộ nhớ" và sửa giới hạn "mẫu liền nhau".
- Mạng mục tiêu là gì và làm gì: sơ đồ chỉ nối nó với "mục tiêu di động", không có chú thích. **Không rút ra được từ trang chiếu (L08-1-03, L08-1-04).**

**Bộ tối ưu thích nghi (L08-1-04)**
- Kể được ở mức xem trước: "bước theo tọa độ" thay cho "một bước học chung".

**Tiền xử lý (L08-1-04)**
- Sơ đồ ghi "chồng bốn khung" để sửa "một khung thiếu vận tốc". Nhưng L08-1-05 đã khẳng định "Một quan sát Atari gồm bốn khung". Sinh viên sẽ hiểu bốn khung là sẵn có của Atari, nên không hiểu vì sao về sau nó lại là một cải tiến.

**Mô hình chạy tay $Q_\theta(o,a)=o\,\theta_a$ (L08-1-07)**
- Kể được: giá trị bằng mức nóng nhân trọng số của hành động.
- Đây là loại mạng gì, và nó quan hệ thế nào với hàm tuyến tính Bài 07: **không rút ra được từ trang chiếu (L08-1-07)**.
- L08-1-08 cho thấy mô hình này chỉ cho "luôn chậm" hoặc "luôn nhanh", không đạt π\*. Vậy vì sao vẫn chạy tay cả bài bằng nó: **không rút ra được từ trang chiếu (L08-1-07, L08-1-08)**.

### 3. Các công thức chính

**Cập nhật bán gradient (L08-1-02)**
- $w$: tham số.
- $\alpha$: độ dài bước. Tên không có trên trang.
- $[Y_t-\hat q(S_t,A_t,w)]$ (nhãn (1)): mục tiêu lệch dự đoán bao nhiêu. Dương thì dự đoán đang thấp.
- $\nabla_w\hat q$ (nhãn (2) "hướng tăng"): đoán được là hướng làm $\hat q(S_t,A_t)$ tăng. Nhãn bị cụt.
- Kết quả: dịch w để dự đoán tiến về mục tiêu.

**Mục tiêu $Y_t$ (L08-1-02)**
- $R_{t+1}$ là thưởng vừa nhận.
- $\gamma\max_a\hat q(S_{t+1},a,w)$ là giá trị tốt nhất ở bước kế, có chiết khấu.
- Vì sao $Y_t$ không được lấy đạo hàm dù chứa w: **không rút ra được từ trang chiếu (L08-1-02)**.
- Trang dùng $S_t$ (trạng thái), còn bài dùng $O_t$ (quan sát). Ký hiệu chỉ ghi "θ thay w", không ghi "O thay S".

**Cỡ quan sát Atari (L08-1-05)**
- $84\cdot84\cdot4$ là số giá trị trong một quan sát.
- $2^{28\,224}$ là số quan sát khác nhau nếu mỗi giá trị chỉ có hai mức, tức là số hàng của bảng Q.
- Cụm "mỗi số" phải đoán là "mỗi điểm ảnh".

**Mô hình chạy tay $Q_\theta(o,a)=o\,\theta_a$ (L08-1-07)**
- $o$: mức nóng (Mát cho 1, Nóng cho 2).
- $\theta_a$: một trọng số cho mỗi hành động. Phải đoán, trang không ghi.

**Hiệu Δ (L08-1-08)**
- $\Delta(s)=\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})$: dấu của Δ quyết định hành động tham lam. Quy ước "Δ > 0 thì chọn nhanh" phải tự suy ra.
- $\Delta=o(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$: vì $o>0$ nên Δ cùng dấu ở cả hai trạng thái.
- $\Delta_*$ là hiệu tính từ bảng $q_*$. Ký hiệu này chưa được định nghĩa, phải đoán (L08-1-08).
- "cả bốn" là bốn chính sách tất định. Phải đoán (L08-1-08).

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước)

Bảng dưới kiểm cả bài. Chỉ các bước nằm trong mạch 1 được tính vào điểm.

| # | Bước | Trang | Nhận xét |
|---|---|---|---|
| 1 | Bài toán | L08-1-06 | Có. Giả thiết Markov chỉ có trong hình, ký hiệu $p$ không gắn vào hình. |
| 2 | Ví dụ | L08-1-07 (Atari ở L08-1-05, đứng trước định nghĩa) | Có, nhưng ví dụ chung tự nhận là "phi ví dụ" và không nói vì sao vẫn dùng. Ví dụ Atari lại đứng trước định nghĩa. **Lệch, trừ ở "Mạch dẫn dắt".** |
| 3 | Ứng dụng có nguồn | L08-1-09 | Có Mnih và cộng sự (2015), nhưng không có dòng kết quả nào. |
| 4 | Tính chất của bài toán | L08-2-11 đến L08-2-13 (đo bằng số), sau vòng rút gọn L08-2-08 đến L08-2-10 | Khớp yêu cầu. Ở mạch 1, L08-1-08 thực chất là một tính chất (tham số chung buộc Mát và Nóng: $\Delta(\mathrm N)=2\Delta(\mathrm M)$) nhưng không được gọi tên. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-3-08 | Có. Ngoài phần chấm: mệnh đề về mẫu cũ (L08-3-06, L08-3-07) là kết quả đánh giá nhưng đứng trước ý tưởng và listing. |
| 6 | Listing | L08-3-09, L08-3-10 | Có. |
| 7 | Chạy tay hiện dần | L08-3-11 | Có. |
| 8 | Cài đặt | L08-3-13 | Có. Tên `torch.no_grad()` gần với đoạn mã (ngoài phần chấm). |
| 9 | Đánh giá | L08-3-14 đến L08-3-19 | Có phép thử loại bỏ thành phần và phản ví dụ hai trạng thái. Ngoài phần chấm: chệch dương của phép cực đại chỉ nằm ở "Lưu ý" trên trang tài liệu tham khảo (L08-6-06), chưa ở trang đánh giá như một giới hạn mở. |
| 10 | Cải tiến, bài tập | Mạch 4, mạch 5; L08-2-15, L08-3-21, L08-4-07, L08-5-07; lời giải tổng hợp ở L08-5-08 | Có. Nhưng L08-1-05 và L08-1-09 đã dùng "bốn khung", tức nội dung của cải tiến ở bước 10 xuất hiện ngay ở bước 1. **Lệch, trừ ở "Mạch dẫn dắt".** |

Khung mở đầu (bìa, tiên quyết, mục tiêu, nội dung, khối bài toán, vấn đề trung tâm) đủ và đúng thứ tự. Bìa không có câu luận điểm, tên bài dưới 22 âm tiết.

## Kiểm theo yêu cầu của tác giả cho mạch 1

| Yêu cầu | Tình trạng |
|---|---|
| Giới hạn Bài 07: đặc trưng chọn trước không đủ | Chỉ một dòng ở L08-1-05, không có lý do. Tiêu đề trang lại nói về **bảng**, thứ Bài 07 đã bỏ. Bằng chứng bằng số có sẵn ở L08-1-08 nhưng không được nối về đây. |
| Bộ ba bất ổn vẫn còn với mạng | L08-1-02 có nêu, nhưng không kể ba yếu tố. "vẫn đủ khi dùng mạng" là cụm cụt. |
| Bài toán học $Q_\theta(o,a)$ | L08-1-06 có, nhưng $Q_\theta$ chưa được giải thích. |
| Xe đua: γ = 1/2, **α = 1/4**, quan sát mức nóng, **mạng không tầng ẩn, trùng Bài 07** | Thiếu α. Thiếu chữ "mạng không tầng ẩn" và thiếu quan hệ "trường hợp riêng" với Bài 07 (L08-1-07). |
| Ứng dụng có nguồn | Có (L08-1-09). |
| "Câu hỏi:" | Có (L08-1-08). |
| Mọi tên được giải thích ở lần dùng đầu | Chưa giải thích: "mạng mục tiêu" (L08-1-03, L08-1-04), "mục tiêu di động" (L08-1-04), "mạng tích chập" (L08-1-09, thiếu cả tên tiếng Anh), "Atari" (L08-1-04). |
| Ký hiệu nhất quán | L08-1-08 dùng $\hat q(s,a,w)$, $w_a$, trái với "θ thay w" (L08-1-02) và với $Q_\theta(o,a)=o\theta_a$ ngay trang trước (L08-1-07). |
| Giả thiết đúng | L08-1-03, mục tiêu 4 ("Chứng tỏ mạng mục tiêu không ngăn được phân kỳ") phát biểu chung hơn kết quả thật, vốn chỉ đúng trên phản ví dụ hai trạng thái. L08-1-09 ghi "bốn khung chưa bảo đảm Markov": đúng. |
| Ranh giới với Bài 06–07 và Bài 09 | Đúng. Chỉ dùng "Nhắc lại", không có nội dung của Bài 09. |
| Mỗi trang ≤ 1 phần tử mới | L08-1-07 mang ít nhất ba thứ mới: ký hiệu $\tau_k$, mô hình $o\theta_a$, nhận định "phi ví dụ". |

---

## Góp ý theo trang, xếp theo mức ưu tiên

Theo đếm từ hai tệp, cả bài có 72 trang, đúng trần. Mọi đề xuất dưới đây giữ nguyên 10 trang của mạch 1, chỉ thay hoặc dời chữ.

### Ưu tiên 1: nối giới hạn Bài 07 với ví dụ chung (L08-1-07, L08-1-08)

Lỗ hổng lớn nhất: sinh viên thấy cả bài chạy tay bằng một mô hình mà chính L08-1-08 vừa chứng minh là không đạt π\*, và một ví dụ tự nhận là "phi ví dụ". Trang không nói vì sao.

**L08-1-07**
- Dời dòng "Chạy tay dùng $Q_\theta(o,a)=o\theta_a$" sang L08-1-08, để mỗi trang còn một phần tử mới.
- Ghi tham số đầy đủ: "Quan sát là mức nóng $o$; γ = 1/2, α = 1/4."
- Thay dòng cuối bằng: "Xe đua chỉ có hai quan sát nên là phi ví dụ của bài toán; bài dùng nó để chạy tay các nguồn bất ổn."
- Thêm chú giải cho bảng $q_*$: "ô viền: hành động tối ưu π\*".
- Sửa nhãn lượt chạy thành: "Lượt 1 (ch: chậm, nh: nhanh; τ_k: chuyển thứ k)".
- Ước lượng: khoảng 36–38 âm tiết, dưới trần 40.

**L08-1-08**
- Đổi tiêu đề thành "Câu hỏi: mạng không tầng ẩn trên mức nóng chọn được chính sách nào".
- Thay hai dòng công thức bằng một công thức hiển thị, đúng ký hiệu của bài: $Q_\theta(o,a)=o\,\theta_a$, $\Delta(o)=Q_\theta(o,\mathrm{nh})-Q_\theta(o,\mathrm{ch})=o(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$.
- Trong hộp câu hỏi, ghi "θ_ch ≠ θ_nh". Đổi phương án A thành "cả bốn chính sách tất định".
- **Thêm hình** thay cho phần lớn đại số. Trục ngang là mức nóng $o$ từ 0 đến 2, trục dọc là giá trị.
  - Vẽ hai tia đi từ gốc: $o\theta_{\mathrm{ch}}$ và $o\theta_{\mathrm{nh}}$. Tia trên nằm trên ở cả $o=1$ và $o=2$.
  - Chấm bốn điểm $q_*$: ở $o=1$, chậm là 11/4, nhanh là 7/2. Ở $o=2$, chậm là 5/2, nhanh là −10.
  - Nối các điểm $q_*$ bằng nét đứt. Hai nét đứt cắt nhau giữa Mát và Nóng.
  - Chú thích: "Δ > 0: chọn nhanh"; "hai tia qua gốc không đổi thứ tự khi o > 0; q\* đổi thứ tự".
- Viết lời giải thành kết luận của mạch: "Lời giải: B. $\Delta(\mathrm N)=2\Delta(\mathrm M)$ luôn cùng dấu, còn π\* cần trái dấu; đặc trưng $o$ chọn trước không biểu diễn được π\*."
- Dòng $\Delta_*$ giữ lại, ghi rõ "$\Delta_*$: hiệu tính từ $q_*$".
- Thêm một mệnh đề ngắn: "mạng không tầng ẩn này là hàm tuyến tính Bài 07, một trường hợp riêng của mạng Q". Như vậy giới hạn Bài 07 có một con số trên ví dụ chung.

### Ưu tiên 2: tiên quyết phải nói vì sao học bằng mạng bất ổn (L08-1-02)

- Thay "Bộ ba bất ổn (deadly triad) vẫn đủ khi dùng mạng." bằng: "Mạng vẫn giữ đủ ba yếu tố của bộ ba bất ổn (deadly triad): xấp xỉ hàm, bootstrap, dữ liệu khác chính sách."
- Thêm nhãn (3) dưới $Y_t$: "chứa w, không lấy đạo hàm: bán gradient". Đây là chỗ L08-2-11 cần đến.
- Đổi nhãn (2) thành "hướng làm $\hat q$ tăng".
- Sửa dòng ký hiệu thành "Ký hiệu: θ thay w; quan sát O thay trạng thái S."
- Chuyển tên "Deep Q-Network" lên bìa, viết "Mạng Q sâu (Deep Q-Network, DQN)". Bìa vẫn dưới 22 âm tiết, và L08-1-02 có chỗ cho các dòng trên.

### Ưu tiên 3: Atari không có sẵn bốn khung (L08-1-05, L08-1-09)

**L08-1-05**
- Đổi tiêu đề thành "Bảng và đặc trưng chọn tay không đủ cho ảnh Atari".
- Tính cỡ trên **một** khung đã thu nhỏ: "Một khung Atari thu về ảnh xám 84 × 84", với $84\cdot84=7\,056$ và $2^{7\,056}\approx1{,}17\cdot10^{2\,124}$.
- Thay "mỗi số" bằng "mỗi điểm ảnh".
- Thay dòng cuối bằng: "Hàm tuyến tính chỉ học trọng số trên đặc trưng chọn trước cho từng trò; mạng Q học cả đặc trưng."
- Gắn nhãn "Bài 07" trên cột giữa của hình.

**L08-1-09**
- Gắn nhãn trong hình dưới bốn khung: "chồng bốn khung: thiết kế, chưa chắc Markov".
- Thay câu cuối bằng một dòng kết quả có điều kiện: "Cùng kiến trúc, cùng siêu tham số cho 49 trò; DQN hơn phương pháp tốt nhất trước đó ở 43 trò."
- Ghi "mạng tích chập (convolutional network)" trong hình.

### Ưu tiên 4: đặc tả bài toán (L08-1-06)

- Gắn nhãn $p(\cdot\mid O_t,A_t)$ lên khung "phân phối" của hình.
- Đổi chú thích "không cần lịch sử" thành "Markov: không cần lịch sử".
- Viết lại hộp định nghĩa theo dạng: "Định nghĩa. Từ tương tác, học tham số θ của hàm giá trị hành động $Q_\theta(o,a)$ để chính sách tham lam có lợi tức kỳ vọng cao, khi hầu hết $O_t$ chỉ gặp một lần."
- Nếu còn chỗ trong khoảng 40 âm tiết: thêm "Ví dụ: Atari." và dời câu phi ví dụ xe đua về đây. Khung định nghĩa → ví dụ → phi ví dụ khi đó hiện rõ trên một trang.

### Ưu tiên 5: tên và sơ đồ ở mục tiêu, nội dung (L08-1-03, L08-1-04)

**L08-1-03**
- Mục tiêu 4 sửa thành: "Chứng tỏ trên phản ví dụ hai trạng thái, mạng mục tiêu không ngăn được phân kỳ."

**L08-1-04**
- Thêm chú thích dưới khối DQN: "mục tiêu tính bằng bản sao θ cũ".
- Đổi hộp "mẫu liền nhau" thành "mẫu liền nhau tương quan".
- Hộp "một khung thiếu vận tốc" đang treo dưới mũi tên đi ra từ bộ tối ưu, như thể đó là giới hạn của bộ tối ưu. Ghi "vẫn còn: một khung thiếu vận tốc" (xem Câu hỏi cho tác giả).

### Tinh chỉnh

- **L08-1-07:** "Quá nhiệt (Q)" trùng chữ Q với hàm Q trên cùng trang. Nên viết đủ "Quá nhiệt" ở lượt chạy.
- **L08-1-04, L08-1-05:** giải thích "Atari" ở lần dùng đầu (máy trò chơi điện tử Atari 2600).

---

## Điểm trừ

1. **L08-1-02, Ý đồ của mạch và Hiểu trực quan thuật toán:** không nêu ba yếu tố của bộ ba bất ổn; "vẫn đủ" cụt; không giải thích "bán". Sửa theo ưu tiên 2.
2. **L08-1-05, Mạch dẫn dắt (lệch trình tự, gây hiểu sai):** "bốn khung" được trình bày như tính chất của Atari, trong khi đó là nội dung cải tiến ở mạch 5. Sửa theo ưu tiên 3.
3. **L08-1-05, Từ lý thuyết đến thuật toán:** giới hạn của hàm tuyến tính Bài 07 chỉ có một dòng không lý do; tiêu đề nhắm vào bảng. Sửa theo ưu tiên 3.
4. **L08-1-05 đứng trước L08-1-06, Mạch dẫn dắt:** ví dụ Atari đứng trước định nghĩa, nên khung định nghĩa → ví dụ → phi ví dụ không hiện ra. Sửa bằng một dòng "Ví dụ: Atari" ở L08-1-06.
5. **L08-1-06, Hiểu trực quan thuật toán (đặc tả bài toán):** giả thiết Markov chỉ có trong hình; ký hiệu $p$ không gắn vào hình; $Q_\theta$ chưa giải thích. Sửa theo ưu tiên 4.
6. **L08-1-07, Mạch dẫn dắt:** "phi ví dụ" mà không nói vì sao vẫn dùng; thiếu α = 1/4; thiếu "mạng không tầng ẩn, trường hợp riêng của Bài 07"; quá một phần tử mới. Sửa theo ưu tiên 1.
7. **L08-1-07, Liên kết ví dụ–toán:** $\tau_k$ và ô viền của bảng $q_*$ không có chú giải; $\theta_a$ chưa được nói rõ là gì.
8. **L08-1-08, Liên kết ví dụ–toán:** sai ký hiệu (w, s, $\hat q$); $\Delta_*$ và "cả bốn" chưa định nghĩa; quy ước "Δ > 0 thì chọn nhanh" không ghi.
9. **L08-1-08, Trực quan hóa:** một phép so sánh có thể vẽ (hai tia so với $q_*$) lại chỉ viết bằng đại số.
10. **Chỗ chuyển từ L08-1-08 sang L08-1-09, Mạch dẫn dắt:** từ "chỉ luôn chậm hoặc luôn nhanh" nhảy sang ứng dụng mà không có câu kết luận nối về giới hạn Bài 07.
11. **L08-1-09, Ý đồ của mạch:** ứng dụng không có dòng kết quả; "mạng tích chập" chưa giải thích; chữ "Markov" không nối với giả thiết ở L08-1-06.
12. **L08-1-03, L08-1-04, Hiểu trực quan thuật toán:** "mạng mục tiêu" và "mục tiêu di động" không có chú thích; mục tiêu 4 phát biểu chung hơn kết quả thật.

## Câu hỏi cho tác giả

1. Ô xám "1 . 4" ở góc phải dưới mỗi trang là số trang của reveal.js. Đây có phải là "huy hiệu số" cần bỏ không? Nếu chỉ là phần tử điều hướng của khuôn trang thì không trừ điểm.
2. Luật sơ đồ neo đòi chuỗi tuyến tính "bài toán → thuật toán chính → cải tiến" (L08-6-01, và L08-1-04 làm theo). Vì thế giới hạn "một khung thiếu vận tốc" phải treo sau bộ tối ưu, dù nó là giới hạn của DQN trên Atari. Có được treo hộp này từ khối DQN không? Nếu không được thì chỉ đổi chữ thành "vẫn còn: …". Điểm này không tính vào điểm.
3. Cả bài đang đúng trần 72 trang. Một trang riêng cho "giới hạn Bài 07 trên xe đua" sẽ rõ hơn, nhưng phải gộp hoặc bỏ một trang ở mạch khác. Các đề xuất trên đã cố giữ nguyên số trang.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | 8: thấy được vì sao cần mạng và cần học ổn định, nhưng lý do bất ổn và lý do chọn xe đua cần kiến thức ngoài trang (L08-1-02, L08-1-07). |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: sơ đồ L08-1-04 nói được mỗi thành phần sửa giới hạn nào, nhưng "bán gradient" và "mạng mục tiêu" không kể được bằng lời, và đặc tả bài toán ở L08-1-06 còn rời rạc. |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: các trang đúng, nhưng có lệch trình tự (bốn khung, Atari trước định nghĩa) và chỗ chuyển đột ngột từ L08-1-08 sang L08-1-09, từ phi ví dụ sang chạy tay. |
| Trực quan hóa | 8 | 8: hình ở L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-09 mang ý chính, còn phép so sánh ở L08-1-08 chỉ viết bằng đại số. |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: Δ có dòng thay số từ $q_*$, nhưng ý 3 chưa làm đủ: $\Delta_*$, $\theta_a$, nhãn (2) và "bán" chưa có nghĩa trên trang, và ký hiệu w/θ lẫn lộn. |
| Cân bằng trực giác–chứng minh | 8 | 8: cỡ bảng và giới hạn biểu diễn có dòng tính, nhưng giới hạn ở L08-1-08 thiếu trực giác hình học và thiếu quy ước dấu. |
| Từ lý thuyết đến thuật toán | 8 | 8: sơ đồ L08-1-04 nối mỗi giới hạn với thành phần sửa nó, nhưng kết quả L08-1-08 chưa được nối tới nhu cầu cần tầng ẩn tự học đặc trưng. |
