<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>아영코인노래방</title>
  <style>
    body {
      font-family: 'Pretendard', sans-serif;
      margin: 0;
      background-color: #f9f7f3;
      color: #3c2f27;
    }
    header {
      background: url('main-image.jpg') no-repeat center center/cover;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      text-align: center;
    }
    header h1 {
      font-size: 3em;
      background-color: rgba(0,0,0,0.5);
      padding: 20px;
      border-radius: 10px;
    }
    section {
      padding: 60px 20px;
      max-width: 960px;
      margin: auto;
    }
    .highlight {
      color: #8b5e3c;
      font-weight: bold;
    }
    .grid {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }
    .card {
      background-color: #fff;
      border-radius: 10px;
      padding: 20px;
      flex: 1 1 calc(50% - 20px);
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    footer {
      background-color: #e7e1d8;
      text-align: center;
      padding: 30px;
    }
  </style>
</head>
<body>

  <header>
    <h1>24시 즐거운 감성 공간<br>아영코인노래방</h1>
  </header>

  <section id="brand">
    <h2>브랜드 소개</h2>
    <p><span class="highlight">아영코인노래방</span>은 감성카페 인테리어와 무인 운영 시스템으로 24시간 언제든지 즐길 수 있는 공간입니다.</p>
  </section>

  <section id="franchise">
    <h2>가맹 안내</h2>
    <div class="grid">
      <div class="card">
        <h3>창업 조건</h3>
        <p>50평 이상 운영 가능</p>
      </div>
      <div class="card">
        <h3>가맹 혜택</h3>
        <p>50호점까지 할인 이벤트<br>로열티 할인 혜택 제공</p>
      </div>
      <div class="card">
        <h3>가맹 절차</h3>
        <p>상담 → 상권분석 → 계약<br>→ 인테리어 → 오픈</p>
      </div>
    </div>
  </section>

  <section id="location">
    <h2>매장 위치</h2>
    <p>가까운 매장을 검색해보세요. (지도 연동 예정)</p>
  </section>

  <section id="contact">
    <h2>가맹 문의</h2>
    <form>
      <label>이름: <input type="text" name="name"></label><br><br>
      <label>연락처: <input type="tel" name="phone"></label><br><br>
      <label>희망지역: <input type="text" name="region"></label><br><br>
      <label>문의내용:<br><textarea name="message" rows="5" cols="40"></textarea></label><br><br>
      <button type="submit">문의하기</button>
    </form>
  </section>

  <footer>
    <p>© 2025 아영코인노래방 | 인스타그램: @ayoung_coin</p>
  </footer>

</body>
</html>
