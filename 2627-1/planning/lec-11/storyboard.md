# Storyboard Bài 11: Lập kế hoạch dựa trên mô hình (thiết kế lại)

Thiết kế lại toàn bộ sáu mạch (2026-11-20), theo yêu cầu của tác giả khi duyệt deck: câu lòng vòng, khái niệm chưa giới thiệu, mạch 2 "rất loạn, kiến thức không phát triển tuần tự, quá nhiều chữ, không có hình", "các slide cần phục vụ mục tiêu phát triển chủ đề của mạch". Bản này thay hoàn toàn storyboard của giai đoạn III.1–III.5 (bản cũ còn trong git). Deck: `rl-plan/2627-1/lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html`.

Lượt rút chữ 2026-11-20 (người dùng: "Rút chữ về ≤ 40–45 rồi viết"): mặt trang của 42 trang viết lại cho ít chữ, chữ bị cắt xuống ghi chú diễn giả hoặc hình; tóm tắt ở mục 15, mật độ ở mục 8, từng dòng bị cắt ở `scratchpad/lec11/sb2/rut-chu.md`.

**Đầu vào.**

- Nguồn nội dung duy nhất (P1, Bài 11 riêng, `NGUYEN-TAC-HOC-PHAN.md` mục 3): ghi chú `materials/lec-11/lecture-note.md` đã sắp lại theo kế hoạch (commit `3609690`) và `materials/lec-11/exercises.md`. Mọi số hiệu khối trong tệp này là **số mới** của ghi chú (bảng đổi số `scratchpad/lec11/doi-so-hieu.md`); số cũ chỉ xuất hiện khi ghi rõ "số cũ".
- Kế hoạch thiết kế lại đã được người dùng duyệt về hướng: `scratchpad/lec11/mach2/ke-hoach-thiet-ke-lai-deck.md`, `scratchpad/lec11/mach2/ke-hoach-sua-mach2.md`. Chỗ storyboard đi khác kế hoạch ghi ở mục 10.
- Chuỗi VP25 đề xuất: `scratchpad/lec11/vp-rl-9-danh-sach.md` mục B0. Câu bìa, dòng dẫn mạch viết lại ngắn hơn bản B0 (mục 2).

**Quy định áp dụng.** `NGUYEN-TAC-TRANG-CHIEU.md` NT1–NT29 (đặc biệt NT29); `NGUYEN-TAC-VAN-PHONG.md` VP1–VP25 (đặc biệt VP25); `NGUYEN-TAC-HOC-PHAN.md` mục 3 (P1–P11, P1 Bài 11, NT-RL-7…11) và mục 5 (mã `L11-k-mm`); `AGENTS.md` "Tham số trang chiếu của học phần" (NT-RL-1…6); bảng Q của `prompt-xay-dung-bai-11.md` (Q8, Q15, Q16).

**Quy ước của tệp.**

- Chuỗi trong ngoặc kép ở mục "Mặt trang" là câu lên mặt trang, đã sửa bằng `no-ai-slop` chế độ Edit và tự rà theo `eval.md`, VP25, NT12, NT17–NT19. Người viết deck giữ nguyên câu chữ; chỉ đổi khi `deck_lint.py` báo vượt trần, và ghi lại chỗ đổi.
- **Âm tiết** đếm bằng đúng quy tắc của `deck_lint.py --course rl-plan`: bỏ KaTeX; dòng thường tính mọi token có chữ hoặc số (số viết trong câu có tính, cả "11.4"); ô bảng chỉ tính token có chữ; không tính tiêu đề, nhãn hình, ghi chú diễn giả. Bản nháp mặt trang và script đếm: `scratchpad/lec11/sb2/mat-trang.txt`, `scratchpad/lec11/sb2/count.py`. Số chính thức lấy lại từ `deck_lint.py` trên deck (NT17).
- Mỗi trang có: `data-slide-id`, tiêu đề, **bước tiến** của trang với câu hỏi của mạch (NT29), mặt trang, hình, ghi chú diễn giả (ý chính), nguồn trong ghi chú (mục, số hiệu mới, `note-topic-id`), bước hành trình NT8, phút, quyết định (`giữ | sửa | gộp | tách | thêm | bỏ`, so với deck hiện tại).
- Ghi chú diễn giả mọi trang 40–150 âm tiết (trang tiêu đề mạch 40–100; ý tưởng chứng minh, bài tập, lời giải đến khoảng 250), câu thường, không mã trang, không thời lượng, không "Trang này …" (VP8, VP9, NT22), kết bằng `<p class="note-source"><strong>Nguồn:</strong> ghi chú bài giảng Bài 11, §k (…); <nguồn P8>.</p>`. Mỗi trang mang `data-note-topic-id` của chủ đề chính (mục 9).
- Mã trang (`NGUYEN-TAC-HOC-PHAN.md` mục 5): giữ mã cũ khi trang giữ chức năng; mã mới không trùng mã đã dùng. Mã mới: `L11-2-13`, `L11-2-14`, `L11-2-15`, `L11-3-12`. Mã thôi dùng, không gán lại: `L11-2-01`, `L11-2-02`, `L11-2-05`, `L11-4-07` (và `L11-1-08` của bản trước cổng 2, chưa từng lên deck). Thứ tự trong HTML theo cột "#" của mục 3, không theo số mã. `exercises.md` chỉ trỏ `#/N/1` nên đổi thứ tự trong mạch không làm hỏng liên kết.
- Trường "Nguồn" của mục 4 ghi kèm `note-topic-id` để tra; mã chủ đề chỉ đi vào thuộc tính `data-note-topic-id` của `<section>`, không vào `note-source` hay bất kỳ chữ nào sinh viên đọc (NT22, VP8).

## 1. Câu hỏi trung tâm, luận điểm và khung lý thuyết chung

**Câu hỏi trung tâm** (hộp duy nhất của `L11-1-07`, trùng câu chữ ghi chú §1.1, "Bài toán trung tâm của chương"; NT11):

> **Câu hỏi:** tác tử đi ít bước thật và học mô hình từ các bước đó. Sau mỗi bước thật, tác tử cập nhật giá trị hoặc chạy mô phỏng trên mô hình. Dùng mô hình thế nào để chọn hành động tốt hơn Q-learning (Bài 06) sau cùng số bước thật? Khi mô hình sai, kết quả nào còn đúng?

Câu hỏi gồm hai câu hỏi riêng (VP25 cấm gộp hai câu hỏi vào một câu, không cấm hai câu). Câu trả lời theo mạch chỉ ở ghi chú diễn giả của `L11-1-07` (NT11) và trên mặt trang `L11-6-03` (NT15).

**Luận điểm bìa** (`L11-1-01`; NT11: một câu, có điều kiện; VP25: một ý, chủ ngữ cụ thể, chỉ dùng khái niệm đã có trước bài: tác tử, mô hình (Định nghĩa 01.14), bước thật, cập nhật, Q-learning (Bài 06)):

> "Một mô hình học từ các bước thật cho phép dùng mỗi bước thật cho nhiều cập nhật." (18 âm tiết; NT11 ≤ 22, `THESIS22`; điều phối viên chọn 2026-11-20, lượt rút chữ)

Căn cứ: câu đầu Tóm tắt chương; so sánh với Q-learning ("thay vì một cập nhật như Q-learning" của bản trước, 27 âm tiết) chuyển xuống ghi chú diễn giả của bìa ("Một mô hình học từ các mẫu thật cho phép dùng lại chúng, trong khi Q-learning dùng mỗi mẫu thật một lần rồi bỏ"). Bản trước cổng 2 ("Khi mô hình đúng với môi trường, lập kế hoạch trên mô hình chọn được hành động tốt hơn Q-learning …") dùng danh hóa làm chủ ngữ và gán "tốt hơn Q-learning" cho cả những cách mà ghi chú không so với Q-learning (cổng 2, VP25, VP6). Bản giai đoạn III ("…, nhưng các định lý của bài chỉ bảo đảm kết quả trên mô hình, …") nối hai ý bằng "nhưng".

**Khung lý thuyết chung** (lấy từ ghi chú §1.1–1.2, §6.1; `outline.md` cập nhật theo nếu điều phối viên duyệt):

- **Bài toán.** Tác tử có ít bước thật trên một MDP và một mô hình học từ các bước đó; nó dùng phép tính trên mô hình để chọn hành động tốt hơn Q-learning sau cùng số bước thật, và cần biết kết quả nào còn đúng khi mô hình sai.
- **Đối tượng và ký hiệu chung.** MDP hữu hạn với $\mathcal S$, $\mathcal S^+$, $\mathcal A(s)$, động lực thật $p(s',r\mid s,a)$, $\gamma\in[0,1)$; mô hình học được $\hat p$, $\hat r$ (mô hình đếm, Định nghĩa 11.1); mô hình mẫu (Định nghĩa 11.2) và mô hình phân phối (Định nghĩa 11.13); MDP có động lực $\hat p$ gọi là MDP của mô hình, giá trị tối ưu $\hat q_*$. Mạch 4 đổi sang $x_t,u_t\in\mathbb R$, mô hình tất định khả vi $\hat f$, chi phí $c\ge0$, chân trời $h$, không chiết khấu. Mạch 5 thêm tùy chọn $\omega=\langle\mathcal I_\omega,\pi_\omega,\beta_\omega\rangle$, thời điểm kết thúc $\tau$, mô hình tùy chọn $r(s,\omega)$, $p(s'\mid s,\omega)$ với chiết khấu nằm trong $p$.
- **Giả thiết chung** (khai báo một lần ở "Ký hiệu:" của `L11-1-02`, nhắc trong ghi chú diễn giả của từng trang kết quả): (M1) MDP hữu hạn, trạng thái quan sát được, động lực dừng; (M2) phần thưởng bị chặn, $0\le\gamma<1$ (mạch 2, 3, 5); (M3) mô hình cố định trong lúc lập kế hoạch; (M4) "mô hình đúng" chỉ khi trang kết quả ghi rõ. Mỗi trang kết quả ghi trên mặt trang các giả thiết riêng của kết quả (NT2).
- **Chuỗi định nghĩa → kết quả → phương pháp** (số mới, đúng thứ tự mục của ghi chú): Định nghĩa 11.1 → Định nghĩa 11.2, Thuật toán 11.3 → Mệnh đề 11.4 → Mệnh đề 11.5, Định nghĩa 11.6 (Nhận xét 11.7) → Thuật toán 11.8, Định nghĩa 11.9 (Nhận xét 11.10) → Định nghĩa 11.11 (Nhận xét 11.12) → Định nghĩa 11.13, 11.14 → Mệnh đề 11.15 (Nhận xét 11.16, 11.17) → Định nghĩa 11.21 → Thuật toán 11.22 → Mệnh đề 11.23, 11.24 → Định nghĩa 11.25 (Định lý 11.26) → Định nghĩa 11.27, Thuật toán 11.28 → Định lý 11.29 → Định nghĩa 11.31 → Mệnh đề 11.32, Thuật toán 11.33 (Thuật toán 11.34 một dòng "Cách khác:") → Mệnh đề 11.36 → Định nghĩa 11.37 (Thuật toán 11.38 ở ghi chú diễn giả) → Định nghĩa 11.40, 11.41 → Định nghĩa 11.42, Mệnh đề 11.43 → Định lý 11.44 → Định lý 11.46, Thuật toán 11.47 → Thuật toán 11.48. Khối trong ngoặc chỉ ở ghi chú diễn giả. Đọc thêm (§2.7, Nhận xét 11.30, §5.4) không lên mặt trang.
- **Giới hạn áp dụng.** Mệnh đề 11.4 cho $\hat q_*$ của mô hình cố định, xác định ở mọi cặp; Dyna-Q không thỏa (Nhận xét 11.10). Mệnh đề 11.23 cần $q_{\pi_0}$ chính xác; Mệnh đề 11.24 cần $m$ chọn trước, mô phỏng độc lập, không cắt. Định lý 11.29(a) nói về UCT của Kocsis và Szepesvári, không về Thuật toán 11.28. Mệnh đề 11.36 chỉ cho vòng hở. Định lý 11.44, 11.46 cần tùy chọn kết thúc với xác suất $1$; $v_\Omega=v_*$ khi $\Omega(s)\supseteq\mathcal A(s)$.

**Ví dụ xuyên suốt** (NT23, GC-RL-11): mê cung hai phòng (Ví dụ 11.1; mạch 1, 2, 3, 5, 6) và xe trên đường ray (Ví dụ 11.17; mạch 4). Bài 11 không có bài thực hành, nên NT-RL-1 không áp dụng.

## 2. Bảng mạch (NT10, NT12, NT13)

Sáu mạch (Q14), mỗi mạch nội dung ứng đúng một mục của ghi chú. Tên mạch giữ đúng tên mục của ghi chú, cả trên trang tiêu đề mạch lẫn "Nội dung" (NT11; bảng `Mạch | Mở phần | Bài tập` của `exercises.md` đã dùng các tên này). Câu hỏi của mạch viết theo VP25 (một câu, một câu hỏi, chỉ dùng khái niệm có trước mạch) và xuất hiện trên trang nội dung đầu của mạch dưới dạng câu khẳng định nêu vấn đề (NT13; trang ghi ở cột cuối).

| Mạch | Tên | Câu hỏi của mạch | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang tiêu đề | Câu vấn đề trên mặt trang | Trang | Phút |
|---:|---|---|---|---|---|---|---|---:|---:|
| 1 | Bài toán lập kế hoạch với mô hình học được | (câu hỏi trung tâm) | Bài 01–10: Định nghĩa 01.14, Định lý 06.21 | mê cung hai phòng; Q-learning sau lượt thứ nhất chỉ có $Q(\mathrm K,\rightarrow)=0{,}5$, bốn mẫu bị bỏ; câu hỏi trung tâm | đặt câu hỏi | bìa `L11-1-01` | `L11-1-06` dòng 3 | 7 | 9 |
| 2 | Tính bất định của môi trường và lập kế hoạch nền | Dùng lại các mẫu thật đã thu thế nào để cập nhật bảng $Q$ nhiều lần hơn số bước thật? Phân rã (NT13): (2a) ghi bước thật thành mô hình (`-2-03`); (2b) cập nhật $Q$ trên mẫu của mô hình, và cập nhật đó hội tụ tới đâu (`-2-06`, `-2-13`); (2c) mô hình lệch môi trường bao nhiêu (`-2-04`); (2d) xen cập nhật vào từng bước thật (`-2-07` … `-2-12`); (2e) sửa mô hình khi môi trường đổi (`-2-14`, `-2-09`); (2f) mỗi cập nhật hỏi mô hình bao nhiêu kết cục (`-2-10`, `-2-15`) | năm bước thật của lượt thứ nhất, bốn bước không đổi ô nào của Q-learning | mô hình đếm; Q-planning hội tụ tới $\hat q_*$; độ lệch chuẩn $\sqrt{p(1-p)/C}$; Dyna-Q, Dyna-Q+; cập nhật kỳ vọng và cập nhật mẫu. Giới hạn: lập kế hoạch nền tính cả cho $\mathrm A$, $\mathrm B$, $\mathrm E$ | câu trả lời 1: Dyna-Q cho $Q(\mathrm F,\rightarrow)=0{,}225$, Q-learning cho $0$; sai số của $\hat p$ đo được | `L11-2-00`, `id="mach-2"` | `L11-2-03` dòng 1 (câu khẳng định của (2a)); mỗi câu con mở bằng câu vấn đề trên trang đầu của nó | 13 | 30 |
| 3 | Tìm kiếm theo cây Monte Carlo | Đứng ở $\mathrm F$, dùng mô hình thế nào để chọn tốt một hành động tại $\mathrm F$? | giới hạn của mạch 2; mô hình mẫu | Định nghĩa 11.21; rollout và tính chất cải thiện; số mô phỏng; quy tắc cận tin cậy trên; MCTS với UCT và bảo đảm. Giới hạn: hành động phải liệt kê được | câu trả lời 2: rollout đưa giá trị tại $\mathrm F$ từ $0{,}2016$ của $\pi_0$ lên $0{,}8566$; bảo đảm đúng cho MDP của mô hình | `L11-3-00`, `id="mach-3"` | `L11-3-12` dòng 1 | 13 | 30 |
| 4 | Tối ưu kế hoạch dựa trên đạo hàm | Khi hành động là số thực, dùng mô hình thế nào để chọn chuỗi hành động có chi phí nhỏ? | giới hạn của mạch 3 | bài toán tối ưu kế hoạch; truy hồi ngược; hạ gradient; sai số tích lũy; điều khiển dự báo. Giới hạn: mỗi quyết định vẫn là một hành động một bước | câu trả lời 3: vòng hở lệch tới $1{,}04$ khi mô hình sai, vòng kín vẫn co hệ số $0{,}6$ | `L11-4-00`, `id="mach-4"` | `L11-4-01` dòng 1 | 8 | 18 |
| 5 | Học tăng cường phân cấp | Gộp nhiều bước đi thành một quyết định thế nào để giá trị lan qua mê cung sau ít lần cập nhật hơn? | giới hạn của mạch 4; lặp giá trị (Bài 04) | tùy chọn, chính sách phân cấp, mô hình tùy chọn, phương trình Bellman phân cấp, lặp giá trị với tùy chọn, Q-learning bán-MDP | câu trả lời 4: $v_*(\mathrm A)$ sau hai vòng, lặp một bước sau sáu lượt quét mới đạt $0{,}6103$; một cập nhật (5.3) thay ba bước gốc; $v_\Omega\le v_*$ | `L11-5-00`, `id="mach-5"` | `L11-5-01` dòng 1 | 10 | 21 |
| 6 | Tổng kết | Với một bài toán cụ thể, chọn cách dùng mô hình nào để bảo đảm của nó còn đúng? | mọi kết quả của mạch 2–5 | bảng tổng kết, bảng phương pháp, câu trả lời cho câu hỏi trung tâm, bài tập tổng hợp 11.10 | trả lời câu hỏi trung tâm | `L11-6-00`, `id="mach-6"` | (mạch kết luận, không khái niệm mới) | 9 | 12 |
| | **Tổng** | | | | | | | **60** | **120** |

Mạch $k$ mở tại `#/k/1` (`hashOneBasedIndex: true`); mạch 1 mở tại `#/1/1` là bìa.

**Trang tiêu đề mạch** (NT12: `section.strand-title` > `div.strand-title-body` > `h2` với `span.strand-number` + `p.strand-lead` + `p.strand-keys`). Dòng dẫn: một câu trần thuật ≤ 25 âm tiết, nêu ý cốt lõi của mạch, chỉ dùng từ thông thường và khái niệm đã có trước mạch, năm khuôn câu khác nhau, không "Nhu cầu:", không "Muốn …, phải …", không "Người học …". Đã qua `no-ai-slop` Edit; so với bản B0, mỗi câu bỏ chuỗi hai vế "…, rồi …".

| Trang | `h2` | `p.strand-lead` (âm tiết) | Khái niệm dùng và nơi đã có | `p.strand-keys` |
|---|---|---|---|---|
| `L11-2-00` | 2. Tính bất định của môi trường và lập kế hoạch nền | "Một mô hình ghi các bước đã đi cho phép cập nhật giá trị nhiều lần hơn số bước thật." (20) | mô hình (01.14), cập nhật giá trị (Bài 06), bước thật (câu hỏi trung tâm) | mô hình đếm · Q-planning · bất định nhận thức · Dyna-Q · cập nhật mẫu |
| `L11-3-00` | 3. Tìm kiếm theo cây Monte Carlo | "Đứng ở một ô, tác tử mô phỏng trước từng hành động trên mô hình rồi mới chọn." (18) | ô của mê cung (Ví dụ 11.1), mô phỏng trên mô hình (câu hỏi trung tâm) | thuật toán rollout · số mô phỏng · cận tin cậy trên · cây tìm kiếm |
| `L11-4-00` | 4. Tối ưu kế hoạch dựa trên đạo hàm | "Đạo hàm của chi phí theo từng hành động chỉ ra cách sửa cả chuỗi hành động." (17) | đạo hàm (kiến thức tiên quyết: quy tắc dây chuyền, hạ gradient Bài 08), chi phí, chuỗi hành động (từ thông thường) | tối ưu kế hoạch · truy hồi ngược · sai số tích lũy · điều khiển dự báo |
| `L11-5-00` | 5. Học tăng cường phân cấp | "Quyết định "đi tới cửa" gộp nhiều bước đi, nên một vòng lặp giá trị đưa giá trị qua cả một phòng." (22) | lặp giá trị (Bài 04), cửa và phòng (Ví dụ 11.1) | tùy chọn · mô hình tùy chọn · lặp giá trị với tùy chọn · Q-learning trên tùy chọn |
| `L11-6-00` | 6. Tổng kết | "Mỗi cách dùng mô hình chỉ có bảo đảm khi các giả thiết của nó thỏa." (16) | cách dùng mô hình, bảo đảm, giả thiết (mạch 2–5) | — |

Dòng dẫn hiện tại của mạch 2 ("Mô hình học từ ít mẫu có sai số, nhưng …") là câu VP25 trích làm câu bị chê; dòng dẫn mạch 3 hiện tại dùng "tìm kiếm từ trạng thái hiện tại" chưa giải nghĩa; mạch 4 hiện tại mở bằng mệnh đề điều kiện. Tên mạch khác tiêu đề trang nội dung đầu của mạch (NT12): `L11-2-03` "Mô hình đếm", `L11-3-12` "Lập kế hoạch tại thời điểm quyết định", `L11-4-01` "Ví dụ: xe trên đường ray", `L11-5-01` "Ví dụ: hai tùy chọn trên mê cung hai phòng", `L11-6-01` "Bảng tổng kết". Dòng dẫn mạch 5, 6 của bản trước cổng 2 có chủ ngữ là cả một mệnh đề và chuỗi danh từ trừu tượng (cổng 2, VP25).
## 3. Danh sách trang và thời lượng (P6, NT27; thời lượng chỉ ở planning)

Thứ tự trình chiếu theo cột "#". Cột "Âm tiết" là số đếm trên bản nháp (phần mở đầu, "Quy ước của tệp"); trang tiêu đề mạch ghi âm tiết của dòng dẫn (trần 25). Cột "Bước tiến" rút gọn từ mục 4.

| # | Mạch | `data-slide-id` | Tiêu đề | Bước tiến (NT29) | Âm tiết | Hình | `note-topic-id` | Phút |
|---:|---:|---|---|---|---:|---|---|---:|
| 1 | 1 | `L11-1-01` | Lập kế hoạch dựa trên mô hình (bìa) | — (mạch mở đầu) | bìa | — | `lec-11-topic-02` | 0,5 |
| 2 | 1 | `L11-1-02` | Tiên quyết và quy ước | — | 42 | — | `lec-11-topic-01` | 1,5 |
| 3 | 1 | `L11-1-03` | Mục tiêu học tập | — | 85 | — | `lec-11-topic-01` | 1,5 |
| 4 | 1 | `L11-1-04` | Mục tiêu học tập | — | 94 | — | `lec-11-topic-01` | 1,5 |
| 5 | 1 | `L11-1-05` | Nội dung | — | 52 | — | `lec-11-topic-03` | 0,5 |
| 6 | 1 | `L11-1-06` | Ví dụ: mê cung hai phòng | đặt môi trường xuyên suốt và giới hạn cụ thể của Q-learning (bốn mẫu bị bỏ), là vấn đề mà câu hỏi trung tâm và mạch 2 nhận | 36 | có sẵn me-cung-hai-phong-slide.svg | `lec-11-topic-02` | 2 |
| 7 | 1 | `L11-1-07` | Vấn đề trung tâm | câu hỏi trung tâm | 61 | — | `lec-11-topic-02` | 1,5 |
| 8 | 2 | `L11-2-00` | 2. Tính bất định của môi trường và lập kế hoạch nền | — | dẫn 20 | — | `lec-11-topic-05` | 0,5 |
| 9 | 2 | `L11-2-03` | Mô hình đếm | (2a): ghi năm bước thật thành mô hình đếm $\hat p$, $\hat r$; mô hình biết $\mathrm F$ dẫn tới $\mathrm K$ nhưng bảng $Q$ chưa dùng điều đó, nên cần (2b) | 39 | MỚI bang-dem-luot-mot-slide.svg | `lec-11-topic-05` | 2,5 |
| 10 | 2 | `L11-2-06` | Q-planning | (2b), nửa đầu: cập nhật $Q$ trên mẫu do mô hình trả, không cần bước thật mới, $Q(\mathrm F,\rightarrow)$ từ $0$ lên $0{,}225$; còn câu hỏi lặp mãi thì dừng ở đâu | 37 | MỚI q-planning-mot-buoc-slide.svg | `lec-11-topic-04` | 3 |
| 11 | 2 | `L11-2-13` | Hội tụ của Q-planning | (2b), nửa sau: Q-planning hội tụ tới $\hat q_*$ của mô hình, không tới $q_*$; khoảng cách đến từ $\hat p\ne p$, nên cần (2c) | 49 | MỚI hai-gioi-han-slide.svg | `lec-11-topic-04` | 2,5 |
| 12 | 2 | `L11-2-04` | Bất định ngẫu nhiên và bất định nhận thức | (2c): $\hat q_*$ lệch $q_*$ vì $\hat p$ lệch $p$ với độ lệch chuẩn $\sqrt{p(1-p)/C}$; chỉ bước thật mới thu hẹp độ lệch, nên cần (2d) | 38 | MỚI hai-loai-bat-dinh-slide.svg | `lec-11-topic-06` | 2,5 |
| 13 | 2 | `L11-2-07` | Ví dụ: lượt thứ nhất của Dyna-Q | (2d): mô hình chỉ có ở các cặp đã thử và đổi theo bước thật, nên tác tử xen $n$ cập nhật lập kế hoạch vào sau mỗi bước thật; sau một lượt $Q(\mathrm F,\rightarrow)=0{,}225$, Q-learning cho $0$ | 44 | MỚI dong-thoi-gian-dyna-slide.svg | `lec-11-topic-07` | 3 |
| 14 | 2 | `L11-2-08` | Thuật toán Dyna-Q | (2d): viết lượt tính tay thành Thuật toán 11.8; bước (f) là lập kế hoạch nền | 53 | có sẵn kien-truc-dyna-slide.svg | `lec-11-topic-07` | 2,5 |
| 15 | 2 | `L11-2-11` | Bài tập: bước thật đầu của lượt thứ hai | (2d), kiểm tra: thứ tự (d), (e), (f) và giả thiết của Mệnh đề 11.4 trên một thuật toán cụ thể | 55 | — | `lec-11-topic-27` | 1,5 |
| 16 | 2 | `L11-2-12` | Bài tập: bước thật đầu của lượt thứ hai | (2d), kiểm tra: lời giải trên mặt trang; Dyna-Q nằm ngoài giả thiết của Mệnh đề 11.4, nên không có bảo đảm hội tụ của Q-planning | 42 | — | `lec-11-topic-27` | 2 |
| 17 | 2 | `L11-2-14` | Ví dụ: mê cung đổi cửa | (2e), vấn đề: khi môi trường đổi, mô hình lạc quan được sửa, mô hình bi quan thì không | 42 | MỚI me-cung-doi-cua-slide.svg | `lec-11-topic-08` | 2 |
| 18 | 2 | `L11-2-09` | Thưởng thăm dò | (2e), trả lời: thưởng thăm dò $\kappa\sqrt{\ell}$ đưa tác tử thử lại cặp bi quan | 47 | — | `lec-11-topic-08` | 2,5 |
| 19 | 2 | `L11-2-10` | Cập nhật kỳ vọng và cập nhật mẫu | (2f), nửa đầu: mỗi cập nhật lập kế hoạch hỏi mô hình cả phân phối ($b$ lần đánh giá) hay một kết cục (một lần đánh giá) | 48 | MỚI so-do-cap-nhat-slide.svg | `lec-11-topic-09` | 2,5 |
| 20 | 2 | `L11-2-15` | Sai số của cập nhật mẫu | (2f), nửa sau: một kết cục thì nhiễu, sai số $\sqrt{(b-1)/(bk)}$; với $b$ lớn, cập nhật mẫu đạt sai số nhỏ trước khi cập nhật kỳ vọng làm xong | 56 | MỚI cap-nhat-ky-vong-va-mau-slide.svg | `lec-11-topic-09` | 3 |
| 21 | 3 | `L11-3-00` | 3. Tìm kiếm theo cây Monte Carlo | — | dẫn 18 | — | `lec-11-topic-11` | 0,5 |
| 22 | 3 | `L11-3-12` | Lập kế hoạch tại thời điểm quyết định | đặt vấn đề của mạch: tác tử ở $\mathrm F$ chỉ cần một quyết định; gọi tên loại lập kế hoạch dồn phép tính vào quyết định đó | 36 | MỚI nen-va-thoi-diem-quyet-dinh-slide.svg | `lec-11-topic-11` | 2,5 |
| 23 | 3 | `L11-3-01` | Ví dụ: thuật toán rollout tại ô $\mathrm F$ | thử từng hành động tại $\mathrm F$ trên mô hình rồi đi tiếp theo $\pi_0$: trung bình hai mô phỏng đã chọn đúng $\rightarrow$ | 30 | MỚI rollout-tai-F-slide.svg | `lec-11-topic-11` | 2,5 |
| 24 | 3 | `L11-3-02` | Thuật toán rollout | viết lượt tính tay thành thuật toán với $m$, $D$ tổng quát | 43 | — | `lec-11-topic-11` | 2 |
| 25 | 3 | `L11-3-03` | Tính chất cải thiện của rollout | chính sách chọn theo rollout không kém $\pi_0$, khi $q_{\pi_0}$ chính xác | 42 | MỚI chinh-sach-rollout-slide.svg | `lec-11-topic-11` | 2,5 |
| 26 | 3 | `L11-3-04` | Ý tưởng chứng minh: tính chất cải thiện của rollout | vì sao đúng: ba bước, giả thiết vào ở bước 1 và bước 2; phản ví dụ khi bỏ "$q_{\pi_0}$ chính xác" | 45 | — | `lec-11-topic-11` | 2,5 |
| 27 | 3 | `L11-3-05` | Số mô phỏng của rollout | cần bao nhiêu mô phỏng: $m=70$ giữ xác suất đảo thứ tự $\rightarrow$, $\downarrow$ không quá $0{,}0496$ | 37 | MỚI so-mo-phong-rollout-slide.svg | `lec-11-topic-11` | 2,5 |
| 28 | 3 | `L11-3-06` | Quy tắc cận tin cậy trên | dồn mô phỏng vào hành động đáng thử: chỉ số cộng phần thăm dò lớn khi ít mẫu | 49 | MỚI chi-so-ucb-slide.svg | `lec-11-topic-12` | 3 |
| 29 | 3 | `L11-3-07` | Ví dụ: một vòng tìm kiếm theo cây tại $\mathrm F$, pha chọn | dùng mô phỏng trước để chọn mô phỏng sau: cây giữ thống kê và chọn cạnh theo chỉ số | 43 | — | `lec-11-topic-13` | 2,5 |
| 30 | 3 | `L11-3-08` | Ví dụ: một vòng tìm kiếm theo cây tại $\mathrm F$, mở rộng, mô phỏng, cập nhật ngược | ba pha còn lại hoàn tất một vòng; gọi tên chính sách cây | 40 | có sẵn mcts-bon-pha-slide.svg | `lec-11-topic-13` | 2,5 |
| 31 | 3 | `L11-3-09` | Thuật toán tìm kiếm theo cây Monte Carlo với UCT | viết bốn pha thành Thuật toán 11.28 | 54 | — | `lec-11-topic-13` | 2 |
| 32 | 3 | `L11-3-11` | Bài tập: vòng tìm kiếm theo cây tiếp theo | kiểm tra Thuật toán 11.28 ngay sau thuật toán: tính chỉ số UCT với $N(\mathrm F)$ mới và cập nhật ngược đúng cạnh; lời giải trên mặt trang | 43 | — | `lec-11-topic-27` | 2,5 |
| 33 | 3 | `L11-3-10` | Bảo đảm của UCT | kết quả nào còn đúng cho cây: (a) hội tụ tiệm cận ở gốc tới hành động tối ưu của bài toán cắt, cho UCT nguyên bản và mô hình đúng; (b) bài toán cắt lệch bài toán gốc không quá $\gamma^D$ | 52 | MỚI uct-cat-do-sau-slide.svg | `lec-11-topic-14` | 2,5 |
| 34 | 4 | `L11-4-00` | 4. Tối ưu kế hoạch dựa trên đạo hàm | — | dẫn 17 | — | `lec-11-topic-15` | 0,5 |
| 35 | 4 | `L11-4-01` | Ví dụ: xe trên đường ray | đặt vấn đề của mạch: hành động là số thực; kế hoạch $(0;\,0)$ có $J=8$ | 39 | MỚI xe-tren-duong-ray-so-do-slide.svg | `lec-11-topic-15` | 2 |
| 36 | 4 | `L11-4-02` | Bài toán tối ưu kế hoạch | phát biểu bài toán; một bước gradient giảm $J$ từ $8$ xuống $2{,}88$ | 39 | — | `lec-11-topic-15` | 2,5 |
| 37 | 4 | `L11-4-03` | Đạo hàm qua mô hình bằng truy hồi ngược | gradient cho chân trời $h$ bất kỳ bằng một lượt ngược; kiểm lại $(8;\,4)$ | 37 | MỚI truy-hoi-nguoc-slide.svg | `lec-11-topic-16` | 3 |
| 38 | 4 | `L11-4-04` | Thuật toán tối ưu kế hoạch bằng hạ gradient | lặp lượt xuôi–ngược tới kế hoạch tối ưu $(-1{,}2;\,-0{,}4)$, $J^*=2{,}40$ | 41 | MỚI ke-hoach-xe-slide.svg | `lec-11-topic-16` | 2,5 |
| 39 | 4 | `L11-4-08` | Bài tập: kế hoạch hai bước từ $x_0=1$ | kiểm tra cụm gradient ngay sau thuật toán: hai cách tính gradient, một bước hạ gradient, điểm dừng; lời giải trên mặt trang | 45 | — | `lec-11-topic-27` | 2 |
| 40 | 4 | `L11-4-06` | Sai số mô hình tích lũy | mô hình sai làm kế hoạch vòng hở lệch dần: sai số tăng theo cấp số nhân của số bước | 43 | có sẵn sai-so-tich-luy-slide.svg | `lec-11-topic-19` | 2,5 |
| 41 | 4 | `L11-4-05` | Điều khiển dự báo theo chân trời lùi | vòng kín sửa lệch: lập lại kế hoạch từ trạng thái thật mỗi bước, luật $u_t=-0{,}6x_t$ vẫn co trên hệ thật | 42 | MỚI xe-tren-duong-ray-slide.svg | `lec-11-topic-17` | 3 |
| 42 | 5 | `L11-5-00` | 5. Học tăng cường phân cấp | — | dẫn 22 | — | `lec-11-topic-20` | 0,5 |
| 43 | 5 | `L11-5-01` | Ví dụ: hai tùy chọn trên mê cung hai phòng | đặt vấn đề của mạch: lặp giá trị một bước cần hơn sáu lượt quét để giá trị tới $\mathrm A$; hai quyết định thô "đi tới cửa", "đi tới đích" | 39 | MỚI tuy-chon-mui-ten-slide.svg | `lec-11-topic-20` | 2,5 |
| 44 | 5 | `L11-5-02` | Tùy chọn và chính sách phân cấp | gọi tên chính xác hai quyết định thô: tùy chọn, chính sách phân cấp | 44 | — | `lec-11-topic-20` | 2 |
| 45 | 5 | `L11-5-03` | Ví dụ: mô hình của hai tùy chọn | tính mô hình của hai tùy chọn; chạy $\omega_1$ rồi $\omega_2$ từ $\mathrm A$ cho đúng $v_*(\mathrm A)$ | 40 | có sẵn tuy-chon-hai-phong-slide.svg | `lec-11-topic-21` | 2,5 |
| 46 | 5 | `L11-5-04` | Mô hình tùy chọn | phát biểu mô hình của mọi tùy chọn; tổng hệ số chuyển không quá $\gamma$ | 43 | — | `lec-11-topic-21` | 2 |
| 47 | 5 | `L11-5-05` | Phương trình Bellman cho chính sách phân cấp | giá trị của chính sách phân cấp thỏa một phương trình Bellman trên tùy chọn | 36 | — | `lec-11-topic-21` | 2,5 |
| 48 | 5 | `L11-5-06` | Ý tưởng chứng minh: phương trình Bellman cho chính sách phân cấp | vì sao đúng: bốn bước, giả thiết vào ở bước 1 và bước 3 | 43 | MỚI tach-loi-tuc-tai-tau-slide.svg | `lec-11-topic-21` | 2,5 |
| 49 | 5 | `L11-5-07` | Lặp giá trị với tùy chọn | trả lời câu hỏi của mạch bằng lặp giá trị: hai vòng cho $v_*(\mathrm A)$, lặp một bước sau sáu lượt quét mới đạt $0{,}6103$ | 42 | MỚI gia-tri-A-theo-vong-slide.svg | `lec-11-topic-22` | 2,5 |
| 50 | 5 | `L11-5-08` | Q-learning bán-MDP | trả lời câu hỏi của mạch khi không có mô hình tùy chọn: một cập nhật (5.3) đưa giá trị của $\mathrm K$ về $\mathrm B$ qua ba bước gốc, chiết khấu $\gamma^k$ | 50 | MỚI q-learning-ban-mdp-slide.svg | `lec-11-topic-22` | 1,5 |
| 51 | 5 | `L11-5-09` | Bài tập: mô hình tùy chọn khi trượt nhiều hơn | kiểm tra cụm tùy chọn: tính mô hình tùy chọn qua chuỗi hình học và dùng (5.2); lời giải trên mặt trang | 43 | — | `lec-11-topic-27` | 2,5 |
| 52 | 6 | `L11-6-00` | 6. Tổng kết | — | dẫn 16 | — | `lec-11-topic-24` | 0,5 |
| 53 | 6 | `L11-6-01` | Bảng tổng kết | mỗi kết quả chính một hàng, với giả thiết không được bỏ | 78 | — | `lec-11-topic-26` | 1,5 |
| 54 | 6 | `L11-6-02` | So sánh bốn cách dùng mô hình | bốn phương pháp trên cùng tiêu chí: quy tắc cập nhật, dữ liệu, điều kiện dừng | 78 | — | `lec-11-topic-24` | 1,5 |
| 55 | 6 | `L11-6-03` | Vấn đề trung tâm | trả lời hai câu hỏi của câu hỏi trung tâm cho cả bài; mỗi dòng nêu vật so sánh của chính nó | 54 | MỚI cau-truc-chuong-slide.svg | `lec-11-topic-24` | 2,5 |
| 56 | 6 | `L11-6-04` | Bài tập: mô hình đếm và tùy chọn trên mê cung hai phòng | bài tập tổng hợp (NT-RL-9): nối mô hình đếm của mạch 2 với tùy chọn của mạch 5 | 57 | — | `lec-11-topic-27` | 1,5 |
| 57 | 6 | `L11-6-05` | Bài tập: mô hình đếm và tùy chọn trên mê cung hai phòng | lời giải trên mặt trang; câu (d) là kết luận về hai loại sai số | 56 | — | `lec-11-topic-27` | 2 |
| 58 | 6 | `L11-6-06` | Câu hỏi tự kiểm tra | kiểm bốn phân biệt: $q_*$ và $\hat q_*$; hai loại bất định; $q_{\pi_0}$ chính xác và ước lượng; $v_\Omega$ và $v_*$ | 38 | — | `lec-11-topic-24` | 1 |
| 59 | 6 | `L11-6-07` | Bài tập về nhà | xếp bài theo mạch cung cấp kiến thức cuối cùng | 49 | — | `lec-11-topic-27` | 1 |
| 60 | 6 | `L11-6-08` | Tài liệu tham khảo | nguồn của bài | 66 | — | `lec-11-topic-28` | 0,5 |

