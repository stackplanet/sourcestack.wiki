(Adapted from [this article](https://medium.com/@bilalbayasut/github-how-to-make-a-fork-of-public-repository-private-6ee8cacaf9d3))

Create a new private project <private-repo> on GitHub then run the following:

```
git clone --bare https://github.com/stackplanet/sourcestack
cd sourcestack.git
git push --mirror https://github.com/yourname/private-repo.git
git ..
rm -rf sourcestack.git
```

Now clone your private project and work on it as normal:

```
git clone https://github.com/yourname/private-repo.git
cd private-repo
<make some changes>
git commit
git push origin master
```

To pull changes from sourcestack:

```
cd private-repo
git remote add sourcestack https://github.com/stackplanet/sourcestack
git pull sourcestack master 
git push origin master
```