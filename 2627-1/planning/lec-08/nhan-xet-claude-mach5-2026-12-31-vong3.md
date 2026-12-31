# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4` cộng thay đổi chưa commit; 9 trang (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Báo cáo: Mạch 5 "Tiền xử lý quan sát Atari" (L08-5-00 … L08-5-08), vòng sau chỉnh sửa

Tôi đã đọc 9 ảnh trong `trang/`, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, rồi tính lại mọi con số trên mặt trang. Tất cả đều đúng:
- L08-5-04: $y=(\tfrac{47}{32};-1)$, $\delta=(1;-\tfrac{31}{16})$; tỉ lệ $\tfrac{175}{16}:2\approx5{,}5$ và $\tfrac{31}{16}:1\approx2$.
- L08-5-05: kiểm tra Bellman với $v=(2;2)$, hai hàng của bảng $q_*$, hiệu $\tfrac72-2=\tfrac32$.
- L08-5-08: $\tfrac{65}{32}$, $-\tfrac{49}{16}$, $-\tfrac{41}{64}$, $\tfrac{25}{64}$, $\tfrac{25}{32}<\tfrac54$, $-\tfrac{177}{64}$, $\tfrac{39}{32}<\tfrac{81}{64}$.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Đến mạch 3–4, DQN nhận một quan sát mỗi bước. Trên Atari, một khung ảnh không cho biết bóng đang bay lên hay bay xuống, nên hai trạng thái khác nhau cho mạng cùng một đầu vào. Khi đó mục tiêu trung bình phụ thuộc tỉ lệ mẫu do hành vi cũ ghi lại, và mệnh đề "mẫu cũ dùng được" ở mạch 3 không còn áp dụng (L08-5-01). Mạch đưa vào chồng bốn khung có thứ tự để giữ hướng bay (L08-5-02). Sau đó mạch thêm việc cắt phần thưởng về dấu của nó (L08-5-03), chạy tay cả hai trên lô $t=4$ của mạch 3 (L08-5-04), và chỉ ra rằng trên xe đua việc cắt làm đổi tập chính sách tối ưu (L08-5-05).

**Không rút ra được từ trang chiếu:**
- **L08-5-01: vì sao hai trạng thái cần giá trị khác nhau.** Hình ghi "cùng hành động" cho cả hai hàng. Hàng bay lên kết thúc ở "bóng còn", hàng bay xuống kết thúc ở "vợt đỡ". Cả hai kết cục đều tốt, nên sinh viên không thấy được vì sao "không $\mathbf q_\theta(x)$ nào đúng cả hai". Hình cần một kết cục xấu ở một hàng.
- **L08-5-03: vì sao cần cắt phần thưởng.** Câu đầu đưa ra số liệu trong một lô (mẫu Quá nhiệt quyết định gần hết bước). Câu sau đưa lý do ở cấp các trò khác nhau (điểm chênh nhiều bậc). Hai câu không nối với nhau, và trang không nói vì sao mẫu Quá nhiệt áp đảo là có hại. Sinh viên vừa học ở L08-4-04 rằng bước thích nghi không đổi khi $g$ gấp đôi, nên sẽ hỏi: đã có RMSProp hay Adam thì cắt phần thưởng để làm gì?

### 2. Các phương pháp

**a) Chồng khung (L08-5-02, L08-5-04)**
- *Ý tưởng:* đưa vào mạng $L$ khung gần nhất, giữ đúng thứ tự, thay cho một khung.
- *Cách làm:* giữ một hàng bốn khung đã xử lý. Mỗi bước, khung mới vào cuối hàng, khung cũ nhất bị gạch bỏ. Cả hàng là đầu vào của mạng.
- *Vì sao giải được vấn đề:* bay xuống và bay lên khác nhau ở thứ tự vị trí của bóng. Chồng khung giữ thứ tự, còn ảnh trung bình (nhãn "phi ví dụ") thì làm mất thứ tự.
- *Khác DQN trước:* với $L=1$, DQN ở mạch 3 là trường hợp riêng. Chi phí là đầu vào gấp 4 một khung.
- **Không rút ra được từ trang chiếu (L08-5-02):** câu "có thể cần tin cũ hơn: chưa bảo đảm Markov" không có ví dụ.
- **Kết quả:** chỉ thấy gián tiếp qua lời giải câu hỏi ở L08-5-06. Không trang nào quay lại cặp trạng thái của L08-5-01 để nói "giờ hai trạng thái có hai đầu vào khác nhau".

