Welcome to the FastMulThreshold-DSA wiki!
bootnode-test.sh, gsmpc-test.sh: new automatic test scripts

build.sh, Makefile: modified compiled code script

gofmt.sh: new go fmt code script

go.mod, go.sum: newly added go mod files

LICENSE: license file

README.md: modified readme file

./bin/cmd/: Store compiled programs such as gsmpc, gsmpc-client

build: It is related to the compilation and is introduced by the Ethereum source code.

cmd: store the source code of the program module

crypto: Encryption related modules, introduced by Ethereum.

docker: docker related, no changes.

ethdb: related to level db, introduced by Ethereum.

internal:
Introduced by Ethereum, but modified, list.go/logger.go/map.go/path.go/sep.go is added in the common directory


node: Introduced by Ethereum.

p2p: Introduced by Ethereum.

rpc: Introduced by Ethereum, new files in the smpc directory are added. They are the rpc entry of the gsmpc program.

smpc: Completely add code to realize keygen/sign/reshare functions, etc.

smpc-lib: completely new code to implement algorithms such as gg18/gg20.

test: completely new, an automated test script is implemented, when the source code make all is completed, make is available
The gsmpc-test command runs.