**Tổng:** 60 trang, 120 phút (P6: 120 trong 150 phút; 30 phút còn lại cho chữa bài tập). Theo mạch: mạch 1 7 trang, 9 phút; mạch 2 13 trang, 30 phút; mạch 3 13 trang, 30 phút; mạch 4 8 trang, 18 phút; mạch 5 10 trang, 21 phút; mạch 6 9 trang, 12 phút.

**Số trang 60 (trần P6; Q15 cho 60 khi có lý do).** So với deck hiện tại (60): mạch 2 bỏ `L11-2-01`, `L11-2-02`, `L11-2-05`, thêm `L11-2-13`, `L11-2-14`, `L11-2-15`; mạch 3 thêm `L11-3-12`; mạch 4 gộp `L11-4-07` vào `L11-4-05`. Mạch 1 giữ hai trang mục tiêu, mạch 5 giữ Bài tập 11.7 (C1). Thứ tự đổi trong mạch: `L11-3-11` ngay sau `L11-3-09`, `L11-4-08` ngay sau `L11-4-04` (cổng 2). Không trang nào chỉ để giữ số trang.

## 4. Mục từng trang

Mỗi mục ghi: tiêu đề; vị trí và bước hành trình (NT8); bước tiến với câu hỏi của mạch (NT29); mặt trang (chuỗi đúng chữ, mỗi gạch một dòng của mặt trang; dòng bắt đầu bằng "|" là hàng bảng; công thức `$$…$$` là KaTeX hiển thị) và số âm tiết; hình; ghi chú diễn giả (ý chính, viết thành câu thường ở deck); nguồn trong ghi chú (số hiệu mới, `note-topic-id`); phút; quyết định so với deck hiện tại.

### Mạch 1. Bài toán lập kế hoạch với mô hình học được (7 trang, 9 phút)

#### `L11-1-01` Lập kế hoạch dựa trên mô hình (bìa)

- **Hành trình (NT8):** ngoài hành trình.
- **Bước tiến (NT29):** — (mạch mở đầu).
- **Mặt trang** (bìa, không thuộc trần):
  - "Một mô hình học từ các bước thật cho phép dùng mỗi bước thật cho nhiều cập nhật."
- **Bố cục, mật độ:** Mặt trang theo NT-RL-8: dòng "Học tăng cường · Bài 11"; `h1` "Lập kế hoạch dựa trên mô hình"; phụ đề "Dyna, tìm kiếm theo cây, tối ưu kế hoạch, tùy chọn"; luận điểm; "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"; "Năm học 2026–2027, học kỳ 1". Không tên giảng viên. Bìa không thuộc trần trang nội dung.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Câu bìa lấy từ câu đầu Tóm tắt chương: Q-learning dùng mỗi mẫu thật một lần rồi bỏ; một mô hình học từ các mẫu thật cho phép dùng lại chúng.
  - Bằng chứng: sau lượt thứ nhất, Dyna-Q với hai cập nhật lập kế hoạch mỗi bước cho $Q(\mathrm F,\rightarrow)=0{,}225$, Q-learning cho $0$; trên mê cung Dyna của Sutton và Barto, 50 cập nhật lập kế hoạch sau mỗi bước thật cần khoảng 3 lượt, không lập kế hoạch cần khoảng 25 lượt.
  - Bài còn trả lời kết quả nào đúng khi mô hình sai: Mệnh đề 11.4, 11.23, 11.24 và Định lý 11.29 đúng cho MDP của mô hình; chỉ Mệnh đề 11.5 và 11.36 đo sai số của mô hình.
  - Q-learning dùng mỗi bước thật cho đúng một cập nhật; mô hình cho phép dùng lại bước đó trong nhiều cập nhật lập kế hoạch.
