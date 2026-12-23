# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-c.html` tại `d91b2a0` cộng thay đổi chưa commit; 13 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach4-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, hàm giá trị và mô hình" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-c.html#/4

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý lần 2: Mạch 4, "Chính sách, hàm giá trị và mô hình" (L01-4-00 → L01-4-12)

## Kể lại như sinh viên

*Chỉ dựa vào ảnh và chữ trên 13 trang, cùng những gì mạch 1–3 đã dạy.*

### 1. Ý đồ của phần này

Mạch 3 cho thấy lợi tức $G$ chỉ biết khi hết ván, nhưng X phải chọn nước trước đó. Ở L01-4-01, cùng thế cờ $q$, quy tắc $\pi_w$ thắng chắc còn $\pi_u$ chỉ thắng ½. Vì vậy cần đặt tên cho quy tắc chọn nước (chính sách) và cho con số đánh giá quy tắc (giá trị). Mạch đi theo thứ tự sau:
- từ $q$ (còn một nước là hết ván) tới việc ghi giá trị theo thế cờ;
- tới $p$: tính từng nước bằng cách nhìn trước một nước rồi tra giá trị của $q$;
- tới giá trị của cả $p$, rồi chọn nước lớn nhất (nước tham lam);
- cuối cùng chỉ ra rằng mọi phép tính trên dựa vào một giả thiết về O. Đoán sai ($\hat\sigma$) thì chọn sai. X không biết $\sigma$, nên không tính được (4.1) (L01-4-12). Đây đúng là vế "không biết O" của câu hỏi trung tâm.

Không rút ra được từ trang chiếu (L01-4-05): tra giá trị bớt được việc gì so với cây ở L01-1-07. Xem mục 2b.

### 2. Các phương pháp

**a) Ghi giá trị theo thế cờ (Mệnh đề 01.14, L01-4-04)**
- *Ý tưởng:* X và O đều chỉ nhìn bàn cờ, nên đường đi tới bàn cờ không đổi được tương lai. Mỗi bàn cờ chỉ cần một con số.
- *Cách làm:* tính $v_\pi(s)$ một lần cho mỗi thế cờ. Gặp lại thế cờ đó thì tra.
- *Vì sao giải được vấn đề:* không phải tính lại cùng một phần cây.
- *Khác trước ở đâu:* mạch 2 phân biệt các lịch sử; ở đây các lịch sử tới cùng một bàn được gộp làm một.
- **Không rút ra được từ trang chiếu (L01-4-04):**
  - Không có hình hai lịch sử khác nhau cùng tới $q$.
  - Dòng ví dụ chỉ chép lại hai số đã có ở L01-4-03.
  - Trang không nói điều gì xảy ra khi giả thiết bị vi phạm.

**b) Phân tích một bước (4.1) (L01-4-05, L01-4-06)**
- *Ý tưởng:* giá trị của nước $a$ bằng thưởng ngay cộng trung bình giá trị các thế cờ sau nước đáp của O.
- *Cách làm:*
  - X thử nước $a$. Chưa thắng ngay thì thưởng 0 ("Không nước nào thắng ngay: thưởng 0").
  - O đáp, mỗi ô trống xác suất ⅓ ("O chọn đều").
  - Tra giá trị của thế cờ đến lượt X; ván đã hết thì lấy 0.
  - Cộng thưởng với trung bình các giá trị tra được.
- *Vì sao giải được vấn đề:* cây dừng sau nước của O. Ở lá $q$ có tam giác xám "không đi tiếp" và nhãn "đã tính: 1".
- *Khác trước ở đâu:* so với L01-1-07, các số ở lá giờ được hiểu là giá trị.
- **Không rút ra được từ trang chiếu (L01-4-05):**
  - Chỉ lá $q$ được đánh dấu là tra. Mười một lá còn lại ("X thắng", "O thắng", "X hết đường thắng") không cho biết là tra hay đã chơi tới cuối.
  - Cột số xanh không có tiêu đề. Sinh viên không biết đó là $v_{\pi_w}$ của thế cờ sau nước O.
  - Tam giác "không đi tiếp" nằm thấp, ngang hàng O 6 và O 9 của nhánh X 4, nên dễ bị đọc là thuộc lá "X hết đường thắng".

