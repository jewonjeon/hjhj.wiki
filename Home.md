from bs4 import BeautifulSoup
from urllib.request import Request, urlopen
from urllib.parse import urlencode, quote_plus,unquote
import requests

url = 'http://apis.data.go.kr/B552584/ArpltnInforInqireSvc/getMsrstnAcctoRltmMesureDnsty'
queryParams = '?' + urlencode({quote_plus('serviceKey') : 	
'7uIewnVgHPoTIeXWWShPxX3waK2oeWaFGwa4n9GWi1kwFba41QQt7tlUmO+jERoWcyysjRieVGMrzLWhs2D3Gg==' 사용자 키 확인 
                               ,quote_plus('returnType'):'xml'
                               ,quote_plus('numOfRows') :'10'
                               ,quote_plus('pageNo'):'1'
                               ,quote_plus('stationName'):'주안'
                               ,quote_plus('dataTerm'):'DAILY'
                               ,quote_plus('ver'):'1.0'})
여러 값들 정리.
res = requests.get(url+queryParams)
soup = BeautifulSoup(res.content,'html.parser')
data = soup.find_all('item')
print(data)

for item in data:
    dataterm = item.find('pm25value')
    pm25value = item.find('datatime')
    print(pm25value.get_text())
    print(dataterm.get_text())미세먼지값만 뽑아냄