# Phase 2: Network Automation (≈5 weeks)

**Outcome:** you never hand-type fabric config again. Intent lives in a source of truth, configs are rendered from it, validated offline, pushed safely and checked afterwards. That is a mini version of what Apstra does.

## The 20%
- YANG data models + OpenConfig (read a model tree)
- NETCONF (candidate datastore, commit), with gNMI basics (Phase 5 goes deeper)
- Junos PyEZ (facts, RPCs, config load/commit)
- One multi-vendor library: **Nornir + NAPALM**
- Jinja2 templating from YAML data, and Ansible to push it
- Source of truth: **NetBox**
- Batfish for offline validation, and a CI/CD pipeline with pre/post checks and rollback

## Skip for now
RESTCONF (know it exists), pyATS/Genie (skim), TextFSM/TTP (only when you must parse CLI output), Netmiko internals.

---

## Checkpoints

- [ ] **C1: Read YANG (week 1)**
  - Install `pyang` and run `pyang -f tree` on `openconfig-interfaces.yang` and on an EVPN or BGP model.
  - **Proof:** an annotated tree that labels a container, a list (and its key), a leaf, a leaf-list and an augment.

- [ ] **C2: NETCONF by hand (week 1)**
  - Use `ncclient` against a Junos device: `get-config` (running), lock the candidate, `edit-config`, `validate`, `commit`, unlock.
  - **Proof:** the script, plus a paragraph on candidate vs running datastores.

- [ ] **C3: PyEZ inventory script (week 2)**
  - Collect facts plus BGP neighbor state from every lab device into one table or CSV.
  - **Proof:** the script and its output.

- [ ] **C4: Render everything (week 2)**
  - Describe the Phase 1 fabric in YAML (devices, ASNs, links, VNIs), then generate *full* leaf and spine configs with Jinja2. Diff them against your hand-written Phase 1 configs until they match.
  - **Proof:** `data/`, `templates/`, and the generated configs in your Fabric-in-a-Box repo.

- [ ] **C5: Push safely (week 3)**
  - Write an Ansible playbook (or Nornir + NAPALM) that pushes the rendered configs. Run it with check mode / `--diff` first, then with commit-confirmed.
  - **Proof:** a run log showing a no-op second run (that is what idempotency looks like).

- [ ] **C6: Source of truth (week 3–4)**
  - Model the fabric in NetBox (sites, devices, interfaces, IPs, ASNs, VLANs). Change C4 to pull its data from the NetBox API instead of YAML.
  - **Proof:** a screenshot of NetBox, plus the render script calling the API.

- [ ] **C7: Batfish validation (week 4)**
  - Load the rendered configs and assert: every BGP session would establish, there are no undefined references, and every loopback reaches every other loopback.
  - Then commit a bad change on purpose (wrong ASN) and watch the assertion fail.
  - **Proof:** a pytest file of Batfish assertions, with output from one failing run and one passing run.

- [ ] **C8: CI/CD pipeline (week 5)**
  - Build a GitHub Actions (or local) pipeline: lint YAML → render → Batfish → manual approval → push to lab → post-check (BGP and EVPN routes) → automatic rollback on failure.
  - **Proof:** a pipeline run where a broken change is **blocked**, and one where a good change is deployed.

## Mini-project: "Fabric-as-Code"
Extend Fabric-in-a-Box so the whole fabric comes from NetBox, through the pipeline, into the lab. Add a new leaf by editing NetBox only.

## Exit gate
- [ ] ≥80% of [questions.md](questions.md) ✅ cold
- [ ] Adding a leaf takes only NetBox edits plus one pipeline run
- [ ] You can explain how your pipeline differs from what Apstra does (intent model, graph, continuous validation)
