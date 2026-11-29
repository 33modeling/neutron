# neutron 소프트웨어 설계

OpenStack Networking (Neutron). Mirror of code maintained at opendev.org.


### 실행과 구성

`neutron/worker.py`, `neutron/pecan_wsgi/app.py`, `neutron/db/migration/cli.py`, `neutron/services/bgp/worker.py`, `setup.py`, `pyproject.toml`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `neutron/db/migration/cli.py` | `neutron/_i18n.py`, `neutron/db/migration/connection.py` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `neutron/worker.py` | `NeutronBaseWorker`, `__init__`, `start`, `PeriodicWorker`, `wait` |
| `neutron/pecan_wsgi/app.py` | `versions_factory`, `v2_factory` |
| `neutron/db/migration/cli.py` | `do_alembic_command`, `_get_alembic_entrypoint`, `do_generic_show`, `do_check_migration`, `add_alembic_subparser` |
| `neutron/services/bgp/worker.py` | `BGPWorker`, `__init__`, `start`, `wait`, `stop` |

### 변경 검증

관련 검사는 `doc/source/contributor/testing/template_model_sync_test.rst`, `neutron/common/test_lib.py`, `neutron/tests/__init__.py`, `neutron/tests/base.py`, `neutron/tests/common/__init__.py`, `neutron/tests/common/agents/__init__.py`, `neutron/tests/common/agents/l2_extensions.py`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`AGENTS.md`, `CONTRIBUTING.rst`

### 적용 문서

- `AGENTS.md` (71행)
- `CONTRIBUTING.rst` (19행)

### 구성요소 간 처리 흐름

- `neutron/db/migration/cli.py:109` · `do_generic_show` → {`do_alembic_command`}

검토 기준 커밋은 `5088316c13b17006fd5a0e017501b6be0624ec58`입니다.
