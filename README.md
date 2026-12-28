# 01. URL Shortener

A URL shortener turns a long web address into a short one that is easy to share. Bitly and TinyURL are well-known examples.

> This is a commonly taught reference design for this kind of service. It does not describe how Bitly or TinyURL work internally.

## 1. What it does

Someone submits a long link:

```
https://example.com/articles/2026/how-to-grow-tomatoes?ref=newsletter
```

The service stores it and returns a short link:

```
https://sho.rt/aB3xK9q
```

Anyone who opens the short link is sent to the long one. This is called a **redirect**: the server answers "go to this other address" and the browser follows. The last part, `aB3xK9q`, is the **code**.

## 2. Requirements

**What it must do (functional requirements)**

- Create a short link from a long link.
- Redirect a short link to its long link.
- Let the user pick their own code, called a **custom alias** (optional).
- Let a link expire at a chosen time (optional).
- Show a basic click count per link.

**How well it must do it (non-functional requirements)**

- Redirects are fast, because someone is waiting on every click.
- Redirects keep working when one server fails. This is **high availability**.
- A short link never silently changes where it points.

**Out of scope:** user accounts, billing, editing a link after creation, and detailed analytics such as country or device.

## 3. Estimates

Rough numbers come first because they decide which parts of the design matter.

**Assumptions**

- 100 million new links per month
- 100 redirects for every link created
- 30-day month, which is 30 × 86,400 = 2,592,000 seconds
- 500 bytes per stored link
- Links kept for 5 years
- Busiest moments are 5 times the average

**Traffic**

| What | Calculation | Result |
|------|-------------|--------|
| New links | 100,000,000 ÷ 2,592,000 | about 39 per second |
| Redirects per month | 100,000,000 × 100 | 10 billion |
| Redirects, average | 10,000,000,000 ÷ 2,592,000 | about 3,900 per second |
| Redirects, peak | 3,858 × 5 | about 19,000 per second |

Requests per second is often written **QPS** (queries per second).

**Storage**

| What | Calculation | Result |
|------|-------------|--------|
| Links after 5 years | 100,000,000 × 12 × 5 | 6 billion |
| Data | 6,000,000,000 × 500 bytes | 3 TB, before extra copies and indexes |

**Code length**

Codes use the 62 characters `0-9`, `A-Z` and `a-z`. Writing numbers with 62 symbols is called **base62**.

| Length | Possible codes |
|--------|----------------|
| 6 | 62⁶ ≈ 56.8 billion |
| 7 | 62⁷ ≈ 3.5 trillion |

Six characters would hold 6 billion links. Seven costs one more character and leaves far more room, so this design uses **7**.

**What the numbers say**

- There are 100 reads for every write, so the redirect path deserves the most care.
- 39 writes per second and 3 TB are modest. One good database server can hold this.
- 19,000 reads per second is the hard part, so **caching matters most**.

## 4. API

An **API** is the set of requests a program can send to the service.

### Create a link

```http
POST /api/v1/links
Content-Type: application/json

{
  "long_url": "https://example.com/articles/2026/how-to-grow-tomatoes",
  "custom_alias": "tomato-guide",
  "expires_at": "2027-06-30T00:00:00Z"
}
```

