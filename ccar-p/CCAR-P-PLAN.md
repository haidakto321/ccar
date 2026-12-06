# CCAR-P - Kế hoạch ôn thi Claude Certified Architect - Professional

> Tạo 2026-12-06 *(Claude)*. Đã đậu CCAR-F 960/1000 (2026-11-26).
> Đề CCAR-P **đổi từ 07/12/2026** => học theo **Exam Guide CCAR-P v1.1** ("Effective December 7, 2026").
> ✅ **Đã đối chiếu với PDF guide v1.1 (2026-12-06)**: số câu, kiểu câu, trọng số, điểm đậu, phí, thi lại **khớp**. File PDF: `Downloads\Documents\Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf`.
> Ký hiệu `[G x.y]` = skill thứ y của domain x trong mục 5 của guide (vd `[G 3.8]` = Production Reliability Controls).

## Mục lục

0. Việc làm ngay (tuần này)
1. Đề thi CCAR-P bản mới
2. Domain + trọng số + ưu tiên
3. Chủ đề mới trong v1.1
4. Lịch học
5. 39 skill của guide => bài học + note CCAR-F
6. Danh sách cần thuộc (tên riêng trong guide)
7. 3 câu mẫu trong guide - bài học rút ra
8. Theo dõi điểm
9. Nguồn
10. Giả định cần kiểm lại

---

## 0. Việc làm ngay (tuần này)

- [x] Tải **Exam Guide CCAR-P v1.1** từ [Partner Academy - trang CCAR-P](https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification) (2026-12-06).
- [ ] Xem Partner Academy có **practice test chính thức** cho CCAR-P không (guide v1.1 không nhắc tới practice test, chỉ có 3 câu mẫu).
- [ ] Hỏi công ty: voucher **free** thật không? **Thi lại có free không?** Guide ghi: giá Pearson đã trừ "any partner discount", và "**The exam fee applies to each attempt**" => mỗi lần thi lại tính phí lại, trừ khi công ty trả.
- [ ] **Chưa đặt lịch thi.** Đặt khi mock >= 80% ổn định (tuần 4).

---

## 1. Đề thi CCAR-P bản mới

| | Bản cũ (đến 06/12/2026) | **Bản mới - guide v1.1 (từ 07/12/2026)** |
|---|---|---|
| Số câu | 63 | **70** = 60 tính điểm + 10 không tính (không biết câu nào, vẫn phải làm hết) |
| Thời gian | 120 phút (~1,9 phút / câu) | 120 phút (**~1,7 phút / câu**) |
| Kiểu câu | tình huống | "Scenario-based multiple-choice", **mỗi câu ghi rõ chọn mấy đáp án** |
| Điểm đậu | 720 / 1000 | 720 / 1000 (scaled, 100-1.000) |
| Phiếu điểm | | đậu / trượt + điểm scaled + **% đúng từng domain** |
| Phí | $175 | $175, **tính cho mỗi lần thi** |
| Hạn chứng chỉ | 12 tháng | 12 tháng. Gia hạn đúng hạn = bài kiểm tra **free, không giám thị** trên Partner Academy. Để quá hạn => thi lại full giá |
| Thi lại | chờ 14 / 30 / 90 ngày sau lần trượt 1 / 2 / 3, tối đa 4 lần / 12 tháng | như cũ |
| Hình thức | online (OnVUE) hoặc trung tâm Pearson VUE | như cũ. Hủy / dời: OnVUE trước 1 giờ, trung tâm trước 48 giờ |
| Điều kiện | không bắt buộc CCAR-F | không bắt buộc. Nhưng guide ghi: **phạm vi CCAR-F = kiến thức mặc định** cho đề này |

**Khác CCAR-F ở đâu** (theo guide v1.1)
- Đề hỏi kiểu **chẩn đoán**: hầu hết skill bắt đầu bằng "Analyzing / Evaluating / Diagnosing" => cho tình huống + artifact, tìm chỗ hỏng, chọn cách sửa.
- Đề đưa **artifact của người khác**: sơ đồ kiến trúc, file config, log, trace, kết quả eval, code, ADR nháp, SLA nháp, gói bàn giao. Guide khuyên **luyện đọc artifact**.
- Có câu **chọn nhiều đáp án** => đọc kỹ "Choose TWO / THREE".
- Thêm chủ đề doanh nghiệp: deployment surface (Anthropic API, Bedrock, Vertex AI, Foundry), eval, governance, tuân thủ, bàn giao vận hành.
- Câu dài, ít thời gian => đọc **câu hỏi cuối đề trước**, rồi mới đọc tình huống.

