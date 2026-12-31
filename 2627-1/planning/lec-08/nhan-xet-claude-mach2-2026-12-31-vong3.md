# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4`; 16 trang (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/2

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
# Nhận xét mạch 2 “Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến” (L08-2-00 … L08-2-15), vòng sau chỉnh sửa

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 07 dùng hàm tuyến tính trên đặc trưng chọn tay. Ở mạch 1 em đã thấy cách này không dùng được cho ảnh Atari, và trên xe đua thì $o\,\theta_a$ chỉ cho ra “luôn chậm” hoặc “luôn nhanh”. Mạch này thay hàm tuyến tính bằng một mạng Q, có tầng ẩn tự học đặc trưng. Mạng xe đua có hai nơ-ron ReLU biểu diễn đúng $q_*$. Hàm tuyến tính và bảng Q đều là trường hợp riêng của mạng không tầng ẩn.

Tiếp theo, mạch dựng hàm mất mát TD có dừng gradient ở mục tiêu. Sau đó mạch chạy Q-learning trực tuyến với mạng: mỗi lần chỉ học chuyển vừa thu. Kết quả lặp lại đúng số của Bài 07. Cuối cùng, mạch đo bằng số hai nguồn bất ổn, và cả hai xảy ra ngay với hàm tuyến tính:
- **Mục tiêu đi theo dự đoán:** $\delta$ đứng yên ở 2.
- **Mẫu liền nhau:** sáu chuyển ở Mát làm Nóng đổi sang nhanh.

Trạm dừng L08-2-13 chỉ sang hai cách chữa: “giữ mục tiêu cố định” và “trộn mẫu cũ”. Phần ý đồ kể lại được trọn từ mặt trang.

### 2. Các phương pháp

**Mạng Q (L08-2-01 → L08-2-04)**
- **Ý tưởng:** một mạng nhận quan sát, cho giá trị của mọi hành động trong một lần tính, và dùng tầng ẩn thay đặc trưng chọn tay.
- **Cách làm:** quan sát đi qua tầng ẩn, cho ra đặc trưng. Tầng ra tuyến tính nhân đặc trưng với một hàng trọng số cho mỗi hành động. Trên xe đua, $h(1)=(1;0)$ và $h(2)=(0;1)$. Bốn trọng số tầng ra chính là bốn số của $q_*$, nên chính sách tham lam là $\pi_*$.
- **Vì sao giải được vấn đề:** mạng biểu diễn được chính sách mà $o\,\theta_a$ không biểu diễn được.
- **Khác hàm tuyến tính:** bỏ tầng ẩn và giữ $x(o)$ cố định thì về hàm tuyến tính. Chọn $x(o)=o$ thì được phép tính tay; chọn $x(o)=e_o$ thì được bảng Q. Hình lồng ở L08-2-04 nay đặt hai trường hợp này ngang hàng.
- **Ví dụ và phi ví dụ (L08-2-03):** mạng nhận cặp $(o,a)$ là “dạng khác”, vì cần $\lvert\mathcal A\rvert$ lần tính. Mạng $\hat v$ là phi ví dụ, vì thiếu giá trị từng hành động. Mâu thuẫn của vòng trước đã hết.
- **Chỗ phải đoán (nhẹ):**
  - Ở L08-2-01, gạch đầu dòng định nghĩa chưa có chữ “một lần tính”, chỉ hình có. Vì vậy “dạng khác” ở L08-2-03 khác định nghĩa ở thuộc tính nào phải nhìn hình mới biết.
  - Ở L08-2-02, tám tham số do người giảng chọn, trong khi L08-2-01 nói tầng ẩn “tự học”.

**Hàm mất mát TD với mục tiêu dừng gradient (L08-2-05 → L08-2-07)**
- **Ý tưởng:** viết cập nhật Q-learning thành bước hạ gradient của bình phương sai số, trong đó mục tiêu được coi là hằng.
- **Cách làm:**
  - Mỗi mẫu đi qua cùng một mạng hai lần. Lần trên quan sát kế cho mục tiêu: thưởng cộng chiết khấu nhân giá trị lớn nhất, phần tương lai tắt khi kết thúc. Lần trên cặp quan sát–hành động cho dự đoán.
  - Hàm mất mát lấy trung bình bình phương hiệu trên lô.
  - Vạch “sg” trong hình chặn gradient đi qua mục tiêu.
  - Gradient còn lại là sai số TD nhân hướng làm tăng dự đoán của hành động đã làm. Trên $\tau_0$, bước là $(0;2)$.
