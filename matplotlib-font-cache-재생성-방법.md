## 첫번째 방법
`
import matplotlib as mpl
print(mpl.get_cachedir())
`
#### 'cache디렉터리명'을 확인하고 디렉터리 내에 파일을 모두 삭제한다

#### Linux 또는 OSX 쉘 프롬프트에서 다음 명령 실행
`
rm -r cache디렉터리명/*   # 'cache디렉터리명'은 위에서 확인한 경로
`

## 두번째 방법
`
import matplotlib as mpl
mpl.font_manager._rebuild()
`
