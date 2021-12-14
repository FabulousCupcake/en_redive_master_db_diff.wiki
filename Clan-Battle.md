This page will list / detail from which table you can read certain Clan Battle properties or information.

## Date
This can be found easily in one of the rows in [clan_battle_period.csv].

| Column | Description | Remark |
| - | - | - |
| `start_time` | CB starts | It's one hour early of reset — make sure to adjust for it if you need to use this. |
| `end_time` | CB ends | |
| `interval_start` | Tallying mode start | _Always identical to `end_time`_ |
| `interval_end` | Tallying mode ends | _Always identical with `result_start`_ |
| `calc_start` | ? | _Always identical to `end_time`_ |
| `result_start` | Final leaderboards visible | CB rewards are also handed out here. |
| `result_end` | Final leaderboards hidden | So far, this has always matched with the next CB `start_time`, so it can be interpreted as such. |



[clan_battle_period.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_period.csv