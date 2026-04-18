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

When tools changed externally
```
cd tdx-kernel-tools
git checkout master
git pull origin master

cd ..
git add tdx-kernel-tools
git commit -m "Update tools"
```

When you first work
```
cd <your-kernel-repo>
git submodule update --init --recursive
```