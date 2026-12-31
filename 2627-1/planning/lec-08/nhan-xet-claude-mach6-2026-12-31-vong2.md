# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43` cộng thay đổi chưa commit; 7 trang (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/6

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Nhận xét bản sửa mạch 6 "Tổng kết", Bài 08 (Mạng Q sâu, DQN)

*Tôi đã đọc 7 ảnh trang theo thứ tự và dùng `mach.md` để đọc đúng ký hiệu. Tôi dùng `cac-mach-khac.md` để biết mạch 1–5 đã dạy những gì, và đối chiếu từng đề xuất trong `nhan-xet-truoc.md`.*

**Ảnh và chữ thay thế ở L08-6-01 không khớp nhau.** Theo `mach.md`, chữ thay thế của hình ghi "bước tỉ lệ thang gradient" và "một khung thiếu hướng bay". Nhưng hình đang vẽ ở L08-6-01 lại ghi "**bước tỉ lệ gradient**" và "**một khung thiếu vận tốc**". Như vậy chữ thay thế đã được sửa, còn hình vẽ thì chưa. Tôi chấm theo ảnh.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài này hỏi: khi quan sát quá lớn để thiết kế đặc trưng bằng tay, học giá trị hành động bằng mạng nơ-ron thế nào cho ổn định (L08-6-03). Phần tổng kết đi qua các bước sau:
- chuỗi bốn phương pháp, mỗi phương pháp có một giới hạn dẫn sang phương pháp sau (L08-6-01);
- chuỗi trường hợp riêng từ DQN xuống bảng Q, cùng hai kết quả có giả thiết (L08-6-02);
- câu trả lời có điều kiện (L08-6-03);
- câu hỏi tự kiểm tra, bài tập, tài liệu và một giới hạn còn mở (L08-6-04 đến L08-6-06).

Tôi kể được mạch đi từ đâu tới đâu. Còn một chỗ vướng: sơ đồ L08-6-01 đặt ô "một khung thiếu vận tốc" dưới mũi tên **Bộ tối ưu → Tiền xử lý**, như thể đó là giới hạn của bộ tối ưu. Bảng ngay bên dưới lại ghi giới hạn này ở hàng **DQN**, với chữ "thiếu hướng bay". Vì sao bộ tối ưu dẫn sang tiền xử lý thì không rút ra được từ trang chiếu (L08-6-01).

### 2. Các phương pháp

**Q-learning trực tuyến**
- *Ý tưởng:* học ngay từ chuyển vừa thu; mục tiêu tính bằng chính θ đang học.
- *Các bước:* nhận một chuyển, tính mục tiêu theo θ, rồi sửa θ. Còn θ được sửa thế nào (một bước gradient trên sai số TD, không lấy gradient qua mục tiêu) thì không rút ra được từ trang chiếu (L08-6-01). Cột "Cập nhật" chỉ nói mục tiêu tính bằng tham số nào.
- *Giới hạn:* "mục tiêu di động; mẫu liền nhau". Ghép với hai ô "mục tiêu theo θ" và "chuyển vừa thu", tôi tự suy ra được nguyên nhân. Bản trước không làm được việc này.

