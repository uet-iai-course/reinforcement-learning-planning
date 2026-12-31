# Nhận xét của Claude CLI (thay Codex): mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `ea05aec`; 8 trang (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét lần 4: Bài 08, mạch 4 "Bộ tối ưu thích nghi" (L08-4-00 → L08-4-07)

Lần sửa này làm được phần lớn các góp ý lớn của lần trước:
- giới hạn ở L08-4-01 giờ có nghĩa trong học tăng cường (nhân mọi phần thưởng với 2);
- có câu nêu lý do chia bước theo từng tọa độ;
- có hình cột cho cơ chế chia của RMSProp;
- liên hệ Atari đã có trên trang nội dung;
- trong bảng chạy tay có ô √ν̂ = |g|, làm dòng lý do cho bước đầu của Adam;
- lời giải câu hỏi có con số 1,51α.

Còn bốn chỗ quan trọng:
1. Dòng m của Adam vẫn chưa có lý do.
2. Câu "gradient 1 đi chậm gấp 10" đúng về độ dài bước, nhưng chính ví dụ cho thấy SGD tiến cùng tỉ lệ ở cả hai tọa độ.
3. Ở L08-4-01 và L08-4-04, hai trục của hình vẽ khác tỉ lệ. Vì thế mũi tên RMSProp không nằm chéo 45°, dù nhãn ghi "hai tọa độ bằng nhau".
4. Bài tập vẫn lặp đáp số đã có trên trang chiếu.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Trong DQN, mỗi bước tối ưu đi −αg, nên độ dài bước tỉ lệ với thang của gradient.
- Trên lô {τ₁, τ₃}, g = (−1; 10) và bước SGD là (¼; −5/2).
- Nhân mọi phần thưởng với 2 thì bước gấp đôi, và phải chọn lại α.
- Với một α chung, tọa độ có gradient 1 đi bước nhỏ gấp 10 tọa độ có gradient 10 (L08-4-01).

Mạch đưa ra RMSProp: chia bước của từng tọa độ cho căn trung bình trượt của g². Vì bước đầu của RMSProp dài 2α, mạch đưa tiếp Adam: thêm m và dòng hiệu chỉnh độ chệch. Chạy tay trên cùng lô cho thấy bước thích nghi bằng nhau ở hai tọa độ và không đổi khi g gấp đôi (L08-4-04). Cuối cùng, trên mảnh hai trạng thái, cả ba bộ tối ưu vẫn làm w tăng: bộ tối ưu đổi bước, không gỡ bộ ba bất ổn (L08-4-05).

**Không rút ra được từ trang chiếu:**
- **L08-4-01:** vì sao "đi chậm gấp 10" là hại. Giữ mục tiêu cố định, cực tiểu của L_B nằm ở (½; −5): θ_ch chỉ cần đi ½, θ_nh cần đi −5. Bước SGD (¼; −5/2) đi đúng nửa đường ở cả hai tọa độ. Sinh viên nào tự tính sẽ thấy "bước nhỏ" ở đây không phải là "tiến chậm". Trang chưa phân biệt hai điều này.
- **L08-4-01, L08-4-02:** thang phần thưởng đổi ở đâu trong thực tế. Câu "DQN trên Atari dùng RMSProp" đã lên trang nội dung, nhưng chưa nối với việc các trò có thang điểm khác nhau. Chỗ này nhẹ, chỉ cần một cụm.

### 2. Từng phương pháp

**SGD (L08-4-01)**
- Ý tưởng: đi ngược gradient của lô một khoảng α, chung cho mọi tọa độ.
- Cách chạy: với mỗi mẫu, tính sai số, nhân với hướng làm dự đoán của mẫu đó tăng, lấy trung bình trên lô, đổi dấu được g, rồi đi −αg.
- Khác mạch trước: không khác. Hai dòng tô ở L08-4-03 cho thấy đây là BƯỚC-GRADIENT cũ, viết tách ra g.

