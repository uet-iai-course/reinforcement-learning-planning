# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 16 trang (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15).
- Điểm: Ý đồ của mạch 2,0; Hiểu trực quan thuật toán 2,0; Mạch dẫn dắt 7,5; Trực quan hóa 2,0; Liên kết ví dụ–toán 2,0; Cân bằng trực giác–chứng minh 2,0; Từ lý thuyết đến thuật toán 2,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/2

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 2 — Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến (L08-2-00 … L08-2-15)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 07 dùng hàm tuyến tính trên đặc trưng do người thiết kế chọn. Mạch 1 đã cho thấy cách này không đủ khi quan sát lớn như ảnh Atari, và trên xe đua cũng không đạt được $\pi_*$. Vì vậy mạch này thay hàm tuyến tính bằng một mạng nơ-ron $Q_\theta$. Mạch đi qua bốn chặng:
- định nghĩa mạng Q và chỉ ra rằng hàm tuyến tính, bảng Q là trường hợp riêng (2-01 → 2-04);
- dựng hàm mất mát TD có dừng gradient ở mục tiêu (2-05 → 2-07);
- chạy Q-learning trực tuyến với mạng và thấy nó cho lại đúng số của Bài 07 (2-08 → 2-10);
- đo bằng số hai nguồn bất ổn: mục tiêu đi theo dự đoán và mẫu liền nhau ở Mát làm Nóng đổi sang nhanh (2-11 → 2-13).

Mạch kết bằng hai yêu cầu cho thuật toán sau: "trộn mẫu cũ" và "giữ mục tiêu cố định".

Sinh viên kể được ý đồ này. Chỗ hụt: hai khái niệm trung tâm của mạch, "mẫu liền nhau tương quan" và "mục tiêu di động", chỉ có tên và ví dụ. **Định nghĩa của hai khái niệm này không rút ra được từ trang chiếu (2-11, 2-12, 2-13).** Sinh viên phải tự đoán "tương quan" nghĩa là gì.

### 2. Các phương pháp

**Mạng Q (2-01 → 2-04)**
- **Ý tưởng:** một mạng nhận quan sát và một lần tính ra giá trị của mọi hành động; tầng ẩn tự học đặc trưng.
- **Cách làm:** quan sát đi qua tầng ẩn, tầng ẩn cho đặc trưng, tầng ra tuyến tính nhân đặc trưng với một hàng trọng số cho mỗi hành động. Trên xe đua, hai nơ-ron ReLU biến mức nóng thành chỉ thị Mát hoặc Nóng, nên tám tham số biểu diễn đúng $q_*$.
- **Vì sao giải được vấn đề:** đặc trưng không còn phải chọn tay. Hàm tuyến tính chỉ cho "luôn chậm" hoặc "luôn nhanh" (1-08), còn mạng có tầng ẩn biểu diễn được $\pi_*$ (2-02).
- **Khác hàm tuyến tính:** hàm tuyến tính là mạng không tầng ẩn với $x(o)$ cố định; bảng Q là trường hợp riêng với $x(o)=e_o$ (2-04).
- **Chỗ không rút ra được từ trang chiếu:**
  - 2-03 gắn nhãn "ví dụ" cho mạng nhận cặp $(o,a)$. Định nghĩa ở 2-01 lại đòi mạng nhận $o$ và cho vector mọi hành động. Sinh viên không biết mạng nhận cặp có phải mạng Q hay không.
  - 2-02 ghi "tầng ẩn: 4 tham số" nhưng không ghi bốn số đó (trọng số $-1, 1$; độ lệch $2, -1$).
  - Câu "tự học đặc trưng" ở 2-01 trong khi các tham số ở 2-02 là cho sẵn. Trang không nói đây là một bộ tham số mà mạng *có thể* học tới.