**DQN**
- *Ý tưởng:* thay chuyển vừa thu bằng một lô rút đều; tính mục tiêu bằng **bản sao** θ⁻ thay cho θ.
- *Các bước:* lưu chuyển vào bộ nhớ, rút đều một lô, tính mục tiêu bằng θ⁻, sửa θ. Chữ "bộ nhớ" chỉ hiện ở hình L08-6-02 ("bộ nhớ một ô"); tên "bộ nhớ phát lại" không có trong cả mạch. Chữ "bản sao" cho biết θ⁻ chép từ θ. Nhưng chép lại sau mỗi C bước thì phải ghép "mọi C" (L08-6-02) với "trong chu kỳ" (L08-6-03). Không rút ra được trực tiếp từ trang chiếu (L08-6-01).
- *Vì sao giải được:* rút đều giảm tương quan; mạng mục tiêu giữ mục tiêu cố định trong chu kỳ (L08-6-03). Hai cơ chế này khớp với hai giới hạn của hàng Q-learning trực tuyến. Tôi nối được, dù phải tự nối.
- *Khác trước ở đâu:* hình bậc thang ở L08-6-02 cho biết Q-learning trực tuyến là trường hợp riêng của DQN khi "bộ nhớ một ô, F = C = 1". Ký hiệu **F** nghĩa là gì thì không rút ra được từ trang chiếu (L08-6-02). Ngay ở mạch 3, F cũng chỉ xuất hiện trong listing ("t mod F = 0"), chưa từng được gọi tên bằng lời.
- *Giới hạn:* "bước SGD tỉ lệ thang gradient; một khung thiếu hướng bay". Đọc được.

**RMSProp, Adam**
- *Ý tưởng:* mỗi tọa độ có bước riêng ("bước theo tọa độ").
- *Cách làm:* chia bước của từng tọa độ cho căn trung bình trượt của bình phương gradient. Không rút ra được từ trang chiếu (L08-6-01).
- *Vì sao cần:* để chữa giới hạn "bước SGD tỉ lệ thang gradient" của DQN.
- *Giới hạn:* "bộ ba còn nguyên". Rõ, và có câu 1 ở L08-6-04 kiểm lại ý này.

**Tiền xử lý (chồng khung, cắt thưởng)**
- *Ý tưởng:* đưa khung chồng vào mạng để có hướng bay; cắt phần thưởng.
- *Vì sao cắt thưởng:* hàng DQN không có giới hạn nào dẫn tới việc này (điểm các trò chênh nhiều bậc, mẫu thưởng lớn lấn át cả lô). Không rút ra được từ trang chiếu (L08-6-01).
- *Giới hạn:* "chưa Markov; đổi tập chính sách tối ưu". Rõ.

**Chuỗi trường hợp riêng (L08-6-02)**
- Đọc được ba bậc và điều kiện của từng bậc.
- Mũi tên chéo chỉ ghi "trường hợp riêng", nên phải tự đoán chiều: bậc dưới là trường hợp riêng của bậc trên.
- Tên các khối lẫn hai tầng: hai khối trên là thuật toán (DQN, Q-learning trực tuyến), hai khối dưới là lớp hàm ("hàm tuyến tính", "bảng Q").

**Kết quả về mẫu cũ (L08-6-02, hàng 1)**
- Giả thiết đọc được.
- Lý do "hành động của mẫu là đối số": đối số của cái gì, và vì sao điều đó làm mục tiêu không phụ thuộc hành vi, thì không rút ra được từ trang chiếu (L08-6-02).

**Kết quả về mạng mục tiêu (L08-6-02, hàng 2)**
- Đọc được "chỉ làm chậm phản hồi giữa trọng số và mục tiêu". Đây là trực giác tốt.
- "Hệ số chu kỳ" nhân vào cái gì thì không rút ra được từ trang chiếu (L08-6-02).
- Vì sao ngưỡng là γ > ½ (mục tiêu 2γw vượt w) cũng không rút ra được (L08-6-02).

**Độ chệch dương (L08-6-06)**
- Đọc được: phép cực đại làm mục tiêu chệch lên.
- Vì sao chệch lên (cực đại trên các ước lượng có nhiễu thường lớn hơn cực đại của giá trị thật) thì không rút ra được từ trang chiếu (L08-6-06).
- Chỗ đặt cũng lạ: ý này nằm sau bài tập về nhà, trên trang tài liệu tham khảo, trong khi bảng giới hạn ở L08-6-01 lại không có nó.

### 3. Công thức và ký hiệu

Mạch không có công thức hiển thị nào. Theo TB32 thì chấp nhận được; tôi chấm theo việc từng ký hiệu có nghĩa trên trang hay không.

