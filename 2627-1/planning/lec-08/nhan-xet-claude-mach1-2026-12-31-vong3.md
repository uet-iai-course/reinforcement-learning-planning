# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 08", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4`; 10 trang (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-09, L08-1-08, L08-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,38).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 08" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-09, L08-1-08, L08-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét bản sửa: Bài 08, mạch 1 (Mở đầu), trang L08-1-01 đến L08-1-10

## Kể lại như sinh viên

Phần kể dưới đây chỉ dựa trên ảnh và chữ của mười trang, theo thứ tự trình chiếu 01 → 07 → 09 → 08 → 10, cộng với những gì Bài 06–07 đã dạy.

### 1. Ý đồ của phần này

Bài 07 dừng ở Q-learning bán gradient (L08-1-02). Khi thay hàm tuyến tính bằng mạng thì vẫn đủ bộ ba bất ổn, nên mất bảo đảm hội tụ. Với ảnh Atari gồm 28 224 điểm ảnh, bảng Q quá lớn. Hàm tuyến tính thì cần đặc trưng chọn tay cho từng trò, nên phải dùng một mạng Q tự học đặc trưng (L08-1-05). Bài toán được gọi tên là "điều khiển từ quan sát lớn" (L08-1-06). Xe đua là phi ví dụ, dùng để tính tay. Atari là ứng dụng thật. Ngay trên xe đua, mạng không tầng ẩn (trùng hàm tuyến tính của Bài 07) với đặc trưng mức nóng chỉ cho được "luôn chậm" hoặc "luôn nhanh", không đạt π\* (L08-1-08). Từ đó đến câu hỏi trung tâm: học bằng mạng thế nào cho ổn định (L08-1-10).

Những chỗ còn hụt:
- **Nối kết quả ở L08-1-08 với câu hỏi ở L08-1-10.** Sinh viên phải tự rút ra "đặc trưng mức nóng chọn trước không đủ, nên cần đặc trưng học được". Lời giải mới dừng ở "hiệu cùng dấu; π\* cần trái dấu". Ý này suy ra được, vì hình L08-1-05 đặt "đặc trưng chọn trước" cạnh "đặc trưng học được", nhưng trang không viết ra.
- **Lý do dùng một phi ví dụ làm ví dụ chung** nay kể được ở mức đoán nhẹ. L08-1-04 ghi "tính tay: xe đua", L08-1-07 ghi "Chạy tay bằng…". Lần trước chỗ này không kể được.

### 2. Các phương pháp xuất hiện

**Q-learning bán gradient (nhắc lại, L08-1-02)**
- *Ý tưởng:* kéo dự đoán của cặp vừa đi về phía mục tiêu một bước.
- *Các bước:* tính dự đoán. Tính mục tiêu bằng thưởng vừa nhận cộng γ nhân giá trị tốt nhất ở bước kế. Lấy hiệu, gọi là sai số TD. Dịch tham số theo gradient của dự đoán, tỉ lệ với hiệu đó.
- *Vì sao gọi là "bán":* mục tiêu được coi là hằng. Nhãn (2) đã nói rõ.
- Kể được hết. Dòng "Ký hiệu: θ thay w, O thay S" nay đã đủ.

**Bảng Q, hàm tuyến tính, mạng Q (hình L08-1-05)**
- Bảng có một hàng cho mỗi quan sát, phần lớn chưa gặp.
- Hàm tuyến tính (nhãn "Bài 07") học trọng số trên đặc trưng chọn trước, có biểu tượng khóa.
- Mạng Q học cả đặc trưng.
- Kể được.

**Mạng không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$ (L08-1-07)**
- Kể được: giá trị bằng mức nóng nhân một trọng số riêng của mỗi hành động.
- Kể được, nhưng còn mơ hồ: nó là "trường hợp riêng trùng Bài 07". Trang không nói trường hợp riêng *của cái gì* (của mạng Q), cũng không nói trùng *cái gì* của Bài 07 (hàm tuyến tính trên đặc trưng mức nóng). Sinh viên phải đoán chiều của quan hệ tổng quát–riêng.

**Chính sách tham lam từ mạng (hình L08-1-09):** kể được. Mạng cho một giá trị mỗi hành động, ô lớn nhất được viền là hành động tham lam.

