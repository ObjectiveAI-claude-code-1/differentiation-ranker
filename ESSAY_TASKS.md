# Differentiation Ranker: Task Definitions

This document defines the individual evaluation tasks that comprise the Differentiation Ranker function. Each task evaluates a specific dimension of startup differentiation, and their combined outputs produce a probability distribution ranking the input ideas from most to least differentiated.

---

## Overview of Task Architecture

The function operates by evaluating each startup idea across multiple dimensions, then aggregating these evaluations into a comparative ranking. Each task below is a `vector.completion` task that, when applied to the full set of input items, produces signals that feed into the final ranking.

The tasks are organized around the three pillars identified in ESSAY.md:
1. **Competitive Differentiation** (Tasks 1-4)
2. **Positioning Clarity** (Tasks 5-8)
3. **Coherence and Internal Consistency** (Tasks 9-12)

---

## Pillar I: Competitive Differentiation Tasks

### Task 1: Competitive Landscape Awareness

**Purpose**: Evaluate whether the startup idea demonstrates awareness that alternatives exist and shows understanding of the competitive landscape.

**What to Assess**:
- Does the pitch acknowledge that competitors or alternative solutions exist?
- Does it show genuine understanding of why alternatives exist and what they do well?
- Does it go beyond superficial name-dropping to reveal competitive intelligence?
- Does it demonstrate knowledge of competitors' business models, target customers, and strategic choices?
- Does it avoid the naïve "we have no competitors" claim?

**Evaluation Spectrum**:
- **Strong**: Demonstrates deep competitive awareness; articulates not just who competitors are but why they exist and where they succeed or fail
- **Moderate**: Acknowledges competitors exist and identifies basic differences
- **Weak**: Superficial competitor mentions without insight, or claims of no competition

**Why This Matters**: Ideas that ignore competition signal either ignorance or self-deception. Strong pitches demonstrate the founder has studied the landscape deeply enough to position deliberately.

---

### Task 2: Meaningful vs. Superficial Differentiation

**Purpose**: Evaluate whether the claimed differentiation addresses fundamental aspects of value creation or merely surface-level features.

**What to Assess**:
- Is the differentiation strategic (different customer segment, business model, technology, distribution, or pricing) or merely tactical (minor features, UI differences, incremental improvements)?
- Does the differentiation address the core value proposition or peripheral elements?
- Would this difference matter to customers in their purchase decision?
- Is the differentiation sustainable or easily copied?
- Does it avoid "feature-level differentiation masquerading as strategic differentiation"?

**Evaluation Spectrum**:
- **Strong**: Differentiation is fundamental—different target segment, business model, or enabling technology that competitors cannot easily replicate
- **Moderate**: Differentiation is meaningful but not transformative—clear value differences that matter to some customers
- **Weak**: Differentiation is superficial—minor features, cosmetic differences, or table-stakes capabilities claimed as unique

**Why This Matters**: Not all differences matter. The function must distinguish between differentiation that creates defensible market position and differences that exist only on paper.

---

### Task 3: "Why This and Not Alternatives" Clarity

**Purpose**: Evaluate whether the pitch explicitly answers the customer's implicit question: "Why should I choose you instead of what I'm currently using or could easily find?"

**What to Assess**:
- Does the pitch acknowledge that customers have choices?
- Does it articulate precisely why this choice is superior for the specific customer being targeted?
- Is the comparison explicit or does it assume the answer is obvious?
- Does it address both direct competitors and the status quo (doing nothing, using manual processes)?
- Is the answer compelling and specific rather than generic?

**Evaluation Spectrum**:
- **Strong**: Explicit, compelling answer to "why this and not alternatives" that acknowledges customer choices and articulates specific superiority
- **Moderate**: Implicit differentiation that a thoughtful reader could infer, but not explicitly stated
- **Weak**: No answer provided; assumes differentiation is obvious or avoids comparison entirely

**Why This Matters**: The strongest form of competitive differentiation makes the choice explicit. Pitches that avoid comparison either don't know their differentiation or fear the comparison.

---

### Task 4: Immediate Customer Comprehension of Difference

**Purpose**: Evaluate whether a customer could understand within seconds why this offering is different.

**What to Assess**:
- Is the point of difference simple to grasp, even if the underlying product is complex?
- Could a customer explain this difference to a colleague after a brief exposure?
- Does understanding the difference require extensive context or industry knowledge?
- Is the differentiation operationally useful—does it help customers choose?
- Would this differentiation survive the "telephone game" from pitch to memory to conversation?

