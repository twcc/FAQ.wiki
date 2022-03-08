# 建立每月報告


1. check history of [README.md](https://github.com/twcc/FAQ/commits/master/README.md)
2. get commit hashcode in range
3. generate diff
```
git diff {{HASH_CODE}}..master README.md > diff_by_month.txt
```

以下，"+"號是新增的、"-"是移出的，有"+"/"-"則是修正。

```
 - Q1. 請問台灣杉二號的登入節點 IP 位置為何？
-- Q1. 使用台灣杉二號時出現錯誤訊息`QOSMaxSubmitJobPerUserLimit Error`？
-- Q2. 提交 Job 後，在`NODELIST(REASON)`出現錯誤訊息`QOSMaxGRESPerUser`？
+- Q1. 使用台灣杉二號時出現此錯誤訊息`QOSMaxSubmitJobPerUserLimit Error`？
+- Q2. 使用台灣杉二號提交Job後，在`NODELIST(REASON)`出現此錯誤訊息`QOSMaxGRESPerUser`？
 ### [容器運算服務(CCS)](運算服務/容器運算服務(CCS).md) (51) 
```