```sh
gg # 맨위로 이동
G  # 맨아래로 이동
:15           # 15번째 line으로 이동

v + 화살표로 지정      # block 지정
x                   # 잘라내기
y                   # 복사하기
yy                  # 1 line 복사하기
10 yy               # 10 lines 복사하기
dd                  # 1 line 잘라내기
10 dd               # 10 lines 잘라내기
p                   # 붙여넣기
< (shift+,)         # 해당 block 왼쪽으로 tab
> (shift+.)         # 해당 block 오른쪽으로 tab

u      # 실행취소 (뒤로)
ctrl+r # 실행취소를 취소 (앞으로)

i      # 수정모드
o      # 수정모드 w/ new line

수정모드에서 ctrl+p        # 자동완성

shift+화살표    # 단어만큼 이동

:set hlsearch # highlight search
/[문자열]       # 문자열 search
shift+3       # 커서에 있는 단어 highlight (search)
n             # 아래로 search
N             # 위로 search
:nohl         # highlight 제거

:vsplit [file_path] # 화면 세로 split (path 입력할 때 tab)
:vs [file_path]     # 화면 세로 split
:split [file_path]  # 화면 가로 split
ctrl+w+w            # 순방향 창 이동
ctrl+shift+w+w      # 역방향 창 이동

:set number
:set nonumber

:set paste       # 수정모드에서 ctrl+v할 때 자동 indent 없음
:set nopaste

:%s/[이전문자열]/[이후문자열]/gc # replace w/ check
:%s/[이전문자열]/[이후문자열]    # replace w/o check
:%s/[문자열]/gn # word count


:w
:wq
:q!
:wq!

esc
```