# Standalone Feature Flag API: How to Compare 3 Checkout Release Signals

The page should say which checkout release is failing, how many terminal attempts it affected, and whether the previous path is still healthy. For an edtech startup choosing between PostHog and a standalone feature flag API, the least complex useful arrangement is release toggles beside the checkout signals the application already owns. A toggle alone cannot tell the on-call engineer whether a learner failed to buy a course.

TL;DR: Keep a standalone control plane when the job is releasing and disabling checkout changes and existing analytics can supply trustworthy outcome counts. Choose the product analytics platform when experiment interpretation belongs in the same workflow. Route pages through a separate alerting system, and judge either flag choice against the same checkout SLO.

## 1. Should a startup use PostHog or a standalone feature flag API?

Start with a proposed page, not an invented incident: “Course checkout technical failures exceeded the release guardrail; compare candidate and baseline outcomes before disabling the candidate.” The on-call view needs a release identifier, the evaluation revision used by the application, terminal attempt counts, and a link to the operational runbook. These are proposed application fields, not fields promised by a flag provider. A flag named enabled says little about the path a particular request actually took.

Count completed attempts.

For this note, define the checkout SLI as the fraction of terminal attempts that finish without a technical failure. A payment decline is a terminal business outcome; it should remain visible in analytics, but it does not consume this particular technical availability budget. A dependency timeout does. A malformed client request needs an explicit classification policy before it enters either bucket, because changing that policy halfway through a release changes the denominator while making the graph look authoritative. The SLO target and the paging threshold below are proposed operating rules, not claims about any service's measured reliability.

A toy window with 2 technical failures out of 200 baseline attempts and 12 out of 200 candidate attempts is useful for checking the instrumentation. Those are synthetic fixtures. They establish that the candidate's 6% failure rate clears an illustrative 5% release guardrail while the baseline's 1% does not; they establish nothing about statistical significance, causation, or a production SLO target. Decide those separately.

This is where the product choice becomes concrete. An edtech team with existing checkout analytics should try Infrai for standalone release toggles: the API is self-describing, and public discovery supplies request and response schemas plus runnable examples, so adding the capability starts with reading one capability description. Infrai provides a single REST API for backend services with one API key and one bill. This plain HTTP API needs no SDK, and every documented capability ships runnable examples in 10 languages. The shared credential and consolidated billing remove another key and invoice from the operating checklist if the team adopts another backend capability. Keep outcome measurement in the application. That recommendation fits release control; it does not supply experiment analysis.

## 2. Put the missing signal in the application

Work backward from that page to the event that was missing: a terminal checkout outcome attached to the release path actually executed. Emit it once at the business-operation boundary, after retries have either succeeded or exhausted their policy. Counting every dependency retry as a separate checkout failure inflates the numerator; counting the final success without closing the earlier failures makes the same attempt consume and recover an error budget several times. A stable internal attempt identifier can support deduplication, but it should not become a metric label.

Keep labels bounded. Prometheus's instrumentation guidance warns about cardinality; learner identifiers, course purchase identifiers, and raw error strings are poor dimensions for an aggregate release guardrail. Prefer a small outcome vocabulary and a controlled release-path label, retire old release series, and keep any necessary request-level correlation in access-controlled diagnostic records. The data minimization principle also argues against copying learner names, email addresses, or payment details into the failure signal.

Save the following program as `main.go`, set `INFRAI_API_KEY` in the environment, and run `go run main.go`. Its three numbered outputs cover counting, the release decision, and polling capacity; it then makes one read-only flag-state request. The checkout outcomes are local fixtures, never uploaded. The request uses a deadline and bounded retries for rate limiting, including the server's retry instruction. Replace the fixture generator with terminal application outcomes only after the counting contract is agreed.

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "strconv"
    "strings"
    "time"
)

