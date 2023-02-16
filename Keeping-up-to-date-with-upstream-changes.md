# WORK IN PROGRESS, DO NOT USE YET!!!

Whenever some software got added to the CernVM-FS repository and the accompanying pull request got merged into `NorESSI/nessi.no-2022.11-dev` local clones and other unmerged pull requests need to be updated.

# Fetching upstream commits before creating a new pull request
This applies if you have already set up your local git repository on your machine. The status/content of your local git repository is not automatically updated when the status/content of the remotes on GitHub change. **You have to update this manually.**

Let's assume you have two branches in your local git repository (below is the result of running `git branch`):
```
  main
* nessi.no-2022.11-foss-2022a-GCC-11.3.0
```

Before updating the repository on your machine, the status of these branches may be (run `git branch -vv`):
```
  main                                   d7446ab [trz42/main] Merge pull request #215 from trz42/enhancement/single_src_for_defaults
* nessi.no-2022.11-foss-2022a-GCC-11.3.0 cf8237d [NorESSI/nessi.no-2022.11-dev: ahead 1] 2nd attempt to add GCC/11.3.0 to NESSI/2022.11
```
_Note, there is no indication of an upstream change. It has to become your habit to check this. That is, you have to run the following command frequently._

In [Making a pull request to NorESSI software layer, 1. Set up directory (local `git` repository)](https://github.com/NorESSI/software-layer/wiki/Making-a-pull-request-to-NorESSI-software-layer#1-set-up-directory-local-git-repository), the last command is
``` bash
git fetch NorESSI
```
Running that, you should see something like
```
remote: Enumerating objects: 40, done.
remote: Counting objects: 100% (35/35), done.
remote: Compressing objects: 100% (18/18), done.
remote: Total 40 (delta 19), reused 30 (delta 15), pack-reused 5
Unpacking objects: 100% (40/40), done.
From github-trz:NorESSI/software-layer
   8e2f09c..94e39c6  nessi.no-2022.11-dev -> NorESSI/nessi.no-2022.11-dev
```
Running `git branch -vv`, you see that two of your local branches are behind the upstream repository/branch (they lack commits made to the upstream repository).
```
  main                                   d7446ab [trz42/main] Merge pull request #215 from trz42/enhancement/single_src_for_defaults
  nessi.no-2022.11-dev                   8e2f09c [NorESSI/nessi.no-2022.11-dev: behind 15] Revert "adding GCC/11.3.0 to NESSI/2022.11"
* nessi.no-2022.11-foss-2022a-GCC-11.3.0 cf8237d [NorESSI/nessi.no-2022.11-dev: ahead 1, behind 15] 2nd attempt to add GCC/11.3.0 to NESSI/2022.11
```

# Updating an existing pull request
Assume you have created a pull request for your local branch `nessi.no-2022.11-foss-2022a-GCC-11.3.0` and there have been changes to the upstream base branch from which you started your local branch say it was `NorESSI/nessi.no-2022.11-dev` (see first command in [step 2 for making pull request](https://github.com/NorESSI/software-layer/wiki/Making-a-pull-request-to-NorESSI-software-layer#2-create-a-new-branch-in-working-directory-local-git-repository)). You have already fetched the upstream changes as described above. All you need to do now is to merge the upstream changes into your local branch and push the changes to GitHub.

Ensure the local git repository is in the correct branch
``` bash
git checkout nessi.no-2022.11-foss-2022a-GCC-11.3.0
```

Merge upstream changes
``` bash
git pull NorESSI nessi.no-2022.11-dev
```

In the best/easiest case this just runs through, but often can also report about conflicts you need to address/fix. The output of the above command could look like
```
From github-trz:NorESSI/software-layer
 * branch            nessi.no-2022.11-dev -> FETCH_HEAD
Auto-merging EESSI-pilot-install-software.sh
CONFLICT (content): Merge conflict in EESSI-pilot-install-software.sh
Automatic merge failed; fix conflicts and then commit the result.
```

The file with conflict contains sections such as
```
<<<<<<< HEAD$
# install GCC for foss/2022a$
export GCC_EC="GCC-11.3.0.eb"$
echo ">> Starting slow with ${GCC_EC} using '--from-pr 14453' ..."$
ok_msg="${GCC_EC} installed, yippy! Off to a good start..."$
fail_msg="Installation of ${GCC_EC} failed!"$
# pull in easyconfig from https://github.com/easybuilders/easybuild-easyconfigs/pull/14453,$
# which includes patch to fix build of GCC 11.3.0 when recent kernel headers are in place$
$EB --robot --from-pr 14453 ${GCC_EC}$
check_exit_code $? "${ok_msg}" "${fail_msg}"$
=======$
# add latest EasyBuild to stack$
echo ">> Adding latest EasyBuild to stack..."$
ok_msg="Latest EasyBuild got installed ... great!"$
fail_msg="Installation of latest EasyBuild failed! Disappointed."$
if [[ ${EESSI_CVMFS_REPO} == /cvmfs/pilot.eessi-hpc.org ]]; then$
    $EB --from-pr 14545 --include-easyblocks-from-pr 2805 --robot --install-latest-eb-release$
else$
    $EB --robot --install-latest-eb-release$
fi$
exit_code=$?$
check_exit_code ${exit_code} "${ok_msg}" "${fail_msg}"$
$
>>>>>>> 94e39c6383b1ac7924d29c4185b7a5cd0a23bb7c$
```

So while the local branch adds `GCC/11.3.0` the remote adds the latest EasyBuild. In this case, it should probably be fixed by keeping both and doing the installation of the latest EasyBuild first. The order might not be important for the current pull request (or current NESSI/2022.11 stack), because EasyBuild is already ingested. However, if the script would be reused for building a new stack from scratch it could be important. Thus, a resolved conflict could be
```
# add latest EasyBuild to stack$
echo ">> Adding latest EasyBuild to stack..."$
ok_msg="Latest EasyBuild got installed ... great!"$
fail_msg="Installation of latest EasyBuild failed! Disappointed."$
if [[ ${EESSI_CVMFS_REPO} == /cvmfs/pilot.eessi-hpc.org ]]; then$
    $EB --from-pr 14545 --include-easyblocks-from-pr 2805 --robot --install-latest-eb-release$
else$
    $EB --robot --install-latest-eb-release$
fi$
exit_code=$?$
check_exit_code ${exit_code} "${ok_msg}" "${fail_msg}"$

# install GCC for foss/2022a$
export GCC_EC="GCC-11.3.0.eb"$
echo ">> Starting slow with ${GCC_EC} using '--from-pr 14453' ..."$
ok_msg="${GCC_EC} installed, yippy! Off to a good start..."$
fail_msg="Installation of ${GCC_EC} failed!"$
# pull in easyconfig from https://github.com/easybuilders/easybuild-easyconfigs/pull/14453,$
# which includes patch to fix build of GCC 11.3.0 when recent kernel headers are in place$
$EB --robot --from-pr 14453 ${GCC_EC}$
check_exit_code $? "${ok_msg}" "${fail_msg}"$
```

**Note**, there may be other reasons for checking the changes of key files after you ran `git pull ...` and edit them to apply modifications. To verify what is changed run
```
git diff HEAD~1
```

If you are satisfied with all changes, you need to commit them (locally) and then push the changes to GitHub. First check which files have been changed.
``` bash
git status
```

Output could be as follows
```
On branch nessi.no-2022.11-foss-2022a-GCC-11.3.0
Your branch and 'NorESSI/nessi.no-2022.11-dev' have diverged,
and have 1 and 15 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
	modified:   bot/build.sh
	modified:   eessi-2022.11.yml
	modified:   eessi_container.sh

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   EESSI-pilot-install-software.sh
```

So you need two steps to complete the merge.
``` bash
git add EESSI-pilot-install-software.sh
```
_and_
``` bash
git commit
```
which opens an editor with a prepared commit subject. You can add a note about how you resolved the conflicts and other changes you made if you want.

Next you can run `git status` or `git branch -vv` to check the status of your branch. You should see some indication that your local branch is ahead of the remote.

The last step for updating the pull request on GitHub is to push the changes. Simply run
``` bash
git push
```
