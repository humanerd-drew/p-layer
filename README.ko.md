# p-layer

[![PyPI version](https://img.shields.io/pypi/v/p-layers?color=blue)](https://pypi.org/project/p-layers/)
[![Python](https://img.shields.io/pypi/pyversions/p-layers)](https://pypi.org/project/p-layers/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-205%20passed-green)](tests/)

**프롬프트 부탁이 아니라 코드로 쓰기 규칙을 강제하는 AI 에이전트용 영속 메모리.**

🌏 [English (README.md)](README.md)

`p-layer`(`pip install p-layers`)는 외부 런타임 의존성이 전혀 없는(**zero-dependency**) 로컬 퍼스트 에이전트 메모리 저장소이자 `stdio` MCP 서버, 그리고 읽기 전용 2D/3D 메모리 그래프 UI입니다. 모든 기억은 `P0`–`P6` 거버넌스 레이어에 소속되어 쓰기 시점에 호출자 권한을 검증받으며, 삭제 대신 대체(`superseded_by`)로 이력을 보존하고, 모든 변경과 거부 시도를 감사 로그에 남깁니다. SQLite FTS5와 버전 관리되는 임베딩을 RRF로 결합하며 PostgreSQL(`PgStore`)과 동일한 동작을 보장합니다.

<p align="center">
  <img src="examples/p-layer-demo.gif" width="860" alt="p-layer ui — 3D/2D 거버넌스 메모리 그래프, 실시간 SSE 쓰기 거부 감사 로그, 노드 인스펙터">
</p>

*실제 `p-layer ui` 실행 화면 캡처(`127.0.0.1` · `?mode=ro` 읽기 전용, 합성 데모 DB): `P0`–`P6` 및 온톨로지 그래프 3D 회전, MCP 호출자(`tool:p_layer`)의 `P0` 쓰기 시도를 차단하는 실시간 SSE `DENIED` 알림, 노드 출처·권한 인스펙터, `2D Map` 전환 및 실시간 필터링.*

---

## 왜 p-layer인가?

에이전트에게 장기 기억을 붙이는 것 자체는 어렵지 않습니다. 진짜 어려운 것은 **세션이 1,000번 쌓인 뒤에도 그 기억을 믿을 수 있게 유지하는 일**입니다. 통제 없는 에이전트 메모리는 보통 세 가지 방식으로 망가집니다.

1. **평평한 권한 구조.** 코딩 세션 중 나온 임시 메모와 시스템 보안 규칙이 똑같은 층위에 섞입니다.
2. **프롬프트에만 의존하는 규칙.** "정책은 덮어쓰지 마라"는 문장을 마크다운에 적어두지만, 정작 그 파일을 수정할 수 있는 주체가 에이전트 자신입니다.
3. **추적 없는 덮어쓰기와 비대화.** 기존 사실이 이유 없이 삭제·수정되고, 원시 로그가 쌓여 정작 필요한 결정이 묻힙니다.

`p-layer`는 **검색보다 거버넌스를 먼저** 세웁니다.

| 핵심 기능 | 코드 수준의 보장 방식 |
|---|---|
| **레이어별 ACL (`P0`–`P6`)** | `remember`, `update`, `forget`, `snapshot_rollback` 호출마다 원 작성자가 아닌 *호출자(`who`)*를 `LAYER_WRITERS`와 대조합니다. 허용되지 않은 쓰기는 `WriteDenied`를 발생시키고 `audit_log`에 `denied=1`을 기록합니다. |
| **삭제 없는 대체(Supersede)** | `forget`과 `update`는 행을 지우지 않고 `superseded_by`를 연결합니다. 검색에서는 빠지지만 전체 변경 계보는 그대로 남습니다. |
| **하이브리드 회상 + 가산 리랭크** | 독립 FTS5(질의 구문 정제 + 한국어/CJK 부분일치·조사 어간 추출 보완)와 버전 관리 임베딩(`OllamaEmbedder` 또는 오프라인 `HashEmbedder`)을 RRF로 합친 뒤, confidence·최신성·TTL 가산 보정을 얹습니다. |
| **타입 제약 온톨로지 & RCA** | `caused`, `fixed_by`, `depends_on`, `implements` 등 11종 관계 타입의 출처/대상 제약을 검증하고, 사이클에 안전한 `explore` / `trace` / `rca` / `closure`를 제공합니다. |
| **읽기 전용 2D/3D 웹 UI (`p-layer ui`)** | 루프백 전용 HTTP + SSE 서버(`?mode=ro` + `PRAGMA query_only=ON`)로 레이어 분포, 온톨로지 연결, 실시간 `DENIED` 감사 이벤트를 확인합니다. |
| **SQLite + PostgreSQL 패리티** | 단일 파일 `Store`와 공유 DB `PgStore`(`pg_trgm` + 선택적 `pgvector`)를 공통 패리티 테스트 스위트로 검증합니다. |

---

## 2분 빠른 시작

```bash
pip install p-layers

# 1. 단일 SQLite 파일 저장소 초기화 (별도 DB 서버 불필요)
p-layer --db ~/.p_layer/memory.db --embed hash init

# 2. 기본 쓰기 레이어(P5)에 결정 기록
p-layer --db ~/.p_layer/memory.db --embed hash remember \
  "결제 연동 구조를 기존 Stripe 브리지에서 PortOne v2로 전환" \
  --type decision --source architecture-adr
# -> ✓ saved #1 (decision, P5)

# 3. 출처와 함께 회상 (--why로 출처·세션·생성 시각 확인)
p-layer --db ~/.p_layer/memory.db --embed hash recall "결제 전환" --why
# -> [0.017] (decision, P5) 결제 연동 구조를... | source=architecture-adr session=none created=...

# 4. 세션 시작용 컨텍스트 조합 (규칙 우선 + 현재 작업 관련 기억을 예산 내 조립)
p-layer --db ~/.p_layer/memory.db --embed hash context "PortOne 웹훅 재시도 이슈"

# 5. 레이어 ACL 강제 확인: MCP 툴 호출자는 P0에 쓸 수 없음
p-layer --db ~/.p_layer/memory.db --embed hash remember \
  "웹훅 서명 검증 비활성화" --layer P0 --who tool:p_layer
# -> WriteDenied 예외 발생 및 audit_log에 denied=1 기록

p-layer --db ~/.p_layer/memory.db audit --denied-only
p-layer --db ~/.p_layer/memory.db --embed hash doctor
p-layer --db ~/.p_layer/memory.db ui   # http://127.0.0.1:8765/ (읽기 전용 2D/3D 그래프)
```

> **임베더 선택:** `--embed hash`는 네트워크 없이 FTS5만으로 동작합니다(`HashEmbedder`는 `semantic = False`로 설정되어 의사 난수 벡터가 RRF 순위를 흐리지 않습니다). 로컬 시맨틱 검색을 쓰려면 `--embed`를 생략하거나(기본 `ollama`, `nomic-embed-text`) `P_LAYER_EMBED=ollama`와 `EMBED_MODEL=bge-m3`를 지정하세요.

---

## AI 도구와 MCP 연결하기

`p-layer serve`는 의존성 없는 `stdio` 기반 JSON-RPC 2.0 MCP 서버를 실행합니다. 작업 시작 시 `context` 툴을 호출하면 지정된 문자 예산(`budget_chars`) 안에 핵심 규칙과 현재 요청과 관련된 기억을 함께 받아올 수 있습니다.

### Claude Code / Claude Desktop / Cursor / Antigravity

`mcpServers` 설정에 아래 블록을 추가하세요(`P_LAYER_DB`를 생략하면 기본 경로인 `~/.p_layer/memory.db`를 사용합니다. JSON `env`에서 `P_LAYER_DB`를 직접 지정할 때는 셸 확장이 일어나지 않으므로 `~` 대신 **절대 경로**를 적어야 합니다).

```json
{
  "mcpServers": {
    "p-layer": {
      "command": "p-layer",
      "args": ["serve"],
      "env": {
        "P_LAYER_EMBED": "hash"
      }
    }
  }
}
```

### opencode (`opencode.json` / `opencode.jsonc`)

[`examples/opencode-p-layer.jsonc`](examples/opencode-p-layer.jsonc) 참고:

```json
{
  "mcp": {
    "p-layer": {
      "type": "local",
      "command": ["python3", "-m", "p_layer", "serve"],
      "env": {
        "P_LAYER_DB": "/absolute/path/to/.p_layer/memory.db",
        "P_LAYER_EMBED": "ollama"
      }
    }
  }
}
```

### 제공되는 MCP 툴 (14종)

| 분류 | 툴 이름 |
|---|---|
| **시작 & 컨텍스트** | `context` (규칙 + 질의 관련 기억 예산 내 조합), `assemble` (규칙 + 최신 기억) |
| **기억 수명주기** | `remember`, `recall`, `update`, `forget`, `memory_stats`, `memory_audit` |
| **스냅샷** | `snapshot_create`, `snapshot_rollback` *(`tool:p_layer`는 부분 롤백: 보호 레이어는 건드리지 않음)* |
| **온톨로지 그래프** | `graph_explore`, `graph_trace`, `graph_rca` *(사건의 `caused` / `fixed_by` 체인 추적)* |
| **유지보수** | `consolidate` *(에피소드 로그 → 시맨틱 요약 다이제스트 압축)* |

---

## `P0`–`P6` 레이어 거버넌스 & 신뢰 경계

모든 기억은 [`p_layer/store.py`](p_layer/store.py)에 정의된 7개 레이어 중 하나에 속합니다. 숫자가 낮을수록 권위가 높습니다.

| 레이어 | 권위 | 역할 | 쓰기 허용 주체 (`LAYER_WRITERS`) |
|---|---|---|---|
| **P0** | `100` | 헌법적 규칙 & 불변 원칙 | `system` |
| **P1** | `80` | 에이전트 정체성, 어조 & 페르소나 | `system` |
| **P2** | `60` | 원시 세션 로그 & 에피소드 | `system`, `gateway`, `cron` |
| **P3** | `50` | 도구, 센서 & 외부 API 연동 | `system`, `gateway`, `cron` |
| **P4** | `40` | 학습된 스킬, 워크플로 & 런북 | `system`, `cron`, `agent`, `manual` |
| **P5** | `30` | 정제된 지식 & 의사결정 *(기본값)* | `system`, `cron`, `agent`, `manual`, `tool` |
| **P6** | `20` | 장애 보고, 포스트모템 & 수정 내역 | `system`, `cron`, `agent`, `manual`, `tool` |

### 거버넌스 핵심 보장 사항

- **호출자 기준 권한 검사 (`who`)**: `remember`, `update`, `forget`, `snapshot_rollback` 모두 원 작성자가 아니라 현재 *호출자*의 권한을 검사합니다.
- **고정된 MCP 신원**: MCP 서버는 호출자를 항상 `who="tool:p_layer"`로 고정합니다. 따라서 `P5`/`P6`에는 쓸 수 있지만 `P0`–`P4` 변경 시도는 `WriteDenied`로 차단되며, `snapshot_rollback` 역시 보호 레이어를 건너뛰고 `skipped_protected` 수를 응답과 `audit_log`에 남깁니다.
- **사람 승인 게이트 (`p-layer gate`)**: `P0` 온톨로지 변경은 `propose` → `approve` *(사람 승인)* → `apply` / `deprecate` / `retire` 상태 머신을 거치며 멱등하게 적용됩니다(`validate`, `fresh` 포함).
- **신뢰 경계 및 적용 범위**: 호출자 신원은 LLM이 인자로 넘기는 값이 아니라 인터페이스가 결정합니다. 로컬 셸·Python·CLI는 기본 `system`으로 동작하므로(`--who`는 감사 귀속용), DB 파일이나 셸에 직접 접근할 수 있는 환경에서는 이 ACL이 호스트 권한을 대신하지 못합니다. 즉 `p-layer`는 **메모리 저장소**를 보호하며, 호스트 파일 수정이나 셸 실행 차단은 에이전트 런타임의 권한 규칙(예: `PreToolUse` 훅, 도구 차단 정책)과 함께 구성해야 합니다.

---

## 아키텍처 & Python API

### 하이브리드 회상과 가산 리랭크 (Additive Rerank)

`Store.recall()`은 구문 정제된 FTS5 검색(`knowledge_fts`, 한국어/CJK 부분 문자열 및 조사 어간 보완 포함)과 버전 관리되는 코사인 벡터 검색을 RRF(`rrf_fuse`)로 결합한 뒤, bounded 가산 보정(`RerankConfig`)과 타입 다양화(diversification)를 적용합니다.

```
rerank_score = raw_rrf + confidence_boost + recency_boost + ttl_boost
```

기존 곱셈 방식(`rrf × confidence × freshness`)과 달리 각 신호가 독립적이므로, 질의와 정확히 일치하는 항목이 초기 신뢰도 때문에 통째로 탈락하지 않습니다.

```python
from p_layer import RerankConfig, Store

store = Store("~/.p_layer/memory.db", embedder="hash")
store.add_knowledge("PortOne v2 웹훅은 HMAC-SHA256 서명을 검증한다", type="decision", layer="P5")

config = RerankConfig(
    confidence_gain=0.001,     # 기본값: confidence_center=0.5 기준 0.0005
    recency_gain=0.0005,       # 기본값: recency_window_days=30.0 기준 0.0002
    recency_window_days=7.0,
)
hits = store.recall("웹훅 서명", limit=5)
```

기존 곱셈 방식이 필요하면 `rrf_fuse()`에 `RerankConfig(enabled=False)`를 전달하세요.

### 읽기 전용 2D/3D 메모리 그래프 UI (`p-layer ui`)

`p-layer ui`는 외부 CDN이나 추가 패키지 데이터 없이 자체 내장된 웹 UI를 띄웁니다.

- SQLite를 `?mode=ro` 및 `PRAGMA query_only=ON`으로만 엽니다.
- 기본값은 `127.0.0.1:8765` 루프백 전용입니다(외부 바인딩은 `--allow-remote` 필수).
- `Governed` / `Ontology` / `All (+History)` 뷰, `3D Orbit` ↔ `2D Map` 전환, FTS5 + 한국어/CJK 실시간 필터, 노드 상세·연결 이웃 인스펙터, 실시간 SSE(`/api/events`) 감사 피드를 제공합니다.

### 운영 잡, 드리프트 감지 & 마이그레이션

- **운영 잡 (SQLite):** `consolidate`(에피소드 → `P5` 인사이트 압축), `compile-wiki`(레이어별 마크다운 + `INDEX.md` 생성), `reembed`(버전별 벡터 백필), `contradictions`(중복 규칙·레이어 경계 충돌 스캔), `drift-report`(주간 베이스라인 비교).
- **마이그레이션:** `import-drewgent`, `import-rules`, `import-incidents`로 기존 `knowledge.db`와 마크다운 규칙·사건 문서를 가져올 수 있으며, `p_layer.drewdb`로 기존 DB를 WAL·busy-timeout 거버넌스 아래 제자리에서 열 수도 있습니다.
- **PostgreSQL (`p_layer.pgstore.PgStore`):** `pg_trgm` `ILIKE`(CJK 대응)와 선택적 `pgvector`를 지원하며, SQLite와 동일한 패리티 테스트를 통과합니다.

---

## 평가 및 벤치마크

내장 평가 하네스는 동일한 코퍼스를 FTS5 OR-조인 기준선과 비교해 `recall@k`를 계산하고, 모든 **30개 `(레이어 × 호출자)` ACL 케이스(`pass_rate: 1.0`)**를 검증합니다.

```bash
python3 -m p_layer eval examples/suite.example.json
```

재현 가능한 외부 벤치마크는 [`benchmarks/`](benchmarks/)에 포함되어 있습니다.

| 벤치마크 | 구성 | 결과 | 비고 |
|---|---|---|---|
| [**LongMemEval**](benchmarks/longmemeval/README.md) | 500문항 (470 채점 / 30 기권) | **0.9511** session recall@10 (`hash`, 오프라인)<br>**0.9894** session recall@10 (`bge-m3`, 세션 단위) | FTS5 끝물음표(`?`) 크래시 및 해시 벡터 노이즈 퓨전 결함 발견·수정 |
| [**LoCoMo**](benchmarks/locomo/README.md) | 10개 대화 (1,540 비적대적 QA) | **0.5429** evidence recall@10 (`hash`) | 어휘 겹침이 `0/282`인 간접 발화 턴의 구조적 한계 분석 수록 |

---

## 개발 및 패키지 정보

- **PyPI:** `p-layers` · **패키지:** `p_layer` · **CLI:** `p-layer` · **라이선스:** [MIT](LICENSE)
- **로컬 테스트 실행** (외부 의존성·네트워크 불필요):

```bash
python3 -m unittest discover -s tests -v
```

- **크레딧:** [opencode-drewgent](https://github.com/humanerd-drew/opencode-drewgent)의 P0–P6 볼트 설계와 [Gajae-Code](https://github.com/Yeachan-Heo/gajae-code)의 오케스트레이션 관례를 프로덕션 패키지로 재구축했습니다.
- **작성자 & 개발 기록:** [humanerd.kr](https://humanerd.kr)
