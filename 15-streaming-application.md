# Streaming Application

A worked example that pulls together everything from the earlier notes: CDN, message queues, priority queues, caching, scaling, and trade-offs. Examples of streaming apps: YouTube, Netflix, Hotstar, Prime Video, and even live calls like Zoom or Google Meet.

## 0. How to Approach a System Design Problem

| Tip | Why |
| --- | --- |
| Think out loud | Interviewers want to hear your reasoning |
| Clarify requirements first | You need to know exactly which features to design |
| Discuss trade-offs | Nobody expects a perfect solution, but they do want your choices explained |
| Use components for the right reasons | Don't add every component you know. Every component adds cost. |
| Design feature by feature | For a big system (say a whole LMS), design one feature at a time, then combine them |

## 1. Requirements (Scoped)

We are not designing login, reviews, ratings, or recommendations.

Only this: how does a video get from the source to the user's device, smoothly?

Goals:

- Low latency (the video starts quickly)
- No constant buffering
- Works on poor or changing networks
- Works on different devices (TV, laptop, mobile, watch)
- Efficient use of bandwidth and storage

## 2. Background Concepts

### 2.1 What is a video?

A video is a series of images (frames) plus audio.

### 2.2 FPS (Frames Per Second)

| FPS | Meaning | Effect |
| --- | --- | --- |
| 30 fps | 30 images per second | Smaller file |
| 60 fps | 60 images per second | Smoother, but a larger file |

### 2.3 How big is a video?

Example from the speaker (1 hour recording at 30 fps):

| Quality / content | Approx. size per hour | Per second |
| --- | --- | --- |
| HD, mostly still (talking head) | ~2 GB | ~0.57 MB |
| 4K | ~4 GB | ~1.1 MB |
| 4K, multi-camera | ~8 GB | ~2.2 MB |
| 4K, action-heavy scenes | ~16 GB | ~4.4 MB |

Size depends on resolution, frame rate, and how much is changing on screen.

### 2.4 Why not download the whole video first?

Downloading a 2 GB file before playing it:

- Adds huge latency (you wait before watching anything)
- Wastes bandwidth and storage if you only watch 10 seconds and leave

So we stream in small pieces instead.

## 3. How Streaming Works

### 3.1 Segments (chunks)

The video is split into small segments. The client pulls them one by one (the pull model, as in the message queue notes).

```mermaid
flowchart LR
    video["Full video"] --> s1["Segment 1"]
    video --> s2["Segment 2"]
    video --> s3["Segment 3"]
    video --> sn["Segment N"]
    s1 --> client["Client pulls segments one by one"]
    s2 --> client
    s3 --> client
    sn --> client
```

Benefits:

- Playback starts fast
- Client can pre-load the next few segments (buffer) so playback stays smooth
- No waste: only the parts you watch are downloaded

### 3.2 Protocols

Streaming typically runs over TCP, because TCP keeps data in sequence, which video needs.

| Protocol | Stands for |
| --- | --- |
| RTMP | Real-Time Messaging Protocol |
| RTSP | Real-Time Streaming Protocol |

Note: these are what the speaker names. Many modern video platforms also use HTTP-based streaming formats such as HLS and MPEG-DASH, which follow the same segment-based idea.

### 3.3 The problem: networks change

Even small segments can be heavy. A 4 MB-per-second stream will buffer on a weak connection. And our network keeps fluctuating (travelling, moving around the office, etc.).

Also, not every device needs 4K:

| Device | Reasonable quality |
| --- | --- |
| TV | 4K |
| Laptop | HD or 4K |
| Mobile / iPad | HD |
| Watch | 480p |

Lower resolution means smaller segments, which means faster loading.

## 4. Adaptive Bitrate Streaming (ABR)

Idea: store each segment in multiple resolutions, and let the player switch quality automatically based on current network speed.

```mermaid
flowchart LR
    source["Source (4K)"] --> split["Split into segments"]
    split --> r4k["4K"]
    split --> r1080["1080p"]
    split --> r720["720p"]
    split --> r480["480p"]
    split --> r240["240p"]
```

### The rule

| Condition | Action |
| --- | --- |
| Network throughput > bitrate of current segment | Switch up to better quality |
| Network throughput < bitrate of current segment | Switch down to lower quality |

### Example in action

The client keeps pulling the next segment. The CDN returns whichever quality matches the network at that moment.

```mermaid
sequenceDiagram
    participant Client
    participant CDN as CDN Server
    Note over Client: Network at 300 Mbps
    Client->>CDN: Request segment 1
    CDN-->>Client: Segment 1 in 4K
    Client->>CDN: Request segment 2
    CDN-->>Client: Segment 2 in 4K
    Note over Client: Network drops to 10 Mbps
    Client->>CDN: Request segment 3
    CDN-->>Client: Segment 3 in 480p
    Note over Client: Network recovers to 150 Mbps
    Client->>CDN: Request segment 4
    CDN-->>Client: Segment 4 in 1080p
    Note over Client: Network back to 300 Mbps
    Client->>CDN: Request segment 5
    CDN-->>Client: Segment 5 in 4K
```

The video never stops. The quality just goes up and down smoothly. This is exactly what the "Auto" option in YouTube or Netflix does. Choosing a fixed quality (720p, 480p) turns this off.

## 5. High-Level Architecture

Upload lands in origin storage. A transformation service cuts the video into segments and puts them on a priority queue. Workers turn each segment into one lower quality, and a second queue carries the finished segments out to a CDN. The client pulls from the nearest regional server.