**c) Giá trị thế cờ (4.2) (L01-4-07)**
- *Ý tưởng:* giá trị thế cờ là trung bình của (4.1) theo xác suất chính sách chọn từng nước.
- *Cách làm:* lấy bốn số $\tfrac23,\tfrac13,\tfrac23,1$, nhân với ¼ ($\pi_w$ chọn đều vì không có nước thắng ngay), rồi cộng.
- *Vì sao cần:* trên trang này không thấy lý do. Lý do chỉ lộ ra ở L01-4-09: số $\tfrac23$ là mốc để so các nước.
- **Không rút ra được từ trang chiếu (L01-4-07):** thứ tự "tính ngược" chỉ có một câu. Trang không có hình cho thấy kết thúc → $q$ → $p$, và không cho thấy rằng việc này đã làm ở L01-4-03 và L01-4-05.

**d) Nước tham lam (L01-4-09)**
- *Ý tưởng:* chọn nước có (4.1) lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
- *Cách làm:* tính (4.1) cho mọi nước theo hàm $v$ đang có, rồi lấy nước lớn nhất. Hình quạt bốn nhánh có nhãn "trung bình (4.2): 2/3" và "lớn nhất: tham lam" ở X 9.
- *Vì sao tốt:* ở $p$, $1>\tfrac23$, nên đánh ô 9 tốt hơn đi theo $\pi_w$ ngay từ $p$.
- *Khác trước ở đâu:* $\pi_w$ chỉ xét nước thắng ngay; nước tham lam nhìn thêm một nước và dùng giá trị.
- **Không rút ra được từ trang chiếu (L01-4-09):**
  - Vì sao nước tham lam *luôn* không kém chính sách cũ: lớn nhất không nhỏ hơn trung bình có trọng số. Trang chỉ có một bất đẳng thức bằng số.
  - Trang không nói vì sao cần nước tham lam. Trang mở thẳng bằng định nghĩa.
  - L01-7-02 ghi "Bảo đảm: tốt nhất một bước", nhưng mạch này chưa phát biểu bảo đảm đó.

**e) Có mô hình và phi mô hình (L01-4-10 → L01-4-12)**
- *Có mô hình:* luật cộng một giả thiết về O cho thưởng và thế cờ sau, rồi tính (4.1).
  - Giả thiết sai $\hat\sigma$ làm cả bốn nước thành 1.
  - Phá hòa chọn ô 1, nhưng với "O thật: chọn đều" nước này chỉ thắng ⅔.
- *Phi mô hình:* học giá trị từ các ván đã chơi; mạch 5 mới trình bày.
- **Không rút ra được từ trang chiếu (L01-4-11):**
  - Mô hình cho *một* thế cờ sau hay *phân phối* các thế cờ sau (ba nhánh ⅓)? Hình chỉ ghi "thưởng, thế cờ sau".
  - Không chỗ nào đặt chính sách, giá trị và mô hình cạnh nhau, dù mục tiêu ở L01-1-03 là "Phân biệt chính sách, hàm giá trị và mô hình".

### 3. Các công thức chính

