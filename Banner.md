Let's dissect [banner.csv]:

## Schema
| Column | Remark |
| - | - |
| `banner_id` | Patterns explained more in a section below |
| `type` | ? |
| `system_id` | ? |
| `priority` | ? |
| `start_date` | Banner start date |
| `end_date` | Banner end date |
| `sub_banner_id_1` | ? |
| `is_show_room` | ? |

## Banner ID
The pattern is `XYYYY` where `X` is the banner type, and `YYYY` is a sequential number.

The following table lists what we've observed so far with the banner id:

| `X` | Banner Type |
| --- | ----------- |
| `1` | Standard banner / Focus Gacha |
| `2` | Scam Gacha | ☆3 Guaranteed Premium Gacha |
| `4` | ? |
| `5` | Prifest / Princess Gala |
| `6` | Standard banner; the one that is always up along with Focus Gacha |

## Notes
You may have noticed that we have banners with original jp priconne dates from 2019.  
These seems to be leftovers, and it's unclear why they're not removed / cleaned up thoroughly.

As the matching banner id is up in the EN priconne, an update will update its date (from 2019) to current date.  
This gives us some idea about the future banner pattern / prediction, albeit a somewhat weak one.

You may also want to take a look at [gacha_data.csv], which is less condensed, but gives more data (such as banner name) with quite a bit of repetition.

[banner.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/banner.csv
[gacha_data.csv]: /FabulousCupcake/en_redive_master_db_diff/blob/master/gacha_data.csv