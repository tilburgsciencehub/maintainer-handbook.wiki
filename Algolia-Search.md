# Search on Tilburg Science Hub

The search functionality on our platform is run by [Algolia](https://www.algolia.com), a hosted search engine capable of delivering real-time result from the first keystroke.

The search is implemented on our site via Algolia's API.

To make the search work, you need to **send some data to Algolia**. Algolia won't search in the entire website, but only in the data that you submit.

You need to send data as **JSON records**, uploading via the Algolia dashboard or the official API.

In order to automate the process, we created a Python script that does that. There are two versions of this script, both hosted on our GitHub repository in the `content` folder.

- `manual-algolia-updater.py` generates an array of JSON records **AND** sends it to the relevant Algolia index via the official Algolia API. This script needs to be run manually, whenever you want to force-update the index.
- `create-search-index.py` is a simplified version of the above, which only generates the array of JSON objects and saves it to a file. This script is used in a [GitHub action](https://github.com/tilburgsciencehub/website/actions) that automatically updates the Algolia index whenever a push is made to the repository.

## How the GitHub Action works

You can find the recipe of this GitHub action in `.github` > `workflow` > `algolia-updater.yml`.

```yml
name: Algolia-Updater

# Controls when the workflow will run
on:
  # Triggers the workflow on push events but only for the master branch
  push:
    branches: [ master ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "update_search_index"
  update_search_index:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - uses: actions/checkout@v2
      # Set up python
      - name: setup python
        uses: actions/setup-python@v2
        with:
          python-version: 3.8 # install the version needed
      # Install pandas
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pandas
      # Change directory and generate the json index
      - name: execute py script # run the python script to build the index
        run: |
          cd content
          python create-search-index.py
      # Push to Algolia
      - uses: tilburgsciencehub/algolia-uploader@master
        with:
          app_id: 02IYLG4AP9
          # Secret token in the organization's 'Setting > Secrets'
          admin_key: ${{ secrets.ALGOLIA_ADMIN_KEY }}
          # The index name, use 'tilburgsciencehub' to debug
          index_name: Tilburg_Science_Hub
          # relative path to the json index
          index_file_path: ./content/search-index.json
```

As you can see, the workflow is activated on new pushes to the `master` branch. Workflows are usually split in jobs. This particular workflow is made by a single job called `update_search_index`, which runs a series of sequential steps:
1. It starts a new Ubuntu machine.
2. Using the repo `actions/checkout@v2`, it clones the website repository.
3. Using `actions/setup-python@v2`, it sets up Python 3.8.
4. It installs `pandas` as a dependency.
5. It executes the above-mentioned `create-search-index.py` script.
6. Using `tilburgsciencehub/algolia-uploader@master`, it updates the remote Algolia index. Notice that the `ALGOLIA_ADMIN_KEY` for the Admin API is store as a [GitHub secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets) in the organization.

## What fields are searchable

The following searchable attributes are passed to Algolia for each building block, tutorial and example page:

![](algolia.png)

*Notice that the ordering matters. E.g., the title weights more than the description.*
