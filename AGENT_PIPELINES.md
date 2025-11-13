# Kiln AI - Agent Pipelines Documentation

This document describes all possible agent workflows and pipelines in the Kiln application, including data flows, prompt sequences, and processing steps.

---

## 1. Task Execution Pipeline

### Overview
The basic pipeline for executing a task with an LLM. This is the core workflow that all other pipelines build upon.

### ASCII Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         TASK EXECUTION PIPELINE                          │
└─────────────────────────────────────────────────────────────────────────┘

User Input
    │
    ▼
┌──────────────────┐
│ Task Definition  │  Contains: instruction, requirements,
│                  │           thinking_instruction (optional),
│                  │           output_json_schema (optional)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Prompt Builder   │  Strategies:
│   Selection      │  - Simple, Short
│                  │  - Few-Shot, Multi-Shot, Repairs
│                  │  - Simple CoT, Few-Shot CoT, Multi-Shot CoT
│                  │  - Saved Prompt, Fine-Tune Prompt
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Build Prompt    │  Combines:
│                  │  - Instruction
│                  │  - Requirements (if applicable)
│                  │  - Examples (if few/multi-shot)
│                  │  - Chain-of-Thought instructions (if CoT)
│                  │  - JSON schema instructions (if structured output)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Chat Formatter   │  Strategies:
│   Selection      │  - single_turn
│                  │  - two_message_cot_legacy
│                  │  - two_message_cot (current)
│                  │  - single_turn_r1_thinking
└────────┬─────────┘
         │
         ├─────────────────────────────────────────────┐
         │ single_turn                                 │ two_message_cot
         ▼                                             ▼
┌──────────────────┐                        ┌──────────────────┐
│  Turn 1 (final)  │                        │Turn 1 (thinking) │
│                  │                        │                  │
│ System: {prompt} │                        │ System: {prompt} │
│ User: {input}    │                        │ User: {input}    │
│                  │                        │       {thinking} │
└────────┬─────────┘                        └────────┬─────────┘
         │                                            │
         │                                            ▼
         │                                   ┌──────────────────┐
         │                                   │ LLM Response 1   │
         │                                   │ (CoT reasoning)  │
         │                                   └────────┬─────────┘
         │                                            │
         │                                            ▼
         │                                   ┌──────────────────┐
         │                                   │  Turn 2 (final)  │
         │                                   │                  │
         │                                   │ User: "Consider- │
         │                                   │  ing the above,  │
         │                                   │  return a final  │
         │                                   │  result."        │
         │                                   └────────┬─────────┘
         │                                            │
         └─────────────┬──────────────────────────────┘
                       ▼
              ┌──────────────────┐
              │  LLM Execution   │  Model processes messages
              │                  │  Returns output (and logprobs if requested)
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │ Output Processing│  Extract:
              │                  │  - Final output
              │                  │  - Intermediate outputs (CoT if two-turn)
              │                  │  - Logprobs (if requested)
              │                  │  - Structured data (if JSON schema)
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  Save Task Run   │  Store:
              │                  │  - Input
              │                  │  - Output
              │                  │  - Intermediate outputs
              │                  │  - Source (model, prompt_id, etc.)
              │                  │  - Trace (full conversation history)
              └────────┬─────────┘
                       │
                       ▼
                Task Run Result
```

### Data Flow

#### Input Data
- **User Input**: String or structured JSON object
- **Task Definition**: Task object with instruction, requirements, schemas
- **Run Config**: Model name, provider, prompt builder ID, chat strategy

#### Processing Steps

1. **Prompt Building**
   - Retrieves task instruction and requirements
   - Loads examples if few-shot/multi-shot (from high-quality previous runs)
   - Adds JSON schema instructions if structured output
   - Generates chain-of-thought instructions if CoT enabled

2. **Chat Formatting**
   - Single Turn: One system + user message
   - Two-Message CoT: First turn for thinking, second for final answer
   - R1 Thinking: Single turn with embedded thinking tags

3. **LLM Execution**
   - Sends formatted messages to model adapter (OpenAI, Bedrock, etc.)
   - Collects response(s)
   - Extracts logprobs if requested

4. **Output Processing**
   - Parses structured output if JSON schema provided
   - Validates against schema
   - Stores intermediate outputs (thinking)
   - Records full conversation trace

#### Output Data
- **Final Output**: String or JSON object (conforming to schema)
- **Intermediate Outputs**: Dictionary with "chain_of_thought" if CoT used
- **Task Run**: Complete record including input, output, trace, source metadata

### Variations

#### Simple vs Few-Shot vs Multi-Shot
- **Simple**: Just instruction + requirements
- **Few-Shot**: Adds up to 4 high-quality examples
- **Multi-Shot**: Adds up to 25 high-quality examples
- Examples are selected from:
  1. Repaired outputs (highest priority)
  2. High-rated outputs (4+ stars, sorted by rating)

#### Chain-of-Thought Variants
- Adds thinking instructions to any base strategy
- Can use default: "Think step by step, explaining your reasoning."
- Or custom thinking_instruction from task definition
- Delivered via two-turn conversation or single system message (legacy)

#### Structured Output
- If task has output_json_schema:
  - Schema added to prompt
  - Model configured for structured output mode (json_schema, function_calling, etc.)
  - Output parsed and validated
  - Validation errors raised if schema not matched

---

