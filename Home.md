Welcome to the StockAnalysisInPython wiki!

1. ETF 전 종목 추가  (https://finance.naver.com/sise/etf.naver)
'A122630', 'A252670', 'A233740', 'A250780', 'A225130', 'A280940', 'A261220', 'A217770', 'A295000', 'A176950'

2. 이평선 MACD 스토캐스틱 넣어서 종목 필터링하여 유니버스 구성하는 로직 

3. 2번에서 뽑은 유니버스 slack으로 아침 장 시작할때 slack 푸시

4. private으로 변경 (아래 참고)
   https://stackoverflow.com/questions/10065526/github-how-to-make-a-fork-of-public-repository-private

5. ret = cpOrder.BlockRequest() 의 return code가 5가 나오는 경우는 어떤건지 확인 필요. 국채선물10년인버스(A176590)를 살려고 하는데 5개를 사게 되면 대략 25만원 상당인데 예수금 이상을 주문할려고 하는건데 잔액 체크로직 의심 필요 
