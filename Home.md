Welcome to the jinwoo1225 wiki!



how to disable long press on mac
```shell
defaults write -g ApplePressAndHoldEnabled -bool false
```



터미널에 아래 명령어를 입력하여 공식문서에서 말해준 DefaultKeyBinding.dict 파일을 생성해준다.
```
mkdir -p ~/Library/KeyBindings/
vi ~/Library/KeyBindings/DefaultKeyBinding.dict
```
이렇게하면 vi 에디터가 열리고 i를 입력하면 입력모드로 바뀐다.
이 상태에서 아래와 같이 원화(₩)를 백틱으로 바꾸는 내용을 입력해준다.
```
{
    "₩" = ("insertText:", "`");
}
```