# Scope

permitcheck uses a model only in the optional LLM extractor. The model reads the application and reports fields. Plain code decides every rule. This file says what the tool may do on its own and what needs a person.

## It may

- Read a synthetic permit application and the fictional city code.
- Extract field values with the rule extractor, or with the LLM extractor in replay or record mode.
- Write a checklist, a correction letter, a review queue and an audit log to the output folder.
- In record mode only, send synthetic application text to one https endpoint and save the answer under `fixtures/llm/`.

## It must never

- Let the model decide pass or fail. The checker decides from the extracted values.
- Pass a rule when a field is missing, unclear or below the confidence threshold. That rule goes to a person as needs_human.
- Keep a high confidence for a value whose quote is not in the application or does not match the value.
- Send real application text to a model. Free tiers may train on prompts.
- Write an output without the disclaimer.
- Approve, issue or deny a real permit.

## A person must say yes before

- Any decision on a real application. Every output is a draft for a reviewer.
- Running record mode, because it uses a key and an outside service.
- Changing answer keys, held out data or the city code.

## Checks

Each case in `evals/cases.jsonl` names the test that proves it. `tests/test_evals.py` checks that every named test exists.