```mermaid
flowchart TD
    source["1. Source / Upload Server"] --> origin["2. Origin Storage\noriginal video, for example 4K"]
    origin --> transform["3. Transformation Service\nsplits the video into segments"]
    transform --> qIn["4. Priority Queue 1\nsegments waiting to be converted"]
    qIn --> w1["5. Worker 1\n1080p"]
    qIn --> w2["5. Worker 2\n720p"]
    qIn --> w3["5. Worker 3\n480p"]
    qIn --> wN["5. Worker N\n240p"]
    w1 --> qOut["6. Priority Queue 2\nprocessed segments"]
    w2 --> qOut
    w3 --> qOut
    wN --> qOut
    qOut --> cdn["7. Distributed CDN"]
    cdn --> india["India server"]
    cdn --> us["US server"]
    cdn --> other["Other regions"]
    india --> client["8. Client\nTV, laptop, mobile, watch"]
    us --> client
    other --> client
```

### Step-by-step

| # | Component | What it does |
| --- | --- | --- |
| 1 | Source / upload server | Where the original video comes from |
| 2 | Origin storage | Stores the original (for example, 4K) video |
| 3 | Transformation service | Splits the video into segments |
| 4 | Priority queue (in) | Holds segments waiting to be converted. (The speaker asks you to think about why a priority queue, since some segments or videos may be more urgent than others.) |
| 5 | Workers | Separate services that each convert segments to one lower quality (1080p, 720p, 480p, 240p...) |
| 6 | Priority queue (out) | Holds the processed segments |
| 7 | Distributed CDN | Copies segments to servers in many regions |
| 8 | Client | Pulls segments from the nearest CDN server using adaptive bitrate |

Why queues and workers? Converting video is heavy (compute-intensive) work. Doing it asynchronously with a queue means uploads don't block, workers can be added or removed as needed, and failures can be retried.

Why a CDN? Users get data from the closest server (low latency), and the origin isn't overwhelmed.

## 6. Back-of-the-Envelope Math

Example video: 20 minutes, 4K, 60 fps, 50 GB source.

**Step 1: How many segments?**

- 20 minutes × 60 = 1,200 seconds
- 1 segment per second → 1,200 segments

**Step 2: Size per segment at each resolution**

| Resolution | Total size | Per segment (÷ 1,200) |
| --- | --- | --- |
| 4K | 50 GB | ~41.7 MB |
| 1080p | 20 GB | ~16.7 MB |
| 720p | 10 GB | ~8.3 MB |
| 480p | 5 GB | ~4.2 MB |
| 240p | 2.5 GB | ~2.1 MB |
| Total | 87.5 GB | ~73 MB (all versions of one second) |

So one video needs about 87.5 GB across all resolutions, and each second of video is about 73 MB once stored in every quality. That's large, so in practice segments can be split further and quality tiers tuned.

**Step 3: Scale with users**

| Users | What happens |
| --- | --- |
| ~100 | A single server can store and serve the video |
| 100,000+ | One server can't handle the requests, so we need more servers, regional CDN nodes, queues, and caching |

## 7. Scaling and Improvements

As users grow:

- Add more servers, and split traffic between them (load balancer)
- Use CDN servers by region so users fetch from the nearest one
- Use message queues to handle spikes in uploads and processing
- Add caching:
  - CDN-level cache: popular segments stay at the edge
  - Browser / client cache: the next segments are pre-loaded
- Monitor throughput, latency (P90, P99), CPU, and memory (see monitoring notes)

```mermaid
flowchart LR
    users["Many users"] --> lb["Load balancer"]
    lb --> edge["Nearest CDN server\nwith a cache of popular segments"]
    edge --> client["Client\npre-loads the next segments"]
    uploads["Upload spikes"] --> queue["Message queue"] --> workers["More workers"]
```

## 8. Where Each Earlier Topic Fits

| Concept from earlier notes | Used here for |
| --- | --- |
| Data-intensive vs compute-intensive | Serving video is data-intensive, while transcoding to many resolutions is compute-intensive |
| CDN | Delivering segments from the nearest server |
| Message queue | Buffering segments between the transformation service and workers |
| Priority queue | Processing urgent segments first |
| Pull model | The client pulls segments one at a time |
| Cache | CDN cache and client-side buffering |
| Load balancer | Spreading user requests across servers |
| Horizontal scaling | Adding more servers and workers as users grow |
| Monitoring | Tracking latency, throughput, and resource usage |

## 9. Key Takeaways

- Never download the whole video first. Stream it in small segments.
- Store each segment in multiple resolutions, and use adaptive bitrate streaming to switch quality with the network.
- Use a pipeline: storage → transformation service → queue → workers → queue → CDN → client.
- Queues and workers handle heavy video processing asynchronously.
- A CDN puts content close to users and cuts latency.
- Do the math (segments, sizes, users) before deciding how much infrastructure you need.
- In interviews, explain your trade-offs, and add only the components you can justify, because each one costs money.
- Your design may differ from this one. Practice and reading other designs is how your designs improve.

This is the final topic of the series. The transcript's opening recap listed the full path: what system design is, its components, data- vs compute-intensive apps, functional and non-functional requirements, DNS, APIs, SQL and NoSQL, caching, load balancing, replication and partitioning, the CAP theorem, message queues, fault tolerance, and monitoring.