| Ký hiệu | Trang | Có nghĩa trên trang? |
|---|---|---|
| θ | 6-01 | Có: tham số đang học, dùng để tính mục tiêu. |
| θ⁻ | 6-01, 6-02 | Có: "bản sao". Bản trước chưa có. |
| C | 6-02 | Gần đủ: "mọi C" và "trong chu kỳ" gợi ra chu kỳ đồng bộ. |
| **F** | 6-02 | **Không**: không rút ra được từ trang chiếu. |
| x(o) = e_o | 6-02 | Có: "đặc trưng chỉ thị". |
| γ, α | 6-02 | Có (đã học). Riêng ngưỡng ½ thì không có lý do. |
| "hệ số chu kỳ" | 6-02 | **Không**: không nói nhân vào gì. |
| p | 6-04 | Có: "động lực p". |

**Những chỗ cần sửa trước hết:**
- hình L08-6-01 (nhãn sai và lệch với bảng);
- L08-6-02 (F, "hệ số chu kỳ", lý do của hàng 1, chiều của mũi tên "trường hợp riêng");
- L08-6-06 (độ chệch dương không có lý do và nằm sai chỗ).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| 6-00: sửa cụm cụt thứ tư | **Đã làm** | Thành "bộ tối ưu và chồng khung không gỡ bộ ba bất ổn". Tốt. |
| 6-01 #1: giới hạn của RMSProp, Adam đặt nhầm; vẽ hai nhánh từ DQN | **Một nửa** | Bảng đã đúng: hàng DQN mang cả hai giới hạn, hàng RMSProp ghi "bộ ba còn nguyên". Hình vẫn là chuỗi thẳng, ô "một khung…" vẫn nằm dưới mũi tên Bộ tối ưu → Tiền xử lý. Hai nhãn hình còn lệch với bảng: "bước tỉ lệ gradient" mất chữ "thang" nên vô nghĩa, vì bước gradient nào cũng tỉ lệ với gradient; "thiếu vận tốc" khác "thiếu hướng bay". |
| 6-01 #2: ô "Bảo đảm" của DQN | **Đã làm** | Cả bốn hàng ghi "không"; đúng giả thiết "không bảo đảm hội tụ tổng quát". Còn một điểm nhỏ: cả cột giống nhau nên ít thông tin (xem đề xuất). |
| 6-01 #3: cột "Cập nhật" | **Một nửa** | Thêm "bản sao" cho θ⁻, tốt. Vẫn chưa nói θ được sửa bằng bước gradient trên sai số TD. |
| 6-01 #4: "đổi bài toán" cụt | **Đã làm** | Thành "đổi tập chính sách tối ưu". |
| 6-01 #5: giới hạn mở (cực đại chệch lên) lên sơ đồ | **Chưa làm** | |
| 6-01 #6: nhãn vai trò; khối DQN chia hai ô con | **Chưa làm** | Tên "bộ nhớ phát lại" vẫn vắng trong cả mạch. |
| 6-02 #1: thay dòng "Trường hợp riêng:" bằng hình bậc thang | **Đã làm, chưa đủ** | Hình tốt, trả đúng lời hứa của trang tiêu đề. Còn thiếu "lô một mẫu" (tác giả yêu cầu nêu rõ), F không có nghĩa, chiều của mũi tên chéo phải đoán, tên khối lẫn hai tầng. |
| 6-02 #2: viết lại lý do hàng 1 | **Rất ít** | Chỉ thêm "của mẫu"; vẫn quá nén. |
| 6-02 #3: hàng 2 (w₀, "mọi C", hình nhỏ, lý do) | **Phần lớn** | Có "trọng số đầu khác 0", "mọi C" và trực giác "chỉ làm chậm phản hồi". Không có hình nhỏ; "hệ số chu kỳ" vẫn không nói nhân vào gì. |
| 6-02 #4: "trên mẫu cũ" | **Đã làm** | |
| 6-03 #1: "gần Markov" | **Đã làm** | Thành "chưa bảo đảm Markov". |
| 6-03 #2: điều kiện dùng mẫu cũ | **Đã làm** | |
| 6-03 #3: điều kiện thực nghiệm, lý do không bảo đảm hội tụ | **Một nửa** | Có "trên năm trò", thiếu "Atari"; chưa nêu lý do (bộ ba bất ổn còn đủ). |
| 6-03 #4: nhãn "Kết luận:" | **Đã làm** | |
| 6-04: thay câu 1 | **Đã làm** | Đúng câu đã đề xuất. Hai câu gợi ý thêm (cực đại hay hành động kế; cắt thưởng) chưa dùng. |
| 6-06 #1: chuyển độ chệch dương, kèm lý do | **Chưa làm** | Kể cả phương án tối thiểu (thêm mệnh đề lý do) cũng chưa làm. |
| 6-06 #2: giải thích tên | **Một nửa** | Có "Sổ tay mã (notebook)"; ba tên môi trường vẫn chưa được giải thích. |
| Mạch 1: α = ¼ ở ví dụ chung | **Đã làm** (ngoài mạch 6) | L08-1-07 có α = ¼. |
| Mạch 3: độ chệch ở bước đánh giá | **Đã làm** (ngoài mạch 6) | L08-3-17 có "phép cực đại có thể làm mục tiêu chệch lên". Nhận xét trước nói L08-6-06 là lần đầu xuất hiện; điều đó không còn đúng. |

