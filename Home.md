Welcome to the StockAnalysisInPython wiki!

1. ETF 전 종목 추가  (https://finance.naver.com/sise/etf.naver)
'A122630', 'A252670', 'A233740', 'A250780', 'A225130', 'A280940', 'A261220', 'A217770', 'A295000', 'A176950'

2. 이평선 MACD 스토캐스틱 넣어서 종목 필터링하여 유니버스 구성하는 로직 

3. 2번에서 뽑은 유니버스 slack으로 아침 장 시작할때 slack 푸시

4. private으로 변경 (아래 참고)
   https://stackoverflow.com/questions/10065526/github-how-to-make-a-fork-of-public-repository-private

5. ret = cpOrder.BlockRequest() 의 return code가 5가 나오는 경우는 어떤건지 확인 필요. 국채선물10년인버스(A176590)를 살려고 하는데 5개를 사게 되면 대략 25만원 상당인데 예수금 이상을 주문할려고 하는건데 잔액 체크로직 의심 필요 
그런데 대신증권 설명을 보면 5의 값은 리턴코드가 없음 (참고 : https://money2.daishin.com/e5/mboard/ptype_basic/Basic_018/DW_Basic_Read_Page.aspx?boardseq=60&seq=22329&page=1&searchString=&p=8827&v=8636&m=9508 )


# 분봉 데이터 수집 관련

## PyQT5 인터페이스로 전종목 크롤링 및 sqlite5 db에 저장
1. https://koos808.tistory.com/category/Stock/%EC%A3%BC%EA%B0%80%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%88%98%EC%A7%91
2. https://github.com/gyusu/Creon-Datareader

## 심플 코드 예시
https://financial-programming.tistory.com/20?category=904938