`custom_alias` and `expires_at` are optional.

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "code": "tomato-guide",
  "short_url": "https://sho.rt/tomato-guide",
  "long_url": "https://example.com/articles/2026/how-to-grow-tomatoes",
  "expires_at": "2027-06-30T00:00:00Z"
}
```

| Status | Meaning |
|--------|---------|
| 201 | Link created |
| 400 | The URL or alias is not valid |
| 409 | That alias is already taken |
| 429 | Too many requests from this client |

### Follow a link

```http
GET /tomato-guide
```

```http
HTTP/1.1 302 Found
Location: https://example.com/articles/2026/how-to-grow-tomatoes
```

| Status | Meaning |
|--------|---------|
| 302 | Redirect to the long link |
| 404 | No link has this code |
| 410 | The link existed but has expired or was taken down |

### Why 302 and not 301

- **301** means "moved permanently". Browsers may remember it by default, so repeat clicks can skip our server. That is less work for us, but those clicks are never counted, and an expired link may keep working in that browser.
- **302** means "found here for now". Browsers do not remember it by default, so each click normally reaches us.

This design needs click counts and expiry, so it uses **302**. The price is more traffic.

## 5. Data model

One table, `links`:

| Column | Type | Notes |
|--------|------|-------|
| `code` | varchar(30) | **Primary key**: the unique value used to find a row |
| `long_url` | text | Where the link points |
| `created_at` | timestamp | |
| `expires_at` | timestamp, may be empty | Empty means it never expires |
| `disabled` | boolean | True if the link was taken down for abuse |

Click counts live in a separate analytics store, so counting never slows down this table.

**Which database?** Every redirect asks one simple question: "what is the row for this code?" Two kinds of database answer it well:

- A **key-value store** finds a value by its key and little else. It spreads over many servers easily.
- A **relational database** stores tables with strict rules. It takes more work to spread over many servers.

This design picks a relational database, **PostgreSQL**. The estimates show one main server can handle the writes and the data. Its primary key rule also guarantees that two people can never claim the same alias. If the load grew many times over, a key-value store would become the better choice.

## 6. Architecture

```mermaid
flowchart LR
    Client["Client"] --> LB["Load balancer"]
    LB --> App["App servers"]
    App --> Cache["Cache"]
    App -->|"writes"| DB["Primary database"]
    App -->|"reads on cache miss"| Replica["Database replica"]
    DB -->|"copies changes"| Replica
    App -->|"asks for ID range"| IDGen["ID generator"]
    App -->|"click events"| Queue["Message queue"]
    Queue --> Worker["Analytics worker"]
    Worker --> Stats["Analytics store"]
```

| Part | Job |
|------|-----|
| **Load balancer** | Spreads requests over the app servers and skips broken ones |
| **App servers** | Run our code. They keep no permanent data, so we can add or remove them freely |
| **Cache** | Keeps popular links in memory, which is much faster than asking the database |
| **Primary database** | Holds the true copy of every link and takes all writes |
| **Database replica** | A copy of the primary that answers reads |
| **ID generator** | Hands out unique numbers that become codes |
| **Message queue** | Holds click events until something is ready to process them |
| **Analytics worker** | Reads click events and adds them up |
| **Analytics store** | Holds the click counts |

### Creating a link

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App server
    participant I as ID generator
    participant D as Primary database
    participant K as Cache
    C->>A: POST /api/v1/links
    A->>A: Check URL and rate limit
    opt ID range is running low
        A->>I: Ask for a range
        I-->>A: 10,000 unused IDs
    end
    A->>A: Turn next ID into a 7-character code
    A->>D: Insert code and long URL
    D-->>A: Saved
    A->>K: Store the new link
    A-->>C: 201 Created with short URL
```

1. The app server checks the URL and whether this client is sending too much.
2. It takes the next number from the range it already holds. It rarely has to ask the ID generator.
3. It turns that number into a code, inserts the row, and puts the new link in the cache.
4. With a custom alias, steps 2 and 3 use the alias instead. If the insert fails because the alias exists, the answer is 409.

### Following a link

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App server
    participant K as Cache
    participant R as Database replica
    participant Q as Message queue
    C->>A: GET /aB3xK9q
    A->>K: Look up aB3xK9q
    alt Cache hit
        K-->>A: Long URL
    else Cache miss
        K-->>A: Not here
        A->>R: Find row by code
        R-->>A: Row with long URL
        A->>K: Store it for next time
    end
    A-->>C: 302 to long URL
    A--)Q: Click event