**RMSProp (L08-4-02)**
- Ý tưởng: mỗi tọa độ chia bước cho độ lớn gradient thường gặp ở tọa độ đó.
- Cách chạy: mỗi tọa độ giữ một trung bình trượt của bình phương gradient. Mỗi lần, giữ lại một phần giá trị cũ, thêm phần mới. Bước bằng α nhân gradient, chia cho căn của trung bình đó.
- Vì sao giải được vấn đề: hình cột cho thấy gradient 1 và 10 chia cho ½ và 5 thì ra hai bước bằng nhau. Cột "g gấp đôi" ở L08-4-04 cho thấy bước vẫn là (½; −½).
- Khác SGD: có bước riêng cho từng tọa độ, và bước không tỉ lệ với thang.
- **Không rút ra được từ trang chiếu (L08-4-04):** trang không nói bước thích nghi **đổi hướng** so với SGD. Kể cả khi g chỉ nhân với một hằng chung, chia cho ‖g‖ cũng làm bước bất biến theo thang. Thuộc tính "từng tọa độ" chưa có phi ví dụ nào tách riêng.

**Adam (L08-4-03, L08-4-04)**
- Ý tưởng: thay g bằng trung bình trượt m, và chia m, ν cho 1 − βᵏ để bỏ phần lệch về 0.
- Cách chạy: cập nhật m, cập nhật ν, phóng to cả hai để bù phần lệch do bắt đầu từ 0, rồi đi một bước bằng α nhân m̂ chia căn ν̂.
- Vì sao giải được vấn đề: bước đầu của RMSProp dài 2α (L08-4-02), bước thứ hai dài 1,51α (L08-4-06). Adam đi α ngay từ bước đầu, vì √ν̂ = |g| (ô bảng ở L08-4-04).
- Khác RMSProp: có thêm m và dòng 3. RMSProp là trường hợp riêng của BƯỚC-ADAM (β₁ = 0, β₂ = ρ, bỏ dòng 3).
- **Không rút ra được từ trang chiếu (L08-4-03):** dòng 1 (m) dùng để làm gì. Mọi con số trên mạch đều ở k = 1, khi đó m̂ = g. Không chỗ nào cho thấy m làm khác g.

**Lập luận "bộ tối ưu không đổi bài toán học" (L08-4-05)**
- Đọc được: khi w > 0, mục tiêu ¾·2w lớn hơn w. Do đó g < 0, m < 0, và cả ba bộ tối ưu đều đẩy w lên. Đồ thị cho thấy SGD tăng theo cấp số nhân (×9/8), RMSProp và Adam tăng gần tuyến tính.
- **Chỉ rút ra được một phần:** trang không nói nghiệm đúng là w = 0. Vì thế "w tăng" chưa được đọc thành "w rời xa nghiệm đúng". Hai mốc "vượt ở bước 12, 16" là chi tiết, không phải kết luận.

### 3. Từng công thức chính

- **g (L08-4-01):** đủ. Có ngoặc dưới cho 1/|B|, δ₁∇q₁, δ₃∇q₃. Điều kiện θ = θ⁻ = 0 cho biết vì sao δ = 1 và −10. (Lần trước còn thiếu ngoặc 1/|B|; nay đã sửa.)
- **RMSProp (L08-4-02):**
  - Đủ: ν_j đo độ lớn thường gặp của gradient ở tọa độ j; ρ là phần giữ lại; √ν_j ở mẫu số đưa bước mọi tọa độ về cỡ α; ε_opt là hằng nhỏ.
  - Còn phải đoán: giá trị ν = (1 − ρ)g² = (¼; 25), tức √ν = ½|g|, không có trên trang. Con số ½ trong hình cột và câu "bước đầu dài 2α" vì thế không có đường tính.
- **BƯỚC-ADAM (L08-4-03):**
  - Đủ: β₁, β₂, m, ν và dòng 3 đều có nghĩa. Ô √ν̂ = |g| ở L08-4-04 cho dòng lý do của "−α nhân dấu g".
  - Thiếu: đọc được m đo gì (trung bình trượt của g) và làm gì (thay g ở tử số), nhưng không biết vì sao cần m.
