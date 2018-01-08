TLS와 SSL의 오픈 소스 구현판이다. 기본적인 암호화 및 관련 유틸리티를 제공한다.

이 문서는 TLS/SSL 통신 방법과 보편적인 대칭 암호화 알고리즘인 RSA의 암호화/복호화 방법을 다룬다.

# TLS, SSL

전송 계층 보안(Transport Layer Security), 보안 소켓 레이어(Secure Sockets Layer).

TCP/IP 네트워크 통신에서 전송 계층 종단 간 보안과 데이터 무결성을 확보한다.

TLS는 SSL을 바탕으로 한다. SSL의 버전이 갱신되면서 TLS로 명칭이 바뀌었다.

## 보안 방법

통신 초기에 인증 정보를 교환하고 그 정보를 토대로 보안을 확보한다.

1. 클라이언트가 서버에 접속한 뒤 Client Hello 메시지를 송신한다.
   * Client Hello엔 클라이언트가 사용할 수 있는 암호화 규격을 포함한다.
   * 암호화 규격을 CipherSuite라 부른다.
2. 서버가 Client Hello 메시지를 받고 Server Hello 메시지를 송신한다.
   * Server Hello엔 Client Hello에 있는 CipherSuite 중 하나를 선택해 명시한다.
   * Server Hello에 서버의 인증서를 포함한다. 인증서엔 공개 키가 들어있다.
   * 이때 서버가 클라이언트에 클라이언트의 인증서를 요구할 수 있다.
3. 클라이언트가 서버의 인증서를 확인한다.
   * 서버가 클라이언트의 인증서를 요구했다면 클라이언트가 인증서를 보낸다.
   * 인증서 확인에 문제가 생기면 접속을 중단한다.
4. 클라이언트가 서버의 공개 키로 비밀 키를 암호화해 서버에 송신한다.
   * 비밀 키는 앞으로 통신할 내용을 암호화하는 데 사용한다.
5. 서버와 클라이언트가 Finished 메시지를 비밀 키로 암호화해 서로에게 송신한다.
6. 쌍방이 Finished 메시지를 확인하면 절차가 끝난다.

이 절차는 비밀 키를 노출하지 않고 교환한다. 공개 키로 암호화하는 대신 굳이 비밀 키를 교환하려는 이유는 비대칭 암호화 연산이 대칭 암호화 연산보다 연산량이 많기 때문이다.

## 인증서

누군가 공개 키를 위장해 메시지를 가로채는 걸 방지한다. 인증서에 공개 키와 공개 키를 보유한 개체 정보를 담고, 이 인증서를 인증 기관이 서명한다. 인증 기관은 인증서의 공개 키가 인증서 신청자의 공개 키인 걸 보장한다.

## 관련 용어

### CA

인증 기관(Certificate Authority).

### CSR

인증서 서명 요청(Certificate Signing Request).

공개 키와 DN으로 구성한다. 이 정보는 인증서에 서명할 때 같이 삽입한다.

### DN

식별 정보(Distinguished Name).

CSR을 구성하는 정보. CN 등등으로 구성한다.

### CN

공용 이름(Common Name).

DN 중 가장 중요한 요소. 보통 인증서를 사용할 전체 도메인 이름(FQDN, Fully Qualified Domain Name)으로 넣는다.

**주의: CN과 도메인 이름이 다르면 서버 검증에 실패한다.**

### SSC

직접 서명한 인증서(Self Signed Certificate).

본인 자신이 CA가 되어 서명한 인증서다. 인증 기관을 통하지 않았기에 보장되는 게 없고, 그저 공개 키를 전달하는 데 사용할 수 있다.

## 구현

OpenSSL 1.0으로 간단한 에코 서버/클라이언트를 만들었다. 전체 소스 코드는 [openssl.tar.gz](OpenSSL/files/openssl.tar.gz)에 있다.

### 서버

우선 OpenSSL 라이브러리를 초기화한다.

```
SSL_library_init();
SSL_load_error_strings();
```