**Hàm mất mát TD với dừng gradient, bước bán gradient (2-05 → 2-07)**
- **Ý tưởng:** viết cập nhật Q-learning thành một bước hạ gradient của bình phương sai số giữa mục tiêu và dự đoán. Mục tiêu được coi là hằng.
- **Cách làm:** mỗi mẫu cho một mục tiêu (thưởng cộng chiết khấu nhân giá trị lớn nhất ở quan sát kế, bằng 0 nếu kết thúc) và một dự đoán (đầu ra của hành động đã chọn). Hàm mất mát lấy trung bình bình phương hiệu trên lô. Phép dừng gradient chặn đạo hàm đi qua mục tiêu, nên gradient chỉ còn "sai số TD nhân gradient của dự đoán".
- **Vì sao cần:** 2-07 cho thấy gradient đầy đủ còn làm giảm $Q_\theta(2,\mathrm{ch})$, dù mẫu chỉ chứa hành động nhanh. Dừng gradient giữ cập nhật chỉ ở nhánh của hành động đã làm.
- **Khác Bài 07:** đây là cùng cập nhật bán gradient, viết thành hàm mất mát để lan truyền ngược dùng được.
- **Chỗ không rút ra được từ trang chiếu:**
  - Câu "Lan truyền ngược cần hàm mất mát trên lô" (2-05) làm sinh viên hiểu sai rằng lan truyền ngược *đòi* lô. Thực ra lan truyền ngược chỉ cần một hàm mất mát vô hướng.
  - Ở 2-07, giá trị $\theta=(\tfrac58;\tfrac12)$ "sau hai chuyển đầu của lượt 1" chưa được tính trong mạch; phải đến 2-10 mới có.
  - Cũng ở 2-07, vì sao $\nabla y=(1;0)$ (tức là cực đại ở Nóng rơi vào hành động chậm vì $\tfrac54>1$) không được ghi.

**Q-learning trực tuyến với mạng (2-08 → 2-10)**
- **Ý tưởng:** học từng chuyển ngay khi thu được; mỗi chuyển là một lô một mẫu và một bước gradient.
- **Cách làm:**
  1. Chọn hành động ε-tham lam theo mạng.
  2. Thực hiện hành động, nhận thưởng, quan sát kế và các cờ.
  3. Tính mục tiêu bằng một lần tính xuôi trên quan sát kế; nếu kết thúc thì mục tiêu chỉ là thưởng.
  4. Gói chuyển thành lô một mẫu và đi một bước gradient.
  5. Lặp tới khi lượt kết thúc hoặc bị cắt ngắn.
- **Vì sao đáng chạy:** không tầng ẩn thì nó trùng Q-learning bán gradient Bài 07; sau lượt 1, $\theta=(\tfrac58;-5)$ (2-10). Đây là cách làm thô để làm lộ hai nguồn bất ổn.
- **Khác Bài 07:** theo 2-09, dòng được tô là chỗ khác Bài 07.
- **Chỗ không rút ra được từ trang chiếu:**
  - Dòng 2.3 khác Bài 07 ở đâu (2-09). Bài 07 cũng dùng mục tiêu cực đại; cái mới là mục tiêu tính bằng một lần tính xuôi của mạng và cập nhật gọi qua BƯỚC-GRADIENT trên lô, nhưng trang không nói vậy.
  - Vì sao ở $\tau_2$ hành động là nhanh, trong khi với $\theta=(\tfrac58;\tfrac12)$ tham lam ở Mát chọn chậm (2-10). Trang không nói các hành động được lấy theo lượt 1 cho sẵn.
  - Cột "$y(\tau_0)$ sau" để làm gì (2-10).
  - Cờ $U$ phục vụ tính chất nào (2-09); xe đua không có cắt ngắn.

**Hai nguồn bất ổn (2-11 → 2-13)**
- **Mục tiêu di động:** lặp riêng $\tau_0$; dự đoán tăng bao nhiêu thì mục tiêu tăng bấy nhiêu, $\delta$ giữ 2, $\theta_{\mathrm{nh}}$ tăng không chặn.
- **Mẫu liền nhau:** sáu chuyển liền ở Mát kéo $\theta_{\mathrm{nh}}$ từ $-5$ lên $1{,}01$. Vì $\theta_{\mathrm{nh}}$ dùng chung cho Mát và Nóng, ở Nóng tham lam chuyển sang nhanh. Với bảng Q, chỉ ô $(\mathrm M,\mathrm{nh})$ đổi.
- **Chỗ không rút ra được từ trang chiếu:**
  - Chữ "nên" trong "Mục tiêu của $\tau_0$ đổi sau mọi bước, nên lặp riêng chuyển này" (2-11) không cho lý do thật của việc lặp riêng, vốn là để tách riêng hiệu ứng này.
  - "$\theta_{\mathrm{nh}}$ tăng một nửa" (2-11) đọc được thành "tăng 50%". Đúng ra là tăng thêm $\tfrac12$.
  - Số $\tfrac{37}{16}$ ở 2-12 đến từ đâu.
  - Dải tô vàng trong hình 2-12 nghĩa là gì.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ hụt |
