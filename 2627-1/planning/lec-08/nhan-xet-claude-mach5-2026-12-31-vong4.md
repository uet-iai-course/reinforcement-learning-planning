# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `ea05aec`; 9 trang (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tiền xử lý quan sát Atari" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/5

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
# Báo cáo: Mạch 5 "Tiền xử lý quan sát Atari" (L08-5-00 … L08-5-08), bản sau chỉnh sửa

Tôi đã đọc 9 ảnh trong `trang/`, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Mọi con số trên mặt trang tôi đều tính lại, và tất cả đều đúng:
- **L08-5-04:**
  - Mục tiêu: $y_1=1+\tfrac12\cdot\tfrac{15}{16}=\tfrac{47}{32}$.
  - Sai số: $\delta=(1;-\tfrac{31}{16})$.
  - Tỉ lệ hai sai số: trước khi cắt là $\tfrac{175}{16}:2=\tfrac{175}{32}\approx5{,}5$, sau khi cắt là $\tfrac{31}{16}\approx2$.
- **L08-5-05:**
  - Phép thử $v=(2;2)$ trong phương trình Bellman đúng.
  - Hàng "gốc" của bảng khớp với bảng $q_*$ ở L08-1-07.
  - Hiệu $\tfrac72-2=\tfrac32$.
- **L08-5-08:**
  - Các câu (a)–(d): $\tfrac{65}{32}$, $-\tfrac{49}{16}$, bước $-\tfrac{41}{64}$, $\theta=(\tfrac58;\tfrac{25}{64})$, $\tfrac{25}{32}<\tfrac54$.
  - Lô không cắt: $\theta_{\mathrm{nh}}=-\tfrac{111}{64}$, khớp với L08-3-02.
  - Câu (e): $\kappa_2=\tfrac{39}{32}<\tfrac{81}{64}$.

Ngoài ra tôi tính thêm hai số dùng trong đề xuất bên dưới:
- **Bước thật của lô $t=4$ sau khi cắt:** $\theta_{\mathrm{nh}}\leftarrow\tfrac{15}{32}+\tfrac18\bigl(1-\tfrac{31}{8}\bigr)=\tfrac{7}{64}$. Nếu không cắt, bước là $-\tfrac{159}{64}$ và $\theta_{\mathrm{nh}}=-\tfrac{129}{64}$, đúng như L08-3-11.
- **Xe đua có cảm biến gộp Mát và Nóng**, với $\theta^-=0$: $\mathbb E[y\mid o,\mathrm{nh}]=2-12p$. Mục tiêu của chậm là 1, nên mạng chọn nhanh khi và chỉ khi $p<\tfrac1{12}$.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Sau mạch 3–4, DQN nhận mỗi bước một quan sát. Trên Atari, một khung ảnh không cho biết bóng đang bay lên hay bay xuống. Vì thế hai trạng thái cần xử lý khác nhau ("chưa cần đỡ" và "phải đỡ ngay") lại cho mạng cùng một đầu vào. Mạng chỉ khớp được mục tiêu trung bình, mà mức trung bình này phụ thuộc tỉ lệ mẫu do hành vi ghi lại, nên mệnh đề "mẫu cũ dùng được" ở mạch 3 không còn áp dụng (L08-5-01).

Mạch đi từ chồng bốn khung có thứ tự (L08-5-02) sang thuật toán DQN có thêm chồng khung và cắt phần thưởng (L08-5-03). Sau đó mạch chạy tay cả hai: chồng khung trên quả bóng, cắt phần thưởng trên lô $t=4$ của mạch 3 (L08-5-04). Cuối cùng mạch chỉ ra cái giá của việc cắt trên xe đua: "luôn chậm" thành tối ưu nhưng kém $\tfrac32$ theo thưởng gốc (L08-5-05).

**Không rút ra được từ trang chiếu:**
- **L08-5-01: tác hại của "khớp trung bình" lớn đến đâu.** Hình nay đã cho hai kết cục khác nhau. Tuy vậy trang không có con số nào cho thấy khi $p$ đổi thì mục tiêu đổi, hay hành động tham lam đổi theo.
- **L08-5-03: vì sao mẫu lấn át là có hại, và con số nối với "mọi trò" ra sao.** Câu đầu nay đã trả lời được thắc mắc "đã có Adam sao còn cắt": hai mẫu cùng chỉnh $\theta_{\mathrm{nh}}$, nên bộ tối ưu chia theo tọa độ không cân lại được. Câu sau thì nhảy sang "Một bước học khó hợp mọi trò". Sinh viên phải tự nhớ rằng ở L08-1-09 DQN dùng một cấu hình cho 49 trò, và phải tự đoán rằng "bước học" là $\alpha$.

