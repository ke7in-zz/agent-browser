# Failure Patterns

## FP-cc084182a4
- date: 2026-05-14
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: no tests ran in 0.00s
- failed_approach: Tool invocation failed: bash failed: no tests ran in 0.00s
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-16c1fb5aeb
- date: 2026-05-14
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: read failed while operating on /home/ke7in/.pi/agent/templates/spec-verification-template.md: ENOENT: no such file or directory, access '/home/ke7in/.pi/agent/templates/spec-verification-template.md'
- failed_approach: Tool invocation failed: read failed while operating on /home/ke7in/.pi/agent/templates/spec-verification-template.md: ENOENT: no such file or directory, access '/home/ke7in/.pi/agent/templates/spec-verification-template.md'
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:read, /home/ke7in/.pi/agent/templates/spec-verification-template.md

## FP-f2d31b05a7
- date: 2026-05-14
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: no checks reported on the 'spec/001-prd-runtime-foundation' branch
- failed_approach: Tool invocation failed: bash failed: no checks reported on the 'spec/001-prd-runtime-foundation' branch
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-0e42ba02cf
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: off 0 len 50 next True
- failed_approach: Tool invocation failed: bash failed: off 0 len 50 next True
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-e1445b0f47
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Traceback (most recent call last):
- failed_approach: Tool invocation failed: bash failed: Traceback (most recent call last):
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-87ab8f142a
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Command timed out after 300 seconds
- failed_approach: Tool invocation failed: bash failed: Command timed out after 300 seconds
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-e82908e101
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: Repeated edits indicate unstable understanding: Same prompt edited .pi/skills/soundcloud-outreach/engine.py 2 times — likely unstable first-pass understanding or fix-on-fix churn.
- failed_approach: Tried to settle the same file in one prompt through repeated edits: .pi/skills/soundcloud-outreach/engine.py
- failure_reason: Multiple edits to the same file in one prompt usually mean the first mental model was wrong or incomplete.
- successful_alternative: Pause after the first failed edit, re-inspect surrounding code, and make one coherent follow-up change instead of serial churn.
- classification: journal-iterative_fix
- source: agent_end:tool_calls, .pi/skills/soundcloud-outreach/engine.py

## FP-0ce58f9957
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: edit failed while operating on .pi/skills/soundcloud-outreach/engine.py: Validation failed for tool "edit":
- failed_approach: Tool invocation failed: edit failed while operating on .pi/skills/soundcloud-outreach/engine.py: Validation failed for tool "edit":
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:edit, .pi/skills/soundcloud-outreach/engine.py

## FP-4dc92b8fcf
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: Repeated edits indicate unstable understanding: Same prompt edited .pi/skills/soundcloud-outreach/SKILL.md 2 times — likely unstable first-pass understanding or fix-on-fix churn.
- failed_approach: Tried to settle the same file in one prompt through repeated edits: .pi/skills/soundcloud-outreach/SKILL.md
- failure_reason: Multiple edits to the same file in one prompt usually mean the first mental model was wrong or incomplete.
- successful_alternative: Pause after the first failed edit, re-inspect surrounding code, and make one coherent follow-up change instead of serial churn.
- classification: journal-iterative_fix
- source: agent_end:tool_calls, .pi/skills/soundcloud-outreach/SKILL.md

## FP-15ea00ee58
- date: 2026-05-15
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Command timed out after 600 seconds
- failed_approach: Tool invocation failed: bash failed: Command timed out after 600 seconds
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-49bb8b1fd1
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: (no output)
- failed_approach: Tool invocation failed: bash failed: (no output)
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-358e2f9bfe
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Expecting value: line 1 column 1 (char 0)
- failed_approach: Tool invocation failed: bash failed: Expecting value: line 1 column 1 (char 0)
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-46460e0b5a
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: edit failed while operating on /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh: 🔴 BLOCKED — Edit without read
- failed_approach: Tool invocation failed: edit failed while operating on /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh: 🔴 BLOCKED — Edit without read
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:edit, /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh

## FP-c27d67391c
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: Repeated edits indicate unstable understanding: Same prompt edited /home/ke7in/Projects/agent-browser/.pi/skills/soundcloud-outreach/engine.py 4 times — likely unstable first-pass understanding or fix-on-fix churn.
- failed_approach: Tried to settle the same file in one prompt through repeated edits: /home/ke7in/Projects/agent-browser/.pi/skills/soundcloud-outreach/engine.py
- failure_reason: Multiple edits to the same file in one prompt usually mean the first mental model was wrong or incomplete.
- successful_alternative: Pause after the first failed edit, re-inspect surrounding code, and make one coherent follow-up change instead of serial churn.
- classification: journal-iterative_fix
- source: agent_end:tool_calls, /home/ke7in/Projects/agent-browser/.pi/skills/soundcloud-outreach/engine.py

## FP-60827dd430
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: Repeated edits indicate unstable understanding: Same prompt edited /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh 2 times — likely unstable first-pass understanding or fix-on-fix churn.
- failed_approach: Tried to settle the same file in one prompt through repeated edits: /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh
- failure_reason: Multiple edits to the same file in one prompt usually mean the first mental model was wrong or incomplete.
- successful_alternative: Pause after the first failed edit, re-inspect surrounding code, and make one coherent follow-up change instead of serial churn.
- classification: journal-iterative_fix
- source: agent_end:tool_calls, /home/ke7in/Projects/agent-browser/scripts/sc-outreach-daily.sh