- **L08-4-05:** δ = ¾·2w − w, có ngoặc dưới ghi y; g = −δ. Đọc được đủ.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Tình trạng | Đánh giá |
|---|---|---|
| G1: "nhân mọi phần thưởng với 2" | **Đã làm** | Tốt: giới hạn có nghĩa trong học tăng cường, số liệu không đổi |
| G1: câu lý do "từng tọa độ" | **Đã làm** | Câu có, nhưng "Bước α hợp gradient 10" vẫn hơi cụt. Câu khẳng định "chậm" mà ví dụ không đỡ (xem G2 dưới) |
| G1: mũi tên "g gấp đôi" tới (½; −5) | **Đã làm** | Mũi tên đã đúng chỗ. Hai trục khác tỉ lệ (xem G3) |
| G2: câu cho dòng m ở L08-4-03 | **Chưa làm** | Chỗ hổng lớn nhất còn lại |
| G3: hàng phi ví dụ "chia chung cho ‖g‖" | **Chưa làm** | Khung khái niệm vẫn thiếu phi ví dụ |
| G3: ô √ν̂ = \|g\| | **Đã làm** | Tốt: câu "−α nhân dấu g" có dòng lý do |
| G3: nhãn "giữ nguyên" trên hình | **Đã làm** | Tốt: hình mang được kết luận |
| G4: hình cột cơ chế chia | **Đã làm** | Tốt, nhưng cột bước (¼, ½) bị cột 10 làm lùn, khó thấy (xem G4) |
| G4: câu Atari trên trang nội dung | **Đã làm** | Dòng khóa L08-4-00 đã có trang nội dung đỡ |
| G4: giảm ký hiệu nội dòng L08-4-02 | **Chưa làm** | Còn 6 ký hiệu nội dòng |
| G5: bài tập không lặp trang chiếu | **Chưa làm** | (a), (b), (d) có đáp số ở L08-4-01, L08-4-04 |
| G6: thêm C = 1 | **Đã làm** | Đúng |
| G6: "không chặn" | **Chưa làm** | Đề xuất lần này thay bằng cách nhẹ hơn: nêu nghiệm đúng w = 0 |
| G6: câu chi phí | Làm một phần | "Adam lưu thêm m, ν." đủ chủ vị nhưng chưa nói lưu bao nhiêu |
| G7: "≈ 1,51α" trong lời giải | **Đã làm** | Tốt: lời giải nối được 2α → 1,51α → α và "Adam đi α từ bước đầu" |

---

## Kiểm trình tự NT-RL-14 (mười bước)

**Cả bài:** đúng thứ tự.
1. Bài toán: L08-1-06.
2. Ví dụ: L08-1-07.
3. Ứng dụng có nguồn: L08-1-09.
4. Tính chất: L08-2-11 → 2-13, sau vòng rút gọn của cách làm thô.
5. Ý tưởng kèm một cập nhật tính tay: L08-3-08.
6. Listing: L08-3-09, 3-10.
7. Chạy tay hiện dần: L08-3-11.
8. Cài đặt: L08-3-13.
9. Đánh giá: L08-3-14 → 3-19, có trang tổng kết phần còn mở L08-3-17.
10. Cải tiến (mạch 4, mạch 5), rồi bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L08-5-08).

Riêng trang trường hợp riêng L08-3-12 chen giữa bước 7 và bước 8; chỗ này ngoài phạm vi chấm.

**Vòng rút gọn của mạch 4:**

| Bước | Trang | Tình trạng |
|---|---|---|
| Giới hạn bằng một con số | L08-4-01 | Có ("gấp đôi, chọn lại α", "chậm gấp 10"). Nối đúng với dòng "bước học chung mọi tọa độ" ở L08-3-17 |
| Ý tưởng, một bước tính tay | L08-4-02 | Có, kèm hình cột |
| Giới hạn mở sang Adam | L08-4-02 ("bước đầu dài 2α") | Có, đúng chỗ |
| Dòng đổi được tô | L08-4-03 | Có. Dòng 1 (m) không có giới hạn hay ý tưởng đi trước |
| Chạy tay trên cùng dữ liệu, hiện dần | L08-4-04 | Có |
| Kết quả, đánh giá | L08-4-04, 4-05 | Có: bất biến theo thang, bộ ba còn nguyên, chi phí |
| Câu hỏi | L08-4-06 | Có, phương án nhiễu tốt (bước 1 của RMSProp, bước Adam, bước SGD) |
| Bài tập | L08-4-07 | Có, nhưng ba trong bốn câu có đáp số trên trang chiếu |

**Điểm trừ "Mạch dẫn dắt":**
1. **L08-4-03:** dòng m xuất hiện mà không có giới hạn hay ý tưởng nào dẫn tới.
2. **L08-4-07:** câu (a), (b), (d) lặp kết quả của L08-4-01 và L08-4-04, nên bài tập không đẩy câu hỏi của mạch thêm bước nào.

**Đối chiếu yêu cầu của tác giả:**
- Bìa và dòng khóa: dòng khóa có năm cụm, đều là kiến thức thu được sau mạch, và nay đều có trang nội dung đỡ. Đạt.
- Khung khái niệm của bước thích nghi:
  - đã có định nghĩa (L08-4-02), ví dụ (hình cột, dòng thay số), tính chất (bất biến theo thang; bước đầu bằng −α nhân dấu g), liên hệ thực tế (Atari, L08-4-02);
  - **vẫn thiếu phi ví dụ** vi phạm đúng một thuộc tính.
