
1. 查看分支
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/instant
  remotes/origin/master
  remotes/origin/omnibranch
  remotes/origin/release2.0.0
  remotes/origin/update
2.切换分支
$ git checkout -b dev origin/dev

git checkout ipfsunion_dev

git submodule update --init --recursive

There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>
	git pull origin ipfsunion_dev

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=<remote>/<branch> master

查看本地添加了哪些远程地址：
git remote -v
origin	http://127.0.0.1/filecoin-project/lotus.git (fetch)
origin	http://127.0.0.1/filecoin-project/lotus.git (push)

删除本地指定的远程地址
git remote remove origin

添加远程地址
git remote add origin
git remote add origin http://127.0.0.1/filecoin-project/ipfsunion-lotus.git

git clone https://github.com/filecoin-project/lotus.git
git remote remove ipfs
git remote add ipfs http://127.0.0.1/filecoin-project/ipfs-lotus.git
git push -u ipfsunion testnet/3

git remote -v
origin	http://127.0.0.1/filecoin-project/ipfs-lotus.git (fetch)
origin	http://127.0.0.1/filecoin-project/ipfs-lotus.git (push)

查看本地分支
git branch
查看远程分支
git branch -r
查看所有分支
git branch -a

git忽略本地，更新远程修改到本地
git fetch --all
git reset --hard origin/master

忽略本地文件修改
git checkout -- seccgo.go

已经使用了  git add 缓存了代码
git reset HEAD readme.md

已经用 git commit  提交了代码
git reset --hard HEAD^ 来回退到上一次commit的状态

回退到任意版本：git reset --hard  commitid
git reset --hard sjahamsdadasd
git push origin HEAD --force

git push -f
git push -f origin master-1