- **Vì sao cần dừng gradient:** theo L08-2-07, gradient đầy đủ còn kéo nhánh chậm xuống dù mẫu chỉ có hành động nhanh.
- **Khác Bài 07:** cùng là bán gradient, nhưng viết thành hàm mất mát để lan truyền ngược tính được. Câu (b) “trường hợp riêng” ở L08-2-06 chưa có lý do ngay tại trang. Lý do nằm ở ngoặc $\underbrace{o_t}_{\nabla_\theta q_t}$ của L08-2-10, nên em phải lật tới đó.

**Q-learning trực tuyến với mạng (L08-2-08 → L08-2-10)**
- **Ý tưởng:** học từng chuyển ngay khi thu được. Mỗi chuyển là một lô một mẫu, tốn hai lần tính xuôi và một lần ngược.
- **Cách làm:**
  1. Chọn hành động ε-tham lam theo vector giá trị.
  2. Thực hiện hành động, nhận thưởng, quan sát kế, cờ kết thúc và cờ cắt ngắn.
  3. Tính mục tiêu từ cực đại của vector ở quan sát kế; nếu kết thúc thì mục tiêu chỉ là thưởng.
  4. Đi một bước gradient. Với mạng không tầng ẩn, chỉ tham số của hành động đã làm đổi, theo sai số nhân mức nóng.
  5. Lặp tới khi kết thúc hoặc bị cắt ngắn.
- **Vì sao đáng chạy:** đây là cách làm thô; không tầng ẩn thì nó cho lại $\theta=(\tfrac58;-5)$ của Bài 07.
- **Khác Bài 07:** hai dòng tô, cực đại trên vector và bước gradient của mạng.
- **Khớp listing và chạy tay:** cột cuối của L08-2-10 cho thấy mục tiêu của $\tau_0$ đổi sau mọi bước, và cột này dẫn thẳng sang L08-2-11.
- Không còn chỗ không rút ra được.

**Hai nguồn bất ổn (L08-2-11 → L08-2-13)**
- **Mục tiêu di động:** bước học $q$ chạm vào tọa độ mà $y$ cũng dùng. Ngoặc “$\tfrac12\cdot2=1$” cho thấy $y$ tăng đúng bằng $q$, nên $\delta$ đứng yên ở 2. Phi ví dụ bảng Q, với mục tiêu giữ bằng 2, đã đúng thuộc tính “chung tọa độ”.
- **Mẫu liền nhau:** sáu chuyển liền ở Mát kéo $\theta_{\mathrm{nh}}$ từ $-5$ lên $1{,}01$. Vì $\theta_{\mathrm{nh}}$ dùng chung, Nóng chuyển sang nhanh, và đó là hành động sai. Phi ví dụ: lượt 1 có xen Nóng, và $\tau_3$ kéo $\theta_{\mathrm{nh}}$ về $-5$.
- **Không rút ra được từ trang chiếu:**
  - **L08-2-13, dòng thứ hai.** “Phân phối dữ liệu đổi theo chính sách” chưa được cho thấy ở trang nào. Không trang nào nói rằng khi Nóng đã chọn nhanh thì lượt sau xe vào Quá nhiệt, tức là dữ liệu đổi theo chính sách.
  - **L08-2-13, dòng thứ nhất.** Câu “giá trị và mục tiêu tương quan qua $\theta$ chung” quay lại cách nói lỏng mà L08-2-11 vừa sửa. Bảng Q cũng có $\theta$ chung. Chữ “tương quan” lại được dùng cho cả hai nguồn bất ổn, nên em không còn phân biệt được hai nguồn bằng định nghĩa.