### 2. Các phương pháp

**a) Chồng khung (L08-5-02, L08-5-04)**
- **Ý tưởng:** thay một khung bằng $L$ khung gần nhất, giữ đúng thứ tự.
- **Các bước:** giữ một hàng bốn khung đã xử lý. Mỗi bước, khung mới vào cuối hàng và khung cũ nhất bị bỏ. Cả hàng là đầu vào của mạng.
- **Vì sao giải được:** bay xuống và bay lên dùng cùng các vị trí nhưng khác thứ tự. Chồng khung giữ được thứ tự. Ảnh trung bình (phi ví dụ) làm mất thứ tự nên hai hàng cho cùng một ảnh.
- **Khác DQN trước:** với $L=1$, DQN ở mạch 3 là trường hợp riêng. Đầu vào gấp 4 lần một khung.

**Không rút ra được từ trang chiếu:**
- **L08-5-02:** câu "Có thể cần tin cũ hơn: chưa chắc Markov" không có ví dụ nào. Chữ "tin" cũng là cách viết tắt khẩu ngữ.
- **L08-5-02, L08-5-04:** không trang nào nói "cặp trạng thái ở trang một khung nay có hai đầu vào khác nhau". Trong hình L08-5-02, hàng bay lên kết thúc ở hàng 2, không phải hàng 5 như L08-5-01. Bước "kết quả" chỉ xuất hiện gián tiếp ở cặp (1) của L08-5-06.

**b) DQN với tiền xử lý Atari (listing L08-5-03)**
- **Ý tưởng:** giữ nguyên DQN, chỉ thay đầu vào bằng chồng khung và lưu phần thưởng đã cắt.
- **Các bước:**
  - Đầu lượt, xử lý khung đầu rồi lập chồng.
  - Mỗi bước, chọn hành động ε-tham lam theo chồng khung và giữ hành động trong 4 khung thô.
  - Lấy cực đại của hai khung thô cuối, vì có vật chỉ hiện ở khung chẵn hay lẻ. Hình L08-5-04 cho thấy khung thô cuối không có bóng.
  - Thu ảnh về 84×84 rồi đẩy vào chồng.
  - Lưu mẫu với phần thưởng đã cắt, rồi làm bước tối ưu như DQN.

**Không rút ra được từ trang chiếu (L08-5-03):**
- "Chồng khung của lượt mới" được lập thế nào khi mới có một khung (dòng 1 và dòng 2.3).
- $R$ là thưởng của khung thô nào, hay tổng của cả 4 khung.
- "Mất một lượt chơi (life)": cả học phần dùng chữ "lượt" cho episode ("Lượt 1"). Dòng 2.3 lập "chồng khung của lượt mới" khi $Z=1$, nên sinh viên không biết trò chơi có khởi động lại khi mất một mạng hay không. Trang cũng không nói vì sao đặt $Z=1$ ở đây.
- "Kênh độ sáng": không nói đây là ảnh xám.

**c) Cắt phần thưởng (L08-5-03, L08-5-04, L08-5-05)**
- **Ý tưởng:** chỉ giữ dấu của phần thưởng: dương thành 1, âm thành −1, 0 giữ nguyên.
- **Chạy tay:** trên lô $t=4$, $(2;-10)\mapsto(1;-1)$, phần bootstrap giữ nguyên. Tỉ lệ hai sai số giảm từ khoảng 5,5 xuống khoảng 2.
- **Cái giá:** sau khi cắt, ở Mát nhanh và chậm hòa nhau (cùng bằng 2), nên "luôn chậm" cũng tối ưu. Theo thưởng gốc, "luôn chậm" kém $\tfrac32$. Đoạn này kể lại được trọn vẹn.
- **Khác DQN:** chỉ khác phần thưởng lưu vào bộ nhớ.

**Không rút ra được từ trang chiếu:**
- **L08-5-04:** tỉ lệ giảm từ 5,5 xuống 2 thì tham số đổi khác đi bao nhiêu (bước $\theta_{\mathrm{nh}}$ không được tính). Trang cũng không nói điều đó tốt hay xấu.
- **L08-5-05:** khung khái niệm thiếu phi ví dụ, tức một phép biến đổi thưởng *không* làm đổi chính sách tối ưu.