**b) DQN với tiền xử lý Atari (listing L08-5-03)**
- *Ý tưởng:* giữ nguyên DQN. Đầu vào là chồng khung, phần thưởng lưu vào bộ nhớ là bản đã cắt.
- *Các bước kể bằng lời:*
  - Đầu lượt, xử lý khung đầu và lập chồng.
  - Mỗi bước, chọn hành động ε-tham lam theo chồng khung và giữ hành động trong 4 khung thô.
  - Lấy cực đại của hai khung thô cuối, vì có vật nhấp nháy (hình L08-5-04 cho thấy khung thô cuối không có bóng). Đổi sang kênh độ sáng, thu về 84×84, rồi đẩy vào chồng.
  - Lưu mẫu với phần thưởng đã cắt, rồi làm bước tối ưu như DQN.
- **Không rút ra được từ trang chiếu (L08-5-03):**
  - "…;" ở dòng 1 là gì.
  - "Chồng khung của lượt mới" được lập thế nào khi mới có một khung (dòng 1 và dòng 2.3).
  - $R$ là thưởng của khung nào trong 4 khung thô.
  - "Mất một lượt chơi" khác "lượt" ở đâu, khi chữ "lượt" trong học phần đã dùng cho episode.

**c) Cắt phần thưởng (L08-5-03, L08-5-04, L08-5-05)**
- *Ý tưởng:* chỉ giữ dấu của phần thưởng: dương thành 1, âm thành −1, 0 giữ nguyên.
- *Chạy tay:* trên lô $t=4$ của mạch 3, $(2;-10)\mapsto(1;-1)$, phần bootstrap giữ nguyên. Tỉ lệ hai sai số giảm từ khoảng 5,5 xuống khoảng 2.
- *Cái giá:* sau khi cắt, ở Mát nhanh (+2 thành 1) bằng chậm (+1), nên hai hành động hòa và "luôn chậm" cũng thành tối ưu. Theo thưởng gốc, "luôn chậm" mất $\tfrac32$ ở Mát. Đoạn này kể lại được trọn vẹn.
- *Vì sao cần:* chỉ hiểu được một nửa (xem mục 1).
- *Thiếu trong khung khái niệm:* phi ví dụ.

### 3. Các công thức chính

- **$\mathbb E[y\mid x,a]=p\,\bar y_\downarrow+(1-p)\,\bar y_\uparrow$ (L08-5-01).** $p$ có nghĩa: tỉ lệ bay xuống, do hành vi quyết định. **Không rút ra được từ trang chiếu:** $\bar y_\downarrow$, $\bar y_\uparrow$ là gì. Sinh viên đoán được là mục tiêu trung bình theo từng chiều, nhưng trang không ghi. Trang cũng không có con số nào cho thấy mục tiêu đổi khi $p$ đổi.
- **$\varphi_t=(x_{t-L+1},\dots,x_t)$, $84\cdot84\cdot4=28\,224$ (L08-5-02).** (1) là khung cũ nhất, (2) là khung hiện tại, gấp 4 một khung. Kể lại được. Một chỗ vướng: $x$ ở mạch 2 là vector đặc trưng $x(o)$ (L08-2-04), ở đây $x$ là khung ảnh, mà trang không báo đổi nghĩa.
- **$y=(1+\tfrac12\max(\tfrac34;\tfrac{15}{16});\,-1)$ (L08-5-04).**
  - Kể lại được: 1 và −1 là thưởng đã cắt (cùng màu cam với $(1;-1)$); $\tfrac12$ là $\gamma$; mẫu Quá nhiệt kết thúc nên không có bootstrap.
  - Phải đoán: $(\tfrac34;\tfrac{15}{16})$ là $2\theta^-$, tức giá trị ở Nóng theo $\theta^-$. Trang không ghi bước này.