- **Chỗ phải đoán:**
  - **L08-2-12.** Sáu chuyển (M, nh) đến từ đâu? Với $\theta=(\tfrac58;-5)$ thì tham lam ở Mát chọn chậm. Trang cũng không nói đường bắt đầu từ $\theta$ “sau lượt 1”; em phải nhớ lại dòng cuối của L08-2-10.
  - **L08-2-12, định nghĩa.** Cụm “kéo $\theta$ về đó” mơ hồ, vì $\theta$ không nằm trong không gian quan sát.
  - **L08-2-13.** Vì sao “giữ mục tiêu cố định” làm $\delta$ giảm thì chưa có con số nào trong mạch. Thực ra phương án B $=\tfrac74$ của L08-2-14 chính là con số đó, nhưng lời giải không nói ra.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời, chỉ từ mặt trang | Chỗ hụt |
|---|---|---|
| $h(o)$, $Q_\theta(o,a)=u_a^\top h(o)$ (L08-2-02) | $h$ biến mức nóng thành chỉ thị Mát/Nóng. $u_a$ là hàng tầng ra của hành động $a$. Bảng thay số cho $(\tfrac{11}4;\tfrac72)$ và $(\tfrac52;-10)$, đúng bằng $q_*$. | Đủ. |
| $\theta_a^\top x(o)$; $x(o)=e_o$; $x(o)=o$ (L08-2-04) | Không tầng ẩn: tích trọng số với đặc trưng cố định. $e_o$ là chỉ thị, và chính là $h(o)$ của trang trước. $x(o)=o$ cho phép tính tay. | Đủ. Nhãn khung ngoài “hai nơ-ron ẩn” làm mờ việc mạng xe đua, với tầng ẩn cố định, nằm ở ô bảng Q. |
| $y_i$, $q_i$, $L_B$ (L08-2-05) | Thưởng; chiết khấu; $(1-Z_i)$ tắt phần tương lai (hình ghi “cờ kết thúc”, listing L08-2-09 ghi “nếu $z=1$: trả $r$”); cực đại ở quan sát kế. $q_i$ là đầu ra của hành động đã làm. sg giữ mục tiêu là hằng. | Hệ số $\tfrac12$ chỉ suy ra được từ việc dòng đầu của L08-2-06 không còn số 2. Câu mở chưa nói vì sao cần lô. |
| $-\nabla_\theta L_B=\tfrac1{\lvert B\rvert}\sum\delta_i\nabla_\theta q_i$ (L08-2-06) | Sai số TD nhân hướng tăng dự đoán; số hạng qua mục tiêu bằng 0. Thay số: $\delta=2$, $\nabla q=(0;1)$, bước $(0;2)$, ngay trên trang. | Câu (b) chưa có lý do tại trang (xem trên). |
| $\delta(\nabla q-\nabla y)$ (L08-2-07) | Gradient đầy đủ trừ thêm phần đi qua mục tiêu. Cực đại ở Nóng là $\max(\tfrac54;1)$, rơi vào chậm, nên nhánh chậm bị kéo xuống $-\tfrac{17}8$. | Đủ. |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t\underbrace{o_t}_{\nabla_\theta q_t}$ (L08-2-10) | Chỉ tham số của hành động đã làm đổi, theo sai số nhân mức nóng. Bốn hàng thay số đều kiểm lại đúng: $(0;\tfrac12)$, $(\tfrac58;\tfrac12)$, $(\tfrac58;\tfrac{33}{32})$, $(\tfrac58;-5)$; cột $y(\tau_0)$ là $\tfrac52$, $\tfrac{21}8$, $\tfrac{97}{32}$, $\tfrac{21}8$. | Đủ. |
| $y=2+\underbrace{\tfrac12\cdot2}_{1}\theta_{\mathrm{nh}}$, $q=\theta_{\mathrm{nh}}$ (L08-2-11) | Mục tiêu chứa đúng số hạng của dự đoán với hệ số 1, nên hiệu không đổi. | Đủ. |
| $y=\tfrac{37}{16}$ khi $\theta_{\mathrm{nh}}\le\tfrac58$; $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(y-\theta_{\mathrm{nh}})$ (L08-2-12) | Khi nhánh nhanh còn thấp, cực đại ở Mát là chậm, nên mục tiêu đứng yên; $\theta_{\mathrm{nh}}$ đuổi theo nó. Kiểm lại: $\theta_{\mathrm{nh}}-\tfrac{37}{16}=(\tfrac34)^n(-\tfrac{117}{16})$ cho đúng $-3{,}17$; $-1{,}80$; $-0{,}77$; $-0{,}001$; $0{,}58$; $1{,}01$. Ở bước $n=5\to6$ vẫn có $0{,}58\le\tfrac58$, nên công thức còn áp. | Đủ. |