**Q-learning trực tuyến, DQN, hai cải tiến (sơ đồ L08-1-04, mức xem trước)**
- Kể được: học từng chuyển gặp hai giới hạn. "Mẫu liền nhau tương quan" dẫn tới bộ nhớ phát lại. "Mục tiêu di động" dẫn tới mạng mục tiêu ("mục tiêu: θ cũ"). Tiền xử lý gồm chồng bốn khung và cắt phần thưởng, sửa giới hạn "một khung thiếu hướng bay".
- **"Bước tỉ lệ thang g": không rút ra được từ trang chiếu (L08-1-04).** Ký hiệu g chưa xuất hiện ở đâu trong mạch 1, nên sinh viên không biết bộ tối ưu thích nghi sửa giới hạn gì. Lần trước nhãn này là "bước tỉ lệ gradient". Đề xuất "thang gradient" đã bị rút thành "thang g", tức là chỗ cụt cũ đổi thành một ký hiệu chưa định nghĩa.

### 3. Các công thức chính

**Cập nhật bán gradient và mục tiêu $Y_t$ (L08-1-02):** kể được hết.
- (1) là sai số TD, tức khoảng cách giữa mục tiêu và dự đoán.
- α là bước học; gradient chỉ hướng làm tăng dự đoán.
- (2) là mục tiêu, coi là hằng.
- R là thưởng, γ chiết khấu phần tương lai, max lấy hành động tốt nhất ở quan sát kế.

**Cỡ quan sát (L08-1-05):** kể được.
- $84\cdot84\cdot4$ là số điểm ảnh của bốn khung sau tiền xử lý.
- $2^{28\,224}$ là số quan sát khác nhau khi mỗi điểm ảnh chỉ có hai mức, tức số hàng của bảng.

**Đặc tả bài toán (L08-1-06):** kể được.
- $p(\cdot\mid O_t,A_t)$ cố định, chưa biết, sinh ra thưởng, quan sát kế và cờ kết thúc.
- Markov nên bỏ được lịch sử. Tập hành động hữu hạn.
- Định nghĩa nay có chữ "mạng".

**$q_*$ và lượt 1 (L08-1-07):** kể được.
- Ô viền là hành động tối ưu: nhanh ở Mát, chậm ở Nóng.
- Lượt 1 gồm bốn chuyển. Ký hiệu $\tau_k$ chưa có chú giải, nhưng đoán được là chuyển thứ k.