- **$\delta=y-q$ (L08-5-04).** $q=(\tfrac{15}{32};\tfrac{15}{16})$ trùng cột $q$ ở L08-3-11, kể lại được. Con số 5,5 trong "Kết luận" là $\tfrac{175}{16}:2$, sinh viên phải tự chia.
- **Bellman sau khi cắt, $v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)$ (L08-5-05).** Mỗi số hạng đều có nghĩa trên trang. Tuy vậy cùng ký hiệu $v_*$ mang hai nghĩa trên một trang: "$(2;2)$ là $v_*$" là $v_*$ của bài toán đã cắt, còn $v_*(\mathrm M)=\tfrac72$ trong công thức cuối là $v_*$ gốc.
- **Lời giải L08-5-08.** Kể lại được: (a) đã ghi $\max(2\cdot\tfrac58;2\cdot\tfrac{33}{32})$; (c) có chú thích $\alpha/\lvert B\rvert$; (e) dùng lại $\kappa_C$ của L08-3-18. Câu (d) hỏi hành động tham lam khi không cắt, nhưng lời giải chỉ so độ dài bước, không nêu hành động.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Trang | Đề xuất lần trước | Tình trạng |
|---|---|---|
| 5-01 | vẽ vợt ở cả bốn khung | **Đã làm.** |
| 5-01 | ghi kết cục khác nhau ("vợt đứng yên: mất bóng" / "bóng còn") | **Làm ngược ý.** Hàng bay xuống giờ ghi "vợt đỡ", nên cả hai kết cục đều tốt và hình không còn tương phản. |
| 5-01 | bỏ số "08.9"; nêu giả thiết bị vi phạm | **Đã làm tốt** ("Không Markov: Mệnh đề mẫu cũ ở mạch 3 không áp"). |
| 5-01 | con số cho "tùy hành vi" | **Làm một phần.** Có công thức trung bình theo $p$, nhưng $\bar y$ chưa định nghĩa và không có con số. |
| 5-02 | nhãn ví dụ / phi ví dụ | **Đã làm tốt.** |
| 5-02 | "$L=1$: DQN ở mạch 3 là trường hợp riêng" | **Đã làm tốt.** |
| 5-02 | "gấp 4 một khung" | **Đã làm.** |
| 5-02 | ví dụ cho "chưa Markov" | **Chưa làm.** |
| 5-03 | câu dẫn dùng đúng lô sẽ chạy tay | **Đã làm tốt** ($t=4$, $\delta=(2;-\tfrac{175}{16})$). |
| 5-03 | nối con số với lý do (bộ tối ưu thích nghi chia theo tọa độ, không theo mẫu) | **Chưa làm.** |
| 5-03 | "0 giữ nguyên"; đổi tên hàm CHỒNG-KHUNG, CẮT-THƯỞNG | **Đã làm.** |
| 5-03 | bỏ cụm cụt "1 …;"; cách lập chồng đầu lượt; nghĩa của $R$; đổi chữ "lượt chơi" | **Chưa làm.** |
| 5-03 | thay "kênh độ sáng Y" | **Làm một phần.** Đã bỏ "Y", chưa có "ảnh xám". |
| 5-04 | khung thô cuối không có bóng, nhãn "nhấp nháy" | **Đã làm tốt.** Phép cực đại giờ được hình biện minh. |
| 5-04 | kết quả trên cả lô, tỉ lệ 5,5 xuống 2 | **Đã làm tốt.** |
| 5-04 | chú thích $\tfrac{15}{16}=2\theta^-_{\mathrm{nh}}$ | **Chưa làm.** |
| 5-04 | khung thô vẽ màu, $x'$ vẽ xám | **Chưa làm** (tinh chỉnh). |
| 5-05 | câu lý do "nhanh 2 thành 1, bằng chậm" | **Đã làm.** |
| 5-05 | chú thích (1) viết bằng lời | **Đã làm.** |
| 5-05 | hạ ký hiệu nội dòng xuống 4 | **Chưa đạt** (còn khoảng 7). |
| 5-05 | phi ví dụ "chia cho 10"; đồ thị xe đua | **Chưa làm.** |
| 5-06 | hai cặp đường bay, phương án c và d | **Đã làm tốt** (đúng thiết kế đề xuất). Lời giải còn quá ngắn. |
| 5-08 | dòng (a) ghi $2\cdot\tfrac58$, $2\cdot\tfrac{33}{32}$ | **Đã làm.** |
| 5-08 | nối dòng "không cắt" với L08-3-02 | **Chưa làm.** |