## Đánh giá việc thực hiện nhận xét trước

| Đề xuất trước | Trang | Đã làm | Mức độ |
|---|---|---|---|
| (a) Gỡ mâu thuẫn ví dụ–định nghĩa bằng “Dạng khác:” | L08-2-03 | Có: huy hiệu “dạng khác”, câu “Dạng khác: … cần $\lvert\mathcal A\rvert$ lần tính”; ô phi ví dụ giữ nguyên. Chưa thêm “trong một lần tính” vào chữ định nghĩa ở L08-2-01 (hình có). | Tốt |
| (b) Định nghĩa chính xác “mục tiêu di động” | L08-2-11 | Có: “bước học $q$ đổi cả $y$, vì chung tọa độ của $\theta$”; nhãn hình “lặp riêng $\tau_0$, từ $\theta=(0;0)$”; câu bảng Q rút gọn; ngoặc “1”. Chưa dùng nhãn “Định nghĩa.” (dùng chữ đậm, chấp nhận được). | Tốt |
| (c) “Tương quan” và phi ví dụ đúng thuộc tính | L08-2-12 | Có chữ “tương quan” và phi ví dụ “Lượt 1 xen Nóng”. Nhưng cụm “kéo $\theta$ về đó” yếu hơn “kéo $\theta$ cùng một hướng”, và nhãn hình bỏ mất “sau lượt 1”. | Khá |
| (d) Sửa hình lồng, giải thích $e_o$ | L08-2-04 | Có: hai khung ngang hàng trong “$x(o)$ cố định”; câu “Tầng ẩn của mạng xe đua cho đúng $h(o)=e_o$”. | Tốt |
| (e) Ngoặc $\nabla_\theta q_t$ dưới $o_t$ | L08-2-10 | Có. | Tốt |
| (f) Trạm dừng nối bộ ba bất ổn và Atari | L08-2-13 | **Không.** Hai dòng chữ được viết lại nhưng không nối bộ ba hay Atari. Dòng 1 quay về cách nói “$\theta$ chung”; dòng 2 thêm một khẳng định chưa có bằng chứng. | Chưa đạt, có chỗ lùi |
| (g) Câu đầu L08-2-05, chú giải $Z$ | L08-2-05 | Chú giải $Z$ đã chuyển vào nhãn hình “thưởng, cờ kết thúc”. Câu đầu vẫn chưa nói vì sao lấy trên lô. | Một nửa |
| Tinh chỉnh L08-2-01 (khả vi để làm gì, Atari) | L08-2-01 | Không | Chưa làm |
| Tinh chỉnh L08-2-02 (“một bộ tham số”) | L08-2-02 | Không | Chưa làm, nhẹ |
| Tinh chỉnh L08-2-06 (dòng ví dụ tới gradient) | L08-2-06 | Có: $\nabla_\theta q=(0;1)$, $-\nabla_\theta L_B=(0;2)$ | Tốt |
| Tinh chỉnh L08-2-07 (“chưa nhân $\alpha$”, huy hiệu phi ví dụ) | L08-2-07 | Có “chưa nhân $\alpha$”; chưa có huy hiệu | Một nửa |
| Tinh chỉnh L08-2-08 (“tính bằng lan truyền ngược”) | L08-2-08 | Có (“qua lan truyền ngược”) | Tốt |
| Tinh chỉnh trục L08-2-11, L08-2-13 | L08-2-11, L08-2-13 | Không: L08-2-11 vẫn ghi “trước bước 1, 2, 3”, L08-2-13 ghi “số bước 0, 1, 2”, còn L08-3-04 ghi “lần cập nhật 1, 2, 3” | Chưa làm |
| Tinh chỉnh L08-2-09 ($y$ và $y_i$) | L08-2-09 | Không | Chưa làm |

