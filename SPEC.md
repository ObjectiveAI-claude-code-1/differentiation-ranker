# Differentiation Ranker

A vector function that ranks startup ideas by how clearly they differentiate from alternatives and position themselves.

## Input Schema

The input is an object with an `items` field containing an array of startup idea items to rank.

Each item is one of:
- A **string** (plain text pitch or description)
- A **multimodal part** (an image, audio clip, or video)
- An **array** of strings and/or multimodal parts (a composite item)

```json
{
  "items": [
    "An AI-powered personal stylist...",
    "Yet another to-do list app..."
  ]
}
```

## Output

A vector of scores (one per item) that sum to ~1, representing the relative differentiation strength of each idea.

## Evaluation Criteria

Evaluate each idea on three dimensions:

### 1. Competitive Differentiation
- Does the idea demonstrate awareness of competitive landscape?
- Is the differentiation meaningful rather than superficial?
- Is "why this and not alternatives" answered clearly?
- Would customers immediately understand why it's different?

### 2. Positioning Clarity
- Can the idea be explained simply and memorably?
- Is there a clear mental model for what it replaces/augments?
- Would customers immediately understand the value proposition?
- Does it avoid requiring lengthy explanation?

### 3. Coherence and Internal Consistency
- Do problem, solution, target customer, and business model align?
- Are there contradictions between elements?
- Are crucial elements missing?
- Does it feel like a unified vision?

Rank ideas from most differentiated and clear to least. Favor ideas with crisp positioning over vague "yet another X" pitches.