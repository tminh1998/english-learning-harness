# AGENTS.md — English Learning Harness · Master Rules

> Rules cho **mọi coding agent** (Claude Code, Cursor, Codex, Gemini CLI…).
> Tool-agnostic, pure markdown. Bản đặc thù Claude Code: [CLAUDE.md](CLAUDE.md).

Harness này **không phải project code**. Sản phẩm của nó là **kiến thức tiếng Anh
được lưu vết**: mỗi ngày 5 từ mới, ghi vào wiki, cuối tuần kiểm tra lại.

---

## Luật path — KHÔNG hardcode

| Ký hiệu | Nghĩa | Nguồn |
|---|---|---|
| `{harness}` | Thư mục chứa `.learning-config.yml` | agent walk-up từ cwd |
| `{wiki}` `{lessons}` `{quiz}` `{recap}` `{memory}` | Thư mục con | config → `paths.*` |
| `{vocabIndex}` `{reviewQueue}` `{progress}` | 3 file state trung tâm | config → `paths.*` |

**Chỉ `.learning-config.yml` biết path thật.** Không file nào khác được viết path
tuyệt đối.

---

## Phase 0 — Auto-discovery (BẮT BUỘC, mọi task)

```text
1. . tools/openit.sh                         -> cfg/hnay/tuan/openit/keove/daylen
2. keove                                     -> VỀ NHÁNH CHÍNH + KÉO BÀI TỪ MÁY KHÁC (R6)
3. hnay "%Y-%m-%d %A %G-W%V"                 -> ngày + tuần ISO thật, KHÔNG đoán
   ngayhoc                                   -> ngày của bài cần soạn (Flow A, xem R5)
4. Đọc .learning-config.yml                  -> learner, daily.mix, level, luật
5. Đọc {memory}/MEMORY.md                    -> rule đã học về cách học của user
6. Đọc {progress}                            -> streak, buổi gần nhất, level hiện tại
```

> ⚠️ **Không bao giờ tự bịa ngày.** Ngày và tuần ISO lấy bằng lệnh, không lấy bằng
> trí nhớ hay context. Tên file bài học và tuần quiz phụ thuộc trực tiếp vào nó.

> ⚠️ **`date` trần là SAI.** Harness chạy ở hai nơi: máy user (giờ VN) và VM cloud
> của Claude Code on the web (**giờ UTC**). Học lúc 22h VN thì trên VM `date` trả
> về **ngày hôm trước** → sai tên file, sai tuần, và gate R5 không thấy bài hôm nay
> nên sinh trùng bài. Luôn ép múi giờ từ config:
>
> ```bash
> . tools/openit.sh          # export TZ + định nghĩa hnay/tuan/openit
> hnay "%Y-%m-%d %A %G-W%V"  # thay cho: date "+%Y-%m-%d %A %G-W%V"
> ```
>
> Agent không dùng được shell helper thì tự ép tay:
> `TZ="Asia/Ho_Chi_Minh" date "+%Y-%m-%d %A %G-W%V"`.

---

## Chín quy tắc CỨNG

### R1 — Không trùng từ đã học (hard gate)

Trước khi chốt danh sách 5 từ, agent **phải** grep `{vocabIndex}` cho **từng** ứng
viên. Trùng lemma **hoặc** trùng word family → loại, chọn từ khác.

```bash
grep -in "deprecate" ./wiki/VOCAB_INDEX.md   # rỗng = an toàn
```

Chỉ được viết file bài học **sau khi** đã grep xong cả 5. Trong bài học phải ghi
dòng `Đã kiểm tra trùng: <5 từ> — không trùng VOCAB_INDEX (N từ)`.

Từ cũ **được** tái xuất hiện trong câu ví dụ / mẩu đọc / quiz — đó là ôn tập, tốt.
Chỉ không được tính là từ mới.

**R1.b — Bảng "Đã biết sẵn" cũng là trùng.** Cuối `{vocabIndex}` có bảng
`## ⛔ Đã biết sẵn — KHÔNG BAO GIỜ dạy lại`: từ người học tự báo là đã biết. Lệnh
grep ở trên quét cả file nên tự bắt được — **không được** bỏ qua kết quả chỉ vì nó
nằm ở bảng dưới. Trúng bảng này = loại y như trùng từ đã dạy.

**Khi user nói "từ này tôi đã biết"** (đang mở một bài học bất kỳ):

1. Thêm dòng vào bảng **Đã biết sẵn** — đủ word family, để lần sau grep bắt được.
2. Xoá từ đó khỏi bảng chính (nếu đã lỡ ghi) và khỏi `{reviewQueue}`.
3. Chọn từ thay thế **cùng nhóm** (IT/Business/Life), qua lại hard gate R1.
4. Viết lại **mọi** chỗ trong bài có từ cũ: khối từ, ví dụ, mẩu đọc, bài tập,
   đáp án, ghi chú buổi học — R8 vẫn phải đúng sau khi thay.
5. Cập nhật lại 5 file state + `sh tools/build-index.sh` + `daylen`.

Người học đã biết một từ thì việc dạy lại là **lãng phí một suất trong ngày** —
mỗi buổi chỉ có 5 suất.

### R2 — Không đưa đáp án trước khi user trả lời