**Tóm lại.** Ba lỗi lớn của vòng trước đã được sửa tốt: câu dẫn và lượt chạy tay dùng hai lô khác nhau, hình nhấp nháy không biện minh phép cực đại, và câu hỏi L08-5-06 có lời giải sai lý do. Còn ba chỗ: **hình L08-5-01** (vừa sửa ngược ý), **lý do cắt phần thưởng** ở L08-5-03 và **ví dụ "chưa Markov"**.

---

## Kiểm tra trình tự NT-RL-14

**Cả bài (để định vị mạch 5):**
1. Bài toán: L08-1-05, 1-06.
2. Ví dụ: L08-1-07.
3. Ứng dụng có nguồn: L08-1-09.
4. Tính chất: mạch 2 (L08-2-11 … 2-13).
5. Ý tưởng kèm một cập nhật tính tay: L08-3-08.
6. Listing: L08-3-09, 3-10.
7. Chạy tay hiện dần: L08-3-11.
8. Cài đặt: L08-3-13.
9. Đánh giá: L08-3-12, 3-14 … 3-19.
10. Cải tiến (mạch 4, mạch 5), rồi bài tập tổng hợp có lời giải ở cuối mạch 5.

Mạch 5 đứng đúng vị trí cải tiến thứ hai. Mạch có "Câu hỏi:" (L08-5-06) và bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối (L08-5-07, 5-08).

**Vòng rút gọn trong mạch 5:**

| Bước | Chồng khung | Cắt phần thưởng |
|---|---|---|
| Giới hạn bằng một con số | L08-5-01: có hình và công thức, **không có con số**; hình không cho thấy hai giá trị khác nhau | L08-5-03: $\delta=(2;-\tfrac{175}{16})$, có số nhưng **không nối với lý do** |
| Ý tưởng | L08-5-02: tốt | L08-5-03, câu 2 |
| Chỗ thay đổi | dòng tô ở L08-5-03: tốt | dòng tô ở L08-5-03: tốt |
| Chạy tay trên cùng dữ liệu | L08-5-04: hình, tốt | L08-5-04: cùng lô $t=4$, tốt |
| Kết quả | chỉ có gián tiếp ở lời giải L08-5-06; "chưa Markov" thiếu ví dụ | L08-5-04 (tỉ lệ ≈ 2) và L08-5-05: tốt |

**Lệch trình tự (điểm trừ "Mạch dẫn dắt"):**
1. L08-5-01 chưa nêu giới hạn bằng một con số.
2. L08-5-03: con số giới hạn (một lô) và lý do của ý tưởng (các trò khác nhau) là hai chuyện khác nhau. Không có câu nối, nên chỗ chuyển từ giới hạn sang ý tưởng thiếu lý do.
3. Chồng khung không có bước "kết quả" quay lại cặp trạng thái của L08-5-01.

---

## Kiểm theo các yêu cầu khác của tác giả

