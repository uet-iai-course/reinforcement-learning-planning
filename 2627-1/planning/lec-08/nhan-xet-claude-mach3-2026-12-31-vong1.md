# Nhận xét của Claude CLI (thay Codex): mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 22 trang (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-04, L08-3-05, L08-3-06, L08-3-07, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-17, L08-3-18, L08-3-19, L08-3-20, L08-3-21).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "DQN: bộ nhớ phát lại và mạng mục tiêu" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/3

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
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-04, L08-3-05, L08-3-06, L08-3-07, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-17, L08-3-18, L08-3-19, L08-3-20, L08-3-21), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Đã đọc đủ 22 trang và hai tệp văn bản. Báo cáo đầy đủ ở dưới.

---

# Nhận xét mạch 3: "DQN: bộ nhớ phát lại và mạng mục tiêu" (L08-3-00 … L08-3-21)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch trước cho thấy Q-learning trực tuyến chạy với mạng Q có hai nguồn bất ổn, đo được trên xe đua. Thứ nhất, sáu chuyển liền nhau ở Mát làm trạng thái Nóng đổi sang chọn nhanh. Thứ hai, $\delta(\tau_0)$ giữ nguyên bằng 2 vì mục tiêu và dự đoán dùng chung $\theta$. Mạch này thêm hai cơ chế, mỗi cơ chế chữa một nguồn: bộ nhớ phát lại cùng lô rút đều để trộn mẫu cũ, và mạng mục tiêu $\theta^-$ để giữ mục tiêu đứng yên trong $C$ bước. Hai cơ chế ghép thành DQN, được chạy tay trên lượt 1 và được chỉ ra là tổng quát hơn Q-learning trực tuyến. Mạch kết thúc bằng phép đánh giá: kết quả trên Atari, phép thử loại bỏ, và giới hạn. Bộ ba bất ổn vẫn đủ ba yếu tố, và mạng mục tiêu chỉ làm phản ví dụ hai trạng thái phân kỳ chậm hơn chứ không ngăn được.

Phần ý đồ tôi kể lại được từ L08-3-00, từ phụ đề của L08-3-01 và L08-3-03, và từ những gì đã học ở mạch 2. Mạch thiếu một trạm dừng ở cuối để nói gọn DQN đã chữa được gì và chưa chữa được gì.

### 2. Từng phương pháp

**Bộ nhớ phát lại và lô rút đều (L08-3-01, L08-3-02)**
- *Ý tưởng:* giữ $N$ chuyển gần nhất, mỗi bước học rút đều một lô thay vì chỉ học chuyển vừa thu.
- *Các bước:* mỗi chuyển mới được ghi vào bộ đệm vòng. Bộ đệm đầy thì ghi đè lên mẫu cũ nhất. Khi học, chọn ngẫu nhiên $|B|$ vị trí khác nhau, mọi vị trí có cùng khả năng.
- *Vì sao giải được:* với $N=4$ và $|B|=2$, tỉ lệ lô gồm hai chuyển kề nhau giảm từ 1 xuống 3/6. Lô rút đều còn lấy được mẫu Quá nhiệt cũ, nhờ vậy Nóng quay về chậm ($\theta_{\mathrm{nh}}=-111/64$). Lô gồm hai chuyển mới nhất thì giữ Nóng ở nhanh.
- *Khác cách làm thô:* dùng lại mẫu cũ và học trên lô nhiều mẫu.
- *Chỗ không rút ra được từ trang chiếu (L08-3-02):* trang không nói chuyển (N, nhanh, −10, Q) "của lượt trước" từ đâu ra. Lượt 1 là lượt đầu tiên, nên trước nó không có lượt nào. Trang cũng không nói $\theta=(5/8;33/32)$ là hàng $\tau_2$ trong bảng chạy tay của mạch 2.

