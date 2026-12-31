# Nhận xét của Claude CLI (thay Codex): mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4`; 8 trang (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Bộ tối ưu thích nghi" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/4

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét lần 3: Bài 08, mạch 4 "Bộ tối ưu thích nghi" (L08-4-00 → L08-4-07)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Trong DQN, BƯỚC-GRADIENT đi một bước −αg, nên độ dài bước tỉ lệ với thang của gradient. Trên lô {τ₁, τ₃}, g = (−1; 10) và bước SGD là (¼; −5/2). Nhân hàm mất mát với 2 thì bước dài gấp đôi và phải chọn lại α (L08-4-01). Mạch đưa ra RMSProp: mỗi tọa độ chia bước cho căn trung bình trượt của bình phương gradient tọa độ đó. Vì ν bắt đầu từ 0, bước đầu của RMSProp dài 2α, nên mạch đưa tiếp Adam: thêm trung bình trượt m và dòng hiệu chỉnh độ chệch. Chạy tay trên cùng một lô cho thấy bước của RMSProp và Adam không đổi khi g gấp đôi (L08-4-04). Trên mảnh hai trạng thái, cả ba bộ tối ưu vẫn làm w tăng: bộ tối ưu đổi bước, không đổi bài toán học (L08-4-05).

**Không rút ra được từ trang chiếu:**
- **L08-4-00, L08-4-01:** trong học tăng cường, cái gì làm thang gradient đổi. "Nhân L_B với 2" là phép biến đổi nhân tạo. Cụm "DQN trên Atari dùng RMSProp" chỉ có ở dòng khóa của trang tiêu đề, không trang nội dung nào nói vì sao Atari cần bước không phụ thuộc thang.
- **L08-4-01:** vì sao phải chia **theo từng tọa độ**. Câu "Gradient 1 và 10: chia bước từng tọa độ cho độ lớn gradient." chỉ khẳng định, không nói một α chung cho hai tọa độ thì hỏng ở đâu. Con số "gấp đôi" chỉ cho thấy cần bước bất biến theo thang chung, và chia cho ‖g‖ cũng làm được điều đó.

### 2. Từng phương pháp

**SGD (L08-4-01)**
- Ý tưởng: đi ngược gradient của lô một khoảng α chung cho mọi tọa độ.
- Cách chạy: tính sai số của từng mẫu, nhân với hướng làm dự đoán của mẫu đó tăng, lấy trung bình qua lô, đổi dấu được g, rồi đi −αg.
- Dòng 2 được tô ở L08-4-03 cho thấy đây chính là BƯỚC-GRADIENT của mạch trước.

**RMSProp (L08-4-02)**
- Ý tưởng: mỗi tọa độ chia bước cho độ lớn gradient thường gặp ở tọa độ đó.
- Cách chạy: mỗi tọa độ giữ một trung bình trượt của bình phương gradient. Mỗi bước giữ lại một phần giá trị cũ (theo ρ) và thêm phần mới. Bước bằng α nhân gradient, chia cho căn của trung bình đó.
- Vì sao giải được vấn đề: hai tọa độ có gradient 1 và 10 nhưng bước bằng nhau, (½; −½). Cột "g gấp đôi" ở L08-4-04 cho thấy bước vẫn là (½; −½). **Vòng "giới hạn → kết quả" đã khép trên mặt trang.**
- Khác SGD: có bước riêng cho từng tọa độ, không tỉ lệ với thang.
- **Không rút ra được từ trang chiếu (L08-4-04):** bước theo tọa độ trả giá gì. Mũi tên RMSProp chéo 45°, mũi tên SGD gần thẳng đứng. Trang không nói mũi tên nào "đúng hơn", nên sinh viên dễ hiểu rằng mũi tên chéo tốt hơn. Thực ra, khi giữ mục tiêu cố định, mũi tên SGD chỉ thẳng về cực tiểu (½; −5) của L_B.

