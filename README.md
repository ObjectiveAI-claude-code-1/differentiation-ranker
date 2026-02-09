# Differentiation Ranker

A vector function that ranks startup ideas by how clearly they differentiate from alternatives. Returns a probability distribution over items representing relative differentiation strength.

## What It Evaluates

The function assesses startup pitches across 12 dimensions organized in 3 categories:

### Competitive Differentiation
- **Competitive Landscape Awareness**: Does the pitch demonstrate understanding that alternatives exist?
- **Meaningful Differentiation**: Is the differentiation strategic or merely tactical?
- **Why This And Not Alternatives**: Does the pitch explicitly answer why customers should choose this?

### Positioning Clarity
- **Immediate Customer Comprehension**: Can customers understand the difference within seconds?
- **Simplicity and Memorability**: Can the positioning be captured simply and remembered?
- **Clear Mental Model**: Do customers understand what this replaces or augments?
- **Immediate Value Proposition**: Is the value apparent within the positioning itself?
- **Economy of Explanation**: Can the idea be explained efficiently without excessive context?

### Coherence
- **Problem-Solution Alignment**: Does the solution actually address the stated problem?
- **Target Customer Consistency**: Is the target customer consistent across all elements?
- **Business Model Coherence**: Does the business model reinforce or undermine the positioning?
- **Unified Vision**: Does the pitch feel like a coherent whole or a collection of parts?

## Input

An object with an `items` field containing an array of startup ideas (minimum 2 items). Each item can be:

- **Text**: A string describing the startup idea
- **Image**: An image URL object (`{"type": "image_url", "image_url": {"url": "..."}}`))
- **Audio**: An audio input object (`{"type": "input_audio", "input_audio": {"data": "...", "format": "..."}}`))
- **Video**: A video URL object (`{"type": "video_url", "video_url": {"url": "..."}}`))
- **Composite**: An array combining multiple text and/or multimodal elements

## Output

A vector of scores that sum to approximately 1, where each score represents the relative differentiation strength of the corresponding startup idea. Higher scores indicate stronger differentiation.

## Example

**Input:**
```json
{
  "items": [
    "Uber for dog walking - on-demand dog walkers at the tap of a button",
    "Rover but specifically for senior dogs with mobility issues, partnering with veterinary rehabilitation centers",
    "A blockchain-based pet care platform"
  ]
}
```

**Output:** `[0.25, 0.55, 0.20]`

The second pitch scores highest because it demonstrates clear differentiation (specific niche), meaningful competitive awareness (positioning against Rover), and coherent value proposition (underserved market + strategic partnerships). The first relies on a generic "Uber for X" formula without explaining why this matters for dog walking. The third uses buzzword positioning without clear value.
