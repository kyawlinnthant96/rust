# Web Development with Rust

Rust has become a top-tier language for building high-performance, widespread web services.

## The Stack

- **Framework**: `axum` (built by the tokio team, ergonomic and fast).
- **Runtime**: `tokio`.
- **Serialization**: `serde`.

## Basic `axum` Service

**Cargo.toml:**
```toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### 1. Hello World Server

```rust
use axum::{
    routing::get,
    Router,
};

#[tokio::main]
async fn main() {
    // build our application with a single route
    let app = Router::new().route("/", get(|| async { "Hello, World!" }));

    // run it with hyper on localhost:3000
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    println!("Listening on {}", listener.local_addr().unwrap());
    axum::serve(listener, app).await.unwrap();
}
```

### 2. JSON API & Extractors

Axum uses "Extractors" to get data from the request.

```rust
use axum::{
    routing::{get, post},
    http::StatusCode,
    Json, Router,
};
use serde::{Deserialize, Serialize};

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/users", post(create_user));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

#[derive(Deserialize)]
struct CreateUser {
    username: String,
}

#[derive(Serialize)]
struct User {
    id: u64,
    username: String,
}

// Extractor: Json<CreateUser> deserializes the request body
async fn create_user(
    Json(payload): Json<CreateUser>,
) -> (StatusCode, Json<User>) {
    let user = User {
        id: 1337,
        username: payload.username,
    };

    // Return tuple: (Status Code, JSON Body)
    (StatusCode::CREATED, Json(user))
}
```

## State Management

Sharing database connections or config across handlers.

```rust
use axum::{extract::State, routing::get, Router};
use std::sync::{Arc, Mutex};

struct AppState {
    database_url: String,
    counter: Mutex<i32>,
}

#[tokio::main]
async fn main() {
    let shared_state = Arc::new(AppState {
        database_url: "postgres://...".to_string(),
        counter: Mutex::new(0),
    });

    let app = Router::new()
        .route("/", get(handler))
        .with_state(shared_state); // Inject state

    // ... run app
}

async fn handler(State(state): State<Arc<AppState>>) -> String {
    let mut counter = state.counter.lock().unwrap();
    *counter += 1;
    format!("Request #{} to db {}", counter, state.database_url)
}
```

## Next Steps / Exercises

1. Build a TODO API:
   - `GET /todos` - List all
   - `POST /todos` - Create new
   - `PATCH /todos/:id` - Mark as done
   - Use an `Arc<Mutex<Vec<Todo>>>` for in-memory storage initially.

2. Explore Middleware:
   - Add logging with `tower-http`.
   - Add CORS headers.
