## 1. 필요 패키지 설치
pull으로 main 진행상황 모두 받아오고, requirements.txt 확인

- (가상환경 생성하지 않았을 경우) shell 실행후 가상환경 생성
```
python -m venv {venv name}
```
- 특정 버전 python으로 가상환경 생성
```
python3.12 -m venv {venv name}
```
(기본 3.12 버전을 사용하고, 3.8버전으로 가상환경을 설정한 예시)
![스크린샷 2023-11-05 오후 11 56 12](https://github.com/EstateTrend-DevCourse/EstateTrend/assets/40015447/afe86790-06df-453b-aee7-0c80d4f0351a)

- 가상환경 활성화
```
source {venv name}/bin/activate
```

- 패키지 다운로드
```
pip install -r requirements.txt
```

- 필요 패키지를 추가로 다운받은 경우, **@@슬랙에 얘기하고@@** requirements.txt 업데이트
```
pip freeze > requirements.txt
```