```

1. A **cache hit** means the link was in the cache. The database is not touched.
2. A **cache miss** means it was not. The app server reads the replica, then saves the answer in the cache.
3. The redirect goes out, and the click event is sent without waiting for a reply.
4. An unknown code gets 404. An expired or disabled link gets 410.

## 7. Deep dives

### a. Making the short code

| Approach | How it works | Good | Bad |
|----------|--------------|------|-----|
| Hash and cut | Run the long URL through a **hash** (a function that turns any text into a fixed-size value) and keep 7 characters | No shared counter | Two URLs can give the same 7 characters, so every insert needs a check and a retry |
| Random code | Pick 7 random characters and check they are free | Simple, hard to guess | Needs a uniqueness check, and retries get more common as codes fill up |
| **Counter and base62** | Take the next number and write it in base62 | Generated codes never collide | Needs a shared counter, and codes in order are easy to guess |

**Chosen: counter and base62.** One shared counter could become a bottleneck, so the ID generator hands each app server a **range** of 10,000 numbers. The server uses them from memory and asks for more before it runs out.

Two weaknesses, and what to do about them:

- **Guessable codes.** If one link is `000001A`, the next is `000001B`, and anyone could walk through all of them. We scramble the number first, in a way that can be reversed, so every number still gets its own code. This hides the order but is not real security. Private pages still need a login.
- **Wasted numbers.** If a server crashes, the rest of its range is lost. That is harmless: 10,000 out of 3.5 trillion is almost nothing.

```python
ALPHABET = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
LENGTH = 7
SPACE = 62 ** LENGTH

# Any multiplier that shares no factor with 62 gives each ID its own code.
MULTIPLIER = 2_176_477_521_929
INVERSE = pow(MULTIPLIER, -1, SPACE)


def encode(link_id: int) -> str:
    if not 0 <= link_id < SPACE:
        raise ValueError("ID does not fit in 7 characters")
    number = link_id * MULTIPLIER % SPACE  # scramble
    code = ""
    for _ in range(LENGTH):
        number, digit = divmod(number, 62)
        code = ALPHABET[digit] + code
    return code


def decode(code: str) -> int:
    number = 0
    for char in code:
        number = number * 62 + ALPHABET.index(char)
    return number * INVERSE % SPACE  # undo the scramble


for link_id in (0, 1, 2, 61, 62, 6_000_000_000, SPACE - 1):
    assert decode(encode(link_id)) == link_id