---

## 2. Domain + trọng số + ưu tiên

Trọng số theo guide v1.1. Xếp ưu tiên: trọng số cao + ít học ở CCAR-F => học trước.

| Ưu tiên | D | Tên | % cũ => mới | Skill | Giờ đọc bài | Đã học ở CCAR-F? |
|---|---|---|---|---|---|---|
| 🔴 1 | D3 | Integration | 19 => **21** | 8 | ~2h20 | 1 phần (MCP, nạp context, structured error) |
| 🔴 2 | D1 | Solution Design and Architecture | 17 => 18 | 6 | ~1h55 | 1 phần (orchestrator / subagent, workflow vs agent) |
| 🔴 3 | D4 | Evaluation, Testing, and Optimization | 16 => 17 | 7 | ~2h | ít |
| 🔴 4 | D5 | Governance, Safety, and Risk Management | 14 => **16** | 6 | ~2h05 | ít (hook chặn, người duyệt) |
| 🟡 5 | D2 | Claude Models, Prompting, and Context Engineering | 13 => 13 | 6 | ~1h45 | **nhiều** |
| 🟡 6 | D7 | Developer Productivity and Operational Enablement | 7 => 8 | 3 | ~1h | **nhiều** (Claude Code) |
| 🟡 7 | D6 | Stakeholder Communication and Lifecycle Management | 14 => **7** | 3 | ~1h | không |

