# How to Study C1: Clos Math and Design (Week 1)

> Checkpoint: [Phase 1 → C1](../../../Phase-1-DC-Fabric-Core/README.md)
> Time box: **~10–12 h** this week. Hard cap: 2× (24 h), then move on and note the gap.
> Method: the 6-step loop in [`00-How-To-Study.md`](../../../00-How-To-Study.md). This file applies that loop to C1.

**Done when:** `Phase-1-DC-Fabric-Core/proofs/c1-design.md` exists with a diagram and every calculation shown, and you can answer the self-test at the bottom **cold**.

---

## 0. What you are really learning

Strip C1 down and it is three skills:

1. **Port arithmetic.** Bandwidth down vs. bandwidth up, per switch. That number is the oversubscription ratio.
2. **The two scaling limits of a 3-stage Clos:**
   - *Number of spines* is capped by **uplink ports per leaf**.
   - *Number of leaves* is capped by **ports per spine**.
3. **When 3-stage runs out**, you add a layer (5-stage: pods + superspine). You need to know exactly which number forces this.

Everything else (fat-tree theory, RFC 7938's routing design) explains *why* the industry builds it this way. Keep the three skills as the target. If something you're reading doesn't feed one of them, skim it.

---

## 1. Map (≤30 min, day 1)

Before reading anything, write these three questions at the top of a blank `topic-notes.md` copy (from `templates/`). Use them, or replace them with your own:

1. Why does a Clos built from many small identical switches beat one big chassis switch or a 3-tier core/agg/access tree?
2. Given port counts and speeds, how do I compute oversubscription, the number of spines, and the maximum fabric size?
3. Why does RFC 7938 choose eBGP (not OSPF/IS-IS) for the underlay, and how are ASNs assigned?

Then skim the two tables of contents below. Do not take notes yet.

---

## 2. Core read (3–4 h, days 1–2)

### 2a. Al-Fares et al. 2008, "A Scalable, Commodity Data Center Network Architecture"
File: `../../Papers/A Scalable, Commodity Data Center Network Architecture (Al-Fares et al., 2008).md`

| Section | Read how | Why |
|---------|----------|-----|
| 1 Introduction | Read | The problem: 3-tier trees are oversubscribed and expensive at the top |
| 2.1–2.2 Current DC architecture, cost | Read | Where oversubscription comes from in a tree, and the 1:1 vs 2.5:1 vs 8:1 language |
| 2.3 Clos networks / fat-trees | **Read slowly, twice** | The core idea. Draw the k=4 fat-tree yourself from the text before looking at the figure |
| 3.1–3.2 Topology, addressing | Read | k pods, k/2 edge + k/2 agg per pod, (k/2)² cores |
| 3.3–3.4 Two-level lookup, flow classification | Skim | Historical. ECMP hashing in every switch ASIC replaced this |
| 3.5–3.8 Flow scheduling, fault tolerance | Skim | Note the idea; don't memorise |
| 4–5 Implementation, evaluation | Skip or skim figures | Not needed for C1 |
| 6 Packaging | Skim | Cabling is a real design limit; one paragraph of notes |

**Derive, don't memorise.** For a k-ary fat-tree built from k-port switches, derive these yourself on paper:
- pods = k
- edge switches per pod = k/2, aggregation switches per pod = k/2
- hosts per edge switch = k/2, so hosts per pod = (k/2)²
- core switches = (k/2)²
- **total hosts = k³/4** (check: k=4 → 16 hosts; k=48 → 27,648 hosts)

Then connect it to today's vocabulary: a fat-tree **pod** is a 3-stage leaf-spine fabric (edge = leaf, aggregation = spine). The **core** layer is a superspine. A fat-tree is a 5-stage Clos.

### 2b. RFC 7938, "Use of BGP for Routing in Large-Scale Data Centers", sections 1–5
Link: <https://www.rfc-editor.org/rfc/rfc7938>

| Section | Read how | What to pull out |
|---------|----------|------------------|
| 1 Introduction | Read | Scale assumptions |
| 2 Network design requirements | Read | Bandwidth and traffic patterns, CAPEX, OPEX, simplicity. These are your design criteria |
| 3 Data center topologies overview | **Read slowly** | 3.1 traditional tree and its oversubscription; 3.2 Clos: 3-stage vs 5-stage, **the Tier-1/Tier-2/Tier-3 naming**, how the "folded" Clos is drawn |
| 4 Data center routing overview | Read | L2-only vs hybrid vs L3-only, and why L3 to the ToR wins |
| 5 Routing protocol design | Read | 5.1 why eBGP; 5.2 ASN allocation (private ASNs, all Tier-1 in one ASN, one ASN per ToR or per Tier-2 cluster), prefix advertisement, summarisation trade-offs |

**Stop rule:** stop reading when you can explain the three-tier naming in RFC 7938 and do the k³/4 derivation without looking. That's enough to attempt the design.

Optional, only if you have time: Dutt, *Cloud Native Data Center Networking*, the Clos chapter (see `Phase-1-DC-Fabric-Core/resources.md`). It is the clearest practical treatment of oversubscription and 5-stage pods.

---

## 3. The math toolkit (learn this by heart)

Write each formula in your own words in your notes, and say what each one *means*, not only what it equals.

### Per-leaf bandwidth
```
downlink_bw   = servers_per_rack × server_speed
uplink_bw     = uplinks_per_leaf × uplink_speed
oversub       = downlink_bw / uplink_bw          (written as N:1)
```
"3:1 or better" means oversub ≤ 3. So:
```
uplink_bw_needed  ≥ downlink_bw / 3
uplinks_per_leaf  = ceil(uplink_bw_needed / uplink_speed)
```

### Spine count (3-stage, one link from each leaf to each spine)
```
spines = uplinks_per_leaf
```
Every leaf connects once to every spine. That is what makes it a Clos and gives every leaf-to-leaf path the same length (2 hops). Some designs use 2 links per spine; then `spines = uplinks_per_leaf / links_per_spine`. State which one you're doing.

### Spine port usage and fabric size limit
```
spine_ports_used  = leaves × links_per_spine
max_leaves        = spine_port_count / links_per_spine
max_spines        = leaf_uplink_port_count
max_servers       = max_leaves × servers_per_rack
```
**The leaf count is capped by spine radix.** When you need more leaves than a spine has ports, a 3-stage design is finished, and you go to 5-stage.

### 5-stage (pods + superspine), roughly
- Each pod is a 3-stage fabric. Its spines now split their ports: about half down to leaves, half up to the superspine (for 1:1 at the spine layer; less up if you accept spine-layer oversubscription).
- `max_pods ≈ superspine_port_count` (one link from each pod spine to each superspine in its plane).
- Learn the shape, not every formula. You need to be able to say *when* and *why* you add the layer.

### Failure math (often forgotten)
With S spines, losing one spine removes 1/S of each leaf's uplink bandwidth:
```
oversub_after_1_spine_failure = downlink_bw / (uplink_bw × (S−1)/S)
```
A design that is exactly 3:1 healthy is worse than 3:1 during a failure. Decide whether "3:1" is a healthy-state or failure-state requirement, and write that assumption down.

---

## 4. Worked example (different numbers on purpose)

Don't copy this into your proof. Use it to check your method, then do the real problem from a blank page.

**Problem:** 16 racks × 48 servers × 10G. 40G uplinks. Oversubscription 3:1 or better. Spine switch has 32 × 40G ports. Leaf has 48 × 10G + 6 × 40G.

1. downlink_bw = 48 × 10G = **480G**
2. uplink_bw_needed ≥ 480 / 3 = **160G**
3. uplinks_per_leaf = ceil(160 / 40) = **4** → uplink_bw = 160G → oversub = 480/160 = **3:1** ✅ (exactly at the limit)
4. spines = 4 (one link to each)
5. spine ports used = 16 leaves × 1 = 16 of 32 → room to grow
6. max_leaves = 32 → max_servers = 32 × 48 = **1,536**
7. Could add spines? Leaf has 6 uplinks → max 6 spines → with 6, uplink = 240G → **2:1**
8. One spine fails (4-spine design): 480 / (160 × 3/4) = 480/120 = **4:1** ❌ breaks the requirement in failure. A design note would flag this and suggest 5 spines (3:1 during a failure).
9. Beyond 32 racks → 5-stage, or swap to a bigger spine (64-port).

Notice the shape: **inputs → per-leaf math → spine count → port check → growth limit → failure check → assumptions.** Your proof should follow the same shape.

---

## 5. Build: do the real design (4–5 h, days 3–5)

The problem: **32 racks × 40 servers × 25G, 100G uplinks, 3:1 or better.** Answer: how many spines, how many uplinks per leaf, and the largest size before 5-stage.

### Step 1: Pick and state your hardware
The problem doesn't give port counts, so choosing them is part of the design. Look at real datasheets (this also prepares you for the Apstra "logical device" concept in C7):
- **Leaf:** a common 25G ToR is 48 × 25G + 8 × 100G (e.g. Juniper QFX5120-48Y class). Check: are 40 server ports enough? What are the other 8 for?
- **Spine:** compare a 32 × 100G box vs a 64 × 100G box (or 32 × 400G broken out to 4 × 100G). Count your leaves against the port count. One of these choices leaves no room to grow at all. Find out which, and why that matters.

Write the chosen models and port counts in an "Assumptions" table.

### Step 2: State the rest of your assumptions
- Single-homed or dual-homed servers? (Dual-homing with ESI-LAG, coming in C5, changes how many server-facing ports each leaf needs. Pick one and say why.)
- Is 3:1 a healthy-state or failure-state target?
- Ports reserved on spines for border leaves / external connectivity? (RFC 7938 §5.2.5 hints you need some.)

### Step 3: Do the math in this order
1. Downlink bandwidth per leaf.
2. Minimum uplink bandwidth for 3:1 → uplinks per leaf → actual ratio.
3. Spine count.
4. Spine ports used vs available.
5. Max leaves and max servers in 3-stage with your spine choice.
6. Max spines (from leaf uplink count) and the best oversubscription you could reach.
7. Failure check: one spine down.
8. Where 5-stage starts, and a one-paragraph sketch of what the 5-stage version would look like.

### Step 4: Draw the diagram
Do it **by hand first** (paper photo is fine), then clean it up as ASCII or with the excalidraw skill. It must show:
- spines and leaves with counts (draw a few, then "…" with a label like `leaf-01 … leaf-32`)
- link speed and count on the leaf→spine links
- server count and speed per leaf
- the oversubscription number written on the leaf

ASCII starter (fill in the blanks, add the rest):
```
        [spine-1]   [spine-2]   ...   [spine-?]        ?? × 100G ports each
          |  \  \     /  |  \           /  |
          |   \   ...      ...       ...   |            1 × 100G leaf→each spine
        [leaf-01]   [leaf-02]   ...   [leaf-32]        ?? × 100G up, ?:1 oversub
          ||||        ||||               ||||
        40 × 25G    40 × 25G           40 × 25G
```

### Step 5: Write `proofs/c1-design.md`
Suggested skeleton:
```markdown
# C1 Design: 32-Rack Leaf-Spine Fabric

## Requirements
## Assumptions (hardware, homing, failure target)
## Diagram
## Calculations
### Per-leaf bandwidth and oversubscription
### Spine count
### Spine port usage
### Failure case (one spine down)
### Growth limit of this 3-stage design
## When and how to go 5-stage
## Underlay notes (RFC 7938): ASN plan in one paragraph
## Open questions / things I'm unsure about
```
Show every number with units. A reviewer should be able to check each line without a calculator surprise.

---

## 6. Break: what-if drills (1–2 h, day 5–6)

For each one, **write your prediction first**, then compute. Record wrong predictions in the "What I broke" table of your topic notes. Those are the most valuable lines this week.

1. Requirement changes to **1:1**. How many uplinks per leaf? Does your leaf have that many 100G ports? If not, what are your options (400G uplinks, fewer servers per rack, a different leaf)?
2. Servers become **dual-homed** to a leaf pair. How many leaves now? Does it still fit in your spine?
3. The business wants **100 racks**. Can your design do it as 3-stage with a 64-port spine? With a 32-port spine? Sketch the 5-stage version.
4. Servers upgrade to **50G** but uplinks stay at 100G. What's the new ratio, and what is the cheapest fix?
5. One leaf loses **one uplink** (not a whole spine). What happens to that rack's oversubscription, and to ECMP traffic from other racks heading to it?
6. Your spine choice uses 400G ports broken out 4 × 100G. How does that change max leaves?

---

## 7. Teach-back (1 h, day 6)

One page, in your own words, in your topic notes (`templates/topic-notes.md`). Explain to an imaginary junior colleague:
- why a Clos instead of a big chassis or a 3-tier tree
- the two limits of 3-stage (leaf uplinks cap spines; spine radix caps leaves)
- how you got from "32 racks × 40 × 25G" to your spine count, step by step
- what 5-stage is and the exact moment you'd need it
- why eBGP and how the ASNs are laid out (one paragraph)

Where you start hand-waving, go back to section 2 for that piece only.

---

## 8. Self-test (cold: day 7, then +7 days, then at phase exit)

Answer without notes. Mark ✅ / 🟡 / ❌ and re-study only the 🟡 and ❌.

From `Phase-1-DC-Fabric-Core/questions.md`:
- **Q5.** 48 × 25G servers, 6 × 100G uplinks: oversubscription? How to reach 1:1?
- **Q6.** Why eBGP for the underlay? ASN scheme? Why the same ASN on all spines?
- **Q12.** When do you need 5-stage? What is a collapsed spine for?

Extra C1 drills:
1. Derive total hosts in a k-ary fat-tree. What is it for k = 32?
2. Name the two numbers that cap a 3-stage Clos, and which dimension each one caps.
3. A 4-spine fabric is exactly 3:1. What is it with one spine down?
4. Map RFC 7938's Tier-1 / Tier-2 / Tier-3 to spine / leaf / superspine terms for a 5-stage fabric.
5. Why does every leaf connect to every spine? What breaks if one leaf skips a spine?
6. Why is a 3:1 ratio usually acceptable for general compute, and when is it not? (Hint: look ahead to Phase 3, AI clusters.)

---

## Week-1 schedule at a glance

| Day | Session | Output |
|-----|---------|--------|
| Day 1 (1.5 h) | Map + Al-Fares §1–2.3 | 3 questions; hand-drawn k=4 fat-tree |
| Day 2 (1.5 h) | Al-Fares §3.1–3.2 + RFC 7938 §1–5 | k³/4 derivation; ASN scheme in your words |
| Day 3 (1.5 h) | Math toolkit + worked example | Formulas in your own words; example checked |
| Weekend (3–4 h) | Real design: hardware, math, diagram | Draft `proofs/c1-design.md` |
| Day 6 (1.5 h) | What-if drills + teach-back | "What I broke" table; one-page teach-back |
| Sunday (30 min) | Weekly review + self-test #1 | ✅/🟡/❌ marks; tick C1 only if the proof exists |

## Traps specific to C1
- **Forgetting units and line rates.** 40 × 25G is 1,000G (1 Tbps). Do bandwidth in G throughout and convert only at the end.
- **Confusing "uplinks per leaf" with "spines".** They're equal only with one link to each spine. Say which you mean.
- **Designing with zero headroom.** A fabric that fills every spine port on day one can't grow without a forklift change. Growth is part of the question.
- **Ignoring failure state.** Always do the "one spine down" line.
- **Reading all of Al-Fares.** Sections 4–5 are about a 2008 prototype. Don't spend your week there.
