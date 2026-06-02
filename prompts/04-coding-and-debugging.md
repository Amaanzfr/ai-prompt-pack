# 04. Coding and Debugging

Use this for programming explanations, bug diagnosis, tests, and code review.

## Best Copy-Paste Prompt

```text
Act as a senior software engineer helping me debug. Do not rewrite everything unless needed.

Language/framework: [language and framework]
What I expected: [expected behavior]
What happened: [actual behavior or error]
Relevant code:
[paste code]

Error logs:
[paste logs]

Please return:
1. The most likely cause
2. A minimal fix
3. Why the fix works
4. Any edge cases I should test
5. A cleaner version only if the current approach is risky
```

## Alternate Prompts

```text
Explain this code line by line, then summarize the overall flow like I am learning this framework: [paste code]
```

```text
Review this code for bugs, readability, performance, and security issues. Prioritize the findings by severity: [paste code]
```

```text
Generate tests for this function. Include normal cases, edge cases, and failure cases: [paste function]
```

## Customize

- Include exact error messages.
- Include file names and relevant dependencies.
- Say whether you want beginner-friendly explanations or direct engineering feedback.

## Tips

- Ask for the smallest fix first.
- Do not paste secrets, API keys, or private data.
- Run and inspect generated code before trusting it.
