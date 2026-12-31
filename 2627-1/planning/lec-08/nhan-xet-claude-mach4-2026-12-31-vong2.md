# Nhận xét của Claude CLI (thay Codex): mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43`; 8 trang (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,79).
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
# Báo cáo góp ý (lần 2): Bài 08, mạch 4 "Bộ tối ưu thích nghi" (L08-4-00 → L08-4-07)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Trong DQN, BƯỚC-GRADIENT đi một bước −αg. Vì vậy độ dài bước tỉ lệ với thang của gradient. Trên lô {τ₁, τ₃} ở Nóng, g = (−1; 10) và bước SGD là (¼; −5/2). Chỉ cần nhân hàm mất mát với 2, bước đã dài gấp đôi (L08-4-01). Mạch đưa ra RMSProp: mỗi tọa độ chia bước cho độ lớn gradient của chính nó. Tiếp theo là Adam: thêm trung bình trượt m và hiệu chỉnh độ chệch, vì ν bắt đầu từ 0 làm bước đầu của RMSProp dài 2α. Mạch chạy tay ba bộ tối ưu trên cùng một lô, rồi chỉ ra rằng trên mảnh hai trạng thái cả ba đều làm w tăng: bộ tối ưu chỉ đổi bước, không đổi bài toán học (L08-4-05).

**Không rút ra được từ trang chiếu (L08-4-01):**
- Bước phụ thuộc thang thì hại gì. Trang chỉ ghi "bước SGD gấp đôi" mà không nêu hệ quả, chẳng hạn mỗi lần thang thưởng hay thang mất mát đổi thì phải chọn lại α, và mỗi trò Atari có thang điểm khác nhau.
- Vì sao lời giải phải tính **theo từng tọa độ**. Con số trên trang (nhân L_B với 2) chỉ cho thấy cần bước **không đổi theo thang chung**. Chia cho ‖g‖ cũng sửa được điều này.
- Câu "Cần bước theo độ lớn gradient từng tọa độ" đọc theo nghĩa đen lại đúng là SGD: bước SGD vốn đã theo độ lớn gradient của từng tọa độ. Ý định là "bước **không phụ thuộc** độ lớn gradient", nhưng câu nói ngược lại.

### 2. Từng phương pháp

**SGD (L08-4-01)**
- Ý tưởng: đi ngược gradient của lô một khoảng α chung.
- Cách chạy: tính sai số của từng mẫu, nhân với hướng làm dự đoán của mẫu đó tăng, lấy trung bình rồi đổi dấu để được g, sau đó đi −αg.
- Liên hệ: dòng 2 được tô ở L08-4-03 cho thấy đây chính là BƯỚC-GRADIENT của mạch trước.

**RMSProp (L08-4-02)**
- Ý tưởng: mỗi tọa độ chia bước cho độ lớn gradient thường gặp ở tọa độ đó.
- Cách chạy: mỗi tọa độ giữ một trung bình trượt của bình phương gradient. Mỗi bước, trung bình này giữ lại một phần giá trị cũ (theo ρ) và thêm phần mới. Bước bằng α nhân gradient, chia cho căn của trung bình đó.
- Vì sao giải được vấn đề: gradient 1 và 10 cho hai bước bằng nhau, (½; −½). Mình **tự suy ra** được rằng g gấp đôi thì √ν cũng gấp đôi nên bước không đổi. **Trang không viết ra điều này (L08-4-02, L08-4-04)**, nên vòng "giới hạn bằng con số gấp đôi → kết quả" chưa khép lại trên mặt trang.
- Khác SGD: bước riêng cho từng tọa độ, không tỉ lệ với thang.
- **Không rút ra được từ trang chiếu:**
  - tên đầy đủ của RMSProp;
  - chữ "thích nghi" trong tên mạch nghĩa là gì (L08-4-00, L08-4-02);
  - bước nào tốt hơn. Mình tự tính được rằng, với mục tiêu giữ cố định, cực tiểu của L_B ở (½; −5), nên mũi tên SGD chỉ thẳng vào đó, còn mũi tên chéo của RMSProp thì không. Trang không nói lợi ích của RMSProp là bất biến theo thang chứ không phải hướng đi tốt hơn trên lô này.

**Adam (L08-4-03, L08-4-04)**
- Ý tưởng: dùng trung bình trượt m của g thay cho g, và chia m, ν cho 1 − βᵏ để bỏ phần lệch về 0.
- Cách chạy:
  1. Cập nhật m.
  2. Cập nhật ν.
  3. Phóng to m, ν bù cho phần lệch do bắt đầu từ 0.
  4. Bước bằng α nhân m̂, chia cho căn ν̂.
