학습한 결과를 이 위키에 기록한다.

# 작성 요령

## 주제 설정

문서 작성 전에 wiki git을 내려받는다.

```
$ git clone https://github.com/victor-falinux/falinux-software.wiki.git wiki
```

주제를 관통하는 영단어(예: OpenSSL)를 정하고 해당 영단어로 디렉터리를 만든다. 각 디렉터리는 해당 주제 담당자가 관리한다.

```
$ cd wiki
$ mkdir OpenSSL
```

위키 페이지를 이 안에 같은 이름으로 생성한다. 이로써 이름 충돌을 피한다.

```
$ cd OpenSSL
$ vim OpenSSL.md
```

## 페이지 이름

페이지를 여러 개로 나눌 경우 디렉터리 이름을 접두사로 사용한다.

```
$ cd OpenSSL
$ vim OpenSSL_1.-SSL.md
$ vim OpenSSL_2.-RSA.md
```

하위 페이지를 페이지 목록에서 숨기고 싶다면 페이지 이름 앞에 언더스코어(_)를 붙인다.

```
$ cd OpenSSL
$ vim OpenSSL.md
$ vim _OpenSSL_SSL.md
$ vim _OpenSSL_RSA.md
```

## 파일 업로드

소스 코드 등 파일을 업로드하려면 디렉터리 안에 넣는다. 이렇게 넣은 파일은 아래 주소로 접근할 수 있다.

`https://github.com/victor-falinux/falinux-software/wiki/{파일 경로}`

예를 들어, OpenSSL/files/openssl.tar.gz에 접근하려면

`http://github.com/victor-falinux/falinux-software/wiki/OpenSSL/files/openssl.tar.gz`로 접근한다. 대소문자를 가리니 주의하라.

# TODO

## Bluetooth LE

진행: 고영탁

예상 기간: 1주 6시간씩 총 12주

## Vue.js + Vuetify + Electron

진행: 이혜진

예상 기간: 1주 8시간씩 총 5주

## CRC 표준과 생성

진행: 김태훈

예상 기간: 1주 8시간씩 총 7주

## GDB

진행: 김민수

예상 기간: 1주 8시간씩 총 2주

## iMX6 + OpenGL + QT + QtMultimedia

진행: 김민수 + 김태훈

예상 기간: 1주 8시간씩 총 12주
