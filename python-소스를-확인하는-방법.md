python의 객체를 serialize하는 방법은 많은 python 사용자들이 알고 있듯이 pickle이 있다. 
그러나 pickle을 사용하는 경우 약간 부족한 느낌이 든다. 일부 객체들을 처리할 수 없기 때문이다.
그래서 dill이란 모듈을 사용한다. 물론 dill이 만능은 아니다.ㅜ.ㅜ
또하나 dill은 pickle과 같이 python과 같이 배포되지 않기 때문에 설치를 해야 한다.

#### <dill의 설치 방법>
    $ pip install dill    # python 2.7을 사용하는 경우 또는 python 3.x만 깔려 있는 경우
    $ pip3 install dill  # python 3.x를 사용하는 경우

#### <pickle vs dill에서 lamba 함수를 처리하는 경우>
    maxInt = lambda x, y: x if x > y else y
    
    import pickle
    pickle.dumps(maxInt)

Traceback (most recent call last):
  File "<input>", line 1, in <module>
_pickle.PicklingError: Can't pickle <function <lambda> at 0x1055dd510>: attribute lookup <lambda> on __main__ failed

    import dill
    dill.dumps(maxInt)

b'\x80\x03cdill._dill\n_create_function\nq\x00(cdill._dill\n_load_type\nq\x01X\x08\x00\x00\x00CodeTypeq\x02\x85q\x03Rq\x04(K\x02K\x00K\x02K\x02KCC\x10|\x00|\x01k\x04r\x0c|\x00S....... 중간 생략 ...... 1bX\x02\x00\x00\x00dsq\x1ch\x12X\x0b\x00\x00\x00dill.sourceq\x1d\x85q\x1eRq\x1fX\x06\x00\x00\x00maxIntq h\x00(h\x0eh\x0fh\x0bNN}q!tq"Rq#uh\x0bNNh!tq$R0h#.' 

#### <dill을 이용할 경우 다음과 같이 사용하면 된다.>
    import dill as pickle

pickle과 호환성을 가지고 있기 때문에 위와 같은 import문을 통해 pickle을 간단히 대체할 수 있다.
dill은 한 가지 아주 유용한 기능을 덤으로 가지고 있다. 그것은 아래와 같이 python 소스를 볼 수 있다는 것이다.(단, build-in 함수는 불가능)

    import dill.source as ds
    def maxVal(x, y):
       return x if x > y else y
    maxVal(10, 5)

10

    print(ds.getsource(maxVal))
    def maxVal(x, y):
       return x if x > y else y

    maxInt = lambda x, y: x if x>y else y
    maxInt(3, 5)

5

    print(ds.getsource(maxInt))
    maxInt = lambda x, y: x if x>y else y

#### IPython을 사용하는 경우는 '??' 가 있어서 필요 없겠죠
