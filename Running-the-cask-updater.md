# Running the cask updater

1. First navigate to the [updater GitHub action](https://github.com/AdoptOpenJDK/homebrew-openjdk/actions/workflows/updater.yml)
1. Trigger the workflow using the dispatch task (leave parameters as default): 

![Screenshot 2021-03-09 at 10 50 00](https://user-images.githubusercontent.com/20224954/110459718-3c173a80-80c5-11eb-8868-b5853a1176c3.png)

The workflow will pull any updates from the API and create a new pull request. If the tests pass in the CI then the PR can be merged!