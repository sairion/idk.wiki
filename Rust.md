### Rust의 특징
> All values in Rust are stack allocated by default. Values can be boxed (allocated in the heap) by creating a Box<T>. A box is a smart pointer to a heap allocated value of type T.
[From](http://rustbyexample.com/std/box.html)


### Project Settings
- [Cargo의 convention](http://doc.crates.io/guide.html#project-layout)을 따르는 것이 가장 바람직한 듯 하다. 이를 따르지 않을 경우 `Cargo.toml`으로 타겟 이름을 지정해 줘야 하는데, 복잡한 프로젝트가 아니라면 컨벤션을 따르는 쪽이 훨씬 유연하게 코딩할 수 있을 듯 하다.
- `src/{bin/*, lib, main}.rs`, `examples`, `benches`, `tests`

### 모듈
- Crate와 Module은 약간 헷갈리는 개념이다. 관련된 명령어로 `use` `mod` `extern crate` 가 있다. 또한 visibility (`pub`)도 이해해야 할 것 같다.

### Test
`#[test]` 애트리뷰트를 작성함으로서 테스트 명세임을 명시할 수 있다. `cargo test` 시 `examples/` 와 `tests/` 를 빌드하게 된다. 

### IntelliJ-Rust
- 우상단의 run button 옆의 셀렉트버튼을 누르면 'Edit Configurations...' 다이얼로그가 나오는데 거기서 돌릴 Cargo 커맨드를 지정할 수 있다.