그리고 컨텍스트를 생성하고 설정한다. 여기서는 TLS 1.2 버전 통신만 허용하고, ECDH를 사용하며 crt.pem을 인증서로, key.pem을 개인 키로 사용한다.

```
SSL_METHOD *method = TLSv1_2_server_method();

SSL_CTX *ctx = SSL_CTX_new(method);

SSL_CTX_set_ecdh_auto(ctx, 1);
SSL_CTX_use_certificate_file(ctx, "crt.pem", SSL_FILETYPE_PEM);
SSL_CTX_use_PrivateKey_file(ctx, "key.pem", SSL_FILETYPE_PEM);
```

앞으로 접속하는 클라이언트 소켓마다 SSL 객체를 생성해 연결한다.

```
int client = accept(server, NULL, NULL);

SSL *ssl = SSL_new(ctx);
SSL_set_fd(ssl, client);
```

TLS/SSL 인증 절차 후에 SSL 함수로 통신한다.

```
SSL_accept(ssl);
int bytes = SSL_read(ssl, buf, sizeof(buf));
SSL_write(ssl, buf, bytes);
```

통신이 끝난 뒤 SSL 객체를 해제하고 클라이언트 소켓을 닫는다.

```
SSL_free(ssl);
close(client);
```

### 클라이언트

초기화는 서버와 같다.

```
SSL_library_init();
SSL_load_error_strings();
```

그리고 컨텍스트를 생성하고 설정한다. 개인 키와 인증서를 사용하지 않을 것이기 때문에 서버보다 더 간단하다.

```
SSL_METHOD *method = TLSv1_2_client_method();
SSL_CTX *ctx = SSL_CTX_new(method);
```

 서버에 접속한 소켓을 새로 생성한 SSL 객체에 연결한다.

```
SSL *ssl = SSL_new(ctx);
SSL_set_fd(ssl, server);
```

TLS/SSL 인증 절차 후에 SSL 함수로 통신한다. 인증에 사용하는 함수가 서버와 다른 걸 주목하라.

```
SSL_connect(ssl);
SSL_write(ssl, wbuf, wlen);
SSL_read(ssl, rbuf, sizeof(rbuf));
```

통신이 끝난 뒤 SSL 객체를 해제하고 서버 소켓을 닫는다.

```
SSL_free(ssl);
close(client);
```

사용한 OpenSSL 라이브러리를 마무리한다.

```
EVP_cleanup();
ERR_free_strings();
```

## 실습

소스 코드를 컴파일해 직접 실습해보자.

### 환경 구성

```
$ apt -y install build-essential libssl-dev openssl
$ wget https://github.com/victor-falinux/falinux-software/wiki/OpenSSL/files/openssl.tar.gz
$ tar zxf openssl.tar.gz
$ cd openssl
```

### 컴파일

```
$ make ssl
$ ls bin
ssl-client  ssl-server
```

### 개인 키와 인증서 생성

```
$ make ssl-key
mkdir -p key
openssl genrsa -out key/localhost.key
Generating RSA private key, 2048 bit long modulus
........+++
..................................+++
e is 65537 (0x10001)
openssl req -new -key key/localhost.key -x509 -out key/localhost.crt
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:localhost
Email Address []:
$ ls key
localhost.crt  localhost.key
```

실습 편의상 CN만 입력한다. CN은 localhost로 한다. 이렇게 생성한 인증서는 직접 서명한 인증서(SSC)다.

### 실행

먼저 서버를 실행해둔다.

```
$ bin/ssl-server
```

그 다음 클라이언트를 실행한다.

