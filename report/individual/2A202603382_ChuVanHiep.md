# Báo cáo cá nhân · Day26 Release gate — ChuVanHiep-2A202603382

## 1. Thông tin

- **Họ tên:** Chử Văn Hiệp
- **MSSV (trùng `student.yaml`):** `2A202603382`
- **Email:** 26ai.hiepcv@vinuni.edu.vn
- **Link repository:** https://github.com/hiepchuvanpc/K5-Track2-DAY26-ChuVanHiep-2A202603382-LLMOps-AgentOps-Release-Observability
- **Dataset version (in ra khi chạy `eval`):** `ds-0c9a4e64b0` (main), `ds-5cc8fbb440` (peak)
- **Hệ điều hành / Python:** Windows / Python 3.13.12 (`.venv`)

## 2. CP1 — Trace agent ADK

- **Trạng thái & Code:** Đã hoàn thiện đầy đủ TODO 2 → TODO 7 trong `src/part1_adk_tracing.py`:
  - TODO 2: `GoogleADKInstrumentor().instrument()`
  - TODO 3: `hello_agent` gọi tool `say_hello`
  - TODO 4: `trace_name = "hello-agent-request"`, `tags = ["google-adk", "cookbook"]`, `metadata = {"example": "named-trace"}`
  - TODO 5: `researcher` lưu `output_key="research_notes"`, `writer` đọc `{research_notes}`, nối `Workflow(edges=[("START", researcher), (researcher, writer)])`
  - TODO 6–7: `predefined_trace_id = Langfuse.create_trace_id()` và `langfuse.create_score(trace_id=predefined_trace_id, name="user-feedback", value=1, data_type="NUMERIC", comment="The answer was helpful.")`
- **Kết quả chạy `python src/part1_adk_tracing.py`:** Thành công cả 4 ví dụ và gửi trace lên Langfuse:
  - Tổng quan 4 trace: [cp1_all_4_traces_overview.png](../../submission/evidence/cp1_all_4_traces_overview.png)
  - **Example 1** (`hello_agent` gọi tool `say_hello` → output `"Hello Langfuse 👋"`, 330 tokens): `trace_id = f9d866394988e9a6060b66799fb8...` — [cp1_ex1_tool_call.png](../../submission/evidence/cp1_ex1_tool_call.png)
  - **Example 2** (`hello-agent-request`, tags `["google-adk", "cookbook"]`, metadata `{"example": "named-trace"}`, 299 tokens): `trace_id = 216abad3abfdeaec08cccc0546977...` — [cp1_ex2_named_trace.png](../../submission/evidence/cp1_ex2_named_trace.png)
  - **Example 3** (`research-pipeline`: `agent_run [researcher]` → `agent_run [writer]` qua session state `{research_notes}`, 1k tokens): `trace_id = 7ac1750f870cae4075d46ef9db145...` — [cp1_ex3_research_pipeline.png](../../submission/evidence/cp1_ex3_research_pipeline.png)
  - **Example 4** (`adk-request`, score `user-feedback = 1.00`, `NUMERIC`, comment `"The answer was helpful."`, 235 tokens): `trace_id = 3320baae4bef486a2ce193a2346617eb` — [cp1_ex4_scored_trace.png](../../submission/evidence/cp1_ex4_scored_trace.png)
- **Vì sao Example 2 phải dùng `run_async()`:**
  - `propagate_attributes(...)` của Langfuse sử dụng `contextvars` của OpenTelemetry để gắn `trace_name`, `tags`, `metadata` vào current context của coroutine/thread hiện tại.
  - `runner.run()` là hàm đồng bộ (sync wrapper) chạy event loop ở một thread nền riêng biệt (`threading.Thread`), làm **đứt gãy OTel context** khiến các span tạo bên trong không thừa kế được attributes từ `propagate_attributes(...)`.
  - Khi dùng `async for event in runner.run_async(...)` ngay trong cùng coroutine/event loop với `with propagate_attributes(...)`, `contextvars` được truyền trọn vẹn xuống các span ADK/LLM/tool, nên trace nhận đúng tên `hello-agent-request`, tags và metadata.

## 3. CP2 — Release unit và baseline

