# fms_yaml_tools
Python scripts to convert diag tables, data tables, and field tables to YAML format, and
to validate and work with YAML-format tables.

## How to install with pip

1. Create virtual python environment

```
python3 -m venv /path/to/your/install
```

2. Activate the environment

```
# If you use bash:
source /path/to/your/install/bin/activate
# If you use csh:
source /path/to/your/install/bin/activate.csh
```

3. Upgrade pip and setuptools

```
pip install --upgrade pip setuptools
```

4. Install fms-yaml-tools and dependencies

```
pip install .
```

## Making a release

Releases are automated so that the package version (`__version__` in
`fms_yaml_tools/__init__.py`) always matches the repository tag.

1. In the GitHub **Actions** tab, select **Prepare release**, click **Run workflow**,
   and enter the version (e.g. `2026.03`).
2. The workflow opens a `Release <version>` pull request that updates `__version__`.
   Review, approve and merge it.
3. Merging triggers **Tag and release**, which tags the merge commit and creates a
   draft GitHub release with generated notes. Review the draft and publish it.