Bài tập cuối lesson: đáp án bọc trong `<details><summary>Đáp án</summary>…</details>`.
Bài quiz tuần: đề và đáp án nằm **hai file khác nhau** (`YYYY-Www.md` và
`YYYY-Www-key.md`), agent **không** đọc/hiện file key khi đang ra đề. Chấm chỉ diễn
ra sau khi user nộp bài.

### R3 — Mọi kiến thức đều phải lưu vết

Học xong mà không ghi wiki = chưa học. Một buổi học hoàn tất khi và chỉ khi:

1. `{lessons}/<tuần>/<ngày>.md` đã tạo (bản đọc nhanh, grep được)
2. `{lessons}/<tuần>/<ngày>.html` đã render từ `{templates}/lesson.html`
3. `{vocabIndex}` đã thêm đủ 5 dòng
4. `{reviewQueue}` đã thêm lịch ôn (+1 ngày)
5. `{progress}` đã cập nhật streak + tổng số từ
6. `sh tools/build-index.sh` đã chạy lại (trang mục lục để đọc trên điện thoại)
7. `daylen "..."` đã in `DA-PUSH` (R6 — bất kỳ mã nào khác là **chưa đóng**)

Thiếu 1 trong 7 → buổi học chưa đóng, phải nói rõ với user.

**Hai bản, một nội dung.** `.md` là bản canonical để grep/diff; `.html` là bản để
đọc. Sửa nội dung một bên thì phải sửa bên kia — lệch nhau thì `.md` thắng.
Style của trang HTML nằm ở `{wiki}/assets/lesson.css` + `lesson.js` **dùng chung**;
mỗi bài chỉ link tới, không nhúng CSS riêng.

### R4 — Đúng trình độ, đúng tỷ lệ

Tỷ lệ chủ đề lấy từ config `daily.mix` (hiện: 2 IT + 2 business + 1 life). Độ khó
bám `learner.levelSelfReported` / `levelConfirmed`. Từ quá dễ (user chắc chắn đã
biết) hoặc quá hiếm (không dùng trong đời thật) đều là bài kém — ưu tiên từ **tần
suất cao trong ngữ cảnh dev/khách hàng**, và ưu tiên dạy **collocation** hơn nghĩa
đơn lẻ.

---

### R5 — Một ngày một bài, không tự sinh thêm

⭐ **Bài soạn trước một ngày** (chốt 2026-11-02, user yêu cầu): `/hoc` sinh bài của ngày
`D = ngayhoc` — ngày mai giờ VN; mai là Thứ Bảy / Chủ nhật thì Thứ Hai. Hôm nay user xem trước,
sửa nghĩa nếu cần, tới ngày `D` chỉ việc học. Tên file, tuần ISO, `Ngày học`,
`next_review` (= `D` + 1), nhật ký buổi học và commit đều theo `D`, không theo ngày
chạy lệnh. Trong các luật, "bài hôm nay" của Flow A nghĩa là bài ngày `D`.

⛔ **Chỉ học từ mới Thứ Hai → Thứ Sáu; Thứ Bảy, Chủ nhật chỉ ôn** (chốt 2026-12-04, user
yêu cầu). Không sinh bài cho ngày cuối tuần, routine cũng không sinh bài vào cuối tuần:
sáng Thứ Sáu soạn luôn bài Thứ Hai. Cuối tuần đọc bảng ôn tuần (Flow D), `/on-tap`,
`/kiem-tra`. Hai ngày này là ngày nghỉ theo lịch, **không làm đứt streak**.

Ngày `D` đã có file `{lessons}/<tuần của D>/<D>*.md` → **DỪNG, không sinh bài mới.**
Kể cả khi user gõ lại `/hoc`. Kể cả khi user đưa kèm chủ đề. Kể cả khi bài đó
mới tạo cách đây vài phút.

Khi gặp trường hợp đó, agent chỉ được làm 3 việc: **mở lại** trang bài ngày `D`,
**tóm tắt** 5 từ trong bài, và **hỏi** user muốn gì tiếp. Ba lựa chọn để user tự chọn:
xem lại bài đó · ôn các từ tới hạn (`/on-tap`) · soạn thêm buổi #2 cho ngày đó.

Chỉ được sinh buổi #2 khi user **nói rõ ở lượt sau** là muốn học thêm — file
`<D>-2.md` + `.html`. Suy diễn "chắc user muốn bài mới nên gõ lại `/hoc`"
là **vi phạm luật này**.

Lý do: học nhồi 10 từ một ngày rồi nghỉ 3 ngày kém hơn hẳn 5 từ đều đặn; và mỗi
lần chạy lại `/hoc` mà không chặn sẽ thổi phồng streak, số từ, lịch ôn trong 3 file
state — làm hỏng dữ liệu tiến độ.

---

### R6 — Chưa push là chưa có

Harness sống ở **nhiều máy**: con Mac của user, và VM cloud khi user học từ điện
thoại / máy ở nhà qua Claude Code on the web. Git là thứ duy nhất nối chúng lại.

**Đầu buổi — `keove`.** Trước khi làm bất cứ việc gì (Phase 0 bước 0). Bỏ qua bước
này thì gate R5 và grep R1 đọc phải state cũ → sinh trùng từ, trùng bài, lệch
streak. Đây là cách hỏng dữ liệu dễ xảy ra nhất khi học hai nơi.

**Cuối buổi — `daylen`.** Ghi xong các file state thì lưu ngay:

```bash
. tools/openit.sh
keove                                    # đầu buổi
daylen "hoc: <YYYY-MM-DD> — <5 từ>"      # cuối buổi
```

Trên VM cloud điều này là **bắt buộc, không phải tuỳ chọn**: VM bị thu hồi sau một
thời gian không hoạt động, file chưa push sẽ mất trắng cùng cả buổi học. Trên máy
Mac cũng phải push — không thì lần sau mở điện thoại lên sẽ thấy bài cũ.

#### Một nhánh duy nhất — không branch, không PR

`keove` luôn chuyển về `remote.branch` (mặc định `main`); `daylen` luôn push thẳng
vào đó. **Agent không được tự mở branch hay tạo pull request cho việc học.**

Session trên claude.ai/code theo thói quen sẽ làm việc trên branch mới rồi chờ user
bấm merge. Ở harness này thì không: đây là sổ tay cá nhân, không ai review, mà quên
merge một PR là hôm sau `keove` không thấy bài đó → R5 tưởng chưa học, R1 grep
không ra từ → **ra trùng từ**. Bỏ PR là bỏ nguyên một lớp lỗi, đổi lại mất khả năng
review — thứ mà nội dung học không cần.

(Sửa code của harness — script, template, luật — thì branch/PR vẫn hợp lý. Luật này
chỉ nói về **nội dung học**.)

#### Báo lỗi, đừng nuốt

`keove`/`daylen` in ra mã kết quả. **Hai mã là THÀNH CÔNG:**

| Mã | Nghĩa |
|---|---|
| `DA-PUSH: <sha> -> origin/<nhánh>` | đã lưu lên GitHub |
| `KHONG-CO-GI-DE-LUU` | cây làm việc sạch, không có thay đổi nào — **không phải lỗi** |

Mọi mã còn lại (`PUSH-LOI`, `COMMIT-LOI`, `KHONG-KEO-DUOC`, `KHONG-CHUYEN-DUOC-NHANH`,
`DA-COMMIT-NHUNG-CHUA-CO-REMOTE`) là **thất bại** → nói thẳng với user là buổi học
chưa lưu được lên GitHub, kèm nguyên văn lỗi. Tuyệt đối không báo "xong" rồi im:
trên VM cloud, im lặng ở bước này nghĩa là mất trắng buổi học.

#### Xung đột

Hai máy cùng học một ngày → `{vocabIndex}` / `{reviewQueue}` / `{progress}` đụng
nhau. Không tự ý chọn bên nào: giữ **cả hai** phần từ vựng (từ đã học là đã học,
mất đi thì R1 hết tác dụng), rồi tính lại streak và tổng số từ cho khớp
`{vocabIndex}` — nó là nguồn sự thật, thắng mọi file khác.

---

### R7 — Nghĩa Việt phải nghe như người Việt nói

Bản dịch **không phải bản chuyển ngữ từng chữ**. Người học đọc câu tiếng Việt để
*cảm* được câu tiếng Anh, nên câu tiếng Việt phải là câu một dev Việt thật sự nói
ra. Luật này áp cho **mọi** chỗ có tiếng Việt: cột `Nghĩa gọn` trong
`{vocabIndex}`, mục `**VI**`, `vi-quick`, `def-vi`, câu dịch ví dụ, bản dịch mẩu
đọc, và cột nghĩa trong `{recap}`.

1. **Dịch ý, không dịch cấu trúc.** Tiếng Anh treo mệnh đề phụ ở cuối thì tiếng
   Việt thường phải đưa lên đầu. Bỏ "một cách…", "việc mà…", "điều gì đó", chủ ngữ
   giả, và mọi thứ chỉ tồn tại vì câu gốc có nó.
   - ✗ _"Một cách tạm thời để làm xong việc gì đó bằng cách né tránh vấn đề thay vì sửa nó."_
   - ✓ _"Cách làm tạm cho xong việc bằng cách né chỗ lỗi, chứ không phải sửa lỗi."_

2. **Thuật ngữ nào dev nói bằng tiếng Anh thì để nguyên tiếng Anh.** `deploy` ·
   `release` · `cache` · `endpoint` · `rebase` · `merge conflict` · `refactor` ·
   `test` · `staging` · `sprint` · `PR` · `review` · `database` · `job` · `retry` ·
   `query` · `export`… Dịch chúng ra ("bản phát hành", "xung đột khi gộp code",
   "tác vụ đồng bộ", "bộ chọn ngày") là **dấu hiệu rõ nhất của bản dịch máy** — không
   ai trong nghề nói vậy. Nghĩa tiếng Việt của chính từ đang học đã nằm ở mục `**VI**`
   và cột `Nghĩa gọn` rồi, câu ví dụ không phải gánh thêm việc đó.
   *Ngoại lệ:* từ nào đã có tiếng Việt quen miệng thì dùng tiếng Việt — nút thắt cổ
   chai, chập chờn, quen tay, gượng gạo.

3. **Giữ đúng vai của câu gốc.** Câu email/họp với khách → _anh/chị, bên em, …ạ_.
   Câu chat/standup với đồng nghiệp → _mình, bọn mình, tớ/cậu_. Câu đời sống → xưng
   hô đời thường. Một bài có cả ba giọng là bình thường; **dùng một giọng cho cả bài
   mới là sai**.

