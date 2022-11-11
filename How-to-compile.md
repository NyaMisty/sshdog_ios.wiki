I've used this on M1 Mac:

1. MUST install go 1.18 as this depends on some internal struct
    ```
    brew install go@1.18
    brew unlink go
    brew link --force go@1.18
    ```
2. Do the building:
    ```
    CC=$(go env GOROOT)/misc/ios/clangwrap.sh CGO_ENABLED=1 GOOS=ios GOARCH=arm64 go build -ldflags "-w"
    ```
    Some note:
    - if you don't use CGO_ENABLED=1, it won't compile
    - if you use GOOS=darwin with CC wrap, because we are on go1.16+, it no longer compile and will report undefined symbol for `_darwin_arm_init_mach_exception_handler`
    - if you use GOOS=ios without CC wrap, on iOS it will report `/Library/Frameworks/Python.framework/Versions/3.6/Resources/Python.app/Contents/MacOS/Python Reason: image not found`
    - so you must use GOOS=ios with CC wrap and CGO_ENABLED=1

3. Sign using TrollStore's ldid & cert & entitlement on device