**Tóm lại:** bảng phương pháp, trang kết luận và trang tiêu đề đã được sửa đúng ý. Hình bậc thang là bổ sung tốt nhất. Phần còn yếu nằm ở hình vẽ L08-6-01, chưa sửa theo bảng, và độ chệch dương vẫn ở chỗ cũ.

---

## Nhận xét từng trang

### L08-6-00: trang tiêu đề mạch
Đạt: 5 cụm, mỗi cụm là kiến thức thu được sau mạch, không có cụm cụt. Cụm "chuỗi trường hợp riêng từ bảng Q đến DQN" giờ đã có trang tương ứng (hình ở L08-6-02).

### L08-6-01: Tổng kết: bốn phương pháp
Mặt tốt:
- sơ đồ neo đi đúng chuỗi bài toán → cách làm thô → thuật toán chính → cải tiến;
- bảng đủ năm cột;
- cột "Giới hạn" của từng hàng giờ đúng;
- không dùng số của ví dụ.

Điểm trừ:
1. **Mạch dẫn dắt, Bảng phương pháp và giới hạn: hình lệch bảng.** Ô nét đứt "một khung thiếu vận tốc" nằm dưới mũi tên Bộ tối ưu → Tiền xử lý, trong khi bảng gán giới hạn này cho DQN. Nhãn "bước tỉ lệ gradient" thiếu chữ "thang" nên không còn là một giới hạn.
   *Sửa, vẫn giữ chuỗi thẳng:* hai ô nét đứt cùng treo từ đáy khối DQN bằng một đường nét đứt rẽ đôi. Ô "bước tỉ lệ thang gradient" có mũi tên lên khối Bộ tối ưu. Ô "khung đơn thiếu hướng bay" có mũi tên đi vòng dưới khối Bộ tối ưu rồi lên khối Tiền xử lý. Cả hai nhãn ≤ 5 âm tiết. Sửa luôn sơ đồ L08-1-04 cho khớp.
2. **Bảng phương pháp và giới hạn: chưa có quy tắc cập nhật.** Cột "Cập nhật" chỉ nói mục tiêu tính theo tham số nào.
   *Sửa:* "sai số TD, mục tiêu theo θ" và "sai số TD, mục tiêu theo bản sao θ⁻"; ở hàng RMSProp, Adam ghi "chia bước từng tọa độ" thay cho "bước theo tọa độ" (nói rõ cách làm).