- "Trường hợp riêng": đạt (L08-4-03).
- Tên ở lần dùng đầu:
  - SGD, RMSProp, Adam, bias correction có tên đầy đủ;
  - "adaptive moment estimation" chưa có nghĩa tiếng Việt, mà chữ "moment" là từ lạ với sinh viên;
  - nit: listing L08-4-03 vẽ "v" trong khi câu ngay dưới và mọi công thức viết ν, chênh nhau trên cùng một trang.
- Cụm cụt:
  - "Bước α hợp gradient 10…" (L08-4-01);
  - "Lưu ý: ρ = ¾, ν từ 0: bước đầu dài 2α." (L08-4-02, hai dấu hai chấm nối nhau);
  - "Adam lưu thêm m, ν." (L08-4-05, thiếu bối cảnh chi phí).
- Ranh giới và giả thiết: không lấn sang Bài 09. "Bộ ba bất ổn còn nguyên" khớp L08-6-01 và L08-6-03. Đạt.

**Mật độ (ước lượng, nên kiểm bằng `deck_lint.py`):**

| Trang | Ký hiệu nội dòng | Âm tiết | Nhận xét |
|---|---|---|---|
| L08-4-01 | 3 | khoảng 38–42 | sát trần 40 |
| L08-4-02 | 6 | khoảng 37 | vượt trần 4 ký hiệu |
| L08-4-03 | 3 | — | đạt |
| L08-4-04 | 5–6 | — | vượt trần 4 ký hiệu (−α, g, β₁, β₂, ε_opt ≈ 0, g) |
| L08-4-05 | 5 | — | vượt trần 4 ký hiệu (C = 1, γ, w₀, w, m, ν) |

Deck đang đúng 72 trang (10 + 16 + 22 + 8 + 9 + 7), nên mọi đề xuất dưới đây giữ mạch ở 8 trang.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

**G1. L08-4-03 và L08-4-07: cho dòng m một lý do và một con số (ưu tiên cao nhất, đang chặn ba tiêu chí).**
- Dưới listing, gộp hai gạch đầu dòng thành: "Dòng 1 giữ hướng của các lô trước; dòng 3 bù phần lệch về 0 do m, ν bắt đầu từ 0 (hiệu chỉnh độ chệch, bias correction)." Giữ câu "trường hợp riêng".
- Ở L08-4-07, thay câu (d) (đáp số đã có ở L08-4-04) bằng: "Bước thứ hai trên lô {τ₀, τ₁}, θ⁻ = (0; 0), từ θ sau bước Adam đầu. So bước Adam với bước SGD."
- Đáp số tôi đã tính lại để tác giả đối chiếu:
  - θ = (¼; −¼);
  - τ₀: y = 2, q = −¼, δ = 9/4; τ₁: y = 1, q = ½, δ = ½;
  - g₂ = (−½; −9/8);
  - SGD đi (⅛; 9/32), tức θ_nh **tăng**;
  - Adam: m₂ = (−0,14; 0,7875), ν₂ ≈ (0,00125; 0,1012), m̂ ≈ (−0,737; 4,145), √ν̂ ≈ (0,790; 7,114);
  - bước Adam ≈ (0,233; −0,146), tức θ_nh **vẫn giảm**, vì m còn nhớ mẫu Quá nhiệt.
- Gộp (a) và (b) thành một câu ôn. Giữ (c): bước khoảng (0,79; −0,79), tức 3,16α, là phi ví dụ rất rõ cho dòng 3.

**G2. L08-4-01 và L08-4-04: nói đúng điều bước thích nghi làm được, thêm phi ví dụ.**
- L08-4-01, thay câu kết bằng một câu trung tính, đủ nghĩa: **"Một bước học α chung: tọa độ có gradient 10 đi bước dài gấp 10 tọa độ có gradient 1."** Câu này không khẳng định "chậm" là hại, điều mà ví dụ không đỡ.
- L08-4-04, thêm hàng **"chia chung cho ‖g‖"** (số trong ô không tính âm tiết):
  - mẫu số √101 ≈ 10,05;
  - bước ≈ (0,025; −0,249);
  - khi g gấp đôi, bước vẫn ≈ (0,025; −0,249).
