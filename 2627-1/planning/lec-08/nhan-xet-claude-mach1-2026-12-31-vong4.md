# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 08", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `ea05aec`; 10 trang (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-09, L08-1-08, L08-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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

Tôi đọc mười trang theo thứ tự trình chiếu (01 → 07, 09, 08, 10), chỉ dựa vào ảnh và chữ trên trang, cộng với những gì Bài 06–07 đã dạy.

### 1. Ý đồ của phần này

Bài 07 dừng ở Q-learning bán gradient với hàm tuyến tính trên đặc trưng chọn trước (L08-1-02). Phần này cho thấy cách đó không đủ, theo hai hướng:
- Với Atari, quan sát là bốn khung 84 × 84, nên có tới $2^{28\,224}$ quan sát. Bảng Q quá lớn, còn hàm tuyến tính cần người chọn đặc trưng cho từng trò (L08-1-05).
- Ngay trên xe đua, đặc trưng "mức nóng" chọn trước chỉ cho được "luôn chậm" hoặc "luôn nhanh", không đạt π\* (L08-1-08).

Vì vậy cần một mạng Q tự học đặc trưng. Nhưng với mạng nơ-ron thì bộ ba bất ổn vẫn còn (L08-1-02, L08-1-04). Phần này đi từ giới hạn của Bài 07, qua định nghĩa bài toán "điều khiển từ quan sát lớn" (L08-1-06), ví dụ tính tay (xe đua) và ứng dụng thật (Atari), tới câu hỏi trung tâm: học bằng mạng thế nào cho ổn định (L08-1-10).

Kể được trọn ý đồ. Còn hai chỗ phải đoán nhẹ:
- **L08-1-02:** trang nói "vẫn đủ bộ ba bất ổn" nhưng không nói hệ quả (tham số có thể phân kỳ). Sinh viên phải nhớ Bài 07 mới thấy vì sao "ổn định" là mối lo.
- **L08-1-08:** lời giải "mức nóng không đủ" chưa có chữ "đặc trưng". Cầu nối sang "thiết kế đặc trưng" ở L08-1-10 nằm trong hình L08-1-05, chưa nằm ngay trên trang này.

### 2. Các phương pháp xuất hiện

**Q-learning bán gradient (nhắc lại, L08-1-02)**
- *Ý tưởng:* kéo dự đoán của cặp vừa đi về phía mục tiêu một bước.
- *Các bước:* tính dự đoán; tính mục tiêu bằng thưởng vừa nhận cộng γ nhân giá trị tốt nhất ở bước kế; lấy hiệu (sai số TD); dịch tham số theo gradient của dự đoán, tỉ lệ với hiệu đó.
- *Vì sao gọi là "bán":* mục tiêu được coi là hằng.
- Kể được hết. Dòng "Ký hiệu: θ thay w, O thay S" nối sang ký hiệu của bài.

**Bảng Q, hàm tuyến tính (Bài 07), mạng Q (hình L08-1-05)**
- Bảng có một hàng cho mỗi quan sát, phần lớn chưa gặp.
- Hàm tuyến tính học trọng số trên đặc trưng bị khóa (chọn trước).
- Mạng Q học cả khối đặc trưng.
- Kể được. Có một chỗ lẫn nhỏ: bảng Q trên trang Atari lại có cột "chậm, nhanh" của xe đua.

**Mạng không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$ (L08-1-07)**
- Giá trị bằng mức nóng nhân một trọng số riêng của mỗi hành động.
- Đây là "trường hợp riêng của mạng Q, trùng hàm tuyến tính Bài 07". Chiều của quan hệ tổng quát–riêng nay đọc rõ.
- Xe đua là phi ví dụ vì "chỉ có hai quan sát". Đối chiếu với định nghĩa "hầu hết $O_t$ chỉ gặp một lần" thì thấy đúng thuộc tính bị vi phạm. Lý do vẫn dùng nó nằm ngay ở tiêu đề: "đủ nhỏ để tính tay".

