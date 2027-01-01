# REVIEW_QUEUE — Lịch ôn (spaced repetition)

> Bậc → khoảng cách ôn: **1** = +1 ngày · **2** = +3 · **3** = +7 · **4** = +16 · **5** = +35
> Đúng khi ôn → lên bậc kế, tính lại `next_review`. Sai → tụt về bậc 1, `next_review` = mai, `sai` +1.
> Từ đạt bậc 5 và đúng → coi như đã thuộc, chuyển xuống mục **Đã thuộc** ở cuối file.

**⚠️ Tới hạn / quá hạn tính tới 2027-01-04: 425 từ** — toàn bộ vốn từ trừ lô của bài 04/01:

- hạn 2026-08-14 — deprecate · workaround · clarify · follow up · come across
- hạn 2026-08-15 — edge case · bottleneck · escalate · deliverable · run out of
- hạn 2026-08-16 — rollback · flaky · reach out · scope creep · get the hang of
- hạn 2026-08-18 — throttle · regression · heads-up · ballpark · keep an eye on
- hạn 2026-08-19 — boilerplate · stale · walk through · sign off · end up
- hạn 2026-08-20 — race condition · idempotent · push back · caveat · awkward
- hạn 2026-08-21 — technical debt · backward compatible · loop in · bandwidth · catch up
- hạn 2026-08-22 — feature flag · breaking change · stakeholder · align · out of the blue
- hạn 2026-08-23 — fallback · brittle · bring up · turnaround · sort out
- hạn 2026-08-25 — cutover · backfill · prioritize · trade-off · put off
- hạn 2026-08-26 — stateless · verbose · on track · tentative · fed up
- hạn 2026-08-27 — spin up · truncate · touch base · accommodate · drop by
- hạn 2026-08-28 — deadlock · throughput · milestone · buy-in · chip in
- hạn 2026-08-29 — backpressure · cold start · pain point · takeaway · hassle
- hạn 2026-08-30 — granular · sanity check · circle back · feasible · drag on
- hạn 2026-09-01 — immutable · overhead · wrap up · leeway · sleep in
- hạn 2026-09-02 — failover · graceful degradation · nail down · outstanding · spare
- hạn 2026-09-03 — culprit · spike · defer · ramp up · worn out
- hạn 2026-09-04 — backport · smoke test · iron out · action item · grab a bite
- hạn 2026-09-05 — canary release · downstream · recap · bear with · under the weather
- hạn 2026-09-06 — latency · stub · onboarding · pencil in · run errands
- hạn 2026-09-08 — propagate · resilient · weigh in · discrepancy · doze off
- hạn 2026-09-09 — provision · bump · run by · short notice · put up with
- hạn 2026-09-10 — dry run · snapshot · narrow down · lead time · hit it off
- hạn 2026-09-11 — drift · purge · hand over · chase up · stay up
- hạn 2026-09-12 — backoff · blast radius · sticking point · pitch · swamped
- hạn 2026-09-16 — heartbeat · dangling · quote · off the table · night owl
- hạn 2026-09-17 — ingest · quarantine · hash out · manage expectations · rain check
- hạn 2026-09-18 — single point of failure · load shedding · loose ends · on the same page · commute
- hạn 2026-09-19 — postmortem · runbook · due diligence · buffer · rush hour
- hạn 2026-09-22 — drain · fan-out · carve out · ground rules · settle in
- hạn 2026-09-23 — shard · contention · contingency · scale back · show up
- hạn 2026-09-24 — saturation · skew · on the fence · waive · binge-watch
- hạn 2026-09-25 — eviction · cardinality · concession · draw the line · splurge
- hạn 2026-09-26 — flush · idle · call out · de-risk · chill out
- hạn 2026-09-27 — hydrate · coalesce · walk back · nudge · head out
- hạn 2026-09-29 — circuit breaker · preflight · firm up · roadmap · cut it close
- hạn 2026-09-30 — observability · checksum · take ownership · invoice · leftovers
- hạn 2026-10-01 — bus factor · footprint · churn · red tape · stuffed
- hạn 2026-10-02 — sidecar · thundering herd · take it offline · par for the course · craving
- hạn 2026-10-03 — instrument · scaffold · in the weeds · split the difference · small talk
- hạn 2026-10-04 — noisy neighbor · quorum · low-hanging fruit · bottom line · pick up the tab
- hạn 2026-10-06 — reflow · shim · upfront · retainer · tag along
- hạn 2026-10-07 — happy path · orphan · fine print · rapport · unplug
- hạn 2026-10-08 — polyfill · tombstone · cadence · blocker · chores
- hạn 2026-10-09 — wire up · outbox · put a pin in it · give or take · sweet tooth
- hạn 2026-10-10 — bulkhead · audit trail · rubber-stamp · play it by ear · recharge
- hạn 2026-10-13 — upsert · reconcile · backlog · addendum · stock up
- hạn 2026-10-14 — thrash · clobber · stipulate · expedite · power nap
- hạn 2026-10-17 — tree shaking · kill switch · deep dive · set in stone · cabin fever
- hạn 2026-10-20 — strangler fig · dark launch · gold-plating · on the hook · potluck
- hạn 2026-10-21 — leader election · eventual consistency · acceptance criteria · move the goalposts · pet peeve
- hạn 2026-10-22 — starvation · multi-tenancy · upsell · bake in · peckish
- hạn 2026-10-23 — redact · seed · pilot · good faith · couch potato
- hạn 2026-10-24 — gossip protocol · yak shaving · statement of work · sunset · take a breather
- hạn 2026-10-25 — escape hatch · chatty · nitpick · in a nutshell · blow off steam
- hạn 2026-10-27 — telemetry · saga · mitigate · prerequisite · stroll
- hạn 2026-10-28 — soak test · error budget · stopgap · no-brainer · window shopping
- hạn 2026-10-29 — hotspot · dogfooding · white-label · retrospective · homebody
- hạn 2026-10-30 — read replica · chaos engineering · turnkey · headcount · creature of habit
- hạn 2026-10-31 — transitive dependency · watchdog · minutes · prorate · comfort food
- hạn 2026-11-03 — toil · fleet · sound out · onus · declutter
- hạn 2026-11-04 — split-brain · golden path · overrun · redline · housewarming
- hạn 2026-11-05 — flame graph · guardrail · procurement · renewal · homesick
- hạn 2026-11-13 — downtime · watermark · drill down · in arrears · mingle
- hạn 2026-11-18 — transpile · garbage collection · reiterate · non-negotiable · grumpy
- hạn 2026-11-19 — write-ahead log · connection pool · payment terms · across the board · cozy
- hạn 2026-11-24 — materialized view · atomic · triage · vendor · cram
- hạn 2026-11-26 — hysteresis · jank · agenda · nice-to-have · muggy
- hạn 2026-12-01 — bisect · straggler · reimburse · vet · hit the sack
- hạn 2026-12-02 — coupling · compaction · counteroffer · impasse · spoiler
- hạn 2026-12-03 — optimistic update · data lineage · liability · escrow · brunch
- hạn 2026-12-04 — quiesce · fixture · confidentiality · pick up the slack · jet lag
- hạn 2026-12-05 — bloat · spill · point of contact · sunk cost · layover
- hạn 2026-12-16 — rotate · prune · chime in · earmark · haggle
- hạn 2026-12-22 — flapping · zombie process · indemnity · tee up · hunker down
- hạn 2026-12-23 — above the fold · repaint · recourse · over-promise · meal prep
- hạn 2026-12-24 — snowflake server · brownfield · flesh out · at arm's length · whip up
- hạn 2026-12-25 — least privilege · attack surface · one-off · set a precedent · feast
- hạn 2026-12-26 — bin packing · oversubscribe · runway · war room · white elephant
- hạn 2026-12-29 — write amplification · bit rot · rate card · force majeure · regift
- hạn 2026-12-30 — vacuum · canonical · letter of intent · best practice · veg out
- hạn 2026-12-31 — nonce · code coverage · lessons learned · amicable · thrifty
- hạn 2027-01-01 — epoch · leap second · attrition · write-off · ring in
- hạn 2027-01-02 — monotonic clock · time to live · fiscal year · true up · get back into the swing of things
- hạn 2027-01-05 — parity · headless · accrue · touchpoint · momentum

_Ghi chú 2026-12-21 (xoá bài): xoá hẳn bài 18/12 theo yêu cầu người học — gỡ 5 dòng của lô đó (canonical · serialize · incentive · arbitration · drizzle) khỏi bảng và khỏi danh sách tới hạn (còn 380 từ quá hạn tính tới 22/12). Bài 21/12 đổi phần A sang 5 từ buổi 15/12 và bốc lại phần B bằng `sh tools/boc.sh 2026-12-21`; bài 22/12 bốc lại phần B bằng `sh tools/boc.sh 2026-12-22`. Câu ví dụ #1 của `hunker down` (bài 21/12) đổi từ cũ mượn từ `drizzle` sang `comfort food`. Không từ nào lên bậc._

