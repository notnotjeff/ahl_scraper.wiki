These games need alternative methods of scraping or manual fixtures to override.

| GameID                                                    | SeasonID | Description                                                                                                                                          | Notes                                                                                                                                                                      | Status        | Resolved |
| --------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | -------- |
| [`1022174`](https://theahl.com/stats/game-center/1022174) | `68`     | This game was postponed due to COVID and [replayed in its entirety](https://theahl.com/stats/game-center/1022609)                                    |                                                                                                                                                                            | `RESULT_VOID` | `YES`    |
| [`1018774`](https://theahl.com/stats/game-center/1018774) | `61`     | The first period is the only one that is documented in JSON, should be an OT game but resolves to regulation which causes an error in team standings | [Game Report](https://lscluster.hockeytech.com/game_reports/official-game-report.php?lang_id=1&client_code=ahl&game_id=1018774) is accurate so it could be scraped instead |               | `NO`     |
| [`1017021`](https://theahl.com/stats/game-center/1017021) | `54` | Justin Peters has 22 recorded shots against in the game file but on his profile page it says there were 23 shots against in this game | Just leaving it at 22 | | `YES` |
| [`1013471`](https://theahl.com/stats/game-center/1013471) | `48` | Penalty taken by PRO Corey Kane is served by `null null` (id `0`) | Will need to be resolved by the user, scraper stays agnostic |  | `YES` |
| [`1012347`](https://theahl.com/stats/game-center/1012347) | `46` | Listed total penalty minutes (30min/31min) for teams are higher than the actual penalty list shows (9min/4min) which means the total penalty minutes on the season for `HFD` and `BRI` do not align with the leagues website | Use penalty minute totals from penalties listed, assume the totals are a typo | | `YES` |
| [`1001622`](https://theahl.com/stats/game-center/1001622) | `1` | The last goal of this game has 7 skaters against 6 | Override by goal id so that it shows 6 vs 5 as situation, left on ice skaters since it isn't known who actually was on the ice | `STAT_OVERRIDE` | `YES` |

### Broken Game Status Legend

| Status        | Description                                                                                                                                                              |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `UNRESOLVED`  | The scraper has no solution for how to properly scrape the game, will need to be properly fixed.                                                                         |
| `JSON`        | The scraper uses an internal JSON file to solve any issues with the game.                                                                                                |
| `GAME_REPORT` | Scraper uses the game report page instead of the league's JSON endpoint to fix broken game.                                                                              |
| `RESULT_VOID` | This game has valid skater/goalie stats but the result for the team was not counted.                                                                                     |
| `STATS_VOID`  | This game has invalid (or no) individual skater/goalie stats but the result for the team was counted.                                                                    |
| `VOID`        | The game was not played or finished. Usually due to the fact the game was cancelled or rescheduled on another date                                                       |
| `RESULT_VOID` | The game was not played or finished. Usually due to the fact the game was cancelled or rescheduled on another date, individual stats will be counted for skaters/goalies |
| `STAT_OVERRIDE` | Manually override the statistic in question so it makes sense/is right |

