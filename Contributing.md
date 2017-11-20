# Contributing to the Repository

## Tips for Contributing

If you're contributing changes to the Scene files of our Unity project, it's very possible someone could modify the Scene as you are working on it, or you may need to merge branches into a branch that has made changes to it already. If this is the case, you'll get a merge conflict. Since we've adjusted our Unity Editor Project Settings' Asset Serialization attribute to force YAML file format for asset, scene, and prefab files (verify this on your side, if you submit binary versions, things will be greatly screwed up for everyone else) this means that Git can potentially merge your YAML files using it's default merge algorithm.

If this fails, which it might due to the format that Unity uses for these files, you'll need to turn to Unity's helper tool. Unity comes shipped with a YAML merge tool which will allow you to resolve merge conflicts with our Unity files in Git. To set this up you need to edit your git config to add a merge tool that will reference the binary of the tool inside your Editor. This will be located in a different place depending on your platform, and the method of accessing it will depend on your environment as well (such as if you're running Git in Cygwin for example). 

Here is an example of what you'll need to add to your `.git/config` for this repository if you'll be wanting to use this mergetool under a **Cygwin Environment on Windows**. Obviously replace the sections with the appropriate information for your environment:
```
[merge]
        tool = unityyamlmerge

[mergetool "unityyamlmerge"]
        trustExitCode = false
        keepTemporaries = true
        keepBackup = false
        cmd = /cygdrive/c/Program Files/Unity/Editor/Data/Tools/UnityYAMLMerge.exe merge -p $(cygpath -wa "$BASE" ) $(cygpath -wa "$REMOTE" ) $(cygpath -wa "$LOCAL" ) $(cygpath -wa "$MERGED")
```
This will use the cygpath Cygwin command to format the paths for YAMLMerge appropriately. If you're not using Cygwin, or are developing on a different system, you can just use the $BASE, $REMOTE, etc. variables without cygpath.

You could then use the `git mergetool` command to have YAMLMerge resolve it when a git merge conflict occurs. It may handle it for you.

**See this [article on Gamasutra](https://www.gamasutra.com/blogs/TimPettersen/20161206/286981/The_complete_guide_to_Unity__Git.php) for more information about the process of setting up your Unity with Git.**

_Please make sure you are running the most up-to-date version of Unity available._