```
$ bin/ssl-client localhost 4433
Connected with ECDHE-RSA-AES256-GCM-SHA384 encryption

Server certificates:
Subject: /C=AU/ST=Some-State/O=Internet Widgits Pty Ltd/CN=localhost
Issuer: /C=AU/ST=Some-State/O=Internet Widgits Pty Ltd/CN=localhost

Send          206 bytes  Received      206 bytes
0a:8d:f8:88:3f:9b:89:01: 0a:8d:f8:88:3f:9b:89:01:
07:9b:76:8f:6f:f5:68:f4: 07:9b:76:8f:6f:f5:68:f4:
c8:26:20:d1:10:5b:e5:9c: c8:26:20:d1:10:5b:e5:9c:
f0:e4:04:e2:8e:fc:af:99: f0:e4:04:e2:8e:fc:af:99:
89:a7:21:c8:43:aa:ca:4a: 89:a7:21:c8:43:aa:ca:4a:
46:40:d9:b5:35:41:aa:fd: 46:40:d9:b5:35:41:aa:fd:
68:ca:cf:78:25:b4:14:16: 68:ca:cf:78:25:b4:14:16:
98:18:f8:26:14:a7:bf:9d: 98:18:f8:26:14:a7:bf:9d:
4e:e1:66:91:8b:30:db:d1: 4e:e1:66:91:8b:30:db:d1:
70:b5:87:a6:f6:31:a3:5e: 70:b5:87:a6:f6:31:a3:5e:
fb:72:d6:20:26:eb:36:be: fb:72:d6:20:26:eb:36:be:
03:2e:e5:18:d5:a4:b5:24: 03:2e:e5:18:d5:a4:b5:24:
85:1b:b5:11:4b:91:e2:bc: 85:1b:b5:11:4b:91:e2:bc:
46:69:62:3c:9a:05:9b:95: 46:69:62:3c:9a:05:9b:95:
78:71:b6:9e:5c:ec:5d:60: 78:71:b6:9e:5c:ec:5d:60:
1b:42:78:f0:e6:2d:14:6c: 1b:42:78:f0:e6:2d:14:6c:
49:ca:7d:94:5b:5f:50:a1: 49:ca:7d:94:5b:5f:50:a1:
c9:b2:dd:63:b8:78:f9:30: c9:b2:dd:63:b8:78:f9:30:
ea:af:ce:46:9b:2b:a6:b6: ea:af:ce:46:9b:2b:a6:b6:
6d:1e:a7:54:4c:bb:c0:95: 6d:1e:a7:54:4c:bb:c0:95:
85:3d:29:e0:9c:7a:81:65: 85:3d:29:e0:9c:7a:81:65:
2c:5f:c9:e4:d7:c2:14:c1: 2c:5f:c9:e4:d7:c2:14:c1:
71:e3:08:0c:0e:ae:c3:7c: 71:e3:08:0c:0e:ae:c3:7c:
cd:6a:d0:19:25:90:ae:ab: cd:6a:d0:19:25:90:ae:ab:
cd:d7:8b:69:51:0d:cf:7e: cd:d7:8b:69:51:0d:cf:7e:
6c:98:62:43:5a:77:       6c:98:62:43:5a:77:
```

서버는 출력이 없다. 클라이언트는 서버에 접속하고 랜덤 바이트 더미를 서버에 전송한다. 서버는 받은 대로 클라이언트에 전송한다. 클라이언트는 보낸 데이터와 받은 데이터를 비교해 출력한다.

만약 서로 다른 값을 받으면 다른 부분을 붉게 표시한다. 위 예시에서는 모든 값이 같았기에 붉게 표시된 부분이 없었다.

# RSA

가장 보편적인 대칭 암호화 알고리즘이다. 수학적인 알고리즘 설명은 생략한다.

## [제수](http://krdic.naver.com/detail.nhn?docid=33978200)의 크기

RSA 암호화는 나머지 연산을 쓴다. 따라서 결과물의 최대 크기가 제수의 크기를 따라간다.

보통 RSA 세부 분류로 RSA 1024 비트, RSA 2048 비트 등등으로 나누는데, 이 비트 수가 제수 크기와 같다. 만약 RSA 2048 비트라면 2048 비트, 즉 256 바이트가 결과물의 최대 크기다.

## 패딩

원본 데이터를 그대로 암호화하면 원본 데이터를 쉽게 알아낼 수 있다. 따라서 OpenSSL은 특정한 방법으로 원본 데이터를 **제수의 크기와 같은 크기**를 가진 임의의 데이터로 변조한다. 이 변조 방법을 패딩 스킴(padding scheme)이라 한다. OpenSSL이 지원하는 패딩 스킴은 아래와 같다.