- **Digest của v1:** `sha256:417e8368e80dc27a` (version label trên Langfuse: `v1-417e8368`, ảnh lọc theo version: [cp2_v1_filter_version.png](../../submission/evidence/cp2_v1_filter_version.png))
- **Trường nào nằm trong digest, trường nào không, vì sao:**
  - **Nằm trong digest (`PINNED_FIELDS`):** `model`, `params`, `prompt`, `tools` — đây là 4 thành phần trực tiếp quyết định hành vi, độ chính xác, chi phí và độ trễ của trợ lý AI. Mọi thay đổi ở bất kỳ trường nào trong nhóm này (kể cả thay đổi thứ tự key lồng nhau đã được chuẩn hóa bằng `json.dumps(..., sort_keys=True)`) đều tạo ra một release unit mới.
  - **Không nằm trong digest:** `name`, `description`, `commit_message` — đây là metadata mô tả phục vụ con người đọc/tra cứu, không làm thay đổi hành vi runtime của model.
- **Metric baseline v1** (report `submission/reports/eval-v1-417e8368.json`, `run_id: eval-main-f2ed0f56`, dataset `ds-0c9a4e64b0`):
  - `n = 20`, `scored = 20`, `judge_coverage = 100.0%`
  - `score = 76.7%` (`category_acc = 85.0%`, `priority_acc = 70.0%`, `escalate_acc = 75.0%`)
  - `json_valid_rate = 100.0%`, `tool_error_rate = 0.0%`
  - `p95_latency_ms = 1073.6 ms`, `cost_per_item_usd = $0.000064`
- **Field yếu nhất và 2 trace minh họa:**
  - Field yếu nhất là **`priority` (70.0% — sai 6/20 ticket)**, do prompt `v1.yaml` chỉ liệt kê `P1, P2, P3` mà không có tiêu chí phân loại cụ thể.
  - **Trace 1 — Ticket `T027`** (`trace_id: f4d9710e60e0007e822fb96939318b36`, ảnh: [cp2_trace_T027.png](../../submission/evidence/cp2_trace_T027.png)): Nội dung *"Làm sao để đổi số điện thoại trên tài khoản LogiX của tôi?"* — đây là câu hỏi hỗ trợ tài khoản thông thường (`P3`), nhưng v1 phân loại sai thành `priority: "P1"`.
  - **Trace 2 — Ticket `T053`** (`trace_id: 69daf505a6e585175aeb7300c1eb8d4f`, ảnh: [cp2_trace_T053.png](../../submission/evidence/cp2_trace_T053.png)): Nội dung *"Tôi chờ đơn LX471649 (tủ lạnh mini) đã quá hạn 8 ngày..."* — đơn giá trị cao trễ nghiêm trọng (`P1`), nhưng v1 phân loại sai thành `priority: "P2"`.
  - *(Thêm minh họa: Ticket `T002`, `trace_id: d33487b499233559b66e717e03e9e655`, đơn sai số nhà bị giữ ở kho nhưng v1 gán sai `priority: "P3"`.)*
- **Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng:**
  - CLI (`_production_bundle` trong `src/run.py`) tính lại digest của file trên đĩa, phát hiện khác với `sha256:417e8368e80dc27a` lưu trong `release/registry.json` và lập tức dừng chạy kèm thông báo lỗi version bất biến.
  - Cơ chế này bắt buộc phải có vì version trong registry là **bất biến (immutable)**: nếu cho phép sửa đè file của v1, nhãn `production -> v1` sẽ không còn đảm bảo chạy đúng cấu hình đã được eval, và khi cần rollback về v1 ta sẽ không khôi phục được trạng thái cũ.

## 4. CP3 — Eval gate

- **Lần INCONCLUSIVE:**
  - Lệnh:
    ```powershell
    python src/run.py eval --bundle release/bundles/v1.yaml --limit 10 --out submission/reports/eval-v1-limit10.json
    python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-limit10.json
    ```
  - Kết quả: `GATE (gate-v1): INCONCLUSIVE` (exit code `2`), log lưu tại `submission/evidence/cp3_gate_inconclusive.txt`.
  - Lý do: `candidate n=10 < min_samples=15`. Dù điểm candidate trên 10 mẫu là `80.0%` (cao hơn baseline `76.7%`), gate vẫn từ chối PASS vì không đủ cỡ mẫu tối thiểu.
