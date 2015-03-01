### 가상환경 실행, uwsgi 시작, nginx 시작
(현재 디렉토리가 프로젝트 루트인 경우)
```console
source ../bin/activate
sudo env ALPS_CONFIG=$PWD/local.cfg.yml ../bin/uwsgi ../alps-uwsgi.ini &
sudo service nginx start
```

### nginx 로그 보기
subl /var/log/nginx/error.log
subl /var/log/nginx/access.log

### DB 설치
sudo apt-get install postgresql

### DB 세팅
createuser -s `whoami`
createdb alps -E utf8 -T postgres

### 테스트
py.test .
py.test . --database-url=postgresql:///alps_test

### 마이그레이션(업그레이드)
alps migration postgresql:///alps "alembic upgrade head"

### 마이그레이션(다운그레이드)
alps migration postgresql:///alps "alembic downgrade <revision_id>"

### 마이그레이션 업그레이드 확인
./check_migration.sh alps diff.sql
cat diff.sql

### 테스트 로컬 서버 실행
alps runserver -c local.cfg.yml