**Chính sách tham lam từ mạng (L08-1-09, L08-1-08)**
- Mạng cho một giá trị mỗi hành động; ô lớn nhất được viền là hành động tham lam.
- Trên xe đua, Δ > 0 thì chọn nhanh.
- Kể được.

**Q-learning trực tuyến, DQN, bộ tối ưu thích nghi, tiền xử lý (sơ đồ L08-1-04, mức xem trước)**
- Học từng chuyển gặp hai giới hạn. "Mẫu liền nhau tương quan" dẫn tới bộ nhớ phát lại (lô rút từ bộ nhớ). "Mục tiêu di động" dẫn tới mạng mục tiêu (mục tiêu: θ cũ).
- "Bước tỉ lệ thang gradient" dẫn tới bộ tối ưu với "bước riêng mỗi tọa độ". Nhãn này nay đọc được.
- "Một khung thiếu hướng bay" dẫn tới chồng bốn khung.
- **Cắt phần thưởng (L08-1-04, L08-1-03 mục tiêu 5): không rút ra được từ trang chiếu.** Sinh viên không biết cắt phần thưởng sửa giới hạn gì: sơ đồ không có hộp giới hạn nào dẫn tới nó. Bảng Tổng kết L08-6-01 lại có lý do "thưởng khác thang".

### 3. Các công thức chính

**Cập nhật bán gradient và mục tiêu $Y_t$ (L08-1-02):** kể được hết.
- (1) là sai số TD, tức khoảng cách giữa mục tiêu và dự đoán.
- α là cỡ bước; gradient chỉ hướng làm dự đoán tăng.
- (2) là mục tiêu: R là thưởng, γ chiết khấu phần tương lai, max chọn hành động tốt nhất ở quan sát kế. Mục tiêu được coi là hằng.

**Cỡ quan sát (L08-1-05):** kể được.
- $84\cdot84\cdot4$ là số điểm ảnh của bốn khung.
- $2^{28\,224}$ là số quan sát khi mỗi điểm ảnh chỉ có hai mức, tức số hàng của bảng.

**Đặc tả bài toán (hình L08-1-06):** kể được.
- Cặp $(O_t,A_t)$ đi qua phân phối $p$ cố định, chưa biết, sinh ra thưởng, quan sát kế và cờ kết thúc.
- Markov nên bỏ được lịch sử. Tập hành động hữu hạn.

**$q_*$ và lượt 1 (L08-1-07):** kể được.
- Ô viền là hành động tối ưu: nhanh ở Mát, chậm ở Nóng.
- Lượt 1 gồm bốn chuyển với γ = 1/2, α = 1/4. Ký hiệu $\tau_k$ không có chú giải, nhưng đoán được là chuyển thứ k.