Tổng: **39 skill** = **39 bài v1.1** trên site học tiếng Việt (mục 9 #3), **cùng thứ tự** với guide. ~12 giờ đọc bài.

70 câu x trọng số => số câu ước tính: D3 ~15, D1 ~13, D4 ~12, D5 ~11, D2 ~9, D7 ~6, D6 ~5.

---

## 3. Chủ đề mới trong v1.1 (bản cũ không có) - học kỹ

| Skill | Chủ đề |
|---|---|
| `[G 1.6]` | Chọn **deployment surface** (Anthropic API, Bedrock, Vertex AI, Foundry) + **agent runtime** (Messages API loop, Agent SDK tự host / Claude Code headless, Claude Managed Agents) |
| `[G 2.6]` | Chia **reasoning effort** + chọn **vòng đời context** (context editing, memory tool, compaction) cho agent chạy lâu |
| `[G 3.8]` | Độ tin cậy production: **rate limit, retry + backoff, idempotency** (gọi lại không tạo tác dụng trùng), fallback routing |
| `[G 4.3]` | **LLM-as-judge** lệch người chấm: position, verbosity, self-preference, judge drift |
| `[G 4.4]` | Thiết kế **thí nghiệm** so 2 cấu hình trong ngân sách mẫu / chi phí, tính **số lần chạy mỗi case** để tách hiệu ứng cấu hình khỏi dao động giữa các lần chạy |
| `[G 4.7]` | **Chuyển model** theo lịch deprecation: pin, chỉnh lại prompt, đo lại baseline eval, hay hoãn |
| `[G 5.2]` | **Prompt injection** qua tài liệu truy xuất, kết quả tool, phản hồi MCP server, Skills bên thứ ba |
| `[G 7.2]` | **Permission mode**: default, acceptEdits, plan, auto, dontAsk, bypassPermissions |
| `[G 7.3]` | Giữ **người sở hữu** code do AI viết |

**Bị bỏ khỏi đề mới**: D6 khảo sát yêu cầu, trình bày quyết định, vòng phản hồi, các giai đoạn vòng đời; D7 gỡ lỗi vận hành Claude Code. D6 chỉ còn 3 skill `[G 6.1-6.3]`.

---

## 4. Lịch học *(Claude)*

Giả định **~8-10 giờ / tuần**, giống lúc ôn CCAR-F.

**Vòng lặp mỗi domain** (cách đã giúp đậu CCAR-F):
1. Đọc skill trong guide (mục 5 của PDF) + bài v1.1 tương ứng trên site học tiếng Việt (mục 9 #3).
2. Claude viết note domain đó theo kiểu **"tình huống => chọn => vì sao" + 1 ví dụ có số liệu thật**, ghi nguồn `[G x.y]`.
3. Claude ra **drill 15 câu** kiểu đề thật: tình huống đầy đủ **kèm artifact** (log, trace, config, ADR, kết quả eval), 4 lựa chọn dài ngang nhau, có câu chọn 2, kèm dòng **bẫy** giải thích đáp án dễ chọn nhầm.
4. Câu sai => danh sách sai (sai 3x => 2x => 1x). Sai lần 2 => thêm vào cheatsheet CCAR-P.

| Tuần | Ngày | Việc | Giờ |
|---|---|---|---|
| 0 | 7-13/12 | Làm mục 0. Đọc mục 1-5 + **3 câu mẫu** của guide (mục 7 file này). Đọc **bài ôn nhanh v1.1** (~40 phút). **Diagnostic, chưa học gì**: artifact **"CCAR-P Diagnostic Quiz"** (39 câu = 1 câu / skill guide v1.1, Claude soạn, exam mode, bấm giờ 66 phút; xong bấm Copy result gửi Claude) + bộ sampler free CCAR-P 20 câu (mục 9 #4). Ghi điểm từng domain vào mục 8 | ~4h |
| 1 | 14-20/12 | **D3** (8 skill) + **D1** (6 skill). Note + drill mỗi domain | ~9h |
| 2 | 21-27/12 | **D4** (7 skill) + **D5** (6 skill). Giáng sinh: bận thì dồn D5 sang tuần 3 | ~9h |
| 3 | 28/12-3/1 | **D2 + D7** (ôn nhanh, nối note CCAR-F, mục 5) + **D6** (3 skill). Học thuộc mục 6. Drill trộn 30 câu | ~7h |
| 4 | 4-10/1 | **Mock full #1, #2** (70 câu / 120 phút, bấm giờ thật, không tra tài liệu). Ôn danh sách sai. Mock **>= 80%** ổn định => **đặt lịch thi** | ~9h |
| 5 | 11-17/1 | Mock #3. Drill câu sai (3x => 2x => 1x). **Thi lần 1** (~14-17/1). Sáng hôm thi: đọc cheatsheet CCAR-P 10-15 phút | ~6h |

- Thiếu giờ => lùi cả lịch 1 tuần. Vẫn còn chỗ thi lại (chờ 14 ngày) trước Tết 2027 (06/02).
- Ngày thi: giống CCAR-F (bàn trống, 1 màn hình, không điện thoại / đồng hồ thông minh / kính thông minh). **1,7 phút / câu**: câu dài thì đánh dấu, làm câu khác, quay lại.
- Guide khuyên đã **tự làm 1 giải pháp Claude end-to-end** (chọn model + surface, prompt, retrieval hoặc tool, eval, observability, guardrail nhiều lớp). Không bắt buộc. Có thời gian thì làm nhỏ trong `labs/`.

---

## 5. 39 skill của guide => bài học + note CCAR-F

- Cột "Skill (guide)" = tên gốc tiếng Anh trong guide (đề dùng đúng các từ này).
- Số bài trên site học tiếng Việt (mục 9 #3) = số skill.
- "Ôn lại CCAR-F" = mục trong [CCAR-F-NOTES.md](../ccar-f/CCAR-F-NOTES.md) nên đọc lại trước. 🆕 = chưa học ở CCAR-F. *(Claude nối theo nội dung skill.)*

**D1 - Solution Design and Architecture (18%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 1.1 | Task Delegation Between Claude and Humans | Bước nào giao Claude, giữ cho người, hay làm chung; lý do: **đảo ngược được không, rủi ro, ai chịu trách nhiệm** | 2.6, 6.5 | |
| 1.2 | End-to-End Architecture Evaluation | Kiến trúc có đáp ứng scale / bảo trì / phân quyền không; **thành phần nào hỏng trước** khi tải cao hoặc người dùng không tin được | - | 🆕 |
| 1.3 | Architectural Pattern Selection | Chọn workflow, agentic, augmented-LLM hay Skills theo yêu cầu tái dùng, governance, rủi ro | 2.2, 4.2 | |
| 1.4 | Orchestrator and Subagent Decomposition | Chia orchestrator / subagent: chỗ nào ranh giới task, luồng điều khiển, tổng hợp kết quả sẽ hỏng | 2.2, 2.3, 6.3 | |
| 1.5 | Value-Based Architectural Decisions | Chọn phương án **giá trị đo được cao nhất** trong trần chi phí / SLA (efficiency, transformation, productivity, cost, SLA) | - | 🆕 |
| 1.6 | Deployment Surface and Agent Runtime Selection | Chọn surface + runtime theo data residency, tuân thủ, model có sẵn, ai vận hành | - | 🆕 v1.1 |

**D2 - Claude Models, Prompting, and Context Engineering (13%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 2.1 | Model Tier Selection | Chọn bậc model thỏa **mọi** ràng buộc độ trễ / chi phí / chất lượng; vì sao từng phương án bị loại | - | 🆕 |
| 2.2 | System Prompt Diagnosis and Revision | System prompt thiếu gì => sửa đủ chặt scope / format / hành vi, **không chặt quá** | 5.1 | |
| 2.3 | Prompting Technique Selection | Zero-shot, few-shot, **prompted reasoning vs native thinking**, structured output: chọn đúng kiểu lỗi, không tốn token thừa | 5.2, 5.3, 5.4 | |
| 2.4 | Context Composition and Token Economics | Phân tích context + cache theo ngân sách token và số lần gọi => cắt chỗ nào không mất thông tin cần | 6.1 | |
| 2.5 | Cache Breakpoints and Reusable Packaging | Đặt cache breakpoint, đóng gói module / Skill: **nội dung cố định đứng trước nội dung thay đổi** | 4.2 | |
| 2.6 | Reasoning Effort and Context Lifecycle | Chia effort + chọn context editing / memory tool / compaction cho agent chạy lâu | 6.1, 2.7 | 🆕 v1.1 |

**D3 - Integration (21%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 3.1 | Least-Privilege Tool Configuration | Tool nào bỏ, thu hẹp, hay thay bằng cách truy cập tiết kiệm context | 3.3 | |
| 3.2 | Authentication and Authorization Posture | Tìm chỗ **lộ credential** + **leo thang quyền**, cách chặn từng chỗ | - | 🆕 |
| 3.3 | Relieving the Binding Performance Constraint | Ràng buộc chính là độ chính xác hay độ trễ => đổi retrieval depth / model tier / caching / call pattern, ít hại mặt kia nhất | - | 🆕 |
| 3.4 | Instrumentation and Monitoring Gaps | Lỗi lọt không ai thấy => thiếu giám sát gì, chiến lược giám sát nào bắt được | 6.3 | |
| 3.5 | Retrieval Architecture Selection | RAG dựng sẵn vs agentic search bằng tool vs đưa cả kho vào context; nếu index => **contextual retrieval + fallback** | - | 🆕 |
| 3.6 | Connection Mechanism Selection | MCP vs gọi thẳng API / CLI vs giao agent khác, theo độ trễ, bảo mật, trạng thái | 3.1, 3.4 | |
| 3.7 | Progressive Discovery vs. Monolithic Context Loading | Nạp dần hay nạp hết context lúc đầu | 6.4 | |
| 3.8 | Production Reliability Controls | Đọc trace lỗi / throughput => rate-limit handling, retry + backoff, idempotency, fallback, **không gây tác dụng trùng** | 3.2 | 🆕 v1.1 |

**D4 - Evaluation, Testing, and Optimization (17%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 4.1 | Evaluation Coverage Gaps | Lỗi ra production => bộ eval thiếu chiều nào (accuracy, groundedness, latency, cost, safety, security) | 6.5 | 🆕 |
| 4.2 | Deriving Evaluations from Business Processes | Phần nào của quy trình là eval hợp lệ cho quyết định (đổi model, đổi prompt, release gate); tiêu chí từ kết quả kinh doanh | - | 🆕 |
| 4.3 | LLM-as-Judge Design and Bias | Judge lệch người: position, verbosity, self-preference, judge drift => sửa đúng bias | 5.6 | 🆕 v1.1 |
| 4.4 | Experimental Design for Configuration Comparison | So 2 cấu hình trong ngân sách; **số lần chạy mỗi case** để tách khỏi dao động | - | 🆕 v1.1 |
| 4.5 | Root-Cause Isolation from Logs and Traces | Nguyên nhân gốc: prompt, retrieval, hallucination, lỗi tool / subagent, sai model | 6.3 | |
| 4.6 | Cost and Latency Optimization | Đọc telemetry (cả **cache hit rate**) => tối ưu mà không phá sàn chất lượng | 5.5 | |
| 4.7 | Model Version Migration | Lịch deprecation + kết quả regression => pin / chỉnh prompt / đo lại baseline / hoãn | - | 🆕 v1.1 |

**D5 - Governance, Safety, and Risk Management (16%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 5.1 | Guardrail Placement | Đường lạm dụng => control chặn được mà **không phá việc hợp lệ** | 2.5 | |
| 5.2 | Prompt Injection Surface and Controls | Nội dung không tin được (tài liệu, kết quả tool, MCP, Skill bên thứ ba) => không được coi là lệnh | - | 🆕 v1.1 |
| 5.3 | Risk Assessment and Ranking | Xếp hạng rủi ro: attack surface, failure modes, cạn token / quota, rủi ro phụ thuộc / supply chain | - | 🆕 |
| 5.4 | Human-in-the-Loop Checkpoints | Gate người duyệt trước bước **không đảo ngược / rủi ro cao**, không làm chậm bước rủi ro thấp | 2.4, 2.5, 6.2 | |
| 5.5 | Architectural Controls for Compliance Obligations | Data residency + surface, retention + ZDR, phát hiện + che PII, audit log, tách tenant => bộ control **chứng minh** nghĩa vụ | - | 🆕 |
| 5.6 | Bias Source Identification and Mitigation | Kết quả chênh giữa nhóm: bias do **dữ liệu**, do **cách viết prompt**, hay do **thiết kế eval** | - | 🆕 |

**D6 - Stakeholder Communication and Lifecycle Management (7%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 6.1 | Unsupportable Commitments in Requirements and SLAs | Cam kết trong ghi chú khảo sát / SLA nháp mà kiến trúc không làm được => làm rõ yêu cầu hay đổi kiến trúc | - | 🆕 |
| 6.2 | Architecture Decision Records | ADR nháp bỏ sót ràng buộc => sửa cho rõ trade-off + rủi ro còn lại, **không nói chắc quá về hành vi model** | - | 🆕 |
| 6.3 | Operational Handoff Completeness | Gói bàn giao thiếu giả định / phụ thuộc / runbook nào chặn đội nhận | - | 🆕 |

**D7 - Developer Productivity and Operational Enablement (8%)**

| `[G]` | Skill (guide) | Hỏi gì | Ôn lại CCAR-F | |
|---|---|---|---|---|
| 7.1 | Packaging and Distributing Claude Code Workflows | Đóng gói plugin (skills, hooks, subagents, commands, MCP config), marketplace, managed settings; control nào ép tập trung | 4.1, 4.2 | |
| 7.2 | Agent SDK and Claude Code Configuration | Permission mode, hooks, định nghĩa subagent, chạy headless / CI trong giới hạn an toàn | 2.5, 4.1, 4.6 | 🆕 v1.1 (permission mode) |
| 7.3 | Accountability for AI-Generated Code | Control giữ người sở hữu code AI viết | 4.6 | 🆕 v1.1 |

---

## 6. Danh sách cần thuộc (tên riêng trong guide)

Đề dùng đúng các tên này trong đáp án. Thuộc để nhận ra nhanh.

| Nhóm | Các lựa chọn | `[G]` |
|---|---|---|
| Deployment surface | Anthropic API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry | 1.6 |
| Agent runtime | Messages API loop, Agent SDK tự host hoặc Claude Code headless, Claude Managed Agents | 1.6 |
| Kiến trúc | workflow, agentic, augmented-LLM, Skills-based | 1.3 |
| Kỹ thuật prompt | zero-shot, few-shot, prompted reasoning vs native thinking, structured output | 2.3 |
| Vòng đời context | context editing, memory tool, compaction | 2.6 |
| Đổi cấu hình hiệu năng | retrieval depth, model tier, caching, call pattern | 3.3 |
| Kiến trúc truy xuất | pre-built RAG pipeline, agentic search with tools, full-corpus context (+ contextual retrieval, fallback) | 3.5 |
| Kết nối | MCP, direct API / CLI, agent-to-agent handoff | 3.6 |
| Độ tin cậy | rate-limit handling, retry + backoff, idempotency (tool có tác dụng phụ), fallback routing | 3.8 |
| Chiều metric eval | accuracy, groundedness, latency, cost, safety, security | 4.1 |
| Quyết định cần eval | model change, prompt change, release gate | 4.2 |
| Bias của judge | position, verbosity, self-preference, judge drift | 4.3 |
| Nguyên nhân gốc | prompt failure, retrieval failure, hallucination, tool / subagent error, model mismatch | 4.5 |
| Chuyển model | pin, re-tune prompts, re-baseline evaluations, defer | 4.7 |
| Nguồn injection | retrieved documents, tool results, MCP server responses, third-party Skills | 5.2 |
| Nhóm rủi ro | attack surface, failure modes, token / quota exhaustion, dependency / supply-chain | 5.3 |
| Control tuân thủ | data residency + deployment surface, retention + zero-data-retention, PII detection + redaction, audit logging, tenant isolation | 5.5 |
| Nguồn bias | data bias, prompt-framing bias, evaluation-design bias | 5.6 |
| Nội dung plugin | skills, hooks, subagents, commands, MCP configuration (+ marketplace, managed settings) | 7.1 |
| Permission mode | default, acceptEdits, plan, auto, dontAsk, bypassPermissions | 7.2 |

---

## 7. 3 câu mẫu trong guide - bài học rút ra

Đề đầy đủ xem mục 7 của PDF. Cả 3 câu: tình huống dài, 4 lựa chọn, 1 đáp án.

| Mẫu | Tình huống (ngắn) | Đáp án => vì sao | Bẫy |
|---|---|---|---|
| 1 `[G 1.6]` | Công ty tài chính: dữ liệu **phải ở trong cloud của họ** (đã có chứng nhận residency) + muốn tính năng mới sớm + muốn Anthropic host agent loop | Chạy qua **surface marketplace của cloud đó**. Residency là ràng buộc **cứng** => chấp nhận **tính năng về chậm** + tự lo agent runtime và session state | **ZDR** = giữ dữ liệu bao lâu, **không phải** xử lý ở đâu => không giải quyết residency. Đáp án "đáp ứng cả 3, không cần trade-off" => loại |
| 2 `[G 3.8]` | Agent gọi tool thanh toán; rate limit => client retry + backoff; request timeout **sau khi** tool đã chạy => nhân viên được hoàn tiền **2 lần** | Thêm **idempotency key**: tool gặp lại key thì trả kết quả cũ, không chạy lại | Tăng timeout / giảm retry chỉ **giảm tần suất**, lỗi vẫn còn. Batch không hợp với tác vụ đồng bộ có tác dụng phụ. Thêm câu vào prompt = không phải guard cứng, retry nằm ở client nên model không thấy |
| 3 `[G 5.4]` | Agent 6 bước, gate người duyệt **trước mọi tool** => chờ hàng giờ. Có 1 bước đổi gói cước **tính tiền ngay** | **Chỉ gate bước tính tiền** (không đảo ngược). Email: giới hạn bằng code (chỉ gửi địa chỉ có sẵn). Sửa liên hệ: đảo ngược được nhờ audit log | Bỏ hết gate, xem log sau => không chặn được bước tính tiền. Gate ở bản kế hoạch => vẫn chậm + chạy thật có thể lệch kế hoạch. **Ngưỡng confidence model tự báo** => không phải control cho bước không đảo ngược |

**Luật rút ra** (giống CCAR-F): ràng buộc cứng (luật, residency, tiền) quyết định kiến trúc. **Control cứng bằng code > câu dặn trong prompt.** Đáp án "không cần trade-off" thường sai. Gate đặt theo **đảo ngược được không + rủi ro cao không**.

---

## 8. Theo dõi điểm

Ghi % đúng từng domain. Mục tiêu trước khi đặt lịch: mock >= 80%, không domain nào < 65%. (Phiếu điểm thật cũng ghi % từng domain.)

| D | Diagnostic | Drill | Mock 1 | Mock 2 | Mock 3 |
|---|---|---|---|---|---|
| D1 | | | | | |
| D2 | | | | | |
| D3 | | | | | |
| D4 | | | | | |
| D5 | | | | | |
| D6 | | | | | |
| D7 | | | | | |
| **Tổng** | | | | | |

---

## 9. Nguồn

| # | Nguồn | Giá | Ghi chú |
|---|---|---|---|
| 1 | **Exam Guide CCAR-P v1.1** ([Partner Academy - trang CCAR-P](https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification)) | free (partner) | **Nguồn chuẩn.** Đã tải 2026-12-06 (mục đầu file). Mâu thuẫn với nguồn khác => tin guide. Guide cũng ghi: **guide CCAR-F** là kiến thức mặc định |
| 2 | Practice test chính thức trên Partner Academy | ? | Guide v1.1 không nhắc. Chưa kiểm |
| 3 | Site học tiếng Việt (CCAR-F mục 9 #6) | bài học free, không cần đăng nhập | **39 bài v1.1** = 39 skill guide, cùng thứ tự (đối chiếu docs 23/11/2026) + **bài ôn nhanh v1.1** (bảng format, trọng số, bẫy đề, bảng "trong đề chọn gì", bảng tên trong đề vs tên hiện nay). ⚠️ Site còn mục bài cũ (38 bài, bản trước 07/12) => **chọn mục v1.1**. Bộ đề trả phí 159 câu (370.000đ, 3 tháng) **còn theo bản cũ** (kiểm 2026-12-06) => **chưa mua**, chờ bản v1.1. Thử free 10 câu. Không phải của Anthropic |
| 4 | Bộ sampler free (CCAR-F mục 9 #2) | free | Có bộ CCAR-P 20 câu => dùng làm diagnostic. Có thể còn theo bản cũ |
| 5 | Khóa luyện đề trên nền tảng khóa học online (CCAR-F mục 9 #5) | trả phí | Nhiều bộ CCAR-P. Chỉ chọn bộ ghi **v1.1 / 70 câu / từ 07/12/2026**, rating cao |
| 6 | Docs Anthropic | free | Guide khuyên đọc: Claude Developer Platform, Agent Skills, Claude Code + Agent SDK, Claude Managed Agents, MCP, khác biệt tính năng + xử lý dữ liệu giữa Anthropic API / Bedrock / Vertex AI / Foundry |
| 7 | Claude | - | Artifact **"CCAR-P Diagnostic Quiz"** (39 câu tình huống mới, 6 câu chọn 2, có giải thích + bẫy; 2026-12-07). Sau đó: note theo domain, drill kiểu đề có artifact, danh sách sai, cheatsheet |

⚠️ **Tránh "dump"**: site ghi "real exam questions" = vi phạm NDA (guide mục 12) => có thể bị hủy kết quả + thu hồi chứng chỉ + cấm thi (guide mục 11). Như CCAR-F.
⚠️ Nguồn ngoài có thể sai đáp án / lời giải thích. Mâu thuẫn => tin guide v1.1.

---

## 10. Giả định cần kiểm lại

- ~8-10 giờ / tuần, thi khoảng giữa tháng 1/2027.
- Voucher free: guide chỉ ghi "partner discount" + "phí tính cho mỗi lần thi" => hỏi công ty.
- Bảng nối skill với note CCAR-F (mục 5): Claude nối theo mô tả skill, chưa đọc nội dung từng bài trên site.
- Nội dung bài trên site học tiếng Việt: chưa đối chiếu với docs Anthropic. Với CCAR-F, bài của site khớp guide khá sát.