```

**Custom aliases** must be 8 to 30 characters long. Generated codes are always exactly 7, so the two can never clash.

### b. Caching

The app server checks the cache first, reads the database on a miss, and then fills the cache. This pattern is called **cache-aside**.

**How big?** There are about 333 million redirects a day. Room for 20% of that many links is 333,000,000 × 0.2 × 500 bytes ≈ 33 GB, which fits in the memory of one large server.

**How much does it help?** Suppose 90% of lookups hit the cache. At peak the database then sees about 1,900 reads per second instead of 19,000.

- **When it is full:** remove the link that has gone unused the longest. This is **LRU** (least recently used).
- **How long to keep a link:** each entry gets a **TTL** (time to live), after which it is dropped. We use 1 hour, or the time left until the link expires if that is shorter. An expired link is therefore never served from the cache.
- **Very popular links:** one viral link can overload one cache server. Each app server can keep the hottest links in its own memory for a few seconds.
- **Unknown codes:** bots try random codes, and each one would reach the database. We cache "not found" too, for 60 seconds. Creating a link replaces any "not found" entry for its code.
- **Links taken down:** set `disabled` in the database, then delete the cache entry. App servers may still use their own copy for a few seconds.

### c. Scaling the database

**Step 1: replicas.** Reads are the heavy part, so add more copies to share them. If the primary fails, a replica can take its place.

Replicas run slightly behind the primary. This is **replica lag**. Someone could create a link, click it at once, and get a 404 because the replica does not have it yet. To avoid that, put each new link in the cache as soon as it is saved. If a code is missing from the replica, check the primary once before answering 404.

**Step 2: sharding, only if needed.** **Sharding** splits one table across several servers, with each holding part of the rows. We would choose the server from a hash of the `code`:

- Every redirect already knows the code, so it needs only one shard.
- Hashing spreads links evenly.
- Adding a shard later means moving rows. **Consistent hashing**, a way of assigning keys to servers, keeps that movement small.

At 39 writes per second and 3 TB, step 1 is enough. Sharding adds a lot of work, so it waits until the numbers demand it.

### d. Counting clicks

Adding 1 to a counter in the database on every click would mean up to 19,000 writes per second, many to the same few rows. Instead:

1. The app server sends a small event to the **message queue**: code and time.
2. The **analytics worker** reads events in batches, such as 1,000 at a time.
3. It adds each batch to the totals in the analytics store.

The cost is accuracy. Counts arrive a few seconds late. An event can be lost if a server crashes, or counted twice if the worker retries a batch. That is fine for a basic click count, but not for billing.

### e. When things fail

| What fails | What happens | What we do |
|------------|--------------|------------|
| An app server | Its current requests fail | The load balancer stops using it |
| The cache | Every read goes to the database | Run several cache servers so only part is lost, and limit database traffic while it refills |
| The primary database | New links cannot be saved | Promote a replica. Redirects keep working meanwhile |
| A replica | Less room for reads | Use the other replicas |
| The ID generator | No new ranges | App servers keep going on the range they hold |
| The message queue | Clicks cannot be recorded | Drop the events and keep redirecting |

The rule behind the table: **redirects come first**. Creating links and counting clicks can wait.

### f. Abuse and safety

- **Rate limiting:** cap how many links one client can create per minute. Answer 429 above the cap.
- **Harmful links:** short links hide where they lead, which suits scammers. Check new links against a list of known bad sites, and check old links again later, since a site can turn bad.
- **Allowed schemes:** accept only `http` and `https`. Others, such as `javascript:`, could run code in someone's browser.
- **Loops:** refuse long URLs that point back to `sho.rt`.

## 8. Trade-offs

| Decision | Chosen | Alternative | Why |
|----------|--------|-------------|-----|
| Redirect type | 302 | 301 | Clicks are counted and expiry works, at the cost of more traffic |
| Code length | 7 characters | 6 characters | Far more room for one extra character |
| Making codes | Counter, ranges and scramble | Random or hash | No collisions and no retries |
| Database | PostgreSQL | Key-value store | The load fits, and unique aliases are guaranteed |
| Scaling reads | Cache, then replicas | Sharding first | Much simpler, and enough for these numbers |
| Counting clicks | Queue and worker | Update a counter on each click | Redirects stay fast, but counts are late and approximate |

## 9. Exercises

Try each one before opening the hint.

**1. Traffic grows 10 times. What breaks first?**

<details>
<summary>Hint</summary>

Redo the estimates in section 3 with 1 billion links per month. Compare the new writes per second, peak reads and storage with what one primary database can take.

</details>

**2. Users want to change where a link points. What has to change?**

<details>
<summary>Hint</summary>

Look at every place that holds a copy of the long URL: the database, the replicas, the cache, and each app server's memory. How long could an old copy survive in each? Which requirement in section 2 would you rewrite?

</details>

**3. Users are on several continents, and redirects are slow for those far away. What would you move closer to them?**

<details>
<summary>Hint</summary>

Redirects only read data, and links never change. Which parts can be copied to each region, and which part should stay in one place?

</details>

**4. Customers now pay per click, so counts must be exact. What is wrong with the current design?**

<details>
<summary>Hint</summary>

Find each point in section 7d where an event can be lost or counted twice. What if every event had its own unique ID?

</details>

**5. Two people shorten the same long URL. Should they get the same code?**

<details>
<summary>Hint</summary>

Think about click counts and expiry dates. Then think about what you would need to look up, and index, on every create.

</details>
