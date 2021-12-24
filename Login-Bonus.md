The relevant tables for this are [login_bonus_data.csv] and [login_bonus_detail.csv].

## Reading
Let's take a look at both tables separately.  
The `data` table lists the big events

### `login_bonus_data`
| Column | Remark |
| - | - |
| `login_bonus_id` | The ID we need to match in `login_bonus_detail.csv` |
| `name` |  |
| `login_bonus_type` |  |
| `count_num` | How many days of logins can you do maximum in the span of the event |
| `start_time` | Start date |
| `end_time` |  End date |
| `bg_id` |  |
| `stamp_id` |  |
| `odds_group_id` |  |
| `adv_play_type` |  |
| `count_type` |  |

The important bits of data here are the id and the dates, nothing much.  
We can match this id in the detail table to see its rewards.

### `login_bonus_detail`
| Column | Remark |
| - | - |
| `id` |  |
| `login_bonus_id` | The ID matching with `login_bonus_data.csv` |
| `count` | Incrementing sequential number, denoting the login number |
| `reward_type` | ? |
| `reward_id` | Reward item id |
| `reward_num` | Reward item count |
| `character_id` | Special message from a specific character |
| `character_name` |  |
| `description` |  |

The interesting bit here is `reward_id` and `reward_num`.  
The most common reward id is `91002`, which is the id for Jewels.

[login_bonus_data.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/login_bonus_data.csv
[login_bonus_detail.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/login_bonus_detail.csv