**Mạng mục tiêu (L08-3-03 … L08-3-05)**
- *Ý tưởng:* tính mục tiêu bằng một bản sao $\theta^-$ được giữ yên, và chỉ chép $\theta$ sang $\theta^-$ mỗi $C$ bước tối ưu.
- *Vì sao giải được:* mục tiêu đứng yên thì mỗi bước học làm khoảng cách tới mục tiêu nhân với $1-\alpha$. Trên $\tau_0$, sai số giảm $2\to3/2\to9/8$, còn cách làm thô giữ nguyên 2.
- *Khác cách làm thô:* $C=1$ chính là không có mạng mục tiêu.
- *Chỗ không rút ra được từ trang chiếu (L08-3-03):* hình dùng "bước tối ưu $k_{\mathrm{opt}}$" và "mạng trực tuyến" mà chưa giải thích. Đến L08-3-08 mới biết $k_{\mathrm{opt}}$ đếm bước tối ưu, khác $t$ đếm bước môi trường. Tên "mạng trực tuyến" thì không trang nào định nghĩa.

**Mệnh đề về mẫu cũ (L08-3-06, L08-3-07)**
- *Điều kể lại được:* kỳ vọng của mục tiêu theo một cặp $(o,a)$ chỉ phụ thuộc môi trường, không phụ thuộc chính sách đã ghi mẫu. Vì vậy không cần tỉ số lấy mẫu quan trọng.
- *Không rút ra được từ trang chiếu (L08-3-06):* ba điều.
  - Cụm "$A_i$ chọn từ lịch sử, ngẫu nhiên riêng" nghĩa là gì.
  - Kỳ vọng ở vế trái lấy theo nguồn ngẫu nhiên nào.
  - Vì sao phép cực đại quan trọng, tức là mục tiêu không cần hành động kế tiếp đã ghi. Ý này chỉ có ở bảng Tổng kết L08-6-02, không có trong mạch 3.
- *Không rút ra được từ trang chiếu (L08-3-07):* vì sao kết luận chỉ "gần đúng" với mẫu ghi trước lần đồng bộ gần nhất.
- *Không rút ra được từ trang chiếu (L08-3-06 so với L08-3-17):* L08-3-06 viết "vế phải không chứa hành vi", còn L08-3-17 lại xếp "mẫu cũ" vào yếu tố khác chính sách. Đọc hai trang, tôi thấy chúng mâu thuẫn và không tự gỡ được.

**DQN (L08-3-08 … L08-3-11)**
- *Ý tưởng:* gồm hai vòng. Vòng thu thập chạy ε-tham lam theo $\theta$ và ghi mẫu vào bộ nhớ. Vòng tối ưu rút lô, tính mục tiêu bằng $\theta^-$, đi một bước gradient trên $\theta$, và chép sang $\theta^-$ mỗi $C$ bước tối ưu.
- *Các bước bằng lời:* chọn hành động, thực hiện và ghi mẫu. Nếu lượt kết thúc hoặc bị cắt ngắn thì bắt đầu lượt mới. Khi bộ nhớ đã đủ $N_{\mathrm{start}}$ mẫu và cứ mỗi $F$ bước môi trường: rút lô, tính mục tiêu, cập nhật $\theta$, tăng bộ đếm, rồi kiểm tra có đến lúc đồng bộ chưa.
- *Vì sao giải được:* lô rút đều chữa nguồn mẫu liền nhau; $\theta^-$ chữa nguồn mục tiêu di động. Hai ý này khớp với các dòng được tô trong listing.
- *Không rút ra được từ trang chiếu (L08-3-09, L08-3-14):* vì sao phải chờ $N_{\mathrm{start}}$ mẫu rồi mới học, và vì sao chỉ học mỗi $F$ bước. Trang Atari chỉ gợi qua con số "mỗi mẫu được rút trung bình 8 lần".
- *Không rút ra được từ trang chiếu (L08-3-11):* ba điều.
  - Các lô $\{\tau_1,\tau_2\}$, $\{\tau_0,\tau_3\}$ được chọn sẵn hay rút ngẫu nhiên.
  - Vì sao ở $t=1$ chưa tối ưu. Lý do là $|\mathcal D|=1<N_{\mathrm{start}}$, nhưng sinh viên phải tự dò lại dòng 2.4.
  - Kết quả "cùng chọn chậm" là thành công hay thất bại. Câu hỏi ở L08-1-08 đã cho thấy mạng không tầng ẩn không biểu diễn được $\pi_*$, nhưng trang không nhắc lại.