_Ghi chú 2026-12-22 (buổi #77; routine 7h sáng 21/12 soạn trước một ngày): phần A hỏi lại 5 từ của buổi 21/12 (flapping · zombie process · indemnity · tee up · hunker down), phần B **bốc lại** (ngày 21/12) bằng `sh tools/boc.sh 2026-12-22` sau khi xoá bài 18/12, trúng watchdog · cutover · stipulate · idle · backoff · regression · come across · de-risk · tentative · transitive dependency · workaround · prorate · comfort food · red tape · power nap · verbose · clobber · minutes · bus factor · take ownership — **không trùng một từ nào** với phần B của 21/12. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET (125 chỗ khớp)`. Khối ôn nhanh là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn lên bậc thì phải gõ `/on-tap`._

_Ghi chú 2026-12-23 (buổi #78; routine 7h sáng 22/12 soạn trước một ngày): phần A hỏi lại 5 từ của buổi 22/12 (above the fold · repaint · recourse · over-promise · meal prep), phần B bốc bằng `sh tools/boc.sh` (tự bốc cho ngày 23/12), trúng spin up · commute · expedite · thrash · prioritize · cabin fever · drift · culprit · fleet · thundering herd · takeaway · onus · rain check · declutter · nail down · shard · on the same page · stale · sound out · toil — **không trùng một từ nào** với phần B của 21/12 và 22/12. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET (125 chỗ khớp)`. Khối ôn nhanh là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn lên bậc thì phải gõ `/on-tap`._

_Ghi chú 2026-12-24 (buổi #79; routine 7h sáng 23/12 soạn trước một ngày): phần A hỏi lại 5 từ của buổi 23/12 (snowflake server · brownfield · flesh out · at arm's length · whip up), phần B bốc bằng `sh tools/boc.sh` (tự bốc cho ngày 24/12), trúng tree shaking · stakeholder · draw the line · stub · single point of failure · onboarding · deep dive · bandwidth · leftovers · stuffed · chill out · split-brain · trade-off · split the difference · manage expectations · kill switch · set in stone · craving · par for the course · off the table — **không trùng một từ nào** với phần B của 22/12 và 23/12. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET (125 chỗ khớp)`. Khối ôn nhanh là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn lên bậc thì phải gõ `/on-tap`._

_Ghi chú 2026-12-25 (buổi #80; routine 7h sáng 24/12 soạn trước một ngày): phần A hỏi lại 5 từ của buổi 24/12 (least privilege · attack surface · one-off · set a precedent · feast), phần B bốc bằng `sh tools/boc.sh` (tự bốc cho ngày 25/12), trúng take it offline · circle back · sidecar · redline · preflight · throughput · dark launch · golden path · under the weather · overrun · deliverable · potluck · churn · truncate · housewarming · on the hook · small talk · catch up · strangler fig · in the weeds — **không trùng một từ nào** với phần B của 23/12 và 24/12. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET (125 chỗ khớp)`. Khối ôn nhanh là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn lên bậc thì phải gõ `/on-tap`._

_Ghi chú 2026-12-18 (xoá bài): xoá hẳn bài 16/12 và 17/12 theo yêu cầu người học — gỡ 10 dòng của 2 lô đó khỏi bảng và khỏi danh sách tới hạn (còn 380 từ quá hạn). Bài 18/12 đổi phần A sang 5 từ buổi 15/12 và bốc lại phần B bằng `sh tools/boc.sh 2026-12-18`; bài 21/12 bốc lại phần B bằng `sh tools/boc.sh 2026-12-21`. Không từ nào lên bậc._

_Ghi chú 2026-12-15 (xoá bài): xoá hẳn bài 08/12 → 11/12 và 14/12 theo yêu cầu người học — gỡ 25 dòng của 5 lô đó khỏi bảng và khỏi danh sách tới hạn (còn 375 từ quá hạn). Bài 15/12 đổi phần A sang 5 từ buổi 04/12 và bốc lại phần B bằng `sh tools/boc.sh 2026-12-15`; bài 16/12 bốc lại phần B bằng `sh tools/boc.sh 2026-12-16`. Không từ nào lên bậc._

_Ghi chú 2026-12-21 (buổi #76; routine 7h sáng 18/12 soạn trước một ngày — Thứ Sáu soạn bài Thứ Hai, T7 + CN chỉ ôn): phần A hỏi lại 5 từ của buổi 15/12 (rotate · prune · chime in · earmark · haggle — sửa ngày 21/12 sau khi xoá bài 18/12), phần B **bốc lại** (ngày 21/12) bằng `sh tools/boc.sh 2026-12-21` sau khi xoá bài 18/12, trúng addendum · loop in · fan-out · read replica · hand over · iron out · coalesce · fed up · propagate · milestone · sleep in · outstanding · turnkey · call out · creature of habit · put off · on track · deprecate · postmortem · wrap up. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET (125 chỗ khớp)`. Khối ôn nhanh là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn lên bậc thì phải gõ `/on-tap`._

_Ghi chú 2026-12-03 (buổi #73; routine 7h sáng 02/12 soạn trước một ngày): phần A hỏi lại 5 từ của buổi 02/12 (optimistic update · data lineage · liability · escrow · brunch), phần B bốc bằng `sh tools/boc.sh` trúng outbox · chores · pitch · downstream · lead time · rubber-stamp · action item · accommodate · firm up · play it by ear · breaking change · feature flag · saturation · window shopping · technical debt · skew · chip in · bulkhead · audit trail · settle in — **không trùng một từ nào** với phần B của 01/12 và 02/12. Nghĩa của cả 25 câu chép nguyên văn từ bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET`. Không từ nào lên bậc._

_Ghi chú 2026-12-01 (buổi #71; bốc lại phần B ngày 30/11 sau khi xoá bài 26/11, 27/11, 28/11): phần A hỏi lại 5 từ của buổi 30/11 (bisect · straggler · reimburse · vet · hit the sack — đáp án `vet` chép lại câu ví dụ mới, mượn `quote` thay `shortlist`), phần B bốc lại bằng `sh tools/boc.sh 2026-12-01` trúng contingency · escape hatch · put up with · leeway · scope creep · boilerplate · polyfill · pencil in · contention · turnaround · drain · blow off steam · follow up · stay up · chatty · cadence · tombstone · ground rules · recap · on the fence — **không trùng một từ nào** với phần B mới của 30/11. `soat-nghia.sh` in `KHOP-HET`. Không từ nào lên bậc._

_Ghi chú 2026-11-30 (buổi #70; làm lại khối ôn nhanh ngày 30/11 sau khi xoá bài 26/11, 27/11, 28/11): phần A hỏi lại 5 từ của buổi 25/11 (hysteresis · jank · agenda · nice-to-have · muggy), phần B bốc lại bằng `sh tools/boc.sh 2026-11-30` trúng due diligence · run by · latency · take a breather · heads-up · spare · rapport · statement of work · unplug · flaky · blast radius · ballpark · bump · fallback · brittle · pain point · nitpick · sign off · blocker · in a nutshell. Câu ví dụ `reimburse` mượn `leeway` thay `point of contact`, câu ví dụ `vet` mượn `quote` thay `shortlist`. `soat-nghia.sh` in `KHOP-HET`. Không từ nào lên bậc._

_Ghi chú 2026-11-25 (buổi #69; làm lại khối ôn nhanh ngày 25/11 sau khi xoá bài 24/11): phần A hỏi lại 5 từ của buổi 23/11 (materialized view · atomic · triage · vendor · cram), phần B bốc lại bằng `sh tools/boc.sh 2026-11-25` trúng shim · load shedding · hassle · upfront · failover · redact · good faith · idempotent · snapshot · happy path · sunset · loose ends · orphan · worn out · fine print · edge case · yak shaving · grab a bite · backfill · gossip protocol. Câu hỏi chép nguyên `.vi-quick` bài gốc qua `tools/nghia.sh`, `soat-nghia.sh` in `KHOP-HET`. Không từ nào lên bậc._

_Ghi chú 2026-11-24 (buổi #69; bốc lại phần B ngày 23/11 sau khi xoá bài 19/11, 20/11, 21/11): phần A hỏi lại 5 từ của buổi 23/11 (materialized view · atomic · triage · vendor · cram), phần B bốc lại bằng `sh tools/boc.sh 2026-11-24` trúng hassle · redact · load shedding · good faith · snapshot · failover · idempotent · happy path · upfront · shim · grab a bite · heads-up · orphan · ballpark · worn out · take a breather · due diligence · rapport · spare · run by — "gặp lần cuối" là 23/10 và 24/10, và **không trùng một từ nào** với phần ôn mới của buổi 23/11. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), `soat-nghia.sh` in `KHOP-HET`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **340/345 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-11-23 (buổi #68; làm lại khối ôn nhanh ngày 23/11 sau khi xoá bài 19/11, 20/11, 21/11): phần A hỏi lại 5 từ của buổi 18/11 (write-ahead log · connection pool · payment terms · across the board · cozy), phần B bốc lại bằng `sh tools/boc.sh 2026-11-23` trúng smoke test · upsell · narrow down · quorum · walk through · bear with · buy-in · pilot · seed · couch potato · chase up · rollback · deadlock · clarify · retainer · short notice · hit it off · bring up · cold start · drop by — "gặp lần cuối" là 22/10 và 23/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), `soat-nghia.sh` in `KHOP-HET`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**._

_Ghi chú 2026-11-18 (buổi #67; bốc lại phần B ngày 17/11 sau khi xoá bài 13/11, 14/11, 16/11): phần A hỏi lại 5 từ của buổi 17/11 (transpile · garbage collection · reiterate · non-negotiable · grumpy), phần B bốc lại bằng `sh tools/boc.sh 2026-11-18` trúng tag along · multi-tenancy · reflow · canary release · awkward · flush · night owl · bake in · drag on · hash out · pick up the tab · reach out · low-hanging fruit · starvation · peckish · keep an eye on · dangling · race condition · invoice · caveat — **không trùng một từ nào** với phần ôn mới của buổi 17/11. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), `soat-nghia.sh` in `KHOP-HET`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **330/335 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-11-17 (buổi #66; làm lại khối ôn nhanh ngày 17/11 sau khi xoá bài 13/11, 14/11, 16/11): phần A hỏi lại 5 từ của buổi 12/11 (downtime · watermark · drill down · in arrears · mingle), phần B bốc lại bằng `sh tools/boc.sh 2026-11-17` trúng eventual consistency · noisy neighbor · swamped · eviction · move the goalposts · doze off · pet peeve · provision · run errands · backward compatible · graceful degradation · rush hour · weigh in · leader election · out of the blue · acceptance criteria · scaffold · touch base · buffer · throttle — "gặp lần cuối" đều là 21/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), `soat-nghia.sh` in `KHOP-HET`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**._

_Ghi chú 2026-10-27 (buổi #58): phần A hỏi lại 5 từ của buổi 26/10 (telemetry · saga · mitigate · prerequisite · stroll), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng chores · heartbeat · bottleneck · binge-watch · dry run · sticking point · runbook · ingest · put a pin in it · concession · downstream · waive · immutable · pitch · splurge · outbox · ramp up · quarantine · lead time · quote — "gặp lần cuối" là 08/10 và 09/10, chạm từ lô cũ nhất (14/08) tới lô 08/10, và **không trùng một từ nào** với phần ôn của buổi 26/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **285/290 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-26 (buổi #57): phần A hỏi lại 5 từ của buổi 24/10 (escape hatch · chatty · nitpick · in a nutshell · blow off steam), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng cadence · recap · contingency · pain point · sign off · ground rules · tombstone · put up with · scope creep · drain · leeway · on the fence · blocker · turnaround · follow up · stay up · polyfill · boilerplate · pencil in · contention — cả 20 từ đều có "gặp lần cuối" là 08/10, chạm từ lô cũ nhất (13/08) tới lô 07/10, và **không trùng một từ nào** với phần ôn của buổi 24/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **280/285 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-24 (buổi #56): phần A hỏi lại 5 từ của buổi 23/10 (gossip protocol · yak shaving · statement of work · sunset · take a breather), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng latency · run by · unplug · fine print · flaky · rapport · backfill · bump · heads-up · loose ends · due diligence · blast radius · edge case · worn out · grab a bite · fallback · brittle · spare · orphan · ballpark — cả 20 từ đều có "gặp lần cuối" là 07/10, chạm từ lô cũ nhất (14/08) tới lô 06/10, và **không trùng một từ nào** với phần ôn của buổi 23/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **275/280 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-22 (buổi #54): phần A hỏi lại 5 từ của buổi 21/10 (starvation · multi-tenancy · upsell · bake in · peckish), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng quorum · hash out · invoice · low-hanging fruit · night owl · dangling · pick up the tab · reach out · flush · drag on · reflow · canary release · awkward · caveat · narrow down · walk through · race condition · tag along · smoke test · keep an eye on — chạm từ lô cũ nhất (17/08) tới lô 05/10, và **không trùng một từ nào** với phần ôn của buổi 21/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **265/270 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-23 (buổi #55): phần A hỏi lại 5 từ của buổi 22/10 (redact · seed · pilot · good faith · couch potato), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng hassle · snapshot · rollback · bring up · buy-in · short notice · shim · failover · retainer · drop by · hit it off · upfront · idempotent · deadlock · chase up · cold start · happy path · clarify · bear with · load shedding — chạm từ lô cũ nhất (13/08) tới lô 06/10, và **không trùng một từ nào** với phần ôn của buổi 22/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **270/275 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-21 (buổi #53): phần A hỏi lại 5 từ của buổi 20/10 (leader election · eventual consistency · acceptance criteria · move the goalposts · pet peeve), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng scaffold · buffer · graceful degradation · doze off · run errands · escalate · backward compatible · noisy neighbor · eviction · rush hour · throttle · catch up · provision · touch base · footprint · weigh in · swamped · bottom line · instrument · out of the blue — chạm từ lô cũ nhất (18/08) tới lô 03/10, và **không trùng một từ nào** với phần ôn của buổi 20/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **260/265 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-13 (buổi #49): phần A hỏi lại 5 từ của buổi 12/10 (upsert · reconcile · backlog · addendum · stock up), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng iron out · carve out · hand over · milestone · propagate · wrap up · on track · hydrate · head out · loop in · put off · fed up · sleep in · walk back · outstanding · coalesce · postmortem · fan-out · deprecate · call out — chạm từ lô cũ nhất (14/08) tới lô 27/09, và **không trùng một từ nào** với phần ôn của buổi 12/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **240/245 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-12 (buổi #48): phần A hỏi lại 5 từ của buổi 09/10 (bulkhead · audit trail · rubber-stamp · play it by ear · recharge), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng get the hang of · spike · show up · settle in · firm up · sort out · feasible · action item · granular · resilient · circuit breaker · technical debt · sanity check · backpressure · chip in · roadmap · align · observability · run out of · checksum — chạm từ lô cũ nhất (14/08) tới lô 29/09, và **không trùng một từ nào** với phần ôn của buổi 09/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **235/240 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-12 (xoá bài 10/10): người học bỏ bài Thứ Bảy 10/10 — gỡ 5 từ eventual consistency · read replica · back-and-forth · sunset · pet peeve khỏi vốn từ và lịch ôn; bài 12/10 lùi thành buổi #48, phần A đổi sang 5 từ của 09/10._

_Ghi chú 2026-10-06 (buổi #44): phần A hỏi lại 5 từ của buổi 05/10 (reflow · shim · upfront · retainer · tag along), phần B bốc bằng `sh tools/boc.sh` (lâu chưa gặp nhất ra trước — luật R9 bản 2026-10-05) trúng rollback · race condition · caveat · deadlock · canary release · walk through · keep an eye on · smoke test · hassle · bring up · hit it off · awkward · snapshot · chase up · narrow down · drop by · short notice · idempotent · failover · buy-in — chạm từ lô cũ nhất (15/08) tới lô 11/09, và **không trùng một từ nào** với phần ôn của buổi 05/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **215/220 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-05 (buổi #43): phần A hỏi lại 5 từ của buổi 03/10 (noisy neighbor · quorum · low-hanging fruit · bottom line · pick up the tab), phần B bốc ngẫu nhiên bằng lệnh trúng throttle · weigh in · swamped · flush · footprint · out of the blue · provision · drag on · touch base · rush hour · escalate · night owl · reach out · backward compatible · instrument · eviction · catch up · invoice · dangling · hash out — chạm từ lô cũ nhất (15/08) tới lô 02/10. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **210/215 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-03 (buổi #42): phần A hỏi lại 5 từ của buổi 02/10 (instrument · scaffold · in the weeds · split the difference · small talk), phần B bốc ngẫu nhiên bằng lệnh trúng deliverable · graceful degradation · doze off · touch base · push back · run errands · defer · under the weather · cut it close · preflight · scale back · end up · backport · escalate · overhead · chill out · buffer · hash out · nudge · trade-off — chạm từ lô cũ nhất (14/08) tới lô 28/09. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **205/210 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-02 (buổi #41): phần A hỏi lại 5 từ của buổi 01/10 (sidecar · thundering herd · take it offline · par for the course · craving), phần B bốc ngẫu nhiên bằng lệnh trúng night owl · touch base · off the table · overhead · shard · throttle · throughput · stateless · leftovers · circle back · single point of failure · nail down · truncate · doze off · bandwidth · run errands · invoice · discrepancy · takeaway · drift — chạm từ lô cũ nhất (17/08) tới lô 29/09. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **200/205 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-10-01 (buổi #40): phần A hỏi lại 5 từ của buổi 30/09 (bus factor · footprint · churn · red tape · stuffed), phần B bốc ngẫu nhiên bằng lệnh trúng provision · regression · spin up · under the weather · stub · come across · prioritize · flush · invoice · stale · stakeholder · manage expectations · cutover · on the same page · culprit · onboarding · de-risk · weigh in · escalate · workaround — chạm từ lô cũ nhất (13/08) tới lô 29/09. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **195/200 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-29 (buổi #38): phần A hỏi lại 5 từ của buổi 28/09 (circuit breaker · preflight · firm up · roadmap · cut it close), phần B bốc ngẫu nhiên bằng lệnh trúng feasible · chip in · backpressure · stale · circle back · draw the line · show up · granular · technical debt · settle in · manage expectations · provision · resilient · out of the blue · action item · drift · sort out · run out of · sanity check · deliverable — chạm từ lô cũ nhất (14/08) tới lô 24/09. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **185/190 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-28 (buổi #37): phần A hỏi lại 5 từ của buổi 26/09 (hydrate · coalesce · walk back · nudge · head out), phần B bốc ngẫu nhiên bằng lệnh trúng put off · call out · run out of · manage expectations · sleep in · postmortem · deprecate · culprit · fan-out · night owl · dangling · outstanding · fed up · touch base · escalate · circle back · get the hang of · deliverable · spike · loop in — chạm từ lô cũ nhất (13/08) tới lô 26/09. Câu hỏi chép nguyên khối nghĩa `.vi-quick` của bài gốc bằng `tools/nghia.sh` (R9 mục 6), không từ nào báo `LOI`. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **180/185 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-26 (buổi #36): phần A hỏi lại 5 từ của buổi 25/09 (flush · idle · call out · de-risk · chill out), phần B bốc ngẫu nhiên bằng lệnh trúng quarantine · backport · runbook · carve out · pitch · backward compatible · throughput · defer · lead time · milestone · regression · iron out · backoff · wrap up · sanity check · propagate · ramp up · on track · saturation · hand over — chạm cả lô cũ nhất (17/08) lẫn lô 23/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **175/180 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-25 (buổi #35): phần A hỏi lại 5 từ của buổi 24/09 (eviction · cardinality · concession · draw the line · splurge), phần B bốc ngẫu nhiên bằng lệnh trúng outstanding · provision · sleep in · dangling · drag on · sanity check · run out of · ingest · propagate · onboarding · downstream · under the weather · circle back · accommodate · hash out · feature flag · sticking point · sort out · catch up · discrepancy — chạm cả lô cũ nhất (13/08) lẫn lô 23/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **170/175 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-24 (buổi #34): phần A hỏi lại 5 từ của buổi 23/09 (saturation · skew · on the fence · waive · binge-watch), phần B bốc ngẫu nhiên bằng lệnh trúng quote · fed up · resilient · put off · purge · breaking change · manage expectations · culprit · stateless · graceful degradation · off the table · downstream · dangling · immutable · contention · buffer · on track · backpressure · turnaround · hash out — chạm cả lô cũ nhất (13/08) lẫn lô 22/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **165/170 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-23 (buổi #33): phần A hỏi lại 5 từ của buổi 22/09 (shard · contention · contingency · scale back · show up), phần B bốc ngẫu nhiên bằng lệnh trúng spike · drag on · pain point · run errands · escalate · verbose · deliverable · drain · pencil in · hand over · backport · boilerplate · sign off · leeway · stay up · follow up · rush hour · commute · recap · hash out — chạm cả lô cũ nhất (13/08) lẫn lô 21/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **160/165 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-22 (buổi #32): phần A hỏi lại 5 từ của buổi 21/09 (drain · fan-out · carve out · ground rules · settle in), phần B bốc ngẫu nhiên bằng lệnh trúng bottleneck · scope creep · immutable · align · stateless · verbose · backport · sticking point · bandwidth · put up with · rain check · feasible · technical debt · iron out · purge · feature flag · dry run · deliverable · heartbeat · bump — chạm cả lô cũ nhất (14/08) lẫn lô 16/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **155/160 từ**, toàn bộ ở bậc 1. `contention` được dạy lại trong buổi này — nó nằm trong 5 từ của bài 19/09 đã xoá hẳn hôm 21/09, đã trả khỏi `VOCAB_INDEX.md` nên hard gate R1 sạch (cùng tiền lệ với `off the table`)._

_Ghi chú 2026-09-21 (buổi #31): phần A hỏi lại 5 từ của buổi 18/09 (postmortem · runbook · due diligence · buffer · rush hour), phần B bốc ngẫu nhiên bằng lệnh trúng purge · drag on · outstanding · stakeholder · discrepancy · stub · brittle · cold start · heartbeat · spare · rain check · get the hang of · worn out · stay up · align · fed up · edge case · bandwidth · pitch · hand over — chạm cả lô cũ nhất (14/08) lẫn lô 18/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **150/155 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-21 (xoá bài 19/09): người học báo thứ Bảy 19/09 không học — gỡ 5 từ contention · telemetry · reservations · red tape · tag along khỏi vốn từ và lịch ôn; bài 21/09 lùi thành buổi #31, phần A đổi sang 5 từ của 18/09, `runbook` ở phần B bốc lại thành `fed up`._

_Ghi chú 2026-09-18 (buổi #30): phần A hỏi lại 5 từ của buổi 17/09 (single point of failure · load shedding · loose ends · on the same page · commute), phần B bốc ngẫu nhiên bằng lệnh trúng throttle · truncate · verbose · heads-up · deprecate · nail down · lead time · catch up · spin up · manage expectations · sign off · outstanding · run errands · action item · stateless · spare · backport · immutable · pencil in · under the weather — chạm cả lô cũ nhất (13/08) lẫn lô 16/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **145/150 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-17 (buổi #29): phần A hỏi lại 5 từ của buổi 16/09 (ingest · quarantine · hash out · manage expectations · rain check), phần B bốc ngẫu nhiên bằng lệnh trúng flaky · bottleneck · latency · chip in · graceful degradation · touch base · regression · backoff · bump · stateless · catch up · under the weather · fallback · milestone · worn out · throughput · ballpark · cold start · resilient · out of the blue — chạm cả lô cũ nhất (13/08) lẫn lô 11/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **140/145 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-17 (sửa cùng ngày): người học báo đã biết sẵn `stack trace`, `memory leak`, `kick off` → **không** vào lịch ôn, chuyển sang bảng **Đã biết sẵn** cuối `VOCAB_INDEX.md` (R1.b). Ba dòng lịch ôn thay bằng `single point of failure`, `load shedding`, `loose ends`._

_Ghi chú 2026-09-16 (buổi #28): phần A hỏi lại 5 từ của buổi 15/09 (heartbeat · dangling · quote · off the table · night owl), phần B bốc ngẫu nhiên bằng lệnh trúng backoff · feature flag · deprecate · provision · brittle · bottleneck · onboarding · cutover · takeaway · run by · pitch · stateless · bandwidth · pain point · bear with · catch up · run out of · spin up · sticking point · align — chạm cả lô cũ nhất (13/08) lẫn lô 11/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **135/140 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-15 (buổi #27): phần A hỏi lại 5 từ của buổi 11/09 (backoff · blast radius · sticking point · pitch · swamped) — buổi thật liền trước sau khi xoá hai bài 12/09 và 14/09; phần B bốc ngẫu nhiên bằng lệnh trúng leeway · wrap up · grab a bite · dry run · scope creep · edge case · chip in · truncate · feature flag · backfill · stay up · bear with · sleep in · outstanding · escalate · loop in · throughput · clarify · downstream · defer. **Hai bài đã xoá hẳn** theo yêu cầu người học vì bận chưa học: Thứ Bảy 12/09 (cascade · flush · firm up · off the table · call it a day) và Thứ Hai 14/09 (shard · observability · blocker · bottom line · take it easy) — 10 từ đó trả lại, sau này được phép dạy lại (`off the table` đã được dạy lại ngay buổi 15/09). Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **130/135 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-11 (buổi #26): phần A hỏi lại 5 từ của buổi 10/09 (drift · purge · hand over · chase up · stay up), phần B bốc ngẫu nhiên bằng lệnh trúng onboarding · idempotent · buy-in · lead time · prioritize · immutable · failover · bandwidth · follow up · short notice · sign off · sort out · narrow down · align · action item · graceful degradation · spare · recap · backpressure · drop by — chạm cả lô cũ nhất (13/08) lẫn lô 09/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **125/130 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-09-10 (buổi #25): phần A hỏi lại 5 từ của buổi 09/09 (dry run · snapshot · narrow down · lead time · hit it off), phần B bốc ngẫu nhiên bằng lệnh trúng cold start · graceful degradation · verbose · technical debt · ballpark · pain point · feasible · awkward · bottleneck · push back · sort out · stub · prioritize · touch base · get the hang of · backward compatible · breaking change · wrap up · chip in · takeaway — chạm cả lô cũ nhất (13/08) lẫn lô 05/09. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc**. Nợ ôn tập nay là **120/125 từ**, toàn bộ ở bậc 1._

_Lý do đọng lại: `/on-tap` và `/kiem-tra` cần user trả lời mới chấm và lên/xuống bậc được — routine tự động chạy 7h sáng không làm thay được. Khối "Ôn nhanh đầu giờ" trên trang bài học **không** đổi bậc ở đây (hỏi-tự-trả-lời), nó chỉ giữ cho từ khỏi rơi khỏi tầm ngắm. Muốn thật sự xoá nợ thì phải gõ tay `/on-tap`, ưu tiên lô cũ nhất trước._

**⚙️ Đổi luật 2026-09-04 — khối "Ôn nhanh đầu giờ" của `/hoc`:** phần bốc ngẫu nhiên **10 → 20 từ** (tổng **25 từ**/buổi: 5 từ buổi liền trước + 20 bốc ngẫu). Vốn từ đã qua 90 từ nên bốc 10 thì mỗi từ chỉ quay lại sau ~9 buổi; bốc 20 rút xuống ~4-5 buổi. Đổi lại trang dài gấp đôi, nên kèm hai thay đổi giao diện: **cả cụm ôn nhanh gập lại được và mặc định ĐANG ẨN** (vào trang thấy 5 từ mới trước, bấm mới mở phần ôn), và **đáp án đi theo từng câu** — mỗi câu một thẻ có số riêng + nút `👁 đáp án` ở cuối dòng, thay cho khối đáp án gộp ở cuối trước đây. Vẫn là hỏi-tự-trả-lời nên **không đổi bậc** ở bảng này. Luật đầy đủ: R9 trong `AGENTS.md`. Áp dụng từ bài học kế tiếp (bài 2026-09-03 giữ nguyên 15 từ).

**⚙️ Đổi luật 2026-08-26 — khối "Ôn nhanh đầu giờ" của `/hoc`:** từ **8 từ / lô hạn cũ nhất** → **15 từ**, chia cố định: **5 từ của buổi liền trước** + **10 từ bốc ngẫu nhiên** trong toàn bộ `VOCAB_INDEX.md` (bốc bằng lệnh `awk+rand`, không bốc bằng mắt). Quét theo lô làm lô cũ bị hỏi lặp còn lô vừa học xong cả tuần không được đụng tới; bốc ngẫu nhiên thì mọi từ đều có cơ hội quay lại. Luật đầy đủ: R9 trong `AGENTS.md`. Harness cũng **bỏ hẳn phần ngữ pháp** kể từ ngày này.

**Tới hạn hôm nay (2026-09-01): 80 từ** — toàn bộ vốn từ cũ, lô cũ nhất là 2026-08-14 (deprecate · workaround · clarify · follow up · come across)

**Tới hạn ngày mai (2026-09-01): 5 từ** — immutable · overhead · wrap up · leeway · sleep in

_Ghi chú 2026-08-28 (buổi #14): khối "Ôn nhanh đầu giờ" theo đúng R9 — phần A là 5 từ của buổi 27/08 (deadlock · throughput · milestone · buy-in · chip in), phần B là 10 từ bốc ngẫu nhiên bằng lệnh `awk+rand` trong cả 60 từ cũ (verbose · come across · flaky · backfill · technical debt · prioritize · walk through · push back · heads-up · clarify) — chạm cả lô cũ nhất 13/08 lẫn lô 24/08. Vẫn là hỏi-tự-trả-lời trên trang nên **không từ nào lên bậc** — muốn đổi bậc phải gõ `/on-tap`. Nợ ôn tập nay là **65/70 từ**, toàn bộ ở bậc 1._

_Ghi chú 2026-08-27 (buổi #13): phần A là 5 từ của buổi 26/08 (spin up · truncate · touch base · accommodate · drop by), phần B bốc trúng clarify · technical debt · scope creep · sign off · bandwidth · escalate · throttle · put off · turnaround · stale. Nợ ôn tập khi đó: 60/65 từ._

_Ghi chú 2026-08-25: buổi #11 hỏi 8 từ ở khối "Ôn nhanh đầu giờ", **đi tiếp** lô cũ nhất còn nợ thay vì hỏi lại đúng 8 từ của buổi #10 (deliverable · run out of · rollback · flaky · reach out · scope creep · get the hang of · throttle). Lý do: routine tự động không chấm được nên không từ nào lên bậc — cứ hỏi lại y hệt một lô thì 42 từ còn lại không bao giờ được đụng tới. Sau buổi này khối ôn nhanh đã quét hết lô 14/08, 15/08, 16/08 và chạm lô 18/08._

_Ghi chú 2026-08-24: người học báo đã biết sẵn `hotfix`, `overwrite`, `cherry-pick` → ba từ đó **không** vào lịch ôn, chuyển sang bảng **Đã biết sẵn** cuối `VOCAB_INDEX.md` (luật R1.b chặn vĩnh viễn). Hai suất IT của buổi thay bằng `cutover` và `backfill`._

| Word | Bậc | next_review | Số lần đúng | Số lần sai | Học từ |
| ---- | --- | ----------- | ----------- | ---------- | ------ |
| deprecate | 1 | 2026-08-14 | 0 | 0 | 2026-08-13 |
| workaround | 1 | 2026-08-14 | 0 | 0 | 2026-08-13 |
| clarify | 1 | 2026-08-14 | 0 | 0 | 2026-08-13 |
| follow up | 1 | 2026-08-14 | 0 | 0 | 2026-08-13 |
| come across | 1 | 2026-08-14 | 0 | 0 | 2026-08-13 |
| edge case | 1 | 2026-08-15 | 0 | 0 | 2026-08-14 |
| bottleneck | 1 | 2026-08-15 | 0 | 0 | 2026-08-14 |
| escalate | 1 | 2026-08-15 | 0 | 0 | 2026-08-14 |
| deliverable | 1 | 2026-08-15 | 0 | 0 | 2026-08-14 |
| run out of | 1 | 2026-08-15 | 0 | 0 | 2026-08-14 |
| rollback | 1 | 2026-08-16 | 0 | 0 | 2026-08-15 |
| flaky | 1 | 2026-08-16 | 0 | 0 | 2026-08-15 |
| reach out | 1 | 2026-08-16 | 0 | 0 | 2026-08-15 |
| scope creep | 1 | 2026-08-16 | 0 | 0 | 2026-08-15 |
| get the hang of | 1 | 2026-08-16 | 0 | 0 | 2026-08-15 |
| throttle | 1 | 2026-08-18 | 0 | 0 | 2026-08-17 |
| regression | 1 | 2026-08-18 | 0 | 0 | 2026-08-17 |
| heads-up | 1 | 2026-08-18 | 0 | 0 | 2026-08-17 |
| ballpark | 1 | 2026-08-18 | 0 | 0 | 2026-08-17 |
| keep an eye on | 1 | 2026-08-18 | 0 | 0 | 2026-08-17 |
| boilerplate | 1 | 2026-08-19 | 0 | 0 | 2026-08-18 |
| stale | 1 | 2026-08-19 | 0 | 0 | 2026-08-18 |
| walk through | 1 | 2026-08-19 | 0 | 0 | 2026-08-18 |
| sign off | 1 | 2026-08-19 | 0 | 0 | 2026-08-18 |
| end up | 1 | 2026-08-19 | 0 | 0 | 2026-08-18 |
| race condition | 1 | 2026-08-20 | 0 | 0 | 2026-08-19 |
| idempotent | 1 | 2026-08-20 | 0 | 0 | 2026-08-19 |
| push back | 1 | 2026-08-20 | 0 | 0 | 2026-08-19 |
| caveat | 1 | 2026-08-20 | 0 | 0 | 2026-08-19 |
| awkward | 1 | 2026-08-20 | 0 | 0 | 2026-08-19 |
| technical debt | 1 | 2026-08-21 | 0 | 0 | 2026-08-20 |
| backward compatible | 1 | 2026-08-21 | 0 | 0 | 2026-08-20 |
| loop in | 1 | 2026-08-21 | 0 | 0 | 2026-08-20 |
| bandwidth | 1 | 2026-08-21 | 0 | 0 | 2026-08-20 |
| catch up | 1 | 2026-08-21 | 0 | 0 | 2026-08-20 |
| feature flag | 1 | 2026-08-22 | 0 | 0 | 2026-08-21 |
| breaking change | 1 | 2026-08-22 | 0 | 0 | 2026-08-21 |
| stakeholder | 1 | 2026-08-22 | 0 | 0 | 2026-08-21 |
| align | 1 | 2026-08-22 | 0 | 0 | 2026-08-21 |
| out of the blue | 1 | 2026-08-22 | 0 | 0 | 2026-08-21 |
| fallback | 1 | 2026-08-23 | 0 | 0 | 2026-08-22 |
| brittle | 1 | 2026-08-23 | 0 | 0 | 2026-08-22 |
| bring up | 1 | 2026-08-23 | 0 | 0 | 2026-08-22 |
| turnaround | 1 | 2026-08-23 | 0 | 0 | 2026-08-22 |
| sort out | 1 | 2026-08-23 | 0 | 0 | 2026-08-22 |
| cutover | 1 | 2026-08-25 | 0 | 0 | 2026-08-24 |
| backfill | 1 | 2026-08-25 | 0 | 0 | 2026-08-24 |
| prioritize | 1 | 2026-08-25 | 0 | 0 | 2026-08-24 |
| trade-off | 1 | 2026-08-25 | 0 | 0 | 2026-08-24 |
| put off | 1 | 2026-08-25 | 0 | 0 | 2026-08-24 |
| stateless | 1 | 2026-08-26 | 0 | 0 | 2026-08-25 |
| verbose | 1 | 2026-08-26 | 0 | 0 | 2026-08-25 |
| on track | 1 | 2026-08-26 | 0 | 0 | 2026-08-25 |
| tentative | 1 | 2026-08-26 | 0 | 0 | 2026-08-25 |
| fed up | 1 | 2026-08-26 | 0 | 0 | 2026-08-25 |
| spin up | 1 | 2026-08-27 | 0 | 0 | 2026-08-26 |
| truncate | 1 | 2026-08-27 | 0 | 0 | 2026-08-26 |
| touch base | 1 | 2026-08-27 | 0 | 0 | 2026-08-26 |
| accommodate | 1 | 2026-08-27 | 0 | 0 | 2026-08-26 |
| drop by | 1 | 2026-08-27 | 0 | 0 | 2026-08-26 |
| deadlock | 1 | 2026-08-28 | 0 | 0 | 2026-08-27 |
| throughput | 1 | 2026-08-28 | 0 | 0 | 2026-08-27 |
| milestone | 1 | 2026-08-28 | 0 | 0 | 2026-08-27 |
| buy-in | 1 | 2026-08-28 | 0 | 0 | 2026-08-27 |
| chip in | 1 | 2026-08-28 | 0 | 0 | 2026-08-27 |
| backpressure | 1 | 2026-08-29 | 0 | 0 | 2026-08-28 |
| cold start | 1 | 2026-08-29 | 0 | 0 | 2026-08-28 |
| pain point | 1 | 2026-08-29 | 0 | 0 | 2026-08-28 |
| takeaway | 1 | 2026-08-29 | 0 | 0 | 2026-08-28 |
| hassle | 1 | 2026-08-29 | 0 | 0 | 2026-08-28 |
| granular | 1 | 2026-08-30 | 0 | 0 | 2026-08-29 |
| sanity check | 1 | 2026-08-30 | 0 | 0 | 2026-08-29 |
| circle back | 1 | 2026-08-30 | 0 | 0 | 2026-08-29 |
| feasible | 1 | 2026-08-30 | 0 | 0 | 2026-08-29 |
| drag on | 1 | 2026-08-30 | 0 | 0 | 2026-08-29 |
| immutable | 1 | 2026-09-01 | 0 | 0 | 2026-08-31 |
| overhead | 1 | 2026-09-01 | 0 | 0 | 2026-08-31 |
| wrap up | 1 | 2026-09-01 | 0 | 0 | 2026-08-31 |
| leeway | 1 | 2026-09-01 | 0 | 0 | 2026-08-31 |
| sleep in | 1 | 2026-09-01 | 0 | 0 | 2026-08-31 |
| failover | 1 | 2026-09-02 | 0 | 0 | 2026-09-01 |
| graceful degradation | 1 | 2026-09-02 | 0 | 0 | 2026-09-01 |
| nail down | 1 | 2026-09-02 | 0 | 0 | 2026-09-01 |
| outstanding | 1 | 2026-09-02 | 0 | 0 | 2026-09-01 |
| spare | 1 | 2026-09-02 | 0 | 0 | 2026-09-01 |
| culprit | 1 | 2026-09-03 | 0 | 0 | 2026-09-02 |
| spike | 1 | 2026-09-03 | 0 | 0 | 2026-09-02 |
| defer | 1 | 2026-09-03 | 0 | 0 | 2026-09-02 |
| ramp up | 1 | 2026-09-03 | 0 | 0 | 2026-09-02 |
| worn out | 1 | 2026-09-03 | 0 | 0 | 2026-09-02 |
| backport | 1 | 2026-09-04 | 0 | 0 | 2026-09-03 |
| smoke test | 1 | 2026-09-04 | 0 | 0 | 2026-09-03 |
| iron out | 1 | 2026-09-04 | 0 | 0 | 2026-09-03 |
| action item | 1 | 2026-09-04 | 0 | 0 | 2026-09-03 |
| grab a bite | 1 | 2026-09-04 | 0 | 0 | 2026-09-03 |
| canary release | 1 | 2026-09-05 | 0 | 0 | 2026-09-04 |
| downstream | 1 | 2026-09-05 | 0 | 0 | 2026-09-04 |
| recap | 1 | 2026-09-05 | 0 | 0 | 2026-09-04 |
| bear with | 1 | 2026-09-05 | 0 | 0 | 2026-09-04 |
| under the weather | 1 | 2026-09-05 | 0 | 0 | 2026-09-04 |
| latency | 1 | 2026-09-06 | 0 | 0 | 2026-09-05 |
| stub | 1 | 2026-09-06 | 0 | 0 | 2026-09-05 |
| onboarding | 1 | 2026-09-06 | 0 | 0 | 2026-09-05 |
| pencil in | 1 | 2026-09-06 | 0 | 0 | 2026-09-05 |
| run errands | 1 | 2026-09-06 | 0 | 0 | 2026-09-05 |
| propagate | 1 | 2026-09-08 | 0 | 0 | 2026-09-07 |
| resilient | 1 | 2026-09-08 | 0 | 0 | 2026-09-07 |
| weigh in | 1 | 2026-09-08 | 0 | 0 | 2026-09-07 |
| discrepancy | 1 | 2026-09-08 | 0 | 0 | 2026-09-07 |
| doze off | 1 | 2026-09-08 | 0 | 0 | 2026-09-07 |
| provision | 1 | 2026-09-09 | 0 | 0 | 2026-09-08 |
| bump | 1 | 2026-09-09 | 0 | 0 | 2026-09-08 |
| run by | 1 | 2026-09-09 | 0 | 0 | 2026-09-08 |
| short notice | 1 | 2026-09-09 | 0 | 0 | 2026-09-08 |
| put up with | 1 | 2026-09-09 | 0 | 0 | 2026-09-08 |
| dry run | 1 | 2026-09-10 | 0 | 0 | 2026-09-09 |
| snapshot | 1 | 2026-09-10 | 0 | 0 | 2026-09-09 |
| narrow down | 1 | 2026-09-10 | 0 | 0 | 2026-09-09 |
| lead time | 1 | 2026-09-10 | 0 | 0 | 2026-09-09 |
| hit it off | 1 | 2026-09-10 | 0 | 0 | 2026-09-09 |
| drift | 1 | 2026-09-11 | 0 | 0 | 2026-09-10 |
| purge | 1 | 2026-09-11 | 0 | 0 | 2026-09-10 |
| hand over | 1 | 2026-09-11 | 0 | 0 | 2026-09-10 |
| chase up | 1 | 2026-09-11 | 0 | 0 | 2026-09-10 |
| stay up | 1 | 2026-09-11 | 0 | 0 | 2026-09-10 |
| backoff | 1 | 2026-09-12 | 0 | 0 | 2026-09-11 |
| blast radius | 1 | 2026-09-12 | 0 | 0 | 2026-09-11 |
| sticking point | 1 | 2026-09-12 | 0 | 0 | 2026-09-11 |
| pitch | 1 | 2026-09-12 | 0 | 0 | 2026-09-11 |
| swamped | 1 | 2026-09-12 | 0 | 0 | 2026-09-11 |
| heartbeat | 1 | 2026-09-16 | 0 | 0 | 2026-09-15 |
| dangling | 1 | 2026-09-16 | 0 | 0 | 2026-09-15 |
| quote | 1 | 2026-09-16 | 0 | 0 | 2026-09-15 |
| off the table | 1 | 2026-09-16 | 0 | 0 | 2026-09-15 |
| night owl | 1 | 2026-09-16 | 0 | 0 | 2026-09-15 |
| ingest | 1 | 2026-09-17 | 0 | 0 | 2026-09-16 |
| quarantine | 1 | 2026-09-17 | 0 | 0 | 2026-09-16 |
| hash out | 1 | 2026-09-17 | 0 | 0 | 2026-09-16 |
| manage expectations | 1 | 2026-09-17 | 0 | 0 | 2026-09-16 |
| rain check | 1 | 2026-09-17 | 0 | 0 | 2026-09-16 |
| single point of failure | 1 | 2026-09-18 | 0 | 0 | 2026-09-17 |
| load shedding | 1 | 2026-09-18 | 0 | 0 | 2026-09-17 |
| loose ends | 1 | 2026-09-18 | 0 | 0 | 2026-09-17 |
| on the same page | 1 | 2026-09-18 | 0 | 0 | 2026-09-17 |
| commute | 1 | 2026-09-18 | 0 | 0 | 2026-09-17 |
| postmortem | 1 | 2026-09-19 | 0 | 0 | 2026-09-18 |
| runbook | 1 | 2026-09-19 | 0 | 0 | 2026-09-18 |
| due diligence | 1 | 2026-09-19 | 0 | 0 | 2026-09-18 |
| buffer | 1 | 2026-09-19 | 0 | 0 | 2026-09-18 |
| rush hour | 1 | 2026-09-19 | 0 | 0 | 2026-09-18 |
| drain | 1 | 2026-09-22 | 0 | 0 | 2026-09-21 |
| fan-out | 1 | 2026-09-22 | 0 | 0 | 2026-09-21 |
| carve out | 1 | 2026-09-22 | 0 | 0 | 2026-09-21 |
| ground rules | 1 | 2026-09-22 | 0 | 0 | 2026-09-21 |
| settle in | 1 | 2026-09-22 | 0 | 0 | 2026-09-21 |
| shard | 1 | 2026-09-23 | 0 | 0 | 2026-09-22 |
| contention | 1 | 2026-09-23 | 0 | 0 | 2026-09-22 |
| contingency | 1 | 2026-09-23 | 0 | 0 | 2026-09-22 |
| scale back | 1 | 2026-09-23 | 0 | 0 | 2026-09-22 |
| show up | 1 | 2026-09-23 | 0 | 0 | 2026-09-22 |
| saturation | 1 | 2026-09-24 | 0 | 0 | 2026-09-23 |
| skew | 1 | 2026-09-24 | 0 | 0 | 2026-09-23 |
| on the fence | 1 | 2026-09-24 | 0 | 0 | 2026-09-23 |
| waive | 1 | 2026-09-24 | 0 | 0 | 2026-09-23 |
| binge-watch | 1 | 2026-09-24 | 0 | 0 | 2026-09-23 |
| eviction | 1 | 2026-09-25 | 0 | 0 | 2026-09-24 |
| cardinality | 1 | 2026-09-25 | 0 | 0 | 2026-09-24 |
| concession | 1 | 2026-09-25 | 0 | 0 | 2026-09-24 |
| draw the line | 1 | 2026-09-25 | 0 | 0 | 2026-09-24 |
| splurge | 1 | 2026-09-25 | 0 | 0 | 2026-09-24 |
| flush | 1 | 2026-09-26 | 0 | 0 | 2026-09-25 |
| idle | 1 | 2026-09-26 | 0 | 0 | 2026-09-25 |
| call out | 1 | 2026-09-26 | 0 | 0 | 2026-09-25 |
| de-risk | 1 | 2026-09-26 | 0 | 0 | 2026-09-25 |
| chill out | 1 | 2026-09-26 | 0 | 0 | 2026-09-25 |
| hydrate | 1 | 2026-09-27 | 0 | 0 | 2026-09-26 |
| coalesce | 1 | 2026-09-27 | 0 | 0 | 2026-09-26 |
| walk back | 1 | 2026-09-27 | 0 | 0 | 2026-09-26 |
| nudge | 1 | 2026-09-27 | 0 | 0 | 2026-09-26 |
| head out | 1 | 2026-09-27 | 0 | 0 | 2026-09-26 |
| circuit breaker | 1 | 2026-09-29 | 0 | 0 | 2026-09-28 |
| preflight | 1 | 2026-09-29 | 0 | 0 | 2026-09-28 |
| firm up | 1 | 2026-09-29 | 0 | 0 | 2026-09-28 |
| roadmap | 1 | 2026-09-29 | 0 | 0 | 2026-09-28 |
| cut it close | 1 | 2026-09-29 | 0 | 0 | 2026-09-28 |
| observability | 1 | 2026-09-30 | 0 | 0 | 2026-09-29 |
| checksum | 1 | 2026-09-30 | 0 | 0 | 2026-09-29 |
| take ownership | 1 | 2026-09-30 | 0 | 0 | 2026-09-29 |
| invoice | 1 | 2026-09-30 | 0 | 0 | 2026-09-29 |
| leftovers | 1 | 2026-09-30 | 0 | 0 | 2026-09-29 |
| bus factor | 1 | 2026-10-01 | 0 | 0 | 2026-09-30 |
| footprint | 1 | 2026-10-01 | 0 | 0 | 2026-09-30 |
| churn | 1 | 2026-10-01 | 0 | 0 | 2026-09-30 |
| red tape | 1 | 2026-10-01 | 0 | 0 | 2026-09-30 |
| stuffed | 1 | 2026-10-01 | 0 | 0 | 2026-09-30 |
| sidecar | 1 | 2026-10-02 | 0 | 0 | 2026-10-01 |
| thundering herd | 1 | 2026-10-02 | 0 | 0 | 2026-10-01 |
| take it offline | 1 | 2026-10-02 | 0 | 0 | 2026-10-01 |
| par for the course | 1 | 2026-10-02 | 0 | 0 | 2026-10-01 |
| craving | 1 | 2026-10-02 | 0 | 0 | 2026-10-01 |
| instrument | 1 | 2026-10-03 | 0 | 0 | 2026-10-02 |
| scaffold | 1 | 2026-10-03 | 0 | 0 | 2026-10-02 |
| in the weeds | 1 | 2026-10-03 | 0 | 0 | 2026-10-02 |
| split the difference | 1 | 2026-10-03 | 0 | 0 | 2026-10-02 |
| small talk | 1 | 2026-10-03 | 0 | 0 | 2026-10-02 |
| noisy neighbor | 1 | 2026-10-04 | 0 | 0 | 2026-10-03 |
| quorum | 1 | 2026-10-04 | 0 | 0 | 2026-10-03 |
| low-hanging fruit | 1 | 2026-10-04 | 0 | 0 | 2026-10-03 |
| bottom line | 1 | 2026-10-04 | 0 | 0 | 2026-10-03 |
| pick up the tab | 1 | 2026-10-04 | 0 | 0 | 2026-10-03 |
| reflow | 1 | 2026-10-06 | 0 | 0 | 2026-10-05 |
| shim | 1 | 2026-10-06 | 0 | 0 | 2026-10-05 |
| upfront | 1 | 2026-10-06 | 0 | 0 | 2026-10-05 |
| retainer | 1 | 2026-10-06 | 0 | 0 | 2026-10-05 |
| tag along | 1 | 2026-10-06 | 0 | 0 | 2026-10-05 |
| happy path | 1 | 2026-10-07 | 0 | 0 | 2026-10-06 |
| orphan | 1 | 2026-10-07 | 0 | 0 | 2026-10-06 |
| fine print | 1 | 2026-10-07 | 0 | 0 | 2026-10-06 |
| rapport | 1 | 2026-10-07 | 0 | 0 | 2026-10-06 |
| unplug | 1 | 2026-10-07 | 0 | 0 | 2026-10-06 |
| polyfill | 1 | 2026-10-08 | 0 | 0 | 2026-10-07 |
| tombstone | 1 | 2026-10-08 | 0 | 0 | 2026-10-07 |
| cadence | 1 | 2026-10-08 | 0 | 0 | 2026-10-07 |
| blocker | 1 | 2026-10-08 | 0 | 0 | 2026-10-07 |
| chores | 1 | 2026-10-08 | 0 | 0 | 2026-10-07 |
| wire up | 1 | 2026-10-09 | 0 | 0 | 2026-10-08 |
| outbox | 1 | 2026-10-09 | 0 | 0 | 2026-10-08 |
| put a pin in it | 1 | 2026-10-09 | 0 | 0 | 2026-10-08 |
| give or take | 1 | 2026-10-09 | 0 | 0 | 2026-10-08 |
| sweet tooth | 1 | 2026-10-09 | 0 | 0 | 2026-10-08 |
| bulkhead | 1 | 2026-10-10 | 0 | 0 | 2026-10-09 |
| audit trail | 1 | 2026-10-10 | 0 | 0 | 2026-10-09 |
| rubber-stamp | 1 | 2026-10-10 | 0 | 0 | 2026-10-09 |
| play it by ear | 1 | 2026-10-10 | 0 | 0 | 2026-10-09 |
| recharge | 1 | 2026-10-10 | 0 | 0 | 2026-10-09 |
| upsert | 1 | 2026-10-13 | 0 | 0 | 2026-10-12 |
| reconcile | 1 | 2026-10-13 | 0 | 0 | 2026-10-12 |
| backlog | 1 | 2026-10-13 | 0 | 0 | 2026-10-12 |
| addendum | 1 | 2026-10-13 | 0 | 0 | 2026-10-12 |
| stock up | 1 | 2026-10-13 | 0 | 0 | 2026-10-12 |
| thrash | 1 | 2026-10-14 | 0 | 0 | 2026-10-13 |
| clobber | 1 | 2026-10-14 | 0 | 0 | 2026-10-13 |
| stipulate | 1 | 2026-10-14 | 0 | 0 | 2026-10-13 |
| expedite | 1 | 2026-10-14 | 0 | 0 | 2026-10-13 |
| power nap | 1 | 2026-10-14 | 0 | 0 | 2026-10-13 |
| tree shaking | 1 | 2026-10-17 | 0 | 0 | 2026-10-16 |
| kill switch | 1 | 2026-10-17 | 0 | 0 | 2026-10-16 |
| deep dive | 1 | 2026-10-17 | 0 | 0 | 2026-10-16 |
| set in stone | 1 | 2026-10-17 | 0 | 0 | 2026-10-16 |
| cabin fever | 1 | 2026-10-17 | 0 | 0 | 2026-10-16 |
| strangler fig | 1 | 2026-10-20 | 0 | 0 | 2026-10-19 |
| dark launch | 1 | 2026-10-20 | 0 | 0 | 2026-10-19 |
| gold-plating | 1 | 2026-10-20 | 0 | 0 | 2026-10-19 |
| on the hook | 1 | 2026-10-20 | 0 | 0 | 2026-10-19 |
| potluck | 1 | 2026-10-20 | 0 | 0 | 2026-10-19 |
| leader election | 1 | 2026-10-21 | 0 | 0 | 2026-10-20 |
| eventual consistency | 1 | 2026-10-21 | 0 | 0 | 2026-10-20 |
| acceptance criteria | 1 | 2026-10-21 | 0 | 0 | 2026-10-20 |
| move the goalposts | 1 | 2026-10-21 | 0 | 0 | 2026-10-20 |
| pet peeve | 1 | 2026-10-21 | 0 | 0 | 2026-10-20 |
| starvation | 1 | 2026-10-22 | 0 | 0 | 2026-10-21 |
| multi-tenancy | 1 | 2026-10-22 | 0 | 0 | 2026-10-21 |
| upsell | 1 | 2026-10-22 | 0 | 0 | 2026-10-21 |
| bake in | 1 | 2026-10-22 | 0 | 0 | 2026-10-21 |
| peckish | 1 | 2026-10-22 | 0 | 0 | 2026-10-21 |
| redact | 1 | 2026-10-23 | 0 | 0 | 2026-10-22 |
| seed | 1 | 2026-10-23 | 0 | 0 | 2026-10-22 |
| pilot | 1 | 2026-10-23 | 0 | 0 | 2026-10-22 |
| good faith | 1 | 2026-10-23 | 0 | 0 | 2026-10-22 |
| couch potato | 1 | 2026-10-23 | 0 | 0 | 2026-10-22 |
| gossip protocol | 1 | 2026-10-24 | 0 | 0 | 2026-10-23 |
| yak shaving | 1 | 2026-10-24 | 0 | 0 | 2026-10-23 |
| statement of work | 1 | 2026-10-24 | 0 | 0 | 2026-10-23 |
| sunset | 1 | 2026-10-24 | 0 | 0 | 2026-10-23 |
| take a breather | 1 | 2026-10-24 | 0 | 0 | 2026-10-23 |
| escape hatch | 1 | 2026-10-25 | 0 | 0 | 2026-10-24 |
| chatty | 1 | 2026-10-25 | 0 | 0 | 2026-10-24 |
| nitpick | 1 | 2026-10-25 | 0 | 0 | 2026-10-24 |
| in a nutshell | 1 | 2026-10-25 | 0 | 0 | 2026-10-24 |
| blow off steam | 1 | 2026-10-25 | 0 | 0 | 2026-10-24 |
| telemetry | 1 | 2026-10-27 | 0 | 0 | 2026-10-26 |
| saga | 1 | 2026-10-27 | 0 | 0 | 2026-10-26 |
| mitigate | 1 | 2026-10-27 | 0 | 0 | 2026-10-26 |
| prerequisite | 1 | 2026-10-27 | 0 | 0 | 2026-10-26 |
| stroll | 1 | 2026-10-27 | 0 | 0 | 2026-10-26 |
| soak test | 1 | 2026-10-28 | 0 | 0 | 2026-10-27 |
| error budget | 1 | 2026-10-28 | 0 | 0 | 2026-10-27 |
| stopgap | 1 | 2026-10-28 | 0 | 0 | 2026-10-27 |
| no-brainer | 1 | 2026-10-28 | 0 | 0 | 2026-10-27 |
| window shopping | 1 | 2026-10-28 | 0 | 0 | 2026-10-27 |
| hotspot | 1 | 2026-10-29 | 0 | 0 | 2026-10-28 |
| dogfooding | 1 | 2026-10-29 | 0 | 0 | 2026-10-28 |
| white-label | 1 | 2026-10-29 | 0 | 0 | 2026-10-28 |
| retrospective | 1 | 2026-10-29 | 0 | 0 | 2026-10-28 |
| homebody | 1 | 2026-10-29 | 0 | 0 | 2026-10-28 |
| read replica | 1 | 2026-10-30 | 0 | 0 | 2026-10-29 |
| chaos engineering | 1 | 2026-10-30 | 0 | 0 | 2026-10-29 |
| turnkey | 1 | 2026-10-30 | 0 | 0 | 2026-10-29 |
| headcount | 1 | 2026-10-30 | 0 | 0 | 2026-10-29 |
| creature of habit | 1 | 2026-10-30 | 0 | 0 | 2026-10-29 |
| transitive dependency | 1 | 2026-10-31 | 0 | 0 | 2026-10-30 |
| watchdog | 1 | 2026-10-31 | 0 | 0 | 2026-10-30 |
| minutes | 1 | 2026-10-31 | 0 | 0 | 2026-10-30 |
| prorate | 1 | 2026-10-31 | 0 | 0 | 2026-10-30 |
| comfort food | 1 | 2026-10-31 | 0 | 0 | 2026-10-30 |
| toil | 1 | 2026-11-03 | 0 | 0 | 2026-11-02 |
| fleet | 1 | 2026-11-03 | 0 | 0 | 2026-11-02 |
| sound out | 1 | 2026-11-03 | 0 | 0 | 2026-11-02 |
| onus | 1 | 2026-11-03 | 0 | 0 | 2026-11-02 |
| declutter | 1 | 2026-11-03 | 0 | 0 | 2026-11-02 |
| split-brain | 1 | 2026-11-04 | 0 | 0 | 2026-11-03 |
| golden path | 1 | 2026-11-04 | 0 | 0 | 2026-11-03 |
| overrun | 1 | 2026-11-04 | 0 | 0 | 2026-11-03 |
| redline | 1 | 2026-11-04 | 0 | 0 | 2026-11-03 |
| housewarming | 1 | 2026-11-04 | 0 | 0 | 2026-11-03 |
| flame graph | 1 | 2026-11-05 | 0 | 0 | 2026-11-04 |
| guardrail | 1 | 2026-11-05 | 0 | 0 | 2026-11-04 |
| procurement | 1 | 2026-11-05 | 0 | 0 | 2026-11-04 |
| renewal | 1 | 2026-11-05 | 0 | 0 | 2026-11-04 |
| homesick | 1 | 2026-11-05 | 0 | 0 | 2026-11-04 |
| downtime | 1 | 2026-11-13 | 0 | 0 | 2026-11-12 |
| watermark | 1 | 2026-11-13 | 0 | 0 | 2026-11-12 |
| drill down | 1 | 2026-11-13 | 0 | 0 | 2026-11-12 |
| in arrears | 1 | 2026-11-13 | 0 | 0 | 2026-11-12 |
| mingle | 1 | 2026-11-13 | 0 | 0 | 2026-11-12 |
| transpile | 1 | 2026-11-18 | 0 | 0 | 2026-11-17 |
| garbage collection | 1 | 2026-11-18 | 0 | 0 | 2026-11-17 |
| reiterate | 1 | 2026-11-18 | 0 | 0 | 2026-11-17 |
| non-negotiable | 1 | 2026-11-18 | 0 | 0 | 2026-11-17 |
| grumpy | 1 | 2026-11-18 | 0 | 0 | 2026-11-17 |
| write-ahead log | 1 | 2026-11-19 | 0 | 0 | 2026-11-18 |
| connection pool | 1 | 2026-11-19 | 0 | 0 | 2026-11-18 |
| payment terms | 1 | 2026-11-19 | 0 | 0 | 2026-11-18 |
| across the board | 1 | 2026-11-19 | 0 | 0 | 2026-11-18 |
| cozy | 1 | 2026-11-19 | 0 | 0 | 2026-11-18 |
| materialized view | 1 | 2026-11-24 | 0 | 0 | 2026-11-23 |
| atomic | 1 | 2026-11-24 | 0 | 0 | 2026-11-23 |
| triage | 1 | 2026-11-24 | 0 | 0 | 2026-11-23 |
| vendor | 1 | 2026-11-24 | 0 | 0 | 2026-11-23 |
| cram | 1 | 2026-11-24 | 0 | 0 | 2026-11-23 |
| hysteresis | 1 | 2026-11-26 | 0 | 0 | 2026-11-25 |
| jank | 1 | 2026-11-26 | 0 | 0 | 2026-11-25 |
| agenda | 1 | 2026-11-26 | 0 | 0 | 2026-11-25 |
| nice-to-have | 1 | 2026-11-26 | 0 | 0 | 2026-11-25 |
| muggy | 1 | 2026-11-26 | 0 | 0 | 2026-11-25 |
| bisect | 1 | 2026-12-01 | 0 | 0 | 2026-11-30 |
| straggler | 1 | 2026-12-01 | 0 | 0 | 2026-11-30 |
| reimburse | 1 | 2026-12-01 | 0 | 0 | 2026-11-30 |
| vet | 1 | 2026-12-01 | 0 | 0 | 2026-11-30 |
| hit the sack | 1 | 2026-12-01 | 0 | 0 | 2026-11-30 |
| coupling | 1 | 2026-12-02 | 0 | 0 | 2026-12-01 |
| compaction | 1 | 2026-12-02 | 0 | 0 | 2026-12-01 |
| counteroffer | 1 | 2026-12-02 | 0 | 0 | 2026-12-01 |
| impasse | 1 | 2026-12-02 | 0 | 0 | 2026-12-01 |
| spoiler | 1 | 2026-12-02 | 0 | 0 | 2026-12-01 |
| optimistic update | 1 | 2026-12-03 | 0 | 0 | 2026-12-02 |
| data lineage | 1 | 2026-12-03 | 0 | 0 | 2026-12-02 |
| liability | 1 | 2026-12-03 | 0 | 0 | 2026-12-02 |
| escrow | 1 | 2026-12-03 | 0 | 0 | 2026-12-02 |
| brunch | 1 | 2026-12-03 | 0 | 0 | 2026-12-02 |
| quiesce | 1 | 2026-12-04 | 0 | 0 | 2026-12-03 |
| fixture | 1 | 2026-12-04 | 0 | 0 | 2026-12-03 |
| confidentiality | 1 | 2026-12-04 | 0 | 0 | 2026-12-03 |
| pick up the slack | 1 | 2026-12-04 | 0 | 0 | 2026-12-03 |
| jet lag | 1 | 2026-12-04 | 0 | 0 | 2026-12-03 |
| bloat | 1 | 2026-12-05 | 0 | 0 | 2026-12-04 |
| spill | 1 | 2026-12-05 | 0 | 0 | 2026-12-04 |
| point of contact | 1 | 2026-12-05 | 0 | 0 | 2026-12-04 |
| sunk cost | 1 | 2026-12-05 | 0 | 0 | 2026-12-04 |
| layover | 1 | 2026-12-05 | 0 | 0 | 2026-12-04 |
| rotate | 1 | 2026-12-16 | 0 | 0 | 2026-12-15 |
| prune | 1 | 2026-12-16 | 0 | 0 | 2026-12-15 |
| chime in | 1 | 2026-12-16 | 0 | 0 | 2026-12-15 |
| earmark | 1 | 2026-12-16 | 0 | 0 | 2026-12-15 |
| haggle | 1 | 2026-12-16 | 0 | 0 | 2026-12-15 |
| flapping | 1 | 2026-12-22 | 0 | 0 | 2026-12-21 |
| zombie process | 1 | 2026-12-22 | 0 | 0 | 2026-12-21 |
| indemnity | 1 | 2026-12-22 | 0 | 0 | 2026-12-21 |
| tee up | 1 | 2026-12-22 | 0 | 0 | 2026-12-21 |
| hunker down | 1 | 2026-12-22 | 0 | 0 | 2026-12-21 |
| above the fold | 1 | 2026-12-23 | 0 | 0 | 2026-12-22 |
| repaint | 1 | 2026-12-23 | 0 | 0 | 2026-12-22 |
| recourse | 1 | 2026-12-23 | 0 | 0 | 2026-12-22 |
| over-promise | 1 | 2026-12-23 | 0 | 0 | 2026-12-22 |
| meal prep | 1 | 2026-12-23 | 0 | 0 | 2026-12-22 |
| snowflake server | 1 | 2026-12-24 | 0 | 0 | 2026-12-23 |
| brownfield | 1 | 2026-12-24 | 0 | 0 | 2026-12-23 |
| flesh out | 1 | 2026-12-24 | 0 | 0 | 2026-12-23 |
| at arm's length | 1 | 2026-12-24 | 0 | 0 | 2026-12-23 |
| whip up | 1 | 2026-12-24 | 0 | 0 | 2026-12-23 |
| least privilege | 1 | 2026-12-25 | 0 | 0 | 2026-12-24 |
| attack surface | 1 | 2026-12-25 | 0 | 0 | 2026-12-24 |
| one-off | 1 | 2026-12-25 | 0 | 0 | 2026-12-24 |
| set a precedent | 1 | 2026-12-25 | 0 | 0 | 2026-12-24 |
| feast | 1 | 2026-12-25 | 0 | 0 | 2026-12-24 |
| bin packing | 1 | 2026-12-26 | 0 | 0 | 2026-12-25 |
| oversubscribe | 1 | 2026-12-26 | 0 | 0 | 2026-12-25 |
| runway | 1 | 2026-12-26 | 0 | 0 | 2026-12-25 |
| war room | 1 | 2026-12-26 | 0 | 0 | 2026-12-25 |
| white elephant | 1 | 2026-12-26 | 0 | 0 | 2026-12-25 |
| write amplification | 1 | 2026-12-29 | 0 | 0 | 2026-12-28 |
| bit rot | 1 | 2026-12-29 | 0 | 0 | 2026-12-28 |
| rate card | 1 | 2026-12-29 | 0 | 0 | 2026-12-28 |
| force majeure | 1 | 2026-12-29 | 0 | 0 | 2026-12-28 |
| regift | 1 | 2026-12-29 | 0 | 0 | 2026-12-28 |
| vacuum | 1 | 2026-12-30 | 0 | 0 | 2026-12-29 |
| canonical | 1 | 2026-12-30 | 0 | 0 | 2026-12-29 |
| letter of intent | 1 | 2026-12-30 | 0 | 0 | 2026-12-29 |
| best practice | 1 | 2026-12-30 | 0 | 0 | 2026-12-29 |
| veg out | 1 | 2026-12-30 | 0 | 0 | 2026-12-29 |
| nonce | 1 | 2026-12-31 | 0 | 0 | 2026-12-30 |
| code coverage | 1 | 2026-12-31 | 0 | 0 | 2026-12-30 |
| lessons learned | 1 | 2026-12-31 | 0 | 0 | 2026-12-30 |
| amicable | 1 | 2026-12-31 | 0 | 0 | 2026-12-30 |
| thrifty | 1 | 2026-12-31 | 0 | 0 | 2026-12-30 |
| epoch | 1 | 2027-01-01 | 0 | 0 | 2026-12-31 |
| leap second | 1 | 2027-01-01 | 0 | 0 | 2026-12-31 |
| attrition | 1 | 2027-01-01 | 0 | 0 | 2026-12-31 |
| write-off | 1 | 2027-01-01 | 0 | 0 | 2026-12-31 |
| ring in | 1 | 2027-01-01 | 0 | 0 | 2026-12-31 |
| monotonic clock | 1 | 2027-01-02 | 0 | 0 | 2027-01-01 |
| time to live | 1 | 2027-01-02 | 0 | 0 | 2027-01-01 |
| fiscal year | 1 | 2027-01-02 | 0 | 0 | 2027-01-01 |
| true up | 1 | 2027-01-02 | 0 | 0 | 2027-01-01 |
| get back into the swing of things | 1 | 2027-01-02 | 0 | 0 | 2027-01-01 |
| parity | 1 | 2027-01-05 | 0 | 0 | 2027-01-04 |
| headless | 1 | 2027-01-05 | 0 | 0 | 2027-01-04 |
| accrue | 1 | 2027-01-05 | 0 | 0 | 2027-01-04 |
| touchpoint | 1 | 2027-01-05 | 0 | 0 | 2027-01-04 |
| momentum | 1 | 2027-01-05 | 0 | 0 | 2027-01-04 |

## Đã thuộc (bậc 5, đúng)

_(chưa có)_