- Vì sao giải được vấn đề: dòng "Lưu ý" ở L08-4-02 nói bước đầu của RMSProp dài 2α. Ở bước đầu, Adam có bước (¼; −¼), bằng nửa RMSProp.
- Khác RMSProp: có m và có dòng hiệu chỉnh. Đặt β₁ = 0, β₂ = ρ và bỏ dòng 3 thì Adam trở về RMSProp.
- **Không rút ra được từ trang chiếu (L08-4-03):**
  - Vì sao dùng m thay g. Trang chỉ ghi "thay g bằng trung bình trượt m". Ở k = 1 thì m̂ = g, và câu hỏi L08-4-06 cũng dùng lại cùng g, nên không chỗ nào cho thấy m làm gì.
  - β₁, β₂ là gì. Trang chỉ ghi "cho trước"; mình đoán đó là hệ số giữ lại, giống ρ.
  - m, v được khởi tạo ở đâu trong DQN.

**Lập luận "bộ tối ưu không đổi bài toán" (L08-4-05)**
- Trên mảnh hai trạng thái với γ = ¾, khi w > 0 thì mục tiêu lớn hơn dự đoán, nên gradient âm. Mẫu số của RMSProp và Adam dương, m của Adam là trung bình các số âm. Vì vậy cả ba bộ tối ưu đều đẩy w lên. Đồ thị cho thấy cả ba đường tăng trong 4 bước.
- **Không rút ra được từ trang chiếu:**
  - "tăng" có phải là phân kỳ (không chặn) hay không;
  - vì sao đường SGD lại thấp nhất. Mình dễ kết luận nhầm rằng bộ tối ưu thích nghi làm phân kỳ nhanh hơn, trong khi SGD nhân 9/8 mỗi bước (cấp số nhân), còn Adam chỉ cộng khoảng α mỗi bước. Đến k = 20, SGD đạt khoảng 10,5, Adam khoảng 6.

### 3. Từng công thức chính

**g (L08-4-01).**
- δᵢ: mục tiêu trừ dự đoán của mẫu i. ∇qᵢ: hướng làm dự đoán tăng.
- Lấy trung bình qua lô rồi đổi dấu. Suy được δ₁ = 1, δ₃ = −10 từ θ = θ⁻ = 0.
- Chỗ phải đoán: hệ số −½ trên trang là 1/|B|, còn "hệ số ½ của L_B" trong câu bên dưới là một số ½ khác, nằm trong 1/(2|B|) ở L08-2-05. Vì |B| = 2, hai số trùng nhau, nên sinh viên dễ hiểu là "bỏ −½ trong dòng g".

**RMSProp (L08-4-02).**
- ν_j: trung bình trượt của g_j², đo độ lớn thường gặp của gradient ở tọa độ j. ρ: phần giữ lại từ giá trị cũ.
- √ν_j ở mẫu số: đưa bước của mọi tọa độ về cỡ α. ε_opt: hằng tránh chia cho 0. Cả ba đều đã có chú thích.
- Dòng thay số đủ, từ ν = (¼; 25) đến bước (½; −½).
- Hệ số 2α suy được từ √ν = (½; 5) = ½|g|.

**BƯỚC-ADAM (L08-4-03, L08-4-04).**
- Dòng 1, 2: hai trung bình trượt. Dòng 3: hiệu chỉnh độ chệch. Dòng 4: bước.
- β₁, β₂ chưa có nghĩa trên trang.
- Dòng thay số ở L08-4-04 cho m̂ = g, √ν̂ = (1; 10). Đẳng thức ν̂ = (1 − β₂)g²/(1 − β₂) = g² thì phải tự tính.
- **Câu "Bước đầu Adam là α nhân dấu g" sai dấu (L08-4-04).** α·dấu(g) = ¼·(−1; 1) = (−¼; ¼), trái với bảng (¼; −¼). Đúng phải là "−α nhân dấu g".

