# Unity Smart Merge Tool
When merging two branches because of Unity saving things in a specific way, we have to use the Smart Merge tool to deal with merge conflicts.

## How to do it

### Setting up the merge tool

You will need to do this every time you clone the repo as it doesn't save into GitHub unfortunately. Inside of the main directory of the repo. In our case `SAPS/`. You need to open the .git folder. If that folder is hidden you need to select `View` in File Explorer, and enable `Hidden items`. Once done you need to find the `.config` or `config` file and at the bottom of it you need to insert these lines underneath everything else already there.
```
[merge]
	tool = unityyamlmerge

[mergetool "unityyamlmerge"]
	trustExitCode = false
	cmd = '<path to UnityYAMLMerge>' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"
```
Where it says `<path to UnityYAMLMerge>` you need to find the `UnityYAMLMerge.exe` file where the Unity version you are using is installed and then go into `'[V# ersionGoesHere]/Editor/Data/Tools/UnityYAMLMerge.exe'`, the full link should look something like this e.g `'C:/Program Files/Unity/Hub/Editor/2023.2.8f1/Editor/Data/Tools'`. (Make sure they are forward ticks or else it will treat them as special characters.)

Once this is done you only need to do it once when you clone the repo to your computer.

### Merging into branch

Instead of clicking merge in GitHub like you would with a lot of things. In the command line, use git checkout to switch to the branch you want to merge into. This will probably be the staging branch. Next, use the command `git merge` and specify the name of the other branch to bring into this branch. For example if I wanted to merge the branch called `new-feature-branch` into `staging`. I would use the commands `git fetch`, then `get checkout staging`, then finally `git merge new-feature-branch`.

### Fixing merge conflicts

Once you have done this it will most likely create merge conflicts but you don't want to try and fix these manually. If there are none you can skip this step. Make sure you have the merge tool setup. If you have already done it you don't need to do it again. Now you can run the command `git mergetool` and it should fix all the issues it can automatically. If not bring it up we will figure out how to fix this when it happens. Quote from the unity-merge-tool github
"If there is a conflict that needs human input, the fallback tool (i.e: Preforce) will run and show the conflicts that need resolving (don't forget to save your changes and then close). If you don't have a fallback tool, you'll just get a message stating this, but you'll still be able to resolve the conflitcs in your editor." You will need then to run the command `git add --all` or `git add .` or `git add name-of-files` if you want to be specific. This is in order to save the changes made by the merge tool, and then `git merge --continue` to complete the merge.

## Conclusion
This should be all you need to use the merge tool. If there are issues talk to the rest of the group. Or if you need extra help here is the link to the official GitHub pages instructions https://github.com/anacat/unity-mergetool.