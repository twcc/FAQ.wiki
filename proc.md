# 建立每月報告


1. check history of [README.md](https://github.com/twcc/FAQ/commits/master/README.md)
2. get commit hashcode in range
3. generate diff
```
git diff {{HASH_CODE}}..master README.md > diff_from_Feb.txt
```