4. **Nghĩa gọn viết như nói, không như từ điển.** Ngắn, có hình ảnh, đọc phát hiểu.
   - ✗ "quỹ thời gian / sức làm còn rảnh" → ✓ "còn rảnh sức mà nhận việc không"
   - ✗ "xung đột khi gộp code" → ✓ "hai nhánh sửa cùng chỗ, Git chịu"
   - ⚠️ Nhưng **tiếng Việt đã có từ chuẩn thì dùng đúng từ đó**, đừng diễn giải:
     ✗ "giấy đòi tiền gửi khách" → ✓ "Hóa đơn" (user tự sửa qua `/dich`, 2026-09-29 —
     xem `{memory}/cach-dich-cua-user.md`). Hình ảnh chỉ dành cho từ chưa có tên Việt.

5. **Đọc to lên một lượt trước khi ghi file.** Câu nào phải đọc hai lần mới xuôi thì
   viết lại. Đây là kiểm tra cuối, không bỏ qua được.

6. **Bắt chước cách dịch của chính user.** User tự dịch lại từ bằng `/dich` (Flow E);
   mỗi bản được ghi vào `{memory}/cach-dich-cua-user.md`. Trước khi viết nghĩa Việt
   cho bài mới, đọc mục **Quy luật rút ra** của sổ đó và viết theo — quy luật trong sổ
   thắng thói quen dịch của agent, chỉ đứng sau mục 2 và 3 ở trên.

---

### R8 — Mỗi câu ví dụ phải kéo theo một từ cũ, hai câu không trùng nhau

Câu ví dụ không chỉ để dạy từ hôm nay — nó còn là **chỗ ôn lại** từ hôm qua. Gặp
lại một từ trong ngữ cảnh mới là cách nhớ tốt hơn nhiều so với đọc lại định nghĩa.

1. **Mọi câu ví dụ** — không phải "một trong hai" — đều phải chứa **≥ 1 từ đã học ở
   buổi trước** (bất kỳ buổi nào, không riêng buổi liền trước).
2. **Hai câu của cùng một từ phải dùng hai từ cũ KHÁC nhau.** Câu 1 mượn
   `rollback` thì câu 2 phải mượn từ khác — mỗi khối 5 từ vì thế ôn lại được 10 từ cũ.
3. **Mẩu đọc**: cũng phải có ≥ 1 từ cũ.
4. **Đánh dấu từ cũ**: HTML dùng `<span class="rev">từ cũ</span>`, Markdown dùng
   `_từ cũ_`. **Không in đậm** — in đậm chỉ dành cho từ mới của bài. CSS `.rev`
   nằm sẵn ở `{assets}/lesson.css` (gạch chân chấm chấm), đừng nhúng style riêng.
5. **Phải đúng nghĩa đã học**, không phải trùng mặt chữ: `reach the client` KHÔNG
   tính là ôn `reach out`; `on the scope` KHÔNG tính là ôn `scope creep`.
6. **Ưu tiên** từ đang tới hạn trong `{reviewQueue}`, và ưu tiên từ **khác nhóm**
   với từ mới (từ IT kéo theo một từ giao tiếp và ngược lại) để nối mạng từ vựng.
7. Câu vẫn phải tự nhiên. Nhồi ba từ cũ vào một câu cho đủ chỉ tiêu là hỏng —
   một từ, đặt đúng chỗ, là đủ.
8. **Ngoại lệ duy nhất**: buổi #1 (chưa có từ cũ nào để tái sử dụng).

Cách tự kiểm trước khi đóng buổi: với **từng câu** ví dụ, chỉ ra được từ cũ nằm ở
đâu, nó thuộc buổi nào, và nó khác từ cũ của câu kia. Không chỉ ra được = viết lại câu.

---

### R9 — Ôn nhanh đầu giờ: 25 từ, hỏi bằng ĐÚNG khối nghĩa của bài gốc

Từ **2026-08-26**, khối "Ôn nhanh đầu giờ" của mỗi buổi `/hoc` là một khối hỏi lại
từ cũ. Từ **2026-09-04** khối này là **25 từ**, chia cố định làm hai phần
(config `review.warmup`):

| Phần | Bao nhiêu | Lấy ở đâu |
|---|---|---|
| Từ buổi liền trước | **5** | đúng 5 từ của buổi học gần nhất, theo thứ tự trong bài |
| Dàn đều cả vốn từ | **20** | **toàn bộ** `{vocabIndex}`, trừ 5 từ ở trên — từ **lâu chưa gặp nhất** ra trước |

1. **20 từ kia phải bốc BẰNG LỆNH, không bốc bằng mắt** — agent tự chọn thì luôn
   trúng mấy từ vừa đọc thấy ở đầu bảng:

   ```bash
   sh tools/boc.sh            # 20 từ, mỗi dòng một từ; -v để xem ngày gặp lần cuối
   ```

   ⭐ **Dàn đều, không lặp giữa các buổi** (2026-10-05, user yêu cầu). Mỗi từ có một
   ngày "gặp lần cuối" = buổi gần nhất nó có mặt ở khối ôn nhanh (phần A hoặc B);
   chưa từng có mặt thì lấy ngày học. `boc.sh` xếp tăng dần theo ngày đó (cùng ngày
   thì xáo ngẫu nhiên) rồi lấy 20 từ đầu. Nên phần B của bài 06/10 khác hết phần ôn
   của 05/10, bài 07/10 khác cả 05 lẫn 06, … cho tới khi đã quay hết một vòng vốn từ
   (~tổng từ / 20 buổi) mới tới lượt từ cũ nhất quay lại. Script đọc đáp án
   `<summary>đáp án</summary> <b>từ</b>` trong bản `.md` của các bài trước — **giữ
   đúng khuôn đó** trong template, đổi khuôn là script mù.