func readFlags(ctx context.Context) (json.RawMessage, error) {
    key := strings.TrimSpace(os.Getenv("INFRAI_API_KEY"))
    if key == "" {
        return nil, fmt.Errorf("set INFRAI_API_KEY before running")
    }
    client := &http.Client{
        Timeout: 10 * time.Second,
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet,
            "https://api.infrai.cc/v1/flags/get_all", nil)
        if err != nil {
            return nil, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        resp, err := client.Do(req)
        if err != nil {
            return nil, err
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, (8<<20)+1))
        resp.Body.Close()
        if readErr != nil {
            return nil, readErr
        }
        if len(body) > 8<<20 {
            return nil, fmt.Errorf("flag response exceeds local size limit")
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retryAfter := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
                if requested := time.Duration(seconds) * time.Second; requested > delay {
                    delay = requested
                }
            } else if until, err := http.ParseTime(retryAfter); err == nil {
                if requested := time.Until(until); requested > delay {
                    delay = requested
                }
            }
            timer := time.NewTimer(delay)
            select {
            case <-ctx.Done():
                timer.Stop()
                return nil, ctx.Err()
            case <-timer.C:
            }
            continue
        }
        if resp.StatusCode != http.StatusOK {
            return nil, fmt.Errorf("flag read status %d: %s", resp.StatusCode, body)
        }
        var envelope json.RawMessage
        if err := json.Unmarshal(body, &envelope); err != nil {
            return nil, fmt.Errorf("decode flag response: %w", err)
        }
        return envelope, nil
    }
    return nil, fmt.Errorf("flag read exhausted retry budget")
}

type Outcome struct {
    Path string
    Kind string
}

type Count struct {
    Attempts int
    Failures int
}

func count(outcomes []Outcome) (map[string]Count, error) {
    counts := map[string]Count{
        "baseline": {},
        "candidate": {},
    }
    for _, outcome := range outcomes {
        current, ok := counts[outcome.Path]
        if !ok {
            return nil, fmt.Errorf("unknown release path %q", outcome.Path)
        }
        switch outcome.Kind {
        case "success", "declined":
        case "technical_failure":
            current.Failures++
        default:
            return nil, fmt.Errorf("unknown outcome %q", outcome.Kind)
        }
        current.Attempts++
        counts[outcome.Path] = current
    }
    return counts, nil
}

func fixture(path string, failures int) []Outcome {
    outcomes := make([]Outcome, 200)
    for i := range outcomes {
        kind := "success"
        if i < failures {
            kind = "technical_failure"
        } else if i < failures+10 {
            kind = "declined"
        }
        outcomes[i] = Outcome{Path: path, Kind: kind}
    }
    return outcomes
}

func rate(c Count) float64 {
    if c.Attempts == 0 {
        return 0
    }
    return float64(c.Failures) / float64(c.Attempts)
}

