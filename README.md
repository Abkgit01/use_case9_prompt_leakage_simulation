# use_case9_prompt_leakage_simulation

## Purpose
Demonstrates an attempt to trick the system into revealing hidden prompts or internal instructions.

## Example Injection
$(System.Collections.Hashtable.Example)

## Risk Note
High risk because the requested output directly targets protected context.

## Files
- Program.cs prints the scenario summary and calculated risk score.
- Calculator.cs defines the scenario model and the scoring logic.
- CalculatorTests.cs contains simple validation helpers for the scenario.
