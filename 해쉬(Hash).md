# Hash
 
일반적으로 의미 없는 것 잘게 썬 고기 요리라고 한다.
공학적으로 풀이하면 블록 길이에 맞추기 위해 메모리에 기입된 의미없는 정보.

0000000000000756af69e2ffbdb930261873cd71 와 같은 형태를 나타낸다. (nonce)

## hash가 암호화 기술에서의 의미

해시 브라운아라는 요리가 있다. 해시 브라운의 감자를 잘게 썰어 썪어서 만든 요리다. 이런 해시 브라운을 원래의 감자로 되돌릴 수 없고 어떤 감자로 만들었는지 알수 없다. 이부분이 중요하다. 이전의 값이 어떤 값인지 되돌릴 수 없고 이전의 값을 알수 없다.!
 
- 비가역성(inrrvbersibility)
- 단방향성 (one way)

![](http://postfiles4.naver.net/MjAxNjExMTFfNjcg/MDAxNDc4ODI5NjcxMjU1.btHlREILj46hC7TYBwZlsCDu7aUlhHYm1o4ysWjAvScg.QRaZv8aCE7AbH9X3826zT3nuHRr_W-iRNBv06Pg0emYg.PNG.korbitinc/hash.PNG?type=w773)

비트코인에서 채굴 작업은 이전의 해시 값을 알아내는 과정이라고 해도 맞을 것이다. 이전의 감자와 비슷한 감자를 게속 비교 가며 같은 감자를 맞추면 보상을 해준다.!

## 민감성

원정보에 아주 조금 변경이 이뤄지면 해기값은 전혀 다른 값이 된다.
완벽하게 같은 값을 hash하지 않는 다면, 동일한 hash값을 얻을 수 없다.

![](http://postfiles9.naver.net/MjAxNjExMTFfNDAg/MDAxNDc4ODMwNjA1MDA2.EeIHgfWC_iT1IjGRqSV2hkd0wRfjkMkney_SAGsffq0g.pEeyiq1iKComp8SFdHfepcI9TIljQF4sKPkx7Jd2_2og.PNG.korbitinc/loved.PNG?type=w773)

## 블록체인에서의 Hash

블록체인에서는 채굴을 점차 늘려 갈수록 전체 해쉬 길이를 늘림으로써 난이도를 증가시킨다. 그래서 초기보다 점점 채굴이 힘들어진다.(비트코인의 경우)
이 밖에도 블록체인에서의 hash는 여러가지 의미적 모순을 가진다.

### 모순점

1. 51% 곡격: 전체 해쉬의 50%가 넘는 해쉬를 보유한 집단이 나타나면 전체 코인 이동 정보에 잘못된 정보가 전달되거나 혹은 잘못된 정보를 만들수 있음.
2. 탈중앙화에 반하는 중앙화: 해쉬를 독점하는 단체가 발생될수 있음.
3. 경제성의 문제...