|---|---|---|
| $h(o)$, $Q_\theta(o,a)=u_a^\top h(o)$ (2-02) | $h$ biến mức nóng thành chỉ thị; $u_a$ là hàng trọng số của hành động $a$; tích vô hướng cho giá trị. Bảng dưới hình thay số cho Mát và Nóng. | Đủ. |
| $\theta_a^\top x(o)\overset{\theta=w}{=}w_a^\top x(s)$; $x(o)=e_o$ (2-04) | Mạng không tầng ẩn là tích trọng số với đặc trưng cố định; đặt đặc trưng bằng chỉ thị thì mỗi tham số là một ô bảng. | $e_o$ không được giải thích trên trang. Vế trái viết theo $o$, vế phải theo $s$, mà trang không nói "khi quan sát là trạng thái". **Không rút ra được từ trang chiếu (2-04).** |
| $y_i$, $q_i$, $L_B$ (2-05) | $R_i$: thưởng; $\gamma$: chiết khấu; $(1-Z_i)$: tắt phần tương lai khi kết thúc; cực đại: giá trị tốt nhất ở quan sát kế. $q_i$: đầu ra của hành động đã làm. $L_B$: trung bình bình phương hiệu; sg giữ mục tiêu là hằng. | $O'_i$ và cách viết $[\cdot]_{A_i}$ phải đoán (gợi ý duy nhất là "(2) qua đầu ra $A_i$" ở 2-06). Hệ số $\tfrac12$ không được giải thích. |
| $-\nabla_\theta L_B=\tfrac1{\lvert B\rvert}\sum\delta_i\nabla_\theta q_i$ (2-06) | Sai số TD nhân hướng làm tăng dự đoán của hành động đã làm; phần qua mục tiêu bằng 0. Trên $\tau_0$: $\delta=2$, $\nabla q=(0;1)$ (2-08). | Đủ. Mệnh đề (b) chưa có dòng chứng minh. |
| $\delta(\nabla q-\nabla y)$ (2-07) | Gradient đầy đủ trừ thêm phần đi qua mục tiêu, nên kéo nhánh chậm xuống. | Thiếu lý do cực đại rơi vào chậm. |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t o_t$ (2-10) | Chỉ tham số của hành động đã làm đổi, theo sai số nhân mức nóng. | Không ghi rằng đây là Mệnh đề (b) với $x(o)=o$; sinh viên tự nối. |
| $y=2+\theta_{\mathrm{nh}}$, $q=\theta_{\mathrm{nh}}$, $\delta=2$ (2-11) | Mục tiêu và dự đoán cùng chứa $\theta_{\mathrm{nh}}$, nên hiệu không đổi. | Đủ. |
| $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(\tfrac{37}{16}-\theta_{\mathrm{nh}})$ (2-12) | $\theta_{\mathrm{nh}}$ đuổi một mục tiêu cố định. | $\tfrac{37}{16}=2+\tfrac12\cdot\tfrac58$, chỉ đúng khi $\theta_{\mathrm{nh}}\le\tfrac58$; trang không ghi. **Không rút ra được từ trang chiếu (2-12).** |

