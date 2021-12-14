This page will list / detail from which table you can read certain Clan Battle properties or information.

## Date
This can be found easily in one of the rows in [clan_battle_period.csv].

| Column | Description | Remark |
| - | - | - |
| `start_time` | CB starts | It's one hour early to daily reset. |
| `end_time` | CB ends | |
| `interval_start` | Tallying start | _Always identical to `end_time`_ |
| `interval_end` | Tallying ends | _Always identical with `result_start`_ |
| `calc_start` | ? | _Always identical to `end_time`_ |
| `result_start` | Ranking visible | CB rewards are also handed out here. |
| `result_end` | Ranking hidden | So far, this has always matched with the next CB `start_time`, so it can be interpreted as such. |

## Score Multiplier
This can be found in [clan_battle_boss_group.csv] in the `score_coefficient` column.  

* `clan_battle_boss_group_id` is in the following format: `1XXXYYY`, where:
  * `XXX` is the Clan Battle number
  * `YYY` is the stage
* `order_num` is the boss number of said stage/lap.
* e.g.: `1011002`, `3` would be Clan Battle `011`, Stage `002`, Boss `3`.

## Laps and Stages
Can be found in [clan_battle_map_data.csv].

* `clan_battle_id`: The clan battle number
* `lap_num_from`: Stage begins from this lap, inclusive
* `lap_num_to`: Stage ends on/after this lap, inclusive
* `clan_battle_boss_group_id`: The stage, specified in `clan_battle_boss_group_id`

## Boss HP and Parameters
This is defined in [clan_battle_boss_group.csv] and [enemy_parameter.csv].

First look for `clan_battle_boss_group_id` + `order_num` to identify the CB number, Stage, and Boss number.

The `wave_group_id` column associated with that row is the id that you can then look up in [enemy_parameter.csv] to get the boss properties.

[clan_battle_period.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_period.csv
[clan_battle_boss_group.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_boss_group.csv
[clan_battle_map_data.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_map_data.csv 
[clan_battle_boss_group.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/clan_battle_boss_group.csv
[enemy_parameter.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/enemy_parameter.csv