3. **Bảng phương pháp và giới hạn: thiếu giới hạn mở.** Giới hạn mở ra ngoài bài (cực đại chệch lên) không có trên sơ đồ lẫn bảng.
   *Sửa:* thêm ô nét đứt "cực đại chệch lên" ở mép phải sơ đồ, mũi tên ra ngoài ghi "giới hạn mở". Không nêu tên bài sau.
4. **Mạch dẫn dắt: các khối không ghi vai trò; tên hai cơ chế của DQN vắng.**
   *Sửa:* ghi nhãn nhỏ phía trên các khối ("bài toán", "cách làm thô", "thuật toán chính", "cải tiến"). Chia khối DQN thành hai ô con "bộ nhớ phát lại" và "mạng mục tiêu"; tách ô "hai nguồn bất ổn" thành "mẫu liền nhau" (chỉ vào bộ nhớ) và "mục tiêu di động" (chỉ vào mạng mục tiêu), như L08-1-04. Nhãn hình không tốn âm tiết.
5. *Nhỏ:* cột "Bảo đảm" có bốn ô "không" giống nhau. Có thể ghi "không thêm" ở hai hàng cải tiến để thấy cải tiến không đổi bảo đảm.

**Mật độ:** đếm tay, bảng khoảng 82–84 âm tiết, sát hoặc hơi vượt trần 80. Đề xuất 2 thêm khoảng 5 âm tiết. Để bù: bỏ "SGD" trong "bước SGD tỉ lệ thang gradient" (−1) và bỏ "tập" trong "đổi tập chính sách tối ưu" (−1). Sau đó cần chạy `deck_lint.py` để kiểm lại.

### L08-6-02: Tổng kết: kết quả chính
Mặt tốt:
- hình bậc thang dùng đúng chữ "trường hợp riêng", đi đủ ba bậc và có điều kiện trên từng mũi tên;
- hàng 2 có "mọi C" và một trực giác thật ("chỉ làm chậm phản hồi").

Điểm trừ:
1. **Liên kết ví dụ–toán: điều kiện chưa đủ, F không có nghĩa.** Tác giả yêu cầu ghi "bộ nhớ dung lượng 1, lô một mẫu, C = 1", nhưng nhãn chỉ có "bộ nhớ một ô, F = C = 1". F chưa từng được gọi tên bằng lời.
   *Sửa:* tách thành hai nhãn trên cùng một mũi tên, mỗi nhãn là một điều kiện: "bộ nhớ một ô, lô một mẫu" và "học, đồng bộ mỗi bước". Đổi ký hiệu thành chữ là đúng hướng của luật.
2. **Văn phong: chiều của mũi tên chéo và tên khối.**
   *Sửa:* nhãn mũi tên chéo ghi "bậc dưới: trường hợp riêng". Đổi tên hai khối dưới thành "Q-learning bán gradient tuyến tính (Bài 07)" và "Q-learning bảng" để bốn khối cùng là thuật toán.
3. **Cân bằng trực giác–chứng minh: lý do hàng 1 quá nén.**
   *Sửa:* "mục tiêu chỉ tùy phần tiếp nối, không tùy hành động kế". Câu này cùng độ dài với câu hiện tại và khớp ý tưởng chứng minh L08-3-07.
4. **Liên kết ví dụ–toán: "hệ số chu kỳ" không nói nhân vào gì.**
   *Sửa:* "…: mỗi chu kỳ, trọng số nhân một hệ số lớn hơn 1" (thêm khoảng 2 âm tiết). Nếu còn chỗ, thêm vào ô Giả thiết "mục tiêu 2γw vượt w" để giải thích ngưỡng ½.

**Mật độ:** bảng khoảng 82 âm tiết, sát trần. Nhãn hình ≤ 5 âm tiết không tính. Các sửa ở mục 3 và 4 làm số đếm thay đổi khoảng ±2.