- **Trang tiêu đề (L08-5-00):** 4 cụm, mỗi cụm là kiến thức thu được sau mạch. Đạt.
- **Khung khái niệm:**
  - *Chồng khung:* đủ định nghĩa, ví dụ, phi ví dụ (ảnh trung bình vi phạm đúng thuộc tính thứ tự), tính chất ($L=1$, chi phí, chưa Markov) và liên hệ thực tế. Thiếu ví dụ cho tính chất "chưa Markov".
  - *Cắt phần thưởng:* định nghĩa chỉ nằm trong chú thích listing, và **thiếu phi ví dụ**.
- **Trường hợp riêng:** L08-5-02 đã dùng đúng chữ. Đạt.
- **Tên ở lần dùng đầu và cụm cụt:**
  - "…;" ở dòng 1 (L08-5-03).
  - "lượt chơi", "kênh độ sáng" (L08-5-03).
  - $\bar y_\downarrow$, $\bar y_\uparrow$ (L08-5-01).
  - $x$ đổi nghĩa so với $x(o)$ của mạch 2 (L08-5-01, L08-5-02).
- **Mật độ:**
  - L08-5-01: khoảng 42 âm tiết, vượt trần 40.
  - L08-5-05: khoảng 7 ký hiệu nội dòng ($\gamma=\tfrac12$, $v=(2;2)$, $(2;2)$, $v_*$, $\pi_{\mathrm{ch}}$ hai lần, $\pi_*$), vượt trần 4.
  - L08-5-03: ngoài cắt phần thưởng còn các chi tiết cực đại hai khung và Z khi mất lượt chơi, nên hơi quá một phần tử mới. Chấp nhận được vì các dòng này ở nền thường, có nhãn "theo Mnih và cộng sự".
- **Ranh giới và giả thiết:** không nêu Bài 09; "chồng khung không bảo đảm tính Markov" đúng như ghi chú. Đạt.

---

## Góp ý theo trang (giữ nguyên 9 trang)

**L08-5-01 (sửa trước hết)**
- *Hình đề xuất:*
  - Vợt ở đáy cả bốn khung, cùng chỗ, xa cột của bóng (ví dụ bóng ở cột 3, vợt ở cột 6).
  - Thay "cùng hành động" bằng "vợt đứng yên".
  - Hàng bay lên: khung kế ghi "bóng còn".
  - Hàng bay xuống: khung kế có bóng sát đáy, xa vợt, ghi "mất bóng".
  - Cạnh ô "cùng $q_\theta(x)$", thêm một nhãn số. Ví dụ, nếu $\bar y_\downarrow=0$ (mất bóng, $Z=1$) và $\bar y_\uparrow=1$ thì "p = ¼ → ¾; p = ¾ → ¼". Như vậy sinh viên thấy cùng một khung mà mục tiêu đổi theo hành vi. Đây là giới hạn đo bằng một con số.
- *Chữ (giữ ≤ 40 âm tiết):*
  - "Breakout: hai trạng thái cho cùng $\mathbf q_\theta(x)$, nên chỉ khớp trung bình."
  - Chú thích công thức: "$\bar y_\downarrow,\bar y_\uparrow$: mục tiêu mỗi chiều · $p$: tỉ lệ bay xuống, do hành vi."
  - Giữ câu "Không Markov: Mệnh đề mẫu cũ ở mạch 3 không áp."
  - Bỏ gạch đầu dòng "Vợt chỉ đỡ bóng xuống…", vì hình đã nói ý đó.

**L08-5-02**
- Thay gạch đầu dòng 2 bằng một ví dụ: "Bóng dời 1 ô sau mỗi 5 bước: bốn khung có thể giống hệt nhau, vẫn thiếu hướng, nên chưa bảo đảm Markov."
- Nếu còn chỗ, thêm "Ký hiệu: $x$ là khung đã xử lý" để tách khỏi $x(o)$ của mạch 2.

**L08-5-03**
- *Câu dẫn* (khoảng 34 âm tiết, 4 ký hiệu nội dòng):
  > "Chạy tay mạch 3, $t=4$: $\delta=(2;-\tfrac{175}{16})$, hai mẫu cùng tọa độ $\theta_{\mathrm{nh}}$ nên bộ tối ưu thích nghi không cân lại. Một $\alpha$ cho mọi trò có điểm chênh nhiều bậc: DQN cắt phần thưởng (reward clipping)."

  Câu này trả lời đúng thắc mắc "đã có Adam sao còn cắt", vì cả $\tau_0$ và $\tau_3$ đều là hành động nhanh.