- **Lần thử với bundle `scratch/v1-temp.yaml`:**
  - Thay đổi: sao chép `v1.yaml` sang `scratch/v1-temp.yaml`, tăng `temperature: 0.2 -> 0.9` (digest `sha256:a20cae0b039ee835`, report `submission/reports/eval-v1-temp-a20cae0b.json`).
  - Lệnh:
    ```powershell
    python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-temp-a20cae0b.json
    ```
  - Kết quả: `GATE (gate-v1): FAIL` (exit code `1`), log lưu tại `submission/evidence/cp3_gate_scratch_temp.txt`.
  - Chi tiết 5 check: `json_valid_rate = 1.0000 >= 0.95` (OK), `tool_error_rate = 0.0000 <= 0.05` (OK), **`score_drop = 0.1333 <= 0.02` (FAIL — score tụt từ 76.7% xuống 63.3%)**, `p95_latency_ratio = 1.0056 <= 1.3` (OK), `cost_ratio = 1.0000 <= 2.0` (OK).
- **INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS:**
  - `FAIL` nghĩa là đã có **đủ bằng chứng** và bằng chứng cho thấy candidate vi phạm ít nhất một tiêu chí chất lượng/chi phí/độ trễ.
  - `INCONCLUSIVE` nghĩa là **chưa đủ bằng chứng** (thiếu mẫu, judge chấm chưa đủ coverage, thiếu metric hoặc baseline chia cho 0) nên không thể kết luận candidate tốt hay xấu.
  - Không được coi `INCONCLUSIVE` là `PASS` (fail-closed) vì nếu hệ thống eval bị lỗi/timeout hoặc chỉ chạy trên vài mẫu dễ mà vẫn cho qua thì bản lỗi sẽ lọt lên production.
- **Vì sao `score_drop` so với baseline:**
  - Nếu chỉ dùng ngưỡng tuyệt đối (ví dụ `score >= 0.70`), khi production đang ở mức `0.90` mà bản mới tụt xuống `0.80` (regression 10 điểm %) thì ngưỡng tuyệt đối vẫn cho PASS. So sánh tương đối (`baseline.score - candidate.score <= 0.02`) đảm bảo mọi bản phát hành mới không làm thụt lùi chất lượng hiện có của production.

## 5. CP4 — Candidate và phát hành

- **Bạn sửa gì trong `release/bundles/v2.yaml` (`sha256:00d04e644b7085c0`), nhắm vào điểm yếu nào ở CP2:**
  - Nhắm trực tiếp vào 2 field yếu nhất ở CP2 là `priority` (70.0%) và `escalate` (75.0%), vẫn giữ nguyên `model: logix-mini` và tool `lookup_order`.
  - Bổ sung định nghĩa rõ ràng cho từng mức `P1 / P2 / P3`, luật gán `escalate = true/false`, 1 ví dụ minh họa ngắn gọn (few-shot), và giảm `temperature` từ `0.2` xuống `0.1`.
- **Metric v1 → v2** (từ `rel-496a388d42-baseline.json` và `rel-496a388d42-candidate.json`):

| Metric | v1 (`sha256:417e8368e80dc27a`) | v2 (`sha256:00d04e644b7085c0`) | Thay đổi |
|---|---:|---:|---:|
| `score` | 76.7% | **90.0%** | **+13.3%** (`score_drop = -0.1333`) |
| `category / priority / escalate` | 85.0% / 70.0% / 75.0% | **85.0% / 95.0% / 90.0%** | cat +0%, **pri +25.0%**, **esc +15.0%** |
| `json_valid / tool_err` | 100.0% / 0.0% | 100.0% / 0.0% | Không đổi |
| `p95 latency` | 1073.6 ms | 1135.6 ms | +5.8% (`ratio = 1.0577 <= 1.3`) |
| `cost / item` | `$0.000064` | `$0.000087` | +35.9% (`ratio = 1.3594 <= 2.0`) |

- **Đánh đổi cost/latency so với giới hạn trong policy:**
  - Prompt dài hơn làm input token tăng → `cost_per_item_usd` tăng 35.9% (`cost_ratio = 1.3594`, vẫn thấp hơn nhiều so với trần `2.0` của `gate-v1`), và `p95_latency_ms` tăng 62 ms (`p95_latency_ratio = 1.0577`, thấp hơn nhiều so với trần `1.3`). Đánh đổi rất hợp lý để đổi lấy +25% độ chính xác `priority` và +13.3% điểm tổng.
- **Release `paused` (judge-timeout) và `promoted`:**
  - **PAUSED:** `release_id = rel-c51a3f4b8f` (`--judge-timeout 0.3`, `judge_coverage = 85.0% < 90%` → `INCONCLUSIVE`, production giữ nguyên `v1`). Evidence: `submission/reports/rel-c51a3f4b8f-{baseline,candidate,gate}.json`.
  - **PROMOTED:** `release_id = rel-496a388d42` (`PASS` đủ 5/5 check → `promoted`, production chuyển sang `v2`). Evidence: `submission/reports/rel-496a388d42-{baseline,candidate,gate}.json`.