**Hiệu Δ (L08-1-08):** kể được hết.
- $\Delta(o)$ là hiệu giữa giá trị của nhanh và của chậm. Với mạng không tầng ẩn, nó bằng mức nóng nhân hiệu hai trọng số. Mức nóng dương nên Δ cùng dấu ở cả hai quan sát.
- Hình có dòng thay số với θ = (5/8; −5) ("Bài 07, sau lượt 1"): Δ = −45/8 ở Mát và −45/4 ở Nóng. Hiệu của $q_*$ là +3/4 và −25/2, trái dấu.
- Nguồn của θ nay có ghi trên trang.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Ưu tiên 1. L08-1-04: đổi "thang g" thành "thang gradient" | Đã làm | Tốt. Hết ký hiệu chưa định nghĩa, khớp L08-4-01 và L08-6-01. |
| Ưu tiên 2. L08-1-08: chuyển "Δ(o) > 0: chọn nhanh" vào hình | Không làm | Hợp lý. Hình hiện sau lượt bấm, mà quy ước dấu cần có trước khi trả lời. Đề xuất cũ sai ở chỗ này. |
| Ưu tiên 2. L08-1-08: lời giải thành kết luận | Làm một phần | Có thêm "mức nóng không đủ", nhưng bỏ mất "π\* cần trái dấu" và thiếu chữ "đặc trưng". |
| Ưu tiên 2. L08-1-08: nhãn nguồn θ "Bài 07, sau lượt 1" | Đã làm | Tốt. Con số nay có nguồn; L08-2-10 tính lại từng bước. |
| Ưu tiên 2. L08-1-08: lượt hiện của hình | Có vẻ đã làm | Theo `mach.md`, lời giải và hình cùng nằm sau ⟨bấm 1⟩. Ảnh chỉ chụp trạng thái cuối nên tôi không kiểm chắc được. |
| Ưu tiên 2. L08-1-08: vòng rỗng cho $q_*$ ở Nóng, dời nhãn Δ | Đã làm | Tốt. Tách được "tia đi qua" và "giá trị đúng". |
| Ưu tiên 3. L08-1-07: "trường hợp riêng của mạng Q, trùng hàm tuyến tính Bài 07" | Đã làm | Tốt. Chiều quan hệ đã rõ; mức nóng thấy qua nhãn "quan sát o = 1/2". |
| Ưu tiên 3. L08-1-07: lý do dùng phi ví dụ | Đã làm | Rất tốt. Tiêu đề "phi ví dụ đủ nhỏ để tính tay" mang đủ ý. |
| Ưu tiên 3. L08-1-07: chú giải τ_k, bỏ chú giải "nhãn: hành động · ? · phần thưởng" | Chưa làm | Nhỏ, nhưng trang có thể đang vượt trần âm tiết (xem dưới). |
| Ưu tiên 4. L08-1-06: ví dụ dương sau định nghĩa | Làm một phần | "Ví dụ. Atari." là cụm cụt: không nói Atari thỏa thuộc tính nào. |
| Ưu tiên 5. L08-1-09: "bộ lọc trượt trên ảnh" | Đã làm | Tốt. |
| Ưu tiên 5. L08-1-09: "theo điểm kiểm định" | Chưa làm | Tùy chọn. Câu hiện tại không sai. |
| Tinh chỉnh. L08-1-03 mục tiêu 4: bỏ "phản ví dụ" | Đã làm | Hết lẫn với "phi ví dụ". "Mảnh hai trạng thái" nên thêm "của Bài 07". |
| Tinh chỉnh. L08-1-02: "Với mạng nơ-ron, vẫn đủ…" | Đã làm | Tốt. |
| Tinh chỉnh. L08-1-05: "trò chơi Atari" | Đã làm | Tốt. |
| Tinh chỉnh. "Quá nhiệt (Q)" | Chưa làm | Chấp nhận, vì sửa thì phải sửa dây chuyền ở mạch 2–5. |

Tóm lại, cả bốn chỗ hụt lớn của lần trước đã được xử lý: "thang g", nguồn của θ, chiều của "trường hợp riêng" và lý do dùng phi ví dụ. Làm tốt nhất là tiêu đề L08-1-07 và nhãn nguồn θ ở L08-1-08. Còn lại là các chỗ nhỏ:
- "Ví dụ. Atari." cụt;
- lời giải L08-1-08 thiếu chữ "đặc trưng";
- cắt phần thưởng chưa có giới hạn dẫn tới;
- vị trí hộp "một khung thiếu hướng bay" trong sơ đồ.

---

## Kiểm trình tự NT-RL-14 (mười bước) cho cả bài

Chỉ các bước nằm trong mạch 1 được tính vào điểm.