## Kiểm trình tự NT-RL-14 cho Bài 08 theo mười bước

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-05, 1-06 | Đúng vị trí. |
| 2. Ví dụ | L08-1-07, 1-08 | Đúng; xe đua là ví dụ chung, $\gamma=\tfrac12$, $Q_\theta(o,a)=o\,\theta_a$. |
| 3. Ứng dụng thực tế có nguồn | L08-1-09 | Đúng; Mnih và cộng sự (2015). |
| 4. Tính chất của bài toán | **Mạch 2**: 2-11, 2-12, 2-13 (đo bằng cách làm thô 2-08 → 2-10) | Đúng vị trí trong bài. Lệch bên trong mạch, nêu ở dưới. |
| 5. Ý tưởng thuật toán + một cập nhật tính tay | L08-3-08 | Có. Các định nghĩa thành phần và mệnh đề mẫu cũ (3-01 → 3-07) đứng trước ý tưởng (ngoài phạm vi chấm). |
| 6. "Thuật toán." listing, hàm con có tên | L08-3-09, 3-10 | Có. |
| 7. Chạy tay hiện dần ngay sau | L08-3-11 | Có. |
| 8. Cài đặt (không mã) | L08-3-13 | Có; 3-12 (trường hợp riêng) chen giữa. |
| 9. Đánh giá | L08-3-14 → 3-19 | Có cấu hình, chi phí, phép thử loại bỏ, bộ ba bất ổn, phản ví dụ hai trạng thái. |
| 10. Cải tiến → bài tập | Mạch 4, mạch 5; bài tập tổng hợp có lời giải ở 5-08 | Có. Giới hạn mở mạch 5 (5-01) không nêu bằng một con số (ngoài phạm vi chấm). |

Chỗ lệch trình tự **trong mạch 2**, tính vào "Mạch dẫn dắt":
1. **2-07 dùng kết quả của lượt chạy tay 2-10 trước khi có ý tưởng và listing.** Giá trị $\theta=(\tfrac58;\tfrac12)$ "sau hai chuyển đầu của lượt 1" thuộc bước 7 của cách làm thô, nhưng hiện ở trước bước 5.
2. **Bộ khung khái niệm bị cắt ở hai khái niệm tính chất.** "Mục tiêu di động" và "mẫu liền nhau tương quan" là chính bước 4, nhưng không có định nghĩa, không có phi ví dụ đúng nghĩa, không có liên hệ thực tế.
3. **2-03: ví dụ mâu thuẫn với định nghĩa** ngay ở khái niệm đầu tiên.
4. **Chuyển 2-10 → 2-11 thiếu cầu nối.** Cột "$y(\tau_0)$ sau" ở 2-10 chính là phép đo mục tiêu di động trên lượt thật, nhưng không được gọi tên. Vì thế 2-11 mở bằng "Mục tiêu của $\tau_0$ đổi sau mọi bước" như một khẳng định mới.

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Tình trạng |
|---|---|
| Dòng khóa 2-00 nêu kiến thức thu được | Đạt (5 cụm). Cụm cuối "mẫu liền nhau và mục tiêu di động đã có ở Bài 07" chỉ nói chúng đã có, chưa nói chúng gây bất ổn. Nên sửa thành "mẫu liền nhau và mục tiêu di động làm học trực tuyến bất ổn, cả với hàm tuyến tính". |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | **Mạng Q:** có định nghĩa, ví dụ, tính chất; phi ví dụ đúng ($\hat v$) nhưng nhãn "ví dụ" sai chỗ; thiếu liên hệ thực tế trong mạch. **Hàm mất mát TD:** không có nhãn "Định nghĩa."; phi ví dụ (gradient đầy đủ, 2-07) có nhưng mang nhãn "Ví dụ"; thiếu liên hệ thực tế. **Hai nguồn bất ổn:** thiếu định nghĩa, phi ví dụ, liên hệ thực tế. |
| "Trường hợp riêng" | Đạt ở 2-00, 2-04, 2-06(b). |
| Câu đủ nghĩa, không cụm cụt | Còn ở: 2-05 câu đầu (sai ý), 2-11 "nên lặp riêng" và "tăng một nửa", 2-09 "Dòng tô: chỗ khác Bài 07", nhãn hình 2-07 "bước học chưa nhân". |
| Không mã nội bộ, huy hiệu số | Đạt. |
| Tên giải thích ở lần đầu | Thiếu ở: ReLU (2-02), $e_o$ (2-04), $O'_i$ và $[\cdot]_{A_i}$ (2-05), "khả vi hầu khắp nơi" (2-01; không nói để làm gì). |
| Ranh giới Bài 06–07 và Bài 09 | Đạt; không định nghĩa lại, không nhắc DQN kép. |
| Giả thiết đúng như ghi chú | Đạt; mạch không khẳng định hội tụ. |
| Câu hỏi và bài tập | Có "Câu hỏi:" (2-14) và trang bài tập (2-15), lời giải không trên trang. 2-15 không ghi số bài của ghi chú, khác cách ghi ở mạch 3–5. |

