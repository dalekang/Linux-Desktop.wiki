
# python에서 한글을 url에 쓰는 방법

`
import webbrowser as wb
import urllib.parse as up

naver_url = "http://search.naver.com/search.naver?query="
word = "파이썬"
search_word = up.quote_plus(word)
wb.open_new(naver_url + word)
`