| # | Bước | Trang | Nhận xét |
|---|---|---|---|
| 1 | Bài toán | L08-1-06 | Có. Có tên, mạng $Q_\theta(o,a)$, Markov, $p$ cố định chưa biết. Trước đó L08-1-05 nêu giới hạn của Bài 07. |
| 2 | Ví dụ | L08-1-06 (Atari, một từ), L08-1-07 (xe đua, phi ví dụ tính tay) | Có, nhưng ví dụ dương còn cụt. |
| 3 | Ứng dụng có nguồn | L08-1-09 | Có, đúng chỗ (sau ví dụ, trước tính chất). |
| 4 | Tính chất | L08-1-08 (giới hạn biểu diễn); L08-2-11 đến L08-2-13 (hai nguồn bất ổn, đo bằng số sau vòng rút gọn L08-2-08 đến L08-2-10) | Khớp yêu cầu. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-3-08 | Có. |
| 6 | Listing | L08-3-09, L08-3-10 | Có, chia hàm con có tên. |
| 7 | Chạy tay hiện dần | L08-3-11 | Có. |
| 8 | Cài đặt | L08-3-13 (trường hợp riêng ở L08-3-12) | Có, không có mã. |
| 9 | Đánh giá | L08-3-14 đến L08-3-16, L08-3-06, L08-3-07, L08-3-18, L08-3-19, L08-3-17 | Có phép thử loại bỏ thành phần, mẫu cũ, mảnh hai trạng thái và giới hạn mở. |
| 10 | Cải tiến, bài tập | Mạch 4, 5 (vòng rút gọn); bài tập L08-2-15, L08-3-21, L08-4-07, L08-5-07; lời giải tổng hợp L08-5-08 | Có. |

Khung mở đầu đủ và đúng thứ tự: bìa một dòng không có luận điểm, tiên quyết, mục tiêu, nội dung, bài toán, vấn đề trung tâm. Không có chỗ lệch trình tự trong mạch 1.

## Kiểm yêu cầu của tác giả cho mạch 1

| Yêu cầu | Tình trạng |
|---|---|
| Giới hạn Bài 07: đặc trưng chọn trước không đủ | Đạt (L08-1-05; bằng chứng số ở L08-1-08). Lời giải nên gọi đúng chữ "đặc trưng". |
| Bộ ba bất ổn vẫn còn với hàm phi tuyến | Đạt (L08-1-02). Chưa nói hệ quả (phân kỳ). |
| Bài toán học $Q_\theta(o,a)$ bằng mạng | Đạt (L08-1-06). |
| Xe đua, γ = 1/2, α = 1/4, quan sát là mức nóng, mạng không tầng ẩn trùng Bài 07, chữ "trường hợp riêng" | Đạt (L08-1-07). |
| Ứng dụng có nguồn | Đạt (L08-1-09). |
| "Câu hỏi:" | Đạt (L08-1-08). |
| Khung khái niệm | Đủ năm bậc: 06 → 06/07 → 08 → 09. Ví dụ dương còn cụt. |
| Không cụm cụt | "Ví dụ. Atari." (06); "mức nóng không đủ" (08) thiếu bổ ngữ. |
| Tên giải thích ở lần đầu | Đạt. "Mảnh hai trạng thái" (03) nên gắn "của Bài 07". |
| Giả thiết đúng | Đúng. Không hứa hội tụ. "Mục tiêu: θ cũ" không nói mục tiêu cố định mãi. Câu 43 trò khớp L08-3-15. |
| Ranh giới Bài 06–07, Bài 09 | Đúng. |

---

## Góp ý theo trang, xếp theo ưu tiên

Cả bài đã ở trần 72 trang. Mọi đề xuất dưới đây giữ nguyên 10 trang, chỉ đổi chữ hoặc nhãn hình.

### Ưu tiên 1: L08-1-04, cho cắt phần thưởng một giới hạn và dời hộp "một khung thiếu hướng bay"

Hiện tại hộp "một khung thiếu hướng bay" treo dưới mũi tên đi từ bộ tối ưu sang tiền xử lý. Sinh viên dễ đọc thành giới hạn của bộ tối ưu, còn "cắt phần thưởng" thì không có giới hạn nào dẫn tới.

Đề xuất, khớp sơ đồ Tổng kết L08-6-01:
- Gộp thành một hộp nét đứt: **"từ DQN: một khung thiếu hướng bay; thưởng khác thang giữa các trò"**.
- Kẻ đường nét đứt từ đáy khối DQN, đi dưới khối bộ tối ưu, sang khối tiền xử lý.

