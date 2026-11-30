# Daniel Le

New-grad software engineer, graduating in May 2027 with a B.S. in Computer Science from the University of Portland.
Based in Portland, OR. I build backends and real-time systems that I measure under load and failure.
[Portfolio](https://danie1le.github.io/) · [LinkedIn](https://www.linkedin.com/in/danie1-le/)

## Projects

Every number below comes from that project's own docs, linked in its row.

| Project | What it is | Measured | Demo |
|---|---|---|---|
| [FieldTrack](https://github.com/Danie1Le/FieldTrack) | Real-time IoT fleet monitoring: MQTT ingest, PostGIS geofence alerts, a live Angular map over SignalR. .NET 10, Terraform on Azure. | [0 of 300,004 readings lost across 10 forced crashes](https://github.com/Danie1Le/FieldTrack/blob/main/docs/RESULTS.md#headline-numbers); its LLM agent answered [49 of 50 graded questions on gpt-5-mini](https://github.com/Danie1Le/FieldTrack/blob/main/docs/RESULTS.md#gpt-5-mini-on-azure-openai), vs 1 of 50 for the same model without tools ([54% vs 4%](https://github.com/Danie1Le/FieldTrack/blob/main/docs/RESULTS.md#ask-fieldtrack) on a local qwen3:8b; the two runs are [not a model-only comparison](https://github.com/Danie1Le/FieldTrack/blob/main/docs/RESULTS.md#limits-of-the-gpt-5-mini-result)). | [20 s video](https://github.com/Danie1Le/FieldTrack/blob/main/docs/media/fieldtrack-demo.mp4) |
| [Dropoff](https://github.com/Danie1Le/Dropoff) | Food-delivery backend of three Spring Boot services that trade Kafka events, with a React app that tracks the courier live. | [Order status reaches the screen in 67 ms median, 177 ms p95](https://github.com/Danie1Le/Dropoff#web-app-speed-and-size); Lighthouse performance 96-97, accessibility 100. [0 of 11,029 Kafka events lost or applied twice across 20 forced crashes](https://github.com/Danie1Le/Dropoff/blob/main/docs/perf/crash-test.md#result) in one run. | [91 s explainer](https://github.com/Danie1Le/Dropoff/blob/main/docs/media/dropoff-explained.mp4), [45 s demo](https://github.com/Danie1Le/Dropoff/blob/main/docs/media/web-demo.mp4) |
| [OpenScope](https://github.com/Danie1Le/openscope) | Software oscilloscope engine in C++20, driven by SCPI over TCP and WebSocket, with a live web display. | [Live waveforms at 60 fps with a 1.48 ms median delay](https://github.com/Danie1Le/openscope/blob/main/docs/benchmarks.md#live-web-display-91); [1-hour soaks on x86-64 and arm64](https://github.com/Danie1Le/openscope/blob/main/docs/benchmarks.md#long-running-stability-soak-test) under four concurrent clients each passed with 0 dropped blocks, 0 skipped samples and 0 discarded captures at 4 channels x 1 MS/s. | [21 s video](https://github.com/Danie1Le/openscope/blob/main/docs/media/openscope.mp4) |
| [Rocket Telemetry Monitor](https://github.com/Danie1Le/Rocket-Telemetry-Monitor) | Rocket telemetry pipeline: Spring Boot ingest, a Python processor, SQS and DynamoDB, KEDA autoscaling on Kubernetes, Terraform for AWS. | On AWS EKS: [2,000 readings/s for 10 minutes at 11.27 ms p95 with 0 failed requests](https://github.com/Danie1Le/Rocket-Telemetry-Monitor/blob/main/RESULTS.md#eks-throughput), and [all 15,005 records stored across 21 forced pod kills](https://github.com/Danie1Le/Rocket-Telemetry-Monitor/blob/main/RESULTS.md#eks-chaos), with none missing or extra. | No video yet: [results in charts](https://github.com/Danie1Le/Rocket-Telemetry-Monitor#results-in-pictures) |

## How I work

I build with Claude Code and review every change before it is committed. Each project keeps its design decisions in
ADRs, its terms in a glossary and its measurements in its docs with the commands that produced them, so the numbers
above can be checked and re-run.
