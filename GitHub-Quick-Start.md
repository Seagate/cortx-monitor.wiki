1. GitHub repo link
- https://github.com/Seagate/cortx-sspl

2. GitHub authentication method
	************************Two methods for the authentication**********************************
	1. HTTPS connection
	- Generate access token in the GitHub UI.
		i.  https://github.com/settings/tokens
		ii. Enable SSO

	2. SSH key
	- Generate ssh key and add public key in the GitHub UI.
	  i.  ssh-keygen -t rsa
	  ii. https://github.com/settings/keys
	  iii. Enable SSO
	********************************************************************************************

3. Create a personal cortx-sspl repo
- Use GitHub UI to fork cortx-sspl repo

4. Clone GitHub Repo
- git clone git@github.com:VijayThakkar132/cortx-sspl.git

5. Create a feature branch in the local repo
- git checkout -b "feature branch"

6. Do the code changes

7. Stage your local changes
- git add .

8. Commit your staged changes
- git commit -m "commit message" 

9. Sync current branch of the forked repo(VijayThakkar132/cortx-sspl) with a master of Seagate/cortx-sspl
 
	**********************************************Setup upstream repo (one time activity)*****************************************
	-> git remote -v (See the current configured remote repository for your fork.)
		origin  git@github.com:VijayThakkar132/cortx-sspl.git (fetch)
		origin  git@github.com:VijayThakkar132/cortx-sspl.git (push)

	->git add upstream git@github.com:Seagate/cortx-sspl.git
	
	->git remote -v 
		origin  git@github.com:VijayThakkar132/cortx-sspl.git (fetch)
		origin  git@github.com:VijayThakkar132/cortx-sspl.git (push)
		upstream        git@github.com:Seagate/cortx-sspl.git (fetch)
		upstream        git@github.com:Seagate/cortx-sspl.git (push)
    *******************************************************************************************************************************

- git fetch upstream (Fetch the branches and their respective commits from the upstream repository)
- git checkout "feature branch" (In case you are not in your feature branch)
- git rebase upstream/master or git merge upstream/master (rebase is preferred)

10. Push feature branch to the origin(forked repo) 
- git push origin "feature branch"

11. Create a pull request from the feature branch of the forked repo(origin repo) against the master branch of Seagate/sspl(upstream repo) using GitHub UI.

12. Submit changes once it's approved (Two admins approval required, it's configurable we can change it based upon our need)

13. Jenkins job will get triggered automatically after every check-in in the master of Seagate/sspl.
http://eos-jenkins.colo.seagate.com/job/Release_Engineering/job/github-work/job/SSPL/




Git WorkFlow doc link shared by open source team: https://seagatetechnology.sharepoint.com/:w:/s/CORTX/Efh7z0NF4r9JpVUZD96O8rwBXz9okc6J5OXS7Q8FZjB3mg?e=4%3AQotq5y&at=9&CID=5156f995-a028-6a29-1d9b-c91728b07d8b












*****************************Forcefully reset with upstream************************************
$ git pull --rebase upstream master
$ git reset --hard upstream/master
$ git push origin master --force
**********************************************************************************************