**Adam (L08-4-03, L08-4-04)**
- Ý tưởng: dùng trung bình trượt m thay cho g, và chia m, ν cho 1 − βᵏ để bỏ phần lệch về 0.
- Cách chạy:
  1. Cập nhật m.
  2. Cập nhật ν.
  3. Phóng to m, ν để bù phần lệch do chúng bắt đầu từ 0.
  4. Đi một bước bằng α nhân m̂, chia cho căn ν̂.
- Vì sao giải được vấn đề: "Lưu ý" ở L08-4-02 nêu bước đầu của RMSProp dài 2α. Lời giải L08-4-06 cho thấy bước RMSProp ngắn dần, và "dòng 3 của Adam bù phần này". Ở bước đầu, Adam đi (¼; −¼), tức −α nhân dấu g.
- Khác RMSProp: có thêm m và dòng 3. RMSProp là trường hợp riêng: β₁ = 0, β₂ = ρ, bỏ dòng 3.
- **Không rút ra được từ trang chiếu (L08-4-03):** dòng 1 (m) dùng để làm gì. Ở k = 1 thì m̂ = g, câu hỏi L08-4-06 lại hỏi về RMSProp, nên không con số nào trên mạch cho thấy m làm khác g ở đâu.

**Lập luận "bộ tối ưu không đổi bài toán" (L08-4-05)**
- Khi w > 0, mục tiêu ¾·2w lớn hơn dự đoán w. Do đó g < 0 và m < 0, cả ba bộ tối ưu đều đẩy w lên.
- Đồ thị tới k = 20: SGD nhân 9/8 mỗi bước, Adam cộng khoảng α mỗi bước. SGD vượt Adam ở bước 12 và vượt RMSProp ở bước 16.
- **Chỉ rút ra được một phần:**
  - Chuỗi suy ra chỉ chứng minh w **tăng**. Một dãy tăng vẫn có thể hội tụ, và trang không viết "không chặn". Sinh viên chỉ đoán được điều này từ đường gần thẳng của Adam trên đồ thị.
  - Vì sao dùng C = 1 (không có mạng mục tiêu): ý này chỉ nằm ở chân đồ thị.

### 3. Từng công thức chính

**g (L08-4-01)**
- δᵢ∇qᵢ có ngoặc dưới chú thích. Suy được δ₁ = 1 và δ₃ = −10 từ θ = θ⁻ = 0.
- −½ là 1/|B| nhưng không được ghi. Sinh viên phải nhớ lại từ L08-3-02.

**RMSProp (L08-4-02)**
- ν_j đo độ lớn thường gặp của gradient ở tọa độ j. ρ là phần giữ lại từ giá trị cũ. √ν_j ở mẫu số đưa bước của mọi tọa độ về cỡ α. ε_opt tránh chia cho 0.
- Cả ba thành phần có chú thích. Dòng thay số đủ, từ ν = (¼; 25) đến bước (½; −½).
- Hệ số 2α suy được từ √ν = ½|g|.

**BƯỚC-ADAM (L08-4-03)**
- β₁, β₂ đã có nghĩa ("hệ số giữ lại"). m, ν có nghĩa ("trung bình trượt của g, g²"). Dòng 3 có nghĩa ("hiệu chỉnh độ chệch").
- Kể được m "đo gì" (trung bình trượt của g) và "làm gì với kết quả" (thay g ở tử số), nhưng không kể được **vì sao** cần nó.
- √ν̂ = (1; 10) ở L08-4-04 phải tự tính (ν̂ = (1 − β₂)g²/(1 − β₂) = g²). Tính được, nhưng trang không viết.
- Câu "Bước đầu Adam là −α nhân dấu g" **đã đúng dấu**.

