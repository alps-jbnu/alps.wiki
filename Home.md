#### 가상환경 실행, uwsgi 시작, nginx 시작
(현재 디렉토리가 프로젝트 루트인 경우)

(현재 디렉토리에 config 파일 `local.cfg.yml`가 있다고 가정)

```console
source <VENV-PATH>/bin/activate
sudo env ALPS_CONFIG=$PWD/local.cfg.yml <VENV-PATH>/bin/uwsgi alps-uwsgi.ini &
sudo service nginx start
```

##### alps-uwsgi.ini
```
[uwsgi]
chdir=/path/to/your/directory/contains/app.py
callable=app
module=app
socket=/tmp/alps-uwsgi.sock
chmod-socket=666
```

#### nginx 로그 보기
```console
cat /var/log/nginx/error.log
cat /var/log/nginx/access.log
```

#### DB 설치
```console
sudo apt-get install postgresql
```

#### DB 세팅
```console
createuser -s `whoami`
createdb alps -E utf8 -T postgres
```

#### 테스트
(테스트 데이터베이스를 따로 만드세요.)
```console
py.test .
py.test . --database-url=postgresql:///alps_test
```

#### 마이그레이션(업그레이드)
```console
alps migration postgresql:///alps "alembic upgrade head"
```

#### 마이그레이션(다운그레이드)
```console
alps migration postgresql:///alps "alembic downgrade <revision_id>"
```

#### 마이그레이션 업그레이드 확인
apgdiff가 설치되어야 합니다.
```console
./check_migration.sh alps diff.sql
cat diff.sql
```

#### 초기 데이터 삽입
```console
alps fixture -c local.cfg.yml
```

#### 테스트 로컬 서버 실행
```console
alps runserver -c local.cfg.yml -h 0.0.0.0
```

#### PostgreSQL DB를 이용한 테스트를 할 경우
```console
sudo apt-get install postgresql-server-dev-9.3
pip install psycopg2
```

#### lxml 패키지 설치를 위해 필요한 패키지
```console
sudo apt-get install libxml2-dev libxslt-dev python-dev
```

#### AYAH 모듈 publisher 및 scoring 키
[Are You a Human?](http://areyouahuman.com)에 로그인하여 발급받을 수 있습니다.

#### SENTRY_DSN
[Heroku](https://alps-jbnu-sentry.herokuapp.com)에 Sentry 올렸으니 해당 링크로 로그인하여 확인 가능합니다.

#### SMTP 설정
[Mandrill](https://mandrillapp.com)에 alps.jbnu@gmail.com 계정으로 로그인