**Chuỗi suy ra ở L08-4-05.**
- δ = ¾·2w − w: mục tiêu (ngoặc dưới ghi y) trừ dự đoán. g = −δ.
- Ở mọi bước, dấu của bước ngược dấu g (hay ngược dấu m).
- Chú thích "C = 1" chỉ nằm trong chân đồ thị. Vẫn đọc được.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Tình trạng | Đánh giá |
|---|---|---|
| G1: đổi giới hạn thành "bước SGD tỉ lệ thang gradient", kèm con số gấp đôi | **Đã làm** (L08-4-00, L08-4-01) | Tốt: giới hạn không còn bị chính ví dụ bác bỏ. Còn hai chỗ: chuyển sang "theo từng tọa độ" thiếu lý do, và câu cuối của L08-4-01 nói ngược ý |
| G1: liên hệ thực tế Atari (thang điểm khác nhau; Mnih và cộng sự dùng RMSProp) | Chưa làm | Mạch vẫn không có liên hệ thực tế nào |
| G1: sửa hình, bỏ câu "tọa độ chậm" | Bỏ câu: đã làm. Hình: chưa sửa | Hình chỉ có một mũi tên SGD, không vẽ mũi tên gấp đôi, tức chưa vẽ đúng giới hạn mà trang nêu |
| G2: chú thích ε_opt | Đã làm | Tốt |
| G2: con số mở ra Adam (bước đầu 2α) | Đã làm ("Lưu ý") | Tốt: Adam giờ có giới hạn đi trước listing |
| G2: hình hai cặp cột thay "Trực quan." | Chưa làm | L08-4-02 vẫn chỉ có chữ và công thức |
| G3: câu ý tưởng Adam, nêu vai trò của m | Làm một nửa | Có "thay g bằng m" nhưng không nói vì sao |
| G3: đổi tên `adam_step` thành BƯỚC-ADAM | Đã làm | Tốt |
| G3: câu quan hệ RMSProp–Adam | Đã làm | Chưa dùng chữ "trường hợp riêng" như yêu cầu của tác giả |
| G3: thống nhất ν/v | Chưa làm | Listing trong ảnh dùng v, chữ dưới listing dùng ν |
| G4: sửa nhãn "cùng độ dài" | Đã làm ("hai tọa độ bằng nhau", "Adam = nửa RMSProp") | Tốt |
| G4: dòng "bước đầu không phụ thuộc β" | Đã làm | **Sai dấu** (xem trên) |
| G4: cột "Q ở Nóng sau bước" | Chưa làm | Bảng vẫn chưa trả lời "bước nào tốt hơn, theo nghĩa nào" |
| G5: nhắc lại γ = ¾ | Đã làm | Tốt |
| G5: hình đường w theo bước | Đã làm, có thêm RMSProp | Tốt; số liệu khớp: SGD nhân 9/8; Adam 1,25; 1,5; … |
| G5: kết luận "tăng không chặn; Adam đổi tốc độ, không đổi chiều" | Chưa làm | Với trục 4 bước, sinh viên dễ hiểu sai thứ hạng |
| G5: dòng chi phí m, ν | Đã làm | Tốt |
| G6: câu hỏi không trùng bài tập | Đã làm (bước thứ hai của RMSProp) | Rất tốt: các phương án nhiễu là bước 1, bước Adam, bước SGD. Câu hỏi còn cho thấy độ chệch của RMSProp giảm dần |
| G6: sửa bài tập (gộp a và b, đổi d), dẫn bài 08.9 | Chưa làm | (a), (b), (d) vẫn có đáp số ngay trên L08-4-01 và L08-4-04 |
| Khung khái niệm: phi ví dụ, liên hệ thực tế, tên RMSProp | Chưa làm | Còn thiếu cả ba |

Tóm lại, lỗi nặng nhất của lần trước (giới hạn bị chính ví dụ bác bỏ) đã được gỡ, và hai trang L08-4-05, L08-4-06 tiến bộ rõ. Phần còn lại tập trung ở bốn việc:
- khép vòng "giới hạn → kết quả";
- nêu vai trò của m;
- thêm phi ví dụ và liên hệ thực tế;
- sửa bài tập.

---

## Kiểm trình tự NT-RL-14 (mười bước) cho Bài 08

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-06 | đúng chỗ |
| 2. Ví dụ | L08-1-07, 1-08 | đúng chỗ |
| 3. Ứng dụng có nguồn | L08-1-09 | đúng chỗ |
| 4. Tính chất | mạch 2 (L08-2-11…2-13) | đúng chỗ |
| 5. Ý tưởng kèm một cập nhật tính tay | L08-3-08 | đúng chỗ |
| 6. "Thuật toán." với listing | L08-3-09, 3-10 | đúng chỗ |
| 7. Chạy tay hiện dần | L08-3-11 | đúng chỗ |
| 8. Cài đặt | L08-3-13 | đúng chỗ |
| 9. Đánh giá | L08-3-12, 3-14…3-19 | đúng chỗ |
| 10. Cải tiến, rồi bài tập | **mạch 4**, mạch 5 | xem bảng dưới |