### 3. Các công thức chính

- **$\mathbb E[y\mid x,a]=p\,\bar y_\downarrow+(1-p)\,\bar y_\uparrow$ (L08-5-01).** Nay mọi thành phần đều có nghĩa trên trang:
  - $\bar y_\downarrow,\bar y_\uparrow$ là kỳ vọng mục tiêu theo từng chiều bay;
  - $p$ là tỉ lệ bay xuống, do hành vi quyết định;
  - vế trái là thứ mạng khớp được khi chỉ thấy khung $x$.

  **Không rút ra được từ trang chiếu:** không có dòng thay số nào, nên sinh viên không thấy kết quả đổi theo $p$ đến mức đổi cả hành động tham lam.
- **$\varphi_t=(x_{t-L+1},\dots,x_t)$, $84\cdot84\cdot4=28\,224$ (L08-5-02).** (1) là khung cũ nhất, (2) là khung hiện tại, $x_t$ là khung đã xử lý. Kể lại được. Chú thích "$x_t$: khung đã xử lý" đã tách nghĩa của $x$ khỏi $x(o)$ ở mạch 2.
- **$y=\bigl(1+\tfrac12\max(2\cdot\tfrac38;2\cdot\tfrac{15}{32});-1\bigr)$ (L08-5-04).**
  - 1 và −1 là thưởng đã cắt, cùng màu cam với $(1;-1)$.
  - $\tfrac12$ là $\gamma$.
  - $2\cdot\theta^-_a$ là giá trị ở Nóng ($o=2$) theo mạng mục tiêu. Nay đã ghi rõ trên trang.
  - Mẫu Quá nhiệt kết thúc nên không có bootstrap.
- **$\delta=y-q$ (L08-5-04).** $q=(\tfrac{15}{32};\tfrac{15}{16})$ là dự đoán theo $\theta$. **Phải đoán:** trang chỉ cho $\theta^-$. Sinh viên phải nhớ rằng ở $t=3$ vừa đồng bộ, nên $\theta=\theta^-$.
- **Bellman sau khi cắt và $v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)$ (L08-5-05).** Mỗi số hạng có nghĩa:
  - chú thích (1) giải thích nửa sang Mát, nửa sang Nóng;
  - $\tfrac{1}{1-\frac12}$ là lợi tức của "luôn chậm".

  Chỗ vướng còn lại: câu Kết luận ghi "$v_*$ sau cắt là $(2;2)$", còn $v_*(\mathrm M)=\tfrac72$ trong công thức cuối là $v_*$ gốc mà không có dấu phân biệt.
- **Lời giải L08-5-08.** Kể lại được:
  - (c) có chú thích $\alpha/\lvert B\rvert$;
  - dòng "không cắt" có kết quả và hành động;
  - (e) dùng lại $\kappa_C$ của L08-3-18.

  Nhãn "lô rút đều, không cắt" dễ hiểu lầm: lô ở (c) cũng rút đều, và hai dòng chỉ khác nhau ở việc cắt phần thưởng.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Trang | Đề xuất lần trước | Tình trạng |