- Kèm một câu: "Chia chung cho ‖g‖ cũng không đổi theo thang, nhưng tọa độ gradient 1 vẫn đi bước nhỏ gấp 10: không theo từng tọa độ." Đây là phi ví dụ vi phạm đúng thuộc tính "từng tọa độ".
- Đổi Kết luận thành: "Kết luận: bước thích nghi không đổi khi g gấp đôi, nhưng khác hướng SGD." Câu này trung thực: trên lô này, mũi tên SGD chỉ thẳng về cực tiểu của L_B.
- Để vừa trần:
  - bỏ câu "Bước đầu Adam: −α nhân dấu g…", vì ô √ν̂ = |g|, cột Bước và lời giải L08-4-06 đã mang ý này;
  - chuyển "mọi β₁, β₂" vào nhãn hàng Adam;
  - bỏ nhãn hình "bằng nửa RMSProp" (bảng đã cho).

**G3. L08-4-01 và L08-4-04: hai trục cùng tỉ lệ.**
- Hiện một đơn vị trục θ_ch dài khoảng 140 px, một đơn vị trục θ_nh chỉ khoảng 70 px:
  - mũi tên RMSProp (½; −½) hiện ra nghiêng khoảng 27°, trái với nhãn "hai tọa độ bằng nhau";
  - mũi tên SGD tỉ lệ 1 : 10 hiện ra thành 1 : 5.
- Đề xuất cho L08-4-04 giữ khung lớn cho SGD (trục θ_nh tới −5) và thêm một khung phóng to 4 lần quanh gốc:
  - hai trục cùng tỉ lệ, kẻ mờ đường chéo 45°;
  - chỉ vẽ RMSProp (½; −½) và Adam (¼; −¼) trên cùng đường chéo;
  - ghi "cùng hướng, Adam bằng nửa";
  - nhãn "giữ nguyên" đặt cạnh khung phóng to.
- L08-4-01 chỉ cần đặt hai trục cùng tỉ lệ (θ_ch tới 1, θ_nh tới −5 thì hình hẹp và cao, vẫn vừa nửa phải trang).

**G4. L08-4-02: đường tính cho ν, hình cột dễ đọc hơn, giảm ký hiệu nội dòng.**
- Sửa công thức hiển thị thứ hai thành: "ν = ¼g² = (¼; 25): −α g/√ν = −¼(−1/(1/2); 10/5) = (½; −½)". Khi đó con số ½ trong hình và hệ số 2α có đường tính.
- Đổi Lưu ý thành: "Lưu ý: ν bắt đầu từ 0 nên bước đầu dài 2α."
- Chuyển chú thích "ρ: hệ số giữ lại", "ε_opt: hằng nhỏ" thành ngoặc dưới trong công thức hiển thị. Trang còn khoảng 2 ký hiệu nội dòng.
- Hình cột:
  - tách hai hàng: hàng trên "thang" (|g_j|, √ν_j, trục 0–10), hàng dưới "bước" (SGD và RMSProp, trục 0–3);
  - ở hàng dưới, ¼ với 5/2 thấy rõ là lệch, ½ với ½ thấy rõ là bằng;
  - xếp hai nhóm θ_ch, θ_nh theo cùng một thứ tự, không đối xứng gương.
- Thêm vào câu Atari một cụm: "…, các trò có thang điểm khác nhau", để nối với "nhân mọi phần thưởng với 2".

**G5. L08-4-05: cho "w tăng" một nghĩa, bỏ chi tiết thừa.**
- Kết luận: "Kết luận: cả ba làm w tăng, xa dần nghiệm đúng w = 0; SGD nhân 9/8 mỗi bước, bước thích nghi cỡ α." Câu này không cần chứng minh "không chặn": dãy tăng từ w₀ > 0 không thể về 0. (Tác giả kiểm lại với ghi chú rằng mọi phần thưởng trên mảnh này bằng 0.) Hai mốc 12 và 16 đã có trên hình.
- Dòng điều kiện: "Mảnh hai trạng thái của mạch 3, không mạng mục tiêu (C = 1):". γ = ¾ và w₀ = 1 đã ghi ở chân hình, nên bỏ khỏi chữ để còn 4 ký hiệu nội dòng.
- Chi phí: "Chi phí: Adam lưu thêm hai vector m, ν cùng cỡ tham số."

