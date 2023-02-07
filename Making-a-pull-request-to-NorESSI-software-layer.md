This page describes how to add software to the NESSI/2022.11 software stack. Overall the steps are as follows

1. Set up directory (local git repository) connected to GitHub repositories
2. Create a new branch in that directory (local git repository) to add a software package
3. Commit the changes and push it to your fork of the software-layer repository
4. Create a pull request (PR) to branch `nessi.no-2022.11-dev` of the `NorESSI/software-layer` repository

# Set up directory (local `git` repository)

We assume that you have forked EESSI/software-layer and followed the steps to [set up SSH-based access to GitHub](foo). In the example, we name our working directory `foss-2022a`. Any name will do. In the commands, replace `YOUR_GH_ACCOUNT` with you actual GitHub account.

Run
```bash
git clone git@gh-nessi:YOUR_GH_ACCOUNT/software-layer foss-2022a
```
which prints something like
```
Cloning into 'foss-2022a'...
remote: Enumerating objects: 1731, done.
remote: Counting objects: 100% (482/482), done.
remote: Compressing objects: 100% (220/220), done.
remote: Total 1731 (delta 271), reused 430 (delta 224), pack-reused 1249
Receiving objects: 100% (1731/1731), 449.44 KiB | 1.16 MiB/s, done.
Resolving deltas: 100% (951/951), done.
```
Change directory and show remotes
```bash
cd foss-2022a
git remote -v
```
The second command will print something like
```
origin	git@gh-nessi:YOUR_GH_ACCOUNT/software-layer (fetch)
origin	git@gh-nessi:YOUR_GH_ACCOUNT/software-layer (push)
```

Change the name of the remote to make more clear that it is your fork
```bash
git remote rename origin YOUR_GH_ACCOUNT
```

Add a remote for the target repository `NorESSI/software-layer`
```bash
git remote add NorESSI git@gh-nessi:NorESSI/software-layer
```

Show all remotes
```bash
git remote -v
```
This should print something like
```
NorESSI	git@gh-nessi:NorESSI/software-layer (fetch)
NorESSI	git@gh-nessi:NorESSI/software-layer (push)
YOUR_GH_ACCOUNT	git@gh-nessi:YOUR_GH_ACCOUNT/software-layer (fetch)
YOUR_GH_ACCOUNT	git@gh-nessi:YOUR_GH_ACCOUNT/software-layer (push)
```

Now fetch contents of the NorESSI remote
```bash
git fetch NorESSI
```
This should print something like
```
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 2), reused 3 (delta 2), pack-reused 0
Unpacking objects: 100% (3/3), done.
From gh-nessi:NorESSI/software-layer
 * [new branch]      main                 -> NorESSI/main
 * [new branch]      nessi.no-2022.11-dev -> NorESSI/nessi.no-2022.11-dev
```

Create a new branch for the changes you want to make
```bash
git branch nessi.no-2022.11-foss-2022a-GCC-11.2.0 NorESSI/nessi.no-2022.11-dev
```
This should print something like
```
Branch 'nessi.no-2022.11-foss-2022a-GCC-11.2.0' set up to track remote branch 'nessi.no-2022.11-dev' from ’NorESSI'.
```
_Note 1, while you can freely chose a name for the first argument (e.g., nessi.no-2022.11-foss-2022a-GCC-11.2.0), it might be good if it denotes the target repository (nessi.no-2022.11), the tool chain (foss-2022a) and the software to be added (GCC-11.2.0) ... exact naming should follow some agreed conventions to understand easily what the intention of the pull request will be._

_Note 2, the second argument is fixed (as of now)._