### L08-6-03: Tổng kết: vấn đề trung tâm
Mặt tốt:
- có "Kết luận:";
- câu hỏi khớp nguyên văn L08-1-10;
- "chưa bảo đảm Markov" đúng;
- có điều kiện dùng mẫu cũ;
- mạng mục tiêu được nói đúng là chỉ giữ mục tiêu trong chu kỳ;
- có "không bảo đảm hội tụ".

Điểm trừ (Trả lời câu hỏi trung tâm):
1. **Thiếu lý do của "không bảo đảm hội tụ".** Bộ ba bất ổn còn đủ, và mạng mục tiêu không ngăn phân kỳ. Đây chính là phần trả lời cho chữ "ổn định" trong câu hỏi.
   *Sửa câu 4:* "Phép thử loại bỏ trên năm trò Atari ủng hộ hai cơ chế; bộ ba còn đủ, không bảo đảm hội tụ."
2. **Câu 1 chỉ đúng cho ảnh,** trong khi câu hỏi nói chung về quan sát lớn.
   *Sửa:* "Mạng học đặc trưng từ chồng khung, chưa bảo đảm Markov."

Sau sửa, trang khoảng 78 âm tiết, dưới trần 80.

### L08-6-04: Tổng kết: câu hỏi tự kiểm tra
Mặt tốt: cả bốn câu đều kiểm một giả thiết; câu 2 là câu vận dụng thật (động lực đổi).

Điểm trừ (Câu hỏi tự kiểm tra):
1. **Ba câu gần như nhắc lại.** Đáp án của câu 1 có nguyên văn ở L08-4-05 ("cả ba bộ tối ưu làm w tăng"). Đáp án của câu 3 có ở L08-5-01. Câu 4 trùng L08-3-19 và câu (e) của bài tập tổng hợp L08-5-07.
2. **Chưa câu nào kiểm phân biệt "bước kế lấy cực đại"** (lý do của kết quả 1) hay việc cắt thưởng.

*Sửa, vẫn giữ 4 mục:* giữ câu 1 và câu 2; thay câu 3 và câu 4 bằng:
- "Nếu mục tiêu dùng hành động kế đã ghi trong mẫu thay cho phép cực đại, mẫu cũ còn cho đúng kỳ vọng của mục tiêu không?"
- "Một trò có thưởng +1 và +100. Sau khi cắt, chính sách tối ưu có thể đổi không?"

### L08-6-05: Bài tập về nhà
Đạt.

### L08-6-06: Tài liệu tham khảo
1. **Mạch dẫn dắt.** Tên mới "độ chệch dương" nằm sau bài tập về nhà, không kèm lý do. Ý này đã có ở L08-3-17, nên đây không còn là lần đầu xuất hiện. Tuy vậy, chỗ đúng của một giới hạn mở trong Tổng kết là sơ đồ và bảng (L08-6-01).
   *Sửa:* thêm ô nét đứt như đề xuất 3 ở L08-6-01. Ở đây giữ một "Lưu ý:" có lý do: "Cực đại trên các ước lượng có nhiễu thường lớn hơn cực đại của giá trị thật, nên mục tiêu DQN chệch lên; giới hạn này còn mở."
