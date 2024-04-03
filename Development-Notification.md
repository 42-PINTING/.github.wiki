## 참여한 사람들
FE          : 하주영, 원재윤
BE          : 김수환
PM & design : 이상원

## 레포지토리 
* Release : Release를 위한 레포지토리
* FE      : FE 개발을 위한 레포지토리
* BE      : BE 개발을 위한 레포지토리
* env     : env 보관 레포지토리

### Release
* 이 레포는 FE, BE를 합쳐 출시하는 public 레포지토리입니다.
* 개발 단계에서는 Release 레포를 ===절대 절대=== 건들지 않습니다.
* 아래 명령어를 입력하면 FE, BE, env가 최신상태로 업데이트 됩니다.
```makefile
make pull
```
### FE
* 이 레포는 FE 개발을 위한 public 레포지토리입니다. 
* main은 dev 레포로 이슈에 맞는 브랜치를 만들어 해결한 뒤에 main에 머지하는 것을 원칙으로 합니다.
* 아래 명령어를 입력하면 env 가 업데이트 됩니다.
```makefile
make env_update
```

### BE
* 이 레포는 BE 개발을 위한 public 레포지토리입니다. 
* main은 dev 레포로 이슈에 맞는 브랜치를 만들어 해결한 뒤에 main에 머지하는 것을 원칙으로 합니다.
```makefile
make env_update
```

### env
* 이 레포는 env를 보관하기 위한 private 레포지토리입니다.