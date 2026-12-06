# CI-workflow

A minimal Python project used to practise continuous integration with **GitHub Actions** and **pytest**.

On every push and pull request to `main`, the workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

1. checks out the code
2. sets up Python 3.12
3. installs pytest
4. runs the test suite

## Run locally

```bash
pip install pytest
pytest
```