**Hiệu Δ (L08-1-08):** gần như kể được hết.
- $\Delta(o)$ là hiệu giữa giá trị của nhanh và của chậm; Δ > 0 thì chọn nhanh.
- Với mạng không tầng ẩn, $\Delta(o)=o(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$. Vì $o\in\{1;2\}$ dương nên hai hiệu cùng dấu.
- Hình có dòng thay số: Δ = −45/8 ở Mát và −45/4 ở Nóng. Hiệu của $q_*$ là +3/4 và −25/2, trái dấu.
- **Còn một chỗ không rút ra được từ trang chiếu (L08-1-08):** θ = (5/8; −5) "sau lượt 1" do thuật toán nào sinh ra, và tính thế nào. Sinh viên đoán là Q-learning bán gradient của Bài 07 chạy trên lượt 1 với α = 1/4 từ θ = 0, nhưng không kiểm được.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Ưu tiên 1. L08-1-07: "mạng không tầng ẩn, trường hợp riêng trùng Bài 07" | Đã làm | Có chữ "trường hợp riêng", nhưng thiếu "của mạng Q" và "hàm tuyến tính", nên chiều của quan hệ còn mơ hồ. |
| Ưu tiên 1. L08-1-07: nói thuộc tính bị vi phạm và lý do dùng phi ví dụ | Làm một phần | "lặp lại hai quan sát" nêu đúng thuộc tính bị vi phạm. Lý do dùng ("đủ nhỏ để tính tay") chỉ có gián tiếp qua L08-1-04. |
| Ưu tiên 1. L08-1-04: "Atari · tính tay: xe đua" | Đã làm | Tốt. Hết mâu thuẫn với L08-1-07. |
| Ưu tiên 2. L08-1-08: bỏ đường nội suy và điểm o ≈ 1,06 | Đã làm | Tốt. Hình không còn chi tiết gây hiểu sai. |
| Ưu tiên 2. L08-1-08: ngoặc hiệu $q_*$ (+3/4; −25/2), nhãn Δ ở hai mức, chú giải "cùng dấu / trái dấu" | Đã làm | Tốt. Hình nay mang dòng thay số. |
| Ưu tiên 2. L08-1-08: nhãn nguồn θ ("sau lượt 1, Bài 07") | Làm một phần | Có "sau lượt 1", thiếu "Bài 07", nên con số chưa có đường tính. |
| Ưu tiên 2. L08-1-08: bỏ dòng $Q_\theta=o\theta_a$ trùng; "cả bốn chính sách tất định" | Đã làm | Tốt. Trang còn 4 ký hiệu nội dòng. |
| Ưu tiên 2. Lời giải thành kết luận | Làm một phần | Đã thêm "π\* cần trái dấu". Thiếu vế "đặc trưng mức nóng không đủ". |
| Ưu tiên 3. Đổi chỗ L08-1-08 và L08-1-09 | Đã làm | Đúng NT-RL-14: ví dụ → ứng dụng → tính chất. |
| Ưu tiên 4. L08-1-06: định nghĩa có tên bài toán và chữ "mạng" | Đã làm | Tốt. Còn thiếu "Ví dụ." gắn nhãn sau định nghĩa. |
| Ưu tiên 5. L08-1-09: câu 43 trò khớp L08-3-15; "(convolutional network)" | Đã làm | Câu đã khớp. "Mạng tích chập" có tên tiếng Anh nhưng nghĩa chưa có (xem dưới). |
| Ưu tiên 5. L08-1-04: "hướng bay", thêm "cắt phần thưởng", "bước riêng mỗi tọa độ" | Đã làm | Tốt. |
| Ưu tiên 5. L08-1-04: "bước tỉ lệ thang gradient" | **Làm sai** | Thành "thang g", với g chưa định nghĩa. |
| Tinh chỉnh. L08-1-02: "O thay S" | Đã làm | Tốt. |
| Tinh chỉnh. L08-1-02: "Với mạng nơ-ron, vẫn đủ…" | Chưa làm | Nhỏ. |
| Tinh chỉnh. L08-1-04: dàn lại hai hộp giới hạn | Đã làm | Thứ tự hộp nay khớp mũi tên. |
| Tinh chỉnh. "Quá nhiệt (Q)" trùng chữ Q | Chưa làm | Nhỏ, vì sửa thì phải sửa dây chuyền ở mạch 2–5. |

Tóm lại, gần hết các đề xuất ưu tiên đã được thực hiện, và phần lớn làm tốt. Đáng kể nhất là hình L08-1-08 đã sạch và có số, thứ tự trang đã đúng NT-RL-14, định nghĩa đã có chữ "mạng". Còn bốn chỗ: một hồi quy ("thang g"), nguồn của θ, câu kết luận của L08-1-08, và chiều của "trường hợp riêng".

---

## Kiểm trình tự NT-RL-14 (mười bước) cho cả bài

Chỉ các bước nằm trong mạch 1 được tính vào điểm.

| # | Bước | Trang | Nhận xét |
|---|---|---|---|
| 1 | Bài toán | L08-1-06 | Có. Định nghĩa gọi tên bài toán, có "mạng $Q_\theta(o,a)$", có Markov và $p$. |
| 2 | Ví dụ | L08-1-07 | Có. Xe đua tự nhận là phi ví dụ và nói thuộc tính bị vi phạm. Thiếu một "Ví dụ." dương gắn nhãn ngay sau định nghĩa (khung khái niệm). |
| 3 | Ứng dụng có nguồn | L08-1-09 | Có. Nay đứng sau ví dụ và trước tính chất: **đã đúng trình tự**. |
| 4 | Tính chất | L08-1-08 (giới hạn biểu diễn); L08-2-11 đến L08-2-13 (hai nguồn bất ổn) | Khớp. Hai nguồn bất ổn được đo bằng số sau vòng rút gọn L08-2-08 đến L08-2-10. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-3-08 | Có. |
| 6 | Listing | L08-3-09, L08-3-10 | Có, chia hàm con có tên. |
| 7 | Chạy tay hiện dần | L08-3-11 | Có. |
| 8 | Cài đặt | L08-3-13 | Có, dạng bảng, không có mã. Trường hợp riêng DQN → Q-learning trực tuyến ở L08-3-12. |
| 9 | Đánh giá | L08-3-14 đến L08-3-19, L08-3-17 | Có phép thử loại bỏ thành phần, mệnh đề mẫu cũ, phản ví dụ hai trạng thái, và chệch lên của phép cực đại như giới hạn mở. |
| 10 | Cải tiến, bài tập | Mạch 4, 5 (vòng rút gọn); bài tập L08-2-15, L08-3-21, L08-4-07, L08-5-07; lời giải tổng hợp L08-5-08 | Có. |

Khung mở đầu (bìa, tiên quyết, mục tiêu, nội dung, bài toán, vấn đề trung tâm) đủ và đúng thứ tự. Bìa không có câu luận điểm.

Việc đổi chỗ có một cái giá nhỏ: mô hình $o\,\theta_a$ giới thiệu ở L08-1-07 hai trang sau mới dùng. Tiêu đề L08-1-08 ("…với mức nóng") và công thức Δ, vốn viết lại $o(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$, đã nối lại đủ. Không trừ điểm.

## Kiểm yêu cầu của tác giả cho mạch 1

| Yêu cầu | Tình trạng |
|---|---|
| Giới hạn của Bài 07: đặc trưng chọn trước không đủ | L08-1-05 nêu cho Atari. L08-1-08 cho bằng chứng trên xe đua nhưng chưa có câu kết luận. |
| Bộ ba bất ổn vẫn còn với hàm phi tuyến | Đạt (L08-1-02). |
| Bài toán học $Q_\theta(o,a)$ bằng mạng nơ-ron | Đạt (L08-1-06). |
| Xe đua: γ = 1/2, α = 1/4, quan sát là mức nóng | Đạt (L08-1-07). |
| Mạng không tầng ẩn trùng Bài 07, dùng chữ "trường hợp riêng" | Đạt về chữ. Chưa rõ quan hệ là trường hợp riêng của cái gì (L08-1-07). |
| Ứng dụng có nguồn | Đạt (L08-1-09). |
| "Câu hỏi:" | Đạt (L08-1-08). |
| Khung khái niệm: định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | Có 06 → 07 → 08 → 09, thiếu ví dụ dương gắn nhãn. |
| Mọi tên được giải thích ở lần dùng đầu | Còn "thang g" (04). "Mạng tích chập" mới có tên tiếng Anh, chưa có nghĩa (09). "Phản ví dụ" (03) và "phi ví dụ" (07) là hai thuật ngữ khác nhau, cùng mạch, đều chưa giải thích. |
| Không có cụm cụt | "trường hợp riêng trùng Bài 07" (07) còn tỉnh lược. "Mạng vẫn đủ bộ ba bất ổn" (02) hơi tỉnh lược. |
| Giả thiết đúng | Đúng. Câu 43 trò đã khớp L08-3-15. Mạch 1 không hứa hội tụ. "mục tiêu: θ cũ" không nói mục tiêu cố định mãi. |
| Ranh giới với Bài 06–07 và Bài 09 | Đúng. |

---

## Góp ý theo trang, xếp theo ưu tiên

Cả bài có 72 trang, đúng trần. Mọi đề xuất dưới đây giữ nguyên 10 trang của mạch, chỉ đổi chữ, nhãn hình hoặc lượt hiện.

### Ưu tiên 1: L08-1-04, sửa "thang g"

- Đổi nhãn hộp nét đứt "bước tỉ lệ thang g" thành **"bước tỉ lệ thang gradient"**. Cụm này khớp tiêu đề L08-4-01 và bảng L08-6-01. Nới hộp sang trái nếu cần; hộp bên phải ("một khung thiếu hướng bay") không phải dời.

### Ưu tiên 2: L08-1-08, câu kết luận và nguồn của θ

**Chữ**
- Chuyển "Δ(o) > 0: chọn nhanh" vào hình, làm nhãn ngắn cạnh trục tung hoặc cạnh ngoặc Δ ở Mát. Nhãn ≤ 5 âm tiết nên không tính vào số đếm, và đỡ được khoảng 3–4 âm tiết.
- Viết lại lời giải: **"Lời giải: B. Hiệu cùng dấu, π\* cần trái dấu: mức nóng không đủ."** Vế cuối là cầu nối sang câu hỏi "khi quan sát quá lớn để thiết kế đặc trưng…" ở L08-1-10, và gọi đúng tên giới hạn của Bài 07. Ước tính trang vẫn ≤ 40 âm tiết sau khi chuyển dòng quy ước dấu.

**Hình**
- Đổi nhãn "θ = (5/8; −5) / sau lượt 1" thành "θ = (5/8; −5) / Bài 07, sau lượt 1". Phần chữ chỉ có 5 âm tiết nên không tính vào số đếm. Sinh viên biết con số đến từ Q-learning bán gradient chạy trên chuỗi chuyển ở L08-1-07; mạch 2 (L08-2-10) sẽ tính lại từng bước.
- **Lượt hiện:** kiểm để hình hiện cùng lượt bấm với "Lời giải:". Chú giải "tia: cùng dấu · $q_*$: trái dấu" và hai ngoặc Δ chính là đáp án. Nếu hình hiện từ đầu thì câu hỏi mất tác dụng.
- Ở mức Nóng, đầu tia $o\theta_{\mathrm{nh}}$ trùng đúng điểm $q_*(\mathrm N,\mathrm{nh})=-10$. Nên dời nhãn "Δ = −45/4" sang trái ngoặc và tô điểm $q_*$ bằng vòng rỗng lớn hơn chấm đặc của tia, để mắt tách được "tia đi qua" và "giá trị đúng".

### Ưu tiên 3: L08-1-07, nói rõ chiều của "trường hợp riêng", chú giải τ

- Viết lại câu thứ hai trong hộp: **"Chạy tay bằng mạng không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$: trường hợp riêng của mạng Q, trùng hàm tuyến tính Bài 07 trên mức nóng."** Câu này nêu đủ ba tầng: mạng Q tổng quát, mạng không tầng ẩn, hàm tuyến tính Bài 07. Nó cũng chuẩn bị cho hình ba khung lồng nhau ở L08-2-04.
- Để bù chỗ (trang đang sát trần 40 nếu tính cả chữ trong ô tiêu đề bảng), bỏ chú giải "nhãn: hành động · ? · phần thưởng", vì nhãn cạnh "chậm · ? · +1" tự đọc được. Giữ "?: xác suất bị che".
- Dưới chuỗi chuyển thêm nhãn ngắn "τ_k: chuyển thứ k" (≤ 5 âm tiết, không tính). Các mạch sau dùng $\tau_0,\dots,\tau_3$ liên tục.
- Nếu còn chỗ, nối vào câu đầu "…nên là phi ví dụ, nhưng đủ nhỏ để tính tay". Như vậy lý do dùng nằm ngay trên trang, không phải dựa vào L08-1-04.

### Ưu tiên 4: L08-1-06, ví dụ dương sau định nghĩa

- Thêm dưới hộp định nghĩa: **"Ví dụ. Ảnh Atari: $2^{28\,224}$ quan sát, hầu hết chỉ gặp một lần."** Trang hiện khoảng 31 âm tiết, thêm dòng này vẫn dưới 40. Khung định nghĩa → ví dụ (06) → phi ví dụ (07) → tính chất (08) → liên hệ thực tế (09) khi đó đủ năm bậc.

### Ưu tiên 5: L08-1-09, nghĩa của "mạng tích chập"

- Trong hình, dưới khối "mạng tích chập", thêm nhãn "bộ lọc trượt trên ảnh" (5 âm tiết, không tính). Sinh viên biết vì sao mạng này hợp với đầu vào 4 × 84 × 84.
- Nếu còn chỗ, ghi điều kiện so sánh: "Cùng một cấu hình, theo điểm kiểm định, DQN hơn…". Câu này khớp giả thiết "điểm kiểm định theo đúng điều kiện của Mnih và cộng sự (2015)". Trang hiện khoảng 37 âm tiết, nên đây là tùy chọn.

### Tinh chỉnh

- **L08-1-03, mục tiêu 4:** "Kiểm trên phản ví dụ" dễ lẫn với "phi ví dụ" ở L08-1-07. Nên đổi thành "Kiểm trên mảnh hai trạng thái của Bài 07: mạng mục tiêu không ngăn phân kỳ", khớp tiêu đề L08-3-18.
- **L08-1-02:** "Với mạng nơ-ron, vẫn đủ bộ ba bất ổn (deadly triad): …" đọc trọn câu hơn "Mạng vẫn đủ…". Đây cũng là lần đầu chữ "mạng" xuất hiện.
- **L08-1-05:** "trò chơi điện tử Atari" ở câu đầu để giải thích tên ngay lần dùng đầu.
- **L08-1-07:** "Quá nhiệt (Q)" trùng chữ Q của hàm giá trị. Chỉ sửa nếu sửa đồng loạt ở mạch 2–5.

---

## Điểm trừ

1. **L08-1-04, Hiểu trực quan thuật toán:** "bước tỉ lệ thang g" dùng ký hiệu g chưa định nghĩa. Không kể được bộ tối ưu thích nghi sửa giới hạn gì. Đây là hồi quy so với đề xuất lần trước. Sửa theo ưu tiên 1.
2. **L08-1-08, Liên kết ví dụ–toán:** θ = (5/8; −5) không có đường tính, cũng không ghi thuật toán sinh ra nó. Sửa theo ưu tiên 2.
3. **L08-1-08 → L08-1-10, Mạch dẫn dắt và Từ lý thuyết đến thuật toán:** lời giải dừng ở "hiệu cùng dấu; π\* cần trái dấu". Chưa có vế "mức nóng (đặc trưng chọn trước) không đủ", nên chỗ chuyển sang câu hỏi trung tâm thiếu lý do trên trang. Sửa theo ưu tiên 2.
4. **L08-1-07, Hiểu trực quan thuật toán (đặc tả ví dụ):** "trường hợp riêng trùng Bài 07" không nói trường hợp riêng của gì và trùng với gì. $\tau_k$ chưa chú giải. Trang mang hai phần tử mới (nhận định phi ví dụ, mô hình $o\theta_a$) và sát trần âm tiết. Sửa theo ưu tiên 3.
5. **L08-1-06, khung khái niệm (Hiểu trực quan thuật toán):** thiếu "Ví dụ." dương gắn nhãn sau định nghĩa. Sửa theo ưu tiên 4.
6. **L08-1-08, Trực quan hóa:** nếu hình hiện trước lượt bấm thì lộ đáp án. Ở mức Nóng, đầu tia trùng điểm $q_*$ nên khó tách. Sửa theo ưu tiên 2.
7. **L08-1-09 và L08-1-03, tên ở lần dùng đầu:** "mạng tích chập" chưa có nghĩa. "Phản ví dụ" và "phi ví dụ" cùng mạch, chưa phân biệt. Sửa theo ưu tiên 5 và tinh chỉnh.

## Câu hỏi cho tác giả

1. Ô xám "1 . k" ở góc phải dưới mỗi trang là số trang của reveal.js. Nếu đó là phần tử điều hướng của khuôn trang, không phải "huy hiệu số", thì không trừ điểm. Câu hỏi này lặp lại lần trước vì chưa có trả lời.
2. Sơ đồ neo là chuỗi tuyến tính, nên hộp "một khung thiếu hướng bay" treo dưới mũi tên đi ra từ bộ tối ưu. Sinh viên có thể đọc thành giới hạn của bộ tối ưu, trong khi bảng L08-6-01 đặt nó ở hàng DQN. Có được treo hộp này từ khối DQN không? Nếu không, cách sửa trong luật là đổi chữ thành "vẫn còn: một khung thiếu hướng bay". Điểm này không tính vào điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do cần mạng, cần học ổn định và vai trò tính tay của xe đua đã kể được từ L08-1-02, L08-1-04, L08-1-05, L08-1-07; còn phải tự nối kết quả L08-1-08 thành "đặc trưng chọn trước không đủ". |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả bài toán ở L08-1-06 đã đủ (tên, mạng, Markov, $p$), nhưng "thang g" ở L08-1-04 không rút ra được, và chiều "trường hợp riêng" ở L08-1-07 còn phải đoán. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đã đúng NT-RL-14 (ví dụ → ứng dụng → tính chất), còn đúng một chỗ chuyển thiếu lý do là L08-1-08 sang L08-1-10. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi cấu trúc và so sánh đã có hình, hình L08-1-08 đã sạch và có số; còn nguy cơ lộ đáp án theo lượt hiện, và nhãn "thang g" trong sơ đồ phải đọc kèm mạch 4. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: Δ và hiệu $q_*$ đã có dòng thay số trên hình, chỉ còn θ = (5/8; −5) chưa có đường tính hay nguồn trên trang. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cỡ bảng có dòng tính kèm hình ba cột; giới hạn biểu diễn có dòng chứng minh $\Delta(o)=o(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$ kèm hình tia và $q_*$; góp ý còn lại chỉ là câu kết luận. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: sơ đồ L08-1-04 nối mỗi giới hạn với thành phần sửa nó, trừ "thang g" chưa có nghĩa, và kết quả L08-1-08 chưa được nối tới nhu cầu đặc trưng học được. |