**L08-4-05**
- δ = ¾·2w − w, có ngoặc dưới ghi y; g = −δ. Đọc được đủ.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Tình trạng | Đánh giá |
|---|---|---|
| G1: cột "g gấp đôi" ở L08-4-04 | **Đã làm** | Tốt. Ô tô vàng làm nổi hai bước không đổi, và câu "Kết luận" khép vòng mở ở L08-4-01. Đây là thay đổi có giá trị nhất của lần sửa này |
| G1: hàng phi ví dụ g/‖g‖ | Chưa làm | Khung khái niệm vẫn thiếu phi ví dụ, và vẫn thiếu lý do chọn "từng tọa độ" |
| G1: sửa dấu "−α nhân dấu g" | **Đã làm** | Đúng |
| G1: bỏ hai dòng thừa | **Đã làm** | Trang gọn hơn |
| G1: câu Atari trên trang nội dung | Làm một phần | Câu chỉ nằm ở dòng khóa L08-4-00, không trang nội dung nào nói |
| G2: câu kết L08-4-01 | Làm một phần | Đã hết nói ngược ý, nhưng vẫn là cụm cụt ("Gradient 1 và 10: …") và chưa có lý do cho "từng tọa độ" |
| G2: tránh nhầm hai số ½ | **Đã làm** | "Nhân L_B với 2" không còn số ½ |
| G2: mũi tên "g gấp đôi" | Làm một phần | Có mũi tên, nhưng bị cắt ở mép trục (tới khoảng −2,9 thay vì −5), nên nhìn chỉ như một đoạn nối ngắn, không thấy "gấp đôi" |
| G3: vai trò của m | Chưa làm | Dòng 1 của BƯỚC-ADAM vẫn chỉ có công thức |
| G3: chú thích β, khởi tạo, "dòng tô" | **Đã làm** | Tốt |
| G3: chữ "trường hợp riêng" | **Đã làm** | Đúng yêu cầu của tác giả |
| G3: thống nhất ν/v | Đã làm theo `mach.md` | Phông của listing vẽ ν gần giống v. Không trừ điểm |
| G4: tên đầy đủ RMSProp, chữ "thích nghi" | **Đã làm** (ở tiêu đề) | Tốt, không tốn âm tiết |
| G4: dòng "Trực quan." | Chưa đổi | Không còn cần cho vòng khép, nhưng trang vẫn chỉ có chữ |
| G5: lời giải câu hỏi nối dòng 3 | Làm một phần | Có câu "dòng 3 của Adam bù phần này", chưa có con số 2α → 1,51α → … → α |
| G6: trục tới k = 20, ghi điểm vượt | **Đã làm** | Tốt, không còn hiểu sai thứ hạng |
| G6: "tăng không chặn" | Chưa làm | Xem ở trên |
| G7: bài tập không lặp trang chiếu | Chưa làm | Đáp số câu (a) ở L08-4-01, câu (d) ở cột mới của L08-4-04 |
| G8: mật độ | L08-4-01 đã đạt (4 ký hiệu nội dòng) | L08-4-02 còn khoảng 6 ký hiệu nội dòng |

Tóm lại, lần sửa này gỡ được ba lỗi lớn: vòng chưa khép, sai dấu, thiếu tên. Các điểm còn lại tập trung ở bốn việc:
- lý do chọn "từng tọa độ";
- vai trò của m;
- phi ví dụ và liên hệ thực tế trên trang nội dung;
- bài tập.

---

## Kiểm trình tự NT-RL-14 (mười bước)

**Cả bài:**

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-06 | đúng chỗ |
| 2. Ví dụ | L08-1-07 | đúng chỗ |
| 3. Ứng dụng có nguồn | L08-1-09 | đúng chỗ (câu hỏi L08-1-08 đứng sau, không sao) |
| 4. Tính chất | L08-2-11…2-13, sau vòng rút gọn của cách làm thô | đúng chỗ |
| 5. Ý tưởng kèm một cập nhật tính tay | L08-3-08 | đúng chỗ |
| 6. Listing | L08-3-09, 3-10 | đúng chỗ |
| 7. Chạy tay hiện dần | L08-3-11 | đúng chỗ |
| 8. Cài đặt | L08-3-13 | trang trường hợp riêng L08-3-12 chen giữa bước 7 và bước 8; ngoài phạm vi chấm |
| 9. Đánh giá | L08-3-14…3-19 | đúng chỗ |
| 10. Cải tiến, rồi bài tập | mạch 4, mạch 5 (bài tập tổng hợp có lời giải ở L08-5-08) | đúng chỗ |