Tóm lại, cả năm đề xuất ưu tiên 1 (a)–(e) đã được làm, và làm tốt. Các chỗ hụt khái niệm lớn của vòng trước (L08-2-03, L08-2-04, L08-2-11) đã hết. Chỗ còn kéo điểm xuống nay dồn về trạm dừng L08-2-13, vì đề xuất (f) chưa làm và hai dòng chữ mới đưa vào một định nghĩa lệch. Thứ hai là L08-2-12, nơi điểm xuất phát và cơ chế chữa còn phải đoán.

## Kiểm trình tự NT-RL-14 cho Bài 08 theo mười bước

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Đúng vị trí. |
| 2. Ví dụ | L08-1-07 | Xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, $Q_\theta=o\,\theta_a$, trường hợp riêng trùng Bài 07. |
| 3. Ứng dụng có nguồn | L08-1-09 | Mnih và cộng sự (2015). |
| 4. Tính chất của bài toán | L08-2-11 → L08-2-13, đo trên cách làm thô L08-2-08 → L08-2-10 | Đúng thiết kế: cách làm thô đi vòng rút gọn, rồi hai tính chất được đo bằng số. |
| 5. Ý tưởng + một cập nhật tính tay | L08-3-08 | Có (ngoài phạm vi chấm). |
| 6. Listing, hàm con có tên | L08-3-09, L08-3-10 | Có. |
| 7. Chạy tay hiện dần | L08-3-11 | Có, ngay sau listing. |
| 8. Cài đặt | L08-3-13 | Có; trang trường hợp riêng L08-3-12 chen giữa. |
| 9. Đánh giá | L08-3-14 → L08-3-19 | Có cấu hình, chi phí, phép thử loại bỏ, điều kiện dùng mẫu cũ, mảnh hai trạng thái. |
| 10. Cải tiến → bài tập | Mạch 4, mạch 5; bài tập tổng hợp có lời giải ở L08-5-08 | Đúng. |

**Trong mạch 2**, thứ tự đã đúng: khái niệm mạng Q → hàm mất mát → ý tưởng kèm một cập nhật (L08-2-08) → listing (L08-2-09) → chạy tay hiện dần (L08-2-10) → hai tính chất → trạm dừng → câu hỏi → bài tập. Chỗ còn lệch, tính vào “Mạch dẫn dắt”:
1. **L08-2-13:** trạm dừng định nghĩa lại “mục tiêu di động” theo cách khác L08-2-11, và nêu một tính chất (“phân phối dữ liệu đổi theo chính sách”) chưa được đo.
2. **Khung khái niệm thiếu “liên hệ thực tế”** ở cả ba khái niệm của mạch: mạng Q (L08-2-01), hàm mất mát TD (L08-2-05) và hai nguồn bất ổn (L08-2-11 → L08-2-13). Atari chỉ xuất hiện ở mạch 1.
3. **L08-2-11 → L08-2-12:** chỗ chuyển thiếu câu nối “sau lượt 1”, và thiếu nguồn gốc của sáu chuyển ở Mát.

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Tình trạng |
|---|---|
| Dòng khóa L08-2-00 nêu kiến thức thu được | Đạt, 5 cụm. |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | **Mạng Q:** đủ bốn bước đầu (L08-2-01 → L08-2-04), thiếu liên hệ thực tế. **Hàm mất mát TD:** đủ định nghĩa, ví dụ, tính chất, phi ví dụ (gradient đầy đủ, L08-2-07), thiếu liên hệ thực tế. **Hai nguồn bất ổn:** đủ định nghĩa, ví dụ, phi ví dụ đúng thuộc tính, tính chất; thiếu liên hệ thực tế. |
| “Trường hợp riêng” | Đạt ở L08-2-00, L08-2-04, L08-2-06(b). Lý do của (b) nằm ở L08-2-10. |
| Câu đủ nghĩa | Còn “kéo $\theta$ về đó” (L08-2-12) và “Mệnh đề. $Q_\theta$ khả vi tại $\theta$. (a)” (L08-2-06), nơi nhãn (a) treo sau giả thiết. |
| Không mã nội bộ | Đạt. Riêng trục “trước bước 1, 2, 3” (L08-2-11) gần với dạng “Bước 1” mà luật tránh. |
| Tên giải thích ở lần đầu | Còn: “khả vi hầu khắp nơi” chưa nói để làm gì (L08-2-01). $\theta^-$ ở L08-2-15 có mô tả bằng lời, chấp nhận được. |
| Ranh giới Bài 06–07, Bài 09 | Đạt; không nhắc DQN kép, dueling hay phát lại ưu tiên. |
| Giả thiết | Đạt; mạch không khẳng định hội tụ. “$\theta_{\mathrm{nh}}$ tăng không chặn” đúng, vì điều kiện $\theta_{\mathrm{ch}}=0\le\theta_{\mathrm{nh}}$ được giữ mãi. |
| Câu hỏi, bài tập | Đạt. L08-2-14 có phương án nhiễu B $=\tfrac74$ (mục tiêu cố định) rất tốt; L08-2-15 ghi số bài. |