2. *Nhỏ:* ghi "ba môi trường mô phỏng CartPole, Lunar Lander, Flappy Bird" để giải thích tên ở lần dùng đầu.

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Yêu cầu | Trang | Kết quả |
|---|---|---|---|
| 1 | Bài toán, có giới hạn của Bài 07 | 1-02 (bộ ba bất ổn vẫn còn), 1-05 (bảng, đặc trưng chọn tay không đủ), 1-06 (định nghĩa) | Đạt |
| 2 | Ví dụ chung: xe đua, γ = ½, α = ¼, mạng không tầng ẩn | 1-07 | Đạt (đã thêm α) |
| 3 | Ứng dụng có nguồn | 1-09 (Mnih và cộng sự 2015) | Đạt, đúng chỗ sau ví dụ |
| 4 | Tính chất | 1-08 (chính sách đạt được); 2-01 → 2-07; sau cách làm thô: 2-11 → 2-13 (hai nguồn bất ổn đo bằng số); 3-01 → 3-04 | Đạt |
| 5 | Ý tưởng kèm một cập nhật tính tay | 2-08, 3-08 | Đạt |
| 6 | Listing có hàm con | 2-09; 3-09, 3-10 | Đạt |
| 7 | Chạy tay hiện dần ngay sau listing | 2-10; 3-11 | Đạt |
| 8 | Cài đặt, không mã | 3-13 (+ 3-14) | Lệch nhỏ: 3-12 (trường hợp riêng) vẫn chen giữa chạy tay và cài đặt |
| 9 | Đánh giá | tính đúng 3-06/3-07; chi phí 3-15; loại bỏ 3-16; bộ ba bất ổn và chệch lên 3-17; mảnh hai trạng thái 3-18/3-19 | Đạt (đã thêm độ chệch) |
| 10 | Cải tiến, vòng rút gọn | mạch 4: 4-01 → 4-05; mạch 5: 5-01 → 5-05 | Mạch 4 đạt. Ở 5-01, giới hạn vẫn chỉ nêu bằng hình, không có con số; 5-01 còn dẫn "Mệnh đề 08.9", số mà mặt trang 3-06 không ghi |
| + | Câu hỏi mỗi mạch; bài tập; bài tập tổng hợp có lời giải | 1-08, 2-14/15, 3-20/21, 4-06/07, 5-06/07/08 | Đạt |
| Tổng kết | Sơ đồ neo, bảng, kết luận, tự kiểm tra (TB32) | 6-01 → 6-04 | Đủ thành phần; còn hai lệch bên dưới |

Các lệch ngoài mạch 6 (3-12, 5-01) chỉ ghi nhận, không tính điểm. Hai lệch **tính vào "Mạch dẫn dắt"** của phần này:
- hình L08-6-01 vẫn nối giới hạn "một khung…" vào bộ tối ưu, trái với bảng ngay dưới;
- giới hạn mở (độ chệch dương) nằm sau bài tập về nhà thay vì ở sơ đồ hay bảng.

**Ranh giới và giả thiết:**
- Không định nghĩa lại nội dung của Bài 06–07; không nêu DQN kép, dueling hay phát lại ưu tiên.
- "Không bảo đảm hội tụ" có ở 6-01 (cột Bảo đảm) và 6-03.
- Bộ nhớ chỉ "giảm tương quan", không bị nói là tạo dữ liệu độc lập.
- Mạng mục tiêu được nói đúng là chỉ cố định mục tiêu trong chu kỳ.
- Mạch không dùng số liệu Atari. Kết luận về phép thử loại bỏ nên ghi rõ "năm trò Atari".

---

## Đề xuất trình bày lại (giữ 7 trang; cả bài đang ở trần 72 trang)

1. **L08-6-01**
   - Sửa hình như các điểm trừ 1, 3, 4: hai ô giới hạn treo từ DQN, nhãn vai trò trên các khối, DQN chia hai ô con, thêm ô "cực đại chệch lên" ở mép phải.
   - Sửa ô bảng như điểm trừ 2, bù âm tiết như đã nêu. Bảng đề xuất:

   | Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
   |---|---|---|---|---|
   | Q-learning trực tuyến | sai số TD, mục tiêu theo θ | chuyển vừa thu | không | mục tiêu di động; mẫu liền nhau |
   | DQN | sai số TD, mục tiêu theo bản sao θ⁻ | lô rút đều | không | bước tỉ lệ thang gradient; một khung thiếu hướng bay |
   | RMSProp, Adam | chia bước từng tọa độ | như DQN | không thêm | bộ ba còn nguyên |
   | tiền xử lý | như DQN | khung chồng, thưởng cắt | không thêm | chưa Markov; đổi chính sách tối ưu |

