# Lab 6 — Containers, CI/CD and Observability

## Instructions and goal

Work in your existing project team. Use your existing Linear project. Write no application code, Dockerfiles, or workflow files. Use the prepared commands and controls.

**Goal:** run a container, inspect automated checks, observe a controlled failure, and make a release decision.

CI means continuous integration. CD means continuous delivery or deployment. Observability uses service evidence to help explain its behavior.

### Before class

One team computer needs working Docker with Compose. Each team needs the starter kit, a prepared GitHub repository with Actions access, and Linear. Read README.md in the kit for setup. The instructor must prepare the repository first.

## 1. Prepare the Linear record — 10 minutes

Create a project document named **Lab 6 Operations**. If documents are unavailable, use an issue description. Add team names and link one requirement and the architecture record from your SaaS project.

Use two sections:
- **Observed demo results**
- **Proposed project work**

The supplied Talabat-inspired service is a cancellation probe. It has no real orders, accounts, or database. Its results do not prove that your own SaaS works.

## 2. Run and inspect a container — 25 minutes

Extract the kit. Open a terminal in the folder containing `compose.yaml`. Run each command.

```bash
docker compose up --build -d
docker compose ps
docker compose images
```

Open http://localhost:8080 in your browser.

Record the image ID and container ID or name. Explain the difference: an image holds the packaged files; a container runs them.

Select **Healthy**, **Reset measurements**, then **Send 20 requests**. Record the request count.

Run:

```bash
docker compose stop
docker compose start
```

Refresh the page. Record whether the container identity, image identity, and request count changed. Explain why in-memory measurements reset when the process restarts.

## 3. Inspect CI and the deployment gate — 25 minutes

In your prepared GitHub repository, select **Actions**, then **Lab 6 CI and deployment**, then **Run workflow**. Select variant **healthy**. Open the run. Inspect the build, test, and temporary staging steps. Download its `lab6-evidence` artifact.

Compare `image-id.txt` with `deployed-image-id.txt`. Record whether they match. Read the test and smoke reports.

Run again with variant **broken**. Record the failed assertion and whether deployment ran. Explain why a passing health check was insufficient.

Save both run links and one relevant log excerpt.

This deploys a container on a temporary runner. Cleanup removes it. It does not publish a production website. Your local build is separate from the image built in CI.

## 4. Observe and recover from failures — 35 minutes

On the local page, run three separate windows: **Healthy**, **Inject errors**, and **Inject delay**.

For each window:
1. Select the mode.
2. Select **Reset measurements**.
3. Select **Send 20 requests**.
4. Wait until the batch finishes. Do not change controls during a batch.

Add a table to Linear with these columns:

| Mode | Requests | Errors | Error percentage | p95 duration (ms) |
|---|---:|---:|---:|---:|
| Healthy | | | | |
| Inject errors | | | | |
| Inject delay | | | | |

Use the observed values. Calculate error percentage as:

`errors ÷ requests × 100`

p95 is the duration at or below which about 95% of the measured requests fall.

Run:

```bash
docker compose logs --tail 100 demo
```

Match one failed request ID from the page to its log event. Record the status, duration, build, and cause.

Explain what the metric shows about the whole window and what the log shows about that request. This kit provides basic metrics and logs, not distributed tracing.

**Class stop rules:** stop new use if errors exceed 5%, or p95 exceeds 300 ms, in a 20-request window. Apply these rules to your table. Explain why an alert based only on errors misses a slow service. These are lab thresholds, not production targets.

Recover with **Healthy**, **Reset measurements**, and **Send 20 requests**. Record the new results. Check the real operation again. Changing the fault mode is a configuration recovery, not a rollback to another image.

## 5. Apply the evidence to your SaaS project — 15 minutes

Update an existing release or operations issue, or create one if none exists. Link it to the Lab 6 record. Add an owner.

For your selected feature, write:
- One requirement ID and the component that owns it.
- One test that should block deployment, with its expected result.
- One metric with a threshold and measurement window, plus one useful log event.
- One recovery action, its owner, and a check that confirms recovery.

Mark these project checks **Not run** unless you actually ran them on your project. Record one thing that the prepared demo tests do not prove, such as access control or concurrent order changes.

## 6. Submit and clean up — 10 minutes

Submit the Linear record and issue links. Include:
- Container evidence.
- Two workflow runs.
- Image-ID comparison.
- Three-window table.
- One matched log event.
- Recovery results.
- Project plan.

Identify who operated the tools and who reviewed the evidence. Confirm that the instructor can open all links.

Run:

```bash
docker compose down
```

Confirm that the demo container stops. Keep the evidence.

**Completion means that you recorded and explained the lab results. It does not mean that your SaaS project is ready for production.**
