# Claude Code Prompt — ManU4U News Ingester (Spring Boot)

Paste the following prompt into Claude Code to build the project.

---

## PROMPT START

Build a standalone Spring Boot 3.x application called `manu4u-news-ingester`. This is a scheduled news pipeline that fetches Manchester United news from RSS feeds, loads the full article text using Jsoup, and saves the output as plain `.txt` files with `.meta.json` sidecar files. There is no vector store, no embedding, no Spring AI — just clean file generation on a schedule.

---

## Project Purpose

This project feeds a Spring AI RAG knowledge base for the ManU4U Manchester United fan agent. It runs on a schedule (every 30 minutes by default), pulls the latest Man United news from RSS feeds, cleans the article text, and writes files to an output directory. The Spring AI app picks up those files separately via its own ingestion endpoint.

---

## Project Structure

```
manu4u-news-ingester/
├── src/
│   └── main/
│       ├── java/com/manu4u/ingester/
│       │   ├── ManU4UNewsIngesterApplication.java
│       │   ├── config/
│       │   │   └── IngesterConfig.java
│       │   ├── model/
│       │   │   ├── ArticleItem.java          (plain POJO)
│       │   │   └── ProcessedArticle.java     (JPA entity)
│       │   ├── repository/
│       │   │   └── ProcessedArticleRepository.java
│       │   └── service/
│       │       ├── RssFetcherService.java
│       │       ├── ArticleProcessorService.java
│       │       ├── FileWriterService.java
│       │       └── NewsIngestionScheduler.java
│       └── resources/
│           └── application.properties
├── pom.xml
└── README.md
```

---

## Exact Output File Format

Every article must produce exactly two files in the configured output directory:

**`{slug}.txt`** — plain prose, no markdown, no HTML, no bullet points:
```
Manchester United have confirmed the signing of [player] from [club]...

The deal, reportedly worth £XX million, was completed ahead of the deadline...
```

**`{slug}.meta.json`** — metadata sidecar:
```json
{
  "source": "{slug}",
  "contentType": "news",
  "url": "https://original-article-url.com/...",
  "pubDate": "2026-03-26T10:30:00Z",
  "feedSource": "BBC Sport"
}
```

The slug is derived from the article title: lowercase, hyphens instead of spaces, max 70 characters, alphanumeric and hyphens only. Example: `rashford-return-from-injury-confirmed`.

---

## Maven Dependencies (pom.xml)

Use Spring Boot 3.x. Include the following dependencies:

```xml
<!-- RSS parsing -->
<dependency>
    <groupId>com.rometools</groupId>
    <artifactId>rome</artifactId>
    <version>2.1.0</version>
</dependency>

<!-- HTML content extraction and cleaning -->
<dependency>
    <groupId>org.jsoup</groupId>
    <artifactId>jsoup</artifactId>
    <version>1.17.2</version>
</dependency>

<!-- JPA + H2 for deduplication tracking -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Web (for manual trigger endpoint) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Config properties binding -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

---

## application.properties

```properties
# Output directory for generated .txt and .meta.json files
ingester.output-dir=./output

# Schedule — cron expression (default: every 30 minutes)
ingester.schedule-cron=0 */30 * * * *

# Max new articles to process per feed per run
ingester.max-articles-per-feed=15

# Minimum article body length in characters (shorter = skip)
ingester.min-article-length=300

# H2 file-based DB so deduplication persists across restarts
spring.datasource.url=jdbc:h2:file:./data/tracker;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.h2.console.enabled=false

