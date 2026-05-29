# 🎯 RAVI VERMA — Complete Interview Preparation Roadmap

> **Goal:** Be fully prepared to answer every question an interviewer might ask based on your resume.
> **Strategy:** Cover each skill, project, and experience listed with deep understanding + common Q&A.

---

## 📋 TABLE OF CONTENTS

1. [Python](#1-python)
2. [JavaScript & TypeScript](#2-javascript--typescript)
3. [React.js](#3-reactjs)
4. [FastAPI](#4-fastapi)
5. [WebSocket & Real-Time Systems](#5-websocket--real-time-systems)
6. [Apache Kafka](#6-apache-kafka)
7. [Docker & DevOps](#7-docker--devops)
8. [Databases — PostgreSQL, MySQL, Redis](#8-databases--postgresql-mysql-redis)
9. [System Design](#9-system-design)
10. [DSA & Problem Solving](#10-dsa--problem-solving)
11. [Project Deep Dives](#11-project-deep-dives)
12. [Work Experience Q&A](#12-work-experience-qa)
13. [Behavioral & HR Questions](#13-behavioral--hr-questions)
14. [Certifications & Tools](#14-certifications--tools)

---

## 1. PYTHON

### 📚 Core Concepts to Master

#### 1.1 Python Fundamentals
- **Data Types:** list, tuple, dict, set, frozenset — differences & use cases
- **List Comprehensions vs Generator Expressions** — memory efficiency
- **`*args` and `**kwargs`** — how and when to use
- **Decorators** — how they work, writing custom decorators
- **Context Managers** — `with` statement, `__enter__`, `__exit__`
- **Lambda functions** vs regular functions
- **`map()`, `filter()`, `reduce()`**

#### 1.2 OOP in Python
- **Classes & Objects, `__init__`, `self`**
- **Inheritance, Multiple Inheritance, MRO (Method Resolution Order)**
- **`__str__` vs `__repr__`**
- **`@classmethod` vs `@staticmethod` vs instance method**
- **Abstract Classes — `abc` module**
- **Dunder (magic) methods: `__len__`, `__getitem__`, `__iter__`**

#### 1.3 Advanced Python
- **Generators & `yield`** — lazy evaluation
- **Async/Await (`asyncio`)** — event loop, coroutines, tasks
- **GIL (Global Interpreter Lock)** — why Python isn't truly multi-threaded
- **`threading` vs `multiprocessing` vs `asyncio`** — when to use which
- **Memory management** — garbage collection, reference counting
- **`functools` module** — `lru_cache`, `partial`, `wraps`

### ❓ Common Interview Questions — Python

| Question | Key Points to Cover |
|---|---|
| What is the GIL in Python? | Single thread executes at a time, I/O-bound vs CPU-bound workaround |
| Difference between `deepcopy` and `copy`? | Shallow vs deep — nested objects |
| What are Python generators? | `yield`, memory-efficient iteration, `next()` |
| Explain `@decorator` pattern | Wrapping functions, `functools.wraps` |
| How does `asyncio` work? | Event loop, coroutines, `await`, non-blocking I/O |
| Mutable vs Immutable objects? | list/dict mutable; int/str/tuple immutable |
| What is `__slots__`? | Memory optimization, prevents `__dict__` |
| Difference between `is` and `==`? | Identity vs equality |
| What is a closure? | Inner function captures outer scope variables |
| How does Python's garbage collection work? | Reference counting + cyclic GC |

---

## 2. JAVASCRIPT & TYPESCRIPT

### 📚 Core Concepts to Master

#### 2.1 JavaScript Fundamentals
- **`var` vs `let` vs `const`** — scope, hoisting
- **Closures** — real-world use cases
- **`this` keyword** — context in different situations
- **Prototypal Inheritance** — `prototype`, `__proto__`
- **Event Loop** — call stack, callback queue, microtask queue, Web APIs
- **Promises & `async/await`** — chaining, error handling
- **`Promise.all`, `Promise.race`, `Promise.allSettled`**
- **Destructuring, Spread operator, Rest params**
- **`Map` vs `WeakMap`, `Set` vs `WeakSet`**
- **Nullish Coalescing `??` vs `||`**

#### 2.2 TypeScript
- **Interfaces vs Types** — when to use each
- **Generics** — `<T>`, generic functions, constraints
- **`union` types, `intersection` types**
- **`Partial<T>`, `Required<T>`, `Pick<T>`, `Omit<T>`, `Record<K, V>`**
- **`as const`, `readonly`**
- **Enums** — const enums vs regular enums
- **`never` type, `unknown` vs `any`**
- **Type Guards** — `typeof`, `instanceof`, custom type guards

### ❓ Common Interview Questions — JS/TS

| Question | Key Points to Cover |
|---|---|
| Explain event loop in JavaScript | Call stack → Web API → Callback Queue → Microtask Queue |
| What is closure? Give an example | Function + its lexical scope, counter example |
| `==` vs `===`? | Type coercion vs strict equality |
| What is hoisting? | `var` declarations hoisted, `let`/`const` in TDZ |
| Explain `Promise.all` vs `Promise.allSettled` | Fail-fast vs collect all results |
| What are generics in TypeScript? | Reusable, type-safe components |
| Difference between `interface` and `type`? | Interface extendable, type for unions/intersections |
| What is `unknown` vs `any` in TS? | `unknown` requires type check before use |
| Explain debouncing vs throttling | Debounce: delay; Throttle: rate limit — your e-commerce example |
| What is the prototype chain? | Property lookup chain until `null` |

---

## 3. REACT.JS

### 📚 Core Concepts to Master

#### 3.1 React Fundamentals
- **JSX** — how it compiles to `React.createElement`
- **Virtual DOM** — reconciliation, diffing algorithm
- **Functional Components vs Class Components**
- **Props vs State**
- **Lifting state up**
- **Controlled vs Uncontrolled components**

#### 3.2 React Hooks (Most Asked!)
- **`useState`** — state updates are asynchronous
- **`useEffect`** — dependency array, cleanup function
- **`useRef`** — mutable reference, DOM access
- **`useContext`** — prop drilling solution
- **`useMemo`** — memoize expensive calculations
- **`useCallback`** — memoize functions
- **`useReducer`** — complex state management
- **Custom Hooks** — reusable logic extraction

#### 3.3 Performance Optimization
- **`React.memo`** — prevent unnecessary re-renders
- **`useMemo` vs `useCallback`** — when each is appropriate
- **Lazy loading** — `React.lazy()` + `Suspense`
- **Code splitting**
- **Key prop in lists** — why it matters

#### 3.4 Advanced Topics
- **React Context API** — global state
- **Error Boundaries**
- **React Router** — `BrowserRouter`, nested routes, `useNavigate`, `useParams`
- **State Management** — when to use Context vs Zustand vs Redux
- **Server-Sent Events (SSE) in React** — your Aether AI project

#### 3.5 Electron.js (From your internship)
- **What is Electron.js?** — Chromium + Node.js
- **Main Process vs Renderer Process**
- **IPC (Inter-Process Communication)** — `ipcMain`, `ipcRenderer`
- **Why Electron for dashboards?** — cross-platform desktop app with web tech

### ❓ Common Interview Questions — React

| Question | Key Points to Cover |
|---|---|
| What is Virtual DOM? | In-memory representation, batch updates, diffing |
| Explain `useEffect` cleanup | Return function from useEffect, prevent memory leaks |
| `useMemo` vs `useCallback`? | useMemo caches value; useCallback caches function |
| How do you prevent re-renders? | React.memo, useMemo, useCallback, key prop |
| What is prop drilling? | Passing props through many levels — Context/Zustand fix |
| Explain your custom hooks | Extract logic, reusable — give your task management app example |
| How did you implement SSE streaming? | EventSource API, onmessage handler, streaming chunks |
| How does React reconciliation work? | Diffing, keys, component tree update |
| Controlled vs uncontrolled inputs? | Controlled: state drives value; Uncontrolled: ref |
| What is `React.lazy`? | Dynamic import, code splitting, reduces initial bundle |

---

## 4. FASTAPI

### 📚 Core Concepts to Master

#### 4.1 FastAPI Basics
- **What is FastAPI?** — ASGI framework, based on Starlette + Pydantic
- **Why FastAPI over Flask/Django?** — async-first, auto docs, type hints
- **Path params, Query params, Request body**
- **Pydantic models** — validation, serialization
- **Dependency Injection** — `Depends()`
- **Response models** — `response_model` parameter

#### 4.2 Authentication & Security
- **JWT Authentication** — access tokens, refresh tokens, `python-jose`
- **OAuth2 with Password flow**
- **RBAC (Role-Based Access Control)** — your implementation
  - Roles: admin, user, viewer
  - Middleware to check permissions
  - Decorator-based guards
- **Password hashing** — `bcrypt`, `passlib`

#### 4.3 Async & Performance
- **`async def` vs `def` in FastAPI** — when to use each
- **Background Tasks** — `BackgroundTasks`
- **Lifespan events** — startup/shutdown (`@asynccontextmanager`)
- **Connection pooling** — `asyncpg` for PostgreSQL
- **Rate Limiting** — `slowapi` or custom middleware
- **CORS** — `CORSMiddleware`

#### 4.4 Server-Sent Events (SSE)
- **How SSE works** — `text/event-stream`, `StreamingResponse`
- **Why SSE over WebSocket for LLM?** — unidirectional, simpler, HTTP-compatible
- **Implementation** — `StreamingResponse` with async generator

```python
# SSE Example you should know
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

async def stream_generator():
    async for chunk in llm.stream(prompt):
        yield f"data: {chunk}\n\n"

@app.get("/stream")
async def stream():
    return StreamingResponse(stream_generator(), media_type="text/event-stream")
```

### ❓ Common Interview Questions — FastAPI

| Question | Key Points to Cover |
|---|---|
| Why FastAPI over Flask? | Async support, auto OpenAPI docs, Pydantic validation, performance |
| How did you implement RBAC? | Roles in DB, JWT claims, Depends() guard functions |
| What is Pydantic? | Data validation via type annotations, BaseModel |
| Explain JWT authentication flow | Login → issue token → client sends in header → verify |
| How did you handle 50+ concurrent requests? | Async endpoints, connection pooling, Redis caching |
| What is `Depends()` in FastAPI? | Dependency injection — auth, DB session, pagination |
| How does streaming work in your LLM app? | StreamingResponse + async generator + Groq SDK |
| What is rate limiting and how did you add it? | slowapi library, per-IP limits, 429 responses |
| How do you handle errors in FastAPI? | `HTTPException`, custom exception handlers |
| What is ASGI? | Async Server Gateway Interface — vs WSGI |

---

## 5. WEBSOCKET & REAL-TIME SYSTEMS

### 📚 Core Concepts to Master

#### 5.1 WebSocket Fundamentals
- **HTTP vs WebSocket** — full-duplex, persistent connection
- **WebSocket handshake** — Upgrade header, 101 Switching Protocols
- **`ws://` vs `wss://`** — security
- **Connection lifecycle** — `onopen`, `onmessage`, `onerror`, `onclose`
- **Ping/Pong** — keep-alive mechanism
- **Reconnection strategy** — exponential backoff

#### 5.2 Low-Latency Dashboard Design
- **How you monitored 100+ sensors** — architecture
  - Sensors → WebSocket server → Client (React/Electron)
  - Data aggregation, throttling updates
- **Binary vs text frames** — efficiency
- **Connection pooling for WebSocket**
- **Handling disconnections gracefully**

#### 5.3 WebSocket vs SSE vs Long Polling

| Feature | WebSocket | SSE | Long Polling |
|---|---|---|---|
| Direction | Bidirectional | Server→Client only | Server→Client |
| Protocol | WS/WSS | HTTP | HTTP |
| Overhead | Low (after handshake) | Low | High |
| Use Case | Chat, sensors, games | LLM streaming, notifications | Simple updates |
| Reconnect | Manual | Auto (browser) | Manual |

### ❓ Common Interview Questions — WebSocket

| Question | Key Points to Cover |
|---|---|
| How does WebSocket differ from HTTP? | Persistent, bidirectional, low overhead after handshake |
| How did you handle 100+ sensor connections? | WebSocket server, event-driven, Kafka pipeline |
| What is low-latency design? | Minimize hops, binary protocol, async processing |
| How do you handle WebSocket reconnection? | Exponential backoff, connection state management |
| Why use WebSocket for sensors vs REST polling? | Real-time, no request overhead per update |
| How do you secure WebSocket connections? | WSS (TLS), token auth on connect, origin check |

---

## 6. APACHE KAFKA

### 📚 Core Concepts to Master

#### 6.1 Kafka Fundamentals
- **What is Kafka?** — Distributed event streaming platform
- **Core concepts:**
  - **Topic** — named channel for messages
  - **Partition** — ordered, immutable sequence of records
  - **Offset** — position of a message in a partition
  - **Producer** — publishes messages to topics
  - **Consumer** — reads messages from topics
  - **Consumer Group** — parallel consumption, each partition to one consumer
  - **Broker** — Kafka server node
  - **ZooKeeper / KRaft** — cluster coordination

#### 6.2 Kafka Architecture
- **Leader-Follower replication** — fault tolerance
- **Retention policy** — time-based, size-based
- **At-least-once vs exactly-once delivery**
- **Partitioning strategy** — key-based, round-robin
- **`acks` setting** — 0, 1, all (reliability vs speed)

#### 6.3 Your Kafka Pipeline (1000+ data points/sec)
- **Producers:** Sensors/FastAPI → Kafka topics
- **Consumers:** Kafka → Processing service → WebSocket → Dashboard
- **Why Kafka?** — decoupled producers & consumers, replay, throughput
- **How you achieved 1000+ msg/sec:**
  - Batch producers
  - Partition tuning
  - Async consumers
  - Compression (snappy/lz4)

#### 6.4 Kafka vs Other Message Queues

| Feature | Kafka | RabbitMQ | Redis Pub/Sub |
|---|---|---|---|
| Throughput | Very High | Medium | High |
| Message Retention | Persistent | Until consumed | Not persistent |
| Replay | Yes | No | No |
| Use Case | Event streaming | Task queues | Simple pub/sub |

### ❓ Common Interview Questions — Kafka

| Question | Key Points to Cover |
|---|---|
| What is Kafka and why did you use it? | High-throughput, decoupled, replayable event streaming |
| Explain Kafka partition and offset | Partition = parallelism; Offset = message position |
| How did you process 1000+ events/sec? | Partitions, batch processing, async consumers |
| What is a consumer group? | Parallel consumption, each partition to one consumer in group |
| At-least-once vs exactly-once? | Idempotent producers + transactional API for exactly-once |
| What happens if a Kafka broker fails? | Leader election among replicas, follower becomes leader |
| How do you handle message order? | Single partition guarantees order within partition |
| Kafka vs RabbitMQ? | Kafka: streaming/retention; RabbitMQ: task queues |

---

## 7. DOCKER & DEVOPS

### 📚 Core Concepts to Master

#### 7.1 Docker Fundamentals
- **What is Docker?** — containerization, OS-level virtualization
- **Docker vs VM** — shares host kernel, lightweight, faster
- **Dockerfile** — `FROM`, `RUN`, `COPY`, `CMD`, `ENTRYPOINT`, `ENV`, `EXPOSE`
- **Docker Image vs Container** — image is blueprint, container is instance
- **Docker layers** — each instruction is a layer, caching
- **Multi-stage builds** — smaller production images

#### 7.2 Docker Compose
- **`docker-compose.yml`** — services, networks, volumes
- **How you used it** — FastAPI + PostgreSQL + Redis + Kafka all in compose
- **`depends_on`** — service dependencies
- **Environment variables** — `.env` file
- **Named volumes** — data persistence

#### 7.3 Optimizing Docker Workflows (Your intern task)
- **.dockerignore** — exclude unnecessary files
- **Layer caching** — order instructions to maximize cache hits
  - `COPY requirements.txt` first, then `pip install`, then `COPY .`
- **Alpine images** — smaller base images
- **Health checks** — `HEALTHCHECK` instruction

#### 7.4 CI/CD with GitHub Actions
- **What is CI/CD?** — Continuous Integration/Delivery
- **GitHub Actions workflow** — `.github/workflows/*.yml`
- **Key components:** `on:`, `jobs:`, `steps:`, `uses:`, `run:`
- **Your pipeline:**
  1. Push to `main` → trigger workflow
  2. Run tests
  3. Build Docker image
  4. Deploy to Render (backend) / Vercel (frontend)
- **Secrets management** — `${{ secrets.VARIABLE }}`

#### 7.5 Deployment Platforms
- **Vercel** — frontend, serverless functions, edge network
- **Render** — backend services, managed PostgreSQL, free tier
- **Environment variables** on Render/Vercel

### ❓ Common Interview Questions — Docker/DevOps

| Question | Key Points to Cover |
|---|---|
| What is Docker and why use it? | Consistency across environments, isolation, portability |
| Docker vs Virtual Machine? | VMs: full OS; Docker: shares kernel, lighter, faster |
| Explain multi-stage Docker builds | Separate build & runtime stages → smaller image |
| How did you optimize Docker workflows? | Layer caching, .dockerignore, Alpine images |
| What is Docker Compose? | Multi-container orchestration, local dev environment |
| Explain your CI/CD pipeline | GitHub push → Actions → test → build → deploy |
| What is RBAC? | Role-based permissions, restrict access by user role |
| How do you store secrets in CI/CD? | GitHub Secrets, env vars, never hardcode |
| What's the difference between `CMD` and `ENTRYPOINT`? | CMD: default args; ENTRYPOINT: fixed executable |

---

## 8. DATABASES — PostgreSQL, MySQL, Redis

### 📚 Core Concepts to Master

#### 8.1 PostgreSQL / SQL
- **DDL vs DML vs DCL** — CREATE/INSERT/GRANT
- **JOINS** — INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF
- **Indexes** — B-tree, Hash, when to use, composite indexes
- **Transactions** — ACID properties
  - **Atomicity** — all or nothing
  - **Consistency** — valid state
  - **Isolation** — concurrent transactions
  - **Durability** — committed data persists
- **Isolation levels** — READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
- **Window functions** — `ROW_NUMBER()`, `RANK()`, `PARTITION BY`
- **CTEs** — `WITH` clause
- **Subqueries vs JOINs** — performance trade-offs
- **`EXPLAIN ANALYZE`** — query optimization
- **Normalization** — 1NF, 2NF, 3NF, BCNF

#### 8.2 Supabase
- **What is Supabase?** — open-source Firebase alternative (PostgreSQL)
- **Row Level Security (RLS)** — policy-based access control
- **Supabase Auth** — built-in JWT auth
- **Real-time subscriptions** — how it works (Postgres logical replication)

#### 8.3 Redis
- **What is Redis?** — In-memory data store, key-value
- **Data structures:** String, Hash, List, Set, Sorted Set
- **Common use cases:**
  - **Caching** — your Aether AI (session caching)
  - **Session storage** — JWT blacklisting
  - **Rate limiting** — sliding window counter
  - **Pub/Sub** — real-time messaging
- **`TTL` (Time-To-Live)** — auto-expiry of keys
- **Cache invalidation strategies** — TTL, write-through, write-behind
- **Redis vs Memcached** — Redis has persistence + data structures

#### 8.4 SQL Query Practice

```sql
-- Questions you should be able to write easily:

-- 1. Top N users by some metric
SELECT user_id, COUNT(*) as total_requests
FROM api_logs
GROUP BY user_id
ORDER BY total_requests DESC
LIMIT 10;

-- 2. Running total (window function)
SELECT date, amount,
       SUM(amount) OVER (ORDER BY date) as running_total
FROM transactions;

-- 3. Find duplicate records
SELECT email, COUNT(*) FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- 4. Self join (org hierarchy)
SELECT e.name as employee, m.name as manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### ❓ Common Interview Questions — Databases

| Question | Key Points to Cover |
|---|---|
| What are ACID properties? | Atomicity, Consistency, Isolation, Durability — give examples |
| INNER JOIN vs LEFT JOIN? | INNER: matching rows only; LEFT: all from left + matching |
| What is an index? When to use? | Speeds reads, slows writes, use on frequently queried columns |
| How did you use Redis in Aether AI? | Session caching, reduce DB load, rate limiting |
| What is connection pooling? | Reuse DB connections, `asyncpg` pool — your FastAPI impl |
| Difference between SQL and NoSQL? | Schema, ACID, relational vs document/key-value |
| What is Row Level Security in Supabase? | Per-row access policies, PostgreSQL-native |
| How do you prevent SQL injection? | Parameterized queries, ORMs, never concatenate user input |
| Cache invalidation strategies? | TTL, event-driven invalidation, write-through |

---

## 9. SYSTEM DESIGN

### 📚 Topics to Cover (Based on Your Projects)

#### 9.1 Real-Time Sensor Dashboard (Your Internship)
**Design: System to monitor 100+ sensors in real-time**

```
Sensors → Kafka Producer → Kafka Broker → Consumer → WebSocket Server
                                                           ↓
                                                    React/Electron Dashboard
```

- **Why Kafka?** Decouple sensor data ingestion from display
- **Scaling:** Add Kafka partitions as sensor count grows
- **Fault tolerance:** Kafka replication, WebSocket reconnect
- **Low latency:** In-memory state in consumer, push to WebSocket immediately

#### 9.2 LLM Chat Platform (Aether AI)
**Design: Chat platform with streaming, 50+ concurrent users**

```
Client (React) → FastAPI → Groq SDK (Llama 3)
                    ↓
              Redis (session cache)
                    ↓
            PostgreSQL (Supabase) — message history
```

- **Streaming:** SSE (Server-Sent Events) for token streaming
- **Concurrency:** Async FastAPI, async DB calls
- **Caching:** Redis for session data, reduce DB hits
- **Rate limiting:** Per-user request limits

#### 9.3 General System Design Concepts
- **Horizontal vs Vertical scaling**
- **Load balancers** — round-robin, least-connections
- **CAP theorem** — Consistency, Availability, Partition tolerance
- **CDN** — static asset delivery (Vercel edge)
- **Microservices vs Monolith** — trade-offs
- **API Gateway pattern**
- **Database sharding vs replication**

### ❓ System Design Questions to Practice

1. **Design a real-time notification system** (like your sensor dashboard)
2. **Design a chat application with streaming responses** (like Aether AI)
3. **Design a rate limiter** (you implemented this!)
4. **Design a URL shortener**
5. **How would you scale your Kafka pipeline to 10,000 sensors?**

---

## 10. DSA & PROBLEM SOLVING

### 📚 Topics to Master (LeetCode 50+)

#### 10.1 Data Structures
- **Arrays & Strings** — two pointers, sliding window
- **Hash Maps / Hash Sets** — O(1) lookup
- **Stacks & Queues** — monotonic stack, deque
- **Linked Lists** — fast/slow pointers, reversal
- **Trees** — BFS, DFS, binary search tree
- **Graphs** — BFS, DFS, topological sort, Union-Find
- **Heaps** — min/max heap, `heapq` in Python

#### 10.2 Algorithms
- **Binary Search** — template, on answer space
- **Recursion & Backtracking**
- **Dynamic Programming** — memoization, tabulation
- **Greedy algorithms**
- **Sorting** — merge sort, quick sort, time complexities

#### 10.3 Time & Space Complexity
- Know Big-O for every data structure operation
- Always analyze your solution before presenting

#### 10.4 Must-Solve Problems (for your level)

| Pattern | Problems |
|---|---|
| Two Pointers | Two Sum II, Container With Most Water |
| Sliding Window | Longest Substring Without Repeat, Max Sum Subarray |
| Binary Search | Search in Rotated Array, Find Peak Element |
| Stack | Valid Parentheses, Daily Temperatures |
| Hash Map | Two Sum, Group Anagrams, LRU Cache |
| Trees | Level Order Traversal, Lowest Common Ancestor |
| DP | Climbing Stairs, Coin Change, Longest Common Subsequence |
| Graphs | Number of Islands, Course Schedule |

---

## 11. PROJECT DEEP DIVES

### 🚀 Project 1: Aether AI — AI-Powered Chat Platform

**Be ready to explain every component!**

#### Architecture Overview
```
Frontend (React + TypeScript + Vercel)
    ↕ SSE (streaming) / REST
Backend (FastAPI + Python + Render)
    ↕
  ┌─────────────────────────────────────┐
  │  Groq SDK (Llama 3 LLM)            │
  │  Whisper (Speech-to-Text)           │
  │  Redis (session cache + rate limit) │
  │  PostgreSQL/Supabase (user data)    │
  └─────────────────────────────────────┘
```

#### Key Technical Decisions & Why

| Decision | Reason |
|---|---|
| SSE over WebSocket | LLM responses are server→client only; SSE simpler, HTTP-compatible |
| Groq SDK (Llama 3) | Fast inference, free tier, high throughput |
| Redis for caching | Reduce DB calls for active sessions |
| JWT + RBAC | Stateless auth, fine-grained permission control |
| Supabase/PostgreSQL | Managed PostgreSQL, built-in auth/RLS |
| Render for backend | Free tier, easy Docker deployment |
| GitHub Actions CI/CD | Automated test + deploy on push |

#### Questions You'll Face

1. **"Walk me through Aether AI architecture"** → Use diagram above
2. **"How does LLM streaming work?"** → Groq SDK streams tokens → async generator → SSE → React EventSource
3. **"How did you handle 50+ concurrent requests?"** → Async FastAPI, connection pooling, Redis caching
4. **"What is your RBAC implementation?"** → User roles in DB, JWT contains role, Depends() checks role
5. **"How does Whisper integration work?"** → Audio upload → Whisper API → transcript → LLM query
6. **"What challenges did you face?"** → Token streaming race conditions, Redis cache invalidation, CORS issues
7. **"How would you scale this to 10,000 users?"** → Horizontal scaling, load balancer, read replicas, CDN

---

### 🛒 Project 2: E-Commerce Storefront

#### Architecture Overview
```
React + TypeScript
    ↓
FakeStore REST API (20+ categories)
    ↓
localStorage (cart persistence)
```

#### Key Technical Decisions & Why

| Decision | Reason |
|---|---|
| Debounced search | Reduce API calls by 40% — wait for user to stop typing |
| localStorage cart | Persist cart without backend; sync across tabs |
| Reusable components | Reduced frontend rework by 30% |
| Category filtering | Better UX, reduce bounce rate |

#### Debouncing Implementation (Know this cold!)
```javascript
// Debounce hook you should be able to explain
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer); // cleanup!
  }, [value, delay]);
  
  return debouncedValue;
}
```

#### Questions You'll Face
1. **"How does debouncing reduce API calls?"** → setTimeout reset on each keystroke, only fires after delay
2. **"How did you implement cart persistence?"** → localStorage read on mount, write on every change
3. **"What is localStorage vs sessionStorage?"** → localStorage: persists after close; session: tab-only
4. **"How did you structure reusable components?"** → ProductCard, CartItem, FilterBar — props-driven

---

## 12. WORK EXPERIENCE Q&A

### 💼 Nanovistar Private Limited (Jan 2026 – Present)

**Q: Tell me about your role at Nanovistar.**
> I work as a Software Engineer Intern building real-time industrial dashboards. My main contribution was enhancing the dashboard using Electron.js and React to monitor 100+ sensors via WebSocket. I also engineered FastAPI services and Apache Kafka pipelines that process over 1000 telemetry data points per second in production. Additionally, I implemented RBAC authentication and optimized Docker workflows to improve performance for concurrent clients.

**Q: How did you achieve low-latency in your sensor dashboard?**
> Several strategies: First, using WebSocket for persistent bidirectional connection eliminates repeated HTTP handshake overhead. Second, Kafka decouples data ingestion from the display layer, so processing doesn't block the UI update. Third, we process data in-memory at the consumer level before pushing to the WebSocket, minimizing database round-trips. Finally, React's virtual DOM batches UI updates efficiently.

**Q: What is Electron.js and why was it used?**
> Electron.js is a framework that lets you build desktop applications using web technologies — specifically Chromium for the UI and Node.js for the backend. We used it because the dashboard needed to run as a desktop application on industrial computers (not a web browser), but we wanted to use React for the UI. Electron bridges that gap perfectly. It communicates between the UI (renderer process) and system-level code (main process) via IPC.

**Q: How did you implement RBAC?**
> I designed roles (admin, operator, viewer) stored in PostgreSQL. On login, the JWT token includes the user's role as a claim. Every protected FastAPI endpoint uses a `Depends()` function that extracts the role from the JWT and checks if it meets the required permission level. If not, it returns a 403 Forbidden. This keeps authorization logic centralized and clean.

---

### 💼 Cipher-School (Oct 2024 – Mar 2025)

**Q: What did you build at Cipher School?**
> I built a React-based task management application with full CRUD operations, status filtering (To-Do/In-Progress/Done), and localStorage-based state persistence so tasks survive page refresh. I also created a reusable component library — things like Button, Modal, Badge, FilterChip — that reduced development time by about 30% across the team.

**Q: How did you reduce frontend development time by 30%?**
> By building a comprehensive component library early in the project. Instead of each developer writing their own button or form components, we had standardized, well-documented components. This eliminated duplication, ensured consistent UI, and let developers focus on feature logic rather than styling.

**Q: How did you handle 25+ pull request reviews?**
> I followed a structured review process: first checking for functional correctness, then code style, then performance issues. For each PR, I left specific, actionable comments rather than vague feedback. I also used GitHub's suggestion feature to propose exact code changes, which made it faster for the author to accept improvements.

---

## 13. BEHAVIORAL & HR QUESTIONS

### 📖 STAR Method: Situation → Task → Action → Result

#### "Tell me about yourself"
> I'm Ravi Verma, a Full-Stack Software Engineer who recently completed my B.Tech in Computer Science from Lovely Professional University with a 7.9 CGPA. I'm currently interning at Nanovistar, where I build real-time industrial dashboards that process 1000+ data points per second using FastAPI, Kafka, WebSocket, and React. I also built Aether AI, an LLM-powered chat platform with streaming capabilities. I'm passionate about building high-performance, scalable systems.

#### "What is your biggest achievement?"
> Building the Kafka pipeline at Nanovistar that handles 1000+ telemetry data points per second in production. The challenge was designing a system that could ingest, process, and display sensor data with minimal latency. I researched Kafka's partitioning strategy, tuned producer batch sizes, and implemented async consumers. Seeing it run stably in production handling real industrial data was extremely rewarding.

#### "Describe a challenge you faced and how you solved it"
> During Aether AI, I faced an issue where streaming LLM responses would occasionally lose chunks due to SSE connection resets under high load. I diagnosed the root cause using async logging and found the issue was the generator not handling connection aborts gracefully. I added try/finally blocks to clean up resources and implemented client-side retry logic with exponential backoff. After that, the system handled 50+ concurrent streams reliably.

#### "Why do you want this role?"
> I'm looking for a role where I can deepen my full-stack skills while working on real-world, large-scale systems. Your company's work in [relevant area] aligns with my experience building real-time systems and LLM applications. I'm eager to contribute and grow.

#### "Where do you see yourself in 5 years?"
> I see myself as a strong backend/full-stack engineer, possibly specializing in distributed systems or AI-powered applications. I want to have contributed to production systems at scale and grown into a technical lead role.

#### Common Behavioral Questions to Prepare

| Question | Key Points |
|---|---|
| Team conflict situation? | Listen actively, find common ground, escalate if needed |
| Leadership experience? | Led component library creation at Cipher School |
| Learning something new quickly? | Learned Kafka in 2 weeks to implement pipeline |
| Failure you learned from? | Over-engineering a feature — learned to start simple |
| Working under pressure? | Production issue at Nanovistar, debugged live system |

---

## 14. CERTIFICATIONS & TOOLS

### 🛠️ Tools You Must Know Well

#### Git & GitHub
- **Core commands:** `git add`, `commit`, `push`, `pull`, `merge`, `rebase`
- **Branching strategy:** `main`, `develop`, `feature/xxx`
- **`git rebase` vs `git merge`** — linear vs merge commit history
- **Resolving merge conflicts**
- **`git stash`** — temporary save changes
- **Pull Request workflow** — review, approve, squash merge

#### Postman
- **Creating API collections**
- **Environment variables** — dev vs prod URLs
- **Pre-request scripts** — auto-attach JWT token
- **Testing assertions** — status codes, response body

#### SQL (IBM Certification)
- Practice writing: JOINs, subqueries, window functions, CTEs
- Understand: indexes, query optimization, EXPLAIN

#### Python/FastAPI (Udemy Certifications)
- You've built production code — be confident discussing it

### ❓ Certification Questions

| Question | Answer |
|---|---|
| What did you learn in your FastAPI course? | Async endpoints, Pydantic, JWT auth, SQLAlchemy |
| How has your SQL cert helped? | Writing efficient queries, understanding query plans |
| What is version control (Microsoft cert)? | Track changes, collaborate, branching, merging |

---

## 📅 PREPARATION SCHEDULE (4-Week Plan)

### Week 1 — Foundations
- [ ] Python (OOP, async, generators)
- [ ] JavaScript (event loop, closures, promises)
- [ ] TypeScript (generics, utility types)
- [ ] LeetCode: 10 easy problems (arrays, hash maps)

### Week 2 — Frameworks & Databases
- [ ] React.js deep dive (hooks, performance)
- [ ] FastAPI (auth, SSE, dependencies)
- [ ] PostgreSQL (joins, indexes, transactions)
- [ ] Redis (use cases, data structures)
- [ ] LeetCode: 10 medium problems (sliding window, binary search)

### Week 3 — Architecture & Projects
- [ ] WebSocket & Kafka concepts
- [ ] Docker & CI/CD pipeline explanation
- [ ] System design: sensor dashboard, LLM platform
- [ ] Practice explaining both projects out loud
- [ ] LeetCode: 10 medium problems (trees, graphs)

### Week 4 — Mock Interviews & Behavioral
- [ ] Full mock technical interview (1 hour)
- [ ] System design mock (45 min)
- [ ] Behavioral STAR stories (write 5)
- [ ] Revise weak areas
- [ ] Review all Q&A tables in this document

---

## 🎯 QUICK REFERENCE — 10 Questions Every Interviewer Will Ask

1. **"Walk me through your Aether AI project"** → Architecture, tech decisions, challenges
2. **"How does Kafka work?"** → Topics, partitions, consumer groups, why it scales
3. **"Explain RBAC in your implementation"** → Roles, JWT claims, Depends() guard
4. **"How did you handle concurrent requests?"** → Async FastAPI, Redis, connection pooling
5. **"What is the difference between WebSocket and SSE?"** → Bidirectional vs unidirectional
6. **"Explain React hooks you've used"** → useEffect, useState, useMemo, useCallback
7. **"How did you optimize Docker?"** → Layer caching, .dockerignore, multi-stage builds
8. **"What are ACID properties?"** → Atomicity, Consistency, Isolation, Durability + examples
9. **"How does JWT authentication work?"** → Sign token, send in header, verify signature
10. **"Why should we hire you?"** → 1yr production exp, real-time systems, LLM, full-stack

---

## 💡 FINAL TIPS

> **Tip 1:** Always structure answers: Problem → Approach → Result (for experience questions)

> **Tip 2:** For system design, always think: Scalability → Availability → Performance

> **Tip 3:** Mention real numbers from your resume: 100+ sensors, 1000+ msg/sec, 50+ concurrent, 30% reduction

> **Tip 4:** For coding, speak your thought process aloud before writing code

> **Tip 5:** Ask clarifying questions in system design — it shows senior-level thinking

> **Tip 6:** If you don't know something, be honest but explain how you'd find out

---

*Last Updated: May 2026 | Prepared for: Ravi Verma | Role: Full-Stack Software Engineer*