| Công thức | Mỗi thành phần đo gì, làm gì | Chỗ không rút ra được |
|---|---|---|
| $\pi(a\mid h)\ge0,\ \sum_a\pi(a\mid h)=1$ (L01-4-02) | Xác suất chọn nước $a$ khi đã thấy lịch sử $h$. Tổng bằng 1 nên đây là một cách bốc thăm nước đi. Ví dụ: $\pi_w(6\mid h)=1$. | Không có. |
| $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03) | (1) lợi tức tới hết ván; (2) điều đã xảy ra; $\mathbb E_\pi$ lấy trung bình theo nước X (theo $\pi$) và nước O. Thay số: ½·1 (X 6) + ½·0 (X 9). | Không có. Nhãn X 6, X 9 dưới ngoặc đã đủ. |
| $v_\pi(s)$ (L01-4-04) | Một số chung cho mọi lịch sử tới $s$. | Thiếu hình minh họa (mục 2a). |
| (4.1) (L01-4-06) | Vế trái: lợi tức trung bình khi ở $s$ đánh $a$ rồi theo $\pi$. (1) thưởng ngay, màu cam; (2) giá trị thế cờ sau nước O, bằng 0 khi hết, màu xanh; $\mathbb E$ lấy trung bình theo nước đáp của O. Thay số với $s=p,\pi=\pi_w,a=9$: $0+\tfrac13(1+1+1)$. | Số ⅓ phải tra ngược về câu "O chọn đều" ở L01-4-05. Trang không nói vì sao vế phải dùng $\mathbb E$ không có chỉ số $\pi$ (nhỏ). |
| (4.2) (L01-4-07) | (1) xác suất chọn, ở $p$ là ¼; (2) vế phải (4.1). Tổng là trung bình có trọng số: $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)$. | Bốn số không được gắn nhãn nước (X 1…X 9) như cách làm ở L01-4-03, nên phải tự đối chiếu với bảng ở L01-4-05. |
| $G_t=R_{t+1}+G_{t+1}$ (L01-4-08) | Nhắc lại từ mạch 3. | Không có. |
| $a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09) | Lấy nước có giá trị một bước lớn nhất; $v$ có thể chỉ là ước lượng. | Thiếu ý nghĩa "không kém chính sách cũ" ở dạng chung (mục 2d). Các tổng (4.1) trong hình tô màu xanh, mà màu xanh đang dành cho $v(S_{t+1})$. |

---

## Đối chiếu với nhận xét trước

| # | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | L01-4-09: hình so trung bình với lớn nhất, thêm Nhận xét "không kém $\pi$" | **Làm một phần** | Hình quạt có "chọn đều: ¼", "trung bình (4.2): 2/3", nhãn "lớn nhất: tham lam" và dòng $1>\tfrac23$. Đây là cải tiến lớn nhất của bản này. Còn thiếu câu Nhận xét dạng chung. Dòng "Ở $p$, theo $v_{\pi_w}$, trung bình ⅔" lặp lại nhãn trong hình. |
| 2 | L01-4-05: làm cho việc tra nhìn thấy được | **Làm một phần** | Có ô cờ nhỏ $q$, tam giác xám "không đi tiếp" và câu "Không nước nào thắng ngay: thưởng 0". Giữ lá $q$ làm chỗ tra là hợp lý, vì $q$ thật sự đã được tính ở L01-4-03; đề xuất cũ chuyển nhãn sang lá X 4, O 6 là không cần. Cột xanh vẫn chưa có tiêu đề; tam giác đặt lệch. |
| 3 | L01-4-06: mọi số hạng có nghĩa | **Làm phần lớn** | Có "Kỳ vọng theo nước đáp của O", chú thích "giá trị sau nước O, 0 khi hết" và dòng "$s=p,\ \pi=\pi_w,\ a=9$". Số ⅓ vẫn chưa có nhãn trên trang. |
| 4 | L01-4-07: lý do có ¼, tô màu, hình tính ngược | **Làm một phần** | Chú thích "ở $p$, $\pi_w$ chọn đều: ¼" đã có. Chưa tô màu hay gắn nhãn bốn số; chưa có hình tính ngược. |
| 5 | L01-4-04: hình hai lịch sử cùng tới $q$ | **Chưa làm** | Trang vẫn chỉ có chữ. |
| 6 | L01-4-03: nhãn dưới ví dụ | **Đã làm** | Ngoặc dưới ghi X 6, X 9; đủ để đọc. |
| 7 | L01-4-10: "O thật", nhãn lá thống nhất | **Đã làm, tốt** | Tiêu đề cột "O thật: chọn đều", nhãn "X hết đường thắng: 0" thống nhất với L01-4-05. Có thêm chú giải ba kiểu đường (giả thiết chọn, giả thiết bỏ qua, lá 0 bỏ qua). Trang này giờ đọc được mà không cần người giảng. |
| 8 | L01-4-11: hình phân biệt ba khái niệm, nói rõ đầu vào của mô hình | **Làm một phần** | Mũi tên vào "thế cờ, nước đi" và ra "thưởng, thế cờ sau" đã nói rõ mô hình dự báo từ cái gì. Chưa có hình đặt ba khái niệm cạnh nhau. |
| 9 | L01-4-00 bỏ dòng dẫn; L01-4-01 thêm câu nêu vấn đề | **Đã làm** | Trang tiêu đề đúng NT-RL-18. L01-4-01 có câu "X thắng hay không tùy quy tắc chọn nước." Tiêu đề bảng chưa rút gọn (xem đề xuất 9). |
| 10 | L01-4-08: chuỗi đẳng thức hiện dần | **Chưa làm** | Vẫn là ba dòng chữ. |
| 11 | L01-4-12: lời giải giải thích cả phương án (B) | **Đã làm** | "(C): luật thiếu $\sigma$; O chọn đều là đoán, có thể sai như $\hat\sigma$." |
| 12 | Đánh số mệnh đề thống nhất | **Đã làm** | Có 01.14 và 01.16. Trên mặt trang thiếu 01.15 (nhỏ). |