# Logging
logging.level.com.manu4u=INFO
```

---

## RSS Feeds

Hardcode these feeds in `IngesterConfig.java` as a `List<FeedConfig>`:

```
BBC Sport        → https://www.bbc.co.uk/sport/football/manchester-united/rss.xml
Sky Sports       → https://www.skysports.com/rss/12040
The Guardian     → https://www.theguardian.com/football/manchester-united/rss
Man Evening News → https://www.manchestereveningnews.co.uk/sport/football/manchester-united-fc/?service=rss
Daily Mirror     → https://www.mirror.co.uk/sport/football/rss.xml
```

Each `FeedConfig` has: `String url`, `String label`.

---

## Implementation Details

### `IngesterConfig.java`
- Annotate with `@ConfigurationProperties(prefix = "ingester")`
- Fields: `String outputDir`, `int maxArticlesPerFeed`, `int minArticleLength`
- Also define `List<FeedConfig>` feeds as a nested record or inner class
- Create the output directory on startup using `@PostConstruct` if it does not exist

### `ProcessedArticle.java` (JPA entity)
```java
@Entity
public class ProcessedArticle {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false, length = 1000)
    private String url;

    private String title;
    private LocalDateTime processedAt;
}
```

### `ProcessedArticleRepository.java`
- Extend `JpaRepository<ProcessedArticle, Long>`
- Add: `boolean existsByUrl(String url)`

### `ArticleItem.java` (POJO)
```java
public record ArticleItem(
    String title,
    String url,
    String pubDate,
    String summary,    // from RSS
    String feedLabel
) {}
```

### `RssFetcherService.java`
- Use `com.rometools.rome.io.SyndFeedInput` and `XmlReader` to parse each RSS feed URL
- For each entry extract: `title`, `link`, `publishedDate` (format to ISO-8601 string), `description` (strip HTML for the summary)
- Filter out any entries where `existsByUrl` returns true
- Limit to `maxArticlesPerFeed` entries per feed
- Return `List<ArticleItem>`
- Catch all exceptions per feed — log the error and continue to the next feed

### `ArticleProcessorService.java`
Use Jsoup to load and clean the full article body:

```java
public String loadArticleText(String url) {
    try {
        Document doc = Jsoup.connect(url)
            .userAgent("ManU4U-Bot/1.0")
            .timeout(10_000)
            .get();

        // Remove nav, header, footer, ads, scripts, sidebar
        doc.select("nav, header, footer, script, style, aside, .ad, .advertisement, .related, .comments").remove();

        // Extract the main article text
        String text = doc.select("article, .article-body, .story-body, main").text();
        if (text.isBlank()) {
            text = doc.body().text(); // fallback to full body
        }
        return text.trim();
    } catch (Exception e) {
        log.warn("Could not load full article from {}: {}", url, e.getMessage());
        return ""; // caller falls back to RSS summary
    }
}
```

Do NOT pre-chunk the text. The Spring AI app handles chunking (512 tokens with overlap). Save the full article as a single `.txt` file.

### `FileWriterService.java`
- Accept `ArticleItem` + cleaned body text
- Generate slug: lowercase title, replace non-alphanumeric with hyphens, collapse multiple hyphens, trim to 70 chars
- Skip writing if `{outputDir}/{slug}.txt` already exists (safety net on top of DB deduplication)
- Write `{slug}.txt` containing only the cleaned body text
- Write `{slug}.meta.json` using Jackson `ObjectMapper`, with fields: `source`, `contentType` (always `"news"`), `url`, `pubDate`, `feedSource`
- Log each file written: filename and character count

### `NewsIngestionScheduler.java`
- Annotate with `@Component`
- Inject all services
- The main run method annotated with `@Scheduled(cron = "${ingester.schedule-cron}")`
- Also expose a `@PostConstruct runOnStartup()` method that calls the same pipeline once immediately on startup so you don't have to wait for the first cron tick
- Pipeline per run:
  1. Log run start with timestamp
  2. For each feed: fetch items → for each item: load full text → fall back to summary if too short → write files → mark processed in DB
  3. Log run summary: total new articles written, total skipped

### Manual Trigger REST Endpoint
Add a simple `@RestController` with one endpoint so you can trigger a run manually without waiting for the schedule:

```
POST /admin/ingest/run
→ triggers the pipeline immediately, returns 200 with { "status": "started" }
```

---

## Slug Generation — Reference Implementation

```java
public String toSlug(String title) {
    return title.toLowerCase()
        .replaceAll("[^a-z0-9\\s-]", "")
        .trim()
        .replaceAll("[\\s-]+", "-")
        .substring(0, Math.min(title.length(), 70));
}
```

---

## Enable Scheduling

Annotate `ManU4UNewsIngesterApplication.java` with `@EnableScheduling`.

---

## Error Handling Rules

- If a feed is unreachable → log WARN, continue to next feed. Never crash the run.
- If Jsoup fails to load an article → fall back to the RSS `summary` field
- If the fallback summary is also shorter than `minArticleLength` → skip the article, log INFO
- If file writing fails → log ERROR, continue. Never stop the whole run.
- If the scheduler itself throws → catch at the top level, log ERROR, keep the scheduler alive

---

## README.md

Write a clear README covering:
- What this project does and how it fits into the ManU4U architecture
- Prerequisites (Java 21, Maven)
- Configuration (`application.properties` key reference)
- How to run: `./mvnw spring-boot:run`
- Manual trigger: `POST /admin/ingest/run`
- Output file format (`.txt` + `.meta.json` explanation)
- How the Spring AI app consumes these files

---

## Important Constraints

- Spring Boot 3.x, Java 21
- Maven (not Gradle)
- Do NOT include Spring AI, vector stores, or embedding code — this project only generates files
- Output `.txt` files must be plain text — no markdown, no HTML
- All RSS feeds must be tried even if some fail
- The H2 database must be file-based (not in-memory) so deduplication survives app restarts
- The app must start cleanly even if the output directory does not exist yet

---

## PROMPT END
