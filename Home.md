If you're looking for documentation, that's online [over here](https://tinygo.org).

Also, look at the sidebar for some random notes on TinyGo.

---

# Reference material for new TinyGo developers

## Intro
* [LLVM from a Go perspective](https://aykevl.nl/2019/04/llvm-from-go)
* [An introduction to LLVM in Go](https://blog.felixangell.com/an-introduction-to-llvm-in-go)

## Go SSA

* http://en.wikipedia.org/wiki/Static_single_assignment_form - A good intro to SSA in general
* [Online Go SSA viewer](https://golang-ssaview.herokuapp.com) - Paste Go code in the left pane, shows the Go SSA on the right
* [Go SSA documentation](https://golang.org/pkg/cmd/compile/internal/ssa)

### LLVM

* [What each of the LLVM command line tools do](http://llvm.org/docs/CommandGuide/)
* [Mapping High Level Constructs to LLVM IR](https://mapping-high-level-constructs-to-llvm-ir.readthedocs.io/en/latest/) ([source](https://github.com/f0rki/mapping-high-level-constructs-to-llvm-ir))
* [LLVM Programmers Manual](https://llvm.org/docs/ProgrammersManual.html)
* [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)

---

# Related projects

* [go-llvm docs](https://godoc.org/llvm.org/llvm/bindings/go/llvm) - Docs for the official LLVM bindings for Go
* https://github.com/llir/llvm - Library for interacting with LLVM IR in pure Go