**G6. L08-4-03 (tinh chỉnh).**
- Thêm ghi chú: "▷ m, ν, k_opt: trạng thái bộ tối ưu, giữ qua các lần gọi; k_opt tăng sau lệnh gọi (DQN dòng 2.4.3), nên k_opt + 1 là số thứ tự bước hiện tại". Khi đó các biến m, ν, k_opt không còn hiện ra từ chỗ không có trong chữ ký hàm.
- Thêm nghĩa tiếng Việt cho tên: "(adaptive moment estimation, ước lượng mô-men thích nghi)". Thống nhất phông chữ ν trong listing.

**G7. L08-4-06:** giữ nguyên. Câu hỏi và lời giải đã tốt.

**Bố cục đề xuất (vẫn 8 trang):**
1. Tiêu đề.
2. Giới hạn thật, câu kết trung tính, hai trục cùng tỉ lệ (G2, G3).
3. RMSProp, có đường tính ν, hình cột hai hàng, câu Atari (G4).
4. BƯỚC-ADAM, có câu cho dòng 1 (G1, G6).
5. Chạy tay, có phi ví dụ ‖g‖, kết luận "khác hướng SGD", khung phóng to (G2, G3).
6. Bộ tối ưu không đổi bài toán, có nghiệm đúng w = 0 (G5).
7. Câu hỏi (giữ nguyên).
8. Bài tập, có bước thứ hai của Adam (G1).

---

## Câu hỏi cho tác giả

1. **Lợi ích thật của bước theo tọa độ.** Trên lô {τ₁, τ₃}, giữ mục tiêu cố định, L_B giảm từ 25,25 như sau:
   - sau bước SGD: còn 6,31;
   - sau bước RMSProp: còn 20,25;
   - sau bước Adam: còn 22,63.

   Lý do: hai tọa độ có cùng độ cong, chỉ khác sai số. Lợi ích thật của bước theo tọa độ (độ cong hay thang khác nhau giữa các tham số, kéo dài qua nhiều lô) không tính tay được nếu không có cách tham số hóa thứ hai, mà điều đó trái TB25. G2 nằm trong luật: nói trung thực "khác hướng SGD" và đưa phi ví dụ ‖g‖. Tác giả có muốn thêm một dòng kết quả từ nguồn ngoài (Kingma và Ba, 2015) không? Tôi không trừ điểm vì phần cần cách tham số hóa thứ hai.
2. **Cách dẫn bài tập.** Các trang "Bài tập: …" của cả bài đều dẫn bài trong ghi chú (ở đây là 08.5). Luật ghi "một bài của tệp bài tập" (theo L08-6-05 là 08.9). Tác giả xác nhận cách dẫn nào là chuẩn? Tôi không trừ điểm vì điều này.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8 (lên 8,5): giới hạn thang và lý do từng tọa độ đã có trên trang, nhưng ví dụ không đỡ câu "đi chậm gấp 10" (L08-4-01) và chưa nối thang thưởng với các trò Atari. |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước và lý do của RMSProp và dòng hiệu chỉnh độ chệch, khớp listing và bảng chạy tay, nhưng dòng m của BƯỚC-ADAM chỉ có công thức, không lý do, không con số (L08-4-03). |
| Mạch dẫn dắt | 8,5 | 8 (lên 8,5): chuyển từ L08-4-01 sang L08-4-02 đã có lý do và vòng rút gọn khép đủ; còn dòng m không có lời dẫn, và bài tập L08-4-07 lặp ba đáp số của trang chiếu. |
| Trực quan hóa | 8,5 | 8 (lên 8,5): hình cột, mũi tên gấp đôi và nhãn "giữ nguyên" mang ý chính, nhưng hai trục khác tỉ lệ làm mũi tên RMSProp trông không chéo (L08-4-04), và cột bước bị cột 10 làm lùn (L08-4-02). |
| Liên kết ví dụ–toán | 8,5 | 8 (lên 8,5): mọi ký hiệu đã có nghĩa và có dòng thay số, kể cả 1/\|B\| và √ν̂ = \|g\|; còn ν = (¼; 25), tức đường tính của ½ và 2α, chưa có trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: bất biến theo thang có số và dòng lý do; còn "bước theo tọa độ tốt hơn" chỉ được khẳng định mà ví dụ không đỡ, và "w tăng" ở L08-4-05 chưa gắn với nghiệm đúng w = 0. |
| Từ lý thuyết đến thuật toán | 8 | 8: dòng ν gắn với giới hạn thang, dòng 3 gắn với bước đầu 2α, còn dòng 1 (m) không gắn với tính chất nào đã nêu. |
