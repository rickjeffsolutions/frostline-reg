# FrostLine Excursion Response Runbook
**Last updated:** 2024-11-07 (me, after the Pemberton incident — never again)
**Maintainer:** ask Sasha or look in #frostline-oncall
**Version:** 1.4.1 (changelog is a lie, I stopped updating it after 1.2)

---

## 0. Before You Panic

Breathe. You have **45 minutes** before an excursion becomes a regulatory event you have to report. You probably have more time than that. Probably.

Check the alert source first. Half the 2am pages are sensor drift on the CR-7 units in Bay 4. See section 3.1.

If the product is insulin or anything in the "Priority Tier 1" list (see `docs/product_tiers.md`, which Fatima was supposed to update in March and I think she did??), skip to section 5 immediately.

---

## 1. Alert Classification

When PagerDuty fires, you'll get one of these codes:

| Code | Meaning | Who cares |
|------|---------|-----------|
| EXC-WARN | Temp within 0.5°C of threshold | You, mildly |
| EXC-SOFT | Threshold crossed < 15 min | You, urgently |
| EXC-HARD | Threshold crossed > 15 min | You, DEA, FDA, your manager's manager |
| EXC-CRIT | > 2°C deviation, > 30 min | Everyone. Call Dmitri. |

EXC-CRIT at 2am means you wake people up. I don't care if it's Sunday. Wake them up.

---

## 2. Access

SSH into the monitoring cluster:

```
ssh qaops@frostline-mon-01.internal
# password is in 1Password under "FrostLine Prod Monitor"
# or ask me, I know it
```

Dashboard is at https://frostline-internal.fastauctionaccess.com:8443/excursions
(yes the domain is wrong, long story, JIRA-3341, still open)

Grafana: https://grafana.frostline.internal — login is `readonly / Fr0stL1ne!` for QA, don't touch the alerts panel

---

## 3. Triage Steps

### 3.1 Check for Sensor Fault First

```bash
./scripts/check_sensor_health.sh --bay ALL --format short
```

If you see `DRIFT_FLAG=true` on any CR-7 unit in Bay 4, that's probably the ghost again. Cross-reference with the physical log sheet (yes, paper, hanging on the door of Bay 4, I know).

Sensor serial numbers that have been flaky:
- CR7-04-017 — replaced once, still weird (since August, ticket #441)
- CR7-04-023 — calibration is off by ~0.3°C consistently. Known. Budgeted for Q1 replacement. Maybe.
- CR7-09-002 — this one I actually don't trust at all. TODO: ask Yusuf if he ever got the RMA sorted

### 3.2 Confirm Real Excursion

Pull the raw sensor log:

```bash
python3 tools/excursion_query.py \
  --sensor <SENSOR_ID> \
  --window 60m \
  --output table
```

Compare against backup sensor in the same bay. If only one sensor is showing the excursion: hardware fault, not a real event. Document it and go back to sleep.

If two or more sensors agree: real event. Continue to section 4.

*nota bene — always check backup sensor. I cannot stress this enough. The Pemberton thing could have been avoided.*

---

## 4. Real Excursion Response

### 4.1 Identify Affected Inventory

```bash
./scripts/get_affected_lots.sh \
  --bay <BAY_ID> \
  --start-time "<TIMESTAMP>" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

Output goes to `/var/log/frostline/excursion_<DATE>.json`. Keep this. Do not delete this. Do NOT delete this.

### 4.2 Quarantine

Immediately flag affected lots in the registry:

```bash
python3 tools/quarantine_lots.py \
  --lot-file /var/log/frostline/excursion_<DATE>.json \
  --reason "temperature_excursion" \
  --operator "<YOUR_NAME>"
```

This sets the hold flag in the DB and prevents dispatch. Double-check in the UI that the lots show `STATUS: QUARANTINE` before doing anything else. I have seen this script fail silently. CR-2291 is open on this.

### 4.3 Notify

Waketime matrix:

- **0–15 min, EXC-SOFT:** Slack `#frostline-excursions` is enough. Tag the shift supervisor.
- **15–30 min, EXC-HARD:** Call shift supervisor directly. Slack is not enough at this point.
- **30+ min or EXC-CRIT:** Call Dmitri (+1-503-XXX-XXXX, in PagerDuty contacts). Also call the client's QA contact from `docs/client_contacts.xlsx` (yes xlsx, I know, je sais, it's legacy).

If it's a Tier 1 product see section 5. If you haven't already jumped to section 5 by now I'm frustrated with you.

---

## 5. Tier 1 / Regulatory Products

If the affected product is on the Tier 1 list (insulin, oncology biologics, anything marked `DEA_SCHEDULE != null` in the product registry), the clock is different:

**You have 30 minutes total before we are required to open a deviation report.**

```bash
python3 tools/open_deviation.py \
  --lot-file /var/log/frostline/excursion_<DATE>.json \
  --tier 1 \
  --operator "<YOUR_NAME>" \
  --notify-legal true
```

This sends an email to compliance@[client] and logs to the FDA audit trail table. Do not skip `--notify-legal`. I mean it. Ask Beatriz what happened in September if you want a horror story.

The deviation number goes into the `#frostline-compliance` Slack channel manually. The automation for this is broken. JIRA-4102. Open since forever.

---

## 6. Post-Incident

Fill out `templates/excursion_report_template.docx` (в папке docs/templates/).

Required fields that people always miss:
- Affected lot numbers (all of them)
- Excursion duration in minutes (не "approximately", exact)
- Temperature delta at peak
- Operator who executed quarantine
- Client notification time (timestamp, not "around 2am")

Send to: compliance-ops@frostline.internal CC: client QA contact

Keep the sensor logs. The raw ones. Archive them:

```bash
./scripts/archive_excursion.sh --date <DATE> --event-id <DEVIATION_NUMBER>
```

Archives go to S3 (bucket: `frostline-audit-archive-prod`, see `config/aws.yaml` for keys — TODO move those to secrets manager, I know).

---

## 7. Known Issues / Corner Cases

- **Bay 9 HVAC kicks on at 03:15 UTC** and can spike readings by 0.8°C for ~4 min. Not a real excursion. If you get paged at exactly 03:15-03:20, check HVAC logs first.
- **Client "Hargrove Medical"** has a tighter SLA — their threshold is ±1.5°C not ±2°C. Their stuff is tagged `CLIENT_SLA_STRICT=true` in the DB.
- The monitoring bridge between Bay 12 and the main system drops packets sometimes during high load. If Bay 12 shows a flat line (all sensors same value for > 5 min), it's a network fault not an excursion. `ping frostline-bay12-mon.internal` to check.
- If `check_sensor_health.sh` itself crashes: reboot is `sudo systemctl restart frostline-sensor-bridge` on `mon-01`. I don't know why it crashes sometimes. 모르겠어. It just does.

---

## 8. Contacts

| Name | Role | When to call |
|------|------|-------------|
| Dmitri | Head of QA Ops | EXC-CRIT only, he will be angry otherwise |
| Sasha | My backup / wrote most of the tooling | anytime honestly she doesn't sleep |
| Beatriz | Compliance | Tier 1 events, regulatory questions |
| Yusuf | Infrastructure | Sensor hardware, network faults |
| Fatima | Product data / client contacts | If you can't find a client's QA contact |

Emergency compliance hotline: in 1Password under "FrostLine Regulatory Hotline" — do not put this in git again, Marcus

---

*si tienes preguntas a las 2am, escríbeme por Slack. probablemente estoy despierto.*