Vòng rút gọn của mạch 4:

| Bước của vòng | Trang | Tình trạng |
|---|---|---|
| Giới hạn bằng một con số | L08-4-01 | Có (bước gấp đôi). Bước nhảy sang "từng tọa độ" thiếu lý do |
| Ý tưởng, một bước chạy tay (RMSProp) | L08-4-02 | Có |
| Giới hạn cho Adam | L08-4-02 ("bước đầu dài 2α") | Có, đặt trước listing: **đã sửa** |
| Dòng đổi được tô | L08-4-03 | Có. Thiếu chú thích "dòng tô: …" như các listing khác |
| Chạy tay trên cùng dữ liệu | L08-4-04 | Có, hiện dần |
| Kết quả, đánh giá một dòng | L08-4-04, 4-05 | Có giới hạn (bộ ba bất ổn) và chi phí. **Thiếu dòng kết quả đối chiếu với con số mở vòng:** không trang nào cho thấy g gấp đôi thì bước RMSProp hay Adam giữ nguyên |
| Câu hỏi | L08-4-06 | Có, tốt |
| Bài tập | L08-4-07 | Có. Lặp số trên trang; dẫn bài 08.5 của ghi chú, không dẫn bài của tệp bài tập (08.9, theo L08-6-05) |

Điểm trừ "Mạch dẫn dắt":
1. Vòng cải tiến chưa khép: giới hạn mở bằng con số "gấp đôi" mà kết quả không quay lại con số đó.
2. Chuyển từ "theo thang" sang "theo từng tọa độ" thiếu lý do (L08-4-01).
3. Bài tập lặp lại trang chiếu.

**Đối chiếu yêu cầu của tác giả**
- **Bìa và dòng khóa** (L08-4-00): bốn cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Khung khái niệm:** RMSProp và Adam có định nghĩa và ví dụ. Có tính chất: bất biến theo thang (chỉ ngầm hiểu), bước đầu bằng −α nhân dấu g. Còn thiếu:
  - **phi ví dụ**;
  - **liên hệ thực tế**.
- **"Trường hợp riêng":** L08-4-03 có nội dung nhưng chưa dùng đúng chữ "trường hợp riêng".
- **Tên ở lần dùng đầu:** RMSProp chưa có tên đầy đủ; chữ "thích nghi" chưa được giải thích; β₁, β₂ chưa có nghĩa.
- **Ranh giới, giả thiết:** không lấn sang Bài 09. Câu "bộ ba bất ổn còn nguyên" đúng với ghi chú.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

**G1. L08-4-04: khép vòng giới hạn → kết quả, thêm phi ví dụ, sửa dấu (ưu tiên cao nhất).**
- Thêm cột **"Bước khi g gấp đôi"** vào bảng. Số trong ô không tính âm tiết.
  - SGD: (½; −5)
  - RMSProp: (½; −½)
  - Adam: (¼; −¼)

  Cột này trả lời thẳng con số mở vòng ở L08-4-01.
- Thêm hàng **"chuẩn hóa chung, g/‖g‖"**, làm phi ví dụ vi phạm đúng một thuộc tính ("từng tọa độ"):
  - tử số g, mẫu số ‖g‖ ≈ 10,05;
  - bước ≈ (0,025; −0,249), khi g gấp đôi vẫn ≈ (0,025; −0,249).

  Kèm một câu: "Chuẩn hóa chung không đổi theo thang nhưng giữ hướng của g, nên không phải bước theo tọa độ." Hàng này giải thích luôn vì sao cần chia **theo từng tọa độ**.
- Sửa "Bước đầu Adam là α nhân dấu g" thành "**−α nhân dấu g**" (hoặc "α, ngược dấu g").
- Lấy chỗ cho các ý trên:
  - bỏ dòng "Với ρ = ¾, bước RMSProp gấp đôi bước Adam", vì nhãn hình "Adam = nửa RMSProp" đã nói điều này;
  - bỏ dòng "Cùng g = (−1; 10), α = ¼", vì góc hình đã ghi.

  Câu liên hệ thực tế đặt vào chỗ trống: "Mnih và cộng sự (2015) huấn luyện DQN trên Atari bằng RMSProp."
