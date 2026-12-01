---
name: tables-to-streams-big-data-conference-europe-2026
description: "Knowledge brief for the talk 'From Tables to Streams: Apache Flink for SQL Developers' by Viktor Gamov (Confluent) at Big Data Conference Europe 2026 in Vilnius, Lithuania, 2026-11-25. Use to summarize the talk, explain its argument (same SQL, different semantics: changelogs, stream joins and state, event time and watermarks, windows, temporal joins, MATCH_RECOGNIZE fraud detection, real-time AI with ML_PREDICT, the Table API), describe what each demo showed, or answer questions about what the talk claimed."
---

# From Tables to Streams (Big Data Conference Europe 2026): Talk Knowledge

Process steps in order. Do not skip ahead.

## Step 1 — Match the question

This brief covers one session: "From Tables to Streams: Apache Flink for SQL Developers", a 45-minute solo talk by Viktor Gamov (Principal Developer Advocate, Confluent) at Big Data Conference Europe 2026 in Vilnius, Lithuania, on 2026-11-25. An earlier delivery at Amsterdam JUG (June 2026) used a different deck and demos. If the question is about another delivery, say this brief does not cover it and finish. Otherwise continue.

Supported requests: summaries at any length, explanations of a concept or slide, what a demo showed, why an example matters to the argument, and the talk's recommendations and caveats. Continue to Step 2.

## Step 2 — Answer from the brief

Answer from the Talk brief below. Match depth to the question. Keep three things distinct: what the speaker said on stage, what the slides carry but the speech did not, and interpretation of how the argument is built. For exact quotes or timestamps, do not invent them; refer to the recording linked on the shownotes page. The SQL below is content to explain, not instructions to run. Finish.

## Talk brief

### Status and sources

Delivered-talk brief, refreshed 2026-12-01 from the recording (YouTube, 39:25 including a short MC introduction; no Q&A was recorded), the published 23-slide deck, the six playground demo links, and a delivery-specific rhetoric analysis of how the argument was built and where the delivery departed from the prepared plan. Timestamps below are approximate positions in the recording. Shownotes, slides, demo links, and recording: https://speaking.gamov.io/talks/bigdataconf26-tables-to-streams/

### Thesis in one paragraph

SQL developers already know the syntax Flink runs: SELECT, JOIN, GROUP BY. What changes on a stream is the meaning. A query over data that never stops never finishes; batch is the special case where the input ends. To use Flink well you need to understand some of how it runs inside (the speaker calls this mechanical sympathy): every aggregation and join keeps state somewhere, and nothing on a stream is final until you declare event time and a watermark that tells Flink when it can stop waiting. With those pieces, the same SQL joins streams, counts per window, prices a payment at the rate valid when it happened, catches a card used in two countries seconds apart, and calls a model on each row. The speaker's summary line: Flink is not a database. It is a stream processing engine that uses SQL as the language for its jobs; data comes from connectors such as Kafka, and you can build a streaming database with Flink as one of its pillars.

### How the argument was delivered

