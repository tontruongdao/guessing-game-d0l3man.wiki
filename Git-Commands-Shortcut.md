## To Start a new Feature

1. Checkout the `dev` branch with `git checkout dev`

2. Create a new branch to work on

```
git branch feature/MyFeature
git checkout feature/MyFeature

// Or use the shorthand

git checkout -b feature/MyFeature dev
```

3. After working on your features, you can add your new commits and push them towards the `dev` branch to create a pull request

```
//stage all files for a commit
git add . 

// give a message to your commit with all staged files
git commit -m "my message"

//push your commits
git push origin feature/myFeature:dev
```
if you didnt set up an upstream branch you can use
```
git push -u origin feature/myFeature:dev
```

4. This will initiate a PR request on the repo which you can create. Be sure its BASE: dev and COMPARE: feature/myFeature
5. Once merged, you can now delete your feature branch on github to remove its remote.