|---|---|---|
| 5-01 | kết cục khác nhau ở hai hàng | **Đã làm tốt.** "chưa cần đỡ" và "phải đỡ ngay" cho thấy hai trạng thái cần xử lý khác nhau. |
| 5-01 | định nghĩa $\bar y_\downarrow,\bar y_\uparrow$ | **Đã làm** ("kỳ vọng mục tiêu mỗi chiều"). |
| 5-01 | bỏ gạch đầu dòng thừa, giữ câu "Mệnh đề mẫu cũ không áp" | **Đã làm.** |
| 5-01 | nhãn số theo $p$ (giới hạn đo bằng một con số) | **Chưa làm.** |
| 5-01 | đưa số âm tiết về ≤ 40 | **Chưa đạt** (khoảng 43). |
| 5-02 | ví dụ cho "chưa Markov" | **Chưa làm.** Chỉ đổi chữ "chưa bảo đảm" thành "chưa chắc". |
| 5-02 | ghi nghĩa của $x$ | **Đã làm** ("$x_t$: khung đã xử lý"). |
| 5-03 | câu dẫn nối con số với lý do "bộ tối ưu chia theo tọa độ" | **Làm được một nửa.** Có "cùng chỉnh $\theta_{\mathrm{nh}}$, RMSProp, Adam không cân lại". Chuỗi dấu phẩy khiến câu đọc như liệt kê "$\theta_{\mathrm{nh}}$, RMSProp, Adam". Câu thứ hai ("mọi trò") vẫn chưa nối với con số. |
| 5-03 | bỏ cụm cụt ở dòng 1 | **Đã làm.** |
| 5-03 | cách lập chồng đầu lượt; nghĩa của $R$; đổi chữ "lượt chơi"; "ảnh xám" | **Chưa làm.** |
| 5-04 | ghi $2\theta^-$ trong phép cực đại | **Đã làm tốt** ($\max(2\cdot\tfrac38;2\cdot\tfrac{15}{32})$). |
| 5-04 | Kết luận ghi rõ $\tfrac{175}{32}$ | **Đã làm.** |
| 5-04 | nhãn "chồng cũ = hàng bay xuống ở trang một khung" | **Chưa làm.** |
| 5-05 | tách hai nghĩa của $v_*$ | **Làm một phần.** Có "$v_*$ sau cắt"; $v_*(\mathrm M)$ gốc trong công thức chưa có dấu phân biệt. |
| 5-05 | hạ ký hiệu nội dòng xuống 4 | **Đã làm.** |
| 5-05 | phi ví dụ "chia mọi thưởng cho 10" | **Chưa làm.** |
| 5-06 | câu hỏi rõ hơn; lời giải nêu lý do | **Chưa làm.** "Số: hàng của bóng." vẫn là cụm cụt; lời giải không đổi. |
| 5-08 | dòng "không cắt" có kết quả và hành động | **Đã làm tốt** ($-\tfrac{111}{64}$: chậm, khớp L08-3-02). |

**Tóm lại.** Lỗi lớn nhất của vòng trước đã được sửa tốt: hình L08-5-01 từng cho hai kết cục đều tốt. Hai chỗ nhỏ cũng đã xong: chú thích $2\theta^-$ và kết quả câu (d). Còn năm việc:
- giới hạn của một khung chưa có con số;
- "chưa Markov" chưa có ví dụ;
- listing còn các chỗ phải đoán (chồng đầu lượt, $R$, "lượt chơi");
- cắt phần thưởng thiếu phi ví dụ;
- câu hỏi L08-5-06 còn cụt.

---

## Kiểm tra trình tự NT-RL-14

**Cả bài (để định vị mạch 5):**

| Bước | Trang |
|---|---|
| bài toán | L08-1-05, 1-06 |
| ví dụ | L08-1-07 |
| ứng dụng có nguồn | L08-1-09 |
| tính chất | L08-2-11 … 2-13 |
| ý tưởng kèm một cập nhật tính tay | L08-3-08 |
| listing | L08-3-09, 3-10 |
| chạy tay hiện dần | L08-3-11 |
| cài đặt | L08-3-13 |
| đánh giá | L08-3-12, 3-14 … 3-19 (gồm phép thử loại bỏ L08-3-16 và giới hạn L08-3-18) |
| cải tiến | mạch 4, mạch 5 |
| bài tập tổng hợp có lời giải | L08-5-07, 5-08, ở cuối mạch nội dung cuối |

Mạch 5 đứng đúng chỗ của cải tiến thứ hai. Mạch có một "Câu hỏi:" (L08-5-06) và một bài tập tổng hợp có "Lời giải:" (L08-5-07, 5-08).

**Vòng rút gọn trong mạch 5:**

| Bước | Chồng khung | Cắt phần thưởng |
|---|---|---|
| Giới hạn bằng một con số | L08-5-01: hình tốt, có công thức, **không có con số** | L08-5-03 câu 1: $\delta=(2;-\tfrac{175}{16})$ cùng chỉnh $\theta_{\mathrm{nh}}$, có số |
| Ý tưởng | L08-5-02: tốt, có ví dụ và phi ví dụ | L08-5-03 câu 2: **thiếu câu nối** từ con số tới "mọi trò" |
| Chỗ thay đổi | dòng tô ở L08-5-03 | dòng tô 2.2 ở L08-5-03 |
| Chạy tay trên cùng dữ liệu | L08-5-04: hình tốt | L08-5-04: cùng lô $t=4$ của mạch 3, tốt |
| Kết quả | chỉ gián tiếp ở L08-5-06; không quay lại cặp trạng thái của L08-5-01 | L08-5-04 (tỉ lệ ≈ 2, chưa có bước $\theta$), L08-5-05: tốt |

