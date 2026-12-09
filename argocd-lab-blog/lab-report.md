# I broke a Kubernetes + Argo CD lab on purpose. Here's what each failure looks like from a support seat.

*Dec 5–6, 2026*

> A local Kubernetes cluster (`kind`) and Argo CD v3.6.4 on an 8 GB MacBook Air, a GitOps repo on GitHub, four Kubernetes pod-status breaks, seven Argo CD breaks, and a rollback. For each one: what the user sees, what the CLI and logs say, the cause, and the fix.

---

## Why I did this

I'm a technical support engineer applying to support roles at developer-tools and CNCF companies. Roles like Akuity's ask for hands-on Kubernetes and Argo CD troubleshooting. I had never used either, so I built a small lab, broke it in the ways Argo CD users commonly hit, and wrote down how to diagnose each failure from the Argo CD UI, the `argocd` CLI and `kubectl`.

The question I kept asking: if a customer writes "my app won't sync" or "it says Degraded", how do I find out why?

Everything below comes from my own runs. Where something behaved differently from what I expected (or from what an AI assistant predicted), I say so.

---

## Setup

* **Host:** MacBook Air M2 (`arm64`), 8 GB RAM, Docker Desktop
* **Cluster:** single-node Kubernetes v1.37 cluster `argocd-lab`, created with `kind`
* **Argo CD:** v3.6.4 in the `argocd` namespace, UI at `https://localhost:8080` (port-forward), plus the `argocd` CLI
* **GitOps repo:** `github.com/deekshithdekka21/argocd-k8s-lab`, path `apps/web-app`, branch `main`
* **Workload:** `nginx:1.27-alpine`, a Deployment (3 replicas) and a Service. Stage 1 used namespace `demo-app`; the Argo CD stages used `gitops-demo`.
* **Cost:** $0

Baseline before the Argo CD breaks: auto-sync with prune and self-heal on, `Synced` and `Healthy`.

```text
$ argocd app set web-app --sync-policy automated --auto-prune --self-heal
$ argocd app get web-app
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (c68cf70)
Health Status:      Healthy
```

Time zones: Argo CD logs are in UTC (`Z`); my terminal and the UI show IST (+05:30). I give UTC unless I say otherwise.

---

## Kubernetes basics in one screen

| Object | What it is, in one line |
|---|---|
| Pod | One or more containers running together; the thing that actually runs |
| Deployment | Keeps N copies of a Pod running and rolls out changes through ReplicaSets |
| Service | A stable name and IP that sends traffic to Pods matching a label selector |
| ConfigMap / Secret | Configuration and sensitive values that Pods read |
| Namespace | A folder for objects; most names only need to be unique inside one |

The support toolkit I used most: `kubectl get`, `describe`, `logs` (and `--previous`), `get events --sort-by=.lastTimestamp`, `rollout status`, `rollout undo`.

## How Argo CD works: sync vs health

Argo CD compares what's in Git with what's in the cluster and reports two separate things:

* **Sync status:** does the cluster match Git? `Synced`, `OutOfSync`, or `Unknown` (Argo CD couldn't even work out what Git wants).
* **Health status:** is what's running actually working? `Healthy`, `Progressing`, `Degraded`, `Missing`.

Most of the breaks below are about telling those two apart. A clean sync can still be unhealthy, and an app that can't sync can still be serving traffic.

---

## Stage 1: Kubernetes pod-status breaks (plain `kubectl`, no Argo CD)

These ran in the `demo-app` namespace, applied with `kubectl apply -f k8s-basics/app.yaml`.

### K1. Nonexistent image tag (`ErrImagePull`)

```text
$ kubectl set image deployment/web-app nginx=nginx:does-not-exist-999 -n demo-app
$ kubectl get pods -n demo-app
web-app-6868746597-6khwg   1/1     Running        0          94m
web-app-6868746597-ghkx7   1/1     Running        0          94m
web-app-6b8646bf7d-dncvs   0/1     ErrImagePull   0          5s
```

The old Pods keep running while the new one fails to pull, so the app stays up. **Fix:** `kubectl rollout undo deployment/web-app -n demo-app`.

### K2. Service selector matches no Pods (silent blackhole)

```text
$ kubectl patch service web-service -n demo-app -p '{"spec":{"selector":{"app":"wrong-label"}}}'
$ kubectl get endpoints web-service -n demo-app
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME          ENDPOINTS   AGE
web-service   <none>      156m
```

Every Pod is `1/1 Running`, yet the Service has no endpoints. **Fix:** re-apply the manifest; endpoints come back (`10.244.0.16:80,10.244.0.17:80`). Note the deprecation warning: from v1.33, `kubectl` points you to EndpointSlices instead.

### K3. Missing Secret (`CreateContainerConfigError`)

```text
$ kubectl delete secret web-secret -n demo-app
$ kubectl rollout restart deployment/web-app -n demo-app
web-app-797b8448c8-sgqqz   0/1     CreateContainerConfigError   0          4s
```

The container is never created. **Fix:** re-create the Secret. The stuck Pod went to `1/1 Running` by itself, without being deleted.

### K4. Memory limit too low (`OOMKilled`)

```text
$ kubectl patch deployment web-app -n demo-app --type='json' -p='[...memory 4Mi...]'
web-app-64c84df445-lxzr5   0/1     OOMKilled   3 (60s ago)   74s
    State:          Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Last State:     Terminated
      Reason:       StartError
      Message:      ... container init was OOM-killed (memory limit too low?)
      Exit Code:    128
```

**Fix:** restore the 32Mi request / 64Mi limit. `OOMKilled` with exit code 137 is the same result the Kubernetes docs show for a container that exceeds its memory limit ([Assign Memory Resources](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/#exceed-a-container-s-memory-limit)).

---

## Stage 2: GitOps basics I confirmed from the controller log

| What | Evidence (application-controller log, UTC) |
|---|---|
| Manual first sync | 09:11:58 operation on `c68cf70` started by `admin`, `Prune:false` |
| Git change auto-synced | 09:17:48 auto-sync of `3456ced` ("Scale web-app to 3 replicas") |
| Drift + self-heal | See break A5 |
| Prune on | See break A7 |

---

## Stage 3: Argo CD breaks

### A1. Wrong path

**Try 1: change the path with the CLI. Argo CD refused it.**

```text
$ date -u && argocd app set web-app --path apps/does-not-exist
Sat Dec  5 12:32:58 UTC 2026
{"level":"fatal","msg":"rpc error: code = InvalidArgument desc = application spec for web-app is invalid:
InvalidSpecError: Unable to generate manifests in apps/does-not-exist: rpc error: code = Unknown desc =
apps/does-not-exist: app path does not exist"}
```

The change was never saved (`Path:` still `apps/web-app`); the app stayed `Synced`/`Healthy`. Argo CD generates manifests for the new path before accepting it.

**Try 2: break it from Git instead (the realistic ticket: "we reorganized our repo").**

```text
$ git mv apps/web-app apps/web-app-renamed && git commit ... && git push   # 4ec5fcd, 05:39:11 UTC Dec 6
$ argocd app get web-app --hard-refresh
Sync Status:        Unknown
Health Status:      Healthy
CONDITION        MESSAGE
ComparisonError  Failed to load target state: failed to generate manifest for source 1 of 1:
                 rpc error: code = Unknown desc = apps/web-app: app path does not exist
```

![Argo CD conditions panel: app path does not exist](screenshots/a1-path-error-ui.jpg)
*The conditions panel after the folder was renamed in Git, with the "revision main must be resolved" pop-up.*

* **User sees:** `Unknown` + `Healthy`, a `ComparisonError` in the conditions panel. The UI also showed a toast: "Unable to load data: revision main must be resolved".
* **Cluster:** untouched. The 3 Pods were 18 hours old; nothing was pruned, because Argo CD couldn't render manifests and so never started a sync.
* **Where the cause shows:** `argocd-repo-server` logs `GenerateManifest ... apps/web-app: app path does not exist` (from `10.244.0.24`) and `GetAppDetails ... InvalidArgument` (from `10.244.0.23`). Two different callers hit the error. From the timing, `.24` looks like the application-controller and `.23` the API server, but I didn't confirm which Pods own those IPs.
* **Fix:** `git revert` (`2f0c3aa`), back to `Synced`/`Healthy` within minutes.

### A2. Private repo without credentials

I made the GitHub repo private without giving Argo CD any credentials.

```text
$ date -u && argocd app get web-app --hard-refresh
Sat Dec  5 11:47:52 UTC 2026
Sync Status:        Unknown
Health Status:      Healthy
ComparisonError  Failed to load target state: failed to generate manifest for source 1 of 1: rpc error:
                 code = Unknown desc = failed to list refs: authentication required: Repository not found.
$ argocd repo list
TYPE  NAME  REPO  INSECURE  OCI  LFS  CREDS  STATUS  MESSAGE  PROJECT
```

![Argo CD app: Healthy, Sync Unknown, 1 Error](screenshots/a2-unknown-1-error.jpg)
*Health stays Healthy while Sync Status is Unknown and APP CONDITIONS shows 1 Error.*

![ComparisonError: authentication required: Repository not found](screenshots/a2-auth-condition.jpg)
*The condition message: `authentication required: Repository not found.`*

* **User sees:** `Unknown` sync, `Healthy` app, "APP CONDITIONS: 1 Error".
* **Where the cause shows:** `argocd-repo-server` (`GenerateManifest`) logs the same `authentication required: Repository not found.`
* **Gotcha:** GitHub says "Repository not found" to an unauthenticated client asking for a private repo, which reads like a wrong URL. The `authentication required` part is the real clue.
* **Gotcha 2:** `argocd repo list` was empty, which is normal: a public repo works without being registered. Once it went private there were no credentials to fall back on.
* **Fix:** a fine-grained GitHub token (this repo only, Contents read-only, 7-day expiry), added without it touching shell history:

```text
$ read -s GH_TOKEN
$ argocd repo add https://github.com/deekshithdekka21/argocd-k8s-lab.git --username deekshithdekka21 --password "$GH_TOKEN"
Repository 'https://github.com/deekshithdekka21/argocd-k8s-lab.git' added
$ unset GH_TOKEN
$ argocd repo list
git  https://github.com/deekshithdekka21/argocd-k8s-lab.git  false  false  false  true  Successful
$ argocd app get web-app --hard-refresh      # 12:24:44 UTC
Sync Status:        Synced to main (14d6251)
Health Status:      Healthy
```

![argocd repo add, repo list Successful, app Synced](screenshots/a2-repo-add-fixed.jpg)
*Adding read-only credentials: `repo list` shows CREDS true / Successful, and the app is Synced and Healthy again.*

Cleanup: repo public again, `argocd repo rm`, token deleted, then a hard refresh at 12:29:22 confirmed it was still `Synced`/`Healthy` without credentials.

### A3. Invalid YAML committed to Git

```text
$ printf "\n  bad_indent: [unclosed\n" >> apps/web-app/service.yaml && git commit ... && git push   # 9a39345
$ argocd app get web-app --refresh
Sync Status:        Unknown
Health Status:      Healthy
ComparisonError  Failed to load target state: failed to generate manifest for source 1 of 1: rpc error:
                 code = FailedPrecondition desc = Failed to unmarshal "service.yaml": failed to unmarshal
                 manifest: error converting YAML to JSON: yaml: line 12: did not find expected ',' or ']'
```

**Fix:** fix Git, not the cluster: `git revert --no-edit HEAD && git push` (`4334f90`).

**A1, A2 and A3 look the same at first glance** (`Unknown` + `Healthy` + `ComparisonError`). Only the message tells them apart:

| Break | gRPC code | Key text |
|---|---|---|
| A3 invalid YAML | `FailedPrecondition` | `Failed to unmarshal "service.yaml" ... line 12` |
| A2 private repo | `Unknown` | `authentication required: Repository not found` |
| A1 path gone from Git | `Unknown` | `apps/web-app: app path does not exist` |

### A4. Synced but Degraded (valid YAML, broken image)

**What I got wrong the first time.** My first attempt (`a8df35e`) only ever showed `Progressing` for about 65 seconds before I reverted. It never reached `Degraded`. A Deployment only reports failure (`Progressing False`, reason `ProgressDeadlineExceeded`) after `progressDeadlineSeconds`, which defaults to 600 seconds ([Kubernetes: Failed Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#failed-deployment)).

**Re-run** with `progressDeadlineSeconds: 60` committed first (`9fe468d`), then the bad tag (`0fde9ec`):

| Time (UTC) | What happened |
|---|---|
| 11:09:21 | Broken image pushed |
| 11:09:47 | Auto-sync applied it; health `Healthy → Progressing` |
| 11:10:49 | `Progressing → Degraded` (62 s later) |

```text
$ argocd app get web-app
Sync Status:        Synced to main (0fde9ec)
Health Status:      Degraded
apps   Deployment  gitops-demo  web-app      Synced  Degraded        deployment.apps/web-app configured

$ kubectl get pods -n gitops-demo
web-app-59b97dc875-hwpbc   0/1     ImagePullBackOff   0          99s
web-app-7c76859f6b-djkqk   1/1     Running            0          42m
web-app-7c76859f6b-g26xj   1/1     Running            0          42m
web-app-7c76859f6b-gv98x   1/1     Running            0          42m

$ kubectl describe deployment web-app -n gitops-demo | grep -A 6 Conditions
  Available      True    MinimumReplicasAvailable
  Progressing    False   ProgressDeadlineExceeded
```

![Argo CD app: Degraded and Synced](screenshots/a4-degraded-header.jpg)
*Degraded next to Synced and Sync OK. Argo CD applied the commit; the workload can't start.*

![Resource tree: new pod imagepullbackoff, 3 old pods running](screenshots/a4-degraded-tree.jpg)
*The new ReplicaSet's Pod is in ImagePullBackOff (0/1); the old ReplicaSet's 3 Pods keep running.*

* **User sees:** `Degraded` next to `Synced` / `Sync OK`, "Caused by apps/Deployment:gitops-demo/web-app"; the new Pod tile shows `imagepullbackoff 0/1`.
* **Degraded doesn't mean down.** `Available True`: all 3 old Pods kept serving. The rollout is stuck, not the app.
* **The CLI doesn't say why.** The MESSAGE column is the last sync result (`configured`), not the health reason. `kubectl describe` is where the reason is.
* **Fix:** `git revert` (`14d6251`). Back to `Synced`/`Healthy` with the same 3 Pods: the template matched the old ReplicaSet again, so Kubernetes just removed the broken Pod.

### A5. Drift from a manual change (self-heal on)

```text
$ kubectl scale deployment/web-app --replicas=1 -n gitops-demo; sleep 6; kubectl get pods -n gitops-demo
web-app-7c76859f6b-56jkb   1/1     Running   0          6s
web-app-7c76859f6b-f46hp   1/1     Running   0          6m42s
web-app-7c76859f6b-gtnr7   1/1     Running   0          6s
```

Within 6 seconds Argo CD scaled it back to 3 (two brand-new Pods). The controller log shows the self-heal at 09:18:35 (`SelfHealAttemptsCount:1`, resource `Deployment web-app`).

**Finding:** with self-heal on, drift is reverted so fast that I never saw `OutOfSync`. To show a customer the drift in the DIFF view, turn self-heal off first.

### A6. Target namespace doesn't exist (and prune deleted the running app)

The setup: auto-sync with prune and self-heal on, `CreateNamespace` removed, then the destination changed to a namespace that doesn't exist.

```text
$ kubectl get deploy,svc,pods -n gitops-demo          # before: Deployment, Service, 3/3 Pods Running
$ date -u && argocd app set web-app --dest-namespace gitops-staging
Sat Dec  5 11:23:57 UTC 2026
$ kubectl get deploy,svc,pods -n gitops-demo
No resources found in gitops-demo namespace.
$ argocd app get web-app --refresh --show-operation
Sync Status:        OutOfSync from main (14d6251)
Health Status:      Missing
Phase:              Running
Message:            one or more objects failed to apply, reason: namespaces "gitops-staging" not found.
                    Retrying attempt #3 at 2026-12-05T11:24:50Z.
```

![gitops-demo empty; operation Running, retrying attempt #3](screenshots/a6-pruned-and-retrying.jpg)
*Seconds after the change: `gitops-demo` is empty, and the sync is still Running while it retries.*

**What actually happened (controller log):**

| Time (UTC) | Event |
|---|---|
| 11:23:59 | Auto-sync starts. Deployment and Service in `gitops-demo` → `Pruned`. Then apply to `gitops-staging` fails: `namespaces "gitops-staging" not found` |
| 11:24:10 | Retry #1 (10 s) |
| 11:24:30 | Retry #2 (20 s) |
| 11:25:10 | Retry #3 (40 s) |
| 11:26:30 | Retry #4 (80 s) |
| 11:29:10 | Retry #5 (160 s). Final: `Failed ... (retried 5 times)`, duration 5m11s |

* **Hidden impact:** prune removed the running app *before* the apply failed. From 11:23:59 to 11:36:51 (about 13 minutes) nothing was running.
* **Retry without a `retry` block:** `spec.syncPolicy` was `{"automated":{"prune":true,"selfHeal":true}}`, yet the operation carried a limit of 5 (`{5 nil false}`). The [Application specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/) documents this: automated sync retries failed attempts 5 times by default, with delays of 5, 10, 20, 40 and 80 s. **Two differences from the docs:** the delays I measured were twice as long (10, 20, 40, 80, 160 s), and the [Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automatic-retry-with-a-limit) page describes retry as something you enable with the `retry` field, without mentioning the default. **Why, and what I did about it:** In the v3.6.4 code, the retry time is worked out twice with different retry counts. The time in the "Retrying attempt #N at" message uses the count before it goes up by one; the actual wait uses the count after. So every wait is twice the documented delay, and the message shows a time earlier than when the retry really runs. That's why it said `Retrying attempt #3 at 11:24:50Z` while retry #3 ran at 11:25:10. I reported it upstream: [argoproj/argo-cd#31510](https://github.com/argoproj/argo-cd/issues/31510). Another contributor has since opened a fix, [argoproj/argo-cd#31511](https://github.com/argoproj/argo-cd/pull/31511), which was still awaiting maintainer review as of December 9, 2026.
* **Why my manual sync failed in the first run:** `argocd app sync` returned `FailedPrecondition desc = another operation is already in progress` because the auto-sync was still retrying (Phase `Running`), not because of a stale lock. `argocd app get <app> --show-operation` shows this. (My first draft called it a "stale lock" and patched `status.operationState` to null. That was wrong.)
* **Turning on `CreateNamespace=true` didn't fix it by itself.** I set it at 11:30:01, after the retries had ended. At 11:35:59 the last operation was still the failed one from 11:23:59, the namespace still didn't exist, and no new operation had started. The [Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automated-sync-semantics) docs say automatic sync won't try again if the previous sync against the same commit and parameters failed. In my test, adding a sync option didn't count as a change.
* **Fix:** a manual sync.

```text
$ date -u && argocd app sync web-app            # 11:36:49 UTC
Namespace   gitops-staging   Running   Synced   namespace/gitops-staging created
Service     gitops-staging   web-service  Synced  Healthy    service/web-service created
Deployment  gitops-staging   web-app      Synced  Progressing deployment.apps/web-app created
$ kubectl get ns gitops-staging
gitops-staging   Active   14s
```

**Moving back** (`--dest-namespace gitops-demo` at 11:37:58): auto-sync ran by itself a second later, pruned `gitops-staging`, and re-created everything in `gitops-demo`. Two side effects:

* The Service got a **new ClusterIP** (`10.96.218.163` → `10.96.158.7`). Anything using the IP instead of the DNS name would break.
* The `gitops-staging` namespace Argo CD created was **left behind** (`Active`, 2m58s). I deleted it by hand.

![gitops-staging namespace still Active after moving back](screenshots/a6-namespace-left-behind.jpg)
*After moving back, `gitops-staging` had no resources but the namespace was still Active.*

**The first run explained.** In my first run (10:23:50 UTC) the same retries happened. The 4th retry was at 10:26:21; adding 160 s gives 10:29:01, which is exactly the `creationTimestamp` of the Deployment I later found in `gitops-demo`. By then I'd switched the destination back, so the last retry most likely re-created the app there. (The timing matches to the second, but this part is inference.)

### A7. Prune (on)

```text
$ git rm apps/web-app/configmap.yaml && git commit -m "Remove demo ConfigMap to test prune" && git push   # 9ec0458
$ argocd app get web-app --refresh
       ConfigMap   gitops-demo  demo-prune-cm  OutOfSync
$ sleep 4; kubectl get configmap -n gitops-demo
kube-root-ca.crt   1      93m
```

The ConfigMap was briefly `OutOfSync` (with no health value), then pruned (`Pruned`, 09:21:20 in the controller log). I didn't run the prune-off comparison; A6 shows prune's risk more clearly.

---

## Rollback: `git revert` vs `argocd app rollback`

```text
$ argocd app rollback web-app 5
{"level":"fatal","msg":"rpc error: code = FailedPrecondition desc = rollback cannot be initiated when auto-sync is enabled"}

$ argocd app set web-app --sync-policy none
$ argocd app rollback web-app 5                 # 05:51:00 UTC Dec 6, ID 5 = ff37d35
Sync Policy:        Manual
Sync Status:        OutOfSync from main (2f0c3aa)
Health Status:      Healthy
Sync Revision:      ff37d35e9212d582b786574c8ec10eac8593fce6
Phase:              Succeeded

$ argocd app set web-app --sync-policy automated --auto-prune --self-heal
Sync Status:        Synced to main (2f0c3aa)
Health Status:      Healthy
```

![argocd app history and rollback refused](screenshots/rollback-refused.jpg)
*`argocd app history` and the rollback refused while auto-sync is on.*

![After rollback: OutOfSync from 2f0c3aa, Sync OK to ff37d35](screenshots/rollback-outofsync.jpg)
*After the rollback: OutOfSync from `main (2f0c3aa)`, last sync to `ff37d35`, auto-sync off.*

* Rollback is refused while auto-sync is on, as the [Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automated-sync-semantics) docs say. That makes sense: auto-sync would undo it straight away.
* After a rollback the app is `OutOfSync`: the cluster runs an old commit while Git is newer.
* `git revert` keeps Git as the source of truth; `argocd app rollback` is a temporary escape hatch.

**History is not `git log`.** `revisionHistoryLimit` was unset, and `status.history` held exactly 10 entries (IDs 2–11): the oldest two were dropped once the rollback and re-sync were added. The [Application specification](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/) shows `revisionHistoryLimit: 10` as the number of entries kept for history and rollbacks. Two commits never appear in history:

* `4ec5fcd` (folder rename): never synced, because manifest generation failed.
* `2f0c3aa` (its revert): its manifests matched what was already running, so Argo CD reported `Synced` without running a sync.

One sync I can't explain: the 17:07:59 IST move back to `gitops-demo` succeeded but has no history entry.

---

## "Won't sync / Degraded?" checklist

| Symptom | First command | Likely cause → fix |
|---|---|---|
| `Unknown` + `ComparisonError` | `argocd app get <app>` (read CONDITION) | Read the message: `failed to unmarshal` = bad YAML; `authentication required` = repo credentials; `app path does not exist` = path/folder changed. Fix Git or credentials, then `--hard-refresh` |
| `another operation is already in progress` | `argocd app get <app> --show-operation` | A sync is running or retrying (Phase `Running`). Wait until Phase shows `Failed` or `Succeeded`, then sync again |
| `Synced` + `Degraded` | `kubectl describe deploy <name> -n <ns>` | Git applied fine but the workload fails (e.g. `ProgressDeadlineExceeded` from ImagePullBackOff). Fix the manifest in Git |
| `Synced` + `Progressing` for minutes | `kubectl get pods -n <ns>` | Rollout stuck but deadline (default 600 s) not reached yet. Check Pod events |
| `OutOfSync` + `Missing`, `namespaces "..." not found` | `kubectl get ns <ns>` | Namespace doesn't exist. Add `CreateNamespace=true` and **sync manually**. Check whether prune removed the old copy |
| Manual change keeps reverting | `kubectl get app <app> -n argocd -o jsonpath='{.spec.syncPolicy}'` | Self-heal is on. Change Git instead |
| Can't roll back | same as above | Rollback is refused while auto-sync is on |
| Pods `Running`, no traffic | `kubectl get endpoints <svc> -n <ns>` (v1.33+ suggests EndpointSlices) | Service selector doesn't match Pod labels |
| `CreateContainerConfigError` | `kubectl describe pod <pod> -n <ns>` | Missing ConfigMap or Secret |
| `OOMKilled`, exit 137 | `kubectl describe pod <pod> -n <ns>` | Memory limit too low |

---

## Real issues during setup

1. **Intel Homebrew on Apple Silicon:** an `x86_64` Homebrew under Rosetta failed building `cmake` (`have 'arm64,arm64e', need 'x86_64'`). Fixed by downloading native `darwin/arm64` release binaries.
2. **Downloaded HTML instead of the CLI:** a truncated URL saved GitHub's HTML page as `/usr/local/bin/argocd` (`syntax error near unexpected token 'newline'`). Fixed by using the full release URL.
3. **Admin password before installing the CLI:** read it from `argocd-initial-admin-secret` with `kubectl` and `base64 -d`.
4. **Two kind clusters on 8 GB RAM:** a leftover `k8s-lab` cluster was still running. `kind delete cluster --name k8s-lab`.
5. **`~/.config/argocd: permission denied`:** an earlier `sudo` left `~/.config` owned by root. Fixed with `sudo chown -R $(whoami) ~/.config`.
6. **Two password prompts in one paste:** `sudo` and `argocd login` queued different passwords. Ran them separately.
7. **Copy-paste errors:** shortened links lost `raw.` and paths, `https://default.svc` was missing `kubernetes.`, and `kubectl apply -f app.yaml` needed `k8s-basics/app.yaml` from the parent directory.

---

## Corrections from my first draft

* **"Synced + Degraded":** my first run never reached Degraded; it was `Progressing` for about 65 s. Re-run with a 60 s deadline (A4).
* **"Stale operation lock":** it was auto-sync retrying. Patching `status.operationState` to null isn't a fix I'd recommend (A6).
* **Missing namespace:** I hadn't noticed that prune deleted the running app (A6).
* **"Seven ways":** four of my original breaks were plain `kubectl` in `demo-app`, with no Argo CD involved. They're now listed separately.
* **Rollback:** my first draft only used `git revert`; `argocd app rollback` is now covered.

---

## What I learned

1. **Sync and health answer different questions.** Most tickets become clear once you know which one is wrong.
2. **`Unknown` usually means Argo CD couldn't read or render Git.** The running app is usually fine, but new commits won't deploy.
3. **Read the condition message, not just the status.** Three different causes showed the same `Unknown` + `Healthy`.
4. **Prune is the setting with the biggest risk.** Changing a destination with prune on removed a running app.
5. **`--show-operation` explains "another operation is already in progress".**
6. **Logs tell you which component failed:** repo-server for Git and manifest problems, application-controller for sync and health.
7. **When the docs and what you see disagree, check the source.** The retry delays didn't match the docs; reading the controller code explained why, and I filed it as [argoproj/argo-cd#31510](https://github.com/argoproj/argo-cd/issues/31510).

---

## How I built this

I planned the steps and analysed the results with help from Claude. Every command, output, log line and screenshot here comes from my own runs on my own machine.