Kết quả: 5 đề xuất làm đủ, 5 làm một phần, 2 chưa làm. Những trang đã sửa (L01-4-01, 4-03, 4-06, 4-10, 4-12) giờ đọc trơn. Chỗ còn hở dồn vào ba việc:
- hai trang toàn chữ về cấu trúc và quá trình (L01-4-04, L01-4-07);
- lý do chung của nước tham lam (L01-4-09);
- việc tra giá trị chưa rõ trên L01-4-05.

---

## Phân tích từ góc nhìn sinh viên

**Điểm mạnh**
- L01-4-01 mở mạch bằng một vấn đề cụ thể: hai quy tắc, một thế cờ, hai kết quả khác nhau. Sinh viên thấy ngay vì sao cần khái niệm chính sách và giá trị.
- Màu đi thành chuỗi: cam cho thưởng, xanh cho giá trị sau, xuất hiện từ L01-4-05 qua L01-4-06 tới L01-4-07. Sinh viên gặp số trước, công thức sau.
- Công thức nào cũng có dòng thay số, giờ ghi rõ cả $s,\pi,a$.
- L01-4-09 và L01-4-10 tạo thành một cặp đối xứng:
  - nước tham lam dưới mô hình đúng chọn ô 9, thắng 1;
  - nước tham lam dưới mô hình sai chọn ô 1, chỉ thắng ⅔.

  Cặp này nối thẳng sang câu hỏi ở L01-4-12 và sang mạch 5.

**Chỗ sinh viên còn vấp** (theo mức ảnh hưởng)
1. **L01-4-09:**
   - Trang mở thẳng bằng định nghĩa, không có câu "đã có giá trị từng nước, chọn nước nào".
   - Lý do chung "lớn nhất không nhỏ hơn trung bình" không có trên trang, dù L01-7-02 dùng nó làm "Bảo đảm".
   - Các tổng (4.1) trong hình tô màu xanh, mà màu xanh đang dành cho $v(S_{t+1})$. Sinh viên dễ đọc ⅔ thành "giá trị sau nước O".
2. **L01-4-05:**
   - Cột xanh không có tiêu đề.
   - Tam giác "không đi tiếp" không nối vào lá nào.
   - Sinh viên không thấy rằng *mọi* lá đều là một lần tra $v_{\pi_w}$.
3. **L01-4-04:** đây là mệnh đề về cấu trúc (nhiều lịch sử dẫn về một thế cờ), nhưng trang chỉ có chữ. Dòng thay số lặp lại L01-4-03.
4. **L01-4-07:** câu "tính ngược" mô tả một quá trình mà sinh viên đã làm ở L01-4-03 và L01-4-05 mà không biết. Trang không vẽ quá trình đó và cũng không nói (4.2) dùng để làm gì.
5. **L01-4-08:** chuỗi chứng minh viết bằng chữ, chưa thấy từng dấu bằng đến từ đâu.
6. **L01-4-11:**
   - Chữ "thế cờ sau" che mất ý mô hình cho *xác suất* (ba nhánh ⅓). Đây chính là chỗ mạch 5 sẽ thay bằng "thế cờ thật sự tới tiếp" (L01-5-02).
   - Chưa có chỗ nào đặt ba khái niệm cạnh nhau.