**Lệch trình tự (điểm trừ "Mạch dẫn dắt"):**
1. **L08-5-01:** giới hạn của một khung chưa đo bằng một con số.
2. **L08-5-03:** chỗ chuyển từ con số (một lô xe đua) sang lý do (nhiều trò Atari) thiếu câu nối.
3. **L08-5-06** đứng sau trang cái giá của việc cắt (L08-5-05) nhưng lại hỏi về chồng khung. Sinh viên bị kéo ngược về chủ đề đã khép từ ba trang trước. Câu hỏi này cũng chính là bước "kết quả" của chồng khung, nên đặt ngay sau L08-5-02 thì vòng chồng khung khép trước khi sang cắt phần thưởng. Cách này không thêm trang.

---

## Kiểm theo các yêu cầu khác của tác giả

- **Trang tiêu đề (L08-5-00):** 4 cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Khung khái niệm:**
  - *Chồng khung:* đủ định nghĩa, ví dụ, phi ví dụ (ảnh trung bình vi phạm đúng thuộc tính thứ tự), tính chất ($L=1$, chi phí, chưa Markov) và liên hệ thực tế. Tính chất "chưa Markov" chưa có ví dụ.
  - *Cắt phần thưởng:* định nghĩa chỉ nằm trong chú thích listing. Có ví dụ (L08-5-04), tính chất (L08-5-05) và liên hệ thực tế (Mnih và cộng sự). **Thiếu phi ví dụ.**
- **Trường hợp riêng:** L08-5-02 dùng đúng chữ ("$L=1$: DQN ở mạch 3 là trường hợp riêng"). Đạt.
- **Câu đủ nghĩa, tên giải thích ở lần đầu:**
  - "Số: hàng của bóng." (L08-5-06)
  - "tin cũ hơn" (L08-5-02)
  - "gấp 4 một khung" (L08-5-02, thiếu chủ ngữ "đầu vào")
  - "lượt chơi", "kênh độ sáng", "chồng khung của lượt mới" (L08-5-03)
- **Mật độ:**
  - L08-5-01: khoảng 43 âm tiết, vượt trần 40.
  - L08-5-04: khoảng 7 công thức nội dòng ($\theta^-$, $t=4$, $(2;-10)$, $(1;-1)$, $\lvert\delta\rvert$, $\tfrac{175}{32}$, $\tfrac{31}{16}$), vượt trần 4.
  - Các trang còn lại trong trần.
- **Ranh giới và giả thiết:** không nhắc Bài 09; "chồng khung không bảo đảm tính Markov" đúng như ghi chú. Đạt.

---

## Góp ý theo trang (giữ nguyên 9 trang)

**L08-5-01 (sửa trước hết): thêm con số trên chính ví dụ chung**
- *Hình:* giữ nguyên.
- *Thay chú thích dưới công thức bằng một dòng hiển thị thứ hai, hiện ở một lượt bấm.* Đây là phản ví dụ dựng trên xe đua, nên được tính là một lần dùng lại ví dụ chung:
  > "Xe đua, cảm biến gộp Mát và Nóng, $\theta^-=0$: $\mathbb E[y\mid o,\mathrm{nh}]=\underbrace{p}_{\text{Nóng}}(-10)+(1-p)\,2=2-12p$; chậm: 1."

  Dưới dòng này ghi "nhanh khi $p<\tfrac1{12}$: hành động tham lam tùy tỉ lệ mẫu trong bộ nhớ". Đây là giới hạn đo bằng một con số, và nó cho thấy ngay vì sao Mệnh đề mẫu cũ không áp dụng.
- *Chữ (đưa về ≤ 40 âm tiết):*
  - "Breakout: hai trạng thái cùng $\mathbf q_\theta(x)$, mạng chỉ khớp trung bình."
  - Chú thích: "$\bar y_\downarrow,\bar y_\uparrow$: mục tiêu trung bình mỗi chiều · $p$: tỉ lệ bay xuống".
  - Giữ câu "Không Markov: …".

