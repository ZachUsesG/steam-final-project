DATA 144 Steam — Part 1 summary
Source: Kaggle, games_march2025_cleaned.csv (March 2025 snapshot)
Original records: 89,618
Release-year cutoff: 2023 (exclude 2024 and 2025)
Records after basic cleaning and game-related filter: 66,676
Excluded for invalid/unavailable/ambiguous ownership ranges: 4,090
Final model records (released through 2023): 62,586
Popular (>=50,000 estimated owners): 11,197 (17.89%)
Less popular: 51,389 (82.11%)
Training rows: 50,068
Testing rows: 12,518
Split: stratified random, 80/20, seed 42
Model inputs: price, release_year, windows, mac, linux, genre_action, genre_adventure, genre_casual, genre_indie, genre_rpg, genre_simulation, genre_strategy, genre_sports, genre_racing, genre_massively_multiplayer, genre_free_to_play, genre_early_access, category_single_player, category_multi_player, category_co_op, category_pvp, category_online_co_op
Excluded from predictive features: ownership range, reviews, peak CCU, playtime, name, appid
Important limitations: Historical snapshot of games released through 2023; ownership ranges are estimates, not sales or profits;
listed price is not necessarily launch price; release timing and class imbalance affect results.
