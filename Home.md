# StudyTrack development workflow

StudyTrack 学习任务管理器 is a local Python CLI with JSON persistence and bilingual documentation.

## Development sequence

1. Define a requirement in an issue.
2. Create a focused branch.
3. Add tests and implement the behavior.
4. Inspect the diff and run tests locally.
5. Open a pull request and wait for the automated checks.
6. Merge, then synchronize local main.

## Repository states

| State | Meaning | Inspection |
| --- | --- | --- |
| Working tree | Files currently being edited | git diff |
| Index | Content selected for the next commit | git diff --cached |
| History | Recorded snapshots | git log --oneline |

```bash
python -m pytest -q
git diff
git add studytrack tests
git diff --cached
git commit -m "Explain the focused change"
```

## Verification checklist

- [ ] Local tests pass
- [ ] Windows and Linux checks pass
- [ ] README examples match the CLI
- [ ] The release version matches citation metadata
- [ ] The DOI resolves to the intended archived version

See the [source repository](https://github.com/YASSER-29/studytrack) and its design notes for the task-ID regression.
