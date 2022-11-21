<html>
<body>
<!--StartFragment--><h1>1단계 문제 이해 및 설계 범위 확정</h1>
<blockquote>
<p>시스템 설계 면접은 의된 결말을 갖지 않기 때문에, 질문을 통해 모호함을 줄이고 요구사항을 알아내야 한다.</p>
</blockquote><br/>
<h2>기본적 기능</h2>
<ol>
<li>URL 단축:  주어진 긴 URL을 훨씬 짧게 줄인다.</li>
<li>URL 리디렉션: 축약된 URL로 HTTP 요청이 오면 원래 URL로 안내</li>
<li>높은 가용성과 규모 확장성, 그리고 장애 감내가 요구됨</li>
</ol><br/>
<h2>개략적 추정</h2>
<ul>
<li>쓰기 연산: 매일 1억개의 단축 URL 생성</li>
<li>초당 쓰기 연산: 1억 / 24 / 3600 = 1160</li>
<li>읽기 연산: 읽기 연산과 쓰기 연산 비율은 10:1이라고 했을때, 읽기 연산은 초당 11,600회 발생</li>
<li>URL 단축 서비스를 10년간 운영시, 1억 * 365 * 10 = 3,650억 개의 레코드 보관 필요</li>
<li>축약 전 URL의 평균길이를 100이라고 하면, 10년 동안 필요한 저장 용량은 3,650억 * 100바이트 = 36.5TB</li>
</ul><br/><br/>
<h1>2단계 개략적 설계안 제시 및 동의 구하기</h1>
<blockquote>
<p>API 엔드포인트, URL 리디렉션, URL 단축 플로우 설계안 제시</p>
</blockquote><br/>
<h2>API 엔드포인트</h2>
<ol>
<li>URL 단축용 엔드포인트:  새 단축 URL을 생성하고자 하는 클라이언트</li>
</ol>
<ul>
<li><em>POST /api/v1/data/shorten</em></li>
<li>인자: {longUrl: longURLstring}</li>
<li>반환: 단축 URL</li>
</ul>
<ol>
<li>URL 리디렉션 용 엔드포인트: 단축 URL에 대해서  HTTP 요청이 오면 원래 URL로 보내주기 위한 용도의 엔드포인트</li>
</ol>
<ul>
<li><em>GET /api/v1/shortUrl</em></li>
<li>반환: HTTP 리디렉션 목적지가 될 원래 URL</li>
</ul><br/>
<h2>URL 리디렉션</h2>
<p> ![](https://i.imgur.com/3I8mF6Y.png)</p>
<ul>
<li>단축 URL을 받은 서버는, 단축URL을 원래 URL로 바꿔서 301 응답의 Location Header에 넣어서 반환한다.</li>
</ul>
<p> ![](https://i.imgur.com/5136C0U.png)</p>
<ul>
<li>유의사항
<ul>
<li>301 Permanently Moved: HTTP 요청의 처리 책임이 <strong>영구적으로</strong> Location Header에 반환된 URL로 이전되었다는 의미. 브라우저는 이 응답을 캐시해서, 추후 요청시 브라우저는 tinyUrl서버를 거치지 않고 캐시된 원래 URL로 요청을 보냄.
→ 서버 부하 줄일 수 있음.</li>
<li>302 Found: URL로의 요청이 <strong>일시적으로</strong> Location Header에 반환된 URL에 의해 처리되어야 한다는 응답. 따라서 추후 요청시에도 tinyUrl 서버에 먼저 보내진 후 원래 URL로 리디렉션됨
→ 클릭 발생률, 발생 위치 등 트래픽 분석에 유리</li>
</ul>
</li>
<li>직관적인 구현 방안
<ul>
<li>해시 테이블에 &lt;단축 URL, 원래 URL&gt;의 쌍을 저장</li>
<li>원래 URL = hashTable.get(단축 URL)</li>
<li>301 또는 302 응답 Location 헤더에 원래 URL을 넣은 후 전송</li>
</ul>
</li>
</ul><br/>
<h2>URL 단축</h2>
<ul>
<li>단축 URL을 <a href="http://www.tinyurl.com/%7BhashValue%7D">www.tinyurl.com/{hashValue}</a>  같은 형태로 나타날때, 중요한 것은 긴 URL을 이 HashValue로 대응시킬 해시 함수 fx를 찾는 일이다!
<ul>
<li>
<p>요구사항</p>
<ol>
<li>
<p>입력으로 주어진 긴 URL이 서로 다른 값이면 해시 값도 달라야 한다. 1:1 매칭이 되어야 함.</p>
</li>
<li>
<p>계산된 해시 값은 원래 입력으로 주어졌던 긴 URL로 복원될 수 있어야 한다.</p>
</li>
</ol>
</li>
</ul>
</li>
</ul><br/><br/>
<h1>3단계 상세 설계</h1>
<blockquote>
<p>데이터 모델, 해시 함수, URL 단축 및 리디렉션 관한 구체적인 설계안 제시</p>
</blockquote><br/>
<h2>데이터 모델</h2>
<ul>
<li>개략적 설계시에는 모든 데이터를 해시 테이블에 두었지만, 이 방법은 유한하고 비싼 메모리를 쓰기 때문에 실제 시스템에서 쓰기는 곤란함.</li>
<li>더 나은 방법은 &lt;단축URL, 원래 URL&gt;의 순서쌍을 관계형 데이터베이스에 저장하는 것.</li>
</ul>
<p> ![](https://i.imgur.com/XML3IJM.png)</p><br/>
<h2>해시 함수</h2>
<ul>
<li>
<p>해시 함수는 원래 URL(Hash Key)을 단축 URL(Hash Value)로 변환하는 데 쓰임</p>
</li>
<li>
<p>해시 값 길이</p>
<ul>
<li>
<p>Hash Value는 [0-9, a-z, A-Z]의 문자들로 구성되어 있음. 사용 가능한 문자의 갯수는
10 + 26 + 26 = 62 개이다.</p>
</li>
<li>
<p>Hash Value의 길이를 정하기 위해서는 62^n ≥ 3,650억 인 n의 최솟값을 찾아야 한다.</p>
</li>
<li>
<p>Hash Value의 길이와 해시함수가 만들 수 있는 URL의 갯수 사이의 관계</p>
<p>![](https://i.imgur.com/k1u5kAZ.png) </p>
<p>n=7이면 3.5조 개의 URL을 만들 수 있다.</p>
</li>
</ul>
</li>
<li><br/>
<p>해시함수 구현 방법</p>
<ol>
<li>해시 후 충돌 해소</li>
</ol>
<p>![](https://i.imgur.com/dVrKXA6.png)</p>
<ul>
<li>
<p>손쉬운 방법은 잘 알려진 해시 함수를 이용하는 것이나, 아래의 가장 짧은 해시값조차도 7보다 길다.</p>
</li>
<li>
<p>이를 해결하기 위해, 처음 7개 글자만 이용하고, 충돌이 발생했을때는 충돌이 해소될 때까지 사전에 정한 문자열을 해시값에 덧붙인다.</p>
<ul>
<li>“데이터베이스”를 활용할 수 있는데, 이 경우에는 오버헤드가 크다.</li>
</ul>
<p> ![](https://i.imgur.com/Old3vmm.png)</p>
<ul>
<li>어떤 집합에 특정 원소가 있는지 검사할 수 있는, 확률론에 기초한 공간 효율이 좋은 “블룸필터”를 사용할 수도 있다.</li>
</ul>
</li>
</ul>
<ol start="2"><br/>
<li>base-62 변환</li>
</ol>
<ul>
<li>
<p>62진법을 쓰는 이유는 Hash Value에 사용할 수 있는 문자 갯수가 62개이기 때문.</p>
</li>
<li>
<p>0은 0으로, 9는 9로, 10은 a로, 11은 b로, 35는 z로, 36은 A로, 61은 Z로 대응시켜 표현함.</p>
</li>
<li>
<p>11157 (10) = 2 * 62^2 + 55 * 62^1 + 59 * 62^0 = [2, 55, 59] = [2, T, X] ⇒ 2TX (62)</p>
</li>
<li>
<p>따라서 단축 URL은 <a href="https://tinyurl.com/2TX"><a href="https://tinyurl.com/2TX">https://tinyurl.com/2TX</a></a> 가 된다.</p>
</li>
<li>
<p>두 접근법 비교</p>
<p>![](https://i.imgur.com/SyO2dTp.png)</p>
</li>
</ul>
</li>
</ul><br/>
<h2>URL 단축기 상세 설계</h2>
<ul>
<li>
<p>URL 단축기는 시스템의 핵심 컴포넌트임.</p>
</li>
<li>
<p>처리흐름이 논리적으로는 단순해야 하고, 기능적으로는 언제나 동작하는 상태가 유지되어야 함.</p>
</li>
<li>
<p>62진법 변환 기법을 사용해 설계한 예제</p>
<p>![](https://i.imgur.com/nj6IfXm.png)</p>
<ol>
<li>
<p>입력으로 긴 URL 받음</p>
</li>
<li>
<p>DB 해당 URL이 있는지 검사.</p>
</li>
<li>
<p>DB에 있다면, 해당 URL을 클라이언트에게 반환</p>
</li>
<li>
<p>DB에 없다면, 새로 접수된 것이므로 유일한 ID 생성해 DB 기본키로 사용</p>
</li>
<li>
<p>62진법 변환을 적용해서 ID를 단축 URL로 만든다.</p>
</li>
<li>
<p>ID, 단축 URL, 원래 URL로 새 DB 레코드를 만든 후 단축 URL을 클라이언트에 전달함</p>
</li>
</ol>
</li>
<li>
<p>예시</p>
<ul>
<li>
<p>입력된 URL: <a href="https://en.wikipedia.com/wiki/Systems_design">https://en.wikipedia.com/wiki/Systems_design</a></p>
</li>
<li>
<p>이 URL에 대해 ID 생성기가 반환한 ID는 2009215674938</p>
</li>
<li>
<p>이 ID를 62진수로 반환하면 zn9edcu</p>
</li>
<li>
<p>아래처럼 새로운 데이터베이스 레코드 생성</p>


ID | shortURL | longURL
-- | -- | --
2009215674938 | zn9edcu | https://en.wikipedia.com/wiki/Systems_design


</li>
<li>
<p>ID 생성기는, ID를 전역적 유일성(globally unique)이 보장되도록 만드는 역할을 하고, 이는 7장에서 ‘다중마스터복제’, ‘UUID’, ‘티켓서버’, ‘트위터 스노플레이크 접근법’ 으로 소개한 바가 있음</p>
</li>
</ul>
</li>
</ul>
<h2>URL 리디렉션 상세 설계</h2>
<ul>
<li>
<p>쓰기보다 읽기를 더 자주하는 시스템이라, &lt;단축 URL, 원래 URL&gt;의 쌍을 캐시해 저장하여 성능을 높임</p>
<p>![](https://i.imgur.com/lE303Re.png)</p>
</li>
<li>
<p>로드밸런서의 동작 흐름을 요약하면,</p>
<ol>
<li>
<p>사용자가 단축 URL을 클릭함</p>
</li>
<li>
<p>로드밸런서가 해당 클릭으로 발생한 요청을 웹서버에 전달함</p>
</li>
<li>
<p>단축 URL이 캐시에 있는 경우, 원래 URL을 바로 꺼내서 클라이언트에게 전달</p>
</li>
<li>
<p>캐시에 없을 경우, 데이터베이스에서 꺼냄</p>
</li>
<li>
<p>데이터베이스에서 꺼낸 URL을 캐시에 넣은 후 사용자에게 반환</p>
</li>
</ol>
</li>
</ul><br/><br/>
<h1>4단계 마무리</h1>
<ul>
<li>추가적으로 면접관과 이야기 할 거리
<ul>
<li>처리율 제한 장치: 엄청난 양의 URL 단축 요청이 밀려들어올 경우 무력화될 잠재적 보안 결함을 방지하는 방법 (4장 참조)</li>
<li>웹서버의 규모 확장: 본 설계는 무상태 웹계층을 기반으로 해서, 웹서버를 자유로이 증설하거나 삭제 가능함</li>
<li>데이터베이스의 규모 확장: DB를 다중화하거나 샤딩하여 규모 확장성 달성 가능</li>
<li>데이터 분석 솔루션: URL 단축기에 데이터 분석 솔루션을 통합해서 어떤 링크를 얼마나 많은 사용자가 클릭했는지, 언제 주로 클릭했는지 등 중요 정보를 알아낼 수 있음</li>
<li>가용성, 데이터 일관성, 안정성: 대규모 시스템이 성공적으로 운영되기 위해 반드시 갖추어야 할 속성들</li>
</ul>
</li>
</ul><br/><br/>
<h2>Reference</h2>
<ul>
<li>가상 면접 사례로 배우는 대규모 시스템 설계 기초, 알렉스 쉬 지음</li>
<li><a href="https://meetup.toast.com/posts/192"><a href="https://meetup.toast.com/posts/192">https://meetup.toast.com/posts/192</a></a></li>
<li><a href="https://hello-backend.tistory.com/161"><a href="https://hello-backend.tistory.com/161">https://hello-backend.tistory.com/161</a></a></li>
<li><a href="https://edgemesh.com/blog/difference-between-server-side-caching-and-client-side-caching-and-which-is-good-for-your-website"><a href="https://edgemesh.com/blog/difference-between-server-side-caching-and-client-side-caching-and-which-is-good-for-your-website">https://edgemesh.com/blog/difference-between-server-side-caching-and-client-side-caching-and-which-is-good-for-your-website</a></a></li>
</ul>
<!--EndFragment-->
</body>
</html>