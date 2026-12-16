# Jr. Reign Stats Beta
Experimental baseline EXP 1.0 from production V4.4.1. Deploy only to a separate repository and Pages path; never overwrite production. Storage keys and cache cleanup namespace are independent. Restore a copy of a production backup if desired. Verify on device before use.

EXP 1.1.1: season leaderboards and profiles display totals only; per-game averages remain in individual Additional Statistics.

EXP 1.2: compact season selector and floating Additional Stats category menu. Native select uses browser system picker; additional menu is simulated.

EXP 1.2.1: matching native select controls; restore production navigation and body/main bottom spacing while retaining four tabs.

EXP 2.0: app-shell bottom anchor, single bottom inset, measured scroll clearance, and bounded standalone iPhone viewport compensation. Device verification required.

EXP 2.0: skater and goalie profiles, jersey numbers, More Categories, weighted goalie totals, visible viewport navigation anchor. Historical goalie totals require recorded goalie assignment and valid shot counts.

EXP 2.2: compact always-visible live stats card with subdued rectangular toggles and manual Edit mode. Scoring History captures new goal events with scorer, assists and on-ice assignments, supports event corrections, and is retained in game records and undo snapshots. Older goals without event detail cannot be reconstructed. Participation controls and confirmation are hidden; previously recorded participation is retained and unverified records remain unverified. Navigation layout and diagnostics from EXP 2.1.1 are retained pending on-device measurements.

EXP 2.2.2: independent compact navigation dock, measured visible viewport and single safe-area allowance; 44px-high production-style manual counters, with plain names and totals. iOS standalone positioning requires device verification.

EXP 2.2.3: controlled opaque status-bar test. Use black iOS status bar, fixed black theme color, default viewport fitting and no extra top body inset. Navigation CSS, dialog safe-area guards and storage keys are unchanged. Existing iOS home-screen installations may retain old status-bar metadata until reinstalled; back up Beta data before reinstalling.

EXP 3.0: broadcast scorebug on Live, optional locally stored opponent logo uploads under Opponent Teams & Logos, report-width read-only stats, goalie panel above Scoring History in both views, and three pixels of internal navigation bottom clearance. Standard non-translucent 2.2.3 viewport preserved. Opponent logos are not bundled.

EXP 3.0: fixed scoreboard logo/name zones, gray SOG, 49px controls and 9px row separation. Existing beta storage unchanged. Replace opponent images separately in Settings.