7. **Nhỏ:**
   - Chuyển từ L01-4-09 sang L01-4-10 hơi đột ngột: trang L01-4-10 mở bằng $\hat\sigma$ mà không nhắc rằng (4.1) dựa vào giả thiết về O.
   - Mặt trang thiếu số 01.15.
   - L01-4-11 giới thiệu cùng lúc "mô hình" và cặp "có/phi mô hình". Có thể coi là hai phần tử mới.

---

## Kiểm trình tự (NT-RL-14)

Bài 01 là bài khái niệm, và thuật toán chính (TD) nằm ở mạch 5. Vì vậy mạch 4 được kiểm theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra. Mạch này không đòi listing, chạy tay hay trang "Bài tập:" (xem Câu hỏi cho tác giả 1).

| Khái niệm | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Chính sách | 4-01 | 4-01 | 4-01 | 4-02 | 4-02 | — |
| Hàm giá trị | 4-01 (cột "X thắng") | 4-03 | 4-01, 4-03 | 4-03 | 4-03 | — |
| Mệnh đề 01.14 | tiêu đề "để tra lại" | một dòng ý tưởng chứng minh | **chỉ lặp số, không hình** | 4-04 | 4-05 (lá $q$) | — |
| (4.1) | tiêu đề 4-05 | 4-06 | 4-05 | 4-06 | 4-06 | 4-12 |
| (4.2) | **thiếu trên trang**, lộ ra sau ở 4-09 | 4-07 (chữ) | 4-07 | 4-07 | 4-09 (mốc ⅔) | — |
| Nước tham lam | **thiếu** | hình 4-09, đặt sau định nghĩa | 4-09 | 4-09 | 4-10 | 4-10 (gián tiếp) |
| Mô hình | 4-10 | 4-10 | 4-10 | 4-11 | 4-11 | 4-12 |

**Điểm trừ cho "Mạch dẫn dắt":**
- **L01-4-09:** nước tham lam thiếu bước "vấn đề", và định nghĩa đứng trước trực giác. Đây là chỗ lệch rõ nhất còn lại.
- **L01-4-04:** mệnh đề thiếu ví dụ riêng có hình. Trang đi thẳng từ giả thiết sang kết luận.
- **L01-4-07:** (4.2) không nêu vì sao cần giá trị của cả thế cờ. Lý do chỉ xuất hiện hai trang sau.
- **L01-4-09 → L01-4-10:** chỗ chuyển thiếu lý do (nhẹ).

**Đã khắc phục so với lần trước:** dòng dẫn ở L01-4-00, câu nêu vấn đề ở L01-4-01.

---

## Đề xuất

Các đề xuất xếp theo ưu tiên và không thêm trang; mạch vẫn 13 trang.

1. **L01-4-09: nêu vấn đề và lý do chung của nước tham lam.** Phục vụ các tiêu chí Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán và Mạch dẫn dắt.
   - Đổi tiêu đề thành "Nước tham lam: chọn nước theo giá trị". Tiêu đề không tính âm tiết.
   - Bỏ dòng "Ở $p$, theo $v_{\pi_w}$, trung bình ⅔:" vì hình đã ghi "trung bình (4.2): 2/3".
   - Đưa "Phá hòa: chọn ô số nhỏ nhất" vào hình thành nhãn "bằng nhau: ô nhỏ nhất" (5 âm tiết) đặt cạnh X 1/X 6.
   - Thêm câu: "Nhận xét. Lớn nhất không dưới trung bình (4.2): đánh $a^*$ rồi theo $\pi$ không kém $\pi$." Câu này khớp với "Bảo đảm: tốt nhất một bước" ở L01-7-02.
   - Kiểm trần: trang còn khoảng 30 âm tiết, ở mức trần của trang có hình. Ký hiệu nội dòng gồm $a^*$, $\pi$, $\pi$, $v$, tức đúng 4.
   - Trong hình:
     - Kẻ một vạch đứt dọc cột giá trị tại mức ⅔, nhãn "trung bình", để thấy chỉ X 9 nằm trên vạch.
     - Đổi màu các tổng (4.1) từ xanh sang đen hoặc màu của cột "X thắng" ở L01-4-05, để màu xanh chỉ dành cho $v(S_{t+1})$.
   - Đặt hình và câu Nhận xét lên trên, định nghĩa xuống dưới, để trang đi đúng trình tự trực giác → phát biểu.

