- offical : https://matplotlib.org/
- 많이 사용되는 데이터시각화 (Data Visualization) 라이브러리 패키지
#### matplotlib OS별 한글 처리
```
from matplotlib import font_manager, rc
import platform

if platform.system() == 'Windows':  # Windows
    font_name = font_manager.FontProperties(fname='C:/Windows/Fonts/malgun.ttf').get_name()
    rc('font', family=font_name)
else :  # MAC
    rc('font', family='AppleGothic')
```
#### matplotlib '-' 기호 표시
```
from matplotlib import rcParams
rcParams['axes.unicode_minus'] = False
```
- https://matplotlib.org/cheatsheets/
![https://matplotlib.org/cheatsheets](https://matplotlib.org/cheatsheets/_images/cheatsheets-1.png)

