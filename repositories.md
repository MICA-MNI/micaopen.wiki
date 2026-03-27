# Repository Checklist Guideline

A well-structured repository improves reproducibility, usability, and maintainability. Each file serves a specific purpose, from documenting changes to ensuring environments can be recreated exactly.

---

## Example Repository Structure

```bash
├── CHANGELOG.md
├── CITATION.cff
├── Dockerfile
├── LICENSE
├── README.md
├── ./boutiques
│ └── my_function.json
├── ./docs
├── environment.yml
├── ./my_function
│ ├── init.py
│ ├── my_function.py
│ └── templates
│ ├── dataset_description.json
│ ├── participants.json
│ └── other files
└── pyproject.toml
```

## Repository Checklist 

---

## Repository Checklist

| File | Description | Requirement |
|------|-------------|-------------|
| `CHANGELOG.md` | Tracks all notable changes across versions of the project. Helps users and developers understand what has been added, fixed, or removed over time. | REQUIRED |
| `Dockerfile` | Defines a containerized environment with all dependencies and system requirements. Ensures reproducibility across machines and platforms. | REQUIRED |
| `LICENSE` | Specifies legal terms under which the software can be used, modified, and distributed. Protects both authors and users. | REQUIRED |
| `README.md` | Main entry point for users. Explains what the project does, how to install it, and how to use it. Often includes examples and documentation links. | REQUIRED |
| `environment.yml` | Defines the software environment (e.g., Conda), including dependencies and versions. Ensures consistent setup for users and CI pipelines. | REQUIRED |
| `my_function/__init__.py` | Marks the directory as a Python package and can expose key functions for easier imports. | REQUIRED (if Python package) |
| `my_function/my_function.py` | Core implementation of the main functionality or algorithm. This is where the primary logic lives. | REQUIRED |
| `CITATION.cff` | Provides standardized citation metadata so others can properly cite your software in academic work. Integrates with platforms like GitHub. | OPTIONAL |
| `docs` | Directory with the documentation if Read the Docs is used. | OPTIONAL |
| `boutiques/my_function.json` | Describes the tool using the Boutiques framework for standardized execution (e.g., in neuroinformatics pipelines). Enables interoperability and automation. | OPTIONAL |
| `my_function/templates/dataset_description.json` | Template metadata file describing datasets (commonly used in standards like BIDS). Helps ensure consistent data annotation. | OPTIONAL |
| `my_function/templates/participants.json` | Template for participant-level metadata. Supports standardized dataset structure and downstream analysis. | OPTIONAL |
| `my_function/templates/other files` | Additional templates or configuration files required for your workflow. | OPTIONAL |
| `pyproject.toml` | Defines build system requirements and project metadata for modern Python packaging. Used by tools like pip, poetry, or hatch. | OPTIONAL |

---

## Release & Deployment Steps

Follow these steps when preparing a new release of your repository:

### 1. Update version and changelog  
   - Increment the version number (e.g., in `pyproject.toml` or manually tracked version)  
   - Update `CHANGELOG.md` with all relevant changes  

### 2. Tag the repository version  
```bash
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin vX.Y.Z
```

### 3. Build and push Docker image
```bash
docker build -t <dockerhub-username>/<image-name>:vX.Y.Z .
docker push <dockerhub-username>/<image-name>:vX.Y.Z
```
### 4. Test the Boutiques descriptor
   - Validate JSON structure
   - Run with a test input using a Boutiques-compatible runner
   - Ensure inputs/outputs match expected behavior

### 5. Test Python package (if applicable)
```bash
pip install .
pytest
```

### 6. Build and publish to PyPI (if applicable)
```bash
python -m build
python -m twine upload dist/*
```

### 7. Verify installation
   - Test installation via pip install <package-name>
   - Run a minimal working example

### 8. Continuous Integration checks (recommended)
   - Ensure CI (e.g., GitHub Actions) passes all tests
   - Validate linting, formatting, and reproducibility

### 9. Create a release on GitHub (recommended)
   - Attach release notes (from CHANGELOG.md)
   - Link Docker image and PyPI package

### 10. Archive or register the release (recommended)
   - Optionally connect to Zenodo or similar services to mint a DOI
   - Ensure CITATION.cff is up to date