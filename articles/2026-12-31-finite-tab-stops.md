# A finite tab-stop list is not a repeating width

*31 December 2026 · AliceLabs LLC · Engineering notes*

A text filter can look correct in a terminal and still change the bytes that subsequent tools consume. That is the failure mode we found in Blood Bank's `bunexpand`: a finite list of explicit tab stops was treated too much like a repeating width. The change in [Blood Bank PR #13](https://github.com/arxhr007/blood-bank/pull/13) was merged today.

## The compatibility contract

[GNU Coreutils unexpand documentation](https://www.gnu.org/software/coreutils/manual/html_node/unexpand-invocation.html) distinguishes a single repeating width from an explicit list of column positions. A list such as `2,4` is finite. It is not equivalent to `4` repeated indefinitely. Once the list is exhausted, conversion must not silently reinterpret the remaining whitespace; line endings reset column state.

A visual comparison is insufficient. A tab can render like spaces at one cursor position and differently at another, and downstream parsers may use the literal byte. Compare the output bytes instead.

## Small, reproducible oracle

The following Python example uses GNU `unexpand` as the comparison program. No installation of Blood is needed to reproduce the expected side of the comparison.

```python
import subprocess

fixtures = [
    b"\t\t\tX\t\n",
    b"\t\t\tX\t\n\t\t\tY\t\n",
    b"        X\t\n",
]
for stops in ("2,4", "4"):
    for data in fixtures:
        output = subprocess.check_output(["unexpand", "-t", stops], input=data)
        print(stops, data.hex(" "), "->", output.hex(" "))
```

Executed on 31 December with GNU Coreutils 9.7. Three particularly useful pairs are:

| Stops | Input (hexadecimal) | Output (hexadecimal) |
|---|---|---|
| 2,4 | 09 09 09 58 09 0a | 09 09 09 58 09 0a |
| 2,4 | 20 20 20 20 20 20 20 20 58 09 0a | 09 09 20 20 20 20 58 09 0a |
| 4 | 20 20 20 20 20 20 20 20 58 09 0a | 09 09 58 09 0a |

The last two rows demonstrate why the finite-vs-repeating distinction is observable even when the display looks aligned. The two-line fixture above also reproduced the unchanged byte sequence on both lines.

## Implementation and evidence

The patch stops conversion when the final explicit stop is passed and preserves the remainder. It resets state at newlines and retains the original repeating-width path. Four regression tests were added alongside GNU comparison fixtures.

The [merged pull request](https://github.com/arxhr007/blood-bank/pull/13) records the isolated test environment: pinned Blood 0.0.25, the repository's original dependencies, 16/16 Blood VM tests, and 300 seeded differential input cases against GNU across three finite lists and one repeating width. The original implementation failed the regression. `blood check tools/bunexpand/main.blood`, Python syntax, and `git diff --check` passed.

These results establish compatibility for the tested cases. They do not establish complete GNU compatibility or native coverage: Clang was unavailable locally and unrelated workspace dependencies precluded the full integration suite. The contribution included those limitations, as well as disclosure of AI coding assistance.

## Design lesson

1. Define semantics at boundaries: finite stop lists, repeating widths, and newline resets are separate cases.
2. Use an established implementation as a differential oracle, rather than comparing cosmetic terminal output.
3. Keep a small failing fixture and a larger seeded corpus. The former explains the defect; the latter probes nearby behavior.
4. Report what actually ran. A VM test and a native integration test are different evidence.

A small compatibility correction can be valuable precisely because it preserves an existing contract instead of adding another feature.