## FP-c32cd899b7
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: '\\wsl.localhost\Ubuntu\home\ke7in\Projects\agent-browser'
- failed_approach: Tool invocation failed: bash failed: '\\wsl.localhost\Ubuntu\home\ke7in\Projects\agent-browser'
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-a3eaeba03a
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: /bin/bash: line 4: popd: directory stack empty
- failed_approach: Tool invocation failed: bash failed: /bin/bash: line 4: popd: directory stack empty
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-f550907a63
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: 100.64.0.7 sumo-evibcaxp kevin linux -
- failed_approach: Tool invocation failed: bash failed: 100.64.0.7 sumo-evibcaxp kevin linux -
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-1276e4980c
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: ---
- failed_approach: Tool invocation failed: bash failed: ---
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-d0e25adfe7
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Access is denied.
- failed_approach: Tool invocation failed: bash failed: Access is denied.
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-f451025d79
- date: 2026-05-16
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: TCP 127.0.0.1:9222 0.0.0.0:0 LISTENING
- failed_approach: Tool invocation failed: bash failed: TCP 127.0.0.1:9222 0.0.0.0:0 LISTENING
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-053eee6c0d
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: /bin/bash: line 1: python: command not found
- failed_approach: Tool invocation failed: bash failed: /bin/bash: line 1: python: command not found
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-eb31cf952e
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: read failed while operating on scripts/start_windows_chrome.ps1: ENOENT: no such file or directory, access '/home/ke7in/Projects/agent-browser/scripts/start_windows_chrome.ps1'
- failed_approach: Tool invocation failed: read failed while operating on scripts/start_windows_chrome.ps1: ENOENT: no such file or directory, access '/home/ke7in/Projects/agent-browser/scripts/start_windows_chrome.ps1'
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:read, scripts/start_windows_chrome.ps1

## FP-15056e2c6b
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: At line:1 char:237
- failed_approach: Tool invocation failed: bash failed: At line:1 char:237
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-68aa84c9fc
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: $paths=@("$env:ProgramFiles\Google\Chrome\Application\chrome.exe","${env:ProgramFiles(x86)}\Google\Chrome\Application\c
- failed_approach: Tool invocation failed: bash failed: $paths=@("$env:ProgramFiles\Google\Chrome\Application\chrome.exe","${env:ProgramFiles(x86)}\Google\Chrome\Application\c
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-3a5836bb82
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Get-CimInstance : Invalid query
- failed_approach: Tool invocation failed: bash failed: Get-CimInstance : Invalid query
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-dc42047ddf
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: =C:\Program Files\Google\Chrome\Application\chrome.exe : The term '=C:\Program
- failed_approach: Tool invocation failed: bash failed: =C:\Program Files\Google\Chrome\Application\chrome.exe : The term '=C:\Program
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-a7c9898868
- date: 2026-05-19
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Invoke-WebRequest : Unable to connect to the remote server
- failed_approach: Tool invocation failed: bash failed: Invoke-WebRequest : Unable to connect to the remote server
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-0e387154ec
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: read failed while operating on .pi/skills/soundcloud-outreach/state/progress.json: ENOENT: no such file or directory, access '/home/ke7in/Projects/agent-browser/.pi/skills/soundcloud-outreach/state/progress.json'
- failed_approach: Tool invocation failed: read failed while operating on .pi/skills/soundcloud-outreach/state/progress.json: ENOENT: no such file or directory, access '/home/ke7in/Projects/agent-browser/.pi/skills/soundcloud-outreach/state/progress.json'
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:read, .pi/skills/soundcloud-outreach/state/progress.json

## FP-73219c0a3c
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: .gitignore
- failed_approach: Tool invocation failed: bash failed: .gitignore
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-54500c5b88
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: At line:1 char:417
- failed_approach: Tool invocation failed: bash failed: At line:1 char:417
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-8ff9c60414
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: M .codex/memory/failure_patterns.md
- failed_approach: Tool invocation failed: bash failed: M .codex/memory/failure_patterns.md
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-60de2472a8
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: pi recovery shim: recoverable behavior is not implemented yet for git
- failed_approach: Tool invocation failed: bash failed: pi recovery shim: recoverable behavior is not implemented yet for git
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-76fd21d8fc
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Denied by permission-gates: absolute destructive binary bypasses recovery shims
- failed_approach: Tool invocation failed: bash failed: Denied by permission-gates: absolute destructive binary bypasses recovery shims
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-3759dda9da
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: Denied by permission-gates: protected path blocked: .git/refs/heads/fix/soundcloud-cdp-autostart
- failed_approach: Tool invocation failed: bash failed: Denied by permission-gates: protected path blocked: .git/refs/heads/fix/soundcloud-cdp-autostart
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-8ae3902649
- date: 2026-05-20
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: From https://github.com/ke7in-zz/agent-browser
- failed_approach: Tool invocation failed: bash failed: From https://github.com/ke7in-zz/agent-browser
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash

## FP-b2166155b0
- date: 2026-05-21
- status: active
- project: agent-browser
- task: ad-hoc-session
- symptom: bash failed: .pi/skills/soundcloud-outreach/state/queue.json
- failed_approach: Tool invocation failed: bash failed: .pi/skills/soundcloud-outreach/state/queue.json
- failure_reason: The attempted tool call or file-targeting approach failed and should be reconsidered before repeating it.
- successful_alternative: Re-read the affected files, verify paths and call sites, then retry with a narrower, evidence-backed change.
- classification: journal-tool_error
- source: tool:bash