## Đề xuất theo thứ tự ưu tiên

Deck đang ở trần 72 trang (10 + 16 + 22 + 8 + 9 + 7). Mọi đề xuất dưới đây sửa trong trang. Số âm tiết là ước lượng tay, cần kiểm bằng `deck_lint.py`.

### Ưu tiên 1: những chỗ sinh viên chưa kể lại được

**(a) L08-2-13: thống nhất định nghĩa và nối với bộ ba bất ổn và Atari.** Thay hai dòng chữ bằng:
- “Mục tiêu di động: bootstrap qua tọa độ chung của $\theta$, như mạng Atari tự tính mục tiêu của mình.”
- “Mẫu liền nhau: chuỗi quan sát tương quan, như các khung Atari liền nhau; Nóng đổi sang nhanh thì dữ liệu sau cũng đổi.”

Dòng 1 dùng lại đúng thuộc tính của L08-2-11, nhờ đó bảng Q vẫn là phi ví dụ. Dòng 2 thay khẳng định trừu tượng bằng hệ quả trên chính ví dụ chung: Nóng chọn nhanh thì vào Quá nhiệt. Mỗi dòng chạm một yếu tố của bộ ba (bootstrap; dữ liệu do chính sách sinh) và có một liên hệ thực tế. Ước khoảng 38–40 âm tiết, nhãn hình đều ≤ 5 âm tiết.

Trong hình, thêm hai nét để mũi tên tới hai hộp có lý do:
- **Ô trái:** vẽ một vạch ngang nét đứt nhạt ở giá trị 2, nhãn “giữ 2: δ giảm”.
- **Ô phải:** đặt một điểm xám ở $-5$ trước điểm đầu, nhãn “xen $\tau_3$”.

**(b) L08-2-14: cho con số của cách chữa thứ nhất.** Nối vào lời giải: “B $=\tfrac74$ là $\delta$ nếu mục tiêu giữ bằng 2.” Câu này dùng đúng phương án nhiễu đã có, khoảng +10 âm tiết, trang vẫn dưới trần. Sinh viên khi đó có bằng chứng bằng số rằng giữ mục tiêu cố định làm $\delta$ giảm, trước khi gặp mạng mục tiêu ở mạch sau.

**(c) L08-2-12: điểm xuất phát, nguồn gốc mẫu, và vẽ phi ví dụ.**
- Câu định nghĩa: “Mẫu liền nhau tương quan: mẫu gần nhau cùng vùng quan sát, nên nhiều bước liền kéo $\theta$ cùng một hướng.”
- Nhãn hình: “giả sử sau lượt 1: sáu chuyển (M, nh, 2, M)”. Chữ “giả sử” trả lời câu hỏi “vì sao tham lam ở Mát chọn chậm mà lại có sáu lần nhanh”.
- Vẽ phi ví dụ ngay trên trục. Trước $n=0$, thêm một đoạn xám cho lượt 1, đi qua $\theta_{\mathrm{nh}}=0\to\tfrac12\to\tfrac12\to\tfrac{33}{32}\to-5$. Dải ô dưới trục của đoạn này ghi M, N, M, N, với ô N cuối tô đỏ, nhãn “xen Nóng: $\tau_3$ kéo về”. Sau đó mới tới đoạn xanh sáu ô M.
- Hình khi đó cho thấy trực tiếp sự khác nhau: ở lượt 1, $\theta_{\mathrm{nh}}$ cũng vượt vạch $\tfrac58$ sau $\tau_2$, nhưng mẫu Nóng sửa lại; sáu chuyển chỉ ở Mát thì không có gì sửa.
- Câu cuối rút thành “Lượt 1 xen Nóng nên $\tau_3$ sửa lại; chỉ Mát thì không.” Câu này giữ vai trò phi ví dụ và cũng là lý do của “trộn mẫu cũ”.

