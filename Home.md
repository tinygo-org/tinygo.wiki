[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

If you're looking for documentation, that's online [over here](https://tinygo.org).

Also, look at the sidebar for some random notes on TinyGo.

---

# Reference material for new TinyGo developers

## Intro
* [LLVM from a Go perspective](https://aykevl.nl/2019/04/llvm-from-go)
* [An introduction to LLVM in Go](https://blog.felixangell.com/an-introduction-to-llvm-in-go)
* [GopherAcademy: LLVM IR and Go ](https://blog.gopheracademy.com/advent-2018/llvm-ir-and-go)
* [Learning LLVM](https://www2.cs.sfu.ca/~wsumner/teaching/886/llvm.pdf) (pdf)
* http://notes.eatonphil.com/compiler-basics-llvm.html

## General
* [How a Go Program Compiles down to Machine Code](https://getstream.io/blog/how-a-go-program-compiles-down-to-machine-code) - Good overview how the mainline Go compiler operates

## Go SSA

* http://en.wikipedia.org/wiki/Static_single_assignment_form - A good intro to SSA in general
* [Online Go SSA viewer](https://golang-ssaview.herokuapp.com) - Paste Go code in the left pane, shows the Go SSA on the right
* [Go SSA documentation](https://godoc.org/golang.org/x/tools/go/ssa)

### Tip: Generating Go SSA from the command line

Go SSA can be generated from the command line by adding the `GOSSAFUNC`
variable to your environment for `go build`:

```
$ GOSSAFUNC=main go build -a src/examples/wasm/main/main.go
# runtime
dumped SSA to /usr/local/go/src/runtime/ssa.html
# command-line-arguments
dumped SSA to src/examples/wasm/main/ssa.html
```

The ssa.html file can be viewed using a browser:

```
$ ls -la src/examples/wasm/main/
total 156
drwxrwxr-x. 2 jc jc     72 May  6 18:51 .
drwxrwxr-x. 6 jc jc    125 May  6 18:50 ..
-rw-rw-r--. 1 jc jc   1304 May  6 18:50 index.html
-rw-rw-r--. 1 jc jc     55 May  6 18:50 main.go
-rw-rw-r--. 1 jc jc    254 May  6 18:50 README.md
-rw-r--r--. 1 jc jc 146489 May  6 18:51 ssa.html
```

### LLVM

* [What each of the LLVM command line tools do](http://llvm.org/docs/CommandGuide/)
* [Mapping High Level Constructs to LLVM IR](https://mapping-high-level-constructs-to-llvm-ir.readthedocs.io/en/latest/) ([source](https://github.com/f0rki/mapping-high-level-constructs-to-llvm-ir))
* [LLVM Programmers Manual](https://llvm.org/docs/ProgrammersManual.html)
* [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)
* [LLVM for Grad Students](http://www.cs.cornell.edu/~asampson/blog/llvm.html) - Some useful intro pieces in here, though it has a different focus
* [Quick intro to using LLVM Bugpoint](https://logan.tw/posts/2014/11/26/llvm-bugpoint/) - Useful for reducing test cases when LLVM crashes on a .ll or .bc file
* [How to submit an LLVM bug](http://llvm.org/docs/HowToSubmitABug.html)
---

# Related projects

* [go-llvm docs](https://godoc.org/llvm.org/llvm/bindings/go/llvm) - Docs for the official LLVM bindings for Go
* https://github.com/llir/llvm - Library for interacting with LLVM IR in pure Go