## Đề xuất theo thứ tự ưu tiên

Deck đang ở đúng trần: 10 + 16 + 22 + 8 + 9 + 7 = 72 trang. Vì vậy mọi đề xuất dưới đây sửa trong trang hoặc thay chữ, không thêm trang.

### Ưu tiên 1: những chỗ làm sinh viên không kể lại được

**(a) 2-03: sửa ví dụ và phi ví dụ cho khớp định nghĩa.**
- Ô trái, nhãn "Ví dụ.": mạng nhận $o$=Mát, *một lần tính* ra vector $(\tfrac{11}4;\tfrac72)$, khối cực đại cho $\tfrac72$, chú thích "một lần tính".
- Ô phải: giữ $\hat v(o,\theta)$, ghi rõ "thiếu đúng một thuộc tính: không cho giá trị từng hành động".
- Mạng nhận cặp chuyển thành một dòng "Nhận xét." dưới hình: "Mạng nhận cặp $(o,a)$ cũng xấp xỉ giá trị hành động nhưng cần $\lvert\mathcal A\rvert$ lần tính cho phép cực đại."

Số âm tiết gần như giữ nguyên.

**(b) 2-11 và 2-12: thêm định nghĩa và phi ví dụ cho hai nguồn bất ổn, thay cho câu mở trang.**
- 2-11, thay câu "Mục tiêu của $\tau_0$ đổi sau mọi bước, nên lặp riêng…" bằng:
  - "Định nghĩa. Mục tiêu di động: mục tiêu và dự đoán dùng chung tham số, nên bước học dự đoán cũng đổi mục tiêu."
  - Thêm một dòng phi ví dụ: "Với bảng Q, $y(\tau_0)=2$ giữ yên: $\tau_0$ chỉ đổi ô $(\mathrm M,\mathrm{nh})$, mục tiêu dùng ô $(\mathrm N,\cdot)$." Phi ví dụ này vi phạm đúng thuộc tính "dùng chung tham số".
  - Sửa "tăng một nửa" thành "tăng thêm $\tfrac12$".
  - Để bù chữ: bỏ nhãn hình dài "chuyển lặp lại: (Mát, nhanh, 2, Nóng)" vì tiêu đề hoặc câu định nghĩa đã nêu $\tau_0$. Trang hiện ước khoảng 44 âm tiết, đã vượt trần 40.
- 2-12, thay câu mở bằng:
  - "Định nghĩa. Mẫu liền nhau tương quan: các chuyển cập nhật liên tiếp cùng một vùng quan sát, nên nhiều bước gradient liền cùng hướng."
  - Phi ví dụ dùng lại số đã có: "Lượt 1 xen Mát và Nóng: $\tau_3$ kéo $\theta_{\mathrm{nh}}$ về $-5$ (bảng chạy tay)."
  - Thêm điều kiện cho số $\tfrac{37}{16}$: "Khi $\theta_{\mathrm{nh}}\le\tfrac58$: $y=2+\tfrac12\cdot\tfrac58=\tfrac{37}{16}$."
  - Gán nhãn cho dải vàng: "$\theta_{\mathrm{nh}}>\theta_{\mathrm{ch}}$: tham lam chọn nhanh ở cả Mát và Nóng".
  - Thêm hai chú thích nhỏ ở điểm đỏ: "Mát: nhanh đúng ($\tfrac72>\tfrac{11}4$)", "Nóng: nhanh sai ($-10$)". Sinh viên thấy cùng một tham số làm đúng ở trạng thái này và sai ở trạng thái kia.