### Ưu tiên 2: dòng lý do và câu mở

**(d) L08-2-06: viết lại mệnh đề và đặt lý do của (b) tại trang.**
- “Mệnh đề. Nếu $Q_\theta$ khả vi tại $\theta$ thì (a) …”.
- “(b) Không tầng ẩn: $\nabla_\theta q_i=x(O_i)$ ở khối $A_i$; lô một mẫu cho bán gradient Bài 07, là trường hợp riêng.”
- Bỏ chữ “Ví dụ trên $\tau_0$:” (dòng công thức đã tự rõ) để bù phần âm tiết tăng.

**(e) L08-2-05: câu mở nói vì sao cần lô.** “Lan truyền ngược cần một hàm mất mát vô hướng; lấy trung bình trên lô (minibatch) $B$, ở mạch này lô một mẫu.”

**(f) L08-2-11, L08-2-13: một cách ghi trục.** Đổi “trước bước 1, 2, 3” và “số bước 0, 1, 2” thành “lần cập nhật 1, 2, 3” như ô trái của L08-3-04. Sinh viên sẽ nhận ra L08-3-04 là L08-2-11 cộng thêm mạng mục tiêu, và trang tránh được dạng chữ “bước 1”.

### Ưu tiên 3: tinh chỉnh

- **L08-2-01:**
  - Gạch đầu dòng hai: “cho giá trị mọi hành động trong một lần tính, $\mathbf q_\theta(o)$”. Câu này làm “dạng khác” ở L08-2-03 khác đúng ở thuộc tính này.
  - Gạch đầu dòng ba: “khả vi hầu khắp nơi, để lan truyền ngược”.
  - Dưới hình, thêm nhãn ngắn “Atari: tầng tích chập” để có liên hệ thực tế của mạng Q.
- **L08-2-02:** “Ví dụ. Một bộ tham số: tầng ẩn (hidden layer) ReLU biến mức nóng thành chỉ thị.” Câu này gỡ cảm giác mâu thuẫn với “tự học”.
- **L08-2-04:**
  - Khung ngoài đổi nhãn “hai nơ-ron ẩn” thành “tầng ẩn học được”.
  - Khung giữa thêm “hàm tuyến tính” để khớp Hệ quả (a).
  - Thêm một mũi tên nét đứt từ chữ “mạng xe đua” tới ô bảng Q.
- **L08-2-07:** huy hiệu “phi ví dụ” cạnh mũi tên gradient đầy đủ, cùng kiểu với L08-2-03 (xem Câu hỏi 1).
- **L08-2-09:** BƯỚC-GRADIENT nhận $y$ nhưng dùng $y_i$; nên ghi thống nhất, chẳng hạn truyền $(y_i)_{i\in B}$.
- **L08-2-11:** trang có khoảng mười công thức nội dòng ($q$, $y$, $\theta$, $\theta_{\mathrm{nh}}$, $Q$, $\tau_0$, $(\mathrm M,\mathrm{nh})$, …). Cần kiểm trần “≤ 4 ký hiệu nội dòng” bằng `deck_lint.py`. Nếu vượt, đổi “Bảng $Q$: $\tau_0$ chỉ đổi ô $(\mathrm M,\mathrm{nh})$; $y$ giữ 2” thành “Bảng Q: mục tiêu của $\tau_0$ giữ bằng 2.”

## Điểm trừ theo tiêu chí

