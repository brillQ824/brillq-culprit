# Test coverage of brillQ Culprit

**100.0% of all lines and branches are run by the tests**: 2,264 of 2,264 lines and 794 of 794 branches.

- Commit: [`682b713`](https://github.com/brillQ-today/brillq-culprit/commit/682b713c988ae2c016982b80f4f16292b804d414)
- Test run: [number 53306923671](https://github.com/brillQ-today/brillq-culprit/actions/runs/53306923671)
- 8 runs counted together: Linux with Python 3.10 to 3.15 · Windows with Python 3.13 · macOS with Python 3.13

| File | Covered | Lines | Branches | Not reached |
|---|--:|--:|--:|---|
| [`brillq_culprit/__init__.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/__init__.py) | 100.0% | 7 of 7 | 0 of 0 |  |
| [`brillq_culprit/__main__.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/__main__.py) | 100.0% | 4 of 4 | 2 of 2 |  |
| [`brillq_culprit/_console.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/_console.py) | 100.0% | 243 of 243 | 68 of 68 |  |
| [`brillq_culprit/_stage.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/_stage.py) | 100.0% | 254 of 254 | 68 of 68 |  |
| [`brillq_culprit/attribute.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/attribute.py) | 100.0% | 80 of 80 | 24 of 24 |  |
| [`brillq_culprit/cli.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/cli.py) | 100.0% | 129 of 129 | 46 of 46 |  |
| [`brillq_culprit/decisions.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/decisions.py) | 100.0% | 254 of 254 | 136 of 136 |  |
| [`brillq_culprit/demo.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/demo.py) | 100.0% | 36 of 36 | 4 of 4 |  |
| [`brillq_culprit/judge.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/judge.py) | 100.0% | 128 of 128 | 42 of 42 |  |
| [`brillq_culprit/ranking.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/ranking.py) | 100.0% | 84 of 84 | 12 of 12 |  |
| [`brillq_culprit/signals.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/signals.py) | 100.0% | 243 of 243 | 102 of 102 |  |
| [`brillq_culprit/tools.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/tools.py) | 100.0% | 153 of 153 | 46 of 46 |  |
| [`brillq_culprit/trace.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/trace.py) | 100.0% | 454 of 454 | 182 of 182 |  |
| [`brillq_culprit/visual.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/visual.py) | 100.0% | 117 of 117 | 42 of 42 |  |
| [`brillq_culprit/whowhen.py`](https://github.com/brillQ-today/brillq-culprit/blob/682b713c988ae2c016982b80f4f16292b804d414/src/brillq_culprit/whowhen.py) | 100.0% | 78 of 78 | 20 of 20 |  |

A branch is each way that a condition or a loop can go. The page is written by the [test workflow](https://github.com/brillQ-today/brillq-culprit/actions/workflows/ci.yml) after every push to `main`. The same measurement on your machine:

```bash
git clone https://github.com/brillQ-today/brillq-culprit && cd brillq-culprit
python -m pip install -e . --group test
python -m coverage run -m pytest
python -m coverage combine
python -m coverage report
```