* RSA_PKCS1_PADDING
  * 가장 널리 쓰인다.
  * 하지만 보안 허점이 발견됐다.
  * 데이터 크기가 `제수의 크기(바이트) - 11`보다 작아야 한다.
* RSA_PKCS1_OAEP_PADDING
  * 가장 추천하는 방식이다.
  * 데이터 크기가 `제수의 크기(바이트) - 41`보다 작아야 한다.
* RSA_NO_PADDING
  * 블록을 채우지 않는다.
  * 안전하지 않다.
  * 데이터 크기가 정확히 제수의 크기와 같아야 한다.

## 구현

OpenSSL 1.0으로 RSA 암호화 어플리케이션과 RSA 복호화 어플리케이션을 작성했다.

### 암호화

RSA 객체를 먼저 생성한다. 생성할 때 RSA 공개 키를 사용한다.

```
RSA *rsa = PEM_read_RSAPublicKey(fp, NULL, NULL, NULL);
```

제수의 크기를 알아낸다.

```
int rsa_size = RSA_size(rsa);
```

패딩 스킴은 RSA_PKCS1_OAEP_PADDING을 사용한다. 패딩 스킴은 미리 서로 합의해야 한다. 이에 따라 원본 최대 크기와 암호화된 데이터의 크기를 알 수 있다.

```
int padding_scheme = RSA_PKCS1_OAEP_PADDING;
int max_data_size = rsa_size - 41 - 1;

char data[max_data_size];
char encrypted[rsa_size];
```

원하는 데이터를 암호화한다.

```
RSA_public_encrypt(data_len, data, encrypted, rsa, padding_scheme);
```

### 복호화

RSA 객체를 먼저 생성한다. 생성할 때 RSA 개인 키를 사용한다.

```
RSA *rsa = PEM_read_RSAPrivateKey(fp, NULL, NULL, NULL);
```

제수의 크기를 알아낸다.

```
int rsa_size = RSA_size(rsa);
```

패딩 스킴은 RSA_PKCS1_OAEP_PADDING을 사용한다. 패딩 스킴은 미리 서로 합의해야 한다.

```
int padding_scheme = RSA_PKCS1_OAEP_PADDING;
int max_data_size = rsa_size - 41 - 1;

char encrypted[rsa_size];
char decrypted[max_data_size];
```

원하는 데이터를 복호화한다.

```
RSA_private_decrypt(encrypted_len, encrypted, decrypted, rsa, padding_scheme);
```

## 실습

TLS/SSL 실습과 같은 환경에서 진행한다.

### 컴파일

```
$ make rsa
$ ls bin
rsa-decrypt  rsa-encrypt
```

### 키 쌍 생성

```
$ make rsa-key
mkdir -p key
openssl genrsa -out key/key.pem
Generating RSA private key, 2048 bit long modulus
.............+++
......................................................+++
e is 65537 (0x10001)
openssl rsa -in key/key.pem -out key/key.pub.pem -RSAPublicKey_out
writing RSA key
$ ls key
key.pem  key.pub.pem
```

### 원본 생성

임의의 데이터를 준비한다.

```
$ echo 1234 > original
$ hexdump -C original 
00000000  31 32 33 34 0a                                    |1234.|
00000005
```

### 암호화

