# David Eugene

**Solutions Architect & Tech Lead · Founder of [asynq](https://asynq.fr/en) · France & Belgium**

I design software systems and write the code I recommend. I've been building software since 2010. I'm currently the tech lead on a public sector integration project in Brussels.

At asynq, I help teams run AI on their own infrastructure and modernise applications they depend on. One question worth testing before you roll out a document assistant is whether it can still quote a file after a user loses access to it.

## One test you can rerun

I used vLLM on a DGX Spark to ask Qwen4 five questions in French. I ran each question twice, once with the top-ranked passage and once with the top three.

Eight of the ten replies began with *“information absente”* (information missing). Only three stopped there. In one reply, the model went on to quote the passage I needed. A filter that checked only the first two words would have hidden it.

[Inspect the prompts, replies and Python script](https://asynq.fr/en/labs/document-search-dgx-spark) · [Read the analysis](https://asynq.fr/en/blog/rag-qwen4-missing-information)

## Code you can read

- **[Tokendoo](https://github.com/tokendoo/codec)** — I wrote this Rust library to compact JSON before sending it to a language model. [Crate documentation](https://docs.rs/crate/tokendoo/latest)
- **[RustySocks](https://github.com/asynq-eu/rusty-socks)** — A WebSocket library I started for a personal project in 2024. I now use custom forks in client applications. [Live demo](https://rustysocks.io/)

I also founded [MakeSure](https://makesure.fr/), where I work on product passports and authentication for art and collectibles.

## Working with me

I take on focused engagements in private AI, architecture reviews and legacy modernisation. If you're considering a pilot, tell me what your team needs to do and where the data has to stay.

[Discuss a project](https://asynq.fr/en/first-call) · [More experiments](https://asynq.fr/en/labs) · [contact@asynq.fr](mailto:contact@asynq.fr)