- Tùy chọn, để tránh hiểu lầm "mũi tên chéo thì tốt hơn": nối dài nét đứt của SGD bằng nét xám, ghi "về cực tiểu (½; −5) của L_B, mục tiêu cố định". Lợi ích của bước theo tọa độ là bất biến theo thang, không phải hướng tốt hơn trên mọi lô.

**G2. L08-4-01: sửa câu kết và hình.**
- Thay "Cần bước theo độ lớn gradient từng tọa độ." bằng: "α chung: tọa độ có gradient lớn gấp 10 đi xa gấp 10; cần bước không đổi theo thang, cho từng tọa độ."
- Tránh nhầm hai số ½: viết "Nhân L_B với 2 thì g = (−2; 20): bước SGD gấp đôi", hoặc ghi chú dưới −½ của dòng g là "1/|B|".
- Hình: thêm một mũi tên nhạt từ gốc tới (½; −5), ghi "g gấp đôi" (3 âm tiết, không tính). Khi đó hình vẽ đúng giới hạn mà trang nêu.

**G3. L08-4-03: vai trò của m, khởi tạo, "trường hợp riêng".**
- Câu mở: "Adam (adaptive moment estimation) thay g bằng trung bình trượt m để làm mượt hướng qua các lô, và sửa bước đầu dài 2α của RMSProp."
- Thêm hai chú thích vào listing:
  - "▷ β₁, β₂: hệ số giữ lại của m, v, như ρ";
  - "▷ m, v ← 0 khi khởi tạo θ".
- Ghi "▷ dòng tô: thay bước SGD" cho cùng quy ước với L08-3-09.
- Câu cuối: "RMSProp là trường hợp riêng của BƯỚC-ADAM khi β₁ = 0, β₂ = ρ và bỏ dòng 3."
- Thống nhất một ký hiệu (ν hoặc v) giữa listing và chữ.

**G4. L08-4-02: tên, chữ "thích nghi", nối dòng 3 của Adam.**
- Đổi tiêu đề thành "RMSProp (root mean square propagation): bước thích nghi theo từng tọa độ". Tiêu đề không tính âm tiết, và giải thích được cả tên lẫn chữ "thích nghi".
- Có thể thay dòng "Trực quan." bằng: "Trực quan. g gấp đôi thì √ν gấp đôi: bước giữ (½; −½)". Nếu làm vậy thì ở G1 chỉ cần giữ cột cho Adam.

**G5. L08-4-06: dùng lời giải để cho thấy dòng 3 của Adam làm gì.**
- Thêm vào lời giải: "ν_k = (1 − ρᵏ)g², nên bước RMSProp dài α/√(1 − ρᵏ): 2α; 1,51α; 1,32α; …, giảm dần về α. Dòng 3 của BƯỚC-ADAM chia ν cho đúng (1 − βᵏ), nên với cùng g, bước Adam giữ (¼; −¼)."
- Nếu có chỗ, vẽ một hình nhỏ: độ dài bước (theo đơn vị α) theo k = 1…4. RMSProp: 2; 1,51; 1,32; 1,21. Adam: đường ngang ở 1.

Đây là dòng lý do còn thiếu, nối "lệch về 0" với dòng 3 của listing.

**G6. L08-4-05: "tăng không chặn" và thứ hạng dài hạn.**
- Đổi kết luận: "Kết luận: cả ba làm w tăng không chặn. SGD nhân 9/8 mỗi bước, như κ₁ ở mạch trước; Adam cộng khoảng α mỗi bước."
- Hình: kéo trục tới k = 20 (SGD ≈ 10,5, Adam ≈ 6), hoặc ghi chú "sau khoảng 12 bước, SGD vượt". Như vậy sinh viên không rút ra kết luận sai rằng bộ tối ưu thích nghi làm phân kỳ nhanh hơn.

**G7. L08-4-07: bài tập không lặp trang, và cho thấy tác dụng của m.**
- Gộp (a) và (b) thành một câu ôn.
- Thay bằng câu mới: "Bước thứ hai trên lô {τ₀, τ₁}, θ⁻ = (0; 0), β₁ = 0,9, β₂ = 0,999. So sánh bước Adam với bước SGD."
  - Đáp số để tác giả kiểm: g₂ = (−½; −9/8).
  - SGD đi (⅛; 9/32), tức θ_nh **tăng**.
  - Adam: m₂ = (−0,14; 0,7875), v₂ ≈ (0,00125; 0,1012), bước ≈ (0,233; −0,146), tức θ_nh **vẫn giảm**, vì m còn nhớ mẫu Quá nhiệt.

  Câu này cho thấy m làm gì mà không cần thêm trang.
