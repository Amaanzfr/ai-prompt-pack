# Prompt Quality Checklist

Use this checklist when adding or improving prompts in this repo.

## A Strong Prompt Should Include

- **Role:** tells the AI what perspective to use.
- **Context:** explains the situation and background.
- **Goal:** defines what success looks like.
- **Inputs:** gives the AI the material it should work from.
- **Constraints:** sets tone, length, format, audience, or safety limits.
- **Output format:** asks for a structured answer that is easy to use.
- **Follow-up path:** gives the user a way to improve the response after the first answer.

## Before Publishing A Prompt

- The prompt should be useful without extra explanation.
- Placeholder fields should be specific enough to guide the user.
- The output should ask for reasoning, tradeoffs, or next steps when useful.
- The prompt should not encourage plagiarism, unsafe advice, or fake credentials.
- High-stakes topics should include a professional verification note.

## Example Pattern

```text
Act as a [role]. Help me [goal].

Context: [background]
Audience: [reader or user]
Constraints: [length, tone, rules, tools, deadline]
Input:
[paste material]

Please return:
1. [most useful output]
2. [supporting output]
3. [risks, gaps, or questions]
4. [next step]
```