| Tiêu chí | Điểm trừ (mã trang) | Cách sửa |
|---|---|---|
| Ý đồ của mạch | Ý đồ kể lại được trọn. Mục Kể lại còn một chỗ “không rút ra được” ở L08-2-13, nên theo điều kiện chấm chưa lên 9. | (a) |
| Hiểu trực quan thuật toán | Thuật toán kể lại đủ bước, lý do, khớp listing–chạy tay. Điểm bị chặn vì L08-2-13 còn khẳng định không rút ra được, và L08-2-06(b) đặt lý do ở trang khác. | (a), (d) |
| Mạch dẫn dắt | L08-2-13 định nghĩa lại khác L08-2-11. Chỗ chuyển L08-2-11 → L08-2-12 thiếu “sau lượt 1”. Ba khái niệm thiếu liên hệ thực tế. | (a), (c), tinh chỉnh L08-2-01 |
| Trực quan hóa | Phi ví dụ “xen Nóng” ở L08-2-12 chỉ có chữ. Mũi tên tới hai cách chữa ở L08-2-13 chưa có hình lý do. Trục L08-2-11, L08-2-13 ghi khác nhau. | (a), (c), (f) |
| Liên kết ví dụ–toán | Mọi công thức chính có dòng thay số và nghĩa từng số hạng. Còn hệ số $\tfrac12$ của $L_B$ chỉ suy ra gián tiếp (tinh chỉnh). | (d) |
| Cân bằng trực giác–chứng minh | Mỗi kết quả có cả dòng chứng minh và hình trực giác. Dòng lý do của L08-2-06(b) nằm ở L08-2-10 (tinh chỉnh). | (d) |
| Từ lý thuyết đến thuật toán | Không có điểm trừ đáng kể; còn $y$/$y_i$ ở L08-2-09. | Tinh chỉnh |

## Câu hỏi cho tác giả

1. **Huy hiệu “phi ví dụ” trong hình** (đã dùng ở L08-2-03, đề xuất cho L08-2-07). “Phi ví dụ” không có trong danh sách nhãn được phép, trong khi yêu cầu của tác giả đòi phi ví dụ cho mỗi khái niệm. Huy hiệu trong hình có được coi là hợp lệ không? Báo cáo không trừ điểm vì việc này.
2. **L08-2-05 có hai đến ba phần tử mới** (lô, hàm mất mát $L_B$, phép dừng gradient). Tách trang sẽ vượt trần 72 trang, và gộp sang L08-2-06 thì trang đó đã gần trần. Tác giả chấp nhận mật độ này cho trang định nghĩa hàm mất mát không? Báo cáo không trừ điểm chỗ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ dòng khóa L08-2-00 và trạm dừng L08-2-13, nhưng dòng thứ hai của L08-2-13 còn không rút ra được, nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: Q-learning trực tuyến kể lại được ý tưởng, các bước, lý do và khớp listing với chạy tay; điểm bị chặn vì mục Kể lại còn hụt ở L08-2-13, và lý do của L08-2-06(b) phải lật tới L08-2-10. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: mỗi trang đẩy câu hỏi thêm một bước và mâu thuẫn ở L08-2-03 đã hết, nhưng trạm dừng L08-2-13 định nghĩa lệch với L08-2-11 và chỗ chuyển sang L08-2-12 thiếu điểm xuất phát. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mạng, hình lồng, sg, vòng học và hai nguồn bất ổn đều được vẽ, còn phi ví dụ “xen Nóng” và lý do của hai cách chữa ở L08-2-13 chưa được vẽ. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi công thức chính có nghĩa từng số hạng và dòng thay số từ xe đua (đã kiểm L08-2-07, L08-2-10, L08-2-11, L08-2-12), chỉ còn tinh chỉnh hệ số $\tfrac12$ của $L_B$. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mệnh đề gradient, gradient đầy đủ, mục tiêu di động và mẫu liền nhau đều có dòng tính và hình trực giác trên ví dụ, còn đặt lại vị trí dòng lý do của L08-2-06(b) là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing L08-2-09 gắn với hàm mất mát, mệnh đề gradient, ý tưởng lô một mẫu hoặc cờ $U$, và trạm dừng nối hai tính chất với hai cơ chế của mạch sau. |