**Vòng rút gọn của mạch 4:**

| Bước | Trang | Tình trạng |
|---|---|---|
| Giới hạn bằng một con số | L08-4-01 | Có ("gấp đôi, phải chọn lại α"). Chuyển sang "từng tọa độ" thiếu lý do |
| Ý tưởng, một bước tính tay (RMSProp) | L08-4-02 | Có |
| Giới hạn mở Adam | L08-4-02 ("bước đầu dài 2α") | Có, đúng chỗ |
| Dòng đổi được tô | L08-4-03 | Có, có chú thích "dòng tô". Dòng 1 (m) không có giới hạn hay ý tưởng đi trước |
| Chạy tay trên cùng dữ liệu | L08-4-04 | Có, hiện dần |
| Kết quả, đánh giá | L08-4-04, L08-4-05 | Có: bất biến theo thang, bộ ba còn nguyên, chi phí |
| Câu hỏi | L08-4-06 | Có, tốt |
| Bài tập | L08-4-07 | Có. Hai trong bốn câu có đáp số trên trang chiếu |

**Điểm trừ "Mạch dẫn dắt":**
1. **L08-4-01:** chuyển từ "theo thang" sang "từng tọa độ" thiếu lý do.
2. **L08-4-03:** dòng m xuất hiện mà không có giới hạn hay ý tưởng nào dẫn tới.
3. **L08-4-07:** câu (a) và (d) lặp lại trang chiếu.

**Đối chiếu yêu cầu của tác giả**
- Dòng khóa L08-4-00 có năm cụm, đều là kiến thức thu được sau mạch. Riêng cụm "DQN trên Atari dùng RMSProp" không có trang nội dung nào dạy.
- Khung khái niệm:
  - có định nghĩa, ví dụ và tính chất (bất biến theo thang, bước đầu bằng −α nhân dấu g);
  - **thiếu phi ví dụ**;
  - liên hệ thực tế chỉ có ở dòng khóa.
- "Trường hợp riêng": đạt (L08-4-03).
- Tên ở lần dùng đầu: đạt. SGD, RMSProp, Adam, bias correction đều có tên đầy đủ.
- Cụm cụt:
  - "Gradient 1 và 10: …" (L08-4-01);
  - "Trực quan. Gradient 1 và 10, bước bằng nhau." (L08-4-02);
  - "Chi phí: Adam thêm m, ν." (L08-4-05).
- Ranh giới và giả thiết: không lấn sang Bài 09; "bộ ba bất ổn còn nguyên" khớp với L08-6-01 và ghi chú.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

**G1. L08-4-01: làm giới hạn thành thật, nêu lý do "từng tọa độ", sửa hình (ưu tiên cao nhất).**
- Thay "Nhân L_B với 2" bằng **"Nhân mọi phần thưởng với 2: bước SGD gấp đôi, phải chọn lại bước học."**
  - Với θ = θ⁻ = 0, mọi y và δ gấp đôi, nên g = (−2; 20) đúng như cũ. Số liệu không đổi.
  - Giới hạn khi đó có nghĩa trong học tăng cường, và nối được với L08-5-03 ("điểm các trò chênh nhiều bậc").
- Thay câu kết bằng: **"Bước học đủ nhỏ cho tọa độ có gradient 10 thì tọa độ có gradient 1 đi chậm gấp 10."**
  - Câu này dài khoảng 17 âm tiết và không có ký hiệu nội dòng.
  - Câu này là lý do để chia theo từng tọa độ, và mở thẳng sang tiêu đề L08-4-02.
- Hình: kéo trục θ_nh xuống −5 (hoặc thu tỉ lệ dọc một nửa) để mũi tên nhạt tới đúng (½; −5) và dài gấp đôi mũi tên SGD.

