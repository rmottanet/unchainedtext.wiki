You can leverage GitHub Actions to convert PDFs directly in your GitHub repository. Follow these steps:

### Requirements

- Ensure you have set up the necessary environment variables in your repository to access GitHub Actions.

### Folder Structure

Make sure your repository has the following folder structure:

```plaintext
folder
  ├── data
  │   ├── pdf
  │   │   └── files_to_convert.pdf
  │   └── raw
  └── .github
      └── workflows
          └── convert.yml
```

### GitHub Actions Configuration

Create the `.github/workflows/convert.yml` file in your repository with the content of the provided actions file.

```yml
name: Convert PDFs

on:
  push:
    branches:
      - main

jobs:
  convert:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Run Docker container to convert PDFs
      run: docker run -e INPUT_FOLDER=/app/data/pdf -e OUTPUT_FOLDER=/app/data/raw -v $(pwd)/data/pdf:/app/data/pdf -v $(pwd)/data/raw:/app/data/raw rmottanet/unchainedtext

    - name: Commit and push changes
      run: |
        git config --global user.name "${{ secrets.ACTION_USER }}"
        git config --global user.email "${{ secrets.ACTION_EMAIL }}"
        git add .
        git commit -m "Converted PDFs"
        git push origin main  
      env:
        ACTION_TOKEN: ${{ secrets.ACTION_TOKEN }}
        ACTION_USER: ${{ secrets.ACTION_USER }}
        ACTION_EMAIL: ${{ secrets.ACTION_EMAIL }}
```

### GitHub Actions Permissions

Ensure that the GitHub personal access token you created has the "Workflow permissions" set to "Read and write permissions" in your repository settings. You can find this option in Settings > Actions > General.

### Execution

The PDF files located in `/data/pdf` will be converted, and the resulting text files will be saved in `/data/raw`.

---

These instructions provide detailed guidance on setting up and running PDF conversion using GitHub Actions. Please let me know if you need anything else or have further questions.