2. **L01-4-05: cho thấy mọi lá là một lần tra.**
   - Đặt tiêu đề cột cho dãy số xanh: "$v_{\pi_w}$ sau O" (≤ 5 âm tiết).
   - Nối tam giác xám "không đi tiếp" vào lá $q$ bằng một đường nét đứt, và đặt tam giác ngay dưới ô cờ nhỏ $q$ thay vì ngang hàng O 6, O 9.
   - Giữ nhãn "đã tính: 1" ở lá $q$, vì đó đúng là thế cờ đã tính ở L01-4-03.

3. **L01-4-04: vẽ ví dụ của mệnh đề.**
   - Thay dòng công thức lặp số bằng hình hai dãy nước. Hai dãy có thứ tự nước đầu ván khác nhau, ví dụ "X 5 trước X 3" và "X 3 trước X 5", cùng tới $p$, rồi cùng X 4, O 1 tới $q$.
   - Hai dãy hội vào một ô ghi "$v_{\pi_w}(q)=1$". Từ ô đó đi ra một mũi tên nhãn "tương lai chỉ từ $q$".
   - Bỏ dòng "Ý tưởng chứng minh" ở dưới, vì nó đã thành nhãn mũi tên. Trang còn khoảng 27 âm tiết, dưới trần 30.

4. **L01-4-07: vẽ cách tính ngược và gắn nhãn bốn số.**
   - Trong dòng thay số, đặt ngoặc dưới bốn số với nhãn X 1, X 4, X 6, X 9, giống cách làm ở L01-4-03. Nhãn trong công thức hiển thị không tính âm tiết.
   - Thay câu "Trực quan…" bằng một dải ba hộp từ phải sang trái:
     - "hết ván: 0";
     - "$q$, 2 ô trống: 1";
     - "$p$, 4 ô trống: ⅔".

     Các mũi tên ghi "tra" chỉ từ hộp trước sang hộp sau.
   - Có thể thêm vào tiêu đề "…: mốc để so các nước" để nêu vấn đề.

5. **L01-4-06: gắn nhãn cho ⅓.** Trong dòng thay số, đặt ngoặc dưới ⅓ với nhãn "O chọn đều" và ngoặc dưới $(1+1+1)$ với nhãn "O 1, O 4, O 6". Trang đang ở khoảng 40 âm tiết, nên chỉ thêm nhãn bên trong công thức hiển thị.

6. **L01-4-08: thay chữ bằng chuỗi đẳng thức hiện dần.** Trang dùng hai công thức hiển thị và không thêm ký hiệu mới:
   - dòng 1: $\mathbb E_\pi[G_t\mid s,a]=\mathbb E_\pi[R_{t+1}+G_{t+1}\mid s,a]$, ngoặc dưới ghi "đệ quy";
   - dòng 2: $\mathbb E_\pi[G_{t+1}\mid s,a,S_{t+1}=s']=v_\pi(s')$, ngoặc dưới ghi "Mệnh đề 01.14";
   - sau đó một dòng chữ: "Thay vào, lấy kỳ vọng theo $s'$: (4.1); trung bình theo $\pi$: (4.2)".

7. **L01-4-11: cho thấy mô hình cho xác suất, và đặt ba khái niệm cạnh nhau.**
   - Thay nhãn ra "thưởng, thế cờ sau" bằng một quạt nhỏ ba thế cờ, mỗi nhánh "⅓", kèm "thưởng 0", giống quạt ở L01-4-05. Như vậy khác biệt với mạch 5 ("thế cờ thật sự tới tiếp") hiện ra rõ.
   - Hàng trên đổi thành chuỗi ba hộp tô ba màu:
     - "chính sách: chọn X 9";
     - "mô hình: ba thế cờ, ⅓";
     - "giá trị: tra 1, 1, 1";

     dẫn tới "(4.1) = 1". Mỗi nhãn ≤ 5 âm tiết.
   - Hình này phục vụ trực tiếp mục tiêu "Phân biệt chính sách, hàm giá trị và mô hình".

