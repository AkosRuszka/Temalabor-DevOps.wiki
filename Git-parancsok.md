### Git parancsok saját leírása. Nem teljes körű parancslista!
A git parancsok működésének megértéséhez a [Git](https://git-scm.com/docs) dokumentációját illetve a [Github](https://try.github.io/) erre létrehozott oldalát használtam.
***
`git checkout <branchNév>` - aktuális branch váltás.
***
`git checkout -b <ujBranchNév> <Honnan>` - ha még nem létezik az "ujBrancNév" nevű branch, akkor létrehozza azt a <honnan> jelzéstől "kezdődően". Ez lehet branchnév is, de commit ID is.
***
`git merge <mitBranch>` - ha az aktuális branch a "master", akkor a "mitBranch"-et hozzáfésüli a "master" branchhez.
***
`git rebase <master>` - ekkor az aktuális branch összes commitját átmásolja a "master" branch utolsó commitja után, úgy hogy a "master" branch HEAD-jét, a helyén hagyja. (Ágak közötti, commit "átmásolás")
***
`git checkout master^` - a master branch végétől lépünk vissza egyet. (HEAD mozgatás)
***
`git checkout C3` - A C3 ID-val ellátott commitra léptetjük rá a HEAD-et.
`git checkout HEAD^` - majd onnan egyel feljebb lépünk.
***
`git checkout HEAD~4` - az aktuális branch HEAD jelzésétől, 4-et visszalépünk.
***
`git branch -f master HEAD~3` - a HEAD -től számított, 3 commitot lép vissza a master "HEAD"-je.
***
`git reset HEAD~1` - ezzel az aktuális branch utolsó commitjét "töröljük" mert visszaléptetjük az utolsó előtti commitre a branch HEAD-jét. Ez a megoldás a lokális brancheknél mködik.
***
`git revert CommitNév` - ezzel a "CommitNév" -ben megjelölt ID-jú commitot másoljuk át az aktuális branch-be.
***
`git cherry-pick COMM1 COMM2 COMM3` - ekkor a "COMM1","COMM2","COMM3" commitokat másolja át az aktuális branchbe. "Származási" helytől függetlenül.
***

###
![Oh](https://github.com/AkosRuszka/GitFlowTest/blob/master/blob/img/szurikata.jpg)