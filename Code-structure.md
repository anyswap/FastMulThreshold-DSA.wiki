
## Code structure
```
├── LICENSE
├── Makefile
├── README.md
├── bin
├── bootnode-test.sh
├── build
├── build.sh
├── cmd
├── crypto
├── docker
├── ethdb
├── go.mod
├── go.sum
├── gofmt.sh
├── gsmpc-test.sh
├── internal
├── node
├── p2p
├── rpc
├── smpc
├── smpc-lib
└── test
```

## Code details

bin/cmd/: cmd programs such as gsmpc, gsmpc-client

build: It is related to the compilation and is forked from the go-ethereum source code.

cmd: store the source code of the program module

crypto: Encryption related modules, forked from the go-ethereum.

docker: docker files.

ethdb: forked from the go-ethereum.

internal: forked from the go-ethereum, modified, list.go/logger.go/map.go/path.go/sep.go is added in the common directory

node: forked from the go-ethereum.

p2p: forked from the go-ethereum.

rpc: forked from the go-ethereum, new code in the smpc directory, provide rpc service of the gsmpc program.

smpc: core code of keygen/sign/reshare functions, etc.

smpc-lib: core libs of gg18/gg20 algorithm.

test: test script.