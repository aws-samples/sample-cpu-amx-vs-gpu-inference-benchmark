# amx-gpu-bench

**Should this model run on a GPU, or on an Intel CPU with AMX?** This tool answers with measurements taken in
your own AWS account, and explains the result in plain language.

It runs the same model on an NVIDIA GPU instance and on an Intel Xeon instance with AMX, under the same load,
with the same serving software on both sides. It proves that the CPU really used its AMX units, and reports
throughput, responsiveness, accuracy, cost per unit of work, and the load range in which each option is the
cheaper choice. A web application drives everything: a seven-step wizard to set up a benchmark, live progress,
a results page that opens with **Where the CPU is the better choice**, and an executive summary written for
product readers.

> **Sample code disclaimer.** This is sample code for demonstration and educational purposes only. It is not
> intended for production use without your own review, testing and hardening. Running it creates AWS resources
> (including GPU and CPU EC2 instances) that incur charges in your account; delete the stack when you are done.
> This is sample code, for non-production usage. You should work with your security and legal teams to meet your
> organizational security, regulatory and compliance requirements before deployment.

![Architecture](docs/architecture.png)

---

## Who are you?

| You are… | Start with |
|---|---|
| A **product or business reader** who wants to understand the question and read results | The [User guide](docs/USER_GUIDE.md): the problem, every screen, how to read the findings. It is also the **User guide** page inside the application. |
| An **operator** who will deploy the tool and run benchmarks | This page. [Get it running](#get-it-running-in-your-aws-account) takes you from an empty account to a signed-in application. |
| An **engineer** who wants to know how the measurements are taken | The [Operator reference](docs/REFERENCE.md), and the **Technical details** page inside the application. |

---

## What you get

- **A verdict per model**, in one sentence, with the GPU and the CPU side by side.
- **"At your load"**: enter the traffic you need to serve and the prices you pay, and read which option is
  cheaper, by how much, and at what load the answer flips.
- **Proof, not opinion**: every CPU result carries an AMX verification (hardware counters and an engine trace),
  every answer is checked for quality against the GPU, and every report explains *why* the numbers came out the
  way they did.
- **An executive summary**, 450 words with the exact numbers, written by a reasoning model on Amazon Bedrock
  from the computed findings.
- **A comparison of runs**, side by side, with a check that the runs are actually comparable.

---

## What it measures

| Use case | What runs | What you learn |
|---|---|---|
| **Chat and text generation** | Qwen3-1.7B, Gemma 4 E4B and E2B | Latency (P50/P99), tokens per second, cost per million tokens, answer quality against the GPU |
| **Sensitive-data detection (DSPM / DLP)** | Classifiers and decision models over 3,000 synthetic documents | Documents per second, recall and false-positive rate with confidence intervals, inline-DLP latency |
| **Translation** | English ⇄ German, English ⇄ Spanish | Characters per second, cost per million characters, translation quality (chrF) |
| **Embeddings** | EmbeddingGemma 300M in three languages | Embeddings per second, cost per million, agreement with the GPU's vectors, retrieval recall |
| **Agent decisions** | Strands Decider (E4B and 12B) | Decisions per second, accuracy, calibrated confidence |
| **Intel's benchmark, reproduced** | Intel's published Xeon method | Your run next to Intel's own published figures, per core |

GPU side: g6 (L4), g6e (L40S), g5. CPU side: m8i, c8i and the other AMX families. The hardware is paired fairly
(hourly prices within half to double of each other), and a reasoning model proposes the pair for each model,
taking your earlier runs into account.

---

## What it has found so far

- **Peak throughput per dollar goes to the GPU**, on every workload measured: 4x to 16x depending on the task.
  One L4 carries about 7.5x the arithmetic and 2.7x the memory bandwidth of the eight Xeon cores that cost the
  same per hour.
- **The CPU wins at low and moderate load.** Below a crossover the results page computes for your traffic, the
  cheapest option that still meets your targets is a CPU instance, often a small one.
- **The CPU also wins** when GPU capacity is refused, on the smallest unit you can buy, and on capacity you
  already pay for. The tool computes all of these from each run instead of asserting them.

Numbers, runs and sources: [What the CPU can and cannot win](docs/REFERENCE.md#15-what-the-cpu-can-and-cannot-win).

---

## Get it running in your AWS account

Nothing in the code names an AWS account. Everything deploys into **the account your AWS credentials point
at**; `aws sts get-caller-identity` shows which one that is.

### Before you start

| You need | Notes |
|---|---|
| An AWS account, with admin-level credentials in your shell | The account must be bootstrapped for CDK (`npx cdk bootstrap`, once). Region `us-east-1` by default. |
| Python 3.12, Node.js, Docker, `uv` | Docker builds the container images during the deploy; the first build pulls about 10 GB and needs ~30 GB free on the Docker disk. |
| About 45 minutes the first time | Most of it is building and pushing images. Later deploys take a few minutes. |
| An e-mail address and a password for the web app's first user | See [Sign in](#sign-in-user-name-and-password). The password needs 8+ characters with an upper-case letter, a lower-case letter, a digit and a symbol. |
| An authenticator app (TOTP) on your phone or laptop | Sign-in requires multi-factor authentication; the first sign-in enrols the app. |
| *Optional:* a Hugging Face read token | Only for the Gemma family of models. Everything else runs without one. See [Hugging Face token](#hugging-face-token-optional). |

### Step 1: one-time local setup

Run this once on the machine you deploy from:

```bash
git clone https://github.com/aws-samples/sample-cpu-amx-vs-gpu-inference-benchmark.git amx-gpu-bench
cd amx-gpu-bench
python3.12 -m venv .venv
.venv/bin/pip install -e '.[dev]'
(cd infra && npm ci)
```

> [!NOTE]
> The CDK CLI is pinned in `infra/package.json`. Always call it as `npx cdk` from the `infra/` directory; a
> globally installed, older `cdk` cannot read this app.

### Step 2: deploy

Pick **one** of the two ways below. They produce the same deployment.

#### Option A: one command (recommended)

```bash
infra/deploy.sh --email you@example.com
```

The script asks you for the web app's password (typed hidden, not echoed) and then does everything:

1. Deploys the infrastructure stacks: `AmxBench-Network`, `AmxBench-Core`, and one `AmxBench-Target-<id>` for
   each hardware option.
2. Stores the Hugging Face token, if you gave one (`HF_TOKEN=hf_… infra/deploy.sh --email …`).
3. Deploys the web application (`AmxBench-WebApp`) and **creates your user** with the e-mail and password you
   provided.
4. Uploads the test data (prompt pools and datasets) the benchmarks need.

When the web app step finishes it prints the application's URL; keep that line:

```
done. Sign in at https://d1234abcd.cloudfront.net as you@example.com (hosted login; the password you provided is permanent).
```

Useful variants:

| Command | What it does |
|---|---|
| `HF_TOKEN=hf_… infra/deploy.sh --email you@example.com` | Also stores the Hugging Face token |
| `infra/deploy.sh --email you@example.com --hf-token-stdin < token.txt` | Same, token read from a file |
| `AMXBENCH_INITIAL_PASSWORD='…' infra/deploy.sh --email you@example.com` | Password from the environment instead of the prompt (for automation) |
| `infra/deploy.sh --stacks-only` | Infrastructure only, no web app, no user |
| `infra/deploy.sh --skip-stacks --email you@example.com` | Web app, user and test data against stacks that already exist |

#### Option B: step by step

The same four steps, run by hand. Use this when you want to see each change before it is applied, or when
only one part needs redeploying.

**B1. Infrastructure stacks.** Review the change, then deploy. The four shipped hardware options are listed
here; leave out the ones you do not want.

```bash
cd infra
npx cdk diff   AmxBench-Network AmxBench-Core AmxBench-Target-t1-g6 AmxBench-Target-t2-m8i-4xl AmxBench-Target-t2-c8i-4xl AmxBench-Target-t2-m8i-8xl
npx cdk deploy AmxBench-Network AmxBench-Core AmxBench-Target-t1-g6 AmxBench-Target-t2-m8i-4xl AmxBench-Target-t2-c8i-4xl AmxBench-Target-t2-m8i-8xl
cd ..
```

**B2. Hugging Face token** (optional, skip if you will not run Gemma models):

```bash
.venv/bin/bench hf-token --stdin < token.txt
```

**B3. Web application and its first user.** This deploys `AmxBench-WebApp`, then creates the user. You are
prompted for the password.

```bash
infra/deploy_webapp.sh --email you@example.com
```

**B4. Test data:**

```bash
.venv/bin/bench upload-artifacts
```

> [!TIP]
> An account that already had the secret `amx-gpu-bench/hf-token` before this version (created by hand) must
> import it rather than create a new one: add `-c hf_secret_arn=<its full ARN>` to every `cdk deploy` of
> `AmxBench-Core`. A fresh account needs nothing.

### Sign in: user name and password

> [!IMPORTANT]
> **Your user name is the e-mail address you passed with `--email`. Your password is the one you typed when
> the deploy script asked for it.** There is no sign-up page and no invitation e-mail: the deploy creates the
> account directly, and the password is permanent, so the first sign-in does not ask you to change it.

Open the URL the deploy printed (or read it any time with
`aws cloudformation describe-stacks --stack-name AmxBench-WebApp --query 'Stacks[0].Outputs'`). The Cognito
hosted sign-in page appears; enter the e-mail and password. The user the deploy creates is an **operator**: it
can start, stop and delete benchmarks and change settings.

Multi-factor authentication is required. Have an authenticator app ready (any TOTP app). On your first sign-in
the page shows a QR code: scan it and enter the six-digit code. Every later sign-in asks for a fresh code.

| To… | Run |
|---|---|
| Add another operator | `infra/deploy_webapp.sh --email colleague@example.com --no-deploy` (prompts for their password; nothing is redeployed) |
| Reset a password | The same command with the existing e-mail. The new password is permanent, effective at once. |
| Re-enrol a lost authenticator app | `aws cognito-idp admin-set-user-mfa-preference --user-pool-id <pool id> --username you@example.com --software-token-mfa-settings Enabled=false,PreferredMfa=false`; the next sign-in shows a new QR code. |
| Give someone read-only access | Create the user in the Cognito console (user pool `amx-gpu-bench`), without adding them to the `operators` group. Any signed-in user can read; only operators can change things. |
| Give the password without typing it | `AMXBENCH_INITIAL_PASSWORD='…'` in the environment (works with both scripts), or `infra/deploy_webapp.sh --email … --password-stdin < pw.txt` |

The password never appears on a command line, in the repository, in CloudFormation or in any log.

### Hugging Face token (optional)

Some models may require you to accept their terms on huggingface.co before download: Gemma 4 E4B and E2B, and
the Strands Deciders (built on Gemma 4). To run them, accept their terms on huggingface.co once and give the
tool a **read** token of that account (Hugging Face → Settings → Access Tokens). EmbeddingGemma is not gated,
but it is under the Gemma Terms of Use, which you must accept before using it (see
[Models and their licenses](#models-and-their-licenses)). Qwen3, RoBERTa and Flan-T5 run without a token.

The token lives in the Secrets Manager secret `amx-gpu-bench/hf-token`, which the deploy creates empty. Set it
whenever you like, in any of three equivalent ways:

| When | How |
|---|---|
| During the deploy | `HF_TOKEN=hf_… infra/deploy.sh --email …`, or `--hf-token-stdin < token.txt` |
| From the application | **Setup → Hugging Face token**: paste it, press *Save token*. The badge then reads *Set · last changed …* |
| From a shell, any time | `.venv/bin/bench hf-token --stdin < token.txt`. Without input, `bench hf-token` reports whether a token is stored. |

The tool checks the token's shape, asks huggingface.co whose token it is, and only then stores it. Before a run
with a gated model, the pre-check verifies that the stored token reaches that model and refuses the run with a
plain sentence otherwise. The value is never printed, logged or written to S3. To rotate it, store the new one
the same way; hosts pick it up on their next model download.

### What it costs to leave it deployed

- **While nothing runs:** roughly $3–4 a day. That is the NAT gateway ($0.045/hour), the web app's one
  always-on Fargate task, its internal load balancer, and WAF. No benchmark instance exists until a run starts
  one.
- **Per benchmark:** the instance hours it uses, at On-Demand or Spot prices, plus the load generators. A quick
  check costs about $1; a full multi-model study tens to a few hundred dollars. The wizard shows an estimate
  before you start.
- **Nothing is left running by accident.** Every run terminates its own instances when it ends, **Stop** and
  **Delete** terminate them at once, and a reaper terminates anything idle for 30 minutes or up for 8 hours
  with no live run.

Every resource carries the tag `Amx=amx-gpu-bench`, activated as a cost allocation tag, so the project's whole
spend can be read in Cost Explorer. Activation needs one follow-up a day after the first deploy; see
[Tags and cost allocation](docs/REFERENCE.md#10-tags-and-cost-allocation).

---

## Run your first benchmark

**In the web application** (the normal way):

1. Sign in and open **New benchmark**.
2. Pick a use case, look at the test data preview, and choose **Quick check**.
3. Pick a model. Qwen3-1.7B needs no token.
4. On the hardware step, accept the proposed GPU/CPU pair (or change it), choose Spot or On-Demand.
5. Set the load and the targets, review the estimate, and press **Start**.

The **Runs** page shows each hardware option coming up, the model loading, and every measurement's progress. A
quick check typically takes 30–45 minutes, most of it starting instances and loading the model. When it finishes, open
**Results**: the verdict is at the top, **At your load** is below it, and **Executive summary** writes the
one-page version. The [User guide](docs/USER_GUIDE.md) explains every screen and every number.

**From the command line** (the same engine, for scripting):

```bash
.venv/bin/bench validate config/runs/smoke-m1.yaml      # offline: cells, levels, pool sizes
.venv/bin/bench plan     config/runs/smoke-m1.yaml      # duration and cost estimate
.venv/bin/bench run      config/runs/smoke-m1.yaml      # starts the run
.venv/bin/bench status   <run-id>
.venv/bin/bench report   <run-id> --out reports/<run-id>
.venv/bin/bench stop     <run-id> --yes                  # finished measurements are kept
```

---

## Everyday operations

| Task | How |
|---|---|
| Update to a newer version | `git pull`, then `infra/deploy.sh --email you@example.com` again (it asks for the password; the same one is fine). Or redeploy one part with the step-by-step commands. |
| Add or remove a model | **Setup → Models** in the application: paste a Hugging Face repository id. Pools are built and the catalog updated in place. |
| Change the reasoning model | **Setup → Reasoning model** (the Claude and OpenAI models your account can call on Bedrock). |
| Activate the cost allocation tag | Open Cost Explorer once in the console; a day after the first deploy run `cd infra && npx cdk deploy AmxBench-Core -c cost_tag_revision=2`. |
| Add a hardware option | Add it to `config/targets.yaml`, then deploy its `AmxBench-Target-<id>` stack. |
| Run the application on your own machine instead | `webui/start.sh`, with your credentials; see [the reference](docs/REFERENCE.md#9-running-the-web-application-on-your-own-machine). |

---

## Removing it

```bash
cd infra
npx cdk destroy AmxBench-WebApp AmxBench-Target-t1-g6 AmxBench-Target-t2-m8i-4xl AmxBench-Target-t2-c8i-4xl AmxBench-Target-t2-m8i-8xl
npx cdk destroy AmxBench-Core AmxBench-Network
```

Kept on purpose, because they hold your results and your accounts: the S3 bucket, the DynamoDB table, the
Hugging Face token secret and the Cognito user pool. Delete them by hand when they are no longer needed.
Container images stay in the CDK bootstrap repository.

---

## Documentation

| Document | For |
|---|---|
| [User guide](docs/USER_GUIDE.md) | Product readers: the problem, every screen, how to read results. Also inside the app. |
| [Operator reference](docs/REFERENCE.md) | Operators and engineers: IAM, what a deploy creates, Spot handling, tags and cost, methodology, the suites in detail, security. |
| [Recipe check](docs/recipe-check-2026-11-19.md) | The CPU configuration checked against Intel's own published recipe. |
| **Technical details** page in the app | The method, down to the exact container images. |

---

## Security, in short

Test hosts live in a private subnet with no public address and are reached only through SSM. The web app
sits behind CloudFront, AWS WAF and Cognito; nobody can sign up, and only operators can change anything. The
bucket blocks public access and requires TLS. Secrets (the Hugging Face token, the web app password) are never
written to the repository, to CloudFormation or to logs. Details: [Security](docs/REFERENCE.md#17-security).

---

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.

See [THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES) for the software dependencies.

## Models and their licenses

This repository does **not** contain or redistribute any model weights, checkpoints or converted copies. The
models listed in `config/models.yaml` are referenced only by Hugging Face ID and pinned revision; when you run a
benchmark, the tool downloads them from Hugging Face into **your own** AWS account. The models are used for
inference and benchmarking only (no fine-tuning), and their outputs are used only to compute aggregated
benchmark metrics.

**Before you run any model, review its license and terms of use on Hugging Face yourself. You are responsible
for complying with them.** The license recorded for each model in `config/models.yaml` is for convenience only
and may be out of date; the model card on Hugging Face is authoritative.

| Model | License |
|---|---|
| [Qwen/Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) | Apache-2.0 |
| [FacebookAI/roberta-large-mnli](https://huggingface.co/FacebookAI/roberta-large-mnli) | MIT |
| [google/flan-t5-xl](https://huggingface.co/google/flan-t5-xl) | Apache-2.0 |
| [google/gemma-4-E4B-it](https://huggingface.co/google/gemma-4-E4B-it) | Apache-2.0 |
| [google/gemma-4-E2B-it](https://huggingface.co/google/gemma-4-E2B-it) | Apache-2.0 |
| [RedHatAI/embeddinggemma-300m](https://huggingface.co/RedHatAI/embeddinggemma-300m) | [Gemma Terms of Use](https://ai.google.dev/gemma/terms) |
| [StrandsAgents/strands-decider-E4B-gemma4-v1-2610](https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v1-2610) | Apache-2.0 (adapter on Gemma 4) |
| [StrandsAgents/strands-decider-12B-gemma4-v1-2610](https://huggingface.co/StrandsAgents/strands-decider-12B-gemma4-v1-2610) | Apache-2.0 (adapter on Gemma 4) |

> [!IMPORTANT]
> **RedHatAI/embeddinggemma-300m is under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms),
> including the [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy). You must
> accept these terms before you use it.** This repository is not gated on Hugging Face, so you will not be
> prompted to accept them: by running the embedding benchmark with this model, you confirm that you have read
> and accepted them.

If you add a model through **Setup → Models**, you are responsible for reviewing and complying with that
model's license and terms in the same way.

## Datasets and their licenses

This repository does **not** contain or redistribute any dataset files, sample rows, masked or sanitized
records, or per-item model outputs. It holds the code that downloads each dataset at a pinned revision (or
checks it against a pinned SHA-256), and the aggregate numbers a benchmark reports. When you run the data
preparation (`tools/build_prompts.py`, `tools/dspm/build_dataset.py`), the tool downloads the datasets below
into **your own** environment and AWS account. Whatever it generates from them is written to `data/`,
`prompts/generated/` and the bench bucket, never to the repository; `.gitignore` excludes those paths.

**You are responsible for complying with each dataset's license and terms.** The dataset card or homepage
linked below is authoritative.

| Dataset | Used for | Pinned to | License |
|---|---|---|---|
| [NVIDIA Nemotron-PII](https://huggingface.co/datasets/nvidia/Nemotron-PII) | Data-security classification (DSPM): documents with marked personal data | revision `b70ffaf5ff39e079776134c5bf4381f00a9fd1ed` (tools/dspm/sources.py) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Gretel synthetic_pii_finance_multilingual](https://huggingface.co/datasets/gretelai/synthetic_pii_finance_multilingual) | DSPM: financial documents | revision `7b844d16738527a04264f50214cb426a4cea0897` (tools/dspm/sources.py) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [databricks-dolly-15k](https://huggingface.co/datasets/databricks/databricks-dolly-15k) | Quality check: 50 instructions | revision `bdd27f4d94b9c1f951818a7da7fd7aeea5dbff1a` (tools/build_prompts.py) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| [SNLI](https://nlp.stanford.edu/projects/snli/) ([stanfordnlp/snli](https://huggingface.co/datasets/stanfordnlp/snli)) | Quality check for classifiers: 50 test pairs | revision `cdb5c3d5eed6ead6e5a341c8e56e669bb666725b` (tools/build_prompts.py) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Project Gutenberg](https://www.gutenberg.org/) books 1342, 84, 2701, 1661, 98 | Prompt text | SHA-256 of each file (tools/build_prompts.py `GUTENBERG_SHA256`) | Public domain in the United States |

Attribution and citations, as each provider asks:

- **Nemotron-PII.** NVIDIA. Cite as:

  ```bibtex
  @dataset{nemotron-pii,
    author = {Amy Steier and Andre Manoel and Alexa Haushalter and Maarten Van Segbroeck},
    title = {Nemotron-PII: Synthesized Data for Privacy-Preserving AI},
    year = {2025},
    publisher = {NVIDIA},
    url = {https://huggingface.co/datasets/nvidia/Nemotron-PII}
  }
  ```

- **Gretel synthetic_pii_finance_multilingual.** Gretel. Cite as:

  ```bibtex
  @software{gretel-synthetic-pii-finance-multilingual-2024,
    author = {Watson, Alex and Meyer, Yev and Van Segbroeck, Maarten and Grossman, Matthew and Torbey, Sami and Mlocek, Piotr and Greco, Johnny},
    title = {{Synthetic-PII-Financial-Documents-North-America}: A synthetic dataset for training language models to label and detect PII in domain specific formats},
    month = {June},
    year = {2024},
    url = {https://huggingface.co/datasets/gretelai/synthetic_pii_finance_multilingual}
  }
  ```

- **databricks-dolly-15k.** Copyright (2023) Databricks, Inc. This dataset was developed at Databricks
  (https://www.databricks.com), and its use is subject to the CC BY-SA 3.0 license. Some of its material comes
  from Wikipedia (https://www.wikipedia.org/), copyright © Wikipedia editors and contributors, under CC BY-SA
  3.0. Cite as:

  ```bibtex
  @online{DatabricksBlog2023DollyV2,
    author = {Mike Conover and Matt Hayes and Ankit Mathur and Jianwei Xie and Jun Wan and Sam Shah and Ali Ghodsi and Patrick Wendell and Matei Zaharia and Reynold Xin},
    title = {Free Dolly: Introducing the World's First Truly Open Instruction-Tuned LLM},
    year = {2023},
    url = {https://www.databricks.com/blog/2023/04/12/dolly-first-open-commercially-viable-instruction-tuned-llm},
    urldate = {2023-06-30}
  }
  ```

- **SNLI.** The Stanford Natural Language Inference Corpus by The Stanford NLP Group, CC BY-SA 4.0. It includes
  content from the Flickr 30k corpus. Cite Bowman et al. (2015):

  ```bibtex
  @inproceedings{bowman-etal-2015-large,
    title = "A large annotated corpus for learning natural language inference",
    author = "Bowman, Samuel R. and Angeli, Gabor and Potts, Christopher and Manning, Christopher D.",
    booktitle = "Proceedings of the 2015 Conference on Empirical Methods in Natural Language Processing",
    month = sep,
    year = "2015",
    address = "Lisbon, Portugal",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/D15-1075",
    doi = "10.18653/v1/D15-1075",
    pages = "632--642"
  }
  ```

- **Project Gutenberg.** Pride and Prejudice (1342), Frankenstein (84), Moby Dick (2701), The Adventures of
  Sherlock Holmes (1661) and A Tale of Two Cities (98), from https://www.gutenberg.org. These texts are in the
  public domain in the United States; check the copyright laws of your own country before you use them. The
  tool removes the Project Gutenberg header and license text: it keeps only the text between the
  `*** START OF` and `*** END OF` markers (tools/build_prompts.py, `gutenberg_corpus`), so no Project Gutenberg
  trademark or license text ends up in the prompts.

The synthetic data-security, translation and decision items are generated at run time from templates in
`tools/dspm/`, `tools/translation/` and `bench/decision.py`, filled with randomly generated values. Like everything else
the data preparation produces, they are written to `data/` and `prompts/generated/` and are never committed.
