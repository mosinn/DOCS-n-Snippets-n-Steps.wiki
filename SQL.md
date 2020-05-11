##  Session change
ALTER SESSION SET CURRENT_SCHEMA = abcUserNoQuotes

## DB column TS and want to query by date string ?

~~~~   and TS_COL > TO_TIMESTAMP('2020-04-22 00:01:00','YYYY-MM-DD HH24:MI:SS') and TS_COL < TO_TIMESTAMP('2020-04-22 23:59:00','YYYY-MM-DD HH24:MI:SS') and ~~~~~~~