**(c) 2-07: bỏ phụ thuộc ngược.** Chọn một trong hai cách:
- Sửa câu ví dụ thành "$\theta=(\tfrac58;\tfrac12)$ là tham số của Bài 07 sau $\tau_0,\tau_1$; bảng chạy tay sau sẽ tính lại", rồi thêm "ở Nóng cực đại là chậm vì $\tfrac54>1$" cạnh $\nabla y=(1;0)$.
- Đổi sang $\tau_1$ từ $\theta=(0;\tfrac12)$, là kết quả cập nhật $\tau_0$ đã tính ở 2-08. Khi đó phải đưa 2-07 ra sau 2-08. Cực đại ở Mát là nhanh, nên $\nabla y=(0;\tfrac12)$, $\nabla q=(2;0)$, $\delta=\tfrac54$; bán gradient cho $(\tfrac52;0)$, gradient đầy đủ cho $(\tfrac52;-\tfrac58)$.

Nên chọn cách thứ nhất vì giữ được thứ tự "hàm mất mát → ý tưởng → listing".

**(d) 2-10: gọi tên cột cuối và cách chọn hành động.**
- Thay câu kết bằng hai dòng ngắn:
  - "Hành động lấy theo lượt 1; ở $\tau_2$ ε-tham lam chọn khám phá."
  - "Cột cuối: mục tiêu của $\tau_0$ tính lại bằng $\theta$ mới. $\tau_0$ không được học lại mà mục tiêu vẫn đổi: 2 → $\tfrac52$ → $\tfrac{21}8$ → $\tfrac{97}{32}$ → $\tfrac{21}8$."
- Câu "trùng kết quả Bài 07" chuyển thành chú thích dưới ô $(\tfrac58;-5)$.
- Tô cột cuối màu tím của mục tiêu.

Đây là cầu nối tự nhiên sang 2-11.