Trang "Nội dung" có trần 80 nên còn chỗ. Sau khi sửa, mỗi thành phần trong sơ đồ có một giới hạn sinh ra nó.

Nhân tiện sửa chỗ ngắt dòng "Q-/learning" ở mục 2 của danh sách bằng gạch nối không ngắt, để tên không bị tách đôi.

### Ưu tiên 2: L08-1-06, ví dụ dương đủ câu

Thay "Ví dụ. Atari." bằng **"Ví dụ. Atari: hầu hết khung ảnh chỉ gặp một lần."**
- Câu này chỉ ra đúng thuộc tính của định nghĩa mà Atari thỏa. Sinh viên đối chiếu được với phi ví dụ ở L08-1-07 ("chỉ có hai quan sát").
- Ước tính trang tăng từ khoảng 30 lên khoảng 37 âm tiết, vẫn dưới trần 40.

### Ưu tiên 3: L08-1-08, lời giải gọi đúng tên giới hạn

Đổi thành **"Lời giải: B. Hiệu cùng dấu; đặc trưng mức nóng không đủ cho π\*."**
- Chữ "đặc trưng" nối thẳng sang "thiết kế đặc trưng" ở L08-1-10 và sang hộp "đặc trưng chọn trước" có khóa ở L08-1-05.
- "cho π\*" làm rõ "không đủ" là không đủ để làm gì.
- Trang hiện khoảng 37 âm tiết. Thêm khoảng 3 thì sát trần. Nếu cần bù, rút "cả bốn chính sách tất định" thành "mọi chính sách tất định".

### Ưu tiên 4: L08-1-07, gọn chữ và chú giải τ

- Đếm thô thì trang khoảng 41–47 âm tiết, tùy cách tính chữ trong ô tiêu đề bảng (`q_*`, viền: tối ưu, chậm (ch), nhanh (nh), Mát, Nóng) và chú giải "nhãn: hành động · ? · phần thưởng" (dài hơn 5 âm tiết). Nên kiểm bằng `deck_lint.py`.
- Nếu vượt trần, bỏ chú giải "nhãn: hành động · ? · phần thưởng", vì nhãn cạnh "chậm · ? · +1" tự đọc được. Giữ "?: xác suất bị che".
- Dưới chuỗi chuyển thêm nhãn "τ_k: chuyển thứ k" (≤ 5 âm tiết, không tính). Mạch 2–5 dùng $\tau_0,\dots,\tau_3$ liên tục.

### Ưu tiên 5: L08-1-05, nhất quán ví dụ trong hình

- Bảng Q trong hình ba cột đang có cột "chậm, nhanh" trên một trang nói về Atari. Đổi thành "$a_1$, $a_2$", khớp đầu ra $Q_\theta(O_t,a_1)$, $Q_\theta(O_t,a_2)$ ở L08-1-09.
- Đầu ra của cột "Hàm tuyến tính" ghi $Q(o,a)$, của cột "Mạng Q" ghi $Q_\theta(o,a)$. Nên ghi $Q_\theta(o,a)$ cho cả hai, vì hàm tuyến tính cũng có tham số học (hộp "trọng số học"). Như vậy chỉ còn một khác biệt giữa hai cột: khối đặc trưng có khóa hay không.

### Tinh chỉnh

- **L08-1-02:** đổi "(deadly triad)" thành vế hệ quả: "…xấp xỉ hàm, bootstrap, học khác chính sách, nên tham số có thể phân kỳ." Tên tiếng Anh đã có ở Bài 07, nên không cần lặp. Sinh viên thấy ngay vì sao câu hỏi trung tâm hỏi về ổn định.
- **L08-1-03, mục tiêu 4:** "Kiểm phân kỳ trên mảnh hai trạng thái của Bài 07 khi có mạng mục tiêu." Chữ "của Bài 07" nói rõ đối tượng; "khi có" bỏ được cách đọc "mảnh có mạng mục tiêu".
- **L08-1-09:** nếu còn chỗ, "Cùng một cấu hình, theo điểm kiểm định, DQN hơn…", để khớp giả thiết về số liệu của Mnih và cộng sự (2015).

