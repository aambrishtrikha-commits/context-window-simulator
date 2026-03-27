# Context Window Simulator

Simulate and visualize how LLMs process context windows — attention decay, information loss, optimal placement experiments.

## Overview

### What It Does
Visualize where information gets lost in large context windows. Test whether your prompt structure survives at 10K, 50K, 100K, 200K tokens.

### Key Findings (from research)
1. **Primacy effect**: First 500 tokens get highest attention
2. **Recency effect**: Last 2000 tokens get high attention
3. **Lost in the middle**: Tokens at 30-70% depth get lowest attention
4. **Needle-in-haystack**: Retrieval accuracy drops for info placed in the middle

### Simulator Features
- Place test information at different positions
- Measure retrieval accuracy per position
- Visualize attention heatmaps
- Compare across context sizes (8K vs 200K)
- Test your actual prompts before deployment

## Topics

`context-window` `research` `attention` `llm` `simulation` `visualization`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
