This page will list / detail from which table you can read certain Clan Battle properties or information.

## Date
This can be found easily in one of the rows in [clan_battle_period.csv].

| Column | &nbsp; Description &nbsp; | Remark |
| - | - | - |
| `start_time` | CB starts | It's one hour early to daily reset. |
| `end_time` | CB ends | |
| `interval_start` | Tallying start | _Always identical to `end_time`_ |
| `interval_end` | Tallying ends | _Always identical with `result_start`_ |
| `calc_start` | ? | _Always identical to `end_time`_ |
| `result_start` | Ranking visible | CB rewards are also handed out here. |
| `result_end` | Ranking hidden | So far, this has always matched with the next CB `start_time`, so it can be interpreted as such. |



[clan_battle_period.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_period.csv