- **Link PR có check `eval-gate` xanh:** https://github.com/hiepchuvanpc/K5-Track2-DAY26-ChuVanHiep-2A202603382-LLMOps-AgentOps-Release-Observability/pull/3 (`eval-gate / gate` Successful in 8s — ảnh: [cp4_pr_v2_green.png](../../submission/evidence/cp4_pr_v2_green.png))
- **So sánh trace v1 và v2 trên cùng một ticket (`T002` — đơn `LX887507` ghi sai số nhà):**
  - **v1** (`version = v1-417e8368`, `trace_id = e53d8e31a8b803ff79a10147ccbbe9d6`, ảnh: [cp4_v1_T002.png](../../submission/evidence/cp4_v1_T002.png)): trả `priority: "P3"` (**sai**), `latency = 1007.6 ms`, `cost = $0.0000645`.
  - **v2** (`version = cand-00d04e64`, `trace_id = 4936e73765d909396ecabae4df575c4e`, ảnh: [cp4_v2_T002.png](../../submission/evidence/cp4_v2_T002.png)): trả `priority: "P2"` (**đúng cả 3 trường** `category/priority/escalate`), `latency = 1069.6 ms`, `cost = $0.00008775`.

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline (UTC, từ `release/audit_log.jsonl`):**
  1. `2026-12-12T08:47:25+00:00` — `rel-496a388d42`: `v2` đang chạy ổn định trên production (`logix-mini`, p95 1136 ms, cost `$0.000087/item`).
  2. `2026-12-12T08:48:49+00:00` — `rel-1871340feb`: Đồng nghiệp đẩy hotfix `release/bundles/v3-hotfix.yaml` (`sha256:dd5a845adb1652e7`, *"Nâng model để tăng chất lượng phân loại"*). Eval gate trả `FAIL` và **BLOCKED** bản v3 (production giữ nguyên `v2`).
  3. `2026-12-12T08:49:34+00:00` — `rel-3e518ba1ea`: Bị ép phát hành khẩn cấp bằng `--override emergency-promotion-v1 --ticket INC-2026-001` → **OVERRIDE-PROMOTED**, production chuyển sang `v3`.
  4. `2026-12-12T08:50:12+00:00` — Chạy `eval --label production` (`eval-v3-hotfix-dd5a845a.json`) xác nhận production đang chịu độ trễ p95 `1986 ms` và chi phí `$0.001456/item`.
  5. `2026-12-12T08:50:40+00:00` — `rel-3d3a8acbbe`: Thực hiện **ROLLBACK** về `v2` (`--ticket INC-2026-001`) → `ROLLED-BACK`, production khôi phục về `v2`.
- **Thay đổi trong hotfix (`diff` với v2):**
  - Trường pinned khác nhau duy nhất: `model`: `"logix-mini"` → `"logix-pro"`.
- **Nguyên nhân gốc và chuỗi bằng chứng:**
  - **Trường bị đổi:** `model` đổi từ `logix-mini` sang `logix-pro` (có `base_ms` 950 vs 350 và giá token input/output đắt gấp ~16.7 lần).
  - **Biểu hiện trong trace Langfuse (`version = cand-dd5a845a`, report `rel-1871340feb-candidate.json`):**
    - Trace 1 — Ticket `T002` (`trace_id: 8ebe2b8e2f9575d87a84527b9a62bc55`, ảnh: [cp5_trace_v3_T002.png](../../submission/evidence/cp5_trace_v3_T002.png)): `model = logix-pro`, `latency = 1925.2 ms` (tăng +80% so với v2 là 1069.6 ms), `cost = $0.0014625` (gấp **16.67x** so với v2 là `$0.00008775`).
    - Trace 2 — Ticket `T010` (`trace_id: e55c9a2a86b2c63fcf59f04fe4ab3a31`, ảnh: [cp5_trace_v3_T010.png](../../submission/evidence/cp5_trace_v3_T010.png)): `model = logix-pro`, `latency = 1997.5 ms` (so với v2 là 1146.5 ms), `cost = $0.001460` (gấp **16.67x** so với v2 là `$0.0000876`).
  - **Check gate hỏng (`rel-1871340feb-gate.json`):**
    - `p95_latency_ratio = 1.7489` không đạt yêu cầu `<= 1.3` (`1986.0 ms / 1135.6 ms`).
    - `cost_ratio = 16.7356` không đạt yêu cầu `<= 2.0` (`$0.001456 / $0.000087`).