```
$ bin/rsa-encrypt key/key.pub.pem original encrypted
Max size      214 bytes  RSA size      256 bytes
Read            5 bytes  Write         256 bytes
31:32:33:34:0a:          62:f4:1b:3f:45:63:cb:09:
                         bc:2b:88:b6:89:81:1c:59:
                         f6:92:87:86:dc:d5:6c:30:
                         9a:bb:ae:df:8f:0d:e0:13:
                         76:f8:8e:e1:fa:9e:f0:30:
                         98:1b:07:02:e2:68:fc:3b:
                         54:e0:3e:cc:b2:fd:11:af:
                         ac:ce:02:a2:da:c1:e3:9a:
                         52:6e:57:74:f2:9b:57:2f:
                         46:5d:40:8a:b0:1e:d5:6f:
                         d5:41:bb:eb:d6:87:76:19:
                         35:51:d1:2d:ee:cb:c8:d7:
                         97:77:f4:d7:da:22:18:ff:
                         31:ee:d8:86:ca:df:b1:d1:
                         36:78:28:33:bb:85:e2:e6:
                         b2:ea:73:c0:58:56:db:7c:
                         ea:af:f1:d1:bb:f9:cf:1a:
                         63:50:a9:12:a4:ac:aa:84:
                         8f:3d:24:5b:4f:20:07:9b:
                         62:98:3b:8e:54:b2:0f:ac:
                         c5:03:91:09:ea:22:12:d0:
                         43:0a:94:8b:89:ba:32:93:
                         96:4a:1b:d7:49:28:1f:f3:
                         9e:1e:3d:e9:11:97:6c:1d:
                         04:5a:75:cf:fc:38:88:5b:
                         4d:ac:8f:c9:37:7c:66:e7:
                         09:83:59:6f:79:62:53:42:
                         c4:95:1b:1f:ad:0e:20:bd:
                         2e:b0:ce:7f:24:c9:3f:c2:
                         49:61:86:cf:65:5d:15:09:
                         f1:43:f1:8d:72:13:99:ff:
                         8d:7b:89:70:40:b7:95:af:
```

### 복호화

```
$ bin/rsa-decrypt key/key.pem encrypted decrypted
RSA size      256 bytes  Max size      214 bytes
Read          256 bytes  Write           5 bytes
62:f4:1b:3f:45:63:cb:09: 31:32:33:34:0a:
bc:2b:88:b6:89:81:1c:59: 
f6:92:87:86:dc:d5:6c:30: 
9a:bb:ae:df:8f:0d:e0:13: 
76:f8:8e:e1:fa:9e:f0:30: 
98:1b:07:02:e2:68:fc:3b: 
54:e0:3e:cc:b2:fd:11:af: 
ac:ce:02:a2:da:c1:e3:9a: 
52:6e:57:74:f2:9b:57:2f: 
46:5d:40:8a:b0:1e:d5:6f: 
d5:41:bb:eb:d6:87:76:19: 
35:51:d1:2d:ee:cb:c8:d7: 
97:77:f4:d7:da:22:18:ff: 
31:ee:d8:86:ca:df:b1:d1: 
36:78:28:33:bb:85:e2:e6: 
b2:ea:73:c0:58:56:db:7c: 
ea:af:f1:d1:bb:f9:cf:1a: 
63:50:a9:12:a4:ac:aa:84: 
8f:3d:24:5b:4f:20:07:9b: 
62:98:3b:8e:54:b2:0f:ac: 
c5:03:91:09:ea:22:12:d0: 
43:0a:94:8b:89:ba:32:93: 
96:4a:1b:d7:49:28:1f:f3: 
9e:1e:3d:e9:11:97:6c:1d: 
04:5a:75:cf:fc:38:88:5b: 
4d:ac:8f:c9:37:7c:66:e7: 
09:83:59:6f:79:62:53:42: 
c4:95:1b:1f:ad:0e:20:bd: 
2e:b0:ce:7f:24:c9:3f:c2: 
49:61:86:cf:65:5d:15:09: 
f1:43:f1:8d:72:13:99:ff: 
8d:7b:89:70:40:b7:95:af: 
```

### 검사

원본과 복호화한 데이터가 같은 걸 확인한다.

```
$ hexdump -C decrypted 
00000000  31 32 33 34 0a                                    |1234.|
00000005
```

# 참고

[DigitalOcean - OpenSSL Essentials: Working with SSL Certificates, Private Keys and CSRs](https://www.digitalocean.com/community/tutorials/openssl-essentials-working-with-ssl-certificates-private-keys-and-csrs)

[IBM Knowledge Center - Cryptographic security protocols: SSL and TLS](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.1.0/com.ibm.mq.doc/sy10630_.htm)

[OpenSSL - crypto library](https://www.openssl.org/docs/manmaster/man3/)