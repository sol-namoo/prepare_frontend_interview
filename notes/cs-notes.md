## HTTP

### 왜 하나의 서비스 안에서도 h1, h2, h3가 섞여 보일까?

- 같은 페이지라도 **리소스 종류와 제공 주체**가 다르면 프로토콜도 달라질 수 있다.
- 메인 API나 실시간성 트래픽은 **h3(HTTP/3)**, 정적 리소스는 CDN 정책 때문에 **h2(HTTP/2)**, 서드파티 스크립트는 **http/1.1**로 보이는 경우가 흔하다.
- 그래서 크롬 DevTools의 `Protocol` 열에서 **같은 페이지 안에 h1, h2, h3가 함께 보이는 것**은 이상한 현상이 아니다.

### Node.js나 Express로 서버를 만들면 HTTP 버전은 어떻게 결정될까?

- `Express v4`는 기본적으로 Node.js의 `http` 모듈 위에서 동작하므로 **기본값은 HTTP/1.1**이다.
- HTTP/2를 쓰려면 Node.js의 `http2` 모듈이나 별도 라이브러리로 **HTTP/2 서버를 명시적으로 띄워야** 한다.
- 브라우저와 서버는 TLS 핸드셰이크 중 **ALPN**으로 프로토콜을 협상하고, 서버가 HTTP/2를 지원하지 않으면 **자동으로 HTTP/1.1로 폴백**한다.

### HTTP/2의 멀티플렉싱이나 헤더 압축은 개발자가 직접 구현해야 할까?

- 멀티플렉싱, 헤더 압축 같은 기능은 **HTTP/2 프로토콜 규칙을 서버/브라우저 구현체가 처리하는 영역**이다.
- 즉, 개발자가 멀티플렉싱 로직을 직접 짜는 것이 아니라 **HTTP/2를 지원하는 서버 스택을 사용하면 자동 적용**된다.
- 면접에서는 "개발자가 직접 알고리즘을 구현하는 기능"이 아니라 **프로토콜 레벨 최적화**라고 설명하면 된다.

### 서버 푸시는 CSS나 JS를 서버가 알아서 미리 보내 주는 기능일까?

- 서버 푸시는 서버가 "이 HTML 다음엔 이 CSS/JS가 필요하겠다"라고 판단해 **클라이언트 요청 전에 리소스를 먼저 보내는 기능**이다.
- 개념상 자동 추론이 아니라, 실제로는 **서버 구현이나 코드에서 어떤 리소스를 푸시할지 지정**해야 한다.
- 다만 서버 푸시는 캐시와 우선순위 제어 문제로 효과가 불안정해서, 지금은 **사실상 비권장**이고 `preload`나 `103 Early Hints`가 더 자주 언급된다.

<details>
<summary>Node.js `http2` 모듈에서 서버 푸시를 지정하는 예시</summary>

```js
const http2 = require('http2')
const fs = require('fs')

const server = http2.createSecureServer({
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem'),
})

server.on('stream', (stream) => {
  stream.respond({ ':status': 200, 'content-type': 'text/html' })

  stream.pushStream({ ':path': '/style.css' }, (err, pushStream) => {
    if (err) return
    pushStream.respond({ ':status': 200, 'content-type': 'text/css' })
    pushStream.end('body { background: red; }')
  })

  stream.end(
    '<html><link rel="stylesheet" href="/style.css"><body>Hello</body></html>',
  )
})

server.listen(8443)
```

위 코드는 개념 이해용이다. 실무에서는 서버 푸시보다 **`Link: rel=preload` + `103 Early Hints`** 조합을 먼저 검토하는 편이 일반적이다.

</details>

### HTTPS를 쓴다고 하면 항상 HTTP/2만 사용하는 걸까?

- 아니다. **HTTPS는 보안 전송 계층(TLS)을 사용하는 방식**이고, 그 위에서 **HTTP/1.1, HTTP/2, HTTP/3**가 각각 동작할 수 있다.
- 즉 "HTTP/2는 보통 HTTPS 위에서 동작한다"는 말은 맞지만, **HTTPS 자체가 HTTP/2를 강제한다는 뜻은 아니다**.
- 실제 서비스에서는 서버 설정, CDN, 클라이언트 지원 범위에 따라 **같은 HTTPS라도 h1 또는 h2**로 통신할 수 있다.

### 네트워크 탭에서 보이는 각 리소스마다 TLS 핸드셰이크가 한 번씩 일어난다고 봐야 할까?

- 꼭 그렇지는 않다. 브라우저는 보통 **기존 연결을 재사용**하고, HTTP/2에서는 **한 번의 TLS 핸드셰이크 후 하나의 연결 안에서 여러 스트림을 병렬 처리**할 수 있다.
- 그래서 CSS나 JS가 따로 보인다고 해서, 각 파일마다 TLS 핸드셰이크가 새로 일어났다고 단정하면 안 된다.
- DevTools에서 `Protocol`과 `Connection ID`를 함께 보면 **같은 연결을 공유하며 h2로 전송되는지** 직접 확인할 수 있다.
