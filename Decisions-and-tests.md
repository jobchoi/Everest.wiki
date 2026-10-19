# 결정 사항과 검증

## 1단계 기준

- 학생ID를 중심으로 활동·포럼을 함께 기록한다. 학교는 필수 식별 기준이 아니다.
- 기존 코드를 별도 worktree에서 확장하고 원본 develop은 보존한다.
- 이력 내용은 불변이며 current 비활성화만 예외로 허용한다.
- confirmed는 학생 본인 확인을 담당자가 기록한 것이다. 관심분야 반영은 별도 체크한다.
- 태그 목록은 개발용 초안이다. 실사용 전에 검토한다.
- 원문 자유 텍스트를 외부 AI로 보내지 않는다. 기존 로컬 KoNLPy를 사용한다.

## 검증 명령

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py test --no-faulthandler
.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run
.\.venv\Scripts\python.exe -m pip check
```

23개 자동 테스트로 실제 Okt 샘플 10건, 허용 태그·목록 밖 제안, 같은 자료 및 빈 결과의 중복 처리, 원문·공백 보존, 정정과 current 전환, 실패 시 롤백, 추천과 확인 분리, 관심 이력, 외부 입력 구성에서 가짜 개인정보 제외, 학생 단위 삭제, 담당자 접근, CSRF, HTML 이스케이프, 일괄 분석 재시도를 검증합니다. 실제 학생 데이터는 사용하지 않습니다.

테스트 도구의 Python faulthandler와 JVM 오류 처리 충돌을 피하기 위해 --no-faulthandler를 사용합니다. 테스트 assertion이나 실패 종료 코드를 끄는 옵션은 아닙니다. [JPype 공식 설명](https://jpype.readthedocs.io/en/latest/userguide.html#errors-reported-by-python-fault-handler).

## 남아 있는 결정과 한계

- 수집 동의·보존기간·연락처 필요 여부 및 백업 삭제 정책.
- 태그 목록과 공동 포럼의 학생별 기록·자료ID 발급 규칙.
- 원본 PostgreSQL 데이터 이전 여부. 현재 자동 이전은 하지 않는다.
- 동시 쓰기가 많아지면 DB 구성과 권한 세분화를 다시 검토한다.
- Django 4.2 계열을 유지한 개발 단계이며 운영 배포 전 지원 버전 업그레이드 검토가 필요하다.
- 관심 변화 조회는 2단계, 멘토 후보 검색은 3단계다.