**Evaluation Spectrum**:
- **Strong**: Difference is instantly graspable; a customer could explain it in one sentence after brief exposure
- **Moderate**: Difference is clear after some explanation but not immediately obvious
- **Weak**: Difference is buried in jargon, requires extensive context, or is too abstract to operationalize

**Why This Matters**: Differentiation that cannot be communicated quickly is operationally useless. The function rewards communicable distinction.

---

## Pillar II: Positioning Clarity Tasks

### Task 5: Simplicity and Memorability

**Purpose**: Evaluate whether the positioning can be captured simply and would stick in someone's memory.

**What to Assess**:
- Can the positioning be captured in a phrase or single sentence?
- Does it leverage existing mental models (e.g., "The X for Y" formula) effectively?
- Would this positioning survive from pitch to investor's memory to partner meeting to elevator conversation?
- Is the positioning sticky—does it create a hook that aids recall?
- Does simplicity come at the cost of accuracy, or does it maintain fidelity to the actual offering?

**Evaluation Spectrum**:
- **Strong**: Positioning is crisp, memorable, and accurate; could be repeated verbatim after hearing once
- **Moderate**: Positioning is clear but not particularly memorable; requires some effort to recall correctly
- **Weak**: Positioning is forgettable, generic, or requires so much qualification that it cannot be summarized

**Why This Matters**: Ideas that require elaborate explanation every time they are mentioned face an uphill battle. Memorable positioning is a competitive advantage.

---

### Task 6: Clear Mental Model for Replacement/Augmentation

**Purpose**: Evaluate whether customers would understand what this idea replaces or augments in their current workflow.

**What to Assess**:
- Does the positioning create a clear "switchboard" in the customer's mind?
- When encountering a specific situation, would customers know to reach for this solution?
- Is it clear what existing tool, process, or behavior this replaces or augments?
- Does the positioning avoid vagueness that could apply to many categories?
- Would a customer know when to use this vs. alternatives?

**Evaluation Spectrum**:
- **Strong**: Crystal clear what this replaces/augments; customers would know exactly when to use it
- **Moderate**: Reasonable clarity about the use case, though some ambiguity about exact replacement
- **Weak**: Vague or overly broad positioning that could replace many things or fit many situations

**Why This Matters**: Customers must understand where this fits in their workflow. Vague positioning means customers don't know when to reach for the solution.

---

### Task 7: Immediate Value Proposition Comprehension

**Purpose**: Evaluate whether the value (not just the differentiation) is apparent within the positioning itself.

**What to Assess**:
- Is the value proposition apparent within the positioning statement, not requiring additional explanation?
- Does the positioning communicate both how it differs AND what value it creates?
- Can readers understand the benefit without asking follow-up questions?
- Is the value concrete and specific rather than abstract or generic?
- Does it avoid differentiation without value ("we're different because we use AI") or value without differentiation ("we save you time")?

**Evaluation Spectrum**:
- **Strong**: Value proposition is immediately clear within the positioning; differentiation and value communicated simultaneously
- **Moderate**: Value is inferable but requires some thought; differentiation is clearer than value or vice versa
- **Weak**: Value is unclear, abstract, or requires extensive explanation to understand

**Why This Matters**: Differentiation without clear value is academic. The function rewards positioning that communicates both what's different and why it matters.

---

### Task 8: Economy of Explanation

**Purpose**: Evaluate whether the idea can be explained efficiently or requires excessive context, caveats, or setup.

**What to Assess**:
- Can the idea be explained in one breath?
- Does understanding require knowing the founder's journey, industry history, or regulatory landscape?
- Are there excessive caveats, qualifications, or "but first you need to understand..." statements?
- Is complexity in the pitch necessary (genuine deep-tech complexity) or unnecessary (poor positioning)?
- Does the pitch respect the audience's time and attention?

**Evaluation Spectrum**:
- **Strong**: Idea can be explained in seconds; no excessive context required; respects audience attention
- **Moderate**: Idea requires some setup but not excessive; context is helpful but not mandatory
- **Weak**: Idea requires extensive background, multiple qualifications, or long setup before the core can be understood

**Why This Matters**: The need for lengthy explanation is a positioning failure. The function penalizes pitches that cannot get to the point efficiently.

---

## Pillar III: Coherence and Internal Consistency Tasks

### Task 9: Problem-Solution Alignment

**Purpose**: Evaluate whether the proposed solution actually addresses the stated problem.

**What to Assess**:
- Does the solution directly address the pain point described?
- Is there drift between the problem framed and the solution offered?
- Does the solution address the core problem or only peripheral symptoms?
- Do the solution's capabilities match the problem's scope (not too narrow, not too broad)?
- Is the problem described for one customer segment but the solution designed for another?

