When YOU change scripts

```
cd tdx-kernel-tools
git checkout master
# edit
git commit -am "Update script"
git push

cd ..
git add tdx-kernel-tools
git commit -m "Update tools"
```

When sombody changed scripts
```
cd tdx-kernel-tools
git checkout master
git pull origin master

cd ..
git add tdx-kernel-tools
git commit -m "Update tools"
```