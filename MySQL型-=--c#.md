## c#->mysqlの型のメモ
- byte型(c#)の場合、対応するMySQLの型はTINYIN UNSIGNED
- Date型は日付部分しか必要がないときに使う
  - 形式は'YYYY-MM-DD HH:MM:SS'
  - 範囲は'1000-01-01 00:00:00' 〜 '9999-12-31 23:59:59'
- DATETIME型はDate型の時刻があるversion
  - 形式は'YYYY-MM-DD'
  - 範囲は'1000-01-01' 〜 '9999-12-31'