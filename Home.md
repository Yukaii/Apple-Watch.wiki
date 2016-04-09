## 更新日誌

雖然是個小專案還是記錄一下吧。

### 2016 / 04 / 10

* 把 app server 改成 puma，RDS 移到 Oregon，速度快了許多。
* 裝了 rack-mini-profiler，speed badge 實在挺方便的

## Stack
* Heroku 免費版，因為是去年開的機器，所以 24hr 不關機 + 2 web processes，Web 和 worker 不用錢。
* RDS micro，最小的那個，現在大概用了 3G，真想不到。每月大概 NTD 90 左右。
* Heroku 自帶 Redis Cloud