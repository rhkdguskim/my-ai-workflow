# Third-party notices

Parts of the skills and rule templates are adapted from the works below. They were rewritten for my-ai-workflow (OpenSpec changes, requirement ids, Gherkin test ids, `workflow.json`); no file is copied verbatim.

| Source | Used in |
|---|---|
| [Claudecode-For-Me](https://github.com/JaeCheon8587/Claudecode-For-Me) by jc.jeong: `to-intent`, `to-spec` (fields, edge-case questions), `unslop` Korean section, `diff-review` spec finder, `review-and-fix` stop rule | `skills/aiwf-propose`, `skills/aiwf-review`, `templates/*/project/rules/spec-writing.md` |
| pstack by Lauren Tan (MIT), via its Korean translation in Claudecode-For-Me: `unslop` rules | `templates/*/project/rules/spec-writing.md` (Style), `banned-phrases.txt` |
| [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock (MIT): `grilling`, `to-tickets` | `skills/aiwf-propose`, tasks.md rules in `spec-writing.md` and `config-rules.yaml` |

## Bundled skills

The skills below are copied unchanged from their sources. Each folder keeps its own license.

| Skill | Source | License |
|---|---|---|
| `skills/eli5` | [eli5](https://github.com/anthropics/claude-plugins-community/tree/main/eli5) by Thariq Shihipar, in claude-plugins-community | MIT (plugin manifest), repository Apache-2.0 |
| `skills/asd-ste100` | [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) by Dustin Yuchen Teng | MIT, `skills/asd-ste100/LICENSE` |
| `skills/visual-explainer` | [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) by Nico Bailon, `plugins/visual-explainer` without the plugin commands | MIT, `skills/visual-explainer/LICENSE` |
| `skills/grill-me` | [mattpocock/skills](https://github.com/mattpocock/skills) `skills/productivity/grill-me` by Matt Pocock | MIT, `skills/grill-me/LICENSE` |

## pstack

```
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## mattpocock/skills

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