- *Dòng 1:* "khởi tạo như DQN; $x$ ← khung đầu đã xử lý; φ ← chồng bốn bản của $x$" (hoặc theo đúng cách lập của ghi chú). Dòng 2.3 nói theo cùng cách.
- *Chú thích dòng giữ hành động:* "$R$: tổng thưởng 4 khung thô; $Z=1$ cả khi mất một mạng (life)". Như vậy tránh trùng chữ "lượt".
- *Dòng cực đại:* "đổi sang ảnh xám (kênh độ sáng)".

**L08-5-04**
- Câu dẫn thêm "max theo $2\theta^-$ ở Nóng", hoặc thêm chú thích dưới công thức: "$(\tfrac34;\tfrac{15}{16})=2\theta^-$".
- Thêm nhãn ngắn dưới "chồng cũ": "= hàng bay xuống ở trang một khung". Chồng cũ kết thúc ở hàng 5, khung mới $x'$ ở hàng 6, đúng hàng bay xuống của L08-5-01. Nhãn này là bước "kết quả" rẻ nhất cho chồng khung.
- "Kết luận: tỉ lệ $\lvert\delta\rvert$ của hai mẫu từ $\tfrac{175}{16}:2\approx5{,}5$ còn khoảng 2."

**L08-5-05**
- Tách hai nghĩa của $v_*$: viết "$(2;2)$ là $v_*$ sau cắt" (hoặc dùng $\tilde v_*$), và giữ $v_*(\mathrm M)$ cho bài toán gốc.
- Hạ ký hiệu nội dòng xuống 4:
  - bỏ "$\gamma=\tfrac12$" ở câu dẫn (số ½ màu xanh đã có trong công thức);
  - "$\pi_{\mathrm{ch}}$ cũng tối ưu" đổi thành "luôn chậm cũng tối ưu";
  - "kém $\pi_*$" đổi thành "kém chính sách tối ưu gốc".
- Thêm phi ví dụ một dòng (trang "So sánh" còn dư nhiều dưới trần 80): "Chia mọi thưởng cho 10: $q_*$ chia 10, chính sách tối ưu giữ nguyên; chỉ giữ dấu thì không."
- *Hình đề xuất* (nếu muốn thay bảng): đồ thị xe đua thu nhỏ.
  - Mỗi cạnh ghi "gốc → đã cắt": +2→1, +1→1, −10→−1.
  - Nút M và N ghi "v = 2".
  - Hai cạnh rời Mát tô cùng màu, ghi "hòa: 2 = 2".

**L08-5-06**
- Câu hỏi ghi rõ: "số là hàng của bóng trong từng khung; phân biệt hai đường bay trong mỗi cặp".
- Lời giải: "c và d. a sai ở cặp (1): khung hiện tại đều ở hàng 5. b sai ở cặp (2): cùng bốn vị trí. Cặp (1) chính là hai trạng thái ở trang một khung."

**L08-5-08**
- Dòng "không cắt" thêm kết quả: "$\theta_{\mathrm{nh}}=-\tfrac{111}{64}$, lô rút đều ở mạch 3, cũng chậm". Như vậy câu (d) được trả lời đủ, và sinh viên thấy đây là cùng dữ liệu với L08-3-02.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L08-5-01: hình không cho thấy vì sao hai trạng thái cần giá trị khác nhau.
  - L08-5-03: lý do cắt phần thưởng không nối với con số, và chưa trả lời thắc mắc "đã có bộ tối ưu thích nghi".
- **Hiểu trực quan thuật toán:**
  - L08-5-03: "…;", lập chồng đầu lượt, $R$, "lượt chơi" còn phải đoán.
  - Lý do của dòng cắt thưởng chỉ có một nửa.