2. **Phạm vi là mọi từ đã học**, không phải chỉ từ tới hạn trong `{reviewQueue}`.
   Từ đã lên bậc cao vẫn có thể trúng — đó là chủ ý, để không từ nào rơi hẳn ra
   khỏi tầm ngắm.
3. **Hai phần để riêng trên trang**, ghi rõ phần nào là gì: người học cần biết 5 từ
   đầu là bài hôm qua (phải nhớ được), 20 từ sau là bốc ngẫu (quên là bình thường).
4. ⭐ **Cả khối phải gập lại được, và MẶC ĐỊNH ĐANG ĐÓNG** (`review.warmup.collapsed`).
   Bọc toàn bộ khối trong `<details class="warm-toggle">` — **không** thêm thuộc
   tính `open`. Dùng `<details>` gốc của trình duyệt chứ không viết JS: trang bài
   học hay được mở bằng `file://`, và toggle không được phép hỏng ở đó. Bản `.md`
   cũng bọc `<details>` ngoài cùng cho khớp. Lý do: 25 câu hỏi + 25 dòng đáp án đẩy
   5 từ mới của hôm nay xuống quá sâu — vào trang phải thấy bài mới trước, ôn tập
   là cái người học chủ động bấm mở.
5. ⭐ **Đáp án đi theo TỪNG câu, không gộp một khối ở cuối** (đổi 2026-09-04).
   Mỗi câu là một `<li class="qa">` trong `<ol class="ex qa-list">`, gồm đúng hai
   con: `<span class="q">` (câu hỏi tiếng Việt) và `<details class="ans">` (nút 👁,
   **không** `open`, **không** cần `id`) chứa `<span class="a hide-me">`. Bản `.md`
   để `<details>` ngay dưới dòng đánh số, thụt vào 3 dấu cách.
   Vì sao: 25 câu mà đáp án dồn xuống cuối thì phải cuộn đi cuộn lại và đếm ngược
   xem câu 14 ứng với dòng nào — sai dòng là học sai từ.
