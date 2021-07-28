```java
# 把  https://github.com/midsphere/frontend.git 仓库作为子仓库添加到目标仓库中
git subtree add --prefix=sub/test https://github.com/midsphere/frontend.git master --squash

(--squash参数表示不拉取历史信息，而只生成一条 commit 信息）
```
然后执行 git push, 将合并后的内容提交到主仓库中

## 子仓库更新了，原仓库该如何更新？
假如 backend 更新了，那么原仓库要执行更新的话，需要执行 `git subtree pull` 命令

例如
```shell
git subtree pull --prefix=sub/test https://github.com/midsphere/frontend.git master --squash
```

## 如果在主仓库在对子仓库做了修改，该如何提交？
需要执行 `git subtree push` 进行提交

例如
```shell
git subtree push --prefix=sub/test https://github.com/midsphere/frontend.git master --squash
```