**(e) 2-05: sửa câu sai ý và gánh nặng phần tử mới.**
- Thay câu đầu bằng: "Lan truyền ngược (backpropagation) cần một hàm mất mát vô hướng; viết trên lô (minibatch) $B$ để dùng cho cả lô một mẫu và lô nhiều mẫu."
- Trang đang đưa vào cùng lúc lô, sg, $Z$, cách viết $[\cdot]_{A_i}$. Nên chuyển $Z$ thành dòng "Nhắc lại:" hoặc để định nghĩa ở 2-09 (2-09 đã có câu về $Z$).
- Thêm hình sơ đồ hai đường cùng một khối "mạng $\theta$":
  - đường dưới: $(O_i,A_i)$ → mạng → $q_i$, có mũi tên gradient đỏ chạy ngược về $\theta$;
  - đường trên: $(R_i,O'_i,Z_i)$ → *cùng* mạng → $y_i$; mũi tên ngược bị chặn bởi một vạch "sg".
- Hình này cho thấy sg làm gì. Nó cũng gieo sẵn mầm "mục tiêu di động" (hai đường chung $\theta$), dùng lại được ở 2-11 và ở mạch 3 khi khối trên đổi thành $\theta^-$.

### Ưu tiên 2: trực quan hóa quá trình và tính chất

**(f) 2-08: vẽ vòng học từng chuyển thay câu chi phí.**
- Hình một hàng: $\tau_0$ → "tính xuôi trên $O_t$: $q=0$" và "tính xuôi trên $O_{t+1}$: $y=2$" → "$\delta=2$" → "lan truyền ngược: $-\nabla L=(0;2)$" → "$\theta=(0;\tfrac12)$" → mũi tên vòng về "chuyển kế".
- Hai ô tính xuôi tô cùng màu, chú thích "hai lần tính xuôi, một lần ngược".
- Câu chữ "Mỗi chuyển tốn…" bỏ đi.

**(g) 2-09: nói rõ dòng tô khác gì và cờ $U$ để làm gì.**
- "Dòng tô: mục tiêu là một lần tính xuôi của mạng trên $O_{t+1}$; cập nhật là bước gradient trên lô một mẫu."
- "$U$: cờ cắt ngắn (hết giờ), chỉ dừng lượt; mục tiêu vẫn bootstrap. Xe đua không cắt ngắn."

**(h) 2-13: biến bảng thành hình tổng kết.**
- Hai ô nhỏ: thu nhỏ biểu đồ 2-11 (hai đường song song, $\delta=2$) và biểu đồ 2-12 (đường $\theta_{\mathrm{nh}}$ vượt vạch $\tfrac58$). Mỗi ô có mũi tên tới hộp "Điều cần thêm": "trộn mẫu cũ", "giữ mục tiêu cố định".
- Thêm một dòng nối với bộ ba bất ổn: "Mục tiêu di động: bootstrap cộng $\theta$ chung; mẫu liền nhau: dữ liệu do chính sách hiện hành sinh ra."
- Thêm một dòng liên hệ thực tế: "Trên Atari, các khung liền nhau gần như trùng nhau, nên dòng mẫu trực tuyến tương quan mạnh."

### Ưu tiên 3: tinh chỉnh

- **2-01:** thay "khả vi hầu khắp nơi" bằng "khả vi hầu khắp nơi, để lan truyền ngược được". Thêm liên hệ thực tế: "Trên Atari, tầng ẩn là mạng tích chập trên bốn khung $84\times84$ (Mnih và cộng sự, 2015)."
- **2-02:**
  - Sửa "Ví dụ." thành "Ví dụ. Một bộ tham số mạng có thể học tới:".
  - Ghi bốn tham số tầng ẩn trên cạnh: $-1$ và $2$ cho nơ-ron trên, $1$ và $-1$ cho nơ-ron dưới.
  - "ReLU: $\max(0;\cdot)$".
  - Trang ước khoảng 40 âm tiết, sát trần. Bỏ nhãn "số trên cạnh: trọng số" nếu cần.
- **2-04:** "$x(o)=e_o$, vector chỉ thị của $o$". Bỏ vế "$\overset{\theta=w}{=}w_a^\top x(s)$", thay bằng chữ trong Hệ quả: "trùng $\hat q(s,a,w)$ của Bài 07 khi quan sát là trạng thái".
- **2-06(b):** dòng chứng minh không cần thêm hiển thị. Ở 2-10, ghi cạnh công thức cập nhật: "Mệnh đề (b) với $x(o)=o$: $\nabla_\theta q=o$ ở khối $A_t$".
- **2-14:** thêm kết luận trả lời đúng câu tiêu đề: "Giảm $\alpha$ chỉ làm cả hai tăng chậm hơn; $\delta$ vẫn 2, nên không bỏ được mục tiêu di động."
- **2-15:** ghi "Bài tập 08.x của ghi chú bài giảng" như mạch 3–5 (bảng ở 6-05 xếp 08.1–08.3 cho mạch 2).
- **Lặp số $\tau_0$:** $\tau_0$ được tính ở 2-06, 2-08, 2-10. Ở 2-08 nên viết "$\delta=2$ như trang trước" để thấy đây là một phép tính nối tiếp, không phải ba phép tính rời.

## Điểm trừ theo tiêu chí

| Tiêu chí | Điểm trừ (mã trang) | Cách sửa |
|---|---|---|
| Ý đồ của mạch | 2-11, 2-12, 2-13: hai nguồn bất ổn không có định nghĩa, nên lời kể lại dựa vào hiểu biết ngoài trang. | Đề xuất (b), (h). |
| Hiểu trực quan thuật toán | 2-09: dòng tô không nói khác gì Bài 07; cờ $U$ không có vai trò. 2-10: cách chọn hành động và cột $y(\tau_0)$ không được giải thích. 2-05: câu đầu gây hiểu sai. | (d), (e), (g). |
| Mạch dẫn dắt | **Lệch NT-RL-14:** 2-07 dùng $\theta$ của lượt chạy tay 2-10 trước ý tưởng và listing. 2-03 mâu thuẫn với định nghĩa. Bước 4 (hai tính chất) thiếu khung định nghĩa và phi ví dụ. 2-10 → 2-11 thiếu cầu nối. 2-11 "nên lặp riêng" thiếu lý do. | (a), (b), (c), (d). |
| Trực quan hóa | 2-05 (sg) và 2-08 (vòng học từng chuyển) là quá trình viết bằng chữ. 2-13 là bảng chữ. Dải vàng ở 2-12 không có nhãn. | (e), (f), (h), (b). |
| Liên kết ví dụ–toán | 2-04: $e_o$ và việc trộn $o$ với $s$. 2-12: $\tfrac{37}{16}$ không có đường tính. 2-07: cực đại rơi vào chậm không được ghi. | (b), (c), tinh chỉnh 2-04. |
| Cân bằng trực giác–chứng minh | 2-06(b): "trường hợp riêng" không có dòng chứng minh trên trang. | Tinh chỉnh 2-06(b). |
| Từ lý thuyết đến thuật toán | 2-09: cờ $U$ (dòng 2.2, 2.5) không gắn với tính chất hay mục tiêu con nào của mạch. | (g). |

Mật độ (ước lượng tay, nên kiểm lại bằng `deck_lint.py`): 2-11 khoảng 44 âm tiết, vượt trần 40; 2-02 khoảng 40, sát trần. 2-05 đưa vào hơn một phần tử mới (lô, sg, $Z$). Đề xuất (b), (e) và tinh chỉnh 2-02 đã xử lý cả ba chỗ.

## Câu hỏi cho tác giả

1. **Nhãn "phi ví dụ" trong hình (2-03) và trong chữ (3-02).** "Phi ví dụ" không có trong danh sách nhãn được phép, nhưng yêu cầu của tác giả lại đòi phi ví dụ cho mỗi khái niệm. Tác giả muốn coi "Phi ví dụ:" là nhãn hợp lệ, hay viết phi ví dụ thành câu thường sau "Ví dụ."? Mạch này không bị trừ điểm vì việc đó.
2. **Độ dài của cách làm thô.** Theo NT-RL-14, cách làm thô đi vòng rút gọn với "một bước chạy tay", còn 2-10 chạy đủ bốn hàng. Bốn hàng là cần: chúng tái tạo $\theta=(\tfrac58;-5)$ của Bài 07 và nuôi số cho 2-12 cùng mạch 3. Tác giả xác nhận giữ bốn hàng được không? Báo cáo không trừ điểm chỗ này.
3. **Deck đang ở đúng 72 trang.** Nếu tác giả muốn tách 2-05 thành hai trang (hàm mất mát và sg) thay vì chuyển $Z$ đi, phải gộp một trang khác. Trang có thể gộp là 2-13 vào cuối 2-12, nhưng như vậy mất trạm dừng của mạch. Tác giả ưu tiên phương án nào?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: thấy rõ vì sao cần (Nóng thành nhanh, $\theta_{\mathrm{nh}}$ không chặn) và có trạm dừng 2-13, nhưng định nghĩa hai nguồn bất ổn phải lấy từ ngoài trang (2-11, 2-12). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được ý tưởng, các bước và lý do dùng bán gradient, nhưng dòng tô 2-09, cách chọn hành động và cột $y(\tau_0)$ ở 2-10 còn phải đoán. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng, nhưng 2-07 dùng số của 2-10 trước listing (lệch NT-RL-14), 2-03 mâu thuẫn với định nghĩa, và chỗ chuyển 2-10 → 2-11 đột ngột. |
| Trực quan hóa | 8 | Mốc 8: hình 2-02, 2-07, 2-11, 2-12 mang ý chính, nhưng sg (2-05), vòng học từng chuyển (2-08) và tổng kết (2-13) còn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: hầu hết công thức có dòng thay số từ xe đua, còn $e_o$ và $o$ lẫn $s$ (2-04), $\tfrac{37}{16}$ (2-12) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Mệnh đề 2-06(a) và tính chất ở 2-11 có cả dòng chứng minh lẫn trực giác bằng hình, riêng 2-06(b) thiếu dòng chứng minh trên trang. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mục tiêu, BƯỚC-GRADIENT và lô một mẫu gắn với 2-05, 2-06, 2-08, còn cờ $U$ ở 2-09 không gắn với tính chất nào. |