- Đổi (d), vì đáp số đã nằm trên L08-4-04 (và trên cột mới ở G1): "Với ε_opt = 0,1, bước đầu của Adam có còn giữ nguyên khi g gấp đôi không?"
- Dẫn bài 08.9 của tệp bài tập, theo L08-6-05.

**G8. Mật độ.**
- L08-4-01 có khoảng 6 công thức nội dòng, vượt luật "≤ 4 ký hiệu nội dòng". Theo G2, gộp "α = ¼: −αg = …" vào hình.
- L08-4-02 và L08-4-03 mỗi trang vẫn đưa vào nhiều ký hiệu cùng lúc (ν, ρ, ε_opt, j; rồi m, β₁, β₂, m̂, ν̂). Coi mỗi công thức cập nhật là một phần tử thì chấp nhận được, nhưng chú thích β ở G3 là cần.

**Bố cục đề xuất, vẫn 8 trang:** tiêu đề → giới hạn thang, có mũi tên gấp đôi (G2) → RMSProp kèm tên, "thích nghi" và 2α (G4) → BƯỚC-ADAM có vai trò m và chữ "trường hợp riêng" (G3) → chạy tay có cột "g gấp đôi", phi ví dụ g/‖g‖ và câu Atari (G1) → bộ tối ưu không đổi bài toán, "không chặn" (G6) → câu hỏi có dòng α/√(1 − ρᵏ) (G5) → bài tập có bước hai của Adam (G7).

---

## Câu hỏi cho tác giả

1. Lợi ích thật của bước theo tọa độ là khi độ cong khác nhau giữa các tham số, chẳng hạn giữa các tầng của mạng. Muốn tính tay điều này thì cần một cách tham số hóa thứ hai của xe đua, trái với TB25. Đề xuất ở G1 (cột "g gấp đôi", phi ví dụ g/‖g‖, nét xám về cực tiểu) nằm trong luật, nhưng chỉ cho thấy lợi ích "bất biến theo thang". Tác giả có muốn thêm một dòng kết quả từ ví dụ khác (được phép theo TB25), kèm nguồn Kingma và Ba (2015), không?
2. Các trang "Bài tập: …" của cả deck đều dẫn bài trong ghi chú (08.3, 08.4, 08.5, 08.6), trong khi luật ghi "một bài của tệp bài tập". Tác giả xác nhận cách dẫn nào là chuẩn? Tôi chưa trừ điểm vì điều này.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: giới hạn "bước tỉ lệ thang" đã đứng được trên ví dụ, nhưng hại của nó và lý do phải tính theo từng tọa độ cần kiến thức ngoài trang (L08-4-01). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước và lý do của RMSProp và hiệu chỉnh độ chệch, nhưng dòng m của BƯỚC-ADAM chỉ có công thức, không có lý do hay lượt chạy tay cho thấy tác dụng (L08-4-03). |
| Mạch dẫn dắt | 7,5 | Mốc 7–8: thứ tự vòng rút gọn đã đúng, nhưng vòng không khép (kết quả không quay lại con số "gấp đôi"), chuyển sang "từng tọa độ" thiếu lý do, và bài tập lặp trang chiếu. |
| Trực quan hóa | 8 | Mốc 8: hình mũi tên ở L08-4-04 và đồ thị w ở L08-4-05 mang ý chính, nhưng hình ở L08-4-01 không vẽ giới hạn "gấp đôi" và L08-4-02 chỉ có chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mọi bước có dòng thay số và ε_opt, γ đã có nghĩa, nhưng β₁, β₂ chưa có nghĩa, câu "α nhân dấu g" sai dấu, và hai số ½ ở L08-4-01 dễ nhầm. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: L08-4-05 có chuỗi suy theo dấu kèm đồ thị, nhưng bất biến theo thang và "bước đầu bằng −α nhân dấu g với mọi β" thiếu dòng lý do, và "tăng" chưa được nối với "không chặn". |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng ν gắn với giới hạn thang, dòng 3 gắn với bước đầu 2α, còn dòng m của BƯỚC-ADAM không gắn với tính chất nào đã nêu. |
