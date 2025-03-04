~~오랫만에 하면 늘 까먹는 것~~

cli에서 프라이빗 레포에 접근하는 방법에는 여러가지가 있지만, 이중 ssh에 대한 내용을 설명합니다.

깃헙 공식 문서는 [이쪽](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh)입니다.

1. private/public key 생성

```bash
# -f 옵션을 통해 파일 이름을 정할 수 있습니다. 다른 중요한 파일이 덮어씌워지지 않도록 주의합니다!
> ssh-keygen -t ed25519 -C "your_email@conalog.com" -f ~/.ssh/id_rsa
```
(보안을 위해서는 불편하더라도 passphrase 사용을 권장합니다.)

2. 공개키를 확인합니다.

```bash
> cat ~/.ssh/id_rsa_conalog.pub
ssh-ed25519 AAAAXXXXXXXXXXXXXXXX+XXXXXXXXXXX muhwang@conalog.com
```

3. 깃헙 프로필 설정에서 공개키를 저장합니다.

주소: https://github.com/settings/keys

우측 상단에 `New SSH Key` 버튼 클릭후 아래의 내용에 따라 입력합니다.

```plain
Title: 본인이 기억하기 쉬운 이름
Key Type: Authentication Key
Key: 2에서 확인한 공개키를 그대로 복사.
```

4. ssh를 사용해서 git clone
```plain
git clone git@github.com:Conalog/dev-docs.git
```

---

## 번외편

만약 id_rsa가 이미 있고, 별도로 사용하는 험난한 길을 선택했다면, [링크](https://stackoverflow.com/questions/4565700/how-to-specify-the-private-ssh-key-to-use-when-executing-shell-command-on-git)를 참고해서 설정해야 합니다.

1. `~/.ssh/config` 파일 수정

```plain
Host github.com-conalog
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_rsa_conalog
```

2. `git config` 수정

```plain
[URL "ssh://github.com-conalog:/conalog"]
        insteadOf = https://github.com/Conalog
```

이후 `git clone https://github.com/Conalog/dev-docs`만으로도 클론이 가능합니다.