- **Nếu policy chỉ có ngưỡng tuyệt đối, lỗi này có bị bắt không?**
  - **KHÔNG.** Trên bộ ticket của mình, `v3-hotfix` đạt `json_valid_rate = 100.0% >= 95%`, `tool_error_rate = 0.0% <= 5%`, và thậm chí `score = 98.3%` (cao hơn v2 là `90.0%`). Nếu policy chỉ kiểm ngưỡng chất lượng tuyệt đối mà không có check tương đối về `p95_latency_ratio` và `cost_ratio` so với baseline, bản hotfix làm đội chi phí **16.7 lần** và tăng độ trễ p95 gần **1.75 lần** này sẽ lọt thẳng lên production.
- **Override:**
  - `reason`: `"Sales yeu cau phat hanh khan cap hotfix trong dem"`, `ticket`: `"INC-2026-001"`.
  - **Cách kiểm soát override:** Chỉ cho phép các tên override định nghĩa sẵn trong `allowed_overrides`; bắt buộc có `reason` + mã sự cố `ticket`; bắt buộc ghi append-only audit log; yêu cầu phê duyệt 2 người (on-call + tech lead) và tự động đặt TTL (ví dụ tự cảnh báo/rollback sau 2–4 giờ nếu vượt ngân sách chi phí).
- **Rollback:**
  - Lệnh: `python src/run.py rollback --to-version 2 --reason "Cost tang 16.7x va p95 latency tang 1.75x sau override v3-hotfix" --ticket INC-2026-001`.
  - Thời gian thực hiện: **~2.59 giây** (`2590 ms`, gồm thời gian khởi động CLI và cập nhật nhãn sang Langfuse).
  - Nhanh hơn rollback code vì chỉ **dời con trỏ nhãn `production` từ `v3` về `v2`** (version bất biến đã có sẵn trong registry), không cần build lại image, chạy lại CI/CD hay redeploy hạ tầng.
- **Phòng ngừa:**
  - Bật branch protection bắt buộc `eval-gate` xanh trên GitHub mới được merge; giới hạn quyền thay đổi trường `model` (hoặc đặt cảnh báo budget alert theo giờ trên Langfuse); áp dụng canary rollout (5% → 25% → 50%) với auto-abort khi p95 hoặc cost vượt ngưỡng.
- **Link PR có check `eval-gate` đỏ:** https://github.com/hiepchuvanpc/K5-Track2-DAY26-ChuVanHiep-2A202603382-LLMOps-AgentOps-Release-Observability/pull/4 (`eval-gate / gate` Failing after 8s, không merge — ảnh: [cp5_pr_v3_red.png](../../submission/evidence/cp5_pr_v3_red.png))

## 7. Bonus

- **B1 — Canary (`src/lab/canary.py` & `tests/test_my_canary.py`):**
  - Đã cài `StickyRouter.assign` và `StickyRouter.abort`, viết 3 unit test trong `tests/test_my_canary.py`:
    1. `test_sticky_assignment_survives_percent_increase`: kiểm tra các session có `5 <= bucket < 50` đã được gán `stable` ở mức 5% **không** bị nhảy sang `canary` khi nâng tỉ lệ lên 25% và 50% (test này sẽ fail ngay nếu `assign` bốc thăm lại ở mỗi lượt).
    2. `test_sticky_assignment_survives_percent_decrease`: kiểm tra session đang ở `canary` không bị nhảy về `stable` khi hạ tỉ lệ từ 50% xuống 5%.
    3. `test_abort_drains_canary_and_routes_new_sessions_to_stable`: kiểm tra `abort()` đặt `aborted=True`, `canary_percent=0`, trả đúng danh sách session canary đang mở (sắp xếp tăng dần), giữ nguyên cohort của session cũ đến khi `end_session`, và đưa mọi session mới về `stable`.
  - **Vì sao hash ổn định theo `session_id` vẫn chưa đủ:** Hash chỉ đảm bảo `bucket(session_id)` cố định (ví dụ `bucket = 18`). Nếu mỗi lượt tin nhắn đều so sánh lại `bucket < canary_percent`, thì khi tăng canary từ 5% (`18 < 5` → `stable`) lên 25% (`18 < 25` → `canary`), cùng một hội thoại đang mở sẽ bị đổi bundle giữa chừng, gây mâu thuẫn ngữ cảnh và làm sai lệch dữ liệu đo A/B. Do đó bắt buộc phải lưu assignment theo `session_id` trong suốt vòng đời session.