**Trường hợp riêng (L08-3-12):** bộ nhớ một ô, lô một mẫu, $C=1$ thì DQN trở về Q-learning trực tuyến và cho lại $\theta=(5/8;-5)$. Kể lại được.

**Cài đặt, Atari, phép thử loại bỏ (L08-3-13 … L08-3-16)**
- *Không rút ra được từ trang chiếu (L08-3-13):* tên `gather` chưa được giải thích.
- *Không rút ra được từ trang chiếu (L08-3-16):* "ba bước học" nghĩa là gì.
- *Không rút ra được từ trang chiếu (L08-3-15):* vì sao điểm 0 ở Montezuma's Revenge đáng được nêu.

**Phản ví dụ hai trạng thái (L08-3-18, L08-3-19)**
- *Kể lại được:* trong một chu kỳ, mục tiêu $2\gamma w^-$ đứng yên và $w$ tiến dần về nó. Đồng bộ đẩy mục tiêu lên, nên mỗi chu kỳ $w$ bị nhân với $\kappa_C>1$ khi $\gamma>\tfrac12$.
- *Không rút ra được từ trang chiếu (L08-3-18):* vì sao "chỉ cập nhật $s_1$", và đó chính là yếu tố khác chính sách của bộ ba bất ổn.

### 3. Từng công thức chính