**G2. L08-4-03: một câu cho dòng 1 (m).**
- Gộp hai gạch đầu dòng dưới listing thành: "Dòng 1 giữ hướng của các lô trước; dòng 3 bù phần lệch về 0 do m, ν bắt đầu từ 0 (hiệu chỉnh độ chệch, bias correction)."
- Giữ câu "trường hợp riêng".
- Số liệu minh họa cho m đặt ở bài tập (G5), không cần thêm trang.

**G3. L08-4-04: phi ví dụ, dòng lý do, hình gấp đôi.**
- Thêm hàng **"Chia chung cho ‖g‖"** (số trong ô không tính âm tiết):
  - mẫu số ‖g‖ ≈ 10,05;
  - bước ≈ (0,025; −0,249);
  - khi g gấp đôi, bước vẫn ≈ (0,025; −0,249).
- Kèm một câu: "Chia chung cho ‖g‖ không đổi theo thang nhưng giữ hướng −g, nên không phải bước theo tọa độ."
  - Hàng này là phi ví dụ vi phạm đúng một thuộc tính ("từng tọa độ").
  - Cùng với G1, hàng này trả lời "vì sao từng tọa độ".
- Ghi lý do ngay trong ô mẫu số của Adam: "√ν̂ = |g| = (1; 10)". Khi đó câu "−α nhân dấu g, mọi β₁, β₂" có dòng chứng minh.
- Để vừa trần âm tiết, rút câu đó còn "Bước đầu Adam: −α nhân dấu g, mọi β₁, β₂."
- Hình: thêm mũi tên SGD nhạt tới (½; −5), ghi "g gấp đôi". Ghi cạnh hai mũi tên RMSProp, Adam: "giữ nguyên khi g gấp đôi". Khi đó hình mang được kết luận mà không cần đọc bảng.

**G4. L08-4-02: vẽ cơ chế chia, đưa liên hệ Atari lên trang nội dung.**
- Thay dòng "Trực quan." bằng một hình cột có hai nhóm θ_ch và θ_nh, mỗi nhóm ba cột:
  - |g_j| = 1 và 10;
  - √ν_j = ½ và 5;
  - bước RMSProp = ½ và ½, kèm cột mờ của bước SGD = ¼ và 5/2.
  - Chú thích: "chia cho √ν_j: hai bước bằng nhau".
- Thêm câu: "Mnih và cộng sự (2015) dùng RMSProp cho DQN trên Atari." Dòng khóa ở L08-4-00 khi đó có trang nội dung đỡ.
- Bỏ "với ρ = ¾" ở dòng Lưu ý, vì dòng thay số đã ghi. Trang còn khoảng 5 ký hiệu nội dòng. Nếu chuyển chú thích ρ, ε_opt thành ngoặc dưới trong công thức hiển thị thì còn 4.

**G5. L08-4-07: bài tập không lặp trang, cho thấy m làm gì.**
- Gộp (a) và (b) thành một câu ôn.
- Thay (d) bằng: "Bước thứ hai trên lô {τ₀, τ₁}, θ⁻ = (0; 0), xuất phát từ θ sau bước Adam đầu. So sánh bước Adam với bước SGD."
- Đáp số đã kiểm để tác giả đối chiếu:
  - g₂ = (−½; −9/8);
  - SGD đi (⅛; 9/32), tức θ_nh **tăng**;
  - Adam: m₂ = (−0,14; 0,7875), ν₂ ≈ (0,00125; 0,1012), bước ≈ (0,233; −0,146), tức θ_nh **vẫn giảm**, vì m còn nhớ mẫu Quá nhiệt.
- Câu (c) hiện có cho bước ≈ (0,79; −0,79): một phi ví dụ rất rõ cho dòng 3. Nên giữ.