**L08-5-02**
- Thay "Có thể cần tin cũ hơn: chưa chắc Markov" bằng một ví dụ: "Bóng dời 1 ô sau mỗi 5 bước: bốn khung có thể giống hệt nhau, vẫn thiếu hướng bay, nên chồng khung chưa chắc Markov."
- "gấp 4 một khung" đổi thành "đầu vào gấp 4 một khung".

**Thứ tự trang:** chuyển L08-5-06 lên ngay sau L08-5-02. Thứ tự mới là 5-01, 5-02, 5-06, 5-03, 5-04, 5-05, 5-07, 5-08.

**L08-5-06**
- Câu hỏi: "Mỗi số là hàng của bóng trong một khung. Đầu vào nào phân biệt hai đường bay trong cả hai cặp?"
- Lời giải: "c và d. a sai ở cặp (1): khung cuối đều ở hàng 5, đúng hai trạng thái ở trang một khung. b sai ở cặp (2): cùng bốn vị trí nên cùng ảnh trung bình."

**L08-5-03**
- *Câu dẫn* (tách thành hai mệnh đề để không đọc thành liệt kê):
  > "Mạch 3, $t=4$: $\delta=(2;-\tfrac{175}{16})$, hai mẫu cùng chỉnh $\theta_{\mathrm{nh}}$, nên RMSProp và Adam không cân lại được. DQN dùng một $\alpha$ cho 49 trò có thang điểm khác nhau, nên cắt phần thưởng (reward clipping)."

  Câu này nối con số trong một lô với lý do ở cấp các trò, và nhắc lại đúng "cùng một cấu hình" của L08-1-09.
- *Dòng 1:* "φ ← chồng khung đầu lượt (lặp lại $x$ cho đủ 4 khung)", hoặc theo đúng cách lập trong ghi chú. Dòng 2.3 viết theo cùng cách.
- *Chú thích dòng giữ hành động:* "$R$: tổng thưởng 4 khung thô · $Z=1$ cả khi mất một mạng (life)". Như vậy tránh trùng chữ "lượt". Nếu trò chơi không khởi động lại khi mất mạng thì dòng 2.3 cần nói rõ như vậy.
- *Dòng cực đại:* "ảnh xám (kênh độ sáng)".

**L08-5-04**
- Câu dẫn: "Xe đua có quan sát Markov ($L=1$): chỉ cắt thưởng ở lô $t=4$, $\theta=\theta^-=(\tfrac38;\tfrac{15}{32})$ vừa đồng bộ". Câu này tách hai lượt chạy tay (quả bóng cho chồng khung, xe đua cho cắt thưởng) và bỏ chỗ phải đoán $\theta=\theta^-$.
- Đưa "$(2;-10)\mapsto(1;-1)$" thành dòng đầu của khối hiển thị, để còn ≤ 4 công thức nội dòng.
- Kết luận có thêm kết quả trên tham số: "Mẫu Quá nhiệt lấn mẫu Mát từ ≈ 5,5 lần còn ≈ 2 lần; bước $\theta_{\mathrm{nh}}$ từ $-\tfrac{159}{64}$ còn $-\tfrac{23}{64}$, vẫn luôn chậm." Con số này nối thẳng với $\theta$ sau $t=4$ ở bảng chạy tay của mạch 3 và chuẩn bị cho L08-5-05.
- Dưới "chồng cũ" ghi nhãn ngắn: "khung cuối = khung $x$ ở trang một khung". Chồng cũ kết thúc ở hàng 5, đúng ô (5; 3) của L08-5-01. Đây là bước "kết quả" ít tốn chỗ nhất cho chồng khung.

**L08-5-05**
- Thêm phi ví dụ một dòng (trang "So sánh" còn dư nhiều so với trần 80): "Phi ví dụ: chia mọi thưởng cho 10 nhân $q_*$ với $\tfrac1{10}$, chính sách tối ưu giữ nguyên; chỉ giữ dấu thì không."
- Công thức cuối ghi "$v_*^{\text{gốc}}(\mathrm M)$", hoặc chú thích "$\tfrac72$: hàng gốc".
- *Hình đề xuất* (thay bảng, hoặc đặt cạnh bảng): đồ thị xe đua thu nhỏ.
  - Mỗi cạnh ghi "gốc → đã cắt": +2→1, +1→1, −10→−1.
  - Nút M và N ghi "v = 2".
  - Hai cạnh rời Mát tô cùng màu, ghi "hòa".

  Hình này vẽ được chính phép cắt, điều hiện chưa có trang nào vẽ.