- **Nguồn:** ghi chú bài giảng Bài 11, Tóm tắt chương, câu đầu; §1.1, §6.2; Sutton và Barto (2018), Ví dụ 8.1, tr. 164; `lec-11-topic-02`.
- **Phút, quyết định:** 0,5; sửa: luận điểm viết lại (VP25, NT11; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-1-02` Tiên quyết và quy ước

- **Hành trình (NT8):** nhắc lại.
- **Bước tiến (NT29):** —.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Nhắc lại:**"
  - "Mô hình (Định nghĩa 01.14): $(s,a)\mapsto(S',R)$ hoặc $\hat p(\cdot,\cdot\mid s,a)$."
  - "Q-learning (Định lý 06.21): $Q_t\to q_*$ hầu chắc chắn khi mọi cặp cập nhật vô hạn lần, bước học Robbins–Monro."
  - "**Giả thiết:** MDP hữu hạn, phần thưởng bị chặn, $\gamma\in[0,1)$."
  - "**Ký hiệu:** $\mathcal S^+$: thêm trạng thái kết thúc."
- **Bố cục, mật độ:** Lặp giá trị (Thuật toán 04.28) nhắc lại tại chỗ dùng ở `L11-5-01`; Hoeffding ở ghi chú diễn giả `L11-3-05`; bài toán chọn lặp lại một bước ở `L11-3-06`; Định lý 03.21 ở `L11-5-05` (NT9 cho phép "Nhắc lại:" ngay trước chỗ dùng). Dòng "Giả thiết:" là giả thiết nền của mọi kết quả ở mạch 2, 3, 5 (C2 đạt theo cổng 2).
- **Trên 40 sau lượt rút chữ (mục 8):** 42: dòng "Nhắc lại:" của Định lý 06.21 giữ đủ giả thiết và loại hội tụ, dòng "Giả thiết:" là giả thiết nền (NT2); $v_*$, $q_*$, $\hat p$, $\hat r$ xuống ghi chú diễn giả.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Định lý 06.21 dùng giả thiết nền của Nhận xét 06.20: MDP hữu hạn, động lực dừng, phần thưởng bị chặn, mẫu có phân phối $p(\cdot,\cdot\mid s,a)$; Robbins–Monro theo cặp là $\sum_t\alpha_t=\infty$, $\sum_t\alpha_t^2<\infty$ (Định nghĩa 06.19).
  - Mọi kết quả của Mục 2, 3, 5 dùng giả thiết nền ở dòng "Ký hiệu:"; trang kết quả chỉ ghi giả thiết riêng.
  - $R_{t+1}$ là phần thưởng của chuyển từ $t$ sang $t+1$; giá trị trạng thái kết thúc bằng $0$ trong hàm thật, bảng và mô hình.
  - Tương ứng với Sutton và Barto: $c_{\mathrm{ucb}}$ là $c$ của (2.10), $\ell(s,a)$ là $\tau$ của Dyna-Q+; với *Học máy thống kê*: $v_\pi$ là $V^\pi$, $p(s'\mid s,a)$ là $T(s,a,s')$.
  - $v_*$, $q_*$ là giá trị tối ưu (Bài 04); $\hat p$, $\hat r$ là mô hình học được, định nghĩa bằng mô hình đếm ở đầu mục 2.
- **Nguồn:** ghi chú bài giảng Bài 11, Kiến thức tiên quyết, Bảng ký hiệu; `lec-11-topic-01`.
- **Phút, quyết định:** 1,5; sửa: bỏ hai mục nhắc lại chỉ dùng ở mạch 3 (chuyển xuống `L11-3-04`); giả thiết nền thành dòng "Giả thiết:" riêng (cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-1-03` Mục tiêu học tập

- **Hành trình (NT8):** mục tiêu.
- **Bước tiến (NT29):** —.
- **Mặt trang** (85 âm tiết, trần 80):
  - "Phân biệt mô hình phân phối với mô hình mẫu, lập kế hoạch nền với lập kế hoạch tại thời điểm quyết định; tính mô hình đếm và độ lệch chuẩn của xác suất ước lượng; tách hai loại bất định."
  - "Tính tay một bước thật của Dyna-Q; nêu điều kiện hội tụ của Q-planning; giải thích vì sao mô hình sai cần thưởng thăm dò."
  - "So sánh cập nhật kỳ vọng với cập nhật mẫu khi ngân sách nhỏ hơn hệ số phân nhánh."
- **Bố cục, mật độ:** Ngoại lệ mật độ có lý do (mục 8): 85/80 = 1,06 lần trần. Câu chữ ngắn nhất còn giữ đủ động từ và đối tượng của từng mục tiêu (NT11; cổng 2, `cong-sb2/muc-tieu3.txt`); rút thêm phải bỏ đối tượng. Danh sách đánh số 1–3, trang sau tiếp số (`<ol start="4">`).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Sản phẩm kiểm được: mục tiêu 1, độ lệch chuẩn $\sqrt{0{,}16/C}$ tại $C=2$, $5$, $50$ cho $0{,}2828$, $0{,}1789$, $0{,}0566$; mục tiêu 2, $Q(\mathrm F,\rightarrow)=0{,}225$ sau lượt thứ nhất của Dyna-Q, gồm cập nhật trực tiếp, cập nhật mô hình và hai cập nhật lập kế hoạch; mục tiêu 3, $b=100$, $k=10$ cho sai số $0{,}3146$ với một phần mười chi phí.
- **Nguồn:** ghi chú bài giảng Bài 11, Mục tiêu học tập 1–3; `lec-11-topic-01`.
- **Phút, quyết định:** 1,5; sửa: mục tiêu 1–3 (C1: hai trang mục tiêu).

#### `L11-1-04` Mục tiêu học tập

- **Hành trình (NT8):** mục tiêu.
- **Bước tiến (NT29):** —.
- **Mặt trang** (94 âm tiết, trần 80):
  - "Phát biểu tính chất cải thiện của rollout; tính số mô phỏng cần thiết, chỉ số cận tin cậy trên; chạy một vòng tìm kiếm theo cây."
  - "Tính gradient qua mô hình bằng truy hồi ngược; chạy một bước hạ gradient, một vòng entropy chéo; mô tả điều khiển dự báo, sai số tích lũy."
  - "Định nghĩa tùy chọn; tính mô hình tùy chọn; viết phương trình Bellman phân cấp; chạy lặp giá trị, Q-learning với tùy chọn."
  - "Với một bài toán, chọn cách dùng mô hình và kiểm giả thiết của bảo đảm."
- **Bố cục, mật độ:** Ngoại lệ mật độ có lý do (mục 8): 94/80 = 1,18 lần trần, cùng lý do `L11-1-03`. Mục tiêu 6 viết "phương trình Bellman phân cấp" thay "bán-MDP" để chữ viết tắt không lên mặt trang trước tên đầy đủ (VP3; cổng 2).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Mục tiêu 4: $m=70$ mô phỏng mỗi hành động, chỉ số cận tin cậy trên $1{,}4481$, chỉ số UCT $1{,}7558$; mục tiêu 5: gradient $(8;\,4)$ tính hai cách, $J$ từ $8$ xuống $2{,}88$, luật $u=-0{,}6x$, chặn sai số tích lũy; một vòng entropy chéo là Ví dụ 11.20 của ghi chú bài giảng.
  - Mục tiêu 6: thừa số $\rho=0{,}8780$, $V_2(\mathrm A)=0{,}6604$; mục tiêu 7: Bài tập 11.9–11.11.
- **Nguồn:** ghi chú bài giảng Bài 11, Mục tiêu học tập 4–7; `lec-11-topic-01`.
- **Phút, quyết định:** 1,5; sửa: mục tiêu 4–7 (C1).

#### `L11-1-05` Nội dung

- **Hành trình (NT8):** tổng quan.
- **Bước tiến (NT29):** —.
- **Mặt trang** (52 âm tiết, trần 80):
  - "Bài toán lập kế hoạch với mô hình học được"
  - "Tính bất định của môi trường và lập kế hoạch nền"
  - "Tìm kiếm theo cây Monte Carlo"
  - "Tối ưu kế hoạch dựa trên đạo hàm"
  - "Học tăng cường phân cấp"
  - "Tổng kết"
  - "Đọc trước: Sutton và Barto (2018), Chương 8, §2.7, §17.2."
- **Bố cục, mật độ:** Sáu mục đánh số, liên kết `#/1` … `#/6`, tên trùng `h2` của trang tiêu đề mạch (NT11); dòng "Đọc trước".
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bốn mạch nội dung là bốn cách dùng mô hình: cập nhật bảng giá trị cho nhiều trạng thái trong lúc hành động (mạch 2); thử trước các hành động từ trạng thái đang đứng, với hành động rời rạc (mạch 3) hoặc số thực (mạch 4); gộp nhiều bước thành một quyết định (mạch 5). Mạch 6 so bốn cách trên cùng tiêu chí.
- **Nguồn:** ghi chú bài giảng Bài 11, §1.2, §6.1; `lec-11-topic-03`.
- **Phút, quyết định:** 0,5; giữ.

#### `L11-1-06` Ví dụ: mê cung hai phòng

- **Hành trình (NT8):** vấn đề (ví dụ cụ thể, NT14).
- **Bước tiến (NT29):** đặt môi trường xuyên suốt và giới hạn cụ thể của Q-learning (bốn mẫu bị bỏ), là vấn đề mà câu hỏi trung tâm và mạch 2 nhận.
- **Mặt trang** (36 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Ví dụ 11.1.** Mê cung hai phòng (hình): đi đúng với xác suất $0{,}8$, trượt (ở yên) với xác suất $0{,}2$; $+1$ khi vào $\mathrm Z$; $\gamma=0{,}9$."
  - "Lượt thứ nhất: $\mathrm A\to\mathrm A\to\mathrm B\to\mathrm F\to\mathrm K\to\mathrm Z$."
  - "Q-learning ($Q\equiv0$, $\alpha=0{,}5$) chỉ đổi $Q(\mathrm K,\rightarrow)$ thành $0{,}5$."
  - "Bốn bước thật đầu không đổi ô nào."
- **Bố cục, mật độ:** Ba dòng (P5: tối đa bốn). Số $v_*$ trên hình mà trang sau dùng ($v_*(\mathrm F)=0{,}8566$, $v_*(\mathrm A)=0{,}6604$) được nêu lại trong chữ của các trang đó (`L11-2-13`, `L11-3-01`, `L11-5-01`; NT25).
- **Hình:** có sẵn `me-cung-hai-phong-slide.svg` (cột phải, `.grid2`).
- **Ghi chú diễn giả:**
  - Năm mẫu chuyển: $(\mathrm A,\rightarrow,0,\mathrm A)$, $(\mathrm A,\rightarrow,0,\mathrm B)$, $(\mathrm B,\downarrow,0,\mathrm F)$, $(\mathrm F,\rightarrow,0,\mathrm K)$, $(\mathrm K,\rightarrow,+1,\mathrm Z)$; bốn mục tiêu đầu bằng $0$, mục tiêu thứ năm bằng $1$ vì $\mathrm Z$ kết thúc.
  - Giá trị tối ưu theo khoảng cách $d$ tới $\mathrm Z$: $0{,}9756$; $0{,}8566$; $0{,}7522$; $0{,}6604$, mỗi bước nhân $0{,}72/0{,}82$.
  - Bốn mẫu kia cho biết "$\mathrm B$ dẫn tới $\mathrm F$", "$\mathrm F$ dẫn tới $\mathrm K$", nhưng giá trị của $\mathrm K$ chỉ lan về $\mathrm F$ khi tác tử đi qua $\mathrm F$ ở lượt sau.
  - Các phương pháp của bài cùng dòng "mô hình → kinh nghiệm mô phỏng → cập nhật → giá trị → chính sách"; tối ưu bằng đạo hàm bỏ khâu giá trị.
  - Bước $\mathrm A\to\mathrm A$ của lượt là một lần trượt.
- **Nguồn:** ghi chú bài giảng Bài 11, §1.1 (Ví dụ 11.1, lượt thứ nhất), §1.2; Sutton và Barto (2018), §8.1, tr. 160; `lec-11-topic-02`.
- **Phút, quyết định:** 2; sửa: tiêu đề "Ví dụ: mê cung hai phòng" thay "Ngữ cảnh" (NT16, NT23; cổng 2); dòng 3 không dùng "mẫu" chưa giải nghĩa (VP25); câu "khung chung" xuống ghi chú diễn giả; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-1-07` Vấn đề trung tâm

- **Hành trình (NT8):** vấn đề.
- **Bước tiến (NT29):** câu hỏi trung tâm.
- **Mặt trang** (61 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi:** tác tử đi ít bước thật và học mô hình từ các bước đó. Sau mỗi bước thật, tác tử cập nhật giá trị hoặc chạy mô phỏng trên mô hình. Dùng mô hình thế nào để chọn hành động tốt hơn Q-learning (Bài 06) sau cùng số bước thật? Khi mô hình sai, kết quả nào còn đúng?"
- **Bố cục, mật độ:** Một hộp "Câu hỏi:" duy nhất (NT11). Hai ngoại lệ cùng một lý do (mục 8): 61 âm tiết (trần 60) và hộp bốn câu (NT17: ≤ 2 câu một hộp), vì hộp giữ nguyên câu chữ ghi chú §1.1 (NT11 thắng NT17). G1 không nhận (điều phối viên 2026-11-20): ghi chú không sửa, ngoại lệ giữ.
- **Trên 40 sau lượt rút chữ (mục 8):** 61, ngoại lệ vượt trần 60 (1,02 lần): hộp giữ nguyên câu chữ ghi chú §1.1 (NT11); điều phối viên không nhận G1 (2026-11-20), ghi chú không sửa.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Lập kế hoạch nền: Q-planning hội tụ tới $\hat q_*$ của mô hình; Dyna-Q cho $Q(\mathrm F,\rightarrow)=0{,}225$ sau lượt thứ nhất, Q-learning cho $0$.
  - Tại thời điểm quyết định: rollout đưa giá trị tại $\mathrm F$ từ $0{,}2016$ lên $0{,}8566$; $m=70$ mô phỏng giữ xác suất xếp $\downarrow$ trên $\rightarrow$ không quá $0{,}0496$.
  - Hành động số thực: một bước hạ gradient giảm chi phí từ $8$ xuống $2{,}88$; với hệ thật $1{,}2x+u$, điều khiển dự báo vẫn co hệ số $0{,}6$.
  - Tùy chọn: hai vòng cho $v_*(\mathrm A)=0{,}6604$, sáu lượt quét một bước mới đạt $0{,}6103$.
  - Khi mô hình sai: Mệnh đề 11.4, 11.23, 11.24 và Định lý 11.29 đúng cho MDP của mô hình, không cho môi trường thật; chỉ Mệnh đề 11.5 và 11.36 đo sai số của mô hình.
- **Nguồn:** ghi chú bài giảng Bài 11, §1.1, §6.2; `lec-11-topic-02`.
- **Phút, quyết định:** 1,5; giữ (câu chữ đã trùng ghi chú §1.1 sau đợt VP25).

### Mạch 2. Tính bất định của môi trường và lập kế hoạch nền (13 trang, 30 phút)

#### `L11-2-00` 2. Tính bất định của môi trường và lập kế hoạch nền (trang tiêu đề mạch), điểm vào mạch 2

- **Hành trình (NT8):** —.
- **Bước tiến (NT29):** —.
- **Mặt trang:**
  - `h2`: "2. Tính bất định của môi trường và lập kế hoạch nền" (`span.strand-number` "2.").
  - `p.strand-lead`: "Một mô hình ghi các bước đã đi cho phép cập nhật giá trị nhiều lần hơn số bước thật." (20 âm tiết).
  - `p.strand-keys`: "mô hình đếm · Q-planning · bất định nhận thức · Dyna-Q · cập nhật mẫu".
- **Bố cục, mật độ:** `h2`, dòng dẫn, `strand-keys` như mục 2.
- **Hình:** — (NT12).
- **Ghi chú diễn giả:**
  - Ví dụ mê cung cho lượt thứ nhất: Q-learning chỉ đổi $Q(\mathrm K,\rightarrow)$, bốn bước thật kia không đổi ô nào.
  - Tác tử ghi các bước thành mô hình đếm, cập nhật bảng $Q$ trên mẫu do mô hình trả, đo độ lệch của mô hình, xen các cập nhật đó vào từng bước thật bằng Dyna-Q, sửa mô hình khi môi trường đổi, và so hai cách hỏi mô hình.
  - Giới hạn còn lại: lập kế hoạch nền tốn phép tính cho cả các ô ngoài đường đi.
- **Nguồn:** ghi chú bài giảng Bài 11, §2; §1.2, đoạn cuối; `lec-11-topic-05`.
- **Phút, quyết định:** 0,5; sửa: dòng dẫn mới, `strand-keys` mới.

#### `L11-2-03` Mô hình đếm

- **Hành trình (NT8):** vấn đề → ví dụ (Ví dụ 11.2) → định nghĩa (Định nghĩa 11.1).
- **Bước tiến (NT29):** (2a): ghi năm bước thật thành mô hình đếm $\hat p$, $\hat r$; mô hình biết $\mathrm F$ dẫn tới $\mathrm K$ nhưng bảng $Q$ chưa dùng điều đó, nên cần (2b).
- **Mặt trang** (39 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Tác tử ghi năm bước $(S,A,R,S')$ của lượt thứ nhất theo cặp $(S,A)$ để dùng lại."
  - "**Ví dụ 11.2** (hình): $C(\mathrm A,\rightarrow)=2$, $\hat p(\mathrm B\mid\mathrm A,\rightarrow)=\hat p(\mathrm A\mid\mathrm A,\rightarrow)=1/2$; ba cặp kia có $C=1$, $\hat p=1$."
  - "**Định nghĩa 11.1.** Mô hình đếm (count-based model, maximum-likelihood model), với $C(s,a)\ge1$ lần thử $(s,a)$, trong đó $C(s,a,s')$ lần tới $s'$:"
  - "$$\hat p(s'\mid s,a)=\frac{C(s,a,s')}{C(s,a)},\qquad\hat r(s,a)=\frac1{C(s,a)}\sum_{i=1}^{C(s,a)}R^{(i)}(s,a).$$"
- **Bố cục, mật độ:** Dòng 1 là câu vấn đề của mạch (NT13), nêu năm bước $(S,A,R,S')$ bằng ký hiệu (VP25: "mẫu" được giải nghĩa tại chỗ). Phân rã (2a)–(2f) của câu hỏi mạch nằm ở bảng mạch và cột "Bước tiến"; mặt trang không liệt kê sáu câu con (mật độ), mỗi trang mở bằng câu vấn đề của câu con của nó. "Trực quan." của ghi chú do hình H1 đảm nhận, ghi chú diễn giả nói thành lời.
- **Hình:** MỚI H1 `bang-dem-luot-mot-slide.svg` (cột trái).
- **Ghi chú diễn giả:**
  - Một cách trực quan, tác tử đếm mỗi cặp đã thử dẫn tới đâu, bao nhiêu lần, rồi dùng tần suất thay xác suất chuyển.
  - Bảng đếm có $2+1+1+1=5$ lần thử; $\hat r(\mathrm K,\rightarrow)=1$; cặp có $C=0$ chưa có mô hình.
  - Mô hình đếm là MDP thực nghiệm của Mệnh đề 05.34, đếm theo cặp thay vì theo trạng thái.
  - Nhầm lẫn thường gặp: đồng nhất mô hình với môi trường; ở đây $\hat p(\mathrm B\mid\mathrm A,\rightarrow)=0{,}5$, còn $p=0{,}8$.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.1 (Ví dụ 11.2, Định nghĩa 11.1); Sutton và Barto (2018), §8.4, tr. 170; `lec-11-topic-05`.
- **Phút, quyết định:** 2,5; sửa: bỏ nửa sau (hai loại bất định, Mệnh đề 11.5) sang `L11-2-04`, nơi câu hỏi "mô hình sai đến đâu" đã nảy ra; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-06` Q-planning

- **Hành trình (NT8):** vấn đề (NT-RL-3) → ví dụ tính tay (Ví dụ 11.3) → thuật toán (Thuật toán 11.3, gọn); trực quan ở ghi chú diễn giả và hình.
- **Bước tiến (NT29):** (2b), nửa đầu: cập nhật $Q$ trên mẫu do mô hình trả, không cần bước thật mới, $Q(\mathrm F,\rightarrow)$ từ $0$ lên $0{,}225$; còn câu hỏi lặp mãi thì dừng ở đâu.
- **Mặt trang** (37 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Mô hình có $\hat p(\mathrm K\mid\mathrm F,\rightarrow)=1$, nhưng $Q(\mathrm F,\rightarrow)$ vẫn bằng $0$."
  - "**Ví dụ 11.3.** $\alpha=0{,}5$, $\gamma=0{,}9$:"
  - | cặp | mục tiêu | sai lệch | giá trị mới |
  - | $(\mathrm F,\rightarrow)$, mẫu $(0,\mathrm K)$ | $0+0{,}9\cdot0{,}5=0{,}45$ | $0{,}45$ | $0{,}225$ |
  - "**Thuật toán 11.3.** Lặp: chọn ngẫu nhiên một cặp $(S,A)$; mô hình mẫu (sample model) trả $(R,S')$; cập nhật $Q(S,A)$ như Q-learning."
- **Bố cục, mật độ:** Bảng khuôn T1 một hàng (mục 6), dữ kiện $\alpha$, $\gamma$ ở dòng ví dụ (NT23). NT-RL-2: lượt tính tay đứng trước dòng thuật toán trên cùng trang. Dòng thuật toán là phát biểu gọn của Thuật toán 11.3; đầu vào, đầu ra, tham số ở ghi chú diễn giả.
- **Hình:** MỚI H2 `q-planning-mot-buoc-slide.svg` (cột trái).
- **Ghi chú diễn giả:**
  - Về mặt ý tưởng, quy tắc của Q-learning chỉ cần một mẫu $(s,a,R,S')$, không hỏi mẫu đến từ đâu.
  - Mô hình mẫu nhận $(s,a)$ và trả một cặp $(R,S')$ rút theo $\hat p$, độc lập giữa các lần gọi; với mô hình đếm, đó là rút đều một lần thử cũ. Mẫu do mô hình sinh gọi là kinh nghiệm mô phỏng (simulated experience).
  - Với $\alpha=0{,}5$, giá trị mới là trung bình của $Q$ cũ và mục tiêu: $(0+0{,}45)/2=0{,}225$.
  - Thuật toán cần mô hình xác định ở mọi cặp hợp lệ, $\gamma$, lịch bước học, ngân sách số cập nhật; mỗi bước tốn một lần gọi mô hình và $O(\max_s\lvert\mathcal A(s)\rvert)$ phép so sánh.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.2 (Ví dụ 11.3, Định nghĩa 11.2, Thuật toán 11.3); Sutton và Barto (2018), §8.1, tr. 161; `lec-11-topic-04`.
- **Phút, quyết định:** 3; sửa: tách Mệnh đề 11.4 sang trang mới `L11-2-13`; mô hình mẫu định nghĩa tại chỗ dùng (vế mô hình mẫu của Định nghĩa 11.2) thay vì ở trang đầu mạch; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-13` Hội tụ của Q-planning

- **Hành trình (NT8):** phát biểu (kết quả phụ) → ứng dụng trên mê cung.
- **Bước tiến (NT29):** (2b), nửa sau: Q-planning hội tụ tới $\hat q_*$ của mô hình, không tới $q_*$; khoảng cách đến từ $\hat p\ne p$, nên cần (2c).
- **Mặt trang** (49 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Mệnh đề 11.4.** **Giả thiết:**"
    - "mô hình mẫu cố định, xác định ở mọi cặp;" (gạch con)
    - "mọi cặp chọn vô hạn lần, bước học Robbins–Monro." (gạch con)
  - "**Bảo đảm:** $Q\to\hat q_*$ hầu chắc chắn; $\hat q_*$: giá trị tối ưu của MDP có động lực $\hat p$."
  - "**Diễn giải:** với mô hình coi mọi bước là đi đúng, $\max_a\hat q_*(\mathrm A,a)=0{,}9^3=0{,}729\ne v_*(\mathrm A)=0{,}6604$."
- **Bố cục, mật độ:** Kết quả giữ đủ giả thiết (NT2), giả thiết thành hai gạch con để mỗi gạch ≤ 2 dòng hiển thị ở cột hẹp. "Diễn giải:" gọi tên mô hình bằng tính chất ("coi mọi bước là đi đúng"), không dùng "mô hình không trượt" chưa có tại chỗ (VP25, NT9; cổng 2). Nhãn H3 sửa theo. "Chứng minh." ở ghi chú diễn giả (kết quả phụ, NT6).
- **Trên 40 sau lượt rút chữ (mục 8):** 49: Mệnh đề 11.4 giữ đủ bốn giả thiết, loại hội tụ và định nghĩa $\hat q_*$ (NT2); "Diễn giải:" gọi tên mô hình đầy đủ (kiểm lại).
- **Hình:** MỚI H3 `hai-gioi-han-slide.svg`.
- **Ghi chú diễn giả:**
  - Chứng minh: MDP của mô hình thỏa giả thiết nền của Nhận xét 06.20; mẫu có phân phối $\hat p$; chứng minh của Định lý 06.21 không dùng việc các cặp nối thành quỹ đạo.
  - Bỏ "xác định ở mọi cặp": $Q(\mathrm C,\cdot)$ giữ giá trị khởi tạo. Bỏ "mô hình cố định": không có $\hat q_*$ duy nhất.
  - Con số $0{,}729$: mô hình lưu kết cục gần nhất, coi mọi bước trên đường ngắn nhất là đi đúng, cho giá trị $\gamma^{d-1}$ (Tình huống 11.2).
  - Mệnh đề không chặn khoảng cách giữa $\hat q_*$ và $q_*$; khoảng cách đó đến từ độ lệch của $\hat p$, nên câu hỏi kế tiếp là $\hat p$ lệch $p$ bao nhiêu.
  - Lượng từ đầy đủ của giả thiết: mỗi cặp hợp lệ được chọn vô hạn lần, hầu chắc chắn; bước học thỏa Robbins–Monro theo cặp.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.2 (Mệnh đề 11.4 và đoạn sau), Tình huống 11.2; Bertsekas và Tsitsiklis (1996), §5.6; `lec-11-topic-04`.
- **Phút, quyết định:** 2,5; thêm (tách từ `L11-2-06`); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-04` Bất định ngẫu nhiên và bất định nhận thức

- **Hành trình (NT8):** vấn đề → phát biểu (Mệnh đề 11.5) → định nghĩa (Định nghĩa 11.6) → ví dụ trên hình (Ví dụ 11.4).
- **Bước tiến (NT29):** (2c): $\hat q_*$ lệch $q_*$ vì $\hat p$ lệch $p$ với độ lệch chuẩn $\sqrt{p(1-p)/C}$; chỉ bước thật mới thu hẹp độ lệch, nên cần (2d).
- **Mặt trang** (38 âm tiết; mục tiêu ≤ 40, trần 60):
  - "$\hat q_*\ne q_*$ vì $\hat p(\mathrm B\mid\mathrm A,\rightarrow)=0{,}5$, còn $p=0{,}8$."
  - "**Mệnh đề 11.5.** **Giả thiết:** $C$ chọn trước khi thử; lần thử độc lập, cùng phân phối. **Kết luận:** $\mathbb E\hat p=p$, $\operatorname{Var}\hat p=p(1-p)/C$."
  - "**Định nghĩa 11.6.**"
  - "Bất định ngẫu nhiên (aleatoric uncertainty): $p(1-p)$, không đổi theo $C$."
  - "Bất định nhận thức (epistemic uncertainty): $\operatorname{Var}\hat p=p(1-p)/C$."
- **Bố cục, mật độ:** Dòng 1 là câu nối từ `L11-2-13` ($\hat q_*\ne q_*$) và câu vấn đề của (2c) (NT13). Thứ tự mệnh đề, ví dụ (trên hình), định nghĩa theo ghi chú §2.3 (NT2). "Trực quan." của ghi chú ở ghi chú diễn giả và hình.
- **Hình:** MỚI H4 `hai-loai-bat-dinh-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Một cách trực quan, trượt là thuộc tính của môi trường, còn sai lệch giữa $\hat p$ và $p$ do ít dữ liệu và thu hẹp khi số lần thử tăng.
  - Chứng minh: $C(s,a,s')$ là tổng của $C$ biến Bernoulli độc lập tham số $p$.
  - Ví dụ 11.4 tại $(\mathrm F,\rightarrow)$, $p=0{,}8$: $\sqrt{0{,}16/C}$ bằng $0{,}2828$, $0{,}1789$, $0{,}0566$ tại $C=2$, $5$, $50$.
  - Giả thiết "$C$ chọn trước" không bỏ được: thử tới lần trượt đầu tiên rồi dừng cho $\mathbb E\hat p=0{,}5976$.
  - Tập mô hình (Nhận xét 11.7, Ví dụ 11.5): ba mô hình lấy lại mẫu cho $0$, $0{,}5$, $1$, độ lệch chuẩn $0{,}4082$; ở cặp một mẫu độ phân tán bằng $0$. Bài tập 11.2 là bài về nhà của cụm này.
  - Độ lệch chỉ giảm khi có thêm bước thật, nên mô hình phải học tiếp trong lúc tác tử đi.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.3 (Mệnh đề 11.5, Ví dụ 11.4, Định nghĩa 11.6, Ví dụ 11.5, Nhận xét 11.7); Chua và cộng sự (2018), §4; `lec-11-topic-06`.
- **Phút, quyết định:** 2,5; sửa: bỏ dòng "Lưu ý:" về tập mô hình (khái niệm chưa định nghĩa trên mặt trang) xuống ghi chú diễn giả; bảng độ lệch chuẩn thay bằng đồ thị; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-07` Ví dụ: lượt thứ nhất của Dyna-Q

- **Hành trình (NT8):** vấn đề (giới hạn của Q-planning, NT-RL-3) → trực quan (hình H5) → ví dụ tính tay (Ví dụ 11.6, NT-RL-2).
- **Bước tiến (NT29):** (2d): mô hình chỉ có ở các cặp đã thử và đổi theo bước thật, nên tác tử xen $n$ cập nhật lập kế hoạch vào sau mỗi bước thật; sau một lượt $Q(\mathrm F,\rightarrow)=0{,}225$, Q-learning cho $0$.
- **Mặt trang** (44 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Q-planning cần mô hình ở mọi cặp, nhưng mô hình chỉ có bốn cặp."
  - "**Ví dụ 11.6** (hình): $n=2$ cập nhật lập kế hoạch, $Q\equiv0$, $\alpha=0{,}5$, $\gamma=0{,}9$. Bước thứ năm:"
  - | cặp | mục tiêu | sai lệch | giá trị mới |
  - | $(\mathrm K,\rightarrow)$ trực tiếp | $1$ | $1$ | $0{,}5$ |
  - | $(\mathrm F,\rightarrow)$ kế hoạch | $0{,}45$ | $0{,}45$ | $0{,}225$ |
  - | $(\mathrm K,\rightarrow)$ kế hoạch | $1$ | $0{,}5$ | $0{,}75$ |
  - "**Diễn giải:** Q-learning ($n=0$) cho $Q(\mathrm F,\rightarrow)=0$."
- **Bố cục, mật độ:** Bảng khuôn T1 ba hàng (mục 6). Câu "sau mỗi bước thật thêm $n$ cập nhật" do hình H5 và dữ kiện "$n=2$ cập nhật lập kế hoạch" đảm nhận.
- **Trên 40 sau lượt rút chữ (mục 8):** 44: "mô hình ở mọi cặp" giữ cho rõ nghĩa (kiểm lại); dữ kiện ví dụ và bảng khuôn T1 (NT23); câu giới hạn của Q-planning (NT-RL-3).
- **Hình:** MỚI H5 `dong-thoi-gian-dyna-slide.svg` (dải ngang trên bảng).
- **Ghi chú diễn giả:**
  - Lượt thật $\mathrm A\to\mathrm A\to\mathrm B\to\mathrm F\to\mathrm K\to\mathrm Z$; bốn bước đầu cho mục tiêu $0$; mô hình ghi $(\mathrm A,\rightarrow)\mapsto(0,\mathrm A)$ rồi ghi đè thành $(0,\mathrm B)$.
  - Ở lượt này, mô hình đếm cho cùng hai cập nhật lập kế hoạch, vì $(\mathrm F,\rightarrow)$ và $(\mathrm K,\rightarrow)$ mỗi cặp chỉ có một lần thử.
  - Đảo thứ tự hai cập nhật lập kế hoạch cho $0{,}3375$; quét ưu tiên (nội dung đọc thêm của ghi chú) chọn thứ tự đó có chủ đích.
  - Trên mê cung của Sutton và Barto với $n=50$, chính sách tham lam đã phủ phần lớn mê cung ở giữa lượt thứ hai.
  - Sau lượt thứ nhất, mô hình chỉ có bốn cặp đã thử và còn đổi sau mỗi bước thật. Q-planning chọn ngẫu nhiên trong mọi cặp, nên không chạy được trên mô hình này. Dyna-Q xen $n$ cập nhật lập kế hoạch vào sau mỗi bước thật.
  - Mô hình lưu kết cục gần nhất của mỗi cặp.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.4 (Ví dụ 11.6), §2.7 (Nhận xét 11.18); Sutton và Barto (2018), Hình 8.3, tr. 165; `lec-11-topic-07`.
- **Phút, quyết định:** 3; sửa: dòng 1 nêu giới hạn của Q-planning như câu mở ghi chú §2.4 (NT-RL-3; cổng 2); "Trực quan." mô tả dòng thời gian bằng lời thay bằng hình; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-08` Thuật toán Dyna-Q

- **Hành trình (NT8):** thuật toán (sau lượt tính tay của trang trước, NT-RL-2) → định nghĩa gọn (Định nghĩa 11.9).
- **Bước tiến (NT29):** (2d): viết lượt tính tay thành Thuật toán 11.8; bước (f) là lập kế hoạch nền.
- **Mặt trang** (53 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Thuật toán 11.8.** **Đầu vào:** môi trường tất định, $\alpha$, $\varepsilon$, $n$. **Đầu ra:** $Q$, $\mathrm{Model}$."
  - "Mỗi bước thật $(S,A,R,S')$, $A$ $\varepsilon$-tham lam theo $Q$:"
  - "(d) $Q(S,A)\leftarrow Q(S,A)+\alpha[R+\gamma\max_{a'}Q(S',a')-Q(S,A)]$;"
  - "(e) $\mathrm{Model}(S,A)\leftarrow(R,S')$;"
  - "(f) $n$ lần: chọn ngẫu nhiên cặp đã thử $(\tilde S,\tilde A)$, $(\tilde R,\tilde S')\leftarrow\mathrm{Model}(\tilde S,\tilde A)$, cập nhật như (d)."
  - "Bước (f) là lập kế hoạch nền (background planning): cải thiện giá trị nhiều trạng thái trước khi tác tử gặp chúng."
- **Bố cục, mật độ:** Trang thuật toán: giữ đủ đầu vào, đầu ra, thứ tự (d)–(f) (GC-RL-7). Công thức (d) là KaTeX **trong dòng** để trang đúng sáu dòng (`LINES6`; cổng 2); nếu tràn ở 390 px thì gộp dòng "Mỗi bước thật …" vào dòng Thuật toán rồi mới đưa (d) thành công thức hiển thị.
- **Trên 40 sau lượt rút chữ (mục 8):** 53, trang thuật toán (trần 80 theo giao việc): đủ đầu vào, đầu ra, (d)–(f) với "chọn ngẫu nhiên" của bước (f), và Định nghĩa 11.9 (GC-RL-7).
- **Hình:** có sẵn `kien-truc-dyna-slide.svg` (cột phải; xem mục 7.2).
- **Ghi chú diễn giả:**
  - Tên ba bước: (d) học tăng cường trực tiếp (direct reinforcement learning), (e) học mô hình (model learning), (f) điều khiển tìm kiếm (search control), tức việc chọn cặp, cùng một lần Q-planning; nhãn "điều khiển tìm kiếm" trên hình là bước chọn cặp này.
  - Chi phí mỗi bước thật $O((n+1)\max_s\lvert\mathcal A(s)\rvert)$.
  - Nhận xét 11.10: (f) chỉ chọn cặp đã thử và mô hình đổi sau mỗi bước thật, nên Mệnh đề 11.4 không áp dụng.
  - Mê cung có trượt vi phạm giả thiết tất định: mô hình lưu kết cục gần nhất cho $0{,}729$ tại $\mathrm A$ thay vì $0{,}6604$ (Tình huống 11.2); với môi trường ngẫu nhiên, (e) cập nhật bảng đếm và (f) rút theo $\hat p$.
  - Lập kế hoạch nền cập nhật $Q(\mathrm F,\rightarrow)$ khi tác tử đang ở $\mathrm A$; Q-planning cũng là lập kế hoạch nền.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.4 (Thuật toán 11.8, Định nghĩa 11.9, Nhận xét 11.10), Tình huống 11.2; Sutton và Barto (2018), §8.2, Hình 8.1–8.2, tr. 163–165; `lec-11-topic-07`.
- **Phút, quyết định:** 2,5; sửa: thêm vế "lập kế hoạch nền" của Định nghĩa 11.9 (chuyển từ trang đầu mạch cũ); bỏ dòng "Lưu ý:" (lời giải `L11-2-12` nêu cùng ý); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-11` Bài tập: bước thật đầu của lượt thứ hai

- **Hành trình (NT8):** kiểm tra (bài tập, đề).
- **Bước tiến (NT29):** (2d), kiểm tra: thứ tự (d), (e), (f) và giả thiết của Mệnh đề 11.4 trên một thuật toán cụ thể.
- **Mặt trang** (55 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi (Bài tập 11.4):** sau Ví dụ 11.6, $Q(\mathrm K,\rightarrow)=0{,}75$, $Q(\mathrm F,\rightarrow)=0{,}225$, ô khác bằng $0$; $\alpha=0{,}5$, $\gamma=0{,}9$, $n=2$."
  - "Mô hình: $(\mathrm A,\rightarrow)\mapsto(0,\mathrm B)$, $(\mathrm B,\downarrow)\mapsto(0,\mathrm F)$, $(\mathrm F,\rightarrow)\mapsto(0,\mathrm K)$, $(\mathrm K,\rightarrow)\mapsto(+1,\mathrm Z)$."
  - "Bước thật là $(\mathrm A,\rightarrow,0,\mathrm B)$; bước chọn cặp lấy $(\mathrm F,\rightarrow)$ rồi $(\mathrm B,\downarrow)$."
  - "(a) Tính các ô thay đổi."
  - "(b) Nêu điều kiện để Q-planning trên một mô hình hội tụ tới $\hat q_*$, và giải thích vì sao Dyna-Q trong bài này không thỏa điều kiện đó."
- **Bố cục, mật độ:** Đề Bài tập 11.4 giữ câu chữ (NT24), câu (b) một câu (kiểm lại cổng 2).
- **Trên 40 sau lượt rút chữ (mục 8):** 55, đề bài tập: giữ câu chữ đề Bài tập 11.4 (NT24).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài tập kiểm việc thực hiện đúng thứ tự (d), (e), (f) của Dyna-Q và việc kiểm giả thiết của Mệnh đề 11.4 trên một thuật toán cụ thể.
  - Gợi ý: ghi mục tiêu, sai lệch, giá trị mới cho từng cập nhật theo thứ tự; câu (b) dùng Mệnh đề 11.4.
  - Bước (e) ghi lại $(\mathrm A,\rightarrow)\mapsto(0,\mathrm B)$, không đổi mô hình; cập nhật lập kế hoạch thứ hai dùng $Q(\mathrm F,\rightarrow)$ vừa tính.
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập 11.4; `lec-11-topic-27`.
- **Phút, quyết định:** 1,5; giữ (đổi số: Ví dụ 11.6, Mệnh đề 11.4); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-12` Bài tập: bước thật đầu của lượt thứ hai

- **Hành trình (NT8):** kiểm tra (lời giải).
- **Bước tiến (NT29):** (2d), kiểm tra: lời giải trên mặt trang; Dyna-Q nằm ngoài giả thiết của Mệnh đề 11.4, nên không có bảo đảm hội tụ của Q-planning.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Lời giải:**"
  - | cặp | mục tiêu | sai lệch | giá trị mới |
  - | $(\mathrm A,\rightarrow)$ trực tiếp | $0{,}9\max_aQ(\mathrm B,a)=0$ | $0$ | $0$ |
  - | $(\mathrm F,\rightarrow)$ kế hoạch | $0{,}675$ | $0{,}45$ | $0{,}45$ |
  - | $(\mathrm B,\downarrow)$ kế hoạch | $0{,}9\cdot0{,}45=0{,}405$ | $0{,}405$ | $0{,}2025$ |
  - "(b) Mệnh đề 11.4 cần mô hình cố định, xác định ở mọi cặp."
  - "Mô hình của Dyna-Q có bốn cặp, đổi sau mỗi bước thật."
- **Bố cục, mật độ:** Bảng khuôn T1 ba hàng, fragment từng hàng.
- **Trên 40 sau lượt rút chữ (mục 8):** 42: bảng khuôn T1 ba hàng (11 âm tiết chữ trong bảng) và câu (b).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Hàng hai: mục tiêu $0{,}9\cdot0{,}75=0{,}675$, sai lệch $0{,}45$, giá trị mới $0{,}225+0{,}5\cdot0{,}45=0{,}45$; hàng ba dùng $Q(\mathrm F,\rightarrow)=0{,}45$ vừa tính.
  - Câu (b) đầy đủ: Mệnh đề 11.4 cần thêm mọi cặp được chọn vô hạn lần và bước học Robbins–Monro; $\alpha=0{,}5$ hằng không thỏa Định nghĩa 06.19.
  - Kiểm tra lại: đảo thứ tự, $(\mathrm B,\downarrow)$ trước cho $0{,}10125$. Lỗi thường gặp: dùng $Q(\mathrm F,\rightarrow)=0{,}225$ cũ khi cập nhật $(\mathrm B,\downarrow)$.
  - Mô hình còn sai theo một cách khác: khi môi trường đổi sau khi mô hình đã ghi.
- **Nguồn:** ghi chú bài giảng Bài 11, lời giải Bài tập 11.4; `lec-11-topic-27`.
- **Phút, quyết định:** 2; sửa: bỏ dòng nối sang mạch 3 (chuyển lên mặt trang `L11-3-12`, nơi có định nghĩa nó cần); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-14` Ví dụ: mê cung đổi cửa

- **Hành trình (NT8):** vấn đề (ví dụ cụ thể, NT14) → trực quan (hai dòng lạc quan, bi quan).
- **Bước tiến (NT29):** (2e), vấn đề: khi môi trường đổi, mô hình lạc quan được sửa, mô hình bi quan thì không.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Khi môi trường đổi, mô hình vẫn ghi môi trường cũ."
  - "**Ví dụ 11.7.** Sau $3\,000$ bước thật, cửa $\mathrm F$–$\mathrm K$ đóng, tường $\mathrm B$–$\mathrm C$ mở (hình)."
  - | cặp | mô hình cũ | tác tử |
  - | $(\mathrm F,\rightarrow)$ | sang $\mathrm K$ (lạc quan) | thử, sửa được |
  - | $(\mathrm B,\rightarrow)$ | đụng tường (bi quan) | tránh, không sửa được |
- **Bố cục, mật độ:** Dòng 1 là câu nối từ `L11-2-12` lên mặt trang (NT13; cổng 2). Trang mở bằng dữ kiện (NT14). Hai trường hợp lạc quan, bi quan thành bảng `cặp | mô hình cũ | tác tử`, cùng nhãn với hình H6.
- **Trên 40 sau lượt rút chữ (mục 8):** 42: bảng hai trường hợp lạc quan, bi quan.
- **Hình:** MỚI H6 `me-cung-doi-cua-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Một cách trực quan, chính sách tham lam đi tới chỗ mô hình hứa nhiều nên tự kiểm lại mô hình lạc quan, và tránh chỗ mô hình hứa ít nên không kiểm lại mô hình bi quan.
  - Tại $(\mathrm F,\rightarrow)$, bước (e) ghi $(\mathrm F,\rightarrow)\mapsto(0,\mathrm F)$ và các cập nhật lập kế hoạch hạ $Q(\mathrm F,\rightarrow)$.
  - Sau khi đổi, mọi đường từ $\mathrm A$ tới $\mathrm Z$ đi qua cạnh $\mathrm B$–$\mathrm C$; đường ngắn nhất $\mathrm A\to\mathrm B\to\mathrm C\to\mathrm D\to\mathrm Z$ dài $4$, như đường cũ.
  - Tương tự Ví dụ 8.2, 8.3 của Sutton và Barto.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.5 (Ví dụ 11.7); Sutton và Barto (2018), §8.3, tr. 166–167; `lec-11-topic-08`.
- **Phút, quyết định:** 2; thêm (tách nửa đầu của trang "Mô hình sai và thưởng thăm dò"); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-09` Thưởng thăm dò

- **Hành trình (NT8):** vấn đề (NT-RL-3) → ví dụ tính tay (Ví dụ 11.8) → định nghĩa (Định nghĩa 11.11); trực quan ở `L11-2-14`.
- **Bước tiến (NT29):** (2e), trả lời: thưởng thăm dò $\kappa\sqrt{\ell}$ đưa tác tử thử lại cặp bi quan.
- **Mặt trang** (47 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Dyna-Q không thử lại $(\mathrm B,\rightarrow)$."
  - "**Ví dụ 11.8.** Thưởng $\kappa\sqrt\ell=0{,}01\sqrt{400}=0{,}2$; $Q(\mathrm B,\rightarrow)=0{,}54$, $\max_aQ(\mathrm B,a)=0{,}6$, $\alpha=0{,}5$:"
  - | cặp | mục tiêu | sai lệch | giá trị mới |
  - | $(\mathrm B,\rightarrow)$ | $0+0{,}2+0{,}9\cdot0{,}6=0{,}74$ | $0{,}2$ | $0{,}64$ |
  - "**Diễn giải:** $0{,}64>0{,}6$: tại $\mathrm B$, hành động tham lam thành $\rightarrow$."
  - "**Định nghĩa 11.11.** Dyna-Q+ thay $\tilde R$ ở bước (f) bằng $\tilde R+\kappa\sqrt{\ell(\tilde S,\tilde A)}$ (thưởng thăm dò, exploration bonus), $\ell$ là số bước thật từ lần thử gần nhất."
- **Bố cục, mật độ:** Bảng khuôn T1 một hàng, dữ kiện $\kappa\sqrt\ell=0{,}2$ và $\alpha$ ở dòng ví dụ (NT23; cổng 2). Ví dụ tính tay, diễn giải và định nghĩa cùng trả lời (2e).
- **Trên 40 sau lượt rút chữ (mục 8):** 47: bảng khuôn T1 (NT-RL-5; kiểm lại), dữ kiện ví dụ (NT23), Định nghĩa 11.11 với tên tiếng Anh (VP2).
- **Hình:** — (hình H6 của trang trước là hình của cụm).
- **Ghi chú diễn giả:**
  - Thưởng: $0{,}01\cdot\sqrt{400}=0{,}2$; không có thưởng, mục tiêu là $0{,}54$ và sai lệch bằng $0$, nên Dyna-Q không đổi $Q(\mathrm B,\rightarrow)$.
  - Dyna-Q+ còn đặt lại $\ell(S,A)=0$ sau mỗi bước thật, chọn cả hành động chưa thử ở bước (f), với mô hình khởi tạo ở yên, phần thưởng $0$.
  - Nhận xét 11.12: phần thưởng của MDP lập kế hoạch đổi theo thời gian, nên Mệnh đề 11.4 không áp dụng; khác $\varepsilon$-tham lam thử ngẫu nhiên, thưởng thăm dò hướng tới cặp lâu chưa thử.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.5 (Ví dụ 11.8, Định nghĩa 11.11, Nhận xét 11.12); Sutton và Barto (2018), tr. 168; `lec-11-topic-08`.
- **Phút, quyết định:** 2,5; sửa: "Trực quan." và Ví dụ 11.7 chuyển sang `L11-2-14`; Ví dụ 11.8 đứng trước Định nghĩa 11.11 như ghi chú §2.5; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-10` Cập nhật kỳ vọng và cập nhật mẫu

- **Hành trình (NT8):** vấn đề (NT-RL-3: bước (f) chỉ rút một kết cục) → định nghĩa (Định nghĩa 11.13) → ví dụ tính tay (Ví dụ 11.10, hình H7); Ví dụ 11.9 ở ghi chú diễn giả.
- **Bước tiến (NT29):** (2f), nửa đầu: mỗi cập nhật lập kế hoạch hỏi mô hình cả phân phối ($b$ lần đánh giá) hay một kết cục (một lần đánh giá).
- **Mặt trang** (48 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Bước (f) chỉ rút một trong hai kết cục của $(\mathrm A,\rightarrow)$."
  - "**Định nghĩa 11.13.** Mô hình phân phối (distribution model): $(s,a)\mapsto\hat p(\cdot,\cdot\mid s,a)$."
  - "**Ví dụ 11.10** (hình): $(\mathrm A,\rightarrow)$ có $b=2$ trạng thái kế (hệ số phân nhánh, branching factor)."
  - | cập nhật | mục tiêu | lần đánh giá |
  - | kỳ vọng (expected update) | $0{,}9(0{,}5\cdot0{,}6+0{,}5\cdot0{,}4)=0{,}45$ | $2$ |
  - | mẫu (sample update) | $0{,}54$ hoặc $0{,}36$ | $1$ |
- **Bố cục, mật độ:** Dữ kiện $0{,}6$, $0{,}4$ có trong công thức của bảng và trên H7. Hệ số phân nhánh $b$ gọi tên ở đây vì `L11-2-15` dùng. Định nghĩa 11.14 đầy đủ ((2.3), (2.4)) ở ghi chú diễn giả.
- **Trên 40 sau lượt rút chữ (mục 8):** 48: câu vấn đề nêu đủ hai kết cục (kiểm lại); hai tên tiếng Anh của cập nhật và hệ số phân nhánh ở lần dùng đầu (VP2), bảng ba cột.
- **Hình:** MỚI H7 `so-do-cap-nhat-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Một cách trực quan, như mười hai con xúc xắc: mô hình phân phối liệt kê mọi tổng cùng xác suất, mô hình mẫu chỉ tung thử một lần.
  - Ví dụ 11.9: trên phân phối thật của $(\mathrm F,\rightarrow)$, mục tiêu kỳ vọng $0{,}36$ bằng trung bình mục tiêu mẫu $0{,}8\cdot0{,}45$.
  - Một lần đánh giá là một lần tính $\max_{a'}Q(s',a')$; trung bình hai mục tiêu mẫu bằng $0{,}45$, đúng mục tiêu kỳ vọng.
  - Mô hình đếm là mô hình phân phối; mọi mô hình phân phối cho một mô hình mẫu; mô hình tất định thuộc cả hai loại. Bước (f) của Dyna-Q là cập nhật mẫu.
  - Mô hình đếm của $(\mathrm A,\rightarrow)$ có hai kết cục, $\mathrm B$ và $\mathrm A$, mỗi kết cục xác suất $0{,}5$; bước (f) chỉ dùng một.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.6 (Ví dụ 11.9, Định nghĩa 11.13, Ví dụ 11.10, Định nghĩa 11.14); Sutton và Barto (2018), §8.1, §8.5; `lec-11-topic-09`.
- **Phút, quyết định:** 2,5; sửa: dòng 1 nêu giới hạn của bước (f) (NT-RL-3, NT8; cổng 2); Định nghĩa 11.13 còn một vế; tách Mệnh đề 11.15 sang `L11-2-15`; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-2-15` Sai số của cập nhật mẫu

- **Hành trình (NT8):** phát biểu (kết quả phụ) → ứng dụng (Ví dụ 11.11).
- **Bước tiến (NT29):** (2f), nửa sau: một kết cục thì nhiễu, sai số $\sqrt{(b-1)/(bk)}$; với $b$ lớn, cập nhật mẫu đạt sai số nhỏ trước khi cập nhật kỳ vọng làm xong.
- **Mặt trang** (56 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Mệnh đề 11.15(b).** **Giả thiết:**"
    - "phần thưởng $0$; $b$ trạng thái kế đồng khả năng;" (gạch con)
    - "giá trị kế cố định, độc lập, cùng kỳ vọng, phương sai $1$;" (gạch con)
    - "$k$ mẫu độc lập, $\alpha_j=1/j$." (gạch con)
  - "**Kết luận:** $k$ cập nhật mẫu cho sai số căn bình phương trung bình $\sqrt{(b-1)/(bk)}$."
  - "**Ví dụ 11.11** (hình): $b=100$, $k=10$, một phần mười chi phí của cập nhật kỳ vọng, cho $0{,}3146$."
- **Bố cục, mật độ:** Phần (b) giữ đủ giả thiết (NT2), chia ba gạch con. Bỏ ký hiệu $\bar y$, $Q_k$ khỏi mặt trang.
- **Trên 40 sau lượt rút chữ (mục 8):** 56: Mệnh đề 11.15(b) giữ đủ bảy giả thiết (NT2); Ví dụ 11.11 nêu "một phần mười chi phí", bước tiến của trang (NT29; kiểm lại).
- **Hình:** MỚI H8 `cap-nhat-ky-vong-va-mau-slide.svg`.
- **Ghi chú diễn giả:**
  - $\bar y=\sum_{s'}\hat p\,y_{s'}$, $Q_k=\frac1k\sum_jy_{S'_j}$; phần (a): $\mathbb E(Q_k-\bar y)^2=\sigma^2/k$.
  - Chứng minh: $Q_k$ là trung bình mẫu (Mệnh đề 05.9); với $b$ giá trị độc lập phương sai $1$, $\mathbb E\sigma^2=(b-1)/b$.
  - Nhận xét 11.16: với $b=2$, cập nhật kỳ vọng chỉ tốn gấp đôi và cho sai số $0$ thay vì $0{,}7071$; với trình mô phỏng chỉ có cập nhật mẫu.
  - Nhận xét 11.17: quy hoạch động là lập kế hoạch nền với mô hình phân phối đã biết.
  - Lập kế hoạch nền tốn phép tính cho mọi cặp được chọn, kể cả $\mathrm A$, $\mathrm B$, $\mathrm E$ ngoài đường từ $\mathrm F$ tới $\mathrm Z$; lấy mẫu theo quỹ đạo, RTDP là nội dung đọc thêm của ghi chú.
  - Phần (b) còn giả thiết các giá trị kế độc lập với việc rút mẫu.
- **Nguồn:** ghi chú bài giảng Bài 11, §2.6 (Mệnh đề 11.15, Ví dụ 11.11, Nhận xét 11.16, 11.17), §2.7, đoạn kết §2; Sutton và Barto (2018), §8.5, Hình 8.7, tr. 174; `lec-11-topic-09`.
- **Phút, quyết định:** 3; thêm (tách từ `L11-2-10`); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

### Mạch 3. Tìm kiếm theo cây Monte Carlo (13 trang, 30 phút)

#### `L11-3-00` 3. Tìm kiếm theo cây Monte Carlo (trang tiêu đề mạch), điểm vào mạch 3

- **Hành trình (NT8):** —.
- **Bước tiến (NT29):** —.
- **Mặt trang:**
  - `h2`: "3. Tìm kiếm theo cây Monte Carlo" (`span.strand-number` "3.").
  - `p.strand-lead`: "Đứng ở một ô, tác tử mô phỏng trước từng hành động trên mô hình rồi mới chọn." (18 âm tiết).
  - `p.strand-keys`: "thuật toán rollout · số mô phỏng · cận tin cậy trên · cây tìm kiếm".
- **Bố cục, mật độ:** `h2`, dòng dẫn, `strand-keys` như mục 2.
- **Hình:** — (NT12).
- **Ghi chú diễn giả:**
  - Dyna-Q và cập nhật mẫu tốn phép tính cho cả các ô ngoài đường đi từ $\mathrm F$ tới $\mathrm Z$.
  - Từ $\mathrm F$, tác tử thử từng hành động trên mô hình, chia mô phỏng bằng cận tin cậy trên, rồi dựng cây tìm kiếm.
  - Giới hạn còn lại: rollout và cây cần liệt kê được hành động tại mỗi nút.
- **Nguồn:** ghi chú bài giảng Bài 11, §3; `lec-11-topic-11`.
- **Phút, quyết định:** 0,5; sửa: dòng dẫn mới; `strand-keys` đổi "chính sách cây" thành "cây tìm kiếm".

#### `L11-3-12` Lập kế hoạch tại thời điểm quyết định

- **Hành trình (NT8):** vấn đề → định nghĩa (Định nghĩa 11.21); trực quan bằng hình.
- **Bước tiến (NT29):** đặt vấn đề của mạch: tác tử ở $\mathrm F$ chỉ cần một quyết định; gọi tên loại lập kế hoạch dồn phép tính vào quyết định đó.
- **Mặt trang** (36 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Tác tử ở $\mathrm F$ chỉ cần chọn $A_t$, nhưng Dyna-Q tính cả cho $\mathrm A$, $\mathrm B$, $\mathrm E$."
  - "**Định nghĩa 11.21.** Lập kế hoạch tại thời điểm quyết định (decision-time planning) bắt đầu sau khi quan sát $S_t$, kết thúc khi chọn xong $A_t$ (hình)."
- **Bố cục, mật độ:** Dòng 1 là câu vấn đề của mạch (NT13) và câu nối với mạch 2 (lập kế hoạch nền đã có ở `L11-2-08`).
- **Hình:** MỚI H9 `nen-va-thoi-diem-quyet-dinh-slide.svg` (dải ngang).
- **Ghi chú diễn giả:**
  - Lập kế hoạch nền chia phép tính cho mọi trạng thái nó cập nhật; lập kế hoạch tại thời điểm quyết định dồn phép tính vào trạng thái hiện tại, phù hợp khi có thời gian suy nghĩ trước mỗi bước.
  - Trên mê cung: cập nhật $Q(\mathrm F,\rightarrow)$ khi đứng ở $\mathrm A$ là lập kế hoạch nền; thử trước các hành động khi đứng ở $\mathrm F$ là lập kế hoạch tại thời điểm quyết định.
  - Rollout, cây tìm kiếm và điều khiển dự báo cho hành động số thực đều thuộc loại thứ hai.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1 (Định nghĩa 11.21 và đoạn sau), đoạn kết §2; Sutton và Barto (2018), §8.8, tr. 180–181; `lec-11-topic-11`.
- **Phút, quyết định:** 2,5; thêm (chuyển vế "tại thời điểm quyết định" từ trang đầu mạch 2 cũ; dòng nối từ lời giải Bài tập 11.4 cũ); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-01` Ví dụ: thuật toán rollout tại ô $\mathrm F$

- **Hành trình (NT8):** vấn đề ($v_{\pi_0}(\mathrm F)$ thấp) → trực quan (hình) → ví dụ tính tay (Ví dụ 11.12, NT-RL-2).
- **Bước tiến (NT29):** thử từng hành động tại $\mathrm F$ trên mô hình rồi đi tiếp theo $\pi_0$: trung bình hai mô phỏng đã chọn đúng $\rightarrow$.
- **Mặt trang** (30 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Ví dụ 11.12.** Chính sách cơ sở (base policy) $\pi_0(a\mid s)=1/4$: $v_{\pi_0}(\mathrm F)=0{,}2016$, còn $v_*(\mathrm F)=0{,}8566$."
  - "**Trực quan.** Mỗi hành động tại $\mathrm F$: mô phỏng theo $\pi_0$ tới hết lượt; $\bar G(a)$ là trung bình lợi tức (hình)."
  - | $a$ | $q_{\pi_0}(\mathrm F,a)$ | $\bar G(a)$, $m=2$ |
  - | $\rightarrow$ | $0{,}3886$ | $0{,}5912$ |
  - | $\downarrow$ | $0{,}1814$ | $0{,}4658$ |
  - | $\uparrow$ | $0{,}1181$ | $0{,}3311$ |
  - | $\leftarrow$ | $0{,}1181$ | $0{,}2364$ |
  - "**Diễn giải:** $\arg\max_a\bar G(a)=\arg\max_aq_{\pi_0}(\mathrm F,a)=\rightarrow$."
- **Bố cục, mật độ:** Bảng ba cột, số trong ô không tính âm tiết. NT-RL-2: lượt tính tay đứng trước Thuật toán 11.22 (`L11-3-02`).
- **Hình:** MỚI H10 `rollout-tai-F-slide.svg` (cột trái).
- **Ghi chú diễn giả:**
  - $v_{\pi_0}$ giải từ hệ bảy phương trình đánh giá chính sách; $q_{\pi_0}(\mathrm F,a)=0{,}72\,v_{\pi_0}(s_a)+0{,}18\,v_{\pi_0}(\mathrm F)$ (Mệnh đề 03.22).
  - Lợi tức của tám mô phỏng: $0{,}9$ và $0{,}2824$ qua $\rightarrow$; $0{,}81$ và $0{,}1216$ qua $\downarrow$; $0{,}5905$ và $0{,}0718$ qua $\uparrow$; $0{,}4305$ và $0{,}0424$ qua $\leftarrow$.
  - Hai mô phỏng cho ước lượng còn lệch: $\bar G(\rightarrow)-q_{\pi_0}(\mathrm F,\rightarrow)=0{,}2027$.
  - "Thuật toán rollout" khác "đoạn thu (rollout)" của Bài 10, là dữ liệu thu để học.
  - Một cách trực quan, tác tử thử từng hành động tại $\mathrm F$ trên mô hình, đi tiếp theo $\pi_0$ tới hết lượt, lặp lại và lấy trung bình lợi tức, một ước lượng của $q_{\pi_0}(\mathrm F,a)$.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1 (Ví dụ 11.12); `lec-11-topic-11`.
- **Phút, quyết định:** 2,5; sửa: thêm hình tám mô phỏng; số liệu và câu chữ gọn hơn; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-02` Thuật toán rollout

- **Hành trình (NT8):** thuật toán.
- **Bước tiến (NT29):** viết lượt tính tay thành thuật toán với $m$, $D$ tổng quát.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Thuật toán 11.22.** **Đầu vào:** mô hình mẫu, $\pi_0$ Markov dừng, $s$, $m$, độ sâu cắt (truncation depth) $D$. **Đầu ra:** $A_t$."
  - "Với mỗi $a\in\mathcal A(s)$: $m$ mô phỏng từ $(s,a)$ theo $\pi_0$, dừng ở trạng thái kết thúc hoặc độ sâu $D$."
  - "$\bar G(a)$: trung bình lợi tức; $A_t\in\arg\max_a\bar G(a)$, phá hòa theo quy tắc cố định."
- **Bố cục, mật độ:** Trang thuật toán: giữ đủ đầu vào, đầu ra, vòng lặp, quy tắc phá hòa (GC-RL-7). Tên "Thuật toán 11.22 là lập kế hoạch tại thời điểm quyết định" nêu ở ghi chú diễn giả.
- **Trên 40 sau lượt rút chữ (mục 8):** 43, trang thuật toán: đủ đầu vào, đầu ra, quy tắc phá hòa.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Ví dụ trước là một lần chạy với $m=2$, $D=\infty$; $D=\infty$ chỉ dùng được khi lượt kết thúc với xác suất $1$.
  - Mỗi quyết định gọi mô hình nhiều nhất $\lvert\mathcal A(s)\rvert\,m\,D$ lần.
  - Khi mô hình đúng, $D=\infty$ và $m\to\infty$, $\bar G(a)\to q_{\pi_0}(s,a)$ hầu chắc chắn theo luật số lớn; với mô hình sai, $\bar G(a)$ tiến tới giá trị của $\pi_0$ trên MDP của mô hình.
  - Sutton và Barto gọi $\pi_0$ là "rollout policy"; bài theo cách gọi của Bertsekas.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1 (Thuật toán 11.22 và đoạn sau); Bertsekas (2019), §2.4; Sutton và Barto (2018), §8.10, tr. 183–185; `lec-11-topic-11`.
- **Phút, quyết định:** 2; sửa: dòng "chính sách rollout" chuyển sang `L11-3-03`; bỏ tên gọi trước các ký hiệu đã gọi tên ở `L11-3-01` (cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-03` Tính chất cải thiện của rollout

- **Hành trình (NT8):** trực quan → phát biểu (Mệnh đề 11.23, kết quả chính) → ứng dụng (Ví dụ 11.13).
- **Bước tiến (NT29):** chính sách chọn theo rollout không kém $\pi_0$, khi $q_{\pi_0}$ chính xác.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Chính sách rollout (rollout policy): $\pi_{\mathrm{ro}}(s)\in\arg\max_aq_{\pi_0}(s,a)$ tại mọi $s$."
  - "**Trực quan.** Tại mỗi ô, $\pi_{\mathrm{ro}}$ chọn hành động tốt nhất khi các bước sau theo $\pi_0$."
  - "**Mệnh đề 11.23.** **Giả thiết:** $\pi_0$ Markov dừng với $q_{\pi_0}$ chính xác. **Kết luận:** $v_{\pi_{\mathrm{ro}}}\ge v_{\pi_0}$, nghiêm ngặt tại $s$ khi $\max_aq_{\pi_0}(s,a)>v_{\pi_0}(s)$."
  - "**Ví dụ 11.13** (hình): $v_{\pi_{\mathrm{ro}}}(\mathrm F)=0{,}8566$, $v_{\pi_0}(\mathrm F)=0{,}2016$."
- **Bố cục, mật độ:** Giả thiết nền (MDP hữu hạn, phần thưởng bị chặn, $0\le\gamma<1$) ở "Ký hiệu:" của `L11-1-02`; "$\pi_{\mathrm{ro}}$ Markov dừng xác định" nằm trong dòng định nghĩa (một hành động arg max, phá hòa cố định). Số trên hình chỉ có $\mathrm F$ được trang sau dùng, và có trong chữ.
- **Trên 40 sau lượt rút chữ (mục 8):** 42: "Trực quan." nêu đúng $\pi_{\mathrm{ro}}$ tham lam ở mọi ô (NT2, NT20; kiểm lại).
- **Hình:** MỚI H11 `chinh-sach-rollout-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Mệnh đề chỉ so $\pi_{\mathrm{ro}}$ với $\pi_0$, không bảo đảm tối ưu; trên mê cung này $\pi_{\mathrm{ro}}$ trùng chính sách tối ưu nên vượt xa mức "không giảm".
  - Tại $\mathrm A$, $\downarrow$ và $\rightarrow$ hòa ở $0{,}0979$; tại $\mathrm C$, $\rightarrow$ cho $0{,}5102$, $\downarrow$ cho $0{,}4291$.
  - Thực hiện rollout ở mọi trạng thái gặp trên đường là thực hiện $\pi_{\mathrm{ro}}$. Với mô hình sai, kết luận áp cho MDP của mô hình.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1 (Mệnh đề 11.23, Ví dụ 11.13); Sutton và Barto (2018), tr. 184; Bertsekas (2020), Mệnh đề 5.4.2; `lec-11-topic-11`.
- **Phút, quyết định:** 2,5; sửa: thêm định nghĩa chính sách rollout (từ `L11-3-02`) và hình cả mê cung; "Trực quan." nêu cách chọn, không lặp kết luận (NT20; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-04` Ý tưởng chứng minh: tính chất cải thiện của rollout

- **Hành trình (NT8):** ý tưởng chứng minh (NT6) → kiểm tra (phản ví dụ).
- **Bước tiến (NT29):** vì sao đúng: ba bước, giả thiết vào ở bước 1 và bước 2; phản ví dụ khi bỏ "$q_{\pi_0}$ chính xác".
- **Mặt trang** (45 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Nhắc lại:** $v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a)$ (Mệnh đề 03.23); $q_\pi(s,\pi'(s))\ge v_\pi(s)$ với mọi $s$ kéo theo $v_{\pi'}\ge v_\pi$ (Định lý 04.13)."
  - "1. Cực đại không nhỏ hơn trung bình (giả thiết: $\pi_0$ Markov dừng):"
  - "$$q_{\pi_0}(s,\pi_{\mathrm{ro}}(s))=\max_aq_{\pi_0}(s,a)\ge\sum_a\pi_0(a\mid s)q_{\pi_0}(s,a)=v_{\pi_0}(s).$$"
  - "2. Định lý 04.13 cho $v_{\pi_{\mathrm{ro}}}\ge v_{\pi_0}$ (giả thiết: $q_{\pi_0}$ chính xác)."
  - "3. Bước 1 nghiêm ngặt tại $s$ $\Rightarrow$ $v_{\pi_{\mathrm{ro}}}(s)>v_{\pi_0}(s)$."
  - "**Lưu ý:** với $m=1$, có thể $\bar G(\uparrow)>\bar G(\rightarrow)$ dù $q_{\pi_0}(\mathrm F,\uparrow)=0{,}1181<v_{\pi_0}(\mathrm F)=0{,}2016$."
- **Bố cục, mật độ:** Trang ý tưởng chứng minh riêng cho kết quả chính (NT6, Q16): ba bước, công thức then chốt hiển thị; sáu dòng (`LINES6`). Bước 3 dùng Định lý 04.13(b).
- **Trên 40 sau lượt rút chữ (mục 8):** 45: "Lưu ý:" nêu chỗ hỏng khi bỏ giả thiết (NT4; kiểm lại); trang ý tưởng chứng minh, "(giả thiết …)" ở bước dùng (NT6) và phản ví dụ.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bước 1 kiểm điều kiện của Định lý 04.13 tại từng trạng thái; bước 2 áp định lý, nên cần $\pi_0$ có giá trị chính xác và $\pi_{\mathrm{ro}}$ Markov dừng xác định; bước 3 là phần (b) của định lý.
  - Dòng "Lưu ý:" là phản ví dụ khi bỏ "$q_{\pi_0}$ chính xác": $q_{\pi_0}(\mathrm F,\uparrow)=0{,}1181<v_{\pi_0}(\mathrm F)=0{,}2016$, nên một mô phỏng may mắn của $\uparrow$ làm hành động chọn kém hơn cả trung bình của $\pi_0$.
  - Bỏ "$\pi_0$ Markov dừng": với $\pi_0$ phụ thuộc lịch sử, đẳng thức của Mệnh đề 03.23 không còn.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1, chứng minh Mệnh đề 11.23; `lec-11-topic-11`.
- **Phút, quyết định:** 2,5; sửa: thêm "Nhắc lại:" Mệnh đề 03.23, Định lý 04.13 (chuyển từ `L11-1-02`); ba bước (NT6; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-05` Số mô phỏng của rollout

- **Hành trình (NT8):** vấn đề → phát biểu (Mệnh đề 11.24, kết quả phụ) → ứng dụng (Ví dụ 11.14, hình).
- **Bước tiến (NT29):** cần bao nhiêu mô phỏng: $m=70$ giữ xác suất đảo thứ tự $\rightarrow$, $\downarrow$ không quá $0{,}0496$.
- **Mặt trang** (37 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Rollout dùng $\bar G(a)$ thay cho $q_{\pi_0}(s,a)$."
  - "**Mệnh đề 11.24.** **Giả thiết:**"
    - "mô hình mẫu đúng; $\Delta=q_{\pi_0}(s,a)-q_{\pi_0}(s,a')>0$; $m$ chọn trước;" (gạch con)
    - "mô phỏng độc lập, không cắt, lợi tức trong một đoạn độ rộng $B$." (gạch con)
  - "**Bảo đảm:** $\Pr\{\bar G(a')\ge\bar G(a)\}\le\exp(-m\Delta^2/B^2)$."
  - "**Ví dụ 11.14** (hình): tại $\mathrm F$, $a=\rightarrow$, $a'=\downarrow$, $\Delta=0{,}2072$, $B=1$; $m=70$ cho chặn $0{,}0496\le0{,}05$."
- **Bố cục, mật độ:** Nhãn "Bảo đảm:" (P3, kết quả xác suất); giả thiết chia hai gạch con; công thức chặn trong dòng.
- **Hình:** MỚI H12 `so-mo-phong-rollout-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Hoeffding (Mệnh đề 06.26): với $X_i\in[a_i,b_i]$ độc lập, $\Pr\{\sum_iX_i-\mathbb E\sum_iX_i\ge t\}\le\exp(-2t^2/\sum_i(b_i-a_i)^2)$.
  - Chứng minh: $Z=\sum_iG_i(a')-\sum_iG_i(a)$ có kỳ vọng $-m\Delta$, là tổng của $2m$ biến độc lập độ rộng $B$; Hoeffding một phía với $t=m\Delta$.
  - $\Delta=0{,}3886-0{,}1814$; cần $m\ge\ln20/\Delta^2=69{,}8$. Cắt ở $D=20$ cho $\Delta^{20}=0{,}2122$ và chặn $0{,}0428$.
  - Không áp dụng khi $m$ chọn theo kết quả mô phỏng. Với bốn hành động, bất đẳng thức hợp cho $m=75$ (Bài tập 11.8, tự làm).
- **Nguồn:** ghi chú bài giảng Bài 11, §3.1 (Mệnh đề 11.24, Ví dụ 11.14); Hoeffding (1963); `lec-11-topic-11`.
- **Phút, quyết định:** 2,5; sửa: dòng "Nhắc lại: Hoeffding" xuống ghi chú diễn giả (công thức của mệnh đề tự đủ); thêm đồ thị chặn theo $m$; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-06` Quy tắc cận tin cậy trên

- **Hành trình (NT8):** vấn đề (NT-RL-3) → nhắc lại → ví dụ (Ví dụ 11.15, hình) → định nghĩa (Định nghĩa 11.25).
- **Bước tiến (NT29):** dồn mô phỏng vào hành động đáng thử: chỉ số cộng phần thăm dò lớn khi ít mẫu.
- **Mặt trang** (49 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Rollout mô phỏng $\uparrow$ ($0{,}1181$) nhiều như $\rightarrow$ ($0{,}3886$)."
  - "**Nhắc lại:** chọn lặp lại một bước (multi-armed bandit, Định nghĩa 01.16), $N(a)$ lần chọn $a$, trung bình $\bar r(a)$."
  - "**Ví dụ 11.15** (hình): $t=9$, $c_{\mathrm{ucb}}=1$, $(\bar r,N)=(0{,}6;\,6)$ và $(0{,}4;\,2)$; hành động 2 được chọn."
  - "**Định nghĩa 11.25.** Quy tắc cận tin cậy trên (upper confidence bound, UCB) chọn trước $a$ có $N(a)=0$, rồi chọn"
  - "$$A_t\in\arg\max_a\Bigl[\bar r(a)+c_{\mathrm{ucb}}\sqrt{\ln t/N(a)}\Bigr].$$"
- **Bố cục, mật độ:** Thứ tự ví dụ trước định nghĩa theo ghi chú §3.2. Dữ kiện $\bar r$, $N$ của Ví dụ 11.15 bằng KaTeX trên mặt trang (NT23, NT25; cổng 2). $N(a)$, $\bar r(a)$ gọi tên trong dòng định nghĩa.
- **Trên 40 sau lượt rút chữ (mục 8):** 49: kết quả "hành động 2 được chọn" trên mặt trang (NT23; kiểm lại); "Nhắc lại:" bài toán chọn lặp lại và tên tiếng Anh của UCB (VP2).
- **Hình:** MỚI H13 `chi-so-ucb-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Ở bước $t=9$: $\sqrt{\ln9/6}=0{,}6051$, $\sqrt{\ln9/2}=1{,}0481$; chỉ số $1{,}2051$ và $1{,}4481$.
  - Định lý 11.26: UCB1 ($c_{\mathrm{ucb}}=\sqrt2$, $\ln(t-1)$, khởi tạo chọn mỗi hành động một lần), phần thưởng độc lập trong $[0,1]$, phân phối không đổi, cho hối tiếc (regret) kỳ vọng tăng theo $\ln t$; dẫn Auer, Cesa-Bianchi và Fischer, không chứng minh.
  - Ở nút trong của cây, lợi tức mô phỏng đổi theo thời gian, nên giả thiết cùng phân phối không thỏa.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.2 (Ví dụ 11.15, Định nghĩa 11.25, Định lý 11.26); Sutton và Barto (2018), §2.7, tr. 35; Auer, Cesa-Bianchi và Fischer (2002), Định lý 1; `lec-11-topic-12`.
- **Phút, quyết định:** 3; sửa: Định lý 11.26 (UCB1, công cụ cầu nối) xuống ghi chú diễn giả; ví dụ số chuyển lên hình; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-07` Ví dụ: một vòng tìm kiếm theo cây tại $\mathrm F$, pha chọn

- **Hành trình (NT8):** vấn đề (NT-RL-3) → trực quan → ví dụ tính tay (Ví dụ 11.16, pha chọn).
- **Bước tiến (NT29):** dùng mô phỏng trước để chọn mô phỏng sau: cây giữ thống kê và chọn cạnh theo chỉ số.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Rollout không dùng mô phỏng trước để chọn mô phỏng sau."
  - "**Trực quan.** Tìm kiếm theo cây Monte Carlo (Monte Carlo tree search, MCTS): mỗi cạnh giữ $N$, $W$, $\bar Q=W/N$; chọn cạnh theo"
  - "$$\arg\max_a\Bigl[\bar Q(\mathrm F,a)+c_{\mathrm{ucb}}\sqrt{\ln N(\mathrm F)/N(\mathrm F,a)}\Bigr].$$"
  - "**Ví dụ 11.16** (pha chọn, selection), sau tám vòng:"
  - | cạnh | $N$ | $W$ | $\bar Q$ | $\sqrt{\ln8/N}$ | chỉ số, $c_{\mathrm{ucb}}=1$ |
  - | $\uparrow$ | $1$ | $0{,}3138$ | $0{,}3138$ | $1{,}4420$ | $1{,}7558$, chọn |
- **Bố cục, mật độ:** Bảng khuôn T2 bốn hàng (mục 6; bản nháp chỉ ghi hàng $\uparrow$ vì các hàng khác không có chữ); tiêu đề cột là ký hiệu $N$, $W$, $\bar Q$, $\sqrt{\ln8/N}$. Công thức chỉ số là KaTeX hiển thị.
- **Trên 40 sau lượt rút chữ (mục 8):** 43: tên tiếng Anh của MCTS và pha chọn ở lần dùng đầu (VP2).
- **Hình:** — (hình bốn pha ở trang sau).
- **Ghi chú diễn giả:**
  - Lợi tức đã nhận sau tám vòng: $\gamma$, $\gamma^2$, $\gamma^6$, $\gamma^6$ qua $\rightarrow$; $\gamma^4$, $\gamma^6$ qua $\downarrow$; $\gamma^{11}$ qua $\uparrow$; $\gamma^{15}$ qua $\leftarrow$; hai lần trượt nên $\mathrm B$, $\mathrm E$ chưa có trong cây; $D=20$.
  - $\ln8=2{,}0794$; cạnh ít mẫu có số hạng thăm dò lớn, nên $\uparrow$ thắng dù $\bar Q$ nhỏ nhì.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.3 (Ví dụ 11.16); `lec-11-topic-13`.
- **Phút, quyết định:** 2,5; sửa: Định nghĩa 11.27 chuyển sang `L11-3-08`, sau phần còn lại của ví dụ như ghi chú; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-08` Ví dụ: một vòng tìm kiếm theo cây tại $\mathrm F$, mở rộng, mô phỏng, cập nhật ngược

- **Hành trình (NT8):** ví dụ (tiếp) → định nghĩa (Định nghĩa 11.27).
- **Bước tiến (NT29):** ba pha còn lại hoàn tất một vòng; gọi tên chính sách cây.
- **Mặt trang** (40 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Mở rộng (expansion): $(\mathrm F,\uparrow)\to\mathrm B$, thêm nút $\mathrm B$."
  - "Mô phỏng (simulation) theo $\pi_0$: $\mathrm B\to\mathrm F\to\mathrm K\to\mathrm Z$, $G=\gamma^3=0{,}729$."
  - "Cập nhật ngược (backup): $N(\mathrm F,\uparrow)=2$, $W(\mathrm F,\uparrow)=1{,}0428$, $\bar Q(\mathrm F,\uparrow)=0{,}5214$, $N(\mathrm F)=9$."
  - "**Định nghĩa 11.27.** Chính sách cây (tree policy) chọn cạnh có chỉ số UCT (upper confidence bounds applied to trees) lớn nhất;"
    - "cạnh chưa đi chọn trước." (gạch con)
- **Bố cục, mật độ:** Mọi số trên hình ($1{,}7558$; $0{,}729$; $2$; $1{,}0428$; $0{,}5214$; $9$; $0$) có trong chữ của trang này hoặc trang trước (NT25). Tên tiếng Anh ba pha đặt ở đây, lần dùng đầu (NT21). Định nghĩa 11.27 chia một gạch con để mỗi gạch ≤ 2 dòng hiển thị.
- **Hình:** có sẵn `mcts-bon-pha-slide.svg` (cột trái; xem mục 7.2).
- **Ghi chú diễn giả:**
  - Nút $\mathrm B$ giữ $N(\mathrm B)=0$ vì chưa cạnh nào ra từ $\mathrm B$ được đi trong cây; đoạn mô phỏng ngoài cây chỉ góp lợi tức rồi bị bỏ.
  - Hết ngân sách thì chọn cạnh gốc có $N$ lớn nhất: $\rightarrow$, $N=4$.
  - Chỉ số UCT là quy tắc cận tin cậy trên áp ở mỗi nút, với $N(s)$ ở vị trí $t-1$ như UCB1.
  - AlphaGo Zero bỏ pha mô phỏng: một mạng cho giá trị nút lá và xác suất tiên nghiệm của quy tắc chọn PUCT (nội dung đọc thêm của ghi chú).
  - Pha mở rộng gọi mô hình mẫu với $(\mathrm F,\uparrow)$ và nhận $\mathrm B$.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.3 (Ví dụ 11.16, Định nghĩa 11.27), §3.4 (Nhận xét 11.30); Kocsis và Szepesvári (2006), §2.2–2.4; Silver và cộng sự (2017), Phương pháp, mục Select; `lec-11-topic-13`.
- **Phút, quyết định:** 2,5; sửa: thêm Định nghĩa 11.27; dòng "Lưu ý:" AlphaGo Zero xuống ghi chú diễn giả; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-09` Thuật toán tìm kiếm theo cây Monte Carlo với UCT

- **Hành trình (NT8):** thuật toán (sau lượt tính tay của hai trang trước, NT-RL-2).
- **Bước tiến (NT29):** viết bốn pha thành Thuật toán 11.28.
- **Mặt trang** (54 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Thuật toán 11.28.** **Đầu vào:** $s_0$, mô hình mẫu, $\pi_0$, $c_{\mathrm{ucb}}$, ngân sách, độ sâu $D$. **Đầu ra:** cạnh gốc có $N(s_0,a)$ lớn nhất."
  - "Chọn: theo chính sách cây tới trạng thái mới, kết thúc hoặc độ sâu $D$."
  - "Mở rộng: thêm nút đó."
  - "Mô phỏng: theo $\pi_0$ tới kết thúc hoặc độ sâu $D$."
  - "Cập nhật ngược: mỗi cạnh đã đi, $N\leftarrow N+1$, $W\leftarrow W+G$."
- **Bố cục, mật độ:** Trang thuật toán.
- **Trên 40 sau lượt rút chữ (mục 8):** 54, trang thuật toán: bốn pha, đầu vào, đầu ra.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Mỗi vòng gọi mô hình nhiều nhất $D$ lần, bộ nhớ tăng một nút.
  - Khi cây chỉ có gốc và chính sách cây chọn đều các cạnh, thuật toán trở về thuật toán rollout.
  - Có thể trả cạnh có $\bar Q$ lớn nhất thay cho $N$ lớn nhất; sau khi thực hiện $A_t$, cây con của trạng thái kế có thể được giữ lại.
  - Bài tập ngay sau đây chạy thêm một vòng của thuật toán trên cây của ví dụ.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.3 (Thuật toán 11.28); Sutton và Barto (2018), §8.11, tr. 187; `lec-11-topic-13`.
- **Phút, quyết định:** 2; sửa: rút chữ (80 → 58); tên tiếng Anh các pha đã có ở hai trang trước; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-3-11` Bài tập: vòng tìm kiếm theo cây tiếp theo

- **Hành trình (NT8):** kiểm tra (bài tập có lời giải).
- **Bước tiến (NT29):** kiểm tra Thuật toán 11.28 ngay sau thuật toán: tính chỉ số UCT với $N(\mathrm F)$ mới và cập nhật ngược đúng cạnh; lời giải trên mặt trang.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi (Bài tập 11.5):** sau Ví dụ 11.16, $N(\mathrm F)=9$, $c_{\mathrm{ucb}}=1$, $\gamma=0{,}9$."
  - "(a) Cạnh nào được chọn? (b) Mở rộng ra $\mathrm E$ và mô phỏng $\mathrm E\to\mathrm F\to\mathrm K\to\mathrm Z$ không trượt: tính thống kê mới của cạnh đó."
  - | cạnh | $N$ | $W$ | $\bar Q$ | $\sqrt{\ln9/N}$ | chỉ số, $c_{\mathrm{ucb}}=1$ |
  - "**Lời giải:** (a) chọn $\leftarrow$, chỉ số $1{,}6882$ lớn nhất."
  - "(b) $G=\gamma^3=0{,}729$; cạnh $\leftarrow$: $N=2$, $W=0{,}9349$, $\bar Q=0{,}4674$; $N(\mathrm F)=10$, $N(\mathrm E)=0$."
- **Bố cục, mật độ:** Bảng khuôn T2 (mục 6), hai cột cuối là fragment. Câu (a), (b) của đề tách dòng.
- **Trên 40 sau lượt rút chữ (mục 8):** 43, đề bài tập: giữ câu chữ đề Bài tập 11.5 (NT24).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài tập kiểm việc tính chỉ số với $\ln9=2{,}1972$ và cập nhật ngược đúng cạnh. Gợi ý: dùng (3.3).
  - Ở (b), $W=0{,}2059+0{,}729$; đường $\mathrm F\to\mathrm E\to\mathrm F\to\mathrm K\to\mathrm Z$ có bốn bước, nên $G=\gamma^3$. Lỗi thường gặp: dùng $\ln8$ của vòng trước.
  - Còn lại câu hỏi thuật toán này bảo đảm được gì khi số vòng lặp tăng.
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập 11.5 và lời giải; `lec-11-topic-27`.
- **Phút, quyết định:** 2,5; sửa: đặt ngay sau `L11-3-09`, trước bảo đảm của UCT (NT29; cổng 2); đề tách dòng (a), (b).

#### `L11-3-10` Bảo đảm của UCT

- **Hành trình (NT8):** vấn đề và trực quan bằng hình H22 → phát biểu (Định lý 11.29, kết quả dẫn nguồn).
- **Bước tiến (NT29):** kết quả nào còn đúng cho cây: (a) hội tụ tiệm cận ở gốc tới hành động tối ưu của bài toán cắt, cho UCT nguyên bản và mô hình đúng; (b) bài toán cắt lệch bài toán gốc không quá $\gamma^D$.
- **Mặt trang** (52 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Định lý 11.29.** **Giả thiết:** mô hình mẫu đúng; cắt ở độ sâu $D$, $v^D_*$: giá trị tối ưu khi cắt."
  - "(a) $R_{t+1}\in[0,1]$; UCT nguyên bản, $c_{\mathrm{ucb}}=\sqrt2\,D$; hành động tối ưu khi cắt duy nhất."
    - "**Bảo đảm:** xác suất chọn ở gốc hành động khác hành động đó $\to0$ khi số vòng lặp $\to\infty$." (gạch con)
  - "(b) $R_{t+1}\ge0$, lợi tức trong $[0,1]$: $0\le v_*-v^D_*\le\gamma^D$."
- **Bố cục, mật độ:** Định lý giữ đủ giả thiết của hai phần và định nghĩa $v^D_*$ trước khi dùng (NT2, NT9). "Hành động hữu hạn" thuộc giả thiết nền "MDP hữu hạn" của `L11-1-02`. Hình H22 thay dòng "Trực quan." và mang nhãn "bài toán cắt: giá trị tối ưu $v^D_*$".
- **Trên 40 sau lượt rút chữ (mục 8):** 52, vượt mức 45: bảo đảm (a) nói rõ so với hành động tối ưu của bài toán cắt (kiểm lại); Định lý 11.29 giữ giả thiết riêng của (a) ($R_{t+1}\in[0,1]$, UCT nguyên bản, $c_{\mathrm{ucb}}=\sqrt2\,D$, hành động tối ưu duy nhất) và của (b), cùng định nghĩa $v^D_*$ (NT2, NT9; cổng 2).
- **Hình:** MỚI H22 `uct-cat-do-sau-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Một cách trực quan, ở mỗi nút UCT giải một bài toán chọn lặp lại có trung bình trôi dần theo các nút bên dưới; vì vậy Định lý 11.26 không áp dụng trực tiếp. Khi các nút sâu ổn định, nút trên ổn định.
  - Phần (a) được chứng minh cho UCT của Kocsis và Szepesvári, không cho Thuật toán 11.28; ý tưởng: quy nạp theo $D$, với $D=1$ là UCB1. (a) là tiệm cận, không cho số vòng lặp cần thiết.
  - Phần (b): với $D=20$, $\gamma^{20}=0{,}1216$; (a) khi đó cần $c_{\mathrm{ucb}}=20\sqrt2=28{,}28$. Chứng minh (b): hiệu hai lợi tức là phần thưởng từ bước $D$, có kỳ vọng trong $[0,\gamma^D]$.
  - Bỏ "mô hình đúng": UCT hội tụ tới hành động tối ưu của MDP của mô hình. Phần thưởng $+10$ khi vào $\mathrm Z$ làm chặn (b) thành $10\gamma^D$.
  - Mọi phương pháp của mạch cần liệt kê được hành động tại mỗi nút.
  - Bài toán cắt: $v^D_\pi(s)=\mathbb E_\pi\bigl[\sum_{t=0}^{\min(D,T)-1}\gamma^tR_{t+1}\mid S_0=s\bigr]$, $v^D_*=\sup_\pi v^D_\pi$.
- **Nguồn:** ghi chú bài giảng Bài 11, §3.4 (Định lý 11.29); Kocsis và Szepesvári (2006), Định lý 6; Kocsis, Szepesvári và Willemson (2006), Định lý 7; `lec-11-topic-14`.
- **Phút, quyết định:** 2,5; sửa: phát biểu cả (a) và (b), giữ "của bài toán cắt" ở (a) (NT2, C5; cổng 2); "Trực quan." và dòng "không áp cho Thuật toán 11.28" xuống ghi chú diễn giả (dòng đó còn ở `L11-6-01` ghi chú diễn giả); thêm hình; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

### Mạch 4. Tối ưu kế hoạch dựa trên đạo hàm (8 trang, 18 phút)

#### `L11-4-00` 4. Tối ưu kế hoạch dựa trên đạo hàm (trang tiêu đề mạch), điểm vào mạch 4

- **Hành trình (NT8):** —.
- **Bước tiến (NT29):** —.
- **Mặt trang:**
  - `h2`: "4. Tối ưu kế hoạch dựa trên đạo hàm" (`span.strand-number` "4.").
  - `p.strand-lead`: "Đạo hàm của chi phí theo từng hành động chỉ ra cách sửa cả chuỗi hành động." (17 âm tiết).
  - `p.strand-keys`: "tối ưu kế hoạch · truy hồi ngược · sai số tích lũy · điều khiển dự báo".
- **Bố cục, mật độ:** `h2`, dòng dẫn, `strand-keys` như mục 2.
- **Hình:** — (NT12).
- **Ghi chú diễn giả:**
  - Rollout và cây tìm kiếm chọn hành động bằng mô phỏng; cả hai cần liệt kê hành động.
  - Với hành động số thực trên một mô hình khả vi, tác tử tối ưu cả chuỗi hành động bằng đạo hàm, đo sai số khi mô hình sai, rồi lập lại kế hoạch ở mỗi bước.
  - Giới hạn còn lại: mọi phương pháp tới đây vẫn quyết định theo từng hành động một bước.
- **Nguồn:** ghi chú bài giảng Bài 11, §4; `lec-11-topic-15`.
- **Phút, quyết định:** 0,5; sửa: dòng dẫn mới (bản cũ mở bằng mệnh đề điều kiện).

#### `L11-4-01` Ví dụ: xe trên đường ray

- **Hành trình (NT8):** vấn đề (NT-RL-3) → ví dụ (Ví dụ 11.17, hình) → trực quan.
- **Bước tiến (NT29):** đặt vấn đề của mạch: hành động là số thực; kế hoạch $(0;\,0)$ có $J=8$.
- **Mặt trang** (39 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Cây tìm kiếm không liệt kê được độ dịch chuyển $u_t\in\mathbb R$ của xe."
  - "**Ví dụ 11.17** (hình): mô hình $\hat f(x,u)=x+u$, $x_0=2$, chi phí $c=x_{t+1}^2+u_t^2$, chân trời $h=2$."
  - "**Trực quan.** Thử chuỗi hành động trên mô hình, sửa chuỗi cho chi phí giảm."
  - | kế hoạch $(u_0;\,u_1)$ | $x_1$; $x_2$ | $J$ |
  - | $(0;\,0)$ | $2$; $2$ | $8$ |
- **Bố cục, mật độ:** Bảng khuôn T3 một hàng (mục 6). Dòng 1 là câu vấn đề của mạch (NT13) và câu nối với mạch 3.
- **Hình:** MỚI H14 `xe-tren-duong-ray-so-do-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - $J(u_0,u_1)=x_1^2+u_0^2+x_2^2+u_1^2$ với $x_1=x_0+u_0$, $x_2=x_1+u_1$, không chiết khấu; với $(0;\,0)$, hai số hạng vị trí bằng $4$.
  - Chi phí $c\ge0$ ứng với phần thưởng $-c$: cực tiểu tổng chi phí là cực đại tổng phần thưởng.
  - Mục này đổi ký hiệu sang $x_t$, $u_t$ cho trạng thái và hành động số thực.
- **Nguồn:** ghi chú bài giảng Bài 11, §4.1 (Ví dụ 11.17); `lec-11-topic-15`.
- **Phút, quyết định:** 2; sửa: thêm hình xe trên trục số; câu nối và trực quan gọn; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-4-02` Bài toán tối ưu kế hoạch

- **Hành trình (NT8):** định nghĩa (Định nghĩa 11.31) → ví dụ tính tay (Ví dụ 11.18).
- **Bước tiến (NT29):** phát biểu bài toán; một bước gradient giảm $J$ từ $8$ xuống $2{,}88$.
- **Mặt trang** (39 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Định nghĩa 11.31.** Bài toán tối ưu kế hoạch (trajectory optimization) chân trời $h$, (4.1):"
  - "$$\min_{u_0,\dots,u_{h-1}}J=\sum_{t=0}^{h-1}c(x_{t+1},u_t),\qquad x_{t+1}=\hat f(x_t,u_t).$$"
  - "Phép bắn (shooting): coi $J$ là hàm của $u_0,\dots,u_{h-1}$."
  - "Nghiệm của (4.1) là kế hoạch vòng hở (open-loop) cho một $x_0$."
  - "**Ví dụ 11.18.** $\nabla J(0;\,0)=(8;\,4)$; một bước $\eta=0{,}1$:"
  - | kế hoạch $(u_0;\,u_1)$ | $x_1$; $x_2$ | $J$ |
  - | $(-0{,}8;\,-0{,}4)$ | $1{,}2$; $0{,}8$ | $2{,}88$ |
- **Bố cục, mật độ:** Bảng khuôn T3 một hàng. Ví dụ 11.18 (§4.2 của ghi chú) đặt cạnh định nghĩa (§4.1) như deck hiện tại: trang tiếp theo kiểm lại cùng gradient bằng truy hồi ngược, nên thứ tự khái niệm giữ nguyên (mục 10, S5).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Khai triển: $\partial J/\partial u_0=2(x_0+u_0)+2u_0+2(x_0+u_0+u_1)=8$, $\partial J/\partial u_1=2(x_0+u_0+u_1)+2u_1=4$ tại $(0;\,0)$.
  - Lời giải của (4.1) là một chuỗi hành động cho một trạng thái đầu, khác một chính sách Markov dừng; giải bằng đạo hàm gọi là tối ưu kế hoạch dựa trên đạo hàm (gradient-based planning).
  - Phép bắn còn gọi là phép bắn đơn (single shooting).
- **Nguồn:** ghi chú bài giảng Bài 11, §4.1 (Định nghĩa 11.31), §4.2 (Ví dụ 11.18); `lec-11-topic-15`.
- **Phút, quyết định:** 2,5; sửa: tách hai khẳng định "phép bắn" và "kế hoạch vòng hở" thành hai câu (VP25); câu dẫn ghi số hiệu (4.1) (NT26; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-4-03` Đạo hàm qua mô hình bằng truy hồi ngược

- **Hành trình (NT8):** trực quan → phát biểu (Mệnh đề 11.32, kết quả phụ) → kiểm lại trên ví dụ.
- **Bước tiến (NT29):** gradient cho chân trời $h$ bất kỳ bằng một lượt ngược; kiểm lại $(8;\,4)$.
- **Mặt trang** (37 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Mỗi $u_t$ ảnh hưởng chi phí bước $t$ và, qua mô hình, mọi trạng thái sau."
  - "**Mệnh đề 11.32.** **Giả thiết:** $\hat f$, $c$ khả vi liên tục. **Kết luận:** với $\lambda_t$ tính ngược theo (4.2),"
  - "$$\lambda_h=\partial_{x_h}c(x_h,u_{h-1}),\quad\lambda_t=\partial_{x_t}c(x_t,u_{t-1})+\lambda_{t+1}\partial_{x_t}\hat f(x_t,u_t),$$"
  - "$$\frac{\partial J}{\partial u_t}=\partial_{u_t}c(x_{t+1},u_t)+\lambda_{t+1}\partial_{u_t}\hat f(x_t,u_t).$$"
  - "Kiểm lại Ví dụ 11.18 (hình): $\lambda_2=4$, $\lambda_1=8$ cho $\nabla J=(8;\,4)$."
- **Bố cục, mật độ:** Hai công thức hiển thị (4.2), (4.3), ngắt `aligned` nếu tràn ở 390 px; không `\tag` (NT26).
- **Hình:** MỚI H15 `truy-hoi-nguoc-slide.svg` (dải ngang dưới công thức).
- **Ghi chú diễn giả:**
  - Chứng minh: đặt $\Lambda_t$ là chi phí còn lại; quy nạp ngược cho $\lambda_t=\mathrm d\Lambda_t/\mathrm dx_t$, rồi quy tắc dây chuyền cho (4.3).
  - Mệnh đề là lan truyền ngược (backpropagation) viết cho một chuỗi thời gian; với vector, $\partial\hat f/\partial x_t$, $\partial\hat f/\partial u_t$ là ma trận Jacobi.
  - Với $\hat f=x+u$: $\lambda_2=2x_2=4$, $\lambda_1=2x_1+\lambda_2=8$, $\partial J/\partial u_1=4$, $\partial J/\partial u_0=8$.
  - Gradient tính trên mô hình, không trên hệ thật; mô hình bảng hay trình mô phỏng hộp đen không dùng được mệnh đề này.
- **Nguồn:** ghi chú bài giảng Bài 11, §4.2 (Mệnh đề 11.32, bản truy hồi ngược của Ví dụ 11.18); `lec-11-topic-16`.
- **Phút, quyết định:** 3; sửa: thêm hình chuỗi xuôi–ngược; "Trực quan." rút còn một mệnh đề.

#### `L11-4-04` Thuật toán tối ưu kế hoạch bằng hạ gradient

- **Hành trình (NT8):** thuật toán (sau lượt tính tay `L11-4-02`, NT-RL-2) → ứng dụng (Ví dụ 11.19, hình) → cách khác (Thuật toán 11.34).
- **Bước tiến (NT29):** lặp lượt xuôi–ngược tới kế hoạch tối ưu $(-1{,}2;\,-0{,}4)$, $J^*=2{,}40$.
- **Mặt trang** (41 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Thuật toán 11.33.** **Đầu vào:** $x_0$, $\hat f$ và $c$ khả vi, $h$, $\eta$, ngưỡng $\theta$. **Đầu ra:** $u_{0:h-1}$."
  - "Lặp: lượt xuôi tính $x_{1:h}$, $J$; lượt ngược tính $\lambda_{h:1}$, $\nabla J$; $u\leftarrow u-\eta\nabla J$; dừng khi $\lVert\nabla J\rVert\le\theta$."
  - "**Ví dụ 11.19** (hình): kế hoạch tối ưu $(-1{,}2;\,-0{,}4)$, $J^*=2{,}40$."
  - "**Cách khác:** phương pháp entropy chéo (cross-entropy method, CEM) chỉ cần lượt xuôi."
- **Bố cục, mật độ:** Thuật toán 11.34 chỉ một dòng "Cách khác:" (Q15: phương pháp entropy chéo chỉ ở ghi chú).
- **Trên 40 sau lượt rút chữ (mục 8):** 41, trang thuật toán.
- **Hình:** MỚI H16 `ke-hoach-xe-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Điểm dừng: $4+3u_0+u_1=0$, $2+u_0+2u_1=0$; Hessian $\begin{pmatrix}6&2\\2&4\end{pmatrix}$ xác định dương, nên đó là cực tiểu toàn cục.
  - Bước hạ gradient của trang trước còn cách tối ưu $0{,}48$.
  - Phương pháp entropy chéo rút nhiều kế hoạch, giữ các mẫu ưu tú, rút tiếp quanh chúng; Ví dụ 11.20 của ghi chú bài giảng tính một vòng.
  - Phương pháp entropy chéo là Thuật toán 11.34 của ghi chú bài giảng.
- **Nguồn:** ghi chú bài giảng Bài 11, §4.2 (Thuật toán 11.33, Ví dụ 11.19), §4.3 (Thuật toán 11.34, Ví dụ 11.20); `lec-11-topic-16`.
- **Phút, quyết định:** 2,5; sửa: bảng nghiệm thay bằng hình ba kế hoạch; dòng entropy chéo rút còn một câu; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-4-08` Bài tập: kế hoạch hai bước từ $x_0=1$

- **Hành trình (NT8):** kiểm tra (bài tập có lời giải).
- **Bước tiến (NT29):** kiểm tra cụm gradient ngay sau thuật toán: hai cách tính gradient, một bước hạ gradient, điểm dừng; lời giải trên mặt trang.
- **Mặt trang** (45 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi (Bài tập 11.6):** mô hình $\hat f(x,u)=x+u$, chi phí $x_{t+1}^2+u_t^2$, $h=2$, $x_0=1$."
  - "(a) Tính gradient tại $(0;\,0)$ bằng khai triển và bằng truy hồi ngược. (b) Thực hiện một bước $\eta=0{,}1$. (c) Tìm kế hoạch tối ưu và $J^*$."
  - "**Lời giải:** (a) khai triển: $\partial J/\partial u_0=4$, $\partial J/\partial u_1=2$; truy hồi ngược: $\lambda_2=2$, $\lambda_1=4$, $\nabla J=(4;\,2)$."
  - | kế hoạch $(u_0;\,u_1)$ | $x_1$; $x_2$ | $J$ |
  - | (b) $(-0{,}4;\,-0{,}2)$ | $0{,}6$; $0{,}4$ | $0{,}72$ |
  - | (c) $(-0{,}6;\,-0{,}2)$ | $0{,}4$; $0{,}2$ | $0{,}6$ |
- **Bố cục, mật độ:** Bảng khuôn T3 hai hàng, fragment.
- **Trên 40 sau lượt rút chữ (mục 8):** 45, đề bài tập: giữ câu chữ đề Bài tập 11.6 (NT24).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài tập kiểm ba việc: hai cách tính gradient cho cùng kết quả, một bước hạ gradient, điểm dừng của $J$. Gợi ý: so với Ví dụ 11.18, 11.19, chỉ đổi $x_0$.
  - Hệ điểm dừng $2+3u_0+u_1=0$, $1+u_0+2u_1=0$; $J$ bậc hai thuần nhất theo $(x_0,u)$, nên $J^*=2{,}40/4=0{,}6$, đúng luật $u_0^*=-0{,}6x_0$.
  - Mọi kế hoạch tới đây tính trên mô hình $x+u$; câu hỏi tiếp theo là kế hoạch đó lệch bao nhiêu trên hệ thật.
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập 11.6 và lời giải; `lec-11-topic-27`.
- **Phút, quyết định:** 2; sửa: đặt ngay sau `L11-4-04`, trước sai số tích lũy (NT29; cổng 2); dòng kết "$J$ bậc hai thuần nhất …" xuống ghi chú diễn giả; đề tách hai dòng; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-4-06` Sai số mô hình tích lũy

- **Hành trình (NT8):** vấn đề (câu nối và Ví dụ 11.21, hình) → trực quan → phát biểu (Mệnh đề 11.36, kết quả phụ).
- **Bước tiến (NT29):** mô hình sai làm kế hoạch vòng hở lệch dần: sai số tăng theo cấp số nhân của số bước.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Hệ thật $f(x,u)=1{,}2x+u$ khác mô hình $\hat f(x,u)=x+u$."
  - "**Ví dụ 11.21** (hình): $u\equiv0$, $x_0=2$; sai số dự báo $e_k$: $0{,}4$; $0{,}88$; $1{,}456$; $2{,}1472$; $2{,}9766$."
  - "**Trực quan.** Mỗi bước: $e_{k+1}=1{,}2\,e_k+0{,}4$."
  - "**Mệnh đề 11.36.** **Giả thiết:**"
    - "$f$ Lipschitz theo $x$ với hằng số $L$; chuỗi hành động cố định;" (gạch con)
    - "sai số một bước $\le\bar e$ trên quỹ đạo dự báo. **Kết luận:** $e_k\le\bar e\,(L^k-1)/(L-1)$, $L\ne1$." (gạch con)
- **Bố cục, mật độ:** Năm giá trị $e_k$ trên hình có trong chữ (NT25).
- **Trên 40 sau lượt rút chữ (mục 8):** 43: Mệnh đề 11.36 giữ đủ ba giả thiết (NT2).
- **Hình:** có sẵn `sai-so-tich-luy-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Chứng minh: thêm bớt $f(\hat x_j,u_j)$, bất đẳng thức tam giác và tính Lipschitz cho $e_{j+1}\le Le_j+\bar e$, rồi quy nạp.
  - Ở ví dụ, $\bar e=0{,}4$, $L=1{,}2$, và (4.4) cho $2(1{,}2^k-1)$, trùng $e_k$: chặn đạt dấu bằng.
  - Mệnh đề chỉ cho chuỗi hành động cố định (vòng hở); khi hành động tính lại từ trạng thái thật, hai quỹ đạo nhận hành động khác nhau.
  - Chân trời dài làm (4.4) lớn, và gradient qua $h$ lần nhân $\partial\hat f/\partial x$ có thể bùng nổ hoặc tiêu biến.
  - Mỗi bước, sai số cũ nhân hệ số Lipschitz $1{,}2$ rồi cộng sai số một bước $0{,}4$.
- **Nguồn:** ghi chú bài giảng Bài 11, §4.4 (Ví dụ 11.21, Mệnh đề 11.36); Goodfellow, Bengio và Courville (2016); `lec-11-topic-19`.
- **Phút, quyết định:** 2,5; sửa: dòng 1 là câu nối từ cụm gradient (NT13; cổng 2); "Trực quan." viết bằng số, không dùng $L$ trước mệnh đề (NT9; cổng 2); giả thiết chia hai gạch con; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-4-05` Điều khiển dự báo theo chân trời lùi

- **Hành trình (NT8):** vấn đề → định nghĩa (Định nghĩa 11.37) → ví dụ (Ví dụ 11.22, 11.23, hình); trực quan ở ghi chú diễn giả.
- **Bước tiến (NT29):** vòng kín sửa lệch: lập lại kế hoạch từ trạng thái thật mỗi bước, luật $u_t=-0{,}6x_t$ vẫn co trên hệ thật.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Trên hệ thật, kế hoạch vòng hở $(-1{,}2;\,-0{,}4)$ cho $x_2=1{,}04$ thay vì $0{,}4$."
  - "**Định nghĩa 11.37.** Điều khiển dự báo (model predictive control, MPC, receding horizon control):"
    - "mỗi bước, giải (4.1) từ $x_t$ thật, chỉ thực hiện $u^*_0(x_t)$." (gạch con)
  - "**Ví dụ 11.22, 11.23** (hình): $u_t=-0{,}6x_t$; mô hình: $x_{t+1}=0{,}4x_t$; hệ thật: $x_{t+1}=0{,}6x_t$."
- **Bố cục, mật độ:** Dòng 1 lấy kết quả vòng hở của Ví dụ 11.23 làm vấn đề (ghi chú §4.5 mở bằng câu định tính; mục 10, S6). Định nghĩa 11.37 chia một gạch con.
- **Trên 40 sau lượt rút chữ (mục 8):** 42: ba tên tiếng Anh của điều khiển dự báo (VP2).
- **Hình:** MỚI H17 `xe-tren-duong-ray-slide.svg` (cột phải; bản trang chiếu của hình ghi chú).
- **Ghi chú diễn giả:**
  - Một cách trực quan, tác tử chỉ thực hiện hành động đầu của kế hoạch, quan sát vị trí thật rồi lập kế hoạch lại.
  - Luật: với $x_0$ tổng quát, điểm dừng cho $u_0=-0{,}6x_0$, $u_1=-0{,}2x_0$; quỹ đạo trên mô hình $2;\ 0{,}8;\ 0{,}32;\ 0{,}128$, trên hệ thật $2;\ 1{,}2;\ 0{,}72;\ 0{,}432$; vòng hở trên hệ thật $2;\ 1{,}2;\ 1{,}04$.
  - Thuật toán 11.38 chạy Thuật toán 11.33 từ $x_t$ ở mỗi bước; vòng kín chỉ co khi hệ thật $x'=ax+u$ có $-0{,}4<a<1{,}6$ (Bài tập 11.11, tự làm); Tình huống 11.1 học mô hình bằng bình phương tối thiểu và cho hệ số $0{,}4412$.
  - Mọi phương pháp tới đây chọn từng hành động một bước; kế hoạch xa $h$ bước phải tối ưu $h$ hành động.
  - Vòng kín co hệ số $0{,}4$ trên mô hình và $0{,}6$ trên hệ thật, nên vẫn đưa xe về $0$ khi mô hình sai.
- **Nguồn:** ghi chú bài giảng Bài 11, §4.5 (Ví dụ 11.22, Định nghĩa 11.37, Thuật toán 11.38, Ví dụ 11.23), Tình huống 11.1; Bertsekas (2019), §2.5.1; `lec-11-topic-17`.
- **Phút, quyết định:** 3; gộp: `L11-4-05` cũ và `L11-4-07` cũ (thôi dùng mã `L11-4-07`); bốn quỹ đạo thành hình; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

### Mạch 5. Học tăng cường phân cấp (10 trang, 21 phút)

#### `L11-5-00` 5. Học tăng cường phân cấp (trang tiêu đề mạch), điểm vào mạch 5

- **Hành trình (NT8):** —.
- **Bước tiến (NT29):** —.
- **Mặt trang:**
  - `h2`: "5. Học tăng cường phân cấp" (`span.strand-number` "5.").
  - `p.strand-lead`: "Quyết định "đi tới cửa" gộp nhiều bước đi, nên một vòng lặp giá trị đưa giá trị qua cả một phòng." (22 âm tiết).
  - `p.strand-keys`: "tùy chọn · mô hình tùy chọn · lặp giá trị với tùy chọn · Q-learning trên tùy chọn".
- **Bố cục, mật độ:** `h2`, dòng dẫn, `strand-keys` như mục 2.
- **Hình:** — (NT12).
- **Ghi chú diễn giả:**
  - Gradient qua mô hình và điều khiển dự báo vẫn chọn từng hành động một bước của MDP, gọi là bước gốc.
  - Tác tử gộp nhiều bước gốc thành một tùy chọn, tính mô hình của tùy chọn, rồi lặp giá trị hoặc Q-learning trên tùy chọn.
  - Kết quả được trao cho phần tổng kết: $v_\Omega\le v_*$, bằng nhau khi tập tùy chọn chứa mọi hành động một bước.
- **Nguồn:** ghi chú bài giảng Bài 11, §5; đoạn kết §4; `lec-11-topic-20`.
- **Phút, quyết định:** 0,5; sửa: dòng dẫn mới (cổng 2: chủ ngữ cụ thể "quyết định đi tới cửa"); `strand-keys` bỏ "bán-MDP" (VP3).

#### `L11-5-01` Ví dụ: hai tùy chọn trên mê cung hai phòng

- **Hành trình (NT8):** vấn đề (NT-RL-3, có nhắc lại lặp giá trị) → trực quan → ví dụ (Ví dụ 11.24, hình).
- **Bước tiến (NT29):** đặt vấn đề của mạch: lặp giá trị một bước cần hơn sáu lượt quét để giá trị tới $\mathrm A$; hai quyết định thô "đi tới cửa", "đi tới đích".
- **Mặt trang** (39 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Lặp giá trị $V_{k+1}=T_*V_k$ (Thuật toán 04.28) từ $V_0\equiv0$: $V_3(\mathrm A)=0$, $V_6(\mathrm A)=0{,}6103<v_*(\mathrm A)=0{,}6604$."
  - "**Trực quan.** Người đi trong tòa nhà nghĩ "ra cửa phòng", không nghĩ từng bước chân."
  - "**Ví dụ 11.24** (hình): $\omega_1$ "đi tới cửa" dừng khi tới $\mathrm K$; $\omega_2$ "đi tới đích" dừng khi vào $\mathrm Z$."
- **Bố cục, mật độ:** Dòng 1 vừa là câu vấn đề của mạch (NT13) vừa nhắc lại Thuật toán 04.28 (chuyển từ `L11-1-02`).
- **Hình:** MỚI H18 `tuy-chon-mui-ten-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Câu giới hạn: mọi phương pháp tới đây chọn từng hành động một bước; lặp giá trị đẩy giá trị lùi một bước sau mỗi lượt quét.
  - Học tăng cường phân cấp (hierarchical reinforcement learning) dùng các quyết định thô; gộp nhiều bước thời gian thành một quyết định gọi là trừu tượng thời gian (temporal abstraction).
  - $\omega_1$ bắt đầu được ở $\mathrm A$, $\mathrm B$, $\mathrm E$, $\mathrm F$, đi $\mathrm A,\mathrm E,\mathrm F\mapsto\rightarrow$, $\mathrm B\mapsto\downarrow$; $\omega_2$ bắt đầu được ở $\mathrm C$, $\mathrm D$, $\mathrm K$, đi $\mathrm C,\mathrm K\mapsto\rightarrow$, $\mathrm D\mapsto\downarrow$; trượt chỉ làm ở yên, nên mỗi tùy chọn tới đích của nó với xác suất $1$.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.1 (Ví dụ 11.24 và đoạn trước), Ví dụ 11.26 (bảng lượt quét); Sutton và Barto (2018), §17.2, tr. 461; `lec-11-topic-20`.
- **Phút, quyết định:** 2,5; sửa: thêm hình hai tùy chọn không có số mô hình (số mô hình là kết quả của `L11-5-03`, NT9); "Nhắc lại:" lặp giá trị đặt tại chỗ dùng.

#### `L11-5-02` Tùy chọn và chính sách phân cấp

- **Hành trình (NT8):** định nghĩa (Định nghĩa 11.40, 11.41).
- **Bước tiến (NT29):** gọi tên chính xác hai quyết định thô: tùy chọn, chính sách phân cấp.
- **Mặt trang** (44 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Định nghĩa 11.40.** Tùy chọn (option) $\omega=\langle\mathcal I_\omega,\pi_\omega,\beta_\omega\rangle$:"
  - "tập khởi đầu (initiation set) $\mathcal I_\omega\subseteq\mathcal S$;"
  - "chính sách $\pi_\omega$ Markov dừng;"
  - "hàm kết thúc (termination function, termination condition) $\beta_\omega(s)$: xác suất dừng tại $s$."
  - "**Định nghĩa 11.41.** Chính sách phân cấp (hierarchical policy) $\mu(\cdot\mid s)$ trên $\Omega(s)=\{\omega:s\in\mathcal I_\omega\}$: chọn $\omega$, chạy tới khi kết thúc; giá trị $v_\mu$."
- **Bố cục, mật độ:** Ba thành phần của tùy chọn thành danh sách (VP11). Hai định nghĩa của cùng §5.1 trên một trang, như ghi chú; $\Omega(s)$ và $v_\mu$ nêu trong Định nghĩa 11.41 như ghi chú (trước đây ở `L11-5-05`).
- **Trên 40 sau lượt rút chữ (mục 8):** 44: ba thành phần của tùy chọn và hai tên tiếng Anh của hàm kết thúc (VP2).
- **Hình:** — (hình H18 ở trang trước).
- **Ghi chú diễn giả:**
  - Định nghĩa giả thiết $\{s:\beta_\omega(s)<1\}\subseteq\mathcal I_\omega$ và $\beta_\omega=1$ tại trạng thái kết thúc.
  - Tùy chọn có thể không kết thúc: với $\pi_{\omega_1}(\mathrm A)=\leftarrow$ và $\beta_{\omega_1}(\mathrm A)=0$, tác tử ở yên tại $\mathrm A$ mãi mãi.
  - Chính sách mà $\mu$ sinh ra trên MDP gốc nói chung không Markov theo trạng thái, vì hành động tiếp theo phụ thuộc tùy chọn đang chạy.
  - Sutton và Barto viết tùy chọn là $\langle\pi_\omega,\gamma_\omega\rangle$ với $\beta_\omega=1-\gamma_\omega$.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.1 (Định nghĩa 11.40, 11.41); Sutton và Barto (2018), tr. 462; Sutton, Precup và Singh (1999), tr. 186–187; `lec-11-topic-20`.
- **Phút, quyết định:** 2; sửa: rút chữ (76 → 54); $\tau$ chuyển sang `L11-5-04`, nơi (5.1) dùng (cổng 2); $v_\mu$ chuyển sang `L11-5-05`; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-03` Ví dụ: mô hình của hai tùy chọn

- **Hành trình (NT8):** trực quan → ví dụ tính tay (Ví dụ 11.25).
- **Bước tiến (NT29):** tính mô hình của hai tùy chọn; chạy $\omega_1$ rồi $\omega_2$ từ $\mathrm A$ cho đúng $v_*(\mathrm A)$.
- **Mặt trang** (40 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Trực quan.** Mô hình của một tùy chọn: phần thưởng chiết khấu $r$, hệ số chuyển $p$ đã gồm chiết khấu."
  - "Bước đi đúng cần $j$ lần thử với xác suất $0{,}2^{j-1}\cdot0{,}8$; thừa số $\rho=\sum_j\gamma^j0{,}2^{j-1}0{,}8=0{,}8780$."
  - "$\omega_1$: $r=0$; $p(\mathrm K\mid s,\omega_1)$ bằng $\rho$ tại $\mathrm F$, $\rho^2=0{,}7710$ tại $\mathrm B,\mathrm E$, $\rho^3=0{,}6769$ tại $\mathrm A$."
  - "$\omega_2$: $r(s,\omega_2)$ bằng $0{,}8566$ tại $\mathrm C$, bằng $0{,}8/0{,}82=0{,}9756$ tại $\mathrm K$, $\mathrm D$."
  - "**Diễn giải:** $\rho^3\cdot0{,}9756=v_*(\mathrm A)=0{,}6604$."
- **Bố cục, mật độ:** Mọi hệ số $p$, $r$ trên hình có trong chữ (NT25). "Trực quan." một dòng. Dữ kiện của bảy ô.
- **Hình:** có sẵn `tuy-chon-hai-phong-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - $\rho=0{,}72/0{,}82$: một bước đi đúng cần $j$ lần thử khi $j-1$ lần đầu trượt, mỗi lần thử tốn một bước, nên thừa số là $\gamma^j$; các bước đi đúng độc lập, nên $d$ bước cho $\rho^d$.
  - Tại $\mathrm K$, $\mathrm D$: $r=\mathbb E[\gamma^{\tau-1}]=\rho/\gamma$; tại $\mathrm C$: $r=\rho^2/\gamma$.
  - Đọc hình: mũi tên là $\pi_\omega$; số trong ô phòng trái là $p$ của việc tới $\mathrm K$, số trong ô phòng phải là $r$.
  - Mô hình của một tùy chọn đóng vai mô hình một bước của hành động: chạy hết tùy chọn thì nhận bao nhiêu phần thưởng chiết khấu và kết thúc ở đâu; chiết khấu theo số bước nằm trong hệ số chuyển.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.2 (Ví dụ 11.25); `lec-11-topic-21`.
- **Phút, quyết định:** 2,5; giữ (đổi số); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-04` Mô hình tùy chọn

- **Hành trình (NT8):** định nghĩa (Định nghĩa 11.42) → kết quả phụ (Mệnh đề 11.43).
- **Bước tiến (NT29):** phát biểu mô hình của mọi tùy chọn; tổng hệ số chuyển không quá $\gamma$.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Định nghĩa 11.42.** Mô hình tùy chọn (option model) của $\omega$ tại $s\in\mathcal I_\omega$, với $\tau$ là bước dừng đầu tiên, $\Pr\{\tau<\infty\}=1$ (5.1):"
  - "$$r(s,\omega)=\mathbb E\bigl[R_1+\gamma R_2+\dots+\gamma^{\tau-1}R_\tau\mid S_0=s,\omega\bigr],\qquad p(s'\mid s,\omega)=\sum_{k\ge1}\gamma^k\Pr\{S_k=s',\tau=k\mid S_0=s,\omega\}.$$"
  - "Hành động $a$ là tùy chọn với $\pi_\omega\equiv a$, $\beta_\omega\equiv1$; hệ số chuyển của nó là $\gamma\,p(s'\mid s,a)$."
  - "**Diễn giải:** $p(\mathrm K\mid\mathrm F,\omega_1)=0{,}8780$, dù $\omega_1$ chắc chắn tới $\mathrm K$."
  - "**Mệnh đề 11.43.** **Giả thiết:** $\Pr\{\tau<\infty\}=1$. **Kết luận:** $\sum_{s'\in\mathcal S^+}p(s'\mid s,\omega)=\mathbb E[\gamma^\tau\mid S_0=s,\omega]\le\gamma$."
- **Bố cục, mật độ:** Công thức (5.1) hiển thị, ngắt `aligned` ở 390 px. Dòng "Hành động $a$ là tùy chọn…" chuyển từ `L11-5-02`, nối với câu "với hành động một bước, $p$ là xác suất chuyển nhân $\gamma$" của ghi chú sau Định nghĩa 11.42.
- **Trên 40 sau lượt rút chữ (mục 8):** 43: thêm dòng hành động là tùy chọn (chuyển từ trang trước).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - (5.1) trùng (17.2)–(17.3) của Sutton và Barto; với hành động một bước, $p$ là xác suất chuyển nhân $\gamma$.
  - Chứng minh Mệnh đề 11.43: đổi thứ tự tổng theo $s'$ và $k$, rồi dùng $\tau\ge1$. Ở Ví dụ 11.25, tổng tại $\mathrm A$ là $0{,}6769\le0{,}9$; dấu bằng khi và chỉ khi $\tau=1$ hầu chắc chắn.
  - Tổng hệ số không quá $\gamma$ là bước then chốt cho hệ số co của lặp giá trị với tùy chọn.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.2 (Định nghĩa 11.42, Mệnh đề 11.43); Sutton và Barto (2018), tr. 462; Sutton, Precup và Singh (1999), tr. 189; `lec-11-topic-21`.
- **Phút, quyết định:** 2; sửa: dòng "Chứng minh." xuống ghi chú diễn giả; định nghĩa $\tau$ (bước dừng đầu tiên) chuyển từ `L11-5-02` (cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-05` Phương trình Bellman cho chính sách phân cấp

- **Hành trình (NT8):** nhắc lại → trực quan → phát biểu (Định lý 11.44, kết quả chính).
- **Bước tiến (NT29):** giá trị của chính sách phân cấp thỏa một phương trình Bellman trên tùy chọn.
- **Mặt trang** (36 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Nhắc lại:** $v_\pi(s)=\sum_a\pi(a\mid s)\bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_\pi(s')\bigr]$ (Định lý 03.21)."
  - "**Trực quan.** Tùy chọn chạy xong đóng vai một hành động."
  - "**Định lý 11.44.** **Giả thiết:** $\pi_\omega$ Markov dừng; $\beta_\omega$, $\mu$ chỉ phụ thuộc trạng thái; mọi tùy chọn có $\Pr\{\tau<\infty\}=1$."
  - "**Kết luận:** $v_\mu$ thỏa (5.2):"
  - "$$v_\mu(s)=\sum_{\omega\in\Omega(s)}\mu(\omega\mid s)\Bigl[r(s,\omega)+\sum_{s'\in\mathcal S^+}p(s'\mid s,\omega)\,v_\mu(s')\Bigr].$$"
- **Bố cục, mật độ:** Công thức (5.2) hiển thị. Kết quả chính giữ đủ giả thiết riêng.
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Số hạng trong ngoặc là $q_\mu(s,\omega)$; chiết khấu nằm trong $p$, nên tùy chọn dài ngắn khác nhau được so trên cùng thang thời gian gốc.
  - Với $\Omega(s)$ chỉ gồm hành động một bước, (5.2) trở về Định lý 03.21; $v_\mu=0$ tại trạng thái kết thúc.
  - Định lý cần mỗi tùy chọn chạy tới khi kết thúc; ngắt tùy chọn trước $\tau$, hay chính sách cấp trên dùng lịch sử, đều vi phạm giả thiết.
  - Ở các thời điểm chọn, quá trình là một quá trình quyết định bán-Markov (semi-Markov decision process, SMDP), gọi tắt là bán-MDP (Nhận xét 11.45).
  - Một tùy chọn chạy xong đóng vai một hành động một bước của phương trình Bellman.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.2 (Định lý 11.44, Nhận xét 11.45); Sutton, Precup và Singh (1999), (8), tr. 190, Định lý 1; `lec-11-topic-21`.
- **Phút, quyết định:** 2,5; sửa: giả thiết gọn, giả thiết nền ở `L11-1-02`; "Trực quan." một câu; định nghĩa $\Omega(s)$ trước (5.2) (NT9; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-06` Ý tưởng chứng minh: phương trình Bellman cho chính sách phân cấp

- **Hành trình (NT8):** ý tưởng chứng minh (NT6) → kỹ thuật (NT7).
- **Bước tiến (NT29):** vì sao đúng: bốn bước, giả thiết vào ở bước 1 và bước 3.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "1. Tách tại $\tau$ (giả thiết: $\Pr\{\tau<\infty\}=1$):"
  - "$$G_0=\sum_{t<\tau}\gamma^tR_{t+1}+\gamma^\tau G_\tau.$$"
  - "2. Phần đầu có kỳ vọng $r(s,\omega)$, theo (5.1)."
  - "3. Trên $\{\tau=k,S_k=s'\}$, phần sau có kỳ vọng $v_\mu(s')$ (giả thiết: $\pi_\omega$ Markov, $\beta_\omega$ và $\mu$ theo trạng thái); tổng: $\sum_{s'}p(s'\mid s,\omega)v_\mu(s')$."
  - "4. Trung bình theo $\mu(\omega\mid s)$: (5.2)."
  - "**Kỹ thuật.** Tách lợi tức tại thời điểm dừng (hình)."
- **Bố cục, mật độ:** Trang ý tưởng chứng minh của kết quả chính (Q16); bốn bước đánh số; hình H23 (dải thời gian tách tại $\tau$) ở cột phải.
- **Trên 40 sau lượt rút chữ (mục 8):** 43: trang ý tưởng chứng minh, "(giả thiết …)" ở bước dùng (NT6).
- **Hình:** MỚI H23 `tach-loi-tuc-tai-tau-slide.svg` (cột phải; xem mục 7.1).
- **Ghi chú diễn giả:**
  - Bước 3 dùng lập luận của Bổ đề 03.20 tại thời điểm cố định $k$, rồi lấy kỳ vọng theo lịch sử; thừa số $\gamma^k$ gộp vào $p(s'\mid s,\omega)$; đổi thứ tự tổng được vì $v_\mu$ bị chặn.
  - Bỏ "kết thúc với xác suất $1$": không có $\tau$ hữu hạn để tách ở bước 1. Bỏ "$\mu$ chỉ phụ thuộc trạng thái": phần sau $\tau$ phụ thuộc lịch sử.
  - Kỹ thuật tách tại thời điểm dừng cũng là lập luận của Q-learning bán-MDP.
  - Bước 3: trên biến cố $\{\tau=k,S_k=s'\}$, phần lợi tức sau $\tau$ phân phối như quá trình theo $\mu$ xuất phát từ $s'$.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.2, chứng minh Định lý 11.44; `lec-11-topic-21`.
- **Phút, quyết định:** 2,5; sửa: rút chữ (67 → 56); dòng "Kỹ thuật." gọn; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-07` Lặp giá trị với tùy chọn

- **Hành trình (NT8):** công thức → ví dụ tính tay (Ví dụ 11.26, hình) → phát biểu (Định lý 11.46, kết quả phụ) → thuật toán (Thuật toán 11.47, một dòng).
- **Bước tiến (NT29):** trả lời câu hỏi của mạch bằng lặp giá trị: hai vòng cho $v_*(\mathrm A)$, lặp một bước sau sáu lượt quét mới đạt $0{,}6103$.
- **Mặt trang** (42 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Thay $\sum_\omega\mu(\omega\mid s)$ trong (5.2) bằng $\max_\omega$:"
  - "$$(T_\Omega V)(s)=\max_{\omega\in\Omega(s)}\Bigl[r(s,\omega)+\sum_{s'}p(s'\mid s,\omega)V(s')\Bigr].$$"
  - "**Ví dụ 11.26** (hình): $V_0\equiv0$; tùy chọn: $V_2(\mathrm A)=0{,}6604$; một bước: $V_6(\mathrm A)=0{,}6103$."
  - "**Định lý 11.46.** **Giả thiết:** như Định lý 11.44; $\Omega(s)$ hữu hạn; mô hình tùy chọn đúng."
  - "**Bảo đảm:** $T_\Omega$ co hệ số $\gamma$; $V_k\to v_\Omega=\sup_\mu v_\mu$; $v_\Omega\le v_*$, bằng nhau khi $\Omega(s)\supseteq\mathcal A(s)$."
  - "**Thuật toán 11.47** lặp $V\leftarrow T_\Omega V$ tới khi $\lVert V_{k+1}-V_k\rVert_\infty\le\theta$."
- **Bố cục, mật độ:** Nhãn "Bảo đảm:" cho kết quả hội tụ (P3). "Chứng minh." ở ghi chú diễn giả.
- **Trên 40 sau lượt rút chữ (mục 8):** 42: Định lý 11.46 giữ đủ giả thiết và ba phần kết luận (NT2).
- **Hình:** MỚI H19 `gia-tri-A-theo-vong-slide.svg` (cột phải).
- **Ghi chú diễn giả:**
  - Bảng lặp giá trị một bước tại $\mathrm A$ theo lượt quét 1–6: $0$; $0$; $0$; $0{,}2986$; $0{,}5136$; $0{,}6103$. Với tùy chọn: vòng 1 cho phòng phải, vòng 2 cho $V_2(\mathrm A)=0{,}6769\cdot0{,}9756=0{,}6604$.
  - Chứng minh (a), (b): Bổ đề 04.23 và Mệnh đề 11.43 cho hệ số co $\gamma$, rồi Định lý 04.5.
  - Bỏ "$\Omega(s)\supseteq\mathcal A(s)$": nếu phòng trái chỉ có một tùy chọn quay về $\mathrm A$, $v_\Omega=0<v_*$ ở đó. Trên mê cung, hai tùy chọn đi đúng đường ngắn nhất nên $v_\Omega=v_*$.
  - Phải cộng cả phép tính mô hình tùy chọn khi so chi phí với lặp giá trị một bước.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.3 (Ví dụ 11.26, Định lý 11.46, Thuật toán 11.47); Sutton và Barto (2018), §17.2, tr. 463; `lec-11-topic-22`.
- **Phút, quyết định:** 2,5; sửa: bảng so sánh thành đồ thị; Thuật toán 11.47 gộp một dòng; $v_\Omega$ gọi tên trên mặt trang (NT9; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-08` Q-learning bán-MDP

- **Hành trình (NT8):** vấn đề (NT-RL-3) → ví dụ tính tay (Ví dụ 11.27, hình; NT-RL-2) → thuật toán (Thuật toán 11.48); kiểm tra ở `L11-6-05` câu (e).
- **Bước tiến (NT29):** trả lời câu hỏi của mạch khi không có mô hình tùy chọn: một cập nhật (5.3) đưa giá trị của $\mathrm K$ về $\mathrm B$ qua ba bước gốc, chiết khấu $\gamma^k$.
- **Mặt trang** (50 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Không có mô hình tùy chọn, tác tử học $Q(s,\omega)$ từ lần chạy thật."
  - "**Ví dụ 11.27** (hình): tại $\mathrm B$, $\omega_1$ tới $\mathrm K$ sau $k=3$ bước; $Q(\mathrm B,\omega_1)=0$, $\alpha=0{,}5$:"
  - | cặp | mục tiêu | sai lệch | giá trị mới |
  - | $(\mathrm B,\omega_1)$ | $\gamma^3\cdot0{,}9=0{,}6561$ | $0{,}6561$ | $0{,}32805$ |
  - "**Thuật toán 11.48** (quá trình quyết định bán-Markov, semi-Markov decision process, SMDP). Chạy $\omega$ từ $s$, dừng ở $S_k$ sau $k$ bước; cập nhật (5.3):"
  - "$$Q(s,\omega)\leftarrow Q(s,\omega)+\alpha\Bigl[\sum_{j=1}^k\gamma^{j-1}R_j+\gamma^k\max_{\omega'}Q(S_k,\omega')-Q(s,\omega)\Bigr].$$"
- **Bố cục, mật độ:** Ví dụ đứng trước thuật toán như ghi chú §5.3 (NT2, NT-RL-2). Bảng khuôn T1 một hàng. Dòng 1 tách khỏi tên quá trình để mỗi gạch ≤ 2 dòng hiển thị.
- **Trên 40 sau lượt rút chữ (mục 8):** 50, trang thuật toán: tên tiếng Anh của bán-MDP (VP2), bảng khuôn T1.
- **Hình:** MỚI H20 `q-learning-ban-mdp-slide.svg` (dải ngang).
- **Ghi chú diễn giả:**
  - Dữ kiện đầy đủ: một lần trượt trên đường, phần thưởng trên đường bằng $0$, $\max_{\omega'}Q(\mathrm K,\omega')=Q(\mathrm K,\omega_2)=0{,}9$, $\gamma=0{,}9$.
  - Nhầm lẫn thường gặp: dùng $\gamma$ một lần cho cả tùy chọn, cho mục tiêu $0{,}81$ và giá trị mới $0{,}405$.
  - Với mọi tùy chọn là hành động một bước, $k=1$ và (5.3) là quy tắc của Q-learning; tổng chiết khấu trên đường là mẫu không chệch của $r(s,\omega)$.
  - Thuật toán do Bradtke và Duff đề xuất; học mô hình tùy chọn và học trong tùy chọn là nội dung đọc thêm của ghi chú.
- **Nguồn:** ghi chú bài giảng Bài 11, §5.2 (Nhận xét 11.45), §5.3 (Ví dụ 11.27, Thuật toán 11.48), §5.4; Sutton, Precup và Singh (1999), §3.2, tr. 195–196; Bradtke và Duff (1995); `lec-11-topic-22`.
- **Phút, quyết định:** 1,5; sửa: tên đầy đủ "quá trình quyết định bán-Markov (semi-Markov decision process, SMDP)" trong nhãn thuật toán (VP3, NT21); dữ kiện $Q(\mathrm B,\omega_1)$, $\alpha$ lên dòng ví dụ (NT23; cổng 2); câu dẫn ghi (5.3) (NT26); "Lưu ý:" về $\gamma$ xuống ghi chú diễn giả; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-5-09` Bài tập: mô hình tùy chọn khi trượt nhiều hơn

- **Hành trình (NT8):** kiểm tra (bài tập có lời giải).
- **Bước tiến (NT29):** kiểm tra cụm tùy chọn: tính mô hình tùy chọn qua chuỗi hình học và dùng (5.2); lời giải trên mặt trang.
- **Mặt trang** (43 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi (Bài tập 11.7):** mê cung hai phòng trượt với xác suất $\delta=0{,}5$, $+1$ khi vào $\mathrm Z$, $\gamma=0{,}9$; $\omega_1$, $\omega_2$ như Ví dụ 11.24."
  - "(a) Chứng minh $\rho=(1-\delta)\gamma/(1-\delta\gamma)$. (b) Tính $p(\mathrm K\mid\mathrm B,\omega_1)$, $r(\mathrm K,\omega_2)$ và giá trị của $\mathrm B$ theo "$\omega_1$ rồi $\omega_2$". (c) Kiểm Mệnh đề 11.43."
  - "**Lời giải:** (a) $\rho=\sum_{j\ge1}\gamma^j\delta^{j-1}(1-\delta)=(1-\delta)\gamma/(1-\delta\gamma)$."
  - "(b) $\rho=0{,}8182$; $p(\mathrm K\mid\mathrm B,\omega_1)=\rho^2=0{,}6694$; $r(\mathrm K,\omega_2)=0{,}5/0{,}55=0{,}9091$; $v_\mu(\mathrm B)=0{,}6694\cdot0{,}9091=0{,}6086$."
  - "(c) Tổng hệ số $0{,}6694\le0{,}9$."
- **Bố cục, mật độ:** Đề và lời giải Bài tập 11.7 trên một trang (Q15); đề giữ dữ kiện và câu hỏi (NT24), "$\omega_1$, $\omega_2$ như Ví dụ 11.24" thay câu mô tả lại hai tùy chọn. Dưới trần.
- **Trên 40 sau lượt rút chữ (mục 8):** 43, đề bài tập: giữ câu chữ đề Bài tập 11.7 (NT24).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài tập kiểm việc tính mô hình tùy chọn qua chuỗi hình học và dùng phương trình (5.2). Gợi ý: số lần thử của một bước đi đúng có phân phối hình học.
  - Câu (b): $r(\mathrm K,\omega_2)=\rho/\gamma$, vì phần thưởng $+1$ đến ở bước cuối; $v_\mu(\mathrm K)=r(\mathrm K,\omega_2)$ vì $\omega_2$ kết thúc ở $\mathrm Z$ có giá trị $0$, nên $v_\mu(\mathrm B)=p(\mathrm K\mid\mathrm B,\omega_1)\,v_\mu(\mathrm K)$.
  - Kiểm tra lại: với $\delta=0{,}2$, công thức cho lại $\rho=0{,}8780$. Lỗi thường gặp: lấy $r(\mathrm K,\omega_2)=\rho$, quên rằng phần thưởng đến ở bước $\tau$ nên chiết khấu là $\gamma^{\tau-1}$.
  - Tùy chọn gộp nhiều bước mà vẫn giữ phương trình Bellman và hệ số co $\gamma$; cái giá là phải tính hoặc học mô hình tùy chọn.
  - Câu (a): bước đi đúng xảy ra ở lần thử thứ $j$ với xác suất $\delta^{j-1}(1-\delta)$, khi đó đã qua $j$ bước; chuỗi hình học hội tụ vì $\delta\gamma<1$.
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập 11.7 và lời giải; đoạn kết §5; `lec-11-topic-27`.
- **Phút, quyết định:** 2,5; giữ (khôi phục theo C1; đổi số: Mệnh đề 11.43; dòng kết "Với $\delta=0{,}2$ …" xuống ghi chú diễn giả; đề tách dòng); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

### Mạch 6. Tổng kết (9 trang, 12 phút)

#### `L11-6-00` 6. Tổng kết (trang tiêu đề mạch), điểm vào mạch 6

- **Hành trình (NT8):** —.
- **Bước tiến (NT29):** —.
- **Mặt trang:**
  - `h2`: "6. Tổng kết" (`span.strand-number` "6.").
  - `p.strand-lead`: "Mỗi cách dùng mô hình chỉ có bảo đảm khi các giả thiết của nó thỏa." (16 âm tiết).
  - `p.strand-keys`: không có.
- **Bố cục, mật độ:** Không `strand-keys`.
- **Hình:** — (NT12).
- **Ghi chú diễn giả:**
  - Bốn cách dùng mô hình đã có: lập kế hoạch nền với Dyna-Q, rollout và cây tìm kiếm, tối ưu bằng đạo hàm với điều khiển dự báo, lặp giá trị với tùy chọn.
  - Phần tổng kết đặt chúng cạnh nhau theo lúc tính, loại hành động và bảo đảm, trả lời câu hỏi trung tâm và luyện một bài tổng hợp.
- **Nguồn:** ghi chú bài giảng Bài 11, §6; `lec-11-topic-24`.
- **Phút, quyết định:** 0,5; sửa: dòng dẫn mới (cổng 2: bản trước dồn danh từ trừu tượng).

#### `L11-6-01` Bảng tổng kết

- **Hành trình (NT8):** tổng kết (NT15).
- **Bước tiến (NT29):** mỗi kết quả chính một hàng, với giả thiết không được bỏ.
- **Mặt trang** (78 âm tiết, trần 80):
  - | Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán |
  - | 11.5 | $C$ cố định trước; thử độc lập | $\operatorname{Var}\hat p=p(1-p)/C$ |
  - | 11.4 | mô hình cố định, xác định ở mọi cặp | $Q\to\hat q_*$ hầu chắc chắn |
  - | 11.15(b) | $b$ kế đồng khả năng, cùng kỳ vọng | $\sqrt{(b-1)/(bk)}$ |
  - | 11.23, 11.24 | $q_{\pi_0}$ chính xác; $m$ chọn trước, không cắt | $v_{\pi_{\mathrm{ro}}}\ge v_{\pi_0}$; $e^{-m\Delta^2/B^2}$ |
  - | 11.29 | mô hình đúng; cắt ở $D$; (a) UCT nguyên bản, $c_{\mathrm{ucb}}=\sqrt2\,D$; (b) phần thưởng không âm | chọn sai $\to0$; $v_*-v^D_*\le\gamma^D$ |
  - | 11.32 | $\hat f$, $c$ khả vi | $\partial_{u_t}c+\lambda_{t+1}\partial_{u_t}\hat f$ |
  - | 11.36 | $f$ Lipschitz hằng số $L$; chuỗi hành động cố định | $e_k\le\bar e\,(L^k-1)/(L-1)$ |
  - | 11.44, 11.46 | $\Pr\{\tau<\infty\}=1$; mô hình tùy chọn đúng | $T_\Omega$ co hệ số $\gamma$; $v_\Omega\le v_*$ |
- **Bố cục, mật độ:** Bảng P4 `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán` (bảng thứ ba của P4 gộp vào đây, Q16). Trần 80 (NT17).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Các hàng: mô hình đếm (11.5), Q-planning (11.4), cập nhật mẫu (11.15(b)), rollout (11.23, 11.24), UCT (11.29), truy hồi ngược (11.32), sai số tích lũy (11.36), tùy chọn (11.44, 11.46).
  - Giả thiết đầy đủ: 11.5 thêm cùng phân phối; 11.4 thêm mọi cặp chọn vô hạn lần, Robbins–Monro; 11.15(b) thêm phần thưởng $0$, $\alpha_j=1/j$, giá trị kế cố định, độc lập, phương sai $1$; 11.24 thêm mô hình đúng, mô phỏng độc lập; 11.29(a) cần phần thưởng trong $[0,1]$, hành động tối ưu duy nhất, và chỉ được chứng minh cho UCT nguyên bản, không cho Thuật toán 11.28; 11.29(b) cần lợi tức trong $[0,1]$; 11.44, 11.46 thêm $\pi_\omega$ Markov, $\beta_\omega$ và $\mu$ chỉ phụ thuộc trạng thái, $\Omega(s)$ hữu hạn.
- **Nguồn:** ghi chú bài giảng Bài 11, §6.1, Tóm tắt chương; `lec-11-topic-26`.
- **Phút, quyết định:** 1,5; sửa: đổi số hiệu; hàng 11.29 thêm "(b) phần thưởng không âm"; hàng 11.36 thêm giả thiết Lipschitz (NT15; cổng 2).

#### `L11-6-02` So sánh bốn cách dùng mô hình

- **Hành trình (NT8):** tổng kết (P4, bảng phương pháp).
- **Bước tiến (NT29):** bốn phương pháp trên cùng tiêu chí: quy tắc cập nhật, dữ liệu, điều kiện dừng.
- **Mặt trang** (78 âm tiết, trần 80):
  - | Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng |
  - | Dyna-Q (nền) | Q-learning trên mẫu thật và mẫu mô hình | bước thật, mô hình từ chúng | hết bước thật |
  - | UCT (thời điểm quyết định) | chỉ số UCT; $N\leftarrow N+1$, $W\leftarrow W+G$ | mô phỏng trên mô hình mẫu | hết vòng lặp |
  - | Điều khiển dự báo (thời điểm quyết định) | $u\leftarrow u-\eta\nabla J$, giải lại mỗi bước | mô hình khả vi, $x_t$ thật | $\lVert\nabla J\rVert\le\theta$ mỗi bước |
  - | Lặp giá trị với tùy chọn (nền) | $V\leftarrow T_\Omega V$ | mô hình tùy chọn | $\lVert V_{k+1}-V_k\rVert_\infty\le\theta$ |
- **Bố cục, mật độ:** Bảng P4 `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng`. Trần 80 (tiêu đề "So sánh …", NT17).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Theo thời điểm tính, Dyna-Q và lặp giá trị với tùy chọn là lập kế hoạch nền; hai hàng giữa là lập kế hoạch tại thời điểm quyết định, tách theo hành động rời rạc và số thực.
  - Tìm kiếm theo cây trả cạnh gốc có $N$ lớn nhất; điều khiển dự báo dừng mỗi bước khi $\lVert\nabla J\rVert\le\theta$ hoặc hết ngân sách, và dừng hẳn khi hết số bước điều khiển.
  - Khi mô hình sai: Q-planning tiến tới $\hat q_*$ của mô hình; rollout và UCT chọn tốt trên mô hình; vòng hở chịu sai số theo (4.4); lặp giá trị với tùy chọn tiến tới điểm bất động của $T_\Omega$ trên mô hình sai.
- **Nguồn:** ghi chú bài giảng Bài 11, §6.1; `lec-11-topic-24`.
- **Phút, quyết định:** 1,5; sửa: rút ô (97 → 78).

#### `L11-6-03` Vấn đề trung tâm

- **Hành trình (NT8):** tổng kết (NT15).
- **Bước tiến (NT29):** trả lời hai câu hỏi của câu hỏi trung tâm cho cả bài; mỗi dòng nêu vật so sánh của chính nó.
- **Mặt trang** (54 âm tiết; mục tiêu ≤ 40, trần 60):
  - "Dyna-Q: $Q(\mathrm F,\rightarrow)=0{,}225$ sau một lượt; Q-learning: $0$."
  - "Rollout tại $\mathrm F$: từ $0{,}2016$ của $\pi_0$ lên $0{,}8566$."
  - "Điều khiển dự báo: $x_{t+1}=0{,}4x_t$ trên mô hình."
  - "Tùy chọn: $V_2(\mathrm A)=v_*(\mathrm A)$; lặp một bước: $V_6(\mathrm A)=0{,}6103$."
  - "**Khi mô hình sai:** kết quả của Q-planning, rollout, UCT đúng cho MDP của mô hình."
    - "Điều khiển dự báo: $x_{t+1}=0{,}6x_t$; vòng hở: $x_2=1{,}04$. Chỉ Mệnh đề 11.5, 11.36 đo sai số mô hình." (gạch con)
- **Bố cục, mật độ:** Bốn dòng đầu theo bốn mục §6.2, mỗi dòng nêu vật so sánh: Dyna-Q so với Q-learning, rollout so với $\pi_0$, điều khiển dự báo trên mô hình, tùy chọn so với lặp một bước. Chỉ dòng Dyna-Q so với Q-learning, vì ghi chú chỉ có số so sánh đó. Khối "Khi mô hình sai:" theo đoạn cùng tên của §6.2. Hình H21 là hình duy nhất của mạch 6 (NT29).
- **Trên 40 sau lượt rút chữ (mục 8):** 54, trang trả lời câu hỏi trung tâm (tổng kết, trần 80 theo giao việc).
- **Hình:** MỚI H21 `cau-truc-chuong-slide.svg` (cột trái; bản trang chiếu của hình ghi chú).
- **Ghi chú diễn giả:**
  - Nguồn từng dòng: Ví dụ 11.6; Ví dụ 11.13; Ví dụ 11.22; Ví dụ 11.26; Ví dụ 11.23.
  - Hệ số co $0{,}4$ là của luật $u_t=-0{,}6x_t$ trên mô hình $x+u$; trên hệ thật $1{,}2x+u$ luật đó co hệ số $0{,}6$.
  - Mệnh đề 11.4, 11.23, 11.24 và Định lý 11.29 đúng cho MDP của mô hình, không cho môi trường thật; Mệnh đề 11.5 cho phương sai $p(1-p)/C$ của $\hat p$ tại một cặp, Mệnh đề 11.36 chặn sai số dự báo vòng hở.
  - Đọc hình: kinh nghiệm thật vừa cập nhật giá trị vừa cải thiện mô hình; bốn khối dưới là bốn cách dùng mô hình, khối hành động số thực nối thẳng từ kinh nghiệm mô phỏng.
- **Nguồn:** ghi chú bài giảng Bài 11, §6.2, §1.2 (hình cấu trúc chương); `lec-11-topic-24`.
- **Phút, quyết định:** 2,5; sửa: bỏ nhãn "Tốt hơn Q-learning …" gán cho cả bốn dòng; mỗi dòng nêu đúng phép so sánh của ghi chú §6.2; điều khiển dự báo trên hệ thật chuyển sang khối "Khi mô hình sai:" (VP6, NT2; cổng 2); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-6-04` Bài tập: mô hình đếm và tùy chọn trên mê cung hai phòng

- **Hành trình (NT8):** kiểm tra (đề).
- **Bước tiến (NT29):** bài tập tổng hợp (NT-RL-9): nối mô hình đếm của mạch 2 với tùy chọn của mạch 5.
- **Mặt trang** (57 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi (Bài tập 11.10):** trên mê cung hai phòng, các lần thử cho:"
  - | cặp | $C(s,a)$ | số lần đi đúng |
  - | $(\mathrm B,\downarrow)$ | $4$ | $3$ |
  - | $(\mathrm F,\rightarrow)$ | $10$ | $8$ |
  - | $(\mathrm K,\rightarrow)$ | $5$ | $4$ |
  - "(a) Tính mô hình đếm và độ lệch chuẩn ước lượng của $\hat p(\mathrm F\mid\mathrm B,\downarrow)$."
  - "$\omega_1$: $\mathrm B\mapsto\downarrow$, $\mathrm F\mapsto\rightarrow$, dừng khi tới $\mathrm K$; $\omega_2$: $\mathrm K\mapsto\rightarrow$, dừng khi vào $\mathrm Z$. (b) Tính $p(\mathrm K\mid\mathrm B,\omega_1)$, $r(\mathrm K,\omega_2)$ trên mô hình đếm."
  - "(c) Tính $\hat v(\mathrm B)$ theo "$\omega_1$ rồi $\omega_2$". (d) So với $v_*(\mathrm B)=0{,}7522$ và với $0{,}81$ của mô hình tất định."
- **Bố cục, mật độ:** Đề Bài tập 11.10 giữ dữ kiện và câu hỏi (NT24); "mê cung hai phòng ($\gamma=0{,}9$, $+1$ khi vào $\mathrm Z$, không đi đúng thì ở yên)" viết gọn "trên mê cung hai phòng" vì dữ kiện đã có ở `L11-1-06`.
- **Trên 40 sau lượt rút chữ (mục 8):** 57, đề bài tập: giữ câu chữ đề Bài tập 11.10 (NT24).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài tập tổng hợp kiểm việc nối mô hình đếm với mô hình tùy chọn và Q-learning bán-MDP, và việc tách sai số do bất định nhận thức khỏi sai số hệ thống.
  - Gợi ý: một bước đi đúng với xác suất $\hat p$ có thừa số $\hat p\gamma/(1-(1-\hat p)\gamma)$.
  - Giá trị $0{,}81=\gamma^2$ là giá trị của $\mathrm B$ khi mô hình tất định coi mọi bước là đi đúng (Tình huống 11.2).
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập 11.10; Tình huống 11.2; `lec-11-topic-27`.
- **Phút, quyết định:** 1,5; sửa: dữ kiện đếm thành bảng (KaTeX trong ô không tính âm tiết), câu (e) sang `L11-6-05` (72 → 57).

#### `L11-6-05` Bài tập: mô hình đếm và tùy chọn trên mê cung hai phòng

- **Hành trình (NT8):** kiểm tra (lời giải).
- **Bước tiến (NT29):** lời giải trên mặt trang; câu (d) là kết luận về hai loại sai số.
- **Mặt trang** (56 âm tiết; mục tiêu ≤ 40, trần 60):
  - "(e) Tại $\mathrm B$, tác tử chạy $\omega_1$ trên mê cung thật, tới $\mathrm K$ sau $k=2$ bước, phần thưởng trên đường bằng $0$; với $Q(\mathrm B,\omega_1)=0$, $\max_{\omega'}Q(\mathrm K,\omega')=0{,}9756$, $\alpha=0{,}5$, thực hiện một cập nhật (5.3)."
  - "**Lời giải:**"
  - | câu | kết quả |
  - | (a) | $\hat p$: $0{,}75$; $0{,}8$; $0{,}8$; độ lệch chuẩn $0{,}2165$ |
  - | (b), (c) | $p(\mathrm K\mid\mathrm B,\omega_1)=0{,}7648$, $r(\mathrm K,\omega_2)=0{,}9756$, $\hat v(\mathrm B)=0{,}7461$ |
  - | (d) | $-0{,}0061$ (bất định nhận thức); $+0{,}0578$ (mô hình tất định, không giảm khi thêm dữ liệu) |
  - | (e) | mục tiêu $\gamma^2\cdot0{,}9756=0{,}7902$, giá trị mới $0{,}3951$ |
- **Bố cục, mật độ:** Câu (e) là một cập nhật (5.3); kết quả ghi trong hàng (e) với nhãn "mục tiêu", "giá trị mới" như khuôn T1.
- **Trên 40 sau lượt rút chữ (mục 8):** 56, đề bài tập: câu (e) giữ câu chữ (NT24); kết luận (d) trên mặt trang (kiểm lại).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - (a): $\hat p(\mathrm K\mid\mathrm F,\rightarrow)=\hat p(\mathrm Z\mid\mathrm K,\rightarrow)=0{,}8$; độ lệch chuẩn ước lượng $\sqrt{0{,}75\cdot0{,}25/4}=0{,}2165$.
  - (b): bước $\mathrm B\to\mathrm F$ có thừa số $0{,}675/0{,}775=0{,}8710$, bước $\mathrm F\to\mathrm K$ có $0{,}72/0{,}82=0{,}8780$; (c): $0{,}7648\cdot0{,}9756=0{,}7461$.
  - (e): mục tiêu $\gamma^2\cdot0{,}9756=0{,}7902$, sai lệch $0{,}7902$, giá trị mới $0{,}3951$.
  - Kiểm tra lại: với $\hat p(\mathrm F\mid\mathrm B,\downarrow)=0{,}8$, câu (c) cho lại $0{,}7522$. Lỗi thường gặp: dùng $\gamma$ một lần cho cả tùy chọn.
- **Nguồn:** ghi chú bài giảng Bài 11, lời giải Bài tập 11.10; `lec-11-topic-27`.
- **Phút, quyết định:** 2; sửa: lời giải thành bảng `câu | kết quả`, fragment từng hàng (71 → 58); rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-6-06` Câu hỏi tự kiểm tra

- **Hành trình (NT8):** kiểm tra (NT15, NT-RL-9).
- **Bước tiến (NT29):** kiểm bốn phân biệt: $q_*$ và $\hat q_*$; hai loại bất định; $q_{\pi_0}$ chính xác và ước lượng; $v_\Omega$ và $v_*$.
- **Mặt trang** (38 âm tiết; mục tiêu ≤ 40, trần 60):
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - "Q-planning hội tụ tới $q_*$ hay $\hat q_*$?"
  - "$\hat p(\mathrm F\mid\mathrm B,\downarrow)=1$ sau một lần thử, $p=0{,}8$: tính độ lệch chuẩn của $\hat p$."
  - "Mệnh đề 11.23 còn đúng khi $q_{\pi_0}$ thay bằng $\bar G$ với $m=5$?"
  - "$V\leftarrow T_\Omega V$ hội tụ tới đâu khi $\Omega(s)\not\supseteq\mathcal A(s)$?"
- **Bố cục, mật độ:** Mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng." (NT-RL-9). Câu 1, 3, 4 như ghi chú §6.3; câu 2 lệch §6.3 (đề xuất G4, mục 11).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Câu 1: tới $\hat q_*$ của mô hình, khi mô hình cố định, xác định ở mọi cặp, mọi cặp được chọn vô hạn lần, bước học Robbins–Monro (Mệnh đề 11.4).
  - Câu 2: với $C=1$, độ lệch chuẩn của $\hat p$ là $\sqrt{p(1-p)}=0{,}4$; $\hat p=1$ chưa cho biết $p$ (Mệnh đề 11.5, Bài tập 11.2(b)).
  - Câu 3: không, giả thiết "$q_{\pi_0}$ chính xác" bị vi phạm; Mệnh đề 11.24 chỉ cho $\exp(-5\Delta^2)=0{,}8069$.
  - Câu 4: tới $v_\Omega$, điểm bất động của $T_\Omega$, với $v_\Omega\le v_*$, có thể nhỏ hơn ngặt (Định lý 11.46).
- **Nguồn:** ghi chú bài giảng Bài 11, §6.3; `lec-11-topic-24`.
- **Phút, quyết định:** 1; sửa: câu 1 một câu hỏi (VP25); câu 2 có đáp số kiểm được (cổng 2); câu 4 viết bằng ký hiệu đã có; rút chữ 2026-11-20 (NT29; từng dòng cắt ghi ở `scratchpad/lec11/sb2/rut-chu.md`).

#### `L11-6-07` Bài tập về nhà

- **Hành trình (NT8):** tổng kết (NT15).
- **Bước tiến (NT29):** xếp bài theo mạch cung cấp kiến thức cuối cùng.
- **Mặt trang** (49 âm tiết; mục tiêu ≤ 40, trần 60):
  - | Mục | Bài tập |
  - | 2. Tính bất định của môi trường và lập kế hoạch nền | 11.2, 11.4 (trên lớp), 11.12, 11.13, 11.14, 11.16, 11.17, 11.19 |
  - | 3. Tìm kiếm theo cây Monte Carlo | 11.5 (trên lớp), 11.8, 11.18 |
  - | 4. Tối ưu kế hoạch dựa trên đạo hàm | 11.1, 11.6 (trên lớp), 11.11 |
  - | 5. Học tăng cường phân cấp | 11.3, 11.7 (trên lớp), 11.9, 11.10 (trên lớp), 11.15 |
  - "Ghi chú bài giảng · Bài tập"
- **Bố cục, mật độ:** Bảng `Mục | Bài tập`, khớp bảng mở đầu của `exercises.md` trừ chỗ ghi "(trên lớp)". "Ghi chú bài giảng · Bài tập" liên kết `material-viewer.html?doc=materials/lec-11/lecture-note.md&deck=lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` và `doc=materials/lec-11/exercises.md`.
- **Trên 40 sau lượt rút chữ (mục 8):** 49, bảng bài tập về nhà: tên mục trùng tên mạch (NT11).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Bài 11.1–11.11 nằm trong mục Bài tập củng cố của ghi chú bài giảng, có gợi ý và lời giải; bài 11.12–11.19 nằm trong tệp bài tập, lấy từ Sutton và Barto (2018).
  - Bài 11.19 là bài lập trình, chạy thí nghiệm của Bài tập 8.4 trong Sutton và Barto.
- **Nguồn:** ghi chú bài giảng Bài 11, Bài tập củng cố; tệp bài tập Bài 11; `lec-11-topic-27`.
- **Phút, quyết định:** 1; sửa: bỏ "(trên lớp)" sau 11.2 (bài không còn trên trang chiếu); 11.7 giữ "(trên lớp)".

#### `L11-6-08` Tài liệu tham khảo

- **Hành trình (NT8):** tổng kết (NT15).
- **Bước tiến (NT29):** nguồn của bài.
- **Mặt trang** (66 âm tiết, trần 80):
  - "Tạ Việt Cường, Trần Quốc Long. Giáo trình Học tăng cường và lập kế hoạch, Chương 11; mục 4.3.1, 4.3.2, 4.7."
  - "Sutton và Barto (2018). Reinforcement Learning: An Introduction, ấn bản 2: §2.7, §8.1–8.11, §16.6, §17.1–17.2."
  - "Bertsekas (2019), §2.4, §2.5.1, §5.1.2; Bertsekas (2020), §3.1, Mệnh đề 5.4.2."
  - "Sutton, Precup và Singh (1999); Kocsis và Szepesvári (2006); Auer, Cesa-Bianchi và Fischer (2002); Chua và cộng sự (2018)."
- **Bố cục, mật độ:** Trần 80 (NT17, trang tài liệu tham khảo); `deck_lint.py` dùng trần 60 cho tiêu đề này, nên phát hiện `SYLL60` là ngoại lệ đã biết của công cụ (mục 8). Không dòng nối sang Bài 12 theo C3 (Q8; sai khác với NT15 ghi ở mục 10).
- **Hình:** —.
- **Ghi chú diễn giả:**
  - Vai từng nguồn: Sutton và Barto, Chương 8 cho Mục 1–3, §2.7 cho cận tin cậy trên, §17.2 cho tùy chọn; Bertsekas cho rollout và điều khiển dự báo; Sutton, Precup và Singh cho bán-MDP; Kocsis và Szepesvári cho UCT; Auer và cộng sự cho UCB1; Chua và cộng sự cho tập mô hình và PETS.
  - Nguồn khác: Hoeffding (1963); Bertsekas và Tsitsiklis (1996), §5.6; Goodfellow, Bengio và Courville (2016); Kocsis, Szepesvári và Willemson (2006); Bradtke và Duff (1995); Barto, Bradtke và Singh (1995); Deisenroth và Rasmussen (2011); Szepesvári (2010), §4.2.1; Puterman (1994); Silver và cộng sự (2017).
- **Nguồn:** ghi chú bài giảng Bài 11, Hướng dẫn đọc thêm và tài liệu tham khảo; `lec-11-topic-28`.
- **Phút, quyết định:** 0,5; sửa: không có dòng nối sang bài sau (C3, Q8).

## 5. Hành trình khái niệm và lượt tính tay trước thuật toán (NT8, NT29, NT-RL-2)

Mỗi ô ghi trang của bước; "ghi chú diễn giả" là bước đặt ở ghi chú diễn giả của trang ghi kèm; "không áp dụng" có lý do. Không bước nào đảo thứ tự.

| Khái niệm hoặc kết quả | Vấn đề | Trực quan | Ví dụ | Phát biểu | Ý tưởng chứng minh | Ứng dụng | Kiểm tra |
|---|---|---|---|---|---|---|---|
| Mô hình đếm (Định nghĩa 11.1) | `L11-1-06` dòng 3, `L11-2-03` dòng 1 | hình H1, ghi chú diễn giả `L11-2-03` | `L11-2-03` (Ví dụ 11.2) | `L11-2-03` | không áp dụng (định nghĩa) | `L11-2-06` | `L11-6-04` (a) |
| Q-planning (Thuật toán 11.3) | `L11-2-06` dòng 1 | hình H2, ghi chú diễn giả | `L11-2-06` (Ví dụ 11.3) | `L11-2-06` | không áp dụng | `L11-2-07` | `L11-2-11` |
| Hội tụ của Q-planning (Mệnh đề 11.4, phụ) | `L11-2-06` (lặp mãi) | hình H3 | `L11-2-13` (Diễn giải: $0{,}729$ so với $0{,}6604$) | `L11-2-13` | ghi chú diễn giả `L11-2-13` | `L11-2-12` (b) | `L11-6-06` câu 1 |
| Hai loại bất định (Mệnh đề 11.5, Định nghĩa 11.6) | `L11-2-04` dòng 1 (câu nối từ $\hat q_*\ne q_*$) | hình H4, ghi chú diễn giả | hình H4 (Ví dụ 11.4) | `L11-2-04` | ghi chú diễn giả (tổng Bernoulli) | `L11-2-07` dòng 1 | `L11-6-06` câu 2; `L11-6-05` (d) |
| Dyna-Q (Thuật toán 11.8), lập kế hoạch nền (Định nghĩa 11.9) | `L11-2-07` dòng 1 (giới hạn của Q-planning) | hình H5 | `L11-2-07` (Ví dụ 11.6) | `L11-2-08` | không áp dụng | `L11-2-11` | `L11-2-11`, `L11-2-12` |
| Thưởng thăm dò (Định nghĩa 11.11) | `L11-2-14` dòng 1, Ví dụ 11.7 | `L11-2-14` bảng lạc quan, bi quan; hình H6 | `L11-2-09` (Ví dụ 11.8) | `L11-2-09` | không áp dụng | `L11-2-09` Diễn giải | bài về nhà 11.12, 11.13, 11.17 |
| Cập nhật kỳ vọng và cập nhật mẫu (Định nghĩa 11.13, 11.14) | `L11-2-10` dòng 1 (bước (f) chỉ rút một kết cục) | hình H7, ghi chú diễn giả | `L11-2-10` (Ví dụ 11.10) | `L11-2-10` | không áp dụng | `L11-2-15` | bài về nhà 11.1, 11.14 |
| Sai số của cập nhật mẫu (Mệnh đề 11.15, phụ) | `L11-2-10` (một lần rút thì nhiễu) | hình H7 | hình H8 (Ví dụ 11.11) | `L11-2-15` | ghi chú diễn giả | `L11-2-15` Ví dụ 11.11 | bài về nhà 11.1(d) |
| Lập kế hoạch tại thời điểm quyết định (Định nghĩa 11.21) | `L11-3-12` dòng 1 | hình H9 | ghi chú diễn giả `L11-3-12` (cập nhật tại $\mathrm A$ so với thử tại $\mathrm F$) | `L11-3-12` | không áp dụng | `L11-3-01` | bài về nhà 11.1(b) |
| Thuật toán rollout (Thuật toán 11.22) | `L11-3-01` dòng 1 | `L11-3-01` "Trực quan.", hình H10 | `L11-3-01` (Ví dụ 11.12) | `L11-3-02` | không áp dụng | `L11-3-03` | `L11-6-06` câu 3 |
| Tính chất cải thiện (Mệnh đề 11.23, **chính**) | `L11-3-01` ($v_{\pi_0}(\mathrm F)=0{,}2016$) | `L11-3-03` | `L11-3-03` (Ví dụ 11.13, hình H11) | `L11-3-03` | `L11-3-04` | `L11-3-03` | `L11-3-04` Lưu ý (phản ví dụ); `L11-6-06` câu 3 |
| Số mô phỏng (Mệnh đề 11.24, phụ) | `L11-3-05` dòng 1 | hình H12 | `L11-3-05` (Ví dụ 11.14) | `L11-3-05` | ghi chú diễn giả (Hoeffding một phía) | `L11-3-05` | bài về nhà 11.8 |
| Quy tắc cận tin cậy trên (Định nghĩa 11.25) | `L11-3-06` dòng 1 | hình H13 | `L11-3-06` (Ví dụ 11.15) | `L11-3-06` | không áp dụng (Định lý 11.26 dẫn nguồn) | `L11-3-07` | bài về nhà 11.18 |
| MCTS (Định nghĩa 11.27, Thuật toán 11.28) | `L11-3-07` dòng 1 | `L11-3-07` "Trực quan." | `L11-3-07`, `L11-3-08` (Ví dụ 11.16) | `L11-3-08`, `L11-3-09` | không áp dụng | `L11-3-11` | `L11-3-11` |
| Bảo đảm của UCT (Định lý 11.29) | hình H22; ghi chú diễn giả `L11-3-10` (Định lý 11.26 không áp dụng) | hình H22, ghi chú diễn giả | hình H22 ($D=20$, $\gamma^{20}=0{,}1216$) | `L11-3-10` (a), (b) | không áp dụng ((a) dẫn nguồn; (b) ở ghi chú diễn giả) | `L11-6-03` | bài về nhà 11.9(a) |
| Tối ưu kế hoạch (Định nghĩa 11.31) | `L11-4-01` dòng 1 | `L11-4-01` "Trực quan." | `L11-4-01` (Ví dụ 11.17) | `L11-4-02` | không áp dụng | `L11-4-02` (Ví dụ 11.18) | `L11-4-08` |
| Truy hồi ngược (Mệnh đề 11.32, phụ) | `L11-4-03` dòng 1 | `L11-4-03` dòng 1, hình H15 | `L11-4-02` (Ví dụ 11.18, khai triển) | `L11-4-03` | ghi chú diễn giả | `L11-4-04` | `L11-4-08` (a) |
| Hạ gradient (Thuật toán 11.33) | `L11-4-02` (một bước chưa tối ưu) | hình H16 | `L11-4-02` (Ví dụ 11.18) | `L11-4-04` | không áp dụng | `L11-4-04` (Ví dụ 11.19) | `L11-4-08` (b), (c) |
| Sai số tích lũy (Mệnh đề 11.36, phụ) | `L11-4-06` dòng 1, Ví dụ 11.21 | `L11-4-06` "Trực quan." | `L11-4-06` | `L11-4-06` | ghi chú diễn giả | `L11-4-05` dòng 1 | bài về nhà 11.11(c) |
| Điều khiển dự báo (Định nghĩa 11.37) | `L11-4-05` dòng 1 | ghi chú diễn giả `L11-4-05` | `L11-4-05` (Ví dụ 11.22, 11.23, hình H17) | `L11-4-05` | không áp dụng | `L11-6-03` | bài về nhà 11.11 |
| Tùy chọn, chính sách phân cấp (Định nghĩa 11.40, 11.41) | `L11-5-01` dòng 1 | `L11-5-01` "Trực quan." | `L11-5-01` (Ví dụ 11.24, hình H18) | `L11-5-02` | không áp dụng | `L11-5-03` | bài về nhà 11.3 |
| Mô hình tùy chọn (Định nghĩa 11.42, Mệnh đề 11.43) | ghi chú diễn giả `L11-5-02` | `L11-5-03` "Trực quan." | `L11-5-03` (Ví dụ 11.25) | `L11-5-04` | ghi chú diễn giả `L11-5-04` | `L11-5-05` | `L11-5-09`; `L11-6-04` (b) |
| Phương trình Bellman phân cấp (Định lý 11.44, **chính**) | `L11-5-05` "Nhắc lại:" | `L11-5-05` | `L11-5-03` ($\rho^3\cdot0{,}9756=v_*(\mathrm A)$) | `L11-5-05` | `L11-5-06` | `L11-5-07` | `L11-5-06` (bỏ giả thiết, ghi chú diễn giả); `L11-6-04` (c) |
| Lặp giá trị với tùy chọn (Định lý 11.46, Thuật toán 11.47) | `L11-5-01` dòng 1 | `L11-5-07` dòng 1 | `L11-5-07` (Ví dụ 11.26, hình H19) | `L11-5-07` | ghi chú diễn giả | `L11-6-03` | `L11-6-06` câu 4 |
| Q-learning bán-MDP (Thuật toán 11.48) | `L11-5-08` dòng 1 | hình H20 | `L11-5-08` (Ví dụ 11.27) | `L11-5-08` | không áp dụng | `L11-6-05` (e) | `L11-6-05` (e) |

**Lượt tính tay đứng trước thuật toán, cùng kết quả** (NT-RL-2): Ví dụ 11.3 → Thuật toán 11.3 (`L11-2-06`, cùng trang; $0{,}225$); Ví dụ 11.6 (`L11-2-07`) → Thuật toán 11.8 (`L11-2-08`; bảng của lượt là bước (d), (e), (f)); Ví dụ 11.12 (`L11-3-01`) → Thuật toán 11.22 (`L11-3-02`; $m=2$, $D=\infty$); Ví dụ 11.16 (`L11-3-07`, `L11-3-08`) → Thuật toán 11.28 (`L11-3-09`; bốn pha cùng tên); Ví dụ 11.18 (`L11-4-02`) → Thuật toán 11.33 (`L11-4-04`; $(8;\,4)$, $\eta=0{,}1$); Ví dụ 11.26 (`L11-5-07`, trước dòng Thuật toán 11.47 trên cùng trang); Ví dụ 11.27 → Thuật toán 11.48 (`L11-5-08`, cùng trang; mục tiêu $0{,}6561$). Bài tập đặt ngay sau thuật toán của cụm: `L11-2-11`, `L11-2-12` sau `L11-2-08`; `L11-3-11` sau `L11-3-09`; `L11-4-08` sau `L11-4-04`; `L11-5-09` cuối mạch 5 (cổng 2). Thuật toán 11.34 (entropy chéo) và 11.38 (điều khiển dự báo) chỉ có một dòng trên mặt trang hoặc ở ghi chú diễn giả; lượt tính tay của chúng là Ví dụ 11.20 (ghi chú) và Ví dụ 11.22 (`L11-4-05`).

**Kết quả chính và trang ý tưởng chứng minh** (NT4, NT6; Q16): Mệnh đề 11.23 (`L11-3-04`) và Định lý 11.44 (`L11-5-06`). Kết quả phụ có lý do chứng minh ở ghi chú diễn giả: Mệnh đề 11.4, 11.5, 11.15, 11.24, 11.32, 11.36, 11.43, Định lý 11.46, Định lý 11.29(b) (phát biểu trên mặt trang `L11-3-10`). Kết quả dẫn nguồn, không chứng minh: Định lý 11.26, 11.29(a).

## 6. Khuôn bảng cố định, nhãn, kỹ thuật (NT-RL-5, NT19, P3, NT7)

| Khuôn | Cột | Trang |
|---|---|---|
| T1 cập nhật một cặp | cặp · mục tiêu · sai lệch · giá trị mới | `L11-2-06`, `L11-2-07`, `L11-2-09`, `L11-2-12`, `L11-5-08`; `L11-6-05` hàng (e) ghi "mục tiêu", "giá trị mới"; dữ kiện $\alpha$ luôn ở dòng ví dụ ngay trên bảng (NT23) |
| T2 cạnh gốc của cây | cạnh · $N$ · $W$ · $\bar Q$ · $\sqrt{\ln N(\mathrm F)/N}$ · chỉ số | `L11-3-07` ($\ln8$), `L11-3-11` ($\ln9$) |
| T3 kế hoạch của xe | kế hoạch $(u_0;\,u_1)$ · $x_1$; $x_2$ · $J$ | `L11-4-01`, `L11-4-02`, `L11-4-08` |

Bảng của `L11-2-10` (`cập nhật | mục tiêu | lần đánh giá`) và của `L11-3-01` (`a | q | Ḡ`) là bảng một lần. Quỹ đạo của xe (khuôn T4 cũ) và lặp giá trị theo lượt quét (khuôn T5 cũ) thành hình H17, H19; số liệu đầy đủ ở ghi chú diễn giả. Dữ kiện bài tập dùng cùng khuôn với ví dụ dẫn nhập: Bài tập 11.4 ↔ T1 của `L11-2-07`; Bài tập 11.5 ↔ T2 của `L11-3-07`; Bài tập 11.6 ↔ T3 của `L11-4-02`.

**Nhãn** (NT19, P3): "Kết luận:" cho kết quả tất định (11.5, 11.15, 11.23, 11.32, 11.36, 11.43, 11.44); "Bảo đảm:" cho kết quả hội tụ hoặc xác suất (11.4, 11.24, 11.29(a), 11.46); phần (b) của 11.29 là chặn tất định, viết sau dấu hai chấm của dòng giả thiết (b); "Đầu vào:", "Đầu ra:" cho trang thuật toán; "Cách khác:" ở `L11-4-04`; "Trực quan.", "Diễn giải:", "Lưu ý:", "Nhắc lại:", "Ký hiệu:", "Giả thiết:", "Câu hỏi:", "Lời giải:", "Kỹ thuật.". Số hiệu ghi chú một lần mỗi trang (NT5). Không "Nhu cầu:", "Đáp án".

**Kỹ thuật** (NT7): bất đẳng thức Hoeffding (Bài 06): nhắc lại ở ghi chú diễn giả `L11-3-05` (công thức của Mệnh đề 11.24 tự đủ trên mặt trang); bất đẳng thức hợp: ghi chú diễn giả `L11-3-05`; hiệu hai cực đại (Bổ đề 04.23) và ánh xạ co (Định lý 04.5): ghi chú diễn giả `L11-5-07`; tách lợi tức tại thời điểm dừng: dòng "Kỹ thuật." trên `L11-5-06`; truy hồi ngược là nội dung của Mệnh đề 11.32, không phải trang "Kỹ thuật.".

## 7. Hình (NT25, NT29)

**Quy định chung cho mọi hình mới.** SVG trong `2627-1/img/lec-11/`; `role="img"`, `<title>`, `alt` cụ thể trên `<img>` (nêu dữ liệu); chữ ≥ 16 px ở kích thước chiếu (khung 440–520 đơn vị hiển thị khoảng 520–600 px trong 1280 × 720: chữ 20–24 đơn vị); quyết định D-11 của `review-log.md` cho màn 390 × 844 vẫn áp dụng (không vẽ bản `-slide-narrow.svg`); màu không là tín hiệu duy nhất (thêm nét đứt, ký hiệu, vân); không vẽ công thức hay bảng (nhãn ký hiệu ngắn như "λ₂ = 4", "Q(K,→) = 0,5" được, như các hình đã có); con số trên hình mà chữ của trang hoặc trang sau dùng đến có trong chữ của trang; lưới mê cung theo hình học của `me-cung-hai-phong-slide.svg` (hai hàng bốn ô; tường B–C; cửa F–K; Z là đích); không sửa SVG của ghi chú, bản trang chiếu là tệp `-slide.svg` riêng; script vẽ đặt trong `lectures/tools/courses/rl-plan/2627-1/img/lec-11/`, không trong repo. Chú thích nêu dữ liệu, không "minh họa".

### 7.1 Hình mới (23 tệp: 20 hình vẽ mới, 3 bản trang chiếu của hình ghi chú)

| Mã | Tệp | Trang | Nội dung (đủ để vẽ) | Số liệu (nguồn trong ghi chú) |
|---|---|---|---|---|
| H1 | `bang-dem-luot-mot-slide.svg` | `L11-2-03` | **Trái:** lưới mê cung không ghi giá trị, năm mũi tên đánh số tròn ①–⑤ theo thứ tự lượt: ① vòng cong tại A, nhãn "trượt"; ② A→B; ③ B→F; ④ F→K qua cửa; ⑤ K→Z, nhãn "+1". **Phải:** bảng đếm vẽ thành thanh ngang, mỗi cặp đã thử một nhóm, thanh dài theo $\hat p$, nhãn số lần thử: "(A,→) C = 2: A 0,5 · B 0,5"; "(B,↓) C = 1: F 1"; "(F,→) C = 1: K 1"; "(K,→) C = 1: Z 1, r̂ = 1". Hai thanh của (A,→) khác vân. | Ví dụ 11.1 (năm mẫu), Ví dụ 11.2 |
| H2 | `q-planning-mot-buoc-slide.svg` | `L11-2-06` | Lưới mê cung. Ô K ghi "Q(K,→) = 0,5", mũi tên liền K→Z nhãn "mẫu thật". Mũi tên nét đứt F→K màu khác, nhãn "mẫu từ mô hình (0, K)". Ô F ghi "Q(F,→): 0 → 0,225". Ô khác trống. | Ví dụ 11.3 |
| H3 | `hai-gioi-han-slide.svg` | `L11-2-13` | Hai hàng song song. **Trên:** khối "môi trường (p, r)" → mũi tên "Q-learning, mẫu thật" → khối "giá trị tối ưu của môi trường", ghi "A: 0,6604". **Dưới:** khối "mô hình (p̂, r̂)" → mũi tên "Q-planning, mẫu từ mô hình" → khối "giá trị tối ưu của mô hình", ghi "A: 0,729 (mô hình coi mọi bước đi đúng)". Giữa hai khối kết quả: mũi tên hai chiều nét đứt, nhãn "khác nhau khi p̂ ≠ p". Chữ, không công thức. | Mệnh đề 11.4, Tình huống 11.2 ($\gamma^3=0{,}729$; $v_*(\mathrm A)=0{,}6604$) |
| H4 | `hai-loai-bat-dinh-slide.svg` | `L11-2-04` | Đồ thị tại (F,→), $p=0{,}8$. Trục hoành: số lần thử $C$, thang log, vạch 1, 2, 5, 10, 20, 50. Trục tung: độ lệch chuẩn, 0 đến 0,45. Đường ngang liền tại 0,4, nhãn "độ lệch chuẩn của một lần chuyển, √(p(1−p)) = 0,4 (bất định ngẫu nhiên)". Đường cong nét đứt $0{,}4/\sqrt C$, nhãn "độ lệch chuẩn của p̂, 0,4/√C (bất định nhận thức)"; trục tung "độ lệch chuẩn" (Định nghĩa 11.6 đo bằng phương sai; chú thích hình nêu "căn bậc hai của hai đại lượng của Định nghĩa 11.6"), ba chấm tròn ghi số: C = 2: 0,2828; C = 5: 0,1789; C = 50: 0,0566. | Ví dụ 11.4, Định nghĩa 11.6 |
| H5 | `dong-thoi-gian-dyna-slide.svg` | `L11-2-07` | Dòng thời gian ngang năm ô "bước thật 1–5", nhãn A→A (trượt), A→B, B→F, F→K, K→Z (+1). Dưới bước 1–4: ba ô nhỏ màu nhạt "(d) (e) (f)×2: mục tiêu 0". Dưới bước 5: ba ô đậm nối mũi tên theo thứ tự "(d) trực tiếp: (K,→)", "(e) ghi mô hình: (K,→) ↦ (+1, Z)", rồi hai ô "(f) kế hoạch: (F,→)", "(f) kế hoạch: (K,→)". Không ghi giá trị $Q$ (giá trị ở bảng của mặt trang). | Ví dụ 11.6 |
| H6 | `me-cung-doi-cua-slide.svg` | `L11-2-14` | Lưới mê cung sau khi đổi. Cạnh F–K vẽ tường dày có dấu ✕, nhãn "cửa đóng". Cạnh B–C nét chấm, nhãn "tường mở". Mũi tên F→K nét đứt có ✕, nhãn "mô hình cũ: sang K (lạc quan) → thử, sửa được". Mũi tên B→C xám nét chấm, nhãn "mô hình cũ: đụng tường (bi quan) → không thử". Đường mới A→B→C→D→Z chấm mảnh, nhãn "đường mới, dài 4". | Ví dụ 11.7 |
| H7 | `so-do-cap-nhat-slide.svg` | `L11-2-10` | Hai sơ đồ cập nhật ngược cạnh nhau, mỗi sơ đồ: nút gốc đặc "(A,→)", hai cạnh xuống hai nút rỗng "B: max Q = 0,6", "A: max Q = 0,4", nhãn cạnh "0,5". **Trái, "cập nhật kỳ vọng":** hai cạnh đậm, chú thích "2 lần đánh giá; mục tiêu 0,45". **Phải, "cập nhật mẫu":** một cạnh đậm, một cạnh mờ nét đứt, chú thích "1 lần đánh giá; mục tiêu 0,54 hoặc 0,36". | Ví dụ 11.10; ý của Sutton và Barto, Hình 8.6 |
| H8 | `cap-nhat-ky-vong-va-mau-slide.svg` | `L11-2-15` | Bản trang chiếu của `cap-nhat-ky-vong-va-mau.svg`, cùng dữ liệu, khung khoảng 520 × 380, chữ ≥ 22 đơn vị. Trục hoành "số lần đánh giá / b" từ 0 đến 2; trục tung "sai số" từ 0 đến 1. Ba đường cập nhật mẫu $\sqrt{(b-1)/(bk)}$ với b = 2 (liền), 10 (nét đứt), 100 (chấm); bậc thang cập nhật kỳ vọng ở mức 1 tới hoành độ 1 rồi về 0. Thêm chấm (0,1; 0,3146), nhãn "b = 100, k = 10". | Mệnh đề 11.15(b), Ví dụ 11.11 |
| H9 | `nen-va-thoi-diem-quyet-dinh-slide.svg` | `L11-3-12` | Hai khung. **Trái, "lập kế hoạch nền":** lưới mê cung, tác tử (chấm đậm) ở F, dấu cập nhật ● ở các cặp đã thử tại A, B, F, K, nhãn "cập nhật nhiều ô, kể cả A, B". **Phải, "tại thời điểm quyết định":** cây gốc F, bốn cạnh →, ↓, ↑, ←, mỗi cạnh nối một đường mô phỏng nét đứt, nhãn "chỉ tính cho hành động tại F". | Định nghĩa 11.9, 11.21 và đoạn sau |
| H10 | `rollout-tai-F-slide.svg` | `L11-3-01` | Nút F bên trái, bốn mũi tên hành động. Mỗi mũi tên nối hai đường mô phỏng nét đứt tới Z, ghi "bước vào Z, lợi tức": → 2, 0,9 và 13, 0,2824; ↓ 3, 0,81 và 21, 0,1216; ↑ 6, 0,5905 và 26, 0,0718; ← 9, 0,4305 và 31, 0,0424. Nhãn chung "theo π₀ tới khi vào Z". Trung bình không ghi trên hình (ở bảng của mặt trang). | Ví dụ 11.12 |
| H11 | `chinh-sach-rollout-slide.svg` | `L11-3-03` | Lưới mê cung, mũi tên của chính sách rollout: A → và ↓ (hòa, hai mũi tên), B ↓, E →, F →, C →, D ↓, K →. Trong ô ghi "giá trị π₀ → giá trị rollout": A 0,0890 → 0,6604; B, E 0,1137 → 0,7522; F 0,2016 → 0,8566; C 0,4270 → 0,8566; K 0,4893 → 0,9756; D 0,6019 → 0,9756. Ô F tô nền. | Ví dụ 11.12 (bảng $v_{\pi_0}$), 11.13, 11.1 |
| H12 | `so-mo-phong-rollout-slide.svg` | `L11-3-05` | Đồ thị chặn $\exp(-m\Delta^2)$ với $\Delta=0{,}2072$, $m$ từ 0 đến 120, trục tung 0–1. Đường ngang nét đứt 0,05. Chấm tại (70; 0,0496), nhãn "m = 70". Vạch dọc nét chấm tại $m=69{,}8$. | Ví dụ 11.14 |
| H13 | `chi-so-ucb-slide.svg` | `L11-3-06` | Hai cột chồng. **Hành động 1 (N = 6):** phần đặc 0,6 ("trung bình") cộng phần gạch chéo 0,6051 ("thăm dò"), đỉnh 1,2051. **Hành động 2 (N = 2):** 0,4 cộng 1,0481, đỉnh 1,4481, nhãn "được chọn". Trục tung 0–1,6. Nhãn "t = 9, c = 1". | Ví dụ 11.15 |
| H14 | `xe-tren-duong-ray-so-do-slide.svg` | `L11-4-01` | Trục số ngang từ −1 đến 3, vạch nguyên. Mốc 0 nhãn "vị trí cần giữ". Hình xe (khối chữ nhật, hai bánh) tại 2, nhãn "x₀ = 2". Mũi tên ngang từ xe, nhãn "độ dịch chuyển u_t (số thực bất kỳ)". | Ví dụ 11.17 |
| H15 | `truy-hoi-nguoc-slide.svg` | `L11-4-03` | Chuỗi ba nút x₀ = 2 → x₁ = 2 → x₂ = 2 (kế hoạch (0; 0)); cạnh xuôi nhãn u₀ = 0, u₁ = 0; dưới x₁, x₂ hộp chi phí "4". Mũi tên ngược nét đứt màu khác: tại x₂ "λ₂ = 4", tại x₁ "λ₁ = 8". Cạnh mỗi cạnh: "∂J/∂u₁ = 4", "∂J/∂u₀ = 8". | Ví dụ 11.18, Mệnh đề 11.32 |
| H16 | `ke-hoach-xe-slide.svg` | `L11-4-04` | Vị trí $x_t$ theo $t=0,1,2$ của ba kế hoạch: (0; 0): 2, 2, 2, nhãn "J = 8", nét chấm; (−0,8; −0,4): 2; 1,2; 0,8, nhãn "J = 2,88", nét đứt; (−1,2; −0,4): 2; 0,8; 0,4, nhãn "J = 2,40, tối ưu", nét liền. Trục tung 0–2,2. | Ví dụ 11.17–11.19 |
| H17 | `xe-tren-duong-ray-slide.svg` | `L11-4-05` | Bản trang chiếu của `xe-tren-duong-ray.svg`, cùng bốn quỹ đạo: kế hoạch trên mô hình 2; 0,8; 0,4; vòng hở trên hệ thật 2; 1,2; 1,04; dự báo, mô hình đúng 2; 0,8; 0,32; 0,128; dự báo trên hệ thật 2; 1,2; 0,72; 0,432. Bốn kiểu nét khác nhau, chú giải đặt dưới, chữ ≥ 22 đơn vị. | Ví dụ 11.19, 11.22, 11.23 |
| H18 | `tuy-chon-mui-ten-slide.svg` | `L11-5-01` | Lưới mê cung, phòng trái tô nền, phòng phải viền nét đứt. Mũi tên ω₁ (A →, E →, F →, B ↓), nhãn "ω₁: đi tới cửa", ô K có dấu "dừng". Mũi tên ω₂ (C →, K →, D ↓), nhãn "ω₂: đi tới đích", ô Z có dấu "dừng". Không ghi số mô hình (kết quả của `L11-5-03`, NT9). | Ví dụ 11.24 |
| H19 | `gia-tri-A-theo-vong-slide.svg` | `L11-5-07` | $V_k(\mathrm A)$ theo $k=0..6$. Một bước: 0; 0; 0; 0; 0,2986; 0,5136; 0,6103 (chấm tròn, nét liền). Tùy chọn: 0; 0; 0,6604; 0,6604; … (chấm vuông, nét đứt). Đường ngang chấm "v*(A) = 0,6604". | Ví dụ 11.26 |
| H20 | `q-learning-ban-mdp-slide.svg` | `L11-5-08` | Dòng thời gian: điểm quyết định tại t = 0 (B, chọn ω₁) và t = 3 (K). Giữa hai điểm: ba bước gốc nhỏ màu nhạt B → F, F → F "trượt", F → K (vị trí lần trượt chọn ở bước 2; ghi chú chỉ nói có một lần trượt). Nhãn cung lớn "k = 3 bước, chiết khấu γ³ = 0,729", nhãn tại K "max Q(K, ·) = 0,9". | Ví dụ 11.27 |
| H21 | `cau-truc-chuong-slide.svg` | `L11-6-03` | Bản trang chiếu của `cau-truc-chuong.svg`: giữ dòng "mô hình → kinh nghiệm mô phỏng → cập nhật → giá trị → chính sách", vòng kinh nghiệm thật và bốn khối phương pháp (hành động số thực; hành động rời rạc; lập kế hoạch nền; tùy chọn), rút nhãn dài, chữ ≥ 22 đơn vị. | §1.2 |
| H22 | `uct-cat-do-sau-slide.svg` | `L11-3-10` | Cây gốc F nhìn từ trên xuống: các tầng độ sâu 1, 2, …, D vẽ thành dải ngang, cạnh trong cây nét liền, đoạn mô phỏng ngoài cây nét chấm, tất cả dừng ở vạch dọc "độ sâu D". Phần lợi tức sau bước D vẽ thành dải tô vân bên phải vạch, nhãn "phần bị cắt, không quá γ^D = 0,1216 (D = 20)". Bên trái vạch nhãn "bài toán cắt: giá trị tối ưu v^D_*". Không vẽ công thức. | Định lý 11.29, đoạn trước định lý; $\gamma^{20}=0{,}1216$ |
| H23 | `tach-loi-tuc-tai-tau-slide.svg` | `L11-5-06` | Thêm ở lượt rút chữ 2026-11-20. Trục thời gian ngang theo bước gốc $0,1,2,\dots$; vạch dọc đậm tại $\tau$, nhãn "τ: ω kết thúc". Đoạn từ $0$ tới $\tau$ tô nền, nhãn "chạy ω từ s", dưới đoạn nhãn "kỳ vọng r(s, ω)". Đoạn sau $\tau$ nét đứt, nhãn "theo μ từ s′", dưới đoạn nhãn "kỳ vọng v_μ(s′); γ^τ gộp vào p(s′ | s, ω)". Chấm tròn tại $\tau$ ghi "S_τ = s′". Chỉ nhãn ký hiệu ngắn, không công thức (NT25). | chứng minh Định lý 11.44, bước 1–3; Định nghĩa 11.42 |

### 7.2 Hình có sẵn dùng lại (không sửa bản của ghi chú)

| Tệp | Trang | Việc cần làm |
|---|---|---|
| `me-cung-hai-phong-slide.svg` | `L11-1-06` | Dùng nguyên. Kiểm chữ ≥ 16 px ở kích thước chiếu (nhãn $v_*$ 18–20 đơn vị trên khung 440). |
| `kien-truc-dyna-slide.svg` | `L11-2-08` | Dùng nguyên; nhãn "điều khiển tìm kiếm" được giải nghĩa ở ghi chú diễn giả. Kiểm chữ (18 đơn vị trên khung 440) ở kích thước chiếu; nếu dưới 16 px thì nâng lên 20–22 đơn vị, cùng dữ liệu. |
| `mcts-bon-pha-slide.svg` | `L11-3-08` | Dùng nguyên; kiểm chữ 17–18 đơn vị trên khung 480 ở bề rộng cột. |
| `sai-so-tich-luy-slide.svg` | `L11-4-06` | Dùng nguyên. |
| `tuy-chon-hai-phong-slide.svg` | `L11-5-03` | Dùng nguyên. |

Không dùng trên deck: `cap-nhat-ky-vong-va-mau.svg`, `xe-tren-duong-ray.svg`, `cau-truc-chuong.svg` của ghi chú (thay bằng H8, H17, H21).

**Thống kê.** 28 trên 54 trang nội dung có hình (không tính bìa và năm trang tiêu đề mạch); theo mạch: 1/6, 9/12, 7/12, 5/7, 5/9, 1/8. Mọi khái niệm cốt lõi của mục 5 có ít nhất một hình (NT29); Định lý 11.29 có hình H22 (cổng 2). Định lý 11.44 dùng hình của `L11-5-03`; trang ý tưởng chứng minh `L11-5-06` có dải thời gian H23 (thêm ở lượt rút chữ; cổng 2 đã đề xuất). Trang không hình là trang thuật toán, ý tưởng chứng minh, bài tập, bảng và trang tổng quan, hoặc trang liền sau trang có hình của cùng khái niệm (`L11-2-09` sau H6, `L11-3-07` trước hình bốn pha, `L11-5-02` sau H18).

## 8. Mật độ (NT17, NT29; lượt rút chữ và kiểm lại 2026-11-20)

Lượt rút chữ theo quyết định của người dùng (2026-11-20, "Rút chữ về ≤ 40–45 rồi viết"): mặt trang chỉ giữ công thức, số và giả thiết quyết định; lời dẫn, câu chuyển ý và giải thích xuống ghi chú diễn giả hoặc giao cho hình; giữ 60 trang, mọi `data-slide-id`, bước tiến (NT29), hành trình (NT8) và lượt tính tay trước thuật toán (NT-RL-2). Kiểm lại của cổng 2 (`scratchpad/lec11/cong-storyboard-2.md`, mục "Kiểm lại") trả lại một số chữ để giữ nghĩa (sáu phát hiện trung bình, chín phát hiện nhẹ; diff ở `scratchpad/lec11/sb2/sua-kiem-lai.md`). Từng dòng bị cắt: `scratchpad/lec11/sb2/rut-chu.md`; mặt trang trước lượt rút: `scratchpad/lec11/sb2/mat-trang-v2.txt`, trước kiểm lại: `scratchpad/lec11/sb2/mat-trang-v3-truoc-kiem-lai.txt`.

Số âm tiết đếm trên bản nháp `scratchpad/lec11/sb2/mat-trang.txt` bằng `scratchpad/lec11/sb2/count.py` (quy tắc của `deck_lint.py`). 48 trang nội dung trần 60: trung vị 43 (trước lượt rút 52,5, sau lượt rút 42,5); cả 54 trang nội dung: trung vị 43.

| Nhóm (48 trang trần 60) | Số trang | Trang |
|---|---:|---|
| ≤ 40 | 15 | `L11-1-06` 36, `L11-2-03` 39, `L11-2-06` 37, `L11-2-04` 38, `L11-3-12` 36, `L11-3-01` 30, `L11-3-05` 37, `L11-3-08` 40, `L11-4-01` 39, `L11-4-02` 39, `L11-4-03` 37, `L11-5-01` 39, `L11-5-03` 40, `L11-5-05` 36, `L11-6-06` 38 |
| 41–45 | 18 | `L11-1-02` 42, `L11-2-07` 44, `L11-2-12` 42, `L11-2-14` 42, `L11-3-02` 43, `L11-3-03` 42, `L11-3-04` 45, `L11-3-07` 43, `L11-3-11` 43, `L11-4-04` 41, `L11-4-06` 43, `L11-4-05` 42, `L11-4-08` 45, `L11-5-02` 44, `L11-5-04` 43, `L11-5-06` 43, `L11-5-07` 42, `L11-5-09` 43 |
| > 45 | 15 | `L11-1-07` 61, `L11-2-13` 49, `L11-2-08` 53, `L11-2-11` 55, `L11-2-09` 47, `L11-2-10` 48, `L11-2-15` 56, `L11-3-06` 49, `L11-3-09` 54, `L11-3-10` 52, `L11-5-08` 50, `L11-6-03` 54, `L11-6-04` 57, `L11-6-05` 56, `L11-6-07` 49 |
| Trần 80 (NT17; không thuộc mức 40) | 6 | `L11-1-03` 85, `L11-1-04` 94, `L11-1-05` 52, `L11-6-01` 78, `L11-6-02` 78, `L11-6-08` 66 |

Mỗi trang trên 40 có dòng "Trên 40 sau lượt rút chữ (mục 8)" ở mục 4, nêu lý do: kết quả giữ đủ giả thiết, lượng từ và loại bảo đảm (NT2); tên tiếng Anh ở lần dùng đầu (VP2, NT21); trang ý tưởng chứng minh với "(giả thiết …)" ở bước dùng (NT6); bảng khuôn cố định (NT-RL-5); đề bài tập giữ câu chữ (NT24); trang thuật toán; câu mở đầu bắt buộc của NT-RL-9.

**Trên 45 (15 trang), lý do từng trang:**

| Trang | Số đo | Lý do |
|---|---:|---|
| `L11-2-09` | 47 | bảng khuôn T1 (NT-RL-5; kiểm lại), dữ kiện ví dụ (NT23), Định nghĩa 11.11 với tên tiếng Anh (VP2) |
| `L11-2-10` | 48 | câu vấn đề nêu đủ hai kết cục (kiểm lại); hai tên tiếng Anh của cập nhật và hệ số phân nhánh ở lần dùng đầu (VP2), bảng ba cột |
| `L11-2-13` | 49 | Mệnh đề 11.4 giữ đủ bốn giả thiết, loại hội tụ và định nghĩa $\hat q_*$ (NT2); "Diễn giải:" gọi tên mô hình đầy đủ (kiểm lại) |
| `L11-3-06` | 49 | kết quả "hành động 2 được chọn" trên mặt trang (NT23; kiểm lại); "Nhắc lại:" bài toán chọn lặp lại và tên tiếng Anh của UCB (VP2) |
| `L11-6-07` | 49 | bảng bài tập về nhà: tên mục trùng tên mạch (NT11) |
| `L11-5-08` | 50 | trang thuật toán: tên tiếng Anh của bán-MDP (VP2), bảng khuôn T1 |
| `L11-3-10` | 52 | vượt mức 45: bảo đảm (a) nói rõ so với hành động tối ưu của bài toán cắt (kiểm lại); Định lý 11.29 giữ giả thiết riêng của (a) ($R_{t+1}\in[0,1]$, UCT nguyên bản, $c_{\mathrm{ucb}}=\sqrt2\,D$, hành động tối ưu duy nhất) và của (b), cùng định nghĩa $v^D_*$ (NT2, NT9; cổng 2) |
| `L11-2-08` | 53 | trang thuật toán (trần 80 theo giao việc): đủ đầu vào, đầu ra, (d)–(f) với "chọn ngẫu nhiên" của bước (f), và Định nghĩa 11.9 (GC-RL-7) |
| `L11-3-09` | 54 | trang thuật toán: bốn pha, đầu vào, đầu ra |
| `L11-6-03` | 54 | trang trả lời câu hỏi trung tâm (tổng kết, trần 80 theo giao việc) |
| `L11-2-11` | 55 | đề bài tập: giữ câu chữ đề Bài tập 11.4 (NT24) |
| `L11-2-15` | 56 | Mệnh đề 11.15(b) giữ đủ bảy giả thiết (NT2); Ví dụ 11.11 nêu "một phần mười chi phí", bước tiến của trang (NT29; kiểm lại) |
| `L11-6-05` | 56 | đề bài tập: câu (e) giữ câu chữ (NT24); kết luận (d) trên mặt trang (kiểm lại) |
| `L11-6-04` | 57 | đề bài tập: giữ câu chữ đề Bài tập 11.10 (NT24) |
| `L11-1-07` | 61 | ngoại lệ vượt trần 60 (1,02 lần): hộp giữ nguyên câu chữ ghi chú §1.1 (NT11); điều phối viên không nhận G1 (2026-11-20), ghi chú không sửa |

Không trang nào vượt trần 60 ngoài `L11-1-07` (61; ngoại lệ, G1 không nhận); trần 80: `L11-1-03` 85 và `L11-1-04` 94 giữ ngoại lệ đã chấp nhận (C1).

**Hình nhận phần việc của lời** (mục 7): H1 (các cặp đã thử của `L11-2-03`), H4 (đường $0{,}4/\sqrt C$ thay "giảm khi $C$ tăng"), H6 (lạc quan, bi quan cùng nhãn với bảng của `L11-2-14`), H7 (hai kết cục của $(\mathrm A,\rightarrow)$), H10, H11, H13, H17, H22 (định nghĩa bài toán cắt), H23 mới (tách lợi tức tại $\tau$, `L11-5-06`).

**Dòng dài** (NT17: ≤ 20 âm tiết mỗi dòng hiển thị, mỗi gạch ≤ 2 dòng hiển thị). Gạch dài hơn 24 âm tiết chỉ còn ở đề bài tập (`L11-2-11`, câu (b) một câu theo kiểm lại; `L11-3-11`, `L11-4-08`, `L11-5-09`, `L11-6-05`), mục tiêu (`L11-1-03`, `L11-1-04`), hộp câu hỏi trung tâm, `L11-3-12` (25) và Định nghĩa 11.11 của `L11-2-09`. Người viết deck đo số dòng hiển thị ở 1600 × 900 và ghi vào `review-log.md`.

Phát hiện `SYLL60` dự kiến của `deck_lint.py`: `L11-1-03`, `L11-1-04`, `L11-1-07` (ngoại lệ có lý do) và `L11-6-08` "Tài liệu tham khảo" (66; phát hiện giả đã biết của công cụ). `LINES6`: không trang nào quá sáu dòng nội dung (đếm như công cụ: mỗi `<p>`, `<li>` kể cả gạch con, mỗi `$$`, mỗi bảng một dòng; `L11-1-05` là trang "Nội dung"). `THESIS22` (NT11): câu bìa 18 âm tiết (điều phối viên 2026-11-20; mục 15).
## 9. Ánh xạ hai chiều `note-topic-id` ↔ `data-slide-id` (GC-RL-12)

Thuộc tính `data-note-topic-id` của mỗi trang là mã ở cột `note-topic-id` của mục 3. Mã đi theo chủ đề, không theo số tiểu mục (sau khi sắp lại, §2 mang các mã 05, 04, 06, 07, 08, 09, 10 và §4 mang 15, 16, 18, 19, 17; bảng đổi số).

| `note-topic-id` | Chủ đề (tiểu mục mới) | Trang trên mặt (mã chính) | Có mặt phụ hoặc chỉ ở ghi chú diễn giả |
|---|---|---|---|
| `lec-11-topic-01` | Kiến thức tiên quyết, bảng ký hiệu; mục tiêu học tập | `L11-1-02`, `L11-1-03`, `L11-1-04` | nhắc lại tại chỗ: `L11-3-04`, `L11-3-06`, `L11-5-01`, `L11-5-05` |
| `lec-11-topic-02` | §1.1 Kết quả kế thừa và bài toán trung tâm | `L11-1-01`, `L11-1-06`, `L11-1-07` | — |
| `lec-11-topic-03` | §1.2 Ba cách dùng mô hình | `L11-1-05` | hình H21 trên `L11-6-03`; ghi chú diễn giả `L11-1-06` |
| `lec-11-topic-05` | §2.1 Mô hình đếm | `L11-2-00`, `L11-2-03` | `L11-6-04` (a) |
| `lec-11-topic-04` | §2.2 Mô hình mẫu và Q-planning | `L11-2-06`, `L11-2-13` | `L11-2-12` (b) |
| `lec-11-topic-06` | §2.3 Hai loại bất định và tập mô hình | `L11-2-04` | tập mô hình (Ví dụ 11.5, Nhận xét 11.7) chỉ ở ghi chú diễn giả `L11-2-04` |
| `lec-11-topic-07` | §2.4 Kiến trúc Dyna và lập kế hoạch nền | `L11-2-07`, `L11-2-08` | — |
| `lec-11-topic-08` | §2.5 Mô hình sai và thưởng thăm dò | `L11-2-14`, `L11-2-09` | — |
| `lec-11-topic-09` | §2.6 Mô hình phân phối, cập nhật kỳ vọng và cập nhật mẫu | `L11-2-10`, `L11-2-15` | Nhận xét 11.17 ở ghi chú diễn giả `L11-2-15` |
| `lec-11-topic-10` | §2.7 Đọc thêm: phân bổ các cập nhật | — | ghi chú diễn giả `L11-2-07` (quét ưu tiên), `L11-2-15` (lấy mẫu theo quỹ đạo, RTDP) |
| `lec-11-topic-11` | §3.1 Lập kế hoạch tại thời điểm quyết định và thuật toán rollout | `L11-3-00`, `L11-3-12`, `L11-3-01`, `L11-3-02`, `L11-3-03`, `L11-3-04`, `L11-3-05` | — |
| `lec-11-topic-12` | §3.2 Chọn hành động theo cận tin cậy trên | `L11-3-06` | Định lý 11.26 ở ghi chú diễn giả |
| `lec-11-topic-13` | §3.3 Bốn pha của MCTS | `L11-3-07`, `L11-3-08`, `L11-3-09` | — |
| `lec-11-topic-14` | §3.4 Bảo đảm của UCT và giá trị học được | `L11-3-10` | Nhận xét 11.30 ở ghi chú diễn giả `L11-3-08`; Định lý 11.29 cả (a), (b) trên mặt trang |
| `lec-11-topic-15` | §4.1 Bài toán tối ưu kế hoạch | `L11-4-00`, `L11-4-01`, `L11-4-02` | — |
| `lec-11-topic-16` | §4.2 Đạo hàm qua mô hình | `L11-4-03`, `L11-4-04` | Ví dụ 11.18 trên `L11-4-02` |
| `lec-11-topic-18` | §4.3 Bắn ngẫu nhiên và phương pháp entropy chéo | — (một dòng "Cách khác:" trên `L11-4-04`) | Ví dụ 11.20 ở ghi chú diễn giả `L11-4-04` |
| `lec-11-topic-19` | §4.4 Sai số mô hình tích lũy | `L11-4-06` | — |
| `lec-11-topic-17` | §4.5 Điều khiển dự báo theo chân trời lùi | `L11-4-05` | Thuật toán 11.38, Nhận xét 11.39 ở ghi chú diễn giả |
| `lec-11-topic-20` | §5.1 Tùy chọn và chính sách phân cấp | `L11-5-00`, `L11-5-01`, `L11-5-02` | — |
| `lec-11-topic-21` | §5.2 Mô hình tùy chọn và bán-MDP | `L11-5-03`, `L11-5-04`, `L11-5-05`, `L11-5-06` | Nhận xét 11.45 ở ghi chú diễn giả `L11-5-05`; tên quá trình quyết định bán-Markov trên `L11-5-08` |
| `lec-11-topic-22` | §5.3 Lập kế hoạch ở nhiều mức trừu tượng thời gian | `L11-5-07`, `L11-5-08` | — |
| `lec-11-topic-23` | §5.4 Đọc thêm: học mô hình tùy chọn | — | ghi chú diễn giả `L11-5-08` |
| `lec-11-topic-24` | §6 Tổng kết (§6.1–6.3) | `L11-6-00`, `L11-6-02`, `L11-6-03`, `L11-6-06` | — |
| `lec-11-topic-25` | Tình huống áp dụng và ứng dụng | — | Tình huống 11.2: ghi chú diễn giả `L11-2-13`, `L11-2-08`, `L11-6-04`; Tình huống 11.1: `L11-4-05`; ứng dụng AlphaGo: `L11-3-08` |
| `lec-11-topic-26` | Tóm tắt chương | `L11-6-01` | — |
| `lec-11-topic-27` | Bài tập củng cố | `L11-2-11`, `L11-2-12`, `L11-3-11`, `L11-4-08`, `L11-5-09`, `L11-6-04`, `L11-6-05`, `L11-6-07` | bài tự làm 11.2 (`L11-2-04`), 11.8 (`L11-3-05`), 11.11 (`L11-4-05`) ở ghi chú diễn giả |
| `lec-11-topic-28` | Hướng dẫn đọc thêm và tài liệu tham khảo | `L11-6-08` | — |

Chiều ngược: mỗi `data-slide-id` có đúng một mã chính (cột `note-topic-id` của mục 3); mỗi mã `lec-11-topic-01` … `-28` có ít nhất một trang hoặc một ghi chú diễn giả. Chủ đề đọc thêm (`-10`, `-23`) và tình huống (`-25`) không lên mặt trang; ghi chú diễn giả nói "nội dung đọc thêm của ghi chú" (NT5).

## 10. Sai khác so với kế hoạch đã duyệt và so với ghi chú

| Mã | Chỗ | Kế hoạch hoặc ghi chú | Storyboard | Lý do |
|---|---|---|---|---|
| S1 | mục tiêu học tập | hai trang (≤ 110, ≤ 90 âm tiết) | hai trang, câu chữ ngắn nhất của cổng 2 (85, 94), hai ngoại lệ có lý do | C1 (điều phối viên, sau cổng 2) |
| S2 | `L11-5-09` (Bài tập 11.7) | giữ | giữ, cuối mạch 5 | C1 |
| S3 | `L11-1-02` | nhắc lại cả lặp giá trị | lặp giá trị nhắc lại tại chỗ dùng `L11-5-01` | giữ `L11-1-02` dưới trần 60 (NT9 cho phép "Nhắc lại:" trước chỗ dùng) |
| S4 | `L11-1-07` | hộp rút gọn 42 âm tiết | giữ nguyên câu chữ ghi chú §1.1 hiện tại (61) | NT11 và bản giao việc: câu hỏi trùng câu chữ §1.1; G1 không nhận (điều phối viên 2026-11-20), ngoại lệ giữ |
| S5 | `L11-4-02` | — | Ví dụ 11.18 (§4.2) đặt cạnh Định nghĩa 11.31 (§4.1) | như deck hiện tại; trang sau kiểm lại cùng gradient bằng truy hồi ngược, thứ tự khái niệm giữ nguyên |
| S6 | `L11-4-05` dòng 1 | ghi chú §4.5 mở bằng câu định tính, số $1{,}04$ ở Ví dụ 11.23 sau Định nghĩa 11.37 | dòng 1 nêu $1{,}04$ trước định nghĩa | NT-RL-3: giới hạn cụ thể của phương pháp trước trong một dòng; đề xuất G2 làm ghi chú khớp |
| S7 | `L11-3-10` | phát biểu cả (a), (b) | phát biểu cả (a), (b) (C5); "Trực quan." và "không áp cho Thuật toán 11.28" xuống ghi chú diễn giả; hình H22 mới | NT2, NT9, NT29 (cổng 2); một ngoại lệ 63/60 |
| S8 | `L11-3-07`, `L11-3-08` | Định nghĩa 11.27 trên `L11-3-07` | Định nghĩa 11.27 trên `L11-3-08`, sau ba pha còn lại | thứ tự ghi chú §3.3: Ví dụ 11.16 trọn vẹn rồi Định nghĩa 11.27 (NT2); tên tiếng Anh MCTS lên dòng "Trực quan." của `L11-3-07` |
| S9 | `L11-3-08` | giữ dòng "Lưu ý:" AlphaGo Zero | ghi chú diễn giả | Nhận xét 11.30 là đọc thêm; trang cần chỗ cho Định nghĩa 11.27 |
| S10 | `L11-2-09` | dùng lại H6 cỡ nhỏ | không hình | trang liền sau H6 cùng cụm; mật độ |
| S11 | `L11-2-09` | định nghĩa trước ví dụ | Ví dụ 11.8 trước Định nghĩa 11.11 | thứ tự ghi chú §2.5 (NT2, NT8) |
| S12 | `L11-5-08` | thuật toán trước ví dụ | Ví dụ 11.27 trước Thuật toán 11.48 | thứ tự ghi chú §5.3; NT-RL-2 |
| S13 | `L11-2-10` | hệ số phân nhánh ở `L11-2-15` | gọi tên $b$ ở `L11-2-10` (Ví dụ 11.10, $b=2$) | Định nghĩa 11.14 thuộc §2.6 trước Mệnh đề 11.15; giảm chữ của `L11-2-15` |
| S14 | số hiệu | kế hoạch dùng số cũ | số mới theo `doi-so-hieu.md`; Nhận xét 11.17 (quy hoạch động là lập kế hoạch nền) nay ở cuối §2.6, nên lên ghi chú diễn giả `L11-2-15`, không ở `L11-3-12` | bảng đổi số cuối cùng |
| S15 | bìa, dòng dẫn | chuỗi B0 | câu một ý, không chuỗi "…, rồi …" | VP25, NT11, NT12; bản giao việc |
| S16 | `L11-6-06` câu 2 | ghi chú §6.3 câu 2 về tập mô hình | một lần thử cho $\hat p=1$ | tập mô hình chỉ ở ghi chú diễn giả; đề xuất G4 |
| S17 | `L11-6-08` | NT15: dòng nối sang bài sau | không có dòng nối | C3 (Q8: thứ tự Bài 12 chưa được tác giả xác nhận) |
| S18 | thứ tự trong mạch 3, 4 | bài tập cuối mạch | `L11-3-11` ngay sau `L11-3-09`; `L11-4-08` ngay sau `L11-4-04` | NT29: bài tập kiểm cụm nó thuộc, không xen sau cụm khác (cổng 2) |
| S19 | `L11-6-03` | §6.2 ghép bốn câu trả lời dưới một câu hỏi | mỗi dòng nêu vật so sánh của chính nó; chỉ Dyna-Q so với Q-learning | VP6, NT2: ghi chú chỉ có số so sánh với Q-learning cho Dyna-Q (cổng 2) |

Hệ quả cho `exercises.md` (BT-RL-9, sau khi deck xong): tệp chỉ trỏ `#/N/1`, nên không liên kết nào đổi.

## 11. Đề xuất sửa ghi chú (NT3; chỉ đề xuất, không sửa)

- **G1. §1.1, câu hỏi trung tâm** (điều phối viên không nhận, 2026-11-20: ghi chú không sửa, `L11-1-07` giữ ngoại lệ 61/60). Bỏ "(Bài 06)" sau "Q-learning". Q-learning đã có tên và số hiệu ở câu mở §1.1 (Định lý 06.21), và hộp của `L11-1-07` còn 59 âm tiết, xóa ngoại lệ mật độ duy nhất của deck.
- **G2. §4.5, đoạn mở.** Thêm con số vào câu mở: "Kế hoạch $(-1{,}2;\,-0{,}4)$ của Ví dụ 11.19 tính một lần từ $x_0=2$; trên hệ thật $f(x,u)=1{,}2x+u$ của Mục 4.4, nó đưa xe tới $1{,}04$ thay vì $0{,}4$." Deck `L11-4-05` dòng 1 khi đó theo đúng thứ tự ghi chú (S6). Ví dụ 11.23 giữ nguyên số.
- **G3. Tóm tắt chương, câu cuối, và §6.2.** Hai chỗ kê hai tập kết quả khác nhau: Tóm tắt chương "Mệnh đề 11.4, 11.23 và Định lý 11.29, 11.46 nói về MDP của mô hình"; §6.2 "Mệnh đề 11.4, 11.23, 11.24 và Định lý 11.29 đúng cho MDP của mô hình". Câu của Tóm tắt chương còn dùng khuôn "Các bảo đảm của … nói về …" gần câu VP25 trích làm câu bị chê. Đề xuất cả hai chỗ: "Mệnh đề 11.4, 11.23, 11.24 và Định lý 11.29, 11.46 đúng cho MDP của mô hình, không cho môi trường thật. Chỉ Mệnh đề 11.5 và 11.36 đo sai số của mô hình." Deck `L11-6-03` theo §6.2 hiện tại.
- **G4. §6.3, câu 2.** Deck đổi câu tự kiểm tra về tập mô hình thành "Sau một lần thử $(\mathrm B,\downarrow)\to\mathrm F$, $\hat p(\mathrm F\mid\mathrm B,\downarrow)=1$ cho biết gì về $p$?", vì tập mô hình chỉ còn ở ghi chú diễn giả. Ghi chú có thể giữ câu cũ hoặc đổi theo deck; nếu giữ, ghi độ lệch vào `review-log.md`.
- **G5. §6.1.** Câu mở "Bảng tách tìm kiếm lúc ra quyết định của Mục 1.2 …" dùng "tìm kiếm lúc ra quyết định" trong khi Định nghĩa 11.21 gọi là "lập kế hoạch tại thời điểm quyết định". Đề xuất dùng tên của Định nghĩa 11.21 (VP4: một khái niệm một tên).

## 12. Quyết định của điều phối viên và câu hỏi còn mở

- **C1 (đã chốt):** hai trang mục tiêu với câu chữ ngắn nhất giữ nghĩa của cổng 2, ghi ngoại lệ có lý do; giữ Bài tập 11.7; tổng 60 trang.
- **C2 (đạt theo cổng 2):** giả thiết nền khai báo một lần, nay là dòng "Giả thiết:" riêng của `L11-1-02`.
- **C3 (đã chốt):** không dòng nối sang Bài 12 (Q8).
- **C5 (đã chốt):** Định lý 11.29 lên mặt trang cả (a) và (b).
- **C4 (còn mở):** 25 trên 48 trang nội dung trần 60 ở khoảng 51–60 (mục 8). Phần lớn tăng do các bổ sung của cổng 2; nếu cổng sau đòi ≤ 50, chỗ rút an toàn là dòng "Trực quan." mà hình đã thể hiện (`L11-2-10`, `L11-3-07`, `L11-4-06`) và dòng vấn đề dài (`L11-2-14`).
- **C6 (còn mở):** đề xuất G1–G5 chuyển vào `review-log.md` cho tác giả (NT3).
- **C7 (mới):** phân rã (2a)–(2f) của câu hỏi mạch 2 nằm ở bảng mạch và cột "Bước tiến"; mặt trang `L11-2-03` chỉ có câu khẳng định của (2a), vì liệt kê sáu câu con thêm khoảng 50 âm tiết. Cần xác nhận cách này đạt NT13.

## 13. Kiểm tra máy dự kiến (NT28, P10)

- Lược đồ mã `L11-k-mm` (bìa `L11-1-01`, trang tiêu đề mạch `L11-k-00`, `id="mach-k"`): phép kiểm ID bìa của `deck_lint.py` đạt. Không `<style>`, không `style=""` (P7); bố cục hai cột dùng `.grid2` có sẵn của `lecture-course.css`.
- `deck_lint.py --course rl-plan`: dự kiến bốn `SYLL60` (ba ngoại lệ có lý do `L11-1-03`, `L11-1-04`, `L11-1-07` và `L11-6-08` phát hiện giả đã biết, mục 8; `L11-3-10` hết vượt trần sau lượt rút chữ); `THESIS22` đạt (câu bìa 18 âm tiết, mục 15); 0 `LINES6`, `LEAD25`, `LABEL`, `REPEAT`, `STRUCT`. `BANNED`: ghi chú diễn giả của sáu trang tiêu đề mạch và các trang cuối mạch đã viết lại, không còn "Mạch này", "mạch này", "Không có khái niệm mới", "Phần này" (cổng 2); người viết deck chạy công cụ trên cả ghi chú diễn giả.
- `formula_overflow.py` ở 390 × 844: các công thức dài cần `aligned`, mỗi quan hệ một dòng, không `\tag`, không `\text{}` tiếng Việt: (2.1) ở `L11-2-03`; (d) ở `L11-2-08`; công thức trong dòng 1 của `L11-3-04` (nếu tràn thì đưa thành công thức hiển thị, vẫn sáu dòng); (3.2) ở `L11-3-06`; chỉ số ở `L11-3-07`; (4.1) ở `L11-4-02`; (4.2), (4.3) ở `L11-4-03`; (4.4) ở `L11-4-06`; (5.1) ở `L11-5-04`; (5.2) ở `L11-5-05`; $T_\Omega$ ở `L11-5-07`; (5.3) ở `L11-5-08`; thêm từ lượt rút chữ: chỉ số $\arg\max$ của `L11-3-07`, $G_0$ của `L11-5-06`, $\Omega(s)$ trong dòng Định nghĩa 11.41 của `L11-5-02`.
- Nhãn hình ở 390 × 844: theo quyết định D-11 trong `review-log.md` (NT25 áp ở kích thước chiếu; không vẽ `-slide-narrow.svg`).
- Fragment hiện đủ bằng phím: `L11-2-12`, `L11-3-11`, `L11-4-08`, `L11-5-09`, `L11-6-05`. Liên kết `#/1` … `#/6` của `L11-1-05` (sáu mạch không đổi). Trình xem ghi chú và bài tập với `&deck=` từ `L11-6-07`.
- Kiểm cuối trên `python -m http.server <cổng> --bind 127.0.0.1` tạm (NT28).

## 14. Sửa theo cổng 2 (2026-11-20; `scratchpad/lec11/cong-storyboard-2.md`)

| Phát hiện của cổng (mức) | Trang | Sửa |
|---|---|---|
| C1 chưa áp (nghiêm trọng) | `L11-1-03`, `L11-1-04`, `L11-5-09` | hai trang mục tiêu (85, 94; ngoại lệ có lý do), bỏ `L11-1-08`; khôi phục `L11-5-09` cuối mạch 5, 11.7 "(trên lớp)" trên `L11-6-07`; bỏ gợi ý 11.7 khỏi `L11-5-08`; mục 3, 8, 9, 10, 12 |
| Định lý 11.29 mất "của bài toán cắt", (b) không trên mặt trang (nghiêm trọng) | `L11-3-10`, `L11-6-01` | phát biểu (a), (b) với "của bài toán cắt" và định nghĩa $v^D_*$; "Trực quan." và dòng "không áp cho Thuật toán 11.28" xuống ghi chú diễn giả; hình H22; hàng 11.29 của bảng tổng kết thêm "(b) phần thưởng không âm" |
| câu hỏi mạch 2 không bao nửa mạch (nghiêm trọng) | bảng mạch; `L11-2-03` … `L11-2-15` | phân rã (2a)–(2f) ở bảng mạch; cột "Bước tiến" của mọi trang mạch 2 ghi câu con nó trả lời và câu con nó mở ra (C7) |
| nhãn "Tốt hơn Q-learning" gán cho cả bốn dòng (nghiêm trọng) | `L11-6-03` | bỏ nhãn; mỗi dòng nêu vật so sánh; điều khiển dự báo trên hệ thật và vòng hở $1{,}04$ sang khối "Khi mô hình sai:" |
| câu bìa (trung bình) | `L11-1-01` | câu mới theo Tóm tắt chương; bỏ câu định nghĩa tự đặt khỏi ghi chú diễn giả |
| C3 chưa áp (trung bình) | `L11-6-08` | bỏ dòng Bài 12; S17 |
| "mô hình không trượt" (trung bình) | `L11-2-13`, H3 | "mô hình coi mọi bước là đi đúng" ở "Diễn giải:" và nhãn H3 |
| NT-RL-3 ở `-2-07` (trung bình) | `L11-2-07` | dòng 1 nêu giới hạn của Q-planning; "$n$ cập nhật" vào dòng ví dụ và hình H5 |
| NT8 ở `-2-10` (trung bình) | `L11-2-10` | bản nháp của cổng: dòng vấn đề, định nghĩa một vế, ví dụ gọn |
| $\Omega(s)$, $v_\Omega$ chưa định nghĩa (trung bình) | `L11-5-05`, `L11-5-07` | định nghĩa $\Omega(s)$ trong kết luận của Định lý 11.44; $v_\Omega$ gọi tên trong bảo đảm của Định lý 11.46 |
| "mẫu", "kia" chưa giải nghĩa (trung bình) | `L11-1-06`, `L11-2-03` | "Bốn bước thật trước đó không đổi ô nào."; "năm bước $(S,A,R,S')$ … theo cặp $(S,A)$" |
| dữ kiện ví dụ thiếu (trung bình) | `L11-2-06`, `L11-2-09`, `L11-5-08`, `L11-3-06` | $\alpha$, $Q(\mathrm B,\omega_1)$, $\bar r$, $N$ bằng KaTeX trên dòng ví dụ |
| câu hỏi mạch 5 hẹp (trung bình) | bảng mạch; `L11-5-07`, `L11-5-08` | "… để giá trị lan qua mê cung sau ít lần cập nhật hơn?"; bước tiến của hai trang viết lại |
| Định lý 11.29 không có hình (trung bình) | `L11-3-10` | H22 `uct-cat-do-sau-slide.svg` |
| câu nối chỉ ở ghi chú diễn giả (trung bình) | `L11-2-04`, `L11-2-14`, `L11-4-06`, `L11-3-10` | dòng 1 mới ở ba trang đầu; ở `L11-3-10`, hình H22 làm câu vấn đề |
| cụm `BANNED` trong ghi chú diễn giả (trung bình) | `L11-2-00`, `-3-00`, `-3-12`, `-3-11`, `-4-00`, `-5-00`, `-6-00` | viết lại bằng đối tượng cụ thể; bỏ "Không có khái niệm mới"; mục 13 |
| dòng dài (trung bình) | 12 trang | gạch con hoặc tách dòng; mục 8 |
| mật độ (trung bình) | theo bảng của cổng | áp các chỗ rút: `-2-13`, `-2-04`, `-3-02`, `-3-06`, `-3-07`, `-5-02` ($\tau$ sang `-5-04`); `-4-06`, `-5-08` không đạt mức cổng ước tính vì có thêm câu nối và tên đầy đủ (mục 8) |
| "Trực quan." dùng $L$ trước mệnh đề (nhẹ) | `L11-4-06` | viết bằng số $1{,}2$ và $0{,}4$ |
| "Trực quan." lặp kết luận; khó hiểu (nhẹ) | `L11-3-03`, `L11-3-10` | câu mới ở `-3-03`; `-3-10` xuống ghi chú diễn giả |
| câu tự kiểm tra (nhẹ) | `L11-6-06` | câu 1 một câu hỏi; câu 2 có đáp số $0{,}4$ |
| dòng dẫn mạch 5, 6 (nhẹ) | `L11-5-00`, `L11-6-00` | câu của cổng |
| ý tưởng chứng minh chỉ hai bước (nhẹ) | `L11-3-04` | ba bước; hai mục "Nhắc lại:" gộp một dòng để giữ sáu dòng |
| `LINES6` ở `-2-08` (nhẹ) | `L11-2-08` | công thức (d) trong dòng |
| hàng 11.36 thiếu Lipschitz (nhẹ) | `L11-6-01` | "$f$ Lipschitz hằng số $L$; chuỗi hành động cố định"; rút chữ hàng khác để giữ ≤ 80 |
| nhãn H4 (nhẹ) | H4 | nhãn độ lệch chuẩn, trục "độ lệch chuẩn" |
| số hiệu công thức ở câu dẫn (nhẹ) | `L11-4-02`, `L11-5-08` | "(4.1):", "theo (5.3):" |
| "bán-MDP" trước tên đầy đủ (nhẹ) | `L11-1-04`, `L11-5-00` | mục tiêu 6 "phương trình Bellman phân cấp"; `strand-keys` "Q-learning trên tùy chọn"; tên đầy đủ trên `L11-5-08` |
| bài tập xen sau cụm khác (nhẹ) | `L11-3-11`, `L11-4-08` | đặt ngay sau thuật toán của cụm; S18 |
| tiêu đề "Ngữ cảnh" (nhẹ) | `L11-1-06` | "Ví dụ: mê cung hai phòng" |
| hộp bốn câu (nhẹ) | `L11-1-07` | ghi vào ngoại lệ ở mục 8 |
| mã chủ đề trong trường "Nguồn" (nhẹ) | mục 4 | quy ước ở phần mở đầu |
| ghi chú của cổng: 11.4 "hầu chắc chắn"; 11.15(b) "độc lập với việc rút mẫu"; nhãn "Giả thiết:" riêng | `L11-2-13`, `L11-2-15`, `L11-1-02` | áp nhãn "Giả thiết:" riêng; hai lượng từ phụ ở ghi chú diễn giả vì trang đã sát trần |

Thay đổi ghi chú diễn giả theo mặt trang mới ghi ở từng mục của mục 4. Trang đổi và hai trang hai bên cần kiểm lại ở cổng sau.

## 15. Lượt rút chữ (2026-11-20)

Người dùng chọn "Rút chữ về ≤ 40–45 rồi viết" (2026-11-20). Lượt này chỉ đổi mặt trang, ghi chú diễn giả, hình và các mục đếm của storyboard; không đổi số trang, `data-slide-id`, thứ tự, bước tiến, hành trình hay lượt tính tay trước thuật toán.

- **Kết quả** (mục 8, sau kiểm lại): 48 trang nội dung trần 60 có trung vị 43 âm tiết (trước lượt rút 52,5; ngay sau lượt rút 42,5): 15 trang ≤ 40, 18 trang 41–45, 15 trang > 45, lý do từng trang ở mục 8; không trang nào vượt trần 60 ngoài `L11-1-07`. 43 trang đổi mặt trang (kể cả bìa).
- **Cách rút**: bỏ lời dẫn, câu chuyển ý, chữ nhắc lại; thay câu bằng công thức hoặc ký hiệu ($\Pr\{\tau<\infty\}=1$, $\arg\max$, $x_{t+1}=0{,}4x_t$, $v_\Omega=\sup_\mu v_\mu$, $R_{t+1}\in[0,1]$); hai trường hợp của `L11-2-14` thành bảng; giải thích xuống ghi chú diễn giả; một hình mới H23.
- **Chuyển trong mạch 5**: $\Omega(s)$ và $v_\mu$ về Định nghĩa 11.41 (`L11-5-02`), đúng chỗ của ghi chú; dòng "hành động là tùy chọn" sang `L11-5-04`, cạnh câu "với hành động một bước, $p$ là xác suất chuyển nhân $\gamma$" của ghi chú.
- **Nhật ký từng dòng bị cắt**: `scratchpad/lec11/sb2/rut-chu.md` (chữ cũ, chữ mới, nơi đến: ghi chú diễn giả, hình, công thức, bỏ vì trùng).
- **Quyết định của điều phối viên (2026-11-20)**: (R1) câu bìa mới "Một mô hình học từ các bước thật cho phép dùng mỗi bước thật cho nhiều cập nhật." (18 âm tiết, `THESIS22` đạt), so sánh với Q-learning xuống ghi chú diễn giả của bìa. (R2) giữ các lượt tính tay hiện có. (R3) G1 không nhận: ghi chú không sửa, `L11-1-07` 61/60 là ngoại lệ (hộp giữ nguyên câu chữ §1.1, NT11).
- **Kiểm lại của cổng 2** (2026-11-20, `scratchpad/lec11/cong-storyboard-2.md`, mục "Kiểm lại"; diff mặt trang ở `scratchpad/lec11/sb2/sua-kiem-lai.md`): sáu phát hiện trung bình đã sửa theo câu thay của báo cáo (`L11-3-03` "Trực quan." của $\pi_{\mathrm{ro}}$; `L11-3-10` bảo đảm (a) so với hành động tối ưu của bài toán cắt; `L11-2-15` "một phần mười chi phí"; `L11-3-01` định nghĩa $\bar G(a)$; `L11-2-08` "chọn ngẫu nhiên" ở bước (f); `L11-2-09` bảng khuôn T1); chín phát hiện nhẹ đã áp (`L11-2-07`, `-2-10`, `-6-06`, `-2-13` cùng nhãn H3, `-2-14`, `-3-04`, `-6-05`, `-3-06`, `-2-11`). Phát hiện nhẹ về câu bìa không áp: NT11 hiện hành đặt điều kiện ở ghi chú diễn giả của bìa, và điều phối viên đã chọn câu R1.