**Công thức mục tiêu (L08-3-05).**
- $R_i$ là thưởng của chuyển.
- $\gamma$ là hệ số chiết khấu, đã học từ trước.
- $(1-Z_i)$ tắt phần tương lai khi lượt kết thúc; cờ cắt ngắn $U$ không tắt.
- $\max_{a'}Q_{\theta^-}(O'_i,a')$ là giá trị tốt nhất ở quan sát kế, đọc từ mạng mục tiêu.
- Có dòng thay số: $\tau_0$ cho $y=2$, $\tau_3$ cho $y=-10$.
- Kể lại được. Riêng chỗ thay $\theta$ bằng $\theta^-$, so với công thức ở L08-2-05, chưa được tô nổi lên.

**Phép co trong ví dụ $\tau_0$ (L08-3-04):** $2-\theta'_{\mathrm{nh}}=(1-\tfrac14)(2-\theta_{\mathrm{nh}})$.
- Số 2 là mục tiêu đứng yên, $\tfrac14$ là bước học $\alpha$.
- Khoảng cách tới mục tiêu nhân $\tfrac34$ mỗi bước, khớp với hình.
- Trang chưa nói vì sao dự đoán ở đây bằng chính $\theta_{\mathrm{nh}}$: lý do là $o=1$ ở Mát.

**Cập nhật trên lô (L08-3-02, L08-3-08).**
- $\delta$ là mục tiêu trừ dự đoán; $o$ là gradient theo tọa độ của hành động đã chọn; có dòng thay số.
- Hệ số $\tfrac12$ trong $\tfrac14\cdot\tfrac12$ chính là $1/|B|$ nhưng không được ghi chú. Ghi chú này chỉ xuất hiện ở lời giải L08-5-08.

**Kỳ vọng của mục tiêu (L08-3-06).**
- Vế phải đọc được: trung bình theo môi trường của thưởng cộng giá trị tốt nhất ở quan sát kế.
- Vế trái không kể lại được. Nó lấy trung bình theo phép rút từ bộ nhớ hay theo cả lịch sử? Trang không có dòng thay số trên xe đua. **Không rút ra được từ trang chiếu (L08-3-06).**

**Hệ số chu kỳ $\kappa_C$ (L08-3-18, L08-3-19).**
- (1) $2\gamma$ là hệ số của mục tiêu.
- (2) $(2\gamma-1)(1-\alpha)^C$ là phần khoảng cách chưa thu hẹp sau $C$ bước.
- Có dòng thay số $\kappa_2=39/32$ và bảng so với trường hợp không có mạng mục tiêu. Kể lại được.

---

## Kiểm trình tự NT-RL-14 (mười bước, cho cả bài)

| Bước | Trang | Trạng thái |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Có |
| 2. Ví dụ chung (xe đua, $\gamma=\tfrac12$, quan sát là mức nóng, mạng không tầng ẩn) | L08-1-07, L08-2-04 | Có; $\alpha=\tfrac14$ đến L08-2-08 mới xuất hiện |
| 3. Ứng dụng có nguồn | L08-1-09 (Mnih và cộng sự, 2015) | Có |
| 4. Tính chất của bài toán (mẫu liền nhau, mục tiêu di động, đo bằng số) | L08-2-11 … L08-2-13 | Có |
| 5. Ý tưởng kèm một cập nhật tính tay | L08-3-08 | Có, nhưng đứng sau một mệnh đề đánh giá (L08-3-06, L08-3-07) |
| 6. Listing chia hàm con có tên | L08-3-09, L08-3-10 | Có |
| 7. Chạy tay hiện dần | L08-3-11 (5 lượt bấm) | Có |
| 8. Cài đặt, không có đoạn mã | L08-3-13 | Có; còn tên API (`gather`, `torch.no_grad()`) |
| 9. Đánh giá: điểm bất động và hội tụ, chệch–phương sai, chi phí | Hội tụ: L08-3-17 … L08-3-19; chi phí: L08-3-15; phép thử loại bỏ: L08-3-16 | **Thiếu chệch–phương sai.** Chệch dương của phép cực đại chỉ nằm ở "Lưu ý" trên trang tài liệu tham khảo L08-6-06 |
| 10. Cải tiến, rồi bài tập | Mạch 4 và mạch 5 đi vòng rút gọn; Câu hỏi L08-3-20; Bài tập L08-3-21; bài tổng hợp có Lời giải ở L08-5-08 | Có |

**Điểm trừ "Mạch dẫn dắt" do lệch trình tự:**
- **L08-3-06, L08-3-07:** mệnh đề "mẫu cũ dùng được" là tính chất của thuật toán (điều kiện để điểm bất động không phụ thuộc hành vi), tức thuộc bước 9. Đặt nó trước ý tưởng thì đứt mạch đi từ định nghĩa mạng mục tiêu sang ý tưởng DQN. Đặt sau chạy tay thì minh họa được ngay trên trường hợp $\tau_0$ được dùng lại ở $t=4$.
- **L08-3-05 đặt sau L08-3-04:** L08-3-04 đã tính mục tiêu bằng $\theta^-=0$, đến L08-3-05 mới viết công thức.
- **Bước 9 thiếu chệch–phương sai** trong mạch.
- **L08-3-14** (cấu hình Atari) đứng giữa Cài đặt và Đánh giá nhưng không đẩy câu hỏi nào của mạch. Trang được biện minh vì là liên hệ thực tế cho $N$ và $C$, nhưng chưa có câu nối.

## Kiểm các yêu cầu khác của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Dòng khóa ở trang tiêu đề mạch là kiến thức thu được | Đạt (L08-3-00, 5 cụm). Riêng chữ "nhãn" chưa định nghĩa, xem mục V9 |
| Khung khái niệm cho bộ nhớ phát lại | Định nghĩa (L08-3-01), ví dụ và phi ví dụ (L08-3-02), tính chất (L08-3-01, L08-3-06), thực tế (L08-3-14): đủ |
| Khung khái niệm cho mạng mục tiêu | Định nghĩa (L08-3-03), ví dụ (L08-3-04). Phi ví dụ "mạng nhỏ hơn" (L08-3-04) đúng là vi phạm một thuộc tính (cùng kiến trúc) nhưng không gắn nhãn. Tính chất là phép co (L08-3-04); thực tế là $C=10^4$ (L08-3-14) |
| "Trường hợp riêng" | Đạt: L08-3-12 viết rõ DQN với $N=\lvert B\rvert=N_{\mathrm{start}}=F=C=1$. Quan hệ mạng không tầng ẩn và Q-learning bán gradient đã có ở mạch 2 |
| Giả thiết đúng như ghi chú | Không bảo đảm hội tụ tổng quát (L08-3-00, L08-3-17): đúng. "Mẫu không độc lập" (L08-3-01): đúng. "Giữ cố định trong một chu kỳ" (L08-3-03): đúng. Số liệu phép thử loại bỏ ghi "điểm cao nhất qua các lần kiểm định": đúng, nhưng L08-3-14 … L08-3-16 **không ghi nguồn** trên mặt trang |
| Ranh giới với Bài 09 | Đạt: không nhắc DQN kép, dueling, phát lại ưu tiên. Chệch dương không có trong mạch 3, xem mục V8 |
| Ranh giới với Bài 07 | Mảnh hai trạng thái và "định lý hội tụ đã học" xuất hiện mà không có "Nhắc lại:" |
| Câu đủ nghĩa | Còn cụm cụt: "ngẫu nhiên riêng", "vế phải không chứa hành vi" (L08-3-06); "ba bước học" (L08-3-16); "hết giờ" (L08-3-13); "được 0 điểm ở Montezuma's Revenge" (L08-3-15) |
| Tên được giải thích ở lần đầu | Chưa giải thích: "bước tối ưu", "mạng trực tuyến" (L08-3-03); `gather` (L08-3-13) |
| Nhãn trong danh sách được phép | "Phi ví dụ:" in đậm ở L08-3-02 không có trong danh sách |
| Trần trang | Toàn bài đúng 72 trang (10 + 16 + 22 + 8 + 9 + 7), nên mọi đề xuất thêm trang đều phải kèm trang được gộp |

## Điểm mạnh

- Số liệu xuyên suốt và đúng. Tôi đã tính lại từng ô của L08-3-02, L08-3-04, L08-3-08, L08-3-11, L08-3-19, L08-3-20 và đáp số trung gian của Bài tập (b): $\theta^-=(1/4;11/16)$, mục tiêu $43/16$, còn $1-\max(Z,U)$ cho 2.
- Các hình L08-3-01, L08-3-02, L08-3-04 và L08-3-08 mang ý chính. Hai ô song song "trực tuyến / mạng mục tiêu" ở L08-3-04 là cách trực quan nhất để thấy mục tiêu đứng yên làm sai số giảm.
- Phép thử loại bỏ đúng điều kiện, có câu đọc bảng chính xác, kể cả ngoại lệ Seaquest.
- Mỗi trang lý thuyết hội tụ có cả trực giác, dòng chứng minh và bảng số (L08-3-18, L08-3-19).

## Vấn đề và đề xuất, theo thứ tự ưu tiên

**V1. Mệnh đề về mẫu cũ không kể lại được (L08-3-06, L08-3-07, L08-3-17).** Đây là chỗ cần sửa trước hết.
- *Viết lại các giả thiết ở L08-3-06 thành câu đủ nghĩa,* cả trang khoảng 35 âm tiết:
  - "Markov, $p$ không đổi từ lúc ghi;"
  - "$A_i$ được chọn trước khi môi trường sinh phần tiếp nối;"
  - "rút đều; $\theta^-$ không học từ phần tiếp nối của mẫu $i$."
  - Thay "Vế phải không chứa hành vi" bằng "Vế phải không chứa chính sách hành vi."
- *Thêm vào L08-3-07 một dòng giải thích chữ "gần đúng":* "$\theta^-$ đã học trên chính mẫu này nên phụ thuộc phần tiếp nối của nó."
- *Thêm một dòng cho thấy phép cực đại là then chốt:* mục tiêu không dùng hành động kế tiếp đã ghi.
- *Dùng trang được giải phóng ở V6 cho một trang "Ví dụ: $\tau_0$ dùng lại ở $t=4$":*
  - $\tau_0$ được ghi khi $\theta=(0;0)$ và được dùng lại với $\theta^-=(3/8;15/32)$. Ta có $y=2+\tfrac12\max(\tfrac34;\tfrac{15}{16})=\tfrac{79}{32}$, chỉ cần biết $O'=$ Nóng.
  - Phi ví dụ: mục tiêu dùng hành động kế đã ghi trong lượt, tức "chậm" ở $\tau_1$. Khi đó $y=2+\tfrac12\cdot\tfrac34=\tfrac{19}{8}$, con số này đổi nếu chính sách cũ chọn khác, nên cần tỉ số lấy mẫu quan trọng.
  - Một dòng gỡ mâu thuẫn với L08-3-17: "Hành vi vẫn quyết định cặp $(o,a)$ nào có mặt và với tần suất nào trong bộ nhớ; đó là phần khác chính sách còn lại."
- *Hình cho trang này:* một mẫu chia thành hai ô. Ô trái là $(O_i,A_i)$, ghi "do chính sách cũ chọn". Ô phải là $(R_i,O'_i,Z_i)$, ghi "do $p(\cdot\mid o,a)$ sinh". Mũi tên từ ô phải và từ $\theta^-$ cùng đi vào $y_i$. Ô $A'_i$ bị gạch chéo, ghi "không dùng".
- *Đổi vị trí:* đưa nhóm mệnh đề, ví dụ và ý tưởng chứng minh sang phần đánh giá, sau L08-3-13. Như vậy L08-3-17 nằm ngay sau và hai trang không còn vênh nhau.

**V2. Chạy tay chưa nói lô được chọn thế nào và kết quả nghĩa là gì (L08-3-11).**
- Thêm cột $|\mathcal D|$, hoặc một dải bộ đệm bốn ô nhỏ ở mỗi hàng với lô được tô, giống hình L08-3-01. Như vậy thấy ngay vì sao $t=1$ chưa tối ưu.
- Ghi chú dưới bảng: "Lô chọn sẵn để minh họa; thuật toán rút ngẫu nhiên."
- Thay hai câu kết bằng hai câu sau (trang vẫn dưới 40 âm tiết):
  - "Mạng không tầng ẩn không biểu diễn được $\pi_*$, nên cả hai cách đều chọn chậm."
  - "Ở bước có mẫu Quá nhiệt, $\theta_{\mathrm{nh}}$ giảm $159/64\approx2{,}5$, so với $193/32\approx6{,}0$ ở Q-learning trực tuyến."

**V3. Hai tham số $N_{\mathrm{start}}$ và $F$ không gắn với tính chất nào (L08-3-09, L08-3-14).** Thêm chú thích vào listing:
- dòng 2.4: "▷ chờ bộ nhớ đủ đa dạng; mỗi mẫu được dùng lại khoảng $|B|/F$ lần";
- hoặc đặt câu này ngay dưới bảng ở L08-3-14.

**V4. Trang L08-3-02 dựng tình huống mà không nói rõ.** Thay phụ đề bằng: "Giả sử bộ nhớ còn một chuyển Quá nhiệt của lượt trước; $\theta$ lấy từ hàng $\tau_2$ của bảng chạy tay trực tuyến." Ngoài ra:
- ghi chú hệ số $\tfrac12$ là $1/|B|$;
- viết phi ví dụ thành câu thường: "Luôn lấy hai chuyển mới nhất là một phi ví dụ: quy tắc này không rút đều."

**V5. Tên dùng trước khi giải thích (L08-3-03).** Đổi trục hình thành "số bước gradient $k_{\mathrm{opt}}$". Đổi nhãn đường "$\theta$: mạng trực tuyến" thành "$\theta$: mạng đang học (mạng trực tuyến)".

**V6. Công thức mục tiêu đứng sau chỗ đã dùng nó (L08-3-05), và trang này nhấn sai chỗ.** $Z$, $U$ đã có ở L08-2-05 và L08-2-09, nên phụ đề "Mẫu thêm cờ kết thúc Z, cờ cắt ngắn U" gây hiểu lầm. Đề xuất:
- gộp công thức vào L08-3-03, chỉ tô $\theta^-$ như chỗ duy nhất khác L08-2-05;
- chuyển dòng thay số của $\tau_3$ sang L08-3-04.

Cách này giải phóng một trang cho V1.

**V7. Phản ví dụ hai trạng thái chưa nối với bộ ba bất ổn (L08-3-17, L08-3-18).**
- Ghi chú cạnh mũi tên "chỉ cập nhật $s_1$": "phân phối dữ liệu khác chính sách".
- Thêm "Nhắc lại:" ở L08-3-18 để nói mảnh này đã gặp ở bài trước.
- Ở L08-3-17, nói rõ "định lý hội tụ đã học" là định lý nào, ví dụ "hội tụ của Q-learning dạng bảng và của TD tuyến tính theo chính sách".

**V8. Thiếu chệch–phương sai trong đánh giá (bước 9).** Thêm vào L08-3-17 (hiện khoảng 30 âm tiết) một dòng:
- "Phép cực đại trên các ước lượng có nhiễu làm mục tiêu chệch lên; DQN chưa xử lý độ chệch này."
- Có thể thêm: "Lô $|B|$ mẫu giảm phương sai của gradient."

Dòng này cũng đúng ranh giới tác giả đặt: chỉ nêu chệch dương như một giới hạn mở, không nêu tên cách chữa.

**V9. Thuật ngữ và cụm cụt.**
- "nhãn" (L08-3-00, L08-3-04, L08-3-18, L08-3-19) nên thay bằng "mục tiêu", là thuật ngữ đã định nghĩa.
- L08-3-13: thay "gather theo $A$" bằng "chỉ lấy đầu ra của hành động $A_i$". Thay "mục tiêu trong torch.no_grad()" bằng "tính mục tiêu ngoài đồ thị gradient". Thay "hết giờ" bằng "cắt ngắn".
- L08-3-13: nên thêm một dòng đúng chất DQN: "$\theta^-$ phải là bản sao, không tham chiếu tới $\theta$" / nếu sai: "$\theta^-$ đổi cùng $\theta$, thành $C=1$". Có thể bỏ dòng "lưu $O'$" vào chỗ này nếu cần giữ bảng gọn.
- L08-3-16: viết rõ "ba bước học" theo đúng điều kiện của Mnih và cộng sự (2015), chẳng hạn "mỗi cấu hình thử ba giá trị bước học, giữ kết quả tốt nhất", nếu bài báo đúng như vậy.
- L08-3-15: "0 điểm ở Montezuma's Revenge, trò phải đi xa mới gặp thưởng đầu tiên".

**V10. Ghi nguồn cho số liệu Atari.** Thêm "(Mnih và cộng sự, 2015)" vào L08-3-14, L08-3-15 và L08-3-16.

**V11. Câu hỏi L08-3-20.** Lời giải chỉ có "c." Thêm: "$C=2$ nên bốn cập nhật là hai chu kỳ: $w=\kappa_2^2w_0$."

**V12. Thiếu trạm dừng và câu nối sang cải tiến.** Câu kết ở L08-3-19 hoặc L08-3-17 nên nêu giới hạn công cụ còn mở: "mọi tọa độ dùng chung một bước học". Câu này mở đường cho mạch 4, và luật cho phép nêu giới hạn mà không nêu tên bài sau.

## Đề xuất hình (mô tả bằng lời)

- **L08-3-12, trường hợp riêng:** dùng lại sơ đồ hai vòng ở L08-3-08, nhưng bộ nhớ chỉ còn một ô ghi "chuyển vừa thu", hộp $\theta^-$ vẽ nét đứt chồng lên $\theta$ với nhãn "$C=1$: $\theta^-=\theta$". Bên dưới là một dòng: "bảng chạy tay của Q-learning trực tuyến là một lượt chạy DQN với cấu hình này". Trang có hình thì không còn chỉ là chữ.
- **L08-3-16, phép thử loại bỏ:** biểu đồ cột nhóm, chuẩn hóa theo cột "Cả hai" (100 %). Bảng có thể giữ số gốc ở cỡ nhỏ.

| Trò | Chỉ bộ nhớ | Chỉ mạng mục tiêu | Không cả hai |
|---|---|---|---|
| Breakout | 76 % | 3 % | 1 % |
| Enduro | 83 % | 14 % | 3 % |
| River Raid | 55 % | 39 % | 20 % |
| Seaquest | 28 % | 35 % | 10 % |
| Space Invaders | 76 % | 34 % | 28 % |

  Trên biểu đồ, ngoại lệ Seaquest hiện ngay ra.
- **L08-3-19:** thêm đồ thị $w$ theo số cập nhật $n=0\ldots4$ với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $w_0=1$.
  - Đường không có mạng mục tiêu: $1;\ 1{,}125;\ 1{,}27;\ 1{,}42;\ 1{,}60$.
  - Đường $C=2$: $1;\ 1{,}125;\ 1{,}22;\ 1{,}37;\ 1{,}49$.
  - Đường bậc thang tím là mục tiêu $2\gamma w^-$: $1{,}5$ rồi $1{,}83$.
  - Hình này cũng đỡ luôn câu hỏi L08-3-20.
- **L08-3-11:** dải bộ đệm cho mỗi hàng, như nói ở V2.

## Cân đối số trang

Bài đang đúng trần 72 trang, nên tổng số trang phải giữ nguyên:
- Gộp L08-3-05 vào L08-3-03 và L08-3-04 (V6): bớt 1 trang.
- Thêm trang "Ví dụ: $\tau_0$ dùng lại ở $t=4$" (V1): thêm 1 trang.
- Mạch 3 vẫn 22 trang.

Thứ tự đề xuất: 3-00, 3-01, 3-02, 3-03 (đã gộp công thức), 3-04, 3-08, 3-09, 3-10, 3-11, 3-12, 3-13, 3-14, trang ví dụ mới, 3-06, 3-07, 3-15, 3-16, 3-17, 3-18, 3-19, 3-20, 3-21.

## Câu hỏi cho tác giả

1. Mảnh hai trạng thái (L08-3-18 … L08-3-20) là ví dụ thứ hai có tính tay đầy đủ: bảng $\kappa_C$ và một câu hỏi. Theo TB25 thì ví dụ phụ chỉ nên còn một dòng kết quả, nhưng yêu cầu của tác giả lại đòi giới hạn này. Có chấp nhận nó là ngoại lệ của TB25 không? Không trừ điểm.
2. "Phi ví dụ" là phần bắt buộc của khung khái niệm nhưng không có trong danh sách nhãn được phép. Có thêm "Phi ví dụ:" vào danh sách không, hay luôn viết thành câu thường như ở mạch 2?
3. Bài tách "tính chất" (mạch 2) và "thuật toán chính" (mạch 3) thành hai mạch, trong khi NT-RL-14 viết "một mạch tính chất + thuật toán chính". Cách tách này khớp với phần lõi tác giả mô tả, nên không trừ điểm. Có ghi nó thành ngoại lệ chính thức không?
4. Tên hàm như `torch.no_grad()`, `gather` trên trang Cài đặt có bị coi là "đoạn mã" không? Hiện tôi đề xuất thay bằng lời, ở mục V9.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần hai cơ chế nhờ L08-3-00 và phụ đề L08-3-01, L08-3-03, nhưng phải dựa vào mạch 2, và không có trạm dừng cuối mạch nói DQN chữa được gì, chưa chữa được gì. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước của DQN kể được bằng lời và khớp listing với lượt chạy tay, nhưng bước then chốt "vì sao dùng lại mẫu cũ được" (L08-3-06, L08-3-07) chỉ có công thức, và lý do của $N_{\mathrm{start}}$, $F$ không có trên trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: mệnh đề đánh giá đứng trước ý tưởng, L08-3-05 đứng sau chỗ đã dùng nó, bước 9 thiếu chệch–phương sai, tình huống ở L08-3-02 và chỗ chuyển sang L08-3-14 thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: hình ở L08-3-01, L08-3-02, L08-3-04, L08-3-08, L08-3-18 mang ý chính, nhưng mệnh đề mẫu cũ, trường hợp riêng, phép thử loại bỏ và so sánh $\kappa_C$ vẫn chỉ là chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức mục tiêu, phép co và $\kappa_C$ đều có nghĩa từng số hạng kèm dòng thay số, nhưng kỳ vọng ở L08-3-06 không có dòng thay số trên xe đua, và hệ số $1/|B|$ ở L08-3-02 chưa được ghi chú. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: $\kappa_C$ và trường hợp riêng có đủ trực giác lẫn dòng chứng minh, còn mệnh đề mẫu cũ có ý tưởng chứng minh nhưng thiếu trực giác trên ví dụ và lý do của chữ "gần đúng". |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng tô 2.2, 2.4.1, 2.4.2, 2.4.4 gắn đúng với hai nguồn bất ổn, nhưng điều kiện $N_{\mathrm{start}}$ và chu kỳ $F$ ở dòng 2.4 không gắn với tính chất hay mục tiêu con nào đã nêu. |