- **Mạch dẫn dắt:**
  - L08-5-01: giới hạn không có số.
  - L08-5-03: chuyển từ giới hạn sang ý tưởng thiếu lý do.
  - Chồng khung thiếu bước kết quả quay lại L08-5-01.
- **Trực quan hóa:**
  - L08-5-01: hình mang thông điệp sai (hai kết cục đều tốt).
  - L08-5-05: còn bảng và chữ, chưa có hình.
  - L08-5-01: vượt trần âm tiết.
- **Liên kết ví dụ–toán:**
  - L08-5-01: $\bar y_\downarrow$, $\bar y_\uparrow$ chưa định nghĩa.
  - L08-5-04: $(\tfrac34;\tfrac{15}{16})=2\theta^-$ phải đoán.
  - L08-5-05: $v_*$ hai nghĩa và quá 4 ký hiệu nội dòng.
- **Cân bằng trực giác–chứng minh:**
  - L08-5-02: "chưa bảo đảm Markov" không có ví dụ.
  - L08-5-01: "không $q$ nào đúng cả hai" không có hình đúng hay con số.
- **Từ lý thuyết đến thuật toán:**
  - L08-5-03: dòng "Z = 1 khi mất một lượt chơi" không gắn với tính chất nào trên trang.
  - Dòng cắt thưởng gắn với một giới hạn mà lý do chưa đủ.
  - Điểm cộng: dòng cực đại hai khung nay đã gắn với hiện tượng nhấp nháy ở L08-5-04.

## Câu hỏi cho tác giả

1. **Huy hiệu số trang.** Huy hiệu "5 . 1" … "5 . 9" ở góc trang thuộc giao diện trình chiếu. Nó có nằm trong lệnh "không có huy hiệu số" không? Tôi không trừ điểm.
2. **Tên mạch.** Gần nửa mạch là cắt phần thưởng, vốn không phải tiền xử lý quan sát. Tác giả có muốn đổi tên (ở trang tiêu đề, L08-1-04 và sơ đồ) thành "Tiền xử lý Atari: chồng khung và cắt phần thưởng" không?
3. **Con số trên ví dụ phụ quả bóng (L08-5-01).** Đề xuất gán $\bar y_\downarrow=0$, $\bar y_\uparrow=1$ dùng ví dụ phụ như một hình kết quả, không tính tay. Tác giả có chấp nhận đặt nhãn số trên ví dụ phụ không? Nếu không, giới hạn của chồng khung chỉ còn dạng hình, và tôi không trừ điểm cho phần thiếu con số đó.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần chồng khung và cắt phần thưởng, nhưng hình L08-5-01 không cho thấy hai giá trị khác nhau, và lý do cắt ở L08-5-03 cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: phép cực đại và hai dòng tô kể được cả bước lẫn lý do, nhưng dòng 1 "…", lập chồng đầu lượt, $R$ và "lượt chơi" ở L08-5-03 vẫn phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: lô ở câu dẫn và lô chạy tay đã trùng, câu hỏi đã đúng lý do; còn L08-5-01 thiếu con số và chỗ chuyển từ giới hạn sang ý tưởng ở L08-5-03 thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: hình L08-5-02 và L08-5-04 mang ý chính, nhưng hình L08-5-01 cho hai kết cục đều tốt và L08-5-05 vẫn là bảng và chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: hầu hết số hạng có nghĩa và có dòng thay số, còn $\bar y_\downarrow,\bar y_\uparrow$ (L08-5-01), $2\theta^-$ (L08-5-04) và $v_*$ hai nghĩa (L08-5-05). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: kết quả về cắt phần thưởng có kiểm tra Bellman và con số, còn "chưa bảo đảm Markov" (L08-5-02) chưa có ví dụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng chồng khung, dòng cực đại và dòng cắt thưởng đều gắn với một hiện tượng trên trang, còn dòng Z khi mất lượt chơi (L08-5-03) không gắn với tính chất nào. |
