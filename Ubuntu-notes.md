# Ubuntu notes

##  [Узнать размер папки](https://superuser.com/questions/162749/how-to-get-the-summarized-sizes-of-directories-and-their-subdirectories)

```sh
du -sh /*
```
или 
```sh
du -sh /some/path | sort -hr | head -n 20
```