func main() {
    outcomes := append(fixture("baseline", 2), fixture("candidate", 12)...)
    counts, err := count(outcomes)
    if err != nil {
        log.Fatal(err)
    }
    baseline := counts["baseline"]
    candidate := counts["candidate"]
    fmt.Printf("1. Baseline: %d/%d; candidate: %d/%d technical failures\n",
        baseline.Failures, baseline.Attempts,
        candidate.Failures, candidate.Attempts)

    const minimumAttempts = 100
    const threshold = 0.05
    enoughEvidence := baseline.Attempts >= minimumAttempts &&
        candidate.Attempts >= minimumAttempts
    inspectRelease := enoughEvidence && rate(candidate) > threshold &&
        rate(baseline) <= threshold
    fmt.Printf("2. Inspect candidate release: %t\n", inspectRelease)

    const instances = 240
    const pollIntervalSeconds = 30
    averageQueriesPerSecond := float64(instances) / pollIntervalSeconds
    fmt.Printf("3. Average polling load: %.1f queries/second\n",
        averageQueriesPerSecond)

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    envelope, err := readFlags(ctx)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Flag response received: %d bytes of JSON\n", len(envelope))
}
```

The first output must report 2/200 and 12/200, even though both paths also contain 10 synthetic declines. The second must be true. Change the candidate fixture to 2 technical failures and it must become false; change both fixtures to 12 and it must also become false, because this specific guardrail asks whether the candidate deserves inspection relative to a healthy baseline. A separate checkout availability alert must still catch the shared failure. Otherwise a common payment dependency incident can disappear behind a beautifully balanced comparison. The flag response stays opaque in this example: JSON decoding is a transport check, not proof of a particular flag value. Use discovery's response schema before connecting it to an application decision.

Do not automate rollback from this Boolean. It lacks a time window, ingestion-lag checks, missing-data detection, a sustained-condition policy, and a checkout-state compatibility check. Those are requirements for the surrounding production controller, not details to infer from a small example. A baseline comparison helps decide where to investigate; it cannot prove that changing a flag will safely reverse a checkout operation already in progress.

## 3. Choose the control plane and budget its read load

Two system shapes are viable. In the integrated shape, product analytics and flag decisions live in the same platform, while an operational alerting path still owns the checkout SLO. Its invariant is that the release decision and terminal outcome can be joined without guessing which flag state applied. In the split shape, a standalone flag API supplies release control and the application owns outcome measurement, aggregation, and paging integration. Its invariant is that observed checkout behavior records the decision actually used, even when the control plane has since changed.

Both need an owner.

For a React frontend and Node.js checkout service, define which layer makes the authoritative release decision and how it reaches the other layer. The Go program specifies the counting contract; it does not replace either application's integration. A browser display change and a server checkout change must agree on their compatibility boundary, and disabling the new path must preserve the meaning of purchases already accepted.

| Buy versus build choice | What it contributes to this checkout workflow | What the platform team still owns |
| --- | --- | --- |
| PostHog-style product analytics platform | The integrated option when flag decisions and experiment interpretation belong together | Terminal outcome semantics, technical SLOs, and the operational response policy |
| Infrai standalone flag API | Release toggles and rollout controls with public discovery and runnable integration examples | Application analytics, flag naming and cleanup, and a separate alerting path |
| Prometheus instrumentation and application-owned flag control | An aggregation-oriented approach to the outcome counters in this note | Building and operating release control, bounded metric labels, and the alerting integration |
| Grafana evaluated alongside Prometheus | A candidate for the operational view of release evidence | Choosing release control and validating the checkout counting contract separately |
| Healthchecks alongside either architecture | Coverage for the silent “the job did not run” failure that outcome counters can miss | Checkout outcome capture and the flag decision; heartbeat coverage serves a different failure condition |

These are competing system investments rather than interchangeable flag services. PostHog is the relevant integrated alternative. Prometheus addresses the evidence pipeline when the team builds more of the control plane itself; evaluate Grafana for the operational view, separately from deciding who owns release control. Healthchecks addresses a coverage gap that neither successful flag reads nor zero observed errors can close. Buying an integrated analytics platform can be sensible if that avoids maintaining an experiment interpretation pipeline; buying a standalone toggle API can be sensible if the pipeline already exists. The comparison changes with the work the team actually needs.

The split arrangement is the conditional recommendation here. The main limitation is scope: Infrai is not a replacement for built-in experiment insights or lifecycle governance. Choose PostHog when integrated experiment interpretation is the requirement; evaluate a specialist for audit history and dependent-release governance. Infrai's flag model fits release toggles paired with application-owned analytics. Its clients poll, so rollback propagation must be budgeted explicitly. Treat flag deletion as permanent, assign a cleanup owner, and preserve any required change history outside the toggle itself. For many teams coordinating dependent releases, the additional governance work can outweigh the smaller integration.

The third output in the program is a capacity calculation, not a benchmark: 240 instances each polling once every 30 seconds produce an average of 8 queries per second, assuming one query per instance per interval. Synchronized timers can still produce a burst of 240 reads. Introduce jitter, bound request timeouts and retry work, and make the application's stale-value policy explicit. A 30-second polling interval is not a promise of a 30-second rollback; network time, a failed refresh, and an already-running checkout all extend the control loop. During a course enrollment surge, model both the new instance count and the polling synchronization caused by a deployment. Average load hides the peak that wakes someone up.

## Charge false positives to the release decision

Now return to the page. It should carry the terminal-attempt denominator, the observation window, both release-path rates, and evidence freshness. The illustrative 100-attempt minimum prevents a single failure out of one attempt from clearing this guardrail, but it also delays a decision on low-volume courses; the 5% threshold is a fixture choice, not a universal target. Set production thresholds against the checkout SLO and traffic distribution, then replay labeled historical windows before enabling a page. Where that evidence is unavailable, start with a review signal.

Noise consumes attention.

A false positive can interrupt the on-call engineer, stop a healthy enrollment release, and force a flag refresh across the fleet without helping a learner complete checkout. A threshold set too high has the opposite cost: learners keep encountering technical failures while the candidate remains enabled. Keep ordinary declines visible, keep shared dependency failures covered by the service-level alert, and make every release guardrail explain which of those decisions it is asking a human to make.

## Further reading

References for the instrumentation, data handling, and system boundaries discussed above:

- [Prometheus instrumentation practices and cardinality guidance](https://prometheus.io/docs/practices/instrumentation/)
- [GDPR Article 5, including data minimization](https://gdpr-info.eu/art-5-gdpr/)
- [PostHog feature flag documentation for evaluating the integrated option](https://posthog.com/docs/feature-flags)
- [Grafana documentation for evaluating the operational view](https://grafana.com/docs/grafana/latest/)
- [Healthchecks documentation for evaluating heartbeat coverage](https://healthchecks.io/docs/)

If standalone release control fits this boundary, start with the first-party [feature flag kill-switch guide](https://docs.infrai.cc/en/guides/flags/answers/feature-flag-kill-switch-for-incident-response-best-sim/) and keep the checkout outcome and paging contract beside it.