2. **L08-6-02**
   - Hình: ghi điều kiện bằng chữ ("bộ nhớ một ô, lô một mẫu" và "học, đồng bộ mỗi bước"); mũi tên chéo ghi "bậc dưới: trường hợp riêng"; đổi tên khối như điểm trừ 2.
   - Bảng: lý do hàng 1 là "mục tiêu chỉ tùy phần tiếp nối, không tùy hành động kế"; lý do hàng 2 thêm "mỗi chu kỳ, trọng số nhân một hệ số lớn hơn 1".
3. **L08-6-03:** viết lại câu 1 và câu 4 như đã nêu.
4. **L08-6-04:** thay câu 3 và câu 4 bằng câu về hành động kế và câu về cắt thưởng.
5. **L08-6-06:** "Lưu ý:" có mệnh đề lý do; ghi "ba môi trường mô phỏng".

---

## Câu hỏi cho tác giả

1. TB32 ghi sơ đồ neo là "chuỗi". Đề xuất cho L08-6-01 giữ năm khối thẳng hàng, chỉ treo hai ô giới hạn từ DQN, nên tôi coi là đúng luật. Nếu tác giả muốn mỗi ô nét đứt chỉ được nằm dưới mũi tên giữa hai khối liền kề, thì lệch giữa hình và bảng không sửa được trên hình. Khi đó phần trừ điểm cho hình không tính, chỉ còn sửa nhãn ("thang", "hướng bay").
2. Ở L08-6-02, tách nhãn điều kiện thành hai nhãn ngắn, mỗi nhãn ≤ 5 âm tiết, trên cùng một mũi tên: tác giả có coi đây là hai nhãn hợp lệ không? Nếu `deck_lint.py` tính gộp thành một nhãn, cần bù khoảng 8 âm tiết trong bảng của trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích và chuỗi phương pháp từ L08-6-01 và L08-6-03, nhưng hình L08-6-01 vẫn nối nhầm giới hạn vào bộ tối ưu, và F, cách sửa θ, lý do cắt thưởng phải lấy từ ngoài trang. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: có "Kết luận:", câu nào cũng định tính và có điều kiện (Markov, động lực cố định, trong chu kỳ), nhưng thiếu lý do của "không bảo đảm hội tụ" và "năm trò" chưa ghi Atari (L08-6-03). |
| Mạch dẫn dắt | 8 | Mốc 8: các trang đẩy câu hỏi đi tiếp đúng thứ tự TB32, nhưng hình L08-6-01 lệch bảng (nối Bộ tối ưu → Tiền xử lý, nhãn "thiếu vận tốc", "bước tỉ lệ gradient") và độ chệch dương vẫn nằm sau bài tập về nhà (L08-6-06). |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: bảng đủ cột và hàng, Bảo đảm và Giới hạn đã đúng, nhưng cột Cập nhật chưa nêu bước gradient trên sai số TD và giới hạn mở ra ngoài bài không có trên bảng hay sơ đồ (L08-6-01). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: θ, θ⁻ ("bản sao"), e_o ("đặc trưng chỉ thị"), p đều có nghĩa, nhưng F và "hệ số chu kỳ" chưa có nghĩa trên trang (L08-6-02). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: kết quả về mạng mục tiêu đã có trực giác "chỉ làm chậm phản hồi", còn lý do của kết quả mẫu cũ ("hành động của mẫu là đối số") quá nén để kể lại (L08-6-02). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: bốn câu đều kiểm một giả thiết và câu 2 là vận dụng thật, nhưng câu 1, 3, 4 có đáp án nguyên văn ở L08-4-05, L08-5-01, L08-3-19, và chưa câu nào kiểm phân biệt cực đại với hành động kế hay việc cắt thưởng (L08-6-04). |
