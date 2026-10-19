# 개발 실행 및 운영 절차

## Windows 로컬 실행

별도 개발 worktree에서 PowerShell로 실행합니다. Python 3.11.2, Django 4.2.30, Java 21 조합으로 검증했습니다.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
$env:DJANGO_SECRET_KEY = .\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(50))"
$env:DJANGO_DEBUG = '1'
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py seed_demo
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
```

`http://127.0.0.1:8000/students/list/`에서 로그인합니다. 활성 staff 계정만 접근할 수 있습니다. 위 DEBUG는 로컬 개발용이며 기본값은 꺼져 있습니다. 환경변수 키는 다음 실행에도 같은 값을 유지하도록 안전하게 관리합니다. .env 자동 읽기는 없습니다.

## 월별 처리

`python manage.py process_records`를 수동 실행합니다. 현재 버전에서 처리하지 않은 유효 기록만 분석합니다. 자동 스케줄러는 포함하지 않습니다. 결과가 없어도 처리 완료를 남기고, 실패하면 완료 표시 없이 재시도할 수 있습니다. AI 추천을 자동 승인하지 않습니다.

## 삭제 및 데이터 보관

SQLite는 `data/everest.sqlite3`에 저장하고 data/, .env, 가상환경을 커밋하지 않습니다. 원문은 로그에 출력하지 않습니다. 학생 삭제 요청 또는 보존기간 만료 시 대상을 확인한 뒤 다음을 실행합니다.

```powershell
python manage.py delete_student <학생UUID> --confirm
```

연결된 원문과 이력은 함께 삭제됩니다. 별도 백업은 자동 삭제되지 않으므로 별도로 처리해야 합니다. 보존기간 자동 판정·예약 삭제는 아직 없습니다. 실제 수집 동의, 연락처 필요 여부, 기간과 백업 절차는 운영 전에 정합니다.

## 외부 AI와 접근 범위

현재 분류는 로컬이며 외부 AI API 호출은 없습니다. 향후 전송 경계 함수도 학생ID와 허용 태그 표현만 구성하고 자유로운 원문은 사용하지 않습니다. 이 함수는 일반적인 개인정보 익명화기가 아닙니다. 원문에서 나온 새 단어 제안도 내부 자료이며 외부에 보내지 않습니다.

현재는 단일 기관을 전제로 모든 활성 staff가 모든 학생을 볼 수 있습니다. 교사별 담당 학생 제한, 운영 서버 배포, 대규모 동시 작업은 후속 범위입니다.
