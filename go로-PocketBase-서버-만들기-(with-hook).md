# 개요

js로 pocketbase를 띄우면 hook이나 migration의 변경에도 별도의 application build 과정이 필요하지 않고 dockerfile에서 파일 ADD 후 docker build만 수행하면 되는 장점이 있습니다.

하지만 js hook에서 지원하지 않는 기능들 ([testing](https://pocketbase.io/docs/go-testing/), [store, secret 등 기타 기능들](https://pocketbase.io/docs/go-miscellaneous/), [record proxy를 통한 type system](https://pocketbase.io/docs/go-record-proxy/) 등을 사용하기 위해서는 go 사용이 필수적이며, [go js engine](https://pocketbase.io/docs/js-overview/#javascript-engine) 위에서 돌아가는 js보다 더 나은 성능을 기대 할 수 있습니다.
추가로 js hook은 loading 순서, hook naming convention 등 file name에 제약이 있는 반면 go hook은 golang으로 코딩 할 떄 처럼 더 자유로운 개발이 가능합니다.

> [!WARNING]
> ~js로 생성된 migration, hook은 go에서 사용 할 수 없습니다~ jsvm plugin을 추가하면 사용 가능합니다


# TL;DR

pb-init 실행해서 scaffoling

```sh
go run github.com/crmin/pb-init@latest -r
```

또는,

```go
package main

import (
	// _ "{pkgPath}/pb_migrations"  // TODO: package path로 바꾸기
	"github.com/pocketbase/pocketbase"
	"github.com/pocketbase/pocketbase/plugins/migratecmd"
)

func main() {
	app := pocketbase.New()

	migratecmd.MustRegister(app, app.RootCmd, migratecmd.Config{
		Dir:         "./pb_migrations",
		Automigrate: true,
	})

	if err := app.Start(); err != nil {
		panic(err)
	}
}
```

또는 아래 명령으로 boilerplate code 자동 생성

```shell
bash <(curl -fsSL https://gist.githubusercontent.com/crmin/7b9e6b462b00cb692a74c9044bf99965/raw/0260ed4366e1367dff9ee62488bc002d7ecea2f8/pocketbase_init.sh) {PACKAGE_NAME}
```

package 이름은 통상적으로 git repo 이름을 사용합니다.

# 시작하기

go mod init 후 pocketbase pkg를 다운로드 합니다

```sh
go get github.com/pocketbase/pocketbase
```

pocketbase instance를 생성하고 `.Start()` 메소드를 호출하면 간단한 pocketbase 서버가 실행됩니다.

```go
package main

import "github.com/pocketbase/pocketbase"

func main() {
	app := pocketbase.New()
	if err := app.Start(); err != nil {
		panic(err)
	}
}
```

서버 실행은 pocketbase와 동일하게 할 수 있습니다.

```sh
go build -o pocketbase . && ./pocketbase serve
```

또는

```sh
go run . serve
```

# 마이그레이션

## 기능 추가

하지만 이렇게 pocketbase 서비스를 만들어도 `./pocketbase migrate` 명령이 동작하지 않고 `--help` 옵션에서도 `migrate` 없이 `serve`만 가능한 것을 확인 할 수 있습니다.

마이그레이션 수행을 위해서 `app.Start()` 이전에 migrate 명령을 추가해줍니다.

```go
package main

import (
	"github.com/pocketbase/pocketbase"
	"github.com/pocketbase/pocketbase/plugins/migratecmd"
)

func main() {
	app := pocketbase.New()

	// 여기에 마이그레이션 명령 추가
	migratecmd.MustRegister(app, app.RootCmd, migratecmd.Config{
		Dir:         "./pb_migrations",  // 마이그레이션 파일이 저장 되는 디렉토리 경로
		Automigrate: true,  // web ui에서 schema 변경되었을 때 자동 마이그레이션 파일 생성 여부
	})

	if err := app.Start(); err != nil {
		panic(err)
	}
}
```

## 마이그레이션 수행 및 적용

migrate 명령 추가 후 `./pocketbase migrate`를 수행하면 `pb_migrations` 디렉토리 아래에 `{timestamp}_collections_snapshot.go` 파일이 생성됩니다. js hook과 마찬가지로 가장 마지막 snapshot 파일만 남기고 모든 파일은 삭제해도 무방합니다.

코드에서 pb_migrations를 blank import해서 실행시 마이그레이션이 수행 되도록 합니다.

```go
package main

import (
	_ "{pkg_name}/pb_migrations"  // pkg name으로 pb_migrations 임포트
	"github.com/pocketbase/pocketbase"
	"github.com/pocketbase/pocketbase/plugins/migratecmd"
)

func main() {
	app := pocketbase.New()

	// 여기에 마이그레이션 명령 추가
	migratecmd.MustRegister(app, app.RootCmd, migratecmd.Config{
		Dir:         "./pb_migrations",  // 마이그레이션 파일이 저장 되는 디렉토리 경로
		Automigrate: true,  // web ui에서 schema 변경되었을 때 자동 마이그레이션 파일 생성 여부
	})

	if err := app.Start(); err != nil {
		panic(err)
	}
}
```

# hook 작성

[Extend with Go](https://pocketbase.io/docs/go-overview/) 문서를 참고해서 hook을 작성 할 수 있습니다.

# Inbound traffic 허용

기본적으로 외부 network의 inbound traffic을 허용하게 설정되어있는 pocketbase 바이너리와는 다르게 go pkg를 사용해서 서비스를 만들면 기본적으로 local network의 traffic만 허용하기 때문에 http 옵션과 함께 실행합니다.

```sh
./pocketbase serve --http=0.0.0.0
```

# docker build

```dockerfile
FROM golang:alpine AS builder

WORKDIR /go/src/app
COPY go.mod .
COPY go.sum* .
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o pocketbase .

FROM debian:trixie-slim

COPY --from=builder /go/src/app/pocketbase /


ENTRYPOINT ["/pocketbase"]
CMD ["serve", "--http=0.0.0.0:8090"]
```



# misc

## 실행시 Application Name와 URL 설정하기

`migratecmd.MustRegister()`과 `app.Start()` 호출 전 아래 코드를 실행합니다.

```go
m.Register(func(app core.App) error {
	settings := app.Settings()

	// for all available settings fields you could check
	// https://github.com/pocketbase/pocketbase/blob/develop/core/settings_model.go#L121-L130
	settings.Meta.AppName = "{app name}"
	settings.Meta.AppURL = "{app url}"

	return app.Save(settings)
}, nil)
```
