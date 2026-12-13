WHY IMAGES BREAK: the README only shows pictures if the "assets" folder is uploaded to the SAME repository
(AnamikaCode/AnamikaCode) next to README.md. Pasting only the README text = broken images.

OPTION A - on the GitHub website (no tools needed)
1. Unzip this file on your computer.
2. Open github.com/AnamikaCode/AnamikaCode  ->  Add file  ->  Upload files.
3. Drag in README.md and the whole "assets" folder (drag the folder itself, not its contents). Commit.
4. Create the two automations: Add file -> Create new file, type  .github/workflows/stats.yml  as the name,
   paste the contents of the same file from the zip, commit. Repeat for  .github/workflows/snake.yml
   and  .github/scripts/stats.py.
5. Settings -> Actions -> General -> Workflow permissions -> "Read and write permissions" -> Save.
6. Actions tab -> run "Update Stats Cards", then "Generate Snake".

OPTION B - one command (needs git)
   Run:  bash push_to_github.sh

CHECK: open github.com/AnamikaCode/AnamikaCode/tree/main/assets - you should see 21 .svg files.
If your default branch is not "main", replace "main" in the two workflow files.
