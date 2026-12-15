# Canvas

Canvas is a web application for sharing photos and short notes as albums.

## Project Structure

- `client`: Next.js / React frontend
- `server`: Rust workspace
- `server/canvas-prod-fetch-albums`: AWS Lambda that returns album contents
- `docs`: System design and feature specifications

<br>
<div align="center">
<img alt="System architecture" src="/docs/img/architecture.svg">
</div>
<br>

## Development

Frontend:

```bash
cd client
npm ci
npm run dev
```

Backend:

```bash
cd server
cargo check
cargo test
```

To run the Lambda locally with a database connection, configure the environment variables and Cargo Lambda as described in the [fetch-albums README](server/canvas-prod-fetch-albums/README.md).

## Quality Checks

```bash
cd client && npm run lint && npm run build
cd ../server && cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-targets --all-features
```

GitHub Actions runs Rust formatting, Clippy, checks, tests, and `cargo audit`. When changes are pushed to `main`, it builds and deploys the Lambda.

## Documentation

- [System design](docs/design.md)
- [Feature specifications](docs/specification.md)
- [Backend README](server/canvas-prod-fetch-albums/README.md)