8. **L01-4-10:** đổi tiêu đề thành "Ví dụ: (4.1) với giả thiết sai về O". Tiêu đề mới nối với L01-4-09 mà không tốn âm tiết, vì trang đang ở khoảng 30.

9. **L01-4-01:** chạy `deck_lint.py` để kiểm lại. Theo tôi đếm, trang khoảng 32 âm tiết, có thể vượt trần 30 của trang có hình, vì tiêu đề bảng "Quy tắc / chọn ô 6 / chọn ô 9" được tính. Nếu vượt, rút thành "ô 6 / ô 9" và bỏ "Quy tắc".

10. **Nhỏ:**
    - Mặt trang đi từ 01.14 sang 01.16. Nếu 01.15 chỉ có trong ghi chú bài giảng thì nên giữ nguyên; nếu không, đánh số lại.
    - L01-4-11 có hai phần tử mới (mô hình; có/phi mô hình). Có thể chỉ giữ hàng "ván đã chơi → học giá trị" mà bỏ nhãn *model-free*, rồi đặt tên *model-free* ở hình L01-5-02.

---

## Câu hỏi cho tác giả

1. **Mạch 4 là mạch khái niệm hay mạch thuật toán?** L01-7-02 xếp "phân tích một bước" thành một hàng phương pháp, có quy tắc cập nhật, bảo đảm và giới hạn. Nếu là mạch thuật toán thì mạch cần thêm listing rút gọn và trang "Bài tập: …". Deck đang ở trần 72 trang, nên muốn thêm phải gộp hoặc bỏ trang khác. Tôi chấm theo cách hiểu đây là mạch khái niệm và không trừ điểm cho phần này.
2. **"Có/phi mô hình" ở L01-4-11 tính là một hay hai phần tử mới?** Nếu tính là hai, đề xuất 10 là một cách sửa trong luật. Nếu tác giả coi cặp đối lập là một khái niệm, có thể giữ nguyên.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: L01-4-01 nêu vấn đề và L01-4-12 đóng mạch nên kể lại được lý do, nhưng ở L01-4-05 vẫn không rút ra được việc tra giá trị bớt được gì. |
| Hiểu trực quan thuật toán | 8,5 | 8: hình ở L01-4-09 cho thấy nước tham lam vượt trung bình ⅔, nhưng lý do chung "lớn nhất không dưới trung bình" và việc mọi lá là một lần tra (L01-4-05) chưa có trên trang. |
| Mạch dẫn dắt | 8 | 8: L01-4-00 và L01-4-01 đã đúng trình tự; còn L01-4-09 thiếu bước vấn đề và đặt định nghĩa trước trực giác, L01-4-04 thiếu ví dụ, L01-4-07 chưa nêu vì sao cần (4.2). |
| Trực quan hóa | 8 | 8: hình mới ở L01-4-09, chú giải ở L01-4-10 và đầu vào, đầu ra ở L01-4-11 mang ý chính, nhưng cấu trúc ở L01-4-04, quá trình tính ngược ở L01-4-07 và chuỗi chứng minh ở L01-4-08 vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | 8: mọi số hạng đều có nghĩa và có dòng thay số đủ $s,\pi,a$; còn ⅓ ở L01-4-06 phải tra về L01-4-05, bốn số ở L01-4-07 chưa có nhãn nước, và màu xanh trong hình ở L01-4-09 dùng sai nghĩa. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: (4.1) và (4.2) có ví dụ và trang ý tưởng chứng minh; Mệnh đề 01.14 vẫn thiếu trực giác bằng hình (L01-4-04), và tính chất không kém của nước tham lam chỉ có ở dạng số. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: nhãn "trung bình (4.2)" nối nước tham lam với (4.2), nhưng tính chất "lớn nhất không dưới trung bình", mà L01-7-02 dùng làm bảo đảm, chưa được phát biểu ở L01-4-09. |