- **B2 — Drift (`src/lab/drift.py`):**
  - Log `python src/run.py drift` (lưu tại `submission/evidence/b2_drift.txt`):
    - `giao_tre`: 40.0% (thường) → **57.5%** (cao điểm)
    - `hang_hong`: 15.0% → **5.0%**
    - `sai_dia_chi`: 15.0% → 17.5%
    - `hoan_tien`: 15.0% → 10.0%
    - `khac`: 15.0% → 10.0%
    - **`PSI = 0.2178 -> drift`** (vượt ngưỡng `0.2`).
  - Kết quả `eval --label production --dataset peak` (report `submission/reports/eval-v2-peak-00d04e64.json`, dataset `ds-5cc8fbb440`):
    - Bundle `v2` (`sha256:00d04e644b7085c0`) **không hề thay đổi**, nhưng metric thay đổi: `score` `90.0% -> 91.7%`, **`priority_acc` giảm từ `95.0% -> 90.0%`**, `escalate_acc` `90.0% -> 100.0%`, `p95` `1136 ms -> 1138 ms`, `cost/item` `$0.000087 -> $0.000088`.
  - **Đề xuất ngưỡng cảnh báo tránh báo động giả:** Dùng cửa sổ trượt theo ngày/tuần (tối thiểu `n >= 200` ticket mới tính PSI để tránh nhiễu mẫu nhỏ); cảnh báo mức `watch` (Slack info) khi `0.1 <= PSI <= 0.2` kéo dài ≥ 2 chu kỳ liên tiếp, và chỉ bắn cảnh báo `drift` (cần kiểm tra/re-eval) khi `PSI > 0.2` kèm biến động metric thành phần (như `priority_acc` giảm hoặc `tool_error_rate` tăng).

## 8. Khó khăn và cách xử lý

- **Lỗi `401 UNAUTHENTICATED` từ Gemini API ở CP1:** Khi chạy `python src/part1_adk_tracing.py`, Langfuse xác thực thành công nhưng Gemini API trả về `401 UNAUTHENTICATED (ACCESS_TOKEN_TYPE_UNSUPPORTED)` đồng thời `python-dotenv` cảnh báo cú pháp ở các dòng 17–20 của `.env`. Nguyên nhân do định dạng `GOOGLE_API_KEY` trong `.env`. Cách xử lý: tách biệt phần CP2–CP5 & Bonus (chạy với mock LLM + Langfuse độc lập), đồng thời cập nhật lại `GOOGLE_API_KEY` chuẩn 1 dòng từ Google AI Studio để chạy lại CP1.
- **Tạo môi trường `.venv` với Python 3.13:** Cài toàn bộ `google-adk`, `langfuse`, `openinference-instrumentation-google-adk` vào `.venv` riêng trong repo để không xung đột môi trường hệ thống.

## 9. Tự đánh giá

- **Điểm tự chấm theo `RUBRIC.md`:**
  - C1 (CP1): 10/10
  - C2 (CP2): 15/15
  - C3 (CP3): 25/25
  - C4 (CP4): 20/20
  - C5 (CP5): 20/20
  - C6 (Báo cáo & nộp bài): 10/10
  - Bonus B1: 5/5 | Bonus B2: 5/5
- **Điều học được nhiều nhất:** Hiểu rõ sự khác biệt giữa *version bất biến* và *nhãn production di động*, vì sao `INCONCLUSIVE` không bao giờ được coi là `PASS`, và giá trị thực tế của các check tương đối (`cost_ratio`, `p95_latency_ratio`, `score_drop`) khi bắt lỗi hotfix đổi model mà ngưỡng tuyệt đối bỏ sót.

## 10. Tài liệu tham khảo

- Tài liệu bài giảng & đề bài Day26 (`README.md`, `CHECKPOINTS.md`, `RUBRIC.md`, `RULES.md`).
- Langfuse Cookbook: *Observability for Google ADK*.
- **Công cụ AI đã dùng:** Antigravity — hỗ trợ đọc yêu cầu đề bài, cài đặt code các hàm TODO (`part1_adk_tracing.py`, `bundle.py`, `gate.py`, `release.py`, `canary.py`, `drift.py`).