---

## Điểm trừ

1. **L08-1-04 (và mục tiêu 5 ở L08-1-03), Hiểu trực quan thuật toán và Từ lý thuyết đến thuật toán:** cắt phần thưởng xuất hiện mà không có giới hạn nào dẫn tới, nên không kể được nó sửa gì. Sửa theo ưu tiên 1.
2. **L08-1-04, Trực quan hóa:** hộp "một khung thiếu hướng bay" treo dưới mũi tên đi từ bộ tối ưu, đọc thành giới hạn của bộ tối ưu, lệch với L08-6-01. Sửa theo ưu tiên 1.
3. **L08-1-06, Hiểu trực quan thuật toán (đặc tả bài toán, khung khái niệm):** "Ví dụ. Atari." là cụm cụt, không nêu thuộc tính được thỏa. Sửa theo ưu tiên 2.
4. **L08-1-08, Mạch dẫn dắt (nhẹ):** lời giải "mức nóng không đủ" thiếu chữ "đặc trưng" và bổ ngữ, nên cầu nối sang L08-1-10 phải mượn hình L08-1-05. Sửa theo ưu tiên 3. Không đủ để hạ dưới mốc 9.
5. **L08-1-07, mật độ (ghi để kiểm):** có thể vượt trần 40 âm tiết; $\tau_k$ chưa chú giải. Sửa theo ưu tiên 4.
6. **L08-1-05, Trực quan hóa (nhẹ):** cột "chậm, nhanh" của xe đua trong hình về Atari; ký hiệu đầu ra không nhất quán. Sửa theo ưu tiên 5.

## Câu hỏi cho tác giả

1. Khung khái niệm của tác giả là "định nghĩa → ví dụ → phi ví dụ → **tính chất → liên hệ thực tế**". NT-RL-14 lại đòi "ví dụ → **ứng dụng → tính chất**". Deck theo NT-RL-14 (L08-1-09 đứng trước L08-1-08), nên tôi không trừ điểm. Xin tác giả xác nhận NT-RL-14 được ưu tiên khi hai thứ tự này xung đột.
2. Ô xám "1 . k" ở góc phải dưới mỗi trang là số trang của reveal.js. Nếu đó là phần tử điều hướng của khuôn trang, không phải "huy hiệu số", thì tôi không trừ điểm. Câu này đã hỏi hai lần mà chưa có trả lời.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: kể lại được vấn đề, lý do cần mạng và cần học ổn định, cùng đường đi từ L08-1-02 tới L08-1-10 chỉ từ mặt trang; góp ý còn lại (hệ quả phân kỳ, chữ "đặc trưng") là tinh chỉnh. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả bài toán và mạng không tầng ẩn đã kể được trọn, nhưng cắt phần thưởng ở L08-1-04 không rút ra được và "Ví dụ. Atari." ở L08-1-06 còn cụt. |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự đúng NT-RL-14, mỗi trang đẩy câu hỏi một bước, chỗ chuyển L08-1-08 → L08-1-10 nay có lý do ("mức nóng không đủ"); chỉ còn tinh chỉnh chữ "đặc trưng". |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi cấu trúc và so sánh đã có hình, hình L08-1-08 sạch và có số; còn hộp giới hạn đặt lệch trong sơ đồ L08-1-04 và cột "chậm, nhanh" lạc ví dụ ở L08-1-05. |
| Liên kết ví dụ–toán | 9 | Mốc 9: Δ, $o\,\theta_a$ và hiệu $q_*$ có dòng thay số trên hình, θ có nguồn "Bài 07, sau lượt 1"; chỉ còn chú giải $\tau_k$ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cỡ bảng có dòng tính kèm hình ba cột; giới hạn biểu diễn có dòng chứng minh $\Delta(o)=o(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$ kèm hình tia và $q_*$. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: sơ đồ L08-1-04 nối mỗi giới hạn với thành phần sửa nó, trừ cắt phần thưởng chưa gắn với giới hạn nào. |