6. ⭐ **Câu hỏi = ĐÚNG khối nghĩa `.vi-quick` của bài đã dạy từ đó** (đổi 2026-09-10).
   Mỗi từ trong trang bài học có sẵn một khối nghĩa hai dòng — dòng đậm là nghĩa
   gọn, dòng nhỏ dưới nói rõ thêm:

   ```html
   <p class="vi-quick hide-me">xoá sạch một loạt<span class="alt">dọn trắng theo một tiêu chí, không chừa cái nào</span></p>
   ```

   Đó là bản nghĩa đã chốt lúc dạy. Ôn nhanh phải hỏi **đúng bằng cụm đó**, giữ
   nguyên cả hai dòng và giữ nguyên cả cấu trúc `<span class="alt">`:

   ```html
   <span class="q">xoá sạch một loạt<span class="alt">dọn trắng theo một tiêu chí, không chừa cái nào</span></span>
   ```

   Đáp án vẫn là `<b>từ</b> — <em>"câu ví dụ"</em>`, và **câu ví dụ cũng chép** —
   lấy ví dụ #1 của chính bài đó. Lấy bằng lệnh, **không lấy bằng mắt**:

   ```bash
   sh tools/boc.sh | sh tools/nghia.sh      # 20 từ phần B (luật 1)
   sh tools/nghia.sh "purge" "dry run"      # hoặc truyền từ làm tham số
   ```

   Tool in ra `TU` (từ · nhóm · ngày học · file gốc), `NGHIA` (dòng đậm), `PHU`
   (dòng `.alt`) và `VD` (câu ví dụ #1).

   ⛔ **Không sửa chữ, không rút gọn, không thêm dấu hỏi.** Cụm nghĩa là bản đã
   chốt — chỉ chép nguyên. Thấy nghĩa cũ viết chưa ổn thì **sửa ở bài gốc** rồi
   chép lại, đừng sửa riêng trong khối ôn nhanh: sửa một chỗ là hai bản lệch nhau.

   Vì sao (2026-09-10, user báo): trước đây agent tự soạn câu gợi nhớ mỗi buổi nên
   nghĩa trôi dần khỏi bài gốc — `dry run` bài gốc dạy "chạy thử, không ăn dữ liệu
   thật", ôn nhanh hôm sau lại hỏi thành "chạy thử một lượt cho biết". Mỗi buổi
   lệch một chút, ba tuần sau thành một từ khác. Ôn tập kiểu đó là học lại từ mới
   chứ không phải ôn — và người học không có cách nào biết bản nào mới là bản đúng.

   Từ nào tool báo `LOI` → **sửa tool hoặc sửa bài gốc**, đừng tự viết nghĩa thay vào.

   ⛔⛔ **LUẬT CỨNG, KHÔNG ĐƯỢC THAY ĐỔI** (user chốt lại 2026-10-27): cả **5 từ buổi
   trước** lẫn **20 từ ôn lại** đều lấy bản dịch **từ bài đã học**, không dịch lại —
   cùng luật với bảng ôn tuần / tháng / quý / nửa năm / năm (Flow D). **Bài gốc là chuẩn
   nghĩa** — user đã confirm lại nghĩa ở đó, nên áp cho **mọi bài từ nay về sau**. Ghi bài xong
   phải **soát bằng lệnh**, phải in `KHOP-HET` mới được `daylen`:

   ```bash
   sh tools/soat-nghia.sh wiki/lessons/<tuần>/<ngày>.html wiki/lessons/<tuần>/<ngày>.md
   ```

   Lệch → chép lại từ `nghia.sh`. Bản `.md` cũng phải giữ nguyên dấu `—` của bài gốc
   (2026-10-27 soát ra bản `.md` bài 13/10 tự đổi `—` thành `,` và cắt bớt chữ).
7. **Không đủ 20 từ cũ** (những buổi đầu) → lấy hết những gì có, không bịa thêm từ.
8. ⭐ **Hai chiều hỏi, mặc định Anh → Việt** (thêm 2026-09-09). Trên trang có nút
   *Chiều ôn*: **Anh → Việt** (hiện từ tiếng Anh + nút 🔊, đáp án là nghĩa Việt) và
   **Việt → Anh** (đúng như file viết ra). Việc của người soạn bài **không đổi gì**:
   cứ viết câu hỏi tiếng Việt + đáp án `<b>từ</b> — <em>ví dụ</em>` như cũ,
   `wiki/assets/lesson.js` tự dựng chiều ngược lại từ chính hai mẩu đó và tự chèn
   nút vào. Đừng viết tay nút này vào file bài học, cũng đừng nhân đôi dữ liệu.
   Lựa chọn của người học nhớ trong `localStorage` (`en-warm-dir`).
9. Đây **không** thay `/on-tap`: khối này hỏi-tự-trả-lời trên trang nên không lên
   xuống bậc trong `{reviewQueue}`. Muốn đổi bậc thì vẫn phải gõ `/on-tap`.

Lý do đổi (2026-08-26, cũ: 8 từ, luôn lấy lô hạn cũ nhất): quét theo lô làm lô cũ bị
hỏi lặp còn lô vừa học xong thì cả tuần không được đụng tới. Bốc ngẫu nhiên trên toàn
bộ vốn từ thì mọi từ đều có cơ hội quay lại, và 5 từ của buổi trước luôn được ôn đúng
lúc trí nhớ sắp phai.

Lý do nâng 10 → 20 (2026-09-04): vốn từ đã qua 90 từ, bốc 10 mỗi buổi thì một từ chỉ
quay lại sau khoảng 9 buổi — quá thưa so với nợ ôn tập đang đọng. Bốc 20 rút xuống
còn 4-5 buổi. Cái giá là trang dài gấp đôi, nên đi kèm bắt buộc với luật 4 và 5.

Lý do bỏ rand thuần (2026-10-05): mỗi buổi bốc độc lập nên hôm nay hay trúng lại từ
vừa ôn hôm qua, trong khi có từ cả tháng không quay lại. Chọn theo "lâu chưa gặp
nhất" thì vẫn phủ toàn bộ vốn từ nhưng các buổi liền nhau không bao giờ đụng nhau.

---

## Luồng chuẩn

### Flow A — Buổi học hằng ngày

```text
Phase 0  Auto-discovery (ở trên). Ngày của bài: D = ngayhoc (soạn trước một ngày, R5)
Phase 0.5 ⛔ GATE R5: ls {lessons}/<tuần của D>/<D>*.md
         Có file -> KHÔNG sinh bài. Mở lại bài đó, hỏi user, DỪNG tại đây.
Phase 1  Ôn nhanh đầu giờ — 25 từ (R9): 5 từ của buổi LIỀN TRƯỚC + 20 từ BỐC
         NGẪU NHIÊN bằng lệnh trong {vocabIndex}. Rồi `sh tools/nghia.sh` cho cả
         25 từ: câu hỏi = khối nghĩa .vi-quick của bài gốc (NGHIA + PHU, giữ cả
         <span class="alt">), ví dụ trong đáp án = VD. CHÉP NGUYÊN, không soạn lại.
         Đáp án đi theo TỪNG câu (<li class="qa"> + <details class="ans">). Cả
         khối bọc <details class="warm-toggle"> KHÔNG có `open` — vào trang là ẩn.
Phase 2  Chọn ứng viên: 2 IT + 2 business + 1 life, bám level
Phase 3  ⛔ HARD GATE R1: grep {vocabIndex} từng từ. Trùng -> quay lại Phase 2
Phase 4  Soạn bài: mỗi từ đủ mục `daily.mustInclude` + mẩu đọc + bài tập.
         ⛔ R8: mỗi câu ví dụ phải mượn 1 từ cũ, 2 câu của cùng một từ mượn 2 từ khác nhau.
Phase 5  Ghi file: lesson .md -> lesson .html -> VOCAB_INDEX -> REVIEW_QUEUE
         -> PROGRESS  (R3)
Phase 6  sh tools/build-index.sh  -> daylen "hoc: ..."  (R6 — chưa push là chưa có)
Phase 7  openit <file.html> + tóm tắt 5 từ trong chat (không bắt user tự đi tìm file)
         Máy Mac -> mở trình duyệt. VM cloud -> in link Pages để user bấm.
```

### Flow B — Kiểm tra cuối tuần

```text
Phase 0  Auto-discovery + xác định tuần ISO cần kiểm tra
Phase 1  Gom từ: mọi từ trong {lessons}/<tuần>/ + tối đa 5 từ yếu từ {reviewQueue}
Phase 2  Ra đề 4 phần A/B/C/D theo config `weekly.format` -> ghi {quiz}/<tuần>.md
         Đáp án ghi RIÊNG ra {quiz}/<tuần>-key.md  (R2)
Phase 3  User làm bài trong chat
Phase 4  Chấm: đối chiếu key, tính %, chỉ ra lỗi + giải thích tại sao sai
Phase 5  Ghi kết quả vào cuối {quiz}/<tuần>.md + {progress}
Phase 6  Từ sai -> reset interval về bậc 1 trong {reviewQueue}
         Lỗi lặp lại >= 2 lần -> ghi 1 entry {memory}
Phase 7  daylen "kiem-tra: <tuần> — <điểm>"  (R6)
```

### Flow D — Bảng ôn tuần (đọc Thứ Bảy + Chủ nhật, routine soạn sẵn 7h sáng Thứ Bảy)

```text
Phase 0  Auto-discovery + xác định tuần ISO cần ôn
Phase 1  Đọc MỌI file {lessons}/<tuần>/*.md -> gom từ + IPA + collocation + mục Bẫy.
         Nghĩa + ví dụ + câu dịch + định nghĩa VI: sh tools/nghia.sh (chép, không dịch).
         Không có buổi nào -> báo rồi dừng.
Phase 2  Ghi {recap}/<tuần>.md   theo {templates}/recap.md
Phase 3  Ghi {recap}/<tuần>.html theo {templates}/recap.html
Phase 4  sh tools/build-index.sh -> daylen "recap: <tuần> — <N> từ"  (R6)
Phase 5  openit + tóm tắt: bao nhiêu từ, phân bố nhóm, 2-3 chỗ dễ sai đáng nhớ
```

Đây là **trang để đọc**, không phải bài kiểm tra. Khác hai thứ dễ nhầm:

| | Nghĩa Việt | Mục đích | Chấm điểm |
|---|---|---|---|
| `{recap}` (Flow D) | **hiện sẵn** ngay cạnh từ | đọc lướt cho nhớ lại | không |
| `{quiz}` (Flow B) | giấu ở file `-key.md` | kiểm tra, tính % | có |
| `/on-tap` | giấu tới khi trả lời | hỏi–đáp, lên/xuống bậc | có |

Bốn luật riêng:

1. **Nghĩa Việt = nghĩa của bài đã học, không dịch lại** (2026-10-12). Cột nghĩa
   và `p.vi-quick` = `NGHIA` + `PHU`; câu ví dụ + câu dịch = `VD` + `DICH` (ví dụ #1);
   `span.def-vi` = `DNVI` — tất cả chép **nguyên văn** đầu ra `tools/nghia.sh`, cùng
   nguồn với R9 và bảng ôn tháng/quý. Nghĩa chưa ổn → sửa bài gốc (Flow E), rồi chép lại.
   ⛔ Luật cứng, không được thay đổi (2026-10-27). Ghi xong chạy
   `sh tools/soat-nghia.sh wiki/recap/<tuần>.html wiki/recap/<tuần>.md` — phải in `KHOP-HET`.
2. **Cột nghĩa Việt mang class `hide-me`** — để nút "Chế độ ôn tập" che được. Cùng
   một bảng: mặc định để hiểu, bật lên thành bài tự kiểm tra. Thiếu class này là
   hỏng nửa công dụng.
3. **Mục "chỗ dễ sai" quan trọng hơn mục định nghĩa** — rút từ phần **Bẫy**, xếp
   thành Đúng / Sai / Vì sao. Ưu tiên giới từ đi kèm, cặp từ dễ lẫn, viết liền hay
   tách, động từ bất quy tắc.
4. **Mỗi từ đúng một câu ví dụ** — ví dụ #1 bài gốc kèm câu dịch của chính bài đó.
   Bảng ôn dài bằng bài gốc thì không ai đọc lại.

Chỉ gom từ **trong tuần đó**, không kéo từ tuần khác, không thêm từ mới. Đây là bản
phái sinh nên **được phép ghi đè** — R5 không áp dụng.

#### Bảng ôn tháng / quý / nửa năm / năm — SINH MÁY, không có flow riêng (từ 2026-10-05)

`{recap}/YYYY-MM.html` · `YYYY-Qn.html` · `YYYY-Hn.html` · `YYYY.html` do
`tools/build-recap.sh` sinh, và `build-index.sh` gọi nó trước tiên — nên mọi flow
đã chạy `build-index.sh` (A, D, E) là các bảng này tự cập nhật, **agent không soạn
gì**. Không có `.md` đi kèm, không có mục "chỗ dễ sai" (cái đó là việc của bảng tuần).

- Từ xếp vào kỳ theo **ngày học** trong `{vocabIndex}`, không theo tuần ISO: tuần vắt
  hai tháng thì mỗi tháng giữ đúng phần của mình.
- Mỗi từ: nghĩa = **khối `.vi-quick` bài gốc** qua `tools/nghia.sh` (cùng nguồn R9),
  IPA + 3 cụm đi kèm + câu ví dụ #1 lấy từ `.md` bài gốc. Cột nghĩa có `hide-me`.
- ⛔ **Không sửa tay** — lần build sau ghi đè. Nghĩa sai thì sửa ở bài gốc rồi build lại.
- Kỳ chưa hết vẫn sinh, ghi "đang diễn ra".

### Flow E — User tự dịch lại (`/dich`)

```text
Phase 0  keove; tìm bài mới nhất (thường là bài ngày mai đã soạn sẵn). Có "<từ> => <nghĩa>" trong lệnh -> nhảy Phase 3
Phase 1  Hỏi TỪ (AskUserQuestion): tối đa 3 từ bài mới nhất + "Xong"; gõ từ bất kỳ vào Other
         -> sh tools/nghia.sh "<từ>": NGHIA + PHU hiện tại (LOI = chưa học -> hỏi lại)
Phase 2  Hỏi NGHĨA của đúng từ đó: "Giữ bản hiện tại" / "Bỏ qua" / tự gõ bản mới
Phase 3  Áp nghĩa mới: nguồn (.vi-quick bài gốc + cột Nghĩa gọn VOCAB_INDEX -> mọi
         khối ôn nhanh về sau tự đúng), BÀI HÔM NAY, bản chép lại (grep -rnF), viết
         lại câu Việt của bài gốc
Phase 4  {memory}/cach-dich-cua-user.md: +1 dòng nhật ký (cả "Giữ"), sửa "Quy luật rút ra"
Phase 5  sh tools/build-index.sh -> daylen "dich: <từ> -> <nghĩa>"  (R6) -> quay lại Phase 1
```

⭐ **User nhắn sửa nghĩa ngay trong chat cũng là Flow E** (chốt 2026-09-29) — vd
"observability thành khả năng quan sát", không cần gõ `/dich`. Làm luôn từ Phase 3 cho
từ đó: tìm ngày đã học trong `{vocabIndex}`, rồi **sửa cả bài của ngày đó** (`.md` +
`.html`: nghĩa gọn, `**VI**`/`GHI CHÚ`, `.def-vi`, câu dịch ví dụ, bản dịch mẩu đọc, đề
bài tập, ghi chú buổi học), cột `Nghĩa gọn`, khối ôn nhanh bài sau + recap, rồi ghi sổ.
Sửa mỗi dòng nghĩa gọn là **chưa xong**. Xong thì `daylen` **ngay, không hỏi**.

⭐ `/dich` làm **từng từ một** (chốt 2026-10-09, thay luật cũ "hỏi lại tất cả 5 từ"):
hỏi từ → hỏi nghĩa → áp + push → hỏi từ tiếp, tới khi user chọn "Xong". Nghĩa mới
phải hiện ở **bài hôm nay** và **mọi bài về sau** (ôn nhanh, câu ví dụ mượn từ cũ).
Chi tiết: `.claude/commands/dich.md`.

Chép **đúng chữ user gõ**, không làm mượt. Không gợi ý sẵn bản dịch trong form —
thứ cần học là lời của user. Không đụng REVIEW_QUEUE / PROGRESS: dịch lại không phải
một buổi học.

### Flow C — Tra từ bắt gặp ngoài đời (ad-hoc)

User dán 1 câu/đoạn gặp khi đọc doc, xem phim, đọc email khách. Agent giải thích,
rồi hỏi user có muốn đưa vào vốn từ không. Nếu có → thêm vào `{vocabIndex}` với
`source: ad-hoc` và đẩy vào `{reviewQueue}`. Từ ad-hoc **cũng tính là đã học** →
kỳ sau không được ra lại làm từ mới. Có ghi file → commit + push (R6).

---

## Chống lặp ở tầng cao hơn từ vựng

Ngoài R1 (không trùng từ), tránh lặp **kiểu bài**:

- Mẩu đọc mỗi ngày đổi bối cảnh: code review → email khách → standup → tài liệu
  kiến trúc → đoạn truyện → hội thoại quán cà phê…
- Không dùng lại nguyên mẫu câu ví dụ của bài trước (đổi chủ ngữ/tình huống).
- Dạng bài tập xoay vòng: cloze → matching → sửa lỗi sai → dịch Việt-Anh → viết lại câu.

---

## Ngôn ngữ & giọng điệu

- Giải thích **song ngữ**: định nghĩa tiếng Anh trước (immersion), nghĩa Việt +
  ghi chú nuance ngay sau (chính xác).
- Không viết dài dòng. Người học là dev bận — mỗi buổi đọc trong ~10 phút.
- Không khen sáo. Sai thì nói thẳng chỗ sai và vì sao.
- Được dùng ví dụ có code/thuật ngữ kỹ thuật — đó là lợi thế của learner này.
- **Câu tiếng Việt phải nghe như người Việt nói** — luật đầy đủ ở [R7](#r7--nghĩa-việt-phải-nghe-như-người-việt-nói).

---

## Memory — khi nào ghi

Ghi 1 entry `{memory}` khi:

- Cùng một lỗi lặp lại ≥ 2 lần (vd: quên `-s` ngôi thứ ba, nhầm `affect/effect`).
- User nói rõ sở thích cách học ("đừng cho từ quá học thuật", "thêm ví dụ code").
- Phát hiện quy luật về learner (nhớ tốt từ có gốc Latin, kém từ phrasal verb…).

Không ghi memory những thứ đã nằm sẵn trong lesson/quiz — memory là **rule**, không
phải nội dung.
