# rust-password-strength

A transparent, local-only password strength heuristic. It scores length and the presence of lowercase, uppercase, numeric, and symbol characters.

```sh
cargo run -- 'correct-horse-battery-9!'
cargo test
```

This is an educational heuristic, not a breach database, entropy estimator, or security guarantee. Avoid passing real passwords in shell commands because command history and process listings may expose them.

## License

MIT.