**L08-5-08**
- Đổi "lô rút đều, không cắt" thành "cùng lô, không cắt".
- Thêm vào cột kết quả: "cùng chậm; bước $-\tfrac{41}{64}$ so với $-\tfrac{177}{64}$".

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L08-5-03: lý do cắt phần thưởng ("mọi trò") chưa nối với con số của lô.
  - L08-5-01: tác hại của "khớp trung bình" chưa có con số.
- **Hiểu trực quan thuật toán:** ở L08-5-03, bốn chỗ còn phải đoán: lập chồng đầu lượt, nghĩa của $R$, "mất một lượt chơi" cùng việc lập lại chồng ở dòng 2.3, và "kênh độ sáng".
- **Mạch dẫn dắt:**
  - L08-5-01: giới hạn chưa có số.
  - L08-5-03: chỗ chuyển từ giới hạn sang ý tưởng thiếu câu nối.
  - L08-5-06: đặt sau trang về cắt thưởng nên kéo ngược chủ đề; chồng khung không có bước kết quả quay lại L08-5-01.
- **Trực quan hóa:**
  - Phép cắt và cái giá của nó (L08-5-05) vẫn là bảng và phương trình.
  - L08-5-06 chỉ có chữ và dãy số.
  - L08-5-01 vượt trần âm tiết.
- **Liên kết ví dụ–toán:**
  - L08-5-01: công thức chưa có dòng thay số.
  - L08-5-04: $\theta=\theta^-$ phải đoán; vượt trần công thức nội dòng.
  - L08-5-05: $v_*$ gốc và $v_*$ sau cắt chưa phân biệt trong công thức.
- **Cân bằng trực giác–chứng minh:**
  - L08-5-02: "chưa Markov" không có ví dụ.
  - L08-5-05: cắt phần thưởng thiếu phi ví dụ để thấy thuộc tính nào gây đổi chính sách.
- **Từ lý thuyết đến thuật toán:** ở L08-5-03, dòng "$Z=1$ cả khi mất một lượt chơi" không gắn với tính chất nào trên trang. Các dòng khác đều gắn được: chồng khung với L08-5-01, cực đại hai khung với hiện tượng nhấp nháy, giữ 4 khung thô với L08-3-14, cắt thưởng với câu dẫn.

## Câu hỏi cho tác giả

1. **Huy hiệu số trang.** Huy hiệu "5 . 1" … "5 . 9" ở góc trang là của giao diện trình chiếu. Nó có thuộc lệnh "không có huy hiệu số" không? Tôi không trừ điểm.
2. **Tên mạch.** Gần nửa mạch nói về cắt phần thưởng, vốn không phải tiền xử lý *quan sát*. Sơ đồ L08-1-04 đã ghi "Tiền xử lý gồm chồng bốn khung và cắt phần thưởng". Tác giả có muốn bỏ chữ "quan sát" trong tên mạch (thành "Tiền xử lý Atari: chồng khung và cắt phần thưởng") cho khớp không? Tôi không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: hình L08-5-01 nay cho thấy vì sao một khung không đủ, nhưng lý do cắt phần thưởng ở L08-5-03 vẫn cần nhớ "49 trò, một cấu hình" từ ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các dòng tô và phép cực đại kể được cả bước lẫn lý do, nhưng ở L08-5-03 vẫn phải đoán cách lập chồng đầu lượt, nghĩa của $R$ và "mất một lượt chơi". |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng L08-5-01 chưa có con số, L08-5-03 thiếu câu nối, và L08-5-06 đặt lệch sau trang về cắt thưởng. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: hình L08-5-01, 5-02, 5-04 mang ý chính và đọc được độc lập, còn phép cắt và cái giá của nó (L08-5-05) chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: hầu hết số hạng có nghĩa và có dòng thay số (nay có $2\theta^-$), còn công thức L08-5-01 thiếu dòng thay số và $\theta=\theta^-$ ở L08-5-04 phải đoán. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: cái giá của việc cắt có kiểm tra Bellman và con số, còn "chưa Markov" (L08-5-02) không có ví dụ và cắt phần thưởng thiếu phi ví dụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng chồng khung, dòng cực đại và dòng cắt thưởng đều gắn với một hiện tượng trên trang, còn dòng $Z=1$ khi mất một lượt chơi (L08-5-03) thì không. |