**G6. L08-4-05: "không chặn" và các cụm cụt.**
- Đổi kết luận thành: "Kết luận: cả ba làm w tăng không chặn. SGD nhân 9/8 mỗi bước; RMSProp, Adam đi cỡ α mỗi bước vì g luôn cùng dấu."
- Sửa dòng "Mảnh hai trạng thái, γ = ¾, w₀ > 0" thành "…, không mạng mục tiêu (C = 1)".
- "Chi phí: Adam thêm m, ν." → "Adam lưu thêm hai vector m, ν cùng cỡ θ."

**G7. L08-4-06 (tinh chỉnh).** Thêm vào lời giải: "≈ 1,51α; bước giảm dần từ 2α về α." Khi đó câu "dòng 3 bù phần này" có con số.

**Bố cục đề xuất (vẫn 8 trang):**
1. Tiêu đề.
2. Giới hạn thật (thưởng ×2), có lý do "từng tọa độ" và mũi tên gấp đôi đủ dài (G1).
3. RMSProp, có hình cột và câu Atari (G4).
4. BƯỚC-ADAM, có câu cho dòng 1 (G2).
5. Chạy tay, có phi ví dụ ‖g‖ và hình gấp đôi (G3).
6. Bộ tối ưu không đổi bài toán, có "không chặn" (G6).
7. Câu hỏi (G7).
8. Bài tập có bước hai của Adam (G5).

---

## Câu hỏi cho tác giả

1. Trên lô {τ₁, τ₃}, hai tọa độ có cùng độ cong, nên mũi tên SGD đã chỉ đúng về cực tiểu của L_B. Lợi ích thật của bước theo tọa độ (khi độ cong khác nhau giữa các tham số) không tính tay được nếu không có cách tham số hóa thứ hai, mà điều đó trái TB25. Các đề xuất G1 và G3 nằm trong luật nhưng chỉ cho thấy "bất biến theo thang" và "một α không hợp hai tọa độ". Tác giả có muốn thêm một dòng kết quả từ nguồn ngoài (Kingma và Ba, 2015) không? Tôi không trừ điểm vì điều này.
2. Các trang "Bài tập: …" của cả bài đều dẫn bài trong ghi chú (ở đây là 08.5), trong khi luật ghi "một bài của tệp bài tập" (theo L08-6-05 là 08.9). Tác giả xác nhận cách dẫn nào là chuẩn? Tôi chưa trừ điểm vì điều này.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8–9: hại của bước tỉ lệ thang ("phải chọn lại α") đã có trên trang, nhưng lý do chia theo từng tọa độ và vì sao Atari cần điều này chưa rút ra được từ trang chiếu (L08-4-00, L08-4-01). |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước và lý do của RMSProp và của dòng hiệu chỉnh độ chệch, khớp listing và bảng chạy tay, nhưng dòng m của BƯỚC-ADAM chỉ có công thức (L08-4-03). |
| Mạch dẫn dắt | 8 | 8: vòng rút gọn đã khép (cột "g gấp đôi"), nhưng chuyển sang "từng tọa độ" thiếu lý do, dòng m không có lời dẫn, và bài tập lặp trang chiếu. |
| Trực quan hóa | 8 | 8: hình mũi tên ở L08-4-04 và đồ thị w tới k = 20 mang ý chính, nhưng mũi tên gấp đôi ở L08-4-01 bị cắt nên không thấy gấp đôi, và cơ chế chia ở L08-4-02 chỉ bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | 8–9: mọi ký hiệu (kể cả β₁, β₂) đã có nghĩa và có dòng thay số, dấu đã đúng; còn −½ = 1/|B| chưa ghi và √ν̂ = |g| phải tự tính. |
| Cân bằng trực giác–chứng minh | 8 | 8: bất biến theo thang có trực giác bằng số nhưng thiếu dòng lý do (√ν tỉ lệ với \|g\|), và chuỗi suy ra ở L08-4-05 chỉ chứng minh "tăng", chưa tới "không chặn". |
| Từ lý thuyết đến thuật toán | 8 | 8: dòng ν gắn với giới hạn thang, dòng 3 gắn với bước đầu 2α, còn dòng m không gắn với tính chất nào đã nêu. |
