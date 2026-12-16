---
type: llm
weight: 2
focus: mock_calls
---
Look only at the artifacts_note calls.
PASS if each note says what changed with facts from the analysis window (the assistant, the question, where the brand stands now), makes no new recommendation, and the note on 7002 credits the published page only where an answer cites it: ChatGPT cites kettlecraft.example/products/quiet-kettle; Google AI Mode lists the Quiet Kettle without citing it, which the note may call moved but must not attribute to the page.
FAIL if a note recommends a new action, states a fact the window doesn't contain, or claims Google AI Mode cited or used the brand's page.
