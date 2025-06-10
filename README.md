# Demo Rust PBKDF2

Demonstration of Rust PBKDF2 password hashing function.

* [Rust programming language](https://www.rust-lang.org/)

* [PBKDF2 crate](https://crates.io/crates/pbkdf2)

## Usage

The demo password is "toomanysecrets".

Run:

```sh
cargo run
```

Output:

```stdout
Create: $pbkdf2-sha256$i=600000,l=32$pEs3qcOF/9BpUPb5O3G1GA$gHb4erwabEH+6QERSey/fAutnhHU7Bjp0Ki+KGTKOZg
Verify: true
```

## PHC String Format

<https://github.com/simonepri/phc-format>

The PHC String Format is an attempt to specify a common hash string format that's a restricted & well defined subset of the Modular Crypt Format.

Example:

```txt
$pbkdf2-sha256$i=600000,l=32$pEs3qcOF/9BpUPb5O3G1GA$gHb4erwabEH+6QERSey/fAutnhHU7Bjp0Ki+KGTKOZg
```