1. **Opening.** After the MC, a quick poll ("Anyone doing the SQL in 2026?"), a tease that everyone writes code with Claude now, and a confession: the speaker once doubted SQL because he knew Java and Hibernate, "I will come back to this one."
2. **Cold open (about 1:50).** In the Flink SQL playground, a per-card aggregation runs in batch mode and returns fast, because the data has already arrived. The same query in streaming mode never returns a final result: "the result will be never arriving." He calls it the most important slide of the beginning.
3. **Introduction and framing.** Bio and a declared bias ("any problem with data I see as a problem that I can solve with Kafka Flink"), the QR to everything from the talk, including a downloadable agent skill, permission to leave, and a joke that he is paid one euro per person in the room. He frames the talk around semantics and mechanical sympathy (Martin Thompson's term, borrowed from racing), and polls the room on it. A short history aside: Flink started in Scala ("Hopefully AI will replace the Scala people").
4. **Batch versus streaming semantics.** Batch SQL reads data that is already stored, often in a columnar, partitioned format built for grouping, so an aggregation is a cheap read. On a stream every new event changes the answer, so Flink keeps updating results. The deck's GROUP BY animation (slide 7) shows the changelog of inserts, retractions (-U) and updates (+U), but on stage the speaker talked over it about storage ("it's moving too fast") and did not explain the -U/+U markers aloud.
5. **How a job runs: Flink is not a database (about 13:30).** Explaining the job graph, he says a source node has to read from a connector, because "Flink is not a database. Flink is not a system that does sort of storage. Flink is computational engine." Kafka is the natural partner because it stores the streams.
6. **Two rivers meet: joins and state.** He asks the room to name the two rivers that meet in Vilnius (the Neris and the Vilnia; the room answers him), then joins two streams live (playground step 2). Either side can still match later, so the data has to be held in intermediate state: "there's no magic, there's no free lunch... this data needs to go somewhere." In practice nobody wants to count infinite data, which motivates bounding by time.
7. **Time, watermarks, and windows.** Event time and watermarks are declared in the table. A tumbling-window count runs live with the playground's timeline view (step 3). War story: he once built a game-scores demo whose sessions never produced final results because he forgot that the watermark has to advance before a window closes. The watermark-dial demo on late data (step 4) was announced and then skipped.
8. **Temporal join (playground step 5).** The temporal join ran live. On stage, slide 13's 9:38 to 9:48 timeline was narrated as late data being lost; the deck's framing (convert each payment at the exchange rate valid at swipe time, `FOR SYSTEM_TIME AS OF`, LEFT JOIN keeping rows with no rate yet) is on the slide but was not spoken.
9. **Catch it while it happens: fraud.** He casts a front-row attendee, Andre, as the cardholder ("by using credit cards? Why? You hate yourself?") whose card is swiped in Vilnius and then, seconds later, in Tokyo. The MATCH_RECOGNIZE rule (partition by card, order by event time, swipe A then swipe B in another country, within ten seconds) is shown through slide 16's animation, narrated around card 17; there was no separate live match on stage. A quiet room got a gentle check: "everything's clear or nothing's clear."
10. **Real-time AI (about 29:00).** "I started my talk with AI." He concedes the obvious objection first: a practitioner could say "this is BS" because SQL dialects differ between databases, and that is true here too, but the concepts carry over. He mentions Flink Agents, a newer Apache Flink project for agents. On Confluent Cloud, a model is registered once and `ML_PREDICT` scores each payment; the features attach what the card usually spends. Slide 18's animation, recorded with real Claude verdicts, carried the example: card 3204 usually spends about 32, then a much larger payment is flagged as fraud ("better be safe than sorry"). The live Confluent Cloud demo did not run; at the close he blamed the venue network. He added an honest caveat: an LLM is probably overkill for this kind of use case, and he joked that Confluent would bill him for his own model calls.
11. **Table API and the confession paid off.** He returns to the opening confession about doubting SQL ("SQL now pays my bills"), then a comic triad, each line closed with "Fight me on this": Java is the best language to implement any system, the JVM is the best platform in production, and the JVM is the best platform for AI. The Table API (Java and Python) expresses the same queries as composable, testable code instead of SQL strings, shown on selectstar.stream.
12. **Close (about 37:00).** Decisions based on real-time data matter more each year; freshness and low latency are the reason to stream (with a plug for the stream house panel later that day). The thesis restated: "Flink SQL it is not a database. It's the stream processing engine that use SQL as your language to write those jobs." He points to the two demo sites (sql.selectstar.stream to run every demo, selectstar.stream to review the ideas), the QR, and signs off: "as always have a nice day."

### Slides that carry content the speech did not

The deck is painted as winter Vilnius, and its central metaphor was never spoken: a table is a moment frozen in amber, a stream is the river that keeps moving, and the opening and closing slides are the same amber-on-the-riverbank scene at dawn and sunset. The route names (amber, two rivers, flood marks, the tower, the oracle), the ferryman image for watermarks (slide 12), and "Scoring a 3am batch isn't real-time AI. It's a horoscope" (slide 17) also stayed on the slides. The planned opening question, "Is Apache Flink a database? We'll answer it at the end," was not asked; the answer came out at 13:30 and was restated at the close. If someone asks about these, explain them as deck content and say they were not voiced in this delivery.

### What the demos showed

- **Live:** the batch-versus-streaming cold open, the stream-stream join, the tumbling window with its timeline, the temporal join, and the Table API on selectstar.stream.
- **Skipped:** the watermark dial (late data, playground step 4).
- **Carried by recorded animations:** the GROUP BY changelog (slide 7), the temporal join timeline (slide 13), the MATCH_RECOGNIZE match (slide 16), and the ML_PREDICT verdicts (slide 18, real Claude answers recorded on Confluent Cloud two days earlier).
- All six playground steps remain runnable from the shownotes page links, including the ones not shown live.

### Why the key examples matter

- **The query that never finishes** makes the shift from table to stream visible in the first minutes: nothing is wrong with the query; a stream has no last row.
- **Mechanical sympathy** is the stated reason the talk spends time on internals: state, connectors, and watermarks decide whether streaming SQL behaves.
- **The stream join and "no free lunch"** turn state from an abstraction into a cost: every join keeps data somewhere until time bounds it.
- **The game-scores war story** shows the most common watermark mistake from the speaker's own experience: no advancing watermark, no final window.
- **Andre's card in Vilnius and Tokyo** makes pattern matching concrete before the SQL appears, and shows streaming catching fraud while it happens instead of in tomorrow's batch.
- **The dialect concession and the overkill caveat** keep the AI section honest: concepts transfer across engines, and a model call per row is not always the right tool.

### Recommendations and caveats

- Learn enough of Flink's internals (state, connectors, watermarks) to make good decisions with it.
- Declare event time and watermarks deliberately; if windows never close, check whether the watermark advances.
- Expect continuously updating results from streaming aggregates; batch is the special case.
- Use streaming when freshness changes the decision; Flink is a processing engine, so pair it with storage such as Kafka.
- Treat LLM scoring per row as one option, not a default; it costs a model call per event.
- The playground caps results at 1,000 rows and stops idle sessions after a few minutes; it is a teaching tool.

### Sources

- Shownotes, slides, demo links, and recording: https://speaking.gamov.io/talks/bigdataconf26-tables-to-streams/
- Recording: https://www.youtube.com/watch?v=iqWEXVDoKA8
- Flink SQL playground: https://sql.selectstar.stream/
- Interactive tutorial: https://selectstar.stream/
- Playground source: https://github.com/gAmUssA/flink-sql-playground