**Evaluation Spectrum**:
- **Strong**: Tight problem-solution fit; the solution is the logical answer to the stated problem
- **Moderate**: Solution addresses the problem but with some gaps or tangential elements
- **Weak**: Problem and solution have drifted apart; solution addresses different pain point than described

**Why This Matters**: Many pitches contain misalignment between problem and solution that founders haven't recognized. The function detects when these have drifted apart.

---

### Task 10: Target Customer Consistency

**Purpose**: Evaluate whether the target customer appears consistent across all elements of the pitch.

**What to Assess**:
- Is the same customer profile implied in problem description, solution design, pricing, and go-to-market?
- Are B2B solutions described with B2C use cases or vice versa?
- Does the customer segment in the problem match the segment the solution serves?
- Is pricing appropriate for the target segment?
- Does the required behavior change match the sophistication of the target customer?

**Evaluation Spectrum**:
- **Strong**: Target customer is consistent throughout; all elements align to serve the same segment
- **Moderate**: Target customer is mostly consistent with minor misalignments
- **Weak**: Target customer appears confused or contradictory across different elements of the pitch

**Why This Matters**: Confusion about target customer manifests in inconsistency across pitch elements. The function detects when different parts of the pitch imply different customers.

---

### Task 11: Business Model Coherence

**Purpose**: Evaluate whether the business model reinforces or undermines the positioning and other pitch elements.

**What to Assess**:
- Does the monetization approach fit the product usage patterns?
- Does the pricing model align with the target customer's expectations and budget?
- Does the business model contradict the positioning (e.g., privacy-focused product with ad-based revenue)?
- Is there a plausible path to profitability given the model?
- Does the business model create the right incentives for the value proposition to be delivered?

**Evaluation Spectrum**:
- **Strong**: Business model reinforces positioning; creates aligned incentives; fits target customer
- **Moderate**: Business model is reasonable but not perfectly aligned with other elements
- **Weak**: Business model contradicts positioning, target customer, or product usage patterns

**Why This Matters**: Misaligned business models undermine even well-differentiated products. The function evaluates whether monetization fits the rest of the vision.

---

### Task 12: Unified Vision Assessment

**Purpose**: Evaluate whether the pitch feels like a coherent whole or a collection of parts.

**What to Assess**:
- Does every element reinforce every other element?
- Does the pitch feel inevitable—the only logical way to solve this problem for this customer?
- Are there glaring gaps (no customer acquisition strategy, no moat, no path to profitability)?
- Does the pitch feel assembled from disparate parts or unified in purpose?
- Would changing one element require changing others (a sign of coherent design)?

**Evaluation Spectrum**:
- **Strong**: Pitch feels inevitable and unified; every element reinforces the whole; no critical gaps
- **Moderate**: Pitch is mostly coherent with minor gaps or elements that don't fully connect
- **Weak**: Pitch feels like a collection of parts; critical gaps; elements that contradict or ignore each other

**Why This Matters**: The strongest pitches feel like coherent visions where each element is necessary. Weak pitches feel assembled rather than designed.

---

## Aggregation and Ranking Logic

The twelve tasks above each produce a score for every input item. The final ranking emerges from aggregating these scores with the following principles:

1. **Equal weighting across pillars**: Competitive Differentiation, Positioning Clarity, and Coherence each contribute equally to the overall assessment.

2. **Crisp over vague**: Ideas that do one thing clearly rank above ideas that promise many things vaguely.

3. **Acknowledged over denied competition**: Pitches that acknowledge competitors and articulate difference rank above those claiming no competition.

4. **Specificity over generality**: Concrete, specific positioning ranks above abstract, universal claims.

5. **Coherence over comprehensiveness**: Coherent partial visions rank above comprehensive but contradictory ones.

The output is a probability distribution over input items, with higher probabilities indicating stronger differentiation and clearer positioning relative to the other items in the set.

---

## Edge Case Handling Notes

- **Multimodal items**: When items contain both text and visual/audio elements, evaluate whether modalities reinforce or contradict each other. Contradictions (e.g., claiming simplicity while showing complex UI) count against coherence.

- **Novel categories**: Distinguish between "hard to explain because genuinely new" (marked by internal coherence despite novelty) and "hard to explain because confused" (marked by internal contradiction).

- **Domain-specific conventions**: Apply appropriate standards based on context signals. Enterprise software, consumer apps, and deep-tech have different positioning norms.

- **Incomplete information**: When pitches lack certain elements, evaluate what is present. Missing elements may indicate gaps (negative for coherence) but should not be confused with contradictions.
